1. [Data format](#data-format)
2. [General information](#general-information)
3. [Downloading the graph](#downloading-the-graph)

## Data format

### Traditional metrics

![traditional-metrics-data-format](http://i.imgur.com/EHNLy5F.png)

The above data illustrates the format to adopt when using graphs in the traditional metrics section, with the exception of the Success/Error Rate Comparison graph, which is discussed below.

Note that the column headings are strictly for legibility and the content will be disregarded, however, these cells must **not** be omitted. If headings are not included the parser will assume omit the first line of your data.

Also please note that the order of the data has no bearing on the outcome, so long as data is labelled consistently.

### Success/Error Rate Comparison

This graph is a utility graph which allows for comparison between multiple tasks for up to two different sites. As such it has its own data format, pictured below.

![success/error-rate-comparison](http://i.imgur.com/mZy0nCN.png)


### Confusion matrix

![confusion-matrix-data-format](http://i.imgur.com/uFGL98r.png)

The above data illustrates the format to adopt when using graphs in the confusion matrix section.

Note that although some cells contain data which is disregarded in graph calculations, the format should still be strictly adhered to. In other words, the cell configuration should be followed exactly.

## General information

### Completion time

The completion time graph features the ability to interpret and differentiate between seconds and minutes based on words and letters (E.g. m, s, mins, sec, minutes, seconds) used in the data. If it fails to understand the letters it disregards them and defaults to seconds.


---
## Downloading the graph

### 1. Click the ![camera icon](http://i.imgur.com/e8dDvWq.png) icon in the graph controls:

![camera icon click](http://i.imgur.com/3bPUnLY.png)

### 2. Save the image through your browser:

![save image](http://i.imgur.com/xQPat3K.png)

