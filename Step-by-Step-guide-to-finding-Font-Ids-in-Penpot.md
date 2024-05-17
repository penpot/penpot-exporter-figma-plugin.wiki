### **Step 1: Import Fonts into Penpot**

Start by importing all the custom fonts detected in your Figma file into Penpot. You can learn how to do this by following the detailed instructions provided [here](https://help.penpot.app/user-guide/custom-fonts/).

### **Step 2: Create a New Project in Penpot**

Once your fonts are imported, create a new project in Penpot. In this new project, add text elements using the fonts you've just imported to ensure they are active and available for use.
<img width="1273" alt="step2" src="https://github.com/penpot/penpot-exporter-figma-plugin/assets/165997885/ff14e2d9-fcc3-49fc-ad60-4d41ca5b07b2">


### **Step 3: Inspect Element**

Navigate to a space outside the design canvas in Penpot, and use the right-click (or **`Ctrl`** + click for Mac users) to open the context menu. From the menu, select “Inspect” to open the developer tools panel.
<img width="917" alt="step3" src="https://github.com/penpot/penpot-exporter-figma-plugin/assets/165997885/62eed7d8-b543-4fc7-8c2f-c8581ea7f711">


### **Step 4: Locate the Font ID**

In the developer tools panel, ensure you are on the "Elements" tab. Use the search function (**`Ctrl`** + **`F`** on Windows/Linux, **`Cmd`** + **`F`** on Mac) to look up a specific font name that you've imported. This will highlight the HTML elements where this font is applied.
![step4](https://github.com/penpot/penpot-exporter-figma-plugin/assets/165997885/1a16c206-9a93-448e-8686-b75b0285dd07)


### **Step 5: Copy the Font ID**

Once you find the font name within the code, look for a font ID nearby, typically formatted as part of a class or an ID attribute following the prefix “custom-”. Be sure to copy only the unique identifier that follows this prefix.
![step5](https://github.com/penpot/penpot-exporter-figma-plugin/assets/165997885/aa780f65-cb4c-4adf-bb7d-402b117fef61)


### **Step 6: Use the Font ID in Figma**

Switch back to your Figma file, where the Penpot Exporter plug-in is activated. Paste the copied font ID into the appropriate field within the plug-in interface, matching it with the corresponding font.

### **Step 7: Repeat for Each Font**

For each font you have uploaded to Penpot, repeat steps 3 through 6. This ensures that all your custom fonts are correctly identified in the Penpot Exporter plug-in. 

### **Step 8: Export Your Design**

With all font IDs correctly linked, you can now export your design file from Figma using the Penpot Exporter plug-in, and your design will maintain its intended typography in Penpot.

Enjoy your beautifully designed project in Penpot, now seamlessly integrated with all your custom fonts! 🥳