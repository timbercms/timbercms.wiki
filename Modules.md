Components - Modules

## What are modules?
Modules are snippets of code to display on the front end, they can be placed within any defined section within the template.

## Defining custom modules
Described is the basic files that make up a module within Timber CMS

Create a directory from the root modules folder, within should be the following files:

### module.xml

Example:

    <?xml version="1.0" encoding="utf-8"?>
    <settings>
        <title>HTML</title>
        <description>Custom HTML Module.</description>
        <author>Chris Smith</author>
        <author_url>https://github.com/Smith0r</author_url>
        <version>1.2.0</version>
        <fields type="textarea" name="content" label="Module Content" />
    </settings>

There can be multiple fields instances with the following attributes

#### Fields
The following are the available field types

**text**

standard input field type=text

`<fields type="text" name="myTextField" label="My text field" placeholder="Enter a value" maxlength="50" class="shinyfield" required="required" />`
***
**textarea**

tinymce wysiwyg field
***
**date**

date picker

`<fields type="date" name="myDateField" label="My date field" class="shinyfield" required="required" />`
***
**file**

file upload

`<fields type="file" name="myFileUpload" label="My file upload" folder="articles" class="shinyfield" required="required" />`
***
**select**

Dropdown with options specified with comma seperated label|key items

`<fields type="select" name="myDropdown" label="My Dropdown" multiple="" values="First|one, Second|two, Third|three" />`
***
**sql**

Dropdown with options dynamically generated from database
***
**hidden**

Standard text input hidden from view
####

### template.php
template.php is the view file that should contain the HTML output for the module

### worker.php
worker.php should fetch all data required for the module to function. It should contain `class <ModuleName>Worker` with a public contructor that accepts two arguments; `ModuleModel $module` and `Database $database`.

