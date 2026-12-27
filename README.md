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

## Live demo

> **Try the system:** https://mariahbork.github.io/site_biblioteca_senai/

The original is PHP with MySQL, and GitHub Pages serves static files only — it cannot run
PHP. So `bibliotech-main/index.html` is now a **simulator of the screens and the flow**:
three roles (student, librarian, teacher), the catalog with the three titles that exist in
the database, search, student sign-up, login, borrowing and the admin panel.

Nothing of the original PHP was rewritten or deleted. The original entry page is kept as
`index_original.html`.

### What the simulator reproduces

| Original page | What you can do |
|---|---|
| `vitrine.php` | Browse the catalog |
| `busca_livro.php` | Search by title or author |
| `descricao.php` | Open a title and borrow it |
| `cadastro_aluno.php` | Register a student |
| `login_aluno.php` | Sign in |
| `historico_emprestimo.php` | See your own loans |
| `adm.php` | Librarian panel: catalog, students, loans |
| `clube_livro.php` | Book club page, behind the teacher access code |

Test accounts: student `mariah@escola.br` / `1234` · librarian password `admin` ·
teacher access code `121314`.

## Security findings

Recorded here rather than fixed, because a fix means rewriting the data layer of a project
that is coursework — and because the honest record is worth more than a silent rewrite.

**SQL built by concatenation in 17 files.** For example, `busca_livro.php`:

```php
$sql = "SELECT * FROM livros WHERE nome LIKE '%$livroNome%'";
```

Any string typed in the search box becomes part of the query, which is SQL injection by
definition. The fix is `mysqli` or `PDO` with prepared statements and bound parameters.

**Passwords stored and compared in plain text.** `login_process.php` does:

```php
$sql = "SELECT * FROM usuarios WHERE Email = '$email' AND senha = '$senha'";
```

The password is never hashed. The fix is `password_hash()` on sign-up and
`password_verify()` on login.

**Database credentials in the code.** Every file that opens the connection carries
`root` / `root` inline. The fix is an environment file outside the repository.

**No CSRF protection** on the forms that change data.

None of this makes the project useless — it is a course assignment, and the README already
names each of these as something to do differently. It matters because the repository is
public, and someone might reasonably take the code as a model.
