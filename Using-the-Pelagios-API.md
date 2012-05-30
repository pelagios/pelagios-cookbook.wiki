# The Pelagios API

The PELAGIOS API is an HTTP API which enables you to search and browse the PELAGIOS network of place references. It features a basic HTML interface, and provides API responses in JSON(P) or RDF (XML and Turtle). All outside-facing operations are read-only, so HTTP GET requests are the only ones which have any effect. The API supports [Content negotiation](http://en.wikipedia.org/wiki/Content_negotiation). [CORS](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing) support is experimental. You can force responses in JSON, RDF/XML and Turtle formats by appending .json, .rdf or .ttl, respectively. A test instance of the PELAGIOS API is hosted at [http://pelagios.dme.ait.ac.at/api](http://pelagios.dme.ait.ac.at/api).

From a conceptual point of view, the key entites you are dealing with in the API are __Datasets__ and __Places__. In general, the API exposes those under the http://{base-url}/datasets/{id} and http://{base-url}/places/{id} URL paths. You can explore further by following the entities connected to them.

## Datasets

### `/datasets`
Returns a list of all top-level datasets in the PELAGIOS network.

_Note: RDF output not yet supported for this API method._

* [[Detail Documentation|Details:-List-Datasets]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/datasets.json)

### `/datasets/{id}`
Returns the dataset with the specified ID.

* [[Detail Documentation|Details:-Show-Dataset]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/datasets/467b9097b55b6e0831fe6760df93e7f2.json), [RDF/XML](http://pelagios.dme.ait.ac.at/api/datasets/467b9097b55b6e0831fe6760df93e7f2.rdf), [RDF/Turtle](http://pelagios.dme.ait.ac.at/api/datasets/467b9097b55b6e0831fe6760df93e7f2.ttl)

### `/datasets/{id}/annotations` 
Returns the place references (annotations) in the specified dataset. Since datasets typically contain many references, this response is __paginated__. For all paginated results, you can control the offset and length of the result list with the `offset` and `limit` query parameter. (Note that if you omit these parameters, offset will be set to 0, and limit to 20 by default.) You can also filter the response to only contain references to a particular place using the `forPlace` query parameter.

_Note: RDF output not yet supported for this API method._

* [[Detail Documentation|Details:-Show-Annotations-for-Dataset]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/datasets/467b9097b55b6e0831fe6760df93e7f2/annotations.json?offset=2&limit=2&forPlace=http%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F432739)

### `/datasets/{id}/places`
Returns the unique places referenced in the specified dataset, sorted by the number of annotations referencing the place. The response is paginated. You can control offset and length of the result list with the `offset` and `limit` query parameter. (Note that if you omit these parameters, offset will be set to 0, and limit to 20 by default.)

_Note: RDF output not yet supported for this API method._

* [[Detail Documentation|Details:-Show-Places-for-Dataset]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/datasets/467b9097b55b6e0831fe6760df93e7f2/places.json?limit=25)

## Places 

### `/places`
Returns a list of all places in the PELAGIOS network. The response is __paginated__. You can control the offset and length of the result list with the `offset` and `limit` query parameter. (Note that if you omit these parameters, offset will be set to 0, and limit to 20 by default.)

_Note: we have not performance-optimized this method. The response may take a while. Please use with caution!_

_Note: RDF output not yet supported for this API method._

* [[Detail Documentation|Details:-List-Places]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/places.json?offset=10000&limit=10)

### `/places/{id}`
Returns the place with the specified ID.

* [[Detail Documentation|Details:-Show-Place]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/places/http%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F433032.json), [RDF/XML](http://pelagios.dme.ait.ac.at/api/places/http%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F433032.rdf), [RDF/Turtle](http://pelagios.dme.ait.ac.at/api/places/http%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F433032.ttl)

### `/places/{id}/datasets`
Returns the list of datasets containing references to the specified place, sorted by the number of references.

_Note: RDF output not yet supported for this API method._

* [[Detail Documentation|Details:-Show-Places-for-Dataset]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/places/http%3A%2F%2Fpleiades.stoa.org%2Fplaces%2F433032/datasets.json)

## Search

### `/search`

The keyword search endpoint. Use the `query` URL parameter to provide your search query.

* [[Detail Documentation|Details:-Search]]
* Examples: [JSON](http://pelagios.dme.ait.ac.at/api/search.json?query=pompeii)
