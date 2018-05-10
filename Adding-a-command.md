Each command is a framework included in the app. To create a command:

* Create a framework inside the LibTerm project.
* Go to Libterm > Embedded Binaries and add your new framework.
* Go to your framework > Linked Frameworks and Libraries and add `CommandLauncher.framework`.
* Create a Swift file.
* Import `CommandLauncher` inside it.
* Create a subclass of `Command` (preferentially public). 
* Go to the framework's info.plist and fill Principal class as `<FRAMEWORK NAME>.<THE CLASS YOU CREATED>`.

Now, write 
```swift
public override func main(argc: Int, argv: [String]) -> Int {
}
```
and put your code here.

To launch the command, write `<The name of your framework> <arguments>`

See [`Command`](https://coldgrub1384.github.io/LibTerm/Classes/Command.html) for more information.