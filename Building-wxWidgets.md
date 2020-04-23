# How I built wxWidgets 3.0.4 on Windows 10

_Updated: 23-Apr-2020_

Desire: to be able to do dual development from within VS2010, as well as GCC using Eclipse and/or NetBeans and/or CodeLite (expect to use CL for UI dev)

Tried downloading the pre-built libs from WX' download site, but unless i'm missing something, those are not enough to build (e..g, no headers)

## Already installed:
* Cygwin (as [Swan](https://www.starlig.ht/), because of its integrated X installation)
* MinGW, for my primary GCC tool chain
* Git (git version 2.24.0.windows.2)
* TortoiseGit-2.10.0.0-64bit
* CodeLite, though I haven't successfully built anything w/ it (codelite-amd64-14.0.0)
* Cevelop, as my Eclipse environment
* NetBeans 8.2 set up for C/C++

## Procedure:
1. Download `wxMSW-3.0.4-Setup.exe`
2. install same, to `D:\_Programs\wxWidgets-3.0.4`
3. VS:
    1. per [here](https://stackoverflow.com/questions/5865028/how-to-build-wxwidgets-2-9-1-with-visual-studio-2010), executed the following
        1. open VS command window
        2. change to `build/msw`
        3. `nmake -f makefile.vc BUILD=release MONOLITHIC=0 SHARED=1 UNICODE=1`
    2. move libs?
4. Eclipse:
    1. useful [guide](https://wiki.wxwidgets.org/Eclipse,_CDT_%26_MingW_%26_MSYS_Setup_Guide), with help from [this](https://wiki.wxwidgets.org/Compiling_and_getting_started)
        1. exception: i did not install wx inside the MinGW tree. If required, symlinks could suffice, but i don't want to do that either.
        2. exception: i did not move the libraries to `/mingw/bin`, as that just didn't seem right. to me, maybe `/mingw/lib` or `/usr/lib`
            1. within the mingw command prompt, /mingw and /usr are the same folder
            2. within git-bash, `/usr` is its own mapping, but at the top is very similar to `/mingw64` (`/mingw64` has a `doc` folder not present in `/usr`)
    2. open git-bash to `build`
    3. change one line in the Autoconfig system (see below)
        * `config.guess`, line 847, change `echo ${UNAME_MACHINE}-pc-mingw64` to `echo ${UNAME_MACHINE}-pc-mingw32`
    4. execute `../configure --enable-shared --with-msw`
        - NOTE: out of the box, this will fail. here's what i did to fix:
        - problem: <br>
        ```
        checking if make is GNU make... yes
        configure: error: unknown system type x86_64-pc-mingw64.
        ```
        - log file did not have anything more instructive.
        - Found 1 instance of "unknown system type" in the build folder: `bakefile.m4`, line 462.
        - Fix attempts:
            1. line 428 of bakefile.m4, from
                ```
                *-*-cygwin* | *-*-mingw32* )
                ```
                to
                ```
                *-*-cygwin* | *-*-mingw32* | *-*-mingw64* )
                ```
            2. change line 428 to: `*-*-cygwin* | *-*-mingw* )` _(remove `32`)_
            3. change line 428 to: `*-*-cygwin* | *-*-mingw32* | x86_64-pc-mingw64 )`
            4. add new section:
                ```
                *-*-mingw64* )
                    PIC_FLAG=""
                    SHARED_LD_CC="\$(CC) -shared -o"
                    SHARED_LD_CXX="\$(CXX) -shared -o"
                    WINDOWS_IMPLIB=1
                ;;
                ```
        - obvious there's more to it than just this one location. next approach: lie to the bake system
            - search for assignment to `BAKEFILE_HOST`. didn't find anything i thought was key
            - search for instances of `mingw` 
        - fix attempts II: apply Fix #1 above, to the following files:
            - lie to build system
            - config.guess (this seems to be where the assigment is made based on uname's return)
            - change line 847, `echo ${UNAME_MACHINE}-pc-mingw64` to `echo ${UNAME_MACHINE}-pc-mingw32`
            - allowed configure to finish
            - allowed make to finish
            - allowed `make install` to finish
    5. execute `make`
    6. execute `make install`
        * note: `wx-config` is put into `C:\MinGW\msys\1.0\local\bin`
        * if it's not already, this needs to be in your PATH statement
        * headers are placed at `C:\MinGW\msys\1.0\local\include\wx-3.0`
        * libraries are at `C:\MinGW\msys\1.0\local\lib`
