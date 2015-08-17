````csharp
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

## Joint Mode
Mode, used during animation?

* 0 - 2 normal ?
* 3 - 6 normal + roll 90 degrees
* 7 - 255 absolute, different angles