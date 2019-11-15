

## Experiment bubble chart
It was hard to find a good example that does exactly what I want. I first settled on this example. I was able 
[Link](https://www.pubnub.com/blog/fun-with-d3js-data-visualization-eye-candy-with-streaming-json/) to experiment visualisation

## Changing the example
I ended up using code from [this](https://bl.ocks.org/alokkshukla/3d6be4be0ef9f6977ec6718b2916d168) example. It did already what I wanted, but a the data was hard coded. So the first thing I did is request data from the server to use in my d3 visualisation.
```
let xhr = new XMLHttpRequest();
xhr.onreadystatechange = function() {
    if (this.readyState === 4 && this.status === 200) {
      let data = JSON.parse(this.responseText);

      drawChart(data)
    }
};
xhr.open("GET", `/fetch`, true);
xhr.send();
```
I used an XMLHttpRequest to call a function in my datacontroller. Once that is ready I call the function to draw the d3 chart.
```
function drawChart(data) {...}
```
I then transform the data so it can be used in the diagram.
```
const dataset = {
    children: data
};
```
I also changed the example so it is now es6.
For then visualisation itself I wanted the diagram to be slightly bigger so I increased its radius and increased the padding so the bubbles wouldn't be so close to each other.
```
let diameter = 650;
let bubble = d3.pack(dataset)
     .size([diameter, diameter])
     .padding(2.5);
```
I changed the variable names so it would take an amount and a name. Here is an example.
```
return d.Name + ": " + d.Amount;
```
