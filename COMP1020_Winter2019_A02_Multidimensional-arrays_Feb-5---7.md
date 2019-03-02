### Multidimensional arrays
* Often, a matrix(2D)of data is needed, organized into rows and columns
* Sometimes, you might need more dimensions than 2
* Let's say you want to record the temprature in Winnipeg:
  * For each week in a year
  * For each day of each week           
  * For each hour of each day
  * **_3 dimensions:week x day x hour_**
  * Let's say now you're interested in those measurements at 5 different locations in the city:   

    that's fourth dimension

***
### Arrays of arrays
* In java, you can have an array of any type of data, including another array:    
  `any-type[]x =  new any-type[n];//n any-type's`
* `int[]` **is a type, so you could have:**
* `int[][]x = new int[3][3]; //a 3x3 array`    
  Just like `int[]` meant an array of ints, `int[][]` means an array of arrays of ints    
* So, this is stored as (a refenrence to)an array of 3 things,   
  each of which is (a reference to)an array of 3 int values   
![](https://imgur.com/1lf8JV4)

***
### Accessing elements or rows   
* You use subscripts as usual to access particular elements of these arrays:   
  *** x gives you the whole array**
