This guide walks you through how all the features of the site work, more in depth descriptions of how the system, including how to install, can be found in [the system maintenance section](System-Maintenance).

## Login

![](Guide-Login.png)

**Logging in is simple:**

1. Go to http://myhrsfc.co.uk/admin
2. Fill in your email and password
3. Click/tap the login button

### Errors

The only error message you can receive on this page is:

> Incorrect email or password, please try again

Hence, make sure you are using the correct email and password

### Issues

- The email address you are using doesn't work:
	- The email field is case sensitive
	- If you have forgotten it:
		- It is likely linked on the site: 
			- On pages you own
			- On the list of councillors page
		- Email the webmaster if you can't find it
- You have forgotten your password: get the webmaster to reset your password

# Admin home page

![](Guide-Admin.png)

http://myhrsfc.co.uk/admin

From here you can access all the various controls of the site that you can control. The profile on the righthand side shows who is currently logged in, if it isn't you. you can log out with the links on the page.

## Messages

![](Guide-Messages.png)

http://myhrsfc.co.uk/admin/message.php

This page shows a full log of all he messages sent through the contact form to you as a councillor or to the whole council. These messages are also emailed to you.

Once you have read/completed a message you can mark it as read, with the `Read »` button and you will see the read count at the top of the page decrease.

If you wish to reply to the message, if they have left an email address, you can copy the email address on the page/email and forward the message that was sent to your email address to said email address.

If you have never received any messages, you will see

> You don't have any messages

## Edit profile

![](Guide-Profile.png)

From here you can update all your details, this includes your:
- Profile picture
- Name
- Shortened version of your name (used around the site and also at the top of Edit Profile page)
- Email address
- Tutor
- Subjects
- Biography

As soon as you have finished editing an attribute, click away from it or go on to the next field and when the field that you were updaying has successfully been changed it will turn green.

### Profile picture

The profile picture must either be a JPEG, PNG or GIF and preferably square - anything taller than a 2:3 ratio isn't allowed. Any images larger than 100 pixels by 100 pixels are resized such that the width is 100 pixels. This resizing process can some times take a moment, so be patient if the new profile picture doesn't display immediately. The image is then stored as `/img/profiles/councillor[number].[ext]` and is then used around the site.

### Name

This should be your full name: first name and full name. There is a maximum number of 50 characters and **it can not be left blank**.

### Short name

This is a shortened version of your name: usually the first name or a nick name. There is a maximum number of 30 characters and **it can not be left blank**.

### Password

This should be a secure password, consisting of 8 and 20 characters that contains both letters and numbers. To change it you must press the `Update Password »` button.

### Tutor

Select from the drop down list your current tutor, if it is not listed, please contact the webmaster.

### Subjects

The subjects that you are currently taking, which can be left blank or have a maximum number of 150 characters.

### Biography

A short summary of what you do on the council, can be left blank or up to 1000 characters.

## Pages

All councillors can own their own pages on the website that they can add and update. 

### View your pages

![](Guide-Pages.png)

http://myhrsfc.co.uk/admin/pages.php

On [the Page Manager](http://myhrsfc.co.uk/admin/pages.php) you will be able to see a list of all the pages you own. In the page column is a link to the public page and then there is the option to edit the page. Above the table is a link to add a page...

### Add a page

![](Guide-Add-Page.png)

The attributes you are setting relate to the public page like this:

![](Guide-Real-Page.png)

#### Title

This is what is used in the masthead at the top of the page, it must be no great than 60 characters.

#### Subtitle

The text that is shown in grey next to the page title in the masthead, giving a brief catchline to the page in a maximum of 45 characters.

*If both the title and subtitle are left blank then the masthead is not shown and the content fills the entire width of the page area - this is useful for things like a slider at the top of the page, etc.*

#### Content

The main content for the page, you can use MarkDown and functions. MarkDown is an easy to use language for writing webpages which is used all over the web, including this page. Clicking/tapping on the `MarkDown` text in the sidebar expands a list of all the basics, alternatively you can [read the entire syntax guide](http://daringfireball.net/projects/markdown/syntax) for full reference. Functions are written the webmaster to let you output various things like lists (e.g. { FAQs } to list all the frequently asked questions) or show pictures (e.g. { showImage(role) }). **Functions must be encased in curly brackets - *{ functionName }* - with only one function in each pair of brackets**. Some functions can take arguments and this should be explained how to use it in the description below the function.

#### Sidebar

This is the content that can go under your name. Functions and MarkDown can also be used here.

#### Alias

The alias represents the link to the page, e.g. myhrsfc.co.uk/`welcome`, it must not already be an existing alias of another page and less than 60 characters, which are letters, numbers, underscores or dashes. If you wish to change this in the future, you will have to contact the webmaster, so ensure it is correct at creation. Aliases are usually just lowercase versions of the title, usually one word.

#### Page title

The page title is what appears as the name of the page in the browser, this can be left blank and it will adopt the value of title attribute, if you do define it, it must be less than 100 characters.

#### Description and social image

The description and social are used to customise the way the page appears when it is linked to across the web, for instance on Facebook:

![](Guide-Facebook.png)

The description is a good way to provide a 'call to action' and incentivise people to visit your page, summing up its contents. Descriptions for pages are also a useful [part of SEO](http://blog.hubspot.com/marketing/how-to-write-meta-description-ht). You should aim to keep it fairly short, with no greater than 200 characters.

The social image option provides a way to change the image associated with the page from the default group photo to one that represents the page. This could be a graphic used on the page or anything. The image must be stored on the website and the path you enter, which is less than 80 characters, should be absolute to the root of the website, for instance myhrsfc.co.uk`/img/year/2014/group.jpg`

### Update a page

![](Guide-Edit-Page.png)

Updating a page is largely very similar to creating a page, where as now you are just editing the existing attributes.

#### Files

In the sidebar, there is the expandable section to allow you to view any files associated with the page or to add new ones. This is mainly intended for images but you can also upload documents too. If there are files for the page, then they will to the file which can then be used in the page content, like so:

`[link to file](/img/[page]/[file])`

When adding a file, ensure you have saved any changes to the page before uploading the file as it will refresh the page and your edits will be lost. New files will overwrite old files that have the same name. Aim to upload files with meaningful names such that they make sense for future years.

#### Updating description and social image

If you have changed the description or social image, Facebook may use the details from when it was linked before, to get Facebook to fetch the new information, you need to use their [Open Graph Debugger](https://developers.facebook.com/tools/debug/og/object/) and press the `Fetch new scrape information`.

Search engines will routinely check the pages on the site and will update the description they show in a matter of days.

## Blog

As a councillor you can write blog posts which are visible to visitors on [the blog page](http://myhrsfc.co.uk/blog). The purpose of the blog is to keep people updated with what the council is doing, this could be progress made on a policy, decisions made, about an event or anything.

### View your posts

![](Guide-Blog.png)

http://myhrsfc.co.uk/admin/blogs.php

Here you will see a list of all your existing blog posts, which you can then view, via the link in the 'Blog Post' column, or edit using the `Edit »` for the corresponding post.

If you haven't written any posts yet, you will see this message.

> You don't have any blog posts that you can edit, why not create a new one?

### Add a blog post

![](Guide-Add-Blog.png)

http://myhrsfc.co.uk/admin/blog.php

This is very similar to the process of [adding a page](#add-a-page), where the link is the alias.

The post date allows you to back date your post or schedule it to post at a later time.

### Update a post

![](Guide-Edit-Blog.png)

Here you are just editing the details of the post you have already created.

When updating a blog post, the updated date must be later than the current time of the post.

## Lists

These are all generally the same idea: adding items to a list and editing the existing list items. This is the validation of all the items that are added/edited:

Field | Max. length (characters) | Blank
:--- | ---: | :---:
Name of an A to Z item | 60 | No
Description of an A to Z item | 2000 | No
Question of FAQ | 100 | No
Answer of FAQ | 2500 | No
First form representative for a form | 80 | No
Second form representative for a form | 80 | Yes
Policy name | 60 | No
Policy description | 1500 | Yes
Society name | 60 | No
Society leader's name | 60 | No
Society leader's college ID | 10 | Yes
Society description | 1000 | Yes

# Logging out

When on a computer or large mobile device, from any page you can click/tap the `logout` button in masthead on the right-hand side. When on a small mobile device, go to the Admin home page, by tapping the `Admin »` button at the top of any other admin page and then tapping the `Logout` link.