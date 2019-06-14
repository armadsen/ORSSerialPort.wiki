There are several ways to add ORSSerialPort to your project. Choose whichever method you're most comfortable with below. The methods are listed roughly in order of my own preference.

## Using an Xcode subproject

Xcode sub-projects allow your project to use and build ORSSerialPort as an implicit dependency.

1. Add ORSSerialPort to your project as a Git submodule:

    ```
    $ cd MyXcodeProjectFolder
    $ git submodule add https://github.com/armadsen/ORSSerialPort.git Frameworks/ORSSerialPort
    $ git commit -m "Added ORSSerialPort submodule"
    ```
2. Drag `Frameworks/ORSSerialPort/Framework Project/ORSSerialPort.xcodeproj` into your existing Xcode project
3. Navigate to your project's settings, then select the target you wish to add ORSSerialPort to
4. Navigate to **Build Phases** and expand the **Link Binary With Libraries** section
5. Click the **+** and find ORSSerial.framework.
6. You should now be able to add `#import <ORSSerial/ORSSerial.h>` (Objective-C) or `import ORSSerial` (Swift) to any of your target's source files and begin using ORSSerialPort.

I've posted a [video](https://youtu.be/z2uuOqkNtIw) of this process.

## Carthage

Using [Carthage](https://github.com/Carthage/Carthage), you can easily add ORSSerialPort to your project as a pre-built framework. In order to use this method, you must have Carthage [installed](https://github.com/Carthage/Carthage#installing-carthage).

1. Create a [`Cartfile`](https://github.com/Carthage/Carthage/blob/master/Documentation/Artifacts.md#cartfile) for your project.
2. Add the following line to your Cartfile:

```
github "armadsen/ORSSerialPort"
```

3. In your project directory, run `carthage update`
4. Find ORSSerial.framework in `Carthage.build/Mac`.
5. Navigate to your project's settings, then select the target you wish to add ORSSerialPort to.
6. On the General tab, drag ORSSerial.framework from Finder into the "Embedded Binaries" section.
7. You should now be able to add `#import <ORSSerial/ORSSerial.h>` (Objective-C) or `import ORSSerial` (Swift) to any of your target's source files and begin using ORSSerialPort.

## Using CocoaPods

You can use [CocoaPods](http://cocoapods.org) to add ORSSerialPort to your project. In order to use this method, you must have CocoaPods [installed](http://guides.cocoapods.org/using/getting-started.html#getting-started).

1. Add the following line to your `Podfile`:

    ````ruby
    pod "ORSSerialPort"
    ````

2. In your project directory, run `pod update`
3. You should now be able to add `#import <ORSSerialPort/ORSSerialPort.h>`, etc. to any of your target's source files and begin using ORSSerialPort.

## Using Swift Package Manager

ORSSerialPort can be installed using the Swift Package Manager.

1. Open your `Package.swift` file
2. Add `ORSSerialPort` to the list of package dependencies:

```
dependencies: [
    // Dependencies declare other packages that this package depends on.
    .package(url: "https://github.com/armadsen/ORSSerialPort.git", from: "2.1.0"),
]
```

3. In your project's target, add `"ORSSerial"` to the list of dependencies:

```
.target(
    name: "MyTarget",
    dependencies: ["ORSSerial"]),
```

4. Import ORSSerialPort into your program's Swift file(s) using `import ORSSerial`.

5. Run `swift build`.

*Note*: Xcode 11, currently in beta, will support using SwiftPM to add and manage dependencies for Xcode projects. ORSSerialPort can be included using this feature, and this page will be updated with instructions for doing so in the future.

## Manually from source

If you don't want to use CocoaPods or use an Xcode subproject, you can add ORSSerialPort's source directly to your project. For various reasons, I don't recommend using this method, especially if you're relatively new to using Xcode or using third-party libraries.

1. Add ORSSerialPort to your project as a Git submodule:

    ```
    $ cd MyXcodeProjectFolder
    $ git submodule add https://github.com/armadsen/ORSSerialPort.git ThirdParty/ORSSerialPort
    $ git commit -m "Added ORSSerialPort submodule"
    ```
2. Drag `ThirdParty/ORSSerialPort/Source` into your Xcode project, and ensure that you add it to the targets that you wish to use it with.
3. You should now be able to add `#import "ORSSerialPort.h"`, etc. to any of your target's source files and begin using ORSSerialPort.

> **Note** Please be aware that if you've set Xcode's **Link Frameworks Automatically** to **No** then you will need to manually link your target with IOKit.framework.

## Use in Sandboxed Applications

No matter which method you use to install ORSSerialPort, if you are using it in a sandboxed application, as required for apps submitted to the Mac App Store, you must add the `com.apple.security.device.serial` to your application project's sandbox entitlements file:

![Sandbox entitlements screenshot](https://camo.githubusercontent.com/385b3ca82cba1248b84390c9402ed8c8f39698c4/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f313035373137352f3234313231392f66303631333364322d383939392d313165322d383966612d6661323333646537393331612e706e67)