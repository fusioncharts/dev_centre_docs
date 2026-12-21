---
title: Changed Behavior | FusionCharts
description: This section talks about the change in behavior of the charts with the latest released version.
heading: Changed Behavior
---

<h2>Overview</h2> 

FusionCharts v4.3.0 adds new themes, new attributes, and fixes. Most changes apply only when you use them, and other changes affect existing charts. Please review the details below to understand how these adjustments might impact your workflows. 

<h4>Marimekko Chart Enhancements </h4> 

- **Summary:** FusionCharts enhanced the Marimekko chart by adding the following attributes: `showPlotBorder: 2`, and with new behavior for `valuePadding`, and `valueBorderPadding`.
   - `showPlotBorder: 2`: draws borders only between columns.
   - `valueBorderPadding`: accepts separate x and y values (`x,y`).
- **Before:** `valuePadding` did not move the x-axis percent values. 
- **After:** `valuePadding` now lifts the x-axis percent values above the axis by that number of pixels. 
- **What to Check:** If your Marimekko charts set `valuePadding`, set `valuePadding: 0` to keep the percent values on the axis.  

<h4>Theme Enhancements </h4> 

- **Summary:** FusionCharts introduced two new themes, Nova Light and Nova Dark. Some theme values the chart previously ignored now apply.   
- **Before:** The chart wrote a theme value that ends in an escaped `!important` (`'\\!important'` in a JavaScript string) as `!imporant`. The browser ignored the value. With several themes on one chart, an earlier theme overwrote a theme value defined as a function. 
- **After:** The escaped `!important` gets to the CSS. Theme values defined as functions follow the theme order. Charts with one theme, or with only themes written as objects, do not change.
- **What to Check:** If a custom theme uses the escaped `!important`, check the result. The chart removes the space before the escape in all values and text. For example, a caption that ends in the escape shows `Totals!important`.
    
<h4>Rounded Chart Corners (borderRadius) </h4>

- **Summary:** The `borderRadius` attribute follows the CSS box model. The radius is the outer edge of the chart. The background and `bgImage` are rounded and clipped to it, with `showBorder` on or off. 
- **Before:** In previous versions, the radius was measured at the center of the border. 
- **After:** Now with a thick border, the curve is a little tighter, and charts without `borderRadius` do not change. Maps keep the earlier `canvasBorderRadius` behavior. 

<h4>No-Data Message Style </h4>

- **Before:** Previously, `dataEmptyMessageFont`, `dataEmptyMessageFontSize`, and `dataEmptyMessageColor` had no effect. 
- **After:** Now, if a chart or a theme sets any of them, the no-data message shows that style. 

<h4>FusionTime Charts </h4> 

- **Summary:** FusionTime 2.9.12 now applies some style settings that it ignored before. Charts that use these settings look different.
   - `tooltip.style.header` now applies. The `fusion`, `candy`, `umber`, and `gammel` themes set a header style, so their tooltip header changes. For example, it is SemiBold in the `fusion` theme.
   - A chart border set in `chart.style.background` is now inside the chart. Before, the edge cut off half of the border.
   - If a chart sets `xAxis.style.line`, the x-axis line now shows.

<h4>Feedback and Support </h4>

If you encounter any unexpected behavior or have questions about these changes, contact our support team or visit the FusionCharts [support page](https://www.fusioncharts.com/contact-support).

For additional details, kindly refer to our [Changelog](https://www.fusioncharts.com/dev/upgrading/change-log/) and [What’s New page](https://www.fusioncharts.com/dev/upgrading/whats-new).
