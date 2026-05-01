<p align="center">
  <a href="https://www.java.com/">
    <img src="https://img.shields.io/badge/Java-21-orange" />
  </a>
  <a href="https://spring.io/projects/spring-boot">
    <img src="https://img.shields.io/badge/Spring_Boot-4.0.6-green" />
  </a>
  <a href="https://maven.apache.org/">
    <img src="https://img.shields.io/badge/Maven-MultiModule-red" />
  </a>
  <img src="https://img.shields.io/badge/Architecture-Hexagonal-blue" />
</p>

# 📦 Guía rápida para mantener orden en el repositorio

Ahora que trabajamos con una estructura **multimódulo** y una **arquitectura hexagonal**, vamos a estandarizar el flujo de trabajo

La rama `main` queda reservada exclusivamente para versiones finales y estables

---

## 🌿 Ramas principales

### `main`
Versiones finales entregables

> [!CAUTION]
> No hacer push directo a `main`

### `dev`
Rama de integración donde mergeamos todas las tareas finalizadas

---

## 🏷️ Naming de ramas

Cada tarea debe tener su propia rama creada siempre desde `dev`

- **Feature:** `feature/nombre-de-la-tarea`  
  Ejemplo: `feature/modelo-donante`

- **Fix:** `fix/descripcion-error`  
  Ejemplo: `fix/ajuste-pom-logistica`

---

## 🔄 Flujo de trabajo

### 1️⃣ Sincronizar localmente

Antes de arrancar, traer siempre lo último de `dev`

```bash
git switch dev
git pull origin dev
```

---

### 2️⃣ Crear rama de trabajo

```bash
git switch -c feature/mi-nueva-tarea
```

---

### 3️⃣ Desarrollo por módulo

Trabajamos dentro del proyecto Maven correspondiente según el servicio asignado

| Módulo | Responsabilidad |
|---|---|
| `donatrack-donaciones` | Personas, donaciones y entidades |
| `donatrack-logistica` | Camiones, rutas y entregas |
| `donatrack-incentivos` | Puntos, insignias y analítica |
| `donatrack-notificaciones` | Emails y alertas |
| `donatrack-auth` | Seguridad y tokens |
| `donatrack-common` | Utilidades compartidas |

> [!IMPORTANT]
> Antes de commitear, ejecutar `./mvnw clean install` desde la raíz del proyecto  
> Si aparece **BUILD SUCCESS**, está todo correcto

---

### 4️⃣ Subir cambios y abrir Pull Request

```bash
git add .
git commit -m "feat: agregada lógica de validación de viandas"
git push origin feature/mi-nueva-tarea
```

Después:

- Crear PR apuntando a `dev`

---

## 🧱 Arquitectura hexagonal

Cada módulo debe respetar esta estructura

```bash
src
├── main
│   ├── java
│   │   └── ar.edu.utn.donatrack
│   │       ├── domain
│   │       │   ├── model
│   │       │   └── repository
│   │       │
│   │       ├── application
│   │       │   ├── service
│   │       │   └── usecase
│   │       │
│   │       └── infrastructure
│   │           ├── api
│   │           │   ├── controller
│   │           │   ├── dto
│   │           │   └── mapper
│   │           │
│   │           └── persistence
│   │               ├── entity
│   │               ├── repository
│   │               └── config
│   │
│   └── resources
│
└── test
```

### Capas

#### `domain`
- Entities
- Value objects
- Interfaces de repositorio
- Lógica de negocio pura

> [!NOTE]
> No importar Spring, JPA ni dependencias externas

#### `application`
- Casos de uso
- Services
- Orquestación de lógica

#### `infrastructure`
- Controllers
- DTOs
- Persistencia
- Configuración técnica

---

## ✅ Checklist antes de pedir review

- [ ] El proyecto compila con `./mvnw clean install`
- [ ] El PR apunta a `dev`
- [ ] Se actualizaron diagramas de clases si se agregaron entidades nuevas

---