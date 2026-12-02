# Plataforma de reservas turísticas

Aplicación web para gestionar reservas turísticas. El backend está hecho con Java y Spring Boot, y el frontend está separado del backend y se comunica con él por medio de una API REST.

El objetivo fue construir un sistema completo que ayudara a organizar los procesos de una reserva, separando la interfaz de la lógica del sistema.

## Estructura

El proyecto está dividido en dos partes:

- **backend/**: API en Spring Boot con la lógica de negocio y el acceso a datos.
- **frontend/**: interfaz de usuario que consume la API.

El backend está organizado en capas (controladores, servicios, repositorios y modelos) para mantener el código ordenado y fácil de modificar.

## Qué permite hacer

- Consultar los servicios o destinos turísticos disponibles.
- Crear, consultar, modificar y cancelar reservas.
- Administrar la información de los clientes.

## Tecnologías

- Java y Spring Boot
- Spring Data JPA
- Maven
- Base de datos relacional
- Git y GitHub

## Cómo ejecutarlo

Necesitas JDK 17 o superior y Maven.

**Backend**

```bash
git clone https://github.com/tu-usuario/plataforma-reservas.git
cd plataforma-reservas/backend
mvn spring-boot:run
```

Antes de correrlo, configura la conexión a tu base de datos en `src/main/resources/application.properties`. La API queda disponible en `http://localhost:8080`.

**Frontend**

Las instrucciones para levantar la interfaz están en la carpeta `frontend/`.

## Qué aprendí

- Construir una API REST con Spring Boot.
- Organizar un backend por capas.
- Trabajar con persistencia de datos usando JPA.
- Conectar un frontend independiente con una API.

## Mejoras pendientes

- Autenticación y roles de usuario.
- Documentación de la API con Swagger.
- Pruebas unitarias y de integración.

## Autor
Eilin Carrillo estudiante de Ingeniería de Software LinkedIn:linkedin.com/in/eilin-alexandra-carrillo-quintero Correo: eilincarrillo06@gmail.com

Tu Nombre — estudiante de Ingeniería de Software
LinkedIn: linkedin.com/in/tu-perfil
Correo: tu-correo@ejemplo.com
