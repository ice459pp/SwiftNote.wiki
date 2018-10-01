### Array建立

以下兩種標準宣告跟簡單宣告都是等價的
```swift
import UIKit

// declare standard array
var int1 = Array<Int>()
var string1 = Array<String>()

// declare simple array
var int2 = [Int]()
var string2 = [String]()

// build this all three values is 10, and length is 3
var int3 = [Int](repeating: 10, count: 3)
for r3 in int3 {
    print(r3, terminator: " ")
}

print()

// build this three values is different completely, and length is 3
var names = ["Swift", "Java", "C++"]

// enumerated to show index
for (index, value) in names.enumerated() {
    print("index = \(index), value = \(value)")
}
print("names length is \(names.count)")

```

result:

10 10 10 

index = 0, value = Swift

index = 1, value = Java

index = 2, value = C++

names length is 3

### Array操作
```swift
import UIKit

var arr1 = [String]()
arr1.append("Jave")
arr1.append("Swift")
arr1.append("C++")

arr1.insert("Python", at: 1)

var arr2 = [String]()
arr2.append("Apple")
arr2.append("Bananas")

// this like copy array, not instance reference
arr1 = arr1 + arr2

arr2.remove(at: 0)
arr2.remove(at: 0)
for e in arr1 {
    print(e, terminator: " ")
}

print("")
if (arr2.isEmpty) {
    print("arr2 is empty now")
}

```

result:

JJave Python Swift C++ Apple Bananas 

arr2 is empty now

### Array sort()用法
```swift
import UIKit

var arr1 = [String]()
arr1.append("Jave")
arr1.append("Swift")
arr1.append("C++")

// this will sort arr1 itself
arr1.sort()
for e in arr1 {
    print(e, terminator: " ")
}

```
result:

C++ Jave Swift 

### Array sorted()用法
```swift
import UIKit

var arr1 = [String]()
arr1.append("Jave")
arr1.append("Swift")
arr1.append("C++")

// this will sort arr1 but not assign itself again, then return one new array
var arr2 = arr1.sorted()
for e in arr1 {
    print(e, terminator: " ")
}
print("")
for e in arr2 {
    print(e, terminator: " ")
}

```
result:

Jave Swift C++ 

C++ Jave Swift 

### 二維Array
```
var arr = [[String]] 等價於 var arr = Array<Array<String>>()
```

```swift
import UIKit

var book = [[String]]()
var names = ["Swift", "Android", "Java"]
var authors = ["Bro.", "Cindy", "Collu"]

book.append(names)
book.append(authors)

for i in book {
    for j in i {
        print(j, terminator: " ")
    }
}

```
result:

Swift Android Java Bro. Cindy Collu 

### Set建立
```
Set不能重複加入同樣的元素(Unique element)
```
```swift
import UIKit

// this num1 is Array
var num1 = ["Swift", "Android", "Java"]

// this num2
var num2: Set<String> = ["Swift", "Android", "Java"]

var r1 = num2.insert("Kotlin").inserted
print("insert success? : \(r1)")

var r2 = num2.insert("Swift").inserted
print("insert success? : \(r2)")

if (num2.contains("Java")) {
    print("num2 contain Java")
}

let removeElement = num2.remove("Swift")
if (removeElement != nil) {
    print("remove success")
} else {
    print("remove fail")
}

```
result:

insert success? : true

insert success? : false

num2 contain Java

remove success

### Set運算
```
union 連集
intersection 交集
symmetricDifference = 連集 - 交集
substracting 集合互減
```

```swift
import UIKit

var num1: Set<Int> = [1, 2, 3, 4, 5]
var num2: Set<Int> = [4, 5, 6, 7, 8]

// union
print(num1.union(num2).sorted())

// inter section
print(num1.intersection(num2).sorted())

// union result - intersection result = symmetricDifference result
print(num1.symmetricDifference(num2).sorted())

// set substract
print(num1.subtracting(num2).sorted())

```

result:

[1, 2, 3, 4, 5, 6, 7, 8]

[4, 5]

[1, 2, 3, 6, 7, 8]

[1, 2, 3]

### Set關聯判斷
```swift
import UIKit

let a: Set<Int> = [1, 2, 3, 4, 5]
let b: Set<Int> = [1, 2]
let c: Set<Int> = [4, 5, 6, 7, 8]
let d: Set<Int> = [1, 2]

print("a==b: \(a == b)")
print("b is subset of d: \(b.isSubset(of: d))")
print("a is superset of b: \(a.isSuperset(of: b))")

// this will result false, b should not be equal to d
print("b is strict subset of d: \(b.isStrictSubset(of: d))")
print("b is stric subset of a: \(b.isStrictSubset(of: a))")

// b is not relative with c
print("b is disjoint with c: \(b.isDisjoint(with: c))")

```

result:

a==b: false

b is subset of d: true

a is superset of b: true

b is strict subset of d: false

b is stric subset of a: true

b is disjoint with c: true

### Dictionary宣告
```swift
import UIKit

// this is standard Dictionary declaration
var d1 = Dictionary<String, String>()

// this is simple Dictionary declaration
var d2 = [String: String]()
```

### Dictionary 操作
```swift
import UIKit

var book = [String: String]()
book["name"] = "Swift"
book["author"] = "Dr. R"
book["price"] = "500"
book["price"] = "600"

print("book key is : \(book.keys)")
print("book value is : \(book.values)")

// for in to get info
for (key, value) in book {
    print("\(key) is \(value)")
}

let isRemove = book.removeValue(forKey: "name")

print("book name is \(book["name"])")

```

result: 

book key is : ["name", "author", "price"]

book value is : ["Swift", "Dr. R", "600"]

name is Swift

author is Dr. R

price is 600

book name is nil

