To create a PHP include, use a text editor like Sublime Text 3 and so forth.  

First, you want to create your directory with your *root* folder and *assets* inside.  
You can optionally create an includes folder for your other PHP files.  
  
Next, create the includes.  
These will be files full of HTML code or whatever you want to implement on your website.  
For example, I want to make a header for the top of my page.  
Rather than typing it out and repeating the same code on multiple HTML or PHP files, I can type it once in this header.php file and refer to it later in my implementation files.  
**Example**  
```php
<!--header.php-->
<DOCTYPE! html>
<head>
<title>Hello world</title>
</head>
<body>
<h1>This is my header!</h1>
```  
  
Now that you have your include file, just refer to it in any implementation file you have.  
For example, I will have my index.php file.  
The syntax for calling the include file is:  
```php
<?php
include ('header.php');
?>
```
  
This is great and all, but a different and better way to call it is:  
```php
<?php
include $_SERVER['DOCUMENT_ROOT']."/lib/sample.lib.php";
?>
```
> So you can move script anywhere in web-project tree without changes.   
  
*credit goes to snowyurik*  