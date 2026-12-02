# Plano de evolução — Sistema de Gestão da Qualidade

**Versão:** 0.2 | **Data:** 30/11/2026 | **Estado:** planejamento, não implementado.

## 1. Objetivo
Evoluir o site de relatórios para uma central de acompanhamento operacional da qualidade em tempo real, conectando produção e laboratório. Reduzir digitação, duplicidade de registros e tempo de resposta a desvios, com foco preventivo.

## 2. Decisões de interface
- Visual minimalista, corporativo, responsivo para celular e computador.
- Formulários de relatório em etapa única, com revisão antes de salvar.
- Exibir somente informações essenciais nos cartões e gráficos; detalhes sob demanda.
- Evitar textos cortados, sobreposição, rolagem horizontal e excesso de cores.
- Separar monitoramento operacional de indicadores históricos.

## 3. Painel de máquinas
- Agrupar máquinas por setor (Estamparia e Injetora).
- Cartões compactos: identificação, produto atual, condição de qualidade e horário da última atualização.
- Estados propostos: normal, setup, intervenção/ajuste, bloqueio, sem informação.
- Verde para normal, azul para setup, âmbar para intervenção, vermelho para bloqueio; sempre acompanhado de texto.
- Mostrar bloqueios ativos em seção própria abaixo das máquinas e atividades recentes em ordem cronológica.
- Ao selecionar uma máquina, abrir detalhes e histórico.
- Distinguir condição de qualidade informada manualmente de estado físico da máquina; não presumir funcionamento sem integração ou confirmação.

## 4. Ocorrências rápidas
Campos: máquina/setor, produto, seção da peça, categoria, problema, tratativa e situação. Data/hora e responsável automáticos quando disponíveis. Quantidade opcional, nunca obrigatória; ausência não significa zero.
Categorias iniciais: setup, ajuste de ferramenta, desvio de qualidade, manutenção, bloqueio, liberação e outros.
Tratativas rápidas configuráveis: ferramentaria, manutenção, ajuste operacional, qualidade, em análise.
Sugerir produto atual da máquina, ocorrências frequentes e repetir último lançamento com revisão.
Exemplo fictício: produto A, seção chapa, componente deslocado, ferramentaria acionada. Salvar em poucos toques.
Evoluções opcionais: voz, QR Code, fotos, offline e inspeção contínua; não são requisitos da primeira entrega.

## 5. Integração relatórios–ocorrências
- Todo relatório salvo com sucesso gera automaticamente um evento vinculado ao ID do relatório, com tipo, máquina quando aplicável, horário e responsável.
- Bloqueio cria ou atualiza registro de bloqueio ativo e sinaliza o contexto correspondente no painel.
- Liberação encerra somente o bloqueio correspondente; não implica automaticamente máquina normal.
- Preservar histórico de alterações e evitar eventos duplicados em reenvios.
- Permitir acesso ao relatório original a usuários autorizados.
- Salvar relatório e evento de forma consistente, com tratamento de falhas e reprocessamento seguro.

## 6. Tratativas e acompanhamento
Fluxo proposto: identificado → em tratativa → aguardando validação → resolvido.
Registrar responsável, horários, ação realizada e validação da qualidade. Permitir várias ocorrências simultâneas por máquina, sem ocultar bloqueios ativos. Definir regras de prioridade visual e permissões de encerramento antes de implementar.

## 7. Gráficos e indicadores
- Painel operacional: totais resumidos de máquinas por condição, bloqueios ativos e feed recente.
- Indicadores históricos: barras horizontais por categoria, setor, máquina e período; Pareto quando aplicável.
- Rótulos curtos, valores legíveis, detalhes por clique/toque, filtros simples.
- Contar ocorrências separadamente de peças afetadas e defeitos; não inferir quantidade ausente.
- Indicadores futuros: tempo de resposta, resolução, reincidência, PPM quando houver denominador confiável.
- Validar layout em telas pequenas e desktop; não depender exclusivamente de cores.

## 8. Dados e sincronização
Banco compartilhado como fonte principal; atualização entre dispositivos por mecanismo em tempo real ou polling adequado, com indicação de conexão e última sincronização.
Entidades propostas: máquinas, produtos, usuários, ocorrências, relatórios, bloqueios, tratativas e eventos de auditoria.
Avaliar arquitetura existente antes de escolher tecnologia. Aplicar autenticação, autorização, validação, backups e proteção de credenciais. Nunca publicar dados operacionais reais ou segredos no GitHub.
Excel: avaliar Microsoft 365/OneDrive/SharePoint com Power Automate ou Graph, conforme licença e permissões. Sincronização por ID, sem duplicação, com fila de reenvio; Excel como base de análise, não necessariamente fonte principal.

## 9. Backlog de implementação
| ID | Entrega | Prioridade | Estado |
|---|---|---|---|
| Q01 | Auditar arquitetura, armazenamento e gráficos existentes | Alta | Pendente |
| Q02 | Corrigir responsividade e simplificar interface | Alta | Pendente |
| Q03 | Cadastro e painel de máquinas por setor | Alta | Pendente |
| Q04 | Formulário rápido sem quantidade obrigatória | Alta | Pendente |
| Q05 | Integrar relatórios, ocorrências e bloqueios | Alta | Pendente |
| Q06 | Sincronização compartilhada entre dispositivos | Alta | Pendente |
| Q07 | Tratativas, validação e histórico | Alta | Pendente |
| Q08 | Gráficos limpos e filtros | Alta | Pendente |
| Q09 | Integração Excel | Média | Pendente |
| Q10 | Voz, QR, fotos, offline e inspeção contínua | Futuro | Pendente |
| Q11 | Modo TV e identificação automática do autor de cada alteração | Alta | Pendente |

## 10. Critérios de aceite
- Registrar ocorrência sem quantidade e sem navegar por etapas.
- Salvar relatório de bloqueio e visualizar evento e bloqueio ativo sem lançamento duplicado.
- Dois dispositivos autorizados visualizam a mesma ocorrência sem recarregar manualmente, dentro de latência a definir.
- Encerrar tratativa com histórico preservado e sem liberar bloqueio indevidamente.
- Painel e gráficos legíveis em celular e desktop, sem cortes.
- Falhas de sincronização visíveis e reenvios sem duplicidade.
- Nenhuma regressão nas funções existentes de relatório.

## 11. Questões abertas
Cadastro real de máquinas e produtos; categorias definitivas; perfis e permissões; regras de bloqueio/liberação; turnos; arquitetura atual; disponibilidade de Microsoft 365; latência esperada; política de retenção de dados.

## 12. Registro de alterações
| Data | Versão | Alteração | Estado |
|---|---|---|---|
| 30/11/2026 | 0.1 | Consolidação das ideias de monitoramento, ocorrências, relatórios, gráficos e Excel | Documentado |

| 30/11/2026 | 0.2 | Modo TV, atualização automática e rastreabilidade de alterações | Documentado |

## 13. Manutenção deste documento
Antes de alterar o código, consultar este plano e o README do projeto. Atualizar o backlog e o registro de alterações a cada entrega, incluindo ID, decisão, arquivos afetados, testes realizados, resultado e referência ao commit/PR. Estados: pendente, em desenvolvimento, em teste, concluído, bloqueado. Não marcar concluído sem verificação. Registrar novas ideias separadamente das decisões aprovadas. Exemplos neste documento são fictícios; dados empresariais reais devem permanecer em ambiente autorizado.

## 14. Modo televisão e rastreabilidade (requisito confirmado)
- Tela dedicada de monitoramento contínuo nas TVs do laboratório, somente leitura, sem atualização manual. Exibir Estamparia e Injetora, máquinas, produto atual, condição, última alteração, horário e nome de quem registrou.
- Atualizar automaticamente após cada gravação confirmada, inclusive setup, troca de molde, troca de produto, ajustes, bloqueios, liberações e correções. Exibir feed cronológico com máquina, evento, horário e autor em cada linha; preservar eventos anteriores.
- Identificar autor por conta autenticada, no servidor, sem digitação manual; distinguir autor do registro de executor da intervenção. Registrar ID do autor, nome de exibição, horário do evento e horário de gravação, valores anteriores e novos quando aplicável. Correções geram histórico, não apagam autoria anterior.
- Layout TV: tela cheia, alto contraste, fontes legíveis à distância, sem menus ou textos cortados. Tema escuro é proposta, não decisão final. Destacar alterações recentes discretamente e manter bloqueios ativos visíveis.
- Indicar desconexão/dados desatualizados e última sincronização; reconectar e recuperar eventos perdidos automaticamente. Não mostrar 'ao vivo' quando desconectado.
- Restringir painel e nomes a ambiente interno autorizado; não publicar dados reais no repositório público. Definir política de exibição de nomes e permissões com a empresa.
- Aceite: usuário A registra setup em um dispositivo; TV atualiza sem intervenção, mostrando máquina, horário e autor. Usuário B registra troca de molde/produto; TV mostra novo estado e mantém ambos os eventos no histórico. Testar bloqueio, liberação, reconexão e legibilidade na TV real. Meta de latência e resolução da TV a definir.

## Formatação 7.09 (02/12/2026)

Enter em tópico normal insere linha em branco e `- `; após dois-pontos ou subitem preenchido insere ` • `. Enter em subitem vazio retorna ao tópico principal com linha em branco. Marcadores editáveis, maiúsculas preservadas. Campos data-nodash mantêm exceção. Sem mudança nas regras Firebase. Validação em aparelhos pendente.

Segurança pendente: conferir e exportar cadastros no Firebase, migrar catálogo completo preservando alterações ADM, revisar autorização e cache offline por conta, validar antes de retirar dados empresariais do código e tratar histórico público. Aguardar acesso do responsável ao console.
