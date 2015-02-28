The site is currently hosted on [a 000webhost server](myhrsfc.comxa.com) with the domain 'http://myhrsfc.co.uk/' and so to start using it there is no need to install it, however it may be a good idea to move it, because 000webhost:
- is **slow**: large images (>200kb) take seconds to load, and it can vary how long they take to load based on the time of day
- block Twitter, so things like [Twitter Cards](https://dev.twitter.com/cards/) don't work
- don't support gzip
- try and add adverts to the page

(*You get what you pay for*)

To move servers (or start from scratch again), you need to:

## Database

### Create

*You may be able to skip this step, see [populate](#populate)*

To create the database, you will need to run the [database creation script](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/Comp%204/Database.sql). You may want to change/remove the database name, this would involve changing/removing line 5 & 6:

````
CREATE SCHEMA IF NOT EXISTS `myhrsfc` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci ;
USE `myhrsfc` ;
````
Then further editing each reference to the database name, e.g. `` `myhrsfc`.`councillors_roles` ``, either removing it or changing it to the desired name.

### Populate

You need to get all the content from the existing database, in a similar form to [the backup file](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/Comp%204/Backup.sql). Most hosts, including 000webhost, provide phpMyAdmin or similar that allows you to export an SQL insert script, **if this script includes creating the tables you can skip the create stage**

Then run this script on the new server.

## Files

### Copy

Then copy all of the files from [the the project folder](https://github.com/garethnunns/MyHRSFC-CMS/) into the folder where you want the website to run, excluding:
- `Comp 4`
- `old`
- `scss`
- `.gitignore`
- `README.md`

### Database login file

This file is not included in the code, for obvious reasons. You will need to create a file named `secure.php` in `/includes`. This file needs to establish the PDO connection with the right settings. It also contains the reCAPTCHA secret key. It should look something like this for a MySQl database:

````
<?php
	$database = '[database name]';
	$username = '[database user username]';
	$password = '[database user password]';

	try {
		$dbh = new PDO("mysql:dbname=$database;host=[host address]", $username, $password);
		$dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
	}
	catch (PDOException $e) {
		echo $e->getMessage();
	}

	$recaptcha_secret = '[secret key from google]';
?>
````

### Images folder

The images folder needs to be chmod 0777 and this is the only folder which is dynamic: so you will need to copy the contents of the existing `/img` into the new `/img`