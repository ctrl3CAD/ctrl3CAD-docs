# Getting started

A plate with a boss, a bore and four bolt holes, and its drawing. About ten minutes.

![The finished part](images/part.jpg)

## The window

- **Top:** tabs with the tools: Features, Sketch, Assembly, Piping and so on. Hold the mouse over an icon to read its name.
- **Left:** the tree of the document and, under it, **Parameters** of what is selected.
- **Right:** the library of standard parts, materials and looks.
- **Middle:** the model. Turn it with the middle mouse button, move it with the right one, zoom with the wheel; **F** shows it whole.

Language, units and standards are in **Tools > Settings**.

## 1. The plate

1. **File > New Part**.
2. Click **Top Plane** in the tree and then **Sketch**. The view turns to face the plane.
3. Choose **Rectangle** and click two corners around the origin.
4. Choose **Smart Dimension**, click a long side, click where the text goes and type `160`. Do the same with a short side: `100`.
5. Click the green tick in the corner, or press Enter. The sketch stays selected.
6. Choose **Extrude** and type `16`.

## 2. The boss

1. Click the upper face of the plate, then **Sketch**.
2. Draw a **Circle** in the middle and dimension it: `80`.
3. Leave the sketch, choose **Extrude** and type `34`.

## 3. The bore

1. Click the top of the boss, then **Sketch**, and draw a circle of `36`.
2. Leave the sketch, choose **Cut** and let it go through everything.

## 4. The bolt holes

1. Click the upper face of the plate, then **Sketch**. Draw a circle where each hole goes; its centre is what counts.
2. Leave the sketch and choose **Hole**. Give the diameter, `11`, and a counterbore, `18` wide and `7` deep.

## 5. Material and mass

Give the part **Cast iron** in **Materials** on the right. **Evaluate > Volume and Mass** says how much it weighs.

Save it with **File > Save**.

## 6. The drawing

1. With the part open, choose **File > New Drawing**. The views are laid out by the standard.
2. Click a view and choose **Auto Dimension** from the menu of the right mouse button. Drag the dimensions where they read best.
3. Fill in the title block under **Parameters**.
4. Export it as PDF, DXF or DWG.

![The drawing](images/drawing.jpg)

## Next

- Open the [examples](https://github.com/ctrl3CAD/ctrl3CAD-examples); this part is the first of them.
- Put parts together: [Assemblies](assemblies.md).
- Take motors, gearboxes and robots from the [library](library.md).
