During the rendering, it is necessary to know if a pixel belonging to a triangle is in front or behind another already drawn pixel, belonging to another triangle, and located at the same position on the canvas.

A solution to this issue is to compare the pixel Z value with a Z-Buffer. It's simply an array of float values, of the same size as the canvas.

```
// create the z buffer
m_pZBuffer = new float[(std::size_t)m_Width * (std::size_t)m_Height];
```

Every time a pixel need to be drawn, its Z value (kept while the [space transformation](https://github.com/Jeanmilost/3D-Rasterization/wiki/Space-transformation) was applied) is compared to the Z-Buffer content for the same location. If the Z value is smaller than the Z-Buffer value, the pixel is drawn and the Z-Buffer content is updated. If the value is higher, the pixel is discarded.

```
// interpolate 1/z
const float invZ = rasterPoly.m_Vertex[0].m_Z * w0 +
                   rasterPoly.m_Vertex[1].m_Z * w1 +
                   rasterPoly.m_Vertex[2].m_Z * w2;

// convert back to z for depth testing
const float z = 1.0f / invZ;

// calculate the pixel index to draw on the render buffer
const std::size_t pixelIndex = y * m_Width + x;

// depth test
if (z >= m_Near && z <= m_Far && z < m_pZBuffer[pixelIndex])
{
    // update depth buffer
    m_pZBuffer[pixelIndex] = z;

    ...
}
```

[Return to Home](https://github.com/Jeanmilost/3D-Rasterization/wiki)