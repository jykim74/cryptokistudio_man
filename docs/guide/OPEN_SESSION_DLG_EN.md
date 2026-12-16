---
title: "How to Open a PKCS #11 Session"
description: "Open a PKCS #11 session with C_OpenSession in CryptokiStudio. Learn when to use read-only or read/write flags and how to fix common session errors."
---

# Open a PKCS #11 Session

A session is the connection between CryptokiStudio and a token. You need one before you can log in, list private objects, create keys, or run any cryptographic operation. This dialog opens a session with the PKCS #11 function `C_OpenSession`.

![CryptokiStudio Open Session dialog with the CKF_SERIAL_SESSION and CKF_RW_SESSION flags ticked](../images/open_session_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Module > Open Session**, or press `Shift+O`.

If no slot is selected, the message **No slot selected** appears.

You can also right-click a slot in the tree and choose **OpenSession**.

## Fields and flags

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **CKF_SERIAL_SESSION** | Required by PKCS #11 for every session. Ticked by default. Leave it ticked. |
| **CKF_RW_SESSION** | Opens a read/write session. Ticked by default. Clear it for a read-only session. |

### Read/write or read-only?

| Session type | Use it to |
|---|---|
| **Read/write** | Create, change, or delete objects stored on the token, set PINs, or log in as Security Officer. |
| **Read-only** | Look at objects and run operations without changing what is stored on the token. |

## Buttons

| Button | What it does |
|---|---|
| **OpenSession** | Opens the session with the flags you selected. |
| **WaitForSlotEvent** | Calls `C_WaitForSlotEvent` and shows the result code. Use it to test whether the library reports a token being inserted or removed. |
| **Close** | Closes the dialog without opening a session. |

## Steps

1. Check that **Slot Info** shows the slot you want.
2. Leave both flags ticked, unless you want a read-only session.
3. Click **OpenSession**.

When it works, the message **OpenSession execution successful** appears, the slot icon changes, and **Slot Info** in other dialogs shows the new session number.

!!! warning "WaitForSlotEvent can block"
    The call is sent without the "do not block" flag. With some libraries the window stops responding until a token is inserted or removed.

## If it does not work

| Error | What to check |
|---|---|
| `CKR_SESSION_PARALLEL_NOT_SUPPORTED` | **CKF_SERIAL_SESSION** is not ticked. |
| `CKR_TOKEN_NOT_PRESENT` | The slot is empty. Insert the token or choose another slot. |
| `CKR_TOKEN_NOT_RECOGNIZED` | The token is not initialized or not supported. See [Initialize Token](INIT_TOKEN_DLG_EN.md). |
| `CKR_TOKEN_WRITE_PROTECTED` | The token is read-only. Clear **CKF_RW_SESSION**. |
| `CKR_SESSION_COUNT` | The token has too many open sessions. Close some first. |

## Related pages

- [Login](LOGIN_DLG_EN.md): the usual next step
- [Close Session](CLOSE_SESSION_DLG_EN.md): end the session when you finish
- [Type Name](TYPE_NAME_DLG_EN.md): look up an error code
