## Candidates

1. Tangible Software CSharp to Java Converter (let's call it **CStoJC**)
 * GUI only. And the GUI is _very_ slow to initialize (like, 30s).
 * closed source
2. Twiglet Software **CS2J**
 * usable via CLI or GUI
 * open sourced on github
 * more features: cheats (nothankyou.none manualisbetter.java), advanced configuration file

## Features

### Twists

#### Comments
Each comment is rewritten as is by all candidate. It other words: commented code won't be converted at all.

#### Standard librairies equivalents
`System.Console.WriteLine` converted to `System.out.println`.
**TODO** Collections and Collection of generics

### Same but different

#### Nested classes
![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) C# nested class are correctly generated as Java static nested classes by all candidates.

### Unsupported by Java

#### Preprocessor directives
**Tested with:** `#if DEBUG #else #endif`

1. **CStoJC:** Takes both conditions and puts TODO comments
2. **CS2J:** Takes RELEASE (else) condition.

#### Implicit typing
**Tested with:** 
```csharp
using Antlr4.Runtime; // not found

class Hello {
    static void Main(string[] args) {
        RuleContext c1 = new RuleContext();
        var c2 = new RuleContext();
        Dummy d1 = new Dummy();
        var d2 = new Dummy();
    }
}
```
1. **CStoJC:** 
 * ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png) Despite the C# using not being found, a Java import line is guessed.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Usage of instances of not found classes is not a problem.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Implicit typing using `var` is not a problem.

2. **CS2J:**
 * ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png) Not found C# using is just discarded.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Usage of instances of not found classes is not a problem, as long as they are explicitely typed.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Implicit typing using `var` is not a problem when type is found.
 * ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png) Implicit typing of not found classes gives "UNSUPPORTED" comment.

#### Switches

1. **CStoJC:**
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Converts `switch` on integer as is.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Converts `switch` with fall-though as is, although unsupported by C#.
 * ![KO](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ko-red.png) Converts `switch` on string as is, although unsupported by Java.
2. **CS2J:**
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Converts `switch` on integer as is.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Converts `switch` with fall-though as is, although unsupported by C#.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Converts `switch` on string as a sequence of `if ... else` with local variable.

#### Gotos
1. **CStoJC:**
 * ![KO](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ko-red.png) Converts `goto` as is, although unsupported by Java. There is a TODO comment indicating goto does not exist.
2. **CS2J:**
 * ![KO](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ko-red.png) Converts `goto` as is, although unsupported by Java.