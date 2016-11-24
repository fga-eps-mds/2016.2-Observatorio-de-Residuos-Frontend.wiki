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

###Instalando o Ambiente
As seguintes ferramentas e versões foram utilizadas:

* Node v.4.5.0
* AngularJS v.1.5.8
* Karma v.1.3.0
* Jasmine v.2.0
* Angular-Mocks v.1.5.8

O [Karma](https://karma-runner.github.io/1.0/index.html) é uma ferramenta responsável por rodar testes em JavaScript. Permite que o código seja testado em múltiplos navegadores simultaneamente, inclusive em dispositivos móveis, e possui plugins que estendem suas funcionalidades.

###Instalações

TODO

###Primeiro Teste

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
describe('String', Function)
```

O mesmo vale para um it, sendo que ele é escrito dentro da função interior do describe.

```javascript
it('String', Function)
```

Agora, beforeEach é uma função do Jasmine que é executada antes de CADA cenário ou caso seguintes. Ou seja, se um beforeEach foi declarado antes de dois "it"s, ele seria executado duas vezes, antes de cada um deles. O mesmo vale para describes: caso um beforeEach fosse declarado antes de um describe, e este describe possuísse três "it"s, o beforeEach seria executado três vezes.

beforeEach é uma função que recebe um único parâmetro, sendo ele uma oura função.

```javascript
beforeEach(Function)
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

`expect()` é uma função que recebe um parâmetro, podendo ser uma variável, outra função, uma expressão etc. `toEqual` é um de vários comparadores oferecidos pelo Jasmine. Neste caso, toEqual compara a igualdade entre o parâmetro do expect, e seu próprio. Ou seja, estamos dizendo que esperamos que $scope.counter seja igual à um, ao fim do teste. Os vários comparadores do Jasmine podem ser consultados em sua [documentação oficial](https://jasmine.github.io/2.0/introduction.html).

Se quiséssemos aumentar este teste, poderíamos chamar mais vezes a função `$scope.increment()`, aumentando também o valor que esperamos como resposta. Por exemplo, o teste também seria bem sucedido se:

```javascript
var controller = $controller('counterCtrl', {$scope: $scope});
$scope.increment();
$scope.increment();
$scope.increment();
expect($scope.counter).toEqual(3);
```