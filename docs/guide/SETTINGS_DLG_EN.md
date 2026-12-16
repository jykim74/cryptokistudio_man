---
title: "CryptokiStudio Settings"
description: "Change CryptokiStudio settings: language, font, log level, device mechanisms, file chunk size, and the number of PKCS #11 objects shown in each list."
---

# CryptokiStudio Settings

Use this dialog to change how CryptokiStudio looks and works. Choose **Help > Settings** to open it. You do not need to load a library.

![CryptokiStudio Settings dialog on the Base tab with the update, log, device mechanism, object count, and font settings](../images/settings_dlg.png)

## Base tab

| Setting | Default | What it does |
|---|---|---|
| **Check for updates automatically** | | Looks for a new version when the program starts. Not shown on Linux. |
| **Show log tab at startup** | Off | Shows the log panel when the program starts. Needs a license. |
| **Use Device Mechanism** | Off | Shows only the mechanisms your token reports, instead of the built-in list. Needs a license. |
| **Max objects to find** | `10` | The largest number of objects to read for each list. |
| **Font Family** | | The font of the program. Restart to see the change. |
| **Show only valid object values** | Off | Hides attributes the token cannot return, so the object details are shorter. Needs a license. |

!!! tip "Some keys are missing from a list?"
    CryptokiStudio reads only 10 objects for each list by default. Raise **Max objects to find**, for example to `100`.

### When to turn on Use Device Mechanism

Turn it on for daily work with one token, so that you see only mechanisms that can work. Leave it off to test how a library answers to a mechanism it does not report.

## Advanced tab

| Setting | Default | What it does |
|---|---|---|
| **Language** | | The language of the program. Restart to see the change. |
| **Use fixed hex area** | Empty | The number of characters in each line of a hex value: 8, 16, 32, 64, 80, or 100. Leave it empty for no fixed width. |
| **Log Level** | Info | How much is written to the log: **None**, **Error**, **Info**, **Warn**, or **Debug**. Needs a license. |
| **File Read Chunk Size** | `1024` | How many bytes are read at a time when you hash, sign, or encrypt a file. Needs a license. |

**Debug** writes the details of each PKCS #11 call. It helps to find problems, but the log can get very long.

A larger chunk size, such as `65536`, can make large files much faster, because fewer calls go to the token. If the token reports an error, use a smaller value.

## Buttons

| Button | What it does |
|---|---|
| **OK** | Saves the settings. If you changed the language, you are asked to restart. |
| **Cancel** | Closes the dialog without saving. |
| **Restore defaults** | Resets all settings after you confirm, and offers to restart. Your license is not removed. |

## Related pages

- [HSM Manager](HSM_MAN_DLG_EN.md): see keys and certificates
- [License Information](LCN_INFO_DLG_EN.md): unlock the settings that need a license
- [Main Window](MAINWINDOW_EN.md): read the log
