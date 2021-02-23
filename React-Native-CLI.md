## Create & Run Application

Reference: https://reactnative.dev/docs/environment-setup

1. Create project
`npx react-native init ProjectName`

2. Run project
`npx react-native run-ios`
**docs say to run metro in a terminal window before running ios but I found that running the ios will automatically start metro

Troubleshooting:
I tried setting up the project multiple times got build errors.

`The following build commands failed: CompileC /Users/Dev/NativePlayground/ios/build/Pods.build/Debug-iphonesimulator/Flipper.build/Objects-normal/x86_64/FlipperRSocketResponder.o /Users/Dev/NativePlayground/ios/Pods/Flipper/xplat/Flipper/FlipperRSocketResponder.cpp normal x86_64 c++ com.apple.compilers.llvm.clang.1_0.compiler (1 failure)`

I found the solution here: https://github.com/facebook/react-native/issues/26118


