A geração de estágios no Hero Quest funciona tanto de forma aleatória, quanto com estágios pré-determinados. Por conta do cronograma do projeto, ambos possuem sempre a mesma configuração:

![Diagrama de Salas do Hero Quest](./Imagens/DiagramaSalas.png)

E ambos utilizam arquivos. Para estágios pré-determinados, o arquivo contém todas as entidades de um estágio. Para estágios aleatórios, o arquivo contém a configuração de portas, e uma entidade especial "RandomStageSpawner", que gera as outras entidades aleatoriamente.

As probabilidades de geração de entidades para estágios aleatórios são:

|**Tipo de Entidade**|**Sala**|**Corredor**|Detalhes |
|-|-|-|-|
|Inimigo         | Sempre gera 2d6   | Gera 1d6 com 35% de chance |
|Spawner de monstro, tesouro| 20% | 5% |Se gerado, tenta gerar mais uma vez com a mesma probabilidade|
|Armadilha|20%|20%|Se gerado, tenta gerar mais uma vez com a mesma probabilidade|
|Estátua|40%| 30% | Se gerado, tenta gerar mais uma vez com a mesma probabilidade|

Ainda não foram implementados métodos para evitar que estátuas barrem o caminho do jogador