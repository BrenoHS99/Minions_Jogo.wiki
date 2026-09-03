# Gameplay Principal
O jogo se baseia em fazer com que o jogador avance pelas salas do castelo até se encontrar com Scarlet Overkill e a derrotá-la, com diversos puzzles e inimigos no caminho para atrapalhar. No meio disso, o jogador poderá controlar Kevin, Bob e Stuart um de cada vez (sendo possível trocar entre eles através dos botões 1, 2 e 3), cada um possuindo habilidades únicas que podem ser usadas em momentos específicos tanto para puzzles quanto para combate (as habilidades deles podem ser vistas na página **[Personagens](https://github.com/BrenoHS99/Minions_Jogo/wiki/Personagens)**).

# Sistemas
## Pontos
O jogador poderá adquirir pontos através de coletáveis e derrotando inimigos, indicado por um símbolo de banana na tela.

## Vidas
O jogador possuirá 5 vidas inicialmente. Toda vez que o jogador perder uma vida, sem ter perdido todas as cinco ainda, o jogo irá voltar do último ponto de salvamento, porém, caso perca todas as cinco, o jogador será redirecionado para os créditos e depois para o menu principal para recomeçar o jogo do início.

## Barra de Vida
O jogador possui uma barra de vida que indica o quanto de vida ele possui naquele momento, que diminui conforme o jogador tome dano. A barra de vida será diferente para cada um dos três minions, portanto, caso Stuart possua pouca vida, o jogador poderá trocar tanto para Kevin quanto para Bob para continuar de forma segura por possuírem pontos de vida maior naquele momento.

# Cenas
## Menu
Essa cena é o menu do jogo, onde vai conter alguns botões como o de iniciar jogo, configurações e outros (mais informações na página **[Interface](https://github.com/BrenoHS99/Minions_Jogo/wiki/Interface)**).
## História
Essa cena mostra a história do filme dos minions até o momento do jogo de forma resumida, com alguns desenhos bem simples e com as vozes dos minions como se eles estivessem narrando a história (contendo legendas abaixo). Esse resumo passa antes de começar o jogo de verdade na cena Tutorial.
## Tutorial
Essa cena é apenas o tutorial do jogo, explicando como andar, correr, pular, usar a habilidade normal, usar a habilidade especial, trocar de personagem, entre outras coisas.
## Castelo
Essa cena é a subida dos minions pelo castelo para se encontrar com Scarlet, onde acontecerá uma Boss Fight contra ela.
## Boss Fight
Essa cena é a batalha final contra a Scarlet Overkill, onde o jogador deverá utilizar os 3 personagens em momentos específicos da batalha para poder vence-la. Caso o jogador vença a batalha, ele é redirecionado para a cena Desfecho, caso contrário (e caso o jogador não tenha mais vidas), ele irá ser redirecionado para a cena de Créditos.
## Desfecho
Essa cena conta o final do filme da mesma forma que o resumo da história foi contado anteriormente, através de desenhos simples e narração dos minions.
## Créditos
Essa cena irá apenas mostrar os nomes das pessoas que criaram o jogo, na qual, após ele, o jogador é redirecionado para o menu principal.

# Conceitos de Desenvolvimento de Jogos Aplicados
## Interação via teclado e mouse
Essa interação irá ocorrer através dos botões propostos para o jogador interagir com o jogo.
- **WASD:** andar.
- **Shift Esquerdo:** correr.
- **Barra de espaço:** pular.
- **1, 2 e 3:** Alternar entre os personagens.
- **Botão esquerdo do mouse:** Habilidade básica do personagem.
- **Botão direito do mouse:** Habilidade especial do personagem.
## Colisões
Serão utilizadas colisões em diversos momentos do jogo, como a detecção de inimigos nas hitboxes dos ataques, a ativação de eventos especiais, em projéteis, entre outros.
## Físicas
Serão utilizadas físicas principalmente para puzzles, como empurrar caixas, porém pode ser utilizada para alguns outros elementos que atrapalham o jogador, como inimigos arremessando objetos.
## Junções
As junções serão utilizadas nas portas de dentro do castelo, para fazer a mecânica de abrir uma porta de forma mais fácil.
## Raycast
Raycast será utilizado para a habilidade especial de Stuart (pois não poderá ser utilizado através de paredes, portanto, o uso de um Raycast seria essencial), além de que poderá ser utilizado para detectar o chão abaixo também para fazer a mecânica de pulo mais facilmente.
## Iluminação
Será utilizada a iluminação em diversos momentos do jogo, como em lâmpadas (spot light), na arma de lava de Kevin (point light), na hipnose de Stuart (spot light), na iluminação externa do Sol (directional light), em telas (spot light), entre outros.
## Orientação a Objetos
Para a orientação a objetos, serão criadas classes para os minions (classe Player), classes para os inimigos (classe Enemy) e também classe para a Scarlet (classe Boss).