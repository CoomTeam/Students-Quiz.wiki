## Introduction

This page contains information on how to set up the Student Type Quiz.
Note that these steps might differ from situation.
If you have any question you can always ask the development team.

# STEPS

### 1. Clone GitHub repo for this project locally
The project is hosted on GitHub, you can use git on your local computer to clone it from GitHub onto your local computer.

**Note:** Make sure you have git installed locally on your computer first.

```shell script
$ git clone https://github.com/CoomTeam/Students-Quiz.git stquiz
```

### 2. cd into your project directory
You will need to be inside that project file to enter all of the rest of the commands in this tutorial. So remember to 
type `cd project-name` to move your terminal working location to the project file we just barely created.

```shell script
$ cd stquiz
```

### 3. Install Composer Dependencies
Whenever you clone a new Laravel project you must now install all of the project dependencies. This is what actually 
installs Laravel itself, among other necessary packages to get started.

When we run composer, it checks the composer.json file which is submitted to the github repo and lists all of the 
composer (PHP) packages that your repo requires. Because these packages are constantly changing, the source code is 
generally not submitted to github, but instead we let composer handle these updates. So to install all this source code 
we run composer with the following command.

```shell script
$ composer install
```

### 4. Create a copy of your .env file
`.env` files are not generally committed to source control for security reasons. But there is a `.env.example` which is 
a template of the `.env` file that the project expects us to have. So we will make a copy of the `.env.example` file and 
create a `.env` file that we can start to fill out to do things like database configuration in the next few steps.

```shell script
$ cp .env.example .env
```

This will create a copy of the `.env.example` file in your project and name the copy `.env`.

### 5. Generate an app encryption key
Laravel requires you to have an app encryption key which is randomly generated and stored in your `.env` file. 

```shell script
$ php artisan key:generate
```

If you check the `.env` file again, you will see that it now has a long random string of characters in the `APP_KEY` 
field. We now have a valid app encryption key.

### 6. In the .env file, add database information to allow Laravel to connect to the database
We will want to allow Laravel to connect to the database that you just created in the previous step. To do this, we must 
add the connection credentials in the `.env` file and Laravel will handle the connection from there.

In the `.env` file fill in the `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` options to match 
the credentials of the database you want to connect to. This will allow us to run migrations and seed the database in 
the next step.


```shell php
// This is example
// ...
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=stquiz
DB_USERNAME=root
DB_PASSWORD=
// ...
```

### 7. Install Voyager
To install Voyager you can follow their [official documentation](https://voyager-docs.devdojo.com/getting-started/installation). In short. run these commands:
```shell script
$ composer require tcg/voyager
```
```shell script
$ php artisan voyager:install
```
Create a new user by running this command:
```shell script
$ php artisan voyager:admin your@email.com --create
```

### 8. Install NPM dependencies
After setting up working Laravel project you should install NPM dependencies. They are used to run Laravel Mix, which compiles SCSS and JS from `resources/` directory to the `public/mix/` directory.

```shell script
$ npm install
```
### 9. Compiling TS and SCSS to JS and CSS.

We develop some parts of the app using typescript and SCSS, those are languages which are very comfortable to work with, but they are not recognized by web browsers. For your version of the app to work in the browser you need to "translate" those languages to ones that browser understands.

This command will do the trick.
Btw, comfortable code is stored in resources/js and resources/css directories.
And translated code is located in public/mix directory.

```shell script
$ npm run dev
```

