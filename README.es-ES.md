

# SHOWROOM API

API no oficial de SHOWROOM

### Uso de Endpoints

----

### Endpoint de Autenticación

| Verbos HTTP | Endpoints | Acción |
| --- | --- | --- |
| POST | /api/login | Iniciar sesión en una cuenta de usuario existente |
| POST | /api/register | Registrarse para crear una nueva cuenta de usuario |


### Endpoint de Transmisiones en Vivo

| Verbos HTTP | Endpoints | Acción |
| --- | --- | --- |
| POST | /api/live/comment | Comentar en la transmisión en vivo |
| POST | /api/live/send_gift | Regalar estrellas en la transmisión en vivo |
| POST | /api/live/bulk_gift | Regalar todas las estrellas en la transmisión en vivo |

### Endpoint de Salas

| Verbos HTTP | Endpoints | Acción |
| --- | --- | --- |
| POST | /api/room/follow | Seguir la sala |
| POST | /api/room/followed_rooms | Obtener todas las salas seguidas |

### Endpoint de Perfil

| Verbos HTTP | Endpoints | Acción |
| --- | --- | --- |
| POST | /api/profile/user | Obtener el perfil del usuario actual |
| POST | /api/profile/detail | Obtener los detalles del perfil del usuario actual |
| POST | /api/profile/update_profile | Editar el perfil del usuario actual |
| POST | /api/profile/update_avatar | Editar el avatar del usuario actual |
| POST | /api/profile/get_avatar | Obtener todos los avatares disponibles |


### Proyectos Destacados
----

* JKT48 Showroom  

https://jkt48-showroom.vercel.app/
