In order to enable interoperation between gazetteers, Pelagios defines a common "baseline model" - a conceptual and syntactical least common denominator that all our gazetteers map to. It is important to note that this model is independent from the gazetteer's internal data model, and follows our general strategy of
_"connectivity through common references"_ which standardizes how to create __links__ between things, rather than standardizing how things should be __represented__.


 That being said: things don't work 
entirely without a data (or, rather, metadata) specification at all, unfortunately. What we do standardize in our case is a 
syntax for &quot;descriptive records&quot;. Each gazetteer exposes such records about each of its primary entities, and
they contain the absolute minimum information we need to know to</p>



 - a "mental model" place, that is  reduced to the absolute minimum, so that every minimum baseline ne specification,:

model A common 'view' that every gazetteer can expose on its 'primary records'.

- rdf:type - a pleiades:Place, a skos:Concept (verify!)
- URI in the namespace of the gazetteer
- dcterms:title (optionally one per language) -- the title represents the internal
  naming convention used in the gazetteer, it should not be considered a 'primary name'
  or 'preferred name'.
- pleiades:hasName [0 .. N] -- names, name variants, ancient or modern. The object is
  an RDF resource (not just a string). The resource has the following minimum properties:
  - MANDATORY: 1x skos:label (optional: one per language)
  - [0 .. N] skos:altLabel
- pleiades:hasLocation [0 .. N] - an RDF resource 
  - osgeo:asGeoJSON, osgeo:asWKT, and/or geo:lat + geo:lon
  - Optional: dcterms:description, rdfs:comment
- Optional: rdfs:comment OR dcterms:description (optionally one per language)
- [0 .. N] dcterms:subject (URIs or strings)
- [0 .. N] links to other gazetteers using skos:closeMatch, recommending a 
  mapping to Wikidata and/or GeoNames