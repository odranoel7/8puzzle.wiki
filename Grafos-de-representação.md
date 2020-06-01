**Grafo disposição Inicial**  
**Grafo disposição aleatória**  

**Ações possíveis**   
acoes(ladrilho) -> listaAcoesPossiveis - ladrilho é a listra de ladrilhos no momento atual, o retorno é a lista de ações que são possíveis realizar, a lista é composta por métodos “puxar(direcao)” - onde direção pode ser cima, baixo, direita, esquerda.  

Exemplo: acoes([8, vazio, 6,5,4,7,2,3,1]) -> [puxar(“direita”), puxar(“esquerda”), puxar(“baixo”), puxar(“cima”)]
