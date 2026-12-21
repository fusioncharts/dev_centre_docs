---
title: FusionCharts Change Log Documentation Guide Today
description: 'FusionCharts changelog: Detailed release notes covering new features, bug fixes and enhancements across every version of FusionCharts for your dashboard.'
heading: Version 4.3.x
---

<h2 class="sub-heading">Version 4.3.0</h2>

<p class="release-date">22nd December, 2026</p>

<h4> New Features</h4>

- FusionCharts 4.3.0 introduces two new themes for all chart types, FusionTime and maps: **Nova Light** (`theme: 'nova-light'`) and **Nova Dark** (`theme: 'nova-dark'`).
  - New chart attribute `colorScheme` switches between light and dark. Set `theme: 'nova'` and `colorScheme: 'light'` or `'dark'`. Without `colorScheme`, `nova` uses `light`.
  - To switch a rendered chart, call `chart.setChartAttribute('colorScheme', 'dark')`. You do not need to recreate the chart. Load both Nova theme files to switch (`fusioncharts.theme.nova-light.js` and `fusioncharts.theme.nova-dark.js`).
- Added tooltip styling attributes for all charts:
  - **Padding:** `toolTipPaddingX` and `toolTipPaddingY`. `toolTipPadding` now accepts 2 to 4 values in CSS order.
  - **Shadow:** `toolTipShadowColor`, `toolTipShadowAlpha`, `toolTipShadowBlur`, `toolTipShadowXOffset`, and `toolTipShadowYOffset`.
  - **Text:** font size and weight for the tooltip title, label and value (for example, `toolTipTitleFontSize` and `toolTipValueFontWeight`), plus `toolTipLabelColor` and `toolTipValueColor`. Each chart adds one `<style>` element. With a Content Security Policy, the chart uses the nonce from the page's CSP `<meta>` tag, or the chart's `nonce` attribute.
- FusionCharts 4.3.0 adds hover and crossline attributes:
  - `plotHoverBrightness` sets the brightness of a hovered plot as a percentage, like CSS `brightness()`. For example, `108` shows the plot 8% brighter. It applies to plots without a hover color of their own. A hover color that you set still takes priority. It works on Column, Bar, Pie, Doughnut, Funnel, Pyramid, Heatmap, Multi-level Pie, Radial Bar, Treemap, Sunburst, Waterfall, Box and Whisker, Pareto, Bubble, Cylinder, and Thermometer charts, as well as in maps.
  - `crossLineIn3D` and `crossLineInRealtime` show the crossline on 3D and real-time charts. Use them with `drawCrossLine: 1`.
- Added legend layout attributes:
  - `legendItemGap`, `legendItemFlow`, `legendIconTextGap` and `legendRowAlignment`. `legendItemGap` also works in FusionTime.
  - `legendItemBgAlpha` for Box and Whisker charts.
- Added numeric font weights (100 to 900) for `captionFontWeight`, `subCaptionFontWeight`, `axisNameFontWeight`, `labelFontWeight`, `legendItemFontWeight` and `legendCaptionFontWeight`.
- Added no-data message attributes: `dataEmptyMessageFontBold` and `dataEmptyMessageShowBackground` style the message, and `dataEmptyMessageOnEmptySeries` shows it when every series is empty. `dataEmptyMessageOnEmptySeries` does not apply to charts with annotations or to **Drag Node** charts.
- FusionCharts 4.3.0 introduces the following new color and fill attributes:
  - **Waterfall 2D:** `sumColor` and `sumHoverColor` set the color of the sum column and its hover color.
  - **Candlestick:** `vPlotFillColor`, `vPlotFillAlpha`, `wickAlpha` and `wickColorSource` (volume plot, wicks).
  - **Treemap and Sunburst:** `usePaletteForChildren` applies palette colors to child nodes.
  - **Radial Bar:** `cyclePaletteColors` cycles through the palette colors.
  - **Sparkline:** `highLowBracketColor` (high and low brackets).
  - **LED gauges (HLED and VLED):** `ledUnlitColor`, `ledUnlitAlpha` and `ledGapColor` style unlit segments and gaps.
- FusionCharts 4.3.0 adds style and border attributes to the following charts:
  - **Gauges (Cylinder, Thermometer, HLED and VLED):** `useFlatGaugeFill` gives gauges a flat look.
  - **3D charts:** `canvasBaseFlat` draws the canvas base in one flat color, without shading.
  - **Doughnut:** `doughnutHoleBorderThickness`, `doughnutHoleBorderColor` and `doughnutHoleBorderAlpha` style the hole border.
- This release adds label and tooltip attributes to the following charts:
  - **Doughnut:** `centerLabelLeadMacros` adds the `$leadPercent`, `$leadValue` and `$leadLabel` macros to the center label, and `showCenterLabel3D` shows the center label on Doughnut 3D charts.
  - **Dual y-axis charts:** `trendValuesOutsideLabels` keeps trend values clear of the axis labels.
  - **ErrorBar 2D:** `showErrorBarToolTip` keeps the plot tooltips visible while the crossline is on.
- FusionCharts 4.3.0 added the following toolbar, scroll bar, and checkbox attributes:
  - **Toolbar (all charts):** `toolbarColorsInAllStates`, `toolbarButtonHoverBorderColor`, `toolbarSymbolHoverColor`, and `toolbarDisabledAlpha`.
  - **Scroll bar (scroll charts):** `scrollTrackColor`, `scrollThumbColor`, `scrollTrackBorderColor`, and `scrollThumbBorderColor`.
  - **Multi-axis line:** `checkBoxBgColor`, `checkBoxBorderColor`, `checkBoxCheckColor`, `checkBoxBorderThickness`, and `checkBoxRadius` style the axis checkboxes.
- FusionCharts 4.3.0 ships with **FusionTime 2.9.12**, which adds style options for time-series charts. See the [FusionTime release notes](https://www.fusioncharts.com/dev/fusiontime/release-notes).

> Note: All new attributes are optional, so existing charts keep working without changes. The Nova Light and Nova Dark themes require FusionCharts 4.3.0 or later.

<h4>Improvements</h4>

- Upgraded the bundled **DOMPurify** from **3.4.16** to **3.5.0**, which resolves security advisories reported against 3.4.16.
- `borderRadius` now follows the CSS box model. The background and background image are rounded and clipped, with or without a border. Maps keep the earlier behavior. For additional details, refer to the [Changed Behavior](https://www.fusioncharts.com/dev/upgrading/changed-behavior/) page.
- Improved Marimekko charts:
  - `showPlotBorder: 2` draws borders only between columns.
  - `valuePadding` now also lifts the x-axis percent values above the axis. Set `valuePadding: 0` to keep them on the axis.
  - `valueBorderPadding` now accepts separate x and y values (`x,y`).
- `dataEmptyMessageFont`, `dataEmptyMessageFontSize`, and `dataEmptyMessageColor` now style the no-data message.
- When a theme sets `messageLogColor`, the real-time message log text now uses the chart's base font color.
- Type definitions now support theme names that contain a hyphen, such as `nova-light`.

<h4>Fixes</h4>

- Fixed an issue where a theme value ending in an escaped `!important` was written as `!imporant` and ignored by the browser.
- Fixed an issue where, with several themes applied to one chart, a theme value defined as a function was overwritten by an earlier theme.
- Fixed an issue where all map regions showed the same color when a theme supplied color stops for a map that had none of its own.
- Fixed an issue where Marimekko, Stacked Bar, Stacked Column, Multi-axis, Drag Node and Error Scatter charts showed errors when given an empty dataset or empty categories.
- Fixed an issue where a Drag Node chart with no data showed an error when the mouse moved over it.
- Fixed an issue where the `onChangeCrossLine` event fired for a chart that was disposed right after the mouse left it.
