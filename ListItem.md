![ListItem](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/ListItem.gif)

## 📕 Description
This is structurally similar to the [Material3 ListItem component](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary#ListItem(kotlin.Function0,androidx.compose.ui.Modifier,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,androidx.compose.material3.ListItemColors,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp)). This component layout has been carefully tweaked to be stylish, flexible and more in-line with Material3 spacing, color and sizes.

<br>

## ⚡ Implementation
```Kotlin
@Composable
fun PixelyListItem(
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    headlineTextString: String,
    largeHeadline: Boolean = true,
    maxHeadlineLines: Int = 1,
    supportingTextString: String? = null,
    maxSupportingLines: Int = 0,
    leadingContent: @Composable (() -> Unit)? = null,
    trailingContent: @Composable (() -> Unit)? = null,
    colors: PixelyListItemColors = PixelyListItemDefaults.colors()
)
```
<br>

## ⚙️ Information
This component has been designed to be fully flexible, perfect for different use cases. As of [release 2.0.0](https://github.com/alessiocameroni/pixely-components/releases/tag/2.0.0) the component has been fully rewritten.
- Depending on the ListItem content, it's height and content arrangement will be adjusted accordingly.
  - The component height when using the Headline Text alone of `60.dp`. The content arrangement is vertically aligned.
  - Using the supporting text too (or allowing more than Headline Text lines) the component height is set to `80.dp`. The content arrangement will be top aligned.
- The root component is a `surface` which can be adjusted through the `modifier` parameter.
- It supports an enabled and disabled state, set by the `enabled` parameter value.
- As of [release 2.0.0](https://github.com/alessiocameroni/pixely-components/releases/tag/2.0.0) it is now possible to choose the amount of maximum lines allowed to the component's text through their respective `maxHeadlineLines` and `maxSupportingLines` parameters. 
  - `maxHeadlineLines` default value is set to `1`.
  - `maxSupportingLines` default value is set to `0`, meaning that the text by default won't hava a maximum amount of lines. Other values different than `0` will be set as maximum amount of lines.
- There are two variations of headline text, which can be set through `largeHeadline`. When `true`, the headline text uses the `MaterialTheme.typography.titleLarge` at `20.sp` size. On the other hand, when set to `false`, the style is set to `MaterialTheme.typography.titleMedium` at `14.sp` size.
- The component allows a `leadingUnit` and a `trailingUnit`. Both can be used at the same time.
  - Both of the Units have a maximum height of `60.dp`, a minimum width of `52.dp` and a maximum width of `110.dp` to avoid any risks of content being too cluttered.
- As of [release 2.0.0](https://github.com/alessiocameroni/pixely-components/releases/tag/2.0.0) colors can be adjusted by modifiying the defualt tokens.

<br>

## 🖱️ Make it clickable
To make the component clickable, just add in the Modifier parameter `Modifier.clickable{}`.
This component has been created with the modifier `clickable{}` in mind. This allows the component to be clicked in order to navigate on a new screen, call a popup, enable a switch and more.

<br>

## 📱 Example
![ListItemExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/ListItemExample.png)