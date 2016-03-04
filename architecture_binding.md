The [architecture_binding][architecture_binding] package
offers header files and libraries which help to easily
switch between specific implementations.
In particular:

* Header files are offered to switch between C++11 or Boost threads and shared pointers
* A library if offered to use different loggers, either using std::cout or any other 
  implementation (which can be derived from the class [LogBinding][LogBinding]).

### Compiling

Configure the architecture (boost or c++11) you want to use in your cmake file:

* When including the headers, to use **Boost**, define
    ``-DUSE_BOOST`` as compile flag for your target and if you want
    to use the logger, additionally link the library
    ``architecture_binding_log_boost``.

* To use **c++11** instead, use compile flag ``-std=c++11``
    and link the library ``architecture_binding_log_c++11``
    for the logger.

Default options can be enabled by including the cmake file ``config/CMakeArchConfig.cmake.in``,
which is installed in the share/ destination.

When compiling with catkin, this cmake file will be added to the export targets.
To use it:

```cmake

# add dependencies which will include the CMakeArchConfig.cmake.in
add_dependencies(your-target ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})

# set required definitions for architecture_binding.
# The file architecture_binding/cmake/CMakeArchConfig.cmake.in
# will have been included by the catkin dependencies and will have
# defined ${ARCHITECTURE_COMPILE_DEFINITIONS}.
if ((CMAKE_VERSION VERSION_GREATER 2.8.12) OR (CMAKE_VERSION VERSION_EQUAL 2.8.12))
    message("Using target_compile_options with cmake version ${CMAKE_VERSION}")
    target_compile_options(your-target PRIVATE ${ARCHITECTURE_COMPILE_DEFINITIONS}) 
else ((CMAKE_VERSION VERSION_GREATER 2.8.12) OR (CMAKE_VERSION VERSION_EQUAL 2.8.12))
    # This is not the best solution, but it works with catkin:
    message("Using set_target_properties with cmake version ${CMAKE_VERSION}")
    set_target_properties(your-target PRIVATE ${ARCHITECTURE_COMPILE_DEFINITIONS})
    # This would be better, but when compiling with catkin (and on bloom prerelease), has error 
    # "<command-line>:0:1: error: macro names must be identifiers":
    # target_compile_definitions(your-target PUBLIC ${ARCHITECTURE_COMPILE_DEFINITIONS})
    # can look into this at some point, but for now this will work.
endif ((CMAKE_VERSION VERSION_GREATER 2.8.12) OR (CMAKE_VERSION VERSION_EQUAL 2.8.12))
```

If you want all your dependent catkin packages to automatically add all compile definitions
incurred by architecture_binding, you can export it as follows. Create a file
``cmake/exported_definitions.cmake.in``:

```cmake
message("Using imported compiler definitions:  ${ARCHITECTURE_COMPILE_DEFINITIONS}")
add_definitions(${ARCHITECTURE_COMPILE_DEFINITIONS})
```

and add it to catkin_package ``CFG_EXTRAS``:

```cmake
set(CONFIG_CMAKE exported_definitions.cmake.in)
catkin_package(
  INCLUDE_DIRS ...
  LIBRARIES ...
  CATKIN_DEPENDS ...
  DEPENDS ...
  CFG_EXTRAS ${CONFIG_CMAKE}
)

```

So all catkin packages which include your package via the catkin dependencies will
automatically include ``cmake/exported_definitions.cmake.in`` (Note: The 
variable ${ARCHITECTURE_COMPILE_DEFINITIONS} is already propagated on to all dependend
packages, so you can also skip this exported cmake.in file. However in this case
all dependent packages have to know about the incurred architecture_binding dependencies, which
may be less convenient.


### Usage

To use thread and share pointer types, define the templated types as in this example:

```cpp
    // define the types
    typedef architecture_binding::unique_lock<architecture_binding::mutex>::type unique_lock;
    typedef architecture_binding::shared_ptr<YourClassOrType>::type YourClassOrTypePtr;

    // declare variables
    unique_recursive_lock my_recursive_lock;
    YourClassOrTypePtr my_pointer;
```

For a list of all types, please refer to [SharedPtr.h][SharedPtr.h] and [Thread.h][Thread.h]. Not all types from
boost and std c++11 have been added there yet. The types will be extended in near future. If you have a particular request,
please post it as an issue on this git repository.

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

File names and line numbers are appended to the message in the default implementation.

[LogBinding]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/architecture_binding/include/architecture_binding/LogBinding.h
[architecture_binding]: https://github.com/JenniferBuehler/convenience-pkgs/tree/master/architecture_binding
[SharedPtr.h]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/architecture_binding/include/architecture_binding/SharedPtr.h
[Thread.h]: https://github.com/JenniferBuehler/convenience-pkgs/blob/master/architecture_binding/include/architecture_binding/Thread.h
