---
tags:
  - Screens
---
# Purpose
The trends screen displays the trends over time for various stats
# Features
- a page for each of the following stats:
	- heart rate
	- speed
	- distance
	- energy
- each page displays a graph that shows the progress of each stat over time with the option to filter based on time period (week, month, year)
- each page displays text that tells the user how they have been trending over the given time period

# Issues
- [ ] When there's lots of items in the trends graph the units get way too high and they seem to be continually increasing over time regardless of the actual value #bug 🔼 
- [ ] fix laggy animations in graph when switching timeframes with lots of values #performance 🔽 
- [ ] rethink how the graphs display data ⏫ #newFeature 
- [ ] Total distance ridden and overall 🔽 #newFeature 
- [ ] When there’s no data the app crashes (possibly an index out of range exception?) #bug 🔽 