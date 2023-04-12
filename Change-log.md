## [1.2.1] - 2023-04-12
### Fixed
- Fixed pie menus in edit mode hiding when clicked outside on the canvas.

## [1.2.0] - 2023-04-11
### Added
- Adding and removing PieMenu icons with drag and drop.
- Class-oriented configuration system with automatic value parsing. Can be reused in other plugins. 
- PieMenus are now able to handle their own local configuration with Pie settings (Replaces section in `Configure Shortcut Composer`).
- Change PieIcon border's color when hovered in EditMode (Replaces gray indicator)
- Allow changes to PieMenu and PieIcon size for each pie separately.
- Separate button to enter PieMenu edit mode. Replaces clicking on PieIcon which was easy to do unintentionally.
- Preset PieMenus tag now can be chosen directly from the Pie settings. (Replaces section in `Configure Shortcut Composer`)
- Preset PieMenus now reload automatically when the tag content changes. (Replaces `Reload Shortcut Composer` action)
- PieMenus now automatically change between dark/light theme when the krita theme changes between these two theme families.
- `Cycle selection tools` action now is configured by local settings activated with a button that appears on long press (Replaces section in `Configure Shortcut Composer`)

### Fixed
- Support tags with quote and double-quote signs.
- Make `input_adapter` package independent from the rest of the plugin to improve re-usability.
- Fix crash when picking a deleted preset with PieMenu.

## [1.1.1] - 2023-02-04
### Fixed
- Fix a crash when any PieMenu is empty.
- Support multiple krita windows.
- Fix transform modes occasionally stopping to work.
- Handle invalid configuration.
- Add missing icon for transform tool.

## [1.1.0] - 2023-01-20
### Added
- Edit mode for PieMenus - click or drag the value icon to enter it. While in edit mode, the values can be dragged across the PieMenu to change their order.
- Action values tab in Configure Shortcut Composer for adding and removing values in PieMenus and MultipleAssignment actions.
- PieValues backtrounds are now animated.
- New PieMenu to create a layer with chosen blending mode.

### Fixed
- Allow scrolling through masks while using layey mouse trackers  
- Make sure that presets in PieMenu are displayed only once.
- Allow using "Enclose and fill" tool
- Fix icon of "Colorize Mask" and "Color Sampler" tools
- Fix scaling issues of Text labels in PieMenu

## [1.0.1] - 2023-01-09
Fixes following issues:
- Fix displaying inactive presets and tags
- Detect and support light krita theme, switch between them when changed
- PieWidget as popup - pies no longer recognized by OS as windows
- Allow different parameters for each configuration value
- Use default font to fix MacOS helvetica issue
- Allow using actions when active layer is locked
- Work around krita bug: zoom being dependent on document dpi
