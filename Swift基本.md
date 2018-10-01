### 底線表示
```swift
import UIKit

var i = 100_000_000
print(i)
```

result: 
100000000

### 儲存單一字元
```swift
import UIKit

var c: Character = "2"

print(c)
```

result:
2

### \\()替換變數
```swift
import UIKit

var a = "35"
var b = "2"
print("a = \(a)" + "," + " b = \(b)")

```

result:
a = 35, b = 2

### 整數轉換
```swift
import UIKit

var r1 = Int("123")
if r1 == nil {
    print("n is nil")
} else {
    print("n is \(r1!)")
}

```

result:
n is 123

### Tuple類型
```swift
import UIKit

var t = ("a", "b", "c")
print(t.1)

```
result:
b


```swift
import UIKit

var book = (name: "Swift Developer", price: 600, page: 120)
print("Book is \(book.name), price is \(book.price), page is \(book.page)")

```

result: 
Book is Swift Developer, price is 600, page is 120

### 變數的初始化(可為nil)
```swift
import UIKit

var s1: String? = "abc"
// if s1 is not nil, print out s1 value
if s1 != nil {
    print(s1!)
} else {
    print("s1 is nil")
}

// if s1 is not nil, assign s1 to text
if let text = s1 {
    print(text)
}

```
result:
abc
abc

### 變數的初始化(不可為nil)
```swift
import UIKit

// Swift declaration s1: String! is equal to Kotlin lateinit s1: String
var s1: String! = nil

// this will occur error
print(s1.append("hello"))

```

### switch-case
```swift
import UIKit

let a = 100
switch a {
case 60..<100:
    print("in 60...100")
default:
    print("not match any")
}

```
result:
not match any


```swift
import UIKit

let a = 100
switch a {
case 60...100:
    print("in 60...100")
default:
    print("not match any")
}

```

result:
in 60...100

### fallthrough用法
```swift
import UIKit

let a = 100
switch a {
// between 60 and 100
case 60...100:
    print("in 60...100")
    fallthrough
    // the 20...50 will not check
case 20...50:
    print("in 20...50")
default:
    print("not match any")
}

```

result:

in 60...100

in 20...50

### while用法
```swift
import UIKit

var x = 10
repeat {
    print("x = \(x) \n")
    x -= 1
} while x > 0
```

result:

x = 10 

x = 9 

x = 8 

x = 7 

x = 6 

x = 5 

x = 4 

x = 3 

x = 2 

x = 1 

### for in stride用法
```swift
import UIKit

// 不包含10
// by is +1, you can set negtive value
for i in stride(from: 0, to: 10, by: 1) {
    // print the current i
    print(String(i), terminator: " ")
    
    // i will plus 1 in the end
}


```
result:

0 1 2 3 4 5 6 7 8 9 

### for in 用法
```swift
import UIKit

// include 10
for i1 in 1...10 {
    print(i1, terminator: " ")
}

print("i1 complete")

// exclude 10
for i2 in 1..<10 {
    print(i2, terminator: " ")
}

print("i2 complete")


```
result:

1 2 3 4 5 6 7 8 9 10 i1 complete

1 2 3 4 5 6 7 8 9 i2 complete

### break continue的標籤用法

```swift
import UIKit

// swift 包含break與continue用法
// 可搭配標籤使用 使break或continue的效力 作用在外圍的迴圈

iLoop:
for i in 1...10 {
    for j in 95...100 {
        print("i,j is \(i),\(j) \n")
        if (j == 97) {
            break iLoop
        }
    }
}


```

result:

i,j is 1,95 

i,j is 1,96 

i,j is 1,97 

