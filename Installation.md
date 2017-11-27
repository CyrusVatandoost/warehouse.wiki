## Installing WareHouse (the one with Laravel)

### Required Programs to Install Beforehand
* [XAMPP](https://www.apachefriends.org/index.html) with PHP version 7.1 and up (to check what version of PHP you have, run `php -v` in cmd.
* [Composer](https://getcomposer.org/)
* [Laravel](https://laravel.com/docs/5.5). However you are not required to install this because this should be together with the clone from GitHub.
* [GitHub Desktop](https://desktop.github.com/) (or manual cloning using Git if you are that type of person).

### Instructions for Windows
1. Open and login GitHub Desktop using your GitHub account.
2. Go to the [WareHouse](https://github.com/CyrusVatandoost/warehouse) repository and click `clone or download` then `open in desktop`.
3. GitHub Desktop will receive that request and ask where to download the repository. Put it inside the `htdocs` folder of your XAMPP.
4. Open cmd and change the directory to the WareHouse folder (usually `C:/xampp/htdocs/warehouse').
5. Make sure you have [Composer](https://getcomposer.org/) installed. Run `composer validate`. If it says that it needs to update, update through `composer update`.
6. Create a `.env` file by copying the contents of `.env.example` and pasting it in a new file called `.env.` in the directory of WareHouse.
7. Open cmd in the WareHouse folder and type the command: `php artisan migrate:fresh` to import the database into your computer.
8. Change vhosts. Go to the 'xampp/apache/conf/extra/httpd-vhosts.conf'. Assuming your `xampp` folder is just inside C:/, Append this to the file:
```
# VirtualHost for WAREHOUSE.DEV
<VirtualHost warehouse.dev:80>
  DocumentRoot "C:\xampp\htdocs\warehouse\public"
  ServerAdmin warehouse.dev
  <Directory "C:\xampp\htdocs\warehouse">
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
  </Directory>
</VirtualHost>
```
9. Change hosts. Go to "C:\Windows\System32\drivers\etc". Copy `hosts` to another folder. Append `127.0.0.1 warehouse.dev` to the file. Then you can copy it back to the original folder so that it can be replaced. Editing the file from it's original folder isn't allowed by Windows.
10. Restart XAMPP. Try accessing `warehouse.dev` on your browser and see if it works. If it doesn't, go to `localhost/warehouse/public`. Hope and pray it works.

### Installing for MacOS
1. [Install Here](https://www.microsoft.com/en-ph/windows/)

### Notes
If you want to edit the WareHouse files from your PC, go to `GitHub Desktop` > `Repository` > `Show in Explorer`. You can see the source code which you can edit yourself. Any changes you do in the /htdocs/warehouse/ folder will reflect on `GitHub Desktop`.

At this point you would see the WareHouse website. If that doesn't work please contact Cyrus.

## Installing WareHouse (old version)
1. Install [GitHub Desktop](https://desktop.github.com/) in your PC.
2. Install XAMPP in your PC.
2. Open and login GitHub Desktop using your GitHub account.
3. Go to the [WareHouse](https://github.com/CyrusVatandoost/warehouse) repository and click `clone or download` then `open in desktop`.
4. GitHub Desktop will receive that request and ask where to download the repository. Put it inside the `htdocs` folder of your XAMPP.
4. Get the database from the index of the warehouse folder and run it in MySQL or anything else that can run it. (No database as of 2017 11 11 so you can ignore this for now)
5. Turn on XAMPP together with APACHE and MySQL of XAMPP.
6. Go to `localhost/warehouse` in any web browser to access the web application.