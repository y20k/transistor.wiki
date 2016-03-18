### General description of the feature
Add the ability to create a station shortcut on the Home screen from within the app.  

### How is this feature supposed to work
* The user taps either in the list view or in the detail view on `Place on Home screen` within the context menu (rename, delete, ...)
* Transistor puts a 1x1 icon of the station on the users Home screen. The icon should have an identifiable shape - for example a little Transistor-like antenna attached to a circular gray shape. 
* When the user taps on the shortcut Transistor opens in detail view and immediately starts playback of the station

### How should it behave in edge cases
**Renaming**
* Station names can only be changed within Transistor itself
* Name changes within Transistor should be reflected by the shortcut on the Home screen.

**Deletion**
* Stations can only be deleted within Transistor itself
* If a user deletes a shortcut on the Home screen, it is only deleted there
* If a user deletes a Station within Transistor, the shortcut is also deleted on the Home screen

### Possible implementation problems
**Transistor does not have unique station IDs**
* That could be a problem when trying to keep track of the state of a station in two places (Home screen, Transistor). Since Transistor stores its stations as files, a shortcut would probably try to tie itself to a file.
* There is one unique identifier though: the stream URL. A shortcut could try to find its station by reading all stations into memory - but that is maybe a too complicated solution.

### Related discussion in issue tracker
[Issue 53: Station shortcut on desktop](https://github.com/y20k/transistor/issues/53)

### Artwork ###
**Example Station Shortcut Icon**

![example](https://cloud.githubusercontent.com/assets/9103935/13752316/7362aac2-ea0e-11e5-8fbc-b49c270337a7.png)

**Final Artwork**
![2016-03-17 16 44 35](https://cloud.githubusercontent.com/assets/9103935/13872563/da01beaa-eceb-11e5-8999-b78c2564001d.png)