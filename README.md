# Relatório da Qualidade

## Atualização visual 7.08 (30/11/2026)

- Identidade corporativa clean: cabeçalho verde escuro, fundo cinza claro, cartões com bordas discretas, contadores maiores e faixas de situação nas máquinas.
- Formulários continuam em uma única tela de preenchimento, sem etapas numeradas; fluxo de revisão e geração existente preservado.
- Sem mudanças no JavaScript, máscaras, dados ou regras do Firebase. Validação visual em aparelhos ainda pendente.

Aplicativo web simples para montar relatórios de produção e qualidade. Atende duas linhas: **Injetora (plástico)** e **Estamparia (metal)**, com os mesmos relatórios e o mesmo padrão de escrita.

## Acessar o aplicativo

**[Clique aqui para abrir o Relatório da Qualidade](https://lsamuels0.github.io/Relatatorio-qualidade/)**

O aplicativo pode ser acessado diretamente pelo celular ou computador, sem precisar instalar nada. No celular dá para tocar em **Instalar no celular** (ou "Adicionar à tela inicial") para abrir como aplicativo.

## Novidades da versão 7 (17/11/2026)

- **Entra sozinho e funciona sem internet:** depois do primeiro login, o celular guarda a conta e abre direto, mesmo sem conexão, com os relatórios, rascunhos e fotos. O que for feito sem internet vai para a nuvem quando a conexão voltar (aí aparece no computador).
- **Nuvem por 7 dias:** relatórios e rascunhos ficam no Firebase por 7 dias e depois são apagados de lá sozinhos. No aparelho continuam, com a marca **"Salvo somente neste dispositivo"** e o botão **Salvar na Nuvem** (mais 7 dias).
- **Corretor de texto:** nas caixas de texto, o app mostra as palavras sem acento ou escritas errado (MAQUINA → MÁQUINA) e corrige com um toque.
- Tela "O que você vai registrar?" organizada em grupos (Relatórios para o Meixin · Acompanhamento da linha).

## Como abrir localmente

1. Abra o arquivo `index.html` em um navegador.
2. Não é necessário instalar dependências ou executar um servidor para testar localmente.

## Funcionalidades da versão 2.0

- Visual simplificado, com botões grandes e uma ação por tela, pensado para quem tem pouco contato com computador.
- Fluxo: escolher a linha → tipo de relatório → preencher → relatório pronto.
- Relatórios da Injetora: **Funcionamento de máquinas** (turno + quantidade de máquinas rodando, em setup e paradas), **Troca de turno** (máscara Alinhamento PQC, com botão para puxar o último status de bloqueio) e **Bloqueio** (máscara com 3 fotos: conforme, não conforme e localização).
- Relatórios da Estamparia: os mesmos formatos, com máscaras próprias (Alinhamento PQC Estamparia, Bloqueio Estamparia) e máquinas próprias (Balancer 01–06, Linhas dos cestos 01–03, Prensa Progressiva, Prensa Transfer, Linha do Gabinete, Prensa 80/110).
- **Parada de máquina:** mesma máscara para as duas linhas, com as máquinas e peças de cada linha.
- **Auditoria 6M:** espaço reservado nas duas linhas (em construção).
- Injetora com 19 máquinas fixas; cada máquina começa como `MÁQUINA PARADA` e é alterada numa janela com as peças daquela máquina.
- Contadores de máquinas rodando, em setup e paradas.
- Data e horário registrados ao iniciar o relatório.
- Salvar relatório, Copiar e Enviar; lista **Meus relatórios** (por enquanto salvos no próprio aparelho).
- **Ocorrências:** lançar problemas da linha (turno, máquina, peça, problema) e acompanhar o dia com totais por problema e por máquina.
- Administrador (conta ADM): ao entrar, escolhe a área (Injetora ou Estamparia); ajusta quais peças rodam em cada máquina, as peças cadastradas e os textos das máscaras, e publica para todos.
- Login com matrícula e senha; relatórios, rascunhos e fotos salvos no Firebase (celular e computador com a mesma conta).
- **Rascunhos** na tela inicial: tudo o que foi começado e não salvo, de qualquer tipo.
- Textos e caixas de texto crescem com o conteúdo, sem barra de rolagem.
- Padrão de escrita: maiúsculas e tópicos/sublistas automáticos editáveis.
- Funciona no celular e no computador.

## Arquivos

- `CLAUDE.md`: contexto completo do projeto (regras, cadastro, pendências). Leia antes de mudar algo.

- `index.html`: estrutura da interface.
- `styles.css`: aparência e adaptação para telas menores.
- `data.js`: cadastro inicial das máquinas e peças da Injetora e da Estamparia.
- `app.js`: seleções, montagem do relatório, cópia e compartilhamento, sincronização.
- `cloud.js`: conexão com o Firebase.
- `corretor.js`: corretor de texto (acentos e palavras erradas), sem internet.
- `sw.js`, `manifest.webmanifest`, `icons/`: app instalável que abre sem internet.

## Cadastro inicial e regras importantes

O `data.js` tem três partes:

1. **`parts`** — catálogo oficial copiado da tabela CTQ (BOM Injection Parts): código, nome e instrução de trabalho. Um código = uma peça física.
2. **`items`** — o texto que aparece na lista da máquina e no relatório, apontando para o(s) código(s) do catálogo.
3. **`machines`** — as 19 máquinas, na ordem fixa, com os itens que cada uma roda.

**Regra da vírgula e da barra**

- `580/601` = **uma** peça compartilhada pelos dois modelos (um código só). Ex.: Pulsador 580/601, Agitador 580/601.
- Modelos separados por vírgula = peças **diferentes**, cada uma com seu código. Ex.: Tub D 580, Tub D 601.
- A lista de cada máquina muda quando um molde vai para outra máquina: basta editar `machines` no `data.js`.
- O app confere isso ao abrir: um item com barra que aponte para mais de um código gera aviso no console.

**Outras regras**

- **Balancer** = Ring Up + Ring Down do mesmo modelo (por isso aponta para dois códigos).
- Tampa Superior / Moldura aparece como uma única peça por modelo.
- **Proteção do Motor** aparece por modelo (550, 580, 601 e 640); na CTQ, 550/580/601 usam o mesmo código.
- O modelo **640** está em desenvolvimento e não tem código na CTQ; aparece só onde foi confirmado (Cesto Externo das máquinas 1 e 2 e Proteção do Motor da máquina 6).
- Os códigos ainda não aparecem no relatório de início de turno; serão usados em Bloqueio, Scrap e Liberação de peças.

## Próximas etapas previstas

- Cadastro e edição de máquinas, peças, modelos e códigos.
- Relatórios de Bloqueio de máquina, Scrap e Liberação de peças.
- Área independente para Fabricação de Metal.
- Persistência de cadastros e histórico de relatórios.

> Esta versão é a primeira entrega funcional. Os relatórios ainda não implementados aparecem como opções em preparação, para não gerar registros incompletos.
## Formatação 7.09 (02/12/2026)

Enter em tópico normal insere linha em branco e `- `; após dois-pontos ou subitem preenchido insere ` • `. Enter em subitem vazio retorna ao tópico principal com linha em branco. Marcadores editáveis, maiúsculas preservadas. Campos data-nodash mantêm exceção. Sem mudança nas regras Firebase. Validação em aparelhos pendente.

Segurança pendente: conferir e exportar cadastros no Firebase, migrar catálogo completo preservando alterações ADM, revisar autorização e cache offline por conta, validar antes de retirar dados empresariais do código e tratar histórico público. Aguardar acesso do responsável ao console.

- 7.10 (05/12/2026): ao focar campo vazio, o primeiro `- ` aparece com cursor após o espaço; pode ser apagado durante a edição. Marcador inicial intocado é retirado ao sair do campo, sem gravar rascunho vazio. Validação em dispositivos pendente.

- 7.11 (05/12/2026): Enter reaproveita linhas vazias existentes abaixo do cursor, sem acumular espaçamento nem apagar texto posterior. Validação em aparelhos pendente.
