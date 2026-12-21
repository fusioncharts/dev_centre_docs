---
title: What's New in FusionCharts? Latest Features & Updates
description: This section discusses the new features introduced in the latest version.
heading: What's New
---

This section is for users using the previous version of FusionCharts in their application. Here, we'll talk about the new features introduced in v4.3.0.

## New Nova Themes

This release introduces two new themes, `nova-light` and `nova-dark`. These themes provide a contemporary visual experience aligned with the current design trends.	  

The new themes consistently apply updated colors, typography, and visual styling across supported chart components. Users can choose either **Nova Light** or **Nova Dark** for an updated look and feel. Apply the new themes to your charts by using `nova-light` or `nova-dark`. 

The new chart attribute `colorScheme` switches between light and dark. Set `theme: 'nova'` and `colorScheme: 'light'` or `'dark'`. Without `colorScheme`, `nova` uses `light`. To switch a rendered chart, call `chart.setChartAttribute('colorScheme', 'dark')`. You do not need to recreate the chart. To switch, include both **Nova** theme files (`fusioncharts.theme.nova-light.js` and `fusioncharts.theme.nova-dark.js`).

Include each theme file after `fusioncharts.js`, as for other themes:

```html
<script type="text/javascript" src="js/fusioncharts.js"></script>
<script type="text/javascript" src="js/themes/fusioncharts.theme.nova-light.js"></script>
<script type="text/javascript" src="js/themes/fusioncharts.theme.nova-dark.js"></script>
```

> Note: The Nova Light and Nova Dark themes are available across FusionCharts, FusionTime, and maps. They need FusionCharts 4.3.0 or later.

## New `plotHoverBrightness` Attribute

FusionCharts version 4.3.0 introduces the `plotHoverBrightness` attribute, which brightens chart plots when you hover over values. Set the brightness as a percentage, as CSS `brightness()` does. For example, `plotHoverBrightness: '108'` makes the hovered plot 8% brighter. A hover color that you set still takes priority.

This addition is available for column, bar, pie, doughnut, funnel, pyramid, heatmap, multi-level pie, radial bar, treemap, sunburst, waterfall, box and whisker, pareto, bubble, maps, cylinder, and thermometer charts, and maps. 

For all new attributes in this release, see the [Changelog](https://www.fusioncharts.com/dev/upgrading/change-log/).
