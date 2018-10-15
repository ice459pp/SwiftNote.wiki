
### storyboard調整最小可見範圍
command + = 調整label最小可見範圍

### 複製 
針對物件alt拖動，達到複製效果

### 圖片表示
1x => photo.png
2x => photo@2x.png
3x => photo@3x.png

### Logo表示
logo表示

20pt/1x => Icon-App-20X20@1x.png

20pt/2x => Icon-App-20x20@2x.png

20pt/3x => Icon-App-20X20@3x.png

40pt/1x => Icon-App-40X40@1x.png

40pt/2x => Icon-App-40x40@2x.png

40pt/3x => Icon-App-40X40@3x.png

### Like Android SharePreference(臨時儲存) 

get key-value
```swift
UserDefaults.standard.set(value: Any?, forKey: String)
```

set key-value
```swift
UserDefaults.standard.object(forKey: String)
```