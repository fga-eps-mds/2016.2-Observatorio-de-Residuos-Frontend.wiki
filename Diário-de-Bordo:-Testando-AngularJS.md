#Testando AngularJS com Jasmine
##Diário de Bordo
###Índice
1. [JavaScript, AngularJS e Jasmine](#javascript-angularjs-e-jasmine)
2. [Instalando o Ambiente](#instalando-o-ambiente)
  * [Instalações](#instala%C3%A7%C3%B5es)
3. [Primeiro Teste](#primeiro-teste)

###JavaScript, AngularJS e Jasmine
JavaScript é lindo. Coisas realmente fantásticas que vemos em páginas da web são feitas com Javascript. Por si só, o HTML é só uma página estática, impressa em seu monitor, eternamente congelada. Enquanto o CSS torna essa página mais bonita, elegante, atrativa, o JavaScript torna tudo dinâmico e vivo.

[AngularJS](https://angularjs.org/), por sua vez, é um framework para Javascript. Fácil de se aprender, intuitivo, e voltado para aplicações web, o AngularJS é uma maneira interessante de se ter o primeiro contato com JavaScript.

Já o [Jasmine](https://jasmine.github.io/) é um framework para testes unitários em JavaScript. Assim como existe o JUnit para Java, e o RSpec para Ruby, com o Jasmine é possível pôr à prova o código JS criado, rodando-o em um navegador real (afinal, JavaScript opera sobre páginas HTML). Este diário de bordo introduz testes unitários em Jasmine, usando exemplos observados durante o desenvolvimento da aplicação em Ionic.

###Ferramentas que necessitamos
As seguintes ferramentas e versões foram utilizadas:

* Node v.4.5.0
* AngularJS v.1.5.8
* Karma v.1.3.0
* Jasmine v.2.0
* Angular-Mocks v.1.5.8

O [Karma](https://karma-runner.github.io/1.0/index.html) é uma ferramenta responsável por rodar testes em JavaScript. Permite que o código seja testado em múltiplos navegadores simultaneamente, inclusive em dispositivos móveis, e possui plugins que estendem suas funcionalidades.

Angular-Mocks é uma biblioteca que contém o módulo angular ngMock. É usada para que possamos fazer o mock dos vários serviços do angular em nossos testes unitários. Simplificando um pouco as coisas, um mock é uma imitação de um objeto ou função real. Uma das razões para usá-los é que, por vezes, o objeto ou função real possui dependências demais, tornando complexa sua instanciação.

###Instalando as ferramentas

TODO

###Primeiro teste e como testar uma controller

A melhor maneira de mostrar a sintaxe e lógica do Jasmine é aplicando-as em um teste real. Portanto, considere o seguinte HTML:

index.html:
```html
<html>
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.8/angular.min.js"></script>
    <script src="app.js"></script>
  </head>
  <body ng-app="app" ng-controller="counterCtrl">
    <h1>Counter</h1>
    <button ng-click="increment()">Increment</button>
    <p>{{counter}}</p>
  </body>
</html>
```

app.js:
```javascript
angular.module('app', [])
 .controller('counterCtrl', function($scope) {
  $scope.counter = 0;

  $scope.increment = function() {
    $scope.counter += 1;
  }
})
```

O código acima (que importa o AngularJS pela CDN, sem a necessidade de nenhum download prévio) gera um botão e um contador, iniciado em 0. Toda vez que o botão é clicado, o contador aumenta em 1. Simples assim.
Agora, um teste unitário para o bloco de JavaScript seria o seguinte:

app_spec.js:
```javascript
describe('counterCtrl', function() {
  var $controller;
  var $scope;

  beforeEach(module('app'));

  beforeEach(inject(function(_$controller_, _$rootScope_) {
    $controller = _$controller_;
    $scope = _$rootScope_.$new();
  }));

  it('should increment the counter by one when button is clicked', function() {
    var controller = $controller('counterCtrl', {$scope: $scope});
    $scope.increment();
    expect($scope.counter).toEqual(1);
  });

});
```

Para começar, ele é maior que o código original. Talvez pareça confuso à princípio, mas não há muito mistério.

Os testes são organizados em "describes" e "it"s. Um describe descreve o cenário que está sendo testado, e um "it" descreve um caso que está sendo testado. Por exemplo, em uma função de login, um describe poderia ter o texto "user login", e dois "it"s poderiam existir. Um deles poderia ser "should fail with wrong password", e o outro seria "should succeed with correct password". Um cenário, dois casos.  Vale notar que podem haver describes dentro de describes, caso haja a necessidade.

No caso do Jasmine, o describe é uma função que recebe dois parâmetros: uma string, representando sua descrição, e uma função, dentro da qual será escrito o teste.

```javascript
describe('String', function(){

});
```

O mesmo vale para um it, sendo que ele é escrito dentro da função interior do describe.

```javascript
it('String', function(){

});
```

Agora, beforeEach é uma função do Jasmine que é executada antes de CADA cenário ou caso seguintes. Ou seja, se um beforeEach foi declarado antes de dois "it"s, ele seria executado duas vezes, antes de cada um deles. O mesmo vale para describes: caso um beforeEach fosse declarado antes de um describe, e este describe possuísse três "it"s, o beforeEach seria executado três vezes.

beforeEach é uma função que recebe um único parâmetro, sendo ele uma oura função.

```javascript
beforeEach(function(){

});
```
Pois bem. No exemplo, temos a linha:

```javascript
beforeEach(module('app'));
```

Ela faz com que o módulo de nossa aplicação angular seja carregado antes de cada teste. Sem esta linha, não seria possível encontrar a controladora que estamos testando (afinal, as controladores residem dentro de um módulo angular). Note que `module('app')` é um atalho equivalente à `angular.mock.module('app')`. Ou seja, é uma função do módulo ngMock, da biblioteca angular-mocks.

Há um segundo beforeEach, que neste caso recebe como parâmetro a função inject. Assim como module, inject é um atalho para `angular.mock.inject(Function)`. A função recebida como parâmetro pelo inject, por sua vez, recebe dois parâmetros: `_$controller_` e `_$rootScope_`. Estes são serviços do angular, que estão sendo carregados (injetados) em nossos testes.

* `$controller` é um serviço responsável por instanciar controladoras;
* `$rootScope` é um serviço responsável por instanciar um rootScope.

Cabe relembrar: `$scope` é um objeto no qual as controladoras armazenarem funções e variáveis. Uma view associada àquela controladora pode se aproveitar dos dados armazenados no $scope. O $rootScope segue a mesma lógica, com a diferença de que cada instância de controladora possui seu próprio $scope, mas a aplicação inteira partilha de um mesmo $rootScope.

Este beforeEach serve para que possamos carregar (injetar) estes serviços em nosso teste, assim como acontece com o módulo. Como não desejamos usar o serviço real, e sim apenas um mock, nós declaramos duas variáveis para armazená-los:

```javascript
var $controller;
var $scope;
```
Por isso os nomes dos dois parâmetros recebidos pela função do inject estão entre underlines: para que não sejam confundidos com os nomes de nossas variáveis durante a associação. Caso houvéssemos escolhido nomes diferentes para estas variáveis, como por exemplo $scopeMock e $controllerMock, não haveria a necessidade de se usar underlines.

Ainda neste beforeEach, fazemos as associações, criando nossos mocks:

```javascript
$controller = _$controller_;
$scope = _$rootScope_.$new();
```

Aqui, $new() é uma função de $rootScope, responsável por criar uma nova instância de $scope, que nós armazenamos em uma variável $scope. Agora, podemos usar nossos dois mocks em nossos testes.

Dentro da função interna de nosso it, temos, finalmente, a declaração de nossa controladora:

```javascript
var controller = $controller('counterCtrl', {$scope: $scope});
```

Usamos nossa variável mock $controller, que copia o serviço _$controller_, responsável por instanciar controladoras. $controller recebe dois parâmetros: uma string, contendo o nome da controladora, e um objeto Json, contendo as opções de instanciação. Nestas opções, dizemos que o $scope da controladora (lado esquerdo) receberá nossa variável $scope (lado direito). Caso houvéssemos optado por usar uma variável com o nome de $scopeMock, esta linha seria `var controller = $controller('counterCtrl', {$scope: $scopeMock});`.

Em seguida, chamamos o método que estamos testando. Depois de instanciada a controladora, nossa variável mock $scope possuirá as funções e variáveis de seu escopo original. Portanto, basta:

```javascript
$scope.increment();
```

Por fim, o que esperamos deste teste? Se tudo o que `increment()` faz é aumentar em um o contador, esperamos que, após chamada uma única vez a função, o contador seja igual a 1. Para expressar esta expectativa no teste, usamos a função:

```javascript
expect($scope.counter).toEqual(1);
```

`expect()` é uma função que recebe um parâmetro, podendo ser uma variável, outra função, uma expressão, etc. `toEqual` é um dos vários comparadores oferecidos pelo Jasmine. Neste caso, toEqual compara a igualdade entre o parâmetro do expect, e seu próprio. Ou seja, estamos dizendo que esperamos que $scope.counter seja igual à um, ao fim do teste. Os vários comparadores do Jasmine podem ser consultados em sua [documentação oficial](https://jasmine.github.io/2.0/introduction.html).

Se quiséssemos aumentar este teste, poderíamos chamar mais vezes a função `$scope.increment()`, aumentando também o valor que esperamos como resposta. Por exemplo, o teste também seria bem sucedido se:

```javascript
var controller = $controller('counterCtrl', {$scope: $scope});
$scope.increment();
$scope.increment();
$scope.increment();
expect($scope.counter).toEqual(3);
```

###Experiências de Testes

Sabendo-se como é a estrutura básica de um teste, em tese já seria possível enfrentar alguns dos mais comuns desafios encontrados em códigos JavaScript. Contudo, em muitos casos, o testador acaba encontrado serviços bem específicos do angular que requerem abordagens também específicas. Logo, a cada novo teste, havia um novo desafio a ser superado.

A seguir estão relatadas as experiências vividas pelo time de desenvolvimento durante a elaboração dos testes unitários. Os relatos estão separados por serviço do AngularJS, para facilitar eventuais consultas.

Além disso, como o projeto foi desenvolvido no framework Ionic, alguns serviços são específicos deste, tais quais o $ionicPopup. Entretanto, serviços como este costumam ser equivalentes a outros encontrados em outras bibliotecas.

####$http

Muito usado quando sua aplicação se alimenta de um banco de dados para obter informações, ou até mesmo quando há um formulário que deve enviar informações para fora, o serviço $http serve para executar requisições GET, POST, UPDATE e DELETE.

Por exemplo, considere o seguinte trecho de código:

```javascript
$http.get('http://localhost:3000/profiles')
.success(function(content){
  $scope.profiles = content;
})
.error(function(error){
  $scope.error = true;
})
```

O serviço $http envia uma requisição GET para a URL http://localhost:3000/profiles, onde há um servidor local rodando. Quando a requisição é corretamente atendida, o serviço obtém um array de objetos Json, guardando-os no escopo. Em caso de falha, um `$scope.error` é criado, e recebe `true`.

Nota: os parâmetros content e error são a resposta devolvida pelo servidor para o qual a requisição foi feita. No exemplo acima, content é um array de objetos, que poderia ser:

```json
[{
  "name": "profile1",
  "id": 1
 },
 {
  "name": "profile2",
  "id": 2
 }]
```

Já o parâmetro error seria um objeto contendo um código e um status, como por exemplo:

```json
{
  "status": 404,
  "message": "not found"
}
```

#####Teste

Para testar o serviço $http, a biblioteca angular-mocks oferece um serviço chamado $httpBackend. Ele serve para simular requisições sem efetuá-las de verdade, e ainda permite que uma resposta seja definida como retorno para a requisição conforme for esperado pelo método sendo testado. Segue um exemplo de teste para o código acima.

```javascript
describe('EditProfileCtrl', function(){
  var $controller;
  var $scope;
  var $httpBackend;

  beforeEach(module('app'));

  beforeEach(inject(function(_$controller_, _$rootScope_, _$httpBackend_) {
    $controller = _$controller_;
    $scope = _$rootScope_.$new();
    $httpBackend = _$httpBackend_;
  }));

  describe('when initializing controller', function() {
    var controller = $controller('editProfileCtrl', {$scope: $scope});
    var profiles = [{"name": "profile1", "id": 1 }, {"name": "profile2", "id": 2 }];

    it('should get and store all profiles from database', function() {
      $httpBackend.expectGET('http://localhost/profiles').respond(200, profiles);
      $httpBackend.flush();
      expect($scope.profiles).toEqual(profiles);
    });

    it('should do nothing on failed connection to database when getting\
     profiles', function() {
      $httpBackend.expectGET('http://localhost/profiles').respond(400);
      $httpBackend.flush();
      expect($scope.error).toBeTruthy();
    });
  });
```

Como se pode notar, o serviço $httpBackend é normalmente injetado em nosso teste, e uma variável mock $httpBackend é criada. Há duas instruções que precisam de atenção:

```javascript
$httpBackend.expectGET('http://localhost:3000/profiles').respond(200, profiles);
$httpBackend.flush();
```

A primeira, `expectGET(URL)`, significa algo como "espera-se que a aplicação faça uma requisição get para tal URL)". O final desta linha, `.respond(RESPOSTA)` especifica qual a resposta da requisição. Como parâmetro, passamos o código da resposta e, opcionalmente, um objeto (neste caso, a variável profiles. Os códigos de resposta são os comuns para requisições HTTP, e podem ser consultados [aqui](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).

A segunda, `$httpBackend.flush()`, faz com que o método sendo testado acione suas funções assíncronas, no caso enviando as requisições para o servidor. Portanto, sem o `flush()`, o teste não funciona.

Após o `flush()`, o teste verifica todas as requisições feitas. Se alguma delas não era esperada (se um expectGET, expectPOST etc não foi feito para ela), o teste retornará um erro. O mesmo acontece se uma requisição esperada não foi realizada.

Nota: o framework Ionic carrega todas as páginas HTML no início da aplicação. Quando o `flush()` é acionado, ele considera todas as páginas carregadas como requisições. Se não há um expectGET para cada uma delas, o teste quebra. Contudo, como é trabalhoso criar um expect para cada um deles, é possível generalizar todas elas usando REGEX:

```javascript
 beforeEach(inject(function(_$controller_, _$rootScope_, _$httpBackend_) {
    $controller = _$controller_;
    $scope = _$rootScope_.$new();
    $httpBackend = _$httpBackend_;
    $httpBackend.when('GET', /\.html$/).respond('');
  }));
```

Leia a [documentação oficial](https://docs.angularjs.org/api/ngMock/service/$httpBackend) para mais detalhes.


####$ionicPopup

####$state

####$timeout

####then
####
