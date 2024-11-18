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

Acciones recomendadas para solucionar los problemas
Limpiar el adaptador del RecyclerView:

En el método onDestroyView() del AlbumFragment, asegúrate de limpiar el adaptador del RecyclerView:

``` kotlin
override fun onDestroyView() {
    super.onDestroyView()
    recyclerView.adapter = null
}
``` 


