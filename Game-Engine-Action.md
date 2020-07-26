Muitas vezes nos encontramos em uma situação em que várias entidades podem realizar a mesma ação, como lançar uma bola de fogo ou se movimentar usando o dado. Considerando que itens também podem implementar algumas ações semelhantes, são muitos lugares em que as mesma ações são executadas. Para facilitar a implementação sem precisar replicar o mesmo método, ou criar vários métodos em uma super classe que podem não ser executados, e ainda replicar esses métodos em itens, criamos as ações na forma de interfaces.

Elas representam exatamente o que significam: ações que são executadas por alguma entidade. Para isso, recebem a entidade que executa a ação, chamada de "origem" da ação, e realiza suas operações. 

### Movement controla um padrão de movimentação
*  DiceMovement: Joga um dado D6 e relaciona o input do jogador a um movimento — norte ('w'), oeste ('a'), sul ('s') e leste('d') — até ele informar que não deseja se mover mais — quit ('q');
*  RandomMovement: Movimento aleatório para uma de quatro direções, se possível;
*  ChaseMovement: Move-se na direção do jogador, desde que não haja entidades o impedindo. Um possível aprimoramento dele seria implementar o BFS.
*  RandomChaseMovement: executa RamdomMovement, a menos que haja entidades que ele possa atacar perto

### Attack e Cure são interfaces que interferem na vida de criaturas