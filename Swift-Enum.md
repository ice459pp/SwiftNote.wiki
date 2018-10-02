### Enum
```swift
import UIKit

enum Season {
    case SPRING, SUMMBER, AUTUMN, WINTER
}

func showSeason(season: Season) {
    switch season {
    case .SPRING:
        print("spring")

    case .SUMMBER:
        print("summer")
        
    case .AUTUMN:
        print("autumn")
        
    case .WINTER:
        print("winter")
    }
}

showSeason(season: Season.AUTUMN)

```

result: 

autumn

### Enum有代數字
```swift
import UIKit

enum Season: Int {
    case SPRING = 0, SUMMBER = 1, AUTUMN = 2, WINTER = 3
}

func showSeason(season: Season) {
    switch season {
    case .SPRING:
        print(season.rawValue)

    case .SUMMBER:
        print(season.rawValue)
        
    case .AUTUMN:
        print(season.rawValue)
        
    case .WINTER:
        print(season.rawValue)
    }
}

showSeason(season: Season.AUTUMN)
var s = Season(rawValue: 1)
showSeason(season: s!)

```
result: 

2

1

### Enum成員
```swift
import UIKit

enum Season {
    case SPRING, SUMMBER, AUTUMN, WINTER
    
    func showSeason() {
        switch self {
        case .SPRING:
            print(self)
            
        case .SUMMBER:
            print(self)
            
        case .AUTUMN:
            print(self)
            
        case .WINTER:
            print(self)
        }
    }
}

var season = Season.AUTUMN
season.showSeason()

```

result:

AUTUMN