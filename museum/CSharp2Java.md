## Candidates

1. Tangible Software CSharp to Java Converter (let's call it **CStoJC**)
 * GUI only. And the GUI is _very_ slow to initialize (like, 30s).
 * closed source
2. Twiglet Software **CS2J**
 * usable via CLI or GUI
 * open sourced on github
 * more features: cheats (nothankyou.none manualisbetter.java), advanced configuration file

## Symbols

![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Conversion gives valid Java, without altering the resulting program behaviour.

![KO](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ko-red.png) Conversion provokes compilation errors in Java output. C# code refactoring is mandatory.

![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png) Conversion does partial work. The resulting Java can be compilable or not, correct or not, depending of the feature to be converted, but should always require (human) analysis of the generated code.

![EDIT](http://findicons.com/files/icons/1726/jini_icon_theme/24/stock_edit.png) Will require manual editing of output converted files. Although this editing should be simple and limited to a single file, it can be difficult to automate.

## Features

### Twists

#### Comments
Each comment is rewritten as is by all candidate. It other words: commented code won't be converted at all.

#### Multiple classes in a single file
![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) As Java allows only one `public` class in each file, all candidates write each class in its own file.

**TODO** check edge cases

### Same but different

#### Standard librairies equivalences
* ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) `System.Console.WriteLine` converted to `System.out.println`.
* `StreamReader` and `StreamWriter`
 1. **CStoJC:** ![KO](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ko-red.png) Converted as is.
 2. **CS2J:** ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png)![EDIT](http://findicons.com/files/icons/1726/jini_icon_theme/24/stock_edit.png) Converted to `BufferedReader`/`BufferedInputStream` and `PrintWriter`/`PrintStream` (although `FileStream` is converted as is).

**TODO** Collections and Collection of generics

#### Nested classes
![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) C# nested class are correctly generated as Java static nested classes by all candidates.

### Unsupported by Java

#### Preprocessor directives
**Tested with:** `#if DEBUG #else #endif`

1. **CStoJC:** ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png)![EDIT](http://findicons.com/files/icons/1726/jini_icon_theme/24/stock_edit.png) Takes both conditions and puts TODO comments
2. **CS2J:** ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png) Takes RELEASE (else) condition.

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
 * ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png)![EDIT](http://findicons.com/files/icons/1726/jini_icon_theme/24/stock_edit.png) Despite the C# using not being found, a Java import line is guessed.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Usage of instances of not found classes is not a problem.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Implicit typing using `var` is not a problem.

2. **CS2J:**
 * ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png)![EDIT](http://findicons.com/files/icons/1726/jini_icon_theme/24/stock_edit.png) Not found C# using is just discarded.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Usage of instances of not found classes is not a problem, as long as they are explicitely typed.
 * ![OK](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ok-green.png) Implicit typing using `var` is not a problem when type is found.
 * ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png)![EDIT](http://findicons.com/files/icons/1726/jini_icon_theme/24/stock_edit.png) Implicit typing of not found classes gives "UNSUPPORTED" comment.

#### Nullable types

Nullable types are converted in Java to boxed types ; as class instances, boxed types can be `null`.
However, reading such null values will throw exceptions rather than preserving `null`.

So:
```csharp
public static long? GetIntegerLiteral(X x) {
    if (x != null) {
        // return long
    }
    return null
}
```
Gives:
```java
public static Long GetIntegerLiteral(X x) {
    if (x != null) {
        // return Long
    }
    return null
}
```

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

#### Override of `final` method
**Tested with:**
```csharp
public class VirtualTest {
	private class Parent {
		public virtual void Overridable(string str) {
			Console.WriteLine("In Parent.Overridable: " + str); 
		}
		public void NotOverridable(string str) {
			Console.WriteLine("In Parent.Overridable: " + str); 
		}
	}
	private class Child: Parent{
		public void Overridable(int n){
			Console.WriteLine("In Child.Overridable: " + n);    
		}
		public override void Overridable(string str){
			Console.WriteLine("In Child.Overridable: " + str);  
		}
		// if 'new' is used, Java is screwed
		public new void NotOverridable(string str) {
			Console.WriteLine("In Child.NotOverridable: " + str); 
		}
	}

    public static void test() {
		Child ch = new Child();
		ch.Overridable(100);
		ch.Overridable("Should be child");
		((Parent) ch).Overridable("Should be child");
		ch.NotOverridable("Should be child");
		((Parent) ch).NotOverridable("Should be parent");
	}
}
```
Calling `test()` results in the following (correct) output:
```
In Child.Overridable: 100
In Child.Overridable: Should be child
In Child.Overridable: Should be child
In Child.NotOverridable: Should be child
In Parent.Overridable: Should be parent
```

1. **CStoJC:** ![KO](http://iconizer.net/files/Sketchdock_Ecommerce_Icons/orig/ko-red.png) Makes `Parent`'s method `final` ; compilation thus breaks because of `Child` attempt to override a not overridable method of `Parent`.
2. **CS2J:** ![WARNING](http://findicons.com/files/icons/2015/24x24_free_application/24/warning.png) _Doesn't_ make `Parent`'s method `final` ; thus allowing `Child`'s definition of the method. Of course, calling `test()` thus results in the following (incorrect) output:
```
In Child.Overridable: 100
In Child.Overridable: Should be child
In Child.Overridable: Should be child
In Child.NotOverridable: Should be child
In Child.NotOverridable: Should be parent
```