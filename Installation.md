**If you just want to develop and test the app, you only need to complete the first few parts of "[Blog setup](#blog-setup)" (stop before "Set up gunicorn").**

# System assumptions

I'm running it on Debian but you should be able to get it to work on other distros without too much trouble. If you have something weirder installed, then you probably know what you're doing anyway.

If you want to run it on Windows good luck.

# Initial system setup

You will need superuser privileges for this stuff.

## Set up the nginx user

```
adduser nginx
usermod -aG www-data nginx
```

## Install packages

```
apt install python3 gunicorn nginx
```

# Blog setup

## Clone the repository

Download the blog app (this project).

This will create a directory `./icma-website/` in your current working directory, but you can name it whatever you like.

Put this somewhere normal, and give it to the `nginx` user, like this:

```
sudo apt install git
cd /usr/lib/
sudo git clone https://github.com/icmutualaid/icma-website/
chown nginx:www-data -R icma-website/
```
git clone https://github.com/icmutualaid/icma-website.git
```

## Set up a virtual environment

Set up venv and install dependencies:

```
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -e .
```

## Create the database

```
flask --app blog init-db
```

## Create a blog admin user

No, this isn't the best way to do authentication, but it is one of the easiest ways.

```
flask --app blog create-user [username] [password]
```

## Test that the app runs

```
flask --app blog run --debug
```

**If you just want to develop and test the blog app, you can stop here.**

## Set up gunicorn

# MediaWiki setup

# nginx setup

## Get an SSL certificate

## Configure nginx

### Configure sites-available

### Set up symbolic links

# Fault tolerance and backups

# Network security