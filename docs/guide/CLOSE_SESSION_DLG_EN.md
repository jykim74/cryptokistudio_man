---
title: "How to Close PKCS #11 Sessions"
description: "Close one PKCS #11 session or all sessions on a slot with C_CloseSession and C_CloseAllSessions in CryptokiStudio, and see what happens to your objects."
---

# Close a PKCS #11 Session

Close the session when you finish working with a token. The same dialog closes either one session or every session on the slot. The title tells you which one you opened.

![CryptokiStudio Close Session dialog showing the selected slot and the OK and Cancel buttons](../images/close_session_dlg.png)

## Open the dialog

Select the slot in the tree, then choose one of these commands.

| Command | Shortcut | PKCS #11 function | What it closes |
|---|---|---|---|
| **Module > Close Session** | `Shift+C` | `C_CloseSession` | The session CryptokiStudio opened for the selected slot. |
| **Module > Close All Sessions** | `Shift+Q` | `C_CloseAllSessions` | All sessions this program has on the selected slot. |

If no slot is selected, the message **No slot selected** appears.

## Fields and buttons

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **OK** | Closes the session or sessions. |
| **Cancel** | Closes the dialog and keeps the session open. |

## Steps

1. Check that **Slot Info** shows the right slot.
2. Check the title: **Close Session** or **Close All Sessions**.
3. Click **OK**. The message **CloseSession(Single) succeeded** or **CloseSession(All) succeeded** appears.

## What happens next

- Session objects are deleted. These are objects created without **Token** set to `true`.
- Objects stored on the token stay there.
- Closing your last session on a token also logs you out.
- A running operation, such as a signature you started with **Init**, is lost.

!!! note
    After **Close All Sessions**, CryptokiStudio shows every slot in the tree as closed and logged out. If you had sessions on other slots, open them again before you continue.

## If it does not work

| Error | What to check |
|---|---|
| `CKR_SESSION_HANDLE_INVALID` | There is no open session on this slot, or it was already closed. |
| `CKR_CRYPTOKI_NOT_INITIALIZED` | The library was finalized. Choose **Module > Initialize**. |

## Related pages

- [Open Session](OPEN_SESSION_DLG_EN.md): open a new session
- [Logout](LOGOUT_DLG_EN.md): log out but keep the session open
- [Main Window](MAINWINDOW_EN.md): all menus and shortcuts
