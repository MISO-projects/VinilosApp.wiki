Hicimos un análisis de perfilamiento de rendimiento en dispositivos Samsung (S23, A55 y A51) el cual nos permitió identificar patrones de uso de memoria y CPU, así como detectar posibles fugas de memoria en componentes clave de la aplicación. Realizar esto es crucial para garantizar un rendimiento óptimo, minimizar problemas en dispositivos con diferentes capacidades y ofrecer una experiencia de usuario uniforme. En esta evaluación, observamos el comportamiento de recursos como el RecyclerView y su interacción con fragmentos, detectándose áreas de mejora y aplicándose soluciones específicas.

## Samsung S23

### Perfil de CPU y Memoria

![image](https://github.com/user-attachments/assets/947c872a-ec6e-4633-be33-8fa1c4170bcc)

* Se observa un uso constante bajo de CPU, lo cual es un buen indicador de procesos optimizados de memoria
* La aplicación parece mantener un consumo de aproximadamente 256 MB durante el perfilado. Esto es razonable para nuestra app ya que manejan recursos gráficos y algunos procesos en paralelo.

### Heap Dump

![image](https://github.com/user-attachments/assets/323f7b8e-61a5-4edf-bf74-16f1cf294d2e)

Retained Size del RecyclerView:

* El RecyclerView asociado al AlbumFragment tiene un retained size de 1,499,461 bytes (aproximadamente 1.5 MB). Esto nos llevó a pensar que el RecyclerView estaba reteniendo una cantidad significativa de memoria, ocasionando fugas de memoria (memory leaks).

Shallow Size del RecyclerView:

* El Shallow Size es solo de 1,238 bytes, lo que confirma que la mayor parte de la memoria retenida proviene de referencias externas mantenidas por el RecyclerView.

AlbumFragment:

* El fragmento tiene un Retained Size de 6,524 bytes, que no es particularmente alto, pero podría estar ocasionando la fuga de memoria en el RecyclerView.

### Acciones realizadas

Para solucionar los problemas procedimos a limpiar el adaptador del RecyclerView:

En el método onDestroyView() del AlbumFragment, nos aseguramos de limpiar el adaptador del RecyclerView:

``` kotlin
override fun onDestroyView() {
    super.onDestroyView()
    recyclerView.adapter = null
}
``` 

## Samsung A55 

![image](https://github.com/user-attachments/assets/cb4f1435-b425-4137-aa2d-1dee7e5a5895)

Observamos un incremento constante en el uso de memoria de aproximadamente 90 MB a más de 100 MB. La mayor parte del uso de memoria vimos que estaba en la categoría "Otros" (57.8 MB). Esto podría estar relacionado con objetosno están liberándose.

### Leaks identificados :

![image](https://github.com/user-attachments/assets/e6dfbcca-5a2e-4921-8ceb-e57d2e842b7c)

* Liderando la lista encontramos a EmojiCompat. Investigando encontramos que depende de otra librería compat, dentro de las soluciones que podríamos implementar, esta su exclusión, pero su impacto no es muy grande.



### Otros hallazgos:

* La actividad ui.MainActivity parece ser la principal consumidora de recursos durante el perfilamiento. Y esto hace sentido ya que lleva la carga principal de la app.
* El uso de RecyclerView y componentes como MaterialCardView, ConstraintLayout, y AppBarLayout está presente, pero no parece desproporcionado en cuanto a su tamaño de memoria.


##  Samsung A51

![Screenshot 2024-11-17 at 8 35 13 PM](https://github.com/user-attachments/assets/d410adc7-7e53-4458-bc03-d5c8ba587640)

* Se observa un uso constante bajo de CPU, lo cual es un buen indicador de procesos optimizados de memoria

![Screenshot 2024-11-17 at 8 34 57 PM](https://github.com/user-attachments/assets/6b54ea9a-868c-41b5-b8cc-1192888b8231)

* La aplicación parece mantener un consumo de aproximadamente 131 MB durante el perfilado. Esto es razonable para nuestra app ya que manejan recursos gráficos y algunos procesos en paralelo.

![Screenshot 2024-11-17 at 8 34 46 PM](https://github.com/user-attachments/assets/8b113d69-cd68-4310-87f5-55e63e1fb72f)

CollectorFragment:

* El fragmento esta ocasionando una fuga de memoria en el RecyclerView.


### Acciones realizadas

Para solucionar los problemas procedimos a limpiar el adaptador del RecyclerView:

En el método onDestroyView() del CollectorFragment, nos aseguramos de limpiar el adaptador del RecyclerView:

``` kotlin
override fun onDestroyView() {
    super.onDestroyView()
    recyclerView.adapter = null
}
``` 


