Tags: [[__Frontend_engineering]]
#Frontend 

# Introduction
Infinite scrolling is a technique where we automatically fetche additional data when the user scrolls near the bottom of the list:
- Example: Initially fetches 20 tasks, then fetches another 20 when the user approaches the bottom.
- New items are appended to the existing list rather than replacing them.
- Provides a continuous scrolling experience without page navigation.
- Without virtualization or cache management, the amount of data in frontend memory and the number of DOM elements keep growing.