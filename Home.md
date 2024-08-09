# MISW4405-GRUPO10-GASTRONOMY wiki!

## Sobre el equipo
| Nombre del equipo   | "nombre del equipo"  |
| ------------------- | -------------------- |
| Horario de reuniones| Lunes 10:30 PM UTC-5 |
|                     | Sábado 9:00 AM UTC-5 |


## Integrantes
| Nombre  | Correo                | Usuario github              | ¿Es líder?         |
|---------|-----------------------| --------------------------- | :------------------: |
| David Guerrero    | df.guerrerov1@uniandes.edu.co      |dafermiso | No|
| Ines Rojas   | ia.rojas2@uniandes.edu.co    | | |
| Dario Rios | jd.rios2@uniandes.edu.co    || |
| Andres Soler   | a.solerf@uniandes.edu.co     | | |


## Metodología de trabajo
Scrum

## Ramas
Nombre rama | Propósito
-- | --
 **`main`**|  Rama principal del proyecto. Esta rama contiene el paquete de funcionalidades entregadas al cliente. Contiene cada una de las versiones del producto.
**`develop`**| Rama donde se integrarán las nuevas funcionalidades del producto.
`feature/HUXXX-<<descripción>>` | Rama temporal creada para implementar nuevos cambios o re-factorizaciones asociadas a una nueva funcionalidad del sistema de acuerdo a las historias de usuario solicitadas. **Esta deberá ser creada desde la rama "develop" e integrada a la misma**.
`hotfix/HUXXX-<<descripción>>` | Rama creada para realizar correcciones de errores que pudieron llegar a la rama principal. Se asociará el número de la historia y una pequeña descripción. Esta deberá ser creada desde la rama "main". Los cambios reflejados aquí deberán ser mezclados nuevamente a la rama "main" y a la rama "develop" para asegurarse de que el error esté corregido y los cambios se vean reflejados en las ramas principales del repositorio.
`release/X.Y.Z` | Rama creada para integrar los cambios realizados para un conjunto de funcionalidades nuevas desarrolladas en la semana de iteración. Esta rama se fusionará con "main". |
|| * La primera cifra (X) indicará la versión principal del software. Cambiará cuando se agreguen nuevas funcionalidades importantes, puede ser como un nuevo modulo o característica clave para la funcionalidad.
|| * La segunda cifra (Y) indicará nuevas funcionalidades. Cambiará cuando se realicen correcciones menores, se arregle un error y/o se agreguen funcionalidades que no son cruciales para el proyecto.
|| * La tercera cifra (Z) indicará que se hizo una revisión del código por algún fallo. Cambiará cuando se arregle algún error o problema encontrado (bug)

## Estrategia de git
Git flow
![355229748-00efaca3-d8df-457d-ba20-c3a7f1801d08](https://github.com/user-attachments/assets/78a0c59b-4e54-4f50-b43e-6994adfe977c)

## Acuerdos
Acción | Quién | Cuándo | Dónde
-- | -- | -- | --
Actualización de repositorio| Todos los integrantes del equipo.  | Cada que un integrante haga un commit válido en el repositorio. Esto con el fin de asegurarnos de tener la última copia funcional del sistema | Cada integrante en su máquina de trabajo
Creación de rama "**feature**" | Cada integrante del equipo que se encargue de desarrollar una nueva funcionalidad del sistema| Cuando se inicie el desarrollo de la funcionalidad, la persona a cargo creará la rama y se encargará de su integración a **develop** | Se creará primero en el repositorio local ( a partir de la rama "develop") y esta luego se integrará al repositorio remoto (develop).
Integrar rama "**feature**" en la rama "**develop**" | El desarrollador que creó la rama. | Fusiona los cambios al repositorio remoto (develop). | Desde el repositorio local, se realiza un commit con la palabra "(pr_to_dev)" indicando que el último cambio en la rama ya está listo y que se puede mergear a develop. Esto lo toma el pipeline como un señal para disparar la acción de hacer las pruebas unitarias pertinentes y mezclar a la rama develop sólo si el resultado de las pruebas es exitoso.
Mensajes de "**commit**" | Todos los integrantes que hagan cambios en el repositorio| Cuando se haga algún cambio en el código fuente o funcionalidad de sistema, el mensaje de commit debe llevar en su inicio el número de la historia de la siguiente manera: "`HUXXX: `". Esto con el fin de tener trazabilidad de los cambios realizados. | Al momento de hacer "commit" sobre la rama que se esté trabajando
Crear rama "**hotfix**" para corrección de errores | Desarrollador que estuvo relacionado con la funcionalidad | Tan pronto se detecte el error, se creará un ticket marcado como "bug" y se asignará el responsable. | Se realiza el cambio en el repositorio local 
Integrar correcciones derivadas de "**hotfix**" | El desarrollador encargado de realizar los cambios. | Fusiona los cambios y correcciones en la rama principal, después de que estos hayan sido aprobados por el equipo. | Desde el repositorio local se realiza el cambio dirigido a "main" y "develop".
Creación de rama "**release**" | Todo el equipo | Cuando se determine que todas las funcionalidades están listas (incluidas las pruebas) al finalizar la semana. | Esta rama se mezclará con "main" para realizar su cambio de versión y liberación. Los cambios que se efectúen en esta rama también serán replicadas a la rama "develop". <br/><br/>Desde el repositorio local, se realiza un commit con la combinación de palabras "[release][major/minor/patch]" indicando que el último cambio en la rama ya está listo y que se puede "mergear" a develop y realizar el release de acuerdo a la versión que se desee liberar (major ó minor ó patch) de acuerdo al sistema de versionamiento semántico propuesto. 
Creación de tags de versión | Sistema (Pipeline release) | Cuando se dispare el pipeline que crea la rama release | Quedará guardado en el sistema de tags del repositorio.

## Reglas de funcionamiento
| Regla | Categoría | Descripción |
| ------------------------ | --------- | ----------- |
| R1 - Comunicación efectiva | Comunicación | Mantenerse en contacto a través del grupo de Slack, estar atento a los mensajes de los compañeros y responder tan pronto sea posible |
| R2 - Mantener la comunicación respetuosa  | Comunicación | El respeto es fundamental.            |
| R3 - Resolver problemas de manera proactiva    | Comunicación | Abordar los problemas de manera proactiva antes de que se conviertan en grandes obstáculos para el equipo.            |
| R4 - Ser responsable | Compromiso | Asumir la responsabilidad de las tareas y responsabilidades asignadas y cumplir con los plazos establecidos |
| R5 - Ser puntual | Puntualidad| Cumplir con los plazos y horarios establecidos, y llegar a las reuniones y sesiones de trabajo a tiempo. |
| R6 - Ser confiable | Compromiso |  Ser confiable y cumplir con las promesas y compromisos adquiridos con el equipo. |
| R7 - Establecer metas y plazos claros | Organización | Establecer metas y plazos claros para el proyecto y asegurarse de que todos los miembros del equipo estén al tanto de ellos.           |
| R8 - Resolver problemas de manera proactiva  | Colaboración |  Abordar los problemas de manera proactiva antes de que se conviertan en grandes obstáculos para el equipo |
| R9 - Mantenerse organizado | Organización | Mantenerse organizado en cuanto a tareas y responsabilidades, documentación y herramientas de colaboración     |
| R10 - Trabajar juntos hacia un objetivo común | Colaboración | Trabajar juntos para lograr los objetivos del equipo en lugar de centrarse en objetivos individuales. |
| R11 - Apoyar y respetar a los demás   | Colaboración | Respetar las ideas, habilidades y opiniones de los demás miembros del equipo y ofrecer apoyo cuando sea necesario. |
| R12 - Asignar tareas de manera justa | Calidad del trabajo | Asignar tareas y responsabilidades de manera justa y equitativa, asegurándose de que todos los miembros del equipo tengan la oportunidad de contribuir. |
| R13 - Crear pull request | Calidad del trabajo| Se deben asignar también revisores a las tareas, la tarea se debe completar con el tiempo suficiente para permitir la revisión y mejora de la tarea. |
| R14 - Fechas de entrega| Calidad del trabajo| EL 40% de la tareas asignadas deben estar completas para el viernes de cada semana | 
