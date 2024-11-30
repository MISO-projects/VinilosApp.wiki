Se realizaron pruebas exploratorias utilizando Prueba Robo en Firebase Test Lab. Esta prueba se realizó con un dispositivo Pixel 5 con nivel de API 30. A continuación se muestran los resultados del reporte de la ejecución:

Se identificó el uso de una interfaz no perteneciente al APK, lo cual se explica por el uso del API 21 seleccionada para el proyecto y poder soportar un amplio rango dispositivos desde Android Lollipop. 

![image](https://github.com/user-attachments/assets/793fa329-a022-4996-8986-d6d5dc9255ad)

Las siguientes son las estadísticas de rastreo de la prueba Robo:

![image](https://github.com/user-attachments/assets/c71355d0-1156-41a2-9223-665553b25a44)

El gráfico de rastreo es el siguiente, puede apreciarse en mayor detalle en este [link](https://ff091263ccc05d1fa4d337159d666c7181e7a29c44f5cbac708dc6e-apidata.googleusercontent.com/download/storage/v1/b/test-lab-c4pmtk1i4y0sm-nu4fwsmd6892c/o/web-build_20241130_zark%2Fredfin-30-en_US-portrait%2Fartifacts%2Foutput%2Fsitemap.png?jk=AXvcXDtzumXx7eqCJbBrPlQzrUtz2UfJvQvwczVyQpo2Ypz5h_WKl3zFWhpTaJ_3H5b7xgC2orBxLWDEcilIU5CX0ZPErxYlbL48yMPRUgrED6T8Zpte8jAyMD_K8T-V5kg-ewBy8cknlW-ZSlpDzGwtkJMf0qRapkgYT_rEBWmGYVzj6qhTPdWPPEtwaYd17zmk_aJOnvbUWaVAgxEbK4LlLQOF3rnJ_-5UK9oPvcGZGT3enK8j5gN3BVLcL4u1P2_A0zvNRej9ZdZado8P5gkb0AhJ5TFwIcxdS_7ymZhSSedU2BA1Unm5p1PBKmeDh7gnmakBZ4_FLo2wZ9sNqcrByihQU1qNUFUif8uRzcP79EGW_gAyjcx0Qx-gRo1wwevY6Y9T4NgFOo5txyykuEQDAzAeZpH13nH7V36SGbXjPZw1s0BNRp0wsueUPJwHaxpPydGjv4NC8YHjNPRXH6Pgupbxr3S600smZdSCuYlhJUT-_GiPHP5Qt3bvBKc_bu-wjXHgnH4pNGrr_ngwqCHdNxDEt0b4oJZI4tEDFSmIyctvHkwSeYAc1Ym3mObtQXprir2LpMdK2QL5MeU9izGcAqLbGbbHL2Gbihtl9f4u45vzqhTEtWdzyPcHfa3PTAZHy59B9sDu9LE6yNJPnPAxj3ULfOf7UgE13gkpBYmBj9jirA7rekR1m7KzihHyf0I2cn1IIRRf_UXAgUh6YbKBnhVQVVHsLpTS4WVIAfdP8k760Ic7eItSHhBqdzF71H06gfbNbjDAzFGO7L1Tdod6PXX8rbmxJ93oTO3O0ulVABr76YAcdt1bii3L91pLLkoK4fzzaw5-PEG-WLxMtDx1j9NH5F7JYVEULm9HbTvZ-XeU7j5NcBybYxVO6y6jAO6OLKdP5RlDpuCJbnnSi4rlp1DnEXiBoBpoXjwkAo4drpEYw0QOHOe40olh4TJEJsy4uJxsK6ryun2FuGHhJBgijOiD2R-oyAC13fU1dtwm7Q2XI-QCSd7fSFz9NyhzVVFBVcqhYCDpQoab4tZvD2FkZzGOzGJ-hMol6QYqgM7Z4-zOoSs3_YoSBnUEsJdtL4z773jJX-PnfHsyhZOx9K-OcDRcgt8Z2WLqFUqdwb2Te_7oTseOr9yQIq3r9hB3eUZVcZ-R1wqnr79p-5-sd7bsIdhWzQqpPmfv2cHIFCbwEmshyXQZZTZbhs6_ye8cAVCpRmneF3e8rfn83uTF1yFPfxGFw97MZVP7sahFZapt5fFaJjVr&isca=1)

![grafico_rastreo](https://github.com/user-attachments/assets/f0522ea4-2d7d-4371-8731-7b7e9167ae3a)


En el siguiente video se observa la ejecución realizada

https://github.com/user-attachments/assets/d479d51f-9aac-4d46-9aec-4d682b9c0514

A continuación se muestra en consumo de CPU y memoria

![image](https://github.com/user-attachments/assets/e68dc022-58d9-4cba-8d1a-1c9607e6dd50)

Respecto al apartado de accesibilidad se identificaron 25 problemas:

![accesibilidad](https://github.com/user-attachments/assets/a5881086-1b64-4fed-bdb3-bdd5c5735c43)

Se agregaron en el [tablero](https://github.com/orgs/MISO-projects/projects/3) los issues asociados a los 4 tipos de problemas encontrados