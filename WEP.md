````csharp
WEP HEADER (0x50) 80 bytes long
0x00 - 0x04 ulong Magick "H01."
0x04 - 0x01 byte NumberOfJoints
0x05 - 0x01 byte NumberOfGroups
0x06 - 0x02 ushort NumberOfTriangles
0x08 - 0x02 ushort NumberOfQuads
0x0A - 0x02 ushort NumberOfPolygons
0x0C - 0x04 ulong PointerToTexture
0x010 - 0x30 // 32 bit alignment padding
0x40 - 0x04 ulong Relative Pointer to Texture Section
0x44 - 0x04 ulong Relative Pointer to Group Section
0x48 - 0x04 ulong Relative Pointer to Vertices Section
0x4C - 0x04 ulong Relative Pointer to Polygon Section
````
````csharp
Joint Section
for number of joints
    0x00 - 0x02 ushort BoneLength
    0x02 - 0x02 // SKIP Padding
    0x04 - 0x01 sbyte ParentID
    0x05 - 0x01 sbyte X
    0x06 - 0x01 sbyte Y
    0x07 - 0x01 sbyte Z
    0x08 - 0x01 sbyte JointMode
    0x08 - 0x01 // Unknown
    0x09 - 0x06 // Padding? Always 0?
````
````csharp
Groups Section
for number of groups
    0x00 - 0x02 ushort JointID
    0x02 - 0x02 ushort LastVertex
````
````csharp
Vertices Section
for number of vertices (Use groups to calculate total vertices)
    0x00 - 0x02 short X
    0x02 - 0x02 short Y
    0x04 - 0x02 short Z
    0x06 - 0x02 // Skip padding to 8 byte alignment
````
````csharp
Polygon Section
for number of polygons
    0x00 - 0x01 byte PolygonType (0x24 = Triangle 0x2C = Quad)
    0x01 - 0x01 byte Size
    0x02 - 0x01 byte BaceFaceMode (0x04 => Front, 0x04 => Back)
    0x03 - 0x01 byte// Unknown possible alpha or normal?
    0x04 - 0x02 ushort Vertex1 / 4
    0x06 - 0x02 ushort Vertex2 / 4
    0x08 - 0x02 ushort Vertex3 / 4
    if PolygonType is Quad
        0x0A - 0x02 ushort Vertex4 / 4
    0x0A - 0x01 byte U1
    0x0B - 0x01 byte V1
    0x0C - 0x01 byte U2
    0x0D - 0x01 byte V2
    0x0E - 0x01 byte U3
    0x0F - 0x01 byte V3
    if PolygonType is Quad
        0x10 - 0x01 byte U4
        0x11 - 0x01 byte V4
````