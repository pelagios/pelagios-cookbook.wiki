Pelagios is a community network with the goal to facilitate __better linking between online
resources documenting the past__, based on the places they refer to. In principle, any resource that is __published online__, and which contains __references to places__ can be linked to the Pelagios network. Some examples for this include:

* Literary texts that include mentions of places
* Images and photographs of places of historical relevance, drawings or maps
* Database records of objects located at, found at, or relevant to the history of a place, such as archaeological finds or works of art

# How Do I Join?

The key pre-requisite to join Pelagios is that your data needs to be __published online__. You need to have Web pages set up, under stable URLs, where users can find information about each object you want to link up with Pelagios.

The next step is to create a __Pelagios Dataset Summary__, which contains information about your objects' basic properties: title, description, date and provenance information, etc. Most importantly, the summary holds information about which places your objects are related to, and how they are related. You then need to __publish the summary__ as one big text file (or several, if necesary) on the Web, alongside your data.

# Creating the Dataset Summary

The dataset summary needs to have a specific format, and be encoded as [RDF](http://en.wikipedia.org/wiki/Resource_Description_Framework), the "markup language of the Semantic Web". But no need to panic! Getting the summary syntax right is less complicated than it sounds. 


In order to link up your data to the Pelagios network, you need to __annotate__ it in way that allows Pelagios  

 The 'mental model' behind
our API is simple, and consists of only three types of entities:

* __Items__, such as archaeological artefacts, literary texts or photographs.
* __Places__ to which the items are related, e.g. places mentioned in texts or findspots of artefacts.
* __Datasets__ which contain the items, e.g. a particular museum collection or data corpus published by an institution.

Datasets as well as items can be __hierarchical__. E.g. the [Pelagios 3 dataset](http://pelagios.org/api-v3/pages/datasets/2a10228dff4c608b91a953efff8dafb3f5c433035b3f31e687eec0297d799824)
is sub-divided into a corpus of [Greek](http://pelagios.org/api-v3/pages/datasets/48ea51486cb33aae9e08501825a67fa0ba5770c5732742039e13a91ee75d5620)
and [Latin literary texts](http://pelagios.org/api-v3/pages/datasets/49d46d26fbde0f17cd09f16ff5561d930fd02775160c7ad1cba652ebbf3b2db8).
Likewise, an item such as Herodotus' _The Histories_ can be subdivided into individual _Books_.