<aside>
📖

### **2주차 학습 주제**

- 코루틴의 모든 것
- Flow, StateFlow, SharedFlow, 코루틴, thread, Job 등
- OS
</aside>

---

2025-01-16-목-1시간

## 2주차 진행 순서

- 유진 > 도윤 > 정호 > 형준 > 진환
- 1인 10분씩 4:1 질문 답변

## 어땠는가?

- 좋았다
- Flow에 대한 질문이 많이 없어서 아쉬웠다.
- 이번주 공부 제대로 안해서 아는 것이 없어서 할말이없었다

---

# 실제 진행된 질문 리스트

1. 코루틴 빌더에 대해서 설명해 주실 수 있나요?
2. `runBlocking`, `launch`, `async`의 차이는 무엇인가요?
3. 코루틴과 스레드의 차이점은 무엇인가요?
4. `suspend` 함수는 왜 필요한가요?
5. `delay`와 `Thread.sleep`의 차이는 무엇인가요?
6. 코루틴의 예외 전파는 어떻게 동작하나요?
7. `suspendCoroutine`에 대해 설명해 주실 수 있나요?
8. 코루틴 컨텍스트의 `Dispatcher + Job` 연산의 의미는 무엇인가요?
9. `SupervisorJob`이 예외 전파를 막는 이유는 무엇인가요?
10. `StateFlow`, `SharedFlow`, `Flow`의 차이점은 무엇인가요?
11. `Mutex`와 `Semaphore`의 차이는 무엇인가요?
12. `Dispatchers.Main`과 `Dispatchers.Main.immediate`의 차이점은 무엇인가요?
13. `Mutex`에서 데드락이 발생할 수 있나요?
14. `withContext`의 동작 방식은 무엇인가요?
15. `GlobalScope`와 `CoroutineScope`의 차이는 무엇인가요?
16. `Flow`와 `StateFlow`의 차이점은 무엇인가요?
17. 코루틴 빌더 종류와 동작 차이를 설명해 주세요.
18. 코루틴 스코프와 스코프 빌더의 차이는 무엇인가요?
19. 코루틴에서 데드락을 방지하기 위한 방법은 무엇인가요?

---

# 진행 기록

※ 주의: 실제 진행 기록으로 틀린 답변이 있을 수 있습니다. 본 내용은 기록물임을 유의해주세요.

### 2025-01-16-목-코루틴Flow 모의 면접 기록

**진행 순서**: 정유진 > 김도윤 > 김정호 > 임형준 > 노진환

---

질문 - 답변 기록:

1. **질문:** 코루틴 빌더에 대해서 설명해 주실 수 있나요?
    - **답변:** 코루틴 빌더는 코루틴을 시작하기 위해 사용하는 함수들로, 대표적으로 launch, async 등이 있다. 또한 CoroutineScope, SupervisorScope 같은 스코프 빌더도 존재한다. 이 빌더 함수들을 통해 코루틴을 실행할 수 있다.
2. **질문:** runBlocking과 launch, async의 차이에 대해 설명해 주세요.
    1. **답변:** runBlocking은 블로킹 상태에서 동기적으로 흐름을 실행한다. launch는 Job을 반환하며 비동기적으로 작업을 실행하고, async는 Deferred 객체를 반환하며 결과값을 반환받아 사용할 수 있다. 실행만 하고 Job 상태만 확인하려면 launch를, 결과값을 받아야 한다면 async를 사용하여 await로 결과값을 받을 수 있다.
3. **질문:** 코루틴과 스레드의 차이를 간단하게 설명해 주세요.
    1. **답변:** 코루틴은 경량 스레드로, 스레드가 OS 레벨에서 스케줄링되는 반면, 코루틴은 애플리케이션 레벨에서 사용자가 정의한 흐름대로 스케줄링된다. 코루틴은 Continuation 객체를 통해 스케줄링을 결정한다는 점이 스레드와의 큰 차이점이다.
4. **질문:** suspend 함수가 왜 필요한가요?
    1. **답변:** suspend 함수는 코루틴에서 일시 중단 지점을 제공하기 위해 사용된다. 스레드를 블로킹하지 않고 일시 중단하며 다른 작업을 수행할 수 있도록 스케줄링한다. 이를 통해 효율적인 비동기 작업 처리가 가능하다.
5. **질문:** suspend 키워드만 붙이면 일시 중단이 가능한가요?
    1. **답변:** suspend 키워드는 일시 중단 지점을 제공하는 역할을 한다. suspend 함수는 중단 가능성을 가지며, 필요한 시점에 다른 작업을 수행하고 다시 작업을 재개할 수 있게 한다.
6. **질문:** delay와 Thread.sleep의 차이에 대해 설명해 주세요.
    1. **답변:** Thread.sleep은 해당 스레드 자체를 블로킹하여 대기 상태로 만들지만, delay는 스레드를 멈추지 않고 코루틴의 흐름을 잠시 지연시킨다. 이를 통해 같은 스레드에서 다른 작업이 수행될 수 있다.
7. **질문:** 코루틴 예외 처리에 대해 설명해 주실 수 있나요?
    1. **답변:** 코루틴은 동일한 스코프 내에서 예외가 발생하면 부모 코루틴으로 예외가 전파된다. SupervisorJob이나 SupervisorScope를 사용하면 예외가 상위로 전파되지 않고 독립적으로 처리할 수 있다. 또한 CoroutineExceptionHandler를 사용하여 예외를 처리할 수 있다.
8. **질문:** SupervisorJob을 사용하면 예외가 전파되지 않는 이유는 무엇인가요?
    1. **답변:** SupervisorJob은 childCancelled 함수를 override하여 항상 false를 반환한다. 이로 인해 부모에게 예외 상태가 전파되지 않고, 다른 자식 코루틴도 취소되지 않도록 동작한다.
9. **질문:** 일반적인 CoroutineScope에서 launch로 여러 자식을 생성했을 때, 예외가 발생하면 어떻게 되나요?
    1. **답변:** 기본적으로 하나의 자식에서 예외가 발생하면 부모로 전파되고, 부모가 취소되면서 다른 자식들도 취소된다. 이를 방지하려면 부모에 SupervisorJob을 설정하면 된다.
10. **질문:** 플로우의 동작 방식에 대해 설명해 주세요.
    1. **답변:** Flow는 발행자, 중간 연산자, 구독자로 구성된다. 구독자가 구독을 시작하는 시점에 발행 및 중간 연산이 실행된다. Flow는 Cold Stream으로, 구독하기 전까지는 데이터를 발행하지 않는다.
11. **질문:** Mutex와 Semaphore, 그리고 데드락에 대해 설명해 주세요.
    1. **답변:**
    - Mutex는 한 번에 하나의 스레드만 공유 자원에 접근하도록 제어한다.
    - Semaphore는 정해진 개수의 스레드가 동시에 자원에 접근할 수 있도록 제어한다.
    - 데드락은 두 개 이상의 스레드가 서로가 가진 자원을 기다리며 무한 대기 상태에 빠지는 상황이다.
12. **질문:** 데드락을 방지하거나 해결할 수 있는 방법은 무엇인가요?
    1. **답변:** 데드락을 방지하기 위해 자원 획득 순서를 고정하거나 타임아웃을 설정하여 무한 대기를 방지할 수 있다. 또한 뮤텍스와 같은 도구를 사용하여 자원을 안전하게 관리할 수 있다.
13. **질문:** withContext 함수는 무엇을 하나요?
    1. **답변:** withContext는 현재 컨텍스트를 변경하여 새로운 디스패처에서 작업을 수행할 수 있게 한다. 기존 코루틴을 재사용하며 새로운 코루틴을 생성하지 않는다.
14. **질문:** 뷰모델 스코프와 라이프사이클 스코프의 차이를 설명해 주세요.
    1. **답변:**
    - ViewModelScope는 ViewModel의 생명주기에 따라 동작하며, ViewModel이 제거되면 코루틴도 종료된다.
    - LifecycleScope는 LifecycleOwner의 생명주기에 따라 동작하며, Lifecycle이 종료되면 코루틴도 종료된다.
15. **질문:** 플로우, StateFlow, SharedFlow의 차이점을 설명해 주세요.
    1. **답변:**
    - Flow는 Cold Stream으로, 구독자가 구독을 시작해야 데이터 발행이 시작된다.
    - StateFlow와 SharedFlow는 Hot Stream으로, 구독자가 없어도 데이터를 발행한다.
    - StateFlow는 상태를 저장하고 구독자에게 최신 상태를 제공하며, SharedFlow는 여러 구독자에게 데이터를 브로드캐스트한다.

---

### **주요 키워드**

- **Coroutine Builders**: launch, async, runBlocking
- **Thread vs Coroutine**: OS-level, lightweight threads, memory usage
- **Suspend Functions**: delay, suspendCoroutine
- **Context & Dispatcher**: Dispatcher.Main, [Dispatcher.IO](http://dispatcher.io/), SupervisorJob
- **StateFlow vs SharedFlow**: Hot streams, cold streams, subscription differences
- **Concurrency Mechanisms**: Mutex, Semaphore, deadlock prevention

---

# 의문 사항 등

- Suberjob과 Job 혼용할 때
- 코루틴 Supervisor Job 관련
    
    ```kotlin
    fun main() = runBlocking {
        CoroutineScope(Dispatchers.Default).launch(SupervisorJob()) {
            launch {
                println("launch1")
                1/0
            }
            launch {
                println("launch2")
                delay(1000)
                println("launch3...")
            }
            delay(2000)
            println("launch3")
        }.join()
        println("joined")
        delay(3000)
    }
    ```
    
    위 코드의 실행 결과는??
    

---

# 학습 공유

- wiki 문서화 참고