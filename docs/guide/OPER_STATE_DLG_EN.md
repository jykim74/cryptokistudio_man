---
title: "Save and Restore a PKCS #11 Operation State"
description: "Save and restore a running PKCS #11 operation with C_GetOperationState and C_SetOperationState in CryptokiStudio. A guide for developers and testers."
---

# Save and Restore an Operation State

PKCS #11 can save the state of an operation that is not finished, such as a hash that is half done, and continue it later. This dialog lets you test that feature. It is meant for developers and testers of PKCS #11 libraries, and many tokens do not support it.

![CryptokiStudio Operation State dialog with the state box, the Enc Key and Auth Key fields, and the PKCS #11 function buttons](../images/oper_state_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Operation State**, or press `Ctrl+Shift+O`.

If no slot is selected, the message **No slot selected** appears.

## Fields

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Operation State** | The saved state in hex. The small box shows its length in bytes. You can also paste a state here. |
| **Enc Key** | The object handle of the key for a saved encryption or decryption. |
| **Auth Key** | The object handle of the key for a saved signature, MAC, or verification. |

!!! note "Enter key handles as decimal numbers"
    **Enc Key** and **Auth Key** show the hint **Hex value**, but CryptokiStudio reads them as decimal numbers. Enter the handle exactly as it appears in the **Object** column of the main window. Leave both empty for a hash, because it has no key.

## Buttons

| Button | PKCS #11 function | What it does |
|---|---|---|
| **GetOperationState** | `C_GetOperationState` | Reads the state of the running operation into the box. |
| **SetOperationState** | `C_SetOperationState` | Sends the state in the box back to the session. |
| **GetFunctionStatus** | `C_GetFunctionStatus` | An old function for parallel calls. |
| **CancelFunction** | `C_CancelFunction` | An old function for parallel calls. |

Current PKCS #11 libraries answer **GetFunctionStatus** and **CancelFunction** with `CKR_FUNCTION_NOT_PARALLEL`. This is normal and not a fault.

## Restore a state

1. Open a session on the same token.
2. Paste the saved state into **Operation State**.
3. Enter **Enc Key** or **Auth Key** if the operation used a key.
4. Click **SetOperationState**. The message **SetOperationState execution successful** appears.

If the call fails, the box is cleared. Keep a copy of the state elsewhere.

## If it does not work

| Message or error | What to check |
|---|---|
| `CKR_OPERATION_NOT_INITIALIZED` | No operation is running in this session, so there is no state to save. |
| `CKR_STATE_UNSAVEABLE` | The token cannot save this operation. |
| `CKR_FUNCTION_NOT_SUPPORTED` | The library does not support operation states. |
| `CKR_BUFFER_TOO_SMALL` | Some libraries return this for **GetOperationState** in version 1.0.0 of CryptokiStudio. |
| `CKR_SAVED_STATE_INVALID` | The state is damaged or belongs to another token. |
| `CKR_KEY_NEEDED` | Enter the key handle in **Enc Key** or **Auth Key**. |
| `CKR_KEY_CHANGED` | The key is not the one used when the state was saved. |

## Related pages

- [Digest](DIGEST_DLG_EN.md): run a hash in several steps
- [Signature](SIGN_DLG_EN.md): run a signature in several steps
- [Type Name](TYPE_NAME_DLG_EN.md): look up an error code
