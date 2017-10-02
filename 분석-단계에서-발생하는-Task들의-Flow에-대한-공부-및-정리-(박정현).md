## 분석 단계에서 발생하는 Task들의 Flow에 대한 공부 및 정리 (작성중)

### Contributor
- 박정현

### 참고자료 
- 시분설 교재 및 필기자료

### 요약 정리
#### 1단계
SVD 작성(시나리오 기재) 
-> Use Case ( `Actor`, `Event`, `Name`, `Brief Description` ) (시스템의 쓰임새) -> `Use Case Diagram `
-> `Things` 식별 -> 객체와 그 속성 -> 객체 끼리의 관계 -> `Domain Class Diagram`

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
- bussiness event 식별 방법으로는, 특정 시나리오를 생각하고 순서를 나열 (Sequence of actions)해 보고 이 중에서 시스템에 영향을 주는 (affecting events) 이벤트를 추출하는 방법이 있다.
- 간혹 직접적으로 영향을 주지 않는 경우도 있는데, 이 경우 `Sequence of "transactions"로 .. (다시 정리!!@@@)
