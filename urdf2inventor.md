The [urdf2inventor][urdf2inventor] package provides a library and some executables to convert from URDF to inventor,
and a simple viewer to display a URDF file (using SoQt).

The URDF files to view or convert has to be URDF, **not xacro**!!

To convert from xacro:

``rosrun xacro xacro --inorder <your-xacro-file>.xacro > <your-urdf-output-file>.urdf``

To display a URDF file:

``roslaunch urdf2inventor urdf_viewer.launch urdf_file:=<your-file>``


To convert a URDF file:

``roslaunch urdf2inventor urdf2inventor.launch urdf_file:=<your-file> output_dir:=<your-output-directory>``

You can then view the converted inventor files:

``rosrun urdf2inventor urdf_viewer <your-iv-file> --iv``


Or, you can viw the inventor files with any viewer, e.g. [inventor_viewer](https://github.com/JenniferBuehler/inventor_viewer):

``rosrun inventor_viewer inventor_view <file-to-view>``


[urdf2inventor_wiki]: https://github.com/JenniferBuehler/convenience-pkgs/wiki/urdf2inventor
[urdf2inventor]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/urdf2inventor 
