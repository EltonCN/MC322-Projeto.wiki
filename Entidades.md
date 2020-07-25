"Entidades" representam os entes que compõem um jogo. Podem ser personagens jogáveis, NPCs, plataformas, baús, praticamente tudo que aparece diretamente na tela. Podem possuir comportamentos específicos, que são encapsulados e executados com um simples "run". Para especificar se uma entidade pode ou não realizar um comportamento, utilizamos interfaces.
Foi basicamente a primeira classe a ser criada, e podemos dizer que as outras foram criadas ao redor dela.

# Por que uma classe e não uma interface
Pela definição, poderíamos pensar em uma interface que representa algo imprimível na tela e que possui os outros métodos necessários para ser "entitizável", e dessa forma diminuir a dependência de uma implementação específica e facilitar criação de entidades em árvores de herança. Porém, uma restrição em específico não possibilitou isso: a sincronia das poses das entidades com o armazenador.
Pela própria definição de "EntityStoreService" já é esperado que ele realize operações relacionadas as poses das entidades, e mesmo dependendo da implementação, o armazenamento das entidades considerando sua pose (como feito no "SpartialEntityStoreService" ou poderia ser feito com uma Quadtree) é algo muito útil em termo de otimização. Porém, para isso é preciso que o serviço seja atualizado caso a pose de alguma entidade mude, e para isso fizemos as seguintes ações:

* Poses são imutáveis: todos os métodos que tentariam alterar alterar a pose retorna a pose alterada invés de alterá-la em si
* Entity sempre altera sua pose no serviço ao se mover: para isso, o uso de um método final que impede subclasses de alterar isso foi preciso

Então, pela necessidade de possuir esse método final, as entidades se tornaram classes.
