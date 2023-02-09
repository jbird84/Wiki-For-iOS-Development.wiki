# How to change the background color of your List in SwiftUI

Use the modifier .listRowBackground(Color.red)  
```Swift
List {
    ForEach(0..<10) {
        Text("Row \($0)")
    }
    .listRowBackground(Color.red)
}
```

You will notice only the List has the color Red though... To fix this and make the whole view/screen red add the modifier .listStyle(.plain)
List {
    ForEach(0..<10) {
        Text("Row \($0)")
    }
    .listRowBackground(Color.red)
}
.listStyle(.plain)
```

CONGRATS your whole view is not red! 