This login function is heavily based on fethica's PHP-Login, if you have further questions, please refer to https://github.com/fethica/PHP-Login
# Installing the user database
You could use the warehousedb.sql included in the repository.

But if you want to test the login function alone, you could use the login.sql that is included in the login folder. You could also use the code below to create one yourself.

    CREATE TABLE `members` (
    `id` char(23) NOT NULL,
    `password` varchar(65) NOT NULL DEFAULT '',
    `email` varchar(65) NOT NULL,
    `verified` tinyint(1) NOT NULL DEFAULT '0',
    `mod_timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`),
    UNIQUE KEY `username_UNIQUE` (`username`),
    UNIQUE KEY `id_UNIQUE` (`id`),
    UNIQUE KEY `email_UNIQUE` (`email`)
    )   ENGINE=InnoDB DEFAULT CHARSET=utf8;

    CREATE TABLE `loginAttempts` (
    `IP` varchar(20) NOT NULL,
    `Attempts` int(11) NOT NULL,
    `LastLogin` datetime NOT NULL,
    `Username` varchar(65) DEFAULT NULL,
    `ID` int(11) NOT NULL AUTO_INCREMENT,
    PRIMARY KEY (`ID`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

**NOTE**: To change the database directory, please edit the file named dbconfig.php in the login folder.
# Adding the current session to the pages of WareHouse
If a certain page in the WareHouse is restricted to a certain member or if the user has to login to access it. Please add the code below before the html code of that page. (It has to be written at the top before the html code started for it work!)

    <?php
    session_start();
      if (!isset($_SESSION['email'])) {
        return header("location:login/main_login.php"); //Where location is where you want to redirect
    }
    ?>

**NOTE**: This would redirect the user, who isn't logged in, to the login page if he/she wanted to access a restricted page.

# Verifying a new user

As you would notice, there's currently a signup page which is accessible for everyone as of the moment. This is to be able to test if creating a user works and also to simulate account creation.

But before a user could log in, an admin should verify the user. To do this:
> 1. Open the login database, then go to MEMBERS table.
>2. In one of the columns, you should see a VERIFIED column. This should be set to 0 if the user is not verified.
>3. Edit that row and change the VERIFIED value to 1.
>4. Now the user can log in.

**NOTE**: The plan is that the moderator or admin is the only one who could verify the user. It already has this functionality. But as we are still in development and things might change. This should do for now.

# Editing CSS

The login page and signup page uses the stylesheet in the CSS folder named main.css.

# Sign up and Login Workflow
>1. Create new user using signup.php form (note: validation occurs both client and server side)     Validation requires:        - Passwords to match and be at least 4 characters        - Valid email address        - Unique username
>2. Password gets hashed and new GUID is generated for User ID
>3. User gets added to database as unverified
>4. Email is sent to user email (or $admin_email if set) with verification link (Still not tested)
>5. User (or admin) clicks verification link which sends them to verifyuser.php and verifies user in the database
>6. Verified user may now log in




## For further questions, please refer to Christian (@criscore98)

