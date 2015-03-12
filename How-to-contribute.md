#General guidelines
- All modules must be compatible with the framework and also capable of being run individually.
- No module must rely on another module to exist, all modules must be self-contained, this may change in the future, once I figure out how to properly fasciliate such a dependency feature.

#Coding style
- Tab length 2 spaces ( no tabs ).
- Opening { on the same line.

#Necessary files
- README.md in module root folder.
- module.hpp to register the module with the framework in root folder.

#Hooks
- All mission related configs must be in files that reflect the class they should be in. If you need to add functions, put them in a `cfgFunctions.hpp` file. 