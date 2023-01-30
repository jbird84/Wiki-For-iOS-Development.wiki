# What is a CONTROL TRANSFER STATEMENT?
Control transfer statements change the order that your code is executed in. You use these when you have specific situations where you would like to change the normal execution of code based on a condition that you specify. 

# What are the 5 Control Transfer Statements are? 

* Continue
* Break 
* Fallthrough
* Return
* Throws

* CONTINUE: 
	Think of loops like a lap around the track. 
	The _continue statement_ says "I am done with this lap" and goes back to the top of the loop and takes another lap. 

`
//MARK: CONTINUE
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
var newNumbers: [Int] = []
for number in numbers {
    if number == 8 {
         continue
    }
    
    newNumbers.append(number)
    print(newNumbers)
}
`

Video that explains this: https://www.youtube.com/watch?v=wD1T9uYcGJM