# Bibliotech — Online Library

A library management system in **PHP and MySQL**, built for a public school during the
Systems Development technical course. It has two sides: a public catalog where students
browse and borrow, and an admin panel where staff manage the whole collection.

## What it does

**For students**
- Sign up and log in
- Browse and search the book catalog
- Request a loan and check personal history
- See featured titles on the showcase page

**For staff**
- Admin login separate from the student login
- Register books and manage the catalog
- Register students and teachers
- Approve and track loans, with return history
- Run a book club page

## Database

The schema lives in `bibliotech_1.sql`. It covers users (students, teachers, staff), the
book catalog with availability, and the loan history that links a user to a title with
dates.

## How to run

Needs **PHP 7.4 or above** and **MySQL** (or MariaDB). A local stack such as XAMPP,
Laragon or `php -S` with an external MySQL works.

```bash
git clone https://github.com/MariahBork/site_biblioteca_senai.git
cd site_biblioteca_senai/bibliotech-main

# create the database and load the schema
mysql -u root -p -e "CREATE DATABASE bibliotech;"
mysql -u root -p bibliotech < bibliotech_1.sql
```

Then configure the connection in the PHP files that open the database, and serve the
folder:

```bash
php -S localhost:8000
```

Open `http://localhost:8000/index.html`.

## Structure

```
bibliotech-main/
├── bibliotech_1.sql          database schema
├── index.html                entry page
├── login_*.php               student and teacher login
├── cadastro_*.php            student, teacher and book registration
├── livros.php                catalog
├── busca_livro.php           search
├── emprestados.php           active loans
├── historico_*.php           loan history
├── editar_*.php              edit records
├── excluir_*.php             delete records
├── adm.php                   admin panel
├── css/  js/  img/           assets
└── uploads/                  book cover uploads
```

## Design decisions

**Separate flows for each role.** Admin, teacher and student each have their own login
and their own set of pages, rather than one page that decides what to show. At this size
it would be cleaner to have a single session check and render different menus from it.

**One PHP file per action.** Create, edit and delete each have their own file, following
the classic PHP structure. A router with controllers would be the modern equivalent.

**Plain PHP without a framework.** The point of the course was the language itself, so
there is no Laravel or Symfony here — the SQL, sessions and form handling are all
explicit.

## What I would do differently

- **Use prepared statements everywhere.** Concatenating values into SQL strings is the
  main security risk in a project like this; `mysqli` or `PDO` with bound parameters
  removes it.
- **Hash passwords with `password_hash()`.** Storing them in plain text is not acceptable
  even for coursework.
- **Move credentials out of the code** into an environment file, so the repository never
  contains a database password.
- **Add CSRF protection** to the forms that change data.

---

**Author:** Mariah Bork · Computer Science, Univali

*Group assignment from the Systems Development technical course (SENAI).*
