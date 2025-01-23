일시: 2025-01-23

참석자: 정유진, 노진환, 김도윤, 김정호

# 1️⃣ 우리 팀의 CS 리팩토링 목표

- 프로젝트의 전반적인 코드 이해 및 기술(Flow, 코루틴, 컴포즈 등) 이해 적용
    - Android 모의 면접을 병행하여 Android 기술 이해 및 이를 리팩토링에 적용
    - 동시에 CS를 학습하여 Android 기술의 연관성을 학습 및 리팩토링에 적용
- 저희 팀은 1, 2주차에는 공통 주제로 학습을 했기에 1주차에는 Compose와 관련된 모든 것을 학습하기로 했고, 2주차에는 코루틴과 Flow, OS를 학습하기로 했었습니다. 3주차에는 자율적으로 진행했습니다.

# 2️⃣ 프로젝트의 문제를 해결하기 위해 심화 학습한 CS 지식

### ⭐ 김도윤

데이터 동기화의 필요한 데이터를 추출하는 과정에서 탐색 속도가 이중 선형 탐색구조로 O(N²)의 시간 복잡도로 데이터가 많아질 수록 성능 저하가 우려되었다.

따라서 선형 탐색 알고리즘 중 하나인 BinarySearch에 대해 학습

BinarySearch는 정렬 된 리스트에서 탐색 범위를 절반씩 좁혀나가며 데이터를 탐색하는 방법이다.

초기 중간 값을 지정 후 탐색 데이터가 중간 값보다 작다면 중간 값을 End로 두고 중간 값을 다시 지정하여 탐색한다.

반대로 중간 값보다 크다면 중간 값을 Start로 두고 중간 값을 다시 지정하여 탐색하는 알고리즘이다.

이는 O(N)의 시간 복잡도를 갖는 선형 탐색보다 빠른 O(logN)의 시간복잡도를 갖는다

🔗 참고 링크 

- https://github.com/boostcampwm-2024/refactor-and04-Nature-Album/wiki/%5B2%EC%A3%BC%EC%B0%A8:%EA%B9%80%EB%8F%84%EC%9C%A4%E2%80%90%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%5D_%EB%8F%99%EA%B8%B0%ED%99%94_%EC%9E%91%EC%97%85_BinarySearch_%EB%8F%84%EC%9E%85

### ⭐ 김정호

Compose와 Coroutine 관련 CS 지식을 학습했습니다. 

Compose에서 불필요한 리컴포지션을 피하기 위해서는 컴포저블 함수의 매개변수 안정성이 중요하다는 것을 알게되었습니다.

🔗 참고 링크

- https://github.com/boostcampwm-2024/refactor-and04-Nature-Album/wiki/%5B1%EC%A3%BC%EC%B0%A8:%EA%B9%80%EC%A0%95%ED%98%B8%5D_Compose_Stability

Coroutine의 구조화와 관련하여 하위 코루틴에서 발생한 예외가 연결된 모든 코루틴에 전파가 된다는 것을 학습 했습니다.  코루틴 구조를 적절히 끊어주고 예외 전파를 막아야한다는 것을 알게되었습니다.

🔗 참고 링크

- https://github.com/boostcampwm-2024/refactor-and04-Nature-Album/wiki/%5B3%EC%A3%BC%EC%B0%A8:%EA%B9%80%EC%A0%95%ED%98%B8%5D_Firebase-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%82%AD%EC%A0%9C%EC%99%80-%EC%A0%80%EC%9E%A5-%EB%A1%9C%EC%A7%81%EC%97%90%EC%84%9C-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC-%EB%B0%8F-%EB%B3%91%EB%A0%AC-%EC%B2%98%EB%A6%AC-%EA%B0%9C%EC%84%A0

### ⭐ 노진환

기존 프로젝트를 진행하며 컴포저블에서 사용하는 상태를 제대로 이해하지 못하고 사용하고 있었기 때문에 컴포즈의 리컴포지션에 대해 학습했고, 비동기적인 데이터 흐름을 명확하게 하기위해 코루틴과 Flow를 학습했습니다.

같은 위치에서 함수를 호출할때, 모든 입력이 동일하다면 해당 컴포저블은 리컴포지션 되지 않는다는것과, 리컴포지션시 함수 내부에서 변수를 초기화하면 매번 초기화될 수 있기 때문에 저장이 필요한 데이터는 remember로 캐싱해 사용하는것에 대해 알게되었습니다.

하지만 remember로 컴포저블이 상태를 가지게 한다면 해당 컴포저블은 내부에서 상태를 관리하기 때문에 원하는 상태의 preview나 test에 어려움이 생길 수 있다.

이를 피하기 위해 컴포저블을 내부에서 상태를 관리하는지 여부에 따라 stateful과 stateless로 나누어 stateful에서 stateless로 상태의 값과 그 상태를 변화시키는 함수를 전달하는식으로 구성한다.

Flow는 cold stream이기 때문에 플로우 빌더에서 emit을 하더라도 데이터가 발행되지 않는다. flow 인스턴스에 collect를 호출하면 빌더 블럭이 실행되게 되고, collect에 전달한 함수가 빌더에서 emit을 할때 실행하는 함수로써 동작한다.

모든 종단 연산자들은 내부적으로 collect를 사용하고 있으며 중간연산자는 upstream flow를 collect 해서 emit하면 빌더로 구성되어 있다.

### ⭐ 정유진

📚 학습 배경

- 이번 리팩토링 기간 동안 Compose, 코루틴, Flow, 그리고 운영체제 관련 지식을 주로 학습하며 프로젝트에 쓰인 기술을 제대로 알아가고자 했습니다. 또한, 이를 통해 리팩토링 할 부분을 체크하고 리팩토링하고자 했습니다.

📖 학습한 것

- 1주차: Compose와 관련된 사항들
    - Compose의 UI 렌더링, Recomposition의 동작 원리, State 등 주요 개념들을 살폈습니다.
    - Compose는 UI 트리 구성 시 Slot Table을 활용하고, State 변경 시 해당 Composable만 Recomposition이 발생하는 동작 방식을 학습했습니다. Composable은 고유 key를 통해 변경된 부분만 다시 그리는 최적화를 수행하며, LazyColumn의 key 설정도 이에 해당함을 확인했습니다. 또한, rememberSaveable은 Configuration change 시 Bundle 값을 사용해 값을 복원한다는 점 등을 알게 되었습니다.
    
    🔗 참고 링크
    
    - https://github.com/boostcampwm-2024/refactor-and04-Nature-Album/wiki/%5B1%EC%A3%BC%EC%B0%A8:%EC%A0%95%EC%9C%A0%EC%A7%84%5D_Compose%EC%9D%98_%EB%AA%A8%EB%93%A0-%EA%B2%83
- 2주차: 코루틴과 Flow, OS
    - OS 중 주로 스레드와 함께 코루틴의 차이를 비교하는 시간을 가지고 Flow의 대표적인 3가지 종류(StateFlow, SharedFlow, Flow)와 CallbackFlow를 알아보는 시간을 가졌습니다.
    - 코루틴이 경량 스레드라고는 하는데 그러면 OS가 스케줄링 하는 것인지 늘 궁금했는데 Continuation 객체를 통해 메모리 상에서 스케줄링이 일어난다고 이해하게 되었습니다. 그리고 3가지 종류의 Flow의 차이점과 Firebase를 쓰면서 사용한 CallbackFlow는 어떻게 다른지 알 수 있었습니다.
    
    🔗 참고 링크
    
    - https://github.com/boostcampwm-2024/refactor-and04-Nature-Album/wiki/%5B2%EC%A3%BC%EC%B0%A8:%EC%A0%95%EC%9C%A0%EC%A7%84%5D_%EC%BD%94%EB%A3%A8%ED%8B%B4%EA%B3%BC_Flow_%EC%A0%95%EB%A6%AC%ED%95%98%EA%B8%B0
    

# 3️⃣ 학습한 CS 지식을 바탕으로 프로젝트를 개선 작업한 내용

### ⭐ 김도윤

- Kotlin의 BinarySearch는 정수형 리스트를 기반으로 구현되어 있어 현재 사용하는 객체를 기반으로 BinarySearch를 구현
- 기존의 이중 선형 탐색에서 선형 탐색 + 이진 탐색으로 O(N²)의 시간복잡도를 O(NlogN)으로 개선

### ⭐ 김정호

- @Imuutable 어노테이션을 활용해 불안정한 LocalDateTime 속성을 안정화했습니다.
매개변수로 전달되고 있던 불안정한 context를 제거하고 LocalContext.current를 사용했습니다
- 코루틴 예외 처리를 try-catch에서 supervisorScope와 CoroutineExceptionHalper로 교체했고,
async 함수의 await()를 try-catch로 감싸주면서 더욱 안전한 비동기 처리를 구현했습니다.

### ⭐ 노진환

- 없습니다.

### 정유진

- MapView, MapScreen, NavBackStackEntry 간의 생명주기 확인 및 ON_DESTORY가 로그로 출력되지 않았던 원인 파악 후 리소스 정리를 ON_DESTROY에 할 수 있게 함
- 지도 경계 계산 부분 **시간 복잡도 O(N²) → O(N) 최적화**
    
    

# 4️⃣ 3주간의 과정에서 배운 점과 느낀 점

### ⭐ 김도윤

- 안드로이드에서 CS를 기반으로 개선할 부분을 찾는 것이 매우 어려웠다.
- 그래서인지 CS보다는 안드로이드 위주로 깊게 공부하고 그 안에서 연관 된 CS를 학습하는 방식으로 3주를 보냈고, CS 관련 리팩도링 내용은 많이 없지만 지식의 깊이는 깊어진 것 같다.

### ⭐ 김정호

- 내 손으로 내 코드를 고칠 수 있다는 사실에 뿌듯하다. 이것이 내가 조금은 성장했다는 증거가 된 것 같다.

### ⭐ 노진환

- 기존 프로젝트를 진행하며 이론적인 부분들에 대해 깊이 찾아보지 않고 진행했었는데도 팀원들과의 피드백을 거치며 진행하다보니 생각보다 리팩토링할 부분이 적다는것을 확인했습니다. 집단지성의 힘!!
- 단순히 문서를 보고 정리하는것도 나쁜것은 아니지만, 실제로 코드를 뜯어보고 내부 동작이 어떻게 돌아가는지 이해하면서 배우는것도 많은것을 깨달았습니다.

### ⭐ 정유진

- 기존 프로젝트에서도 팀원들이 리팩토링을 하면서 진행하기도 했고, 이미 훌륭한 팀원들이 짜놓은 코드라 잘못 쓰거나 그런 부분들을 발견하지는 못했다. 대신 그래도 학습한 것을 기반으로 팀원들의 코드가 잘 동작하고 있는 코드라는 것을 알 수 있었다.
- 코드를 보는 시야가 넓어짐을 확인할 수 있었다. 이제 전체 구조와 돌아가는 것이 좀 잘 보인다. 역시 아는 만큼 보인다! 그리고 전에는 설명까지는 못했었는데 이제는 조금은  말로 설명할 수 있게 되는 부분들이 있어서 뿌듯하다.