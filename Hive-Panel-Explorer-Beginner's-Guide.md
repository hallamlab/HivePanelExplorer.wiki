So you want to build a hive panel? You are in the right place. Let's get you started.

## Setup

You will need a working version of Python on your machine, ideally version 2.7, as well as the [NumPy](http://www.numpy.org/) package package. You can download Python [here](https://www.python.org/downloads/) and Numpy [here](http://sourceforge.net/projects/numpy/files/).


## Getting Hive Panel Explorer

Getting Hive Panel Explorer on your computer is quite simple. First, go the the [github homepage](https://github.com/hallamlab/HivePanelExplorer) and click **Download Zip** in the top right of the page. Unzip the file and store it somewhere convenient on your machine like your **Desktop** folder.

## Testing HyPE

Let's test that everything works on some of the test data: the friends network. Open a **terminal window** (here are instructions to open a terminal window for [Windows](http://windows.microsoft.com/en-ca/windows-vista/open-a-command-prompt-window) and for a [Mac](https://www.google.ca/webhp?sourceid=chrome-instant&ion=1&espv=2&es_th=1&ie=UTF-8#q=how+to+open+terminal+on+macbook)).

From the terminal window, change directories until you are in the **HivePanelExplorer** folder you just unzipped.
```
$ cd Desktop/HivePanelExplorer/
```

If you want to take a look at the friends network node and edge data, check out the **test/friend_data/** folder

The python script we want to run is in the **hivepanel** folder so we change directories and then simply run the following command:

```
$ cd hivepanel
$ python create_panel.py -nodes ../test/friends_data/friends_nodes.txt -edges ../test/friends_data/friends_edges.txt -format txt
```

You should see the following text printed in your terminal:
```
*
  Reading .txt as a networkx graph.

PARAMETERS OF NETWORK:
     Network name: friends_nodes
     Node attributes:
                gender
                height
                degree
                clustering
                betweenness_centrality
                closeness_centrality
                component_membership
     Edge attributes:
                friendship
                edge_betweenness_centrality
     Output folder ../test/friends_data

*
  Making panel.
```

It worked! The friends dataset has many node and edge attributes which the python script detects and formats so that we can use these attributes as drawing properties in the hive panel.

## Designing the hive panel

Now let's see what was created by running the python script. Open the **test/friend_data/** folder in your file explorer and you should now see 11 files: 2 are the original node and edge data files and 9 new files have been created. Luckily there are only two files you really need to worry about:

**friends_nodes_panel.html** displays the panel. Simply open this file using any modern browser. You will never need to alter this feel.

**friends_nodes_parameters.js** contains all the hive panel design specifications. This is where the magic happens. You can redesign your panel by modifying this file.

Open the **friends_nodes_panel.html** file in your browser. You should see the following bare hive panel:

![default](http://i.imgur.com/uoEmhXy.jpg)

You'll notice that HyPE defaults to a triple axis 2x2 panel of hive plots. A few node properties have been selected as axis assignment rules (labeled in columns) and position rules (labeled in rows). To alter these rules and design your hive panel, open the **friends_nodes_parameters.js** file in any text editor (Notepad will do the trick!) and let's edit a few lines.

First, we could chose to double the axes so we can see edges coming from friends of the same gender by changing the following lines:
```
var numAxes = 3
    doubleAxes = false
```
to:
```
var numAxes = 3
    doubleAxes = true
```

Now let's save the file we just edited, and refresh the panel on the browser. Your panel should now look like:

![double](http://i.imgur.com/0eJMhQH.jpg)

Next we shuffle the rules around a bit. Let's say that instead of clustering coefficient we would like to use betweenness centrality as an axis position rule. We do so by changing the following lines:
```
var columntraits = ["gender","degree"];
    rowtraits = ["height","clustering"];
```
to
```
var columntraits = ["gender","degree"];
    rowtraits = ["height","betweenness_centrality"];
```

If we wanted a 3x3 hive panel, we could simply add properties to the list variables above. To see all the available properties we can use and their names, simply checkout the **coloring rule form** in the right side bar of the HyPE interface. We can also change the scale used (linear, log, even, rank) for each axis rule by modifying the ```columnTraitScales``` and ```rowTraitScales``` variables.

Now let's save the file again, and refresh the panel on the browser. Your panel should now look like (I reverted back to single axes):

![rules](http://i.imgur.com/01xYXL9.jpg)

Fantastic! Now let's add a bit of color... We can finally use the coloring form on the side bar. First we select what we want to color (node or edge) and then what property we want to color by (degree, gender, edge weight, etc.), the value of that property we want to select (degree > 2, gender = alien, etc.), and finally the color ("red", "#FF0000"). In the following image I colored the nodes by gender using a different color for alien, girl and boy nodes:

![color](http://i.imgur.com/czQdJ0z.jpg)

## Exploring your hive panel

From here the sky is the limit! You can add coloring and filtering rules, search for a node using the **Search** bar, hover over nodes and edges to identify them using the tooltip, and select nodes and edges by clicking on them and seeing their position in all hive plots. Stay tuned for more tips and tricks to explore different kinds of patterns in your network using these features.

## Saving your figure
You have now created a beautiful hive panel, let's save it. The easiest way to do so is to open your panel using the Chrome browser and saving this fantastic **SVG Crowbar** tool as a bookmark following [these instructions](http://nytimes.github.io/svg-crowbar/). Once that's done, you can click the bookmark to save your figure as an SVG file.

Happy hive plotting!

