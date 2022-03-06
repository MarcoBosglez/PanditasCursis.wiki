# Sección 1: Project Charter (Acta Constitutiva del Proyecto)

  

## Resumen Ejecutivo

Amazon Connect es un centro de contacto en la nube omnicanal en el cual los agentes desde cualquier lugar pueden interactuar con los clientes. Recientemente, Amazon ha identificado competencia en cuanto a la experiencia del cliente relacionado a la utilización de tecnologías avanzadas y la introducción de técnicas de Inteligencia Artificial y Machine Learning. En este escenario, Amazon debe permanecer competitivo y explorar nuevas soluciones para la plataforma de Amazon Connect sin incurrir en grandes costos.

  

## Propósito del Proyecto/Justificación

Un buen servicio al cliente es el secreto para preservar a sus clientes. Es decir, las personas siempre vuelven al lugar donde fueron bien tratados. Amazon Connect ya proporciona diversas herramientas a sus clientes, pero con la implementación de este proyecto el servicio puede podría ser mucho mejor. De cierta forma en que todas las grabaciones que se realizarán podrán ser utilizadas y estudiadas con el propósito de entregar mejores soluciones, mejores tiempos, y hasta en un futuro agregar respuestas rápidas después de analizar los casos más requeridos. Con la no implementación de este sistema, Amazon Connect no tendrá ningún impacto negativo, pero por otro lado es una área de oportunidad que podría ser fácilmente explorada, y que sí tendría impacto positivo.

Llevando Amazon Connect a un nivel mayor a sus competidores

  

### Necesidad de Negocio

El proyecto Agent SR ha sido creado para mejorar la experiencia de usuario a los clientes del Contact Center de Amazon (i.e., Amazon Connect). En este sentido, se espera que los supervisores de los agentes de servicio del centro de contacto cuenten con información que les apoye a mejorar el servicio a cliente que ofrecen a los clientes finales.

  

### Objetivos del Negocio

Los objetivos de negocio del proyecto soportan la cultura corporativa de Amazon centrada en el cliente, así como la adquisición de recursos humanos a través de proyectos académicos.

  

-   Mejorar la experiencia de los clientes de Amazon Connect a través de la generación de herramientas tecnológicas que les permitan almacenar grabaciones de las llamadas.
    
-   Diseñar e implementar un aplicativo que permita el registro de la pantalla, audio y video de los agentes de servicio que utilizan Amazon Connect para proveer el servicio al cliente.
    
-   Maximizar el éxito de los clientes de Amazon Connect al mejorar el rendimiento de los agentes.
    
-   Terminar la implementación de la funcionalidad en máximo 14 semanas
    

  

## Descripción del Proyecto

El proyecto consiste en hacer una solución full stack en la que creamos una aplicación web con el fin de proveer a los usuarios de Amazon Connect la opción de grabar las llamadas de los usuarios que contacten al Contact Center. La grabación de las llamadas incluye la grabación de audio de la llamada, grabación la pantalla, movimiento de mouse y teclas del agente. Se hace esto con el fin de mejorar la experiencia de los end users, por lo cual se almacenan estas grabaciones que posteriormente los supervisores de los agentes podrán ver y buscar áreas de oportunidad y mejora en cómo los agentes atienden y resuelven los problemas de los clientes.

  

### Objetivos del Proyecto y Criterios de éxito

-   Generar una solución full stack para grabar y almacenar llamadas en las siguientes 14 semanas.
    
-   Completar la lista de requerimientos de hardware y software en las primeras 5 semanas del proyecto.
    
-   Crear la funcionalidad para grabar la pantalla, teclas, mouse y audio del agente junto con el almacenamiento de estas y posteriormente la búsqueda y filtros de grabaciones en las siguientes 10 semanas.
    
-   Lograr una solución simulada y producto mínimo viable que nos permita probar la solución sin problemas de seguridad en las siguientes 12 semanas.
    
-   Crear una solución utilizando los servicios web de AWS con los que nuestra aplicación se pueda conectar en las siguientes 14 semanas.
    

  

### Requerimientos

El proyecto debe cumplir con las siguientes listas de requerimientos para lograr el éxito:

-   El aplicativo contará con distintos rangos de usuarios tales como: agente, supervisor y manager.
    
-   El aplicativo permitirá capturar y grabar la pantalla del agente que atiende la llamada (incluyendo pulsaciones del teclado y movimientos del mouse), la voz del usuario final y la voz del agente.
    
-   El aplicativo permitirá a los agentes ver sus propias grabaciones.
    
-   El aplicativo permitirá a los supervisores y managers la búsqueda de grabaciones registradas a través de metadatos tales como ID del agente, timestamp, entre otros.
    
-   El aplicativo permitirá la navegación de los registros a través de categorías pre-cargadas.
    
-   El aplicativo permitirá a los supervisores y managers editar los metadatos de las grabaciones.
    
-   El aplicativo permitirá a los managers hacer altas y bajas de supervisores.
    
-   El aplicativo permitirá a los managers hacer altas y bajas de agentes, así como la asignación de supervisores a cada uno de ellos.
    
-   El aplicativo deberá alinear las diversas pistas grabadas en un solo medio.
    
-   El aplicativo automáticamente iniciará la grabación una vez que se haya establecido la conexión con el agente.
    
-   El aplicativo permitirá la configuración de la funcionalidad de grabación.
    
-   El aplicativo debe mostrar visualmente el estatus de grabación de la sesión.
    
-   El aplicativo
    

### Restricciones

Las siguientes restricciones son parte del proyecto Agent SR.

-   El aplicativo debe ser entregado bajo la licencia Apache versión 2.0
    
-   El código deberá entregarse en un repositorio GitHub público
    
-   Los resultados del proyecto deben publicarse bajo una licencia de código abierto
    
-   Deberá utilizarse el API de Amazon Connect para realizar el desarrollo del aplicativo
    
-   Deberá realizarse autenticación Servicio a Servicio cuando se integren el aplicativo web con el módulo Amazon Connect CCP
    
-   El aplicativo requerirá un sistema de autenticación siguiendo las mejores prácticas de seguridad como 2FA.
    
-   El aplicativo debe de usar uno de los servicios de AWS Web Services para el almacenamiento de información y hosteo de la aplicación web.
    

### Supuesto

Los siguientes supuestos se consideran para el proyecto AutoConnect. Con base en los acuerdos y a la firma del presente documento, todas las partes afirman que los siguientes supuestos son verdaderos y correctos:

  

-   El entrenamiento de los alumnos se llevará a cabo a través de la Academia AWS
    
-   Se espera que el proyecto generé un producto innovador, por lo tanto el cliente no estará definiendo lineamientos específicos para la implementación de cada una de las funcionalidades.
    
-   El aplicativo final no se estará integrando a ningún ambiente producto de Amazon AWS.
    
-   AWS nos proveerá créditos para trabajar con la plataforma de Amazon Connect y su API.
    
-   Se cumplirán con todos los requerimientos establecidos al inicio del proyecto.
    
-   Se estará en constante comunicación con el personal de Amazon por lo que todos los stakeholders están al tanto durante todo el desarrollo.
    

  

### Descripción del Alcance

El proyecto AutoConnect incluirá el diseño, pruebas y deploy de un sistema full stack que permitirá la grabación de la actividad de los agentes y llamada entre agentes y end users, de manera que se puedan almacenar las grabaciones y supervisores de los agentes puedan buscar, filtrar y ver dichas grabaciones. Todo los recursos como el personal, hardware y software van a ser manejados y utilizados por el equipo de proyecto. El proyecto AutoConnect va a ser independiente de Amazon Connect pero el API de AWS será utilizado. Este proyecto tiene una duración de 14 semanas y el objetivo es añadir más herramientas para Amazon Connect de manera que los usuarios puedan mejorar la experiencia de su Contact Center.

  

## Riesgos

Los siguientes riesgos para el proyecto de AutoConnect han sido identificados:

-   Tiempo limitado y fechas cortas para el desarrollo del proyecto.
    
-   No hay soporte necesario para mantener el proyecto.
    
-   Amenazas externas que afecten el proyecto y traspasen la parte de ciberseguridad del proyecto.
    
-   Mala comunicación con los stakeholders.
    
-   En caso de un ataque cibernético o fallas en alguno de los equipos de desarrollo, los archivos y documentos del proyecto se pueden perder, retrasando el proyecto y los avances de este.
    

  

El project manager va determinar y ejecutar las estrategias contra riesgo necesarias para minimizar dichos riesgos:

-   Mantener al tanto las herramientas en donde los programadores pueden ir visualizando las tareas por hacer, fechas de entrega e hitos importantes, así como mantener al equipo informado.
    
-   El project manager hablará con los stakeholders en caso de que surja algún inconveniente en cuanto a soporte.
    
-   Habrá designado un equipo que se encargará de agregar funcionalidades de seguridad para mantener la integridad del código y evitar software malicioso.
    
-   Se establecerán canales de comunicación en donde se estará en constante comunicación.
    
-   Se utilizarán herramientas que de forma automática generan copias de seguridad para tener respaldos siempre de la versión más reciente del proyecto.
    

  

## Entregables del Proyecto

Los siguientes entregables deben cumplirse al terminar el proyecto Autoconnect:

  

-   Solución full-stack completa e instalada
    
-   Documentación de las funcionalidades de la aplicación
    
-   MVP
    
-   SRS
    
-   Wiki
    
-   Control de Cambios
    
-   WBS
    

## Resumen de Calendarización de Hitos

En la siguiente tabla podemos observar los el calendario de los hitos a cumplir en el proyecto Autoconnect. En caso de que los requerimientos se actualicen para ser más específicos, las fechas podrían ser modificadas. Cualquier cambio deberá ser comunicado en las reuniones del estatus del proyecto por el project manager.

Calendario de hitos

Lista de hitos clave para arrancar con el proyecto

Hito

Fecha de entrega (dd/mm/yyyy)

·  Project Start

14/02/2022

·  Complete Solution Design

06/05/2022

·  Acquire Hardware and Software

12/05/2022

·  Complete Solution Simulation with New Hardware/Software

20/05/2022

·  Complete Solution Simulation and Testing

06/06/2022

·  Deploy Solution

25/06/2022

·  Project Complete

17/07/2022

## Resumen de Presupuesto

  

Resumen de Presupuesto

Lista de Componentes y Costos del Proyecto

Componente del Proyecto

Costo del Componente

·  Colegiatura de 5 personas

$645,000

· Costo de Gasolina de 5 personas por 5 meses

$55,000

·  Comida de 5 personas por 15 semanas ($425 por día)

$31,875

·  Horas de trabajo de 5 personas por 15 semanas (3000 horas)

$4,500,000

Total

$5,231,875

## Requerimientos para aprobar el Proyecto

  

El éxito del proyecto se logrará cuando el sistema Autoconnect sea probado en su totalidad y cumpla con todos los requerimientos documentados, tanto funcionales como no funcionales. Así mismo, se deberán haber realizado las pruebas pertinentes para verificar que el sistema es seguro y no es susceptible a ataques. El sistema debe ser desplegado en una solución full stack que se conecte con el API de Amazon Web Services e incluya la documentación en un blog sobre el proyecto. El éxito será determinado por los Project Sponsor, los cuales son miembros del equipo de Amazon y adicionalmente, los profesores del bloque TC3004B.

## Project Manager

  

[Manuel Hernandez](mailto:a01652985@tec.mx) será el Project Manager durante la realización del proyecto Amazon Capstone 2022. La responsabilidad de Manuel es administrar todas las tareas, horarios y comunicación relacionados con el proyecto. Nuestro equipo consiste en 5 estudiantes de ITC. Manuel coordinará todos los requerimientos de recursos del proyecto entre todo el equipo. Manuel entregará actualizaciones semanales al equipo y al sponsor del proyecto.