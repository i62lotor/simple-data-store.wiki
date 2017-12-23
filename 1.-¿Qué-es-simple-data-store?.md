Como su nombre indica se trata de disponer de un almacén (repositorio) simple de datos, accesible vía peticiones HTTP. 

Para conseguir el objetivo se ofrece una API Rest que posibilitará el acceso a una base de datos NoSQL (Mongodb) donde se almacenará la información.

La API de acceso estará securizada, posibilitando la compartición de datos de manera privada entre diversos usuarios.

La principal motivación del proyecto es hacer accesible datos (geográficos o no) de una manera sencilla, para ser consumidos (crear, leer, modificar y borrar) por el mayor número de entornos posible, para lo cual se establecen protocolos y formatos de datos que respeten los estándares actuales.

Por ejemplo sería relativamente simple mantener en el almacén un conjunto de capas geográficas (en formato geojson por ejemplo) y ser consumidas por diversos clientes como Openlayers, Leaflet, etc. a través de una simple URL. Podría ser un buen complemento para un SIG.