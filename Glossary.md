| term			| description   	|
|---			|---	|
|   news		| data we get from news RSS and social networks	|
|   type of news	| all news would be automatically classified by external service, this cluster will be stored here|   	
|   location		| geo-object ([PoInt](http://geojson.org/geojson-spec.html#point), [MultiLineString](http://geojson.org/geojson-spec.html#multilinestring) or [MultiPolygon](http://geojson.org/geojson-spec.html#multipolygon))  e.g. city, river or region|   	
|   toponym		| word or string which describes geo-point using some natural language. One geo-object might have several toponyms associated with it. Please keep in mind, that toponym always refers to a point, in case of other geo-objects toponym just points to it's center|   	
|   incident		| dangerous and critical event, which might be detected in news or in data products and have some geo-reference. Incident can inherit event cluster or even previous incidents|
|   type of incident	| all incidents might be classified. _current implementation: we just reuse type of news which was used to identify the incident_|  
|   report   | a type of user alerts based on detected incidents |
	
