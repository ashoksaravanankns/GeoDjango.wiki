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

# Project level settings

### Registering app

**settings.py**

`INSTALLED_APPS = [`
    `'django.contrib.admin',`
    `'django.contrib.auth',`
    `'django.contrib.contenttypes',`
    `'django.contrib.sessions',`
    `'django.contrib.messages',`
    `'django.contrib.staticfiles',`
    `'django.contrib.gis',`
    `'leaflet',`
    `'location',`
`]`

**urls.py** 

`from django.conf.urls import url,include`

`urlpatterns = [`

    `path('admin/', admin.site.urls),`

    `url(r'^', include('location.urls')),    `
`]`


# Installing Spacial Database and extensions

 Here Postgres is used since it supports spacial extensions

Following packages should be installed with Homebrew

`$ brew install postgresql`
`$ brew install postgis`
`$ brew install gdal`
`$ brew install libgeoip`

if other package other than Homebrew is used or windows user then follow [this link](https://docs.djangoproject.com/en/2.0/ref/contrib/gis/install/#macos) for platform-specific instructions.

### Creating a spatial database

PostGIS 2 includes an extension for PostgreSQL that’s used to enable spatial functionality:

`postgres# CREATE USER postgisadmin PASSWORD 'ashok';`

`postgres# CREATE DATABASE locationmapping OWNER postgisadmin;`

`$ psql locationmapping`

`> CREATE EXTENSION postgis postgis_topology;`

configure Database settings in 

**settings.py**

`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.contrib.gis.db.backends.postgis',`
        `'NAME': 'locationmapping',`
        `'USER': "postgisadmin",`
        `'PASSWORD': "ashok",`
        `'HOST':'localhost',`
        `'PORT':'5432',`
    `}`
`}`

# App level settings

Now create models with name , location pointField and objects field and assign objects to GeoManager()

**In order to conduct geographic queries, each geographic model requires a GeoManager model manager. This manager allows for the proper SQL construction for geographic queries; thus, without it, all geographic filters will fail.**

apply migrations and migrate app. create super user, login to django admin panel and create Location points of your choice on map. now db will contain location data sets with points. we can also configure. to use leaflet in map install **django-leaflet** external library by using `pipenv install django-leaflet` . Leaflet map can be configured as follows in 

**settings.py**

`LEAFLET_CONFIG = {`
    `'DEFAULT_CENTER':(10.9960612,76.9677666),`
    `'DEFAULT_ZOOM':12,`
    `'MIN_ZOOM':2,`
    `'MAX_ZOOM':20,`
    `'SCALE':'metric',`
    `'ATTRIBUTION_PREFIX':'Powered by Desmoslab Pvt ltd',`
`}`


Now create views to filter queries from backend with following function

**views.py**

`def get_data(request):` 
  
    `lat = float(request.GET.get('latitude'))`

    `lng = float(request.GET.get('longitude'))`

    `radius = int(request.GET.get('radius'))`

    `point = Point(lng, lat)`

    `data = serialize('geojson',Location.objects.filter(location__distance_lt=(point, Distance(km=radius))))`

    `# data = serialize('geojson',Location.objects.all())`

    `return HttpResponse(data,content_type='json')`

Now create urls.py inside location app folder

**urls.py**

`from django.conf.urls import include,url`

`from .views import HomePageView ,get_data`

`urlpatterns = [`
    `url(r'^$',HomePageView.as_view(),name="home"),`

    `url(r'^data/$',get_data,name="data"),`

`]`

Now configure django to render templates

**settings.py**

`TEMPLATES = [`
    `{`

        `'BACKEND': 'django.template.backends.django.DjangoTemplates',`

        **`'DIRS': [os.path.join(BASE_DIR,'templates')],`**

        `'APP_DIRS': True,`

        `'OPTIONS': {`

            `'context_processors': [`

                `'django.template.context_processors.debug',`

                `'django.template.context_processors.request',`

                `'django.contrib.auth.context_processors.auth',`

                `'django.contrib.messages.context_processors.messages',`

            `],`
        `},`
    `},`
`]`

`STATIC_URL = '/static/'`

`STATICFILES_DIRS = (`

    `os.path.join(BASE_DIR,'static'),`

`)`


# Rendering map in view 

create folder templates in project level and add index.html and use template view to render html in views.py

include static assests in static folder (leaflet.js). now import leaflet.js and leaflet.css in index.html
render leaflet map using ` {% leaflet_map "gis" %}`.

**index.html**

getLocation function captures user entered address and calls **getData** function which use google map geocoder api for geocoding given address and get location geometry based on address and calls **drawMap** function in success callback . drawmap function then make post request to the url endpoint which holds datasets and pass the coords and radius(hardcoded here but can be dynamic) dynamically to get_data function in **views.py** which in turn returns necessary datasets and marker is drawn to map on success callback.
Note: post request should be sent along with X-CSRFToken . to create csrftoken create and use cookies by using
`let csrftoken = document.cookie.replace(/(?:(?:^|.*;\s*)csrftoken\s*\=\s*([^;]*).*$)|^.*$/, "$1");`



