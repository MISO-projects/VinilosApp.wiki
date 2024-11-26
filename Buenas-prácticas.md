# Buenas prácticas usadas para mejorar el consumo de memoria, evitar ANRs y mejorar la accesibilidad del proyecto

## Mejorar el consumo de memoria

En el proyecto, estamos utilizando las siguientes buenas prácticas para mejorar el consumo de memoria:  

* Uso de LiveData y ViewModel: En el archivo `app/src/main/java/com/miso/vinilosapp/ui/viewmodels/SongViewModel.kt`, estamos utilizando **LiveData** y **ViewModel** para manejar datos y ciclos de vida de las actividades y fragmentos, evitando fugas de memoria.
**Ejemplo:** 
``` kotlin
private val _songs = MutableLiveData<List<Song>>() val songs: LiveData<List<Song>> get() = _songs 
```

* Liberación de recursos:  Nos aseguramos de liberar recursos no utilizados en los métodos onDestroy o onCleared.

**Ejemplo:** 
``` kotlin
override fun onCleared() { super.onCleared() } 
```
* Evitar referencias fuertes:  Utilizamos WeakReference para evitar fugas de memoria en caso de mantener referencias a contextos o vistas.

**Ejemplo:** 
``` kotlin
private var contextRef: WeakReference<Context>? = null 
```
* Optimización de imágenes: Utilizamos bibliotecas como Glide o Picasso para cargar y manejar imágenes eficientemente.

**Ejemplo:** 
``` kotlin
Glide.with(context) .load(imageUrl) .into(imageView) 
```

## Evitar ANRs (Application Not Responding)

En el proyecto, estamos utilizando las siguientes buenas prácticas para evitar ANRs (Application Not Responding):  
Operaciones en segundo plano:  

* En el archivo `app/src/main/java/com/miso/vinilosapp/ui/viewmodels/SongViewModel.kt`, estamos realizando operaciones intensivas en segundo plano utilizando viewModelScope y launch para ejecutar coroutines.
**Ejemplo:** 
``` kotlin
init { viewModelScope.launch { songRepository.getSongsByAlbumId(albumId) .collect { songList -> _songs.postValue(songList) } } } fun refreshDataFromRepository() { viewModelScope.launch { try { songRepository.getSongsByAlbumId(albumId) .collect { songList -> _songs.postValue(songList) } } catch (e: Exception) { _eventNetworkError.postValue(true) } } } 
```

* Uso de viewModelScope:  
Utilizamos viewModelScope para lanzar coroutines en ViewModel, asegurando que las operaciones se cancelen cuando el ViewModel se destruya.
**Ejemplo:** 
``` kotlin
viewModelScope.launch { 
 songRepository.getSongsByAlbumId(albumId) .collect { 
  songList -> _songs.postValue(songList) 
 } 
} 
```

* Evitar operaciones largas en el hilo principal:
No realizamos operaciones de red, acceso a base de datos o procesamiento intensivo en el hilo principal, como se muestra en los ejemplos anteriores donde las operaciones se realizan dentro de coroutines.

## Mejorar la accesibilidad

En el proyecto, estamos utilizando las siguientes buenas prácticas para mejorar la accesibilidad:  

* Etiquetas de contenido:  En el archivo `app/src/main/res/layout/activity_main.xml`, estamos proporcionando descripciones de contenido (contentDescription) para elementos interactivos como botones e imágenes.
**Ejemplo:** 
``` xml
<ImageView android:id="@+id/imageView" android:layout_width="wrap_content" android:layout_height="wrap_content" android:contentDescription="@string/image_description" /> 
```

* Compatibilidad con lectores de pantalla:  
Nos aseguramos de que la aplicación sea compatible con lectores de pantalla como TalkBack, proporcionando descripciones de contenido y utilizando elementos accesibles en los archivos de diseño XML.

* Contraste de colores:  
Utilizamos combinaciones de colores con buen contraste para mejorar la legibilidad en los archivos de diseño XML.
**Ejemplo:** 
``` xml 
<TextView android:id="@+id/textView" android:layout_width="wrap_content" android:layout_height="wrap_content" android:textColor="@color/high_contrast_color" /> 
```

* Tamaño de texto:  
Permitimos que el tamaño del texto se ajuste según las preferencias del usuario en los archivos de diseño XML.
**Ejemplo:** 
``` xml 
<TextView android:id="@+id/textView" android:layout_width="wrap_content" android:layout_height="wrap_content" android:textSize="16sp" /> 
```
* Navegación accesible:
Nos aseguramos de que la navegación sea accesible mediante teclado y gestos, utilizando elementos de navegación accesibles en los archivos de diseño XML.