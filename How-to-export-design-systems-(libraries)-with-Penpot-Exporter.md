## Exporting a Figma File Connected to a Library

When exporting a Figma file that is connected to a library and importing it into Penpot, **the main components from the library will be added to a separate page** within the design file, named **“External Components.”** You can use the main components to modify instances or push changes from an instance to the main components. 

The color and text styles from the library will also be available in the file. However, variables will not be saved as this feature is currently not available in Penpot, though their values will still be visible.

👉 Before exporting, ensure that all the libraries you want to include in the file are added to the Assets panel in Figma. If any libraries are missing, the main components from those libraries will lose their connection to the instances once the file is imported into Penpot.

## Exporting a Library

When exporting a library, the file will retain its page structure, components, variants (displayed as main components) and local styles (colors and texts). Although variables will not be saved, their values will still be visible in Penpot.

To use the file as a shared library in Penpot, follow these steps:

1. Select “Assets” in the tab bar on the left side of the canvas.
2. Select “Libraries” and publish the file as a library.

For more information, visit [Penpot's help center](https://help.penpot.app/user-guide/libraries/#shared-libraries) to learn more about shared libraries. Once published, you can use it as a design system for other Penpot files 😊