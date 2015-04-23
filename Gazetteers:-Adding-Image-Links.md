You can add links to images - optionally with attribution metadata - using the `foaf:depiction` property. Below is an example borrowed from [Vici.org](http://www.vici.org).

```
<http://www.mygazetteer.org/place/0001> a lawd:Place ; 
  rdfs:label "Athens"@en ;

  # ...

  foaf:depiction <http://www.example.com/images/place0001_img001.jpg> ;
  foaf:depiction <http://www.example.com/images/place0001_img002.jpg> ;
  .

    <foaf:depiction rdf:resource="http://static.vici.org/cache/800x0-3/uploads/9545892087_1795a87aad_h.jpg" />
  <foaf:image rdf:about="http://static.vici.org/cache/800x0-3/uploads/9545892087_1795a87aad_h.jpg">
    <dc:title>Reconstruction drawing of Aurelium Cananefatium/Forum Hadriani</dc:title>
    <cc:license rdf:resource="http://creativecommons.org/licenses/by-sa/3.0/" />
  </foaf:image>
```

[[Back to Interconnection Format Docs|Pelagios-Gazetteer-Interconnection-Format]]