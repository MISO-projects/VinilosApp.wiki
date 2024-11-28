## Estrategia de pruebas
[Estrategia Pruebas.pdf](https://github.com/user-attachments/files/17882182/Estrategia.Pruebas.pdf)

## Inventario de pruebas
**Aplicación bajo pruebas (APB)**:  VinilosApp 

**Versión/Hash commit**: 1.0

**Ambiente de pruebas**:

| Tester           | Dispositivo | SO      | Versión SO | Viewport  |
| ---------------- | ----------- | ------- | ---------- | --------- |
| Alejandro Peña   | Pixel 3a    | Android | 14         | 2220x1080 |
| Manuel Bejarano  | Pixel 9 Pro XL | Android | 14      | 2992x1344 |
| Romel Palomino   | Pixel 3a    | Android | 14         | 2220x1080 |
| Sebastián Vargas | Pixel 8    | Android | 15          | 1080x2400 |

# Escenarios de pruebas ejecutados								


| Identificador | Fecha      | Autor/Tester   | Funcionalidad                          | Requerimiento  <br>(Func., No func.) | Tipo de escenario  <br>(Positivo, Negativo, Mix) | Nombre del escenario                                                                                                                             | Enlace a video de la prueba                                                             | Errores encontrados  <br> (Id de las incidencias) |
| ------------- | ---------- | -------------- | -------------------------------------- | ------------------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------- |
| PE-E01 | 28/11/2024 | Sebastián Vargas | Navegar al detalle de un coleccionista | Funcional | Positivo | Navegar desde el home a la lista de coleccionistas y posteriormente al detalle de un coleccionista | [Navegar al detalle de un coleccionista](https://github.com/user-attachments/assets/7c88001f-3087-48f5-92b6-57b8cb686266)
| PE-E02 | 28/11/2024 | Sebastián Vargas | Navegar al detalle de un coleccionista y posteriormente navegar al detalle de un álbum que tenga este coleccionista | Funcional | Positivo | Navegar desde el home a un artista, luego regresar y verificar el artista desde la lista de artistas. Finalmente, revisar el regreso al home. | [Navegar al detalle de un coleccionista y posteriormente navegar al detalle de un álbum que tenga este coleccionista](https://github.com/user-attachments/assets/bf2251ac-d2ea-41c3-bdbd-d5c35ec9f1e0)
