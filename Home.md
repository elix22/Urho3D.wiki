This Wiki describes how to compile Urho3D with Angle Vulkan/MoltenVK support enabled.

## Preliminary requirements  
1. Mac OS minimal version 10.13.6 (High Sierra)
2. Xcode minimal version 10.1
3. CMake version 3.10.2 (might work with other version but have 't been verified)
4. Valid Apple iOS development account if you wish to compile for iOS.

## How to compile
### There are 4 ready made scripts that will create for you the Xcode projects 
> cmake_ios-metal.sh - will create an iOS Xcode project using the new Metal backend

> cmake_xcode-metal.sh - will create an Mac Xcode project using the new Metal backend

> cmake_ios-gles.sh - will create an iOS Xcode project using the default legacy OpenGL-ES backend

> cmake_xcode-gl.sh - will create an Mac Xcode project using the default legacy OpenGL-ES backend


All the scripts will generate Xcode projects configured as debug builds with Metal API validation enabled.

## The Xcode project can be reconfigured to a release build configuration 

1. Choose Legacy Build System .
>  Menu : File -> Project Settings … -> Build System : Legacy Build System
2. Edit the project Scheme , choose the run action.
> Menu : Product -> Scheme -> Edit Scheme -> Run
3. Select the Info tab , set build configuration to Release.
> Info -> Build Configuration : Release 
4. Still in the Info tab , Debug executable checkbox should be unchecked.
> Info -> Debug executable : unchecked
5. Select Options tab and disable Metal API Validation.  
> Options -> Metal API Validation : Disabled