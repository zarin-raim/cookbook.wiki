## Save state

[Compose docs](https://developer.android.com/jetpack/compose/state#state-and-composition)

### Easy way for simple projects

`remember { mutableStateOf(default) }`

```kotlin
@Composable
fun DiceRoller() {
    val rolledDice = remember { mutableStateOf(1) }

    Box(
        modifier = Modifier.fillMaxSize()
    ) {
        Column(
            modifier = Modifier.align(Alignment.Center),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                text = rolledDice.value.toString(),
                fontSize = 30.sp
            )

            Button(onClick = {
                rolledDice.value = Random.nextInt(DICE_SIDES) + 1
            }) {
                Text(text = stringResource(id = R.string.roll))
            }
        }
    }
}
private const val DICE_SIDES = 6
```

***





