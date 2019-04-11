## Create an Eagle Library

### From Scratch

**Packages/Footprints**

*Tip: when placing things around, use Properties - on the right click - to accurately place them*
1. Placing pads correctly;
2. Add an origin point on the first pad;
3. On Mechanical Data, check the dimensions of the board to draw them;

**Symbols**

Read the datasheet on Pin Configuration. Place and name them; then change their properties depending on their functionalities.

Reference: Autodesk [tutorial, part 2](https://www.autodesk.com/products/eagle/blog/library-basics-part-2-creating-first-symbol-autodesk-eagle/)

**Device**

Device is the union of symbols and packages.

Reference: Autodesk [tutorial, part 3](https://www.autodesk.com/products/eagle/blog/library-basics-part-3-creating-first-device-autodesk-eagle/)

### From a schematics

Load the schematics, and open it. Click on File > Run ULP... > exp-librs (export from drawings)

This should create the library automatically.
