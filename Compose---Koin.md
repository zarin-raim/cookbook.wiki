## Dependencies

[check version](https://insert-koin.io/docs/setup/v3#current-version)

build.gradle
```gradle
implementation "io.insert-koin:koin-android:$koin_version"
implementation "io.insert-koin:koin-androidx-compose:$koin_version"
```

## Koin module
di.appModule.kt
```kotlin
import com.zarinraim.androidtriviacompose.feature.GameViewModel
import org.koin.androidx.viewmodel.dsl.viewModel
import org.koin.dsl.module

val appModule = module {
    viewModel { GameViewModel() }
}
```

## Start Koin
AndroidTriviaApp.kt
```kotlin
import android.app.Application
import com.zarinraim.androidtriviacompose.di.appModule
import org.koin.android.ext.koin.androidContext
import org.koin.android.ext.koin.androidLogger
import org.koin.core.context.startKoin

class AndroidTriviaApp : Application() {
    override fun onCreate() {
        super.onCreate()

        startKoin {
            androidLogger()
            androidContext(this@AndroidTriviaApp)
            modules(appModule)
        }
    }
}
```

## Access ViewModel
```kotlin
import org.koin.androidx.compose.getViewModel

val viewModel = getViewModel<GameViewModel>()
```