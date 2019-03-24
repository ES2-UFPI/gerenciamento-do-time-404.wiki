# Google Maps API:

# Django Rest Framework:
## Construindo a API

## Instalação:
Veja na seção de [Instalação e Configuração do Ambiente](https://github.com/ES2-UFPI/gerenciamento-do-time-404/wiki/Instala%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-do-Ambiente#django-rest-framework).

Adicione o  aplicativo que você criou  nas configurações do  _Django_. Entre em <nome_do_projeto>/settings.py e insira-o:

```
INSTALLED_APPS = (
    ...
    'rest_framework',
    'nome_do_aplicativo',
)
```

> Vamos supor que o nome do projeto é **evento** e o nome do aplicativo é
> **tutorial**.

### Models:

Vamos criar o objeto Evento em ***tutorial/evento/models.py***:

    from django.db import models
    from django.utils import timezone
    
    
    class Event(models.Model):
        title = models.CharField(max_length=200)
        staff = models.ForeignKey('auth.User', on_delete=models.CASCADE)
        event_date = models.DateTimeField(default=timezone.now)
        created_date = models.DateTimeField(default=timezone.now)
        description = models.TextField()


Para que o banco de dados reconheça nosso novo objeto, vamos realizar as migrações:
```
$ python manage.py makemigrations
```
### Serializers:
Agora vamos criar um novo módulo chamado ***serializers.py*** em ***tutorial/evento***.

    from rest_framework import serializers
    from .models import Event
    from django.contrib.auth.models import User, Group
    
    
    class EventSerializer(serializers.HyperlinkedModelSerializer):
        class Meta:
            model = Event
            fields = ('url', 'title', 'staff', 'event_date', 'created_date', 'description')
    

    class UserSerializer(serializers.HyperlinkedModelSerializer):
        class Meta:
            model = User
            fields = ('url', 'first_name', 'username', 'email', 'groups')
    
    
    class GroupSerializer(serializers.HyperlinkedModelSerializer):
        class Meta:
            model = Group
            fields = ('url', 'name')


### Views:
Vamos criar agora as views para que possamos manipular o objeto. Em ***tutorial/evento/views.py*** insira o código abaixo:

    from rest_framework import viewsets
    from .models import Event
    from django.contrib.auth.models import User, Group
    from .serializers import EventSerializer, UserSerializer, GroupSerializer
    
    
    class EventViewSet(viewsets.ModelViewSet):
        queryset = Event.objects.all()
        serializer_class = EventSerializer
    

    class UserViewSet(viewsets.ModelViewSet):
        queryset = User.objects.all()
        serializer_class = UserSerializer
    
    
    class GroupViewSet(viewsets.ModelViewSet):
        queryset = Group.objects.all()
        serializer_class = GroupSerializer

### Urls:
Criamos então as urls que serão os nossos *endpoints* da API em ***tutorial/tutorial/urls.py***:

    from django.contrib import admin
    from django.urls import include, path
    from rest_framework import routers
    from evento import views
    
    router = routers.DefaultRouter()
    router.register(r'events', views.EventViewSet)
    router.register(r'users', views.UserViewSet)
    router.register(r'groups', views.GroupViewSet)
    
    urlpatterns = [
        path('', include(router.urls)),
        path('admin/', admin.site.urls),
        path('api-auth/', include('rest_framework.urls', namespace='rest_framework'))
    ]

### Paginação:
É uma etapa opcional, porém deixa a API mais organizada. A paginação vai permitir uma quantidade de objetos por página na API e mudar de página:

Em ***tutorial/settings.py*** adicione:

    REST_FRAMEWORK = {
        'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
        'PAGE_SIZE': 10
    }

### Testando nossa API:
Podemos agora executar a API com o comando:
```
$ python manage.py runserver
```
A aplicação estará rodando em: http://127.0.0.1:8000/

Você terá como resultado:

![API de Evento](https://i.ibb.co/9gnSDNF/Screenshot-from-2019-03-23-22-24-08.jpg)

Verifique o código completo [aqui](https://github.com/anapauladsmendes/eventos-api).