Welcome to the sm64ex-ios wiki!

4. install gcc: brew install gcc

Copying SDL2 Libraries 

that part need another little (but significant!) fix, without which project not been compiled.

Create a working directory, you can call it whatever you want
Inside that directory, create a folder called **ioslib**. Inside **ioslib**, create a folder called include and another called lib
Paste libSDL2.a and libSDL2main.a into lib
Navigate back to your SDL2-2.x.x folder you extracted earlier and copy the include folder and paste it inside **ioslib**/include. Rename it to SDL2.
Your folder structure should look like this:

ioslib/
|
├── include/
|   |  
│   ├── SDL2/
|      |
│      └── <All of SDL2's include files>
|
└── lib/
    |
    ├── libSDL2.a
    |
    └── libSDL2main.a



