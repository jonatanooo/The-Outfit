<div align="center">

# 🧥 THE OUTFIT

**Plataforma E-Commerce de Moda & Sistema Integral de Gestión de Inventario**

[![Next.js](https://img.shields.io/badge/Next.js-16.3.3-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.8-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-13.0-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Figma](https://img.shields.io/badge/Figma-Mockups_&_UI-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/design/l1e8uXitXq8r1YSeFGjGVy/PAGINA-WEB-TIENDA-DE-ROPA?node-id=0-1&t=JEg2FujRAEPkaJHO-1)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](./LICENSE)

</div>

---

## ✨ Descripción General

**The Outfit** es una tienda de ropa en línea moderna desarrollada con **Next.js (App Router)** y **Firebase**, diseñada para ofrecer una experiencia de compra fluida y elegante tanto en escritorio como en dispositivos móviles, junto con un panel administrativo completo para el control de inventario, ventas y personal.

### 🛍️ Funcionalidades Principales
- **Catálogo Dinámico:** Navegación por categorías (Hombre, Mujer, *Winter Season*, Ofertas) con filtros avanzados por talla, color, precio y búsqueda en tiempo real.
- **Carrito de Compras & Checkout:** Gestión de stock sincronizada con Firestore, cálculo automático de descuentos y generación de pedidos.
- **Favoritos & Perfil de Usuario:** Lista de deseos sincronizada y consulta detallada del historial de compras.
- **Panel de Administración & Empleados:**
  - 📦 **Inventario:** Control de prendas, variantes por talla, entradas de almacén y generación de SKUs numéricos.
  - 👥 **Usuarios y Empleados:** Gestión de roles, permisos y cuentas.
  - 📊 **Transacciones y Reportes:** Registro de ventas y métricas operativas.

---

## 🎨 Diseño y Mockups (Figma)

Todos los prototipos, guías de estilo y mockups de interfaz de usuario de la tienda fueron diseñados en **Figma**. Puedes explorar el diseño completo en el siguiente enlace:

👉 **[Ver Diseños y Mockups en Figma — PAGINA WEB TIENDA DE ROPA](https://www.figma.com/design/l1e8uXitXq8r1YSeFGjGVy/PAGINA-WEB-TIENDA-DE-ROPA?node-id=0-1&t=JEg2FujRAEPkaJHO-1)**

---

## 🛠️ Tecnologías Utilizadas

| Categoría | Tecnología |
| :--- | :--- |
| **Framework Frontend & Backend** | [Next.js 16](https://nextjs.org/) (App Router) + [React 19](https://react.dev/) |
| **Estilos & Animaciones** | CSS Modules, [Tailwind CSS 4](https://tailwindcss.com/), [Motion](https://motion.dev/) |
| **Base de Datos & Autenticación** | [Firebase Auth](https://firebase.google.com/docs/auth) & [Cloud Firestore](https://firebase.google.com/docs/firestore) (Client & Admin SDK) |
| **Gestión de Imágenes** | [Next Cloudinary](https://next.cloudinary.dev/) & Firebase Storage |
| **Gestor de Paquetes** | `pnpm` / `npm` |

---

## 🚀 Pasos para Ejecutar el Programa

Sigue estas instrucciones para levantar el proyecto en tu entorno local.

### 1. Prerrequisitos
Asegúrate de tener instalado en tu equipo:
- **[Node.js](https://nodejs.org/)** (versión `18.18+` o `20+` recomendada)
- **[pnpm](https://pnpm.io/)** (o `npm`, incluido con Node.js)
- **[Git](https://git-scm.com/)**

### 2. Clonar el Repositorio
Abre una terminal y ejecuta:

```bash
git clone https://github.com/jonatanooo/The-Outfit.git
cd The-Outfit
```

### 3. Instalar Dependencias
Instala los paquetes del proyecto con `pnpm` (recomendado) o `npm`:

```bash
pnpm install
# o con npm:
npm install
```

### 4. Configurar Variables de Entorno
Crea un archivo llamado `.env.local` en la raíz del proyecto con las credenciales de tu proyecto de **Firebase** y **Cloudinary**:

```env
# Firebase Client (Públicas)
NEXT_PUBLIC_FIREBASE_API_KEY=tu_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=tu_proyecto.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=tu_proyecto_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=tu_proyecto.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=tu_messaging_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=tu_app_id

# Firebase Admin SDK (Servidor / API Routes)
FIREBASE_ADMIN_PROJECT_ID=tu_proyecto_id
FIREBASE_ADMIN_CLIENT_EMAIL=firebase-adminsdk-xxxxx@tu_proyecto.iam.gserviceaccount.com
FIREBASE_ADMIN_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# Cloudinary (Opcional para carga/optimización de imágenes)
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=tu_cloud_name
```

### 5. Ejecutar el Servidor de Desarrollo
Inicia la aplicación en modo desarrollo:

```bash
pnpm dev
# o con npm:
npm run dev
```

Abre tu navegador en **[http://localhost:3000](http://localhost:3000)** para ver la tienda en funcionamiento.

### 6. Compilar para Producción (Opcional)
Para generar y probar la versión optimizada de producción:

```bash
pnpm build
pnpm start
```

---

## 📜 Scripts Disponibles

| Comando | Descripción |
| :--- | :--- |
| `pnpm dev` | Inicia el servidor de desarrollo en `http://localhost:3000` |
| `pnpm build` | Compila la aplicación optimizada para producción |
| `pnpm start` | Inicia el servidor con la compilación de producción |
| `pnpm lint` | Ejecuta ESLint para verificar la calidad del código |

---

## 📁 Estructura del Proyecto

```text
The-Outfit/
├── public/                 # Recursos estáticos (imágenes, íconos, fuentes)
├── scripts/                # Scripts de mantenimiento y migración de inventario/SKUs
├── src/
│   ├── app/                # Rutas y páginas de Next.js (App Router)
│   │   ├── admin/          # Panel principal de administración
│   │   ├── api/            # Endpoints del servidor (auth, checkout, usuarios, empleados)
│   │   ├── carrito/        # Vista del carrito de compras
│   │   ├── checkout/       # Proceso de pago y confirmación de pedido
│   │   ├── Inventario/     # Gestión avanzada de inventario y entradas
│   │   ├── ofertas/        # Catálogo de productos con descuento
│   │   ├── perfil/         # Historial de compras y datos del cliente
│   │   ├── prenda-pag/     # Vista detallada de cada prenda
│   │   └── ...             # Categorías (Hombre, Mujer, Winter Season, Login, etc.)
│   ├── components/         # Componentes reutilizables (Header, Carrusel, Filtros, Modales)
│   └── lib/                # Contextos de React y configuración de Firebase (Client & Admin)
├── LICENSE                 # Licencia MIT
└── package.json            # Dependencias y scripts del proyecto
```

---

## 📄 Licencia

Este proyecto está distribuido bajo la **[Licencia MIT](./LICENSE)**. Consulta el archivo `LICENSE` para más detalles.
