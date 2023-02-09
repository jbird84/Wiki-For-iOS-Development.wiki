# For a reusable modifier for Image in SwiftUI

1. Create an Extension of Image
```Swift
extension Image {
//Code goes here
}
```

2. Add a function (name it what you want), make sure it returns "-> some View"
```Swift
extension Image {
    
    func newCatchImageModifier(isTapped: Bool) -> some View {
     
    }
```

3. Add the parameters and the modifiers you want/need. 
```Swift
extension Image {
    
    func newCatchImageModifier(isTapped: Bool) -> some View {
        self
            .resizable()
            .aspectRatio(contentMode: .fill)
            .frame(minWidth: 0, maxWidth: .infinity, minHeight: 0, maxHeight: .infinity, alignment: .center)
            .cornerRadius(40)
            .shadow(color: Color(K.ColorName.newCatchShadowColor), radius: 8, x: 0, y: 0)
            .padding(10)
            .scaleEffect(isTapped ? 1.2 : 1)
    }
}
```