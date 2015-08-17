````csharp
Joint Section
for number of joints in skeleton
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