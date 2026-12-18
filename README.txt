CATAS Y EVALUACIÓN SENSORIAL DE CHOCOLATE — RED DE ONTOLOGÍAS

Autor: Samuel Axel Zander Marzano
Universidad Internacional Menéndez Pelayo (UIMP)
Máster Universitario en Investigación en Inteligencia Artificial
Asignatura: Tecnologías Semánticas Avanzadas
Curso académico: 2026–2027
Licencia: Creative Commons Attribution 4.0 International (CC BY 4.0)

1. Descripción del proyecto
El proyecto desarrolla una red modular de ontologías para representar el conocimiento relativo a las catas de chocolate y su evaluación sensorial. Se ha seguido la Metodología NeOn, aplicando los escenarios 1, 3, 7 y 9, con especial atención a la reutilización de recursos ontológicos, los patrones de diseño, la implementación en OWL y la localización multilingüe en español e inglés mediante OntoLex-lemon.

2. Estructura de la red
- ChocolateTasting.owl: conceptos principales del dominio, productos, ingredientes, catadores y sesiones de cata.
- SensoryEvaluation.owl: observaciones, atributos sensoriales, métodos y resultados de evaluación.
- Individuals.owl: individuos y datos sintéticos utilizados para la evaluación.
- TastingLexicon.owl: representación léxica multilingüe y relaciones de traducción.
- ChocolateTastingNetwork.owl: módulo integrador de la red mediante importaciones OWL.
- catalog-v001.xml: catálogo para resolver las referencias locales entre los módulos.

3. Apertura en Protégé
Descomprimir el ZIP conservando las carpetas. Abrir Ontologias/ChocolateTastingNetwork.owl en Protégé (https://protege.stanford.edu/). El catálogo local permite resolver las referencias entre los módulos propios. Para resolver las seis importaciones externas y sus posibles dependencias transitivas puede ser necesaria una conexión a Internet.

4. Importaciones oficiales
No se incluyen copias de las ontologías externas completas. Si Protégé no resuelve alguna IRI, localizar el archivo en la fuente oficial indicada a continuación, descargarlo y seleccionar su ubicación en el diálogo de importación. No ignorar importaciones fallidas.

FoodOn:
http://purl.obolibrary.org/obo/foodon.owl
https://raw.githubusercontent.com/FoodOntology/foodon/master/foodon.owl

SOSA:
http://www.w3.org/ns/sosa/
https://raw.githubusercontent.com/w3c/sdw/gh-pages/ssn/integrated/sosa.ttl

FOAF:
http://xmlns.com/foaf/0.1/
https://xmlns.com/foaf/spec/index.rdf

OntoLex-lemon:
http://www.w3.org/ns/lemon/ontolex
https://raw.githubusercontent.com/ontolex/ontolex/master/Ontologies/ontolex.owl

VarTrans:
http://www.w3.org/ns/lemon/vartrans
https://raw.githubusercontent.com/ontolex/ontolex/master/Ontologies/vartrans.owl

LIME:
http://www.w3.org/ns/lemon/lime
https://raw.githubusercontent.com/ontolex/ontolex/master/Ontologies/lime.owl

5. Evaluación y validación
La evaluación lógica se ha realizado mediante el razonador HermiT en Protégé, obteniendo satisfactoriamente las inferencias esperadas, tal como se describe en la memoria del proyecto. Se ha utilizado DL Query para comprobar la clasificación automática de individuos en HighCocoaChocolate, recuperando el chocolate con un 85 % de cacao.

La evaluación funcional se ha realizado mediante RDFLib sobre la unión de los cinco módulos propios, sin cargar los modelos externos en esta prueba SPARQL. Las trece consultas correspondientes a las preguntas de competencia se han ejecutado satisfactoriamente, obteniendo los resultados esperados en los trece casos.

Para reproducir la evaluación lógica de la red completa, comprobar la resolución de todas las importaciones y sus dependencias en Active Ontology > Imports, revisar el perfil OWL 2 DL y ejecutar HermiT. La validación funcional con RDFLib no sustituye la comprobación de las importaciones externas ni la evaluación lógica de la red completa.

El conjunto de datos es sintético y contiene cuatro productos de chocolate, dos catadores, seis atributos sensoriales y 48 evaluaciones en una sesión de cata.

6. Consultas SPARQL
El archivo Consultas.sparql contiene 13 consultas independientes, correspondientes a las preguntas de competencia definidas en la memoria. Cada consulta debe ejecutarse por separado en un motor SPARQL que cargue los módulos de la red.

7. Documentación
La documentación técnica está disponible en Documentacion/index.html y puede consultarse directamente desde un navegador. La memoria PDF se entrega por separado e incluye la metodología, los requisitos, las decisiones de diseño, la arquitectura, la localización y los resultados de la evaluación.

Repositorio del proyecto:
https://github.com/sammarz1/ONTOLOG-A_CHOCOLATE

8. Licencia y atribución
Las contribuciones originales del proyecto se distribuyen bajo la licencia Creative Commons Attribution 4.0 International (CC BY 4.0).

This work is licensed under the Creative Commons Attribution 4.0 International License. To view a copy of this license, visit http://creativecommons.org/licenses/by/4.0/ or send a letter to Creative Commons, PO Box 1866, Mountain View, CA 94042, USA.

Los recursos ontológicos externos permanecen sujetos a sus licencias originales. Consultar LICENSE.txt para obtener información adicional sobre la autoría, la licencia y la atribución de los recursos reutilizados.