CATAS Y EVALUACIÓN SENSORIAL DE CHOCOLATE — RED DE ONTOLOGÍAS

1. Apertura en Protégé
Descomprimir el ZIP conservando las carpetas. Abrir Ontologias/ChocolateTastingNetwork.owl en Protégé (https://protege.stanford.edu/). El catálogo local resuelve los cinco módulos propios. Para las seis importaciones externas y sus posibles dependencias transitivas se necesita Internet.

2. Importaciones oficiales
No se incluyen copias externas. Si Protégé no resuelve alguna IRI, localizar el archivo en la fuente oficial indicada a continuación, descargarlo y seleccionar su ubicación en el diálogo de importación. No ignorar importaciones fallidas.

http://purl.obolibrary.org/obo/foodon.owl
  https://raw.githubusercontent.com/FoodOntology/foodon/master/foodon.owl

http://www.w3.org/ns/sosa/
  https://raw.githubusercontent.com/w3c/sdw/gh-pages/ssn/integrated/sosa.ttl

http://xmlns.com/foaf/0.1/
  https://xmlns.com/foaf/spec/index.rdf

http://www.w3.org/ns/lemon/ontolex
  https://raw.githubusercontent.com/ontolex/ontolex/master/Ontologies/ontolex.owl

http://www.w3.org/ns/lemon/vartrans
  https://raw.githubusercontent.com/ontolex/ontolex/master/Ontologies/vartrans.owl

http://www.w3.org/ns/lemon/lime
  https://raw.githubusercontent.com/ontolex/ontolex/master/Ontologies/lime.owl

3. Comprobación y consultas
Revisar Active Ontology > Imports, el perfil OWL 2 DL y la consistencia mediante HermiT. Las ontologías completas pueden introducir conflictos de tipos de propiedades (por ejemplo foaf:name) o nuevos axiomas; si aparecen, resolverlos y documentar los ajustes.
Consultas.sparql contiene 13 consultas independientes: copiar y ejecutar una cada vez en un motor SPARQL que cargue los módulos de la red.
Comprobado con RDFLib en esta preparación: lectura de los cinco OWL, correspondencia del catálogo local, seis IRIs externas configuradas y 13/13 consultas con el número de filas esperado sobre los módulos propios (sin carga externa). No se ha ejecutado HermiT ni verificado la resolución de los modelos externos.

4. Documentación y licencia
Abrir Documentacion/index.html en un navegador. Los datos de cata son ficticios. El trabajo propio utiliza CC BY 4.0; consultar LICENSE.txt y respetar las licencias externas. Completar la atribución académica con los datos reales del estudiante. La memoria PDF se entrega aparte.
