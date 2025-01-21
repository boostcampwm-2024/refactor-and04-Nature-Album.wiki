# MapView 생명주기 관리 개선

## 1. 개요

프로젝트에서 `MapView`가 Compose 환경에서 제대로 생성 및 제거되고 있는지 확인하기 위해 로그를 추가하여 검토를 진행하였다. 다른 이벤트 같은 경우 전부 다 확인되었으나  `ON_DESTROY` 생명주기 이벤트가 호출되지 않아 우선은 `onDispose`에서 리소스들을 다 정리해주었었다. 결국 `ON_DESTROY`가 호출되지 않는 점이 의문으로 남았고 이를 확인하고자 다시 침착하게 살펴봤다.

---

## 2. 문제 발견

### 원래 코드

기존 코드에서는 `MapView`를 Compose의 `DisposableEffect`와 `LifecycleEventObserver`를 활용하여 생명주기를 관리하고 있었다.

```kotlin
DisposableEffect(lifecycleOwner) {
    val lifecycle = lifecycleOwner.lifecycle

    val observer = LifecycleEventObserver { _, event ->
        when (event) {
            Lifecycle.Event.ON_CREATE -> mapView.onCreate(null)
            Lifecycle.Event.ON_START -> mapView.onStart()
            Lifecycle.Event.ON_RESUME -> mapView.onResume()
            Lifecycle.Event.ON_PAUSE -> mapView.onPause()
            Lifecycle.Event.ON_STOP -> mapView.onStop()
            Lifecycle.Event.ON_DESTROY -> mapView.onDestroy()
            else -> {}
        }
    }

    lifecycle.addObserver(observer)

    onDispose {
        lifecycle.removeObserver(observer)
        clusterManagers.forEach { it.clear() }
        mapView.onDestroy()
    }
}

```

### 문제

- `ON_DESTROY`의 로그를 출력하고자 했을 때 출력되지 않았다. 이것으로 `ON_DESTROY`가 제대로 호출되는지 의문점이 생겼다.
- 이로 인해 `ON_DESTROY` 이벤트에서 `mapView` 리소스를 제대로 해제하지 못했다.

### 임시 해결

- 그래서 `onDispose`에서 `mapView`와 다른 리소스들을 해제하는 방향으로 해결했었다.

---

## 3. 원인 분석

### 1. `lifecycleOwner`는 `NavBackStackEntry`

![image](https://github.com/user-attachments/assets/880597a8-395c-4390-8e2f-1efd83fddfcf)

`lifecycleOwner`가 `NavBackStackEntry`라는 사실을 확인하였다. 따라서 생명주기 이벤트(`ON_CREATE`, `ON_DESTROY` 등)는 `NavBackStackEntry`의 생명주기를 따른다. `NavBackStackEntry`는 현재 `MapScreen`인 화면이다. 그래서 Navigation 백스택 관리 등의 문제일까 생각하며 여러 시도를 해봤으나 전혀 잘못 생각하고 시도한 것이었다. 2번을 보자.

### 2. `lifecycle.removeObserver`의 영향

코드를 계속 검토하고 navigation을 살피다가 onDispose에서 `lifecycle.removeObserver`를 호출하고 있는 것을 발견했다.  `onDispose`에서는 `DisposableEffect`에 선언한 리소스를 정리해줘야 한다고 안드로이드 공식 문서에 적혀있다. 그래서 자연스럽게 `onDispose`에서 `lifecycle.removeObserver`를 했는데 이것이 문제였다. lifecycle.removeObserver가 제거되는 onDispose가 먼저 수행되어 이벤트 감지를 못하는 것 같아 해당 부분을 주석처리하고 이벤트 감지를 확인해보았다. onDispose에서 리스너 제거를 안하면 onDispose가 먼저 수행되고 이벤트를 감지해 ON_DESTROY가 수행된다는 것을 로그로 확인할 수 있었다. 

그래서 onDispose가 composable 제거될 때 먼저 수행되고 이후 NavBackStackEntry가 제거되는 것이라, onDispose에서 lifecycle.removeObserver를 하면서 `ON_DESTROY` 이벤트를 감지하지 못하게 되었던 것이다.

![image](https://github.com/user-attachments/assets/837572cc-545f-4705-b306-1cc7bd00811f)

- **순서 확인**:
    - `Composable`이 제거되면서 `onDispose` 호출.
    - 이후 `NavBackStackEntry`의 생명주기가 `ON_DESTROY`로 변경.

### 3. 로그를 통해 확인한 흐름

- `DisposableEffect`의 `onDispose`는 `NavBackStackEntry`의 `ON_DESTROY`보다 먼저 호출된다.
- `onDispose`에서 `lifecycle.removeObserver`를 호출한 경우, 이후 이벤트(`ON_DESTROY`)를 감지하지 못한다.

### 4. 앱 백그라운드 종료 시 확인된 추가 상황

### **상황:**

- `MapScreen`에서 앱을 백그라운드에 둔 뒤 종료했을 때, `ON_DESTROY`가 먼저 호출되고 이후 `onDispose`가 호출되는 상황이 발견되었다.

![image](https://github.com/user-attachments/assets/c4e7180a-36b0-4e06-b9ee-da63a522c1ce)

### 분석:

1. **`NavBackStackEntry`의 생명주기 우선**:
    - 앱이 백그라운드로 종료될 때, `NavBackStackEntry`의 생명주기 이벤트(`ON_DESTROY`)가 먼저 발생한다. 이는 Navigation 시스템이 모든 BackStackEntry를 먼저 제거하는 동작 때문이다.
2. **Compose `DisposableEffect`의 지연된 호출**:
    - `onDispose`는 Compose의 `DisposableEffect`가 정리될 때 호출된다.
    - 이는 `Composable`이 정리되는 시점과 관련되며, 시스템의 BackStackEntry와는 독립적인 동작이다.
3. **이벤트 순서의 차이**:
    - 일반적인 화면 전환: `onDispose` → `ON_DESTROY`
    - 앱 종료: `ON_DESTROY` → `onDispose`
    - 이는 시스템과 Compose의 생명주기 처리 방식 차이로 발생하는 현상이다.

---

## 4. 개선 방향

### 1) `ON_DESTROY`와 `onDispose`의 역할 분리

- **`ON_DESTROY`**:
    - `MapView`와 관련된 리소스는 `NavBackStackEntry`의 생명주기(`ON_DESTROY`)에 맞추어 정리하도록 한다.
    - 여기에는 `MapView`와 밀접히 연결된 객체(`ClusterManager` 등)를 포함한다.
    - 이렇게 하면 Navigation 시스템과 생명주기가 동기화되고, 코드 일관성을 유지할 수 있다.
- **`onDispose`**:
    - `Composable` 제거 시점에서 필요한 최소한의 작업만 수행한다.
    - 이는 Compose의 생명주기와 Navigation 생명주기의 차이를 고려한 방식이다.

### 2) `NavBackStackEntry`와의 생명주기 동기화

- `NavBackStackEntry`의 `ON_DESTROY`와 동기화하여 `MapView`를 관리한다.
- 이는 초기 설계 의도와 일치하며, Navigation과 Compose 간의 생명주기 충돌을 방지한다.
- 모든 리소스를 동일한 생명주기(`ON_DESTROY`)에서 관리하면 코드의 통일성을 유지할 수 있다.

### 3) 향후 확장성 고려

- 현재의 `MapScreen` 동작은 매번 새로 생성/제거되지만, 백스택을 관리하거나 상태를 복원하는 요구사항이 생길 수 있다.
- `NavBackStackEntry` 생명주기를 기준으로 리소스를 정리하면, 이러한 변경이 발생해도 코드 수정이 최소화된다.
- 따라서, `MapView`와 관련된 리소스는 `ON_DESTROY`에서 관리하는 것이 장기적으로 유지보수와 확장에 유리하다.

### 4) 개선된 코드 진행

### 💥 `LifecycleEventObserver`에서 `this` 참조 문제 해결

```kotlin
DisposableEffect(lifecycleOwner) {
...
            Lifecycle.Event.ON_DESTROY -> {
                clusterManagers.forEach { it.clear() }
                mapView.onDestroy()
                lifecycle.removeObserver(this) 
            ...
```

기존 코드에서 위처럼 `lifecycle.removeObserver(this)`를 사용하려 했을 때, **`this`가 `LifecycleEventObserver`의 인스턴스가 아니라 외부 클래스(`MapScreen`)를 참조**하여 컴파일 에러가 발생했다. 익명 클래스를 사용하면 **`this`가 익명 클래스의 인스턴스를 가리키므로** `lifecycle.removeObserver(this)`를 안전하게 호출할 수 있다.

```kotlin
DisposableEffect(lifecycleOwner) {
    val lifecycle = lifecycleOwner.lifecycle

    // 익명 클래스 생성
    val observer = object : LifecycleEventObserver {
        override fun onStateChanged(source: LifecycleOwner, event: Lifecycle.Event) {
            when (event) {
                Lifecycle.Event.ON_CREATE -> mapView.onCreate(null)
                Lifecycle.Event.ON_START -> mapView.onStart()
                Lifecycle.Event.ON_RESUME -> mapView.onResume()
                Lifecycle.Event.ON_PAUSE -> mapView.onPause()
                Lifecycle.Event.ON_STOP -> mapView.onStop()
                Lifecycle.Event.ON_DESTROY -> {
                    clusterManagers.forEach { it.clear() }
                    mapView.onDestroy()
                    lifecycle.removeObserver(this) // this가 익명 클래스 객체를 가리킴
                }
                else -> {}
            }
        }
    }

    lifecycle.addObserver(observer)

    onDispose {
        // Composable과 관련된 리소스 정리만 수행
        Log.d("MapScreen", "DisposableEffect disposed")
    }
}

```

![image](https://github.com/user-attachments/assets/66628033-deb6-4b23-9275-49f83bdc89d5)

### 참고: `object`와 싱글톤에 대한 이해

### 익명 클래스와 싱글톤의 차이

- `object`는 Kotlin에서 싱글톤 패턴을 생성하는 키워드로 사용되지만, `object : Interface` 형식으로 사용되면 **익명 클래스**를 생성한다고 한다.
- 익명 클래스는 호출할 때마다 새로운 객체를 생성하며, **싱글톤**이 아니다.
- 아래의 링크 참고
    
    https://kotlinlang.org/docs/object-declarations.html#data-objects
    

---

## 5. 결론

### 1. 문제 원인

- `onDispose`에서 `lifecycle.removeObserver`를 호출하여 이후 생명주기 이벤트(`ON_DESTROY`)를 감지하지 못했다.
- 익명 클래스를 사용하지 않아 `this` 참조가 외부 객체를 가리키는 문제가 발생했다.

### 2. 해결 방안

- MapView 관련 리소스 해제를 `ON_DESTROY`에서 처리하도록 하고, `lifecycle.removeObserver` 도 이곳에서 진행하도록 개선하였다.
- `DisposableEffect`의 `onDispose`는 Observer 제거를 수행하지 않고, 로그 정리나 추가적인 composable 관련 리소스 정리가 필요하면 이곳에서 진행하면 된다.

### 3. 코드 일관성과 유지보수성

- 모든 리소스를 생명주기(`ON_DESTROY`)에 따라 정리함으로써, 코드 통일성과 유지보수성을 높였다.
- 향후 백스택 재사용이나 상태 복원이 필요한 요구사항이 발생하더라도, 리소스 관리 로직을 크게 수정할 필요가 없다.

### 4. 향후 확장성

- 현재 `MapScreen`은 매번 새로 생성/제거되므로 백스택 재사용 로직이 필요하지 않다. 향후 요구사항에 따라 백스택 재사용을 도입할 경우에도 코드 수정이 용이하다.

결론적으로, `ON_DESTROY`에서는 `MapView`와 관련된 리소스를 정리하고, `onDispose`에서는 `Composable` 관련 리소스를 정리하는 방식이 현재 요구사항과 장기적인 유지보수성 측면에서 가장 적합하다.