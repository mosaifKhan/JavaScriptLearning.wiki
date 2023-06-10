# `**How to declare variables in JavaScript**`

## There are three ways to declare variables-->
1. var
2. let
3. const
--------------------
Example>>>

var name;
name="Mosaif";

var num1='40';
var num2="95";
var result=num1+num2;
console.log(name,result); // To print we use (console.log())

let m=56;
m=98;  // We can update variable
let m=100  // We can't update variable
console.log(m);

**const will be always constant. We can't change or update it.
const k=69;

console.log(k);


----typeof----
using this we can check the type of the data which is stored in a variable.

----toString()----
we can change any number value into string by using toString().

----toFixed()----
var name=12.65;
It will give the round value of that number.
console.log(name.toFixed())  // OutPut--> 13
console.log(name.toFixed(1))  // OutPut--> 12.6
console.log(name.toFixed(2))  // OutPut--> 12.65

---Number()---
console.log(Number("55"));  // OutPut--> 55
Number() converts string into number.

It also capable into boolean 
console.log(Number(false));  // OutPut--> 0 
console.log(Number(true));  // OutPut--> 1    

---parseInt()---
console.log(parseInt("10 years"));  //OutPut--> 10
It will count number when string is also present with number. After the space it will not count any number.

## =====Assignment Operator======
Case 1 >>
var num1="5";

var num2=5;

console.log(num1==num2)  //OutPut--> true
Note--> Here num1 value is treated as only number due to (==).

Case 2 >>
var num1="5";

var num2=5;

console.log(num1===num2)  //OutPut--> false
Note--> Here num1 value is treated as number as well as type due to (===).

----------------------------------------------------------------------------------
##  =====Objects in JavaScript=====
We can put all functionality in object

Example>>>

var car={
    name:"Mercedes",
    model:"c200",
    color:"blue",
    weight:5000,
    workinng:true,
}
console.log(car); 
-------------------------------------------------
## =====How to Declare and Invoke a Function>>

1- Eg.>>>
function namefunc(argument1){
    console.log("Fonction is called")
}
namefunc();   //  OutPut-->  Fonction is called


2- Eg.>>>
function namefunc(argument1,argument2){
    console.log(argument1,argument2)
}
namefunc("Mosaif","Khan");   // OutPut-->  Mosaif Khan
