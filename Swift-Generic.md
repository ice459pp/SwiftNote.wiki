### Class泛型
```swift
import UIKit

class Book<A, P, N> {
    var author: A
    var price: P
    var name: N
    
    init(author: A, price: P, name: N) {
        self.author = author
        self.price = price
        self.name = name
    }
    
    func showInfo() {
        print("author is \(author), price is \(price), name is \(name)")
    }
}

var book = Book<String, String, String>(author: "DR.B", price: "200", name: "Swift")
book.showInfo()

```

result:

author is DR.B, price is 200, name is Swift


### method泛型
```swift
import UIKit

class Book {
    var price = 0
    
    init(price: Int) {
        self.price = price
    }
    
    func showBookInfo() {
        print("Book price is \(price)")
    }
}

class ComputerBook: Book {
    
    override init(price: Int) {
        super.init(price: price)
    }
    
    func showComputerBookInfo() {
        print("Computer Book price is \(price)")
    }
}

class BookShop {
    func showBooks<T: Book>(books: [T]) {
        for book in books {
            book.showBookInfo()
        }
    }
}

class ComputerBookShop: BookShop {
    override func showBooks<T>(books: [T]) where T : ComputerBook {
        for cpBook in books {
            cpBook.showComputerBookInfo()
        }
    }
}

var books = [ComputerBook]()
books.append(ComputerBook(price: 100))
books.append(ComputerBook(price: 200))
books.append(ComputerBook(price: 300))

var computerShop = ComputerBookShop()
computerShop.showBooks(books: books)

```

result: 

Computer Book price is 100

Computer Book price is 200

Computer Book price is 300
