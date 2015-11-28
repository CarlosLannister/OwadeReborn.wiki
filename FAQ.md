### I can't login to OwadeReborn?    
Make sure that you run:       
    python manage.py createsuperuser    
Check the postgres db.     

### Django error connect with database?    
Make sure that you place your database paramenters en settings.py   
   
    DATABASES = {    
        'default': {    
            'ENGINE': 'django.db.backends.postgresql_psycopg2',    
            'NAME': 'owade',    
            'USER': 'postgres',    
            'PASSWORD': 'postgres',    
            'HOST': 'localhost',    
            'PORT': '5432',    
        }    
    }    

  