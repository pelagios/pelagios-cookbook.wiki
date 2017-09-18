In case you are serving [IIIF images](http://iiif.io/) of your collection items, we encourage you to link these into your RDF [dataset summary](https://github.com/pelagios/pelagios-cookbook/wiki/Joining-Pelagios#the-dataset-summary) (or [gazetteer dump file](https://github.com/pelagios/pelagios-cookbook/wiki/Pelagios-Gazetteer-Interconnection-Format#a-simple-example)). The pattern for this was established by [Europeana](https://pro.europeana.eu/files/Europeana_Professional/Share_your_data/Technical_requirements/EDM_profiles/IIIFtoEDM_profile_042016.pdf), and was introduced into Pelagios by the [ANS](http://numismatics.org/) and [nomisma](http://nomisma.org/) partner collections.

```
@prefix edm <http://www.europeana.eu/schemas/edm/> .
@prefix svcs <http://rdfs.org/sioc/services#> .
@doap <http://usefulinc.com/ns/doap#> .

<http://example.org/pelagios/dump.ttl#items/00l> a pelagios:AnnotatedThing ;
  dcterms:title "An example record with a single image"
  foaf:depiction <http://www.example.com/iiif/123456/full/512,/0/default.jpg> ;
  .

<http://www.example.com/iiif/123456/full/512,/0/default.jpg> a edm:WebResource;
  dcterms:isReferencedBy <http://www.example.com/images/iiif/info.json> ;
  svcs:has_service <http://www.example.com/iiif/123456> ;
  .

<http://www.example.com/iiif/123456> a svcs:Service ;
  dcterms:conformsTo <http://iiif.io/api/image> ;
  doap:implements <http://iiif.io/api/image/2/level1.json> ;
  .
```
