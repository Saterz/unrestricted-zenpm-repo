# v2.0.6-preview-integrada · 2026-12-30

Nova prévia para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.

- Palavras favoritas na página 2, agora no tamanho nominal de uma capa, sem deslocar a fileira inferior. Toque abre o Vocabulary Builder nativo; segure para atualizar.
- Página 3: destaques reais já salvos pelo KOReader, sorteados de uma amostra limitada de livros locais. Outro sorteia novamente; Ler inteiro mostra o texto completo; Compartilhar abre o QR existente, com livro, autoria e capítulo quando presentes. Não há envio automático. A leitura dos arquivos de anotações de livros fechados é feita como dados literais, sem execução de Lua; formatos incompatíveis ou acima dos limites são ignorados.
- Ocultar lombadas, seleção por QR, IA e decoração opcionais foram preservados. A decoração não foi alterada nesta beta.

No Storefront, atualize o catálogo, abra Miau Estante → Versions / Versões, habilite pré-lançamentos e instale v2.0.6-preview-integrada. Faça backup antes e reinicie o KOReader. A indexação é periódica e a versão pode não aparecer imediatamente.

Asset de instalação: Miau-Estante-2.0.6-preview-integrada.zip (99.893 bytes). Não use os arquivos automáticos Source code. SHA-256: 22082f46cddad9a23d50209e48f5161e396cf8876ac412c158208dcf9cb7dccd.

12 suítes sintéticas passaram (119 verificações, incluindo parser, paginação e compartilhamento; nenhuma anotação pessoal foi lida). Aguardando teste físico da nova página e do layout no Kindle.

Desenvolvido por: Clara Cavalcante.

# v2.0.5-preview-integrada · 2026-12-30

Nova prévia para teste no Kindle com KOReader. A versão estável 2.0.3 continua disponível.

- Palavras favoritas usa o Vocabulary Builder nativo com correções de integração.
- Nana e decoração e-ink v2, opcionais, na segunda página da estante.
- Mantém o compartilhamento de trechos por QR com título, autoria e capítulo quando disponíveis, e a opção de ocultar lombadas. Esses fluxos receberam aprovação de teste físico anterior; esta versão precisa de reteste.
- IA de leitura opcional, sem uso real de IA nesta validação.

No Storefront, atualize o catálogo quando a nova versão for indexada, abra Miau Estante → Versions / Versões e selecione v2.0.5-preview-integrada com pré-lançamentos visíveis. Faça backup antes e reinicie o KOReader. A indexação do catálogo é periódica; a versão pode não aparecer imediatamente.

Asset de instalação: Miau-Estante-2.0.5-preview-integrada.zip. Não use Source code. SHA-256: c71632b8fb001fc74a90c679489679270cd682dbbaff51f0b5c2f9a11e4b93ea.

Verificados integralidade do ZIP, metadados e compatibilidade do pacote fonte+QA. Reteste físico do Vocabulary Builder, decoração, QR e TLS ainda necessário.

Desenvolvido por: Clara Cavalcante.

# v2.0.4-preview-integrada · 2026-12-30

**Versão beta para teste no Kindle com KOReader. A versão estável 2.0.3 permanece disponível.**

- Estante local integrada, favoritos e novidades do leitor no mesmo plugin.
- Compartilhar trecho Miau: QR offline, cópia explícita ou cartão pelo celular na Central Miau. Título, autoria e capítulo são preenchidos quando o KOReader dispõe dos metadados; campos desconhecidos ficam em branco.
- IA de leitura opcional; nenhum uso real de IA foi realizado na validação desta prévia.

**Instalação:** faça backup da pasta do Miau Estante. No Storefront, abra Miau Estante → Versions / Versões, habilite a exibição de pré-lançamentos, selecione `v2.0.4-preview-integrada` e instale. Reinicie o KOReader. O asset de instalação é `Miau-Estante-2.0.4-preview-integrada.zip`, não os arquivos automáticos Source code.

Testes offline de protocolo QR, metadados, interface simulada e integridade do ZIP passaram. Ainda falta validar câmera, conexão TLS do Kindle e fluxos físicos no dispositivo. Nenhuma leitura real nem dado pessoal foi usado nesses testes.

SHA-256 do ZIP: `504db7f542d4b9725af0b52881cbd7bdd57dcda742b6cd37e657bc28d276e07b`

Desenvolvido por: Clara Cavalcante.
