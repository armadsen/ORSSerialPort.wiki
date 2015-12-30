### Target Requirements:

- 64-bit
- Targets OS X 10.9.5 or later

### Xcode Requirements:

- Xcode 7.0 or later

# More Information

### Compiler and Target Requirements

ORSSerialPort can be used in 64-bit applications targeting Mac OS X 10.9.5 and later. It must be compiled using Xcode 7.0 or later. If you need to support building or running on older systems, see the Older Versions section below.

> **Note**: ORSSerialPort _cannot_ be used in iOS projects. It only supports OS X.

### IOKit.framework

ORSSerialPort relies on the IOKit system framework on OS X. If you [install ORSSerialPort](Installing-ORSSerialPort) using the framework project, Carthage, or CocoaPods, this is handled for you.

### Older Versions

ORSSerialPort was originally written in Objective-C, and was rewritten in Swift for version 3.0. Despite this rewrite, the 3.0 API is mostly compatible with the 2.0 API. If you need to use ORSSerialPort in an app targeting older versions of OS X, or need to build your project using a version of Xcode older than 7.0, you can use an older version of the ORSSerialPort library. System requirements for older versions are outlined below:

Version    | Minimum OS X Target | Minimum Xcode Version
---------- | ------------------- | ---------------------
[1.8.2][1] | 10.6.8              | Xcode 4.4 (LLVM 4.0)
[2.0.1][2] | 10.7.5              | Xcode 4.4 (LLVM 4.0)

[1]: https://github.com/armadsen/ORSSerialPort/releases/tag/1.8.2
[2]: https://github.com/armadsen/ORSSerialPort/releases/tag/2.0.1