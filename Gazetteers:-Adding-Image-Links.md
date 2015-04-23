You can add URLs of one or more images depicting your place using the `foaf:depiction` property. Optionally, you can provide metadata about the images in an extra section (one per image). The example below is borrowed (with a bit of modification) from [Vici.org](http://www.vici.org).)

```
<http://www.mygazetteer.org/place/0001> a lawd:Place ; 
  rdfs:label "Theatre Heraclea Lyncestis"@en ;

  # Various other data about your place...

  foaf:depiction <http://www.example.com/images/place0001_img001.jpg> ;
  foaf:depiction <http://www.example.com/images/place0001_img002.jpg> ;
  .

<http://www.example.com/images/place0001_img001.jpg> a foaf:Image ;
  dcterms:title "The Roman Theatre" ;
  dcterms:license <http://creativecommons.org/licenses/by-sa/3.0/> ;
  .

<http://www.example.com/images/place0001_img002.jpg> a foaf:Image ;
  dcterms:title "The Roman Theatre" ;
  dcterms:license <http://creativecommons.org/licenses/by-sa/3.0/> ;
  .
```

[[Back to Interconnection Format Docs|Pelagios-Gazetteer-Interconnection-Format]]