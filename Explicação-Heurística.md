# Heurística 
* A heurística implementada foi na forma de ``distância de manhattan``, que corre em direção a solução de uma forma quadrada. Calcula cada posição dos quadros, após isso, é obtido a distância miníma que o jogador levará para chegar a resposta final.
* A cada passo sempre é somado um, pois o jogo é de custo uniforme, ou seja, cada jogada realizada pelo jogador tem o custo 1.
* Essa heurística é considerada admissível e consistente, pois, se o problema tem solução, ela é sempre encontrada .
