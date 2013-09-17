In order to enable interoperation between gazetteers, Pelagios defines a common "baseline model" - a conceptual and syntactical least common denominator that all our gazetteers map to. It is important to note that this model is independent from the gazetteer's internal data model, and follows our general strategy of
_"connectivity through common references"_ which standardizes how to create __links__ between things, rather than standardizing how things should be __represented__. The baseline model contains the absolute minimum information we to:

1. identify and disambiguate places
2. build a searchable index outside of the gazetteer, so we can relate search queries in a 3rd party
   application (such as the Pelagios API) to the original entry in the source gazetteer

Just like the Pelagios annotations (which _data_ on the Web to _places_ in a gazetteer), the gazetteer baseline model (which links _places_ in one gazetteer to _places_ in another) must be provided as RDF or CSV dump file(s).

dcterms:title ... the title represents the internal
  naming convention used in the gazetteer, it should not be considered a 'primary name'
  or 'preferred name'.

## RDF/Turtle Example

```
@prefix pelagios: <http://pelagios.github.com/terms#> .
@prefix pleiades: <http://pleiades.stoa.org/vocabularies/time-periods> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<http://www.my-gazetteer.org/places/12345678> a pelagios:PlaceRecord ;
  dcterms:title (optionally one per language)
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