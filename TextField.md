![TextField](https://github.com/alessiocameroni/pixely-components/blob/master/github/TextField.png)

# Description
This component is a normal TextField without decorations or borders. This component is meant to be included with other components such as a `TopAppBar`.

## Implementation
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
The `stringText` parameter can contain a simple string, or, if needed, can contain a `saveable` of a `mutableStateOf`.

## Example
![TextFieldExample](https://github.com/alessiocameroni/pixely-components/blob/master/github/Examples/TextFieldExample.png)