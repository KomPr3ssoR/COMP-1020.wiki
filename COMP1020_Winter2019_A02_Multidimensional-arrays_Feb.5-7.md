### Multidimensional arrays
* Often, a matrix(2D)of data is needed, organized into rows and columns
* Sometimes, you might need more dimensions than 2
* Let's say you want to record the temprature in Winnipeg:
  * For each week in a year
  * For each day of each week           
  * For each hour of each day
  * **_3 dimensions:week x day x hour_**
  * Let's say now you're interested in those measurements at 5 different locations in the city:   

    that's the fourth dimension

***
### Arrays of arrays
* In java, you can have an array of any type of data, including another array:    
  `any-type[]x =  new any-type[n];//n any-type's`
* `int[]` **is a type, so you could have:**
* `int[][]x = new int[3][3]; //a 3x3 array`    
  Just like `int[]` meant an array of ints, `int[][]` means an array of arrays of ints    
* So, this is stored as (a reference to)an array of 3 things,   
  each of which is (a reference to)an array of 3 int values   
![](https://imgur.com/1lf8JV4)

***
### Accessing elements or rows   
* You use subscripts as usual to access particular elements of these arrays:   
  * `x` gives you the whole array
  * `x[1]` gives you one particular "row"
  * `x[1][2]` gives you one particular element in "row" 1
    * Same as `(x[1])[2]`

***
### Another way to see it   
* Usually, for an array of arrays of ints, you can just imagine a 2D matrix   
* Example:    
  `int[][] a = new int[3][3];`    
  `a[0][0] = 5;`     
  `a[0][2] = -3;`     
  `a[1][2] = 7;`     
  `a[2][0] = 9;`     
* **When thinking of it asa a matrix, a[r][c] is the element in row r and column c**      

***     
### A warning    
* A 2D array is not actually reresented graphically in the memory     
  it is stored as an array of arrays, just like we've seen     
* But technically there are no "rows" and "columns",     
  it's just a mental representation, you could look at it both ways    
* When dealing with more than 2 dimensions, you can't represent the dimensions    
  as rows and columns anyway    
* Just make sure you remember which dimension is which when you declare and use your multidimensional array...     
* ... and always remember that a multidimensional array is an array of arrays of [anything]   

***    
### Creating and accessing an array    
* Creating a 2D array of Strings, 4 by 10:    
  `String[][] myArray = newString[4][10];`   
* Access order is consistent with creation order(for the dimensions):    
  * Printing "row" 0 and "column" 9(remember we start counting from 0)     
  `System.out.println(myArray[0][9]);`    
* Creating a 3D array of booleans, 2 by 3 by 4:    
  `boolean[][][] myArray = new boolean[2][3][4];`       
* Access order is consistent with creation order(for the dimensions):   
  * Changing a value to true at indices(1,2,3):    
    `myArray[1][2][3] = true;`   
* There are no limits to the number of dimensions for arrays:2D,3D,4D,5D,6D,7D,etc.    

***
### Initializing with {}   
* You can use {} to initialize a multidimensional array:    
  `int[][] a = {{1,2,3},{4,5,6},{7,8,9}};`   
  `int[][] a2 = {{{1,2},{3,4}},{{5,6},{7,8}},{{9,8},{7,6}}};`    
* The "rows" don't even need to be the same size:     
  `int[][] a = {{1,2},{1,2,3,4,5,6},{1}};`    

***
### Using new     
* When you use now, like this:     
  `int[][] a =  new int[2][4]; //2 arrays, each an int[4] object`   
* You can leave the smaller arrays unallocated(the last dimensions only)    
  i.e. you must give the first k>=1 sizes, then you can leave the rest blank    
  `int[][] a = new int[2][]; //2 unspecified arrays, the 2 entries will be null`    
  `int[][][][][] a =  new int[3][5][][][]; //this works too`   

***
### "Ragged" arrays    
* You can create arrays containing smaller arrays of assorted sizes:    
  `int[][] a = new int[3][];`    
  `a[0] = new int[4];`     
  `a[1] = new int[2];`  
  `a[2] = new int[3];`    
   
 
  

   






