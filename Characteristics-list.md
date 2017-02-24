1. handle: `0x0002`, char properties: `0x0a`, char value handle: `0x0003`, uuid: `00002a00-0000-1000-8000-00805f9b34fb`

2. handle: `0x0004`, char properties: `0x02`, char value handle: `0x0005`, uuid: `00002a01-0000-1000-8000-00805f9b34fb`

3. handle: `0x0006`, char properties: `0x02`, char value handle: `0x0007`, uuid: `00002a04-0000-1000-8000-00805f9b34fb`

4. handle: `0x000b`, char properties: `0x04`, char value handle: `0x000c`, uuid: `0000ffe9-0000-1000-8000-00805f9b34fb`

    Allow you to control the light and set the color. To do that, you must call the handle `0x000c` with a value like `0x56` (magic number) followed by hexadecimal rgb color (like '\0x42\0xa1\0xc3').

    You can also use what they call the "Warm light" property in the app that is a strong white / yellow light, stronger that any value you may get by setting rgb color. The request is `0x56` followed by '\0x00\0x00\0x00' followed by the intensity between `0x00` and `0xFF`

5. handle: `0x000e`, char properties: `0x10`, char value handle: `0x000f`, uuid: `0000ffe4-0000-1000-8000-00805f9b34fb`


