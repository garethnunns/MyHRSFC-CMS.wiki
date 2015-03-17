# Introduction

The system is largely PHP and MySQL, with all the files in [`/admin`](https://github.com/garethnunns/MyHRSFC-CMS/tree/master/admin) for updating the site and then everything is outputted by [`/index.php`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/index.php), visible to the public. Almost all the styling is done with [SCSS](http://sass-lang.com/), which can be found in [the SCSS folder, `/scss`](https://github.com/garethnunns/MyHRSFC-CMS/tree/master/scss) and there is a little bit of JavaScript, using [the jQuery library](http://jquery.com/), which is used in the admin site mainly for making AJAX calls to update fields and on the public site for stylistic features mostly.

# Installation

The site is currently hosted on a [000webhost server](//myhrsfc.comxa.com) with the domain 'http://myhrsfc.co.uk/' and so, to start using it there is no need to install it, however it may be a good idea to move it to a new server, because 000webhost:
- is **slow**: large images (>200kb) take seconds to load, and it can vary how long they take to load based on the time of day
- block Twitter, so things like [Twitter Cards](https://dev.twitter.com/cards/) don't work
- don't support [gzip](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/optimize-encoding-and-transfer)
- should there be a critical error with the htaccess file, every page redirects to a 000webhost 404
- try to add adverts to the page
- if there's a PHP error, it links to their hosting

(*You get what you pay for*)

To move servers (or start from scratch again), you need to: *(it is recommended you read all the instructions before starting)*

## Database

### Create

*You may be able to skip this step, see [populate](#populate)*

To create the database, you will need to run the [database creation script](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/Comp%204/Database.sql). You may want to change/remove the database name, this would involve changing/removing line 5 & 6:

````
CREATE SCHEMA IF NOT EXISTS `myhrsfc` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci ;
USE `myhrsfc` ;
````
Then further editing each reference to the database name, e.g. `` `myhrsfc`.`councillors_roles` ``, either removing it or changing it to the desired name.

The database user you create needs to be able to SELECT, INSERT, UPDATE AND DELETE if you wish to limit the permissions, however without these, features of the site won't work.

### Populate

You need to get all the content from the existing database, in a similar form to [the backup file](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/Comp%204/Backup.sql). Most hosts, including 000webhost, provide phpMyAdmin or similar that allows you to export an SQL insert script, **if this script includes creating the tables you can skip the create stage**

Then run this script on the new server.

## Files

### Copy

Clone [the project folder](https://github.com/garethnunns/MyHRSFC-CMS/) on your computer and transfer the files, over FTP or alike, into the folder where you want the website to run, excluding:
- `Comp 4`
- `old`
- `scss`
- `.gitignore`
- `README.md`

***It is recommended you do this (as opposed to copying the files old server) as it is guaranteed to be stable, but this is optional.***

### Database login file

This file is not included in the code repository, for obvious reasons. You will need to create a file named `secure.php` in `/includes`. This file needs to establish the PDO connection with the right settings. It also contains the reCAPTCHA secret key. It should look something like this for a MySQl database:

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

#### Optionally

You could copy the old file to first [ensure the files work](#check-it-works) with the old database, then transfer over to using the new database you have just created, optional depending on how confident you are.

### Images

The images folder needs to be chmod mode 0777 and this is the only folder which is dynamic: so you will need to copy the contents of the existing `/img` into the new `/img` (this will likely replace some of the files provided in the repository)

## Check it works

Things to do to check the site is working by trying to:

1. Access the homepage, if it fails to load:
    - check the files were copied into the correct directory
    - temporarily disable [the .htaccess file](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/.htaccess) (by renaming it) and see if the index works, if it does, try commenting out:
        - `php_value auto_append_file none` (the line that stops 000webhost adding adverts)
        - `php_flag zlib.output_compression On` and `php_value zlib.output_compression_level 5` as this module may not be installed (which is fine as gzip will probably work on the new domain)
        - all other lines until you find the offending line and the site works again
    - if a database error comes up check the:
        - `includes/secure.php` has the right details in
        - database exists with a third-party GUI like phpMyAdmin
        - there is the required content in the tables
2. Access sub pages, e.g. `/welcome` or `/events` (or `/events.html` - should go to the same place), if it doesn't work:
    - check the host supports the mod_rewrite module
    - check  [the .htaccess file](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/.htaccess) for the URL rewriting
    - but other sub pages do work, it may be that there is a conflict between the alias and an existing file/folder in the root directory, e.g. check: `/[alias]` in FTP file browser
3. Send a message with the contact form, if it fails check:
    - `$recaptcha_secret` is defined in `/includes/secure.php`
    - The host doesn't block requests to external servers, namely Google, required to validate the reCAPTCHA
4. Login in to the admin, if you can't login, check:
    - you are using the right details
    - sessions are supported on the server
    - there are users in the `councillors` table
5. Load all the admin pages to check all the data is there (if it isn't then you may need to check you [populated it](#populate) correctly)
6. Update councillor profile picture, this will check if you can upload files and if the image compression works, should it not work you may have to contact your new host or remove these features
7. Add a page, check it appears, then update it, then delete it, should there be an issue, things to check:
    - [the database user permissions](#create) are set correctly
    - your host allows you to make directories

## Domain

Providing all the checks went okay, you're ready to move [the domain](http://myhrsfc.co.uk/) over to point to the new site, this will be done from within the tools provided by the hosting provider.

## Well done!

Hopefully all went well and the site continues to work. Update this guide with any new instructions for someone looking to perform the same task in future.

**If these instructions were not fully clear or you need assistance, [contact Gareth Nunns](http://garethnunns.com/contact)**

# How a page is outputted

### Pseudocode of [index.php](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/index.php):

*This does not include how blog posts are displayed to improve clarity, but they are generally the same*

````
include functions file which includes database connection
set page = look up the page in the database (using the alias from the URL)
if no page
    set page = look up 404 page in database

output HTML for top of head of page up to <title>
if page->meta_title not blank
    set  metatitle = page->meta_title
else
    set metatitle = page->title
output metatitle then ' | MyHRSFC</title>' then other generic meta tags up to '<meta name="description" content="'
if page->desc not blank
    set desc = page->desc
else
    set desc = page->body
if desc length > 150 characters
    output first 150 characters of desc then '...'
else
    output desc

/* for social meta tags generally */
title = metatitle then ' - MyHRSFC'
if desc length > 200 characters
    description = first 197 characters of desc then '...'
else
    description = desc
if page->social_img not blank
    image = page->social_img
else
    image = current year's group image

output head global content block
output current year specific head
output page->special_head

output '</head><body lang="en" ontouchstart="">'

output navigation bar for current page

output '<div id="main">'

output social global content block
output sidewriting global content block

output '<div id="content">'

if page->title and page->subtitle not blank
    output '<div id="masthead">'
    output '<span class="head">' then page->title then '</span>'
    output '<span class="subhead">' then page->subtitle then '</span>
    output breadcrumbs for the page
    output '</div><div class="page-content '
    if page->assoc_councillor or page->sidebar not blank
        output 'hasaside'

output page->body

if page->title and page->subtitle not blank
    output '<aside>'
    if page->assoc_councillor not blank
        output the page->assoc_councillor's details
    if page->sidebar not blank
        output page->sidebar
    output '</aside><div class="clearfix"></div>'
    output '</div>'

output '</div>'
output '<div class="clearfix"></div><div class="shadow-main"></div>'
output '</div>'

output footer global content block

close database connection

output'</body></html>'
````

# Functions

## Common functions

These are used both outputting the main public page and the admin pages

### write($content)

This is to parse MarkDown, the $content, and output it, also allowing all HTML tags. The MarkDown is parsed with [Parsedown](http://parsedown.org), a library distributed under the MIT License which has not edited.

### line($content)

Again, using [Parsedown](http://parsedown.org), this is to parse MarkDown, however only allows inline tags and doesn't allow HTML tags to be used. This is useful for one liners, like bios or comments.

### outputContent($body,$markdown = true)

Output content, parsing functions, stored in the database, and optionally MarkDown too. To look up the function in the database, after it finds it encased in curly brackets, this function is used:

````
SELECT `name`,`content`
FROM functions
WHERE `name` = '[function name]'
OR `name` LIKE '[function name](%'
OR `name` LIKE '[function name] (%'
````

This finds it in the database even if it has arguments after its name in parentheses.

# Styling

The styling of the site is done with [SCSS](http://sass-lang.com/) and you will need a SASS compiler that supports [Compass](http://compass-style.org/), [Scout](http://mhs.github.io/scout-app/) for instance, to compile the [SCSS files](https://github.com/garethnunns/MyHRSFC-CMS/tree/master/scss) into the [stylesheet](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/css/style.css). The [current compile settings](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/compass.rb) shouldn't need to changed and take [`/scss/style.scss`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/style.scss), with the other SCSS files it imports and compiles it to the compressed [`/css/style.css` CSS file](https://github.com/garethnunns/MyHRSFC-CMS/tree/master/css).

The compiler should be set to the project path of the [root of this repository](https://github.com/garethnunns/MyHRSFC-CMS) and use the [configuration file `/scss/config.rb`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/compass.rb).

## breakpoint($point)

This is a function for adding width media queries for responsive design. It takes a point and outputs the corresponding width media query, i.e:

````
@include breakpoint(baby-bear) {
    width: 100%;
}

// outputs...

@media only screen and (max-width: 480px)  {
    width: 100%;
}
````

This can be nested like any other selector in SCSS. Names inspired by [Chris Coyier](https://css-tricks.com/naming-media-queries/)