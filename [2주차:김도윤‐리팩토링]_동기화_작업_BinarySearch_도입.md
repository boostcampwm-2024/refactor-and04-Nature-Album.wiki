## 문제 정의

동기화 작업 시 기존에는 다음과 같이 구현하였다.

```kotlin
val labels = albumRepository.getLabelsToList(uid).getOrThrow()
val allLocalLabels = roomRepository.getSyncCheckAlbums()

val duplicationLabels = allLocalLabels.filter { label ->
    labels.any { firebaseLabel ->
        isUnSyncLabel(label, firebaseLabel)
    }
}

val unSynchronizedLabelsToServer = allLocalLabels.filter { label ->
    labels.none { firebaseLabel ->
        firebaseLabel.labelName == label.labelName
    }
}

val unSynchronizedLabelsToLocal = labels.filter { label ->
    allLocalLabels.none { localLabel ->
        localLabel.labelName == label.labelName
    }
}
```

1. 로컬과 서버의 데이터를 모두 불러와서
2. 두 데이터를 비교 및 탐색하여
3. 중복과 각자 없는 데이터들을 모아 각 DB로 전송

위의 경우에는 Filter와 none 확장 함수를 사용했는데 내부 코드를 보면 다음과 같다.

- Filter
    
    ```kotlin
    public inline fun <T> Iterable<T>.filter(predicate: (T) -> Boolean): List<T> {
        return filterTo(ArrayList<T>(), predicate)
    }

    public inline fun <T, C : MutableCollection<in T>> Iterable<T>.filterTo(destination: C, predicate: (T) -> Boolean): C {
        for (element in this) if (predicate(element)) destination.add(element)
        return destination
    }
    ```
    
- none
    
    ```kotlin
    public inline fun <T> Iterable<T>.none(predicate: (T) -> Boolean): Boolean {
        if (this is Collection && isEmpty()) return true
        for (element in this) if (predicate(element)) return false
        return true
    }
    ```
    

두 확장 함수 모두 for문으로 전체를 탐색하며, none/any의 경우 탐색 도중 특정 조건이 만족하면 return 하는 방법으로 구현되어 있다.

filter의 경우 O(N) 시간 복잡도를 갖고, none/any의 경우에도 최악의 경우 O(N)의 시간 복잡도를 갖는다.

추가로 filter 내에서 none/any를 사용하기 때문에 O(N^2)의 시간복잡도를 갖게 되고 데이터 양에 따라 시간이 급격히 증가할 것을 예고한다.

## 아이디어

알고리즘에는 이진 탐색(Bianry Search)이 있다.

이진 탐색은 선형 데이터 구조에서 특정 데이터를 찾는 방법으로, 데이터를 정렬 시킨 후 반으로 나눠가며 탐색하는 알고리즘으로 시간복잡도는 O(logN)이 소요된다.

Kotlin에도 BinarySearch가 구현되어 있지만 정수 타입 기반으로 작성되어 있기 때문에 객체 내부의 문자열 데이터를 기준으로 검색 가능하도록 따로 구현해야 한다.

## 해결

탐색에 필요한 데이터 타입은 다음과 같다.
`SyncAlbumsDto`, `SyncPhotoDetailsDto`, `FirebasePhotoInfoResponse` 

타입이 모두 다르기 때문에 하나의 함수에서 해당 타입들에 따라 탐색 조건을 설정할 수 있게 구현해야 했다.

### 1. Sealed class

하나의 sealed class를 생성

```kotlin
sealed class Sync
```

이를 위 세 개의 데이터 타입에 상속 시켜주었다.

```kotlin
data class SyncAlbumsDto(...): Sync()
data class SyncPhotoDetailsDto(...): Sync()
data class FirebasePhotoInfoResponse (...): Sync()
```

이렇게 상속시켜주면 다음과 같이 사용할 수 있다.

```kotlin
fun List<Sync>.bianrySearch()
```

### 2. BianrySearch 구현

이를 바탕으로 구현한 binarySearch는 아래와 같다.

```kotlin
fun List<Sync>.binarySearch(
    fromIndex: Int = 0,
    toIndex: Int = size,
    target: String
): Boolean {
    rangeCheck(size, fromIndex, toIndex)

    var low = fromIndex
    var high = toIndex - 1

    while (low <= high) {
        val mid = (low + high).ushr(1)
        // 데이터 타입에 따른 midValue
        val midVal = when (val midSync = get(mid)) {
            is SyncAlbumsDto -> {
                midSync.labelName
            }

            is SyncPhotoDetailsDto -> {
                midSync.fileName
            }

            is FirebasePhotoInfoResponse -> {
                midSync.fileName
            }
        }
        val cmp = if (target == midVal) 0 else if (target > midVal) -1 else 1

        if (cmp < 0)
            low = mid + 1
        else if (cmp > 0)
            high = mid - 1
        else
            return true
    }
    return false
}

private fun rangeCheck(size: Int, fromIndex: Int, toIndex: Int) {
    when {
        fromIndex > toIndex -> throw IllegalArgumentException("fromIndex ($fromIndex) is greater than toIndex ($toIndex).")
        fromIndex < 0 -> throw IndexOutOfBoundsException("fromIndex ($fromIndex) is less than zero.")
        toIndex > size -> throw IndexOutOfBoundsException("toIndex ($toIndex) is greater than size ($size).")
    }
}

```

### 3. 적용

```kotlin
labels.forEach { firebaseLabel ->
    if (
        !allLocalLabels.sortedBy { it.labelName }.binarySearch(target = firebaseLabel.labelName)
    ) {
        val labelId = roomRepository.getIdByName(firebaseLabel.labelName)
        if (labelId == null) {
            launch {
                fileNameToLabelUid[firebaseLabel.labelName] =
                    insertLabelToLocal(firebaseLabel) to firebaseLabel.fileName
            }
        }
    }
}
```

- 기존 Filter 대신 ForEach로 탐색하며 기존의 none/any 대신 BinarySearch로 탐색에 성공했다면 각 DB에 적용시켜주는 방법으로 변경

---

## 결과

사실 이 방법이 효과적이려면 데이터가 많아야 한다. 

그러나 현 시점에서는 데이터 양이 많지 않아 이전과 별반 차이가 없다.