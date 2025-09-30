# Change Log

All notable changes to the "Visual Markdown Table Editor" extension will be documented in this file.

## [1.1.0] - 2025-01-30

### New Features
- 🔄 Automatic synchronization: Table editor automatically updates when you edit the Markdown directly
- ⟳ Manual refresh button: Reload table from Markdown with a click or Ctrl+R
- ⌨️ New keyboard shortcut: Ctrl+R (Cmd+R on Mac) to refresh table

### Improvements
- ⏱️ Debounced auto-sync: Waits 500ms after typing to avoid excessive refreshes
- 🎯 Smart change detection: Only syncs when changes are made to the table area
- 🚫 Prevent refresh loops: Intelligent tracking prevents sync loops when saving from editor
- 💬 Subtle notifications: Auto-sync shows brief "Table synced" message
- 🎨 Consistent icons: Replaced emoji with Unicode character for refresh button

## [1.0.2] - 2025-01-08

### Bug Fixes
- 🐛 Fixed: Markdown file now automatically saves to disk when clicking Save in the table editor (no more manual save required)

## [1.0.0] - 2025-01-08

### Initial Release
- 📊 Excel-like visual table editor for Markdown files
- ✨ Create new tables with right-click context menu
- ✏️ Edit existing tables in a visual interface
- ➕ Add and remove rows/columns with buttons or context menu
- ↶ Full undo/redo support with keyboard shortcuts
- ⌨️ Smart keyboard navigation (Tab, Shift+Tab, Enter)
- 💾 Save and cancel functionality
- 🎨 Professional VS Code-themed UI
- 📏 Dynamic table size indicator
- 🔍 Blue focus indicator for active cells
