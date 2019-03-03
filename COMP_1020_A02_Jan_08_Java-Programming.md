### Naming conventions:
* You shall follow these naming conventions:
* `MyProgram` - class name starts with and uppercase letter
* `myVariable` - variable name starts with a lowercase letter 
* `MY_CONSTANT` - constant name is in all caps

***

### Comments
* Style 1
  `//Everything to the right of// is a comment`
* Style 2
  `/* Everything `
  `between /* and */`
  `over any number of lines`
  `is a comment`
  `*/`

### Data types
* Java is a strongly typed language
* Each type has:
  * A name for that type, i.e. a type identifier
  Examples: `String` `int` `double` `boolean`
  * A syntax for literals(constant values) of that type
  Examples: `"Hi"` `53` `4.57` `false`
  * Operations that you can do on that type
  Example: `+` `-` `*` `&&`

***

### The String type
* a String is a collection of characters
* Must use double quotes for literals `" "`
* Examples:
  * `"Hello World!"`
  * `" This is an entire sentence."`
  * `"T" //You can put only one character in a String`
  * `"" //or 0 characters!->called null or empty String`
* You **cannot** break a String literal over two or more lines
  `"This is`    
  `not`   
  `allowed for example"`   
* A useful String operation(more later): concatenation   
* Operator:+    
* It joins two String back-to-back into one longer String  
* Example:    
  `System.out.print("This is a long sentence that I " +`     
  `am separating into different Strings over " +`    
  `" different lines, and this works!");`    

***
### Primitive types     
* Integer types: int, long, short, byte    
* Floating point types: double, float    
* Others: char, boolean     
* Note that all primitive types start with a lowercase letter.    
  All other types will start with a capital letter(e.g. String)    
* There are 4 of them, and they vary in the amount of memory they use,      
  and the range of values that they can represent     
* `int`: 4 bytes (32 bits) ± 2147483647 <- Most common         
* `long`: 8 bytes (64 bits) ±9223372036854775807 <- Used only when you require big numbers (above 2 billion)         
* `short`: 2 bytes (16 bits) ±32767 <- Used very rarely, basically only when      
* `byte`: 1 byte (8 bits) ±127 <- you are told to do so           

***
### Integer constants     
* You can use the minus sign (-) in front    
* When you write an Integer constant (e.g. 1234), you will get an int,     
  unless you add an L at the end (e.g.1234L) and then it’s a long    
  * `123456789012` is an error – it’s too big to be an int   
  * `123456789012L` is OK – it’s a long    
  * `123456789012345678901L` is an error - it’s too big to be a long!     

***
### Floating-point types    
* Two of them (float and double)    
  * `float`: 4 bytes - approx. 7 significant digits     
  * `double`: 8 bytes - approx. 15 significant digits    
* Examples:    
  * `double`: `1.0 -0.34E-5 2.0d`    
  * `float:` `1.0f -0.34E-5f 2.0f`     
* You can always determine the exact type of any literal value:     
  **`5` is type `int`**           **`5L` is type `long`**   
  **`5.0` is type `double`**      **`5.0f` is type `float`**    
* **Important: `d` at the end gives you a `double`, `f` gives you a `float`. **
  **If you don’t put `d` or `f` at the end of the number, it will default to double**

***
### Other primitive types   
* `char`:  used to represent a single character, need to use    
  the single quote to represent it (e.g. `'a'` or `'z'`)    
* `boolean`: `true` or `false` are the only 2 possible values    

***
### Types and the + operator   
* + is a binary operator (i.e. it needs two operands)   
* It can accept any two primitive data types or String    
* There are rules for what type of data you get as the    
  result, and some combinations don’t work    
  * `'a' + true` -> error: bad operand types for binary operator `'+'`    
  * `'a' + 1` -> 'b'` chars are represented internally by a code, so by adding 1 you get the next char    
* If either side of a + operation is a String, then:    
  * + means concatenation automatically     
  * if the other operand is not a String, it is first converted to one    
     (any data type in Java can be converted to a String), and then concatenated    
  * Example with Strings:     
    `System.out.println(“I am “ + 1000 + “ years old”); //prints: I am 1000 years old`   
    `System.out.println(20 + “19”); //prints: 2019`   
* If the two operands are numbers (any type of number, Integer or floating-point),    
  you will get an addition    
  * Example:    
  `31 + 0.5 = 31.5 //double`   
  Java always converts the number with the lowest “precision” to the highest one, before making the addition.   
  Then the results will have the highest “precision”. In this case, the int is converted to a double and the    
  addition is made. Order is: double > float > long > int > short > byte   

***
### Standard arithmetic operators   
* `+` and `-` : addition and subtraction (binary), and unary `-`   
* `/` : division  remember that integer division discards the remainder: `5/2 = 2`   
* `*` : multiplication    
* `%` : modulo (gives you the remainder of a division)    
* There is no exponentiation or power operator (we have to use Math library for that, e.g. `Math.pow(4,3)` )

***
### Variable declaration   
* You have to declare a variable before you can use it
* Variable declaration is when you define the type of the variable   
  * Remember that Java is a strongly typed language: it needs you to declare what is the type of each variable   
    that you use
* When declaring a variable:    
1. you put the type of the variable first    
2. followed by the name you want to give to the variable    
3. optionally, you can initialize the variable at the same time: assign a value to it, using the `=` operator    
4. end the line with a semicolon (`;`)   
* Examples:   
  `int hours;`    
  `double price;`    
  `int age =55;`   
  `String name = "John";`    

***
### Choosing variable names    
These rules will make your code more readable:    
1. Choose meaningful names     
`int i;`    
`double nb;`   _Could refer to anything! Not meaningful!_   
`int height;`       
`double gasPrice;`   _More specific and meaningful! Good!_   
2. Use short names     
`//The following name is way too long`     
`int theNumberOfWeeksInTheSemester;`    
`//This is much better`      
`int nbWeeks;`    
3. Use comments to describe the purpose of variables    
`int nbWeeks; //number of weeks in the term`    
`double avgGasPrice; //average price of gas in Manitoba`    

***
### Assignment statement    
* The assignment operator is `=`     
* It is a binary operator: it has a **left** and a **right** operand     
  `int age = 20;`    
* It assigns what is on its **right** to what is on its **left**    
* As mentioned previously, each variable in Java has a type    
  (you choose it when you declare the variable)    
* Every expression or piece of data that you put on the    
  right side of the assignment operator also has a type     
  `int variable = 2 + 2; //This expression will beevaluated first (result will be int), and then assigned`   
* Both types, on each side of the assignment operator, **must match, or be compatible**    

***
### Assignment compatibility     
* There are rules for what types of data you can assign to what types of variables    
1. Strings are only compatible with Strings    
   **Examples:**   
   `String name;`    
   `name = 57.3; //error – no automatic conversion is done.`   
   `name = "57.3"; //OK`    
   `name = ""+57.3; //Cheap trick. Now it’s a String. OK.`   
2. Numbers can be converted to “bigger” (or more “precise”) forms, but not the other way around    
   double > float > long > int > short > byte   
   bigger <---------------------------smaller    
   **Examples:**   
   `int intValue = 0;`    
   `double doubleValue = 0;`      
   `float floatValue = 0;`   
   `intValue = 57.3; //Error. Can’t handle the .3`    
   `doubleValue = 57; //OK. I can add .0`   
   `floatValue = doubleValue; //Error. Too many digits to fit.`     
   `doubleValue = floatValue; //OK. double is bigger, so float fits`   
* Remember to always pay attention to types    
  `5`, `5L`, `5.0` and `5.0f` are not the same!    

***
### Defining methods     
* A method is made up of two parts:   
  * A signature (which defines a modifier, a return type, the name of the method and a list of    
    parameters)    
  * A body (block of statements performed when the method is called)   
  **Example:**   
  `static void printMessage (String message)`    
  `{`    
    `System.out.println(message);`    
  `}`       
  * `static` is the modifier(always use static for now)   
  * `void` is the return type, always needed, must be void if nothing is returned by the method    
  * `printMessage` is the name of the method(you choose the name, convention is for the first word to be a 
     verb)   
  * `String message` is the parameter, if there are more than one parameter, separated by commas.   
    each parameter must be declared as a normal variable (type + name)    
  * `{`    
    `System.out.println(message);`    
    `}` This part is the body, enclosed within {}   
* If your method returns something, you need to define the return type in the signature (instead of using void)   
* Then the last statement of the body should be a return statement    
   (return followed by an expression or variable to be returned, and a semicolon to end the statement)   
  **Example with 2 parameters, and a returned value:**    
  `static double calculateTotal (double tax, double subTotal)`    
  `{`   
     `return subTotal + subTotal * tax;`    
  `}`     
  * `double` is the return type        
  * `return subTotal + subTotal * tax;` is the return statement     
* A void method does not need a return statement (it will stop when the end of the method is reached)    
* A non-void method must have a return statement, and the returned value must be of the same return type   
   (or compatible with the return type) defined in the signature     

***
### Where do method go?    
* In the Java file (of course)   
* In the class body    
* Typically after the main   
  * The order of method definitions does not matter to Java, but by convention we usually put the main    
    method first (or last sometimes)   
* Reason: we want to be able to find the main easily -> makes the code more readable    

***
### Calling methods    
* We call a method using its name, followed by parentheses `()`   
  * If the method does not use parameters, leave the parentheses empty `()`   
  * If the method requires parameters, put them inside the parentheses, separated by commas, in the same order     
    as they were listed in the signature
* If the method returns a value, the method call can be used as a data item    
  `int bigNb = 6*Math.max(23,45)+1;`    
* If the method does not return a value `(void)`, use it as a statement ending with a semicolon `;`   
  `System.out.println("The big number is " + bigNb);`    
  **Example:**    
  `public class MyTest{`   
     `public static void main (String[] args){`        
        `double itemPrice = 59.99;`    
        `String myMessage = “Hello!”;`      
        `printMessage(myMessage);`     
        `printMessage(“I can also put a String here directly”);`      
        `double total = calculateTotal(0.13, itemPrice);`      
        `printMessage(“The total is ” + total + “$”);`       
  `}`    
  `//Assume that methods defined earlier are here`    
`}`   

***
### Global variables    
* Global variables must be declared outside of any method    
  * for now be sure to add the `static` keyword in front    
  `public class GlobalExample{`     
     `static int id = 1001;`      
   `}` //global var is accessible anywhere in the class    
  `public static void main (String[] args){`   
`int local = 55; //local var, exists only in this block`    
`System.out.println(“Id is: “ + id);`    
`System.out.println(“local is: “ + local);`         
`}`    
`}`  

***
### Named constants   
* Adding the keyword `final` before a declaration    
  * makes it a “constant” not a “variable”   
  * promises that its value will never change    
    * produces an error if you ever try to change it   
* Naturally, it should be given a value with `=`    
* Convention: use ALL_UPPER_CASE for constants    
  `int userInput; //This is a regular variable`    
  `final double TAX_RATE = 0.14; //This is a constant`     
* You can have a global constant -> just add `static`   
  `public class MyProgram{`   
    `static final double TAX_RATE = 0.14; //global constant`   
`public static void main (String[] args){`   
`//statements here`    
`}`    
`}`    

***
### Input using Scanner   
* Scanner can be used to get input (keyboard input) from the user during the execution of a program   
* Very useful if you need to interact/prompt the user for some information    
* To use Scanner, you first need to import the class from the library, using this statement at the very top of    
  the file:    
  `import java.util.Scanner;`    
* Then, in your program, use the special declaration statement to create the Scanner object:    
  `Scanner keyboardInput = new Scanner(System.in);`    
  `keyboardInput` is a variable name, you can call it whatever you want    
* Now, on this Scanner object that we just created, we can use any of these methods to get input    
  `keyboardInput.nextInt()    -> int`   
  `keyboardInput.nextLong()   -> long`   
  `keyboardInput.nextFloat()  -> float`   
  `keyboardInput.nextDouble() -> double`   
  `keyboardInput.next()       -> String`   
  `keyboardInput.nextLine()   -> String`   **Returns the entire line, including blank spaces**    
  **Return only the next token: sequence of non-blank characters**   
  **These methods automatically convert the keyboard input to the specified type. You will get an error if**     
  **the next token entered by the user is not of the expected format**

***
### Type conversions   
* We have seen before how to convert a number to a String (using the empty string and concatenation)   
* You will often have to do the opposite: from String to number (e.g. from command line arguments)    
* `“57”` is not the same as `57` -> you cannot store a String in an int variable    
* String to primitive type conversion:    
  `Integer.parseInt(String)` -> to int    
  `Long.parseLong(String)` -> to long    
  `Double.parseDouble(String)` -> to double    
  `Float.parseFloat(String)` -> to float    
  `Boolean.parseBoolean(String)` -> to boolean    
* Replace `String` in the above methods by any String you want to convert.    
  Once again, the String must be convertible to the corresponding type, otherwise you’ll get an error.    
* Replace `int`/`long`/`double`/`float`/`boolean` in the above methods by the variable of that type you want to convert.    
* These methods are called automatically by Java when you concatenate these primitive types with a `String`.    

***
### Conversion by casting    
* You can also force conversion between some types of values using type casting    
* Use (desiredType) in front of the variable/value to convert
  **Example**   
  `double d = 102.3;`    
  `int i = (int) d;`    
  `System.out.println(i); //102 will be printed, the .3 is dropped`    
* When converting a floating-point number to an integer type, all decimals just disappear     
  (equivalent to rounding down)    
  **Example**    
  `double d = 102.999999999`    
  `int i = (int) d;`     
  `System.out.println(i); //102 will be printed, it’s not rounded to the nearest integer`          
* Type casting is used to go from a “bigger” to a “smaller” numeric type (`double` → `float` → `long` → `int`)     
* Casting can make you lose information (e.g. when going from double to int, you lose the decimals)    
* You cannot cast Strings to/from numbers     
  * Use the methods shown previously     

***
### Operators ++ and --     
* They must be used on a variable only    
* `++` is the incrementation operator (adds 1 to the value of the variable)    
  → equivalent to `x = x + 1`;    
* `--` is the decrementation operator (removes 1 to the value of the variable)     
  → equivalent to `x = x - 1`;     
* They can be used as a prefix or postfix to the variable   
* `x++` → returns the value of x and then increments it     
* `++x` → increments x and then returns its value     
  **same principle for decrement**     
  **Example:**    
  `int x = 5;`    
  `System.out.println(x++); //prints 5`    
  `System.out.println(x); //prints 6`    
  `System.out.println(++x); //prints 7`    

***
### Other ways of incrementing     
* `++` only increments by one (same for `--`, decrements by one)   
* If you want to increment (decrement) by more than one, use `+=` (`-=`)     
  **Example:**     
  `x = x + 2` → equivalent to `x += 2`    
  `x = x - 5` → equivalent to `x -= 5`   
  `x = x / 2` → equivalent to `x /= 2`       
  `x = x * 10` → equivalent to `x *= 10`     

***
### The boolean type   
* Recall that `boolean` can take 2 values: `true` or `false`    
  `boolean myBool = true;`    
  `myBool = false;`   
* Three operations on `boolean`:    
  * `&&` → and (binary)     
  * `||` → or (binary)    
  * `!` → not (unary)      

***
### Relational operators     
* Operators that test a relation between two values and
return a `boolean`    
* Six relational operators:    
  * `==` → equal to
  * `!=` → not equal to
  * `<` → less than
  * `<=` → less than or equal to
  * `>` → greater than
  * `>=` → greater than or equal to     
* Special note on `==`     
  * Do not use on Strings → not appropriate for comparing Strings      
  * Use instead:     
    `string1.equals(string2) //returns true or false`     
    `string1.compareTo(string2) //returns an int (char value difference between first 2 dissimilar chars) → returns 0 if Strings are identical`     
* Also, do not use `==` or `!=` for booleans      
  * It’s completely redundant and useless      
    `flag == true` → equivalent to: `flag`       
    `flag != true` → equivalent to: `!flag`      

***
### Conditions - if, else if, else    
* The `if`, `else if` and `else` statements give us choices      
* The `if` and `else if` statements must be followed by an
expression giving a boolean result within parentheses      
  * `else` is not followed by an expression      
* Then you open a block (using curly brackets {})
containing the statements to be executed if the
expression is `true`     
  **Example**     
  `int number = -5;`     
`if (number > 0){`    
`System.out.println(“Positive number”);`    
`}`     
`else if (number == 0)`     
`System.out.println(“Zero”);`     
`else`     
`System.out.println(“Negative number”);`

***
### Loops    
* There are three different types of loops that you can
use:     
  * for loops    
  * while loops    
  * do - while     
  * You can always get the same end result with any of
the three types, but in most cases one specific type of
loop will be more appropriate for the task     

***
### For loops   
* Probably the one we use most often    
  **Example**   
  for ( int i = 0; i <= 10; i++ ) {     
System.out.println(i);     
}      

***
### While loops    
* While loops only require a boolean expression inside
parenthesis    
  **Example**    
  int counter = 0;     
while ( counter <= 10 ) {     
System.out.println(counter);      
counter++;     
}      

***
### Do - while loops     
* Do - while is similar to a while loop, except that it
executes the block first, and then checks the boolean
expression → guarantees at least 1 execution of block    
  **Example**     
  int counter = 0;    
do {    
System.out.println(counter);    
counter++;    
}    
while ( counter <= 10 );     

***
### Loops - special statements   
* Two specific keywords can be used inside any type of
loop:     
* break  immediately terminates the inner loop     
* continue  immediately skips to the next iteration
of the loop     
    




 
      
      


   



  


     
  



  




 








  


   
    
   


                   


   



  




   
       
  











   
