# 💰 SAPFIAI – Frontend

![Next.js](https://img.shields.io/badge/Next.js-16-black)
![React](https://img.shields.io/badge/React-19-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6)
![Tailwind](https://img.shields.io/badge/TailwindCSS-3-38B2AC)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-black)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

---

## 📋 Descripción

El **SAPFIAI – Frontend** es una aplicación web moderna construida con **Next.js 16 + React 19 + TypeScript**, diseñada para la gestión financiera, presupuestal y de seguridad del sistema institucional.

El proyecto adopta prácticas modernas de desarrollo frontend:

- Arquitectura modular por funcionalidades  
- Uso de App Router (Next.js)  
- Renderizado híbrido (SSR / CSR)  
- Estado global centralizado  
- Separación de responsabilidades  
- Escalabilidad y mantenibilidad  

El sistema consume servicios backend mediante un cliente HTTP propio y una ruta segura en Next.js que controla acceso mediante validaciones y allowlist de endpoints.

Actualmente el proyecto está desplegado en **Vercel** para entorno de producción.

---

## 🌍 Demo en Producción

```
https://sapfiai-frontend.vercel.app
```

---

## ✨ Características

- ⚡ Arquitectura modular basada en App Router  
- 🔐 Autenticación con JWT + verificación 2FA  
- 🛡️ Protección de rutas con guards  
- 📊 Dashboard interactivo con onboarding guiado  
- 💰 Módulo de gestión presupuestal con exportación PDF  
- 🔎 Módulo de auditoría y seguridad  
- 🌐 Integración segura con backend vía API Routes  
- 🧠 Estado global con Zustand  
- 🎨 UI moderna con Tailwind + Lucide Icons  
- 📈 Visualización de datos con Recharts  
- ☁️ Despliegue automático en Vercel  

---

## 🛠️ Stack Tecnológico

| Tecnología | Uso |
|------------|------|
| Next.js 16 | Framework fullstack (App Router) |
| React 19 | Librería de UI |
| TypeScript 5 | Tipado estático |
| Tailwind CSS | Estilizado |
| Zustand | Manejo de estado global |
| Axios | Cliente HTTP |
| React Hook Form + Zod | Formularios y validaciones |
| Recharts | Gráficas |
| jsPDF + jspdf-autotable | Exportación de reportes |
| Lucide React | Iconografía |
| Vercel | Hosting y despliegue |

---

## 🏗️ Estructura del Proyecto

```
SAPFIAI_Frontend/
├── src/
│   ├── app/                # Rutas, layouts y páginas (App Router)
│   ├── components/         # Componentes reutilizables de UI
│   ├── config/             # Configuración de entorno y endpoints
│   ├── core/               # Tipos, contratos y constantes
│   ├── lib/                # Cliente API y utilidades
│   ├── services/           # Servicios por módulo
│   ├── store/              # Estado global (Zustand)
│   ├── guards/             # Protección de rutas
│   └── ...
```

---

## 🔐 Módulo de Autenticación

- Login seguro con JWT  
- Recuperación de contraseña  
- Verificación en dos pasos (2FA)  
- Guards para rutas públicas y privadas  
- Manejo centralizado de sesión  
- Interceptación de requests autenticadas  
- Integración con API Routes seguras  

---

## 📊 Módulo Dashboard

- Visualización del estado del sistema  
- Información de sesión del usuario  
- Acceso rápido a módulos principales  
- Onboarding guiado para nuevos usuarios  
- Uso de iconografía moderna (Lucide)  

---

## 💰 Módulo de Presupuesto

- Gestión presupuestal en frontend  
- Visualización de KPIs financieros  
- Gráficas interactivas (Recharts)  
- Exportación de reportes en PDF  
- Componentes especializados y reutilizables  

---

## 🛡️ Módulo de Seguridad y Auditoría

- Visualización de logs de auditoría  
- Control de trazabilidad del sistema  
- Interfaces enfocadas en monitoreo  
- Gestión de eventos de seguridad  

---

## 🚀 Instalación y Ejecución Local

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/Danielgiraldo2010/SAPFIAI_Frontend.git
```

### 2️⃣ Entrar al proyecto

```bash
cd SAPFIAI_Frontend
```

### 3️⃣ Instalar dependencias

```bash
npm install
```

### 4️⃣ Ejecutar en desarrollo

```bash
npm run dev
```

Aplicación disponible en:

```
http://localhost:3000
```

---

## ⚙️ Variables de Entorno

Crear un archivo `.env.local` en la raíz del proyecto:

```
NEXT_PUBLIC_BACKEND_URL=https://localhost:5001/api
```

Acceso desde el código:

```ts
process.env.NEXT_PUBLIC_BACKEND_URL
```

Configuración centralizada en:

```
src/config
```

En producción (Vercel), configurar la variable desde:

```
Project Settings → Environment Variables
```

---

## ☁️ Despliegue en Vercel

El proyecto está configurado para despliegue automático conectado al repositorio de GitHub.

Configuración utilizada:

- Framework: Next.js  
- Build Command:

```bash
npm run build
```

- Output: gestionado automáticamente por Next.js  

Cada push a la rama `main` genera un nuevo despliegue automático en Vercel.

---

## 🔄 Integración con Backend

El frontend se integra mediante:

- Cliente HTTP centralizado (Axios)  
- API Route segura en Next.js:

```
src/app/api/backend/[[...path]]/route.ts
```

Esta capa permite:

- Validación de origen  
- Allowlist de endpoints  
- Encapsulamiento de llamadas al backend  

Backend esperado:

- ASP.NET Core  
- Clean Architecture  
- CQRS + MediatR  
- Autenticación JWT  
- Endpoints protegidos  

---

## 🌿 Estrategia de Ramas

- `main` → Rama estable  
- `feat/auth` → Autenticación y seguridad  
- `feat/dashboard` → Dashboard  
- `feat/budget` → Módulo presupuestal  
- `feat/security` → Auditoría y seguridad  

---

## 📦 Build para Producción

```bash
npm run build
```

Ejecutar en producción:

```bash
npm run start
```

---

## 📄 Licencia

Proyecto bajo licencia MIT.

---