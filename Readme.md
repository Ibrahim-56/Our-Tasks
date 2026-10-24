# Our Tasks

A PHP and MySQL task-management application with administrative and employee workflows.

## Features represented in the source

- User and task management
- Create, edit, and delete task workflows
- Employee task views
- Profile and notification pages
- Database connection through PHP

## Local setup

1. Install XAMPP and start Apache and MySQL.
2. Copy the repository into the XAMPP `htdocs` directory.
3. Create the database schema required by the PHP pages. No database export is currently included in this repository.
4. Configure the database connection for your local environment.
5. Open the project through `http://localhost/<folder-name>/`.

## Security and reproducibility

- Do not deploy with default or weak credentials.
- Keep local database credentials out of version control.
- Review authentication, authorization, SQL handling, and error reporting before using real data.
- A clean setup and test procedure should be documented once the database schema and application behavior have been verified.

This is a portfolio/demo application; no production deployment is implied.
