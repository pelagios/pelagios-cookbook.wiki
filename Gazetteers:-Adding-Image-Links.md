You can add URLs of one or more images depicting your place using the `foaf:depiction` property. Optionally, you can provide metadata about the images in an extra section (one per image). (The example is borrowed from [Vici.org](http://www.vici.org).)

```
<http://www.mygazetteer.org/place/0001> a lawd:Place ; 
  rdfs:label "Athens"@en ;

  # Various other data about your place...

  foaf:depiction <http://www.example.com/images/place0001_img001.jpg> ;
  foaf:depiction <http://www.example.com/images/place0001_img002.jpg> ;
  .

<http://www.example.com/images/place0001_img001.jpg> a foaf:Image ;
  dcterms:title "Reconstruction drawing of Aurelium Cana

<http://www.example.com/images/place0001_img002.jpg> a foaf:Image ;

  <foaf:image rdf:about="http://static.vici.org/cache/800x0-3/uploads/9545892087_1795a87aad_h.jpg">
    <dc:title>Reconstruction drawing of Aurelium Cananefatium/Forum Hadriani</dc:title>
    <cc:license rdf:resource="http://creativecommons.org/licenses/by-sa/3.0/" />
  </foaf:image>
```

[[Back to Interconnection Format Docs|Pelagios-Gazetteer-Interconnection-Format]]