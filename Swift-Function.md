### Function用法

```swift
import UIKit

func showInfo(name: String, price: String) {
    print("name is \(name), price is \(price)")
}

// name and price should attach to the func
showInfo(name: "Dr. B", price: "400")

// parameter ignore
func say(_ word: String) {
    print("say \(word)")
}

// word can be ignore
say("hi")

func add(num1: Int, plus num2: Int) {
    print("num1 plus num2 is : \(num1 + num2)")
}

// look at plus, you can create any name
// this code will read comfortably like num1 plus 3
// but the plus is the second parameter
add(num1: 1, plus: 3)

// return normal type
func getNormal() -> String {
    return "string"
}

// return default
func getDefault(d1: String = "d1", d2: String = "d2") -> String {
    return d1 + d2
}

// return Tuple type
func getInfo(name: String, price: String) -> (bookName: String, bookPrice: String) {
    return (bookName: name, bookPrice: price)
}

print("book name is: \(getInfo(name: "Swift", price: "300").bookName)")

// the names: String is Array
func showName(names: String...) {
    for name in names {
        print("the name is \(name)")
    }
}

showName(names: "Swift", "Java", "Android")

```

result:

name is Dr. B, price is 400

say hi

num1 plus num2 is : 4

book name is: Swift

the name is Swift

the name is Java

the name is Android

### Function參數可變性

```swift
import UIKit

func test1(p1: Int) {
    // this will occur error, p1 is 'let' constant, it's a value
    p1 += 1
}

func test2(p1: inout Int) {
    // this will compile ok, because p1 is instance not value
    p1 += 1
}

var p = 100
test2(p1: &p)
print("p parameter is: \(p)")

```

result: 

p parameter is: 101