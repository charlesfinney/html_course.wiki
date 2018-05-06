# Setting up Multiple Domains with Apache
following youtube walk-through   
[![[5/8] Setting up Multiple Domains with Apache](http://img.youtube.com/vi/T4mAy5ILVE8/0.jpg)](http://www.youtube.com/watch?v=T4mAy5ILVE8)  
https://youtu.be/T4mAy5ILVE8  
  
login etc  
  
  first lets apt-get update, dist-upgrade, autoremove, autoclean in a single sudo command  
  
`sudo apt-get update && sudo apt-get dist-upgrade && sudo apt-get autoremove && sudo apt-get autoclean`  
  or more through from  
https://ubuntu-mate.community/t/automating-apt-get-update-upgrade-dist-upgrade-autoremove/770  
  
`sup () {`  
	`sudo apt-get update -y;`  
	`sudo apt-get upgrade -y;`  
	`sudo apt-get dist-upgrade -y;`  
	`sudo apt-get autoremove -y;`  
	`sudo apt-get upgrade -y;`  
	`sudo apt-get autoremove -y;`  
`}`  
  
next install tree app, to display a tree directory of our entire server  
  
`finney@PneumaToken ~ % sudo apt install tree`  
  
![tree app](https://github.com/charlesfinney/html_course/blob/master/tree_app.png)
## Step One — Create the Directory Structure
The first step that we are going to take is to make a directory structure that will hold the site data that we will be serving to visitors.  
  
Our document root (the top-level directory that Apache looks at to find content to serve) will be set to individual directories under the /var/www directory. We will create a directory here for both of the virtual hosts we plan on making.  
  
Within each of these directories, we will create a public_html folder that will hold our actual files. This gives us some flexibility in our hosting.  
  
For instance, for our sites, we're going to make two directories like this:  
  
$`sudo mkdir -p /var/www/example.com/public_html`  
and  
$`sudo mkdir -p /var/www/<span style="color:red">test.com</span>/public_html`  
  
The portions in red represent the domain names that we are wanting to serve from our VPS.  
Roses are \textcolor{red}{red}, violets are \textcolor{blue}{blue}