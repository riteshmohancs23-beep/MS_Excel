# Basics
- You can also directly type references into a Python cell with the xl() function. For example, to reference cell A1 use xl("A1") and for the range B1:C4 use xl("B1:C4"). For a table with headers named MyTable, use xl("MyTable[#All]", headers=True).
- <u> for example</u>
``` python
x=xl("A1")
y=xl("B1")
x+y
## this will be returning a sum of that function definiton
```
- To enter into a pyhton cell just write **=py(**
-  But in a Python in Excel worksheet, Python cells calculate in row-major order. The cell calculations run across a row (from column A to column XFD), and then across each following row down the worksheet.

- Python statements are ordered, so each Python statement has an implicit dependency on the Python statement that immediately precedes it in the calculation order.

- The calculation order is important when defining and referencing variables in a worksheet, because you must define variables before you can reference them.
- **For any of the errors use the given link to resolve them which contains majority of the errors**
