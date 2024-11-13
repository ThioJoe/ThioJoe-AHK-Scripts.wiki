Currently there's only one script but I'll probably add more little ones as I make them. They probably won't all be as big as Explorer Dialog Path Selector, and might even be individual utility functions and stuff.

# Explorer Dialog Path Selector

## Priority Planned Improvements:
- Option to completely disable grouping entries by window - Like for Windows 10 which doesn't have tabbed windows
- Favorites list of paths that are always pinned

## "Eventually Planned" Feature Ideas:
- Put entries from windows with one 1 tab into their own combined group, while keeping the groups from other multi-tab windows
- "Conditional" favorites that only show up when a condition is met, like:
   - If the dialog was opened by a certain app
   - If the dialog's current path matches some user-defined pattern

## Possible Feature Ideas:
- More modular logic for getting the lists of paths to make it easier to add functions to support other file managers
- Option to parse all open windows' title bars for paths then include them in the menu too
- Get paths from clipboard history items and include those in the list