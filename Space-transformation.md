In a 3D rendering, the space transformation is a process which converts the vertice of a polygon in a 3D scene onto a 2D canvas.

![Space Transform](https://github.com/user-attachments/assets/636c7a9e-3bcc-4ea1-8a37-49e0f15d88f5)

The main steps of a space transformation are:
- Clip space: Transform the polygon vertice by the model, view and projection matrices
- Normalized Device Coordinates: Transform the resulting vertices from 3D coordinates to 2D coordinates
- Screen space: Transform the resulting 2D coordinates ([-1, 1]) to screen space ([0, width/height])

# Clip space
The first step to transform the vertice is to put them in the clip space, which is a 4D homogeneous coordinates space. In a such space, each vertex is treated as a 4D vector with w = 1.

To achieve that, each polygon vertex is transformed by the combinated model, view and projection matrices, as shown below:
Vector3 transformedVertex = model.Multiply(view).Multiply(projection).Transform(vertex)

The resulting vertex is thus put in the clip space.

# Normalized Device Coordinates

Work in progress...
