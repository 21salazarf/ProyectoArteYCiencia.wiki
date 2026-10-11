# Revisión R5 front: `Artistas`.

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

---

## Convenciones

| Criterio | Ejemplo | Comentario |
|---|---|---|
| **Estructura de las fuentes.** Cada componente vive en su propia carpeta dentro de `src/app/`. | `src/app/artist-list/`, `src/app/artist-detail/`, `src/app/artist-create/` | Cumple: cada componente de Artista, Presentacion y RequerimientoTecnico tiene su propia carpeta dentro de `artistasFront/src/app/`. |
| **Modelo TS.** `<entidad>.model.ts` en `src/app/`, con la interfaz `<Entidad>`. | `src/app/artista.model.ts`, `interface Artista` | No cumple: Presentacion cumple con `src/app/presentacion.model.ts` e `interface Presentacion`. Artista: el archivo se llama `artist.model.ts` pero la interfaz es `Artista`; deben coincidir (`artista.model.ts`). RequerimientoTecnico: no tiene archivo propio, su interfaz `RequerimientoTecnico` está dentro de `artist.model.ts`. |
| **Componente listar.** Carpeta `<nombre>-list/`, clase `<Nombre>ListComponent`, selector `app-<nombre>-list`. | `artist-list/`, `ArtistListComponent`, `app-artist-list` | No cumple: Artista cumple con `artist-list/`, `ArtistListComponent` y `app-artist-list`, y Presentacion con `presentacion-list/`, `PresentacionListComponent` y `app-presentacion-list`. RequerimientoTecnico no tiene componente de lista. |
| **Componente detalle.** Carpeta `<nombre>-detail/`, clase `<Nombre>DetailComponent`, selector `app-<nombre>-detail`. | `artist-detail/`, `ArtistDetailComponent`, `app-artist-detail` | No cumple: Presentacion cumple con `presentacion-detail/`, `PresentacionDetailComponent` y `app-presentacion-detail`, y RequerimientoTecnico con `requerimiento-detail/`, `RequerimientoDetailComponent` y `app-requerimiento-detail`. Artista: la clase `ArtistaDetailComponent` y el selector `app-artista-detail` están bien, pero la carpeta se llama `artista-detail.component/`; debe ser `artista-detail/`. |
| **Componente crear.** Carpeta `<nombre>-create/`, clase `<Nombre>CreateComponent`, selector `app-<nombre>-create`, con formulario reactivo y `httpClient.post`. | `artist-create/`, `ArtistCreateComponent`, `app-artist-create` | No cumple: las clases `ArtistCreateComponent`, `PresentacionCreateComponent` y `RequerimientoCreateComponent` y los selectores `app-artist-create`, `app-presentacion-create` y `app-requerimiento-create` están bien. Los formularios son reactivos, tienen validaciones, usan `getRawValue()` y llaman a sus servicios, que hacen el POST con `HttpClient`. Pero las tres carpetas llevan el sufijo `.component`: `artist-create.component/`, `presentacion-create.component/` y `requerimiento-create.component/`; deben ser `artist-create/`, `presentacion-create/` y `requerimiento-create/`. |
| **Servicio.** `<entidad>.service.ts` en `src/app/`, clase `<Entidad>Service`, `@Injectable({ providedIn: 'root' })`, con `httpResource` para lectura y el signal `seleccionado`. | `src/app/artista.service.ts`, `ArtistaService` | No cumple: los tres servicios (`artista.service.ts`, `presentacion.service.ts` y `requerimiento.service.ts`) están en `src/app/` con `@Injectable({ providedIn: 'root' })`. Artista: `ArtistaService` usa `httpResource`, pero el signal se llama `selected`, no `seleccionado`; además concentra el `httpResource` de presentaciones y los signals `selectedPresentation` y `selectedRequirement`. Presentacion y RequerimientoTecnico: `PresentacionService` y `RequerimientoService` solo tienen el método `create()`; no tienen `httpResource` ni el signal `seleccionado`. |
| **Environments.** Carpeta `src/environments/` con `environment.ts` (producción, apunta a la VM del grupo) y `environment.development.ts` (desarrollo, apunta a `localhost`). | `environment.ts` con la URL de la VM, `environment.development.ts` con `http://localhost:8080` | No cumple: existe la carpeta `src/environments/` con ambos archivos, pero los dos apuntan a la VM (`http://172.23.66.158:8080`). `environment.development.ts` debe tener `production: false` y las URL de las tres entidades con base `http://localhost:8080`. `environment.ts` debe mantener `production: true` y la URL de la VM. |

## Validación funcional

| Criterio | Ejemplo | Comentario |
|---|---|---|
| **El front arranca.** `ng serve` arranca sin errores. | La consola muestra `Local: http://localhost:4200/` | Cumple: `ng serve` arrancó sin errores y la aplicación abrió en `http://localhost:4200/`. |
| **El front funciona con el back del propietario.** Con el back del propietario corriendo en local, la aplicación muestra lista, detalle y formulario de crear de las 3 entidades. | Recorrer las 3 entidades en `http://localhost:4200` | No cumple completamente: con el back del propietario corriendo en local, el front muestra "No se pudo cargar el catálogo de artistas", porque `environment.development.ts` apunta a la VM. Cambiando temporalmente las URL de desarrollo a `http://localhost:8080` se muestran los 3 artistas y las 6 presentaciones. Al seleccionar un artista se ven sus requerimientos y sus presentaciones, y al hacer clic en ellos se abren sus detalles; el detalle de la presentación también se abre desde el listado de presentaciones. Se probaron los formularios de las tres entidades: el botón de crear está deshabilitado mientras falten campos, al enviar muestran el mensaje de éxito y se reinician, y la consola del back imprime los tres POST. RequerimientoTecnico no tiene lista propia: sus registros solo se ven dentro del detalle del artista. |

---

## Cierre del propietario

Antes de crear la rama de integración, el propietario vuelve a verificar su módulo, **incluso si no tuvo revisor**.

Correcciones hechas por Edy Lane Martinez (propietario del módulo)

- [ ] Corregí todo lo que quedó en los comentarios.
- [ ] Volví a correr `ng serve` y el front funciona con las 3 entidades.
- [ ] Fecha de la verificación final: