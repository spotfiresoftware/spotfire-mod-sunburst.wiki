This Mod for TIBCO Spotfire® can be used to visualize hierarchical data, depicted by concentric circles. A segment of the inner circle bears a hierarchical relationship to those segments of the outer circle which lie within the angular sweep of the parent segment.

A sunburst chart without any hierarchical data (one level of categories), looks similar to a donut chart. However, a sunburst chart with multiple levels of categories shows how the outer rings relate to the inner rings.

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-sunburst/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-sunburst/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-sunburst) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

To make the sunburst chart work properly, the data table must be formatted in a certain way. A data table with at least 3 columns is required:

* One column should identify parents in the hierarchy
* One or more columns should identify children in the hierarchy
* One column should contain measures

# Setup

Let's say we have data about a family:

|Parent|Child|Sub-child|Value|
|------|-----|---------|-----|
|Manuel|Sarah|Erika|12|
|Manuel|Sarah|Steven|5|
|Manuel|Jose||18|
|Manuel|Melanie|Noa|6|
|Manuel|Brett||8|
|Manuel|Davis||3|

A basic sunburst chart can be configured to show the parent-children hierarchy sized by the value with the following settings:

* Hierarchy = 'Child' + 'Sub-child'
* Size = 'Value'

Optionally you could also use colors to show another measure or category. E.g:

**Color by = 'Parent'**

# Configuration

After setting the data, multiple options are available to alter the sunburst chart appearance live and the interaction mode. To open the appearance options, click the settings button on the top right of the visualization (available in Edit mode).

## Show labels for

Show labels for all segments (default), or only marked segments, or no label at all.

## Interaction

Click to mark data (default) or to mark and drill-down into the data.

## Show segments for empty values

Show or hide (default) segments for empty values.

## Sort segments by value

Sort segments by ascending order or in an unsorted fashion (default).

# Usage

## Marking

The sunburst chart allows for multiple ways of marking and visualizing the selected data by having the corresponding value be displayed in the center of the sunburst. Marking data can be done by clicking on a segment. To mark multiple segments or add to the marking set, you must click a segment whilst holding the CTRL key. The sunburst chart also allows for rectangular marking; whilst holding down a mouse click and dragging the cursor across the chart, you can mark one or multiple segments corresponding to the segments that the rectangle overlaps with. To unmark all marked segments, just click the background of the visualization canvas area. To unmark specific segments, just click a marked segment whilst holding the CTRL key.

## Hovering

Hovering over segments updates the center value to display the highlighted segments information.