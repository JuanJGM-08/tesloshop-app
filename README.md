Perfecto, aquí tienes tu README limpio, profesional y sin emojis, listo para copiar y pegar:

```markdown
# TesloShop App
Aplicación contenerizada con Docker

TesloShop es una aplicación fullstack basada en arquitectura de microservicios, completamente contenerizada con Docker.

---

## Arquitectura

La aplicación está compuesta por tres servicios principales:

- Frontend: Angular servido con Nginx  
- Backend: API REST desarrollada en NestJS  
- Base de datos: PostgreSQL  

Todos los servicios se comunican mediante una red interna de Docker llamada `teslo-network`.

---

## Flujo de la aplicación

```

[ Usuario ]
↓
[ Nginx (Frontend Angular) ]
↓ (proxy /api)
[ Backend (NestJS) ]
↓
[ PostgreSQL ]

````

---

## Tecnologías utilizadas

- Docker y Docker Compose  
- Node.js (NestJS)  
- Angular  
- Nginx  
- PostgreSQL  

---

## Instalación y ejecución

### 1. Clonar el repositorio
```bash
git clone <url-del-repo>
cd tesloshop
````

### 2. Crear archivo de entorno

```bash
cp .env.example .env
```

Editar el archivo `.env` y configurar:

```env
POSTGRES_PASSWORD=tu_password
DB_PASSWORD=tu_password
JWT_SECRET=una_clave_segura
```

---

### 3. Dar permisos a los scripts

```bash
chmod +x start.sh stop.sh
```

---

### 4. Ejecutar la aplicación

Opción con script:

```bash
./start.sh
```

O directamente con Docker:

```bash
docker compose up --build -d
```

---

## Verificar servicios

```bash
docker compose ps
```

Debes ver:

* teslo-db → running (healthy)
* teslo-backend → running
* teslo-frontend → running

---

## Acceso a la aplicación

* Frontend: [http://localhost](http://localhost)
* Backend API: [http://localhost:3000/api](http://localhost:3000/api)
* Swagger: [http://localhost:3000/api/docs](http://localhost:3000/api/docs)

---

## Ejecutar seed (datos de prueba)

```
http://localhost:3000/api/seed
```

Esto cargará productos y usuarios de prueba.

---

## Explicación de servicios

### Base de datos (PostgreSQL)

* Imagen: postgres:14.3
* Volumen persistente: postgres-data
* Configuración mediante variables de entorno
* Incluye healthcheck

---

### Backend (NestJS)

* Construido con Docker multi-stage
* Modos:

  * dev: hot-reload
  * prod: optimizado para producción

Funcionalidades:

* API REST
* Conexión a PostgreSQL
* Autenticación con JWT
* Endpoint `/api/seed`

Puerto:

```
http://localhost:3000
```

---

### Frontend (Angular + Nginx)

* Angular compilado en etapa de build
* Servido con Nginx en producción

Nginx se encarga de:

* Servir la SPA
* Manejar rutas (SPA routing)
* Cachear archivos estáticos
* Hacer proxy hacia el backend (/api)

Puerto:

```
http://localhost
```

---

## Docker Compose

El archivo `docker-compose.yml` se encarga de:

* Crear contenedores
* Configurar la red interna (teslo-network)
* Gestionar volúmenes persistentes
* Definir dependencias entre servicios

Servicios definidos:

* db → PostgreSQL
* backend → NestJS
* frontend → Angular + Nginx

---

## Scripts

### start.sh

* Verifica que Docker esté activo
* Construye las imágenes
* Levanta los contenedores

Uso:

```bash
./start.sh
```

---

### stop.sh

* Detiene todos los servicios

Uso:

```bash
./stop.sh
```

---

## Comandos útiles

Ver logs:

```bash
docker compose logs -f
```

Ver solo backend:

```bash
docker compose logs -f backend
```

Reiniciar todo:

```bash
docker compose down -v
docker compose up --build -d
```

---

## Evidencias (capturas)


error1 

<img width="828" height="74" alt="error1" src="https://github.com/user-attachments/assets/891b3266-f859-41e1-b4ee-fc21bddffcaa" />


error2

<img width="1547" height="74" alt="error2" src="https://github.com/user-attachments/assets/43efe33f-9174-4a42-8cbb-9d71ac1ea08b" />


cap1

<img width="1918" height="1015" alt="cap1" src="https://github.com/user-attachments/assets/8510855c-7be0-44a1-94ce-fa763006933f" />


cap2

<img width="362" height="479" alt="cap2" src="https://github.com/user-attachments/assets/ad4b09b6-eb51-4162-80dd-9d545bb75b2d" />


cap3

<img width="364" height="612" alt="cap3" src="https://github.com/user-attachments/assets/d0ea7c7c-6d8a-45f7-882a-9abfc194a112" />


cap4

<img width="638" height="889" alt="cap4" src="https://github.com/user-attachments/assets/a98a2df4-1a08-4eb7-82c4-9fcb02a1dc17" />


cap5

<img width="638" height="910" alt="cap5" src="https://github.com/user-attachments/assets/c3325abe-9783-4b95-ab1e-fec2710ca107" />


cap6

<img width="727" height="908" alt="cap6" src="https://github.com/user-attachments/assets/fb49dcbf-0a20-44a8-ba68-fc4e54202bc9" />


cap7

<img width="562" height="101" alt="cap7" src="https://github.com/user-attachments/assets/8880cb2c-c1db-4899-9014-0d74ee66883a" />


cap8

<img width="621" height="819" alt="cap8" src="https://github.com/user-attachments/assets/de5e655a-f099-429c-8fca-3d569f4055c0" />


cap9

<img width="557" height="60" alt="cap9" src="https://github.com/user-attachments/assets/816deb58-6316-4ac5-86de-608ebee0007e" />


cap10

<img width="808" height="432" alt="cap10" src="https://github.com/user-attachments/assets/a2b4f4bc-60a6-417e-9dab-c0a05c19fc32" />


cap11

<img width="703" height="860" alt="cap11" src="https://github.com/user-attachments/assets/d8cd910d-539b-4688-bd2a-97c7f569e103" />


cap12

<img width="725" height="756" alt="cap12" src="https://github.com/user-attachments/assets/bd446d46-1244-48fc-977d-182bb604725f" />


cap13

<img width="740" height="764" alt="cap13" src="https://github.com/user-attachments/assets/c3bd0084-2678-4760-b69a-07907fed3fff" />


cap14

<img width="1655" height="815" alt="cap14" src="https://github.com/user-attachments/assets/8c7269e3-9a42-4cb4-afee-2f72dbd4749d" />


cap15

<img width="638" height="814" alt="cap15" src="https://github.com/user-attachments/assets/df71ab0f-bd98-40ec-b94a-fec64d826de0" />


cap16

<img width="641" height="765" alt="cap16" src="https://github.com/user-attachments/assets/a62c318a-3b86-4f54-8289-ac4dfdab12c1" />


cap17

<img width="844" height="403" alt="cap17" src="https://github.com/user-attachments/assets/ec13eff4-86f8-46bc-a0ab-14f4fca8acc8" />


cap18

<img width="998" height="102" alt="cap18" src="https://github.com/user-attachments/assets/0aa20ffc-56c8-43d0-aaa2-b718a827a674" />


cap19

<img width="1919" height="915" alt="cap19" src="https://github.com/user-attachments/assets/06add831-417c-450f-9d35-ff4f194e45ba" />


cap20

<img width="1919" height="904" alt="cap20" src="https://github.com/user-attachments/assets/7b008dd1-5fa8-4f6b-8554-826a401f79e0" />


cap21

<img width="1918" height="900" alt="cap21" src="https://github.com/user-attachments/assets/40ce4525-7b81-44d6-909a-45512078dde4" />


cap22

<img width="1203" height="799" alt="cap22" src="https://github.com/user-attachments/assets/95dd7abf-1e38-4208-891c-233316f28fdc" />


cap23

<img width="1213" height="650" alt="cap23" src="https://github.com/user-attachments/assets/7cd3ce79-8dbe-46d7-8614-448c3107b861" />


error1

<img width="828" height="74" alt="error1" src="https://github.com/user-attachments/assets/c77e73b4-4bf8-4d18-b280-fa2f6f5205c6" />


error2

<img width="1547" height="74" alt="error2" src="https://github.com/user-attachments/assets/77b60716-11be-45ba-906b-ad6354b8436f" />
