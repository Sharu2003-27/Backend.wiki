# PRD for RA_3.1

**Context:**
1. A way pass data through the component tree without having to pass props down manually at every level.
2. It allows the parent to make data available globally to any component in the tree without passing props manually.

**Prop Drilling Issue:**
* If the data needs to be shared deeply (e.g., App → Parent → Child → GrandChild), you have to pass props at every level, even if some middle components don’t need that data.
* Verbose (lots of extra code)
* Inconvenient (hard to maintain)
* Lifting State Up (moving state to a common ancestor)both children always get the same updated data. But if the ancestor is too far, it creates even more complexity.