# Instalação no Linux:
> Os passos seguintes são para distribuições baseadas no Debian.
## Jekyll:
### Instalação:
Escolha um tema do *Jekyll* em [Jekyll Themes](http://jekyllthemes.org/). Faça download do tema escolhido.

O *Jekyll* é escrito na linguagem *Ruby*, então vamos instalar o *Ruby*:
```
$ sudo apt install ruby-full
```
Precisamos do gerenciador de pacotes do *Ruby*, o *gem*:
```
$ sudo apt install rubygems
```
Por fim, vamos instalar o *Jekyll*:
```
$ gem install jekyll bundler
```
### Execução:
Para executar o *Jekyll*, entre no diretório raiz do tema que você escolheu. E siga os seguintes passos:
```
$ cd <diretorio_do_tema>
```
Instale as dependências necessárias para o projeto com:
```
$ bundle install
```
Faça build do site com:
```
$ bundle exec jekyll serve
```
O projeto estará rodando localmente em: http://localhost:4000

## Django:
### Instalação:
Você vai precisar do *Python 3* para executar a última versão do *Django*. Provavelmente ele já está instalado no seu *Linux*. Verifique se está tudo okay:
```
$ python3 --version
```
Se não estiver instalado, instale com:
```
$ sudo apt install python3.6
```
É necessário antes de instalar o *Django* criar um ambiente virtual para isolar as versões dos projetos *Django* que você for codar. Para isso, usaremos a *virtualenv*.
Para criar um ambiente virtual para nosso projeto, execute:
```
$ python3 -m venv <nome_da_env>
```
Para ativar a *virtualenv* criada, execute:
```
$ source <nome_da_env>/bin/activate
```
Vamos agora precisar do gerenciador de pacotes do *Python*, o *pip*:
Você provavelmente tem ele já instalado. Se estiver instalado, faça atualização para garantir que esteja com a última versão:
```
$ python3 -m pip install --upgrade pip
```
Se não houver, execute:
```
$ sudo apt install python3-pip
```
Verifique se deu tudo certo:
```
$ pip3 --version
```
Por fim, instale o *Django*:
```
$ pip install Django
```
### Execução:
Para executar o *Django*, siga os seguintes passos:
Inicie o projeto:
```
$ django-admin startproject <nome_do_projeto>
```
Entre no diretório do projeto:
```
$ cd <nome_do_projeto>
```
Execute o projeto:
```
$ python manage.py runserver
```
O projeto estará rodando localmente em: http://127.0.0.1:8000/

## Django Rest Framework:
### Instalação:
Você vai precisar do *Python 3* para executar a última versão do *Django*. Provavelmente ele já está instalado no seu *Linux*. Verifique se está tudo okay:
```
$ python3 --version
```
Se não estiver instalado, instale com:
```
$ sudo apt install python3.6
```
É necessário antes de instalar o *Django* criar um ambiente virtual para isolar as versões dos projetos *Django* que você for codar. Para isso, usaremos a *virtualenv*.
Para criar um ambiente virtual para nosso projeto, execute:
```
$ python3 -m venv <nome_da_env>
```
Para ativar a *virtualenv* criada, execute:
```
$ source <nome_da_env>/bin/activate
```
Vamos agora precisar do gerenciador de pacotes do *Python*, o *pip*:
Você provavelmente tem ele já instalado. Se estiver instalado, faça atualização para garantir que esteja com a última versão:
```
$ python3 -m pip install --upgrade pip
```
Se não houver, execute:
```
$ sudo apt install python3-pip
```
Verifique se deu tudo certo:
```
$ pip3 --version
```
Por fim, instale o *Django* e também o *Django Rest Framework*:
```
$ pip install Django
```
```
$ pip install djangorestframework
```
### Execução:
Para executar o *Django Rest Framework*, siga os seguintes passos:
Inicie o projeto:
```
$ django-admin startproject <nome_do_projeto>
```
Entre no diretório do projeto:
```
$ cd <nome_do_projeto>
```
Instale o aplicativo:
```
$ django-admin startapp <nome_do_aplicativo>
```
Rode o seguinte comando para fazer as migrações no banco de dados:
```
$ python manage.py migrate
```
Crie um superusuário:
```
$ python manage.py createsuperuser --email admin@example.com --username admin
```
Adicione o *Django Rest Framework* nas configurações do *Django*. Entre em <nome_do_projeto>/settings.py e insira-o:
```
INSTALLED_APPS = (
    ...
    'rest_framework',
)
```
Execute o projeto:
```
$ python manage.py runserver
```
O projeto estará rodando localmente em: http://127.0.0.1:8000/
. Em outra seção iremos mostrar como criar a API.

## Docker:
### Instalação:
Atualize as suas dependências do sistema:
```
$ sudo apt update
```
Instale alguns pacotes pré-requisitos que permitem usar pacotes em *HTTPS*:
```
$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```
Adicione a chave *GPG* do repositório oficial do *Docker* ao seu sistema:
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Adicione o repositório do *Docker* ao *APT* sources:
```
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```
Atualize novamente o pacote de dependências do seu *Linux*:
```
$ sudo apt update
```
Instale agora o *Docker*:
```
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```
### Execução:
Para testar, execute:
```
$ sudo docker run hello-world
```
Você pode verificar que a imagem foi criada com:
```
$ sudo docker images
```

## Axios:
### Instalação:
Instale o último pacote no *Linux*:
```
$ sudo apt-get install curl python-software-properties
```
```
$ curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
```
Instale o *Node.js*:
```
$ sudo apt-get install nodejs
```
Verifique o *Node.js* e o *npm*:
```
$ node -v
```
```
$ npm -v
```
Instale o *axios*:
```
$ npm install axios
```

Você verá a execução na sessão de [Requisições ao Servidor](https://github.com/ES2-UFPI/gerenciamento-do-time-404/wiki/Requisições-ao-Servidor).

## PostgreSQL:
### Instalação:
Atualize o pacote de dependências do seu *Linux*:
```
$ sudo apt update
```
Instale o *PostgreSQL*:
```
$ sudo apt install postgresql postgresql-contrib
```
### Execução:
Para rodar o *PostgreSQL* no terminal, execute:
```
$ sudo -i -u postgres
```
Execute:
```
$ psql
```
Você vai ter algo assim:
```
postgres=# 
```
A partir deste ponto você pode executar consultas SQL. Para sair digite: \q.

# Instalação no Windows:

## Jekyll:

### Instalação:

A maneira mais fácil de instalar o Jekyll no Windows é utilizando o RubyInstaller.
 1. Baixe e instale a versão adequada do Ruby+Devkit no [RubyInstaller](https://rubyinstaller.org/downloads/). Use as opções padrões de instalação.
 2. No ultimo estágio de instalação marque a opção que menciona o `ridk install` e finalize. Uma janela do prompt de comando abrirá, basta pressionar ENTER para prosseguir.
 3. Finalizado o passo anterior, abra uma nova janela do prompt de comando e digite: `gem install jekyll bundler` e aguarde o término da instalação.
 4. Agora, para checar se tudo foi instalado corretamente, digite: `jekyll -v` para ver a versão instalada.

Se tudo ocorreu bem, você já pode utilizar o Jekyll no Windows!

Para testar você pode executar os seguintes comandos no prompt:

    jekyll new my-awesome-site
    cd my-awesome-site
    bundle exec jekyll serve

Abra o seu browser e digite `http://localhost:4000`. Você deverá visualizar a pagina web padrão do Jekyll.

## Django:

### Instalação:

**Instalando  *python***

Para instalar o Django no Windows você precisa primeiro ter o Python instalado. Para verificar se você já o possui, abra o prompt de comando e digite: `python --version`, se você conseguiu visualizar a versão do Python instalado na sua máquina significa que tudo está ok. Caso contrário, você precisará baixa a ultima versão desta [página](https://www.python.org/downloads/). Execute o instalador ,certifique-se que a caixa para adicionar o Python à variável `PATH` está marcada ,e então prossiga com a instalação clicando em `Instal Now`.

Finalizado a instalação execute novamente o comando `python --version` no prompt para verificar se a versão baixada é a mesma da instalada.

**Instalando *virtualenv* e *virtualenvwrapper***

Estas ferramentas fornecerão uma ambiente dedicado para cada projeto em Django criado. Isso irá economizar tempo no futuro quando você estiver pronto para implementar seu projeto.

Aqui iremos utilizar o gerenciador de pacotes do python, *pip*. No prompt de comando, digite: 

    pip install virtualenvwrapper-win

Então crie um ambiente para o seu projeto:

    mkvirtualenv meu-projeto

O ambiente virtual será criado automaticamente e você poderá ver "(meu-projeto)" próximo a linha de comando do prompt. Se você iniciar uma nova janela do prompt de comando sera necessário ativar o ambiente virtual novamente utilizando o seguinte comando:

    workon meu-projeto

Para sair do ambiente basta entra com o comando `deactivate`.

**Instalando *django***

Django pode ser instalado facilmente utilizando o *pip* e o ambiente virtual.

Na linha de comando, certifique-se que o ambiente virtual esta ativo, e execute o seguinte comando:

    `pip install django`

Isto irá baixar e instalar a ultima versão do Django lançada.

Depois da instalação ser finalizada, você pode verificar a versão instalada executando o comando `django-admin  --version`no prompt.

Se conseguiu visualizar a versão corretamente, a instalação foi concluída com sucesso!

## Django Rest Framework:

### Instalação

Para instalar o Django Rest Framewokr você vai precisar do Python e Django instalados. Então assumiremos que você já fez isso

**1** - Antes de tudo você precisará criar um ambiente virtual, utilize o comando:

    mkvirtualenv tutorial

Você poderá visualizar o indicador do ambiente no inicio da linha do prompt de comando.

Por padrão, o diretório onde se encontram os ambientes ficam em:

    C:\Users\"usuario"\Envs
Onde "usuario" é a sua pasta de usuário do Windows.

**2** - Entre no diretório acima e procure pela pasta do ambiente virtual que você acabou de criar, eles terão o mesmo nome. Copie o caminho para o diretório. No prompt de comando utilize o comando `cd` junto com o caminho copiado para abrir a pasta.

**3** - Execute o comando `pip install django` para instalar o Django no ambiente virtual. Em seguida execute o comando `pip install djangorestframework`.

Se chegou até aqui sem nenhum problema, o Django Rest Framework foi instalado com sucesso!

Para testar, vamos criar um novo projeto!
Execute os comando:
```
django-admin startproject tutorial .
cd tutorial
```
Em seguida execute o seguinte comando para criar a aplicação e voltar a pasta anterior:
```
django-admin startapp quickstart
cd ..
```
Execute o comando `python manage.py migrate` para sincronizar o database do projeto pela primeira vez.

Em seguida será necessário criar um usuário e uma senha.(Não utilizaremos isso agora).
```
python manage.py createsuperuser --email admin@example.com --username admin
```
Digite uma senha e confirme para prosseguir.

Entre na pasta do ambiente virtual criado, copiado anteriormente, em depois entre na pasta do projeto.

Edite o código de  `settings.py` adicionando a linha `'rest_framework,'` a variável `INSTALLED_APPS`.

Pronto. Agora execute o comando `python manage.py runserver` para rodar o teste da API.

Abra seu browser e digite `http://127.0.0.1:8000`. Você devera ver a página padrão da ferramenta.

## Docker:

### Instalacao

Para começar a utilizar o Docker no Windows você precisará baixar o Docker Tollbox para Windows nesta [pagina](https://docs.docker.com/toolbox/overview/) (Talvez será necessário criar uma conta).

Siga as instruções: 
1. Baixe o arquivo e depois o execute. Mantenha as opções padrões do instalador e prossiga.

2. Finalizada a instalação, você precisará executar o Docker Quickstart Terminal que foi instalado pelo toolbox.
Nesse passo poderá ser requisitado a confirmação do usuário.

3. Caso tenha chegado até aqui sem nenhuma problema, o Docker foi instalado com sucesso!

Para testar se tudo foi instalado corretamente, abra um terminal e digite:

    docker --version
Você deverá visualizar a versão do Docker instalada na sua máquina.

Para testar se a instalação está funcionando vamos executar uma imagem do Docker, o "hello-world". Basta digitar:

    docker run hello-world

Você deverá visualizar uma mensagem semelhante a esta:

    Unable to find image 'hello-world:latest' locally
    latest: Pulling from library/hello-world
    ca4f61b1923c: Pull complete
    Digest: sha256:ca0eeb6fb05351dfc8759c20733c91def84cb8007aa89a5bf606bc8b315b9fc7
    Status: Downloaded newer image for hello-world:latest
    
    Hello from Docker!
    This message shows that your installation appears to be working correctly.
    ...

## Axios:

### Instalacao

Para instalar o Axios você precisara instalar o node.js antes. Você pode encontrar a página para download [aqui](https://nodejs.org/en/).Baixe e execute o instalador com as opções padrão selecionadas.

Em seguida iremos utilizar o npm para instalar o Axios. Para isso, temos que atualizar a versão no npm, com o seguinte comando:

    npm install npm -g

Agora, basta digita o comando:

     npm install axios
Se tudo ocorreu bem, o Axios foi instalado com sucesso!

## PostgreSQL:

### Instalacao

Para instalar o PostgreSQL você precisa baixa-lo nesta página.[página](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads). Selecione a ultima versão adequada para sua máquina.

Agora, basta executar o instalador. Você precisará definir uma senha, e uma porta de conexão para o database. Utilize as demais configurações padrões da instalação para prosseguir.

Não será necessário executar o Stack Builder na finalização da instalação.

Você precisará adicionar o diretório do comandos executáveis a variável de ambiente `PATH`. Abra o prompt de comando e digite o comando:

    setx PATH "%PATH%;C:\Program Files\PostgreSQL\11\bin"

Reinicie o prompt para as configurações terem efeito.
Agora você já pode criar um database. Para isso, basta digitar o comando no prompt.

    createdb -h localhost -U postgres mydb
Será necessário digitar a senha que você definiu na instalação.

Para ativar o database recém criado, utilize o comando abaixo:

    psql -h localhost -U postgres mydb
    
Agora, digite o comando abaixo para visualizar a versão.

    mydb=> SELECT version();

Você deverá ver algo semelhante a isto:

                              version
    ------------------------------------------------------------
     PostgreSQL 11.2, compiled by Visual C++ build 1914, 64-bit
    (1 registro)
    ...
Se tudo ocorreu bem, o PostgreSQL já poderá ser utilizado.

digite `\q` para sair do database.