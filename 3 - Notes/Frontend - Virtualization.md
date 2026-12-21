Tags: [[__Frontend_engineering]]
#Frontend 

# Introduction
Virtualization is a technique where we render only the items currently visible on the screen, instead of rendering the entire list in the DOM:
- Example: Frontend holds 1,000 tasks, but renders only 20 visible tasks.
- As the user scrolls, items leaving the visible area are removed from the DOM and new ones are rendered.
- Reduces DOM size and improves rendering performance.
- Does not reduce the amount of data held in frontend memory.
- Can be combined with pagination or infinite scrolling.