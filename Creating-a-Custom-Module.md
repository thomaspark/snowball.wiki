# Create a Custom Module

<strong>Snowball</strong> has been built using a very modular structure. The admin side of Snowball, is different from the template side which is different from the PHP side of things. You will mostly find yourself using <strong>HTML</strong>, <strong>CSS</strong> and <strong>JavaScript</strong> and very rarely enter the realm of PHP to add some libraries that might be using for your module.

For the sake of clarity: 
* The **Admin** side will refer to Snowball within WordPress. 
* The **Template** side is the section of the page corrosponding to a single block created using Snowball.
* The **User** is the person using Snowball to create the webpage.
* And the **Viewer** is someone who visits our users website.

# The Files
To create a module you require **four** files:
* `admin.html`
* `admin.js`
* `template.html`
* `admin.json`

![Notice the file structure](http://snowball.openhtml.org/wp-content/uploads/2015/09/snowball-hierarchy.png)

## admin.html

The `admin.html` file is where you create everything the user will interact with. This is where the user creates their webpage. A more literal way of describing this is that this is the GUI Interface for your module.

![](http://snowball.openhtml.org/wp-content/uploads/2015/09/snowball-hierarchy.png)

### Structure
* Everything inside `admin.html` should be wrapped within a `<form></form>` tag.
* Diffrent sections of the GUI should be wrapped within a `<p></p>` tag.<br>(Eg: The first `<p></p>` tag contains the Upload Field and the Upload Button. They both contribute to the same process and are therefore grouped together.)
* Headings can be given as text in the `<p></p>` tag like Caption and Border Radius in the above image.
* The `data-target` attribute is what is responsible for displaying content in the preview.
* The `data-target` attribute is usually applied to `<input>` tags to move there content from the admin side to the template side.
* Only the contents of `<input>` fields are saved to re-create the GUI on page-load again. Everything else in the GUI is gathered from the `admin.html` file. Anything added to the `admin.html` using JS will not be saved and therefore not rendered on the next page-load.
* Ideal indentation is two spaces.
* Class names should be hyphenated and not in Camel Case. (Ideally)
  
  
  
## admin.js

The `admin.js` file is where you write all the JavaScript or jQuery(preferred) for the user to interact with the GUI. You do not have to worry about the `data-target`'s. Those have already been taken care of by us and abstracted from the user. Any other interaction that you need to support using JavaScript should be written here.

**jQuery** is preferred. jQuery gets rid of a lot of cross-browser compatibility issues. It also increases efficiency and productivity. Thats why you will see us using jQuery in every module we've written.

![](http://snowball.openhtml.org/wp-content/uploads/2015/09/adminJS.png)

### Structure

* To be able to use `$()` instead of `jquery()` wrap everything in <br>
        ```
        (function ($) { /* Put Content Here */ })(jQuery);
        ````

* You are making the user interact with the GUI. Your code works only only with the GUI side. In extreme cases you may control the preview but only on the admin page and not on the template page

* Keep in mind that the complete GUI is being created dynamically and therefore a direct `.click();` will not work.

* Every interaction with the user should be scope to `#snowball-main` and then `.snowball-block-nameOfYourBlock` (`snowball-block-image` in the example above.).
  
  

## template.html

The `template.html` file is where you create the structure for displaying what the user has created. This is not the complete web-page that is generated. This corrosponds to the blocks input. So for example for the image block, the `template.html` is shown in the image below.

![](http://snowball.openhtml.org/wp-content/uploads/2015/09/templateHTML.png)

### Structure

* Everything should be wrapped in a `<section></section>` tag
* The `<section></section>` tag should have <strong>at least 2 classes</strong>. <code>snowball-block` and <code>snowball-block-nameOfYourModule`.
* If an input field had a `data-target` in the `admin.html` file that can be pulled here by wrapping the target name in <b><i>2 curly braces</i></b>. <br>
For example, the `border-radius` attribute is being pulled here on `[line 7]` from the input field in `admin.html [line 12]`
* Any style that needs to be applied to the preview/output being created, should be applied last and should be scoped.
  
  
  
## admin.json

The `admin.json` file is where you add the META properties your module. The data it hold is the font-icon for the button list. The name of your module. And tags under which it may categorized

![](http://snowball.openhtml.org/wp-content/uploads/2015/09/adminJSON.png)

### Structure

* `iconClasses`: These are the font classes for the button bar Icon. These should be font-awesome classes.
* `name`: This is the name of your module. (Preferably one word)
* `tags`: These are the categories your module falls under. For ex. Image has basic and media since it falls under both of those categories.


# Things To Remember
* The [gulp](https://github.com/thomaspark/snowball/wiki/Setup#running-gulp) task should be running while you're developing. If `gulp` is not running you will not be able to test and your script will not be added to the webpage.
