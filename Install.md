
The original development of this project was made on Ubuntu 14.04 and Debian 8 using Python 2.7.9 and Django 1.8.6.

## Install Debian/Ubuntu Version

### Requerired 
For all the librarys required by Python you could use de requeriments.txt file placed in the repository.     
 
pip install -r requirements.txt


Additionaly to Python modules you will need install:
Postgresql  
`sudo apt-get install postgresql`     
`sudo -u postgres psql postgres`         
`\password postgres`      

DDrescue     
You need ddrescue for the hard drive recuperation part.  
`sudo apt-get install gddrescue`

Smartctl     
You need smartctl to get the hard drive serial number.
`sudo apt-get install smartmontools`

Sleuthkit     
`sudo apt-get install sleuthkit`

Swig    
`sudo apt-get install swig`


Libtsk      
`sudo apt-get install libtsk-dev`

Pytsk3  
`sudo apt-get install python-dev`    
`sudo pip install pytsk3`

By default OwadeReborn should be placed in /opt folder. 
If you would like to change de default OwadeReborn you will need to change the variable PROJECT_DIR in owadeRebornDjango/owade/constants.py

### Optional 
Pgadmin  
`sudo apt-get install pgadmin3`

### Configure
First of all you will need to specify where the images and files are going to be located.            
In constants.py we will modify:     
     `EXT_HDRIVE = "/media/lannister/TOSHIBA EXT/storage"`     
     `IMAGE_DIR = EXT_HDRIVE + "/image"`     
     `FILE_DIR = EXT_HDRIVE + "/file"`     

Usually forensic image files need a lot of disk space the disk specify in EXT_HDRIVE will be the disk where all this files are going to be placed.      

IMAGE_DIR will be the directory inside the EXT_HDRIVE where the forensic images will be. If you perform a ddrescue from OwadeReborn will placed in this directory.      

If you already have your forensic image you could specify the folder in IMAGE_DIR.      

FILE_DIR will be the directory inside the EXT_HDRIVE where we will save the files extracted from the image.     


