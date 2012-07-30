# Expressing Place References with OAC

Pelagios uses the concept of _Annotations_ to model Place References. This should underline the fact that a reference to the place shouldn't be considered certain, but rather a statement is being made about some kind of relation between the data and the place. (It should also ensure that, in the future, the same generic approach can be re-used for interlinking based on concepts other than place - such as time periods or people.)

Technically, we express place references with the [Open Annotation Collaboration (OAC)](http://www.openannotation.org/spec/beta/) RDF model. OAC provides a lightweight framework for associating one piece of information (the _annotation body_) with another piece of information (the _annotation target_). In OAC terms, the _body_ is somehow "about" the target (i.e. represents a comment, a tag, etc.) In Pelagios, we use this generic mechanism to "tag" arbitrary online content with Pleiades URIs: the content is the _annotation target_, the Pleiades URI the _annotation body_.

An example (in RDF/Turtle notation), associating [a paragraph of text from Thucydides, The Peloponnesian War in the Perseus Digital Library](http://data.perseus.org/citations/urn:cts:greekLang:tlg0003.tlg001.perseus-eng3:1.17) (= annotation target) with the place [Sicilia](http://pleiades.stoa.org/places/981549) (= annotation body), is shown below:

     @prefix dcterms: <http://purl.org/dc/terms/>.
     @prefix oac: <http://www.openannotation.org/ns/>.

     <http://data.perseus.org/annotations/occur/places:pleiades/urn:cts:greekLang:tlg0003.tlg001.perseus-eng3#4> a oac:Annotation
        dcterms:created "2012-07-20";
        dcterms:creator "Perseus Digital Library";
        dcterms:title "Thucydides, The Peloponnesian War 1.17"@en;
        oac:hasBody <http://pleiades.stoa.org/places/981549#this>;
        oac:hasTarget <http://data.perseus.org/citations/urn:cts:greekLang:tlg0003.tlg001.perseus-eng3:1.17>;
        .
	
As shown in the example above, it is possible (and advisable!) to add additional properties to the annotation, such as a human-readable title and a creation timestamp, using the [dcterms](http://dublincore.org/documents/dcmi-terms/) vocabulary.

For additional reference material, feel free to browse the data dump files from [our current partners](http://pelagios.dme.ait.ac.at/api/datasets). In particular, we recommend taking a look at the dumpf files from [nomisma.org](http://nomisma.org/nomisma.org.pelagios.rdf), the [Ure Museum](http://uredb.reading.ac.uk/ure/ure.n3) and [Google Ancient Places](http://gap.alexandriaarchive.org/bookdata/GAPtriples.n3) as instructive examples to get started preparing your own data!
