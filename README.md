# Versus App

Aplicación web en Django y React para gestionar créditos (coins) con revisión manual de comprobantes. En la demostración, el usuario selecciona la cantidad, ve un QR simulado y adjunta una imagen. La transacción queda pendiente hasta que un administrador la aprueba o la rechaza. Si se aprueba, el saldo del usuario aumenta.

## Características

### Para Usuarios
- **Sistema de Autenticación**: Registro e inicio de sesión con email
- **Compra de Coins**: Interfaz intuitiva para comprar coins (S/. 2.00 por coin)
- **QR de Pago**: Modal con QR simulado para Yape
- **Subida de Comprobantes**: Carga de imágenes de comprobantes de pago
- **Historial de Transacciones**: Vista completa del estado de todas las transacciones
- **Balance de Coins**: Visualización en tiempo real del saldo disponible

### Para Administradores
- **Panel de Administración**: Gestión de todas las transacciones del sistema
- **Aprobación/Rechazo**: Proceso manual de verificación de pagos
- **Filtros por Estado**: Visualización filtrada por transacciones pendientes, aprobadas o rechazadas
- **Notas de Administrador**: Comentarios opcionales al rechazar transacciones
- **Seguridad**: Solo usuarios con permisos de administrador pueden acceder

## Tecnologías Utilizadas

### Backend
- **Django 4.2**: Framework web de Python
- **Django REST Framework**: API REST
- **SQLite**: Base de datos (configurable para producción)
- **Django CORS Headers**: Manejo de CORS para frontend

### Frontend
- **React 19**: Biblioteca de JavaScript
- **TypeScript**: Tipado estático
- **Tailwind CSS**: Framework de CSS
- **Lucide React**: Iconos
- **Axios**: Cliente HTTP

## Instalación y Configuración

### Prerrequisitos
- Python 3.8+
- Node.js compatible con Vite 7 y npm

### Backend

Desde la raíz del repositorio, crea un entorno virtual local e instala las dependencias. Ejecuta Django en el puerto 8001, que es el que usa la configuración de desarrollo del frontend.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 8001
```

### Frontend

En otra terminal, desde la raíz del repositorio:

```bash
cd frontend
npm ci
npm run dev
```

Abre la URL que imprime Vite. El archivo [api.ts](frontend/src/config/api.ts) usa `http://localhost:8001` en desarrollo y permite cambiar la URL mediante `VITE_API_BASE_URL`.

## Uso del Sistema

### Flujo de Usuario Normal

1. **Registro/Login**: Crear cuenta o iniciar sesión
2. **Seleccionar Cantidad**: Elegir cuántos coins comprar (1-1000)
3. **Modal de Pago**: Ver QR simulado y total a pagar
4. **Subir Comprobante**: Cargar imagen del comprobante de Yape
5. **Esperar Aprobación**: La transacción queda en estado "Pendiente"
6. **Recibir Coins**: Una vez aprobada por admin, los coins se suman al balance

### Flujo de Administrador

1. **Acceso al Panel**: Solo usuarios con `is_staff=True` ven la pestaña "Administración"
2. **Revisar Transacciones**: Ver todas las transacciones pendientes
3. **Verificar Comprobantes**: Revisar las imágenes subidas por los usuarios
4. **Aprobar/Rechazar**: Tomar decisión sobre cada transacción
5. **Agregar Notas**: Comentarios opcionales al rechazar

## Estructura del Proyecto

```
versus-app/
├── api/                    # App principal de Django
│   ├── models.py          # Modelos: User, UserProfile, Transaction
│   ├── serializers.py     # Serializers para API
│   ├── views.py           # Vistas de la API
│   └── admin.py           # Configuración del admin de Django
├── backend/               # Configuración de Django
│   ├── settings.py        # Configuración del proyecto
│   └── urls.py            # URLs principales
├── frontend/              # Aplicación React
│   ├── src/
│   │   ├── components/    # Componentes React
│   │   ├── contexts/      # Contextos (Auth, Coins)
│   │   └── App.tsx        # Componente principal
│   └── package.json
└── manage.py              # Script de gestión de Django
```

## API Endpoints

### Autenticación
- `POST /api/auth/register/` - Registro de usuario
- `POST /api/auth/login/` - Inicio de sesión
- `POST /api/auth/logout/` - Cerrar sesión
- `GET /api/auth/profile/` - Obtener perfil del usuario

### Coins y Transacciones
- `GET /api/coins/` - Obtener balance de coins
- `POST /api/transactions/` - Crear nueva transacción
- `GET /api/transactions/history/` - Historial de transacciones del usuario

### Administración (Solo Admin)
- `GET /api/admin/transactions/` - Todas las transacciones
- `PUT /api/admin/transactions/{id}/approve/` - Aprobar transacción
- `PUT /api/admin/transactions/{id}/reject/` - Rechazar transacción

## Seguridad

### Medidas Implementadas
- **Autenticación por Token**: Tokens JWT para sesiones
- **Autorización por Roles**: Solo admins pueden aprobar/rechazar
- **Validación de Datos**: Validación en frontend y backend
- **Transacciones Atómicas**: Operaciones de base de datos seguras
- **CORS Configurado**: Solo dominios autorizados

### Permisos
- **Usuarios Normales**: Solo pueden ver sus propias transacciones
- **Administradores**: Pueden ver y gestionar todas las transacciones
- **Superusuarios**: Acceso completo al sistema

## Configuración de Producción

### Variables de Entorno
```bash
DEBUG=False
SECRET_KEY=your-secret-key
ALLOWED_HOSTS=your-domain.com
DATABASE_URL=your-database-url
```

### Base de Datos
Para producción, se recomienda usar PostgreSQL:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'your_db_name',
        'USER': 'your_db_user',
        'PASSWORD': 'your_db_password',
        'HOST': 'your_db_host',
        'PORT': '5432',
    }
}
```

### Archivos Media
Configurar almacenamiento de archivos para producción:
```python
MEDIA_URL = '/media/'
MEDIA_ROOT = '/path/to/media/files/'
```

## Contribución

1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## Soporte

Para soporte técnico o preguntas, contactar a través de:
- Email: support@versus-app.com
- Issues: GitHub Issues
- Documentación: Wiki del proyecto
