# icacls Cheat Sheet

Run from an elevated Command Prompt. Replace `C:\Data` and `User` with your own values.

## View and search

| Task | Command |
|---|---|
| Show permissions | `icacls C:\Data` |
| Include all subfolders and files | `icacls C:\Data /t /c` |
| Find entries for a SID or user | `icacls C:\Data /findsid *S-1-5-21-... /t /c` |
| Check for malformed ACLs | `icacls C:\Data /verify /t /c` |

## Grant, deny and remove

| Task | Command |
|---|---|
| Add Modify, applied to subfolders and files | `icacls C:\Data /grant "User:(OI)(CI)M"` |
| Replace the user's explicit grants | `icacls C:\Data /grant:r "User:(OI)(CI)RX"` |
| Deny Write | `icacls C:\Data /deny "User:(OI)(CI)W"` |
| Remove all entries for a user | `icacls C:\Data /remove User` |
| Remove only grants | `icacls C:\Data /remove:g User` |
| Remove only denies | `icacls C:\Data /remove:d User` |
| Remove by SID (note the `*`) | `icacls C:\Data /remove *S-1-5-21-...` |

> **Note:** `/remove` does not remove inherited entries. Change them on the parent, or disable inheritance first.

## Inheritance and reset

| Task | Command |
|---|---|
| Enable inheritance | `icacls C:\Data /inheritance:e` |
| Disable and keep copies of inherited entries | `icacls C:\Data /inheritance:d` |
| Disable and remove inherited entries | `icacls C:\Data /inheritance:r` |
| Replace all ACLs with inherited defaults | `icacls C:\Data /reset /t /c` |

> **Warning:** `/inheritance:r` can lock you out, and `/reset /t` wipes custom permissions. Back up first.

## Backup, restore and ownership

| Task | Command |
|---|---|
| Back up ACLs | `icacls C:\Data /save C:\acl.txt /t /c` |
| Restore (point at the **parent** folder) | `icacls C:\ /restore C:\acl.txt` |
| Set owner | `icacls C:\Data /setowner Administrators /t /c` |
| Take ownership when access is denied | `takeown /f C:\Data /r /d y` |

The `/d y` answer depends on the Windows display language.

## Permission codes

| Code | Meaning |
|---|---|
| `F` | Full control |
| `M` | Modify |
| `RX` | Read and execute |
| `R` | Read |
| `W` | Write |
| `D` | Delete |
| `N` | No access |

## Inheritance flags

| Flag | Meaning |
|---|---|
| `(OI)` | Files inherit it |
| `(CI)` | Subfolders inherit it |
| `(IO)` | Inherit only; does not apply to this folder |
| `(NP)` | Do not propagate beyond direct children |
| `(I)` | This entry is inherited (shown in output) |

## Switches and tips

- `/t` recurses, `/c` continues on errors, `/q` hides success messages, and `/l` acts on a symbolic link rather than its target.
- In PowerShell, keep the quotes around `"User:(OI)(CI)M"`, or the parentheses will be misread.
- Quote any path that contains spaces.
