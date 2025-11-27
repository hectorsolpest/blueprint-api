# Laravel API Template with Sanctum and Blueprint

Una plantilla de Laravel preconfigurada para desarrollar APIs RESTful con autenticación Sanctum y generación de código automatizada mediante Laravel Blueprint.

## 🚀 Características

- **Laravel 12** - El framework PHP más elegante
- **Sanctum** - Sistema de autenticación para APIs y SPA
- **Laravel Blueprint** - Generador de código desde esquemas
- **API RESTful** - Estructura lista para desarrollo de APIs
- **Migraciones y Seeders** - Base de datos preconfigurada

## 📋 Prerrequisitos

- PHP 8.1 o superior
- Composer
- MySQL/PostgreSQL/SQLite
- Node.js (opcional, para assets)

## ⚡ Instalación Rápida

1. **Clonar el proyecto:**
```bash
git clone [url-del-repositorio]
cd [nombre-del-proyecto]
```

2. **Instalar dependencias:**
```bash
composer install
```

3. **Configurar entorno:**
```bash
cp .env.example .env
php artisan key:generate
```

4. **Configurar base de datos en `.env`:**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nombre_base_datos
DB_USERNAME=usuario
DB_PASSWORD=contraseña
```

5. **Ejecutar migraciones:**
```bash
php artisan migrate
```

6. **Instalar Sanctum:**
```bash
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

## 🛠️ Uso de Laravel Blueprint

### ¿Qué es Laravel Blueprint?

Laravel Blueprint es una herramienta que genera código Laravel (modelos, migraciones, controladores, factories, etc.) a partir de un archivo de esquema YAML. Acelera el desarrollo eliminando código repetitivo.

### Ejemplo de esquema Blueprint

Crea un archivo `draft.yaml` en la raíz del proyecto:

```yaml
models:
  Post:
    title: string:400
    content: longtext
    published_at: nullable timestamp
    user_id: id:user
    
  Comment:
    post_id: id:post
    user_id: id:user
    content: text
    approved: boolean:default(false)

controllers:
  Post:
    resource: api
    index:
      query: all
      render: post.index with:posts
      
  Comment:
    resource: api
    except: ['create', 'edit']
```

### Generar código con Blueprint

```bash
# Generar todo el código del draft
php artisan blueprint:build

# Solo generar modelos y migraciones
php artisan blueprint:build --only=models,migrations

# Ver preview sin ejecutar
php artisan blueprint:build --dry-run
```

### Estructura generada por Blueprint

- ✅ **Modelos** con relaciones y fillable attributes
- ✅ **Migraciones** con relaciones foreign key
- ✅ **Controladores** API Resource
- ✅ **Factories** para testing
- ✅ **Seeders** para datos de prueba
- ✅ **Requests** de validación

## 🔐 Autenticación con Sanctum

### Configuración

Las rutas de autenticación ya están configuradas en `routes/api.php`:

```php
Route::post('/register', [AuthController::class, 'register']);
Route::post('/login', [AuthController::class, 'login']);
Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth:sanctum');
Route::get('/user', [AuthController::class, 'user'])->middleware('auth:sanctum');
```

### Uso en cliente

**Registro:**
```bash
curl -X POST http://localhost:8000/api/register \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"name":"Usuario","email":"user@test.com","password":"password","password_confirmation":"password"}'
```

**Login:**
```bash
curl -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"email":"user@test.com","password":"password"}'
```

**Acceso protegido:**
```bash
curl -X GET http://localhost:8000/api/user \
  -H "Authorization: Bearer [token]" \
  -H "Accept: application/json"
```

## 📁 Estructura del Proyecto

```
├── app/
│   ├── Http/
│   │   ├── Controllers/   # Controladores de la API
│   │   └── Resources/     # API Resources
│   ├── Models/           # Modelos Eloquent
│   └── Providers/        # Service Providers
├── database/
│   ├── factories/        # Factories para testing
│   ├── migrations/       # Migraciones de BD
│   └── seeders/         # Seeders de datos
├── routes/
│   └── api.php          # Rutas de la API
└── draft.yaml           # Esquema Blueprint
```

## 🧪 Testing

```bash
# Ejecutar tests
php artisan test

# Ejecutar tests con cobertura
php artisan test --coverage
```

## 📚 Documentación Oficial

- [Laravel Documentation](https://laravel.com/docs)
- [Laravel Sanctum](https://laravel.com/docs/sanctum)
- [Laravel Blueprint](https://blueprint.laravelshift.com/)
- [API Resources](https://laravel.com/docs/eloquent-resources)

## 🎯 Flujo de Trabajo Recomendado

1. Diseñar esquema de base de datos en `draft.yaml`
2. Generar código con `php artisan blueprint:build`
3. Revisar y ajustar código generado si es necesario
4. Ejecutar migraciones: `php artisan migrate`
5. Desarrollar lógica de negocio específica
6. Testear endpoints con Postman/Insomnia

## 🤝 Contribución

1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

**¿Problemas?** Revisa la documentación oficial o abre un issue en el repositorio.
