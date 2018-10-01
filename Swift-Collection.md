### 建立Array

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


