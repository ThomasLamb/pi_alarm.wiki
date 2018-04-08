* [Initial setup](#initial-setup)
* [Getting recent changes](#getting-recent-changes)

# Initial Setup
1. Grab the repository clone URL from GitHub
2. then SSH into Pi
3. Create a folder to store the project... say maybe `/git/pi_alarm_prod`
```
sudo mkdir /git
sudo mkdir /git/pi_alarm_prod
```
4. Make a symbolic link to the `/var/www` directory:
```
sudo ln -sfd /git/pi_alarm_prod/app /var/www
```
5. Install Git
```
sudo apt-get install git
```
6. run `sudo git clone <clone URL> /git/pi_alarm_prod`
   in the future may want to change this to be a symbolic link so that I can easily switch between different versions, then maybe we wouldn't need to `sudo` each command too?
7. when you make changes to repository then just need to run `sudo git pull`
8. and finally restart the web services
```
sudo service nginx restart
sudo service uwsgi restart
```

# Getting recent changes
1. Change directory to the Git folder:
```
cd /var/www
```
2. Run command to pull latest changes (using `sudo` because the `/var/www` folder security permissions)
```
sudo git pull
```
3. Restart the web services
```
sudo service nginx restart
sudo service uwsgi restart
```