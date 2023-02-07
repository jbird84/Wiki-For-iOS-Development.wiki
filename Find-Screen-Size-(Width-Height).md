# Using GeometryReader
```Swift
GeometryReader{ geometry in
   Text("Testing")
      .frame(width: geometry.size.width)
}
```

# Using UIScreen.main.bounds from UIKit
```Swift
VStack {
    GeometryReader {geometry in
        VStack (alignment: .leading){
            Text("View 2").bold()
            Text("Screen width: \(geometry.size.width)")
            Text("Screen Height: \(geometry.size.height)")
        }
        .padding()
        .background(Color.red)
        .foregroundColor(Color.white)
    }
}
.frame(width: 250, height: 250)
```

### You can see that there are two ways of getting what you need in this problem. 

Links: 
* [Got my info from this article](https://thinkdiff.net/how-to-get-screen-size-in-swiftui-cfeb0f54fe0e)