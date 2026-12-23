# Chat_Ruby_on_Rails

Aplicación inicial de Rails 8.1 con Ruby 3.4.13 y SQLite.

## Arranque en desarrollo

Desde la carpeta del proyecto, ejecuta `bin/rails server` y abre
[http://localhost:3000](http://localhost:3000). Para detener el servidor,
pulsa Ctrl+C.

Rails muestra su página de bienvenida en desarrollo mientras no haya una
ruta raíz definida en `config/routes.rb`.

## Preparación en un equipo nuevo

Con Ruby y Bundler instalados, ejecuta desde la carpeta del proyecto lo siguiente.

```sh
bundle config set --local path vendor/bundle
bundle install
bin/rails db:prepare
```


## Comandos Docker

| Comando | Función |
|---|---|
| docker compose up -d | Crear y arrancar los servicios |
| docker compose stop | Detener los servicios |
| docker compose start | Arrancar servicios detenidos |
| docker compose restart | Reiniciar los servicios |
| docker compose ps | Consultar el estado |
| docker compose logs | Consultar los registros |
| docker compose logs -f | Seguir los registros en tiempo real |
| docker compose down | Eliminar los contenedores conservando los volúmenes |


## Comandos MongoDB

| Operación | Comando |
|---|---|
| Listar bases de datos | show dbs |
| Seleccionar base de datos | use nombre |
| Consultar base actual | db |
| Listar colecciones | show collections |
| Listar usuarios | show users |
| Insertar documento | db.users.insertOne({...}) |
| Insertar varios documentos | db.users.insertMany([...]) |
| Consultar documentos | db.users.find() |
| Consultar un documento | db.users.findOne({...}) |
| Contar documentos | db.users.countDocuments() |
| Modificar documento | db.users.updateOne(...) |
| Eliminar documento | db.users.deleteOne({...}) |
| Consultar índices | db.users.getIndexes() |
| Salir | exit |