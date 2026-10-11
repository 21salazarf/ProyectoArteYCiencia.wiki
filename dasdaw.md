# Revisión R5 back: `Artistas`.

| Dato | Valor |
|---|---|
| **Propietario del módulo** | Edy Lane Martinez |
| **Nombre del módulo** | Artistas |
| **Entidad 1** | Artista |
| **Entidad 2** | Presentacion |
| **Entidad 3** | RequerimientoTecnico |

| Dato | Valor |
|---|---|
| **Revisor** | Fabio Salazar |

Revisión hecha sobre el commit `18e08f7` ("Entrega relese 4") de la rama `main`.

---

## Convenciones

| Criterio | Ejemplo | Comentario |
|---|---|---|
| **Paquete y carpeta.** Las clases del módulo están en el paquete `co.edu.uniandes.<nombreproyecto>.<nombremodulo>`, con el `nombreproyecto` acordado en grupo (igual para todos). La carpeta coincide con el paquete. | `co.edu.uniandes.musical.artistas`, en `src/main/java/co/edu/uniandes/musical/artistas/` | Cumple: las clases de Artista, Presentacion y RequerimientoTecnico están en el paquete `co.edu.uniandes.festival.artistas` (con los subpaquetes `config`, `controller`, `dto` y `repository`), y la carpeta coincide: `artistasBack/src/main/java/co/edu/uniandes/festival/artistas/`. |
| **DTO.** Un archivo por entidad, llamado `<Entidad>DTO.java`. | `ArtistaDTO.java`, `AlbumDTO.java`, `CancionDTO.java` | Cumple: existen `ArtistaDTO.java`, `PresentacionDTO.java` y `RequerimientoTecnicoDTO.java` en `dto/`, uno por entidad. |
| **Controller.** `<Entidad>Controller.java`, anotado `@RestController`. | `ArtistaController.java` | Cumple: existen `ArtistaController.java`, `PresentacionController.java` y `RequerimientoTecnicoController.java` en `controller/`, los tres anotados con `@RestController`. |
| **Endpoint de lectura.** `GET /<entidades>`, en un método llamado `findAll()`. | `GET /artistas` | Cumple con una observación: existen `GET /artistas`, `GET /presentaciones` y `GET /requerimientosTecnicos`, y responden `200` con 3, 6 y 3 elementos. Los métodos del controller se llaman `listaArtistas()`, `listarPresentaciones()` y `listarRequerimientosTecnicos()`, y llaman a `findAll()` de su repository; el método del controller no se llama `findAll()`. |
| **Endpoint de creación.** `POST /<entidades>`, en un método `crear<Entidad>(@RequestBody <Entidad>DTO)`. Responde `201`, imprime el body en consola y no persiste. | `POST /artistas` en `crearArtista(...)` | Cumple: existen `POST /artistas`, `POST /presentaciones` y `POST /requerimientosTecnicos` en `crearArtista`, `crearPresentacion` y `crearRequerimientoTecnico`, con `@RequestBody` y `@ResponseStatus(HttpStatus.CREATED)`. Responden `201`, imprimen el body en consola con `log.info` y no persisten: después del POST, `GET /artistas` sigue devolviendo 3 artistas. |
| **Repository (contrato).** Interfaz `<Entidad>Repository.java`. | `ArtistaRepository.java` | Cumple: existen las interfaces `ArtistaRepository.java`, `PresentacionRepository.java` y `RequerimientoTecnicoRepository.java`, cada una con `findAll()`. |
| **Repository (fake).** `InMemory<Entidad>Repository.java`, anotado `@Repository`, que carga un JSON a objetos Java con `ObjectMapper`. | `InMemoryArtistaRepository.java` | Cumple: existen `InMemoryArtistaRepository.java`, `InMemoryPresentacionRepository.java` e `InMemoryRequerimientoTecnicoRepository.java`, anotados con `@Repository`, y cargan los datos con `ObjectMapper`. `InMemoryRequerimientoTecnicoRepository` saca los requerimientos de los artistas de `artistas.json`. |
| **Datos de ejemplo.** El JSON que carga el repository fake está en `src/main/resources/`. | `src/main/resources/datos.json` | Cumple: `artistas.json` y `presentaciones.json` están en `artistasBack/src/main/resources/`. Observación: `datos.json` también está ahí, pero ningún repository lo usa. |
| **Colecciones Postman.** Una por entidad, en la carpeta `collections/`, con el nombre `<Entidad>.postman_collection.json`. | `collections/Artista.postman_collection.json` | No cumple: en `collections/` están `Artista.postman_collection.json` y `RequerimientoTecnico.postman_collection.json`, pero la de Presentacion se llama `Presentacione.postman_collection.json`; debe ser `Presentacion.postman_collection.json`. Además, `RequerimientoTecnico.postman_collection.json` solo tiene el `GET`; le falta el `POST /requerimientosTecnicos` (hoy hay 5 requests y el mínimo es 6). |
| **Environment de Postman.** Un único archivo para todo el módulo (no uno por entidad), con la variable `baseUrl` (con U mayúscula: las Collections también usan `{{baseUrl}}`, y el pipeline la define con ese nombre exacto). | `collections/environment.postman_environment.json` | Cumple: existe un único `collections/environment.postman_environment.json`, compartido por las tres colecciones, con la variable `baseUrl`. |
| **Valor de `baseUrl`.** El `Current value` es la URL local, no la de una VM. | `http://localhost:8080` | No cumple: en `collections/environment.postman_environment.json` la variable `baseUrl` está vacía (`"value": ""`). Al correr las colecciones con Newman, las 5 requests fallan con `Invalid URI "http:///artistas"`. Debe ser `http://localhost:8080`. |

## Validación funcional

| Criterio | Ejemplo | Comentario |
|---|---|---|
| **El back despliega.** `./mvnw spring-boot:run` arranca sin errores. | La consola termina con un mensaje `Started ...Application` | Cumple: el back arrancó sin errores en el puerto 8080 y mostró `Started ArtistasApplication`. |
| **El front del propietario funciona con este back.** Con el back corriendo, el front del propietario muestra lista, detalle y formulario de crear de las 3 entidades. | Abrir `http://localhost:4200` y recorrer las 3 entidades | No cumple completamente: con el back corriendo en local, el front muestra "No se pudo cargar el catálogo de artistas", porque sus URL de desarrollo apuntan a la VM (`http://172.23.66.158:8080`). Cambiando temporalmente esas URL a `http://localhost:8080` se muestran los 3 artistas y las 6 presentaciones; el detalle del artista muestra sus requerimientos y presentaciones, y se abren el detalle del requerimiento y el de la presentación. Los tres formularios crean y la consola del back imprime los tres POST. RequerimientoTecnico no tiene lista propia: sus registros solo se ven dentro del detalle del artista. |

---

## Cierre del propietario

Antes de crear la rama de integración, el propietario vuelve a verificar su módulo, **incluso si no tuvo revisor**.

Correcciones hechas por Edy Lane Martinez (propietario del módulo)

- [ ] Corregí todo lo que quedó en los comentarios.
- [ ] Corrí mis Collections con Newman: todas en verde, mínimo 6 requests (un `GET` y un `POST` por entidad).
- [ ] Volví a correr `./mvnw spring-boot:run` y el back despliega sin errores.
- [ ] Fecha de la verificación final: