## A "Model" for Covid Data

Applications are often viewed has having "layers" or "components".  
One components is the **model** that contains classes that represent real things or concepts
in your application.  This component contains data and logic related the the problem domain.

The model is separate from the classes for the UI and does not depend on the UI or any of its parts,
including the controller.

### Conceptual Model

The Covid-19 data consists of many **data sets**, such as total confirmed cases, deaths, and recovered cases.

Each **data set** contains many **data series**: one data series for each Country plus additional series for many Country-Regions.

Each **data set** also contains a date series, which contains dates of observations in each **data series**.  This data series (dates) serves as the x-axis values in charts.

There may also be synthetic **data sets** you can create from existing data sets.  In particular, the daily number of new cases can be created as differences in the "confirmed cases" data set.
You could also create a synthetic data set of *smoothed* data, by applying a moving average to an existing data set.

### Separate the Model from the Controller

The class that manages the UI is the controller.  It should not be responsible for getting data
or converting data from one form to another.  The model does that.

The Model contains a representation of "concepts" in the application (like a dataset)
plus classes needed to implement it (like a Reader).

### Model for a Data Series

Looking at the available covid data, each data series contains:
* country name
* region name
* longitude (double)
* latitude (double)
* data (integer values)

Since JavaFX ChartXY methods are parameterized, and type parameters must be reference types not primitive types,
it makes sense to save the series data as `Integer` instead of `int`.  So, at the code level you could model a DataSeries like this:
```java
class DataSeries {
    String country;
    String region;
    double latitude;
    double longitude;
    Integer[] data;

    public Integer[] getData() ...
    // more methods
}
```


### Model for a Data Set

A data set has a name, such as "recovered cases", (maybe) a last-updated date,
a date series, and a collection of Data Series (one for each country or country-region).

A first implementation of a model for this could be:

```java
class DataSet {
    String name;
    LocalDate lastUpdate;

    LocalDate[] dateSeries;  // or make this a DataSeries

    // collection of all the DataSeries
    Map<String,DataSeries> dataSeries;

    // the application wants to get one data series at a time (e.g. country or region)
    // so as a convenience:
    DataSeries getDataSeries(String country, String region);

    // and maybe, if it makes the code simpler.  Get the country-level data series.
    DataSeries getDataSeries(String country);
}
```

### Accessing the DataSets

Downloading data, creating data series, and creating data sets are all part of the model's
responsibility.  The JavaFX controller should just *ask* for a DataSet (e.g. confirmed cases).
A class in the model takes care of managing all the datasets, downloads, and data series.

You might define a Singleton factory class for this.   Then the controller could issue
commands lines:
```java
// Java often uses names with an "s" for factory classes.
// If you prefer DataFactory or something else, that's fine.
DataSets factory = DataSets.getInstance();
// what data is available?
String[] types = factory.getDataSetNames();
// get one data set
DataSet dataset = factory.getDataSet("confirmed");
// get Series for one country
DataSeries series = dataset.getDataSeries("Thailand");
```

### Model for Dates

Each data set contains a series for the observation **dates**.
You can model these as "Categories", which can be any value, but that discards
some information -- the dates are actually sequential with a known interval
(1 day unless there is missing data).

Your choice how to stores dates (x-axis values) may effect how you draw things in JavaFX.
If dates are treated as strings (categories) it will be different than treating
them as numbers (offset from a starting date).

### Refine the Model

After implementing this, you may find that it doesn't fit well with what you want to do
or is missing some part.  After implementing an initial model and testing it,
you can refine the model using refactoring.

The important rules for refactoring are: 
* have working code before refactoring
* have tests for the code before refactoring (can be manual tests)
* refactor in small steps -- refactor one thing and test it
