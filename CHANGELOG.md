# Changelog

## [Unreleased] This branch

### Changed for changes in existing functionality
### Added for new functionality
### Removed for removed functionality
### Fixed for bug fixes.

- [x] add possibility to write a HTML color name
- [x] automatic css rules based on colors used by elements
- [x] Clean the stylesheet for all rules when the timeline reseted/updated
- [x] cleaning of all old static rules in html header style tag

- [ ] Add color helper (How ??)
- [ ] impove background rules based on item type
       - 30% opacity for background items
       - opaque for range/box and point
- [ ] impove the color text in the range/box by using css method contrast-color() => only for Safari : find another way
        - function to calcultate ? https://www.codegenes.net/blog/how-to-decide-font-color-in-white-or-black-depending-on-background-color/
        - can use a library like Color.js or color or tinycolor2 ?
- [ ] explore possibility to set a palette for an entire group or recursive items (alternate colors with darkerLighter() css method ?)
- [ ] possibility to choose a 2-color palette for a group and alternate the colors for each item of the group and subgroups
        or a x-color that repeats with a step of n items (n = number of colors in the palette) ?
- [ ] possibility to set color for a whole subgroup
- [ ] possibility to set a color at a certain time in the markdown editor and reset further ?
- [ ] BUG: when a rule is set, selection is not visible : add in the rule the not .vis-selected or put in bold the selection ?
        maybe use an API or a function to select the opposite color ?

## [0.18] - 2026-03-19

_In the API plugin, add possibility to create items in different groups from the API response_

### Added
- New field in API plugin to set the group of the created items based on the API response

## [0.17] - 2026-03-11

_Add menu for groups in the top navbar_

### Changed
- Move groups visibility button from config drawer to top menu bar
- Move buttons for fold/unfold from config drawer to top menu bar
- Change the group level folded by default option from a range to a number input

### Added
- Add a tootip on the app name in the navbar with the version number

## [0.16] - 2025-10-17

_Improve icons functionality_

### Changed
- Use new Material Symbols instead of Material Icons
- Switch top bar icons to Material Symbols

### Added
- Add syntax with prefixes for icons providers
- Make the editor drawer resizable by drag n drop
- Unify the icon syntax for all providers
- Update editor helper for icons
- Document the new syntax for icons
- Add possibility to use icons in the item's description with simple syntax
- Add possibility to choose the icon size in the item's description

## [0.15] - 2025-10-14

_Improve colors (1st part)_

### Changed
- Replace button helper for colors in the editor config by combobox
- Update exemple file with new date range syntax

### Added
- Add submenu for colors in editor config
- Add custom stylesheet in the document head
- Create automatic css rules based on colors used by elements

### Removed
- Remove fixed css rules in the document head's

## [0.14] - 2025-09-19

_Improve date field_

### Changed
- Update exemple file
- Change range character for date
- add visible separations between recursive items in the timeline
- Update English locale to have 1st weekday on monday

### Added
**breaking:** Add new separator for date range


## [0.13] - 2025-09-15

_add menus in top bar for easy access_

### Changed
- Move dev mode switch to config pane
- Move zoom options to the top navbar
- Add some icons
- Avoid closing the menu when showWeekscale switch is fired
- Add scale menu to the top bar
- Add outlined version of google font + associated syntax

## [0.12] - 2025-09-12

_Add API plugin_

### Added
- Add API plugin tab in the plugins drawer
- Add possibility to set the item type
- Add a text area for the API response

## [0.11] - 2025-08-29

_Add dev mode_

## [0.10] - 2025-04-24

_Add fold/unfold possibility in configuration panel_

### Changed
- Make the navbar sticky
- Change the left pane resize hotkey from CTRL to ALT

### Added
- Add folded by default option in the config drawer
- Add config option in the Markvis class + logic
- Change boolean option to numeric option
- Add buttons to fold/unfold groups + logic

### Removed
- Remove systematic zoom reset when updating the timeline

## [0.9] - 2025-03-28

_Improve configuration options_

### Changed
- Replace checkboxes by switches in the drawer
- Change width of configuration drawer
- Change layout of the drawer

### Added
- Add option for choosing locale
- Add another source of cdn
- Add a switch for auto closing the drawer for zoom options + logic
- Add option for default zoom

## [0.8] - 2025-03-19

_Add possibility to set a color for an entire group_

### Changed
- Update exemple file
- Update documentation

### Added
- Add missing documentation
- Add separator in timeline helpers
- Add configuration option to fit the display of all items

## [0.7] - 2025-03-14

_add possibility to resize the content drawer_

### Added
- add event handler to increase/decrase drawer width
- add max/min limits
- add a fit after populate the timeline
- Document the feature


## [0.6] - 2025-02-28

### Changed
- Do cosmetics on timeline content pane
- Do internal code refactor for timeline options
- Change documentation

### Added
- Add color management for background items
- Add todos and roadmap info in comment

### Fixed
- Fix focus view icon for groups
- Fix reordering groups
- Fix regexp for bootstrap icons

## [0.5] - 2025-02-19

_Add bootstrap icons provider support_

### Added
- Add help for icons below textarea
- Document the icons

### Fixed
- Fix groups textarea insertion


## [0.4] - 2025-02-19

_Add json plugin_

### Added
- Add plugins drawer + json plugin tab
- Add business logic for the json parsing and item creation
- Document the json plugin

## [0.3] - 2025-02-12

_Add subgroup support_

### Changed
- Change groups evaluation

### Added
- Add a subgroup character
- Add new configuration for stacking
- Add business logic for new subgroup syntax
- Document the subgroups

## [0.2] - 2025-01-31

_Add icon support_

### Added
- Add link to google material icons
- Add css for colors
- Add new symbol for items with icon
- Add business logic + DOM manipulation
- Add example file

## [0.1] - 2025-01-22

_First release_