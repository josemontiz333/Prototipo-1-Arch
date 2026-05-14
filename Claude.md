# CLAUDE.md — Swipe Marketplace

> Guía de contexto técnico del proyecto. Pensada para que cualquier sesión
> futura (Claude u otra) entienda rápidamente qué es esto, cómo está
> organizado, cómo correrlo y qué falta por hacer.

---

## 1. Visión General

**Swipe Marketplace** es un marketplace móvil-first de **moda de segunda mano curada y streetwear**, cuya mecánica principal de descubrimiento es un **swipe estilo Tinder**: el comprador desliza tarjetas a la derecha (LIKE) o izquierda (PASS) y los productos liked se proyectan a una **wishlist**. 

El enfoque es **comunal y local en su etapa inicial**, con la infraestructura lista para escalar a nivel mundial. El catálogo está estrictamente curado hacia modelos cotizados por el mercado, con una categorización generalizada obligatoria para todas las tiendas:
- **ROPA DISEÑADOR (DESIGNER)**
- **STREETWEAR (STREETWEAR)**
- **LUJO (LUXURY)**
- **AMERICANA REMATE BARATA (THRIFT)**

Cada interacción se registra como evento auditable (`Interaction`) y alimenta un algoritmo de ranking que evalúa:
1. Preferencias del usuario (`dwellTimeMs`, historial de likes).
2. **Promoción de Tiendas:** El sistema favorece a vendedores con alto nivel de colaboración (`collaborationScore`), excelente estado de la ropa (`conditionRating`) y buen esfuerzo de presentación visual (`presentationScore`).
3. **Control de Oferta (Quotas):** Los vendedores tienen límites de subida de prendas (diario/semanal/mensual) para incentivar la calidad sobre la cantidad.

Objetivos del producto:
- Reemplazar el listado tradicional por un flujo gamificado de descubrimiento de moda (Swipe).
- Mantener una segunda vista clásica de Marketplace (`/catalogo`) con barra de búsqueda, filtros avanzados y grilla ordenada.
- Soporte para subida de fotos 2D de alta calidad por parte de los usuarios (imágenes clásicas, **NO se utilizan modelos 3D**).
- Modelo dual de usuario: el mismo `User` puede ser `BUYER` o `SELLER`.
- Mercado inicial: Colombia (precios en `COP`, formateados con `Intl` `es-CO`).

Estado: **prototipo funcional del frontend** sobre datos mock. El backend es un esqueleto de Express con PostgreSQL.

---

## 2. Stack Tecnológico

### Monorepo

- **npm workspaces** (`backend`, `frontend`) — un único `package-lock.json` en la raíz.
- **Node ≥ 20**, **npm ≥ 10**.
- **Prettier 3** + **EditorConfig** centralizados.

### Frontend ([frontend/](frontend/))

| Capa | Tecnología |
|---|---|
| UI | **React 18.3** + TypeScript estricto |
| Bundler | **Vite 5** |
| Router | **React Router 6** (`BrowserRouter`) |
| Estilos | **Tailwind CSS v4** |
| Animación / gestos | **framer-motion** (`drag="x"`, `useMotionValue`, `useTransform`) |
| Iconografía | **lucide-react** |
| Formateo numérico | `Intl.NumberFormat('es-CO', { style: 'currency' })` |

### Backend ([backend/](backend/))

| Capa | Tecnología |
|---|---|
| Runtime | Node 20 + TypeScript ESM (`"type": "module"`, `NodeNext`) |
| HTTP | **Express 4** + `helmet`, `cors`, `express.json({ limit: '10mb' })` |
| Logging | **pino** + `pino-http` |
| Validación | **zod** |
| ORM | **Prisma 5** sobre **PostgreSQL (Estricto, NO usar SQLite)** |
| Dev runner | `tsx watch` |

---

## 3. Arquitectura y Estructura

```
PROYECTO/
├── package.json            
├── backend/
│   ├── src/
│   │   ├── index.ts                
│   │   ├── server.ts               
│   │   ├── config/env.ts           
│   │   ├── lib/logger.ts           
│   │   ├── middleware/             
│   │   ├── routes/index.ts         
│   │   └── modules/                # Lógica de dominio, límites de subida (quotas)
│   ├── prisma/schema.prisma        # User, Product, Interaction, WishlistEntry, Categorías
│   └── tsconfig*.json              
│
└── frontend/
    ├── vite.config.ts              # proxy /api
    ├── src/
    │   ├── main.tsx                
    │   ├── App.tsx                 # Enrutador base. Punto de partida para entender la app.
    │   ├── components/
    │   │   ├── layout/BottomNav.tsx       # 2 tabs (Descubrir / Catálogo)
    │   │   ├── cards/SwipeCard.tsx        # Tarjeta deslizable con imagen 2D (imageUrl)
    │   │   └── catalog/{CategoryPills,ProductGridCard}.tsx
    │   ├── screens/
    │   │   ├── SwipeScreen.tsx            # Cola circular de tarjetas
    │   │   ├── CatalogScreen.tsx          # Grilla 2 col. + buscador + filtro por categoría
    │   │   └── StoreProfileScreen.tsx     # Perfil del seller con su score
    │   ├── features/swipe/
    │   │   ├── types.ts                   # Interfaces: Product, User, Category (DESIGNER, etc.)
    │   │   └── mock-products.ts           # Datos de moda (streetwear, vintage) y scores falsos
    │   ├── lib/format.ts                  
    │   ├── services/api-client.ts         
    │   └── styles/index.css               
    └── tsconfig*.json
```

---

## 4. Guía de Estilo y Convenciones

### Naming y Tipos
- **Tipos de dominio**: `PascalCase` (`Product`, `Interaction`).
- **Enums Prisma**: `SCREAMING_SNAKE_CASE` para valores y `PascalCase` para el enum (`ProductCategory`, `ConditionRating`).
- **IDs en mocks**: `s_<seller>` para sellers, `p_<slug>` para prendas.

### Estilos / CSS
- Layout simulado de **frame de móvil** (`max-w-sm h-[720px]`) centrado en el viewport.
- Diseño minimalista, paleta dominante `zinc-*`, enfocado en resaltar la **fotografía de la prenda**.

---

## 5. Comandos Clave

```bash
npm install                 # instala los dos workspaces
npm run dev                 # arranca backend (4000) + frontend (5173)
npm run dev:backend         # solo backend
npm run dev:frontend        # solo frontend

npm --workspace=backend run db:migrate    # Migra PostgreSQL
npm --workspace=backend run db:studio     # GUI Prisma Studio
```

---

## 6. Estado Actual y Roadmap

### ✅ Operativo

**Frontend (mock data)**
- Navegación entre `/descubrir` (Swipe) y `/catalogo` (Marketplace).
- Swipe gestural con framer-motion y overlays LIKE/PASS.
- Catálogo filtrable por categoría.
- Formateo de precios en COP.

**Backend**
- Bootstrap completo (zod, pino, express).
- Endpoint de health funcionando.

### 🚧 Pendiente / No Implementado

**Producto / Dominio (Backend & DB)**
- **Sistema de Quotas (Límites de subida):** Implementar lógica en Express/Prisma para limitar la cantidad de publicaciones mensuales por tienda.
- **Scoring de Tiendas:** Evaluar e inyectar `collaborationScore` y `presentationScore` en las respuestas de la API.
- Endpoints reales: `GET /products`, `POST /interactions`, `GET /wishlist`.
- Autenticación de usuarios.

**Frontend**
- **Subida de Imágenes:** Implementar el flujo de carga de fotos 2D (para conectar luego con un bucket S3 o Cloudinary).
- **Buscador:** Añadir una barra de búsqueda funcional en `CatalogScreen` que filtre por nombre, marca y categorías.
- Estado global (Zustand/Redux).
- Conectar cliente API con Express (actualmente usa mocks).

---

## 7. Notas de Implementación

### Modelo Relacional (PostgreSQL)

Resumen de Entidades:

- **`User`** (`Role`: `BUYER` | `SELLER`):
  - Incluye métricas: `collaborationScore`, `presentationScore`.
  - Control de subidas: `monthlyUploadLimit` (evaluado dinámicamente, sin cronjobs).
- **`Product`**:
  - `status`: `AVAILABLE` | `SOLD`
  - `category`: `DESIGNER` | `STREETWEAR` | `LUXURY` | `THRIFT`
  - `condition`: `NEW` | `LIKE_NEW` | `GOOD` | `FAIR`
  - `price`: `Decimal(12,2)` (nunca Float).
  - `brand`: String opcional para marcas.
  - `imageUrl`: String obligatorio (URL de la foto 2D).
- **`Interaction`**: Log inmutable de decisiones (`LIKE`/`PASS`/`SAVE` + `dwellTimeMs`).
- **`WishlistEntry`**: N:M proyectada desde `LIKE`/`SAVE`.

### Mecánica del Swipe
- Threshold de drag: **120 px**.
- Solo la tarjeta del frente recibe interacciones, el resto usa `pointerEvents: 'none'`.
- `<Link>` a la tienda usa `stopPropagation` en `pointerdown` para que el swipe no dispare la navegación.