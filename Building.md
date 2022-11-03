# ReBarDxe
## Linux
```
git clone https://github.com/tianocore/edk2.git
cd edk2
git submodule update --init
make -C BaseTools
source ./edksetup.sh
```
Edit ```Conf/target.txt```
```
TARGET = RELEASE
TARGET_ARCH           = X64
TOOL_CHAIN_TAG        = GCC5 (change this if you want to use Clang)
```
```
git clone https://github.com/xCuri0/ReBarUEFI.git
cd ReBarUEFI/ReBarDxe
python3 ./buildffs.py
```

FFS file will be found in ```./Build/ReBarUEFI/RELEASE_GCC5/X64/```

# ReBarState
## Linux
```
git clone https://github.com/xCuri0/ReBarUEFI.git
cd ReBarUEFI/ReBarState
mkdir build
cd build
cmake ..
make
```
ReBarState executable will be found in ```build``` folder.

## Windows
Clone ReBarUEFI and open the ReBarState folder in Visual Studio (with CMake support installed). You should then be able to build it using Visual Studio.


