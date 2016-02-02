## How it works

## Types

```
 * This is an implementation of the WAI-ARIA spec. See http://www.w3.org/TR/wai-aria/complete#roles_categorization for
 * the meaning and inheritance of each role. See also https://developer.mozilla.org/Mozilla/Tech/XUL/XUL_Reference for
 * an implementation reference.
 *
 *  - RoleType
 *    - Structure (abstract role)
 *      - Separator
 *        - Splitter (custom widget)
 *      - Section (abstract role)
 *        - Tooltip
 *        - Region
 *    - Widget (abstract role)
 *      - Command (abstract role)
 *        - MenuItem
 *        - Button
 *      - Row
 *      - GridCell
 *        - ColumnHeader
 *        - RowHeader
 *      - Composite (abstract role)
 *        - Grid
 *        - Select (abstract role)
 *          - ComboBox
 *          - ListBox
 *          - Menu
 *            - MenuBar
 *          - RadioGroup
 *          - Tree
 *        - TabList
 *      - Tab
 *      - Input (abstract role)
 *        - Option
 *          - TreeItem
 *        - TextBox
 *        - CheckBox
 *          - Radio
 *          - MenuItemCheckBox
 *            - MenuItemRadio
 *        - ScrollBar
 *      - Range (abstract role)
 *    - Window (abstract role)
 *      - Dialog
 *        - AlertDialog
```