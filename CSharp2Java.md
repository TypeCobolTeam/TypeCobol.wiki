## Candidates

1. Tangible Software CSharp to Java Converter (let's call it **CStoJC**)
 * GUI only. And the GUI is _very_ slow to initialize.
 * closed source
2. Twiglet Software **CS2J**
 * usable via CLI or GUI
 * open sourced on github
 * more features: cheats (nothankyou.none manualisbetter.java), advanced configuration file

## Features

### PREPROCESSOR DIRECTIVES
**Tested with:** `#if DEBUG #else #endif`

1. **CStoJC:** Takes both conditions and puts TODO comments
2. **CS2J:** Takes first condition

### IMPLICIT TYPES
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
```java
import Antlr4.Runtime.*;

public class Hello {
    static void main(String[] args) {
        RuleContext c1 = new RuleContext();
        RuleContext c2 = new RuleContext();
        Dummy d1 = new Dummy();
        Dummy d2 = new Dummy();
    }
}
```
* Despite the C# using not being found, the Java import (not found either) was correctly deduced.
* Usage of instances of not found classes is not a problem.
* Implicit typing using `var` is not a problem.

2. **CS2J:**
```java
// no import
public class Hello {
    public static void main(String[] args) throws Exception {
        Hello.Main(args);
    }

    static void Main(String[] args) throws Exception {
        RuleContext c1 = new RuleContext();
        /* [UNSUPPORTED] 'var' as type is unsupported "var" */ c2 = new RuleContext();
        Dummy d1 = new Dummy();
        Dummy d2 = new Dummy();
    }
}
```
* Not found C# using is just discarded.
* Usage of instances of not found classes is not a problem, as long as they are explicitely typed.
* Implicit typing using `var` is not a problem when type is found. Implicit typing of not found classes gives "UNSUPPORTED" comment.
