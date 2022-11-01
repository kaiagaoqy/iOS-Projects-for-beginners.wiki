Use BMI Calculator to learn:
1. Optional Value(#OPtionalValue)
****


## OptionalValue
Definition: 

```swift
enum Optional<Wrapped> {
    case none
    case some(Wrapped)
}
```

Optionals have two use cases:

- Things that can fail (I was expecting something but I got nothing)
- Things that are nothing now but might be something later (and vice-versa)
### How to create optionals
Both standard and custom data type can be optional by adding `?` to datatype with no space between

```swift
var name: String? = "Bob" // Create an optional String that contains "Bob"
var peter: Person? = Person() // An optional "Person" (custom type)

// A class with a String and an optional String property
class Car {
var modelName: String // must exist
var internalName: String? // may or may not exist
}
```


### Checking to use Optional Value
> unwrap the optionals to apply it to an absolute type
```swift
var name: String? = "Bob"
let unwrappedName: String = name!
print("Unwrapped name: \(unwrappedName)")

name = nil
let nilName: String = name! // Runtime crash. Unexpected nil.
```

BUT! How to use unwrapped value safely?

1. force unwrapping:  `optional !` ( not safe to unwrap directly ! might have nil )
2. chech for nil value: `if(optional != nil)`
3. optional binding: `if let safeOptional = myOptional  {...}` (open the box to see whether it has value, then pass the value to a new variable 'safeOptional')
4.Nil coalescing operator: `optional ?? defaultValue` ( if optional is nil then use the defaultValue
5.Opyional Chaining : `optional?.property` (if the optional is not nil, then continue the chain
```swift
var bmi: BMI? // set bmi as an Optional structure
    
    func getBMIValue() -> String {
        /**
         bmi?.value ?? 0.0 : if bmi is not nil then get its value, and set the defaul value as 0.0
         */
        
        let bmiTo1DecimalPlace = String(format: "%.1f", bmi?.value ?? 0.0)
        return bmiTo1DecimalPlace
    }
```
### Only optionals can be nil
If you try to set a non-optional variable to nil, you'll get an error.
``` swift
var red: String = "Red"
red = nil // error: nil cannot be assigned to type 'String'
```

### Reference
[what is an option value in swift](https://stackoverflow.com/questions/24003642/what-is-an-optional-value-in-swift)