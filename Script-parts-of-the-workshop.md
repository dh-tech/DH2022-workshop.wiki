# From Recogito to Protege

Download annotated data from Recogito in JSON-LD format. Simple search and replace is necessary for annotated places!

Replace "Feature" with ""https://www.geonames.org/ontology/Feature"" yields JSON-LD files that can be loaded into Protege Desktop. 

# From Protege to Blazegraph

To my knowledge there are no transformations necessary as blazegraph reads JSON-LD.

# From Blazegrap to Jupyter

This is the main part, defining SPARQL queries to the endpoint, yielding the data, and then use e.g. GEOJSON to visualize in notebook.

Question: __What type of analyses would you like to see?__
