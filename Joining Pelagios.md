Pelagios is a community network with the goal to facilitate __better linking between online
resources documenting the past__, based on the __places they refer to__. In principle, any resource that is published online, and which contains references to places can be linked to the Pelagios network. Some examples for this include:

* Literary texts that include mentions of places
* Images of places of historical relevance, such as photographs, drawings or maps
* Database records of objects located at, found at, or relevant to the history of a place, such as archaeological finds or works of art

# How Do I Join?

The key pre-requisite to join Pelagios is that your data needs to be __published online__. You need to have Web pages set up, under stable URLs, where users can find information about each object you want to link up with Pelagios.

The next step is to create a __Pelagios Dataset Summary__, which contains information about your objects' basic properties: title, description, date, provenance information, etc. Most importantly, the summary must hold information about which places your objects are related to, and how they are related. You then need to __publish this summary__ as one big text file (or several, if necesary) on the Web, alongside your data.

# The Dataset Summary

The dataset summary needs to have a specific format, and be encoded as [RDF](http://en.wikipedia.org/wiki/Resource_Description_Framework), the "markup language of the Semantic Web". But no need to panic. Getting the syntax right is less complicated than it sounds, and there's a minimum RDF sample right below to give you a frist glimpse.

What _may_ cost you some time, however, is that you need to __align your place references with a gazetteer__. Gazetteer alignment is at the heart of the Pelagios network: by using the same vocabulary when referring to places, we are implicitly connecting our datasets on a global scale. Gazetteers _are_ such a vocabulary, and in order to link your data to Pelagios, you need to link your place references to one of Pelagios supported gazetteers.

## Minimum Example

```
@prefix cnt: <http://www.w3.org/2011/content#> . 
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix oa: <http://www.w3.org/ns/oa#> .
@prefix pelagios: <http://pelagios.github.io/vocab/terms#> .
@prefix relations: <http://pelagios.github.io/vocab/relations#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema> .
 
# An object we want to link up to Pelagios
<http://example.org/pelagios/dump.ttl#items/00l> a pelagios:AnnotatedThing ;
 # MANDATORY!
 dcterms:title "Map" ;     

 # Everything else optional (but highly encouraged)    
 dcterms:description "A map." ;                  
 dcterms:identifier <http://www.wikidata.org/wiki/Q1368633> ;                    # A unique identifier for the item   
         
 foaf:homepage <http://example.org/maps/001/index.html> ;  
 dcterms:primaryTopicOf <http://en.wikipedia.org/wiki/Theatrum_Orbis_Terrarum> ; # External sites with info about the item
 dcterms:temporal "-300/100" ;                                              
 dcterms:creator [ foaf:name "Ortelius" ]  ;     # Creator of the item (not the metadata or annotations!)
 dcterms:language "lat" ;                        # Document language(s), using ISO 639-2 codes                
 foaf:thumbnail <http://example.org/maps/001/thumb01.jpg> ;
 foaf:thumbnail <http://example.org/maps/001/thumb02.jpg> ;
 foaf:depiction <http://example.org/maps/001/full-res.jpg> ;
 dcterms:bibliographicCitation "Koeman, Cornelis, ed. Atlantes Neerlandici, Theatrum orbis terrarum, 1971.";            
 dcterms:subject "maps", "sea monsters" ;        # Free-text tags or URIs              
 .
 
# Then, we list all annotations on this item (in this example: only one)
<http://example.org/pelagios/dump.ttl#items/00l/annotations/01> a oa:Annotation ;
 # MANDATORY
 oa:hasTarget <http://example.org/pelagios/dump.ttl#items/00l> ;

 # Everything else is optional, however we require at least one body with a gazetteer URI *OR* a toponym transcription
 # IMPORTANT: annotation = reference to one place - if your item is related to several places, uses several annotations!
 oa:hasBody <http://pleiades.stoa.org/places/12345678> ; # Could be a Wikidata or GeoNames URI as well?
 oa:hasBody [ cnt:chars "Wien." ; a pelagios:Toponym ] ;
 oa:hasBody [ cnt:chars "POINT (48.2 16.37)" ; dcterms:format "application/wkt" ] ; # An attempt to tag with precise coords
 pelagios:relation relations:foundAt ;            # Ok, findspot doesn’t make sense for this example but you get the idea
 oa:annotatedBy <http://example.org/pelagios/dump.ttl#agents/me> ;
 oa:annotatedAt "2013-11-05T10:18:00Z"^^xsd:date ;          
 .
```