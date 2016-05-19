The [architecture_binding][architecture_binding] package
offers header files and libraries which help to easily
switch between specific implementations.
In particular:

* Header files are offered to switch between C++11 or Boost threads and shared pointers
* A library if offered to use different loggers, either using std::cout or any other 
  implementation (which can be derived from the class [LogBinding][LogBinding]).

### Including this package in your CMake build 

Configure the architecture (boost or c++11) you want to use in your cmake file:

* When including the headers, to use **Boost**, define
    ``-DUSE_BOOST`` as compile flag for your target and if you want
    to use the logger, additionally link the library
    ``architecture_binding_log_boost``.

* To use **c++11** instead, use compile flag ``-std=c++11``
    and link the library ``architecture_binding_log_c++11``
    for the logger.

The cmake file ``config/CMakeArchConfig.cmake.in`` provides variables for
compile definitions and libraries to include depending on the choice of
implementation. This cmake file is automatically included when compiling
with catkin. It is also installed in the lib/architecture_binding destination.

To choose an implementation, create a cmake file in a directory "cmake":

```
cd <your-package-dir>
mkdir cmake
vim cmake/architecture_binding.cmake.in
```
(or use your favourite editor), and put the following contents into the file:

```cmake
# It is required to include architecture_binding/cmake/CMakeArchConfig.cmake.in 
# before including this file. When compiling with catkin, this will already
# be included through the CFG_EXTRAS export.

# set to true to use boost. If false, std++11 libs will be used instead.
set(USE_BOOST_ARCH false)

if (USE_BOOST_ARCH)
    add_definitions(${ARCH_DEFINITIONS_BOOST})
    set(ARCH_LOG_LIBRARY ${ARCH_LOG_LIBRARY_BOOST})
else (USE_BOOST_ARCH)
    add_definitions(${ARCH_DEFINITIONS_STD})
    set(ARCH_LOG_LIBRARY ${ARCH_LOG_LIBRARY_STD})
endif (USE_BOOST_ARCH)

```

include this cmake file from your CMakeLists.txt:

```cmake
include(cmake/architecture_binding.cmake.in)
```

If you are using the loggers, use ``target_link_libraries <your-target> ${ARCH_LOG_LIBRARY})`` to link the logger.

Tipp: You may want to add your architecture_binding.cmake.in file also as CFG_EXTRAS in your catkin_package(), so that depending packages include it as well.

*Alternative:* You could also be more elaborate and add the compiler directives
only for the targets which actually use architecture_binding:

```cmake
# set required definitions for architecture_binding.
# The file architecture_binding/cmake/CMakeArchConfig.cmake.in
# will have been included by the catkin dependencies and will have
# defined ${ARCH_DEFINITIONS_<impl>}.
if ((CMAKE_VERSION VERSION_GREATER 2.8.12) OR (CMAKE_VERSION VERSION_EQUAL 2.8.12))
    target_compile_options(your-target PRIVATE ${ARCH_DEFINITIONS_<impl>}) 
else ((CMAKE_VERSION VERSION_GREATER 2.8.12) OR (CMAKE_VERSION VERSION_EQUAL 2.8.12))
    # This is not the best solution, but it works with catkin:
    set_target_properties(your-target PRIVATE ${ARCH_DEFINITIONS_<impl>})
    # This would be better, but when compiling with catkin (and on bloom prerelease), has error 
    # "<command-line>:0:1: error: macro names must be identifiers":
    # target_compile_definitions(your-target PUBLIC ${ARCH_DEFINITIONS_<impl>})
    # can look into this at some point, but for now this will work.
endif ((CMAKE_VERSION VERSION_GREATER 2.8.12) OR (CMAKE_VERSION VERSION_EQUAL 2.8.12))
```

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
