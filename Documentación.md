# Introducción
> Gestión de registro de usuarios para autenticación en base a roles.
>
>Esta aplicación permitirá crear usuarios y autenticar los mismos dependiendo de su rol.

## Entities
A continuación presentamos el diagrama de clases del paquete de entidades:  
![api-architecture-simulation-theme-entities](https://raw.githubusercontent.com/joaquin-z/APAW-ECP2-JOAQUIN/develop/docs/ECP-authetication-user.png)

# API Rest
## Crear un nuevo usuario `POST /users` 
> Crea un usuario nuevo activo por defecto, pero no llamadas con nombre o fecha de nacimiento vacío

Ejemplo: `POST /users  {Joaquin,1991-12-16}`

 Entrada | Respuesta | Respuesta por nombre o fecha vacía
--|--|--
`Name: String` Nombre del usuario <br>`Birthday: Calendar` Fecha de nacimiento | `CREATED (201)` | `BAD_REQUEST(400)` <br> `{"error":"NameFieldNotFoundException"}` <br> `{"error":"BirthdayFieldNotFoundException"}`