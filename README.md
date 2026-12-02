# Draft Mix CS2

Draft ao vivo para mix 5x5 de CS2: sorteio dos capitães, sorteio de quem escolhe primeiro e picks alternados, em tempo real via PeerJS (sem login, sem backend).

## Como usar

1. O anfitrião abre o site e clica em **Criar sala**.
2. Confere os 10 nomes e clica em **Copiar todos os links**: cada jogador tem um link pessoal.
3. Cada um abre o próprio link. O anfitrião sorteia os capitães e quem começa.
4. Os capitães escolhem pelo próprio link, um por vez; os outros assistem ao vivo.

5. Com os times fechados, o anfitrião inicia o **voteban MD3** (pool Active Duty). X = quem escolheu jogador por segundo: X bane, Y bane, X escolhe o mapa 1 (Y escolhe o lado), Y escolhe o mapa 2 (X escolhe o lado), X bane, Y bane; o que sobrar é o decisivo, com lados na faca.

O sorteio só libera com os 10 jogadores conectados pelos próprios links. Para testar sozinho, ative **Modo teste**: o anfitrião pode sortear sem todo mundo e agir por qualquer capitão.

Fotos e ícones dos mapas: de [MurkyYT/cs2-map-icons](https://github.com/MurkyYT/cs2-map-icons), em `img/`.

A aba do anfitrião precisa ficar aberta durante o draft. Se ele recarregar, a sala volta com o mesmo código e os mesmos links. Se um capitão cair, o anfitrião pode marcar o pick por ele.
