# verilog code
## Interrupt Controller 설계 명세
```mermaid
flowchart LR
    REQ["interrupt_req"]
    MSB["MSB 계산"]

    REQ --> MSB

    subgraph FSM ["FSM (interrupt_active)"]
        direction LR
        S0["active = 0<br/>out_service = 0"]
        S1["active = 1<br/>out_service = req_MSB"]

        S0 -->|"ack == 0 (유지)"| S0
        S0 -->|"ack == 1 (반전)"| S1

        S1 -->|"ack == 0 (유지)"| S1
        S1 -->|"ack == 1 (반전)"| S0
    end

    REQ -->|"최초 1회 진입<br/>(1 cycle 후 active=1)"| S1
    MSB -->|"MSB 값 전달"| S1
```

### 동작 요약

| 조건 | interrupt_active | out_service |
|---|---|---|
| 첫 번째 interrupt_req 발생 후 사이클 | 1 | interrupt_req[MSB] |
| interrupt_active=1, ack=0 | 유지(1) | interrupt_req[MSB] |
| interrupt_active=1, ack=1 | 반전(0) | 0 |
| interrupt_active=0, ack=0 | 유지(0) | 0 |
| interrupt_active=0, ack=1 | 반전(1) | interrupt_req[MSB] |

## Interrupt Controller — data flow
```mermaid
flowchart LR
    classDef inputStyle fill:#1f2937,stroke:#4b5563,color:#fff;
    classDef combStyle fill:#1e3a8a,stroke:#3b82f6,color:#fff;
    classDef seqStyle fill:#065f46,stroke:#10b981,color:#fff;

    subgraph SEC1["[1. 입력 신호]"]
        REQ["i_interrupt_req<br/><b>(항상 지속 83)</b>"]:::inputStyle
    end

    subgraph SEC2["[2. 조합 논리 게이트]"]
        GATES["AND / NOT 게이트"]:::combStyle
        PENDING["pending_req (83 → 03)<br/><b>[N clk 마디 안에서 변함]</b>"]:::combStyle
        NOT_MASK["~serviced_mask<br/>(게이트 통과)"]:::combStyle
    end

    subgraph SEC3["[3. 플립플롭 (always 블록)]"]
        SVC["o_interrupt_service = 02<br/><b>[N+1 clk 엣지 갱신]</b>"]:::seqStyle
        ACT["o_interrupt_active = 1<br/><b>[N+1 clk 엣지 갱신]</b>"]:::seqStyle
        MASK["serviced_mask = 80<br/><b>[N clk 엣지 갱신]</b>"]:::seqStyle
    end

    REQ --> GATES
    GATES --> PENDING
    PENDING --> SVC
    PENDING --> ACT

    MASK -- "피드백 [N clk 엣지 갱신 (80)]" --> NOT_MASK
    NOT_MASK --> GATES
``````

```mermaid
sequenceDiagram
    autonumber
    participant DEV as 외부 장치 (i_interrupt_req)
    participant INT as 인터럽트 컨트롤러
    participant CPU as CPU

    Note over DEV, CPU: 1단계: 01번 인터럽트 최초 발생
    DEV->>INT: i_interrupt_req = 8'h01 (01번 요청)
    INT->>CPU: o_interrupt_service = 8'h01 (01번 서비스 시작)
    
    Note over DEV, CPU: 2단계: 01번 처리 도중 02번, 80번 추가 들어옴
    DEV->>INT: i_interrupt_req = 8'h83 (01 + 02 + 80 누적)
    Note over INT: 01번 처리 중이므로 락(Lock) 유지 중

    Note over DEV, CPU: 3단계: 01번 완료 및 ACK 수신
    CPU->>INT: i_interrupt_ack = 1 (01번 완료!)
    Note over INT: r_masking에 01번 저장 (마스킹 완료)<br/>남은 요청: 80번, 02번 중 우선순위 비교

    Note over DEV, CPU: 4단계: 우선순위 높은 80번 먼저 처리
    INT->>CPU: o_interrupt_service = 8'h80 (80번 서비스 시작)
    CPU->>INT: i_interrupt_ack = 1 (80번 완료!)
    Note over INT: r_masking에 80번 추가 저장<br/>남은 요청: 02번

    Note over DEV, CPU: 5단계: 마지막 남은 02번 처리
    INT->>CPU: o_interrupt_service = 8'h02 (02번 서비스 시작)
    CPU->>INT: i_interrupt_ack = 1 (02번 완료!)
    Note over INT: r_masking에 02번 추가 저장<br/>모든 요청 처리 완료 (Active = 0)
```
## Interrupt Controller — Priority MUX Chain (Cascaded)

이 로직은 `if - else if - else if` 구조라서 병렬 MUX가 아니라
**직렬(cascaded) 우선순위 MUX 체인**으로 합성된다.
뒤 MUX의 결과가 최종값으로 채택되려면 앞 MUX의 select 조건이 모두 거짓이어야 한다.

```mermaid
flowchart TD
    A["i_interrupt_ack\n(select)"] -->|1| MUX1["MUX 1\nout = 0"]
    A -->|0| MUX2

    B["o_interrupt_active\n(select)"] -->|1| MUX2["MUX 2\npriority_encoder(req)"]
    B -->|0| MUX3

    C["i_interrupt_req != 0\n(select)"] -->|1| MUX3["MUX 3\nactive<=1\npriority_encoder(req)"]
    C -->|0| HOLD["Hold\n(이전 값 유지)"]

    MUX1 --> OUT["최종 출력\no_interrupt_active\no_interrupt_service"]
    MUX2 --> OUT
    MUX3 --> OUT
    HOLD --> OUT
```
<img width="828" height="422" alt="image" src="https://github.com/user-attachments/assets/ce5dbd94-1ba8-40e0-bf30-2be8cee0ca19" />

### 왜 직렬인가
- `MUX 2`의 select(`o_interrupt_active`)는 **ack가 0일 때만** 최종 출력에 반영된다.
- `MUX 3`의 select(`req != 0`)는 **ack도 0이고 active도 0일 때만** 반영된다.
- 즉 뒤로 갈수록 앞 조건의 부정(`!ack`, `!ack && !active`)이 암묵적으로 누적된다.
- 이는 각 MUX의 출력이 다음 MUX의 입력 경로로 캐스케이드되는 구조이며,
  게이트 레벨에서 **priority mux chain**이라 부른다.

### 병렬 MUX와의 차이
| | 직렬 (if-else 체인) | 병렬 (case문) |
case(병렬)
case ({ack, active, start})   // 3비트를 한 번에 보고 즉시 결정
    ...
endcase
|---|---|---|
| select 조건 | 이전 조건에 종속(누적) | 서로 독립, 동시에 평가 |
| 최종값 확정 시점 | 앞 MUX부터 순차 확정 | 한 번의 select로 즉시 확정 |
| depth | 조건 개수만큼 증가 | 항상 1단 |




