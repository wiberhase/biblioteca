# Biblioteca · Sistema de préstamo de libros

Aplicación web para gestionar el **préstamo de libros**, desarrollada con **Laravel 12** siguiendo el patrón **MVC**. Incluye registro e inicio de sesión con **Laravel Breeze**, roles de usuario y vistas con **Blade y Tailwind CSS**.

## Funciones

- Registro, inicio de sesión y edición de perfil (Laravel Breeze).
- Roles **admin** y **user**.
- Panel con el catálogo de libros y los préstamos del usuario.
- Alta de libros (administrador).
- Solicitud de préstamos y registro de devoluciones.

## Tecnologías

- PHP 8.2 + Laravel 12
- Laravel Breeze (autenticación)
- Blade + Tailwind CSS + Vite
- MySQL (Eloquent ORM y migraciones)

## Modelo de datos

| Modelo | Descripción |
|---|---|
| `User` | Usuario con rol `admin` o `user` |
| `Book` | Libro del catálogo |
| `Loan` | Préstamo de un libro a un usuario, con su devolución |

## Cómo ejecutarlo

```bash
composer install
npm install && npm run build
cp .env.example .env        # configura la base de datos
php artisan key:generate
php artisan migrate
php artisan serve
```

## Autor

**José Francisco Torres Blanquel** · Estudiante de Ingeniería en TI (UPVT) · [Portafolio](https://wiberhase.github.io) · [LinkedIn](https://www.linkedin.com/in/josefranciscotorresblanquel/)
