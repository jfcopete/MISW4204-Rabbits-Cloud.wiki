Se adjutna el Docuemnto de Arquitectura correspondiente 
[Arquitectura Cloud S2.pdf](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/files/14975270/Arquitectura.Cloud.S2.pdf)  

Se adjutna el Docuemnto de Arquitectura correspondiente Semana 3
[Arquitectura Cloud S3.pdf](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/files/15058090/Arquitectura.Cloud.S3.pdf)

____________________________________________________________________________________________________
### Se adjunta documentos de arquitectura actualizados para entrega de semana 3:

## Diagrama funcional
[Diagrama funcional.pdf](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/files/15058053/Architecture.diagrams.pdf)

## Diagrama de despliegue
[Diagrama de despliegue.pdf](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/files/15058057/Architecture.diagrams.2.pdf)

## Diagrama de información
[Diagrama de información.pdf](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/files/15058058/Architecture.diagrams.3.pdf)

## Endpoints de Fast API
![fastapi](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/assets/142282285/43441ee6-2bd8-490e-8611-c0942f833f67)
Todos los endpoints fueron verificados para garantizar el cumplimiento de los requisitos funcionales. El endpoint de descarga de video ahora entrega direcciona al link de descarga del video desde el bucket de Cloud Storage correspondiente. 

## Diagrama de arquitectura Entrega Semana 3. Escalabilidad en la capa WEB.  
![Architecture diagrams - Marco 8](https://github.com/jfcopete/MISW4204-Rabbits-Cloud/assets/142282285/aa631a2c-bb59-450e-bf06-280ffba24c67)  
Se ha implementado una arquitectura diseñada para potenciar la escalabilidad de la capa WEB de nuestra aplicación. Esta arquitectura incorpora un balanceador de cargas que dirige las solicitudes hacia las instancias pertinentes del grupo de instancias que aloja nuestra Rest API. Esta Rest API está configurada para escalar automáticamente, incrementando su capacidad de 1 a 3 instancias según la demanda.

Además, se ha integrado una cola de Kafka para gestionar la encolación de las tareas de procesamiento, lo que garantiza un flujo eficiente y ordenado de las operaciones. Para mejorar aún más la eficiencia y modularidad del sistema, hemos separado el servicio de Procesamiento de videos en un componente independiente, conocido como Worker.

En términos de almacenamiento, aprovechamos los servicios de Google Cloud Platform (GCP), como Cloud Storage, para almacenar tanto los vídeos originales como las versiones modificadas. Este enfoque nos permite gestionar de manera efectiva grandes volúmenes de datos multimedia de manera segura y escalable. Además, utilizamos otro servicio de GCP, Cloud SQL, para almacenar los datos relacionados con usuarios, tareas y rutas de vídeos. Esta elección garantiza una gestión robusta y fiable de los datos críticos de la aplicación, con la capacidad de adaptarse dinámicamente a las necesidades cambiantes del sistema.