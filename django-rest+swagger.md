# This is a django-rest implementation guide for windows with Swagger UI

## Step 1 : Install the Django and Django-rest framework.

```sh
pip install django
pip install django_rest_framework
```
## Step 2 : Create a new directory and enter the new directory
```sh
mkdir schoolapi
cd schoolapi
```
## Step 3 : Create a Django project  and enter the new project
```sh
django-admin startproject schoolall
cd schoolall
```
## Step 4 : Create a new app for your api 
```sh
django-admin startapp apistd
```
## Step 5 : Go to settings.py under your project folder schoolall

* Add   
        'rest_framework',
        'apistd',
In Installed Apps section as below :

  <img title="image 1" alt="Alt text" src="/Screenshots/Screenshot 2023-07-20 093424.png">


## Step 5 : Go to model.py under your api folder apistd and create a model :

```sh
from django.db import models

class Student(models.Model):
    first_name = models.CharField(max_length=255)
    last_name = models.CharField(max_length=255)
    grade = models.CharField(max_length=255)
    age = models.IntegerField()

    def __str__(self):
        return self.first_name
```
## Step 6 :Open powershell and navigate into your project folder schoolall and migrate your model as{Basically save your model tot the database}  :
```sh
python manage.py makemigrations
python manage.py migrate
```

# Step 7 Right click on your api folder apistd and create a new file serializers.py. This is to serialize the model you created.In this file serialize your model as :
```sh
from rest_framework import serializers
from .models import Student


class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ('first_name', 'last_name', 'grade', 'age')
```

## Step 8 : Go to view.py under your api folder apistd  and write the views as : 

```sh
from django.shortcuts import render

from rest_framework import generics
from .models import Student
from .serializers import StudentSerializer


class StudentList(generics.ListCreateAPIView):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

class StudentDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
```
## Step 9 : Go to your project folder school all and open urls.py and type :
```sh
from django.contrib import admin
from django.urls import path, include
urlpatterns = [
    path('api', include('apistd.urls')),
    path('admin/', admin.site.urls),

]
```

## Step 8 : Go to  api folder apistd, right click and create a file urls.py and write: 
```sh
from django.urls import path
from rest_framework.urlpatterns import format_suffix_patterns
from apistd import views


urlpatterns = [
    path('', views.StudentList.as_view()),
    path('<int:pk>/', views.StudentDetail.as_view()),
]
```

## Step 9 : Save all changes and navigate to your project folder schoolall through powershell and then run the Django server as :
```sh
python manage.py runserver

```
## Step 10 : Go to http://127.0.0.1:8000/api to check your api functioning


# Swagger integration

## Step 1 : Install the following

```sh
 pip install django-rest-swagger .
 pip install drf-yasg
 ```

## Step 2 : Go to settings.py in your project folder and under INSTALLED_APPS add the following

```sh
'rest_framework_swagger',
'drf_yasg',
```
## Step 3 : Go to settings.py in your project folder and add :

```sh
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS':
    'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 100,
    'DEFAULT_SCHEMA_CLASS': 'rest_framework.schemas.coreapi.AutoSchema' 
}
```

## Step 4 : Go to urls.py in your project folder schoolall and add :
 ```sh
 from drf_yasg.views import get_schema_view
from drf_yasg import openapi
schema_view = get_schema_view(
    openapi.Info(
        title="trial swagger",
        default_version='v1',
        description="Hello",
         ),
)
urlpatterns = [
    
    path('api/', schema_view.with_ui('swagger', cache_timeout=0),
         name='schema-swagger-ui'), 

    path('api', include('apistd.urls')),
    path('admin/', admin.site.urls),

]
 ```

 ## Step 5 Go to setting.py and add swagger settings like :

 ```sh
 SWAGGER_SETTINGS = {
    'SHOW_REQUEST_HEADERS': False,

    'SUPPORTED_SUBMIT_METHODS': [
        'get',
        'post',
    ]
}

 ```

 ## Run server and check swagger ui apis at http://127.0.0.1:8000/api/