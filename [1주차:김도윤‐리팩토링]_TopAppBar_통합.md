Compose의 장점 중 하나는 Component를 재사용 할 수 있다는 것이다.

## 문제 정의

프로젝트에서 공통으로 사용되고 있는 AppBar를 살펴보았는데 각 화면 별로 AppBar를 따로 생성해놔 재사용의 장점을 살리지 못하고 있었다.

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PortraitTopAppBar(
    navigateToBackScreen: () -> Unit,
    navigateToMyPage: () -> Unit,
) {
    TopAppBar(
        title = {
            Text(stringResource(R.string.app_name))
        },
        navigationIcon = {
            IconButton(onClick = { navigateToBackScreen() }) {
                Icon(
                    imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                    contentDescription = stringResource(R.string.my_page_arrow_back_icon_content_description)
                )
            }
        },
        actions = {
            MyPageNavigationIconButton(navigateToMyPage = navigateToMyPage)
        },
        colors = TopAppBarDefaults.topAppBarColors(
            containerColor = Color.Transparent,
        )
    )
}

@Composable
fun LandscapeTopAppBar(
    navigateToBackScreen: () -> Unit,
    navigateToMyPage: () -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(start = 30.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        IconButton(
            onClick = { navigateToBackScreen() },
        ) {
            Icon(
                imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                contentDescription = stringResource(R.string.top_bar_navigate_to_my_page)
            )
        }

        Text(
            text = stringResource(R.string.app_name),
            textAlign = TextAlign.Start,
        )
        Box {
            MyPageNavigationIconButton(navigateToMyPage = navigateToMyPage)
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HomeTopAppBar(
    navigateToMyPage: () -> Unit,
) {
    TopAppBar(
        title = {
            Text(stringResource(R.string.app_name))
        },
        actions = {
            MyPageNavigationIconButton(navigateToMyPage = navigateToMyPage)
        },
        colors = TopAppBarDefaults.topAppBarColors(
            containerColor = Color.Transparent,
        )
    )
}

@Composable
fun LandscapeHomeTopAppBar(onClick: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(start = 30.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(
            text = stringResource(R.string.app_name),
            textAlign = TextAlign.Start,
        )
        Box {
            MyPageNavigationIconButton(navigateToMyPage = onClick)
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MyPageTopAppBar(
    navigateToBackScreen: () -> Unit,
) {
    TopAppBar(
        title = {
            Text(stringResource(R.string.app_name))
        },
        navigationIcon = {
            IconButton(onClick = { navigateToBackScreen() }) {
                Icon(
                    imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                    contentDescription = stringResource(R.string.my_page_arrow_back_icon_content_description)
                )
            }
        },
        colors = TopAppBarDefaults.topAppBarColors(
            containerColor = Color.Transparent,
        )
    )
}

@Composable
fun LandscapeMyPageTopAppBar(
    navigateToBackScreen: () -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(start = 30.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Box {
            IconButton(
                onClick = { navigateToBackScreen() },
            ) {
                Icon(
                    imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                    contentDescription = stringResource(R.string.top_bar_navigate_to_my_page)
                )
            }
        }

        Text(
            text = stringResource(R.string.app_name),
            textAlign = TextAlign.Start,
        )
    }
}

@Composable
fun MyPageNavigationIconButton(navigateToMyPage: () -> Unit) {
    IconButton(onClick = { navigateToMyPage() }) {
        UserManager.getUserProfile()?.let { uri ->
            AsyncImage(
                model = uri,
                contentDescription = stringResource(R.string.top_bar_navigate_to_my_page),
                modifier = Modifier.fillMaxSize()
            )
        } ?: Icon(
            imageVector = Icons.Default.AccountCircle,
            contentDescription = stringResource(R.string.top_bar_navigate_to_my_page)
        )
    }
}
```

## 해결 과정

위와 같은 코드를 LandscapTopAppBar 와 PortraitTopAppBar 두 개의 함수로 통합을 목표로 진행하였다.

### 1. 공통으로 사용되는 코드 확인

PortraitTopAppBar의 경우

title과 color는 모든 곳에서 사용되고 있고, title은 Component에 따라 text가 달랐다.

navigationIcon과 action은 어디에선 전부 사용되고, 다른 곳에선 하나만 사용되고 있었다.

- title
    - title은 각 화면 Component에서 title을 넘겨주는 방법으로 인자를 받아 사용하도록 구현하였다.

```kotlin
fun NatureAlbumPortraitTopAppBar(
  title: String,
  ...
){
	TopAppBar(
        title = { Text(title) },
	...     
  )
}
```

### 2. Enum Class 활용

Navigation과 Action의 경우 상황에 따라 사용 유무가 달라지기 때문에 Enum Class로 조건을 추가해주었다.

```kotlin
enum class AppBarType {
    None, Navigation, Action, All
}
```

이후 인자로 전달 받은 타입을 확인하여 조건문으로 관리해주었다.

```kotlin
fun NatureAlbumPortraitTopAppBar(
  ...
  type: AppBarType,
  navigateToBackScreen: () -> Unit,
  navigateToMyPage: () -> Unit,
){
    TopAppBar(
        ...
	navigationIcon = {
            if (type == AppBarType.All || type == AppBarType.Navigation) {
                IconButton(onClick = { navigateToBackScreen() }) {
                    Icon(
                        imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                        contentDescription = stringResource(R.string.my_page_arrow_back_icon_content_description)
                    )
                }
            }
        },
        actions = {
            if (type == AppBarType.All || type == AppBarType.Action) {
                MyPageNavigationIconButton(navigateToMyPage)
            }
        }     
  )
}
```

위와 같은 방법으로 LandscapTopAppBar 또한 수정해주었다.

## 결과

```kotlin
enum class AppBarType {
    None, Navigation, Action, All
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun NatureAlbumPortraitTopAppBar(
    title: String,
    type: AppBarType,
    navigateToBackScreen: () -> Unit,
    navigateToMyPage: () -> Unit,
) {
    TopAppBar(
        title = { Text(title) },
        navigationIcon = {
            if (type == AppBarType.All || type == AppBarType.Navigation) {
                IconButton(onClick = { navigateToBackScreen() }) {
                    Icon(
                        imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                        contentDescription = stringResource(R.string.my_page_arrow_back_icon_content_description)
                    )
                }
            }
        },
        actions = {
            if (type == AppBarType.All || type == AppBarType.Action) {
                MyPageNavigationIconButton(navigateToMyPage)
            }
        },
        colors = TopAppBarDefaults.topAppBarColors(
            containerColor = Color.Transparent,
        )
    )
}

@Composable
fun NatureAlbumLandscapeTopAppBar(
    title: String,
    type: AppBarType,
    navigateToBackScreen: () -> Unit,
    navigateToMyPage: () -> Unit,
) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(start = 30.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        if (type == AppBarType.All || type == AppBarType.Navigation) {
            IconButton(
                onClick = { navigateToBackScreen() },
            ) {
                Icon(
                    imageVector = Icons.AutoMirrored.Filled.ArrowBack,
                    contentDescription = stringResource(R.string.top_bar_navigate_to_my_page)
                )
            }
        }

        Text(
            text = title,
            textAlign = TextAlign.Start,
        )

        if (type == AppBarType.All || type == AppBarType.Action) {
            Box {
                MyPageNavigationIconButton(navigateToMyPage = navigateToMyPage)
            }
        }
    }
}

@Composable
private fun MyPageNavigationIconButton(navigateToMyPage: () -> Unit) {
    IconButton(onClick = { navigateToMyPage() }) {
        UserManager.getUserProfile()?.let { uri ->
            AsyncImage(
                model = uri,
                contentDescription = stringResource(R.string.top_bar_navigate_to_my_page),
                modifier = Modifier.fillMaxSize()
            )
        } ?: Icon(
            imageVector = Icons.Default.AccountCircle,
            contentDescription = stringResource(R.string.top_bar_navigate_to_my_page)
        )
    }
}

```