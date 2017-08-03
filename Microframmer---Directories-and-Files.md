# Main Directories

* App
* Core
* logs
* public 
* vendor

## App
App is the main directory of framework where you will work on projects, coding the controllers, views, and models.
It also have Config and routes files, the config file is used to configure database info and errors. Routes file will handle the route paths for the project.

* Controllers [dir]
* Models [dir]
* Views [dir]
* routes.php [file]
* config.php [file]

![microframmer directory app ](https://image.prntscr.com/image/_BVphxezS8uFPKeG2bHHWQ.png)

## Core
Core directory contains the core functions/settings of the framework.This directory is sensitive, files in the directory are important to the framework to work correctly.

![microframmer core](https://image.prntscr.com/image/fsMU0H2MT_aGRSApqCkF2w.png)

## Public 
The public directory contains index.php to which the requests are pointed to by the server. public directory default files are, 

* bootstrap [dir]
* error [dir]
* .htaccess [file] 
* index.php [file]

NOTE: Your project assets such as images, stylesheets, javascript files shall be placed here.
![public microframmer](https://image.prntscr.com/image/gYbcDE2UQdKrYhIr3uqxuw.png)

## Vendor
The vendor directory is for dependencies such as twig engine.vendor is used by the framework for itself for plugins or packages.
Composer is mostly used to download such packages to the directory.

![vendor microframmer](https://image.prntscr.com/image/xPjlBt6QRKaoUPQ6nIRX7w.png) 