# Setting up Multiple Domains with Apache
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
