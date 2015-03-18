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

````sql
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

````php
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

These are used both outputting the main public page and the admin pages, stored in [`/includes/common.php`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/includes/common.php).

### write($content)

This is to parse MarkDown, the $content, and output it, also allowing all HTML tags. The MarkDown is parsed with [Parsedown](http://parsedown.org), a library distributed under the MIT License which has not edited.

### line($content)

Again, using [Parsedown](http://parsedown.org), this is to parse MarkDown, however only allows inline tags and doesn't allow HTML tags to be used. This is useful for one liners, like bios or comments.

### outputContent($body,$markdown = true)

Output content, parsing functions, stored in the database, and optionally MarkDown too. To look up the function in the database, after it finds it encased in curly brackets, this query is used:

````sql
SELECT `name`,`content`
FROM functions
WHERE `name` = '[function name]'
OR `name` LIKE '[function name](%'
OR `name` LIKE '[function name] (%'
````

This finds the function in the database, even if it has arguments after its name in parentheses.

### outputCouncillor($id)

Show the details of the councillor with the specified ID, using the query:

````sql
SELECT councillors.name, councillors.shortname, councillors.email, 
councillors.bio, councillors.image, councillors_roles.rolename 
FROM councillors, councillors_roles
WHERE councillors.idcouncillors =  ?
AND councillors.role = councillors_roles.idroles LIMIT 1
````

This is optimised for displaying in an `<aside>` but could be used elsewhere.

### navBar($page=0)

Outputs the whole header, including the navigation bar, with whichever page, where the page ID is $page, highlighted. It also outputs the logo if you need to change the path to that.

It starts off by getting a list of all the parents (and their alias so they can be linked):
````sql
SELECT parents.*, pages.alias 
FROM parents, pages 
WHERE parents.idpages = pages.idpages
ORDER BY parents.position
````

Then looks to see if that parent has any children, either pages or links:
````sql
SELECT nav.*, links.*, pages.alias, pages.title FROM nav
LEFT JOIN links ON nav.idlinks = links.idlinks
LEFT JOIN pages ON nav.idpages = pages.idpages
WHERE nav.idparents = [parent id]
ORDER BY position
````

If it does have children the dropdown menu is shown and the children listed. If the child is a link and has a colour defined, it's colour is looked up:
````sql
SELECT class FROM colours 
WHERE idcolours = [child's colour ID]
````

### breadcrumbs($page,$blog=null)

This is to output the breadcrumbs that appear on each page, in the form `home / ([parent] /) [page]`, where the page has the specified $page ID. If a the $page is a parent then only the page needs to be shown and if it is a child then the parent and the child need to be shown. All the bits of text are links to the corresponding page. If the item appears in the nav more than once, then it is just displayed as `home / [page]`. To look up the page in the nav table and in the parents table, this query is executed:
````sql
SELECT parents.name, child.alias AS childAlias, parent.alias AS parentAlias
FROM nav -- child nav element
LEFT JOIN parents ON nav.idparents=parents.idparents
LEFT JOIN pages child ON nav.idpages=child.idpages -- for page alias
LEFT JOIN pages parent ON parents.idpages=parent.idpages -- for parent alias
WHERE nav.idpages = $page

UNION -- for those only in parents table

SELECT name, null, pages.alias
FROM parents, pages
WHERE parents.idpages = $page
AND parents.idpages = pages.idpages
````

If it is a blog post, then it just takes the form `home / blog / post` where post just links to the provided alias in $blog.

### globalContentBlock($name)

Outputs the global content block with the corresponding $name, selecting it from the database like so:
````sql
SELECT `content` FROM gcb
WHERE `name` = $name LIMIT 1
````

### currentHead()

Returns the latest year specific `<head>` data, using the query:
````sql
SELECT specialhead FROM settings 
WHERE year = (SELECT MAX(year) FROM settings)
LIMIT 1
````

### currentEmail()

Returns the latest group email address, using this query:
````sql
SELECT email FROM settings 
WHERE year = (SELECT MAX(year) FROM settings)
LIMIT 1
````

### currentYear()

Returns the current year of the settings in the database, using this query:
````sql
SELECT year FROM settings 
WHERE year = (SELECT MAX(year) FROM settings)
LIMIT 1
````

### outputBlog($page=1)

Outputs a list of blog posts, starting at the page, indexed to 1, specified in $page, requested with the query:
````sql
SELECT blog.*, councillors.name, councillors.image AS profile, councillors_roles.rolename
FROM blog
LEFT JOIN councillors ON blog.assoc_councillor = councillors.idcouncillors
LEFT JOIN councillors_roles ON councillors_roles.idroles = councillors.role
WHERE blog.active
AND blog.date < NOW() -- has been posted
OR (NOT blog.updated OR blog.updated < NOW()) -- not updated or updated passed
ORDER BY (CASE WHEN blog.updated IS NULL THEN blog.date ELSE blog.updated END) DESC
LIMIT 5
````
If the page is greater than 1, then the limit is offset:
````sql
OFFSET ($page-1)*5;
````

And for the page navigation at the bottom of the list, the total number of posts must be known, so this query is used:
````sql
SELECT count(*) AS total FROM blog 
WHERE blog.active 
AND blog.date < NOW() OR (NOT blog.updated OR blog.updated < NOW())
````

### sendMessage($name,$email,$counc,$subject,$message)

Sends and stores the inputted message, with the query:
````sql
INSERT INTO contact VALUES (null,$name,$email,:$ounc,$subject,$message,0)
````

## Admin functions

These are functions that are only used on the admin pages, found in [`/admin/functions.php`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/admin/functions.php).

### sudoOnly($allowed)

If the boolean $allowed is false, then the user is redirected to the admin home page.

### uploadProfilePic($picture,$id)

Uploaded the picture file provided in $picture and sets it to the user with the corresponding $id. To update the database with the new location of the image, this query is used:
````sql
UPDATE councillors 
SET image = [image path]
WHERE idcouncillors = $id
````

### cryptPassword($password)

Returns the encrypted string of the $password.

### pageExists($pageid)

Checks to see if a page with the id $pageid exists and returns the alias if it does, otherwise it returns false. It looks it up in the database with this SQL:
````sql
SELECT alias FROM pages WHERE idpages = $pageid
````

### validAlias($name,$alias)

Checks it is a valid string (using `validString($name,$alias)`), then makes sure the provided $alias doesn't have any unsafe URL characters, only allowing letters, numbers, underscores and dashes, returning true or false.

### validString($name,$string)

Basic string length validation based on the field name, $name, and the length of the inputted string, $string. The fields are defined like this within the function:

````php
$fields['field name'] = array(max length, min length - optional)
````

Setting the maximum and minimum length for that field. The default is set to:

````php
$default = array(60,0); // max, min
````

Which could be changed in future. The function returns true or false depending whether it is in the bounds.

### validProgress($progress)

Checks whether the submitted $progess is between 0 and 100, returning true or false accordingly.

### validInitials($initials,$current=null)

Verifying the inputted $initials are 3 letters and that those initials aren't already used in the tutors table, to do so, this query is executed:

````sql
SELECT name FROM tutors WHERE initials = $initials
````

And if it is that the initials are being updated, and so potentially the same value as the current initials are being submitted, and when the $current initials are the same as the submitted $initials, this is added to the end of the query, just to check:

````sql
LIMIT 1, 1
````

The function returns true if the $initials are 3 letter and doesn't already appear in the database, otherwise returns false.

### validEmail($email,$id=null)

Returns true or false, if the $email is a valid councillor email string (using `validString('councillor email',$email)`), the $email is a valid email address and that another user doesn't already have that $email:
````sql
SELECT name FROM councillors WHERE email = $email
````
If the councillor is updating their email, they may submit the same email as what is stored in the database, and so if the $id is set, then this is added to the end of the query:
````sql
AND idcouncillors <> :id
````

### getIDfromEmail($email)

Returns the ID of the councillor who has has the corresponding $email, using the query:
````sql
SELECT idcouncillors FROM councillors WHERE email = $email
````
Returns false if councillor not found.

### messageCount($user)

Returns the number of unread messages for the councillor with the ID $user:
````sql
SELECT COUNT(*) AS count FROM contact 
WHERE (assoc_councillor = $user OR assoc_councillor = 0)
AND NOT complete
````

### addTutor($initials,$name)

Add a tutor to the database with the $initials and $name. This is added using the query:
````sql
INSERT INTO tutors(initials,name) VALUES ($initials,$name)
````

### addRole($role)

Adds a role for councillors into the database, like so:
````sql
INSERT INTO councillors_roles (rolename) VALUES ($role)
````

### isSpecial($alias)

Return true or false whether the $alias is a special page that can't have it's name changed or whether the $alias is the same as the name of a folder in root directory.

### roleSelect($id)

Outputs a list of all the councillor roles as `<option>`s for use in a `<select>` and has the role with the $id selected, selected with:
```sql
SELECT * FROM councillors_roles ORDER BY rolename
```
For example, one row:
````html
<option value="10" selected>Webmaster</option>
````

### tutorSelect($tutor)

Outputs a list of `<option>`s with all the tutors for use in a `<select>` and has the tutor with the initials $tutor selected:
```sql
SELECT * FROM tutors ORDER BY name
```
E.g. for one row:
````html
<option value="ADC" title="ADC" >David Cumming</option>
````

### councSelect($counc)

Outputs a list of `<option>`s with all the councillors, both active and inactive, for use in a `<select>` and has the councillor with the ID $counc selected:
```sql
SELECT * FROM councillors ORDER BY active DESC, name
```
For example:
````html
<option value="1" >Gareth Nunns</option>
````

### colourSelect($col)

Outputs a list of `<option>`s with all the colours for use in a `<select>` and has the colour with the ID $col selected, queried with:
```sql
SELECT * FROM colours ORDER BY name
```
For example:
````html
<option value="2" title="CSS class: .lg" >Little green</option>
````

### isColour($col)

Returns true or false if the colours is found in the database, or it is 0 (no colour has been set), using the query:
```sql
SELECT COUNT(*) AS count FROM colours WHERE idcolours = $col
```

### markDownInstructions()

Outputs a list of instructions on how to write MarkDown to help councillors to write content.

# Styling

The styling of the site is done with [SCSS](http://sass-lang.com/) and you will need a SASS compiler that supports [Compass](http://compass-style.org/), [Scout](http://mhs.github.io/scout-app/) for instance, to compile the [SCSS files](https://github.com/garethnunns/MyHRSFC-CMS/tree/master/scss) into the [stylesheet](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/css/style.css). The [current compile settings](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/compass.rb) shouldn't need to changed and take [`/scss/style.scss`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/style.scss), with the other SCSS files it imports and compiles it to the compressed [`/css/style.css` CSS file](https://github.com/garethnunns/MyHRSFC-CMS/tree/master/css).

The compiler should be set to the project path of the [root of this repository](https://github.com/garethnunns/MyHRSFC-CMS) and use the [configuration file `/scss/config.rb`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/compass.rb).

## Functions and variables

Found at the top of [`/scss/style.scss`](https://github.com/garethnunns/MyHRSFC-CMS/blob/master/scss/style.scss) are the functions and variables

#### Functions

This is a function for adding width media queries for responsive design. It takes a point and outputs the corresponding width media query, i.e:

````scss
@include breakpoint(baby-bear) {
    width: 100%;
}

// outputs...

@media only screen and (max-width: 480px)  {
    width: 100%;
}
````

This can be nested like any other selector in SCSS. Names inspired by [Chris Coyier](https://css-tricks.com/naming-media-queries/).

Then other compass functions are imported:
````scss
@import "compass/css3";
@import "compass/utilities/general/clearfix";
````

#### Variables

The main colours that are used in the site are stored in variables:

````scss
$black: #555;
$grey: #eaeaea;

$link: #556A7F;

$red: #DF3A5A;
$green: #3ADF5B;
$blue: #6799c8;
````