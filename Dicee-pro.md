Use Dicee project to learn:

1. [How to use SwiftUI](#SwiftUI)
2. [What is Protocol](#Protocol)
3. [Delegate design pattern](#DelegateDesignPattern)
4. [Closure](#Closure)

****
## SwiftUI

## Protocol
It works like `Interface` in JAVA
The `protocol` can be adopted by a `class`, `structure`, or `enumeration` to provide an actual implementation of those requirements defined in the protocol.

You define protocols in a very similar way to classes, structures, and enumerations:

``` swift
protocol SomeProtocol {
    // protocol definition goes here
}
```

Custom types state that they adopt a particular protocol by placing the protocol’s name after the type’s name, separated by a colon, as part of their definition. Multiple protocols can be listed, and are separated by commas:

``` swift
struct SomeStructure: FirstProtocol, AnotherProtocol {
    // structure definition goes here
}
```

If a class has a superclass, list the superclass name before any protocols it adopts, followed by a comma:

``` swift
class SomeClass: SomeSuperclass, FirstProtocol, AnotherProtocol {
    // class definition goes here
}
```


### Why use protocol?

### Reference
[Swift Protocol Language Guide](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html)
## DelegateDesignPattern
delegation, an [object](https://en.wikipedia.org/wiki/Object_(computer_science)) handles a request by delegating to a second object (the delegate). The delegate is a [helper object](https://en.wikipedia.org/wiki/Helper_object), but with the original context. With language-level support for delegation, this is done implicitly by having [self](https://en.wikipedia.org/wiki/Self_(computer_science)) in the delegate refer to the original (sending) object, not the delegate (receiving object). In the delegate pattern, this is instead accomplished by explicitly **passing the original object to the delegate, as an argument to a method**.[[1]](https://en.wikipedia.org/wiki/Delegation_pattern#cite_note-1) Note that "delegation" is often used loosely to refer to the distinct concept of [forwarding](https://en.wikipedia.org/wiki/Forwarding_(object-oriented_programming)), where the sending object simply uses the corresponding member on the receiving object, evaluated in the context of the receiving object, not the original object.

Note that this article uses "sending object/receiving object" for the two objects, rather than "receiving object/delegate", emphasizing which objects send and receive the delegation call, not the original call.
### when to use the delegation pattern
Use the delegation pattern when:

- you need to reduce the coupling of methods to their class
- you have components that behave identically, but realize that this situation can change in the future.

**Generally spoken: use delegation as an alternative to inheritance.**

Inheritance is a good strategy when a close relationship exists between parent and child objects, however, inheritance couples objects very closely. Often, delegation is the more flexible way to express a relationship between classes.

**It works like polymorphism to call a specific datatype's instance's delegated function.**
For example:
``` swift
// Delegate
protocol AnimalDelegate{
  func Shout(sound:String)
}

class Cat{
 let mySound = "meow"
 var delegate: AnimalDelegate
 delegate.Shout(mySound)
}

class Dog{
 let mySound = "wong"
 var delegate: AnimalDelegate
 delegate.Shout(mySound)
}

// define specific delegation pattern
class animalHouseVC: AnimalDelegate{
   let cat = Cat()
   cat.delegate = self
   func Shout(sound:String){
      print("animalHouseVC shout as \(sound)")
}
}

```

### How to use delegation pattern
![why delegate design pattern](https://user-images.githubusercontent.com/112206446/198497348-54dbbf5e-ca8f-450e-9fbe-95fb0329ea41.PNG)
- **WeatherVC** adopts `protocol` **UITextFieldDelegate**
- define **delegate** variable that conforms to a `datatype` of **UITextFieldDelegate** in the delegate(receiving) `class` **UITextField**, so that it can delegate any original(sending) class that adopts `protocol` **UITextFieldDelegate** and call the delegate methods
- **delegate** variable can always trigger the delegate method, which is a required function of `protocol`, without any knowledge of how the function is implemented specifically.
- Initiate target `class` **UITextField** in **WeatherVC**
- Then initiate its **delegate** variable as `self`, which stands for the class **WeatherVC** itself


## Closure
Pass a function as an input or the output of another function in an **anonymous** way, which is similar to `lambda` in JAVA and Python

Closure is a block of code with no name, but that you can pass around freely into other functions or set as a variable

``` swift
// 1. remove the keyword func and the name of the function
// 2. replace the left brace with a keyword 'in'
// 3. move forward the left brace to the beginning
{ (parameters) -> return type in
    statements
}

```


### Pass in and return a function as a parameter
``` swift
// operation: the closure needs to be a function of type (Int,Int) -> Int
func calculator (n1: Int, n2: Int, operation:(n1: Int, n2: Int) -> Int) {
    operation(n1,n2)
}

func add(n1:Int, n2:Int) -> Int {
    return n1+n2
}

// Call calculator 
calculator(n1:1, n2: 3, operation: add)
```

### pass functions as closures
``` swift
// operation: the closure needs to be a function of type (Int,Int) -> Int
func calculator (n1: Int, n2: Int, operation:(Int,Int) -> Int)) -> Int {
    return operation(n1,n2)
}

// Call calculator 
calculator(n1:1, n2: 3
    , operation: {(n1: Int, n2:Int) -> Int in
    return n1 + n2
    }
)

// it can be simplified as follow
// omit the datatype of input and output
calculator(n1:1, n2: 3
    , operation: {(n1, n2) in
    n1 + n2
    }
)

// or
// return the first parameter add the second parameter
calculator(n1:1, n2: 3
    , operation: {$0+$1}
)

// or
// omit the name of the closure, and put it as the last parameter
calculator(n1:1, n2: 3){$0+$1}

```
### Reference
[Swift Closure Language Guide](https://docs.swift.org/swift-book/LanguageGuide/Closures.html)