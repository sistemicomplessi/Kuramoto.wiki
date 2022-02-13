# Using SFML without an IDE on Windows
## Download the latest SFML
### 1) Knowing which version of gcc you're using
Here are two ways to know wich version of gcc you're using. If you use VScode, I reccomend to use the second option.
1. To determine what version of gcc you're on, in windows command prompt, type `gcc --version`, this should output you what version of gcc you have. If it is an invalid command, you may want to install gcc (MinGW), plenty of [tutorials](https://code.visualstudio.com/docs/cpp/config-mingw) out there. Make sure mingw's bin is inserted in the windows environmental variable pathing - this enables you to use gcc directly from command prompt (or include the pathing everytime - not recommended).
2. Another way to understand if you're using a 32 or 64 bit compiler, is through VScode. Open VScode and open C/C++ configuration UI by running the command `C/C++:Edit Configurations(UI)` from the Command Palette (which can be open with `Ctrl + Shift + P`):
![image](https://user-images.githubusercontent.com/29070538/153767603-d8a9df84-d9fe-4a21-a888-c1e98b4025e0.png)
<br><br>
Then, under _Compiler Path_, you can see your compiler: mingw32, mingw64 or others like Microsoft Visual Studio. 

### 2) Download SFML
You can now download the correct distribution of SFML from the official site: http://www.sfml-dev.org/download.php.
After you've downloaded the library, extract it somewhere (it should be called _SFML-[version]_). I reccomend to extract it inside C:\ folder.

## Using SFML

### 3) Compilation instructions
Now you can follow [2.3.1 guide](http://www.sfml-dev.org/tutorials/2.1/start-linux.php). Follow the lower half-page of instructions (_Compiling a SFML program_) since gcc is implemented in the same manor.
**However**, you're using a non-standard path, so either:
1) Make sure to link against the includes directories and libs, using (respectively) -I and -L as stated in the linux guides:<br> 
`g++ -c main.cpp -IC:\SFML\include` and <br>
`g++ -o main.o sfml-app -LC:\SFML\lib -lsfml-graphics -lsfml-window -lsfml-system` <br>
(assuming your SFML folder was located in your C: drive).
2) Else (reccomended) add the pathing to your windows environmental pathing.

### 4) Run the executable
You shoud have produced an executable (_sfml-app.exe_). <br>
To execute, you may need to have three dependencies to be located where the executable is. They can be found in the [path]\SFML\bin folder and (for the example code, they will be _sfml-graphics-2.dll_ _sfml-system-2.dll_ _sfml-window-2.dll_. You should already have them if you cloned this repository.