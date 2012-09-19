# About

On the basis of the Pelagios API, partners have been able to develop the means of allowing their users to see data from the Pelagios partners. As part of WP3, we have also been experimenting with widgets that can be hosted by partners for the same purpose.

## Partners' tools

A simple example of a partner's use of the Pelagios API can be found on the [Open Context](http://opencontext.org/sets/?rel%5B%5D=http%3A%2F%2Fgawd.atlantides.org%2Fterms%2Forigin%3A%3Ahttp%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F658381) website. Open Context is a free, open access resource for the electronic publication of primary field research from archaeology and related disciplines. Result pages for artefacts from a particular place show small sidebar boxes with references and links to other datasets related to the same place (drawn from the Pelagios API).

A more complex example has been trialled by Nick Rabinowitz and Sebastian Heath, who have developed a JavaScript library for Ancient World Linked Data that adds functionality and visual elements based on links to stable URIs. [Awld.js](http://isawnyu.github.com/awld-js/) is a snippet of javascript that can be incorporated into any webpage, and allows users to bring up a pop-up dialog box that includes a link to Pelagios references (along with a map and other info) simply by mousing over the place mentioned.


## Pelagios Widgets

The Pelagios widgets, developed by the Institute of Educational Technology at the Open University, are small applications that you can put on your website to allow users of your site to see data from Pelagios partners. There are two types of widgets, one to display information about places you mention on your site, the other to allow people to search for information related to places.

1. The Pelagios place widget. This is an icon with the Pelagios logo that you can host on your website. When you add it, you specify a particular place in the Pleiades gazetteer and the widget will then provide information about that place.

2. The Pelagios search widget. This consists of a search box. If you search for a place, then it will show you all the matches for that place as a list and on a map. You can then click on each one to obtain data from Pelagios partners about each place.

Information about the widgets including demos and instructions for embedding is here: http://pelagios.github.com/pelagios-widgets/

The widget source code and issue tracker is here: https://github.com/pelagios/pelagios-widgets

## Pelagios Graph Explorer

The [Pelagios Graph Explorer](http://pelagios.dme.ait.ac.at/graph-explorer) is a research prototype developed by the Austrian Institute of Technology, as part of Pelagios Phase I. The Graph Explorer allows users to explore the Pelagios network of place references using visual metaphors. Simple specific queries the Graph Explorer can answer are, for instance:

* Which datasets reference a particular place? (E.g. [Athens](http://pelagios.dme.ait.ac.at/graph-explorer/#pleiadesID=579885) or [Britannia](http://pelagios.dme.ait.ac.at/graph-explorer/#pleiadesID=981513))
* Which places are referenced in a particular dataset?
* What is the geographical footprint of a particular dataset?

Results are presented in combinations of map- and graph-based views. The key goal of the Graph Explorer, however, is not only to provide answers to questions that relate to single specific places or datasets. Instead, the Graph Explorer aims at, first, providing users with a sense of the overall "connectivity" within the Pelagios network of data and places and, then, enabling them to drill down into specific details. The user interface separates this into two different modes of exploration: one mode is dedicated to exploring connections between
_places, as established through data_. The other mode is dedicated to the "inverse" task of exploring connections between _data, as established through places_. (Screencasts demonstrating the use of the two exploration modes [are available here](http://pelagios-project.blogspot.co.at/2011/08/pelagios-graph-explorer-first-look.html).)

## Pelagios Heatmap

The [Pelagios Heatmap](http://pelagios.ecs.soton.ac.uk/historic/) is a visualisation interface that exploits the wealth of archeological data, APIs, and tools implemented by the Pelagios team for contextualising the annotation to the original historical places. The interface has been developed by the [ECS department](http://www.ecs.soton.ac.uk/) of the University of Southampton.

![Britannia province](http://3.bp.blogspot.com/-oPRrmmV-fLA/T_G3mAIoU8I/AAAAAAAAAzE/djr0bQM4TH0/s1600/pelagios1.tiff)

The interface allows users to click on any of the roman provinces to trigger the visualisation of the annotations maintained by Pelagios consortium by means of a heatmap that shows the historical places with highest frequency of artefacts annotated. Once a province is selected the user can search for particular historical places and explore the annotations following the links to the consortium local data sets.
