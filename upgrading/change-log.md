---
title: FusionCharts Change Log Documentation Guide Today
description: 'FusionCharts changelog: Detailed release notes covering new features, bug fixes and enhancements across every version of FusionCharts for your dashboard.'
heading: Version 4.3.x
---

<h2 class="sub-heading">Version 4.3.0</h2>

<p class="release-date">22nd December, 2026</p>

<h4> New Features</h4>

- FusionCharts 4.3.0 introduces two new themes, **nova-light** and **nova-dark**, for all chart types, FusionTime, and maps. Apply them with theme: 'nova-light' or theme: 'nova-dark'.
  - Switch between light and dark with the new chart attribute `colorScheme`. Set theme: 'nova' and colorScheme: 'light' or 'dark', or call `chart.setChartAttribute`('colorScheme', 'dark') to switch a rendered chart. Load both **Nova** theme files to switch.
- Added tooltip styling attributes for all FusionCharts charts:
  - `toolTipPaddingX` and `toolTipPaddingY`, and `toolTipPadding` now accept 2 to 4 values in CSS order.
  - `toolTipShadowColor`, `toolTipShadowAlpha`, `toolTipShadowBlur`, `toolTipShadowXOffset` and `toolTipShadowYOffset`.
  - Font size and weight for the tooltip title, label and value (for example, `toolTipTitleFontSize`, `toolTipValueFontWeight`), plus `toolTipLabelColor` and `toolTipValueColor`.
-   Added `plotHoverBrightness` to brighten a hovered plot by a percent, as CSS brightness() does. It works on column, bar, pie, doughnut, funnel, pyramid, heatmap, multi-level pie, radial bar, treemap, sunburst, waterfall, box and whisker, pareto, bubble, maps, cylinder and thermometer charts.
-   Added legend layout attributes: `legendItemGap`, `legendItemFlow`, `legendIconTextGap`, `legendRowAlignment` and `legendItemBgAlpha` (Box and Whisker charts). `legendItemGap` also works in FusionTime.
-   Added numeric font weights (100 to 900) to `captionFontWeight`, `subCaptionFontWeight`, `axisNameFontWeight`, `labelFontWeight`, `legendItemFontWeight` and `legendCaptionFontWeight` attributes.
-   Added a flat look for Gauges with `useFlatGaugeFill` on **Cylinder**, **Thermometer**, **HLed** and **VLed** charts, with `ledUnlitColor`, `ledUnlitAlpha` and `ledGapColor` for LEDs.
-   Added `doughnutHoleBorderThickness`, `doughnutHoleBorderColor` and `doughnutHoleBorderAlpha` for Doughnut charts. `centerLabelLeadMacros` adds `$leadPercent`, `$leadValue` and `$leadLabel` to the centre label, and `showCenterLabel3D` shows it on **Doughnut3d**.
-   Added `crossLineIn3D` and `crossLineInRealtime` to show the Crossline on 3D and Real-time charts.
-   Added `dataEmptyMessageFontBold`, `dataEmptyMessageShowBackground` and `dataEmptyMessageOnEmptySeries` to style the no-data message and show it when every series is empty.
-   Added the following colour attributes:
  -   `usePaletteForChildren` (Treemap, Sunburst charts) and `cyclePaletteColors` (Radial bar charts).
  -   `sumColor` and `sumHoverColor` (Waterfall2d).
  -   `vPlotFillColor`, `vPlotFillAlpha`, `wickAlpha` and `wickColorSource` (Candlestick chart).
  -   `canvasBaseFlat` (3D charts) and `highLowBracketColor` (Sparkline chart).
  -   `checkBoxBgColor`, `checkBoxBorderColor`, `checkBoxCheckColor`, `checkBoxBorderThickness` and `checkBoxRadius` (Multiaxisline chart).
  -   `toolbarColorsInAllStates`, `toolbarButtonHoverBorderColor`, `toolbarSymbolHoverColor` and `toolbarDisabledAlpha`.
  -   `scrollTrackColor`, `scrollThumbColor`, `scrollTrackBorderColor` and `scrollThumbBorderColor`.
- Added `trendValuesOutsideLabels` to keep trend values clear of the axis labels on dual y-axis charts, and `showErrorBarToolTip` for ErrorBar2d charts.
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
