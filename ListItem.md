![ListItem](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/ListItem.gif)

# Note
This page is a bit deprecated and it will get updated soon!

## 📕 Description
This is structurally similar to the [Material3 ListItem component](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary#ListItem(kotlin.Function0,androidx.compose.ui.Modifier,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,androidx.compose.material3.ListItemColors,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp)). This component layout has been tweaked so that it fits Material You overall style, with more spaced out elements.

<br>

## ⚡ Implementation
```Kotlin
@Composable
fun PixelyListItem(
    modifier: Modifier,
    stringHeadlineText: String,
    stringSupportingText: String? = null,
    leadingUnit: @Composable (() -> Unit?)? = null,
    trailingUnit: @Composable (() -> Unit?)? = null
)
```
<br>

## ⚙️ Information
As can be seen in the demo above, this component is fully flexible and allows it to be perfect for different types of uses.
- The component automatically fills the screen's width.
- This component allows a `leadingUnit` and `trailingUnit` no matter the configuration.
- When using the Headline text alone, the component height instead of `80.dp`, is `60.dp`, as it doesn't require extra space for text, making the component more compact at the same time. 
- When using Supporting Text, the string will fill the available width of the component, wrapping text to unlimited amounts of lines while adjusting the height of the component.
- The `trailingUnit` is designed to support a wider range of components as it has a minimum width of `60.dp`: this allows, for example buttons, to be used in this component.

<br>

## 🖱️ Make it clickable
To make the component clickable, just add in the Modifier parameter `Modifier.clickable{}`.
This component has been created with the modifier `clickable{}` in mind. This allows the component to be clicked in order to navigate on a new screen, call a popup, enable a switch and more.

<br>

## 📱 Example
![ListItemExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/ListItemExample.png)