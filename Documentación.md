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
`Name: String` Nombre del usuario <br>`Birthday: Calendar` Fecha de nacimiento | `CREATED (201)` | `BAD_REQUEST(400)` <br> `{"error":"NameEmptyException"}` <br> `{"error":"DateEmptyException"}`

## Obtener la información de un usuario `GET/users/{id}` 
Ejemplo: `GET /users/2`

Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
-- | `OK (200) {"id":2,"name":"Joaquin","birthday":"1991-12-16"}` | `BAD_REQUEST(400)`<br> `{"error":"UserIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`

## Asignar Rol a un usuario para autenticación `POST/authentication` 
Ejemplo: `POST/authentication {1,1}`

Parámetros | Respuesta | Respuesta si<br>_usuario_ no existe
--|--|--
`userId: int` Id del usuario <br>`Rol: Rol` Rol asignado| `CREATED (201)` | `BAD_REQUEST(400)`<br> `{"error":"UserIdNotFoundException"}`

## Eiminar un usuario `DELETE /votes/{id}` 
Ejemplo: `DELETE /votes/1`

Parámetros | Respuesta
--|--
--- | OK (200) {"Name":"Joaquin","active":true} {}`