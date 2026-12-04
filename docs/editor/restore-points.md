---
title: Restore points and autosave
sidebar_position: 21
---

Bilup has two separate safety nets. **Restore points** keep local snapshots of the whole project. **Autosave** re-saves the project to its current location on a timer. They solve different problems and can be used together.

## Restore points

A restore point is a snapshot of the project, including sprites, scripts, costumes, and sounds. Bilup stores snapshots in the browser, not on the Bilup servers. You can create one by hand at any time.

### Automatic restore points

While you edit, Bilup creates automatic restore points on an interval. Open the manager to change the interval:

| Option | Meaning |
| --- | --- |
| **Every minute** | A snapshot each minute. |
| **Every 5 minutes** | The default. |
| **Every 10 minutes** | A snapshot every ten minutes. |
| **Every 15 minutes** | A snapshot every fifteen minutes. |
| **Every 30 minutes** | A snapshot every half hour. |
| **Never** | Automatic snapshots are off; manual snapshots still work. |

When automatic restore points are off, the manager shows a notice that manual restore points remain available.

Automatic restore points are pruned over time to stay within a limit. Manual restore points are never pruned automatically.

### Creating one by hand

**File → Create restore point** takes a snapshot immediately. You can also click **Create** in the restore point manager. Make one before a risky change, such as a large delete or a branch merge.

### The restore point manager

**File → Restore points** (`Alt+R`) opens the manager. Each row shows:

- A thumbnail.
- The project title.
- The snapshot type (automatic or manual).
- When it was created.
- Its size.

From the manager you can:

- **Load** a restore point. If the current project has unsaved changes, Bilup warns you first, because loading replaces the open project.
- **Download** a snapshot as an `.sb3`.
- **Delete** one snapshot.
- **Delete all** snapshots.

The footer shows the number of restore points and the estimated storage used. Costumes and sounds shared between snapshots are counted and stored once.

:::warning
Restore points live in this browser on this computer. They are not uploaded, and the browser can clear them when you clear site data or free storage. Treat them as a convenience, not a backup. Save important projects to [your computer or Bilup account](/editor/project-management) as well.
:::

## Autosave

Autosave periodically uploads the current project to its Bilup project record, rather than snapshotting into browser storage. It does not write a local `.sb3`. Autosave is off by default.

Configure it in **Settings → Autosave**:

| Setting | Meaning |
| --- | --- |
| **Enable autosave** | Turns the feature on. |
| **Autosave interval (minutes)** | How often autosave runs, from 1 to 60 minutes. The default is 5. |
| **Show autosave notifications** | Shows a notification when a save succeeds or fails. |
| **Only autosave changed projects** | Skips a save when nothing has changed since the last one. |

While autosave is on, the **File** menu shows **Pause autosave** or **Resume autosave** with a countdown to the next save.

Autosave only works for projects you can edit. It does not replace a deliberate save, and it does not protect against closing the tab before a save completes.

## Which one do I need?

| Situation | Use |
| --- | --- |
| You made a mistake and want an earlier state | A restore point. |
| You are editing a Bilup project and want periodic uploads | Autosave. |
| You want a permanent history with messages and branches | [Git version control](/editor/git). |
| You want an offline copy you control | **Save now** to your computer. |

## See also

- [Project management](/editor/project-management)
- [Git version control](/editor/git)
- [The menu bar](/editor/menu-bar)
- [Settings](/editor/settings)
