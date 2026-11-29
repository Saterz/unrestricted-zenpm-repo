# Voltorb Flip (Minijogo KOReader)

Este plugin é uma recriação do minijogo **Voltorb Flip**, originalmente apresentado em *Pokémon HeartGold / SoulSilver*, projetado para ser executado no KOReader (KindleApp).

O jogo é otimizado para telas E-Ink e utiliza a infraestrutura de puzzles do `kopuzzle`.

---

## 🎮 Como Jogar

O jogo é jogado em um tabuleiro de **5x5** cartas viradas para baixo. Cada carta esconde um número (1, 2 ou 3) ou um Voltorb (representado por 0).

1. **Objetivo:** Revelar todas as cartas com valores **2** e **3** no tabuleiro.
2. **Moedas e Multiplicadores:** 
   - No início de cada rodada, você faz uma aposta (Bet) retirada de sua carteira (**Wallet**). Essa aposta inicial é colocada no pote (**Pot**).
   - Cada carta numérica segura que você revela multiplica o multiplicador da rodada (`round_mult`), que por sua vez multiplica o valor do seu Pot.
   - Revelar cartas com o número **1** é seguro, mas não altera o progresso de vitória direta (embora multiplique o pote por 1).
3. **Voltorb (Bomba):**
   - Se você virar um Voltorb (0), você **perde a rodada imediatamente**, o pote acumulado zera e seu nível de jogo cai para 1.
4. **Dicas (Clues):**
   - As linhas e colunas exibem indicadores numéricos essenciais na borda superior e esquerda:
     - **Número Superior:** A soma dos valores numéricos daquela linha ou coluna.
     - **Número Inferior (●):** A quantidade total de Voltorbs ocultos naquela linha ou coluna.
   - Use essas informações para deduzir logicamente quais cartas são seguras e onde estão os Voltorbs.
5. **Dificuldade e Níveis (1 a 8):**
   - Vencer uma rodada permite que você avance para o próximo nível.
   - Níveis mais altos oferecem multiplicadores potencialmente maiores (mais cartas 2 e 3), mas também aumentam o número de Voltorbs e reduzem a quantidade de cartas com número 1.

---

## 🛠️ Controles e Atalhos

* **Toque Curto (Tap):** Vira/revela a carta selecionada.
* **Toque Longo (Hold):** Aplica marcas de anotação (Memo Marks) nas cartas não reveladas. Cicla entre:
  * `●` (Alerta de Voltorb) – Bloqueia a carta para evitar cliques acidentais.
  * `○` (Segura / Provável número).
  * Limpar anotação.
* **Menu Superior / Ações:**
  * **New Game:** Permite resgatar (Cash Out) o pote atual, reiniciar o jogo no nível 1 e fazer uma nova aposta.
  * **Memo Help:** Exibe ajuda rápida sobre as marcas de anotação.
  * **Level Info:** Mostra informações detalhadas do nível atual, multiplicador da rodada e saldo.
  * **Reveal All (Desistir):** Revela todas as cartas do tabuleiro, resultando em perda do pote acumulado e reinício no nível 1.
  * **Close:** Fecha o jogo e salva o estado atual.

---

## 🗄️ Estrutura do Código

A arquitetura do plugin é dividida nos seguintes arquivos:

* [\_meta.lua](file:///c:/Users/lnbentes/LnB/projetos/workspace/KindleApp/voltorbflip.koplugin/_meta.lua): Contém os metadados do plugin, como nome, versão e descrição curta em vários idiomas (internacionalizado).
* [main.lua](file:///c:/Users/lnbentes/LnB/projetos/workspace/KindleApp/voltorbflip.koplugin/main.lua): Ponto de entrada do plugin, gerencia a criação dos objetos de jogo e tela, além de persistir e recuperar o estado salvo no leitor.
* [voltorb_game_logic.lua](file:///c:/Users/lnbentes/LnB/projetos/workspace/KindleApp/voltorbflip.koplugin/voltorb_game_logic.lua): Implementa as regras do jogo, geração aleatória do tabuleiro com base no nível de dificuldade (1 a 8), cálculo de pistas de linha/coluna, e validações de vitória e derrota.
* [voltorb_game_renderer.lua](file:///c:/Users/lnbentes/LnB/projetos/workspace/KindleApp/voltorbflip.koplugin/voltorb_game_renderer.lua): Trata do desenho do tabuleiro, células, pistas, textos e ícones (como o desenho do Voltorb e marcas de anotação), além de detectar gestos de toque curto e longo.
* [voltorb_game_screen.lua](file:///c:/Users/lnbentes/LnB/projetos/workspace/KindleApp/voltorbflip.koplugin/voltorb_game_screen.lua): Controlador da interface com o usuário, gerencia caixas de diálogo para apostas, confirmações de Cash Out, encerramento de rodada e menções informativas.

---

## 💼 Fluxo Financeiro (Moedas)

* Ao iniciar o plugin pela primeira vez, você recebe **100 moedas** iniciais.
* O jogo impede que o saldo de moedas total fique abaixo de 1 para que você sempre possa continuar jogando.
* Se fechar o aplicativo no meio de uma partida ativa com saldo no pote (`accumulated_coins` > 0), o jogo automaticamente realiza o **Cash Out** para proteger suas moedas e reseta o nível para 1 no próximo carregamento.
