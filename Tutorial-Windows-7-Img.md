### Run
From Owade Reborn project:     
     ``sudo python manage.py runserver 8080``     

### Extract Files from a Windows 7 dd image
First of all we copy our forensic image to our IMG_DIR, specify in constants.py.        
After copy our forensic we could run the OwadeReborn and it will recognize the forensic image.
    
![Owade Analyze](http://s30.postimg.org/dd9p90lq9/owade_Analyze.png)

From the Analyze section we will select the image and the option Extract files from dump. This option will find all the password storages and copy to FILE_DIR.    

If we do not like extract all the information we can deselect the options. 

### Extract Passwords from a Windows 7 dd image
This process should be launched **after** extract files process.    

We can specify a dictionary in this method. This dictionary will be used for cracking the Windows user passwords. 

If we do not like extract all the information we can deselect the options. 