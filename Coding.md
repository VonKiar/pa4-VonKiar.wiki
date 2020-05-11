Code should be easy to read and understand.
Some common guides are:

* Use descriptive variable names
* Introduce an explanatory variable to replace complex inline expression
* Simplify expressions

Here is an example:
```java
public XYChart.Series<String, Number> draw(String[] boxValue, 
        TextField field1, TextField field2, TextField field3) {
        
    Reader reader = new Reader("tracker/csv/confirmed.csv");
    String region = "";
    if (boxValue.length > 1) region = boxValue[1].strip();
    String[] temp = reader.getData(boxValue[0].strip(), region);
    XYChart.Series<String, Number> series = new XYChart.Series<>();
    for(int i = 4; i<temp.length; i++) {
        series.getData().add(new XYChart.Data<>(reader.getHeader()[i], Integer.parseInt(temp[i])));
        field1.setText(temp[i]);
    }
    series.setName("Infected Cases");
    return series;
}
```

This code is hard to understand.  It would be easier if the names were more descriptive.
The reader has to study Reader.getData and Reader.getHeader to figure it out.

Refactor 1: *Use descriptive variable names*

```java
public XYChart.Series<String, Number> draw(String[] inputValues, 
        TextField field1, TextField field2, TextField field3)        
    Reader reader = new Reader("tracker/csv/confirmed.csv");
    String country = inputValues[0].strip();
    String region =  inputValues.length>1 ? inputValues[1].strip() : "";
    String[] data = reader.getData(country, region);
```
Now the reader can see you are reading some data for a courngy and region.

Refactor 2: *Introduce Explanatory Variable*

```java
    XYChart.Series<String, Number> series = new XYChart.Series<>();
    String[] dates = reader.getHeader(); // getHeader() actually returns observation dates (x-axis)
    for(int i = 4; i<temp.length; i++) {
        series.getData().add(new XYChart.Data<>(dates[i], Integer.parseInt(data[i])));
        field1.setText(data[i]);
    }
```
Apply "Introduce Explanatory Variable" again:  what is `series.getData()`?  It is being **redundantly** called inside a loop.   
Assign it to a variable instead of redundant method calls.

```java
   ObservableList<XYChart.Data<String,Number>> chartdata = series.getData();
   for(int i = 4; i<temp.length; i++) {
        chartdata.add(new XYChart.Data<>(dates[i], Integer.parseInt(data[i])));
        field1.setText(data[i]);  // LOGIC ERROR?
    }
```
After all that, it looks like a logic error: each time through the loop you call `field1.setText()`,
replacing the previous value.

Refactor 3: *Replace the for Loop*

The `for` loop is adding 1 element at a time to the observable list of x,y values to plot.
A much more efficient way would be set **all** the X-values at once (using arrays),
and set all the Y-values at once (using another array).

To do this, you need to revise the "model" for data used in the application,
so that the arrays contain only data.  Then you can use:

```java
chartdata.add( new XYChart.Data(x_axis_data, y_axis_data) )
```
to set the entire data series in one command. (No "for" loop.)


Refactor 4: *Eliminate unnecessary parameters*

`field2` and `field3` are never used in this method.