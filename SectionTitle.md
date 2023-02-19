![SectionTitle](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/SectionTitle.png)

## 📕 Description
This component allows you to add a little title in your screen. This is often used in Android's Settings as some sections are addressed through a simple short title.

<br>

## ⚡ Implementation
```Kotlin
@Composable
fun PixelySectionTitle(
    modifier: Modifier = Modifier,
    stringTitle: String,
    colors: PixelySectionTitleColors = PixelySectionTitleDefaults.colors()
)
```

<br>

## ⚙️ Information
- The root component is a `surface` which can be adjusted through the `modifier` parameter.
- As of [version 2.0.0](https://github.com/alessiocameroni/pixely-components/releases/tag/2.0.0) colors can be adjusted by modifiying the defualt tokens.

<br>

## 📱 Example
![SectionTitleExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/SectionTitleExample.png)