Example: [CLI App](https://github.com/ColdGrub1384/LibTerm/tree/master/CLI%20App).

- Create a new iOS application from Xcode.
- Drag `LibTerm.xcodeproj` into your project.
- Go to `your project > Targets > your app > General > Embedded Binaries`. Click the "+" button and add: `Pisth_Shared.framework`, `Pisth_Terminal.framework`, `UITerminal.framework` and `CommandLauncher.framework`.
- In your project, remove `AppDelegate.swift`, `ViewController.swift` and `Main.storyboard`.
- Create a file named `main.swift`.
- In `main.swift`, write this code:

```swift
import Foundation
import CommandLauncher
import UITerminal

class CLI: Command {
    
    override func main(argc: Int, argv: [String]) -> Int {
                
        // Write code here.
        tprint("Hello World!")
        
        while true { sleep(UInt32(0.5)) /* Sleep is needed in release mode */ }
    }
}

CommandLineApplicationMain(CommandLine.argc, CommandLine.arguments, NSStringFromClass(CLI.self))
```

See [`Command`](https://coldgrub1384.github.io/LibTerm/Classes/Command.html) for more information.