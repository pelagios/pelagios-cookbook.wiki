# Expressing Place References with OAC

Pelagios uses the concept of _Annotations_ to model Place References. This should underline the fact that a reference to the place shouldn't be considered certain, but rather a statement is being made about some kind of relation between the data and the place. (It should also ensure that, in the future, the same generic approach can be re-used for interlinking based on concepts other than place - such as time periods or people.)

Technically, we express Place References with the [Open Annotation Collaboration (OAC)](http://www.openannotation.org/spec/beta/) RDF model. OAC provides a lightweight framework for associating one piece of information (the _annotation body_) with another piece of information (the _annotation target_). In OAC terms, the _body_ is somehow "about" the target (i.e. represents a comment, a tag, etc.) In Pelagios, we use this generic mechanism to "tag" arbitrary online content with Pleiades URIs: the content is the _annotation target_, the Pleiades URI the _annotation body_.

An example (in RDF/XML notation) is shown below:

     &lt;oac:Annotation rdf:about="http://data.perseus.org/annotations/occur/places:pleiades/urn:cts:greekLang:tlg0003.tlg001.perseus-eng3#1"&gt;
       &lt;oac:hasBody rdf:resource="http://pleiades.stoa.org/places/599905#this"/&gt;
       &lt;oac:hasTarget rdf:resource="http://data.perseus.org/citations/urn:cts:greekLang:tlg0003.tlg001.perseus-eng3:1.115"/&gt;
       &lt;dcterms:title xml:lang="en"&gt;Thucydides, The Peloponnesian War 1.115&lt;/dcterms:title&gt;
       &lt;dcterms:creator&gt;Perseus Digital Library&lt;/dcterms:creator&gt;
       &lt;dcterms:created&gt;2012-07-20&lt;/dcterms:created&gt;
     &lt;/oac:Annotation&gt;
