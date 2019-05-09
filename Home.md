Welcome to the my-django-shenanigans wiki!

To set up any project in Django, we need some simple steps that can be used for every project.

1. To start the project nobullshitonlyanswers:
(django_env) (base) C:\Users\hp>django-admin startproject nobullshitonlyanswers

(django_env) (base) C:\Users\hp>cd nobullshitonlyanswers

2. Creating database and adding superuser:

`CREATE DATABASE nboa`
    `WITH `
    `OWNER = postgres`
    `ENCODING = 'UTF8'`
    `LC_COLLATE = 'English_India.1252'`
    `LC_CTYPE = 'English_India.1252'`
    `TABLESPACE = pg_default`
    `CONNECTION LIMIT = -1;`
	
	
`CREATE USER nboa;`

`GRANT ALL on DATABASE nboa to "nboa";` (same as settings.py)

`ALTER USER nboa PASSWORD 'G9u1@345';` (same as settings.py)

`ALTER USER nboa CREATEDB;`

Adding project wise template: In update settings.py, add  **os.path.join(BASE_DIR, 'templates')**

3. After installing major libraries, we can freeze the requirements in requirements.txt so that the project can be run on a cloud server like Heroku.

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>pip freeze > requirements.txt



To set it up on heroku:
(django_env) (base) C:\Users\hp\nobullshitonlyanswers> heroku login

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>subl Procfile
Add **web: gunicorn nobullshitonlyasnwers.wsgi --log-file -**
Add a runtime.txt file ,and add **python-3.7.1** or whatever applicable

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>pip install gunicorn dj-database-url whitenoise psycopg2

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>pip freeze > requirements.txt

Set up your static assets in settings.py file

`# Static files (CSS, JavaScript, Images)`

`# https://docs.djangoproject.com/en/1.11/howto/static-files/`

`PROJECT_ROOT   =   os.path.join(os.path.abspath(__file__))`

`STATIC_ROOT  =   os.path.join(PROJECT_ROOT, 'staticfiles')`

`STATIC_URL = '/static/'`

`# Extra lookup directories for collectstatic to find static files`

`STATICFILES_DIRS = (`

    `os.path.join(PROJECT_ROOT, 'static'),`

`)`

`#  Add configuration for static files storage using whitenoise`

`STATICFILES_STORAGE = 'whitenoise.django.GzipManifestStaticFilesStorage'`

Add whitenoise middleware in settings.py

`MIDDLEWARE = [`

    `'whitenoise.middleware.WhiteNoiseMiddleware',`

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>heroku create nobullshitonlyanswers

Don't forget to add your heroku app name in settings.py

ALLOWED_HOSTS = ['nobullshitonlyanswers.herokuapp.com']

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>git init

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>heroku git:remote -a nobullshitonlyanswers

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>git add .

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>git commit

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>git push heroku master

If some errors related to collectstatic, disable it:

(django_env) (base) C:\Users\hp\nobullshitonlyanswers>heroku config:set     DISABLE_COLLECTSTATIC=1 

Rerun
(djan/go_env) (base) C:\Users\hp\nobullshitonlyanswers>git push heroku master
