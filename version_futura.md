# Hoja de Ruta: Rapid Burger Sincronizado (Multi-tenant)

Este documento detalla la estrategia técnica para la evolución de la aplicación a un modelo de múltiples dispositivos con sincronización en la nube (Multitenancy).

## 1. Estrategia de Identificadores (UUID)
Para evitar colisiones entre dispositivos operando offline, todo registro (Pedido, Producto, Cliente) debe usar un **UUID (Universally Unique Identifier)** de 36 caracteres en lugar de IDs numéricos incrementales.

- **ID del Pedido:** `550e8400-e29b-41d4-a716-446655440000`
- **Número de Ticket:** Prefijo de dispositivo (ej: `M1-001`, `C1-001`) para visualización humana.

## 2. Arquitectura de Sincronización (Local-First)
La aplicación debe priorizar la base de datos local (IndexedDB o LocalStorage) y sincronizar incrementalmente cuando haya conexión.

1.  **Estado de Sincronización:** Cada pedido llevará un campo `synced: boolean` y `last_updated: timestamp`.
2.  **Operación en Ráfaga:** La app intentará subir lotes de pedidos pendientes cada 30 segundos si detecta `navigator.onLine`.
3.  **Conflict Resolution:** En caso de ediciones duplicadas, se usará la estrategia "Last Write Wins" (Gana la última escritura) basada en el timestamp de milisegundos.

## 3. Modelo Multi-tenant (Tenencia Múltiple)
Para servir a cientos de tiendas desde una sola base de datos (Supabase / Atlas), se implementará un `store_id` (o `tenant_id`).

- Cada tabla tendrá una columna `tenant_id`.
- Al iniciar sesión, la app se "autentica" para ese Tenant específico.
- **Seguridad:** Se usarán políticas de nivel de fila (Row Level Security - RLS) para que una tienda NUNCA pueda leer los datos de otra, garantizando total privacidad.

## 4. Tecnologías Recomendadas
- **Base de Datos Sugerida:** Supabase (PostgreSQL + Realtime + Auth) por su facilidad de integración sin servidor intermedio.
- **Alternativa Offline Extrema:** PocketBase (local en PC de tienda) o PouchDB + CouchDB (sincronización nativa automática).

## 5. Próximos Pasos (Feature Backlog)
- [ ] Panel de Gestión Centralizada para el dueño (Ver todas las tiendas a la vez).
- [ ] Reportes consolidados de ventas de todas las sucursales.
- [ ] Gestión de inventarios sincronizada.
