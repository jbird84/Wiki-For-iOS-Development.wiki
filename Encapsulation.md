### _Encapsulation_ is a concept by which we hide data and methods from outside intervention and usage.

Here we have a simple CarCollection class:  
This class has two price variables (paidPrice & retailPrice) and one PRIVATE variable called total.
```Swift
class CarCollection {
    let paidPrice: Int
    let retailPrice: Int
    private var total: Int?
    
    init(paidPrice: Int, retailPrice: Int) {
        self.paidPrice = paidPrice
        self.retailPrice = retailPrice
    }
    
    func wasPricePaidSmart() {
        total = retailPrice - paidPrice
        if total ?? 0 > 0 {
            print("You got a solid deal!")
        } else {
            print("That looks like a bad purchase!")
        }
    }
}
```

We don't need access to the _total_ variable anywhere outside of this class so we are able to use ENCAPSULATION and set that to private.  
NOW, let's create a car1, pass in our prices, and call our _wasPricePaidSmart_ function.

```Swift
let car1 = CarCollection(paidPrice: 100, retailPrice: 120)
car1.wasPricePaidSmart()
``` 
CONSOLE SHOULD PRINT: "You got a solid deal!"

Remember, In the above example, we encapsulated the variable _total_ by using the access specifier “private”. We hide the data of the variable _total_ from any outside intervention and usage. 