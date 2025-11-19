In a rendering context, the barycentric coordinates are used to determine if a point is inside or outside a triangle, and to get the weights between the point and each vertex of the triangle. These weights are used later to several 

Barycentric coordinates are a way to express any point inside or outside a triangle as a weighted combination of the triangle three vertices. For a triangle with vertices A, B, and C, any point P can be expressed as:

`P = W0 · A + W1 · B + W2 · C`

Where:

- `W0,  W1,  W2` are the barycentric coordinates (weights)
- `W0 + W1 + W2 = 1` (the weights always sum to 1)

The resulting weights are also useful for several future operations like texturing.

The code below shows how the barycentric coordinates are calculated during the rendering:

```
float CalculateSignedArea(const Math::Vector2F& v1,
                          const Math::Vector2F& v2,
                          const Math::Vector2F& v3)
{
    return (v2.m_X - v1.m_X) * (v3.m_Y - v1.m_Y) - (v2.m_Y - v1.m_Y) * (v3.m_X - v1.m_X);
}

bool BarycentricInside(const Math::Vector2F& point, IWeights& weights) const
{
    // whole triangle area
    const float areaABC = CalculateSignedArea(m_Vertex[0], m_Vertex[1], m_Vertex[2]);

    // sub-triangles areas
    const float areaPBC = CalculateSignedArea(point,       m_Vertex[1], m_Vertex[2]);
    const float areaAPC = CalculateSignedArea(m_Vertex[0], point,       m_Vertex[2]);
    const float areaABP = CalculateSignedArea(m_Vertex[0], m_Vertex[1], point);

    // barycentric coordinates
    weights.m_W0 = areaPBC / areaABC;
    weights.m_W1 = areaAPC / areaABC;
    weights.m_W2 = areaABP / areaABC;

    return (weights.m_W0 >= 0 && weights.m_W1 >= 0 && weights.m_W2 >= 0);
}

```

The `BarycentricInside()` function will return `true` if the point is located inside the triangle. Also, the weights coordinates are provided, in order to use them later.

There is an available [demo](https://github.com/Jeanmilost/3D-Rasterization/tree/master/BarycentricCoords) which shows explicitly how the barycentric coordinates are calculated inside a triangle.

<img width="982" height="741" alt="BarycentricCoords" src="https://github.com/user-attachments/assets/d66ec961-a079-4cb0-a945-e50fdf40ecb2" />

[Return to Home](https://github.com/Jeanmilost/3D-Rasterization/wiki)