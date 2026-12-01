<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:00e5ff&height=170&section=header&text=Herramientas&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=ERP%20web%20para%20una%20ferreter%C3%ADa%20%C2%B7%20estilo%20Neon%20Protocol&descAlignY=60&descSize=18" width="100%" alt="Herramientas" />

![Node.js](https://img.shields.io/badge/Node.js-0d1117?style=for-the-badge&logo=nodedotjs&logoColor=00e5ff)
![Express](https://img.shields.io/badge/Express_5-0d1117?style=for-the-badge&logo=express&logoColor=00e5ff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=for-the-badge&logo=postgresql&logoColor=00e5ff)
![React](https://img.shields.io/badge/React_19-0d1117?style=for-the-badge&logo=react&logoColor=00e5ff)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=for-the-badge&logo=typescript&logoColor=00e5ff)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=for-the-badge&logo=docker&logoColor=00e5ff)

</div>

Sistema full-stack para gestionar una tienda de herramientas: productos, categorías, clientes, ventas y un dashboard con métricas.
La interfaz se prototipó con **Google Stitch** y se implementó con un design system propio de estilo cyber-terminal (**Neon Protocol**).
El despliegue se hizo con contenedores en **Coolify**.

> Práctica de la asignatura *Herramientas de Programación* — Universidad Católica de Cuenca.

![Dashboard](Herramientas-master/docs-practica/Dashboard.png)

## Funcionalidades

- Autenticación con JWT (registro, login, refresh token y perfil) y contraseñas con bcrypt
- CRUD de productos, categorías y clientes
- Registro de ventas con detalle por producto
- Dashboard con métricas del negocio
- Documentación interactiva de la API con Swagger en `/docs`

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Backend | Node.js, Express 5, Sequelize, PostgreSQL 16, JWT, Swagger, Jest |
| Frontend | React 19, TypeScript, Vite, React Router, Tailwind CSS 4 |
| Infraestructura | Docker Compose, Nginx, Coolify |
| Diseño | Google Stitch + design system *Neon Protocol* |

## Capturas

| Landing | Productos |
|---|---|
| ![Landing](Herramientas-master/docs-practica/Landing.png) | ![Productos](Herramientas-master/docs-practica/Productos.png) |
| **Clientes** | **Ventas** |
| ![Clientes](Herramientas-master/docs-practica/Customers.png) | ![Ventas](Herramientas-master/docs-practica/Ventas.png) |

## Estructura

```
Herramientas-master/
├── herramientas-node-api/   # API REST (Express + Sequelize)
├── frontend-app/            # Frontend (React + TypeScript + Vite)
├── docs-practica/           # Informe de la práctica y capturas
└── docker-compose.yml       # Base de datos + API + frontend
```

## Cómo ejecutarlo

```bash
cd Herramientas-master
cp .env.example .env              # ajusta las credenciales y el JWT_SECRET
docker network create herramientas-network
docker compose up --build -d
```

| Servicio | URL |
|---|---|
| Frontend | http://localhost:8081 |
| API | http://localhost:3000 |
| Swagger | http://localhost:3000/docs |

## Endpoints principales

| Ruta | Descripción |
|---|---|
| `/api/auth` | `register`, `login`, `refresh`, `me` |
| `/api/productos` | CRUD de productos |
| `/api/categorias` | CRUD de categorías |
| `/api/clientes` | CRUD de clientes |
| `/api/ventas` | Registro y consulta de ventas |
| `/api/dashboard` | Métricas del negocio |

El informe completo de la práctica está en [docs-practica/INFORME.md](Herramientas-master/docs-practica/INFORME.md).

## Autor

**Jeanderli Mendoza** — [@Jeanderli](https://github.com/Jeanderli)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00e5ff,100:0d1117&height=90&section=footer" width="100%" alt="" />
