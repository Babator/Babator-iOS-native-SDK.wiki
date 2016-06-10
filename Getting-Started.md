<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

Getting Started
======

**Babator SDK** can be added to any project (big or small) in a matter of minutes (maybe even seconds if you're super speedy).

##SDK Installation By Attaching a Framework file to your current project

### Please make sure that download url's are pointing to relevant sdk version.
1. Download [BabatorUI.framework](https://github.com/Babator/Babator-iOS-native-SDK/blob/master/v0.1.0/BabatorUI.framework.zip)
2. Unzip and drag BabatorUI.framework into your project.
   Make sure you choose "Copy Items if needed"
   
  [[/getStartedImages/drag.png]]

3. Make sure that this file is included in your project
  
  [[/getStartedImages/included.png]]

4. Go to your project's build phases tab and make sure that framework was included automatically to relevant sections

  [[/getStartedImages/build-phase.png]]

5. Add the framework file into your project's 'embedded binaries' section (In General tab)

  [[/getStartedImages/embedFrameworks.png]]

6. Try to compile and make sure that it works with no errors.

#### Attaching other linker flags
Because we are using Objective-C, we have to add a couple of linker flags to the main project app’s target to ensure that ObjC static libraries like ours are linked correctly. In the main project target’s Build Settings find the Other Linker Flags line, and add -ObjC

[[/getStartedImages/otherLinkerFlags.png]]

[Next Step](https://github.com/Babator/Babator-iOS-native-SDK/wiki/How-To-Use)