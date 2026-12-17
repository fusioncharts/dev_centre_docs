---
title: FusionCharts Change Log Documentation Guide Today
description: 'FusionCharts changelog: Detailed release notes covering new features, bug fixes and enhancements across every version of FusionCharts for your dashboard.'
heading: Version 4.3.x
---

<h2 class="sub-heading">Version 4.3.0</h2>

<p class="release-date">22nd December, 2026</p>

<h4> New Features</h4>

- FusionCharts 4.3.0 introduces two new themes, **nova-light** and **nova-dark**, for all chart types, FusionTime and maps. Apply them with `theme: 'nova-light'` or `theme: 'nova-dark'`.
  - Use the new `colorScheme` chart attribute to switch between light and dark. Set `theme: 'nova'` with `colorScheme: 'light'` or `colorScheme: 'dark'`, or call `chart.setChartAttribute('colorScheme', 'dark')` on a rendered chart. Both Nova theme files must be loaded to switch.
- Added tooltip styling attributes for all charts:
  - **Padding:** `toolTipPaddingX` and `toolTipPaddingY`. `toolTipPadding` now accepts 2 to 4 values in CSS order.
  - **Shadow:** `toolTipShadowColor`, `toolTipShadowAlpha`, `toolTipShadowBlur`, `toolTipShadowXOffset` and `toolTipShadowYOffset`.
  - **Text:** font size and weight for the tooltip title, label and value (for example, `toolTipTitleFontSize` and `toolTipValueFontWeight`), plus `toolTipLabelColor` and `toolTipValueColor`.
- FusionCharts 4.3.0 adds hover and crossline attributes:
  - `plotHoverBrightness` brightens a hovered plot by a percentage, like CSS `brightness()`. It works on Column, Bar, Pie, Doughnut, Funnel, Pyramid, Heatmap, Multi-level Pie, Radial Bar, Treemap, Sunburst, Waterfall, Box and Whisker, Pareto, Bubble, Cylinder and Thermometer charts, as well as maps.
  - `crossLineIn3D` and `crossLineInRealtime` show the crossline on 3D and real-time charts.
- Added legend layout attributes:
  - `legendItemGap`, `legendItemFlow`, `legendIconTextGap` and `legendRowAlignment`. `legendItemGap` also works in FusionTime.
  - `legendItemBgAlpha` for Box and Whisker charts.
- Added numeric font weights (100 to 900) to `captionFontWeight`, `subCaptionFontWeight`, `axisNameFontWeight`, `labelFontWeight`, `legendItemFontWeight` and `legendCaptionFontWeight`.
- Added no-data message attributes: `dataEmptyMessageFontBold` and `dataEmptyMessageShowBackground` style the message, and `dataEmptyMessageOnEmptySeries` shows it when every series is empty.
- FusionCharts 4.3.0 introduces new color and fill attributes:
  - **Waterfall 2D:** `sumColor` and `sumHoverColor` set the color of the sum column and its hover color.
  - **Candlestick:** `vPlotFillColor`, `vPlotFillAlpha`, `wickAlpha` and `wickColorSource`.
  - **Treemap and Sunburst:** `usePaletteForChildren` applies palette colors to child nodes.
  - **Radial Bar:** `cyclePaletteColors` cycles through the palette colors.
  - **Sparkline:** `highLowBracketColor`.
  - **LED gauges (HLED and VLED):** `ledUnlitColor`, `ledUnlitAlpha` and `ledGapColor` style unlit segments and gaps.
- FusionCharts 4.3.0 adds style and border attributes:
  - **Gauges (Cylinder, Thermometer, HLED and VLED):** `useFlatGaugeFill` gives gauges a flat look.
  - **3D charts:** `canvasBaseFlat` makes the canvas base flat.
  - **Doughnut:** `doughnutHoleBorderThickness`, `doughnutHoleBorderColor` and `doughnutHoleBorderAlpha` style the hole border.
- This release adds label and tooltip attributes:
  - **Doughnut:** `centerLabelLeadMacros` adds the `$leadPercent`, `$leadValue` and `$leadLabel` macros to the center label, and `showCenterLabel3D` shows the center label on Doughnut 3D charts.
  - **Dual y-axis charts:** `trendValuesOutsideLabels` keeps trend values clear of the axis labels.
  - **ErrorBar 2D:** `showErrorBarToolTip` shows tooltips for error bars.
- FusionCharts 4.3.0 added toolbar, scroll bar and checkbox attributes:
  - **Toolbar (all charts):** `toolbarColorsInAllStates`, `toolbarButtonHoverBorderColor`, `toolbarSymbolHoverColor` and `toolbarDisabledAlpha`.
  - **Scroll bar (scroll charts):** `scrollTrackColor`, `scrollThumbColor`, `scrollTrackBorderColor` and `scrollThumbBorderColor`.
  - **Multi-axis line:** `checkBoxBgColor`, `checkBoxBorderColor`, `checkBoxCheckColor`, `checkBoxBorderThickness` and `checkBoxRadius` style the axis checkboxes.
 
 - FusionTime: added style options for the chart and its parts:
  - `borderRadius`, `xAxis.style.line` and `yAxis[].titleMaxLines`.
  - Navigator: `navigator.window.style` 'mask-outside', `navigator.plotConfig`, `navigator.scrollbar.height` and `navigator.xAxis.style`.
  - Tooltip: tooltip.style.label, value, series, total-label, total-value and dimmed.
  - crossline.style 'vertical-band' and the range selector button-underline style.
  - Candlestick: bull-wick and bear-wick opacity, and plotConfig.candlestick.style.volume.fill for the volume colour.
  - A filter: 'brightness(N%)' in any style now works in every browser.

<h4>Improvements</h4>

- `borderRadius` now follows the CSS box model. The background and bgImage are rounded and clipped, with or without a border. Maps keep the earlier behaviour.
- Marimekko: showPlotBorder: 2 draws borders between columns only, valuePadding also lifts the x-axis percent values, and valueBorderPadding accepts x,y. Set valuePadding: 0 to keep the percent values on the axis.
- FusionTime: tooltip.style.header now applies, so the fusion, candy, umber and gammel themes show their tooltip header style. A chart border is now drawn fully inside the chart.
- dataEmptyMessageFont, dataEmptyMessageFontSize and dataEmptyMessageColor now style the no-data message.
- When a theme sets messageLogColor, the real-time message log text takes the chart's base font colour.
- Type definitions now support theme names with a hyphen, such as nova-light. 

<h4>Fixes</h4>

- Resolved an issue where a theme value ending in an escaped "!important" was written as "!imporant" and dropped by the browser.
- Themes can now set the background of the FusionTime date range calendar.
- Resolved an issue where, with several themes on one chart, a theme value written as a function was lost to an earlier theme.
- Resolved an issue where a FusionTime chart without data markers failed to render with a theme that styles data markers.
- Resolved an issue where every map region took one colour when a theme supplied colour stops for a map without its own.
- Resolved errors on marimekko, stacked bar, stacked column, multi-axis, drag node and error scatter charts with an empty dataset or categories.
- Resolved an error on mouse move over a drag node chart with no data.
- Resolved a y: NaN console error in FusionTime while the date range popup is open. 
