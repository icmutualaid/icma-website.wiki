# Step 1: Clone this repository

`git clone https://github.com/icmutualaid/icma-website`

# Set up a Python virtual environment

If you use VScode, do `Ctrl+Shift+P` > `Python: Create Environment...`, and make sure `requirements.txt` is selected when it asks you which dependencies to install.

On Windows, you might have to [enable PowerShell scripts](https://superuser.com/questions/106360/how-to-enable-execution-of-powershell-scripts) first.

If you use something else, figure it out using the [documentation](https://docs.python.org/3/tutorial/venv.html) or a Youtube tutorial or something.

# Step 2: Set up the postgres server

## Install postgres

### On Windows

Google "postgres download" and get the installer.

### On macOS and Linux

Use your package manager.

On macOS, `brew` is nice:

```zsh
brew install postgresql@18
brew services start postgresql@18
```

Otherwise use whatever package manager you have. Your Linux OS might ship with `apt`:

```bash
apt install postgresql
```

## Set up the `icma` database

### Create a database user

In your shell, run `psql postgres` to start executing some statements that will create the user we'll use for local testing. Assuming you only use postgres for local development, you can just create a user with all permissions.

```sql
create database icma;
create user icma_user with password 'icma_pass';
grant all privileges on database icma to icma_user;
grant all privileges on schema public to icma_user;
create role debug_role superuser;
grant debug_role to icma_user;
```

Stop `psql` with `Ctrl+D` to get back to your shell.

## Set the `DATABASE_URL` environment variable

Your database URL is used to connect to the Postgres instance.

Our application will look for the `DATABASE_URL` environment variable to get that URL.

With the default port 5432, a database named `icma`, and a database user `icma_user` with password `icma_pass`, the URL is:

```
postgresql://icma_user:icma_pass@localhost:5432/icma
```

### On Windows

Open the Start menu and search for "environment variables".

In the window that opens, click "Environment Variables".

In the top section, click "Add" to add a variable `DATABASE_URL` with the URL.

Restart your computer.

### On macOS/Linux

Add an `export` in your startup script (`~/.bashrc`, `~/.zshrc`, etc.)

```zsh
export DATABASE_URL="postgresql://icma_user:icma_pass@localhost:5432/icma"
```

Then re-run the script (e.g., `source ~/.zshrc`) or reopen your terminal.

## Set up the database schema

Run `psql icma -U icma_user -f ./blog/schema.sql`

# Step 3: Create a blog admin user

In the project directory, run `flask create-user username password`

# Step 4: Run the website in debug mode

In the project directory, run `flask --app blog run --debug`

The VSCode terminal will link you to the IP your webserver is listening on, probably https://127.0.0.1:5000. Open it in your browser. If you see the website, you win!