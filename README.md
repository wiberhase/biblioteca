# Biblioteca · Sistema de préstamo de libros

![Laravel 12](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat&logo=laravel&logoColor=white) ![PHP 8.2](https://img.shields.io/badge/PHP_8.2-777BB4?style=flat&logo=php&logoColor=white) ![Breeze](https://img.shields.io/badge/Breeze-FF2D20?style=flat&logo=laravel&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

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

```mermaid
erDiagram
  USER ||--o{ LOAN : "solicita"
  BOOK ||--o{ LOAN : "se presta en"
```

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
