# 🏢 Demo2026 - ERP Empresarial

Sistema ERP (Enterprise Resource Planning) desarrollado con Django, diseñado para la gestión integral de una empresa peruana. Incluye módulos de **Recursos Humanos**, **Inventario** y **Ventas** con control de acceso basado en roles.

---

## 📋 Descripción

Demo2026 es una aplicación web multi-módulo que permite administrar:

- **Usuarios y permisos** con autenticación por email y roles diferenciados.
- **Recursos Humanos**: empleados, contratos, asistencia, ausencias, vacaciones y documentos.
- **Inventario**: productos, proveedores, almacenes, movimientos de stock, ajustes y alertas automáticas.
- **Ventas**: clientes (natural/jurídica), pedidos con detalle, comprobantes (factura/boleta) y generación de reportes.

El sistema está localizado para Perú (DNI, RUC, IGV 18%, soles, distritos peruanos).

---

## 🛠️ Tecnologías

### Backend
| Tecnología | Versión | Propósito |
|---|---|---|
| Python | 3.10+ | Lenguaje de programación |
| Django | 3.2 | Framework web |
| PostgreSQL | 14+ | Base de datos relacional |

### Frontend
| Tecnología | Versión | Propósito |
|---|---|---|
| Bootstrap | 5.3 | Framework CSS |
| Bootstrap Icons | 1.11 | Iconografía |
| Google Fonts | - | Tipografías Inter y Sora |

### Librerías Principales
| Paquete | Propósito |
|---|---|
| `psycopg2-binary` | Adaptador PostgreSQL |
| `Pillow` | Procesamiento de imágenes |
| `openpyxl` | Exportación a Excel (.xlsx) |
| `reportlab` | Generación de reportes PDF |
| `django-model-utils` | Mixin `TimeStampedModel` |
| `Unipath` | Manejo de rutas cross-platform |

---

## ✨ Principales Funcionalidades

### 👤 Gestión de Usuarios
- Autenticación basada en email (sin usuario).
- 5 roles: Administrador, RRHH, Inventario, Empleado, Ventas.
- Registro, edición, cambio de contraseña y listado de usuarios.
- Exportación de usuarios a Excel y PDF.

### 🧑‍💼 Recursos Humanos
- **Departamentos y Cargos**: CRUD completo.
- **Empleados**: datos personales (DNI, foto, género), datos laborales y vinculación a usuario.
- **Contratos**: Indefinido, Plazo Fijo, Prácticas, Locación de Servicios.
- **Asistencia**: registro diario con estados (Presente, Tardanza, Falta, Justificado).
- **Ausencias y Vacaciones**: solicitud con flujo de aprobación (Pendiente → Aprobado/Rechazado).
- **Documentos**: carga de archivos (DNI, CV, Contrato, Certificado, Título) con fechas de vencimiento.
- Exportación de empleados y asistencia a Excel y PDF.

### 📦 Gestión de Inventario
- **Unidades de Medida, Categorías y Almacenes**: configuración base.
- **Proveedores**: con RUC, contacto y dirección.
- **Productos**: código, categoría, proveedor, precios de compra/venta, stock (mínimo/máximo/actual), imágenes.
- **Movimientos**: entrada y salida de stock con precios unitarios y documentos de referencia.
- **Ajustes de Inventario**: ajustes por conteo físico, daño, vencimiento o robo.
- **Alertas automáticas**: Stock Bajo, Sin Stock, Stock Exceso (generadas por signals).
- Exportación de productos y movimientos a Excel y PDF.

### 🛒 Gestión de Ventas
- **Clientes**: Persona Natural (DNI) y Persona Jurídica (RUC).
- **Pedidos**: ciclo de vida completo con detalle inline, cálculo automático de subtotal, IGV (18%) y total.
- **Integración con Inventario**: confirmar un pedido descuenta stock automáticamente.
- **Comprobantes**: Factura (F001) para jurídicas, Boleta (B001) para naturales.
- Exportación de pedidos y comprobantes a Excel; comprobante individual a PDF formateado.

### 🔐 Control de Acceso (RBAC)
- Mixins de permisos por módulo (`RRHHMixin`, `InventarioMixin`, `VentasMixin`).
- Restricción de solo lectura para el rol Empleado.
- Redirección automática según rol al iniciar sesión.

---

## 📁 Estructura del Proyecto

```
demo2026/
├── demo2026/                  # Configuración del proyecto Django
│   ├── settings.py            # Configuración principal
│   ├── urls.py                # URL routing raíz
│   ├── wsgi.py                # Punto de entrada WSGI
│   └── asgi.py                # Punto de entrada ASGI
│
├── applications/              # Apps de Django
│   ├── home/                  # Página principal / Landing
│   ├── users/                 # Autenticación y gestión de usuarios
│   │   ├── forms.py           # Formularios de login, registro, etc.
│   │   ├── managers.py        # UserManager personalizado (por email)
│   │   └── mixins.py          # Mixins de permisos RBAC
│   ├── rrhh/                  # Recursos Humanos
│   │   ├── forms.py           # Formularios de RRHH
│   │   ├── managers.py        # QuerySets personalizados
│   │   ├── services.py        # Lógica de negocio (AusenciaService, VacacionesService)
│   │   └── utils.py           # Utilidades de exportación Excel/PDF
│   ├── inventario/            # Gestión de Inventario
│   │   ├── forms.py           # Formularios de inventario
│   │   ├── managers.py        # QuerySets personalizados
│   │   ├── services.py        # InventarioService, AlertaService
│   │   ├── signals.py         # Signals para alertas de stock
│   │   └── utils.py           # Utilidades de exportación
│   └── ventas/                # Gestión de Ventas
│       ├── forms.py           # Formularios de ventas
│       ├── managers.py        # QuerySets personalizados
│       ├── services.py        # PedidoService, ComprobanteService
│       └── utils.py           # Utilidades de exportación
│
├── templates/                 # Plantillas HTML
│   ├── base.html              # Layout maestro (sidebar, topbar)
│   ├── index.html             # Página de inicio
│   ├── users/                 # 6 plantillas
│   ├── rrhh/                  # 16 plantillas
│   ├── inventario/            # 14 plantillas
│   └── ventas/                # 9 plantillas
│
├── media/                     # Archivos subidos por el usuario
├── static/                    # Archivos estáticos (CSS, JS)
├── seed_data.py               # Script de carga de datos de prueba
├── requeriments.txt           # Dependencias de Python
├── manage.py                  # Script de gestión de Django
└── .env                       # Variables de entorno (no versionado)
```

---

## 📦 Requisitos

- **Python** 3.10 o superior
- **PostgreSQL** 14 o superior
- Sistema operativo: Windows, Linux o macOS

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/demo2026.git
cd demo2026
```

### 2. Crear y activar el entorno virtual

```bash
python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Instalar dependencias

```bash
pip install -r requeriments.txt
```

### 4. Crear la base de datos en PostgreSQL

```sql
CREATE DATABASE db_demo2026;
```

### 5. Configurar variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
# Django
SECRET_KEY=tu-clave-secreta-aqui
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost

# Base de datos
DB_NAME=db_demo2026
DB_USER=tu_usuario_db
DB_PASSWORD=tu_contraseña_db
DB_HOST=localhost
DB_PORT=5432
```

### 6. Ejecutar migraciones

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Crear superusuario

```bash
python manage.py createsuperuser
```

### 8. (Opcional) Cargar datos de prueba

```bash
python manage.py shell -c "exec(open('seed_data.py', encoding='utf-8-sig').read())"
```

> Esto crea ~50 usuarios, ~100 empleados, ~100 productos, ~100 pedidos y más. Contraseña por defecto: `admin`.

---

## 🔧 Variables de Entorno

| Variable | Descripción | Ejemplo |
|---|---|---|
| `SECRET_KEY` | Clave secreta de Django (genera una nueva en producción) | `django-insecure-...` |
| `DEBUG` | Modo depuración (`True`/`False`) | `True` |
| `ALLOWED_HOSTS` | Dominios permitidos separados por coma | `127.0.0.1,localhost` |
| `DB_NAME` | Nombre de la base de datos PostgreSQL | `db_demo2026` |
| `DB_USER` | Usuario de PostgreSQL | `postgres` |
| `DB_PASSWORD` | Contraseña de PostgreSQL | `********` |
| `DB_HOST` | Host de PostgreSQL | `localhost` |
| `DB_PORT` | Puerto de PostgreSQL | `5432` |

---

## ▶️ Ejecutar en Desarrollo

```bash
python manage.py runserver 8000
```

Accede a:

| URL | Descripción |
|---|---|
| `http://127.0.0.1:8000/` | Página principal |
| `http://127.0.0.1:8000/login/` | Inicio de sesión |
| `http://127.0.0.1:8000/admin/` | Panel de administración Django |
| `http://127.0.0.1:8000/rrhh/` | Dashboard de Recursos Humanos |
| `http://127.0.0.1:8000/inventario/` | Dashboard de Inventario |
| `http://127.0.0.1:8000/ventas/` | Dashboard de Ventas |

---

## 🌐 Despliegue en Producción

### Configuración recomendada

1. **WSGI Server**: Gunicorn (Linux) o waitress (Windows)
2. **Reverse Proxy**: Nginx o Apache
3. **SSL/HTTPS**: Certificado Let's Encrypt o similar

```bash
# Ejemplo con Gunicorn
pip install gunicorn
gunicorn demo2026.wsgi:application --bind 0.0.0.0:8000
```

### Configuración de Nginx (ejemplo)

```nginx
server {
    listen 443 ssl;
    server_name tu-dominio.com;

    ssl_certificate     /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location /static/ {
        alias /ruta/proyecto/staticfiles/;
    }

    location /media/ {
        alias /ruta/proyecto/media/;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Checklist de producción

- [ ] Establecer `DEBUG=False`
- [ ] Generar una `SECRET_KEY` segura y única
- [ ] Configurar `ALLOWED_HOSTS` con tu dominio
- [ ] Recopilar archivos estáticos: `python manage.py collectstatic`
- [ ] Configurar HTTPS y headers de seguridad

---

## 📊 Datos de Prueba

El script `seed_data.py` genera un conjunto completo de datos demo:

| Entidad | Cantidad |
|---|---|
| Usuarios | ~50 |
| Departamentos | 7 |
| Cargos | ~25 |
| Empleados | ~100 |
| Contratos | Múltiples por empleado |
| Registros de asistencia | ~1,800 (30 días × 60 empleados) |
| Productos | ~100 |
| Movimientos de stock | ~500 |
| Clientes | ~100 (50 naturales + 50 jurídicas) |
| Pedidos | ~100 |

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**.

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
