#Welcome to the HivePlotter wiki!

Below is a quick example illustrating how to create a hive plot using the user interface.


##An example using the GUI
First, run the GUI in the command line using:

```
$ cd .../git/HivePlotter/scripts
$ python gui.py
```

You should see a window like this:

![frame1](http://i.imgur.com/ovq9s1F.png)

By default, the interface loads the path to input files for the test network called 'friends' and calls the hive plot 'hive1'. For this example, I choose to use 3 axes and to double the axes so I can see edges between nodes on the same axes.

Next we need to choose how to assign nodes to axes and place the nodes on axes. Since we would like the node assignment and positioning rules to be based on node properties, we click "Submit Network" to update the rule menus. The node properties labelled in the input csv file (much like the one above) are now options for node assignment and positioning rules.

![frame2](http://i.imgur.com/qqtHMQw.png)

In the 'friends' network I chose to place the nodes on axis given their degree. I then chose to position the nodes on each axis given their gender. Sorter by alphabetical order, the nodes which are 'alien' will apear at the center, 'boy' in the middle and 'girl' towards the ends of the axes. Finally we select how we want to color the edges: either all the same color ('uniform') or using an edge property. In this example, I choose to color them by 'relationship'. Once you have made your choices, click 'Load Parameters'.

![frame3](http://i.imgur.com/AgUejOk.png)

Since there are two kinds of relationships, the number of colors is automatically set to 2. If 'relationship' were a numerical variable you would change 'Number of Colors' to however many bins you want to use to categories these values and color the edges accordingly. Last but not least, select the node color and the edge color palette hue.

![frame4](http://i.imgur.com/GXzyYMr.png)

Click "Create Hive". Now open the file 'hive1.html' in the 'tests' folder in the github repository using a browser (modern browsers preferred). It should look like the image below. The interface window remains for you to try different placing and coloring rules. Don't forget the 'Load Parameters' before you change the color scheme.

![hive1](http://i.imgur.com/1h4ln2b.png)

Happy hive making!