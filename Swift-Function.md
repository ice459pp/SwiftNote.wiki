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

### Function指派
```swift
import UIKit

func plus(num1: Int, num2: Int) -> (num1: Int, num2: Int, result: Int) {
    return (num1, num2, num1 + num2)
}

let r1 = plus(num1: 2, num2: 3)
print("r1.num1 is \(r1.num1), r2.num2 is \(r1.num2)")

let myPlus: (Int, Int) -> (Int, Int, Int) = plus

// you call myPlus(2, 3) is equal to call plus(2, 3)
let r2 = myPlus(2, 3)
// but r2.num1 occur error, because r2's type is (Int, Int) -> (Int, Int, Int)
// not r1's type (num1: Int, num2: Int) -> (num1: Int, num2: Int, result: Int)
print("r1.num1 is \(r2.0), r2.num2 is \(r2.1)")

```
result:

r1.num1 is 2, r2.num2 is 3

r1.num1 is 2, r2.num2 is 3

### 高等Function
```swift
import UIKit

// this will return one function that two Int parameter return String type
// return type is (Int, Int) -> String
func math(isAdd: Bool) -> (Int, Int) -> String {
    return isAdd ? add : substract
}

func add(num1: Int, num2: Int) -> String {
    return String(num1 + num2)
}

func substract(num1: Int, num2: Int) -> String {
    return String(num1 - num2)
}

let calculate = math(isAdd: true)
print(calculate(2, 3))

```

result: 

5

### 巢狀Function
```swift
import UIKit

func math(isAdd: Bool) -> (Int, Int) -> String {
    func add(num1: Int, num2: Int) -> String {
        return String(num1 + num2)
    }
    
    func substract(num1: Int, num2: Int) -> String {
        return String(num1 - num2)
    }

    return isAdd ? add : substract
}

let calculate = math(isAdd: true)
print(calculate(2, 3))

```
result: 

5

### Closure閉包
```
Closure是函式的一種 但沒有名稱
```

```swift
import UIKit

func printCalculate(num1: Int, num2: Int, plus: (Int, Int) -> Int) {
    let result = plus(num1, num2)
    print("result is \(result)")
}

func add(x: Int, y: Int) -> Int {
    return x + y
}

// this is normal function parameter expression
printCalculate(num1: 1, num2: 2, plus: add)

// this is closure parameter expression
printCalculate(num1: 1, num2: 2, plus: {(x: Int, y: Int) -> Int in return x + y})

// simple you can ignore closure parameter
printCalculate(num1: 1, num2: 2, plus: {(x, y) in return x + y})

// more simple expression, you can ignore return keyword
printCalculate(num1: 1, num2: 2, plus: {(x, y) in x + y})

// more simple expression, you can use $index parameter
printCalculate(num1: 1, num2: 2, plus: {$0 + $1})

// more simple expression, you can ignore plus:
printCalculate(num1: 1, num2: 2) {$0 + $1}

```

result: 

result is 3

result is 3

result is 3

result is 3

result is 3

result is 3

