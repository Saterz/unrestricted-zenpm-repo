# v1.2 · 2026-11-16

Tela própria de Modo USB e volta direta para a página do livro, sem nenhum aviso de "carregando" no meio.

## Como fica na tela

| Momento | v1.1 | v1.2 |
|---|---|---|
| Ao tocar em "Modo USB" | Página do livro com uma faixa de aviso no rodapé | **Tela de Modo USB**, numa única atualização |
| Durante a transferência | Página do livro com faixas de aviso que mudam | **Tela de Modo USB parada** |
| Ao ejetar | Faixa "voltando ao livro…", depois o aviso "Opening file" do KOReader | **Tela de Modo USB até o livro ficar pronto, depois direto para a página** |

## O que mudou

### Tela de Modo USB
- Tela nova e simples: um ícone de um leitor e um computador ligados por setas, o título **Modo USB** e duas linhas: "Copie seus arquivos pelo computador." e "Para voltar à leitura, ejete o Kindle no computador."
- Quem desenha a tela é o próprio KOReader, antes de fechar. Por isso ela usa as fontes do KOReader, se ajusta a qualquer resolução de Kindle e respeita o modo noturno.
- No modo rápido, nada do Kindle redesenha a tela, então ela fica parada durante toda a transferência. O vigia só escreve na tela se houver algum problema: o PC não reconhecer o Kindle, ou a memória voltar em modo somente leitura.
- No modo compatível, o vigia repõe essa mesma tela por cima das telas do próprio Kindle.

### Volta direta para o livro
- O aviso "Opening file" vem do KOReader, antes de qualquer plugin carregar. Para escondê-lo, o vigia copia um patch pequeno (`abrir_direto.lua`) para `koreader/patches/2-usbponte-abrir-direto.lua` logo antes de devolver o controle ao KOReader. O patch faz só a primeira abertura do livro sem aviso.
- O plugin apaga o patch assim que o KOReader abre. Se a pasta `koreader/patches/` não existia, ela também é removida. Se o patch sobrar por algum motivo, ele não faz nada fora da volta do modo USB.
- A troca da tela de Modo USB para a página é feita numa única atualização de tela cheia, para não deixar uma sombra do ícone em cima do texto.

### Avisos de outros plugins bloqueados ao fechar
- Alguns plugins mostram avisos quando o livro fecha, como "Closing book…". Como a tela fica parada no modo USB, esses avisos ficavam congelados por cima da tela de Modo USB.
- Agora, entre a tela de Modo USB aparecer e o KOReader fechar, nenhum aviso novo é mostrado. O texto de cada aviso bloqueado fica anotado no registro.
- Por garantia, o plugin guarda uma cópia da tela de Modo USB, e o vigia a repõe sem piscar depois que o KOReader fecha. Se nada mudou, a tela nem se mexe.

## Como instalar ou atualizar
1. Baixe o **usbponte.koplugin.zip** abaixo e extraia.
2. Conecte o Kindle no PC. Se você já tem a Ponte USB, pode usar o próprio Modo USB para isso.
3. Copie a pasta **usbponte.koplugin** para **koreader/plugins/** no Kindle. Se já existir, substitua.
4. Ejete. A versão nova vale a partir da próxima abertura do KOReader. Na primeira volta depois de atualizar, ainda é a versão antiga que reabre o livro.

Detalhes no [README](https://github.com/luizfelipe-zip/koreader-ponte-usb#readme).

---

**English:** v1.2 shows its own simple "Modo USB" screen (drawn by KOReader before it closes, so it uses KOReader's fonts, fits any Kindle resolution and respects night mode) and keeps it still for the whole transfer. On the way back, the book page replaces it in a single refresh, without KOReader's "Opening file" notice. This uses a temporary user patch in `koreader/patches/` that is only present during the return and removed as soon as KOReader opens. Notices that other plugins show while the book closes (e.g. "Closing book…") are now blocked so they don't stay frozen on top of the USB screen.

# v1.1 · 2026-11-12

Mais rápida e sem piscar: o Kindle não sai mais da página do livro enquanto está no modo USB.

## Tempos medidos (Kindle 11ª geração)

| | v1.0 | v1.1 |
|---|---|---|
| Do toque em "Modo USB" até o PC ver o Kindle | ~6 s | **~2,7 s** |
| Da ejeção até o livro aberto de novo | ~16 s | **~9,5 s** |
| Flashes de tela cheia | vários | **nenhum da Ponte USB** |

## O que mudou

### Modo rápido (novo padrão)
Na v1.0, a Ponte USB fechava o KOReader por completo. Aí o `koreader.sh` fazia a limpeza de saída: mandava o Kindle para a tela inicial, reiniciava 11 serviços do sistema e liberava a tela para o Kindle redesenhar. Na volta, ele desfazia tudo isso antes de abrir o KOReader.

Na v1.1, a Ponte USB só **pausa** o `koreader.sh` e fecha o KOReader com o código de reinício. O vigia libera o serviço de USB do Kindle (`volumd`), e o PC vê o Kindle sem que o sistema redesenhe nada: a página do livro fica na tela o tempo todo, com um aviso no rodapé. Quando você ejeta ou desconecta, o vigia pausa o `volumd` de novo e retoma o `koreader.sh`, que reabre o KOReader na hora, direto no livro.

### Sem flashes
- Fechar o livro não faz mais a atualização de tela cheia.
- O vigia não pisca mais a tela ao repor a página.
- Saíram os avisos "salvando e fazendo backup…" ao entrar e "tudo certo" ao voltar. Agora só aparece aviso quando há algo a avisar: livro incompleto, progresso restaurado ou memória em modo somente leitura.
- Ao voltar, o livro reabre sem a piscada de tela cheia. A página já está na tela, então basta uma atualização normal.

### Mais rápido
- Saiu a pausa fixa de 3 segundos depois da ejeção.
- O vigia confere o estado com mais frequência: a cada 0,1 s ao fechar, 0,2 s esperando o PC e 0,5 s esperando a ejeção.
- A volta do lado da Ponte USB, da ejeção até devolver o controle ao KOReader, leva menos de 1 segundo.

### Segurança
- **Reserva automática:** se o modo rápido falhar, a Ponte USB reabre o KOReader pelo jeito antigo e continua usando esse jeito dali em diante. Por exemplo, se o `koreader.sh` terminar em vez de reabrir o KOReader. Para voltar ao modo rápido, apague `/var/local/usbponte/forcar_compat`.
- O jeito antigo, agora sem os flashes, é usado sozinho quando o KOReader foi aberto sem o framework do Kindle ("no framework") ou não foi aberto pelo `koreader.sh`.
- Se o vigia for interrompido por qualquer motivo, ele devolve o Kindle ao estado em que o KOReader espera encontrá-lo.
- O plugin só fecha o KOReader depois de confirmar que o vigia está rodando. Se ele não subir em 3 s, o modo USB é cancelado e você continua no livro.
- O KOReader volta sempre no livro em que você estava, mesmo que tenha sido aberto antes com outro livro.

### Outros
- O registro (`koreader/usbponte-registro.txt`) agora anota o tempo de cada etapa, com centésimos de segundo.
- O aviso "can't preserve ownership" não aparece mais no registro ao restaurar progresso.

## Dica: a volta ainda demora?
A maior parte da volta é o próprio KOReader abrindo, e o tempo depende dos plugins instalados. O aviso "Opening file" fica na tela enquanto o KOReader inicia todos os plugins. Num teste, abrir o livro em si levou ~0,4 s, enquanto um único plugin de terceiros levou 3,8 s. Desativar os plugins que você não usa (**Ferramentas → Mais ferramentas → Gerenciamento de plugins**) deixa a volta mais rápida, e também qualquer abertura do KOReader.

## Como instalar ou atualizar
1. Baixe o **usbponte.koplugin.zip** abaixo e extraia.
2. Conecte o Kindle no PC. Se você já tem a v1.0, pode usar a própria Ponte USB para isso.
3. Copie a pasta **usbponte.koplugin** para **koreader/plugins/** no Kindle. Se já existir, substitua.
4. Ejete e desconecte. A versão nova já vale na próxima abertura do KOReader.

Detalhes no [README](https://github.com/luizfelipe-zip/koreader-ponte-usb#readme).

---

**English:** v1.1 pauses `koreader.sh` instead of letting it exit, so the Kindle never returns to its home screen or restarts system services. The book page stays on screen during USB mode, there are no full-screen flashes, entering USB mode takes ~2.7 s (was ~6 s) and getting back to the book ~9.5 s (was ~16 s), most of which is KOReader's own startup. If the fast path fails, the plugin falls back to the old behaviour automatically. To update, replace the `koreader/plugins/usbponte.koplugin` folder with the one in the zip.

# v1.0 · 2026-11-12

﻿Primeira versão pública da **Ponte USB**.

### Como instalar
1. Baixe o **usbponte.koplugin.zip** abaixo e extraia.
2. Feche o KOReader e conecte o Kindle no PC.
3. Copie a pasta **usbponte.koplugin** para dentro de **koreader/plugins/** no Kindle.
4. Ejete, desconecte e abra o KOReader. O plugin aparece em **Ferramentas → Ponte USB**.

Detalhes, uso e solução de problemas no [README](https://github.com/luizfelipe-zip/koreader-ponte-usb#readme).

---
**Install:** download `usbponte.koplugin.zip`, extract it and copy the `usbponte.koplugin` folder into `koreader/plugins/` on your Kindle.
