Use the VS 2015 community edition, available here https://www.visualstudio.com/vs/community/

Open an .fs file in the installed editor and it should prompt you to install the F# language support

Once you install that, it will probably restart and then you can open your .fs file again.

It's a good idea to then install the Visual F# PowerTools, which you can do by going to the "Tools", "Options", "Extensions and updates",  "Online" and searching there for "Visual F# Power Tools": https://visualstudiogallery.msdn.microsoft.com/136b942e-9f2c-4c0b-8bac-86d774189cff

Thereafter, you should have what you need for editing F# in Visual Studio. 

Open src/VS/FStar.sln to start working on the compiler sources.

See also https://github.com/FStarLang/FStar/blob/master/INSTALL.md#on-windows-7810


