![SupportInfoText](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/SupportInfoText.png)

## 📕 Description
This component allows to write a paragraph, meant to give information about a specific action or purpose in the screen. This is often used in Android's Settings as different actions need complementary information.

<br>

## ⚡ Implementation
```Kotlin
@Composable
fun PixelySupportInfoText(
    modifier: Modifier = Modifier,
    stringText: String,
    painterInfoIcon: Painter? = null,
    descriptionInfoIcon: String? = null,
    colors: PixelySupportInfoTextColors = PixelySupportInfoTextDefaults.colors()
)
```

<br>

## ⚙️ Information
- The root component is a `surface` which can be adjusted through the `modifier` parameter.
- As of [release 1.2.0](https://github.com/alessiocameroni/pixely-components/releases/tag/1.2.0) you can now add an icon to this component. Following Android's guidelines, it is necessary to specify a description string to the image - this can be done by adding given string in the `descriptionInfoIcon` parameter. Using an icon isn't mandatory to use this component.
- As of [https://github.com/alessiocameroni/pixely-components/releases/tag/2.0.0](version 2.0.0) colors can be adjusted by modifiying the defualt tokens.

<br>

## 📱 Example
![SupportInfoTextExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/SupportInfoTextExample.png)