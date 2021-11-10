## Text
[Docs: Text in Compose](https://developer.android.com/jetpack/compose/text)
[Source code](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/material/material/src/commonMain/kotlin/androidx/compose/material/Text.kt)

```kotlin
Text(
    text = name,
    fontSize = 20.sp,
    fontFamily = FontFamily(Font(resId = R.font.roboto)),
    lineHeight = LINE_HEIGHT.sp,
    modifier = Modifier.verticalScroll(scroll)
)
```
## TextField
[Source code](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/material/material/src/commonMain/kotlin/androidx/compose/material/TextField.kt)

```kotlin
var value by remember { mutableStateOf("") }
val focusManager = LocalFocusManager.current // to hide keyboard

TextField(
   value = value,
   onValueChange = {value = it},
   label = {
       Text(stringResource(id = R.string.what_is_your_nickname))
   },
   singleLine = true,
   keyboardOptions = KeyboardOptions(imeAction = ImeAction.Done),
   keyboardActions = KeyboardActions(onDone = { focusManager.clearFocus() })
)
```

## Image

```kotlin
Image(
    painter = painterResource(id = android.R.drawable.btn_star_big_on),
    contentDescription = stringResource(R.string.yellow_star)
)
```

## Button

```kotlin
Button(onClick = {
    isVisible = !isVisible
}) {
    Text(stringResource(id = R.string.done))
}
```