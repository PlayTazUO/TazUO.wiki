This guide should work on most/all Unix systems

ℹ️ Every change made to TazUO is automatically built on Mac, Ubuntu and Windows. [See here](https://github.com/jsebold666/TazUO/actions)
For Mac OS, courtesy of Pretzl

Download and install Mono 6.12 from [mono-project.com](https://download.mono-project.com/archive/6.12.0/macos-10-universal/MonoFramework-MDK-6.12.0.199.macos10.xamarin.universal.pkg). Additional information can be found [here](https://www.mono-project.com/docs/getting-started/install/mac/).

Clone TazUO:
git config --global url."https://".insteadOf git://
git clone https://github.com/jsebold666/TazUO.git --recursive

cd TazUO/

nuget restore

dotnet build -c Release

DYLD_LIBRARY_PATH=./bin/Release/osx/ mono ./bin/Release/ClassicUO.exe

This will create an empty settings.json file to edit with your uo and server info.
This guide was done using Ubuntu, you may need to change a few commands depending on your OS
Build from source

Download prebuilt

Make the ClassicUO.bin.x86_x64 file executable.

Run that file via double clicking or terminal.

Error about libsdl? -> sudo apt install libsdl2-2.0-0