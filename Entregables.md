# 1. Esquema de direccionamento 

![WhatsApp Image 2023-02-18 at 19 13 54](https://user-images.githubusercontent.com/78422799/219914757-a87a6165-2747-44ea-bcbd-f1095cd528f1.jpeg)



# 2. Resultados de configuración y verificación de funcionamiento de la topología

En este item vamos a describir el proceso de verificación de resultados, en su mayoría la verificación fue exitosa a pesar de presentar problemas en el sector de color naranja, en los procesos realizados correctamente no se presenciaron ningún tipo de error y todo funciono de manera correcta. EL sistema de intranet BOG, internet y host funcionaron de manera correcta

![WhatsApp Image 2023-02-18 at 21 16 47](https://user-images.githubusercontent.com/78422799/219914326-15cf5e8b-43e5-4463-b8f5-2d04a90f4e1e.jpeg)

3.

•¿Se requiere asignación dinámica y/o estática?¿Dónde?

    -Se uso una IP dinamíca para los pcs 1,3 ,5 y 7. Las cuales fueron asignadAs automáticamente por el
    servidor DHCP y los otros pcs se les asignó IP estáticamente.

•¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos?


     - Se asignaron las direcciones a través de los puertos según las VLANS configuradas en el servidor DHCP y los switches
•¿En qué terminales se deben configurar los servicios requeridos?
     -Se deben configurar el servidor DNS, en los switches y en el servidor DHCP 
•¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP) y/o rutas Vestáticas?
      -Se deben configurar en todos los routers. 
      ![WhatsApp Image 2023-02-18 at 22 52 27](https://user-images.githubusercontent.com/78422799/219918025-bf4d4203-94b5-487b-8157-50020ec31a1d.jpeg)
•¿Dónde se deben ubicar los ACLs?
      -Se deben ubicar en cada uno de los switches. 

4. 
