# Visibilities Visualisation Meetings

### 30th July 2019

## Current status
With the radius==σ and area==σ^2

[[/images/chunk_vs_scan_without log.png|alt=Without any log]]

With the radius==ln{σ^2} inital status

[[/images/scan_vs_chunk_with_natural_log_initial.png|alt=With natural log initial status]]

With the radius==ln{σ^2} zoomed out

[[/images/scan_vs_chunk_with_natural_log.png|alt=With natural log after zoom out]]

## To Do


## 23rd July 2019

### Current Status

- Glyph alpha selectors discovered not to be malfunctioning. Alpha of the glyphs was not changing due to over-plotting
- Error bars are now represented by whiskers
- Option of showing flagged data flag moved from a button to a checkbox
- Flagged data is denoted by triangles rotated at an angle. No outline because this would mean adding an outline to all the data where flagged data appears
- Legends are now linked

Showing only data that is not flagged out

[[/images/plot_with_inactive_flags.png|alt=plot showing only data that was not flagged out]] 
Including data that is flagged out

[[/images/plot_with_active_flags.png|alt=plot including data that was flagged out]]

### To Do
For the scan_vs_chunk plot

- Put scans on the x-axis and chunks on the y-axis
- Reduce the sizes of the box containers of the plot

For thesis

- Move section 2.1 to chapter 3
- Move section 2.2 to chapter 4
- Rename chapter 4 to Pipeline visualisation tools

## 16th July 2019

### Current Status

For ragavi

- Time axis labels changed
- Medians moved to plot title
- Automatic plot scaling enabled
- Control sizes were reduced
- Flag button implemented
- Now supports D-Jones tables
- Legends moved to bottom of plot

Ragavi current status is:
[[/images/new_interface.png|alt=The new ragavi look]]

Add for the newly supported table
[[/images/d_jones.png|alt=Djones table plotted]]

For thesis

- *Trello* board and outline done.

### To Do

- Investigate flagging callback malfunction
- Fix glyph alpha selection
- Add outline to flagged data
- Refine error bars

----

## 9th July 2019

### Current Status

- Field selector and glyph alpha selector were implemented
- Different fields denoted with different markers
- Controls were re-organised
- `fields` flag now fully optional

### To Do

- Add font size selector
- Add field marker to field label.
- Reduce size of smaller font
- Change time axis labels from "Time [s]" to "Time bin"
- Re-organise controls
- Reduce control sizes
- Display medians on plot title
- Develop way to show flagged and un-flagged data
- Enable automatic plot Scaling
- Create a `trello` board for thesis
- Develop a thesis outline

----

## 2nd July 2019

### Current Status

Ragavi now plots multiple fields on the same.
For each different field, depending on the field id, a line of width==field_id is added to the marker.
i.e. field 0 will have a outline line of width=0, field 1: width=1 etc as shown below

[[/images/multiple_fields_with_outline.png]]

### To Do
For ragavi

- Add a field selector, glyph alpha selector to the selection panels
- Denote different fields with different markers
- Make the `fields` flag optional and plot all fields on the same plot by default

For the visibility plotter:

- Have ability to toggle flagged data
- Include time in the waterfall plots
- Have an ability to show a subset of the antennas. In batches maybe...
- Have a selector for real and imaginary as well
