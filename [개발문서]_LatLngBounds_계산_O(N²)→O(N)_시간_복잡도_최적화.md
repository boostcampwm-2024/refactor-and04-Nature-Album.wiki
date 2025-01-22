# 💡문제 해결 과정 기록

## 🔍 리팩토링 계기

CS 리팩토링을 진행하기 위해 `MapScreen`의 코드를 확인하고 있었다. 주된 목적은 지도 관련 로직의 시간 복잡도를 줄여 UI가 더 빠르게 렌더링되도록 하고, 사용자가 지도를 사용할 때 발생할 수 있는 지연을 최소화하여 사용자 경험을 증진시키는 것이었다. 

분석 중, 다음과 같은 코드를 발견했다:

```kotlin
LaunchedEffect(photosByUid.value) {
        clusterManagers.forEachIndexed { index, cluster ->
            cluster.setPhotoItems(
                photosByUid.value.keys.elementAtOrNull(index) ?: "",
                photosByUid.value.values.elementAtOrNull(index) ?: emptyList()
            )
        }

        pick.value = null
        bottomSheetPhotos.value = emptyList()

        val totalPhotos = photosByUid.value.values.flatten()
        if (totalPhotos.isNotEmpty()) {
            val bound = LatLngBounds.Builder().apply {
                photosByUid.value.values.forEach { photoItems ->
                    photoItems.forEach { photoItem ->
                        include(photoItem.position)
                    }
                }
            }.build()
            mapView.getMapAsync { naverMap ->
                naverMap.moveCamera(
                    CameraUpdate.fitBounds(bound, 300).animate(CameraAnimation.Easing, 500)
                )
            }
        }
    }
```

분석 결과 이 코드는 Naver Maps API를 사용하여 사진 데이터를 지도에 표시하며, 선택된 사진들의 클러스터링 영역을 포함하는 뷰포트를 설정하는 데 사용된다. 그러나, `forEach가 중첩되어 있어 O(N²)`의 시간 복잡도를 가지는 비효율적인 구조였다.

## 🧐 코드 분석 및 동작 확인

### ⭐ 위 코드는 다음과 같은 과정을 수행한다:

1. **`clusterManagers` 초기화**:
    - 클러스터 매니저에 사진 데이터를 설정한다.
2. **`pick`과 `bottomSheetPhotos` 초기화**:
    - 사진 선택 정보를 초기화한다.
3. **지도 경계 계산**:
    - `LatLngBounds.Builder`를 사용하여 모든 사진의 위치를 포함하는 경계를 계산한다.
4. **지도 이동**:
    - 계산된 경계를 기반으로 카메라 뷰포트를 업데이트한다.
    

### ⭐ 코드에서 사용되는 `지도 경계 영역(LatLngBounds)`은 다음을 의미한다:

- **LatLngBounds란?**
    - 지도에서 특정 영역을 정의하는 클래스다. 두 개의 좌표(남서쪽과 북동쪽)를 사용해 영역을 지정하며, 이 영역 안의 모든 좌표를 포함하도록 설정한다.
- **목적**:
    - 사진 데이터의 위치를 기준으로 지도의 뷰포트를 조정하여, 사용자가 모든 사진을 한눈에 볼 수 있도록 한다.
- **작동 방식**:
    1. 사진 데이터의 위치(`position`)를 추출.
    2. 위치 데이터 중 최소/최댓값을 계산하여 경계 생성.
    3. `LatLngBounds`를 기반으로 지도 카메라를 업데이트.

이 로직은 특히 사용자가 친구를 선택했을 때, 선택한 친구의 사진이 찍힌 모든 장소를 한눈에 볼 수 있도록 지도 뷰포트를 자동으로 조정하는 데 사용된다. 이를 통해 사용자 경험이 크게 향상된다.

### ⭐ `photoItems`의 구조는 다음과 같다:

```kotlin
data class PhotoItem(
    val uri: String,
    val position: LatLng,
    val label: LabelItem,
    val time: LocalDateTime
)

data class LabelItem(
    val name: String,
    val color: String
)
```

이를 통해 사용자가 친구를 선택했을 때 해당 사진들의 클러스터링 영역을 포함하는 지도를 보여주는 기능을 제공한다.

### ⭐ 아래 영상의 동작을 구현하는 로직인 것이다.


https://github.com/user-attachments/assets/f0edd153-3814-4078-9b0d-fd0957e783c1




## 🔎 **문제점 발견**

코드에서 **지도 경계 계산** 부분의 비효율성을 발견했다. 다음과 같은 문제가 있었다:

- **비효율적인 중첩 루프**:
    - `photosByUid.value.values`는 `List<List<PhotoItem>>` 형태로, 두 번의 `forEach`를 사용하여 중첩된 리스트를 순회하고 있었다.
    - `시간 복잡도가 O(N²)로` 비효율적이었다.
- **`flatten` 중복**:
    - `totalPhotos`로 이미 `flatten`된 리스트를 생성했음에도, 이후 코드에서는 이를 사용하지 않고 다시 중첩 루프를 돌고 있었다.

## 😀 **리팩토링 접근**

**flatten된 리스트**(`totalPhotos`)를 활용하여 `시간 복잡도를 O(N)`으로 줄이는 방안을 도출했다. 이를 통해 중첩 루프를 제거하고 단일 리스트를 순회하도록 개선했다.

리팩토링된 코드는 다음과 같다:

```kotlin
 LaunchedEffect(photosByUid.value) {
        clusterManagers.forEachIndexed { index, cluster ->
            cluster.setPhotoItems(
                photosByUid.value.keys.elementAtOrNull(index) ?: "",
                photosByUid.value.values.elementAtOrNull(index) ?: emptyList()
            )
        }

        pick.value = null
        bottomSheetPhotos.value = emptyList()

        val totalPhotos = photosByUid.value.values.flatten()
        if (totalPhotos.isNotEmpty()) {
            val bound = LatLngBounds.Builder().apply {
                totalPhotos.forEach { photoItem ->
                    include(photoItem.position)
                }
            }.build()
            mapView.getMapAsync { naverMap ->
                naverMap.moveCamera(
                    CameraUpdate.fitBounds(bound, 300).animate(CameraAnimation.Easing, 500)
                )
            }
        }
    }
```

## ⌛ 성능 테스트

리팩토링 전후 성능 차이를 확인하기 위해 Unit Test를 작성했다. 테스트는 다음과 같은 조건에서 수행되었다:

- 대한민국 위경도 데이터를 기반으로 테스트.
- 기존 방식: 중첩 루프(`forEach` 2번) - `O(N²)`
- 리팩토링 방식: 단일 리스트(`forEach` 1번) - `O(N)`

테스트는 각 데이터셋에 대해 5번 반복하여 평균 시간을 측정했다.

### ⭐ **테스트 결과**:

![image](https://github.com/user-attachments/assets/76258d6d-ac56-47dd-b4fd-c632ed53c9ad)

### ⭐ **성능 향상 비율 계산 공식:**

![image](https://github.com/user-attachments/assets/69155cbb-b922-40b6-89e9-2cb5844b247b)

### ⭐ **위의 식으로 성능 향상 비율 계산 결과:**

| **사진 개수** | **기존 방식 평균 시간 (ms)** | **리팩토링 방식 평균 시간 (ms)** | **성능 향상 비율 (%)** |
| --- | --- | --- | --- |
| 1,000 | 0 | 0 | **0 (측정 불가)** |
| 5,000 | 1 | 0 | 100.0 |
| 10,000 | 1 | 0 | 100.0 |
| 50,000 | 3 | 2 | 33.3 |
| 100,000 | 5 | 3 | 40.0 |
| 200,000 | 11 | 7 | 36.4 |
| 400,000 | 27 | 16 | 40.7 |
| 500,000 | 33 | 17 | 48.5 |

### ⭐ **테스트 해석 및 결론**

- 5,000~10,000개 사진: 리팩토링 방식이 기존 방식보다 100% 더 효율적으로 나타남
- 50,000~500,000개 사진: 평균적으로 약 33~49% 성능 향상을 기록함
- 특히, **500,000개 사진**의 경우:
    - 기존 방식: 33ms
    - 리팩토링 방식: 17ms
    - 약 **48.5%의 성능 향상**을 보이며, 대규모 데이터에서 리팩토링 효과가 극대화됨을 확인했다.
    - 현재는 데이터 규모가 작지만 정말 엄청나게 많은 데이터를 다룰 경우 이러한 최적화 작업이 필요함을 알 수 있는 테스트였다.

### ⭐ **사용자 경험에 미치는 영향 : 만약 우리 앱이 대규모 데이터를 다뤘다면?**

- 대규모 데이터 환경에서도 지도의 뷰포트를 빠르게 업데이트할 수 있어, 사용자가 실시간으로 지도를 탐색할 때 더욱 부드럽고 원활한 경험을 제공했을 것이다.
- 비록 작은 성능 차이라도, 지도와 같은 UI 요소에서는 **1ms의 차이도 중요한 체감 요소**가 될 수 있으므로 최적화 작업이 필요한 것이다.
- 실시간성과 반응성이 중요한 환경에서 지금 수행한 시간 복잡도를 줄이는 리팩토링은 사용자 경험에 긍정적인 영향을 미칠 것이다.

## ✅ **결론**

### ⭐ 리팩토링을 통해 시간 복잡도를 O(N²)에서 O(N)으로 줄이는 데 성공했다.

- 지도 경계 영역(LatLngBounds) 계산 로직의 시간 복잡도를 O(N²)에서 O(N)으로 최적화
- 기존의 비효율적인 중첩 루프를 제거하고, 이미 생성된 `flatten` 리스트를 활용하여 단일 루프 기반의 계산으로 개선

### ⭐ 이번 리팩토링은 다음과 같은 이점을 제공한다:

- 대규모 데이터 처리 시 성능 저하를 방지.
- 코드 가독성 및 유지보수성 향상.
- 실시간성 요구가 높은 UI 환경에서 사용자 경험 향상.

⭐ 의의

- 현재 앱에서는 대규모 이미지를 처리할 일이 드물다. 하지만 이미지 데이터가 증가하거나 더 큰 데이터를 처리해야 할 경우, 이번 최적화는 중요한 성능 개선으로 작용할 것이다. 특히, 지도의 뷰포트를 실시간으로 업데이트하는 UI와 같은 환경에서는 이러한 최적화가 사용자 경험에 직접적인 영향을 미칠 수 있다. 사용자에게 1ms의 차이도 중요한 체감 요소가 될 수 있다는 점에서 이번 리팩토링의 의의를 찾을 수 있다.

## 💗 배운 점

- 이번 리팩토링 작업은 알고리즘의 시간 복잡도와 데이터 처리 방식이 실질적인 성능에 얼마나 큰 영향을 미치는지 직접 체감하게 해주었다.
- 현재 앱의 데이터는 상대적으로 적지만, 대규모 데이터를 처리하는 환경에서는 최적화된 알고리즘과 효율적인 데이터 처리 방식이 필수적임을 깨달았다.
- 이를 통해 왜 최적화를 해야 하고, 알고리즘을 알아야 하는지에 대한 실질적인 이해를 높일 수 있었다.
- 특히, 테스트를 통해 성능 차이를 확인하고 개선 사항을 입증하는 과정은 데이터 중심의 문제 해결 방법론을 학습하는 데 중요한 계기가 되었다.