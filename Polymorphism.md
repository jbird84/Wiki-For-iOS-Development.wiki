### Polymorphism allows us to interact with multiple types through a single uniform interface. In the object-oriented programming world, the single uniform interface usually comes from a superclass, while in the protocol-oriented programming world, that single interface usually comes from a protocol.  

Let's say we work for a construction company (mainly dealing with window installs) and our boss wants to show our customers the price of our windows based on their color.  

So we make an enum for our colors. Then the class Window with a method in it to show a price based on the color. 
```Swift
enum ProductColor {
    case black
    case red
    case blue
    case green
    case yellow
}

class Window {
    
    var productColor: ProductColor = .black
    var cost: Int?
    
    func findTotalCost(productColor: ProductColor) {
        switch productColor {
        case .black:
            cost = 200
        case .red:
            cost = 300
        case .blue:
            cost = 500
        case .green:
            cost = 300
        case .yellow:
            cost = 900
        }
    }
}
```

Now our boss says "We are going to start doing a ton of door jobs now and we need to show the customer prices of doors based on the door color."  
  
So, we copy our Window class and create a Door class 

```Swift
class Door {
    
    var productColor: ProductColor = .black
    var cost: Int?
    
    func findTotalCost(productColor: ProductColor) {
        switch productColor {
        case .black:
            cost = 600
        case .red:
            cost = 650
        case .blue:
            cost = 800
        case .green:
            cost = 800
        case .yellow:
            cost = 1100
        }
    }
}
```

This is great except if the boss keeps adding more and more items, it will start to become tough to manage. This is where Polymorphism is POWERFUL and comes into play.  

Create a new class called Product
```Swift
class Product {
    var productColor: ProductColor = .black
    var cost: Int?
    func findTotalCost(productColor: ProductColor) { }
}
```

Now both Windows and Doors can inherit Product and _override_ the findTotalCost() method. 

```Swift
class Window: Product {

    override func findTotalCost(productColor: ProductColor) {
        switch productColor {
        case .black:
            cost = 145
        case .red:
            cost = 165
        case .blue:
            cost = 200
        case .green:
            cost = 355
        case .yellow:
            cost = 600
        }
    }
}  

class Door: Product {

    override func findTotalCost(productColor: ProductColor) {
        switch productColor {
        case .black:
            cost = 555
        case .red:
            cost = 725
        case .blue:
            cost = 700
        case .green:
            cost = 875
        case .yellow:
            cost = 1000
        }
    }
}
```

See we are able to override the method for each class above to work in our favor. That is the beauty of Polymorphism!