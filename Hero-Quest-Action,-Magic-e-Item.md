No jogo, utilizamos as ações da engine para representas os ataques, ações de cura, movimentos e reações a outras ações (como uma armadura que reage a um ataque).

As magias foram representadas por uma classe "Magic", que implementa uma ação, e cada tipo de magia especifica qual tipo de ação ela implementa, como uma bola de fogo que implementa uma ação de ataque.

Os itens, semelhante as magias, foram representados por uma classe "Item", e seus subtipos podem implementar as ações, como "Weapon" que implementa uma ação de ataque. Porém, como todas as armas apenas criam um bônus em um ataque simples, então elas utilizam a implementação de ataque simples.