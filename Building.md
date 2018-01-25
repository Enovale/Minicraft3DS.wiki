To build, you need to install the dependencies.

make by GNUWin32: http://gnuwin32.sourceforge.net/packages/make.htm 

The installer (Complete Package) Should probably set up everything correctly, but if you open CMD and get an error after running `make`, then you will have to add make.exe to PATH. look up how to add things to path and add this: `C:\Program Files (x86)\GnuWin32\bin`

ctrulib by smea: https://github.com/smealum/ctrulib 

Install devkitPro with the "installer script" listed on the readme.

citro3d by fincs: https://github.com/fincs/citro3d

I believe `make install` works on this. I believe citro3d is included in devkitPro as well though

sf2dlib by xerpi: https://github.com/xerpi/sf2dlib

Same goes.

sfillib by xerpi: https://github.com/xerpi/sfillib

Skip this one until after youve installed libpng and libjpeg-turbo.

zlib: http://www.zlib.net/ 

This one was much harder in my experience. You can try that link if you wish but I recommend skipping it and installing the next dependency, since you'll be installing this along the way

libpng/libjpeg-turbo: https://github.com/devkitPro/3ds_portlibs Just run `make zlib` and then `make install`, and then `make libpng` and `make libjpeg-turbo` and finally, `make install`. And you should be good!

Last but not least on the dependency side, put makerom and bannertool into PATH, or put them in the project directory.

Now all you have to do is download the source of this project and run build.bat and you should be set. Check the result folder for your output files.

Next step is [Installing](https://github.com/ElijahZAwesome/Minicraft3DS/wiki/Installing)