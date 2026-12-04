---
title: Variables and lists
sidebar_position: 9
---

Variables hold a single value: a number, a piece of text, or a boolean. Lists hold many values in order. Both live in the **Variables** category of the [blocks palette](/editor/blocks-palette), and both are created with the buttons at the top of that category.

## Making a variable

1. Open the **Variables** category in the palette.
2. Click **Make a Variable**.
3. Type a name and choose a scope.
4. Click **OK**.

The new variable appears in the category with `set`, `change`, `show`, and `hide` blocks, a checkbox that shows its monitor, and a reporter block you can drop into any input.

Lists work the same way with **Make a List**. A list comes with blocks to add, delete, insert, and replace items, to read one item, to find an item's position, to check the length, and to test whether it contains a value.

## Scope: all sprites or this sprite

Every variable and list belongs to one of two scopes:

| Scope | Who can see it | Use it for |
| --- | --- | --- |
| **For all sprites** | Every sprite and the stage shares one value | Score, game state, settings the whole project reads |
| **For this sprite only** | Only the sprite that owns it, with a private copy per clone | Health, speed, per-clone data |

The stage can only hold globals, because it has no clones and nothing local to belong to.

Two sprites can each have a local variable with the same name without clashing, because they really are different variables. A local and a global can also share a name; inside its own sprite the local one wins.

## Monitors

Every variable and list has a monitor, the small readout on the [stage](/editor/stage). Tick the checkbox beside the variable in the palette, or use `show variable` and `hide variable`, to turn it on.

- Drag a monitor to move it anywhere on the stage.
- Right-click a variable monitor to switch between **normal readout**, **large readout**, and **slider**, and to open **change slider range**.
- Right-click a list monitor to resize it, or to **import** and **export** its contents.

Monitors are saved with the project, so their position and style travel with it.

## Renaming and deleting

Right-click a variable in the palette to rename or delete it. Renaming updates every block that uses the variable. Deleting reports how many blocks will lose their value first, because removing a variable that scripts use leaves those blocks empty.

The **Switch variables between "For all sprites" and "For this sprite only"** addon adds options to change a variable's scope and whether it is stored in the cloud, both in the rename dialog and in the right-click menu.

## Cloud variables

A cloud variable is a global whose name starts with `☁`. Its value is stored on the project's cloud server instead of in the project file, so it is shared between everyone running the project. Cloud servers normally accept numbers only, so keep a second, ordinary variable if you need to hold text.

Cloud variables must be enabled for the session; **Edit → Enable Cloud Variables** in the [menu bar](/editor/menu-bar) turns them on, and the item is disabled when the project has no cloud server. The server address is set in the Cloud Service section of [Settings](/editor/settings) and must start with `ws://` or `wss://`. See [cloud variables](/advanced/cloud-variables).

## Advanced notes

- Values are stored as JavaScript strings and numbers. The compiler reads and writes them directly, so large lists are fast, but very large lists still cost memory and save time.
- List comparisons are case-insensitive by default. **Case Sensitive Lists** in [Settings](/editor/settings) makes `"a"` and `"A"` distinct, which can speed up list-heavy projects at the cost of compatibility.
- **Real Layer Indexes** changes layer indexes to address the render order directly, instead of limiting the number of layers to the number of drawables. It can change what the layer blocks report, which matters if a project stores layer numbers in a variable.
- To watch or edit many values at once, open the [variable manager](/editor/variable-manager) from the Tools menu.

## See also

- [Variables blocks reference](/blocks/variables)
- [The variable manager](/editor/variable-manager)
- [Cloud variables](/advanced/cloud-variables)
- [Custom blocks](/editor/custom-blocks)
