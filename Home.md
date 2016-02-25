Welcome to the tools-pkgs wiki!

*Documentation UNDER DEVELOPMENT*


#### Installation

### Step 1. Install required system packages

Following system libraries are required if you would like to use the specified packages.

- SoQt4 (ubuntu package *libsoqt4-dev*)
- Coin (ubuntu package *libcoin80-dev*)
- Qt4 (ubuntu package *libqt4-dev*)

For example, if you are on Ubuntu/Debian, install them with:

```
sudo apt-get install \
    libsoqt4-dev \
    libcoin80-dev \
    libqt4-dev \
```

**Install tools-pkgs**

Add the following git repository to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/tools-pkgs.git
```

*Hint*: Alternatively to cloning the repository directly into the catkin source folder, you
may also clone the repositories elsewhere and then create a softlink to the main folders
in your catkin source directory:
```
cd <your-catkin-ws>/src
ln -s <path to tools-pkgs>
```

**Compile**

To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```


#### Notes

- The *ivcon* package is heavily based on 3rd party software, including a few bug fixes or other changes, ported to the catkin/cmake build environment.
