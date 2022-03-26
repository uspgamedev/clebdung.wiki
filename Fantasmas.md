<img src="https://user-images.githubusercontent.com/84293995/160221387-994f45be-c207-4225-bfaf-189f527719bf.png" width="300" height="300" />

## DESCRIÇÃO
Inimigo padrão. Vaga pelo mapa em busca do jogador, seguindo-o ao encontrá-lo para matá-lo.
<br/><br/>

## COMPORTAMENTO
Existem 3 tipos de comportamentos:

- **Padrão:** Patrulha uma área constantemente. Às vezes, vai até algum ponto do mapa distante da área e volta.
- **Apenas Patrulha:** Apenas patrulha uma área.
- **Patrulha Aleatória**: Patrulha escolhendo pontos do mapa pseudoaleatórios. Sempre que um ponto é alcançado, escolhe-se outro ao acaso como destino.

>Todos os fantasmas seguem o jogador uma vez que ele se torna visível: O fantasma tem uma "área de detecção". Caso o jogador entre nela, lançam-se _raycasts_ em sua direção em busca de um obstáculo. Caso não houver, o fantasma vê o jogador e o segue.