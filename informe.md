# Informe de Práctica – Servidor Web con Docker (React + Nginx)

## 1. Título
**Contenerización de una Aplicación React utilizando Docker y Nginx**

## 2. Tiempo de duración
90 minutos

## 3. Fundamentos

En esta práctica se trabajó con Docker, contenedores, Dockerfile, imágenes, y un servidor web Nginx para desplegar una aplicación desarrollada en React.

Docker es una tecnología que permite empaquetar una aplicación junto con todas sus dependencias dentro de un entorno llamado contenedor. Los contenedores aseguran que la aplicación se ejecute de forma consistente sin importar el sistema operativo del usuario final. Esto facilita la portabilidad, el despliegue y la estandarización del entorno de trabajo.

Una imagen de Docker es una plantilla que contiene todo lo necesario para ejecutar una aplicación: archivos, dependencias, librerías y configuración. A partir de esta imagen, se crea un contenedor, que es una instancia ejecutable.  
Para esta práctica, se utilizó un Dockerfile, un archivo donde se indican las instrucciones para crear la imagen de la aplicación React.

Durante la construcción de la imagen se realiza un proceso llamado **build**, en el el cual Node.js toma el código fuente del proyecto React y genera una carpeta llamada `dist`, que contiene los archivos estáticos listos para ser servidos en producción.

Luego, estos archivos estáticos se copian dentro de un contenedor basado en **Nginx**, un servidor web de alto rendimiento ampliamente utilizado para distribuir contenido estático. Nginx servirá los archivos generados por React y publicará la aplicación en el puerto configurado (en este caso, el puerto **8000** del equipo host).

La práctica también requiere el uso de una **API simulada**, levantada desde el repositorio `mockAPI`, necesaria para que la aplicación React funcione correctamente. Esta API se ejecuta con `npm start` y expone datos en el puerto 3000 del entorno local.

Finalmente, se valida el funcionamiento del frontend accediendo a `http://localhost:8000` una vez que el contenedor Docker está activo.


---

## 4. Conocimientos previos

Para completar esta práctica, el estudiante debe comprender:

- Comandos básicos de Linux (`cd`, `ls`, `mkdir`, etc.)
- Uso de la terminal en Windows, Linux o Mac
- Manejo básico de Docker (`docker build`, `docker run`, `docker ps`, etc.)
- Conocimientos básicos de React
- Navegación en GitHub
- Uso de herramientas como Docker Desktop

---

## 5. Objetivos a alcanzar

- Implementar y ejecutar contenedores Docker con un servidor web Nginx.
- Construir una imagen Docker personalizada desde un proyecto React.
- Manipular archivos de configuración como Dockerfile.
- Ejecutar el frontend dentro de un contenedor en el puerto 8000.
- Verificar la correcta comunicación con una API simulada.

---

## 6. Equipo necesario

- Computador con Windows, Linux o Mac
- Docker Desktop versión 4.x o superior
- Node.js LTS 18+
- Navegador moderno (Chrome, Edge, Firefox)
- Git instalado
- Acceso a repositorios:
  - https://github.com/Daviddotcoms/suda-frontend-s6
  - https://github.com/Daviddotcoms/mockAPI

---

## 7. Material de apoyo

- Documentación oficial de Docker: https://docs.docker.com/
- Cheat sheet de Docker
- Guía de la asignatura
- Documentación de React: https://react.dev/

---

## 8. Procedimiento

### **Paso 1: Clonar los repositorios**

git clone https://github.com/Daviddotcoms/suda-frontend-s6
git clone https://github.com/Daviddotcoms/mockAPI



### **Paso 2: Instalar dependencias del backend
cd mockAPI
npm install
npm start



### **Paso 3: Instalar dependencias del frontend

En otra terminal:

cd suda-frontend-s6
npm install
npm run dev

![Proyecto levantado correctamente en el navegador](./capturas/proyecto%20levantado%20correctamente.png)

Figura 1. Frontend React funcionando localmente.

### **Paso 4: Crear el archivo Dockerfile

Dentro de suda-frontend-s6, crear un archivo llamado Dockerfile con el siguiente contenido:

FROM node:18 AS build
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 8000
CMD ["nginx", "-g", "daemon off;"]

![Creación Docker](./capturas/creacion%20Archivo%20Docker.png)

Figura 2. Contenido del Dockerfile.

### **Paso 5: Construir la imagen
docker build -t suda-frontend-s6 .

### **Paso 6: Ejecutar el contenedor
docker run -d -p 8000:80 --name frontend-container suda-frontend-s6

### **Paso 7: Verificar contenedor corriendo
docker ps

![Proyecto corriendo en terminal](./capturas/proyecto%20corriendo.png)

Figura 3. Contenedor corriendo en el puerto 8000.

### **Paso 8: Abrir la aplicación

Ingresar a:

http://localhost:8000


![Proyecto funcionando dentro del contenedor Docker](./capturas/proyecto%20funcionando%20en%20docker.png) 

Figura 4. Frontend funcionando desde Docker.

### 9. Resultados esperados

El contenedor debe aparecer como activo al ejecutar docker ps.

El proyecto React debe verse correctamente en http://localhost:8000.

La API mock debe estar funcionando simultáneamente en http://localhost:3000.

Se deben obtener capturas evidenciando:

La construcción de la imagen

El contenedor ejecutándose

El frontend funcionando en el navegador

El backend mock en ejecución

### 10. Bibliografía

Docker. (2023). Docker Documentation. https://docs.docker.com/

React. (2023). React Documentation. https://react.dev/

Github. (2025). Repositorio suda-frontend-s6.

Github. (2025). Repositorio mockAPI.