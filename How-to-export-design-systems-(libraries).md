# Exporting Figma Files with External Libraries

> 💡 This is an advanced feature of the Penpot Exporter Plugin, if this is the first time you use the plugin we recommend to first export a file without taking into account this guide.

> **New to Penpot?** If you are unfamiliar with how libraries work in Penpot, we recommend visiting the [Penpot Help Center: Design Systems & Libraries](https://help.penpot.app/user-guide/design-systems/libraries/) to learn the basics.

Starting with version **0.19**, the process for maintaining connections between a Figma file and its external library has been improved. By exporting the external libraries first and link them via their **Penpot URL**, you can ensure that component instances remain connected to the library in Penpot rather than becoming "orphan instances".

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

4. Copy the complete URL of your design system.

   > **URL Example:** `https://design.penpot.app/#/workspace?team-id=...&file-id=**115ba52a-c46a-8039-8007-6a781292e01a**&page-id=...`

<img width="1096" height="48" alt="Screenshot 2026-01-19 at 11 49 51" src="https://github.com/user-attachments/assets/81910db1-21f6-4ff8-8817-3cb7ca6c6a13" />

### Step 3: Link and Export Design Files

Once you have the URL from Penpot, you can export your design files. You can import as many files as you want that were linked to that design system; you just need to repeat this process for each one using the same URL.

1. In Figma, open the **Design File** that uses the library.

2. Open the Penpot plugin and navigate to the **External Libraries** section.

3. **Paste the URL** you copied from Penpot into the corresponding field.

<img width="553" height="452" alt="Screenshot 2026-01-19 at 11 52 38" src="https://github.com/user-attachments/assets/92cf14a2-ade8-4846-8e62-8756d13b0d2e" />

4. Export the design file.

5. **For multiple files:** Simply open any other Figma file that uses that same library, paste the **same File ID** into the plugin, and export.

### Step 4: Finalize in Penpot

1. Import your design file(s) into Penpot.

2. Open the files and verify that the components are correctly connected to your Design System via the **Assets** panel.