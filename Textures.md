**First discovery:** In the CLUT map the index 0 is considered Alpha in the texture. It's safe to assume all indices with 0 are alpha. No instances of this have ever been wrong.

***

**Second discovery:** During color palette construction the 16bit color is A1B5G5R5. A1 however is NOT alpha, as mentioned above 0 index is consistently alpha, and the Alpha bit pixels DO NOT align with the alpha of index 0. The alpha bit is assumed to align with something else, but what, is as of yet, unknown...

***

**Third discovery:** Texture palettes do not display properly on textures with odd numbers because the palettes are no longer synced after the first palette... Why? An early stage fix seems to be offsetting the odd palettes by
 
 * subtracting [(palette color count) / 3] 

this leads to most items working. Additionally you can also fix palette 5 by offsetting it by 

 * subtracting [(palette color count) / 1.5f]. 

This tends to line most things up but there is still a number of areas showing the pink color....

***

**Forth discovery:** PINK... Pink (248, 0 248, 255) show up in almost every color palette, but it's significance is unknown. I assume all palettes are multiples of 2 (48, 96, ect..) and Pink is a filler color, it could have been used by the programmers to denote packing and unpacking issues during testing. Thus they fill the extra slots with Pink and if any tester sees the pink pixels they known something is wrong. With the above fixes however the pink pixels still show up and thus we know something is still missing.... but what?

***

**Solution:** Handle and Blade. The solution to the weapon palettes is as follows. 
colorsPerPalette / 3 read from the beginning of the stream is the palette for the handle of the weapon, store this as it will never change (per weapon). The remaining stream contains the color LUTs for 7 different blade types. Create a new palette for each one. Preload each palette\ it with the handle as every weapon requires a handle LUT, again this is the first 1/3 of the LUT (ALWAYS). Now read the remaining 2/3 from the stream and write that into the remaining space of the palette.
