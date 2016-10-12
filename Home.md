Landing page for some D4I materials about data and data visualisation.

# Starting Points

* [Slides 1](https://edinburghlivinglab.github.io/D4I/data_intro.html)
* [Slides 2](https://edinburghlivinglab.github.io/D4I/viz_intro.html) 
* [Open Data Intro](https://github.com/edinburghlivinglab/D4I/blob/master/assets/d4i_open_data.pdf)
* [[Resources Page|Resources]]



# Working with JavaScript and D3.js

We will be using Chrome as the environment for running D3.js examples. In order to get this to work on your own computer, you'll need to run a local web server. If you have Python installed, and can run commands from the terminal, this is very simple. First go to the directory which contains the `.html` pages that you want to work with. Then start up a server as follows:

### Python 2
```
python -m SimpleHTTPServer 8000
```
### Python 3

```
python -m http.server 8000
```

You will now be able to view pages by navigating to `http://localhost:8000/`.

## Set up

Create a folder, e.g. `dataviz`, where you will put your exercises. Inside that, create a sub-folder called `data`.

## Example Dataset (Bin Sensor Data)

* [Data prep in Python](https://github.com/edinburghlivinglab/D4I/blob/master/viz/python/Simplify_Bin_Sensor_Data.ipynb)
* [Simplified JSON dataset for examples](https://raw.githubusercontent.com/edinburghlivinglab/D4I/master/viz/data/binsensorsimple.json) &mdash; download it into your `data` folder.

Also might be useful:

* [JSON Viewer](http://jsonviewer.stack.hu) &mdash; easier way of visualising JSON files
* [Codepen.io](http://codepen.io) &mdash; online page to help you see how JavaScript, CSS, and HTML interact
* [JSFiddle](https://jsfiddle.net) &mdash; similar to Codepen

## Examples HTML Pages

Download these into your `dataviz` folder.

* [Example 1-1](https://raw.githubusercontent.com/edinburghlivinglab/D4I/master/viz/example1-1.html)
* [Example 1-2](https://raw.githubusercontent.com/edinburghlivinglab/D4I/master/viz/example1-2.html)
* [Example 1-3](https://raw.githubusercontent.com/edinburghlivinglab/D4I/master/viz/example1-3.html)
* [Example 1-4](https://raw.githubusercontent.com/edinburghlivinglab/D4I/master/viz/example1-4.html)
* [Example 1-5](https://raw.githubusercontent.com/edinburghlivinglab/D4I/master/viz/example1-5.html)