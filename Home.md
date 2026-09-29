# 0. 2-Port SRAM 기반 Direct-Mapped Cache 설계
## Direct-Mapped Cache
캐시 구조와 동작 정책을 이해하기 위해 TI의 TMS320C674x DSP Cache User’s Guide를 참고했으며, 프로젝트 범위에 맞게 Direct-mapped 방식의 간소화된 캐시 구조를 정의

1. offset : cache가 저장할 수 있는 byte의 크기를 나타낸다. => clog2(size of byte)
2. index  : cache의 크리를 나타낸다. clog2(size of cache)
3. tag    : cpu가 보낸 메모리의 주소에서-index -offset을 해준다. 

<img width="658" height="311" alt="image" src="https://github.com/user-attachments/assets/56cf9712-5ed5-4199-a1c4-72008ba91bdf" />

byte size : 32byte => 5 bit
cache size 512 => 9bit
tag => 32 - 9 -5 = 18 bit 

### miss의 종류
1. Conflict miss : index의 값이 같은 다른 data를 cpu에서 요구하면 원래 index의 저장되었던 data를 제거하고 요구한 data를 적어 넣는다. 이 뒤에 cpu가 전에 있던 data를 요구하면서 나타나는 miss이다. 

2. Capacity miss: CPU가 재사용하는 메모리 line의 수가 캐시가 보관할 수 있는 line 수보다 많아, 캐시 전체 공간 부족으로 기존 line이 제거된 후 해당 line에 다시 접근할 때 발생하는 Miss이다. 
       
ex)

          A 접근 → A 저장
          B 접근 → B 저장
          C 접근 → C 저장
          D 접근 → D 저장     
          캐시: [A][B][C][D]
        
          E 접근 → A 제거, E 저장
          캐시: [E][B][C][D]      -> 이 뒤에 data A를 요청 

3. Compulsory miss: CPU가 특정 데이터를 최초로 요청했을 때, 해당 데이터가 아직 캐시에 저장된 적이 없어서 발생하는 Miss이다. 최초 접근 시 반드시 발생하므로 First-reference miss 또는 Cold miss라고도 한다. 

### Direct-Mapped Cache의 Miss & Hit
Read Hit/Miss Flow
```mermaid
flowchart TD
    A["Cache 조회 완료"] --> B{"Valid bit = 1?"}

    B -- "No" --> C["Empty Miss"]
    C --> C1["하위 메모리에 Read 요청"]
    C1 --> C2["새로운 Cache Line 저장"]

    B -- "Yes" --> D{"요청 Tag와 저장 Tag가 일치?"}

    D -- "Yes" --> E["Read Hit"]
    E --> E1["Cache Data를 CPU에 반환"]
    E1 --> E2["CPU ACK 출력"]

    D -- "No" --> F{"Dirty bit = 1?"}

    F -- "No" --> G["Clean Miss"]
    G --> G1["기존 Cache Line 제거"]
    G1 --> G2["하위 메모리에 Read 요청"]
    G2 --> G3["새로운 Cache Line 저장"]

    F -- "Yes" --> H["Dirty Miss"]
    H --> H1["기존 Cache Line Write-back"]
    H1 --> H2["하위 메모리에 Read 요청"]
    H2 --> H3["새로운 Cache Line 저장"]
```
Write Hit/Miss Flow
```mermaid
flowchart TD
    A["Cache Write 조회 완료"] --> B{"Valid bit = 1?"}

    B -- "No" --> C["Empty Write Miss"]
    C --> C1["CPU Write Data를 Cache에 저장"]
    C1 --> C2["요청 Tag 저장"]
    C2 --> C3["Valid = 1, Dirty = 1"]
    C3 --> C4["CPU ACK 출력"]

    B -- "Yes" --> D{"요청 Tag와 저장 Tag가 일치?"}

    D -- "Yes" --> E["Write Hit"]
    E --> E1["CPU Write Data로 Cache Data 갱신"]
    E1 --> E2["Dirty = 1"]
    E2 --> E3["CPU ACK 출력"]

    D -- "No" --> F{"Dirty bit = 1?"}

    F -- "No" --> G["Clean Write Miss"]
    G --> G1["기존 Cache Line 제거"]
    G1 --> G2["CPU Write Data를 Cache에 저장"]
    G2 --> G3["요청 Tag 저장"]
    G3 --> G4["Valid = 1, Dirty = 1"]
    G4 --> G5["CPU ACK 출력"]

    F -- "Yes" --> H["Dirty Write Miss"]
    H --> H1["기존 Cache Line을 하위 메모리에 Write-back"]
    H1 --> H2["Memory ACK 대기"]
    H2 --> H3["CPU Write Data를 Cache에 저장"]
    H3 --> H4["요청 Tag 저장"]
    H4 --> H5["Valid = 1, Dirty = 1"]
    H5 --> H6["CPU ACK 출력"]
```

## 2port-SRAM
| 항목 | 사양 |
|---|---|
| Memory 종류 | Simple Dual-Port SRAM |
| Port 구성 | 1 Read Port + 1 Write Port |
| Clock | Single Common Clock |
| Clock Edge | Rising Edge |
| Read 방식 | Synchronous Read |
| Read Latency | 1 Clock Cycle |
| Write 방식 | Synchronous Write |
| 동시 Read/Write | 지원 |
| 동일 주소 Read/Write | READ_FIRST |
| Byte Write Enable | 미지원 |
| Reset | Memory Array Reset 미지원 |
| 초기 Memory 값 | Undefined |
| Read Enable 비활성화 | 이전 Read Data 유지 |
| Write Enable 비활성화 | Memory Data 유지 |
| Parameter | `DEPTH`, `WIDTH` |
| Address 폭 | `$clog2(DEPTH)` |

# 1. Cache 동작 방식 정리
## Hit_ Read
### Data Path Diagram
```mermaid
graph LR
    %% Inputs
    subgraph Inputs [N Clock 단계]
        Addr["i_cpu_address [N clk]"]
        Req["i_cpu_req [N clk]"]
        Clk(("clk"))
    end

    %% Address Split
    Addr --> AddrTag["i_cpu_address[Tag] [N clk]"]
    Addr --> AddrIdx["i_cpu_address[Index] [N clk]"]

    %% Read Enable FF
    Req --> FF1["Flip-Flop"]
    Clk --> FF1
    FF1 --> RE["read_enable [N+1 clk]"]

    %% Valid Bit Logic
    AddrIdx --> ValidArray["Valid Array<br>(선택된 FF)"]
    Clk --> ValidArray
    ValidArray --> ValidOut["valid bit<br>(내보낸 1bit) [N+1 clk]"]

    %% Tag SRAM & Compare
    AddrIdx --> TagSRAM["v-tag_SRAM"]
    Req --> TagSRAM
    TagSRAM --> TagRd["tag_rd [N+1 clk]"]

    AddrTag --> Comp["Compare [N+1 clk]"]
    TagRd --> Comp
    
    %% Hit Logic (AND gates)
    Comp --> And1{"AND [N+1 clk]"}
    ValidOut --> And1
    
    And1 --> And2{"AND [N+1 clk]"}
    RE --> And2
    And2 --> HitOut["hit [N+1 clk]"]

    %% Data Path (hit 신호가 MUX의 Select로 작용)
    AddrIdx --> DataSRAM["o_data_SRAM"]
    DataSRAM --> ReadData["read_data [N+1 clk]"]
    ReadData --> Mux1{"MUX [N+1 clk]"}
    MemData["mem_data [N+1 clk]"] --> Mux1
    
    HitOut -. "Select" .-> Mux1
    Mux1 --> CPUOut["O_cpu_out<br>= read_data [N+1 clk]"]

    %% Acknowledge Logic (hit 반영)
    HitOut --> Or1{"OR [N+1 clk]"}
    MemAck["mem_ack<br>(또는 Miss) [N+1 clk]"] --> Or1
    Or1 --> CPUAck["o_cpu_ack [N+1 clk]"]

    %% Memory Request Logic (독립된 경로)
    MemRd["mem_rd [N clk]"] --> Mux2{"MUX [N clk]"}
    MemWd["mem_wd [N clk]"] --> Mux2
    WriteEn["write_en [N clk]"] -. "Select" .-> Mux2
    Mux2 --> MemReq["mem_req [N clk]"]

    %% Styling (가독성을 위한 파스텔 톤 배경 및 명시적 글자색 지정)
    style HitOut fill:#FCE4EC,stroke:#F06292,stroke-width:2px,color:#000
    style CPUOut fill:#E3F2FD,stroke:#64B5F6,stroke-width:2px,color:#000
    style CPUAck fill:#E8F5E9,stroke:#81C784,stroke-width:2px,color:#000
```
## Hit_ Write
### Data Path Diagram
```mermaid
flowchart LR
    %% 스타일 정의 (다크 모드 최적화)
    classDef storage fill:#1565c0,stroke:#64b5f6,stroke-width:2px,color:#ffffff;
    classDef logic fill:#e65100,stroke:#ffb74d,stroke-width:2px,color:#ffffff;
    classDef clkNode fill:#b71c1c,stroke:#ff5252,stroke-width:2px,color:#ffffff;

    %% 클럭 신호 노드 생성
    CLK((CLK)):::clkNode

    subgraph N_CLK [N Clock Stage]
        req[i_cpu_req = 1]
        wr[i_cpu_write = 0]
        addr[i_cpu_addr]
        
        cc_re[cc_re = req & ~wr]:::logic
        tag_in[Tag: addr 5:2]
        index[Index: cc_ra = addr 1:0]
    end

    subgraph BOUNDARY [Clock Edge / Storage]
        DFF[D Flip-Flop]:::storage
        VALID_REG[(Valid Register)]:::storage
        SRAM_DATA[(SRAM Data)]:::storage
        SRAM_TAG[(SRAM Tag)]:::storage
    end

    subgraph N1_CLK [N+1 Clock Stage]
        cc_re_d[cc_re_d]
        valid_rd[valid_rd]
        data_rd[data_rd]
        tag_rd[tag_rd]
        
        comp{COMPARE}:::logic
        and1((AND)):::logic
        hit((HIT)):::logic
    end

    %% 데이터 연결 (N clk -> Boundary)
    req --> cc_re
    wr --> cc_re
    cc_re --> DFF
    addr --> tag_in
    addr --> index
    index --> VALID_REG
    index --> SRAM_DATA
    index --> SRAM_TAG

    %% 클럭 연결 (점선으로 표시하여 데이터와 구분)
    CLK -. "posedge" .-> DFF
    CLK -. "posedge" .-> VALID_REG
    CLK -. "posedge" .-> SRAM_DATA
    CLK -. "posedge" .-> SRAM_TAG

    %% 데이터 연결 (Boundary -> N+1 clk)
    DFF --> cc_re_d
    VALID_REG --> valid_rd
    SRAM_DATA --> data_rd
    SRAM_TAG --> tag_rd

    %% 논리 연산 (N+1 clk)
    tag_in ---> comp
    tag_rd --> comp
    comp -- "==" --> and1
    cc_re_d --> and1
    valid_rd --> and1
    and1 --> hit
    
    hit -. "If Hit=1" .-> data_rd
```
### Data Path Timming
```mermaid
sequenceDiagram
    participant CLK as Clock
    participant CPU as CPU Signals (N clk)
    participant SRAM as SRAM / Reg (Edge)
    participant OUT as Cache Logic (N+1 clk)

    Note over CLK, OUT: Cycle N : Read Request Phase
    CLK->>CPU: posedge clk (N)
    CPU->>CPU: i_cpu_req = 1, i_cpu_write = 0
    CPU->>CPU: i_cpu_addr = Target Address
    CPU->>SRAM: cc_re = 1 (D-FF 입력)
    CPU->>SRAM: cc_ra (Index) 전달

    Note over CLK, OUT: Cycle N+1 : Tag Compare & Hit Evaluation
    CLK->>SRAM: posedge clk (N+1)
    SRAM->>OUT: cc_re_d = 1 (FF 출력)
    SRAM->>OUT: tag_rd, valid_rd 출력
    SRAM->>OUT: data_rd 출력 (동시 접근)

    OUT->>OUT: COMPARE (Target Tag == tag_rd)
    OUT->>OUT: Hit = cc_re_d & valid_rd & Compare Result
    Note right of OUT: Hit = 1 이면 data_rd가 CPU로 최종 전달됨
```
## Cache Miss Read Operation (Clean Miss)
### Data Path Diagram
이 문서는 Blocking Cache 구조에서 **Miss Read** (Write-Back이 필요 없는 Clean Miss) 동작이 발생했을 때의 회로 블록도(Dataflow)와 타이밍 다이어그램을 설명합니다. 논리적인 상태 변화 흐름을 기준으로 작성되었으며, 메인 메모리의 지연 시간에 따른 실제 물리적 타이밍은 괄호로 병기하였습니다.

1. 블록 다이어그램 (Dataflow)
CPU의 읽기 요청이 캐시 미스(Miss)를 발생시키고, 메인 메모리에 데이터를 요청(o_mem_req)한 뒤, 받아온 데이터를 캐시에 저장(Refill)하고 CPU로 출력하는 전체 흐름입니다.
```mermaid
flowchart LR
    %% 스타일 정의 (다크 모드 최적화)
    classDef storage fill:#1565c0,stroke:#64b5f6,stroke-width:2px,color:#ffffff;
    classDef logic fill:#e65100,stroke:#ffb74d,stroke-width:2px,color:#ffffff;
    classDef memory fill:#2e7d32,stroke:#81c784,stroke-width:2px,color:#ffffff;
    classDef clkNode fill:#b71c1c,stroke:#ff5252,stroke-width:2px,color:#ffffff;

    CLK(("CLK")):::clkNode

    subgraph N_CLK ["N Clock Stage (CPU Req)"]
        req["i_cpu_req = 1"]
        wr["i_cpu_write = 0"]
        addr["i_cpu_addr"]
        
        cc_re["cc_re = req & ~wr"]:::logic
    end

    subgraph BOUNDARY ["Clock Edge / Storage"]
        DFF1["D-FF: cc_re"]:::storage
        DFF2["D-FF: mem_we"]:::storage
        VALID_REG[("Valid Reg")]:::storage
        SRAM_TAG[("SRAM Tag")]:::storage
        WB_REG[("wb_mem Reg")]:::storage
    end

    subgraph N1_CLK ["N+1 Clock Stage (Miss Logic)"]
        cc_re_d["cc_re_d"]
        valid_rd["valid_rd"]
        tag_rd["tag_rd"]
        wb_rd["wb_rd = 0"]
        
        comp{"COMPARE"}:::logic
        empty(("empty")):::logic
        diff(("diff")):::logic
        miss(("miss")):::logic
        mem_rd["mem_rd"]:::logic
        mem_wb["mem_wb = 0"]:::logic
        
        mux_addr{"MUX"}:::logic
        o_addr["o_mem_addr"]
        
        o_req["o_mem_req"]:::logic
    end

    subgraph REFILL_STAGE ["N+1 Clock Stage (실제 흐름: N+k clk)"]
        mem_ack["i_mem_ack = 1"]
        mem_re(("mem_re")):::logic
        i_data["i_mem_rdata"]:::memory
        
        mux_tag_wd{"MUX"}:::logic
        mux_data_wd{"MUX"}:::logic
        mux_cpu_out{"MUX"}:::logic
        
        tag_wd["tag_wd"]
        data_wd["data_wd"]
        o_cpu["o_cpu_rdata"]
    end

    %% 연결 (N clk -> Boundary)
    CLK -. "posedge" .-> DFF1
    CLK -. "posedge" .-> VALID_REG
    CLK -. "posedge" .-> SRAM_TAG
    CLK -. "posedge" .-> WB_REG
    
    req --> cc_re
    wr --> cc_re
    cc_re --> DFF1
    addr -- "Index [1:0]" --> VALID_REG & SRAM_TAG & WB_REG

    %% 연결 (Boundary -> N+1 clk)
    DFF1 --> cc_re_d
    VALID_REG --> valid_rd
    SRAM_TAG --> tag_rd
    WB_REG --> wb_rd

    %% Miss 판단 로직
    addr -- "Tag [5:2]" ---> comp
    tag_rd --> comp
    comp -- "Not Match" --> diff
    cc_re_d --> empty & diff
    valid_rd -- "~valid_rd" --> empty
    valid_rd --> diff
    empty --> miss
    diff --> miss
    miss --> mem_rd
    wr -- "~i_cpu_write" ---> mem_rd

    %% Memory Request 로직
    diff --> mem_wb
    wb_rd --> mem_wb
    mem_rd --> o_req
    mem_wb --> o_req
    
    %% MUX 로직 (주소)
    addr --> mux_addr
    tag_rd --> mux_addr
    mem_wb -- "sel (0)" --> mux_addr
    mux_addr -- "i_cpu_addr" --> o_addr

    %% Refill 로직 
    o_req -. "Wait (실제 흐름: k clocks delay)" .-> mem_ack
    mem_ack --> mem_re
    mem_re -- "sel" --> mux_tag_wd & mux_data_wd & mux_cpu_out
    
    addr -- "Tag [5:2]" ---> mux_tag_wd
    mux_tag_wd --> tag_wd
    
    i_data --> mux_data_wd
    mux_data_wd --> data_wd
    
    i_data --> mux_cpu_out
    mux_cpu_out --> o_cpu
```
### Data Path Timming
```mermaid
sequenceDiagram
    participant CLK as Clock
    participant CPU as CPU
    participant SRAM as Cache Storage
    participant LOGIC as Cache Controller
    participant MEM as Main Memory

    Note over CLK, MEM: Cycle N : CPU Read Request Phase
    CLK->>CPU: posedge clk (N)
    CPU->>LOGIC: i_cpu_req=1, i_cpu_write=0
    CPU->>LOGIC: i_cpu_addr 전달
    LOGIC->>SRAM: cc_re = 1 (읽기 준비)

    Note over CLK, MEM: Cycle N+1 : Miss Evaluation & Memory Request
    CLK->>SRAM: posedge clk (N+1)
    SRAM->>LOGIC: tag_rd, valid_rd, wb_rd(0) 출력
    LOGIC->>LOGIC: COMPARE (i_cpu_addr[5:2] != tag_rd)
    LOGIC->>LOGIC: diff = 1, empty = 0 ➔ miss = 1 생성
    LOGIC->>LOGIC: mem_rd = 1 생성 (mem_wb = 0)
    LOGIC->>MEM: o_mem_addr = i_cpu_addr
    LOGIC->>MEM: o_mem_req = 1 (메모리에 데이터 요청)

    Note over CLK, MEM: Memory Access Cycle (Wait)
    MEM-->>LOGIC: (메모리 응답 대기 중...)

    Note over CLK, MEM: Refill & Data Output Phase
    MEM->>LOGIC: i_mem_ack = 1 (데이터 준비 완료)
    MEM->>LOGIC: i_mem_rdata (데이터 전달)
    LOGIC->>LOGIC: mem_re = 1 생성 (Refill 스위치 ON)
    
    Note right of LOGIC: MUX 전환: Memory Data를 Cache와 CPU로 라우팅
    LOGIC->>SRAM: tag_wd = i_cpu_addr[5:2] (캐시 태그 저장)
    LOGIC->>SRAM: data_wd = i_mem_rdata (캐시 데이터 저장)
    LOGIC->>CPU: o_cpu_rdata = i_mem_rdata (CPU에 데이터 최종 전달)
```
## Cache Miss Write-Back Operation (Dirty Miss)
이 문서는 Blocking Cache 구조에서 **Dirty Miss** (기존에 수정된 데이터가 있어서 Write-Back이 발생하는 미스 상황)가 발생했을 때의 회로 블록도(Dataflow)와 타이밍 다이어그램을 설명합니다. 논리적인 상태 변화 흐름을 기준으로 작성되었으며, 메인 메모리의 접근 지연 시간에 따른 실제 물리적 타이밍은 괄호로 병기하였습니다.
### 1. 블록 다이어그램 (Dataflow)
캐시 미스 발생 시, 쫓겨날 데이터가 더럽혀진 상태(`wb_rd = 1`)임을 감지하고, 기존 데이터를 메인 메모리에 쓰기(Write-Back) 위한 주소(`o_mem_addr`)와 데이터(`o_mem_wdata`), 그리고 메모리 요청 신호(`o_mem_req`)를 생성하는 흐름입니다.
```mermaid
flowchart LR
    %% 스타일 정의 (다크 모드 최적화)
    classDef storage fill:#1565c0,stroke:#64b5f6,stroke-width:2px,color:#ffffff;
    classDef logic fill:#e65100,stroke:#ffb74d,stroke-width:2px,color:#ffffff;
    classDef memory fill:#2e7d32,stroke:#81c784,stroke-width:2px,color:#ffffff;
    classDef clkNode fill:#b71c1c,stroke:#ff5252,stroke-width:2px,color:#ffffff;

    CLK(("CLK")):::clkNode

    subgraph N_CLK ["N Clock Stage (CPU Req)"]
        req["i_cpu_req"]
        addr["i_cpu_addr"]
        mem_we_n["mem_we (N clk)"]:::logic
        
        cc_re["cc_re"]:::logic
    end

    subgraph BOUNDARY ["Clock Edge / Storage"]
        DFF1["D-FF: cc_re"]:::storage
        DFF2["D-FF: mem_we"]:::storage
        VALID_REG[("Valid Reg")]:::storage
        SRAM_TAG[("SRAM Tag")]:::storage
        WB_REG[("wb_mem Reg")]:::storage
        SRAM_DATA[("SRAM Data")]:::storage
    end

    subgraph N1_CLK ["N+1 Clock Stage (Write-Back Logic)"]
        cc_re_d["cc_re_d"]
        valid_rd["valid_rd"]
        tag_rd["tag_rd"]
        wb_rd["wb_rd = 1 (Dirty)"]
        data_rd["data_rd"]
        mem_we_d["mem_we_d"]
        
        comp{"COMPARE"}:::logic
        empty(("empty")):::logic
        diff(("diff")):::logic
        miss(("miss")):::logic
        
        mem_wb["mem_wb"]:::logic
        mem_rd["mem_rd"]:::logic
        
        mux_addr{"MUX"}:::logic
        o_addr["o_mem_addr"]
        o_wdata["o_mem_wdata"]
        
        or_req(("OR")):::logic
        and_req(("AND")):::logic
        o_req["o_mem_req"]:::logic
    end

    subgraph REFILL_STAGE ["N+1 Clock Stage (실제 흐름: N+k clk)"]
        mem_ack["i_mem_ack"]
        i_data["i_mem_rdata"]:::memory
        mux_cpu_out{"MUX (hit?)"}:::logic
        o_cpu["o_cpu_rdata"]
    end

    %% 연결 (N clk -> Boundary)
    CLK -. "posedge" .-> DFF1 & DFF2 & VALID_REG & SRAM_TAG & WB_REG & SRAM_DATA
    
    req --> cc_re
    mem_we_n --> DFF2
    cc_re --> DFF1
    addr -- "Index" --> VALID_REG & SRAM_TAG & WB_REG & SRAM_DATA

    %% 연결 (Boundary -> N+1 clk)
    DFF1 --> cc_re_d
    DFF2 --> mem_we_d
    VALID_REG --> valid_rd
    SRAM_TAG --> tag_rd
    WB_REG --> wb_rd
    SRAM_DATA --> data_rd

    %% Miss & Write-Back 판단 로직
    addr -- "Tag" ---> comp
    tag_rd --> comp
    comp -- "Not Match" --> diff
    cc_re_d --> empty & diff
    valid_rd -- "~valid_rd" --> empty
    valid_rd --> diff
    empty --> miss
    diff --> miss
    
    %% mem_wb 생성 로직
    diff --> mem_wb
    wb_rd --> mem_wb

    %% Memory Address & Data 출력 로직
    tag_rd -- "{tag_rd, index}" --> mux_addr
    addr -- "i_cpu_addr" --> mux_addr
    mem_wb -- "sel (1)" --> mux_addr
    mux_addr --> o_addr
    
    data_rd --> o_wdata
    
    %% o_mem_req 생성 로직
    mem_wb --> or_req
    mem_rd --> or_req
    or_req --> and_req
    mem_we_d -- "~mem_we_d" --> and_req
    and_req --> o_req

    %% Refill/Output 로직 (N+k clk)
    data_rd --> mux_cpu_out
    i_data --> mux_cpu_out
    mux_cpu_out --> o_cpu
```
### Data Path Timming
```mermaid
sequenceDiagram
    participant CLK as Clock
    participant CPU as CPU
    participant SRAM as Cache Storage
    participant LOGIC as Cache Controller
    participant MEM as Main Memory

    Note over CLK, MEM: Cycle N : CPU Request Phase
    CLK->>CPU: posedge clk (N)
    CPU->>LOGIC: i_cpu_req, i_cpu_addr 전달
    LOGIC->>SRAM: cc_re 생성 및 D-FF 전달

    Note over CLK, MEM: Cycle N+1 : Miss & Write-Back Evaluation
    CLK->>SRAM: posedge clk (N+1)
    SRAM->>LOGIC: tag_rd, valid_rd, wb_rd(1), data_rd 출력
    LOGIC->>LOGIC: COMPARE 실패 ➔ diff = 1 생성
    LOGIC->>LOGIC: diff(1) & wb_rd(1) ➔ mem_wb = 1 (Write-Back 활성화)
    
    Note right of LOGIC: 쫓아낼 데이터를 메모리에 쓸 준비
    LOGIC->>MEM: o_mem_addr = {tag_rd, i_cpu_addr[index]} (예전 주소 복원)
    LOGIC->>MEM: o_mem_wdata = data_rd (더러워진 기존 데이터)
    LOGIC->>MEM: o_mem_req = 1 (메모리에 작업 요청)

    Note over CLK, MEM: Memory Access Cycle (실제 흐름: Wait k clocks)
    MEM-->>LOGIC: (Write-Back 수행 및 새로운 데이터 Read 대기 중...)

    Note over CLK, MEM: Cycle N+1 (실제 흐름: N+k) : Data Refill Phase
    MEM->>LOGIC: i_mem_ack = 1 (작업 완료 및 데이터 준비)
    MEM->>LOGIC: i_mem_rdata (새로운 데이터 전달)
    LOGIC->>SRAM: MUX를 통해 캐시에 새 데이터 Refill
```
## SRAM
### Data Path Diagram

<img width="668" height="418" alt="스크린샷 2026-07-22 202528" src="https://github.com/user-attachments/assets/6e00f1cb-61d0-40db-90a1-cb5bf22138c2" />

sequenceDiagram
 ```mermaid

    graph LR
    subgraph Clock_N [N_Clock_Setup]
        WE["we = 1"] --> RegN["Setup 완료"]
        WA["wa = A1"] --> RegN
        WD["wd = D1"] --> RegN
    end

    subgraph Clock_N_plus_1 [N_plus_1_Clock_Update]
        Clk((clk posedge)) --> WriteReg["mem[wa] <= wd (N+1 클락 엣지 시점 반영)"]
        RegN --> WriteReg
    end

    subgraph Memory_Core [SRAM_Array]
        WriteReg --> MemArray["mem[DEPTH-1:0]"]
    end

    subgraph Clock_N_plus_2 [N_plus_1_Clock_Read]
        Clk2((clk posedge)) --> ReadReg["rd <= mem[ra]"]
        RE["re = 1"] --> ReadReg
        RA["ra = A2"] --> ReadReg
        MemArray --> ReadReg
    end

    subgraph Output_Stage [Output_Stage]
        ReadReg --> RD_Out["rd_out"]
    end

    style WriteReg fill:#f9f,stroke:#333,stroke-width:2px
    style ReadReg fill:#bbf,stroke:#333,stroke-width:2px
    style RD_Out fill:#bfb,stroke:#333,stroke-width:2px
```