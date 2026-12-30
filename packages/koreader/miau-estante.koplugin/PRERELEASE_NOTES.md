# v2.0.14-beta1 · 2026-12-30

Prévia de teste no Kindle. A estável continua em 2.0.3.

- Fechamento dos painéis após o processamento do toque e proteção contra ações duplicadas.
- Retorno de submenus apenas quando a estante de origem está ativa. Repintura ao alternar o tema.
- Aba do gatinho temporariamente desativada para isolar interferências nos menus nativos. Acesso por Ferramentas → Miau Estante ou pelo menu superior da estante.
- Diagnóstico opcional com registros locais de fechamento de painéis.

A causa das saídas inesperadas do KOReader ainda está em investigação. Testes locais com Lua e Python passaram. Validação física pendente.

Faça backup da pasta do plugin antes de instalar. No Storefront, selecione a prévia v2.0.14-beta1 e reinicie o KOReader. Para instalação manual, use Miau-Estante-2.0.14-beta1.zip e extraia miauestante.koplugin em koreader/plugins/.

SHA-256 do ZIP: eaadcf2891d1ce03eb1f6ec8c2743be3f4f8ed5c175a795488e7ce64a7cda975

Desenvolvido por: Clara Cavalcante.

# v2.0.13-preview-integrada · 2026-12-30

Nova beta de diagnóstico para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Menu superior → Memória do KOReader → Diagnóstico da estante: recurso desativado por padrão. Ative se houver fechamentos aleatórios e use normalmente. Após reabrir, consulte a sessão anterior guardada e o Último erro do KOReader.
- Registra somente ações fixas da estante e horário local, como abertura, troca de páginas, menu, busca de livros e preparação de capas. Guarda até 32 ações em cada uma de duas sessões, com limite de gravação e escrita atômica. Não registra títulos, caminhos de livros, trechos ou dados de leitura. Nenhum dado é enviado, não há monitoramento contínuo nem alteração da leitura ou do cache. Desativar interrompe novas gravações; os registros anteriores permanecem no aparelho.
- O diagnóstico pode ajudar a localizar a etapa em que houve um fechamento; não comprova a causa, e o último registro pode não identificar o erro exato. As demais funções da beta 2.0.12 foram preservadas.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.13-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica.

Asset de instalação: Miau-Estante-2.0.13-preview-integrada.zip (314.827 bytes). Não use Source code. SHA-256: 60a872bf7c9f201c383478d8155d69e646e919787eb80956d86da0d3b0996825.

49 grupos de testes locais focados passaram, incluindo persistência, privacidade, navegação, repintura e interrupção de gravação; 29 arquivos Lua válidos sintaticamente. Revisão independente concluída; teste físico do diagnóstico e identificação da causa do fechamento ainda pendentes.

Desenvolvido por: Clara Cavalcante.

# v2.0.12-preview-integrada · 2026-12-30

Nova beta para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Enfeites: mantém Nana entre livros, Jardim de leitura e Noite estrelada e recupera os estilos originais Patinhas, Botânico e Ex-libris no submenu Estilos clássicos (Configurações da estante → Enfeites dos cartões). A opção Só gatinho clássico mostra o gatinho original ao lado de Continuar, sem enfeites nas outras duas páginas. Sem enfeites continua disponível. As preferências da beta 2.0.11 são preservadas.
- Memória do KOReader → Último erro do KOReader: exibição local de um trecho limitado (até os 16 KiB finais) do crash.log, apenas sob demanda, com saneamento de texto e ocultação de caminhos absolutos/URLs quando identificados. Não envia dados, não grava novos logs, não encerra processos. O trecho pode conter informações pessoais ou erros antigos: revise antes de compartilhar e não envie todo o log sem verificar. A presença de um erro não comprova a causa de encerramento, e uma interrupção pode não deixar log.
- Bateria, sorteio persistente, ranking de memória, QR, IA, fontes e navegação da beta anterior foram preservados.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.12-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica.

Asset de instalação: Miau-Estante-2.0.12-preview-integrada.zip (310.391 bytes). Não use Source code. SHA-256: 425b57abf6688ca1bf833683970e0f4b123a2fd45c4daf1f6058c5171bbce331.

Testes locais focados e revisão independente concluídos: 49 grupos, mais 96 combinações de estilo clássico/cartão/tema/tamanho. Reteste físico do menu, estilos e leitura do log no Kindle pendente.

Desenvolvido por: Clara Cavalcante.

# v2.0.11-preview-integrada · 2026-12-30

Nova beta para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Bateria: quando a porcentagem nativa está disponível, o indicador adapta seu espaço ao relógio, sem desaparecer por largura insuficiente. Busca e menu não são deslocados. Se a leitura do dispositivo estiver indisponível, não inventa um valor.
- Destaque aleatório: sorteio local com histórico de IDs persistido, sem guardar novas cópias de trechos. Evita repetir candidatos observados até esgotar o ciclo; bibliotecas muito grandes continuam consultadas em amostras limitadas.
- Memória do KOReader: ranking sob demanda de até oito processos por RSS, além das métricas anteriores. RSS pode incluir páginas compartilhadas. Liberar memória continua restrito aos recursos próprios da estante e Lua; não encerra outros processos nem apaga livros.
- Três novas famílias de enfeites aprovadas: Nana entre livros, Jardim de leitura e Noite estrelada, nos cartões Lendo agora, Palavras favoritas e Destaque aleatório. Configurações da estante → Enfeites dos cartões; Sem enfeites continua disponível. Os PNGs transparentes foram preservados e acompanham a inversão nativa claro/escuro.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.11-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica.

Asset de instalação: Miau-Estante-2.0.11-preview-integrada.zip (305.444 bytes). Não use Source code. SHA-256: 2b6b75d8ba8933b2dfb50694d905bf9b4e2205a572dd0648335a17fc260c8b92.

Testes locais focados e revisão independente concluídos, incluindo os 9 pares de arte e 72 combinações sintéticas de estilo/cartão/tema/tamanho. Reteste físico da bateria, sorteio, memória e ornamentação no Kindle ainda pendente.

Desenvolvido por: Clara Cavalcante.

# v2.0.10-preview-integrada · 2026-12-30

Correções relatadas no Kindle após a beta 2.0.9. A versão estável 2.0.3 permanece disponível.

- Alternância claro/escuro usa o estado explícito nativo do KOReader e confirma o resultado, evitando inversão dupla.
- Voltar nos menus retorna ao painel de origem. No Início, volta à página anterior ou aos arquivos/leitura na primeira página. As setas não se sobrepõem aos livros; mudanças de tamanho descartam alvos de toque antigos.
- O ícone de bateria fica junto à porcentagem, com espaço maior antes do relógio. Busca e menu permanecem no mesmo lugar. Se a bateria não estiver disponível ou não couber, conserva o relógio.
- A tela de enfeites espera terminar a ação nativa do botão antes de trocar o painel, sem sobreposição de menus. Recursos transitórios de texto e imagem são liberados também se a pintura falhar. A causa do fechamento anteriormente observado no Kindle ainda não foi comprovada.
- Nova opção Memória do KOReader no menu superior: RAM total e disponível (estimativa Linux), RSS e tamanho virtual do processo, heap Lua e contagem das capas. Atualizar consulta sob demanda. Liberar memória descarta apenas capas próprias comprovadamente ociosas e executa uma coleta Lua por ação explícita, mostrando medidas antes/depois. Não encerra outros processos, não apaga livros ou configurações e não promete queda de RSS. Sem monitoramento em segundo plano ou telemetria.
- Preserva Quicksand/Nunito, Phosphor, enfeites, estante, Vocabulary Builder, destaque aleatório, QR e IA.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.10-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica; a beta pode demorar a aparecer.

Asset de instalação: Miau-Estante-2.0.10-preview-integrada.zip (281.723 bytes). Não use Source code. SHA-256: 8f42d7bc20ef89c0509261480f0ca22a210d9d93f55376ba1f948fe5053a6695.

Testes locais focados passaram: tema, Voltar, resize, agrupamento da bateria, transição dos enfeites e limpeza de recursos; sete casos de monitor e liberação manual de memória. Revisão independente concluída. Reteste físico no Kindle pendente; se houver novo fechamento, o log do KOReader será útil para diagnosticar a causa.

Desenvolvido por: Clara Cavalcante.
