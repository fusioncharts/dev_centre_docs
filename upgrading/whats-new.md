---
title: What's New in FusionCharts? Latest Features & Updates
description: This section discusses the new features introduced in the latest version.
heading: What's New
---

This section is for users using the previous version of FusionCharts in their application. Here, we'll talk about the new features introduced in v4.3.x.

## New Modern Themes

Two new themes give charts a clean, modern look: **Modern Light** and **Modern Dark**.

The themes apply new colors, typography, and styles to all chart components. To use them, set `theme: 'nova-light'` (**Modern Light**) or `theme: 'nova-dark'` (**Modern Dark**).

Include each theme file after `fusioncharts.js`, as for other themes:

```html
<script type="text/javascript" src="js/fusioncharts.js"></script>
<script type="text/javascript" src="js/themes/fusioncharts.theme.nova-light.js"></script>
<script type="text/javascript" src="js/themes/fusioncharts.theme.nova-dark.js"></script>
```

The new chart attribute `colorScheme` switches between light and dark. Set `theme: 'nova'` and `colorScheme: 'light'` or `'dark'`. Without `colorScheme`, `nova` uses Modern Light. To switch a rendered chart, call `chart.setChartAttribute('colorScheme', 'dark')`. You do not need to create the chart again. To switch, include both Nova theme files.

> Note: The Modern Light and Modern Dark themes will be available across FusionCharts, FusionTime, and maps. They need FusionCharts 4.3.0 or later.

## New `plotHoverBrightness` Attribute

FusionCharts version 4.3.0 introduces the `plotHoverBrightness` attribute, which brightens chart plots when you hover over values. Set the brightness in percent, as CSS `brightness()` does. For example, `plotHoverBrightness: '108'` makes the hovered plot 8% brighter. A hover color that you set wins.

Charts: column, bar, pie, doughnut, funnel, pyramid, heatmap, multi-level pie, radial bar, treemap, sunburst, waterfall, box and whisker, pareto, bubble, cylinder, thermometer, and maps.

For all new attributes in this release, see the [Changelog](https://www.fusioncharts.com/dev/upgrading/change-log/).
