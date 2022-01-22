# Guide for New Developers
Before beginning, ensure Git, PHP 8, and Composer are installed on your local machine. For database access, an instance of Postgres will work, but this guide assumes you will be running your development database in Docker.

### 1: Clone the repository
In Git Bash (or equivalent), run the commands:

`git clone <url>`

### 2: Install dependencies
Once cloned, cd into the `amaznot` folder and run:

`composer install`

`npm install`

### 3: Setup .env file
Create a file in the `amaznot` folder titled `.env` and copy the contents of `.env.example` to it.
Additionally, you will have to add a new app key. Simply run:

`php artisan key:generate`

### 4: Start database
This next section assumes you will be running Postgres from Docker. First, ensure that in your `php.ini` file, the line `extension=pdo_pgsql` is uncommented. Then, after starting Docker, simply run the following command from within the `amaznot` folder in Git Bash or an equivalent:

`./setUpDB.sh`

### 5: Start a local server
Run the command

`php artisan serve`

to start a server and then on a web browser, navigate to `localhost:8000`. You should now be on the homepage of the website, running on your machine.
