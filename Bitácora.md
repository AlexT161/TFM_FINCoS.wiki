Bitácora TFM

Links iniciales:
    • https://en.wikipedia.org/wiki/Event_stream_processing
    • https://en.wikipedia.org/wiki/Esper_(software)
    • https://docs.oracle.com/cd/E13157_01/wlevs/docs30/epl_guide/overview.html
    • https://en.wikipedia.org/wiki/Data_stream_management_system
    • https://research.spec.org/icpe_proceedings/2013/p431.pdf

17/02/2020
Reunión inicial para concretar el tema y definir el título
Convocada por Jesús Correa
Asistentes: Jesus Correas, John Torres y Mercedes García Merayo

-El objetivo inicial es Medir el performance del motor de gestión de ventos
-Mercedes envía la documentación previa desarrollada en la Universidad de Cádiz sobre la cual se va a trabajar, incluyendo el manual de Usuario del sistema que ha sido desarrollado en 2013, sin embargo desde esa fecha no se ha actualizado.

Paper resumen:
    • https://pdfs.semanticscholar.org/4935/bec563e37355de9ab35eedfdd8f25f14d1a2.pdf
Guía de Usurio Fincos:
    • https://code.google.com/archive/p/fincos/

Conferencia con Juan Boubeta por Skype: Iniciar con ESPER - SIDDHI wso2

Revisar el KIT de Performance.

Medición de:
- Tiempo de preprocesamiento de datos.
- Tiempo entre creación del evento y recepción en el móvil o el PC.
- Tiempo de ejecución del motor.

Utilidad del Framework:
- Adaptar a la nueva versión del motor ESPER 8.4.
* Bloque de mensajería.
- Escalable a distintos motores CEP para medición de eventos.

Lectura:
- FINCoS User Guide. Versión 2.4.2. marzo 2013

26/02/2020

Segunda Reunión previa al viaje de Mercedes para dejar temas definidos
Convocada por Jesús Correas
Asistentes: Jesús Correas, John Torres y Mercedes García Merayo

Se ha intentado correr el ejemplo de FINCoS pero genera error de conexión:

18:10:05 – Could not Connect to remote driver DRIVER01.(Connection refused to host 127.0.0.1; nested 	exception is: java.net.ConnectException: Connection refused: connect)
18:10:05 – Could not Connect to remote sink SINK01.(Connection refused to host 127.0.0.1; nested 	exception is: java.net.ConnectException: Connection refused: connect)

- Jesús propone trabajar sobre LINUX para revisar el tema de los puertos. (Probar CentOS).

- Mercedes propone utilizar Overleaf para incluir el editor de LATEX para realizar la memoria del TFM.

- Realizar Interfaz Web Importante. → Usuarios conectados con capacidad de compartir diseños de Drivers y Sinks.

- Revisar Shiddi.

- Comparar Fincos  ESPER – SIDDHI y según lo que aporte extra está la ganancia y pasarla a web.

- Próxima reunión miércoles a las 4:00 p.m.

    • Esper Reference. Version 8.4.0. by EsperTech Inc. [http://www.espertech.com]. 
Copyright 2006 - 2020 by EsperTech Inc.

04-03-2020
Asistentes: Jesús Correas, John Torres y Mercedes (videoconferencia).

- Cuál es la precisión de Siddhi vs FINCoS y Esper

- Una vez dentro de la aplicación se debe ejecutar el Daemon Service para que se puedan ejecutar los ejemplos.

- Encontrar motores CEP para comparar enviando eventos configurados de la misma manera. (Open PDC, BeepBeep 3, Apache Storm, Apache Flink, Viatra-CEP)

- Si el sistema pudiera al final mostrar la comparación entre el rendimiento de diferentes motores sería ideal.

- Asignarle más tamaño a la máquina virtual.

- ¿Configuración del motor CEP? - ¿Cuál es el patrón de tratamiento de los eventos y como configurarlo?

- ¿qué genera la aplicación en el motor?

- ¿Cómo funciona Esper a nivel de Usuario?

- Revisar a nivel de código cómo se comunica (DaemonServer?)

09-03-2020
Asistentes: Jesús Correas, John Torres y Miguel Parejo

- Revisamos la interfaz online de EsperTech Esper EPL Online.
  http://esper-epl-tryout.appspot.com/epltryout/mainform.html

- Esper Genera eventos más complejos a partir de eventos entrantes.

- No se pueden generar 2 eventos de distinto tipo en con único patrón (una única tabla); si se requieren 2 tipos de eventos habría que hacer una tabla combinada.

- Instalado Eclipse IDE 2019-12, sobre el cual creamos un nuevo proyecto, ahora la idea es entender como está funcionando para incluir otros patrones más complejos. Hasta ahora se induce una búsqueda hacia los archivos Query_Set y Stream_Set dentro de la carpeta de Queries de FINCoS.

- Intentar hacer correr el FINCoS en Eclipse (Los 2 Ejecutables, el Daemon y el Controller GUI).

- Continuamos en la Fase 1.

27-03-2020
Asistentes: Jesús Correas, John Torres y Mercedes (virtual- Meet)

-Adicionamos 1 Driver y 1 Sink desde la intefaz de usuario para ver nuevos patrones llamados Nuevo y Prueba.

- cambiamos los archivos Query_Set y Stream_Set para tratar de conectar los Driver creados con los nuevos Sink.

- Para que se reconozcan los eventos por parte del Sink deben ser añadidos en los archivos anteriormente mencionados.

-¿Esta versión de Esper permite varios patrones? Por el momento solo recibe 1 patrón configurado directamente desde el XML. Para que se ejecuten varios patrones se necesitan diferentes motores, 1 por cada driver.

-  Se debe configurar en la interfaz en la pestaña View/Connections los nuevos adaptadores necesarios para que esto ocurra.

- Iniciar la fase 2, actualizar el demonio para que funcione con el Esper 8.4.

- ¿Por qué no guarda todas las estadísticas en el ejemplo original? No es constante

- ¿Se debe configurar siempre el XML para crear eventos nuevos?

- Proxima reunión el martes 31 o después (a definir el lunes 30 vía e-mail).

31-03-2020
Asistentes: Jesús Correas, John Torres y Mercedes (virtual- Meet)

- Actualizado el proyecto en Eclipse con las nuevas librerías.

- Se deben modificar los archivos EsperInterface y EsperListener.

-Actualmente si se modifica el Driver y el Sink dentro de la GUI solo se actualiza el archivo   “FINCoS/Config/Sample Config 1 - Synthetic Workload.xml”

- Se pretende crear evento complejo desde la GUI.

- Mantenimiento de los eventos simples y complejos desde el GUI, para esto también se deben modificar los archivos “FINCoS/Queries/esper/Stream.Set” y “FINCoS/Queries/esper/Query.Set”.

- Próxima reunión el lunes 6 de Abril a las 4:30 p.m.

06-04-2020
Asistentes: Jesús Correas y John Torres (virtual- Meet)

- Actualizada la clase EsperListener sin errores de compilación.
- Revisar el cambio en el método update:
http://esper.espertech.com/release-8.1.0/javadoc-esper/com/espertech/esper/runtime/client/UpdateListener.html#update-com.espertech.esper.common.client.EventBean:A-com.espertech.esper.common.client.EventBean:A-com.espertech.esper.runtime.client.EPStatement-com.espertech.esper.runtime.client.EPRuntime-

- Revisar estructura de clases para el EsperInterface.
- Crear repositorio en Github para compartir el proyecto.
- Próxima reunión planteada para el miércoles 8.

08-04-2020
Asistentes: Jesús Correas, John Torres y Mercedes (virtual- Meet)

- Se creó el CompilerArguments para realizar el deploy.
- ¿Se debe crear un esquema? → se creó un String epl en el EsperInterface para tal fin.
- Revisar la manera como se crea el archivo Configuration en la nueva versión de Esper vs la creada en FINCoS. ¿Los eventos se llaman desde el XML?

28-04-2020
Asistentes: Jesús Correas y John Torres (virtual - Meet)

- Se intenta acceder al OutputStreamList() e identificar donde se envían los eventos a los Sinks pues solo está realizando la lectura del primer Driver.
- Jesús envió un correo encontrando un camino desde el Controller.GUI donde realiza llamadas remotas y carga los Sinks utilizando Swingworkers.

11-05-2020
Asistentes: Jesús Correas, John Torres y Mercedes (virtual - Meet)

- Cambiando en Controller_GUI.java Thread.sleep(250);de 250 a 10.000 después de leer el primer Sink da el tiempo suficiente para generar un segundo hilo, sin embargo esta solución depende de variables como la velocidad del procesador y demás tareas que se puedan asignar al hilo, por lo cual se debe buscar una mejor.

- ¿El problema se debe a la sincronización de Threads?

19-05-2020
Asistentes: Jesús Correas, John Torres y Mercedes (virtual – Meet)

- A partir de los avances de la semana anterior realizamos la revisión de la migración a la nueva versión dando por terminada esta fase (OK).
- Se descarta la posibilidad de crear una interfaz web por temas de tiempo.
- Se debe crear menú Sreams que permita:
	- Crear nuevas consultas y ponerlas en una archivo de disponibles (XML).
	- Borrar consultas del archivo.
	- Editar consultas existentes.
- Modificar el menú de edición del SINK en la parte de los stremas que realice:
	- Selección de consultas existentes mediante una Lista desplegable.
	- Eliminar streams que no se necesiten en el SINK de la configuración abierta.
-Una vez completada esta parte se iniciará con la revisión de SIDDHI.
-Comprobar las demás funcionalidades de FINCOS con la nueva versión.
- Se agregaron las nuevas tareas al proyecto enGithub.

29-05-2020
Asistentes: Jesús Correas, John Torres y Mercedes (virtual – Meet)

- Para la generación del menú Streams se crearon 2 nuevas clases, la clase SchemaDetail.java la cual controla la interfaz de usuario de este menú y la clase WriteStream.java, la cual recibe los eventos creados por el usuario mediante SchemaDetail y los inserta en el archivo Stream_Set.xml generado por esta misma clase.
- Para el menú Query se pedirá al usuario nombre y texto de la query el cual ayudará con la escritura del Query_Set.
- Posterior a esto se debe mostrar una ventana emergente llamando el nombre del stream para indicar el tipo de cada propiedad y así poder escribirlos dentro del Stream_Set de manera sencilla.
- Se revisará la necesidad o no del menú de edición de Streams que ya se tiene contemplado.
- Acordamos pensar como fecha de sustentación Septiembre pensando en que el trabajo igualmente se realizará como si fuera para Julio.
- John avisará cuando termine con la edición del menú Streams y Query para concretar la próxima reunión e iniciar con SIDDHI.


04-06-2020
Asistentes: Jesús Correas, John Torres, Mercedes y Juan Boubeta (virtual – Meet)

- Se mostraron algunas de las funcionalidades actuales a Juan y se escucharon sus sugerencias entre las cuales estaban:-
- Funcionalidad que envíe estadísticas en formato CSV para entender el comportamiento de cada ejecución.
- Recibir Colas JMS y revisar el protocolo MQTT, mosquito.
- Mercedes sugiere Validar las queries desde el .compile de Esper, Juan propone revisar el método getEventType() y las siguientes URLs:
http://esper.espertech.com/release-8.5.0/javadoc-compiler/index.html
http://esper.espertech.com/release-8.5.0/javadoc-runtime/index.html

public com.espertech.esper.common.client.EventType getEventType()
Description copied from interface: EPStatement
Returns the type of events the statement pushes to listeners or returns for iterator.

- En cuanto a la funcionalidad de escalar FINCOS para varios CEP, para evitar entrar en otra rama del proyecto que puede resultar extensa Juan propone utilizar uno de sus desarrollos para la generación de patrones.
Estas son las URL compartidas para su revisión:
http://activemq.apache.org/
https://ucase.uca.es/medit4cep/screencasts.html

18-06-2020
Asistentes: Jesús Correas, John Torres, Mercedes (virtual – Meet – sala FINCOS)

- Se mostraron los avances a la fecha referentes a la interfaz de usuario dando su objetivo como cumplido, el menú de Esquemas y Queries realiza la creación, edición y eliminación necesaria en los archivos Stream_set.xml y, Query_set.xml.
- Se propone el cambio de terminología referente a los Drivers por Sources y Queries por Patterns para evitar confusiones.
- Se integrará la versión Offline del Performance Monitor con la Interfaz.
- Se debe revisar al detalle medición de tiempos que está realizando FINCoS.
- Iniciar con la revisión de la documentación para la integración de Siddhi.
- Próxima reunión a demanda, estimada para la próxima semana.

02-07-2020
Asistentes: Jesús Correas, John Torres (virtual – Meet – sala FINCOS)

- Revisamos la clase SiddhiISample implementada temporalmente en el proyecto para familiarizarse con el entorno, la misma presenta errores de ejecución por importación de librerías aparentemente, lo revisaremos aparte para identificar como realizarlo o si es necesario utilizar el gestor de proyectos MAVEN.

09-07-2020
Asistentes: Jesús Correas, John Torres, Mercedes (virtual – Meet – sala FINCOS)

- Se mostraron los avances a la fecha referentes a la integración con Siddhi, hasta el momento se ha ejecutado un ejemplo sencillo y se crearon las clases SiddhiInterface y SiddhiListener.
- Se analizó el ejemplo de la clase SiddhiSample para integrarlo de manera adecuada con los métodos que heredan de CEP_EngineInterface.
- Mercedes nos incluyó en el proyecto de Overleaf.

24-07-2020
Asistentes: Jesús Correas, John Torres, Mercedes (virtual – Meet – sala FINCOS)

- Fecha entrega. 7 Septiembre. 23 a 25 de Septiembre.
- Correo facultad.
- InputHandler.

24-07-2020
Asistentes: Jesús Correas, John Torres, Mercedes (virtual – Meet – sala FINCOS)

- Fecha entrega. 7 Septiembre. 23 a 25 de Septiembre.
- Correo facultad.
- InputHandler.

31-07-2020
Asistentes: Jesús Correas, John Torres, Mercedes (virtual – Meet – sala FINCOS)

- Terminar sobre presentación de informes
- Threads concurrencia intraprocesos
- RMI concurrencia entre procesos
- Entorno gráfico Sinks heredados de frame
- Conceptos de CEP
- lenguajes de consulta – diferencias de lenguajes
- facade – patrones de diseño
- MAVEN → conversión para poderlo adaptar a los nuevos motores
- Licencias: GPL
- https://code.google.com/archive/p/fincos/
License: GNU GPL v2
- https://github.com/siddhi-io/siddhi

A partir de Agosto las reuniones tratan sobre el documento final.