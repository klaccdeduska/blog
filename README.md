# mm24blog

A Laravel blog that uses MariaDB. Docker Compose runs the database, and PHP runs the application on your computer. The steps below use Windows PowerShell, with alternatives where macOS and Linux differ.

## 1. Install VS Code and Git

Run the installers for your operating system. On Windows, select **Add to PATH** in the VS Code installer and keep the Git installer option that makes Git available from the command line.

- [VS Code download](https://code.visualstudio.com/download)
- [Git installers](https://git-scm.com/downloads)

## 2. Clone the repository

Open a new terminal in the folder where you want to keep the project. The clone creates a folder named `blog`.

```sh
git clone https://github.com/klaccdeduska/blog.git
cd blog
code .
```

If the `code` command is unavailable, open VS Code and select **File → Open Folder**, then choose the `blog` folder.

## 3. Install PHP 8.5

On 64-bit Windows, download the **x64 Non Thread Safe** PHP 8.5 ZIP and extract it to `C:\php`, so that `C:\php\php.exe` exists. Install the Visual C++ Redistributable linked on the PHP downloads page if it is missing. Search Windows for **Edit environment variables for your account**, edit the user **Path**, and add `C:\php`. Open a new terminal. [PHP for Windows](https://www.php.net/downloads.php?os=windows)

On macOS or Linux, use the PHP installation instructions for your operating system and install PHP 8.5 with CLI support. [PHP installation manual](https://www.php.net/manual/en/install.php)

```sh
php -v
php --ini
```

## 4. Configure PHP extensions

Edit the file shown as **Loaded Configuration File** by `php --ini`. If it shows `(none)` for the Windows ZIP installation, create the configuration file from the supplied development template.

```powershell
Copy-Item C:\php\php.ini-development C:\php\php.ini
```

In the Windows `php.ini`, set `extension_dir` to the directory containing the extension DLLs. Find the following extension lines and remove the leading `;` to enable them. Keep only one active entry for each extension.

```ini
extension_dir = "C:\php\ext"
extension=curl
extension=fileinfo
extension=mbstring
extension=openssl
extension=pdo_mysql
extension=zip
```

Laravel connects to MariaDB through `pdo_mysql`. PDO and the XML modules (`dom`, `libxml`, `xml`, and `xmlwriter`) are included in the standard Windows build. On macOS and Linux, use your PHP distribution's matching extension packages if any modules are missing. Check the active configuration and loaded modules after editing.

```sh
php --ini
php -m
```

## 5. Install Composer

On Windows, run **Composer-Setup.exe** and select `C:\php\php.exe` when asked for the PHP executable. On macOS or Linux, follow the command-line installation instructions and put Composer on your PATH. Open a new terminal and check the installation. [Composer installation instructions](https://getcomposer.org/doc/00-intro.md#installation-windows)

```sh
composer -V
```

## 6. Install Bun, Node.js, and Docker Compose

Install Bun. In Windows PowerShell, run the official installer below. On macOS or Linux, use the installer for your platform. [Bun installation instructions](https://bun.com/docs/installation)

```powershell
irm https://bun.sh/install.ps1 | iex
```

Install **Node.js 24 LTS** for the development tools. [Node.js download](https://nodejs.org/en/download)

Install Docker Desktop on Windows or macOS and start it. On Windows, follow the installer prompts to enable WSL 2 if required. On Linux, install Docker Desktop or Docker Engine with the Compose plugin and start Docker. Open a new terminal and verify the tools and the Docker connection. [Docker Desktop installation](https://docs.docker.com/desktop/setup/install/), [Docker Compose installation](https://docs.docker.com/compose/install/)

```sh
bun --version
node --version
docker compose version
docker info
```

## 7. Install project dependencies

From the cloned `blog` folder, the one containing `artisan`, run the following commands. Keep using this folder for the remaining steps.

```sh
composer install
bun install
composer check-platform-reqs
```

## 8. Create the local environment file

Copy `.env.example` to `.env` on the first setup. In PowerShell, run this command.

```powershell
Copy-Item .env.example .env
```

On macOS or Linux, use this command.

```sh
cp .env.example .env
```

The database settings in `.env.example` match the bundled Docker Compose service. If you already have a local `.env` from an earlier version, update its database settings to match the block below and keep your existing `APP_KEY`. Keep your local `.env` out of Git.

```dotenv
DB_CONNECTION=mariadb
DB_HOST=127.0.0.1
DB_PORT=33061
DB_DATABASE=blog
DB_USERNAME=root
DB_PASSWORD=example
```

## 9. Generate the application key

Run this on a fresh setup when `APP_KEY` is empty.

```sh
php artisan key:generate
```

This writes a new `APP_KEY` to `.env`.

## 10. Create and migrate the database

Start the MariaDB service. On first startup, MariaDB creates the `blog` database and stores it in the named Docker volume.

```sh
docker compose up -d db
docker compose logs -f db
```

Wait for MariaDB to report that it is ready for connections on port 3306, then press **Ctrl+C** to exit the log view. The container keeps running. Laravel connects from your computer through port 33061. Clear any cached configuration, then create the tables.

```sh
php artisan config:clear
php artisan migrate
php artisan migrate:status
```

If migration reports `could not find driver`, verify that `pdo_mysql` appears in the output of `php -m`. If it reports a refused connection, check the database container and confirm it is ready before retrying.

```sh
docker compose ps db
docker compose logs --tail=50 db
```

## 11. Start the blog

```sh
composer run dev
```

Keep the terminal open and visit [http://localhost:8000](http://localhost:8000). The blog is running when the page loads and its styles are visible. If port 8000 is busy, use the address printed by the server. Press **Ctrl+C** in the terminal to stop the development processes.

To stop MariaDB while keeping its data, run the following command. Start it again with the command in step 10 before your next session.

```sh
docker compose stop db
```
