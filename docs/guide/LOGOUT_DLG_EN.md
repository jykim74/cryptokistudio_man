---
title: "How to Log Out of a PKCS #11 Token"
description: "Log out of a PKCS #11 token with C_Logout in CryptokiStudio. See what happens to private keys, sessions, and running operations after you log out."
---

# Log Out of a PKCS #11 Token

Log out when you no longer need private objects, or when you want to change from **User** to **SO**. This dialog calls the PKCS #11 function `C_Logout`. The session stays open, so you can log in again without opening a new one.

![CryptokiStudio Logout dialog showing the selected slot and the OK and Cancel buttons](../images/logout_dlg.png)

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Module > Logout**, or press `Shift+T`.

If no slot is selected, the message **No slot selected** appears.

## Fields and buttons

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **OK** | Logs out and closes the dialog. |
| **Cancel** | Closes the dialog and keeps you logged in. |

## Steps

1. Check that **Slot Info** shows the right slot and `Login:Y`.
2. Click **OK**.

The dialog closes, and **Slot Info** in other dialogs shows `Login:N`.

## What happens next

- Private objects on the token are hidden until you log in again.
- Private session objects are deleted.
- The login is shared by all sessions this program has on the same token, so all of them are logged out.
- Object numbers you saw for private objects may no longer be valid. Select the key again after the next login.

## If it does not work

| Message or error | What to check |
|---|---|
| **OpenSession is required** | There is no open session on this slot. |
| `CKR_USER_NOT_LOGGED_IN` | You are already logged out. |

## Related pages

- [Login](LOGIN_DLG_EN.md): log in again or change role
- [Close Session](CLOSE_SESSION_DLG_EN.md): close the session as well
