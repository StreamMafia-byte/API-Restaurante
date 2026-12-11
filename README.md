# RESTOPED - API de pedidos de restaurante

API REST (Node.js, Express 5 y MySQL 8) para gestionar un restaurante: categorías del menú, meseros, platillos, pedidos con varios platillos y reportes. Incluye inicio de sesión con JWT, roles (admin y operador) y una transacción que registra el pedido y todos sus detalles o no registra nada.

## Requisitos
- Node.js 18 o superior
- MySQL 8
- Postman (para las pruebas)

## Cómo ejecutarlo
1. Instalar las librerías: `npm install`
2. Crear el archivo `.env`: copiar `.env.example` como `.env` (en PowerShell: `Copy-Item .env.example .env`) y poner tu contraseña de MySQL en `DB_PASSWORD`.
3. Crear la base de datos vacía: en MySQL ejecutar `source RUTA/database/restoped.sql` (borra y vuelve a crear la base `restoped`).
4. Cargar los datos de prueba: `npm run semilla`
5. Encender el servidor: `npm start`
6. Comprobar: http://localhost:3000/api/salud debe responder `{"estado":"ok","base_de_datos":"ok"}`
7. Abrir la interfaz web: http://localhost:3000 (pantalla de login)

Usuarios de prueba (los crea `npm run semilla`):

| Rol | Correo | Clave |
|---|---|---|
| admin | admin@restoped.hn | Admin2026! |
| operador | operador@restoped.hn | Operador2026! |

Para empezar de cero: ejecutar otra vez `database/restoped.sql` y luego `npm run semilla`.

## Interfaz web
La API incluye una pantalla (carpeta `public/`, HTML + CSS + JavaScript sin librerías) que se abre en http://localhost:3000. No toca la base de datos: llama a la API con `fetch` igual que Postman.

- **Login:** correo y contraseña; los botones "Administrador" y "Operador" rellenan las cuentas de prueba. Si falla, muestra el error de la API (400 o 401).
- **Inicio:** cifras del restaurante, estado del servidor y el token JWT decodificado con su cuenta regresiva.
- **Pedidos:** lista con filtros; al abrir uno se ve el detalle y se avanza su estado (pendiente → preparando → listo → entregado, o cancelado).
- **Nuevo pedido:** se arma con varios platillos y un mesero; el servidor calcula el total dentro de una transacción.
- **Platillos, Categorías y Meseros:** buscar, filtrar, paginar, crear, editar y eliminar. El operador no ve los botones que la API le prohibiría.
- **Reportes:** pedidos pendientes (cualquier usuario) y los 5 platillos más vendidos (solo admin).
- **Usuarios** (solo admin): registra usuarios nuevos, siempre como operador.
- **Peticiones a la API** (barra inferior): lista cada petición HTTP que hizo la pantalla, con lo enviado (la contraseña se oculta) y lo recibido. Sirve para explicar el funcionamiento.

## Cómo se usa
1. `POST /api/auth/login` con `{ "correo": "...", "clave": "..." }` devuelve un `token`.
2. En las demás peticiones se envía el encabezado `Authorization: Bearer <token>`. El token dura 2 horas.

## Endpoints

| Método | Ruta | Acceso | Función |
|---|---|---|---|
| GET | /api/salud | Público | Comprobar API y base de datos |
| POST | /api/auth/login | Público | Iniciar sesión |
| POST | /api/auth/registro | Admin | Registrar un usuario (siempre queda como operador) |
| GET | /api/auth/perfil | Autenticado | Consultar el perfil |
| GET | /api/categorias-menu | Autenticado | Listar categorías (buscar, paginación, orden) |
| GET | /api/categorias-menu/:id | Autenticado | Consultar una categoría |
| POST | /api/categorias-menu | Admin | Crear categoría |
| PUT | /api/categorias-menu/:id | Admin | Modificar categoría |
| DELETE | /api/categorias-menu/:id | Admin | Eliminar categoría (no si tiene platillos) |
| GET | /api/meseros | Autenticado | Listar meseros (buscar por nombre o identificación, paginación, orden) |
| GET | /api/meseros/:id | Autenticado | Consultar un mesero |
| POST | /api/meseros | Autenticado | Registrar mesero |
| PUT | /api/meseros/:id | Autenticado | Modificar mesero |
| DELETE | /api/meseros/:id | Admin | Eliminar mesero (no si tiene pedidos) |
| GET | /api/platillos | Autenticado | Listar platillos (filtros `categoria_id`, `estado`, `buscar`; paginación; orden) |
| GET | /api/platillos/:id | Autenticado | Consultar un platillo |
| POST | /api/platillos | Admin | Crear platillo |
| PUT | /api/platillos/:id | Admin | Modificar platillo |
| PATCH | /api/platillos/:id/estado | Admin | Cambiar entre `disponible` y `agotado` |
| DELETE | /api/platillos/:id | Admin | Eliminar platillo (no si tiene pedidos) |
| GET | /api/pedidos | Autenticado | Listar pedidos (filtros `estado`, `mesero_id`, `desde`, `hasta`; paginación; orden) |
| GET | /api/pedidos/:id | Autenticado | Consultar un pedido con su mesero, quien lo registró y sus platillos |
| POST | /api/pedidos | Autenticado | Registrar un pedido con varios platillos (transacción) |
| PATCH | /api/pedidos/:id/estado | Autenticado | Cambiar el estado del pedido |
| GET | /api/reportes/pendientes | Autenticado | Pedidos sin entregar, del más antiguo al más reciente |
| GET | /api/reportes/platillos-mas-vendidos | Admin | Los 5 platillos más vendidos entre `desde` y `hasta` |

Los filtros por período de pedidos (`desde` y `hasta`, formato `AAAA-MM-DD`) están en `GET /api/pedidos`.

## Reglas de negocio
- **Pedido:** lleva de 1 a 10 platillos distintos, de 1 a 20 unidades de cada uno. Si algún platillo está agotado, el pedido completo se rechaza (409) y no se guarda nada.
- **Total y precios:** los calcula el servidor con los precios actuales de la base de datos. El cliente no puede enviar total, precios, estado ni usuario: el usuario sale del token. El precio queda guardado en el detalle, así que cambiar el precio de un platillo no altera pedidos anteriores.
- **Estados del pedido:** `pendiente → preparando → listo → entregado`. Se puede cancelar desde `pendiente` o `preparando`. `entregado` y `cancelado` son finales. Cualquier otro cambio responde 409.
- **No se eliminan** categorías con platillos, meseros con pedidos ni platillos que aparezcan en pedidos (409).
- **Platillos:** el precio debe ser un número mayor que 0 con máximo 2 decimales, y la categoría debe existir (404 si no).
- **Más vendidos:** suma las unidades de los pedidos que no están cancelados.
- **Seguridad:** contraseñas con bcrypt, token JWT de 2 horas (solo `id` y `rol`), Helmet, CORS limitado al origen de `.env`, consultas con parámetros (sin concatenar texto) y listas blancas para ordenar.

## Formato de las respuestas
- Listas: `{ "datos": [...], "paginacion": { "pagina", "limite", "total", "paginas" } }` (límite máximo 50).
- Un recurso: el objeto directamente. Eliminar responde 204 sin cuerpo.
- Errores: `{ "error": "mensaje", "detalles": [{ "campo", "mensaje" }] }` con 400 (datos inválidos), 401 (sin sesión), 403 (sin permiso), 404, 409 (regla de negocio) o 500.

## Estructura
```
database/restoped.sql      Base de datos (6 tablas)
scripts/semilla.js         Datos de prueba (npm run semilla)
postman/                   Una colección por módulo
src/app.js                 Arranque, rutas y servidor de la interfaz web
public/                    Interfaz web (index.html, estilos.css, app.js)
src/db.js                  Conexión compartida a MySQL
src/config.js              Lectura de .env
src/middlewares/           auth.js (JWT y roles) y errores.js
src/rutas/                 Una ruta por módulo
src/controladores/         Un controlador por módulo
```

## Pruebas en Postman
Importar las colecciones de `postman/` y correr cada una completa con el Runner, con la base cargada (`restoped.sql` + `npm run semilla`). Orden sugerido: Autenticación, Categorías, Meseros, Platillos, Pedidos y Reportes. Se pueden correr varias veces: cada colección elimina lo que crea cuando la API lo permite (los pedidos y usuarios de prueba se quedan, porque no hay endpoint para borrarlos). Para volver al estado inicial, recargar la base.
