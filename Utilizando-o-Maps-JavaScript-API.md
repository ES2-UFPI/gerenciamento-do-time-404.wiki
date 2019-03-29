# Introdução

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
	    <h3>My Demonstração de Mapa</h3>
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

    <h3>My Demonstração de Mapa</h3>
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

Com a sua chave de API em mãos, você mesmo pode tentar executar os código do tutorial, basta copia-los em um editor de texto, colocar a sua chave e salvar com um nome que termine com **.html** , como por exemplo **meu_mapa.html**.

Feito isto, basta abrir o arquivo com seu browser para visualizar o mapa.

Disponibilizaremos também uma ferramenta web para edição dos códigos [aqui](https://jsfiddle.net/adailtonasp/y3g7p4d2/11/) .

Obrigado por chegar até aqui! Sinta-se livre para edita os códigos desse tutorial como quiser.

Para mais informações sobre o Maps JavaScript API você pode consultar toda a referencia [aqui](https://developers.google.com/maps/documentation/javascript/reference/?hl=pt).

=)

