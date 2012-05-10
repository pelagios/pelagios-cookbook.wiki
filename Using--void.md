# Adding Structural Metadata using VoID

Pelagios 2 will use the [VoID vocabulary](http://vocab.deri.ie/void) to add structural metadata to datasets.

The basic idea of VoID is to add an extra, accompanying RDF file to your data (usually named _void.ttl_, _void.n3_, _void.xml_, etc.) which defines a hierarchy of “datasets” and “subsets”. The VoID file can also hold descriptive metadata for each set: free-text descriptions of the data, labels, license information, subject categories and so on. For autodiscovery, the VoID file can simply be linked into the _sitemap.xml_ file.

## VoID Core Concepts

In Pelagios, we'll likely use only a very limited set of VoID's functionality. Below are the core VoID concepts you should know about:

* Class __void:Dataset__: the key structural element in VoID - datasets are partitioned using a hierarchy of Dataset entities. 

* Property __void:subset__: used to establish subset relations between Datasets.

* Property __void:uriSpace__: used to establish relations between a particular Data(sub)set and the actual data entities (= annotations, in our case), based on a common entity (= annotation) URI prefix.

* Property __void:uriRegexPattern__: used to establish relations between a particular Data(sub)set and the data entites, based on regular-expression-matching entity URIs.

## Example: Google Ancient Places 

Pelagios partners publish their data in different ways: from a single gzipped N3 dump file, to a collection 1000s of individual RDF/XML files, to a SPARQL endpoint. VoID has mechanisms to accomodate each of these cases. The example below - taken from the Google Ancient Places (GAP) project - should therefore act as a starting point only. More examples will be made available as we are progressing, and we will listed in the next section. 

GAP publishes annotations as a single N3 dump file. The snippet below shows one annotation from the current dump:

    <http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#annotation1> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.openannotation.org/ns/Annotation> .
    <http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#annotation1> <http://www.openannotation.org/ns/hasBody> <http://pleiades.stoa.org/places/874777> .
    <http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#annotation1> <http://www.openannotation.org/ns/hasTarget>  <http://gap.alexandriaarchive.org/gapvis/index.html#book/1/place/874777> .

Let's assume we want to partition the GAP dataset into a two-level hierarchy of _books_ and _pages_. First, it would greatly simplify the design of the VoID file if we can change the URIs of the annotations. Ideally, we could change the annotation URI from above example from 

    <http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#annotation1> 

to something like this

    <http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#book/1/page/237/annotation/1> 

After this, we can use prefix matching to express an annotation's affiliation to its corresponding __void:Dataset__. An example VoID file (in Turtle syntax) which defines the top-level GAP dataset and two books with annotations on two pages each is shown below. (Note that this VoID files uses blank nodes for the _page_ level to keep things short.)

    @prefix : <http://gap.alexandriaarchive.org/bookdata/GAPtriples> .
    @prefix void: <http://rdfs.org/ns/void#> .
    @prefix dcterms: <http://purl.org/dc/terms/> .
    @prefix foaf: <http://xmlns.com/foaf/0.1/> .

    :gap a void:Dataset;
       # Title and description
       dcterms:title "Google Ancient Places";
       dcterms:description "Classical texts from the Google Books collection";
    
       # License
       dcterms:license <http://creativecommons.org/publicdomain/zero/1.0/>;
    
       # Dump file location and serialization format
       void:dataDump <http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3>;
       void:feature <http://www.w3.org/ns/formats/N3>;
    
       # A homepage with information ABOUT the data - OPTIONAL
       foaf:homepage <http://googleancientplaces.wordpress.com/>;
    
       # We could use dcterms:subject to assign categories - OPTIONAL (below are DUMMY subjects only!)
       dcterms:subject <http://dbpedia.org/resource/Location>;
       dcterms:subject <http://dbpedia.org/resource/Annotation>;
    
       # The subsets
       void:subset :gap_book_00001;
       void:subset :gap_book_00002;   
       .
    
    :gap_book_00001 a void:Dataset;
       dcterms:title "Dictionary of Greek and Roman Geography: Labadius-Zymethus. 1857.";
       dcterms:description "Google eBook";
       foaf:homepage <http://www.google.at/books?id=-C0BAAAAQAAJ>;
    
       # We could have different subjects for each book (this is just a DUMMY)
       dcterms:subject <http://dbpedia.org/resource/Location>;
    
       # The (sub-)subsets
       void:subset [
          a void:Dataset;
          dcterms:title "Dictionary of Greek and Roman Geograph, Page 237";
          void:uriSpace "http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#book/1/page237";
       ];

       void:subset [
          a void:Dataset;
          dcterms:title "Dictionary of Greek and Roman Geograph, Page 512";
          void:uriSpace "http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#book/1/page512";
       ];
       .

    :gap_book_00002 a void:Dataset;
       dcterms:title "The Works of Cornelius Tacitus: The History: Cornelius Tacitus. 1805.";
       dcterms:description "Google eBook";
       foaf:homepage <http://www.google.at/books?id=2X5KAAAAYAAJ>;
    
       # The (sub-)subsets
       void:subset [
          a void:Dataset;
          dcterms:title "Tacitus, The History, Page 10";
          void:uriSpace "http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#book/2/page10";
       ];

       void:subset [
          a void:Dataset;
          dcterms:title "Tacitus, The History, Page 824";
          void:uriSpace "http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3#book/2/page824";
       ];
       .

For reference, there is also a (machine-converted) [XML](files/gap-sample.xml) and [N-Triples](files/gap-sample.nt) version of this sample.

## More Examples

* The [nomisma](Example-nomisma) project publishes annotations as a single dump file. Presently, the dataset is not logically partitioned into subsets.

* The [Perseus Digital Libary](Example-Perseus) publishes annotations from multiple text collections, with one dump file per text collection. 

* The [SPQR](Example-SPQR) project publishes annotations as approx. 30.500 individual RDF/XML files.


## Further Reading

* Documentation on "Describing Linked Datasets with the VoID Vocabulary" is here: http://www.w3.org/TR/void/
* The VoID vocab is documented here: http://vocab.deri.ie/void