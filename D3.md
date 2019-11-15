## How D3 works
### Adding d3
To add d3 to your poject you need to include the library. You can add the entire library like this 
```
<script type="text/javascript" src="https://d3js.org/d3.v4.min.js"></script>
```

However you now load all the modules of d3. It is cleaner to only add what you need. D3 is entirely modular so you can include specific packages.
```
import { select, json, geoPath } from 'd3
```
Keep in mind that you need a bundler like web pack or rolup to make this work.

#### Versions
Take a look at the version you are using because some examples use older versions which will not be compatible with your functions.

### D3 Functions
#### Select
```
d3.select("body")
```
Select simply selects an element. You can use it to add more properties to it or do other stuff.
```
d3.select("body")
	.append("svg")
	.attr("width", diameter)
	.attr("height", diameter)
	.attr("class", "bubble");
```

### selectAll
```
let node = svg.selectAll(".node")
```
Selects all elements from the DOM. Here I select all nodes.

#### Append
```
.append("g")
```
Appends new elements. Here I add `<g>` for every node.

#### Hierarchy
```
let nodes = d3.hierarchy(dataset)
```
.hierarchy creates a root node from my dataset structure.

#### Enter
```
.enter()
```
Selects the items that are missing.

#### Data
```
.data(bubble(nodes).descendants())
```
Get all data from the nodes descendants.

#### Text
```
.text(function(d) {
     return d.data.Amount;
})
```
Fills the text svg element with the Amount variable from the  data.

#### Pack
```
let bubble = d3.pack(dataset)
	.size([diameter, diameter])
	.padding(2.5);
```
Pack creates a new circular layout. I changed the diameter so the diagram would be slightly bigger and I changed the padding so the bubbles wouldn't stick together.

#### scaleOrdinal
```
let color = d3.scaleOrdinal(d3.schemeCategory20);
```
Creates an ordinal color scheme.

## Experiment Bubble map
At first I wanted to make the bubble map example first. However I couldn't find a good example that could proces my data. I tried multiple examples including the one from Laurens but none of them worked properly. In hindsight I know that I passed the wrong data. I thought the bubble map would calculate how bog a bubble should be based on the amount of items with the same name. However when I was working on the bubble diagram later I discovered that I should calculate these numbers beforehand, thus making it obvious I did the bubble map wrong.

## Experiment bubble chart
It was hard to find a good example that does exactly what I want. I first settled with [this](https://www.pubnub.com/blog/fun-with-d3js-data-visualization-eye-candy-with-streaming-json/) example. I was able 
to get my data in this chart, but it presented the data in a weird manner. The data sorted from small to large. This looked really weird with my data, because Indonesia is a really large bubble. There was also no text inside these bubbles which made it so you couldn't see what a bubble represented. I end up changing g this by adding attributes to the `<circle>` element, which I could than fetch with javascript by selecting the attribute.
```
data.forEach( (obj) => {
    newDataSet.push({
         name: obj.country, className: obj.country.toLocaleLowerCase(), size: obj.amount
    })
})
```
Here I add the name and the amount to the dataset object so I could later make attributes out of them.
```
.atr("name", d.name)
```


I discovered lots of other people were also experimenting with different bubble charts. Marc found a good example which presented the data the way I wanted to so I also used his source.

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
