# GeoDjango
**GeoDjango** intends to be a world-class geographic Web framework. Its goal is to make it as easy as possible to build GIS Web applications and harness the power of spatially enabled data.

# Setup
Django (2.0) and Python (3.6x) or above are required

**Virtual Environments**
To install Pipenv we can use pip3 which Homebrew automatically installed for us alongside Python 3.

`$ pip3 install pipenv`

**Installing Django**

navigate to your project directory and now use Pipenv to install Django.

`$ pipenv install django`

after the virtual environment has been created activate it using

`$ pipenv shell`

Now create a new Django project using

`django-admin startproject geodjango .`

Now create a new Django app by using

`$ python manage.py startapp location`

#Project level settings

registering app 
**settings.py**

`INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'django.contrib.gis',
    'leaflet',
    'location',
]`

**urls.py** 

`from django.conf.urls import url,include
urlpatterns = [
    path('admin/', admin.site.urls),
    url(r'^', include('location.urls')),    
]
`



