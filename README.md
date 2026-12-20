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
