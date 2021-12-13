In order to make the design system truly not dependent upon JQuery, we must rewrite:

1. UT Alert
2. The auto-close the menu system if you tab out of it.
3. There are listener classes now in the UTK.js for controlling focus when opening and closing collapsibles. These are controlled by Bootstrap's events. 4.5 event listeners are in JQuery. When we upgrade to 5, we'll have to update these listeners.