Pelagios is a community network with the goal to facilitate __better linking between online
resources documenting the past__, based on the __places they refer to__. In principle, any resource that is published online, and which contains references to places can be linked to the Pelagios network. Some examples for this include:

* Literary texts that include mentions of places
* Images of places of historical relevance, such as photographs, drawings or maps
* Database records of objects located at, found at, or relevant to the history of a place, such as archaeological finds or works of art

# How Do I Join?

The key pre-requisite to join Pelagios is that your data needs to be __published online__. You need to have Web pages set up, under stable URLs, where users can find information about each object you want to link up with Pelagios.

The next step is to create a __Pelagios Dataset Summary__, which contains information about your objects' basic properties: title, description, date, provenance information, etc. Most importantly, the summary must hold information about which places your objects are related to, and how they are related. You then need to __publish this summary__ as one big text file (or several, if necesary) on the Web, alongside your data.

# About the Dataset Summary

The dataset summary needs to have a specific format, and be encoded as [RDF](http://en.wikipedia.org/wiki/Resource_Description_Framework), the "markup language of the Semantic Web". But no need to panic. Getting the syntax right is less complicated than it sounds, and there's a minimum RDF sample right below to give you a frist glimpse.

What _may_ cost you some time, however, is that you need to __align your place references with a gazetteer__. Gazetteer alignment is at the heart of the Pelagios idea: by using the same vocabulary when referring to places across different datasets, we are implicitly connecting them on a global scale.

This vocabulary needs to be free of ambiguity, of course (so we can explicitely distinguish between Athens, Greece and Athens, Georgia, for example). It needs to work in a historical context, too (so we can talking about Athens, the city-state in ancient Greece, as opposed to Athens, capital of modern-day Greece). Gazetteers are such a vocabulary. They provide us with unique identifiers for places, information to disambiguate between them, and useful extras such as coordinates and name variants.
