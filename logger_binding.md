The [logger_binding][logger_binding] package
offers header files and libraries which help to easily
switch between logger implementations.

There are currently two implementations of the logger: one using std::cout,
and one using ROS_INFO (and related).
Any implementation can be added and will need to be derived from the class [LogBinding][LogBinding]).

### Including in your cmake package

The package compiles *two* libraries, one using boost shared pointers, the other using std c++ shared pointers.
You can access the library names via the cmake variables ``logger_binding_LIBRARY_BOOST`` and ``logger_binding_LIBRARY_STD``.

```cmake
find_package(logger_binding REQUIRED)

...

add_definitions(${logger_binding_DEFINITIONS})

# Or to use c++11 or boost explicitly, use either of:
# add_definitions(${logger_binding_DEFINITIONS_BOOST})
# add_definitions(${logger_binding_DEFINITIONS_STD})

include_directories(${logger_binding_INCLUDE_DIRS})

# Link your targets
target_link_libraries(<your-target> ${logger_binding_LIBRARIES})

# Or to use c++11 or boost explicitly, use either of:
# target_link_libraries(<your-target> ${logger_binding_LIBRARIES_BOOST})
# target_link_libraries(<your-target> ${logger_binding_LIBRARIES_STD})

```

The default implementation (``${logger_binding_DEFINITIONS}`` and ``${logger_binding_LIBRARIES}``)
is chosen according to the cmake variable ``baselib_binding_USE_BOOST``
(which a cache variable). Leave it on true (default) for using boost, or set it to
false to use std c++11. For example:

```
cd <your-project>/build
cmake -Dbaselib_binding_USE_BOOST=false ..
```


**Note for catkin users**    
The library exported by catkin_package() in LIBRARIES is the
one which is determined by the baselib_binding_USE_BOOST flag (see also [baselib_binding][baselib_binding]).


### Usage

To use the Logger, please also refer to the class [LogBinding][LogBinding]. To use the default
std::cout implementation:

```cpp
int main(int argc, char** argv)
{
    // initialize the logger using std::cout as implementation
    PRINT_INIT_STD();

    // Default message printing, with file and line number appended. 
    PRINTMSG("Print your message");
    
    // This will prepend 'WARNING: ' to your message.
    PRINTMSG("Print your warning");

    // This will prepend 'ERROR: ' to your message.
    PRINTERROR("Print your error");

    // This message will be prepended with 'DEBUG: '.
    // No debug levels are checked in the default implementation.
    PRINTDEBUG("Print a debug message");
}
```

File names and line numbers are appended to the message in the default implementation, to make debugging easier.


[LogBinding]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/baselib_binding/include/baselib_binding/LogBinding.h
[logger_binding]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/logger_binding
[baselib_binding]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/baselib_binding
