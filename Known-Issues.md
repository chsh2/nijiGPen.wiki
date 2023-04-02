There are a number of limitations in different aspects. Some of them are unfinished features of the add-on and may be improved in future releases, and some others are due to Blender's own design, which may be different from similar graphics software. This page will track all problems found so far.

---

### 2D Working Plane

- Most of operators assume that the user is painting in a 2D plane. If the painting is in 3D, the depth information may not be preserved after an add-on operation.
- Currently, only the X-Y, X-Z or Y-Z plane can be selected as the working plane. To use operators in other planes, it is recommended to rotate the Grease Pencil object (without applying the rotation).

---

### Shape of a Stroke

- Please avoid using self-overlapping strokes. Unlike common vector formats such as SVG, Blender does not define a [fill rule](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/fill-rule) and the rendering of the overlapping parts cannot be guaranteed.
- Most operators ignore the overlapping parts automatically, but sometimes it also causes crashes. To eliminate these parts, you can use the Offset operator with a value of zero.

<img src="https://user-images.githubusercontent.com/110356534/229329044-694e2506-45ab-4e60-a582-05499ef2d61c.png" width=75% height=75%>

- It is also recommended not to have too few points or unevenly distributed points along the stroke, as this can lead to poor quality mesh generation or line cleanup results. The Resample button in the add-on panel can be used to quickly redistribute the stroke points.

---

### Hole

- Blender does not allow holes in a stroke, but some add-on operators like Boolean, Offset and SVG Paste can result in holes. In such cases, the corresponding geometry will be created, but will not be transparent.
- To display holes in Grease Pencil, Blender provides with the holdout property in its [material setting](https://docs.blender.org/manual/en/latest/grease_pencil/materials/properties.html). The add-on also has a Hole Holdout operator to automatically set this property for shapes inside other shapes.

<img src="https://user-images.githubusercontent.com/110356534/229329050-43e99efa-2630-4845-92d9-c7e512080120.png" width=75% height=75%>

- In addition, the mesh generation function of the add-on (currently only for the interpolation method) can turn the strokes with the holdout property into real holes in the mesh.

---

### Vertex Group

- After some operators, including Boolean, Offset, and Line Cleanup, the weights of vertex groups are not preserved. If you need them for modifiers or rigging, it is recommended to assign weights after using this add-on.


***

(All emojis designed by [OpenMoji](https://openmoji.org/) – the open-source emoji and icon project. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/#))