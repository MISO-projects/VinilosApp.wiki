## Estrategia de pruebas

[Estrategia Pruebas.pdf](https://github.com/user-attachments/files/17792500/Estrategia.Pruebas.pdf)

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
| PE-E01 | 14/11/2024 | Manuel Bejarano | Navegar a la lista de coleccionistas | Funcional | Positivo | Navegar desde el home al dar clic en la opción 'Coleccionistas' a la lista de coleccionistas | [Lista de coleccionistas](https://github.com/user-attachments/assets/43a745b8-bbc3-474f-8dea-3487f2a4a1f7)
| PE-E02 | 17/11/2024 | Sebastián Vargas | Navegar a la lista de artistas | Funcional | Positivo | Navegar desde el home al dar clic en la opción 'Artistas' a la lista de artistas | [Lista de artistas](https://github.com/user-attachments/assets/174ec3d4-f38e-4024-8603-b661ecf653d9)
| PE-E03 | 17/11/2024 | Sebastián Vargas | Validar el contenido de un artista | Funcional | Positivo | Navegar desde el home a un artista, luego regresar y verificar el artista desde la lista de artistas. Finalmente, revisar el regreso al home. | [Validar el contenido de un artista](https://github.com/user-attachments/assets/394ee44c-37bd-4177-a713-2a4b8b11e286)