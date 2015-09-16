# Create a Custom Module

<strong>Snowball</strong> has been built using a very modular structure. The admin side of Snowball, is different from the template side which is different from the PHP side of things. You will mostly find yourself using <strong>HTML</strong>, <strong>CSS</strong> and <strong>JavaScript</strong> and very rarely enter the realm of PHP to add some libraries that might be using for your module.

For the sake of clarity: 
* The **Admin** side will refer to Snowball within WordPress. 
* The **Template** side is the section of the page corrosponding to a single block created using Snowball.
* The **User** is the person using Snowball to create the webpage.
* And the **Viewer** is someone who visits our users website.

## The Files
To create a module you require **four** files:
* `admin.html`
* `admin.js`
* `template.html`
* `admin.json`

![Notice the file structure](http://snowball.openhtml.org/wp-content/uploads/2015/09/snowball-hierarchy.png)