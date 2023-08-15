# DECIMAL

The DECIMAL datatype is used to store fixed-precision decimal numbers, also known as exact numeric values. It's particularly useful when precision is critical, such as when dealing with financial or monetary data. By specifying the total width and the scale, it can ensure that the database retains the intended accuracy for financial and other critical calculations.

## Using DECIMAL 

The usage of the DECIMAL datatype is to accurately store decimal numbers with a specified number of digits for both the whole part and the fractional part. This precision ensures that calculations involving decimal numbers are not subject to rounding errors. The DECIMAL datatype will be declared after a column name, for example : 
```sql 
CREATE TABLE table1 (
  column1 datatype,
  column2 DECIMAL(10, 2), # The number can be (12345678.09) , however it cannot be (123456789.11) or (12.345)  
  column3 datatype
);
```
In the following example the DECIMAL datatype is declared after naming the column then is followed by the two numbers in parenthesis. The first number,
will declare the total number of digits (both before and after the decimal point). The second number, will declare the number of digits after the decimal point. So the total number of digits cannot surpass 10 however, the number of decimal point digits cannot surpass 2.

