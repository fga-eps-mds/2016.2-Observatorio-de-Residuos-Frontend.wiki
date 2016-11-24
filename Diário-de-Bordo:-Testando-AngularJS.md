#Testando AngularJS com Jasmine
##Diário de Bordo
###JavasCript, AngularJS e Jasmine
JavaScript é lindo. Coisas realmente fantásticas que vemos em páginas da web são feitas com Javascript. Por si só, o HTML é só uma página estática, impressa em seu monitor, eternamente congelada. Enquanto o CSS torna essa página mais bonita, elegante, atrativa, o JavaScript torna tudo dinâmico e vivo. 

[AngularJS](https://angularjs.org/), por sua vez, é um framework para Javascript. Fácil de se aprender, intuitivo, e voltado para aplicações web, o AngularJS é uma maneira interessante de se ter o primeiro contato com JavaScript.

Já o [Jasmine](https://jasmine.github.io/) é um framework para testes unitários em JavaScript. Assim como existe o JUnit para Java, e o RSpec para Ruby, com o Jasmine é possível pôr à prova o código JS criado, rodando-o em um navegador real (afinal, JavaScript opera sobre páginas HTML). Este diário de bordo introduz testes unitários em Jasmine, usando exemplos observados durante o desenvolvimento da aplicação em Ionic.

###Instalando o Ambiente
As seguintes ferramentas e versões foram utilizadas:

* Node v.4.5.0
* AngularJS v.1.5.8
* Karma v.1.3.0
* Jasmine v.2.0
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

TODO continuar
