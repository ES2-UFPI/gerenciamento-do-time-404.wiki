# Google Maps API:

## Introdução

Neste tutorial iremos mostrar de forma bem simples como colocar um marcador em um mapa do Google Maps.


## 1. Criar uma página HTML

Observe o código de uma página HTML básica.

    <!DOCTYPE html>
	<html>
	  <head>
	    <style>
	      #map {
	        width: 100%;
	        height: 400px;
	        background-color: grey;
	      }
	    </style>
	  </head>
	  <body>
	    <h3>Demonstração de Mapa</h3>
	    <!--O elemento div para o mapa -->
	    <div id="map"></div>
	  </body>
	</html>

Note que isto é uma página HTML bastante simples, contendo apenas um título, um elemento `div` chamado "map" que guardará o mapa e um elemento `style` que define o tamanho do mapa.

**Entendendo o código...**
	
O código abaixo cria uma página HTML que consiste em um cabeçalho e um corpo.

    <html>
	 <head>
	 </head>
	 <body>
	 </body>
	</html>

Você pode adicionar um título sobre o mapa usando o código abaixo.

    <h3>Demonstração de Mapa</h3>
Neste estágio do tutorial, o `div` aparece apenas como um bloco em cinza, porque não adicionamos um mapa ainda. O código abaixo descreve o CSS que estabelece o tamanho e a cor do `div`.

    <style>
	 #map {
	   width: 100%;
	   height: 400px;
	   background-color: grey;
	 }
	</style>


## 2. Adicionando um marcador ao mapa

Aqui iremos mostrar como carregar a API dentro da página web, e como escrever seu próprio código JavaScript para adicionar um marcador ao mapa.

    <!DOCTYPE html>
	<html>
	  <head>
	    <style>
	      /* Estabelece o tamanho do elemento div que contém o mapa */
	      #map {
	        height: 400px;  /* A altura do mapa é de 400 pixels */
	        width: 100%;  /* A largura do mapa é a largura da página */
	       }
	    </style>
	  </head>
	  <body>
	    <h3>Demonstração de Mapa</h3>
	    <!--O elemento div para o mapa -->
	    <div id="map"></div>
	    <script>
	// Inicializa e adiciona o mapa 
	function initMap() {
	  //  O local a ser marcado, no caso sera o deparamento de computacao da ufpi
	  var local: -5.056134, lng: -42.789867};
	  // desenha o mapa invocando o metodo da API, com o centro definido na variavel "local"
	  var map = new google.maps.Map(
	      document.getElementById('map'), {zoom: 18, center: local});
	 // desenha o marcador no local estabelecido
	  var marker = new google.maps.Marker({position: local, map: map});
	}
	    </script>
	    <script async defer
	 //Substitua YOUR_API_KEY pela sua chave da API
	    src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap">
	    </script>
	  </body>
	</html>
	
**Entendendo o código...**	

Note que o código acima não contém mais o CSS que dava cor cinza ao `div`. Isso não será mais necessário pois `div` agora conterá um mapa.

No código abaixo o `script` carrega a API da URL especificada, no caso, a chave da API.

    <script async defer
      src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&callback=initMap">
    </script>

O parâmetro do `callback` executa a função `initMap`depois que a API é carregada. O atributo `async`da permissão ao browser para continuar renderizando o resta da página enquanto a API carrega. O parâmetro `key` contém a sua chave da API.

O código abaixo contém a função `initMap` que inicializa e adiciona a página quando a página carrega.

    <script>
      function initMap() {
      }
    </script>
  Esse outro constrói um novo objeto Google maps, e adiciona sua propriedades como o centro e o nível de zoom.

      var local = {
        lat: -5.056134, lng: -42.789867
      };
      var map = new google.maps.Map(
        document.getElementById('map'), {
          zoom: 18,
          center: local
      });
    coorde

As coordenadas do mapa são inseridas em ordem: latitude e longitude. Assim como está no código.

O código a seguir coloca um marcador no mapa. A propriedade `position` estabelece a posição do marcador.

    var marker = new google.maps.Marker({
      position: local,
      map: map
    });


## 3. Conseguindo uma chave de API
Aqui explicaremos como autenticar sua aplicação no Maps JavaScript API.

Siga estas etapas para obter uma chave de API:

 - Vá para o console de Google Cloud Plataform;
 - Crie ou selecione um projeto;
 - Clique em Continuar para ativar a API  e quaisquer serviços relacionados;
 - Na página Credenciais, obtenha uma chave de API( e defina as restrições da chave).

Depois de concluir todas as etapas você já poderá utilizar a sua chave.
 
## Finalizando

Nessa parte do tutorial você já deve ter uma noção de como funciona a API do Google Maps.

Com a chave de API em mãos, você mesmo pode tentar executar os código do tutorial, basta copia-los em um editor de texto, colocar a sua chave e salvar com um nome que termine com **.html** , como por exemplo, **meu_mapa.html**.

Feito isto, basta abrir o arquivo com seu browser para visualizar o mapa.

Disponibilizaremos também uma ferramenta web para edição dos códigos [aqui](https://jsfiddle.net/adailtonasp/y3g7p4d2/11/) .

Obrigado por chegar até aqui! Sinta-se livre para edita os códigos desse tutorial como quiser.

Para mais informações sobre o Maps JavaScript API você pode consultar toda a referência [aqui](https://developers.google.com/maps/documentation/javascript/reference/?hl=pt).

=)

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