# 🚚 MVP: App de Gestión de Rutas de Reparto

¡Bienvenido al repositorio de requisitos de mi proyecto MVP! Esta herramienta está diseñada para optimizar el día a día de los repartidores autónomos.

---

## 📝 1. Resumen Ejecutivo
Una aplicación web móvil diseñada para repartidores que les permite organizar, visualizar y optimizar sus paradas diarias de entrega en un mapa, registrando el estado de cada paquete de forma rápida.

---

## 🔑 2. Historias de Usuario (Core Features)

| Característica | Descripción |
| :--- | :--- |
| **Ruta Diaria** | Ver lista ordenada de paradas con dirección y hora estimada. |
| **Quick Action** | Marcar parada como "Entregada" con un solo toque. |
| **Edición Ágil** | Añadir nuevas paradas manualmente para cambios de ruta. |

---

## 🗺️ 3. Flujo de Navegación y Componentes

* **`/login`**: Acceso seguro y rápido.
* **`/dashboard`**: 
    * `Navbar`: Resumen del día (total vs. completados).
    * `Card Grid`: Listado de paradas con estados (badge de color: 🟡 Pendiente, 🟢 Entregado).
* **`/parada/<id>`**: Vista detallada con botones de acción: *Llamar*, *Entregar*, *Incidencia*.

---

## ⚙️ 4. Criterios de Aceptación Técnicos

* **Backend**: API RESTful (`GET /api/stops`, `PATCH /api/stops/<id>`, `POST /api/stops`).
* **Frontend**: Diseño *responsive* optimizado para móviles (Flexbox/Grid).
* **Base de Datos**: PostgreSQL (Modelos: `User`, `Route`, `Stop`).

---

> *Proyecto desarrollado como parte de la formación en 4Geeks Academy.*
