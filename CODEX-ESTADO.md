# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 20:40** · publicado em **27/12/2026 20:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 20:40 · sessao 222cf69dd3c1 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: executar a medida (7) e devolver o item (3) ao Ronald | onde: app/docs/CORTES.md:2895
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. x_6_primeira_conferencia.md:2; app/docs/CORTES.md:2268,2895.

### DIVERGENCIA

**D2 — Item (3).** Ronald determinou «e o diario grava que caiu». A correção substitui esse registro pelo log do core quando a mensageria estiver antiga ou inacessível. app/docs/CORTES.md:2895; x_5_texto_corrigido.txt:7.

A LEI-AKITA 7 determina «1 escritor canonico». Ela resolve quem escreve, mas não autoriza dispensar o registro exigido. A substituição contraria o escopo literal do aval, LEI-AKITA 9. CLAUDE.md:26-32.

O diário grava uma linha de `ConversaDoChat` com o motivo. O log do core é outro registro. mensageria/nucleo/diario.py:128-146; app/core/views_ia.py:939.

**Correção mínima, dependente da palavra de Ronald:** «Aceito que, com mensageria antiga ou inacessível, a queda fique somente no log do core, dispensado o registro no diário.» CLAUDE.md:238-243.

### OBSERVACAO

- **Correção 1 aprovada.** O ULTIMA-VOLTA autoriza expressamente a diferença decorrente de mudança cadastral entre resposta e arquivo. Fecha D1, inclusive na EMENDA, preservando a referência temporal. app/docs/CORTES.md:2268,2892,2898.
- **Correção 2 parcialmente aprovada.** Preserva o escritor oficial, mas introduz uma dispensa sem autorização. A divergência permanece restrita ao item (3). CLAUDE.md:26-32; mensageria/nucleo/copiloto.py:624-640.
- Nenhuma divergência adicional identificada nos demais itens em consequência das correções. As doze observações de x_6 devem entrar integralmente no contrato. x_6_primeira_conferencia.md:11-22.
- CONTAS-E-SETORES foi localizado nesta cópia. A precedência específica da fatia da chave está expressamente definida. app/docs/CORTES.md:2866,2903.
- A medida (7) pode seguir independentemente da divergência restante. app/docs/CORTES.md:2899,2906.

### NAO VERIFICADO

- Conteúdo da referência guardada, RETOMA-VAGA integral, estado das vagas e pousos, modelo efetivo, latência, notas, execução e selos futuros [nao verificado].

## 27/12 20:39 · sessao 307058c31575 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: comparacao e dossie antes do construtor | onde: CLAUDE.md:255 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | EMENDA verde | VEZ verde no trecho verificavel | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

Nenhuma comprovada entre o aval fornecido e as regras vigentes. As emendas expressas respeitam a autoridade do corte Ronald (CLAUDE.md:212-215).

### OBSERVACAO

**O1 — Link.** Usar a guarda completa da Resolver: `_is_gestor` E `ver_saude_sistema`. Numero somente do mesmo universo da lista. A espera visivel ja esta prevista (app/chamados/views_resolver.py:40, app/docs/LEIS-UI.md:12, app/docs/BACKLOG.md:3063).

**O2 — Validar varias.** A Central exige `gerir_chamados` e permissao para supervisao. Gestor geral passa, assim como usuario sem departamento declarado pela excecao legada. DP exclusivamente DP, sem essas excecoes, recebe recusa (app/chamados/views_cobrar.py:370, app/chamados/utils.py:47-81).
A guarda do POST confirma o aval. Usar essa mesma guarda para exibir o botao. O lote recebe IDs e reclassifica sob trava, portanto o contrato precisa vincular tambem a resposta efetivamente mostrada (app/chamados/services/validacao.py:1206-1269).

**O3 — Cobrar todos e Cobrar um.**
- Massa: filtra vivos, verbo Cobrar, area, competencia ainda devida, exclui sem data e deduplica por pessoa e dia (app/chamados/views_cobrar.py:76-155, app/chamados/services/cobranca_folha.py:39-80).
- Individual: exige `gerir_chamados` e area, recusa exportada/paga fora, mas admite sem data e nao exige verbo Cobrar nem estado vivo (app/chamados/views_cobrar.py:24-65). Preservar essa diferenca.
- Compartilhar a selecao da massa e corrigir a concorrencia cabe no aval. O individual tem autorizacao expressa para a cura da duplicidade, apesar da restricao anterior (app/docs/BACKLOG.md:1304,3063).
- A trava cabe sem migration: usar `PerguntaDisputa.trava_do_colaborador`, comum aos dois envios, serializando por pessoa (app/chamados/models.py:3237). A chave atual do followup distingue chamado e tipo, e nasce depois do push (app/chamados/services/nota.py:65-100).
- Para reenvio apos resultado incerto, a trava sozinha e insuficiente. Cabe reserva persistida por pessoa/dia na auditoria existente, usando sua porta estrita e a trava do dono. O contrato deve provar o comportamento quando o push sai e a resposta se perde (app/core/observ.py:94, app/core/models.py:349, app/chamados/fcm_utils.py:85-98).
- Comparar a previa pelo universo elegivel ao envio. A Resolver exclui entregues antes da lista, enquanto a Central informa tambem essas exclusoes (app/chamados/services/resolver.py:168-178, app/chamados/views_cobrar.py:108-129).

**O4 — Sete portas vivas.** Todas permitem adaptar a devolutiva, preservando as guardas abaixo.

| Ato | Porta e permissao |
|---|---|
| Reenviar questionario | `reabrir_disputa_supervisao`: gestor e (`gerir_chamados` ou area). Devolutiva em `_responder` (app/chamados/views.py:1489-1526). |
| Reabrir pela TI | `acao_reabrir_disputa_admin`: staff/admin_ti, mais guarda de area do fio (app/chamados/services/acoes_disputa.py:265, app/chamados/services/fio.py:937-970). |
| Perguntar ao colaborador | `acao_iniciar_disputa_orfaos`: gestor pela casca do fio. Agrupa orfaos da pessoa (app/chamados/views.py:971, app/chamados/services/fio.py:927-933, app/chamados/services/acoes_disputa.py:241). |
| Regularizar disputa | `processar_post_fio`: gestor e area; exige resolucao e anuencia (app/chamados/services/fio.py:937-950,1050-1099). |
| Conferir data | `conferir_data_pergunta`: `gerir_chamados`, POST, justificativa (app/chamados/views.py:1398-1427). |
| Aplicar hora da conversa | `acao_aplicar_declaracao_texto`: gestor e area pela porta do fio (app/chamados/services/acoes_disputa.py:13, app/chamados/services/fio.py:937-954). |
| Encerrar disputa | `encerrar_disputa_admin`: staff/admin_ti, motivo e perguntas escolhidas (app/chamados/views_disputa_admin.py:39-78, app/chamados/models.py:2418). |

Atencao ao alcance dos atos coletivos. Perguntar varre os orfaos da pessoa, regularizar materializa as validadas da disputa. A previa deve revelar o universo real e respeitar o filtro da gaveta (app/chamados/services/acoes_disputa.py:241-260, app/chamados/services/materializacao.py:2504, app/docs/LEIS-UI.md:12).
Regularizar e aplicar hora podem gravar batida pelas portas existentes. O proprio aval autoriza esses atos. Isso cabe no Proibido de ponto novo (app/chamados/services/materializacao.py:2504-2519, app/chamados/services/declaracao_texto.py:670-754).

**O5 — Regularizar batidas.** Porta existente, limitada a gestor com permissao de supervisao. Medir lotes de `RegularizacaoExterna.criada_em` em 90 dias (app/chamados/views_regularizacao.py:19-37, app/chamados/models.py:5472,5492).

**O6 — Auditoria.** Sim: `canal.py` interpreta toda linha `responder/ChamadoColaborador` como resposta, inclusive as do DP ja gravadas pelo detalhe. Usar `responder_admin` para o ato novo e acrescenta-lo ao leitor existente de atos de gestao. Preservar a trilha inteira da massa, inclusive ja cobrados, sem app e falhas (app/chamados/canal.py:19-50, app/chamados/services/acoes_chamado.py:354, app/core/atos_de_gestao.py:350, app/docs/CORTES.md:2061).

**O7 — Frescor.** Cabe na F4: gravar avisos, invalidar imediatamente as linhas atingidas, baixar pela fotografia reconhecida e reconstruir pelo escritor unico fora do clique. A estrutura ja existe na copia (app/chamados/models.py:5695, app/chamados/services/lista_resolver_lavrada.py:217, app/docs/BACKLOG.md:3062).

**O8 — EMENDA.** Mapa (2): recusa continua pela classe A, sem reabrir PREVIEW-REOFERECE-RECUSADA. (3): arquivados ficam. (4): regularizar disputa expressamente autorizada; regularizar batidas sem uso fica ate a etapa 3. (8): condicao expressamente emendada. Raio-X permanece ao lado da pilula antecipada, com sua retirada futura condicionada. O numero da pilula continua subordinado ao universo correto (app/docs/CORTES.md:2053-2064,2236, app/docs/LEIS.md:637, app/docs/BACKLOG.md:3063).

**O9 — VEZ.** Compativel com a precedencia literal da F4. A semana de uma porta segura o pouso do orquestrador, exigindo que as voltas passem pelo registro, e permite produto em paralelo (app/docs/BACKLOG.md:3062, app/docs/CORTES.md:2238-2245).

**O10 — ENTRADA-DE-OBRA.** (1) e (3) respondidos: faltam acoes na Resolver, pelas portas existentes. (2) a medida de atos precisa ser completada no dossie. (4) a dependencia da tabela fica dentro da mesma obra, sobre a F4. (5) teto escrito e destino apos esgotamento conformes. MENOS-E-MAIS e TRAVA JUIZ-NOVO atendidos pelo reaproveitamento das autoridades existentes (CLAUDE.md:179-183,255-279,74-76).

**O11 — Pronto e rito.** Conforme o rito informado. Incluir checador de import tardio antes da reserva da VM, feedback de acao lenta e o registro da obra no BACKLOG antes de abrir construtor (app/docs/LEIS.md:776, app/docs/LEIS-UI.md:54, .claude/skills/fila-e-dossie/SKILL.md:16-35).

### NAO VERIFICADO

- Numero dos lotes de 90 dias, pessoas e dias distintos afetados, uso humano recente do Cobrar todos. Os totais fornecidos sao de atos; ainda falta a resposta completa da ENTRADA item (2) e do PORT-11 [nao verificado].
- CONTAS-E-SETORES-2712-1925 e FOLHA-IGUAL-A-ANTIGA-2712-2015 nao localizados na copia. Preservar as precedencias mencionadas no pedido ao fechar o encaixe da VEZ [nao verificado].
- Implementacao e provas da futura F4, equivalencia das previas e comportamento concorrente apos a cura [nao verificado].

## 27/12 20:39 · sessao f9fd451cf4dd · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 3 | proximo: repor a data no PRONTO e reconferir | onde: CLAUDE.md:47
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto vermelho. `x_8_segunda_conferencia.md:2`, `CLAUDE.md:47`. [nao verificado]

**DIVERGENCIA**

- **Correção 4 — falta residual.** A ressalva resolve a divergência material da x_8, mas a linha do PRONTO ainda omite a data original de 27/12/2026, cuja conservação foi expressamente pedida pela x_8. A LEI-AKITA 13 exige `<pessoa, dia, comp>`. Correção mínima: substituir “conta JSP06, comum” por “conta JSP06, em 27/12/2026, comp nenhuma, comum”. `x_7_texto_corrigido.txt:12`, `x_8_segunda_conferencia.md:6`, `app/docs/CORTES.md:2868-2869`, `CLAUDE.md:47`.

**OBSERVACAO**

1. **Ressalva verde.** Folha pode ser emprestada ou alcançada por cobertura autorizada, respeitando o nível Faz e o prazo da cobertura. Contas da equipe não se emprestam, nem são concedidas pela cobertura da Gerência. `app/docs/CORTES.md:2873-2876`.
2. A prova na sombra deve simular a regra da virada. Em produção, permanece a preservação dos acessos anteriores, ressalvada a fatia da chave. `app/docs/CORTES.md:2879-2883`.
3. A ressalva não cria divergência com as correções 1 a 3. Permanecem os verdes da x_8 e as 12 observações da x_6, conforme solicitado. `x_7_texto_corrigido.txt:3-14`, `x_8_segunda_conferencia.md:2`.

**NAO VERIFICADO**

- Medições efetivas de produção, entrega da competência 12/2026, conclusão das quatro precedências e recibo válido da reconferência [nao verificado].

## 27/12 20:38 · sessao a6867ce68732 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: vermelho | divergencias 3 | observacoes 13 | proximo: devolver tres ajustes de texto ao Ronald e seguir a comparacao somente leitura | onde: CLAUDE.md:255
ITENS: (1) vermelho | (2) verde | (3) vermelho | (4) vermelho | (5) verde | (6) verde | (7) verde | EMENDA vermelho | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

**DIVERGENCIA**

- **D1 — (1), (3) e EMENDA.** O aval autoriza a leitura de `montar_resumos` no clique, mas conserva o Proibido do x_3, «calcular no request». Essa função executa `prontidao` e `classificar_export`, inclusive cálculo de prontidão quando o previsto está invalidado. A emenda do x_3 menciona somente permissão e menu. Regra: app/docs/CORTES.md:2007. Código: app/ponto/services/fechamento_lista.py:92-100 e app/folha/export.py:1272-1284.
  - Correção mínima: «Emenda também calcular no request, exclusivamente nas leituras dos itens (1), (2) e (3), disparadas pelo clique. A abertura continua lendo o retrato gravado.»

- **D2 — (4).** «Pelas mesmas portas» deixa aberta a alteração do FechamentoMensal guardado de 09/2026. Ambas escrevem sem consultar a GUARDA_COMPETENCIA. A regra exige `!` e porta própria para tocar esse gravado (CLAUDE.md:193-195, .claude/skills/dinheiro-e-exportacao/SKILL.md:36-45, app/ponto/services/fechamento.py:39-45,1658-1700). O próprio BACKLOG registra essa deficiência como saldo (app/docs/BACKLOG.md:1553).
  - Correção mínima: «Aprovar e reabrir pela Folha ficam fora da competência protegida pela GUARDA_COMPETENCIA. Qualquer alteração nela volta ao Ronald.»

- **D3 — ENTRADA-DE-OBRA (2).** «IMPACTO: 0 colabs, 0 min, comp nenhuma no pouso» descreve efeito financeiro, mas não responde quantos colaboradores e dias são afetados pelo produto. A regra exige medição pela função real e, abaixo de dez colaboradores sem dinheiro errado exportado, determina outra saída (CLAUDE.md:263-269). [nao verificado]
  - Correção mínima: «A pergunta (2) da ENTRADA-DE-OBRA se registra e não barra, porque é pedido meu de produto.» Existe precedente literal em app/docs/CORTES.md:2745.

**OBSERVACAO**

1. **(1) e (3) — duas fontes.** As colunas antigas usam o FechamentoMensal gravado, assim como as horas da pessoa aberta na Folha. O painel lateral antigo usa `fechamento_lido`, que deriva pelos fatos do período fora da guarda. Trabalhadas, noturnas, extras, DSR, turnos abertos, inconsistências e saldo podem divergir entre gravado e lido. A divergência concreta em produção é [nao verificado]. Código: app/ponto/views.py:1015-1019, app/templates/ponto/_fech_linha.html:49-55, app/folha/views_gestao.py:95-97, app/ponto/services/fechamento.py:2277-2285.

2. **(1) e (3) — mesma leitura.** Reutilizar `montar_resumos` com o mesmo mensal gravado preserva horas, causa e turnos. O percentual pode usar a grade atual e o veredito do TXT consulta dados atuais. Não se deve prometer identidade temporal com o retrato lavrado anteriormente (app/ponto/services/fechamento_lista.py:85-136, app/folha/export.py:1220-1284).

3. **(2) — seis situações.** Aprovados: status gravado. Pendentes: mensal aberto sem turno aberto. Turno aberto: `turnos_abertos > 0`. Sem escala: ausência em `_esc_lbl`. Sem cálculo: ausência de mensal. Sem âncora: abertos cuja primeira trava é `sem_ancora_12x36`. Todas possuem fonte existente, sem necessidade demonstrada de juiz novo (app/ponto/views.py:1185-1240, app/ponto/services/fechamento_lista.py:83-118).

4. **(2) — Pendentes e precedência.** O contador antigo escondido é `len(resumos) - total_aprovados`, incluindo quem não tem cálculo. A etiqueta Pendente também alcança eventual status `exportado`, permitido pelo modelo. O aval escolhe expressamente outro recorte. O Pronto precisa conferir as etiquetas desse recorte, distinguindo-o do contador escondido (app/ponto/views.py:1224, app/templates/ponto/_fech_linha.html:58-76, app/ponto/models.py:404-415).

5. **(2) — universo e custo.** Usar `universo_da_competencia` permite incluir pessoas ausentes do retrato. Sem âncora depende do juiz executado em `montar_resumos`, que também calcula prontidão. Em Todas as empresas, essas duas leituras não rodam hoje. Contador e filtro devem consumir o mesmo recorte (app/ponto/views.py:1137,1197-1206, app/ponto/services/fechamento_lista.py:52-59,85-118, app/docs/LEIS-UI.md:12-24).

6. **(4) — permissão e trilha.** Ambas as portas exigem POST e `editar_folha`. Reabrir registra `reabrir_fech_colab`, com ator e descrição da transição, sem motivo obrigatório ou campos estruturados antes/depois. Aprovar carimba usuário e instante, sem chamada explícita a `registrar_log`. O24/O39 permanecem expressamente fora deste aval (app/ponto/views.py:1462-1545, app/core/auditoria.py:8-20, app/docs/BACKLOG.md:1502,1517).

7. **(4) — condições.** Aprovar consulta `classificar_export` sobre `fechamento_lido`: recusa turno aberto e sem âncora, dispensa conta vazia no modo individual. Reabrir exige status aprovado, mas a recusa por mês trancado foi retirada do servidor pela O44. Ela existe no template antigo. A nova tela deve preservar essa condição de apresentação e as permissões, sem inventar trava no backend (app/ponto/views.py:36,1472-1482,1508-1544, app/templates/ponto/_fech_linha.html:59-68, app/docs/LEIS-UI.md:23-45).

8. **(4) — exportada.** Entrega e tranca são fatos distintos. A aprovação em competência entregue usa `save()` integral, enquanto reabrir altera três campos do carimbo. Fora da guarda, aplica-se L-113. Na guardada, vale D2. O corte de 21/12 preserva expressamente essa proteção (app/ponto/services/fechamento.py:1658-1700,1856-1862, app/docs/LEIS.md:127,160-161, app/docs/CORTES.md:1084-1093).

9. **(4) — frescor.** Acende quando `MAX(FechamentoMensal.atualizado_em) > RetratoFolha.lavrado_em`, nas competências atual e anterior de cada empresa. Aprovar atualiza o carimbo. Reabrir usa `update_fields` sem `atualizado_em`, portanto não acende necessariamente o aviso. O retrato pode continuar marcado como atualizado após uma reabertura (app/folha/retrato_folha.py:1602-1658, app/ponto/services/fechamento.py:1665-1699, app/ponto/models.py:484, app/folha/views_retrato.py:219-221).

10. **(5), (6) e EMENDA.** Quem cobrar, a decisão sobre Recalcular/Reavaliar e fechar/reabrir o mês estão expressamente resolvidos. Recalcular alcança exportada fora da guarda. As exclusões do item (6) são autorizadas pelo próprio corte. A etapa 2 já reservava essas decisões para a etapa 3 (app/docs/CORTES.md:2230, app/ponto/views.py:1276-1285, app/docs/LEIS.md:161, app/templates/ponto/fechamento.html:167-240).

11. **(7) — juiz e acesso.** `competencia_entregue(empresa_id, mes, ano)` existe e exige TXT vigente, não invalidado, por empresa. Retirar `ver_saude_sistema` amplia o acesso à Folha e seus fragmentos, histórico e rescisões para quem tem somente `ver_folha`. As telas antigas equivalentes já cobram `ver_folha`; as escritas continuam cobrando `editar_folha`. A ampliação da entrada está expressamente autorizada no item (7) (app/folha/export.py:670-707, app/folha/views_gestao.py:26-29,189-223, app/folha/views.py:646-660, app/folha/views_rescisao.py:61-77, app/ponto/views.py:1468,1492).

12. **VEZ.** O corte pode alterar a ordem pelos seus limites literais. A semana de uma porta segura o pouso do orquestrador, e não esta obra; toda volta deve usar o registro durante a semana. O x_4 preservava a chave das Contas como pré-requisito do Haiku, convém explicitá-la no encaixe da nova VEZ (CLAUDE.md:213-216, app/docs/CORTES.md:2241-2247, app/docs/BACKLOG.md:3029).

13. **ENTRADA, MENOS-E-MAIS e rito.** Os itens (1) e (3) se sustentam pelo objetivo de substituir a tela e reutilizar portas, condicionado à tabela de comparação. O (4) exige fechar o censo de dependências no dossiê. O (5) está atendido pelos tetos de 3 e 1, com encerramento ou redução ao excedê-los. O rito de mão única informado atende às exigências, incluindo a prova nas duas cascas para o menu. O clique do Ronald está expressamente dispensado como portão (CLAUDE.md:162-184,255-286, .claude/skills/fila-e-dossie/SKILL.md:32-35, .claude/skills/front-ui/SKILL.md:15-17).

**NAO VERIFICADO**

- Os cortes CONTAS-E-SETORES-2712-1925, RESOLVER-NADA-FALTA-2712-2020 e a ordem viva posterior ao commit, incluindo F5, não foram encontrados na cópia. Eventual conflito adicional de VEZ: [nao verificado]. [nao verificado]
- Zero cliques em Recalcular/Reavaliar, impacto real, existência de linhas com status exportado, permissões efetivas dos usuários e entrega de 12/2026 nas três empresas: [nao verificado].
- Dossiê, medições, testes, desempenho e prontidão dos dois pousos: [nao verificado]. Esta conferência antecede a construção. [nao verificado]

## 27/12 20:38 · sessao 65c84598825b · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 12 | proximo: executar a medida (7) e devolver os dois pontos ao Ronald | onde: app/docs/CORTES.md:2262
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) vermelho | (10) verde | EMENDA vermelho | VEZ verde | Proibido verde | Pronto verde. [nao verificado]

### DIVERGENCIA

- **D1 — Item (9) e EMENDA.** O aval bloqueia, «sem tolerancia», número diferente entre resposta e arquivo. O item (4) do ULTIMA-VOLTA, expressamente preservado, determina: «Se o cadastro mudou no meio, o arquivo sai com o dado novo, e isso nao e bloqueio.» Correção mínima: acrescentar «com os mesmos dados de origem, preservada a exceção do item (4) do ULTIMA-VOLTA». app/docs/CORTES.md:2262.
- **D2 — Item (3).** «Com a mensageria antiga […] o diario grava que caiu.» A porta antiga não recebe o motivo da queda da escolha. O diário tem escritor único, que recebe o motivo produzido pelo próprio chat. Criar outro escritor contraria a LEI-AKITA 7. Correção mínima: «Com mensageria antiga ou inacessível, registra a queda no log do core; quando disponível a mensageria nova, registra pelo escritor oficial do diário». mensageria/nucleo/views.py:133-149; mensageria/nucleo/copiloto.py:624-640; CLAUDE.md:26-28.

### OBSERVACAO

1. **Item (1).** A escolha de ferramenta é interpretação da intenção do admin. Cabe em «nenhum juiz novo», desde que os leitores e as autoridades de domínio continuem únicos. CLAUDE.md:14-16,74-76; app/docs/CORTES.md:2136-2138.
2. **Item (2).** Existem `_abrir_intake`, `_completar_intake`, `intencao_da_frase`, `_guardar_proposta` e `lembrete`. `capacidade_ausente` nasce no copiloto e é repassado pela view da mensageria. app/core/views_ia.py:129,292,347,912-946; app/core/intake.py:191; app/core/intake_conversa.py:70; mensageria/nucleo/copiloto.py:65; mensageria/nucleo/views.py:149.
3. **Nomes da cópia guardada.** `e_do_catalogo`, `diz_os_assuntos`, `continua_o_pedido`, `pede_relatorio`, `_escolher_pessoa_catalogo` e `dia_leitura` não foram encontrados na cópia atual. A tentativa anterior foi encerrada sem pouso. app/docs/BACKLOG.md:3087. O conteúdo efetivo da ref guardada está [nao verificado].
4. **Item (4).** Código da escolha e referência clicada são estado do pedido. Devem ter um escritor e conferência no servidor. Ultrapassaria a TRAVA JUIZ-NOVO uma autoridade paralela de visibilidade, permissão, identidade ou cálculo. CLAUDE.md:26-28,74-76; app/docs/LEIS-UI.md:23-27.
5. **Item (5).** A abertura pelo descritor validado respeita a autoridade do core. Deve conservar também a declaração do que foi somado, exigida pelo V2 (3). app/docs/CORTES.md:2138; CLAUDE.md:14-16.
6. **Item (6).** Guardar o dia da resposta é conservar a referência temporal do pedido. Corresponde ao mesmo leitor com a mesma entrada temporal. A igualdade da auditoria, inclusive sem colunas explícitas, completa B04. app/docs/CORTES.md:2261-2262; app/docs/LEIS.md:60,152.
7. **Item (7).** Sim, o chat já incorpora a pergunta do admin ao prompt e chama a API Anthropic, usando `cliente.ia_modelo`, com padrão Haiku. A medida com frases inventadas, diretamente pela porta do modelo, cabe na autorização de medir e respeita a zona de produção. mensageria/nucleo/copiloto.py:367-380,660-663; mensageria/nucleo/ia.py:17,79-89; CLAUDE.md:158-159; .claude/skills/paradas-e-avais/SKILL.md:47-50.
8. **Item (8).** O corte autoriza expressamente o exame no contêiner. Executar o código por entrada, sem POST nas portas do produto, sem escrita no banco, sem diário, sem publicar arquivos e sem expor credenciais. Há nomes no golden que devem ser substituídos por fictícios, preservando os casos. O destino final do intake pode ser conferido em ambiente de teste. CLAUDE.md:158-159; mensageria/nucleo/models.py:43-51; eval/golden.py:306,330-334; .claude/skills/infra-operacional/SKILL.md:14.
9. **Item (10).** O rito proposto cabe nas regras. Incluir a volta intermediária antes do verificador, certificação da inteira na pista, conferência da árvore aprovada e merge/deploy no mesmo ato. O wrapper realmente exclui mensageria/ e eval/. CLAUDE.md:150-153; bin/codex_pergunta.sh:335; .claude/skills/suite-e-pistas/SKILL.md:18-24; .claude/skills/raias-e-pouso/SKILL.md:42-49.
10. **EMENDA.** O V2 (3) fica alterado pela autorização expressa da escolha de ferramenta. O V2 (10) conserva diário das consultas reais e tempos dos quatro casos antes/depois. Do Pronto permanecem três combinações inéditas, tipo médico cadastrado, igualdade pela raiz e exame noturno dos quatro casos. Do ULTIMA-VOLTA permanecem B04, B10 e período com dia inteiro, inclusive reprovação de destino antigo incorreto sem descritor. app/docs/CORTES.md:2138,2145,2149,2261-2265.
11. **VEZ e ENTRADA-DE-OBRA.** A vez respeita a prioridade da F4 e a rescisão em curso. A entrada responde (1) necessidade de produto, (2) dispensa literal de impacto, (3) ausência de saída simples equivalente, (4) dispensa restrita ao leitor do juiz em obra e (5) teto de duas voltas. MENOS-E-MAIS é atendida pela retirada dos classificadores duplicados. app/docs/CORTES.md:2132-2137,2851; app/docs/BACKLOG.md:1558,3062; CLAUDE.md:179-184,255-283.
12. **Proibido e Pronto.** Preservar o escritor de ações, o aviso de recebimento exigido para o sim pelo COPILOTO-NAO-GUARDA, a auditoria estrita, o recorte de permissão e os requisitos de UI, inclusive feedback de espera e smoke nas duas cascas quando aplicável. app/docs/CORTES.md:2144,2148,2747-2752; app/docs/LEIS-UI.md:40-65; .claude/skills/front-ui/SKILL.md:15-17.

### NAO VERIFICADO

- CONTAS-E-SETORES-2712-1925 e RETOMA-VAGA de 27/12 não localizados integralmente. Sua precedência específica está [nao verificado].
- Modelo efetivamente configurado em produção, latência, disponibilidade da chave, pouso do copiloto e estado atual das vagas [nao verificado]. [nao verificado]
- Execução, notas, incidência dos contraexemplos e selos da futura construção [nao verificado].

**A medida do item (7) está verde e pode seguir independentemente das duas divergências.** .claude/skills/paradas-e-avais/SKILL.md:47-50.

## 27/12 20:36 · sessao 7a1b281c39b0 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 14 | proximo: corrigir o PRONTO e reconferir | onde: CLAUDE.md:29
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | QUEM E COMO verde | VEZ verde | Proibido verde | Pronto vermelho. [nao verificado]

**DIVERGENCIA**

- **Correção 4 — vermelho.** Fecha a exigência de provar o caso de origem, mas acrescenta “sem mexer [...] na folha” sem ressalva. Ronald permite empréstimo do módulo Folha e cobertura temporária de setor. A recusa absoluta restringiria o aval. Correção mínima: “sem mexer em usuários nem na folha, salvo, quanto à folha, empréstimo ou cobertura autorizados”. Conservar a data original de 27/12/2026. `x_1_aval.txt:4,8,10`, `x_7_texto_corrigido.txt:12`, `CLAUDE.md:29,46-49`.

**OBSERVACAO**

- **Correção 1 — verde.** A habilitação do ícone fica na fatia que ler posto real, precisamente como determina o corte vigente. `app/docs/CORTES.md:1668`.
- **Correção 2 — verde.** Uma volta, registrada no contrato antes da abertura, satisfaz o teto exigido. O sim do Ronald continua obrigatório. `CLAUDE.md:277-281`, `x_7_texto_corrigido.txt:6`. [nao verificado]
- **Correção 3 — verde.** Há fundamento escrito ainda mais direto: na própria ESCOPO-POR-BASE, Ronald determinou que a pergunta (2) “se registra e nao barra, porque e pedido meu de produto”. As novas fatias pertencem à mesma obra. Nenhuma palavra adicional dele é necessária para essa dispensa. `app/docs/CORTES.md:2381`, `x_1_aval.txt:1,5`.
- **Resposta à pergunta 2.** O corte literal vale como ordem nos seus limites. A regra geral de entrada permanece vigente, sem fórmula obrigatória de dispensa. Neste caso a exceção já está escrita no corte anterior da mesma obra. Convém citá-lo na fundamentação da correção 3. `CLAUDE.md:212-215,255-269`, `app/docs/CORTES.md:2381`.
- Permanecem integralmente as 12 observações da primeira conferência (`x_6_primeira_conferencia.md`, seção OBSERVACAO), conforme determinado no pedido.
- Antes do construtor, conferir o recibo válido da reconferência pelo escritor existente, quando exigível. `CLAUDE.md:238-241`.

**NAO VERIFICADO**

- Registro da CONTAS-E-SETORES-2712-1925 na cópia, desenho externo e recibo da reconferência [nao verificado].
- Medições efetivas de produção, entrega da 12/2026 e conclusão das quatro precedências [nao verificado].

## 27/12 20:36 · sessao 793de7089516 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: executar os quatro itens | onde: app/docs/CORTES.md:2241
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | EMENDA verde | Proibido verde | Pronto verde — app/docs/CORTES.md:1003; x_1_aval.txt:5-11

**DIVERGENCIA**

Nenhuma identificada. O corte autoriza expressamente as mudanças e delimita seu alcance, conforme CLAUDE.md:27-28 e app/docs/LEIS.md:140.

**OBSERVACAO**

1. **EMENDA:** permanece a reescrita integral a cada colheita da própria obra ou daquela que a trava. app/docs/CORTES.md:1003.
2. **Etapas 1 a 3:** corretas. Registro no ar desde 19:17, semana andando e primeira fatia do orquestrador em construção. A semana segura somente o pouso. app/docs/BACKLOG.md:3029; app/docs/CORTES.md:2241-2242.
3. **Etapas 4 e 5:** corretas. O brief das tarefas do Codex pode avançar agora. A construção espera nova palavra do Ronald. Recortes e mutantes vêm depois. app/docs/CORTES.md:2243-2244.
4. **Etapa 6:** correta. Referências 276 e 1,208 confirmadas. Preservar também o critério de zero passo parado com vaga livre. Os números julgam as três fatias juntas. app/docs/CORTES.md:917,2243.
5. **Dia:** usar 27/12 às 19:17 como origem fixa é coerente. Contar períodos de 24 horas, inclusive na virada do ano. A semana continua se faltarem voltas após sete dias. app/docs/BACKLOG.md:3029; app/docs/CORTES.md:2246.
6. **Volta:** contar o segundo campo TSV `voltou <rc>` mede retornos, inclusive malsucedidos. Exibir essa condição claramente. O portão continua exigindo 20 voltas efetivamente lançadas pelo registro e a conciliação da semana. x_5_volta_reg.txt:3,9-12; bin/tentativa.py:145-149; app/docs/CORTES.md:2246.
7. **Resultado:** interpretação correta. Usar todos os `r.rc` do universo existente (`*/r.rc`), antes do recorte dos cinco últimos. Basta um resultado posterior ao quadro com mais de 30 minutos de idade para disparar o aviso. N conta todos os posteriores. x_3_painel_de_hoje.txt:45-50; x_1_aval.txt:8.
8. **Trava:** quando existente, conservar obra, início, idade e último passo dela. Sem trava, omitir a linha inteira. app/docs/CORTES.md:1003; x_1_aval.txt:7.
9. **Vermelhos com causa:** preservar a linha, usando o registro como fonte após seu pouso. Os 42% são referência histórica. app/docs/CORTES.md:909; x_4_quadro_de_hoje.txt:16.
10. **CONTRATO-DE-INSTRUMENTO:** não exige novo contrato para esta alteração pontual de painel existente. A regra alcança instrumento novo e mudança de hook, wrapper, cron ou regra de pista. .claude/skills/fila-e-dossie/SKILL.md:36; app/docs/PISTA.md:174-180.
11. **INSTRUMENTO-SO-COM-EFEITO:** não acrescenta rito de pouso ao painel externo. O efeito real pedido pelo próprio corte continua devido: Ronald ver as seis etapas no NOC. .claude/skills/raias-e-pouso/SKILL.md:68-72; x_1_aval.txt:9-11.
12. **Ensaio e Proibido:** passos compatíveis. Evidenciar primeiro a ausência do aviso no painel antigo, depois executar os casos previstos em memória. Registrar a prova e a reversão disponível. CLAUDE.md:20-21; x_1_aval.txt:9-11.

**NAO VERIFICADO**

- A medição original da janela de 16/12, 18:09–19:48, e o contrato completo `contrato_orq2/r.md`. [nao verificado]
- Conteúdo atual da `pedidas.tsv`, efeito real do registro, trava vigente e primeira linha atual do PROXIMO.md. [nao verificado]
- Funcionamento do painel após a alteração e aceite visual do Ronald, ainda por realizar. [nao verificado]

## 27/12 19:48 · sessao 9140f1bca9a2 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e executar provas na VM | onde: bin/acorda.py:483

**Cura implementada na cópia**, nos sete arquivos autorizados.

- Reserva durável, identidade exclusiva e recuperação pelo registro de tentativas. `bin/acorda.py:253-329`
- Continuidade da lease após queda da ACORDA. `bin/acorda.py:406-480`
- Consumo persistente do verde e publicação da evidência do vermelho para a espera. `bin/rc_sem_colher.py:450`
- B18 entregue com diagnóstico único da linha ilegível e reconhecimento da colheita V6. `bin/acorda.py:483`, `bin/tests/test_acorda.sh:1169`

### Provas locais

| Ensaio | Resultado observado |
|---|---|
| B01–B18 e três complementos | 21/21 passaram |
| Juiz da espera | 7/7 passaram |
| Colheita | 21/21 passaram |
| C15 atualizado | Passou | [nao verificado]
| Defeitos plantados | 24/24 deram RED |

Registros dos ensaios em `/tmp/tmp.niazhM5iZr/orq_casos_entrega.log:1`, `orq_juiz_entrega.log:1`, `orq_colher_entrega.log:1` e `mutantes_orq_entrega.log:1`.

B13 e B14 falharam sobre a base porque a volta não abria pelo registro. `red_base_B13.log`, `red_base_B14.log`, últimas linhas.

### Mutantes

Os 20 defeitos exigidos foram exercitados conforme abaixo.

| Nº | Regra retirada | Caso |
|---|---|---|
| 1 | Exclusão entre despachantes | B01 |
| 2–4 | Reserva anterior ao GO, recuperação após 180 s e exclusão do lançador atrasado | B02–B03 |
| 5–7 | Identidade do passo, SHA e existência de abertura | B04 |
| 8–10 | Unidade viva, fechamento único e integridade global do registro | B05, B06, B18 |
| 11–13 | Código original, continuidade da lease e consulta ao ID remoto | B07, B03, B08 |
| 14–15 | Admissão e preservação do 75 | B09–B10 |
| 16–17 | Consumo idempotente e bloqueio do sucessor | B11–B12 |
| 18–20 | Espera pelo veredito, pausa, geração e SHA | B13–B17 |

Os mutantes adicionais atingiram a troca de PROXIMO após consumo, a colheita de plano utilizável e o censo C15. `bin/tests/test_acorda.sh:1119`, `bin/tests/test_colher_rc.sh:606`, `bin/tests/test_tentativa.sh:123`

**Economia observada nos ensaios:** zero despachos duplicados, um sucessor no verde e acordada com evidência no vermelho. `bin/tests/test_acorda.sh:996`, `bin/tests/test_acorda.sh:1189`

### Portões pendentes

- A prova da lease e do repasse de geração e SHA usou um dublê do systemd. Unidade real [nao verificado].
- Os selos legados completos que criam commits nas fixtures ficaram pendentes pela vedação expressa a `git commit`. `bin/tests/test_acorda.sh:69`, `bin/tests/test_rc_sem_colher.sh:113`, `bin/tests/test_suite_rota_pista.sh:159`
- Suite inteira, bateria de host, verificador, `APROVA-DIFF`, semana de 20 voltas e economia em produção [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador, conforme o rito contratado.

## 27/12 19:33 · sessao 384470ea9ff9 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | proximo: construir a F4 sobre a main, com os avisos por pessoa, a reconstrução integral e a leitura da tabela | onde: app/chamados/services/lista_resolver_lavrada.py:217

# CENTRAL-DE-ACAO-LISTA-F4

## Parecer de entrada

A tabela da F2 comporta a F4 sem migration. Já existem as identidades dos casos, os avisos por pessoa, os três estados das ocorrências e a linha de controle da publicação. A baixa pode usar os identificadores dos avisos encontrados na própria fotografia. `app/chamados/models.py:5625–5812`

Há três condições técnicas importantes.

1. As decisões feitas pelo calendário da gaveta atravessam também portas de `ponto/`. É possível aproveitar as transações e os sinais dessas portas com código em `chamados/`, mediante provas específicas dos ramos reais. `app/ponto/views.py:3580–3685`, `app/ponto/portas/celula.py:1726–1737`, `app/chamados/signals.py:279–291`
2. Uma falha simultânea da emissão e de todos os sinais persistentes deixa uma limitação de observabilidade entre processos. O item (6) do x_2 prevê a recuperação desse caso pela comparação. Na F4, a volta integral exerce essa recuperação, e a conta que realizou a decisão recebe a indicação imediata de leitura viva. `app/docs/CORTES.md:2500`, `app/core/observ.py:52–84`
3. A volta integral deve deixar de atualizar as linhas invariantes e agregar os diagnósticos repetitivos antes de entrar na grade. `app/chamados/services/lista_resolver_lavrada.py:156–215`, `app/chamados/services/materializacao.py:597–605`

O aval x_1 emenda os portões ainda registrados em `app/docs/BACKLOG.md:3061–3062`. A F4 tem vez própria, com a F2 em produção, conforme o dado fornecido. O registro do aval de 18:00 na árvore atual está [nao verificado].

Foram conferidas as regras de origem, leitor, escritor único, escopo literal, prova anterior ao código, mão única e papéis do Codex e do opus. `CLAUDE.md:8–63,163–177,203–207,327–334`, `.claude/skills/cura-e-selos/SKILL.md:11–54`, `.claude/skills/fila-e-dossie/SKILL.md:31–36`

A cópia disponível contém os arquivos da árvore, sem o diretório Git. Identidade do HEAD, estado dos diffs em outras cópias e execução de testes estão [nao verificado]. [nao verificado]

---

# PARTE A — CENSO

## 1. A tela de hoje

A entrada é `pagina`, que recebe o relógio, determina o período, lê a disponibilidade da HE, monta a fila, escolhe uma linha por pessoa, pagina e completa a apresentação. `app/chamados/views_resolver.py:242–302`

### Fonte de cada elemento

| Elemento | Função atual | Resposta pela tabela |
|---|---|---|
| Universo dos casos | `montar_casos`, `fila` | `tipo`, `chamado_id`, `colaborador_id`, `verbo`, `lado`, `motivo`, `folha_paga`. `app/chamados/services/resolver.py:128–177` |
| Pilulas Resolver e Cobrar | `_quadros` | Contagem de casos por `lado`, excluindo `folha_paga`. `app/chamados/views_resolver.py:196–238` |
| Pilulas de motivo | `por_motivo`, `_quadros` | Contagem de `motivo` no lado escolhido. Motivo ativo permanece disponível mesmo zerado. `app/chamados/services/resolver.py:199–201`, `app/chamados/views_resolver.py:202–238` |
| Folha já entregue | `fila`, `_quadros` | `folha_paga=True`, por lado, dentro do recorte. `app/chamados/services/resolver.py:168–177`, `app/chamados/views_resolver.py:228–235` |
| Empresa | `no_recorte` | `empresa_id`. `app/chamados/services/resolver.py:95–99` |
| Praça e posto | `locais_selecionados`, `no_recorte` | `praca_id`, `posto_id`. Catálogo visível permite conservar uma seleção legítima sem casos. `app/chamados/services/resolver.py:107–125` |
| Busca | `filtro.aplicar` | `colaborador_id` unido ao cadastro atual para nome e CPF. `app/core/filtro.py:159–205` |
| Período automático | `_leitura_get` | Consulta à janela atual das empresas e filtro de `dia`. `app/chamados/views_resolver.py:65–81` |
| Ver todos | `_leitura_get`, endereço gerado por `pagina` | Retira os limites de `dia`, incluindo casos sem dia. `app/chamados/views_resolver.py:65–81,278–280` |
| Ordem dos casos | `_antiguidade` | `dia` ou `abertura`; no empate, chamado antes da HE e PK do chamado. `app/chamados/services/resolver.py:180–184` |
| Ordem das pessoas | `ordem_pessoa`, `por_pessoa` | Dia ou abertura do caso principal, nome atual, PK da pessoa. `app/chamados/services/resolver.py:185–197` |
| Outros casos | `por_pessoa` | Quantidade de casos do quadro e motivo escolhidos, além do principal. `app/chamados/services/resolver.py:189–197` |
| Total de pessoas | `pagina` | Pessoas distintas após os filtros e a seleção de lado e motivo. `app/chamados/views_resolver.py:253,291` |
| Próxima e Anterior | `_marco`, `_vistas`, `pagina` | Conjunto assinado das pessoas vistas, lotes de 50, recuo pela ordem corrente. `app/chamados/views_resolver.py:86–107,253–267` |
| Contados enviados à gaveta | `_contados`, `_diferenca` | Identidades dos casos vivos do recorte da pessoa, incluindo os dois lados. `app/chamados/views_resolver.py:124–137,281–287` |

Campos da fotografia confirmados em `app/chamados/models.py:5625–5653`. A chave material do chamado e a da HE têm restrições próprias de unicidade. `app/chamados/models.py:5656–5660`

### Colunas de apresentação

| Coluna | Autoridade |
|---|---|
| Colaborador | Cadastro atual pela referência `colaborador_id`. `app/chamados/services/resolver.py:185–186` |
| Posto e praça | Referências conservadas na fotografia, com nomes lidos do cadastro. `app/chamados/services/lista_resolver_lavrada.py:99–105` |
| Supervisor | `donos_dos_postos`, resolvido em lote para a página. `app/chamados/services/resolver.py:246–251` |
| Motivo | Campo `motivo`. `app/chamados/models.py:5636` |
| O que falta | `frase_calculada` ou referência do ramo residual de `frase_origem` e `frase_ausencia_id`. `app/chamados/services/resolver_caso.py:152–182,395–461` |
| Resposta | `resposta_pergunta_id` e `resposta_em`; texto pela leitura composta da pergunta. `app/chamados/services/resolver.py:209–243` |
| Dia | `dia`; Pedido conserva sua abertura como dia mostrado. `app/chamados/services/resolver.py:85–92` |
| Esperando há | Calculado no GET com o relógio local. HE usa o dia; chamado usa abertura; caso Resolver não-Pedido com resposta usa `resposta_em`. `app/chamados/services/resolver.py:246–258` |
| Folha | `competencia_mes`, `competencia_ano`, apresentados no formato MM/AAAA. `app/chamados/services/resolver.py:259–263` |
| Chegou e viu | `pergunta_exibida_id`, consultando o estado do aparelho na origem. Só aparece em Cobrar. `app/chamados/services/pergunta_no_aparelho.py:59–87`, `app/templates/chamados/resolver.html:75–107` |

**Decisão técnica D-1.** Criar o leitor da fotografia em `chamados/services/`, adaptando seus campos à representação que a Resolver já utiliza. Reaproveitar seleção de locais, filtros, agrupamento, ordem, pilulas e paginação existentes. Com 7.739 linhas e leitura integral medida em 0,10 s no x_1, a primeira implementação dispensa uma segunda formulação SQL dos mesmos predicados. `app/chamados/services/resolver.py:95–125,168–201`

A apresentação preparada aplica-se somente à lista. A gaveta continua conferindo os fatos vivos pela porta `pessoa`. `app/chamados/views_resolver.py:304–370`

### Chave visual da HE

A fotografia admite duas HE legítimas da mesma pessoa e dia, em empresas ou competências distintas. A chave visual atual `he<dia>` colapsa essas identidades no dicionário de contados. Isso é o saldo da F2 mencionado no x_7. `app/chamados/services/resolver.py:64–82,284`, `app/chamados/tests/test_reconstruir_lista_resolver.py:491–510`

**D-2.** Usar a chave composta da F2 nas contagens e na diferença da lista. Conservar a navegação visual do calendário e a interpretação dos endereços antigos pelo leitor existente. Provar que duas linhas HE materiais não se fundem na contagem. `app/chamados/services/lista_resolver_lavrada.py:126–130`, `app/chamados/services/resolver_he.py:44–75`

---

## 2. Quem mais lê

| Leitor | Função que continua viva |
|---|---|
| Gaveta Resolver | `da_pessoa`, calendário, apresentação dos atos e `_diferenca`. `app/chamados/services/resolver.py:266–296`, `app/chamados/views_resolver.py:128–137,304–370` |
| Central | Universo e partição de verbos, inclusive categorias além da Resolver. `app/chamados/services/painel.py:135–153,198–235` |
| Badge navbar | Placar lavrado próprio e leitura viva nos casos previstos pelo leitor. `app/core/context_processors.py:59–118` |
| Placar JSON | Contagens da Central. `app/chamados/views.py:936–973` |
| Cobrar | Partição viva e envio pelas portas atuais. `app/chamados/views_cobrar.py:77–85` |
| Copiloto | Universo de chamados vivos e partição de verbos. `app/api/views_mensageria.py:403–408,465–466,1153–1168` |
| Ficha da pessoa | Chamados e seus estados atuais. `app/colaboradores/services/ficha.py:108,155` |
| Relatórios de HE | Retrato e decisões vigentes. `app/relatorios/views.py:33–52` |
| Folha | Decisão HE e autoridades da competência. `app/folha/porta_export.py:711–720`, `app/folha/export.py:1116–1137` |
| Escritor F2 | `fonte_lista_resolver` e partição global. `app/chamados/services/lista_resolver_lavrada.py:82–95` |
| Testes de autoridade | Partição, dia, resposta, competência e apresentação. `app/chamados/tests/test_resolver_lista_autoridades.py:132–235,534–711` |

`creditos_perguntas` depende do universo de chamados vivos para atribuir o crédito ao destino ou ao pai. Alterar sua entrada global indiscriminadamente pode modificar a resposta dos vários consumidores. `app/chamados/services/raiox.py:72–87`

**D-3.** A escolha da fonte preparada fica na entrada da lista Resolver. O leitor `resolver.fila` continua disponível para leitura viva e comparação. A fonte do escritor mantém a semântica global, expressamente cobrada pelo teste de crédito. `app/chamados/tests/test_lista_resolver_lavrada.py:274–292`

---

## 3. HE medida ou não

A entrada atual `_pendencia_de_he` aplica a permissão de ver folha ou autorizar HE. `app/chamados/views.py:846–858`

O leitor existente `pendentes_na_central` percorre as empresas e suas competências elegíveis, lê os retratos e cruza os dias com as decisões vigentes. `app/ponto/services/gestao_he.py:459–527`

Por empresa, há a competência corrente e, quando elegível, a anterior. Cada recorte consulta seu retrato por `ler`; quando há pessoas no retrato, consulta também os estados das decisões. `app/ponto/services/he_pendente_lavrado.py:313–346`, `app/ponto/services/gestao_he.py:475–493`

O x_1 informa 0,64 s para o resumo completo das empresas. O custo individual por empresa e competência está [nao verificado].

O tratamento da tela distingue:

- HE ausente, com indicação **não medida**.
- Parte medida, com o número identificado como **parcial**.
- Período sem recorte.
- HE indisponível para a conta sem permissão.
- HE medida, incluindo o zero efetivamente medido.

`app/chamados/views_resolver.py:140–238`

**D-4.** Conservar `_pendencia_de_he` e `_medicao_he` na abertura da lista preparada. Retirar as linhas HE da conta sem permissão antes de calcular qualquer contador ou página. `app/chamados/views.py:846–858`, `app/chamados/views_resolver.py:140–173`

Para o retrato que aparece depois da fotografia:

1. Consultar `ler` e o seu carimbo por recorte.
2. Se o recorte estiver ausente, aplicar a indicação atual de indisponibilidade.
3. Se o retrato tiver surgido ou sido relavrado depois da reconstrução integral, substituir as linhas HE desse recorte pela leitura da autoridade existente.
4. Aplicar o recorte de empresa, competência, dia e limite antes dos contadores.
5. Se a substituição coerente falhar, usar a leitura viva para o pedido inteiro.

`app/ponto/services/he_pendente_lavrado.py:238–258,287–346`, `app/chamados/services/resolver.py:64–82`, `app/chamados/views_resolver.py:140–173`

O carimbo serve aqui para reconhecer uma fotografia de HE mais recente. A baixa dos avisos tem critério próprio por identidade, estabelecido no item A6.

---

## 4. A decisão

### Portas dos atos

| Ato oferecido na Resolver | Porta atual | Lugar do aviso |
|---|---|---|
| Validar, corrigir hora, recusar resposta | `decidir` → `processar_post_fio` → `acoes_disputa` | Dentro do atomic da decisão ou da escrita composta efetiva. `app/chamados/views_resolver.py:393–423`, `app/chamados/services/fio.py:927–1090`, `app/chamados/services/acoes_disputa.py:19–113,368` |
| GPS aceitar, advertir, recusar | `processar_post_fio` → `acoes_chamado` | Atomic da decisão Resolver, após a alteração efetiva. `app/chamados/services/fio.py:901–924`, `app/chamados/services/acoes_chamado.py:221–341` |
| Responder, encerrar ou reabrir permitido | Porta do fio | Avisar se alterar existência ou classificação do caso. `app/chamados/services/fio.py:1114–1169`, `app/chamados/models.py:315–350` |
| Aprovar exceção de batida | `_aprovar_excecao` | Atomic já existente, com a guarda do contexto visto. `app/chamados/views_resolver.py:373–423` |
| HE autorizar e dar ciência | `resolver_he.decidir` → `ponto.portas.he.decidir_he` | Após sucesso da porta e antes de sair do atomic de `chamados/`. `app/chamados/services/resolver_he.py:140–165` |
| HE coletiva | `resolver_he.decidir` → `recusar_em_lote` | Em cada atomic de dia bem-sucedido. A parcialidade do lote já é parte do contrato. `app/chamados/services/resolver_he.py:91–135` |
| Recusar proposta de escala | Porta do fio e propositor | Ato 33 admissível por pessoa. A oferta da gaveta muda mesmo quando os campos da lista permanecem iguais. `app/chamados/services/fio.py:879–892`, `app/escala/services/propositor.py:693–741` |
| Aplicar proposta | Porta do fio e vínculo | Identidades realmente alteradas, na transação do fato. `app/chamados/services/fio.py:879–892`, `app/colaboradores/services/vinculo.py:478` |
| Aprovar ou rejeitar ausência | URLs diretas de `ponto/` | Escrita efetiva da ausência, alcançada pelo sinal síncrono circunscrito ao ato Resolver. `app/chamados/services/resolver_caso.py:252–256`, `app/ponto/views.py:2777–2846,2885–2928` |
| Aceitar folga coletiva | `detalhe_local` → `aceitar_sugestao` | Alteração do template e transições de chamados, nas respectivas transações. `app/chamados/views.py:458–464`, `app/chamados/services/limbo_folgas.py:66–104` |
| Corroborar régua e realocar | `detalhe_local` | Trecho transacional em `chamados/` que chama a autoridade existente e emite para os atingidos. `app/chamados/views.py:465–486`, `app/colaboradores/services/vinculo.py:1156–1188` |
| Resolver dia, inclusive coletivo | `veredito_celula_view` | Escritores efetivos de batida, ausência, célula e perguntas, por transação de dia. `app/ponto/views.py:3580–3685`, `app/ponto/services/veredito_celula.py:494–681` |
| Resolver horário pelo calendário | `resolver_horario` | Portas de validação, justificativa e materialização efetivamente percorridas. `app/ponto/services/veredito_celula.py:261–376` |
| Flip, retratar e desfazer retratação | Views de batida | Escrita de administração em `anotar`, que usa atomic e salva somente alteração efetiva. `app/ponto/views.py:3493–3533`, `app/ponto/registro_batida.py:337–430` |
| Confirmar e desfazer troca | Portas de troca e permuta | Trilha obrigatória da permuta, com as duas pessoas no mesmo atomic. `app/ponto/views_troca_de_plantao.py:92–132`, `app/ponto/portas/celula.py:1380–1399,1459–1476` |
| Cobrar dia | Porta de cobrança do dia | Emissão efetiva de pergunta/chamado. `app/chamados/views_cobrar.py:340–365`, `app/chamados/services/cobrar_dia.py:16–70` |
| Cobrar chamado ou nota pura | Porta de cobrança e nota | Aviso quando houver mudança de fato, classificação ou referência; nota pura conserva a fotografia. `app/chamados/views_cobrar.py:24–64`, `app/chamados/services/nota.py:75–123` |

A gaveta oferece reautorizar HE anteriormente recusada. Uma revogação de HE independente pela própria Resolver está [nao verificado]. A porta externa de revogação consta de `app/ponto/portas/he.py:461–540`.

### Decisões feitas em rotas externas

O calendário, a troca e algumas ausências aparecem dentro da gaveta, mas seus POSTs usam rotas próprias. Os envios são centralizados pelo JavaScript da Resolver. `app/templates/chamados/partials/_resolver_pessoa.html:152–160`, `app/templates/chamados/partials/_js_resolver.html:608–648,756–806`

**D-5.** Aproveitar o contexto de requisição já instalado pela middleware, identificando tecnicamente os POSTs originados na Resolver. O marcador serve exclusivamente para selecionar a emissão de avisos. As permissões e guardas continuam nas portas reais. `app/core/middleware.py:57–83`, `app/core/observ.py:17–18`

O produtor em `chamados/` pode receber o alcance nos sinais síncronos dos escritores efetivos:

- Batida alterada por administrador, ausência e justificativa.
- `EventoCelula` criado dentro do atomic do julgamento.
- Chamado e pergunta nas respectivas portas, inclusive as escritas compostas.
- Trilha obrigatória da permuta, que contém os dois envolvidos.
- Alteração do template, expandindo os vínculos atingidos para avisos de pessoa.

`app/ponto/registro_batida.py:354–395`, `app/ponto/services/ausencia.py:1325–1331`, `app/ponto/services/justificativa.py:166,446,552,791`, `app/ponto/portas/celula.py:1726–1737,1380–1399`, `app/chamados/models.py:5303–5364`, `app/escala/services/cadastro_tipo.py:388–449`

Receivers precisam sair imediatamente quando não houver ato administrativo da Resolver. O registro de batida de chão permanece com zero gravação de aviso adicional. A ordem dos receivers existentes permanece sob o selo de origem. `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:78–109`

Há uma razão para evitar envolver genericamente toda view de `ponto/` num atomic exterior. O veredito coletivo confirma dias individualmente e reconcilia posteriormente. A troca entrega a propriedade dos anexos ao callback de commit de sua transação. Alterar a fronteira de commit pode modificar essas duas respostas. `app/ponto/views.py:3627–3685`, `app/ponto/services/troca_de_plantao.py:123–156`

A cobertura pelos sinais deve ser demonstrada pelos REDs das portas reais. Eventual ramo em que o fato seja gravado sem nenhuma dessas entradas precisa ser tratado no escritor já existente de `chamados/`, se houver. A completude experimental dessa cobertura está [nao verificado].

### Falha do aviso

O aviso entra em savepoint próprio. A falha desfaz apenas esse trecho. O produtor registra a causa e tenta gravar um sinal persistente, conforme detalhado no A14. O fato decidido permanece confirmado. `app/core/observ.py:129–145`, `app/chamados/models.py:5758–5802`

### Atos de fora da Resolver

A matriz x_6 continua sendo o censo da F3. Nesta F4, resposta do colaborador, batida de chão, alterações externas de cadastro, retrato, entrega da folha, ausência, alterações de competência, relatórios, decisões da Central e do copiloto entram pela reconstrução periódica. São fontes já existentes da montagem integral. `app/chamados/services/lista_resolver_lavrada.py:82–95`, `app/chamados/services/resolver.py:128–165`

A cobertura completa dos 41 atos pela F3 permanece [nao verificado].

---

## 5. Aviso pendente

O aviso é da pessoa inteira. Recusar uma pergunta pode trocar o lado do caso, eliminar esse caso, ou deixar outro caso da mesma pessoa como principal. Créditos também podem alcançar pai e destino. `app/chamados/services/raiox.py:72–87`, `app/chamados/services/lista_resolver_lavrada.py:51–79`

**D-6.** Na abertura da lista:

1. Ler os avisos pendentes visíveis na fotografia do pedido.
2. Reunir pessoas distintas e fechar os vínculos necessários.
3. Excluir as linhas antigas desses alcances.
4. Reler os casos atuais dessas pessoas em lote, incluindo os entregues.
5. Unir os demais casos da fotografia aos casos relidos.
6. Só então calcular filtros, pilulas, principais, Outros casos e páginas.

`app/chamados/services/lista_resolver_lavrada.py:51–95`, `app/chamados/services/resolver.py:128–201`

Essa sobreposição é uma leitura. A gravação da fotografia continua no escritor único, chamado pelo processo dedicado da reconstrução a cada dez minutos. `app/core/portas.py:249–2

[truncado em 20000 de 88774 caracteres]

## 27/12 19:31 · sessao a49e31f9802d · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e pista | onde: app/templates/core/partials/_supervisores_script.html:767

**Decisões**

- D-1. A releitura usa `value` ou, quando vazio, `defaultValue`. O Histórico conserva sua regra. `_supervisores_script.html:763-767`.
- D-2. Os modos `outro_dia` e `dia_vazio` cobrem as duas cascas, com conferência integral dos pedidos, contagem e dia apresentado. `test_smoke_supervisao_campo.py:1103-1168,577`.
- D-3. Os seis modos anteriores conservam suas cobranças. `test_smoke_supervisao_campo.py:1150-1168`.

**RED previsto — execução [nao verificado]**

- R-1. Na BASE, `outro_dia` pede DIA na releitura, contrariando a fila que exige ontem duas vezes. `_supervisores_script.html:767`, `test_smoke_supervisao_campo.py:1145-1156`.
- R-2. `dia_vazio` passa pela regra da BASE e deve cair no mutante que remove `defaultValue`, pois enviaria `?dia=`. `test_smoke_supervisao_campo.py:1103-1105,1157-1159`.

**Mutantes a plantar em `_supervisores_script.html:767`**

Antes, código entregue:

```javascript
    } else if (dia) atualizarAtividade(dia, urlDia(dia, dia.querySelector('input[type="date"]').value || dia.querySelector('input[type="date"]').defaultValue), false);
```

Depois, mutante R-1, pego por `outro_dia`:

```javascript
    } else if (dia) atualizarAtividade(dia, urlDia(dia, dia.querySelector('input[type="date"]').defaultValue), false);
```

Depois, mutante R-2, pego por `dia_vazio`:

```javascript
    } else if (dia) atualizarAtividade(dia, urlDia(dia, dia.querySelector('input[type="date"]').value), false);
```

**Linhas que entram**, medidas por `git diff --numstat`:

- Produto — **1/1**, `app/templates/core/partials/_supervisores_script.html:767`.
- Teste — **21/21**, `app/core/tests/test_smoke_supervisao_campo.py:1075-1167`.

`git diff --check` limpo. Suíte, navegador, RED executado, certificação dos mutantes e produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=_supervisores_script.html:767, testemunha=_painel_campo_dia.html:8-13, RED=test_smoke_supervisao_campo.py:1056, quem-mais-le=_supervisores_script.html:722-770, juizes novos=0, padrao=Single Source of Truth.

## 27/12 19:30 · sessao 50c737b62633 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 4 | observacoes 12 | proximo: devolver as quatro divergencias ao chat e seguir os itens verdes | onde: CLAUDE.md:255
ITENS: (1) verde | (2) verde | (3) vermelho | (4) verde | (5) verde | (6) verde | (7) verde | (8) vermelho | QUEM E COMO vermelho | VEZ verde | Proibido verde | Pronto vermelho. [nao verificado]

### DIVERGENCIA

1. **(3) Minha equipe no celular.** O aval atribui `gestao_campo` ao login pessoal. O GESTAO-DE-CAMPO-POSTOS-DO-SUPERVISOR determina que a habilitação do ícone fica para a fatia em que o celular ler posto real. Hoje a página ainda lê dados de exemplo. Correção mínima: condicionar a habilitação àquela fatia. `app/docs/CORTES.md:1668`, `app/core/views_gestao_campo.py:13-16`.

2. **(8) Virada sem teto.** O aval não fixa quantas voltas ela admite. A ENTRADA-DE-OBRA (5) determina: “sem teto escrito, nao abre”. Correção mínima: acrescentar o teto da virada. `CLAUDE.md:277-281`.

3. **QUEM E COMO — ENTRADA-DE-OBRA (2).** O aval declara “0 colabs, 0 min, comp nenhuma”. A regra exige impacto medido e determina a saída alternativa abaixo de dez colaboradores. Falta a dispensa expressa para este pedido de produto, como houve na abertura da Gestão de campo. Correção mínima: dispensar expressamente o item (2) para estas novas fatias. `CLAUDE.md:263-269`, `app/docs/CORTES.md:1395`.

4. **Pronto.** O caso JSP06 está escrito na abertura, mas não consta como prova obrigatória da entrega. A LEI-AKITA exige o CASO-DE-ORIGEM no PRONTO, como portão até o pouso. Correção mínima: incluir sua comprovação na virada. `CLAUDE.md:46-49`. [nao verificado]

### OBSERVACAO

1. **(1) Chave.** Restrição autorizada pelo próprio corte. O censo deve alcançar também os escritores de credenciais e as permissões nativas do Django Admin. `app/core/credenciais.py:185-207`, `app/core/views_usuarios.py:324-354`, `CLAUDE.md:26-28`.

2. **(2) TRAVA JUIZ-NOVO.** Setores, módulos e empréstimos podem ser dados de entrada de `tem_acao`, autoridade existente. Um segundo predicado independente de autorização na view, template, API ou serviço ultrapassaria a trava. Vale também para os novos direitos derivados de `gerir_usuarios`. `app/docs/JUIZES.md:56-57`, `CLAUDE.md:74-76`, `app/docs/LEIS-UI.md:23-25`.

3. A declaração da autoridade existente deve observar o rito de JUIZ ANTES DO SITIO, inclusive quando a função consta do mapa, mas falta no registro de juízes. Os juízes de alcance e de departamento continuam com suas perguntas próprias. `.claude/skills/paradas-e-avais/SKILL.md:40-44,62-63`, `app/colaboradores/mixins.py:193-258`, `app/chamados/utils.py:52-72`.

4. **(2), (5) e (6) LigacaoConta.** A pessoa de fora foi expressamente autorizada. Preservar as duas unicidades, o início no clique, o encerramento sem apagar e a atribuição dos atos pela pessoa ligada naquele instante. `app/docs/CORTES.md:1802-1803`, `app/colaboradores/models.py:670-690`, `app/core/atos_de_gestao.py:565-570`.

5. Trocar pessoa ou deixar vaga continua sujeito à recusa de tirar a conta de quem ainda tem postos. A pessoa de fora nunca ganha posto. Preservar a troca atômica e o escritor existente. `app/docs/CORTES.md:2235`, `app/colaboradores/services/estrutura.py:340-366,435-451`.

6. **(3) e (4) Catálogo.** Os 33 direitos cadastrados pelas migrations estão todos contemplados. Nenhum direito existente ficou ausente. `ver_escala` singular é a pergunta sem direito cadastrado. `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8-16`, `0035_catalogo_acoes_rbac_2.py:6-12`, `0036_acao_ver_relatorios.py:9`, `0037_acoes_folha_ferias_comunicados.py:6-10`, `0038_acoes_classe2_residuais.py:6-14`, `0055_acao_autorizar_he.py:21`, `0058_acao_gestao_campo.py:9`, `app/escala/views.py:24`.

7. Portas sem módulo explícito: carga semanal, citada no item (2) e ausente do (3), o hub Configurações e a listagem de usuários colaboradores. O contrato pode resolver pelo item (4). Auditoria já pede `ver_saude_sistema`. `app/core/views_config.py:37-39,475-485`, `app/core/services/carga_semanal.py:27`, `app/colaboradores/views.py:1713-1721`, `app/core/views.py:692-695`.

8. Revisão de batida exige Fazer Ponto **e** Fazer Escala. `tem_acao(user, *acoes)` hoje responde por qualquer uma das ações, portanto o contrato deve preservar a conjunção exigida pelo aval. `app/colaboradores/mixins.py:315-325`.

9. **Cortes das telas.** Registrar a mudança expressa do `gerir_usuarios` da Gestão de campo como emenda aos cortes anteriores. Conferir também a Resolver na virada, pois ela lê `ver_saude_sistema` e sua abertura a outros setores ficou reservada ao Ronald. `app/docs/CORTES.md:1801,2235,2087,2236`, `app/chamados/views_resolver.py:42`.

10. **(6) Tela.** O desenho textual cabe nas leis de UI, incluindo um juiz para tela e ação, botões condicionais, filtro cumulativo, feedback e gaveta da casa. Se tocar base ou JS compartilhado, permanece o smoke das duas cascas. `app/docs/LEIS-UI.md:23-93`, `.claude/skills/front-ui/SKILL.md:15-17`.

11. **(7), (8) e VEZ.** Campo conserva as 42 recusas, leitura exclusiva de escala, escolha individual e teto de duas voltas. Bases e demais leitores ficam registrados. `competencia_entregue` existe e responde por empresa, mês e ano, exigindo TXT vigente não invalidado. A virada exige as três respostas verdadeiras e o sim. A ordem proposta respeita as precedências da F4 e da janela do registro. `app/docs/CORTES.md:2397-2399,2434-2436,2851`, `app/folha/export.py:670-708`.

12. **ENTRADA-DE-OBRA e MENOS-E-MAIS.** (1) e (3) têm objeto de produto autorizado, com a insuficiência da matriz descrita no aval. (4) fica atendido pela dependência da fatia 1 e pelo reaproveitamento dos juízes. (5) tem tetos de 1/2/2 voltas para chave/miolo/tela, além das duas do Campo. A chave pode dispensar a espera pelo contrato do miolo, mantendo seu próprio dossiê. O rito anunciado é compatível com a mão única. `CLAUDE.md:179-184,260-281`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`, `.claude/skills/cura-e-selos/SKILL.md:38-54`.

### NAO VERIFICADO

- Contagens da sonda uac.py, composição das 27 contas, 69 leitores e permissões efetivas de produção [nao verificado].
- Entrega efetiva da competência 12/2026 nas três empresas [nao verificado].
- Desenho externo, estado posterior aos registros da cópia e eventuais cortes de 27/12 ausentes dela [nao verificado].

## 27/12 19:28 · sessao 86495c2e054e · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suíte; opus verificar | onde: app/colaboradores/mixins.py:332

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| D-1 | Recusa centralizada em `tem_acao`. `app/colaboradores/mixins.py:332` | R1, R2 |
| D-2 | Caminho de escrita recortada removido e escritores restaurados conforme x_5. `app/escala/escopo.py:18` | R1, R4 |
| D-3 | Recorte de leitura preservado. `app/escala/escopo.py:8` | R3 |
| D-4 | Recusas do termômetro preservadas. `app/escala/views.py:788,830` | `test_vizinhas_regua_e_proposta:360` |
| D-5 | Juiz do defeito recebe as folgas carregadas. `app/escala/models.py:1508`, `app/escala/views_plano_folgas.py:125` | R5 |
| D-6 | Preservação das operações dos quatro perfis amplos coberta por testes. `app/escala/tests/test_escopo_do_supervisor.py:289,378` | R4 |

## REDs e mutantes

Todos os testes estão em `app/escala/tests/test_escopo_do_supervisor.py`.

| RED | Motivo esperado da falha na BASE |
|---|---|
| R1 — linha 200 | A permissão individual permite entrar nas portas de edição, inclusive copiar uma escala visível. |
| R2 — linha 273 | `tem_acao` concede `editar_escalas` ao supervisor recortado. |
| R3 — linha 123 | O Plano apresenta `pode_editar=True`. |
| R4 — linha 289 | Teste de preservação. Deve passar também na BASE e reprovar o mutante que restringe os perfis amplos. | [nao verificado]
| R5 — linhas 401,479 | A consulta por vínculo 6x1 aumenta a contagem. O juiz também carece do parâmetro `folgas`. |

Execução e confirmação dos motivos dos REDs [nao verificado].

### M1 — Retirar a trava

`app/colaboradores/mixins.py:332`

Antes:

```python
    permitidas = alvo & user.get_all_permissions()
    if 'colaboradores.rbac_editar_escalas' in permitidas and recortado_por_posto(user):
        permitidas.remove('colaboradores.rbac_editar_escalas')
    return bool(permitidas)
```

Depois:

```python
    permitidas = alvo & user.get_all_permissions()
    return bool(permitidas)
```

Pega em R1, R2 e R3.

### M2 — Recusar também a outra ação

`app/colaboradores/mixins.py:334`

Antes:

```python
        permitidas.remove('colaboradores.rbac_editar_escalas')
```

Depois:

```python
        return False
```

Pega em R2, na ação composta.

### M3 — Recusar os perfis amplos

`app/colaboradores/mixins.py:333`

Antes:

```python
    if 'colaboradores.rbac_editar_escalas' in permitidas and recortado_por_posto(user):
```

Depois:

```python
    if 'colaboradores.rbac_editar_escalas' in permitidas and not recortado_por_posto(user):
```

Pega em R4.

### M4 — Retirar a alimentação das folgas

`app/escala/views_plano_folgas.py:125`

Antes:

```python
                       'sem_previsao': calculaveis == 0 or (te and ec.defeito_folga_nao_definida(dias[0], folgas=folgas)),
```

Depois:

```python
                       'sem_previsao': calculaveis == 0 or (te and ec.defeito_folga_nao_definida(dias[0])),
```

Pega em R5, na medição com cinco vínculos adicionais.

### M5 — Aceitar folga de outro mês

`app/escala/models.py:1518`

Antes:

```python
            return not any(d.year == data.year and d.month == data.month for d in folgas.get(self.pk, ()))
```

Depois:

```python
            return not bool(folgas.get(self.pk, ()))
```

Pega em R5, no caso com folga exclusivamente em novembro.

## Portas restauradas

Conferência textual contra os trechos fornecidos em x_5.

| Porta | Local | Igual ao x_5 |
|---|---|---|
| Copiar tipo | `app/escala/views.py:473` | Sim |
| Excluir tipo | `app/escala/views.py:488` | Sim |
| Remover pessoa | `app/escala/views.py:596` | Sim |
| Editar calendário | `app/escala/views.py:657` | Sim |
| Aplicar calendário | `app/escala/views.py:717` | Sim |
| Wizard GET | `app/escala/views_wizard.py:82` | Sim |
| Wizard salvar | `app/escala/views_wizard.py:122` | Sim |
| Wizard criar calendário | `app/escala/views_wizard.py:172` | Sim |
| Wizard prévia | `app/escala/views_wizard.py:244` | Sim |
| Toggle | `app/escala/views_plano_folgas.py:152` | Sim |
| Lote | `app/escala/views_plano_folgas.py:199` | Sim |

`_travar_correcao` foi restaurada literalmente, inclusive seus imports originais. `app/escala/views_plano_folgas.py:132`

## Testes retirados da BASE [nao verificado]

Linhas referentes à versão BASE de `app/escala/tests/test_escopo_do_supervisor.py`.

| Linha | Teste | Motivo | [nao verificado]
|---|---|---|
| 201 | `test_06_excluir_compartilhado_sem_contagens` | Recusa particular substituída pelo juiz central. |
| 220 | `test_07_toggle_recusa_previa_e_confirmacao` | R1 cobre ambas as fases. |
| 229 | `test_08_lote_misto_recusado_inteiro` | R1 cobre também o lote misto. |
| 244 | `test_celula_de_vinculo_invisivel_recusa_ambas_as_fases` | Escrita recortada eliminada. |
| 284 | `test_08_reconfere_depois_da_trava` | Reconferência eliminada. |
| 303 | `test_09_remove_fora_do_alcance` | Remoção recortada eliminada. |
| 318 | `test_10_aplicar_calendario_tipo_compartilhado` | Recusa centralizada. |
| 327 | `test_11_editar_calendario_compartilhado` | Recusa centralizada. |
| 337 | `test_12_wizard_compartilhado` | Recusa centralizada. |
| 486 | `test_compartilhados_reconferem_apos_travas` | Reconferência eliminada. |
| 566 | `test_recusa_tipo_e_calendario_sem_esperar_trava` | Travas do recorte eliminadas. |
| 583 | `test_editar_calendario_com_fk_da_troca_em_curso` | Escrita concorrente do supervisor eliminada. |

Dois testes mistos tiveram suas provas de leitura preservadas: [nao verificado]

- `test_05_calendarios_contagem`, linha 182 da BASE, agora linha 179.
- `test_tipo_exclusivo_e_portas_de_consulta_do_wizard`, linha 471 da BASE, preservado como `test_busca_de_tipos_respeita_recorte`, linha 494.

## Apetite

Contagem por `git diff --numstat`.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/colaboradores/mixins.py` | 4 | 1 |
| `app/escala/escopo.py` | 3 | 57 |
| `app/escala/models.py` | 5 | 2 |
| `app/escala/views.py` | 12 | 55 |
| `app/escala/views_plano_folgas.py` | 19 | 26 |
| `app/escala/views_wizard.py` | 11 | 37 |
| **Produção** | **54/55** | **178** |
| `app/escala/tests/test_escopo_do_supervisor.py` | **170/170** | **263** |

## Conferência pendente

Sintaxe dos sete arquivos conferida por AST. `git diff --check` sem ocorrências.

REDs executados, mutantes mortos, suíte, navegador, medição efetiva das consultas e igualdade dos resultados antes/depois [nao verificado]. Certificação reservada ao Code e ao opus. [nao verificado]

LEI-AKITA: origem=app/colaboradores/mixins.py:332 e app/escala/models.py:1508, testemunha=juízes existentes, RED=app/escala/tests/test_escopo_do_supervisor.py:200,273,401,479, quem-mais-le=portas da escala e consumidores de tem_acao e defeito_folga_nao_definida, juizes novos=0, padrao=Single Source of Truth.

## 27/12 19:28 · sessao c93f30a9eb2d · - · - · origem=Ronald (tmux)

A construção cabe no esquema atual quanto à emissão, confirmação, retenção e reconstrução. `app/chamados/models.py:5747-5812`.

A ressalva é a falha simultânea de todos os registros persistentes. Nesse cenário, a própria sessão pode recorrer à leitura viva e a reconstrução integral posterior restaura a igualdade. Garantir leitura viva imediata em outro processo exige um sinal compartilhado que tenha sobrevivido à falha. O contador existente é local ao processo, a auditoria pode falhar e a confirmação de publicação atual não identifica o ato que deixou de emitir aviso. `app/core/observ.py:52-84,94-110`, `app/core/auditoria.py:8-24`, `app/chamados/services/lista_resolver_lavrada.py:202-214`.

As ações diretas de `ponto/` oferecidas pela gaveta exigem atenção especial. A aprovação de ausência, o veredito individual e em lote, a inversão e retratação de batida, o desfazer e a permuta são atos efetivamente realizados dentro da Resolver. `app/chamados/services/resolver_caso.py:252-256`, `app/templates/chamados/partials/_resolver_pessoa.html:152-160`, `app/templates/colaboradores/partials/_calendario_grade.html:142,146`, `app/templates/ponto/partials/_troca_de_plantao.html:12,24`.

É possível implementar sua cobertura em `chamados/` mediante sinais síncronos circunscritos à requisição da Resolver e chamadas às portas atuais, preservando as fronteiras de transação. As provas de cada ramo e dos efeitos pós-commit são obrigatórias. `app/core/middleware.py:60-83`, `app/chamados/apps.py:9-11`, `app/ponto/registro_batida.py:354-395`, `app/ponto/services/ausencia.py:1156-1205`, `app/ponto/portas/celula.py:1726-1737,1380-1399,1459-1476`.

Não deve haver uma transação externa indiscriminada abrangendo toda a decisão de ponto: o lote possui fronteiras por dia e a troca possui gestão particular das fotos e callbacks pós-commit. `app/ponto/views.py:3580-3685`, `app/ponto/services/troca_de_plantao.py:107-158`.

Os detalhes, riscos, inventário de portas e propostas de RED foram encaminhados ao agente principal. Nenhum arquivo foi criado, alterado ou apagado.

## 27/12 19:27 · sessao 20873db559ba · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: achado | proximo: corrigir passo 2 e construir passo 3 de 4, volta 1 de 2 | onde: app/chamados/views.py:248

Os dois bloqueios de x_5 estão confirmados na cópia. Há um complemento necessário em A1: o detalhe GLPI também exclui as mensagens locais quando o titular é gestor. Corrigir somente o carimbo deixaria essas mensagens fora da conversa entregue. `app/chamados/views.py:249,291`

A identidade Git do commit está [nao verificado]. A leitura foi feita na cópia indicada, sem alterações ou execução de testes. [nao verificado]

## 1. Parte A — Correções do passo 2

### A1. Titular que também é gestor

**Como é hoje**

- A gaveta Arquivados consulta o universo da própria pessoa, inclusive quando ela é gestora. `app/chamados/views_arquivar.py:200-223`
- O detalhe local recebe o PK do chamado, exige ticket nulo, materializa as mensagens e renderiza a conversa. O carimbo ocorre depois da renderização. `app/chamados/views.py:387-396,576-582`
- O detalhe GLPI recebe o número do ticket, consulta o registro local correspondente e entrega o histórico remoto. Para gestores, descarta as mensagens locais. `app/chamados/views.py:257-302`
- O escritor do detalhe recebe os IDs materializados, mas a condição `not gestor` impede o carimbo das mensagens do próprio titular gestor. `app/chamados/views.py:248-253`

**Menor caminho**

- Fazer o carimbo depender de GET bem-sucedido, vínculo existente, chamado existente e pertencimento ao universo `chamados_do_colab`. Retirar o veto por perfil gestor. `app/chamados/views.py:248-253`, `app/chamados/services/janela_colab.py:49-53`
- No detalhe GLPI, entregar também as mensagens locais quando o gestor for titular de chamado desse universo. Conservar a consulta e os poderes administrativos existentes. `app/chamados/views.py:260-302`
- Usar o mesmo escritor `nota.marcar_lidas`, com os IDs materializados. Gestor alheio, gestor sem vínculo e chamado interno continuam sem carimbo do colaborador. `app/chamados/services/nota.py:132-139`

### A2. Abertura com ticket GLPI

**Como é hoje**

O POST cria o chamado local. Quando o GLPI responde com sucesso, `apontar_ticket_glpi` grava o número no banco e no objeto retornado. A abertura redireciona pelo PK local, mas esse detalhe exige `ticket_id_glpi__isnull=True`. Resultado pela consulta existente: 404. `app/chamados/services/abertura.py:112-122`, `app/chamados/services/vinculos.py:105-119`, `app/chamados/views.py:220,396`

**Menor caminho**

A escolha correta já está em `app/templates/chamados/partials/_meus_arquivados.html:29`:

- Com ticket, `chamados:detalhe`, passando `ticket_id_glpi`.
- Sem ticket, `chamados:detalhe_local`, passando `pk`.

Extrair essa escolha para uma função compartilhada em `app/chamados/utils.py`, com exposição fina pelo mecanismo de tags existente. Usá-la na abertura, na gaveta do titular e na busca de Arquivados administrativa, que sofre do mesmo destino local fixo. Preservar `next_para` e o envelope de volta. `app/chamados/views.py:220`, `app/chamados/templatetags/chamados_tags.py:17-22`, `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/core/templatetags/nav_extras.py:91-106`

## 2. Parte B — As portas do passo 3

| Porta | Como é hoje | Cura |
|---|---|---|
| GET `/api/chamados/v2/` | Titular autenticado, sem ID de chamado recebido. Entrega cartões da janela com seus followups, mas carimba todas as notas DP/RH do universo acessível antes de serializar. | Recolher os PKs das mensagens efetivamente serializadas e carimbar esse conjunto após materializar a resposta. `app/api/views.py:960-981,1004-1032,1114-1176` |
| `/chamados/local/<chamado_id>/lido/` | Titular autenticado, PK local na URL. Aceita GET e POST. Carimba todas as notas DP/RH daquele chamado e devolve `status: ok`. | Exigir POST com IDs das mensagens apresentadas. Conservar a guarda do chamado e intersectar com os IDs recebidos. GET devolve 405. `app/chamados/urls.py:53`, `app/chamados/views.py:1238-1247` |
| `/chamados/marcar-lidos/` | Recebe `ids` de chamados em POST. Carimba todas as notas DP/RH dos chamados autorizados e devolve `n`, quantidade de notas alteradas. | Receber `followup_ids`, IDs de mensagens, e fazer um único UPDATE no universo autorizado. `app/chamados/views.py:1250-1263` |
| Meu Atendimento | O servidor entrega as mensagens no HTML. O navegador recolhe IDs de chamados da aba e grava `chamLidos` antes de confirmar o POST. | Publicar os IDs das mensagens nas caixas já apresentadas, enviar os da aba aberta e confirmar após sucesso. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/templates/chamados/meu_atendimento.html:156-188` |

### A fotografia já existe

- O GET nativo já carrega os followups em lote. A ordenação padrão do modelo é `criado_em`. Aproveitar essa carga para serializar e recolher os IDs na mesma passagem. `app/api/views.py:1007,1116-1127`, `app/chamados/models.py:1923-1926`
- O cartão web já apresenta integralmente as mensagens DP/RH não lidas fora da conversa recolhida. Acrescentar `data-followup-id` nessa própria caixa dispensa consulta adicional. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/services/fio.py:587-596`
- O escritor existente aceita `pk__in`, restringe a atualização aos carimbos nulos e devolve a quantidade alterada. Nenhum escritor novo é necessário. `app/chamados/services/nota.py:132-139`

A chave `ids` anteriormente identificava chamados. Usar `followup_ids` evita interpretar um PK antigo de chamado como PK de mensagem. Requisição sem fotografia explícita não carimba nada. `app/chamados/views.py:1256-1262`

O predicado humano definitivo e o número global pós-carimbo pertencem ao passo 4. Nesta passada, preservar a autoria, serializar a novidade da fotografia anterior ao carimbo e manter legível o histórico apresentado. `app/chamados/models.py:1897-1903`, `app/api/views.py:1119-1127`, `app/docs/CORTES.md:2279`

### Android 34, iPhone, Android 35 e PWA

| Cliente | Caminho comprovado pelo servidor |
|---|---|
| Android 34 | Consome chaves antigas de `/api/me/`. Possui a porta antiga de justificativa. `app/docs/CORTES.md:1906-1913` |
| iPhone | Consome chaves antigas de `/api/me/`. `app/docs/CORTES.md:1906-1913` |
| Android 35 | `painel` → Chamados → Meu Atendimento → Arquivados. `app/api/painel_do_app.py:49-50`, `app/templates/chamados/meu_atendimento.html:45` |
| PWA | Ícone Chamados → Meu Atendimento → Arquivados. `app/templates/core/dashboard_colaborador_v2.html:80-83`, `app/templates/chamados/meu_atendimento.html:45` |

- Os dois kernels de `/api/me/` consomem a mesma projeção. `app/api/views.py:323-327,368-383`, `app/api/views_core.py:309-313,354-367`
- Existe a ponte autenticada `POST /api/webview/token/` com `next=/chamados/meu-atendimento/`, seguida de `/webview/entrar/`. `app/api/views.py:2997-3023`, `app/core/views.py:1241-1276`
- Qual porta de Chamados o Android 34 e o iPhone efetivamente chamam, e se possuem botão utilizável até Arquivados, estão [nao verificado]. O código dos aplicativos é externo. `app/docs/CORTES.md:1812`
- Quem não atualizar e utilizar o GET v2 receberá a correção pelo servidor, com a mesma estrutura JSON. Quem utilizar a página web receberá o JavaScript atualizado. `app/api/views.py:1173-1176`, `app/chamados/views.py:749-750`
- A supressão do número nos clientes legados sem percurso comprovado, preservando o badge de perguntas, fica no passo 4, conforme x_1 e x_3. `app/docs/CORTES.md:1906-1913,2279`

## 3. A corrida

Considere a mensagem M1 entregue na fotografia e M2 inserida depois dessa fotografia.

| Porta | Resultado exigido |
|---|---|
| Detalhe local | M1 carimbada após renderização 200. M2 permanece com carimbo nulo, inclusive para titular gestor. `app/chamados/views.py:248-253,579-582` |
| Detalhe GLPI | M1 local apresentada e carimbada. M2 permanece nula. O histórico remoto não fornece IDs ao escritor local. `app/chamados/views.py:291-302` |
| GET nativo | M1 consta do JSON e recebe carimbo. M2, ausente da fotografia, permanece nula. Os campos `novo` e `nao_lidos` descrevem a resposta materializada. `app/api/views.py:1114-1176` |
| Unitária | POST confirma o ID de M1 no chamado autorizado. M2 não está na lista recebida. `app/chamados/views.py:1239-1247` |
| Lote e navegador | POST confirma os IDs presentes no HTML da aba aberta. M2 chegará em outra fotografia e terá outro ID. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/views.py:1250-1263` |

Em todas as portas, o `pk__in` limita a escrita à fotografia e a condição de carimbo nulo preserva a idempotência. `app/chamados/services/nota.py:132-139`

## 4. Pedido integral do construtor

PAPEL: construir  
OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, passo 3 de 4, volta 1 de 2  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

APETITE: uma passada, primeiro A e depois B, com RED próprio para cada parte. Tetos propostos, contando entradas e saídas somadas.

| Parte | Produção | Testes | [nao verificado]
|---|---:|---:|
| A — Correções do passo 2 | 45 | 110 |
| B — Passo 3 | 160 | 270 |
| Total | 205 | 380 |

Cabimento efetivo [nao verificado]. O teto de B conserva o proposto em x_3. A obra inteira conserva o limite de duas voltas. `app/docs/CORTES.md:2279`, `CLAUDE.md:277-280`

CASO-DE-ORIGEM: titular gestor abre chamado próprio pela gaveta → mensagem entregue fica lida, abertura bem-sucedida no GLPI → detalhe correspondente 200, GET do app com uma mensagem entregue e outra fora da janela → somente a entregue fica lida, segunda mensagem no mesmo chamado → nova confirmação pela lista. `app/chamados/views.py:220,249,291`, `app/api/views.py:1032`, `app/templates/chamados/meu_atendimento.html:164-177`

**ARQUIVOS — A**

Produção:

- `app/chamados/views.py:220,248-302`
- `app/chamados/utils.py:32`
- `app/chamados/templatetags/chamados_tags.py:17-22`
- `app/templates/chamados/partials/_meus_arquivados.html:29`
- `app/templates/chamados/partials/_busca_arquivados.html:43`

Testes: [nao verificado]

- `app/chamados/tests/test_chamado_interno_colab.py:282-484`
- `app/chamados/tests/test_abrir_chamado_caracterizacao.py:106-130`
- `app/core/tests/test_selo_volta_ao_contexto.py:504-547`

**ARQUIVOS — B**

Produção:

- `app/api/views.py:1004-1176`
- `app/chamados/views.py:1238-1263`
- `app/templates/chamados/meu_atendimento.html:156-188`
- `app/templates/chamados/partials/_card_atendimento.html:61-66`

Testes: [nao verificado]

- `app/chamados/tests/test_chamado_interno_fatia2.py:130-182`
- `app/chamados/tests/test_views.py:209-214`
- `app/core/tests/test_tela_do_colab_navegador_chromium.py:21-90`
- `app/folha/tests/test_os6_botao_do_dia_c6.py:302-326`, somente a fixture do serializador, se necessário.

leitores:

- A. Gavetas do titular e administrativa, detalhe local e detalhe GLPI. `app/chamados/views_arquivar.py:168-223`, `app/chamados/views.py:257-302,387-396`
- B. GET nativo, lista web e suas duas abas, com mensagens materializadas pelas cargas existentes. `app/api/views.py:1004-1018,1114-1176`, `app/chamados/views.py:670-738`
- C. Projeção compartilhada pelos dois kernels, reservada para o passo 4. `app/chamados/services/pergunta_no_app.py:131-162`

escritores:

- E1. Carimbo dos detalhes local e GLPI. `app/chamados/views.py:248-253`
- E2. Carimbo do GET nativo. `app/api/views.py:1031-1032`
- E3. Carimbo unitário e em lote. `app/chamados/views.py:1239-1263`
- E4. Escritor canônico único de leitura, `nota.marcar_lidas`. `app/chamados/services/nota.py:132-139`
- E5. Vínculo do ticket no objeto local, já entregue pelo serviço de abertura. `app/chamados/services/vinculos.py:105-119`

decisoes:

- A1. Autorizar carimbo pela titularidade no universo existente, com GET, resposta 200, vínculo e chamado existentes, IDs entregues e autor DP/RH. Incluir a entrega de notas locais no GLPI do titular gestor. `app/chamados/views.py:248-302`
- A2. Extrair a escolha correta de rota existente e compartilhá-la entre abertura e ambas as gavetas. Conservar `resposta_acao` e `next_para`. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:220`, `app/core/templatetags/nav_extras.py:91-106`
- B1. No GET nativo, eliminar o carimbo global anterior à serialização. Recolher os PKs locais dos followups DP/RH incluídos na resposta e chamar o escritor em lote, depois de montar o payload. Conservar a estrutura JSON. `app/api/views.py:1031-1032,1114-1176`
- B2. Na unitária, exigir POST, manter o PK do chamado na URL e receber `followup_ids`. Restringir aos IDs, ao chamado autorizado e ao autor DP/RH. `app/chamados/views.py:1238-1247`
- B3. No lote, exigir POST e aceitar `followup_ids` separados por vírgula ou repetidos. Usar a mesma interpretação da unitária. IDs vazios ou antigos IDs de chamados produzem zero carimbos. Manter `n` como quantidade de notas efetivamente alteradas. `app/chamados/views.py:1250-1263`
- B4. Acrescentar o ID às caixas de mensagens novas já entregues pelo servidor. `app/templates/chamados/partials/_card_atendimento.html:61-66`
- B5. Retirar `chamLidos`. Após tornar a aba visível, enviar os IDs das mensagens nela apresentadas. Confirmar somente com HTTP bem-sucedido e JSON `status: ok`. Falha conserva os IDs disponíveis para repetição. `app/templates/chamados/meu_atendimento.html:156-188`
- B6. Preservar a compatibilidade com Safari antigo, a restauração de aba, posição e abertura por URL. `app/templates/chamados/meu_atendimento.html:171-173,190-224`
- B7. Reutilizar a carga de mensagens existente e um UPDATE por lote. Preservar os limites de consultas. `app/api/views.py:1007`, `app/chamados/services/fio.py:587-596`, `app/chamados/services/nota.py:132-139`

### RED — A, antes de B

| RED | Valor esperado pela regra | Defeito a plantar |
|---|---|---|
| A-R1 | Titular gestor abre pelo link da própria gaveta, local e GLPI, recebe M1 humana no HTML e seu carimbo passa a preenchido. | Restaurar `not gestor` no escritor e, em mutante independente, `[] if gestor` na carga GLPI. `app/chamados/views.py:249,291` |
| A-R2 | Gestor alheio, gestor sem vínculo, seis internos, POST isolado e falha de renderização conservam carimbo nulo. | Retirar a guarda do universo, do GET ou da resposta bem-sucedida. `app/chamados/views.py:248-253` |
| A-R3 | Nos dois detalhes, inclusive titular gestor, M1 carimbada e M2 inserida imediatamente antes do escritor permanece nula. | Retirar `pk__in` da chamada do escritor. `app/chamados/tests/test_chamado_interno_colab.py:398-417` |
| A-R4 | POST de abertura GLPI bem-sucedido, seguido até o destino, retorna 200 com a conversa correta, inclusive colisão de ticket com PK local. GLPI indisponível abre detalhe local 200. | Restaurar `reverse('chamados:detalhe_local', args=[local.pk])` como destino fixo. `app/chamados/views.py:220` |
| A-R5 | Arquivados administrativo abre local ou ticket correspondente, preservando a origem de Voltar. | Restaurar o link fixo para detalhe local. `app/templates/chamados/partials/_busca_arquivados.html:43` |

### RED — B

| RED | Valor esperado pela regra | Defeito a plantar |
|---|---|---|
| B-R1 | GET nativo entrega M1, `novo=True`, carimba M1. Antigo, arquivado, encerrado ausente, interno e outro titular permanecem nulos. | Restaurar carimbo global anterior à serialização. `app/api/views.py:1032,1114-1127` |
| B-R2 | M2 inserida depois da fotografia do GET permanece nula. Falha na montagem da resposta deixa os carimbos intactos. | Carimbar pelo chamado inteiro ou antes de materializar a resposta. `app/api/views.py:1032,1173-1176` |
| B-R3 | Unitária GET 405, sem escrita. POST confirma somente M1 autorizada. M2 concorrente, outro chamado, interno e autor não DP ficam sem carimbo novo. | Restaurar aceitação do GET ou retirar `pk__in`. `app/chamados/views.py:1238-1247` |
| B-R4 | Lote com três mensagens DP/RH novas autorizadas retorna `n=3`. Repetição retorna `n=0`. IDs externos, internos, notas de outros autores e carimbos antigos são preservados. | Retirar a guarda do titular, o filtro pelos IDs ou a condição de carimbo nulo. `app/chamados/views.py:1250-1263`, `app/chamados/services/nota.py:138-139` |
| B-R5 | POST sem fotografia ou com o campo antigo `ids` carimba zero mensagens, inclusive quando IDs de chamados e followups coincidem. | Reinterpretar a chave antiga ou voltar ao carimbo do chamado inteiro. `app/chamados/views.py:1256-1262` |
| B-R6 | Navegador abre chamado, confirma M1 e recebe M2 no mesmo chamado após recarga. M2 produz novo POST. Erro HTTP ou falha de transporte permite tentar novamente. Somente os IDs da aba aberta são enviados. | Restaurar `chamLidos`, confirmar antes do sucesso ou coletar IDs das duas abas. `app/templates/chamados/meu_atendimento.html:156-188` |

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, escrita direta de `FollowupChamado`, segundo universo de titularidade, segundo juiz de rota, alteração da janela, reescrita histórica, desfazer carimbos antigos, alteração do predicado de contagem ou apresentação do número nesta passada, alterar poderes administrativos, Avisos, push, motor, ponto/ ou folha/. Import novo dentro de função, afrouxar ou pular teste, executar suíte ou navegador pelo construtor, criar `__pycache__`, usar `py_compile` ou commitar. `app/docs/CORTES.md:2274-2281`, `CLAUDE.md:11-32`, `.claude/skills/codex-e-agentes/SKILL.md:17-31`

ENTREGA: `r.md` com RESUMO na primeira linha, decisões e REDs de A separados dos de B, referências arquivo:linha, motivo esperado da queda na BASE, trecho literal antes/depois de cada mutante, teste que o mata, entradas e saídas de produção e testes contabilizadas separadamente para A e B. Sessão executa RED-CERTO, mutantes, volta intermediária e verificador. Suíte inteira e opus final com APROVA-DIFF antes do pouso integrado. Bloqueio na segunda volta retorna ao Ronald. `CLAUDE.md:150-177`, `app/docs/CORTES.md:2279-2281`, `.claude/skills/codex-e-agentes/SKILL.md:22-31`

LEI-AKITA: origem=app/chamados/views.py:248, app/api/views.py:1032, app/templates/chamados/meu_atendimento.html:164, testemunha=FollowupChamado e chamados_do_colab, RED=A-R1–A-R5 e B-R1–B-R6, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth e Single Writer Principle. `app/docs/GLOSSARIO.md:11-12`

## 5. Testes vizinhos [nao verificado]

### Expectativas que mudam de propósito

| Teste | Mudança autorizada | [nao verificado]
|---|---|
| `app/chamados/tests/test_chamado_interno_colab.py:437-484` | Atualmente espera carimbo nulo para gestor titular. Passa a exigir carimbo próprio, preservando gestor alheio. Aval: “abrir a conversa marca como lida”. `app/docs/CORTES.md:2279` |
| `app/chamados/tests/test_chamado_interno_fatia2.py:149-167` | Unitária e lote passam a confirmar IDs de mensagens. Conservam 404 dos internos, idempotência e carimbos antigos. Aval: “mensagem nova em chamado ja visto na lista tambem marca”. `app/docs/CORTES.md:2279` |
| `app/chamados/tests/test_chamado_interno_fatia2.py:169-182` | Atualmente exige carimbar antigos e arquivados ausentes do GET. Inverter essa expectativa. Aval: “o carimbo do GET do app valer so para o que ele entregou”. `app/docs/CORTES.md:2279` |
| `app/chamados/tests/test_views.py:209-214` | GET deixa de devolver sucesso de leitura e passa a 405. POST confirma fotografia explícita, conforme contrato x_1, seção 4. |

### Selos de fonte, linhas e dublês

- `app/chamados/tests/test_c2_endpoints_janela.py:51-84` lê a fonte e exige `so_janela=True`, o juiz único no GET e ausência do antigo limite de 30 itens.
- `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:245-260` exige exatamente dois inclusores do cartão, nas linhas **131 e 148** de Meu Atendimento. Alterar o JavaScript depois dessas linhas conserva o selo.
- `app/chamados/tests/test_e4b_c12_selo.py:121-155`, `app/chamados/tests/e4b_c12_ast.py:18-29` e `app/chamados/tests/e4b_c12_verificar.py:144-163` selam identidades de escritores e linhas nominais. Nenhum ajuste previsto nos modelos.
- `app/core/tests/test_selo_volta_ao_contexto.py:510-547` usa chamados como dicts e substitui `

[truncado em 20000 de 24361 caracteres]

## 27/12 19:26 · sessao 9d70de6578a4 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar a conferencia e abrir a volta | onde: app/docs/CORTES.md:2824-2826

**DIVERGENCIA**

Nenhuma regra viva contrariada sem autorização expressa identificada. CLAUDE.md:208-242.

**OBSERVACAO**

1. «Opcao (a)»: responde diretamente ao PAREI ! das 19:20 e autoriza a cura de B7, regressão bloqueante pelo PRINCIPIO. x_4_pergunta_do_topo.txt:1; CLAUDE.md:166-171.
2. «Mais uma volta»: emenda suficientemente tanto as duas voltas originais quanto «a ultima» do corte anterior. Nenhuma emenda adicional necessária. app/docs/CORTES.md:2639,2824.
3. «So para essa linha e o teste dela»: preserva o escopo literal e o comportamento previsto para a troca de dia. CLAUDE.md:31-32; app/docs/CORTES.md:2631,2636.
4. «Os tetos [...] continuam»: registrar a soma das voltas 3, 4 e 5, contando somente entradas. Produto 17/40, teste previsto até 100/160. Excesso exclusivamente de teste vira registro no RELATO. app/docs/CORTES.md:2824-2826; x_4_pergunta_do_topo.txt:1.
5. «Bloqueio na leitura volta a mim»: o corte anterior já determina expressamente «sem LACO». A resposta ao `!` tem autoridade nos seus limites, inclusive para renovar o teto de voltas. CLAUDE.md:212-242,277-281; app/docs/CORTES.md:2826.
6. «Com pista e leitura»: cabe o rito proposto, com RED evidenciado primeiro, código certo e vizinhos verdes, contratos e defeitos plantados na cadeia que abre a leitura final. CLAUDE.md:22-23,150-154; app/docs/CORTES.md:900,2826.
7. Pouso: permanece exigida a leitura final por opus do corte original, após a inteira verde, além da bateria de host e da certificação da árvore que pousa. app/docs/CORTES.md:2638; .claude/skills/cura-e-selos/SKILL.md:50-57; .claude/skills/raias-e-pouso/SKILL.md:41-49.
8. «Segue a fila; PAREI so em lei ou !»: conforme a autonomia vigente. Marcar a parada RESPONDIDA, respeitar a precedência e guardar a cópia em caso de bloqueio. CLAUDE.md:191-202; app/docs/CORTES.md:2826-2829; .claude/skills/raias-e-pouso/SKILL.md:75.

**NAO VERIFICADO**

- Registro do novo aval de 19:22 nos documentos da cópia [nao verificado].
- A cópia disponível apresenta `relerHistorico` na linha 495, diferente da versão descrita no laudo. Confirmação independente de B7, do hash fd04bd56e, dos diffs acumulados, das provas de pista e do fechamento da janela [nao verificado]. app/templates/core/partials/_supervisores_script.html:495-503.

## 27/12 19:24 · sessao 7409bcd1d9dc · - · - · origem=Ronald (tmux)

**A7 — Relógio.** Usar `4,14,24,34,44,54 * * * *`, fase que evita a largada simultânea dos crons de minuto zero. Entrada contínua global, `--apply`, log próprio, sem dependência, papel `lavra`. Retirar de `FORA_DE_PIPELINE`, declarar inicialmente 90 s e atualizar `CRONS.md` no mesmo commit do opus. `app/config/crons.py:29-39,131-168,426-429,845-848,2414`; `app/docs/CRONS.md:7-10,24`.

A grade não compara cron contínuo com minutagem múltipla. Os orçamentos vigentes dos contínuos somam 3,379 processos-equivalentes de duração de parede. A reconstrução acrescenta 0,083 pela medida de 49,522 s fornecida, ou 0,15 pelo orçamento de 90 s. Isso não mede CPU. A folga real da VM, especialmente no pico, permanece [nao verificado]. `app/config/orcamento_cron.py:67-82`; `app/config/crons_duracao.json:4,15,18,25,30-31,37,45-47,61-62,71-76,107-110`; `app/config/crons.py:414-450,799-800`.

O comando roda em `saas_core`, disputando os quatro vCPU de produção com UI e banco. `app/config/crons.py:21,2039-2056`; `app/docs/INFRA.md:4-17,34-48`. Não há impedimento de grade que exija pular madrugada. Medir latência e concorrência antes de afirmar capacidade efetiva [nao verificado].

Compartilhar os campos da comparação existente, mapear a chave para a linha anterior, preservar PK e carimbo de linhas invariantes, atualizar diferenças semânticas ou versão/carimbo inválidos, inserir faltantes e excluir excedentes. Renovar sempre o controle integral. `app/chamados/services/lista_resolver_lavrada.py:126-215`.

Ocupação deve retornar RC 0 com JSON `OCUPADO`. Hoje o comando levanta `CommandError`. `app/chamados/management/commands/reconstruir_lista_resolver.py:24-29`. O envelope considera RC 0 e 2 corridas concluídas, podendo inclusive fechar uma pauta anterior. As três voltas do aval devem ser aferidas por JSON `APLICADO`. `bin/cron_run.sh:19-34`; `app/core/services/crons_quebrados.py:76-83`.

**A9 — Diagnóstico.** A divergência entre tipo do marco cobrado e tipo da ata é constatada e registrada mediante uma exceção sintética, distinta de uma exceção real ao carregar a ata. `app/chamados/services/materializacao.py:540-605`. O marco cobrado prevalece, mas a divergência pode impedir derivação do slot de um intervalo vinculado. `app/chamados/services/materializacao.py:742-769`; `app/docs/BACKLOG.md:814-815`.

O material fornecido representa 54.288 registros/dia se repetido 144 vezes. A classe está registrada desde pelo menos 05/10, e a tela Resolver já a disparava em 25/12. `app/docs/BACKLOG.md:1682,1763,1155,1027,3378`. Quantas perguntas efetivamente apresentam resultado incorreto entre as 377 está [nao verificado].

O menor ajuste proposto é agregar exclusivamente a divergência sintética na execução dedicada da reconstrução, conservando o contador de `registrar_engolido`, identificadores técnicos das divergências e distinção por motivo e direção. Publicar contagens agregadas, omitir horários declarados ou respostas, conservar todos os registros de exceções reais e o comportamento dos demais consumidores. `app/core/observ.py:44-84`; `app/chamados/services/materializacao.py:576-605`; `app/docs/BACKLOG.md:3378`.

Os leitores do juiz permanecem íntegros. A sentinela exige a divergência junto do resultado `PLANTIO_SEM_TS`; a mudança de observabilidade não pode alterar esse resultado. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:182-207`. O contador de engolidos também é lido em `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:198,259` e selos de `app/ponto/tests/test_selo_engolir_conta.py:46-85`.

Leitura concluída sem escritas. As provas de desempenho, concorrência e produção ainda estão [nao verificado].

## 27/12 19:24 · sessao eb6a420e7c2e · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: despachar B1d com a data de início explícita e resolver seu cadastro antes do B1e | onde: app/colaboradores/models.py:40

A cópia já oferece a guarda mensal do B1b e a montagem individual do B1c. O achado é que ainda falta o campo de início da rescisão no cadastro da empresa. É possível construir e provar o veredito sem alterar `app/colaboradores/`, recebendo essa data explicitamente. A integração com o cadastro será uma dependência da emissão. `app/folha/models.py:233-289`, `app/folha/services/rescisao_txt.py:44-125`, `app/colaboradores/models.py:40-175`.

O HEAD declarado foi usado como referência. A cópia não contém `.git`, portanto a identidade do commit por Git está [nao verificado]. [nao verificado]

## 1. A pergunta e quem já responde

| Pergunta | Autoridade existente | O que falta no B1d |
|---|---|---|
| Saiu no mensal vigente? | K6, `competencia_entregue`, com `registro=True`. `app/folha/export.py:670-708` | Cruzar a entrega vigente com `ExportacaoDominioParticipante`, pelo PK da pessoa. |
| Mensal antigo sem lista? | `lista_participantes_em`. `app/folha/models.py:134-142,233-245` | Distinguir lista desconhecida de lista completa sem aquela pessoa. |
| Saiu somente em mensal substituído? | `anotar_vigencia`, `so_vigentes`. `app/folha/models.py:293-330` | Ler a participação nas versões antigas e devolver nome, data e exigência de confirmação e motivo. |
| Mensal invalidado sem sucessor? | A mesma eleição de vigência. O último invalidado deixa a competência sem vigente. `app/folha/export.py:670-708` | Reconhecer a participação histórica sem ressuscitar versão anterior. |
| Marca de paga fora? | `CompetenciaPagaForaDoSistema`. `app/folha/models.py:78-103` | Ler a marca ativa diretamente. K10 prioriza a fonte TXT e, sozinho, não revela a coexistência da marca. `app/folha/services/competencia_paga.py:23-63` |
| Mudou de empresa? | `HistoricoVinculo`, com o marcador de mudança de CNPJ gravado na transferência. `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652` | Consultar a transferência formal na competência. Transferência entre postos da mesma empresa também usa o motivo `transferencia`. `app/colaboradores/tests/test_colab_views_s109.py:152-188` |
| Data de início? | Cadastro da empresa, por determinação de x_1 e L-006. `app/docs/LEIS.md:64` | O campo ainda precisa existir. `app/colaboradores/models.py:40-175` |
| Competência anterior? | K5, `janela_anterior`, e H12, `sai_pela_rescisao`. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006` | Aplicar a mesma leitura individual e devolver o destino mensal quando cabível. |
| Tem rescisão anterior própria? | `ExportacaoRescisaoParticipante`, por colaborador e data de demissão, com `substituido_por` nulo. `app/folha/models.py:261-289` | Encontrar o episódio vigente e distinguir primeira geração, segunda via e correção. |

A composição dessas respostas é o objeto do B1d. K2 continua classificando o mensal, K4 responde à tranca, K6 à entrega vigente, K9 ao fechamento para a célula e K10 ao pagamento registrado. Nenhum registro novo em `core/juizes.py` é necessário. `app/core/juizes.py:339-367`, `CLAUDE.md:74-76`.

## 2. O momento

O veredito deve devolver separadamente o momento, a possibilidade de gerar e os motivos. Uma prévia temporalmente final ainda pode estar impedida pelas demais condições de x_1. O B1c já devolve linhas, recusas, avisos, data final aplicada e exclusões. `app/folha/services/rescisao_txt.py:44-70,107-125`.

| Situação | Momento pela regra de x_1 e x_3 |
|---|---|
| Saída agendada ou somente data registrada | Parcial. `esta_desligado` lê o estado efetivado. `app/colaboradores/services/desligamento.py:27-49` |
| Hoje é a data da saída | Parcial, até ontem. `app/relatorios/cartao_pela_celula.py:37-39` |
| Saída passada, célula existente com `julgada_em` nulo | Parcial, até a véspera da saída. `app/escala/models.py:2018-2023` |
| Saída passada com batida e sem linha diária lavrada | Parcial, até a véspera. `app/ponto/services/dia_pago.py:917-940` |
| Saída passada em folga julgada | Final quanto ao momento. `app/escala/models.py:2023` |
| Saída passada com falta julgada | Final quanto ao momento. As recusas de cobertura do B1c continuam valendo. `app/folha/services/rescisao_txt.py:89-109` |
| Saída passada, sem célula e sem batida | Final, com o dia informativo. `app/folha/export.py:1488-1500`, ponto da emenda P-5. |
| Turno da saída ainda em curso | Parcial. O recuo aplicado pela montagem continua valendo. `app/folha/services/rescisao_txt.py:71-87` |
| Rescisão vigente do mesmo desligamento | Já gerada, pelo arquivo guardado. `app/folha/models.py:261-289` |

Leituras necessárias:

- `celulas_do_periodo([pk], saída, saída)` fornece a célula. O carimbo `julgada_em` responde se foi julgada. `app/escala/alimentacao.py:54-80`.
- D4, `status_do_dia_lavrado`, também considera relógio, natureza do dia e andamento. P-4 pede especificamente o carimbo de julgamento. `app/ponto/status_dia.py:201-221`.
- A existência de batida pertence ao dia da jornada. O mapa de `CargaDaJanela.dia_das_batidas(ate=agora)` também contempla marcas sem turno reclamante, evitando esquecer uma batida isolada. `app/ponto/turnos.py:3041-3069,3119-3127,3406-3409`.
- A conta é a linha diária da versão motor devolvida por `linhas_do_periodo`. `app/ponto/services/dia_pago.py:917-940`.
- O instante obrigatório vem da borda. `_hoje(agora)` usa a data civil local, com `America/Sao_Paulo` configurado. `app/chamados/veredito_lavrado.py:95-104`, `app/config/settings/base.py:93-96`.

O B1d deve chamar `montar_rescisao_txt` uma vez por prévia, com a data final determinada. Se o próprio montador recuar por turno em curso, o veredito respeita a data efetivamente aplicada. `app/folha/services/rescisao_txt.py:44-58,71-87`.

## 3. A trava

A ordem existente comporta a trava transversal, sem criar outro mecanismo de bloqueio. `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313`.

1. Dentro do `atomic` do futuro escritor, enumerar as empresas do grupo, inclusive inativas.
2. Adquirir `travar_entrega(empresa_id)` por PK crescente para todas elas.
3. Adquirir a linha da pessoa por `PerguntaDisputa.trava_na_ordem(colaborador_id)`.
4. Reler a pessoa, o cadastro, os mensais, suas listas, marcas, histórico, episódio, momento e montagem.
5. Manter as travas até o fim da futura gravação do B1e.

A aquisição ordenada de empresas tem precedente em `app/ponto/services/fechamento.py:794-800`. A ordem estipula todas as empresas antes do primeiro colaborador. `app/folha/export.py:632-667`.

Os escritores que precisam disputar essas mesmas linhas são:

- Mensal da tela. `app/folha/views.py:214-218`.
- Mensal do comando. `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136`.
- Marcar e desfazer paga fora. `app/folha/services/competencia_paga.py:93-137`.
- Edição cadastral e transferência formal, pela trava do colaborador em `salvar_inteiro`. `app/colaboradores/services/colaborador.py:72-90,152-162`, `app/colaboradores/views.py:1553-1584,1632-1652`.

Travar apenas a empresa atual deixaria descoberta uma emissão mensal concorrente em outra empresa. As linhas de participantes podem ainda nem existir, motivo pelo qual a trava de entrega é necessária. `app/folha/models.py:248-258`, `app/folha/export.py:601-621`.

Se o conjunto de empresas mudar durante a aquisição, recusar ou recomeçar a transação inteira. Há precedente para recusar uma empresa descoberta depois de adquirir o colaborador. `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.

A criação de empresa não usa uma trava global de catálogo. Garantias sobre escritores externos às portas examinadas estão [nao verificado]. `app/colaboradores/services/estrutura.py:17-26`.

A leitura da tela chama somente o veredito de leitura. O B1d prepara a entrada travada para o B1e, que será dono da transação completa.

## 4. A saída sem célula — P-5

O silêncio atual tem **duas causas**:

- A data sem célula e sem vínculo é descartada antes de examinar se é a saída. `app/folha/export.py:1488-1489`.
- A condição `not _dia_dem` exclui o dia da demissão do ramo sem célula. `app/folha/export.py:1490-1493`.

A alteração deve acontecer no produtor `_dias_sem_decisao`, usando seu próprio `_retem` para publicar `sem_celula` na saída passada de pessoa efetivamente desligada, inclusive quando não há vínculo naquele dia. O retentor dos ativos e agendados conserva sua regra. `app/folha/export.py:1396-1404,1472-1503`.

Convém importar o módulo `desligamento` no escopo do módulo e preservar os imports existentes dos dois embrulhos. Isso conserva os mocks e a guarda AST das portas. `app/folha/tests/test_lei_desligado_nao_trava.py:202-227`.

A isenção atual da auditoria permanece aplicável aos demais dias. Na saída sem célula e sem batida, o veredito informa a ausência de ato a lavrar, inclusive para o isento. A guarda existente do informativo do isento encontra-se em `app/folha/export.py:1413-1419`.

**Censo dos leitores de `informativo_rescisao`:**

- Raio-X individual, `o_que_segura`. `app/folha/fora_da_folha.py:367-375`.
- Retrato da folha. `app/folha/retrato_folha.py:1490-1518`.
- Posição da gaveta da rescisão. `app/folha/services/rescisao.py:96,136`.
- Montagem do TXT individual. `app/folha/services/rescisao_txt.py:107`.

Um teste existente do B1c deverá acompanhar a mudança aprovada. Ele espera somente `[ONTEM]` no informativo do efetivado e deverá esperar também a data passada da saída sem célula. `app/folha/tests/test_rescisao_txt.py:349-361`.

## 5. A data de início

A regra é comparar a data do desligamento com a data de início da empresa, inclusive ao consultar a competência anterior.

| Início cadastrado | Saída | Resultado pela regra de x_1 |
|---|---|---|
| Nulo | 27/12 | Recusa |
| 28/12 | 27/12 | Recusa |
| 27/12 | 27/12 | Satisfaz a condição inicial |
| 26/12 | 27/12 | Satisfaz a condição inicial |

A decisão precede as demais regras de geração, inclusive na correção. `app/docs/LEIS.md:763`, `app/docs/CORTES.md:2215-2216`.

**Encaixe necessário:** como o campo ainda inexiste e `app/colaboradores/` está expressamente fora do B1d, o serviço recebe uma data explícita, sem valor padrão. A futura porta de emissão terá de obtê-la do cadastro verdadeiro e relê-la sob trava. A criação e integração desse campo continuam pendentes. `app/colaboradores/models.py:40-175`, `app/docs/LEIS.md:64`.

## 6. PEDIDO PRONTO DO CONSTRUTOR

---

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1d, veredito, momento e trava por pessoa.

APETITE: 1 passada, até 400 linhas que entram, sendo no máximo 180 de produção e 220 de teste. Contar as inclusões separadamente. A fatia 1 inteira tem 2 voltas de correção. Teto proposto nesta leitura, conforme o apetite comum de x_2. [nao verificado]

BASE: @H@ (B1c aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1: contrato, que manda. x_2: pedido anterior do B1d e matriz vermelha. x_3: emenda da prévia, P-4 a P-6. x_4: decisões da sessão. x_5: entrega do B1c. x_6: modelo de forma. x_7: esta leitura, especialmente o achado de cadastro e os testes vizinhos da seção 7. [nao verificado]

CASO-DE-ORIGEM: pessoa desligada após a data de início, com saída passada sem célula nem batida, 60 minutos de HE lavrados no recorte e demais condições satisfeitas → prévia final, 1,00 h, saída informativa, nenhuma falta criada e geração permitida. `app/folha/export.py:1488-1500`, `app/folha/services/rescisao_txt.py:89-125`.

ARQUIVOS: `app/folha/services/rescisao_veredito.py` (novo), `app/folha/export.py`, `app/folha/tests/test_rescisao_veredito.py` (novo), `app/folha/tests/test_rescisao_txt.py` (ajuste estritamente decorrente de P-5, em `:349-361`). O módulo próprio conserva a importação leve do serviço atual. `app/folha/services/rescisao.py:1-16`, `app/folha/tests/test_rescisao_periodo.py:35-75`.

leitores:
- `app/folha/export.py:670-708`, `app/folha/models.py:293-330` — K6, eleição e vigência do mensal.
- `app/folha/models.py:134-142,233-258` — carimbo da lista e participante pelo cadastro da pessoa.
- `app/folha/models.py:78-103`, `app/folha/services/competencia_paga.py:23-63` — marca externa ativa e precedência da fonte no K10.
- `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652` — transferência formal com mudança de empresa.
- `app/folha/models.py:261-289` — arquivo e participante da rescisão por episódio.
- `app/folha/services/rescisao.py:12-16`, `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006` — competência original, anterior e destino mensal.
- `app/colaboradores/services/desligamento.py:27-49` — desligamento efetivado.
- `app/chamados/veredito_lavrado.py:95-104`, `app/config/settings/base.py:93-96` — dia civil local.
- `app/escala/alimentacao.py:54-80`, `app/escala/models.py:2018-2023` — célula e carimbo.
- `app/ponto/turnos.py:3041-3069,3314-3353,3400-3409` — dia da batida e turno encerrado.
- `app/ponto/services/dia_pago.py:917-940` — linhas diárias lavradas.
- `app/folha/services/rescisao_txt.py:44-125` — montagem única, exclusões e recusas do B1c.
- `app/folha/export.py:1407-1419,1444-1503` — informativo.
- `app/colaboradores/models.py:40-175` — cadastro da empresa, com data de início ainda pendente.

escritores:
- Nenhum escritor novo de dinheiro, cadastro ou arquivo. `app/folha/services/rescisao_txt.py:44-125`.
- `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136` — mensal.
- `app/folha/services/competencia_paga.py:93-137` — marca externa.
- `app/colaboradores/services/colaborador.py:72-90,152-162`, `app/colaboradores/views.py:1553-1584,1632-1652` — cadastro e transferência.
- `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313` — portas existentes de trava que o B1d reutiliza.

decisoes:
- D-1. Uma resposta individual em memória, com identidade, saída, competência, momento, `pode_gerar`, motivos, confirmação exigida, referências aos arquivos e montagem do B1c. A leitura será compartilhada pela gaveta e emissão. `app/folha/models.py:261-289`, `app/folha/services/rescisao_txt.py:44-125`.
- D-2. A data inicial explícita da empresa é a primeira condição. Nula ou posterior à saída recusa. Igual satisfaz. Aplica-se à competência anterior e à correção. O campo persistido ainda falta na BASE e sua integração é dependência do B1e. `app/colaboradores/models.py:40-175`, `app/docs/LEIS.md:64,763`.
- D-3. Consultar os mensais da competência transversalmente às empresas. Usar K6 para vigência e a lista guardada para participação por PK. Presença vigente recusa, mesmo após mudança de código ou empresa e mesmo quando a pessoa entrou sem linhas. `app/folha/export.py:670-708`, `app/folha/models.py:233-258`.
- D-4. Lista sem carimbo significa desconhecida. Lista carimbada vazia ou sem a pessoa prova sua ausência apenas naquele arquivo. Regenerar resolve quem consta no vigente e preserva dúvida relativa ao legado antigo para quem ficou fora. `app/folha/models.py:134-142,233-245`.
- D-5. Participação somente em substituído ou invalidado, e mensal legado desconhecido, exigem confirmação e motivo escrito por pessoa. Devolver nome e data dos arquivos pertinentes. Invalidar o último mensal não reativa o anterior. `app/folha/models.py:182-201,293-330`.
- D-6. Marca externa ativa da empresa e competência barra a primeira geração, ainda quando há TXT vigente de outras pessoas. A correção do mesmo episódio conserva a exceção P-6. Participação mensal vigente continua barrando correção. `app/folha/models.py:78-103,270-289`, `app/folha/services/competencia_paga.py:23-63`.
- D-7. Transferência formal entre empresas na competência acrescenta incerteza e exige confirmação e motivo. Usar o histórico e o marcador existente de mudança de CNPJ. Mudança somente de posto não satisfaz esse predicado. `app/colaboradores/views.py:1632-1652`, `app/colaboradores/tests/test_colab_views_s109.py:152-188`.
- D-8. A competência anterior recebe a mesma leitura individual. Quando a pessoa não consta do vigente, indicar o caminho mensal conforme H12, conservando as informações de incerteza e marca de paga pertinentes. Se consta, indicar aquele arquivo. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006`.
- D-9. A rescisão anterior que habilita correção é a vigente da própria pessoa e do mesmo desligamento. Sem mudança, segunda via do arquivo guardado. A correção exige motivo e uma prévia nova. Outro episódio não habilita correção. `app/folha/models.py:261-289`.
- D-10. P-4. Agendado, somente data registrada ou saída na data civil de hoje são parciais. Usar `esta_desligado`, `_hoje(agora)` e o limite de ontem. `app/colaboradores/services/desligamento.py:27-49`, `app/chamados/veredito_lavrado.py:95-104`, `app/relatorios/cartao_pela_celula.py:37-39`.
- D-11. Passada a saída, célula existente sem julgamento ou batida da jornada sem linha lavrada tornam a prévia parcial até a véspera. Folga ou falta julgada satisfazem a condição de julgamento. Sem célula e sem batida, a saída passada é final e informativa. A inexistência de célula, sozinha, não cria exigência de lavratura. `app/escala/models.py:2023`, `app/ponto/services/dia_pago.py:917-940`, `app/ponto/turnos.py:3406-3409`.
- D-12. P-5. Publicar a saída sem célula pelo produtor `_dias_sem_decisao`, inclusive sem vínculo naquele dia, para desligado efetivado e data passada. Preservar o formato e o motivo `sem_celula`, usando `_retem`. Preservar os retentores e o informativo dos outros dias. `app/folha/export.py:1407-1419,1444-1503`.
- D-13. Chamar exclusivamente `montar_rescisao_txt` para a prévia. Respeitar a data final aplicada, turno ainda em curso, ausência de dia encerrado, recusas de código, número indisponível e arquivo vazio. HE pendente permanece informativa e fora do pagamento. `app/folha/services/rescisao_txt.py:44-125`.
- D-14. A terceira situação é `ja_gerada`, com arquivo, autoria e data guardados. A correção consulta adicionalmente o veredito e montagem atuais. Rescisões históricas de outros episódios continuam identificáveis para o aviso da futura gaveta. `app/folha/models.py:261-289`.
- D-15. Disponibilizar entrada travada para o B1e: dentro do atomic do chamador, `travar_entrega` para todas as empresas do grupo por PK crescente, depois `PerguntaDisputa.trava_na_ordem` para a pessoa e releitura completa. Catálogo alterado durante aquisição exige recomeçar ou recusar a transação. `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.
- D-16. A entrada de leitura da tela nunca adquire trava nem grava. A operação travada conserva a mesma função de veredito. `app/folha/tests/test_rescisao_txt.py:363-381`.

RED (`app/folha/tests/test_rescisao_veredito.py`):

Cada esperado vem das regras de x_1, x_2 e x_3, pela L-110. `app/docs/LEIS.md:138`.

- R-1. Mensal de outra pessoa vigente, desligado ausente da lista completa, demais condições satisfeitas. Esperado `pode_gerar=True`. Plantar: barrar pelo K10 booleano. `app/folha/services/competencia_paga.py:23-63`.
- R-2. Pessoa entrou no vigente com zero linhas. Esperada recusa com aquele arquivo. Repetir alterando empresa e código posteriormente. Plantar: pesquisar pela empresa atual, pelo código Domínio ou pelo conteúdo do TXT. `app/folha/models.py:233-258`.
- R-3. Duas pessoas com o mesmo código, somente uma participante. Esperada recusa exclusivamente para a participante. Plantar: identificar por código. `app/folha/tests/test_rescisao_esquema.py:105-114`.
- R-4. Mensal legado, regenerado com lista sem P e com Q. Esperado P continuar incerto, Q barrado. Lista completa vazia isolada permite ausência comprovada. Plantar: confundir lista desconhecida com vazia ou apagar a dúvida antiga. `app/folha/models.py:134-142,233-245`.
- R-5. P consta apenas de substituído ou invalidado. Esperada exigência de confirmação e motivo não vazio, com nome e data do arquivo

[truncado em 20000 de 31600 caracteres]

## 27/12 19:24 · sessao 4db177e86a96 · - · - · origem=Ronald (tmux)

**A1 confirmado.** A gaveta utiliza o universo do titular independentemente do perfil gestor. O detalhe veta o carimbo por `not gestor`, apesar de já restringir a escrita ao universo autorizado. O detalhe GLPI também exclui todas as notas locais quando `gestor=True`. Corrigir ambos os pontos para que o titular gestor receba e carimbe exatamente as próprias notas apresentadas. Proteger ausência de vínculo, registro local ausente, internos e outros titulares. `app/chamados/views_arquivar.py:200-223`, `app/chamados/views.py:248-253,257-302`, `app/chamados/services/janela_colab.py:49-53`.

**A2 confirmado.** O serviço atualiza o ticket no objeto local e no banco. A abertura ainda encaminha o PK à rota que exige ticket nulo. A escolha correta está em `_meus_arquivados.html:29`. Extrair essa escolha para uma função compartilhada por abertura e pelas duas gavetas, usando `next_para` para conservar o envelope. `app/chamados/services/abertura.py:112-122`, `app/chamados/services/vinculos.py:106-119`, `app/chamados/views.py:220,395-396`, `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/core/templatetags/nav_extras.py:91-106`.

**REDs próprios A:**

- Titular gestor abre pelo href da própria gaveta, local e GLPI. Nota humana presente no HTML, carimbo preenchido. Replantar `not gestor` e a supressão de notas locais do GLPI. Gestores alheios com e sem vínculo, internos, POST e falha de renderização conservam carimbos nulos. `app/chamados/tests/test_chamado_interno_colab.py:282-300,437-484`.
- Concorrência nos dois detalhes, inclusive titular gestor. Primeira mensagem carimbada, segunda inserida imediatamente antes do escritor permanece nula. Replantar remoção do filtro `pk__in`. `app/chamados/tests/test_chamado_interno_colab.py:398-417`.
- POST de abertura com sucesso GLPI seguido até a conversa correta, 200, inclusive colisão PK/ticket. GLPI indisponível segue para detalhe local 200. Replantar destino fixo local. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:106-130`.
- Link admin com ticket abre o GLPI e preserva Voltar. Replantar destino fixo local. `app/core/tests/test_selo_volta_ao_contexto.py:506-545`.

**Apetite A:** 45 linhas produção, 110 teste, entradas e saídas [nao verificado]. Arquivos de produção mínimos propostos `views.py`, `chamados/utils.py`, `chamados/templatetags/chamados_tags.py` e os dois partials Arquivados. Helper único recebendo PK e ticket distingue as rotas. Tag fina permite chamar o helper com os campos das fixtures dict do selo, mantendo `next_para`.

**Vizinhos:**

- `app/chamados/tests/test_chamado_interno_colab.py:437-484` altera a expectativa de carimbo nulo para próprio titular gestor pela frase do aval “abrir a conversa marca como lida”.
- `app/chamados/tests/test_chamado_interno_colab.py:533-570` conserva poderes administrativos em internos.
- `app/core/tests/test_selo_volta_ao_contexto.py:506-545` usa dict sem ticket nos testes de volta. Incluir as duas gavetas por ticket. `:608-615` inspeciona o primeiro `if` do detalhe GLPI, que deve continuar sendo o alias com `destino_volta`.
- `app/chamados/tests/test_rotulo_do_estado_um_nome.py:402-438` conserva a porta de resposta exclusiva ao titular comum. O ajuste do carimbo não modifica seus controles.
- `app/colaboradores/tests/test_volta_calendario_chamado.py:169-192` conserva alias, query, app e envelope GLPI.
- `app/chamados/tests/test_bo_rotulo_encerrado.py:313-340` conserva conteúdo administrativo com GLPI disponível e indisponível.
- `app/core/tests/test_selo_performance.py:406-417,424-428,538-554` conserva tetos. A seleção da rota utiliza dados já carregados e demanda zero consulta nova.

Nenhum arquivo alterado ou teste executado. Confirmação Git e execução [nao verificado]. [nao verificado]

## 27/12 19:23 · sessao 67bf6e6a287f · - · - · origem=Ronald (tmux)

**Parte B web conferida.**

- Unitária recebe PK do chamado pela URL, aceita GET e atualmente carimba todas as notas DP/RH do chamado autorizado. Deve exigir POST e IDs explícitos das mensagens materializadas. `app/chamados/views.py:1238-1247`
- Lote recebe PKs de chamados por POST e carimba todas as notas DP/RH desses chamados. Deve passar a receber `followup_ids`, conservando o filtro de titularidade e o escritor único. `app/chamados/views.py:1250-1263`, `app/chamados/services/nota.py:132-139`
- O cartão já apresenta as mensagens novas fora da conversa recolhida. Acrescentar seu PK nessa caixa permite ao navegador enviar exclusivamente os IDs apresentados na aba aberta, sem consulta adicional nem novo predicado. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/services/fio.py:587-596`
- Retirar `chamLidos`, confirmar somente mediante POST bem-sucedido e permitir repetição. Preservar compatibilidade JavaScript com Safari antigo e a restauração de aba por URL. `app/templates/chamados/meu_atendimento.html:156-188,206-224`, `app/chamados/tests/test_contract_js_colab_legado.py:12-23`
- Mensagem concorrente possui PK ausente da fotografia enviada e permanece com carimbo nulo. O escritor conserva a idempotência. `app/chamados/services/nota.py:132-139`

Testes diretamente afetados, selos estruturais, dublês, estimativa e REDs detalhados foram encaminhados ao agente principal. Execução dos testes e comportamento em binários antigos [nao verificado]. [nao verificado]

## 27/12 19:23 · sessao c93a32a250eb · - · - · origem=Ronald (tmux)

**GET nativo** — `/api/chamados/v2/` usa o titular autenticado, seleciona a janela e hoje carimba todo DP/RH acessível antes da serialização. Acumular os PKs dos followups efetivamente incluídos e passá-los ao escritor existente após materializar a resposta. Preservar `novo` e `nao_lidos` da fotografia anterior ao carimbo. `app/api/views.py:960-981,1004-1032,1114-1176`, `app/chamados/services/nota.py:132-139`

**RED** — mensagem entregue recebe carimbo, antiga ou arquivada ausente permanece nula, assim como outra nota inserida no mesmo chamado imediatamente antes da escrita. Plantar carimbo global, carimbo por chamado inteiro e carimbo anterior à serialização. `app/chamados/tests/test_chamado_interno_fatia2.py:170-182`, `app/api/views.py:1032`

**Vizinhos** — modificar intencionalmente a expectativa de leitura dos antigos e arquivados ausentes pelo aval B. Preservar os testes de juiz único, idempotência, ordenação, correção e teto de consultas. Adaptar o dublê AST da serialização para receber eventual novo acumulador. `app/docs/CORTES.md:2279`, `app/chamados/tests/test_c2_endpoints_janela.py:59-84`, `app/chamados/tests/test_porta_nota_do_fio.py:235-239`, `app/folha/tests/test_os6_botao_do_dia_c6.py:302-321`, `app/api/tests/test_rotulo_da_espera_no_app.py:261-320,437-450`, `app/ponto/tests/test_contract_no_batida_date.py:149-152`

**App 34/iPhone** — ambos leem chaves antigas de `/api/me/`, mediante os dois kernels. Qual porta de Chamados cada aparelho efetivamente chama e seu percurso físico até Arquivados estão [nao verificado]. Existe a ponte autenticada até Meu Atendimento, cujo destino já é entregue pelo painel 35. A correção do GET v2 beneficia qualquer cliente que o consuma sem exigir atualização. O número e sua supressão legada pertencem ao passo 4. `app/docs/CORTES.md:1812,1906-1913,2279`, `app/api/views.py:323-327,368-383,2997-3023`, `app/api/views_core.py:309-313,354-367`, `app/core/views.py:1241-1276`, `app/api/painel_do_app.py:49-50`

Leitura somente. Execução dos REDs, aplicativos e produção [nao verificado].

_7622 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
