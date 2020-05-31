**ESTADO INICIAL**  
OitoPecas([vazio,1,3,4,2,5,7,8,6])  
![Classe](https://github.com/odranoel7/8puzzle/blob/master/imagens_estados/estado_inicial.PNG)    

**ESTADO INTERMEDIÁRIO**  
OitoPecas([1,2,3,4,vazio,5,7,8,6])  
![Classe](https://github.com/odranoel7/8puzzle/blob/master/imagens_estados/estado_intermediario.PNG)      

**ESTADO FINAL**  
OitoPecas([1,2,3,4,5,6,7,8,vazio])  
![Classe](https://github.com/odranoel7/8puzzle/blob/master/imagens_estados/estado_final.PNG)     
  
OitoPecas(ladrilho) -> onde ladrilhos é uma lista [Cn] de 9 elementos com Cn sendo: número | vazio  
  
OitoPecas([8, vazio, 6,5,4,7,2,3,1])   

acoes(ladrilho) -> listaAcoesPossiveis - ladrilho é a listra de ladrilhos no momento atual, o retorno é a lista de ações que são possíveis realizar, a lista é composta por métodos “puxar(direcao)” - onde direção pode ser cima, baixo, direita, esquerda.  

acoes([8, vazio, 6,5,4,7,2,3,1]) -> [puxar(“direita”), puxar(“esquerda”), puxar(“baixo”), puxar(“cima”)]  

objetivo([1,2,3,4,5,6,7,8, vazio]) -> True  
