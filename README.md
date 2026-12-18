# Localizing ESP Mounter Pro

> **Original work and credits**
>
> **Micky1979** created [ESP Mounter Pro](https://www.insanelymac.com/forum/files/file/566-esp-mounter-pro/). The original page credits **Micky1979 and InsanelyMac**. This guide contributes a Spanish localization example for the existing application.

[![focus · Spanish](https://img.shields.io/badge/focus-Spanish-166b72?style=flat)](https://github.com/kaoskinkae/ESP-Mounter-translate#readme)

This example translates the **Run at login** control into Spanish. The interface text changes while the control's object ID stays the same.

## macOS Tahoe

The original ESP Mounter Pro failed to mount an EFI on the guide maintainer’s Tahoe setup. [StefanAlMare](https://github.com/StefanAlMare/ESP-Mounter-Pro-Tahoe-Patch) published a compatibility patch for Micky1979’s 1.9.1 and later developed the separate ESP Mounter Pro Tahoe app. This localization guide covers the original interface.

[Compare EFI mounting tools and Tahoe support](https://github.com/kaoskinkae/MagicEFIPlus/blob/main/COMPARISON.md)

## Find the object ID

1. Work on a copy of ESP Mounter Pro. Editing resources can invalidate the app signature, and updates may overwrite local changes.
2. Choose **Show Package Contents** in Finder and locate `Contents/Resources/Base.lproj/MainMenu.nib`.
3. Inspect the nib in Hex Fiend. Search for the English label and record the control class and object ID. IDs may change between builds.

## Create the Spanish strings file

In `Contents/Resources/`, create `es.lproj/MainMenu.strings`. Open the file in Xcode and add the translation for the matching control.

```text
/* Class = "NSButtonCell"; title = "run at login"; ObjectID = "vFA-sV-1q0"; */
"vFA-sV-1q0.title" = "Ejecutar al iniciar sesión";
```

Repeat for each label using its own ID. Relaunch the copy with Spanish selected and verify that the checkbox still changes the same setting. Restore the original app if the modified copy fails to open.

## Visual walkthrough

![AppIcon](https://github.com/user-attachments/assets/6f47e620-4947-431b-8dc4-f4432b8a7b83)

![Screenshot](https://github.com/user-attachments/assets/17bd2022-cb76-4d5a-a2e6-33c00dcfd032)

![Screenshot](https://github.com/user-attachments/assets/f4d07d29-3f62-4ef3-9267-0f66f644d26c)

![Screenshot](https://github.com/user-attachments/assets/7caadd36-2331-42ef-a000-509817b57670)

![Screenshot](https://github.com/user-attachments/assets/6bd0df7d-e3f6-46aa-aa80-01fbeca401c1)

The Hackintosh Spain YouTube channel also covers this process in Spanish.

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
