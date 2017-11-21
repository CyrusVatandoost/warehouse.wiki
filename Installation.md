### Instructions on Installation
1. Install [GitHub Desktop](https://desktop.github.com/) in your PC.
2. Install XAMPP in your PC.
2. Open and login GitHub Desktop using your GitHub account.
3. Go to the [WareHouse](https://github.com/CyrusVatandoost/warehouse) repository and click `clone or download` then `open in desktop`.
4. GitHub Desktop will receive that request and ask where to download the repository. Put it inside the `htdocs` folder of your XAMPP.
4. Get the database from the index of the warehouse folder and run it in MySQL or anything else that can run it. (No database as of 2017 11 11 so you can ignore this for now)
5. Turn on XAMPP together with APACHE and MySQL of XAMPP.
6. Go to `localhost/warehouse` in any web browser to access the web application.

If you want to edit the WareHouse files from your PC, go to `GitHub Desktop` > `Repository` > `Show in Explorer`. You can see the source code which you can edit yourself. Any changes you do in the /htdocs/warehouse/ folder will reflect on `GitHub Desktop`.

At this point you would see the WareHouse website. If that doesn't work please contact Cyrus.

## Installing (the one with Laravel)

### Requirements
* XAMPP
* Laravel 5.5
* PHP 7+
* Carousel
* [GitHub Desktop](https://desktop.github.com/)

### Instructions
1. Open and login GitHub Desktop using your GitHub account.
2. Go to the [WareHouse](https://github.com/CyrusVatandoost/warehouse) repository and click `clone or download` then `open in desktop`.
3. GitHub Desktop will receive that request and ask where to download the repository. Put it inside the `htdocs` folder of your XAMPP.
4. Change vhosts. Go to the 'xampp/apache/conf/extra/httpd-vhosts.conf'. Append this to the file:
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
Assuming that is where your `xampp` folder is.
5. Change hosts
6. Hope and pray it works.