# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

ERP monolítico en Django 3.2 (no usar APIs de versiones posteriores) con plantillas renderizadas en servidor (Bootstrap 5), localizado para Perú: DNI/RUC, soles, IGV 18 %. Las apps `users`, `home`, `rrhh`, `inventario` y `ventas` están en `applications/`. El dominio, la interfaz y los comentarios están en español.

## Comandos

Desde la raíz del repositorio:

```bash
python -m pip install -r requeriments.txt   # el nombre del archivo es así
python manage.py migrate
python manage.py createsuperuser            # pide email y full_name
python manage.py runserver 8000
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test
python manage.py test applications.ventas
python manage.py test applications.ventas.tests.NombreClase.test_metodo
python manage.py shell -c "exec(open('seed_data.py', encoding='utf-8-sig').read())"
```

- Los `tests.py` solo contienen la plantilla inicial: que las pruebas pasen no demuestra nada sobre regresiones.
- No hay lint, comprobación de tipos ni CI configurados.
- `seed_data.py` escribe un volumen grande de datos aleatorios; no es una verificación.
- `activar demo2026.bat` usa rutas fijas de Windows y un entorno virtual fuera del repositorio.

## Configuración

- PostgreSQL es la única base de datos: `DB_NAME`, `DB_USER`, `DB_PASSWORD` y, opcionalmente, `DB_HOST` y `DB_PORT`. Las pruebas necesitan permiso para crear bases de datos.
- `demo2026/settings.py` lee el `.env` de la raíz a mano con `os.environ.setdefault`: ganan las variables ya definidas en el proceso, y no se quitan comillas ni se interpolan valores.
- `ALLOWED_HOSTS` es necesario (por ejemplo `127.0.0.1,localhost`); sin él queda `['']` y Django rechaza las peticiones.
- Al contrario de lo que dice el README, `settings.py` reasigna `SECRET_KEY` y `DEBUG=True` más abajo, así que sus valores del entorno se ignoran.
- `FORZAR_HTTPS` (activa si no se define) controla `SECURE_SSL_REDIRECT` y las cookies seguras. En desarrollo local usar `FORZAR_HTTPS=False` en `.env`, porque `runserver` solo sirve HTTP; no definirla así en el servidor. `SECURE_PROXY_SSL_HEADER` supone un proxy que termina TLS.
- `STATICFILES_DIRS` apunta a `static/`, que no existe. Las plantillas están en `templates/` y los archivos subidos en `media/`.

## Arquitectura

Cada módulo de negocio reparte responsabilidades así:

- `views.py`: vistas genéricas basadas en clases, protegidas por el mixin del módulo.
- `services.py`: operaciones que cambian estado, como métodos estáticos con `transaction.atomic`.
- `managers.py`: consultas reutilizables (`Pedido.objects.pendientes()`, etc.).
- `utils.py`: exportaciones a Excel (`openpyxl`) y PDF (`reportlab`). En `users` están dentro de `views.py`.

`demo2026/urls.py` incluye todas las apps con prefijo vacío: las rutas y los namespaces (`users_app`, `ventas_app`, …) están en `applications/*/urls.py`. Los modelos de negocio usan `TimeStampedModel`; al guardar con `update_fields`, incluir `'modified'` para que la fecha se actualice.

## Inventario y ventas

- Las existencias solo se cambian mediante `InventarioService`, que registra el movimiento o ajuste y actualiza el producto. Crear un `Movimiento` directamente no actualiza existencias.
- `PedidoService.confirmar_pedido` descuenta existencias usando el primer almacén activo.
- `ComprobanteService.emitir_comprobante` exige un pedido confirmado, copia detalles y totales, y marca el pedido como entregado.
- Anular un pedido o un comprobante solo cambia el estado; no repone existencias.
- Los totales no se recalculan solos: tras modificar detalles, llamar a `pedido.calcular_totales()`, o crear el pedido con `PedidoService.crear_pedido`.
- La numeración de pedidos y comprobantes se calcula leyendo el último registro, sin bloqueo: no es segura ante concurrencia.
- Las alertas de stock salen de los servicios y de una señal `post_save` de `Movimiento` (cargada en `InventarioConfig.ready()`). La señal se ejecuta antes de que el servicio actualice `stock_actual`, así que evalúa el stock anterior.

## Usuarios y permisos

- `users.User` se autentica con email, sin username. Los roles son constantes de texto en `User`, no grupos de Django.
- Los permisos por módulo están en `applications/users/mixins.py`. `BasePermisoMixin` da acceso total a superusuarios y al rol Administrador; el resto se filtra con `occupations_permitidas`.
- `solo_lectura` bloquea al rol Empleado solo por método HTTP (`POST`, `PUT`, `DELETE`). Hay acciones que cambian estado por `GET` (confirmar y anular en `ventas`), así que una vista nueva que modifique datos debe usar `POST`.
- Al añadir o cambiar un rol, revisar también la redirección de `LoginUser` y los diccionarios `roles` escritos a mano en los reportes de `users/views.py`.
