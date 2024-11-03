**Aplicación bajo pruebas (APB)**:  VinilosApp 

**Versión/Hash commit**: 1.0

**Ambiente de pruebas**:

| Tester           | Dispositivo | SO      | Versión SO | Viewport  |
| ---------------- | ----------- | ------- | ---------- | --------- |
| Alejandro Peña   | Pixel 3a    | Android | 14         | 2220x1080 |
| Manuel Bejarano  | Pixel 3a    | Android | 14         | 2220x1080 |
| Romel Palomino   | Pixel 3a    | Android | 14         | 2220x1080 |
| Sebastián Vargas | Pixel 8    | Android | 15          | 1080x2400 |

# Escenarios de pruebas ejecutados								


| Identificador | Fecha      | Autor/Tester   | Funcionalidad                          | Requerimiento  <br>(Func., No func.) | Tipo de escenario  <br>(Positivo, Negativo, Mix) | Nombre del escenario                                                                                                                             | Enlace a video de la prueba                                                             | Errores encontrados  <br> (Id de las incidencias) |
| ------------- | ---------- | -------------- | -------------------------------------- | ------------------------------------ | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------- |
| PE-E01 | 29/10/2024 | Romel Palomino | Visualizar sección de álbumes en home | Funcional | Positivo | Visualizar en el home una sección de desplazamiento horizontal con los álbumes disponibles, con su respectivo cover, título y sello discográfico | [Home](https://github.com/user-attachments/assets/5ad451f8-8bfd-4e07-acd4-4b44cd49537a) |   | 
| PE-E02 | 31/10/2024 | Alejandro Peña | Navegar a lista de álbumes disponibles | Funcional | Positivo | Navegar desde el home al dar clic en la opción álbumes a la lista de álbumes | [Lista de álbumes](https://github.com/user-attachments/assets/28bcda8a-ac5c-4fee-a2bc-63b21ad17531)| |
| PE-E03 | 01/11/2024 | Manuel Bejarano | Navegar al detalle de un álbum | Funcional | Positivo | Navegar desde el home al dar clic en la opción álbumes a la lista de álbumes, dar clic sobre el primer álbum y ver sus detalles | [Detalle de un álbum](https://github.com/user-attachments/assets/0bb8159b-7a4d-458c-8844-2ad5448d46d6) | |
| PE-E04 | 03/11/2024 | Sebastian Vargas| Visualizar las canciones de un álbum| Funcional | Positivo | Navegar al detalle de un álbum que tenga canciones para visualizar las mismas, posteriormente visualizar uno que no para apreciar que no aparezcan y se veo bien visualmente| [Visualizar canciones de los álbumes](https://github.com/user-attachments/assets/b08b18c9-4c55-41eb-9ad1-61a40e5507e3) | |
