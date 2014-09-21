# Overview
The Visa status idea was originally brought to us by checkee.info

The website structure is generally inherited from UCenter Home. It has few entry point php files and each of these entry points take an action parameter. Then the entry point file dispatch the requests to different process scripts according to the action parameter.

# Modules
The actions are dispatched to a processing unit. The units are located inside module directory. For now, there are 5 modules here and called _footer, _header, _menubar, case, index. The module folder that starts with a underscore means it is a shared module which can be used in other modules. A module is typically a page that can accomplish one kind of operation. For example, the index module is the main page of the website and can let user find and navigate through cases. And the case module is for showing the detail of a case and let the user who created this case to modify it.

# VISA status crawler
Another component we have is the program that can fetch the status of a case id from the official website. This crawler is written in javascript and runs on phantom platform. phantom is simply a 'headless browser' which does not have any GUI. However, we can write code to control it to enter a website and emulate user input programmatically.

# Synchronize with checkee.info
We currently have a script 'sync.php' to crawl and fetch the data from checkee.info and insert them into our database.