![ListItem](https://github.com/alessiocameroni/pixely-components/blob/master/github/ListItem.gif)

# Description
This is structurally similar to the [Material3 ListItem component](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary#ListItem(kotlin.Function0,androidx.compose.ui.Modifier,kotlin.Function0,kotlin.Function0,kotlin.Function0,kotlin.Function0,androidx.compose.material3.ListItemColors,androidx.compose.ui.unit.Dp,androidx.compose.ui.unit.Dp)).
This component layout has been tweaked so that it fits Material You overall style, with more spaced out elements.

## Implementation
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

## How to use
This component is flexible, allowing different types of layout depending on it's purpose in your app. Depending on the parameters filled, the component will adjust the layout accordingly.

### Make it clickable
To make the component clickable, just add in the Modifier parameter `Modifier.clickable{}`.
This component has been created with the modifier `clickable{}` in mind. This allows the component to be clicked in order to navigate on a new screen, call a popup, enable a switch and more.

## Example
![ListItemExample](https://github.com/alessiocameroni/pixely-components/blob/master/github/Examples/ListItemExample.png)