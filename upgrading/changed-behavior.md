---
title: Changed Behavior | FusionCharts
description: This section talks about the change in behavior of the charts with the latest released version.
heading: Changed Behavior
---

<h2>Overview</h2> 

FusionCharts v4.3.0 introduces a range of new features and enhancements designed to improve functionality, accessibility, and security. Some of these updates may change existing behaviors within the platform. Please review the details below to understand how these adjustments might impact your workflows. 

<h4>Marimeko Chart Enhancements </h4> 

- **Summary:** FusionCharts enhanced the Marimeko chart by adding the following attributes: `showPlotBorder: 2`, `valuePadding`, and `valueBorderPadding`. 

- **Impact:** Users can now draw a border line between columns using the `showPlotBorder: 2` attribute. Or use `valueBorderPadding` to add specific separate values for the x- and y-axes.   

<h4>Theme Enhancements </h4> 

- **Summary:** FusionCharts introduced new themes (Modern Light and Modern Dark) and enhanced existing themes' behavior. 

- **Impact:** Due to minor issues, some themes were not rendering properly or had minor issues upon use.   

- **Before:** Theme values ending in an escaped `!important` were ignored by the browser. Additionally, if several themes were applied to one chart, a theme value defined as a function was overwritten by an earlier theme. 

- **After:** Theme values are no longer ignored by the browser, and theme values defined as functions are no longer overwritten by earlier themes.
    
<h4>Feedback and Support</h4>

If you encounter any unexpected behavior or have questions about these changes, please reach out to our support team or visit the FusionCharts [support page](https://www.fusioncharts.com/contact-support).

For additional details, kindly refer to our [Changelog](https://www.fusioncharts.com/dev/upgrading/change-log/), and [What’s New page](https://www.fusioncharts.com/dev/upgrading/whats-new).
