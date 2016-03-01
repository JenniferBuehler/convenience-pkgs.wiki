Welcome to the convenience-pkgs wiki!

#### Installation

Add the following git repository to your catkin workspace:

```
cd <your-catkin-ws>/src
git clone https://github.com/JenniferBuehler/convenience-pkgs.git
```

*Hint*: Alternatively to cloning the repository directly into the catkin source folder, you
may also clone the repositories elsewhere and then create a softlink to the main folders
in your catkin source directory:
```
cd <your-catkin-ws>/src
ln -s <path to convenience-pkgs>
```

To compile, you can now use catkin\_make as usual:

```
cd ..
catkin_make
```

### inventor_viewer usage

To view an inventor file:

``rosrun inventor_viewer inventor_view <path-to-iv-file>``
