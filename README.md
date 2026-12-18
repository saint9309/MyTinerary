# MyTinerary · Explorador de viajes

Para quien está planeando un viaje, la primera decisión es la ciudad. MyTinerary permite filtrar destinos a medida que escribís y ver qué itinerarios hay para una ciudad. Es un proyecto de desarrollo full stack de 2020, no un servicio activo de reservas.

## Seguí una búsqueda desde la pantalla hasta la base de datos

1. [Cities.js](frontend/src/pages/Cities.js) pide la lista de ciudades a la API. El campo de búsqueda filtra por el comienzo del nombre sin distinguir mayúsculas. Si la búsqueda no coincide, la pantalla indica que no encontró la ciudad.
2. [Itineraries.js](frontend/src/pages/Itineraries.js) toma el identificador de la ciudad y consulta sus detalles y sus itinerarios por separado.
3. El [controlador de itinerarios](backend/controllers/itinerariesController.js) busca por `cityId` en MongoDB. Si la ciudad existe pero no tiene recorridos, devuelve una lista vacía. La interfaz distingue ese caso de una búsqueda sin ciudad.

## Componentes y límites

| Capa | Tecnología | Punto de entrada |
| --- | --- | --- |
| Interfaz | React, React Router y Materialize | [Rutas de la interfaz](frontend/src/App.js) |
| API | Node.js y Express | [Servidor](backend/server.js) y [rutas](backend/routes/index.js) |
| Datos | MongoDB y Mongoose | [Conexión](backend/config/db.js) y [modelos](backend/models/) |

El cliente espera una API local en el puerto `4000`. El servidor lee `MONGODB_URI` desde el entorno y necesita datos de prueba para mostrar recorridos. El repositorio no incluye una base lista para usar. Las dependencias corresponden al proyecto original; antes de desplegarlo habría que revisar versiones y preparar datos de ejemplo.
