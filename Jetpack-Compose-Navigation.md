[Codelab](https://developer.android.com/codelabs/jetpack-compose-navigation#2)

## Add the Navigation dependency

build.gradle(Module: .app)
```gradle
dependencies {
  implementation "androidx.navigation:navigation-compose:$navigation_version"
  // other dependencies
}
```

## Set up NavController
MainActivity.kt
```kotlin
import androidx.navigation.NavHostController
import androidx.navigation.compose.rememberNavController

class MainActivity : ComponentActivity() {

    private lateinit var navController: NavHostController

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            AndroidTriviaComposeTheme {
                navController = rememberNavController()
                SetupNavGraph(navController = navController)
            }
        }
    }
}
```

## Create class to store available screens
Screen.kt
```kotlin
sealed class Screen(val route: String) {
    object Title : Screen(route = "title_screen")
    object Game : Screen(route = "game_screen")
    object GameWon : Screen(route = "game_won_screen")
    object GameOver : Screen(route = "game_over_screen")
}
```

## Routes for Destinations

