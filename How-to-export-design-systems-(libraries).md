# Exporting Figma Files with External Libraries

Starting with version **0.19**, the process for maintaining connections between a Figma file and its external library has been improved. By using a **File ID linking system**, you can ensure that component instances remain connected to the library in Penpot rather than becoming "orphan instances."

> **New to Penpot?** If you are unfamiliar with how libraries work in Penpot, we recommend visiting the [Penpot Help Center: Design Systems & Libraries](https://help.penpot.app/user-guide/design-systems/libraries/) to learn the basics.

### Step 1: Synchronize Figma Files

Before starting the export, ensure that the connection in Figma is perfectly in sync:

* Open the **Design System** file and all **Design Files** you intend to export.

* **Check for Pending Updates:** Ensure all library changes are published and that your design files have accepted all pending updates. Both files must be in their latest state.

For the **Design System**:
<br /><img width="768" height="172" alt="Screenshot 2026-01-14 at 15 52 46" src="https://github.com/user-attachments/assets/a1001936-9067-438c-b1ad-b78ec65696f0" />

For the **normal files** using the Design System:
<br /><img width="767" height="649" alt="Screenshot 2026-01-14 at 15 50 27" src="https://github.com/user-attachments/assets/44aa6ce5-f482-47fc-8ee3-7e3c9edad240" />

### Step 2: Export and Import the Design System

The library must exist in Penpot before you can link design files to it.

1. Run the Penpot plugin on your **Design System** file in Figma and export it.

2. Import this file into Penpot.

3. Open the file in Penpot and look at your browser’s address bar.

4. **Copy the File ID:** Locate the `file-id=` parameter in the URL and copy the alphanumeric string following it.

   > **URL Example:** `https://design.penpot.app/#/workspace?team-id=...&file-id=**115ba52a-c46a-8039-8007-6a781292e01a**&page-id=...`
   >
   > **The ID you need:** `115ba52a-c46a-8039-8007-6a781292e01a`

<img width="1398" height="54" alt="Screenshot 2026-01-14 at 15 55 33" src="https://github.com/user-attachments/assets/44da8b4d-7199-4c6e-9806-2f8c4b3218f1" />

### Step 3: Link and Export Design Files

Once you have the File ID from Penpot, you can export your design files. You can import as many files as you want that were linked to that design system; you just need to repeat this process for each one using the same ID.

1. In Figma, open the **Design File** that uses the library.

2. Open the Penpot plugin and navigate to the **External Libraries** section.

3. **Paste the File ID** you copied from Penpot into the corresponding field.

<img width="548" height="441" alt="Screenshot 2026-01-14 at 15 56 43" src="https://github.com/user-attachments/assets/a056fda8-2f11-4671-980e-bf674e90991f" />

4. Export the design file.

5. **For multiple files:** Simply open any other Figma file that uses that same library, paste the **same File ID** into the plugin, and export.

### Step 4: Finalize in Penpot

1. Import your design file(s) into Penpot.

2. Open the files and verify that the components are correctly connected to your Design System via the **Assets** panel.