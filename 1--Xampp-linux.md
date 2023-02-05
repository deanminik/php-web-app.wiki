Go to XAMPP and download the file xampp-linux-x64-8.2.0-0-installer.run the version obviously could be different 

https://www.apachefriends.org/

**Make the file executable:**
```
chmod +x xampp-linux-x64-8.2.0-0-installer.run
```
**Start installation** 

```
./xampp-linux-x64-8.2.0-0-installer.run
```
Follow the on-screen instructions to complete the installation process.
Once the installation is complete, you can start XAMPP by running the following command:
```
sudo /opt/lampp/lampp start
```
To verify that XAMPP is running correctly, open a web browser and navigate to http://localhost. You should see the XAMPP start page.

______________________________________________________

## Searching xampp after installation
Go to the root /opt/lampp

Then

## Run xampp

```
sudo ./manager-linux-x64.run
```
When xampp is running go to the tab Manage Server

To run all services, click on Start all 

##Apache Web Server in not running 

If some option is not working like msql, change the port

If apache web server does not run

Open the terminal and add this

```
sudo netstat -nap | grep :80
```

you will see something like tcp6 0 0 :::80 :::* LISTEN 1078/apache2

then run sudo kill 1078 - in my case 1078 (in your case probably another number) 

```
sudo kill 1078
```
Then you can add port 80 correctly by running the start button

## Create a project

Inside the /opt/lampp/name of your new project folder 
add a php file like index.php

Now open your browser and add this http://localhost/name of your folder project
Like this http://localhost/app