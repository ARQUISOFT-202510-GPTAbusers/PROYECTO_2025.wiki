## **Configuración Balanceador de carga**

![image.png](/.attachments/image-6ca66c15-142c-4450-8e53-f2751734b3c1.png)

![image.png](/.attachments/image-54d58629-ff94-450e-958e-c66708faf1c9.png)

**Configuración del Experimento**

*Envio de informacion para agregar la historia clinica*

![Imagen-Historia.jpg](/.attachments/Imagen-Historia-4721f333-24e5-4984-aebf-e81bc3cf70c7.jpg)

*Configuración 30 Threads*

![Imagen'30.jpg](/.attachments/Imagen'30-39bb132f-90f6-46bd-9c0c-7ee815bf0951.jpg)

_Configuración 120 Threads_

![WhatsApp Image 2025-04-03 at 9.59.16 PM.jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.59.16%20PM-4146df01-80fe-45cb-a758-953c163c2007.jpeg)

## **_Resultados:_** 

_Iteración 1.1_

![WhatsApp Image 2025-04-03 at 9.52.43 PM.jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.52.43%20PM-11f72e5a-10e7-41cf-b102-efa6e4e98036.jpeg)

_Iteración 1.2_

![WhatsApp Image 2025-04-03 at 9.53.42 PM.jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.53.42%20PM-8429b899-4f83-4d5e-9219-351b7ae9ec5e.jpeg)

_Iteración 2.1_

![WhatsApp Image 2025-04-03 at 9.55.09 PM.jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.55.09%20PM-e55abcc9-d227-43b6-9e71-0ae31d6ae19c.jpeg)

_Iteración 2.2_

![WhatsApp Image 2025-04-03 at 9.55.56 PM (1).jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.55.56%20PM%20(1)-3e2c0aae-9f40-4fe9-853b-6b65902ad003.jpeg)

_Iteración 3.1_

![WhatsApp Image 2025-04-03 at 9.57.14 PM.jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.57.14%20PM-82f8706b-af4a-479d-be8f-74d3be6a794d.jpeg)

_Iteración 3.2_

![WhatsApp Image 2025-04-03 at 9.57.58 PM.jpeg](/.attachments/WhatsApp%20Image%202025-04-03%20at%209.57.58%20PM-52f582c9-707c-455b-adfe-45d6dd18be65.jpeg)

## **Analisis de resultados**

De los resultados obtenidos se puede observar que se cumple con el ASR de escalabilidad. El sistema pasa de recibir 30 solicitudes de creación de historias clinicas a recibir 120. Si bien, en las tres iteraciones la media tiende a incrementar cuando se aumenta el numero de solicitudes, el porcentaje de error se mantiene dentro del limite requerido el cual es menor a 5% cumpliendo con los criterios de calidad establecidos. 

El uso de un balanceador de carga contribuyo significativamente con el cumplimiento del ASR, ya que, cuando el sistema recibe más solicitudes, el balanceador las distribuye entre las dos instancias del servidor, evitando la sobrecarga del sistema.