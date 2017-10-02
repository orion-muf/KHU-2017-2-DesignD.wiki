## 분석 단계에서 발생하는 Task들의 Flow에 대한 공부 및 정리 (작성중)

### Contributor
- 박정현

### 참고자료 
- 시분설 교재 및 필기자료

### 요약 정리
#### 1단계
SVD 작성(시나리오 기재) 
- Use Case ( `Actor`, `Event`, `Name`, `Brief Description` ) (시스템의 쓰임새) -> `Use Case Diagram `
- `Things` 식별 -> 객체와 그 속성 -> 객체 끼리의 관계 -> `Domain Class Diagram`

#### 2단계 ( Develop )
Use Case => Fully developed use case description ( Flow of activities가 포함 ) -> Activity Diagram
```
Domain class Diagram + Activity Diagram => Sequence Diagram (+ State Diagram)
```

### 부록
#### Use Case 도출
- Use case 도출 단계에서 `User Goal`기법과 `Event Decompostion`기법 두가지가 있는데, 잠재적 사용자를 인터뷰하기 어렵기 떄문에 `Event Decomposition` 방법을 채택.
- 모든 business event 를 식별 ( 정보 시스템에게 반응을 요청하는, 즉 시스템에 영향을 미치는 event를 business event라고 한다.)
- 각 event를 Use Case로 도출
- Use Case는 `Actor`, `Event`, `Name`, `Brief Description` 으로 구성된다.
- event에는 `External Event`, `Temporal Event`, `State Event` 3가지가 있다.
- `External Event`는 `external agent(actor)에 의해 시스템 외부에서 발생하는 event이다. 예를 들면 고객이 제품을 환불하기 위해 환불금액을 지불해야 하는 상황이 있을 수 있다. External event는 "event"와 "Sequence of interactions"를 잘 구분해야 한다. 

- `Temporal Event`는 특정 시점에 발생하는 event이다. 주기적으로 관리자에게 리포트를 결산해주는 등의 이벤트가 해당된다. 외부에서의 특별한 개입없이 시스템이 자동으로 진행하는 것이 특징이다. 다시 말하면, actor의 요구 없이 시스템이 필요할 경우 정보를 생성하거나 결과를 만들어 낼 수 있어야 한다. 특정 시점에 어떤 처리가 필요할지 묻는 것으로 event를 찾기 시작한다. 다른 예를 들어보면 사용자가 구매 예약을 누르고 15일 안에 입금을 하지 않을 경우 구매에 대한 요청을 시스템이 사용자에게 하도록 하는 이벤트가 있다.

- `State Event`는 "시스템 내에서" 어떤 일이 발생 했을 때(상태가 발생) 특정 프로세스를 트리거 시키는 이벤트를 말한다. 그래서 이를 `Internal Event`라고도 부른다. 예를 들어, 물건이 0개가 되었을 경우, 판매자에게 재고 구매가 필요함을 알려주는 "Reorder point reached" 이벤트가 있을 수 있다.

- bussiness event 식별 방법으로는, 특정 이벤트를 생각하고 이를 위한 과정을 나열 해보는 방법과, 특정 시나리오를 생각하고(특정 사용자가 특정 행위를 하려고 할 때, 발생할 수 있는 모든 상황을 고려해서 나열해본다.) 순서를 나열 (Sequence of actions) 해보고 이 중에서 시스템에 영향을 주는 (affecting events) 이벤트를 추출하는 방법이 있다.

