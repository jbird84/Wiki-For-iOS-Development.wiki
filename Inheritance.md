# Inheritance is defined as a process by which you inherit the properties of your parent. Technically, Inheritance is a process by which a child class inherits the properties of its parent class.

```Swift

//MARK: Here is an example

class Vehicle {
    var numberOfWheels: Int
    var _color: String
    var _type: String
    
    init(numberOfWheels: Int, color: String, type: String) {
        self.numberOfWheels = numberOfWheels
        self._color = color
        self._type = type
    }
}

class Car: Vehicle { }

let myCar = Car(numberOfWheels: 4, color: "red", type: "sport")
```