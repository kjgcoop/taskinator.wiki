# The Taskinator Installation Guide
## Introduction
The Taskinator is an open-source project that features kanban boards as well as isolated tasks. It is licensed under. As of this writing, it's an API only. It’s licensed under the GPL.

## Assumptions
This document assumes a basic knowledge of PHP and use of the command line. It further assumes you're installing this on a Linux server running PHP and Apache. You'll need to be able to alter Apache’s config files, or entreat upon someone else to do so. That person needs to have root or sudo access on the machine. You'll need to have a database already set up and know the credentials to access it.

## Getting Started
Create an empty directory where you want The Taskinator to live. Put The Taskinator code into the same directory. There are two ways to do this.

The first is to clone it:
> git clone https://github.com/kjgcoop/taskinator.git

**OR**

You can download the zip file from https://github.com/kjgcoop/taskinator/archive/master.zip. Install it by unzipping it into the aforementioned directory:
> unzip master.zip

This will create a directory called taskinator. Within you will find a standard Laravel install. Later, I'll refer to this simply as "your path"

## Configure Apache
To be able to run the API, you need to set up Apache to serve it. There are a couple different ways Apache might be set up on your system. These are the steps I followed on Suse Linux.

Move into Apache's directory where it stores details about what sites it serves:
> cd /etc/apache/vhosts

Copy its template to create a new file. In this example, we're calling it taskinator.conf.
> sudo cp vhost.template taskinator.conf

Open the file in vi:
> vi taskinator.conf

Put vi into insert mode by pressing "i". You may now edit like a normal text editor.

### Server Name
Tell Apache what name people will look for it. On my dev box, this is taskinator.mydomain.com. I'll refer to this later as your host name

Change:
> ServerName dummy-host.example.com

To:
> ServerName taskinator.yourdomain.com

### Path
Tell Apache where it lives.

Change:
> DocumentRoot /srv/www/vhosts/dummy-host.example.com

To:
> DocumentRoot your-path/taskinator/laravel/public

### Logs
This is what you'll find in Apache's config file:
> ErrorLog /var/log/apache2/dummy-host.example.com-error_log
> 
> CustomLog /var/log/apache2/dummy-host.example.com-access_log combined

Replace it with:
> ErrorLog /var/log/apache2/your-host-name-error_log
> 
> CustomLog /var/log/apache2/your-host-name-access_log combined

### Save
Leave insert mode by pressing the escape key. To save and close vi, type ":wq"

### Restart Apache
> sudo service apache2 restart

## Populate the Database
### Tell Laravel About Itself
Go to the directory where Laravel lives:
> cd your-path/taskinator/laravel

Set up the database credentials. We'll again be using vi:
> vi .env

To enter insert mode, press "i".

You'll be changing several values:
> APP_URL - your hostname you gave Apache

Database credentials - you'll alter lines 9 through 14. Mine look like the following:
> DB_CONNECTION=mysql
> 
> DB_HOST=127.0.0.1
> 
> DB_PORT=3306
> 
> DB_DATABASE=taskinator
> 
> DB_USERNAME=taskinator
> 
> DB_PASSWORD=

Once you've changed these values, leave vi's insert mode by pressing the escape key. Save your changes and exit:
> :wq

### OK, Now Populate
Tell Laravel to create the tables and populate them with test data:
> php artisan migrate:refresh --seed

If you don't want any test data, you can migrate without seeding;
> php artisan migrate:refresh

## Rejoice! 

It is now installed. You have a user with the e-mail address "you@you.you" and the password "password". 

You can test it by calling the login script:
> curl http://your-host-name/api/v1/login -d 'email=you@you.you&password=password'

It should return something like the following:
> {"data":"[ginormous string]","errors":false}


