# Laravel API Template with Sanctum and Blueprint

Una plantilla de Laravel preconfigurada para desarrollar APIs RESTful con autenticación Sanctum y generación de código automatizada mediante Laravel Blueprint.

## 🚀 Características

- **Laravel 12** - El mejor framework 😉
- **Sanctum** - Sistema de autenticación
- **Laravel Blueprint** - Generador de código desde esquemas
- **Migraciones y Seeders** - Base de datos preconfigurada con un usuario admin

## 📋 Prerrequisitos

- PHP 8.1 o superior
- Composer
- MySQL/PostgreSQL/SQLite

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

En el archivo `draft.yaml` en la raíz del proyecto:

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
6. Testear endpoints

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

**¿Problemas?** Revisa la documentación oficial o abre un issue en el repositorio.
