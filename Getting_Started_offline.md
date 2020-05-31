# GETTING STARTED 


## Installation : 
### This project is intended to be hosted on a webserver. In case you want to run and test in a local environment you must following these steps:
*  Download latest OpenCQ folder from _REVAMPED OPENCQ_ folder . It will be of the form **update_vXX_**.
* Download the latest database dump from _databases_ folder. It will be of the form **xxxxx.sql**.
* Install XAMPP from their official site and navigate to the installation folder .Navigate to (Installation directory)> XAMPP>htdocs and paste your updatevXX folder.
* Open browser and type `http://localhost/updatevxx/` where updatevxx is your folder name e.g updatev4
* At this point there is no database connected , so the website won't function . Navigate to `localhost/phpmyadmin/` select sql backup > upload the xxxxx.sql file downloaded earlier. You can also setup your own database by creating the tables manually . Select new database, enter database configuration details and proceed forward .
