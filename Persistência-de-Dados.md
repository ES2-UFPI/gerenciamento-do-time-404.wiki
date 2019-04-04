# Tutorial Django: Agenda de Eventos

Neste tutorial iremos criar uma simples agenda de eventos, para conhecermos melhor como o Django funciona.

Para instalação do Django e uso do ambiente virtual, siga o tutorial de instalação.

## 1. Criando o projeto
No MacOS e no Linux, dentro do seu ambiente virtual, execute o seguinte comando:
```
$ django-admin startproject agenda
```

django-admin é um script que criará os diretórios e arquivos para você. Agora, você deve ter uma estrutura de diretório parecida com isso:
```
agenda
├───manage.py
├───agenda
│        settings.py
│        urls.py
│        wsgi.py
│        __init__.py
└───requirements.txt
```
manage.py é um script que ajuda com a gestão do site. Com ele, podemos iniciar um servidor de web no nosso computador sem instalar nada, entre outras coisas.

O arquivo settings.py contém a configuração do seu site.

Vamos ignorar os outros arquivos por enquanto pois não vamos modificá-los. Só precisamos lembrar de não excluí-los acidentalmente!

## Configurando um Banco de Dados

Existem vários software de banco de dados diferentes que podem armazenar dados para o seu site. Nós vamos usar o padrão do Django, o sqlite3.

Isto já está configurado nesta parte do seu arquivo ```agenda/settings.py```:
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```
Para criar um banco de dados para a nossa agenda. Dentro do seu diretório raíz do projeto, execute o seguinte comando:
```
python manage.py migrate 
```
Se isso der certo, você deve ver algo assim:
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying sessions.0001_initial... OK
```

## Iniciando o servidor web
Ainda no diretório raíz do projeto, execute o seguinte comando:
```
python manage.py runserver
```
Para verificar se seu site está realmente rodando, abra se navegador e digite ```http://127.0.0.1:8000/``` na barra de navegação.

![Tela Inicial do Django](https://tutorial.djangogirls.org/pt/django_start_project/images/install_worked.png)

Parabéns! Você criou seu primeiro site :)

## Criando nosso modelo de Evento

Para manter tudo arrumado, vamos criar uma aplicação separada dentro do nosso projeto. Aplicações nos ajudam a manter nosso site organizado, pois cada componente será uma aplicação diferente. No nosso caso, teremos somente uma aplicação: a de eventos!

Para criar uma aplicação, execute o seguinte comando:
```
python manage.py startapp evento
```

Você vai notar que um novo diretório ```evento``` foi criado e que ele contém vários arquivos. Algo como a lista abaixo:
```
agenda
├── evento
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   │   └── __init__.py
│   ├── models.py
│   ├── tests.py
│   └── views.py
├── db.sqlite3
├── manage.py
└── agenda
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

Depois de criar uma aplicação, também precisamos dizer ao Django que ele deve usá-la. Fazemos isso no arquivo ```agenda/settings.py```. Precisamos encontrar o INSTALLED_APPS e adicionar uma linha com 'evento', logo acima do ']'. O resultado final ficará assim:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'evento',
]
```
### Criando um modelo de evento

No arquivo ```evento/models.py``` definimos todos os objetos chamados Modelos -- este é um lugar em que vamos definir como será nosso evento.

Vamos abrir ```evento/models.py```, remover tudo dele e escrever o código assim:
```
from django.db import models

class Evento(models.Model):
	titulo = models.CharField(max_length=30)
	descricao = models.CharField(max_length=60)
	data_inicio = models.DateField()
	data_fim = models.DateField()

```

Todas as linhas começando com from ou import são linhas que adicionam alguns pedaços de outros arquivos. Então ao invés de copiar e colar as mesmas coisas em cada arquivo, podemos incluir algumas partes com from... import ....

class Evento(models.Model): -- esta linha define o nosso modelo (é um objeto).

class é uma palavra-chave especial que indica que estamos definindo um objeto.
Evento é o nome do nosso modelo. Nós podemos dar um nome diferente (mas precisamos evitar caracteres especiais e espaços em branco). Sempre inicie o nome de uma classe com uma letra em maiúsculo.
models.Model significa que o Evento é um modelo de Django, então o Django sabe ele que deve ser salvo no banco de dados.
Agora definimos as propriedades que comentamos acima: titulo, descricao, data_inicio, data_fim. Para fazer isso, é necessário definir um tipo para cada campo (É um texto? Um número? Uma data? Uma relação com outro objeto, por exemplo, um usuário?)

models.CharField - é assim que definimos um texto com um número limitado de caracteres.
models.DateField - este é uma data e hora.

Você deve dar uma olhada na documentação do Django se quiser saber mais sobre campos de modelos e como definir outras coisas além das descritas acima (https://docs.djangoproject.com/en/2.0/ref/models/fields/#field-types).

### Criando tabelas para nossos modelos de banco de dados

O último passo é adicionar nosso novo modelo ao banco de dados. Primeiramente, precisamos fazer com que o Django entenda que fizemos algumas alterações nos nossos modelos. (Nós acabamos de criar um modelo de Evento!) Vá para o console e execute o comando:

```
python manage.py makemigrations
```

Deve ficar assim:
```
Migrations for 'evento':
  evento/migrations/0001_initial.py
    - Create model Evento
```

O Django preparou um arquivo de migração que precisamos aplicar ao nosso banco de dados. Execute:

```
python manage.py migrate
```

e a saída deve ser:
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, evento, sessions
Running migrations:
  Applying evento.0001_initial... OK

```

Pronto! Nosso modelo Evento já está no banco de dados! Agora vamos fazer com que possamos cadastrar e visualizar nossos eventos.

## Criando nossa página inicial do site: Lista de Eventos

Primeiro devemos dizer ao django que, quando o usuário acessar ```http://127.0.0.1:8000/```, queremos que ele mostre nossa página inicial. Para isso, vá em ```agenda/urls.py```, remova todo o código que estiver lá, e cole o este:

```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
  path('', include('evento.urls')),
  path('admin/', admin.site.urls),
]

```

No código acima, estamos linkando cada caminho(path) que o usuário tentar acessar, com uma funcionalidade. Assim, quando o usuário acessa ```http://127.0.0.1:8000/``` (que é equivalente ao texto vazio '' no nosso código), redirecionamos ele para os caminhos da nossa aplicação evento.

Portanto, devemos agora abrir criar um arquivo chamado ```urls.py``` dentro da diretório ```evento```. Nele, cole o seguinte código:

```
from django.urls import path, include
from . import views

app_name = 'evento'
urlpatterns = [
  path('', views.home, name='home'),
]

```

Agora, quando o usuário acessar ```http://127.0.0.1:8000/```, vamos chamar uma função ```home```, que deve estar contida no arquivo ```views.py```, dentro desse mesmo diretório. Demos um nome a esse caminho, chamamo-os de 'home'. Repare também que criamos uma variável chamada ```app_name```, que servirá para referenciarmos nossos caminhos(URLs) pela forma ```evento:nome_do_caminho```.

Vamos criar nossa primeira função para renderizar nossa página de listagem de eventos. No arquivo ```evento/views.py```, remova tudo e cole o seguinte código:

```
from django.shortcuts import render
from .models import Evento

def home(request):
  # Recebe todos os eventos cadastrados
  eventos = Evento.objects.all()
  
  return render(request, "evento/home.html", {'eventos': eventos})
```

Nesse código, importamos o nosso modelo de Evento. Criamos também uma função chamada ```home```, que recupera todos os eventos do banco de dados, como visto na linha ```eventos = Evento.objects.all()```. Por fim, ela retorna uma página html chamada ```home```, passando a lista de eventos recuperados.


Agora precisamos da nossa página ```home```, que foi referenciada no código acima. Para isso crie dois diretório dentro da posta ```evento```, no seguinte formato: ```templates/evento```. A estrutura do diretório ```evento``` deve ficar assim:

```
evento
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   │   └── __init__.py
│   ├── templates
|       └── evento
│   ├── models.py
│   ├── tests.py
│   └── views.py
```

Ótimo! Essa estrutura de pasta permite que possamos referenciar nossas páginas HTML utilizando somente ```evento/nome_da_pagina.html```.

Dentro do diretório ```evento/templates/evento``` crie um arquivo chamado ```home.html``` e cole o seguinte código:

```
<!DOCTYPE html>
<html>
<head>
  <title>Agenda de Eventos</title>
</head>
<body>
  <h2>Eventos</h2>

  {% for evento in eventos %}
        <h5>{{ evento.titulo }}</h5>
        <h6>{{ evento.data_inicio }} - {{ evento.data_fim }}</h6>
        <p>{{ evento.descricao }}</p>
        <br>
  {% endfor %}

  <a href="" role="button">+ Novo Evento</a>
</body>
</html>
```

Não entraremos em detalhes do HTML, mas vamos focar na seguinte parte:
```
{% for evento in eventos %}
        <h5>{{ evento.titulo }}</h5>
        <h6>{{ evento.data_inicio }} - {{ evento.data_fim }}</h6>
        <p>{{ evento.descricao }}</p>
        <br>
{% endfor %}

```

Na tag <a>, temos:
```
<a href="{% url 'evento:novo_evento' %}" role="button">+ Novo Evento</a>
```
Isso faz com que, ao clicar no botão, redirecione para o caminho 'novo_evento', que criaremos logo logo.

No código acima, iteramos sobre a lista passada pela função ```home```, em ```evento/views.py```. Os '{%' e '%}' que envolvem as expressões são formatos exigidos pelo Django para que possamos usar código python dentro do html. Para cada iteração, exibiremos as tags ```<h5>, <h6>, <p> e <a>``` do código, contentdo os atributos de cada evento (título, descricao, etc).

Pronto! Execute o comando ```python manage.py runserver``` (lembre-se sempre de estar no diretório raíz do seu projeto quando for rodar esse comando).

Eita, não aparece os eventos, né? Sim, pois ainda não cadastramos nenhum. Vamos fazer isso agora!

## Criando uma página para cadastrar eventos

Primeiramente, vamos no arquivo ```evento/urls.py``` e adicionar mais um path(caminho) após o último dentro de ```urlpatterns```:

```
path('novo_evento', views.novo_evento, name='novo_evento'),

```

Seu código deve ter ficado assim:
```
from django.urls import path, include
from . import views

app_name = 'evento'
urlpatterns = [
  path('', views.home, name='home'),
  path('novo_evento', views.novo_evento, name='novo_evento'),
]

```

Veja que, como no primeiro caminho, este novo path também faz referência a uma função dentro de ```evento/views.py```. Portanto, devemos criar tal função!

Dentro de ```evento/views.py```, apague tudo e cole o seguinte código:

```
from django.shortcuts import render, redirect
from .models import Evento

def home(request):
  # Recebe todos os eventos cadastrados
  eventos = Evento.objects.all()
  
  return render(request, "evento/home.html", {'eventos': eventos})

def novo_evento(request):
  if request.method == "POST":
    titulo = request.POST['titulo']
    descricao = request.POST['descricao']
    data_inicio = request.POST['data_inicio']
    data_fim = request.POST['data_fim']
    evento = Evento(titulo=titulo, descricao=descricao, data_inicio=data_inicio, data_fim=data_fim)
    evento.save()
    return redirect('/')
  
  return render(request, "evento/novo_evento.html")
```

Essa nova função adicionada faz duas coisa: se a requisição não for POST, ela renderiza a página somente. Caso positivo, ela pega os parâmetros da requisição POST (que são os inputs do formulário da página), salva em variáveis e envia para um modelo de evento e o salva no banco de dados, redirecionando o usuário para a página de lista de eventos (o caminho '/'). Repare que chamamos a função ```redirect```, portanto ela também foi importada na primeira linha do código.

Agora, por último, criamos o arquivo ```evento/templates/evento/novo_evento.html```, e colamos o seguinte código:

```
<!DOCTYPE html>
<html>
<head>
  <title>Agenda de Eventos</title>
</head>
<body>
  <h2>Novo Evento</h2>

  <form method="POST" action="{% url 'evento:novo_evento' %}">
    {% csrf_token %}

    <label for="titulo">Título</label>
    <input type="text" class="form-control" name="titulo">
    <br>
    <label for="descricao">Descricao</label>
    <input type="text" class="form-control" name="descricao">
    <br>

    <label for="data_inicio">Data de Início</label>
    <input type="date" class="form-control" name="data_inicio">
    <br>

    <label for="data_fim">Data de Término</label>
    <input type="date" class="form-control" name="data_fim">
    <br>

    <button type="submit" class="btn btn-primary">Salvar</button>
    </form>
</body>
</html>
```

Essa página contém somente um formulário, que aponta para o nosso caminho 'novo_evento' que fizemos anteriormente, passando os dados do formulário ao clicar no botão salvar.

## Fim!

Pronto! Execute o comando ```python manage.py runserver``` e você poderá criar um evento e ver todos os eventos cadastrados.