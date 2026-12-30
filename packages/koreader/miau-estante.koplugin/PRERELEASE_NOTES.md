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

# v2.0.9-preview-integrada · 2026-12-30

Nova beta para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Quicksand nos títulos da estante e Nunito Regular/Bold nos textos da interface do plugin. Fontes locais com licença OFL; se não puderem ser carregadas, a interface usa a fonte nativa. Não altera as fontes dos livros ou os menus globais do KOReader.
- Ícones Phosphor Regular (MIT) em Início, Estante, Miauboxd, busca, menu e bateria. A marca Miau e os enfeites Patinhas, Botânico e Ex-libris foram preservados.
- Bateria junto ao relógio, usando a porcentagem e o estado de carregamento do dispositivo. Atualização ao abrir a estante, retornar ao Início e retomar o dispositivo, sem novo temporizador. Se o valor estiver indisponível ou não couber de modo legível, só o relógio aparece.
- Preserva a geometria dos cartões, fileiras de livros e botões, Vocabulary Builder, destaques locais, compartilhamento por QR, ocultação de lombadas e IA.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.9-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica; a beta pode demorar a aparecer.

Asset de instalação: Miau-Estante-2.0.9-preview-integrada.zip (277.173 bytes). Não use Source code. SHA-256: 4d3c39e017ae1a27a6fb2da3ca799fc70e85b0a9000e5c9e885ed6f0dfabb464.

15 suítes, 145 verificações locais, incluindo métricas das fontes reais, fixtures do layout e da bateria, e revisão independente. Renderização e leitura da bateria no Kindle físico ainda precisam ser testadas. Nenhum dado pessoal foi usado.

Desenvolvido por: Clara Cavalcante.

# v2.0.8-preview-integrada · 2026-12-30

Nova beta para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Três estilos de enfeites para Palavras favoritas e Destaque aleatório: Patinhas, Botânico e Ex-libris. Em Configurações da estante → Enfeites dos cartões, escolha seu estilo ou Sem enfeites (padrão para quem atualiza). A preferência vale para os dois cartões.
- Ornamentos vetoriais em preto e branco, discretos, com adaptação ao modo claro/escuro. Se textos ou fonte ampliada precisarem de mais espaço, os enfeites desaparecem automaticamente. Não há alteração na área dos cartões, fileiras de livros ou botões.
- Preserva Vocabulary Builder, destaques locais, compartilhamento por QR, ocultação de lombadas e IA. Não adiciona Nana ou vasos atrás dos livros.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.8-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica, a beta pode demorar a aparecer.

Asset de instalação: Miau-Estante-2.0.8-preview-integrada.zip (106.727 bytes). Não use Source code. SHA-256: 0fe53d4485767bf97136d8915d2ac5acca38e4dbeb82eb903db0dd13e1f6d015.

13 suítes sintéticas, 131 verificações, passaram e tiveram revisão independente. A aparência real dos SVGs e-ink no Kindle ainda precisa de teste físico. Nenhum dado pessoal foi usado.

Desenvolvido por: Clara Cavalcante.

# v2.0.7-preview-integrada · 2026-12-30

Nova beta para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Páginas 2 e 3 do Início: Palavras favoritas e Destaque aleatório têm a mesma área completa do cartão do livro atual. As fileiras de livros abaixo mantêm a posição, a quantidade e a ordem ao paginar.
- A busca pelos destaques prioriza o livro atual ou mais recente e percorre a biblioteca local em amostras rotativas. Renova a escolha ao entrar, acordar o Kindle com a página aberta, retornar à página ou tocar Outro. A busca respeita limites locais; se não houver alternativa na amostra, um destaque poderá se repetir. Não há leitura executável dos arquivos de anotações nem envio automático.
- Ler inteiro e Compartilhar mantêm o trecho original e os metadados nativos disponíveis. Vocabulary Builder, QR, ocultação de lombadas e IA foram preservados. Nenhuma decoração nova.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.7-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica; a beta pode não aparecer imediatamente.

Asset de instalação: Miau-Estante-2.0.7-preview-integrada.zip (100.781 bytes). Não use Source code. SHA-256: 428d14f5ebc7d3f67673383e24164233ef0810590026f4f8c41c18e3f956c565.

12 suítes sintéticas passaram, 122 verificações, com revisão independente. Reteste físico do novo cartão e dos destaques no Kindle ainda pendente; nenhuma anotação pessoal foi lida.

Desenvolvido por: Clara Cavalcante.
