<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

Getting Started
======

**Babator SDK** can be added to any project (big or small) in a matter of minutes (maybe even seconds if you're super speedy).

<a name="traditional" />
##SDK Traditional Installation

#### Configure the app target to link to the static library target
1. Drag in the static library project. If you have the static library project open in Xcode, close it now.

[[/Framework + Bundle/v0.1.0/BabatorBundle.bundle.zip]]
[a link](https://github.com/user/Babator-iOS-native-SDK/blob/master/Framework + Bundle/v0.1.0/BabatorBundle.bundle.zip)

2. Select the main project in the project navigator (the project I'm adding the static library to) and in the editor, under the header TARGETS in the left-hand column, select my main project's target and navigate to the Build Phases tab.
3. Click the "+" for Target Dependencies and add the library icon target dependency from the added static library project.
4. Click the "+" for Link Binary with Libraries and add the library icon that is under the folder "Workspace".
5. It may also be necessary to enter a Header Search Path for the headers of the static library project if that is how the headers are linked in the static library project itself.

[[/getStartedImages/linkStaticLib.png]]

If you don't see the static library project as nested under the main project in the main project's project navigator, the most likely reason for that is that the static library's own Xcode project is still open. Quit Xcode and open up the main project that has the nested static library project in it without opening up the original static library project itself, and you should see it appearing as a nested project in your main project.

#### Include a Bundle(BabatorBundle.bundle) in Main Project
Drag and drop B.bundle from Project BabatorUI → Products → BabatorBundle.bundle into the Copy Bundle Resources build phase of your app in Main Project (select the Create groups options when asked). 

This will add BabatorBundle.bundle at the root of your Main Project outline. You can move it into the Frameworks directory if you prefer.

[[/getStartedImages/bundle.png]]


#### Attaching other linker flags
Because we are using Objective-C, we have to add a couple of linker flags to the main project app’s target to ensure that ObjC static libraries like ours are linked correctly. In the main project target’s Build Settings find the Other Linker Flags line, and add -ObjC

[[/getStartedImages/otherLinkerFlags.png]]