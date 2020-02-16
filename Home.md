This project contains modifications to be able to run TextWorld in msys2.

The release tab contains special versions like "1.1.1.77" with files like "textworld-1.1.1-cp37-cp37m-msys_2_11_2_x86_64.whl".
These can be installed with "pip".

If you also want to install jupyter and use it for the notebooks, you might also need to install the following packages:
https://github.com/TheCrazyT/libsodium-msys
https://github.com/TheCrazyT/libzmq-msys

Either you download the *.xz files in the release-tab aund use "pacman -U *.xz", or you use "makepkg" to build from source and then use "pacman -U *.xz"

I also added some environment variables, like:

MSYS_PATH        - path to msys directory (for example "d:\msys64" if your msys is on drive "D")

CYGWIN_PATH      - path to cygwin directory (for example "d:\cygwin64" if your cygwin is installed on drive "D")

PYTHON_EXE       - probably only needed for the tests, describes the name for the python executable (for example "python3.7" for cygwin)