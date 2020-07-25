Serviços são a base da nossa modelagem para operações básicas da GameEngine. Foram baseados no padrão de projeto "[Service Locator](https://gameprogrammingpatterns.com/service-locator.html)"

# O que são e por que serviços?

Na primeira abordagem de modelagem, acabamos obtendo um sistema muito complexo, principalmente pelos problemas de "Como fazer as imagens saírem das entidade e chegarem na tela?", "Como fazer uma entidade encontrar outra e atacar?", "Como definir e instanciar todas as entidades de uma mesma sala?"; sendo que esses problemas são comuns a qualquer jogo e não apenas ao nosso. Precisávamos então de objetos facilmente localizáveis que gerenciassem imagens e entidades armazenadas, ou seja, uma estrutura que abrigasse objetos relacionados a funções básicas de jogos, acesso ao hardware e gerenciamento de entidades.
Dessa forma criamos os serviços. Um serviço implementa justamente uma funcionalidade básica de um jogo que é utilizada por várias outras partes, e podendo e fazendo sentido existir apenas um objeto para realizá-lo. Decidimos então que deveria existir os seguintes serviços:

### Como fazer as imagens saírem das entidade e chegarem na tela
*  ResourceService - responsável por fornecer recursos existentes em disco. Definimos dois tipos de recursos: imagem e áudio, mas apenas o primeiro foi implementado
* ImageOutputService - responsável por receber imagens e mostrá-las na saída
### Como fazer uma entidade encontrar outra e atacar?
* EntityStoreService - responsável por armazenar e localizar entidades
### Como definir e instanciar todas as entidades de uma mesma sala?
* StageCreatorService - responsável por carregar e descarregar as entidades de um estágio
### Como fazer um comando do teclado/controle chegar a uma entidade?
* KeyInputService - responsável por ler um controlador de teclas digitais, como um teclado ou um controle
### Outros serviços definidos
*EntityRunnerService - responsável por executar as entidades
* MenuService - responsável por mostrar um menu com botões
* LogService - responsável por gerenciar um logging dos serviços

Cada um desses tipos de serviço foi definido utilizando interfaces. Dessa forma, uma classe que utiliza um serviço não depende de sua implementação, e com o gerenciador de serviços não chega nem a saber diretamente qual classe o implementa.

# Serviços nulos
Para facilitar a implementação e testes de códigos, cada serviço possui sua versão nula, que, como é de se esperar, não realiza nenhuma operação em seus métodos

# Gerenciador de Serviços

Como os serviços devem ser facilmente acessados, e únicos, criamos o gerenciador de serviços. Sua principal função é armazenar as referências para os serviços e fornece-los a quem precisar. Para isso, foi criado utilizando o padrão "[Singleton](https://refactoring.guru/pt-br/design-patterns/singleton)", porém com a diferença de possuir um método `defineServiceManager()` capaz de alterar qual a instância a ser utilizada, caso algum desenvolvedor de um jogo decida que precisa de uma implementação especializada dele. 
Para seu uso é preciso definir uma instância de cada serviço para ser utilizado. Isso foi implementado de forma a permitir alteração do serviço no meio da execução, caso seja preciso.

### Por que não passar uma referência para o gerenciador em vez de torná-lo um Singleton?
Fizemos isso dessa forma pois não parecia fazer sentido, pelo fato de muitas partes diferentes precisarem dos serviços, e eles implementam funcionalidades que devem ser únicas, passar uma referência para o gerenciador.