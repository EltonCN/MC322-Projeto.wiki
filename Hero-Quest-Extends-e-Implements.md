# Ações, Magias e Itens

No jogo, utilizamos as ações da engine para representas os ataques, ações de cura, movimentos e reações a outras ações (como uma armadura que reage a um ataque).

As magias foram representadas por uma classe "Magic", que implementa uma ação, e cada tipo de magia especifica qual tipo de ação ela implementa, como uma bola de fogo que implementa uma ação de ataque.

Os itens, semelhante as magias, foram representados por uma classe "Item", e seus subtipos podem implementar as ações, como "Weapon" que implementa uma ação de ataque. Porém, como todas as armas apenas criam um bônus em um ataque simples, então elas utilizam a implementação de ataque simples.


# Entidades

As entidades no Hero Quest herdam de Entity, para especializar características específicas, como bloquear luz. Além disso, após ela existe a classe "Creature", que abstrai uma criatura, ser que, entre outros, possui vida, pode se mover e pode atacar. Dela saem as classes para os inimigos e jogadores.

Além disso, criamos interfaces para simbolizar se uma entidade pode sofrer ou realizar uma ação, como ser atacada ("Attackable"), ou poder atacar ("Attacker"). Dessa forma, as interfaces de de ação não possuem dependências em algum tipo de entidade em específico, nem mesmo nas entidades, já que algo que não é uma entidade pode realizar um ataque caso seja Attackable.

