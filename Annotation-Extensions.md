## Time

[E-Mail Snippet]
Timestamps should reflect the time/era/epoch of the annotated item. I'd imagine that users could then search for e.g. "archeological finds, Delos, 300-100BC" - something like that :-) I guess this should be easy for most of our partners, as some sort of date will usually be in their databases already (thinking of Ure, Arachne, etc.) It should also be easy for Pelagios 3 content, as we'll usually have a good date for each map/EGD we're working with. Fallbacks can be dates for entire datasets (e.g. Meketre deals with a certain period of Egyptian history) or no dates at all, in which case we can add the data to the search results irrespective of the search query (noting that this is undated data, etc.)

__Is there a vocabulary we can re-use?__ Likely, we can simply go for actual dates. [xsd:dateTime](http://books.xmlschemata.org/relaxng/ch19-77049.html)  data type would be the simplest way? [OWL Time ontology](http://www.w3.org/TR/owl-time/) looks a little heavyweight, but supports intervals. Is there a simpler way to support intervals with xsd:dateTime?

__A note on fitting this into OA:__ Likely a property of the annotation target (=annotated item), so not directly affecting OA?

## Topology (if that's a suitable name?)

Proposal: we start simple, by allowing each annotation to provide a list of nearest neighbours. E.g. something like ``hasNext``/``hasPrevious`` could be used to denote the sequence of place references in text. In the case of maps (or any image?) we could use something like ``hasNeighbour`` (as an "undirected superclass" of hasNext/Prev) to establish a "topology network" of how place references/toponyms are arranged on the map/image.

__Is there a vocabulary we can re-use?__

__A note on fitting this into OA:__ this will affect OA, so maybe we should put this forward on the OA mailing list in due time.

## Beyond VoID

IMO we should stick with VoID for the basics (dataset title, dump file locations etc.) But for the definition of sub-sets, VoID is neither simple to use, nor very concise. In general, definition of sub-sets has not seen any adoption by our partners (although I'd attribute this to the complexity of definining subsets per se, rather than the complexity of encoding it into VoID).

IMO there are two conflicting issues here:

* On the one hand, some form of sub-partitioning is __crucial__ in order to make sense of our data at all. 
  ([Claros](http://pelagios.dme.ait.ac.at/api/datasets/c4c2ed780a8f4f2b698a5c2505ac34ca) is a single
  dataset with 200.000+ annotations. To put it bluntly, that's useless data.)

* On the other hand, the definition of subsets is difficult (what's the criteria by which one should 
  partition? What if there are multiple criteria that seem equally suited? Things are rarely as simple as 
  in a book, where there is a natural partitioning by pages/chapters/volumes/...); encoding this into VoID 
  is something that's not straightforward from an RDF perspective.

IMO we should get rid of the notion of a-prioi, partner-defined subsets. Instead, my idea would be to put more detail into the annotations (time, topology, type info) and then use this info to mine for "emerging" clusters. __This still seems a bit too little though to get us around the [39.000 entries for Roma](http://pelagios.dme.ait.ac.at/api/places/http%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F423025) problem. Ideas?__

## Exact Geolocation

IMO we should allow lat/lon info in addition to the Pleiades reference. This would allow us to show detail maps for specific places; enable the user to drill down in more fine-grained ways.

## Tags/Keywords/Topics

Might be another quick win & help users to (a) filter large result lists by relevance, (b) give a "feel" for what this place is about. __Depends on whether we can get partners to spend the effort...__

Potential vocabularies: Ancient History Encyclopedia vocab?

## User Contributed Data

Should we allow users to tag stuff? (Independently of annotations?) __Mind that this means a lot of implementation effort & is beyond P3 scope.__