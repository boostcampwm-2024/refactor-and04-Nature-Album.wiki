# 학습 목표 : Stability 학습 후 프로젝트 리팩토링

[Stability 학습 내용](https://github.com/kim4152/Compose-Study/tree/main/stability)

----

## 리팩토링 과정

### 1. 불안정한 `LocalDateTime`의 안정화

`PhotoDetail` 클래스는 사진 정보를 담고 있으며, 그 중 `LocalDateTime` 타입의 `datetime` 속성이 불안정(unstable)하다는 문제가 있었다.

```kotlin
// app_debug-classes.txt
unstable class PhotoDetail {
  // ...
  unstable val datetime: LocalDateTime
}
```

이 클래스는 UI와 직접적인 연관된 객체로 안정성을 보장할 필요가 있었다. 또한 이 객체 내용이 절대 수정될 일이 없으므로 @Immutable 어노테이션을 추가했다.

```kotlin
@Immutable
data class PhotoDetail(
    // ...
)
```

### 2.  context 는 unstable 하다

context는 unstable인 것을 확인 후 매개변수로 넘겨주는 방법에서 `*LocalContext*.current` 을 사용해서 context를 갖게 끔 수정했다.

```kotlin
restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun AlbumFolderScreen(
  unstable context: Context
  // ...
}
```

### 3. 불안정한 코틀린 컬렉션

친구 요청이 왔을 때 알림을 띄워주는 함수인 MyPageAlarm은 매개변수로 List 타입을 받고있다.

코틀린의 컬렉션은 불변성이 보장되지 않아 불안정 처리가 되고있기 때문에 이 함수를 검토할 필요가 있어보인다.

하지만 UI 갱신이 많지 않은 화면에 있는 컴포즈 함수이기 때문에 현재 상태를 유지하는 것도 좋아보인다.

```kotlin
@Composable
fun MyPageAlarm(
    myAlarms: List<FirebaseFriendRequest>,
    acceptFriendRequest: (String) -> Unit,
    rejectFriendRequest: (String) -> Unit,
)
```