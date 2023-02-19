![DropdownMenuTitle](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/DropDownMenuTitle.png)

## 📕 Description
This is a component to compensate the absence of a title in the DropDown Menu components. This serves as a title of a category, or a submenu for DropDown Menus.

<br>

## ⚡ Implementation
```Kotlin
@Composable
fun PixelyDropdownMenuTitle(
    modifier: Modifier = Modifier,
    stringTitle: String,
    colors: PixelyDropDownMenuTitleColors = PixelyDropDownMenuTitleDefaults.colors()
)
```

<br>

## ⚙️ Information
- The root component is a `surface` which can be adjusted through the `modifier` parameter.
- - As of [https://github.com/alessiocameroni/pixely-components/releases/tag/2.0.0](version 2.0.0) colors can be adjusted by modifiying the defualt tokens.

<br>

## 📱 Example
![DropDownMenuTitleExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/DropDownMenuTitleExample.png)