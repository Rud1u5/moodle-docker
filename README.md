# Moodle LMS con Docker Compose

Despliegue de **Moodle** (Learning Management System) con Docker Compose sobre macOS (Mac Pro 2019), como parte de la **Tarea 2.4** de la materia **DevOps / DevSecOps** del Instituto Tecnológico de Mérida.

## Integrantes del equipo

- Gabriel Ernesto Tamayo Herrera
- Gaspar Gamboa Gorocica
- Luis Fernando López Kú

## Documento del reporte (Partes 1 y 2)

Los pasos **1 y 2** de la actividad (datos de la Mac Pro 2019 y tutorial de Docker) están documentados en el PDF del equipo. El **paso 3** (despliegue de Moodle con Docker Compose, instalación y creación del Curso 1) se documenta en este repositorio.

[![Portada del reporte](img/00-portada-reporte.png)](EXAMEN2.4_EnEQUIPO.pdf)

📄 **[Abrir el PDF del reporte](EXAMEN2.4_EnEQUIPO.pdf)** — GitHub lo muestra con su visor de PDF.

## Contenido

- [Integrantes del equipo](#integrantes-del-equipo)
- [Documento del reporte (Partes 1 y 2)](#documento-del-reporte-partes-1-y-2)
- [Requisitos](#requisitos)
- [Estructura del repositorio](#estructura-del-repositorio)
- [1. Clonar el repositorio](#1-clonar-el-repositorio)
- [2. Dockerfile](#2-dockerfile)
- [3. Variables de entorno](#3-variables-de-entorno)
- [4. docker-compose.yml](#4-docker-composeyml)
- [5. Levantar los servicios](#5-levantar-los-servicios)
- [6. Instalación de Moodle](#6-instalación-de-moodle)
- [7. Crear el Curso 1, usuarios y roles](#7-crear-el-curso-1-usuarios-y-roles)
- [8. Comandos útiles](#8-comandos-útiles)
- [9. Referencias](#9-referencias)

## Requisitos

- macOS con [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado y en ejecución.
- [Git](https://git-scm.com/).
- Un navegador web (Safari, Chrome, Edge, etc.).
- Puertos **80** y **8081** libres.
- Conexión a Internet (la primera vez se descargan las imágenes y el código de Moodle).
  
![Macbook](img/01-mac-pro-2019-acerca-de.png)

Verificar las herramientas:

```bash
docker --version
docker compose version
git --version
```

<a id="estructura"></a>
## Estructura del repositorio

```text
moodle-docker/
├── Dockerfile
├── docker-compose.yml
├── .env
├── README.md
├── EXAMEN2.4_EnEQUIPO.pdf
└── img/
    ├── 00-portada-reporte.png
    ├── 01-mac-pro-2019-acerca-de.png
    ├── 02-docker-tutorial-getting-started.png
    ├── 03-dockerfile-vscode.png
    ├── 04-docker-compose-env-vscode.png
    ├── 05-docker-compose-up-docker-ps.png
    ├── 06-moodle-idioma-espanol.png
    ├── 07-moodle-confirmar-rutas.png
    ├── 08-moodle-controlador-bd.png
    ├── 09-moodle-ajustes-bd.png
    ├── 10-moodle-licencia.png
    ├── 11-moodle-requisitos-php.png
    ├── 12-moodle-instalacion-modulos.png
    ├── 13-moodle-perfil-administrador.png
    ├── 14-moodle-ajustes-sitio.png
    ├── 15-moodle-panel-dashboard.png
    ├── 16-moodle-usuario-raul-creado.png
    ├── 17-moodle-curso-1.png
    ├── 18-moodle-lista-usuarios.png
    └── 19-moodle-participantes-roles.png
```

## 1. Clonar el repositorio

```bash
git clone https://github.com/Rud1u5/moodle-docker.git
cd moodle-docker
```

## 2. Dockerfile

El `Dockerfile` parte de la imagen oficial de **PHP 8.3 con Apache**, instala las extensiones que Moodle necesita, clona el código de Moodle desde GitHub y lo copia a `/var/www/html`.

```dockerfile
# Use the official PHP 8.3 image as a base
FROM php:8.3-apache

# Install necessary packages and extensions
RUN apt-get update && \
    apt-get install -y --no-install-recommends unzip git curl libzip-dev libjpeg-dev libpng-dev libfreetype6-dev libicu-dev libxml2-dev

# Configure PHP extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg && \
    docker-php-ext-install mysqli zip gd intl soap exif && \
    docker-php-ext-enable mysqli zip gd intl soap exif

# Clean up to reduce image size
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Clone the Moodle repository and check out the desired branch
RUN git clone https://github.com/moodle/moodle.git && \
    cd moodle && \
    git branch --track MOODLE_405_STABLE origin/MOODLE_405_STABLE && \
    git checkout MOODLE_405_STABLE && \
    cp -rf ./* /var/www/html/

# Set PHP configurations
RUN echo "max_input_vars=5000" >> /usr/local/etc/php/conf.d/docker-php-moodle.ini && \
    echo "opcache.enable=1" >> /usr/local/etc/php/conf.d/docker-php-moodle.ini

# Create the moodledata directory
RUN mkdir -p /var/www/moodledata

# Set working directory
WORKDIR /var/www/html

# Set correct permissions
RUN chown -R www-data:www-data /var/www/ && \
    chmod -R 755 /var/www

# Expose port 80
EXPOSE 80
```

**(NOTA: el Dockerfile original del ejercicio traía `git clone git://git.moodle.org/moodle.git`, una URL que ya no funciona. En este repositorio se usa la URL oficial por HTTPS: `https://github.com/moodle/moodle.git`)**

![Dockerfile en VS Code](img/03-dockerfile-vscode.png)

## 3. Variables de entorno

Crear el archivo `.env` en la raíz del proyecto:

```env
MYSQL_ROOT_PASSWORD=mysql-rootpass
MYSQL_DATABASE=moodlelms
MYSQL_USER=moodle-admin
MYSQL_PASSWORD=moodle-dbpass
PMA_PASSWORD=moodle-dbpass
PMA_USER=moodle-admin
```

| Variable | Valor | Descripción |
|---|---|---|
| `MYSQL_ROOT_PASSWORD` | `mysql-rootpass` | Contraseña del usuario `root` de MySQL |
| `MYSQL_DATABASE` | `moodlelms` | Nombre de la base de datos de Moodle |
| `MYSQL_USER` | `moodle-admin` | Usuario de la base de datos |
| `MYSQL_PASSWORD` | `moodle-dbpass` | Contraseña del usuario de la base de datos |
| `PMA_USER` | `moodle-admin` | Usuario para phpMyAdmin |
| `PMA_PASSWORD` | `moodle-dbpass` | Contraseña para phpMyAdmin |


![Archivos .env y docker-compose.yml en VS Code](img/04-docker-compose-env-vscode.png)

## 4. docker-compose.yml

El compose define tres servicios:

- **moodleapp:** construye la imagen desde el `Dockerfile`, publica el puerto `80` y monta el volumen `moodledata`.
- **moodledb:** MySQL 8.0.36 con el volumen `clouddbdata` para la base de datos.
- **phpmyadmin:** interfaz web para administrar MySQL en el puerto `8081`.

```yaml
services:
  moodleapp:
    build:
      context: .
    image: moodleapp:1.0
    container_name: moodleapp
    ports:
      - "80:80"
    volumes:
      - moodledata:/var/www/moodledata
    depends_on:
      - moodledb

  # MySQL DB Service
  moodledb:
    image: mysql:8.0.36
    container_name: clouddb
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - clouddbdata:/var/lib/mysql

  # phpMyAdmin to Manage MySQL DB
  phpmyadmin:
    image: phpmyadmin
    container_name: phpmyadmin
    restart: always
    ports:
      - "8081:80"
    environment:
      PMA_HOST: clouddb
      PMA_PORT: 3306
      PMA_USER: ${MYSQL_USER}
      PMA_PASSWORD: ${MYSQL_PASSWORD}
    depends_on:
      - moodledb

volumes:
  clouddbdata:
  moodledata:
```

## 5. Levantar los servicios

```bash
docker compose up -d
```

**(NOTA: asegurar de estar en al carpeta en donde estan el dockerfile, docker-compose.xml y el .env)**
- `-d`: ejecuta los contenedores en segundo plano (*detached*).


Verificar que los tres contenedores estén corriendo:

```bash
docker ps
```

Deberías ver algo similar a:

```text
CONTAINER ID   IMAGE            ...   PORTS                    NAMES
...            phpmyadmin       ...   0.0.0.0:8081->80/tcp     phpmyadmin
...            moodleapp:1.0    ...   0.0.0.0:80->80/tcp       moodleapp
...            mysql:8.0.36     ...   3306/tcp, 33060/tcp      clouddb
```

![docker compose up -d y docker ps](img/05-docker-compose-up-docker-ps.png)

### Direcciones de acceso

| Servicio | URL |
|---|---|
| Moodle | <http://localhost> |
| phpMyAdmin | <http://localhost:8081> |

## 6. Instalación de Moodle

Al abrir <http://localhost>, Moodle redirige al asistente de instalación (`/install.php`).

### 6.1 Seleccionar idioma

Seleccionar **Español - Internacional (es)** y presionar **Siguiente**.

![Selección de idioma](img/06-moodle-idioma-espanol.png)

### 6.2 Confirmar las rutas

Dejar los valores por defecto:

| Campo | Valor |
|---|---|
| Dirección Web | `http://localhost` |
| Directorio de Moodle | `/var/www/html` |
| Directorio de Datos | `/var/www/moodledata` |

Presionar **Siguiente**.

![Confirmación de rutas](img/07-moodle-confirmar-rutas.png)

### 6.3 Seleccionar el controlador de base de datos

Elegir **MySQL mejorado (native/mysqli)** y presionar **Siguiente**.

![Controlador de base de datos](img/08-moodle-controlador-bd.png)

### 6.4 Ajustes de la base de datos

| Campo | Valor |
|---|---|
| Servidor de la base de datos | `clouddb` |
| Nombre de la base de datos | `moodlelms` |
| Usuario de la base de datos | `moodle-admin` |
| Contraseña de la base de datos | `moodle-dbpass` |
| Prefijo de tablas | `mdl_` |
| Puerto de la base de datos | `3306` |

Presionar **Siguiente**.

![Ajustes de la base de datos](img/09-moodle-ajustes-bd.png)

### 6.5 Aceptar la licencia

Leer los términos y presionar **Continuar**.

![Licencia de Moodle](img/10-moodle-licencia.png)

### 6.6 Comprobación de requisitos

Moodle verifica las extensiones de PHP y los permisos. El resultado debe indicar que el entorno cumple con los requisitos mínimos. Presionar **Continuar**.

![Requisitos de PHP](img/11-moodle-requisitos-php.png)

### 6.7 Instalación de módulos

Esperar a que Moodle instale las tablas y los módulos. Al finalizar, presionar **Continuar**.

![Instalación de módulos](img/12-moodle-instalacion-modulos.png)

### 6.8 Perfil del administrador

Completar los datos de la cuenta administradora (nombre, apellido, correo, ciudad, país y zona horaria) y guardar los cambios.

![Perfil del administrador](img/13-moodle-perfil-administrador.png)

### 6.9 Ajustes de la página principal

| Campo | Valor |
|---|---|
| Nombre completo del sitio | `Plataforma Examen Moodle Equipo DSO` |
| Nombre corto del sitio | `MoodleDSO` |
| Zona horaria por defecto | `América/México_DF` |

Guardar los cambios.

![Ajustes del sitio](img/14-moodle-ajustes-sitio.png)

### 6.10 Panel principal

Al terminar la instalación se muestra el **Área personal** de Moodle con la sesión del administrador iniciada.

![Panel de Moodle](img/15-moodle-panel-dashboard.png)

## 7. Crear el Curso 1, usuarios y roles

### 7.1 Crear usuarios

1. Ir a **Administración del sitio → Usuarios → Cuentas → Añadir un usuario**.
2. Capturar nombre, apellido, correo electrónico, nombre de usuario y contraseña.
3. Repetir el proceso para cada integrante.

Usuarios del equipo:

| Nombre completo | Correo | Rol en el Curso 1 |
|---|---|---|
| Luis Fernando López Kú | `proplayer@gmail.com` | Administrador del sitio y Profesor |
| Gabriel Ernesto Tamayo Herrera | `gab@merida.mx` | Estudiante |
| Gaspar Gamboa Gorocica | `gas@merida.mx` | Estudiante |
| Raúl Cáceres Escalante | `raul.ca@merida.tecnm.mx` | Estudiante (requerido por la tarea) |

> La cuenta `raul.ca@merida.tecnm.mx` se creó con la contraseña `E5un53cr3t0!`, como lo pide el ejercicio.

![Usuario de Raúl creado](img/16-moodle-usuario-raul-creado.png)

![Lista de usuarios del equipo](img/18-moodle-lista-usuarios.png)

### 7.2 Crear el Curso 1

1. Ir a **Administración del sitio → Cursos → Gestionar cursos y categorías**.
2. Presionar **Crear curso**.
3. Capturar:
   - **Nombre completo del curso:** `Curso 1`
   - **Nombre corto del curso:** `Curso1`
   - **Categoría:** `Categoría 1`
   - **Formato de curso:** `Temas`
4. Presionar **Guardar y mostrar**.

![Curso 1 creado](img/17-moodle-curso-1.png)

### 7.3 Matricular usuarios y asignar roles

1. Entrar al **Curso 1**.
2. Ir a **Participantes → Matricular usuarios**.
3. Seleccionar a los integrantes y asignar el rol correspondiente:
   - **Profesor:** Luis Fernando López Kú.
   - **Estudiante:** Gabriel Ernesto Tamayo Herrera, Gaspar Gamboa Gorocica y Raúl Cáceres Escalante.
4. Presionar **Matricular usuarios**.

![Participantes y roles del Curso 1](img/19-moodle-participantes-roles.png)

## 8. Comandos útiles

```bash
# Ver el estado de los contenedores
docker compose ps

# Detener los contenedores (conserva los datos)
docker compose stop

# Detener y eliminar los contenedores (conserva los volúmenes)
docker compose down
```

### Persistencia

| Volumen | Montaje | Contenido |
|---|---|---|
| `moodledata` | `/var/www/moodledata` | Archivos subidos por los usuarios y datos de Moodle |
| `clouddbdata` | `/var/lib/mysql` | Base de datos de MySQL |

Mientras no se ejecute `docker compose down -v`, los datos se conservan entre reinicios.


## 9. Referencias

- [Moodle — Sitio oficial](https://moodle.org/)
- [Moodle 4.0 — Installation quick guide](https://docs.moodle.org/400/en/Installation_quick_guide)
- [Moodle 4.0 — Admin quick guide](https://docs.moodle.org/400/en/Admin_quick_guide)
- [Moodle 4.0 — Course homepage](https://docs.moodle.org/400/en/Course_homepage)
- [Run Moodle LMS as a container with Docker Compose](https://seunayolu.hashnode.dev/run-moodle-lms-as-a-container-with-docker-compose)
- [Repositorio de referencia: rcaceres1966/wpress](https://github.com/rcaceres1966/wpress)
- [Docker Compose](https://docs.docker.com/compose/)

---

**Instituto Tecnológico de Mérida — DevSecOps**
