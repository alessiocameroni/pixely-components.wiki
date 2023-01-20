![TextField](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/TextField.png)

## 📕 Description
This component is a normal TextField without decorations or borders. This component is meant to be included with other components such as a `TopAppBar`.

<br>

## ⚡ Implementation
```Kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun PixelyTextField (
    stringText: String,
    stringPlaceHolder: String,
    clearTrailingIcon: Painter,
    descriptionTrailingIcon: String,
    onSearch: (KeyboardActionScope.() -> Unit)?
)
```

<br>

## ⚙️ Information
- The `stringText` parameter can contain a simple string, or, if needed, can contain a `saveable` of a `mutableStateOf`.

<br>

## 📱 Example
![TextFieldExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/TextFieldExample.png)