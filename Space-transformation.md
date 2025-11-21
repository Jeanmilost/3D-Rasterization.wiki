In a 3D rendering, the space transformation is a process which converts the vertices of a polygon in a 3D scene onto a triangle in a 2D canvas.

![Space Transform](https://github.com/user-attachments/assets/636c7a9e-3bcc-4ea1-8a37-49e0f15d88f5)

The main steps of a space transformation are:
- Clip space: Transform the polygon vertices by the model, view and projection matrices
- Normalized Device Coordinates: Transform the resulting vertices from 3D coordinates to 2D coordinates
- Screen space: Transform the resulting 2D coordinates ([-1, 1]) to screen space ([0, width/height])

The result of the process is a triangle where each vertices are located onto a canvas.

# Clip space
The first transformation to apply is to put the vertices in the clip space, which is a 4D homogeneous coordinates space. In a such space, each vertex is treated as a 4D vector with w = 1.

To achieve that, each polygon vertex is transformed by the combinated model, view and projection matrices, as shown below:
`Vector3 transformedVertex = model.Multiply(view).Multiply(projection).Transform(vertex)`

The resulting vertex is thus put in the clip space.

# Normalized Device Coordinates

Once in the clip space, the vertex is transformed from a 3D to a 2D coordinate by dividing the vertex x and y coordinates by the z coordinate.

![Normalized Device Coordinates](https://github.com/user-attachments/assets/9cc2b466-93df-4d8d-9620-66cb00e9fafc)

```
// perspective divide, convert from clip space to NDC (Normalized Device Coordinates)
ndc.m_X = transformed.m_X / transformed.m_Z;
ndc.m_Y = transformed.m_Y / transformed.m_Z;
ndc.m_Z = transformed.m_Z;
```

**NOTE** Although the resulting vertex applies to a triangle, and is thus a 2D coordinate, the z coordinate is kept to be applied later on the [Z-Buffer](https://github.com/Jeanmilost/3D-Rasterization/wiki/Z%E2%80%90Buffer).

# Screen space

Now the vertex was transformed to a 2D coordinate, but the point is in an orthogonal (i.e. [-1, 1]) coordinate system. However the screen space coordinate system is a Canvas, where the center is the left and top corner (i.e. [0, width/height]). So the last step of the space transformation is to convert the vertex from the NDC system to the screen space system. This is achieved by the code below.

```
// convert from NDC [-1, 1] to screen space [0, width/height]
Math::Vector3F screen;
screen.m_X = (ndc.m_X + 1.0f) * 0.5f * (float)m_Width;
screen.m_Y = (1.0f - ndc.m_Y) * 0.5f * (float)m_Height; // flip Y
screen.m_Z = ndc.m_Z;                                   // keep depth for z-buffer
```

# Output

The result of a space transformation is a triangle, which the vertices are located onto the canevas. The z coordinate was kept, however, in order to process the Z-Buffer test later.

# Demo project

There is a small [demo project](https://github.com/Jeanmilost/3D-Rasterization/tree/master/SpaceTransform) which shows a 3D starfield. Each star is transformed by a space transformation and drawn on a GDI canvas.

<img width="982" height="741" alt="SpaceTransform" src="https://github.com/user-attachments/assets/98bc5034-291a-424a-aae0-350b01fd62f2" />

[Return to Home](https://github.com/Jeanmilost/3D-Rasterization/wiki)