# Pruebas aleatorias
Se diseña un test de pruebas aleatorias que se encarga de realizar taps sobre la aplicación. Este se diseña tal que cuando encuentre algun error en la aplicación tenga la posibilidad de tomar un Screenshot de la aplicación y lanzar un log para su respectiva revisión.


## Ejecución de la prueba

### Prueba 1
Se realiza la ejecución de la prueba aleatoria con un total de **1000 interacciones** de las cuales se puede destacar lo siguiente:

* **Cantidad de acciones:** 1000 acciones  
* **Errores reportados:** 128 reportes  

Al hacer el análisis de los errores encontrados el 100% de reportes fueron falsos positivos correspondientes al error `(711:) Error tapping (710, 61) on screen: java.lang.IllegalArgumentException: Targeted input event injection from pid 11238 was not directed at a window owned by uid 10315.`.
Este error se debe a que el tap que se está haciendo está por fuera de la aplicación, por ejemplo la barra de notificaciones. 

Podemos apreciar que para estos escenarios los logs son prácticamente iguales y además los screenshots son del siguiente tipo:

<img src="https://github.com/user-attachments/assets/35178cd2-ab38-47b6-920a-cc3f10c8676d" alt="error_tap_494" width="300">   
  
<img src="https://github.com/user-attachments/assets/6738728f-38b5-4959-a145-9bbbfdadfa01" alt="error_tap_884" width="300">   
  
<img src="https://github.com/user-attachments/assets/d5409fd9-1d51-4a4e-92da-7f290730b027" alt="error_tap_950" width="300">   
  
El resultado final de la prueba nos dejó diferentes screenshots de falsos positivos.
![image](https://github.com/user-attachments/assets/9dab0bc3-78fb-4e8f-a4cb-44456ce5c5cc)

Estos no nos dan mucho valor.

### Prueba 2
Se hace una segunda prueba ignorando el error anteriormente conocido por dar tap fuera de la aplicación, obteniendo la siguiente información:

* **Cantidad de acciones:** 1000 acciones  
* **Errores reportados:** 0 reportes  

El resultado de la prueba fue exitoso y tardo un total de 6 minutos y 36 segundos.  
  
![image](https://github.com/user-attachments/assets/8693dead-db14-496f-9d2e-6ded9831946e)  

El resultado de la carpeta fue vacío si omitíamos los errores de la prueba 1.  
  
![screenshots_device](https://github.com/user-attachments/assets/33423a6f-1488-45a4-aca7-d913fb8469e0)  

### Conclusión
El resultado de la prueba 1 tiene muchos falsos positivos, pero en la prueba 2 tenemos un total de 0 reportes. Esto nos quiere decir que la aplicación en estas dos ejecuciones no obtuvo ningún tipo de Crash y en su recorrido logro pasar por diferentes pantallas de la aplicación.

Por ende podemos decir que la prueba fue exitosa después de descartar los reportes de la prueba 1. Sin embargo, esto nos muestra la oportunidad de mejora para mitigar aún más estos escenarios. Otro punto a trabajar para otra iteración sería el incremento de acciones para la aplicación, como por ejemplo los scrolls horizontales y verticales.


## Implementación de la prueba
Podemos encontrar el test unitario en la siguiente ruta.

> **VinilosApp/app/src**
>> **androidTest**
>>> **java**
>>>> **com/miso/vinilosapp**
>>>>> **monkeyTesting**
>>>>>> **MonkeyTest.kt**

### Codigo fuente
La idea central del codigo consiste en generar un número aleatorio, el cual determinara la acción a realizar. En esta primera versión se contempla el tap en una parte aleatoria de la pantalla (95%) y la acción de regresar de la vista (5%). Esta segunda acción es omitida si la prueba está siendo ejecutada en la vista inicial, así no salirse de la app.   

![image](https://github.com/user-attachments/assets/55ca3651-542b-423e-ac1c-87a6009b11ca)

### Captura del error
El test cuando encuentra un error lanza un log de tipo Error y toma un screenshot de la vista para ser analizado.

Los screnshots son almacenados en la memoria interna del dispositivo sobre la siguiente ruta.
> /
>> sdcard
>>> Pictures
>>>> screenshots

Un ejemplo del screenshot es el siguiente.  

<img src="https://github.com/user-attachments/assets/f1d0bd5f-f970-458a-b671-dad01b8a8b9a" width="300">
  

Un ejemplo del log lanzado al momento del error es el siguiente.
```
...
2024-11-29 23:29:55.335 11238-11269 MonkeyTest              com.miso.vinilosapp                  E  (101:) Error tapping (634, 4) on screen: java.lang.IllegalArgumentException: Targeted input event injection from pid 11238 was not directed at a window owned by uid 10315.
2024-11-29 23:29:55.336 11238-11269 UiDevice                com.miso.vinilosapp                  D  Taking screenshot (scale=1.000000, quality=90) and storing at /sdcard/Pictures/screenshots/error_tap_101.png.
2024-11-29 23:29:55.530 11238-11269 MonkeyTest              com.miso.vinilosapp                  D  Screenshot captured: /sdcard/Pictures/screenshots/error_tap_101.png
2024-11-29 23:29:55.530 11238-11269 System.err              com.miso.vinilosapp                  W  java.lang.IllegalArgumentException: Targeted input event injection from pid 11238 was not directed at a window owned by uid 10315.
2024-11-29 23:29:55.530 11238-11269 System.err              com.miso.vinilosapp                  W  	at android.os.Parcel.createExceptionOrNull(Parcel.java:3246)
2024-11-29 23:29:55.530 11238-11269 System.err              com.miso.vinilosapp                  W  	at android.os.Parcel.createException(Parcel.java:3226)  
...
```

## Demostración de la interacción de la prueba
El siguiente video es un ejemplo de como se ejecuta la prueba.  

https://github.com/user-attachments/assets/ea242d3e-faa6-482f-a8e0-be9f47e226ad




