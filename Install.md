
The original development of this project was made on Ubuntu 14.04 and Debian 8 using Python 2.7.9 and Django 1.8.6.

## Install Debian/Ubuntu Version

### Requerired 
For all the librarys required by Python you could use de requeriments.txt file placed in the repository.     
 
pip install -r requirements.txt


Additionaly to Python modules you will need install:
Postgresql  
    sudo apt-get install postgresql

DDrescue     
You need ddrescue for the hard drive recuperation part.  
    sudo apt-get install gddrescue

Smartctl     
You need smartctl to get the hard drive serial number.
    sudo apt-get install smartmontools

Mmls      
You need mmls to see partition informations.
    sudo apt-get install sleuthkit

Sleuthkit     
    sudo apt-get install sleuthkit

Libtsk      
    sudo apt-get install libtsk-dev

Pytsk3  
    sudo pip install pytsk3


By default OwadeReborn should be placed in /opt folder. 
If you would like to change de default OwadeReborn you will need to change the variable PROJECT_DIR in owadeRebornDjango/owade/constants.py

### Optional 
Pgadmin  
    sudo apt-get install pgadmin3






