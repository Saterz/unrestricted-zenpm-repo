# v0.6.0 · 2026-12-02

## v0.6.0 — Só baixa o que você abre, e você apaga quando quiser

**Tipo:** minor   ·   **Anterior:** v0.5.0   ·   **Ambiente:** release (atualização oferecida pelo plugin)

### Novidades
- Abrir uma trilha guarda só a estrutura (lista de tópicos, estados, checklist). O conteúdo de um tópico é baixado quando você toca nele; o grafo de uma pasta, quando você o abre.
- **Apagar do Kindle**: segure um tópico já lido, ou o "Grafo de conhecimento" de uma pasta, para liberar espaço. Confirma antes, e no Arborr nada muda.
- Trilhas guardadas pela 0.5 deixam de guardar o conteúdo de todos os tópicos (espaço liberado ao abrir cada uma).

### Mudanças
- Sai o "Baixar tudo para ler sem Wi-Fi" (podia encher o armazenamento).
- A busca procura nos títulos e no conteúdo dos tópicos já lidos.

### Infra e dados
- Requer o Arborr com a rota de conteúdo por tópico (já em produção).

### Verificação
- `make test` (34 testes) e `make lint`; roteiro do simulador com prints 63–65; servidor confirmou que só os tópicos abertos foram baixados.

### Rollback
- Reinstalar a v0.5.0 (asset da release anterior).

# v0.5.0 · 2026-12-02

## v0.5.0 — Grafo de conhecimento e trilhas mais completas

**Tipo:** minor   ·   **Anterior:** v0.4.0   ·   **Ambiente:** release (atualização oferecida pelo plugin)

### Novidades
- **Grafo de conhecimento da pasta** como páginas ligadas: "Estudar agora" com o motivo, pontes entre trilhas, conceitos por estado e a página de cada conceito (onde está nas trilhas, do que depende, o que libera, relacionados; segure uma ligação para ler o porquê). Só leitura.
- **Tópico**: estimativa e prioridade por extenso, **Conexões** (incluindo "Conecta com" outras trilhas), **Notas** editáveis (funcionam sem Wi-Fi) e **Continuar lendo** o livro ligado ao tópico.
- **Trilha**: tempo que falta, filtro (pendentes, modo foco, concluídos) e ordem de estudo (a mesma do EPUB), lembrados.
- **Início**: sequência de dias, concluídos na semana, **busca** offline e **Baixar tudo para ler sem Wi-Fi**.
- "Estudar agora" do Início abre direto o tópico do conceito.

### Infra e dados
- Requer o Arborr com as rotas novas (já em produção).

### Verificação
- `make test` (33 testes) e `make lint`; roteiro do simulador com prints 47–62 (Paperwhite 10, Basic e Paperwhite 12, de pé e deitado, modo escuro).

### Rollback
- Reinstalar a v0.4.0 (asset da release anterior); as notas já enviadas ficam no Arborr.

# v0.4.0 · 2026-12-02

## v0.4.0 — modo claro e escuro no Kindle

**Tipo:** minor   ·   **Anterior:** v0.3.0   ·   **Ambiente:** PRD (`main`)

### Novidades
- **Modo claro / escuro em 1 toque**: ícone ◐ no canto esquerdo do título do navegador (Início, pastas, trilhas e checklist).
- Botão **Modo escuro** / **Modo claro** no rodapé do tópico — sempre diz para qual modo vai e acompanha a troca feita por gesto ou pelo menu do KOReader.
- É o "Modo noturno" nativo do KOReader: vale para a tela toda, fica salvo e inverte também o conteúdo formatado do tópico.
- **Atualizar do Arborr** passa a ser o último item do Início (sai o menu ☰ do título; o X continua fechando).

### Infra e dados
- nenhum (sem mudança de contrato com o backend)

### PRs incluídas
- 98f4600 feat: modo claro e escuro no navegador do Kindle (commit direto em `develop`, CI verde)

### Verificação
- `release.yml` verde na tag `v0.4.0` e `arborr.koplugin-0.4.0.zip` anexado ao Release
- KOReader oficial v2026.07.1 no simulador (Paperwhite 1072×1448 e Kindle Basic 600×800): troca de modo, persistência e rótulo do botão conferidos; prints em `docs/prints/45-modo-escuro.png` e `46-topico-escuro.png`

### Rollback
- Release v0.4.1 revertendo o commit (o "Atualizar" do Kindle só instala versão mais nova). Nenhum dado a desfazer.

# v0.3.0 · 2026-12-02

## v0.3.0 — navegador de trilhas no Kindle

**Tipo:** minor   ·   **Anterior:** v0.2.0   ·   **Ambiente:** PRD (`main`) — o "Atualizar" do Kindle oferece esta versão

### Novidades
- **Abrir trilhas** (Ferramentas › Arborr, ou num gesto): Início com "Continuar", "Estudar agora" e as pastas com o progresso; pasta → trilhas; trilha → "Próximo", categorias e tópicos com o estado escrito (Concluído, Em andamento, Não iniciado, Travado).
- Toque num tópico: o conteúdo (markdown) abre formatado, com o checklist no fim.
- **Status, checklist e excluir tópico** pelo Kindle, com as mesmas regras do Arborr web (checklist na ordem, tópico travado não avança, excluir pede confirmação). O web mostra a mudança ao voltar para a aba.
- **Sem Wi-Fi**: trilhas já abertas ficam no aparelho; o que você marcar ou excluir entra numa fila e vai quando o Wi-Fi já estiver ligado.
- Lista paginada no tamanho de letra e "itens por página" do KOReader; funciona do Kindle Basic ao Scribe, girando a tela e pelas teclas de virar página.
- "O que estudar agora" e "Baixar trilha (EPUB)" saíram do menu e foram para dentro do navegador (Início e segurar a trilha).
- Desconectar (ou trocar o servidor) apaga do Kindle as trilhas guardadas e as ações na fila.

### Infra e dados
- Requer a API v1.8.0 (já em produção).

### PRs incluídas
- commits em `develop`: 0e13c4c feat: navegador de trilhas no Kindle; 9516154, 47e5a2b, b098b07 (docs com prints)

### Verificação
- `release.yml` verde: tag == `Api.VERSION`, zip anexado.

### Rollback
- Publicar v0.3.1 revertendo (o plugin só oferece versões mais novas).

# v0.2.0 · 2026-11-29

## v0.2.0 — Atualizar o plugin pelo próprio Kindle

**Tipo:** minor   ·   **Anterior:** v0.1.1   ·   **Ambiente:** GitHub Release (zip do plugin)

### Novidades
- **Atualização sem cabo**: o plugin confere (no máximo 1x por dia, só com Wi-Fi ligado) se saiu versão nova nas Releases e avisa. Ferramentas › Arborr › **Atualizar Arborr** mostra as novidades, baixa o zip, troca a pasta do plugin com segurança (volta à versão atual se algo falhar) e pede para reiniciar o KOReader. Sem aviso: **Procurar atualização**.
- README com a seção "Atualizar o plugin sem cabo" e prints novos.

### Importante
- Esta é a **última instalação por cabo**: quem está na v0.1.x copia esta versão pelo USB uma vez; daqui para frente, atualiza pelo Kindle.

### PRs incluídas
- commit 9d2e9e6 em `develop` (o repo agora só tem `develop` e `main`)
### Verificação
- `release.yml` anexa `arborr.koplugin-0.2.0.zip`; fluxo de atualização testado contra o GitHub real com as libs do KOReader.
### Rollback
- Publicar a v0.1.1 de novo como latest (aparelhos na 0.2.0 não regridem sozinhos).
