### Class Properties
```swift
import UIKit

class Book {
    var author = "DR.B"
    var name = "Swift"

    var _price = 0
    var price: Int {
        set {
            if newValue < 0 {
                print("price is invalid")
            } else {
                _price = newValue
            }
        }
        get {
            return _price
        }
    }
    
    func printInfo() {
        print("author: \(author) \n name: \(name) \n price: \(price)")
    }
    
}

var book = Book()
book.price = 500
book.printInfo()

```
result: 

author: DR.B 

 name: Swift 

 price: 500

