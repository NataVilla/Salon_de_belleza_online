# Salón de belleza online: API de citas

API REST para un sistema de citas en línea de un salón de belleza. Es mi proyecto de software del SENA: esta primera fase deja lista la base del sistema, con la gestión de usuarios y de clientes, sobre la que se construirán las citas.

El front que consume esta API está en [Prueba_salon_angular2](https://github.com/NataVilla/Prueba_salon_angular2).

## Tecnologías

- **NestJS 11** con TypeScript
- **TypeORM** y **PostgreSQL**, con migraciones
- **class-validator** para validar los datos de entrada, con mensajes en español
- **bcryptjs** para guardar las contraseñas con hash
- **Jest** (pruebas unitarias y e2e) y **k6** (prueba de carga)
- Despliegue en **Railway**

## Qué hace

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/health` | Revisa que la app y la base de datos respondan (200, o 503 si la base no responde) |
| POST | `/customers/create` | Crea un cliente |
| GET | `/customers/all` | Lista los clientes |
| GET | `/customers/:id` | Busca un cliente |
| PATCH | `/customers/:id` | Actualiza un cliente |
| DELETE | `/customers/:id` | Elimina un cliente |
| POST | `/users/create` | Crea un usuario (la contraseña se guarda con hash) |
| GET | `/users/all` | Lista los usuarios |
| GET / PATCH / DELETE | `/users/:id` | Busca, actualiza o elimina un usuario |

Detalles que cuidé:

- **Validación estricta:** se rechazan campos que no están en el DTO (por ejemplo, enviar un `id`), y cada error explica en español qué campo falló.
- **IDs seguros:** si el `id` no es un UUID, la API responde 400 antes de consultar la base.
- **Errores de base de datos claros:** un dato repetido (por ejemplo, un documento que ya existe) responde 400 con un mensaje entendible, en lugar de un error 500.
- **La contraseña nunca sale en las respuestas.**
- **Hora de Colombia:** utilidades para calcular el inicio del día y de la semana en hora de Bogotá, pensadas para las citas.
- **Roles definidos:** cliente, estilista y administrador.

## Cómo correrlo

Necesitas Node.js, pnpm y un PostgreSQL.

```bash
pnpm install
cp .env.example .env.development   # y completa los datos de tu base
pnpm migration:run
pnpm start:dev                     # http://localhost:3000
```

La app carga `.env.<NODE_ENV>` (development por defecto). En Railway, las variables del sistema tienen prioridad sobre el archivo.

## Pruebas

```bash
pnpm test        # unitarias
pnpm test:e2e    # e2e, necesitan un PostgreSQL real
pnpm test:cov    # cobertura
k6 run volume-tests/customers.load.js   # carga: 20 usuarios virtuales, p95 < 500 ms
```

## Documentación del proyecto

En la carpeta [`docs/`](docs/) están los entregables del SENA: formulación del proyecto, mapa de procesos, requerimientos funcionales y no funcionales, casos de uso y la especificación en formato IEEE 830.

## Estructura

```
src/
├── customers/        # módulo de clientes
├── users/            # módulo de usuarios
├── common/           # pipes, filtros, decoradores, roles y hora de Bogotá
├── config/           # variables de entorno
└── database/         # data source y migraciones de TypeORM
test/                 # pruebas e2e
volume-tests/         # prueba de carga con k6
```

## Licencia

MIT. Hecho por Natalia Villa.
