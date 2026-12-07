# Auditoria 6M — requisitos oficiais (07/12/2026)
Entrada direta pelo setor: Estamparia 6M ou Injetora 6M. Sem seleção adicional de setor. Formulário único.
## Máscaras
Ⓜ️AUDITORIA 6M 审计 - FABRICAÇÃO METAL 钣金🕵️‍♂️⚙️
Ⓜ️AUDITORIA 6M 审计 - FABRICAÇÃO PLÁSTICO 注塑🕵️‍♂️⚙️
Campos na ordem: DATA 生产日期:; ÁREA 区域:; TURNO 日期:; LÍDER RESPONSÁVEL DA ÁREA 负责任的:; HELP CHAIN 帮助链:.
Após cabeçalho: fotos do comprovante de lançamento. Depois: -NC ENCONTRADA 发现的不符合项
1M MÃO DE OBRA 操作员:
2M MÁQUINA 机器:
3M MATERIAL 材料:
4M MÉTODO 方法:
5M MEIO AMBIENTE 环境:
6M MEDIDA 测量:
Cada categoria aceita múltiplas fotos sem teto artificial; ocultar categoria vazia no resultado, preservar ordem e numeração. Permitir remoção individual. Limites físicos do navegador e Firebase continuam.
## Áreas
Injetora: Máquina 01 até Máquina 19, inclusive.
Estamparia: Balancer 1 a 6; Linha do Cesto Manual 1; Linha do Cesto Automatizada 2 e 3; Linha do Gabinete; Prensa 80 / 110; Prensa Progressiva; Prensa Transfer. Chapa do Gabinete é Prensa Transfer, não duplicar. Não alterar IDs históricos do cadastro de produção.
## Integração
Tipo audit em relatórios e rascunhos; campos fields, fotos photos (proof, m1...m6), usando IndexedDB, compressão e fila Firebase existentes. Preservar regras de sete dias. Sem nova coleção. Testar em celular e computador: seleção, fotos múltiplas, ocultação, edição, sincronização e compartilhamento. Testes reais ainda pendentes.

## Regra obrigatória de identidade visual (07/12/2026)
Antes de implementar ou modificar telas, comparar index.html e styles.css com os relatórios existentes (Funcionamento, Troca, Bloqueio, Parada). Reutilizar tile/tile-icon no grupo verde de relatórios Meixin, head-row/head-text/icon-btn, screen-shift, field/field-label/text-input, photo-add/photo-block, btn/btn-primary e btn-quiet danger. Preservar tokens CSS, paleta, tipografia, espaçamento, bordas e responsividade; não introduzir cores ou estilos independentes. Manter formulário 6M em uma página, máscaras e lógica intactas. Validar visual em celular e desktop antes de considerar concluído.

## Procedimento de desenvolvimento — versão 7.14
Antes de editar, ler CLAUDE.md, AUDITORIA-6M.md, index.html, styles.css e app.js. Usar Troca de turno como referência visual do 6M. Reutilizar classes, cores e fontes; preservar máscaras, persistência, fotos e sincronização. Não alterar telas fora do escopo. Atualizar versão e cache. Comparar em celular e desktop ou declarar testes pendentes. Avisar previamente se houver mudança nas regras Firebase. Apresentar proposta e aguardar aprovação antes de publicar na main.

## Identidade visual e data — versão 7.15
Auditoria 6M (ambos os setores): data local de hoje ao iniciar ou limpar uma auditoria, exibida DD/MM/AAAA em campo text-input somente leitura. Rascunhos retomados e relatórios salvos preservam a data original. Não alterar máscara ou armazenamento. Identidade visual obrigatória em todo o aplicativo: comparar com a tela existente mais próxima; para 6M, screen-shift (Troca de turno). Reutilizar head-row, head-text, icon-btn, text-btn, field, field-label, text-input, subtitle, turno-pick, turno, photo-slot, photo-add, photo-preview, bottom-bar, btn-primary e ícones existentes. Manter espaçamento dos filhos diretos de screen-shift, paleta, tipografia, bordas e responsividade; sem CSS novo desnecessário. Validar em celular e desktop ou declarar pendência; solicitar aprovação antes de publicar na main.

## Versão 7.16 — cópia para o Meixin
Na Auditoria 6M, Relatório pronto e Meus relatórios reutilizam renderPhotoBlocks, copyText e copyImage. Cada categoria com fotos oferece Copiar título (máscara exata) e cada imagem oferece Copiar foto individual e Enviar foto. NC ENCONTRADA possui Copiar título uma única vez quando houver categoria com fotos. Comprovante possui cópia individual de fotos, sem copiar título auxiliar que não integra a máscara. Categorias vazias ocultas. Títulos longos em field-label e botão abaixo para evitar transbordamento no celular; sem CSS novo. Preservar ordem, máscaras, armazenamento e sincronização. Sem novas regras Firebase. Sintaxe validada; testes em dispositivos pendentes.
