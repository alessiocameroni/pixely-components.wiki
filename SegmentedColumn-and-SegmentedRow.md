![SegmentedColumnAndSegmentedRow](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Components/SegmentedColumnAndSegmentedRow.png)

## 📕 Description
These components paired togheter allow to build a segmented list, where the column uses `MaterialTheme.shapes.extraLarge` and the row uses `MaterialTheme.shapes.extraSmall` for corners and `MaterialTheme.colorScheme.surfaceColorAtElevation(2.dp)` as surface color. Heavily insipired by the segmented list found in the Google app while searching.

<br>

## ⚡ Implementation
>**Column implementation**
>```Kotlin
>@Composable
>fun PixelySegmentedColumn(
>    modifier: Modifier = Modifier,
>    colors: PixelySegmentedColumnColors = PixelySegmentedColumnDefaults.colors(),
>    content: @Composable ColumnScope.() -> Unit,
>) {
>```

>**Row implementation**
>```Kotlin
>@Composable
>fun PixelySegmentedRow(
>    modifier: Modifier = Modifier,
>    colors: PixelySegmentedRowColors = PixelySegmentedRowDefaults.colors(),
>    content: @Composable RowScope.() -> Unit
>) {
>```

<br>

## 📱 Example
![SegmentedRowAndColumnExample](https://raw.githubusercontent.com/alessiocameroni/pixely-components/master/github/Examples/SegmentedRowAndColumnExample.png)