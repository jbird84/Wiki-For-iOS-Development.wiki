### Abstraction is an OOP concept by which we expose relevant data and methods of an object hiding its internal implementation.

Example in the real world: Let's say we go to the movies. We Buy our tickets, get our snacks/drinks, then go in to watch the movie. The theater doesn't explain how the ticket sales work or how the snacks, drinks, and movies were bought. These happen in the "background" and are hidden (in a sense). This can be thought of as ABSTRACTION.  

Let's look at an example in Swift: 

```Swift

class Calculation {
    
    let num1: Int
    let num2: Int
    
    private var total: Int?
    
    init(firstNumber: Int, secondNumber: Int) {
        num1 = firstNumber
        num2 = secondNumber
    }
    
    func add() { total = num1 + num2 }
    func subtract() { total = num1 - num2 }
    func multiply() { total = num1 * num2 }
    func divide() { total = num1 / num2 }
    
    func showTotal() {
        guard let showTotal = total else { return }
        print("Total - \(showTotal)")
    }
}
```
Now let's EXPOSE the multiply() method and showTotal() method: 
```Swift 
let figuring = Calculation(firstNumber: 30, secondNumber: 5)
figuring.add()
figuring.showTotal()
```
The multiply() method will take 30 and 5 then multiply them together. 
The showTotal() method will now print "Total - 150" to the console. 
Like the movies we do not see the logic behind these methods as we don't need to.  
(Very similar to the tickets/food/drinks/movie in the example above.)

  