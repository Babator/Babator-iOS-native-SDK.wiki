<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

Getting Started with supporting iOS 7 and above
======

**Babator SDK** can be added to any project (big or small) in a matter of minutes (maybe even seconds if you're super speedy).

##SDK Installation By Attaching a Framework & Bundle files to your current project

### Please make sure that download url's are pointing to relevant sdk version.
1. Download and unzip the following files:
[BabatorUI_Lib.framework](https://github.com/Babator/Babator-iOS-native-SDK/blob/master/v0.1.4/iOS7_Support/BabatorUI_Lib.framework.zip)
and
[BabatorUIResources.bundle](https://github.com/Babator/Babator-iOS-native-SDK/blob/master/v0.1.4/iOS7_Support/BabatorUIResources.bundle.zip)
2. Drag & Drop both files to your project (Navigator area)

[[/getStartedImages/iOS7_Support/iOS7VerifyFiles.png]]

Make sure you choose "Copy Items if needed"

[[/getStartedImages/iOS7_Support/iOS7Copy_items_if_needed.png]]

Go to your project's build phases tab and make sure that framework was included automatically to relevant sections

[[/getStartedImages/iOS7_Support/Verify.png]]

Try to compile and make sure that it works with no errors.

#### Attaching other linker flags
Because we are using Objective-C, we have to add a couple of linker flags to the main project app’s target to ensure that ObjC static libraries like ours are linked correctly. In the main project target’s Build Settings find the Other Linker Flags line, and add -ObjC

[[/getStartedImages/otherLinkerFlags.png]]

[Next Step](https://github.com/Babator/Babator-iOS-native-SDK/wiki/How-To-Use-for-iOS7-Support)
