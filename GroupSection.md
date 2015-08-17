A group identifies a sequence of vertices that are weighted to a bone.
````csharp
for number of groups
    // The bone all vertices in the group or weighted too
    0x00 - 0x02 ushort JointID
    // the vertices weighted to the bone. The next vertex (if applicable) is the first vertex for the next group.
    0x02 - 0x02 ushort LastVertex
````

