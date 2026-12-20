# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 20:55** · publicado em **20/12/2026 20:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 20:55 · sessao 8a1fc935f63e · O38 · leitura · origem=Code

RESUMO: reduzir | proximo: fechar a fatia 1 com uma volta limitada aos B1–B3 e aos selos afetados | onde: app/chamados/services/validacao.py:1306,1314,1326

## 1. Decisão

**DECIDIDO PELA LEI PRINCIPIO 7b e ENTRADA-DE-OBRA: REDUZIR ESCOPO | contestavel.** (`CLAUDE.md:163-180`, `app/docs/CORTES.md:922`)

O laço disparou legitimamente. Os dois verificadores bloquearam três vezes no mesmo arquivo, satisfazendo a condição de `CLAUDE.md:212-217`.

Houve progresso funcional entre dz7 e dz10.

| Bloqueio dz7 | Situação segundo o laudo dz10 |
|---|---|
| B1 — Desfecho desatualizado | Curado no contraexemplo original. `validacao.py:1301-1337` |
| B2 — Avisos desatualizados | Parcialmente curado. `validacao.py:1256,1306` |
| B3 — Copiloto omite avisos | Curado. `_copiloto.html:255-261` |

Os bloqueios restantes concentram-se na atualidade dos motivos e na preservação dos detalhes do recibo. As autoridades escolhidas na dz10 foram aprovadas pelo verificador. Isso sustenta uma cura localizada. (`x_1_verif_dz10.md`, seções 1, 2 e 4)

**Limitação da conferência:** a cópia disponível contém a implementação anterior do lote, sem o agregador descrito na dz10. As referências da dz10 neste parecer provêm dos anexos. A identidade Git da cópia e a reprodução independente dos contraexemplos estão [nao verificado]. (`app/chamados/services/validacao.py:1175-1226`)

## 2. Entrada de obra e MENOS-E-MAIS

| Pergunta | Resposta |
|---|---|
| Já faz? | A origem conhece os detalhes do reaproveitamento, da folga e da recusa. O defeito está na informação entregue ao administrador. `app/chamados/services/validacao.py:577-579,642-645,880-913` |
| Quanto afeta? | O BACKLOG registra 64 escolhas de 13 pessoas em 30 dias com aviso errado. O ROTULO incorporado registra 361 perguntas de 88 colaboradores. `app/docs/BACKLOG.md:1500,2526` |
| Cabe em saída existente? | Sim. Recibo, aviso, catálogo de recusas e juízes existentes. `app/chamados/catalogo/recusa.py:54-70,96-107`, `app/chamados/juizes.py:738-759` |
| Depende de juiz em obra? | Dependência adicional [nao verificado]. |
| Apetite | Teto anterior da O38 [nao verificado]. Proponho registrar o limite residual de uma volta curativa, conforme `app/docs/CORTES.md:922`. |

O impacto específico dos novos B1–B3, em colaboradores, dias e minutos por competência, está [nao verificado]. A medida registrada sustenta a relevância da reclamação original. (`app/docs/CORTES.md:752`, `app/docs/BACKLOG.md:1500`)

## 3. Brief do próximo construtor

**B1 — Causa vigente da irmã.** Na releitura final já protegida pela trava, consultar o motivo persistido aplicável à situação vigente. Reutilizar o catálogo de recusas e os juízes existentes. O escritor da materialização já substitui `recusa_motivo` quando a causa muda. (`app/chamados/services/materializacao.py:1917-1933`, `app/chamados/catalogo/recusa.py:96-107`)

**B2 — Recusa própria superada.** Distinguir a tentativa recusada da pendência vigente. Se outro administrador resolveu A, retirar o aviso de ação pendente de A e preservar a autoria correta da contagem. Manter a identidade do ato adotada na dz10. (`app/chamados/services/validacao.py:1310-1312`, `app/chamados/views_cobrar.py:246-249`, referências do laudo dz10)

**B3 — Detalhes factuais.** Preservar por pergunta o retorno produzido na origem. Reaproveitamento conserva PK, tipo, hora existente e hora declarada. Folga conserva data, situação anterior e ações executadas. A releitura final confirma a aplicabilidade desse relato. (`app/chamados/services/materializacao.py:1571-1581`, `app/chamados/services/validacao.py:577-579,642-645`)

### RED e mutantes

| RED pelas portas reais | Mutante que deve morrer |
|---|---|
| Inline e lote: terceiro confirma a data de C e valida B entre itens. C passa a ter recusa por competência aprovada. | Recuperar exclusivamente a causa acumulada anteriormente. `validacao.py:1306-1307` |
| Inline e lote: A recusada, DP reabre e outro administrador resolve A. O clique original valida B. | Conservar incondicionalmente o aviso antigo de A ou atribuir sua validação ao clique original. `validacao.py:1310-1312`, `views_cobrar.py:246-249` |
| Inline: dois reaproveitamentos distintos e aceites de folga nova/existente. Conferir os detalhes apresentados. | Substituir os relatos individuais por frases genéricas. `validacao.py:1326-1331` |

Referências dos sítios mutados conforme o laudo dz10. Execução dos REDs e mutantes propostos [nao verificado].

Preservar os REDs anteriores de par, reabertura, identidade do ato, retratação e Copiloto. Corrigir as âncoras dos mutantes e catracas afetadas pela mudança do agregador. (`app/chamados/tests/e4c_f5_voltaD_mutantes.py:33-59`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17-29`, `x_1_verif_dz10.md`, seções 3, 4 e 7)

**LEI-AKITA:** origem=`validar_pergunta` e composição do recibo; testemunha=ato vigente, juiz de materialização e Batida; RED=três cenários acima; quem-mais-le=inline, lote, detalhe, fio e Copiloto; juizes novos=0; padrao=Single Source of Truth. (`CLAUDE.md:11-30,58-59`, `app/docs/LEIS.md:146`, `app/docs/GLOSSARIO.md:11`)

## 4. Recorte e destino do saldo

- **Pousa:** a fatia 1 da O38 com o ROTULO incorporado, recibo fiel, motivos vigentes e B1–B3 curados. (`app/docs/BACKLOG.md:1500,2526`)
- **F1/F2:** corrigir os selos diretamente afetados pela volta no mesmo marco. (`CLAUDE.md:168`, `app/docs/LEIS.md:139`)
- **F3/F4:** variantes adicionais de substituição da batida e envelope vazio do Copiloto seguem ao ESMERIL, com prova pendente de alcance. (`x_1_verif_dz10.md`, seção 7; `CLAUDE.md:168-170`)
- **Fatia 2:** permanece a fatia de apresentação com contagem e smoke nas duas cascas, já registrada. (`app/docs/BACKLOG.md:1500`)
- **Cadastro e batida:** eventuais casos individuais seguem à lista do administrador pela L-099. (`app/docs/LEIS.md:124`)

O pouso continua condicionado à cura dos três bloqueios, à certificação e ao smoke exigível. (`CLAUDE.md:163-174`, `app/docs/BACKLOG.md:1500`)

Só leitura. Nenhum arquivo alterado. Suíte, banco e produção [nao verificado]. [nao verificado]

## 20/12 20:54 · sessao 953d62c56333 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: redesenhar | proximo: redesenhar a serializacao nas portas de origem e acertar a fronteira com ORDEM-CADASTRO-CELULA | onde: app/docs/BACKLOG.md:2217

## 1. Decisão do laço

O gatilho da PARADA 3 foi atingido. A m7d bloqueou quatro, a m8 teve volta vermelha e a m9 bloqueou cinco, novamente em `celula.py`. A LEI-PELO-CODEX exige decisão antes do próximo construtor. `app/docs/BACKLOG.md:2552` `CLAUDE.md:197-220`

**REDESENHAR a implementação, mantendo o escopo funcional da obra.** A migração integral dos consumidores pertence ao aval original, que estabelece que meia migração não pousa. `app/docs/BACKLOG.md:2552`

## 2. O que os laudos demonstram

| Bloqueio m9 | Diagnóstico |
|---|---|
| B1 | A cura da regeneração composta introduziu aquisição tardia de Empresa, permitindo espera circular. `app/ponto/portas/celula.py:280` |
| B2 | A guarda continua vulnerável à transferência concorrente. `app/colaboradores/services/colaborador.py:152` |
| B3 | O publicador pode adquirir Empresas em ordem global decrescente. `app/holerite/management/commands/processar_lote_holerite.py:138-145` |
| B4 | A complementação da pauta pode suprimir ou duplicar dias por inferir identidade pelo nome corrente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178` |
| B5 | O abandono consulta pagamento usando filiação carregada anteriormente. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

São cinco bloqueios estruturais segundo os contraexemplos de x_1. A L-099 reserva a lista administrativa aos casos de cadastro e batida. `app/docs/LEIS.md:124`

**Limite da conferência:** a cópia disponível diverge do código descrito pela m9. K9 ainda compõe K6 com holerite, e a regeneração consulta a lavra antes do atomic. As referências da m9 na tabela provêm do laudo fornecido. Sua correspondência com a implementação atual está [nao verificado]. `app/folha/export.py:728-740` `app/ponto/portas/celula.py:248-272`

## 3. Desenho da próxima intervenção

O MAPA-TRAVAS já identificou o problema transversal e originou ORDEM-CADASTRO-CELULA. Esta obra está programada para depois do pouso de COMPETENCIA-PAGA-UM-JUIZ. Existe, portanto, uma dependência de desenho que precisa ser resolvida antes de outra volta. `app/docs/BACKLOG.md:2216-2217`

Proposta de contrato para a fronteira entre as obras:

- **Calendário e regeneração composta.** Adquirir Empresa na origem do ato, antes de vínculo e célula, preservando a restrição de D1 sobre travas adicionais do colaborador. `app/escala/folgas.py:627-688` `app/ponto/services/cadastro_futuro.py:30-65`
- **Transferência.** Serializar a mudança de filiação com as Empresas de origem e destino, em ordem crescente, antes do colaborador. Relê-las antes de gravar. `app/colaboradores/services/colaborador.py:84-91`
- **Publicador e abandono.** Resolver o conjunto de Empresas antes dos colaboradores. Divergência na releitura exige recomposição do ato na sua borda transacional. `app/holerite/management/commands/processar_lote_holerite.py:138-145` `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`
- **Pauta.** Usar identidade estável do colaborador e dia nas novas filhas. Para legadas sem identidade histórica demonstrável, apresentar a pendência ao DP para conferência, conservando a cabeça existente e a cobertura dos dias. `app/pautas/models.py:83-102` `app/docs/LEIS.md:124`

Reutilizar `travar_entrega`, `exigir_entrega_travada` e a trava existente do colaborador. O código já possui o registro transacional e a conferência da precedência Empresa–Colaborador. `app/folha/export.py:599-665`

Caso a cura exija antecipar a intervenção mais ampla de ORDEM-CADASTRO-CELULA, submeter a mudança de ordem a corte explícito. `app/docs/BACKLOG.md:2217` `app/docs/LEIS.md:140`

## 4. REDs e mutantes exigidos pelo redesenho

| RED proposto | Mutante que deve morrer |
|---|---|
| Calendário concorrente com edição de feriado, ambos concluindo. | Empresa adquirida depois da célula. `app/ponto/services/cadastro_futuro.py:32` |
| Regeneração composta concorrente com transferência para empresa paga. | Transferência protegida apenas por Colaborador. `app/colaboradores/services/colaborador.py:152` |
| Publicadores concorrentes com conjunto multiempresa e transferência intercalada. | Aquisição tardia de Empresa após Colaborador. `app/holerite/management/commands/processar_lote_holerite.py:138-145` |
| Renomeação, homônimo e reutilização do nome de titular legado. | Deduplicação pelo nome corrente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178` |
| Abandono com transferência entre seleção e guarda. | Consulta pela filiação original. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

Preservar a testemunha concorrente por PID e a mordida do selo de custo descritos em x_1. `app/folha/tests/test_consumidores_competencia_paga.py:1035-1072` `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

## 5. MENOS-E-MAIS, ENTRADA-DE-OBRA e fila

A MENOS-E-MAIS favorece a cura na origem. A ENTRADA-DE-OBRA exige medir o alcance e verificar se o mecanismo já existe. Aqui há portas, travas e uma obra de ordenação identificadas. `CLAUDE.md:175-180` `CLAUDE.md:233-237` `app/docs/BACKLOG.md:2216-2217`

A redução por impacto depende de medição pela função real. Quantidade de colaboradores afetados em produção, minutos, dinheiro exportado incorretamente e teto contratual desta intervenção [nao verificado]. `app/docs/CORTES.md:752` `app/docs/CORTES.md:759` `app/docs/CORTES.md:922`

F1, `materializar_turnos`, tem destino existente no O175, sujeito à triagem ESMERIL e à confirmação de pertencimento ao escopo obrigatório. `app/docs/BACKLOG.md:1631` `CLAUDE.md:162-170`

**PRONTO para nova construção:** contrato redesenhado nas origens, fronteira com ORDEM-CADASTRO-CELULA acertada e cinco bloqueios convertidos em provas discriminantes, preservando K6, K9, K10 e a L-113. `app/docs/BACKLOG.md:2552` `app/docs/LEIS.md:160-161`

Execução dos REDs, mutantes, suíte e incidência em produção [nao verificado]. [nao verificado]

## 20/12 20:53 · sessao aff7b03ee97d · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · leitura · origem=Code

RESUMO: instrumento | proximo: encaminhar a recorrencia ao instrumento de deploy existente, reproduzir a janela e segurar mi8 | onde: app/docs/BACKLOG.md:1840

## 1. O deploy impede a coexistência de versões? [nao verificado]

**NÃO. O bloqueio permanece procedente.**

- O bind-mount disponibiliza o código novo enquanto os módulos antigos continuam residentes. O BUG 110 documenta precisamente um `TypeError` causado por essa mistura. `bin/deploy.sh:4-14`.
- O deploy normal usa HUP gracioso. Cada worker termina a requisição em curso antes de ser substituído. O script aguarda até 90 segundos pela saída dos workers antigos. `bin/deploy.sh:298-353`.
- A prova de rota acontece posteriormente, em outro processo. `bin/deploy.sh:373-397`.

A comparação entre a cópia e o mi7 descrito no anexo confirma a incompatibilidade de assinatura. O `validar_pergunta` antigo desconhece `motivo_implausivel`, argumento introduzido pelos chamadores novos segundo x_1. `app/chamados/services/validacao.py:705-707`, `app/chamados/services/acoes_disputa.py:25-31` (mi7), `app/ponto/services/veredito_celula.py:310-316` (mi7).

A reprodução efetiva com módulos misturados permanece [nao verificado].

## 2. A classe já foi tratada?

**SIM. Há precedentes e instrumentos registrados.**

| Precedente | Saída adotada |
|---|---|
| BUG 110 | Reload conjunto das três cascas. `bin/deploy.sh:10-14,24-28`. |
| BUG 128 | Desativação da reciclagem por contagem. `app/docs/LAPIDES.md:453-459`. |
| BUG 143 | Reload imediatamente após a cópia. `bin/deploy.sh:77-82`. |
| L-107 | Merge e deploy no mesmo ato, reduzindo a janela. `app/docs/LEIS.md:135`, `app/docs/LAPIDES.md:71-79`. |
| REABRIR-QUESTIONARIO-DESTRUTIVO | Encerrada após rq8 pela saída existente, o botão Cobrar resposta. `app/docs/BACKLOG.md:3343`, `app/docs/RELATO.md:784-790`. |

**A REABRIR é a obra mencionada pelo verificador.** O laudo rq7 encontrou símbolo ausente e o rq8 encontrou comportamento antigo no módulo residente. A decisão anterior reconheceu expressamente a mesma classe de incompatibilidade. `app/docs/RELATO.md:790`.

A cura geral continua incompleta. O selo existente verifica símbolos ausentes nos imports tardios, enquanto a P14 também apresenta incompatibilidade na assinatura de uma função existente. `bin/import_tardio_contra_o_ar.py:164-202`, `app/chamados/services/validacao.py:705-707`.

Já existem dois destinos registrados na fila de instrumento:

- `EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO`. `app/docs/BACKLOG.md:1840`.
- `DEPLOY-RESPAWN-SEM-PORTAO`, que trata outro caminho de publicação pelo disco durante a residência de código anterior. `app/docs/BACKLOG.md:2580`.

## 3. ENTRADA-DE-OBRA e MENOS-E-MAIS

- **(1) Já faz?** A porta atual permite confirmar uma hora implausível sem motivo. `app/chamados/services/validacao.py:794-797`.
- **(2) Quanto afeta?** O impacto histórico é irreconstruível pela trilha existente. `app/docs/BACKLOG.md:1143`. Quantidade de colaboradores e minutos [nao verificado].
- **(3) Cabe em saída existente?** Sim, a correção de produto cabe na própria `validar_pergunta`, com motivo obrigatório e trilha, conforme a entrada aprovada da P14. `app/docs/BACKLOG.md:1143`.
- **(5) Apetite.** O corte vigente exige teto escrito no contrato. A P14 chegou à mi7, mas seu teto contratual permanece [nao verificado]. `app/docs/CORTES.md:922`.

## 4. Decisão

**DECIDIDO PELA LEI L-107, L-105, PRINCIPIO e MENOS-E-MAIS — instrumento | contestável.** `app/docs/LEIS.md:133-135`, `CLAUDE.md:162-180`.

Encaminhar a recorrência à fila de deploy existente, com RED que reproduza os dois casos: assinatura incompatível e símbolo ausente, mantendo um módulo anterior residente enquanto o chamador novo é carregado. O caso deve alcançar as portas reais identificadas pelo verificador. `app/chamados/views.py:1343-1349`, `app/chamados/views_cobrar.py:154-162`.

Segurar o pouso da mi7 e a abertura da mi8 até conferir o teto e resolver o bloqueio de publicação. Preservar como contrato da P14 a correção simples já aprovada na porta canônica. `app/docs/CORTES.md:922`, `app/docs/BACKLOG.md:1143`, `CLAUDE.md:162-180`.

## 20/12 20:53 · sessao f3ce25132113 · - · - · origem=Ronald (tmux)

**Recomendação: REDESENHAR o protocolo transacional da guarda de pagamento, mantendo o escopo obrigatório.** A migração integral está expressamente exigida pelo aval original. A mesma obra já retirou o selo AST e redesenhou o selo comportamental, conservando o escopo integral. `app/docs/BACKLOG.md:2552`, `app/docs/PROMPTS.md:2328`.

- Reaproveitar o contrato de `ORDEM-CADASTRO-CELULA`, que prevê travas na origem dos atos de cadastro e releitura dos objetos. Sua execução integral está programada depois do pouso da competência paga. A eventual antecipação exige explicitar a mudança de ordem. `app/docs/BACKLOG.md:2216-2217`.
- Curar a identidade histórica necessária à cobertura da pauta. A fila existente `EMIS-PAUTA-DEDUP` pode receber o saldo independente de unicidade e remedição. `app/docs/BACKLOG.md:1087`.
- Curar B5 mantendo a unidade transacional do abandono. A mudança dessa unidade e seu custo têm destino próprio. `app/docs/BACKLOG.md:1932`, `app/docs/BACKLOG.md:3367`.
- Encaminhar F1 como complemento da O175 pelo ESMERIL. Seu contrato já exige recusar competência exportada ou paga. A incidência atual e inclusão em D1–D6 estão [nao verificado]. `app/docs/BACKLOG.md:1631`.
- Preservar a separação já decidida para Furo4 e SAIDA-NOTURNA-D3. `app/docs/BACKLOG.md:2552`, `app/docs/BACKLOG.md:3362`.

## 20/12 20:53 · sessao a5d2810a5abf · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: verde | proximo: retirar D1 da jan4 | onde: app/chamados/juizes.py:1473-1484

## JSON integral

Transcrição da saída fornecida de `aud.py` (`f065a5a8836c70d3`). Execução independente [nao verificado]. A cópia consultada não contém `aud.py` e não há acesso ao banco de produção.

```json
{"D1_jan4":"sai","amostra_x2_presente":1,"auditorias_lidas":665332,"auditorias_por_motivo_pendente":{"b":0,"c":0,"celula_posterior_ao_ato":0,"e":0,"sem_celula":0},"avisos_internos_por_etapa":{},"candidatos_classificados":381,"candidatos_encontrados":381,"candidatos_esperados":381,"candidatos_pendentes":0,"colabs_com_erro":0,"competencias":{"2026-10":{"D1_atos_auditados_somados_x2":311,"D1_parcial_somados_x2":0,"exportacoes_comprovadamente_erradas":null,"medidas_381":{"D1_atos_auditados":{"colabs":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"registros":0,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}},"2026-11":{"D1_atos_auditados_somados_x2":203,"D1_parcial_somados_x2":0,"exportacoes_comprovadamente_erradas":null,"medidas_381":{"D1_atos_auditados":{"colabs":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"registros":0,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":31496,"colabs_existentes":1016}},"2026-12":{"D1_atos_auditados_somados_x2":16,"D1_parcial_somados_x2":0,"exportacoes_comprovadamente_erradas":null,"medidas_381":{"D1_atos_auditados":{"colabs":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"registros":0,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}}},"completa":1,"coorte_compativel_x2":1,"data_consulta":"2026-12-20","desfechos_candidatos":{"fora_competencia":381},"erros_por_etapa":{},"erros_quantidade":0,"formas_descricao":[{"forma":"aaaaaaaa aaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa","pks":[24742,24956,32603],"quantidade":7},{"forma":"aaaaaaaa aaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa; aaaaaaa #99999 aaaaaaaaa","pks":[24683,24684,24685],"quantidade":4},{"forma":"aaaaaaaa aaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa; aaaaaaaa #99999 aaaaaaa (aa","pks":[39095,39099,39102],"quantidade":9},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: a aaa aa aaaaaa aaaaaaaa, aaaa a aaaaaaaa","pks":[34703,34704,34705],"quantidade":175},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: a aaa aa aaaaaa aaaaaaaa, aaaa a aaaaaaaa; aaa","pks":[34797,34800,34801],"quantidade":17},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaa aa aaaaaaaa, aaaa a aaaaaaaa","pks":[22189,22190,22191],"quantidade":72},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaa aa aaaaaaaa, aaaa a aaaaaaaa; aaaaaaa #999","pks":[24400,24410,24412],"quantidade":5},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaa aa aaaaaaaa, aaaa a aaaaaaaa; aaaaaaaa #99","pks":[32732,32793,32794],"quantidade":9},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99)","pks":[24716,36429,78982],"quantidade":3},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99); aaaa #99999 a->a (99","pks":[22194,24389,32486],"quantidade":5},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99); aaaaaaaa #9999 aaaaa","pks":[34799],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaa #99999 a->a (99:99); aaaaaaaaaaaa a 99/99","pks":[18701,22186,24384],"quantidade":5},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99","pks":[22296,24354,24356],"quantidade":11},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaa #99999 aaa","pks":[24465,32451,36398],"quantidade":4},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaaa #9999 aaa","pks":[36313],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaaa #99999 aa","pks":[36251],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaa aa 9999-99-99: aaaaaaaaaaaa a 99/99 99:99; aaaaaaaaaaaa a 99/","pks":[23741,24382,24385],"quantidade":45},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa","pks":[32387,32388],"quantidade":2},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa_aaaaaaaaaaaaa","pks":[39123,392148],"quantidade":2},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa_aaaaaaaaaaaaa; aaaaaaa ","pks":[35808],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaa_aaaaaaaaaaaaa; aaaaaaaa","pks":[22219],"quantidade":1},{"forma":"aaaaaaaa aaaaaaaaaaa aa 9999-99-99: aaaaaaaa #9999 aaaaaaaa","pks":[475052],"quantidade":1}],"grupos_chaves_valor_depois":[{"chaves":["acoes","erros","veredito"],"quantidade":381}],"interrupcao":0,"pk_por_motivo":{"b":[],"c":[],"celula_posterior_ao_ato":[],"e":[],"sem_celula":[]},"segundos":6.48,"universo_colabs":1016,"varredura_auditoria_completa":1}
```

## 1. Classificação das 381 auditorias

Segundo o JSON fornecido:

- **381/381 classificadas (100%)**.
- 381 com desfecho `fora_competencia`.
- Zero pendências e zero erros.
- 22 formas mascaradas, discriminadas integralmente em `formas_descricao`, com respectivas quantidades e PKs amostrais.
- Todas as 381 possuem as chaves `acoes`, `erros` e `veredito`.

Fonte dos números: dado raspado fornecido. Reprodução independente [nao verificado].

A recuperação da identidade pelo vínculo da célula é compatível com o leitor canônico em `app/chamados/juizes.py:1473-1484` e com os campos de `app/escala/models.py:1839-1843` e `app/escala/models.py:1860`.

A identidade integral da coorte original de x_2 permanece [nao verificado].

## 2. D1 consolidado por competência

| Competência | Atos auditados | Atos adicionais das 381 | Parciais encontrados |
|---|---:|---:|---:|
| 10/2026 | 311 | 0 | 0 |
| 11/2026 | 203 | 0 | 0 |
| 12/2026 | 16 | 0 | 0 |
| **Total** | **530** | **0** | **0** |

Fonte: `competencias` do JSON fornecido. Reprodução independente [nao verificado].

A competência segue o período de apuração definido em `app/ponto/janelas.py:22-45`. O critério de parcial utiliza a coexistência de ações e erros registrados em `app/ponto/services/veredito_celula.py:487-536`.

## 3. Decisão da jan4

**D1 SAI da jan4.**

O dado fornecido apresenta `completa=1`, 381 candidatos classificados e zero parciais nas três competências. Satisfaz integralmente o critério de saída estabelecido no anexo x_1. Validação independente em produção [nao verificado].

## 20/12 20:52 · sessao d3becabca405 · - · - · origem=Ronald (tmux)

**REDESENHAR**, concentrando a serialização nas origens dos atos e coordenando a ordem transversal com a MAPA-TRAVAS. O corte vigente atribui expressamente a essa obra o inventário de travas, a releitura cadastral e os ciclos envolvendo células. A construção permanece condicionada à conclusão desse inventário. `app/docs/CORTES.md:906-908`

- Preservar o pagamento por cadastro, com trilha e reversibilidade, conforme `app/docs/CORTES.md:652`.
- Preservar K9/K10 como composição das autoridades existentes. `app/docs/CORTES.md:498`, `app/folha/services/competencia_paga.py:52-69`.
- B1, B2, B3 e B5 são defeitos estruturais. B4 também contém um defeito estrutural na inferência de identidade. A resolução de casos legados sem identidade demonstrável cabe à lista do admin, pela L-099. `app/docs/LEIS.md:124`.
- O limiar que autorizaria reduzir por impacto exige medida pela função real, estratificada por causa e competência. Quantidade atual de afetados, minutos e valores exportados incorretamente [nao verificado]. `app/docs/CORTES.md:752`, `app/docs/CORTES.md:759`.
- Conferir o teto contratual antes do próximo construtor, conforme o corte de apetite vigente. Teto desta obra [nao verificado]. `app/docs/CORTES.md:922`.
- Preservar o recálculo autorizado pela L-113 e a proteção específica da GUARDA, sem expansão da trava monetária. `app/docs/LEIS.md:160-161`.

## 20/12 20:52 · sessao 54c593f0e8e8 · - · - · origem=Ronald (tmux)

**REDESENHAR** a implementação da serialização na obra existente, preservando os juízes de pagamento. O gatilho do laço exige decisão registrada antes de novo construtor (`CLAUDE.md:212-220`).

- Falhas demonstradas nas portas produtivas, regressões e mistura silenciosa bloqueiam o pouso (`CLAUDE.md:162-170`). [nao verificado]
- A MENOS-E-MAIS exige tratamento do cadastro na origem e aviso simples. Mecanismo novo para casuísmo exige corte Ronald com custo explícito (`CLAUDE.md:175-180`).
- A ENTRADA-DE-OBRA exige comprovar cálculo atual, quantidade afetada e possibilidade de solução na origem (`CLAUDE.md:233-237`). Colaboradores e dias afetados em produção [nao verificado].

A aquisição ordenada das travas precisa ser resolvida nas bordas dos atos existentes. A identificação das filhas legadas exige prova histórica ou resolução administrativa explícita dos casos sem identidade demonstrável (`app/ponto/portas/celula.py:272-293`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178`, `CLAUDE.md:175-180`).

## 20/12 20:47 · sessao deb6d63de2a9 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: lacuna | chamadas=7 | proximo: medir os 31 dias na sombra e consolidar | onde: app/docs/RELATO.md:805, x_4_total.txt:271

## 1. Causa dos 31 dias pendentes

A perda da captura está localizada em `x_1_mede.py:238-304`. Existem três possibilidades:

- Exceção durante a preparação dos insumos ou execução do consumidor.
- Exceção durante a resposta real ou a contraprova de `do_dia`.
- Dia ausente do universo efetivamente visitado pelo consumidor, formado pelos minutos do núcleo e pelos dias bloqueados admitidos na janela.

As duas primeiras possibilidades podem provocar `respostas.clear()`. A terceira deixa `respostas.get(d)` vazio. Os anexos apresentam o mesmo resultado final para ambas as situações. `x_1_mede.py:257-304`, `app/ponto/calculador/alimentacao.py:518-556`

### Diagnóstico individual

| Competência | Colab ID | Data | Causa concreta | Evidência |
|---|---:|---|---|---|
| 10 | 277 | 2026-10-02 | [nao verificado] | x_4_total.txt:4-8 |
| 10 | 277 | 2026-10-18 | [nao verificado] | x_4_total.txt:9-13 |
| 10 | 384 | 2026-09-26 | [nao verificado] | x_4_total.txt:14-18 |
| 10 | 439 | 2026-10-10 | [nao verificado] | x_4_total.txt:19-23 |
| 10 | 516 | 2026-09-22 | [nao verificado] | x_4_total.txt:24-28 |
| 10 | 820 | 2026-10-05 | [nao verificado] | x_4_total.txt:29-33 |
| 10 | 879 | 2026-10-16 | [nao verificado] | x_4_total.txt:34-38 |
| 10 | 922 | 2026-09-26 | [nao verificado] | x_4_total.txt:39-43 |
| 10 | 932 | 2026-10-07 | [nao verificado] | x_4_total.txt:44-48 |
| 10 | 932 | 2026-10-09 | [nao verificado] | x_4_total.txt:49-53 |
| 10 | 932 | 2026-10-15 | [nao verificado] | x_4_total.txt:54-58 |
| 10 | 932 | 2026-10-17 | [nao verificado] | x_4_total.txt:59-63 |
| 10 | 932 | 2026-10-19 | [nao verificado] | x_4_total.txt:64-68 |
| 10 | 944 | 2026-10-11 | [nao verificado] | x_4_total.txt:69-73 |
| 10 | 949 | 2026-10-16 | [nao verificado] | x_4_total.txt:74-78 |
| 10 | 962 | 2026-10-11 | [nao verificado] | x_4_total.txt:79-83 |
| 11 | 81 | 2026-11-11 | [nao verificado] | x_4_total.txt:84-88 |
| 11 | 130 | 2026-10-29 | [nao verificado] | x_4_total.txt:89-93 |
| 11 | 220 | 2026-11-10 | [nao verificado] | x_4_total.txt:104-108 |
| 11 | 250 | 2026-11-06 | [nao verificado] | x_4_total.txt:109-113 |
| 11 | 515 | 2026-10-27 | [nao verificado] | x_4_total.txt:114-118 |
| 11 | 788 | 2026-11-02 | [nao verificado] | x_4_total.txt:119-123 |
| 11 | 820 | 2026-10-28 | [nao verificado] | x_4_total.txt:124-128 |
| 11 | 820 | 2026-11-03 | [nao verificado] | x_4_total.txt:129-133 |
| 11 | 1011 | 2026-11-03 | [nao verificado] | x_4_total.txt:144-148 |
| 12 | 250 | 2026-12-18 | [nao verificado] | x_4_total.txt:149-153 |
| 12 | 282 | 2026-12-08 | [nao verificado] | x_4_total.txt:154-158 |
| 12 | 865 | 2026-12-13 | [nao verificado] | x_4_total.txt:179-183 |
| 12 | 1052 | 2026-12-12 | [nao verificado] | x_4_total.txt:199-203 |
| 12 | 1102 | 2026-12-18 | [nao verificado] | x_4_total.txt:209-213 |
| 12 | 1105 | 2026-12-18 | [nao verificado] | x_4_total.txt:214-218 |

O x_3 conserva os resultados nulos, inclusive em lotes com estado `completo`. O x_6 contém somente os caminhos das quatro chamadas posteriores. Tipo, mensagem e sequência das exceções originais permanecem [nao verificado]. `x_3_lotes_i3.txt:1-41`, `x_6_chamadas.txt:1-8`

**Resultado: 0/31 causas individuais comprovadas.** O atendimento ao limite de dez colaboradores continua [nao verificado]. `CLAUDE.md:233-238`, `x_4_total.txt:271`

## 2. Script completo substituto de `mede.py`

Há um detalhe importante na captura. O consumidor pode falhar enquanto monta os argumentos, antes de chamar `regras.do_dia`. Por isso, cada dia precisa ter sua própria execução protegida, preservando os insumos e a janela integral da competência. `app/ponto/calculador/alimentacao.py:453-490,553-629`

O script abaixo seleciona o dia no laço do consumidor mediante instrumentação em memória. Preserva a chamada original do fechamento, o cálculo das cinco rubricas do motor e o juiz de entrega. `app/ponto/services/fechamento.py:1222-1238,1503-1512`, `app/ponto/services/dia_pago.py:197-208,261-268`, `app/folha/export.py:668-706`

A execução na f21f e a compatibilidade da estrutura do seu consumidor estão [nao verificado]. Mensagens livres de exceção são raspadas quando sua publicação puder expor dados pessoais.

```python
import ast
import hashlib
import inspect
import io
import json
import logging
import math
import re
import signal
import sys
import textwrap

from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime
from unittest.mock import patch


# Interface de x_2_driver.py
MODO = "i3"
ANO = 2026
MES = 10
INICIO = 0
TAMANHO = 50
AGORA_ISO = "2026-12-20T23:01:49.897267+00:00"

ENTRADAS = r"""
"""

# Competencia explicita: a data civil pode pertencer
# ao mes anterior.
# Fonte: x_4_total.txt:4-218.
ALVOS = {
    10: [
        (277, "2026-10-02"),
        (277, "2026-10-18"),
        (384, "2026-09-26"),
        (439, "2026-10-10"),
        (516, "2026-09-22"),
        (820, "2026-10-05"),
        (879, "2026-10-16"),
        (922, "2026-09-26"),
        (932, "2026-10-07"),
        (932, "2026-10-09"),
        (932, "2026-10-15"),
        (932, "2026-10-17"),
        (932, "2026-10-19"),
        (944, "2026-10-11"),
        (949, "2026-10-16"),
        (962, "2026-10-11"),
    ],
    11: [
        (81, "2026-11-11"),
        (130, "2026-10-29"),
        (220, "2026-11-10"),
        (250, "2026-11-06"),
        (515, "2026-10-27"),
        (788, "2026-11-02"),
        (820, "2026-10-28"),
        (820, "2026-11-03"),
        (1011, "2026-11-03"),
    ],
    12: [
        (250, "2026-12-18"),
        (282, "2026-12-08"),
        (865, "2026-12-13"),
        (1052, "2026-12-12"),
        (1102, "2026-12-18"),
        (1105, "2026-12-18"),
    ],
}

HE = {
    "horas_extras_50": "minutos_extra_50",
    "horas_extras_100": "minutos_extra_100",
    "horas_extras_100_feriado": "minutos_extra_100_feriado",
    "horas_extras_50_noturna": "minutos_extra_50_noturna",
    "horas_extras_100_noturna": "minutos_extra_100_noturna",
}

NV = "[nao verificado]"
EPS = 1e-7
MARCA = "destinos_pendentes31_v1"

TODOS = {
    (mes, cid, dia)
    for mes, pares in ALVOS.items()
    for cid, dia in pares
}

TXT_RESOLVIDO = {
    "nao_entregue", "igual", "moveu", "porta_moveu"
}


class Prazo(BaseException):
    pass


class FalhaSonda(Exception):
    pass


def interromper(*_):
    raise Prazo()


def imprimir(rotulo, objeto):
    print(rotulo + json.dumps(
        objeto,
        ensure_ascii=False,
        sort_keys=True,
        allow_nan=False,
    ))


def assinatura(mes):
    return hashlib.sha256(
        json.dumps(sorted(ALVOS[mes])).encode()
    ).hexdigest()


def chave(c):
    return c["mes"], c["colab_id"], c["data"]


def ler_lotes():
    lotes = [
        json.loads(linha.strip()[5:])
        for linha in ENTRADAS.splitlines()
        if linha.strip().startswith("LOTE=")
    ]

    # Os lotes antigos continuam aceitos pelo driver.
    # A consolidacao usa exclusivamente a nova medicao.
    return [
        p for p in lotes
        if p.get("sonda") == MARCA
        and p.get("modo") in ("i3", "main")
    ]


def medidas(h):
    if h is None:
        return {"h": NV, "min": NV, "h+min": NV}

    minutos = h * 60
    inteiro = round(abs(minutos))
    sinal = "-" if minutos < 0 and inteiro else ""

    return {
        "h": round(h, 8),
        "min": round(minutos, 4),
        "h+min": (
            f"{sinal}{inteiro // 60}h{inteiro % 60:02d}"
        ),
    }


def valores(resposta):
    saida = dict.fromkeys(HE)

    for r in HE:
        if (
            resposta is not None
            and r not in resposta.nao_decide
            and r in resposta.valores
        ):
            h = float(resposta.valores[r])

            if math.isfinite(h):
                saida[r] = h

    return saida


def mensagem_segura(exc):
    # Mensagens de autoria desta sonda contem somente
    # textos fixos, sem interpolacao de registros.
    if isinstance(exc, FalhaSonda):
        return str(exc)

    if isinstance(exc, Prazo):
        return "prazo global da sonda"

    mensagem = str(exc).strip()

    seguras = {
        "division by zero",
        "float division by zero",
        "list index out of range",
        "tuple index out of range",
        "canceling statement due to statement timeout",
    }

    if mensagem in seguras:
        return mensagem

    campos = (
        "he_publicada|decisao_intervalo|valores|"
        "nao_decide|dia_da_jornada|periodos|dia|"
        "minutos_base_da_he|pausa_base_da_he_min"
    )

    padroes = (
        rf"do_dia\(\) got an unexpected keyword argument "
        rf"'(?:{campos})'",
        rf"'NoneType' object has no attribute '(?:{campos})'",
        rf"'(?:{campos})'",
    )

    if any(re.fullmatch(p, mensagem) for p in padroes):
        return mensagem

    # Localizacao diagnostica sem imprimir repr de
    # modelos, parametros SQL ou mensagem livre.
    tb = exc.__traceback__

    if tb is not None:
        while tb.tb_next is not None:
            tb = tb.tb_next

        arquivo = tb.tb_frame.f_code.co_filename
        arquivo = arquivo.rsplit("/", 1)[-1]

        return (
            f"{NV} mensagem raspada "
            f"em {arquivo}:{tb.tb_lineno}"
        )

    return f"{NV} mensagem raspada"


def registrar(c, fase, tipo, mensagem):
    c["erros"].append({
        "fase": fase,
        "tipo": tipo,
        "mensagem": mensagem,
    })


def registrar_excecao(c, fase, exc):
    registrar(
        c, fase, type(exc).__name__, mensagem_segura(exc)
    )


def imprimir_erros(c):
    for e in c["erros"]:
        print(
            f"ERRO_DIA {c['colab_id']} {c['data']} "
            f"{e['tipo']} {e['mensagem']} "
            f"(fase={e['fase']})"
        )


def novo_caso(cid, dia):
    return {
        "mes": MES,
        "colab_id": cid,
        "data": dia,
        "escala_id": None,
        "captura": "nao_executado",
        "visitou_do_dia": False,
        "publicacao_capturada": None,
        "main_h": dict.fromkeys(HE),
        "regra_real_h": dict.fromkeys(HE),
        "regra_sem_publicacao_h": dict.fromkeys(HE),
        "erros": [],
    }


def consumidor_de_um_dia(original):
    """
    Recorta a iteracao do consumidor em memoria.

    Conserva data_ini, data_fim, nucleo, CCT, particao FT
    e demais insumos da competencia.

    Referencia da estrutura:
    app/ponto/calculador/alimentacao.py:416-629.
    """
    linhas, primeira = inspect.getsourcelines(original)
    arvore = ast.parse(textwrap.dedent("".join(linhas)))

    if len(arvore.body) != 1:
        raise FalhaSonda("estrutura do consumidor desconhecida")

    funcao = arvore.body[0]

    if (
        not isinstance(funcao, ast.FunctionDef)
        or funcao.decorator_list
        or original.__code__.co_freevars
    ):
        raise FalhaSonda("estrutura do consumidor desconhecida")

    lacos = [
        no for no in funcao.body
        if isinstance(no, ast.For)
        and any(
            isinstance(x, ast.Call)
            and isinstance(x.func, ast.Attribute)
            and x.func.attr == "do_dia"
            for x in ast.walk(no)
        )
    ]

    if len(lacos) != 1:
        raise FalhaSonda("laco diario do consumidor indeterminado")

    laco = lacos[0]

    if (
        not isinstance(laco.target, ast.Tuple)
        or len(laco.target.elts) != 2
        or not isinstance(laco.target.elts[0], ast.Name)
    ):
        raise FalhaSonda("chave diaria do consumidor indeterminada")

    variavel = laco.target.elts[0].id

    guarda = ast.parse(
        f"if {variavel} not in "
        "(_sonda_dia, _sonda_dia.isoformat()):\n"
        "    continue\n"
    ).body[0]

    ast.increment_lineno(guarda, laco.lineno - 1)
    laco.body.insert(0, guarda)

    funcao.args.kwonlyargs.append(
        ast.arg(arg="_sonda_dia")
    )
    funcao.args.kw_defaults.append(None)

    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, primeira - 1)

    globais = dict(original.__globals__)

    exec(
        compile(
            arvore,
            original.__code__.co_filename,
            "exec",
        ),
        globais,
    )

    return globais[original.__name__]


def comparar_txt(colab, registro, fechamentos):
    from colaboradores.models import Colaborador

    from folha.export import (
        classificar_export,
        montar_linhas_export,
        partes_da_linha,
    )
    from folha.services.vigia_txt import diff_de_linhas

    # Matricula usada internamente pelo comparador do TXT.
    mat = (colab.codigo_dominio or "").strip().zfill(10)

    codigos = [
        (codigo or "").strip().zfill(10)
        for codigo in Colaborador.objects.filter(
            empresa_id=colab.empresa_id
        ).values_list("codigo_dominio", flat=True)
    ]

    if not colab.codigo_dominio or codigos.count(mat) != 1:
        return {"estado": "matricula_indeterminada"}

    itens = classificar_export(
        colab.empresa, MES, ANO,
        fechamentos=fechamentos,
    )

    linhas, _ = montar_linhas_export(
        colab.empresa, MES, ANO,
        itens=itens,
        fechamentos=fechamentos,
    )

    diff = diff_de_linhas(
        registro.conteudo, linhas, itens=itens
    )

    if diff["desconhecidas"] or diff["datas_sem_dono"]:
        return {"estado": "layout_indeterminado"}

    def matriculas(ls):
        encontrados = set()

        for linha in ls:
            p = partes_da_linha(linha)

            if p and p["reg"] == "10":
                encontrados.add(p["matricula"])

        return encontrados

    antigas = matriculas(
        (registro.conteudo or "").splitlines()
    )
    atuais = matriculas(linhas)

    porta = next(
        (
            x["lado"] for x in diff["porta_moveu"]
            if x["matricula"] == mat
        ),
        None,
    )

    moveu = any(
        x["matricula"] == mat
        for x in diff["valor_moveu"]
    )

    datas_moveu = any(
        x["matricula"] == mat
        for x in diff["datas_por_chave"]
    )

    if porta:
        estado = "porta_moveu"
    elif mat in antigas and mat in atuais:
        estado = "moveu" if moveu or datas_moveu else "igual"
    else:
        estado = "ausente_dos_dois_txt"

    return {
        "estado": estado,
        "porta": porta,
        "datas_moveu": datas_moveu,
    }


def conferir_entrega(cid, mensal, casos):
    from django.db import transaction
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from folha.export import competencia_entregue, hash_do_txt

    t = {
        "mes": MES,
        "colab_id": cid,
        "entregue": None,
        "exportacao_id": None,
        "gravado": {"estado": NV},
        "recalculado": {"estado": NV},
    }

    try:
        with transaction.atomic():
            colab = Colaborador.objects.select_related(
                "empresa"
            ).get(pk=cid)

            reg = competencia_entregue(
                colab.empresa_id, MES, ANO, registro=True
            )

            t["entregue"] = reg is not None
            t["exportacao_id"] = reg.pk if reg else None

            if reg is None:
                t["gravado"] = {"estado": "nao_entregue"}
                t["recalculado"] = {"estado": "nao_entregue"}
                return t

            valido = (
                bool(reg.conteudo or not reg.total_linhas)
                and (
                    not reg.hash_sha256
                    or hash_do_txt(reg.conteudo or "")
                    == reg.hash_sha256
                )
            )

            if not valido:
                t["gravado"] = {
                    "estado": "conteudo_indeterminado"
                }
                t["recalculado"] = {
                    "estado": "conteudo_indeterminado"
                }
                return t

            gravados = list(
                FechamentoMensal.objects.filter(
                    colaborador_id=cid,
                    ano=ANO,
                    mes=MES,
                ).select_related("colaborador")
            )

            fontes = {
                "gravado": gravados,
                "recalculado": (
                    [mensal] if mensal is not None else None
                ),
            }

            for fonte, fotos in fontes.items():
                if fotos is None:
                    continue

                try:
                    with transaction.atomic():
                        t[fonte] = comparar_txt(
                            colab, reg, fotos
                        )

                except Exception as exc:
                    t[fonte] = {"estado": "erro_comparacao"}

                    for c in casos:
                        registrar_excecao(
                            c, "txt_" + fonte, exc
                        )

    except Exception as exc:
        for c in casos:
            registrar_excecao(c, "entrega", exc)

    return t


def executar(agora):
    from django.db import connection, transaction
    from django.utils import timezone

    from ponto.services import fechamento as F
    from ponto.calculador import regras as R
    from ponto.calculador import alimentacao as A
    from ponto.services.dia_pago import dobra_da_folga_feriado

    por_colab = defaultdict(list)

    for cid, dia in ALVOS[MES]:
        por_colab[cid].append(novo_caso(cid, dia))

    ids = sorted(por_colab)

    if not 0 <= INICIO <= len(ids) or TAMANHO <= 0:
        raise FalhaSonda("fatia invalida")

    fim = min(INICIO + TAMANHO, len(ids))
    fatia = ids[INICIO:fim]

    pacote = {
        "sonda": MARCA,
        "modo": MODO,
        "ano": ANO,
        "mes": MES,
        "agora": agora.isoformat(),
        "estado": "parcial_erro",
        "universo": len(ids),
        "assinatura": assinatura(MES),
        "inicio": INICIO,
        "fim": fim,
        "casos": [
            c for cid in fatia for c in por_colab[cid]
        ],
        "apurados": 0,
        "mensais_lidos": 0,
        "txt": [],
    }

    particionar_real = R.particionar_ft
    do_dia_real = R.do_dia
    capturados = set()
    consumidor = None

    def regra(c, colab, resultado, particao, cache, loc):
        d = date.fromisoformat(c["data"])
        ini, fim = loc["_data_ini"], loc["_data_fim"]

        if not ini <= d <= fim:
            raise FalhaSonda("dia fora da janela da competencia")

        fase = "insumos_competencia"

        def observar_dia(**kw):
            nonlocal fase

            if kw.get("dia") != d:
                raise FalhaSonda("consumidor chamou dia diverso")

            c["visitou_do_dia"] = True
            publicada = kw.get("he_publicada") is not None [nao verificado]
            c["publicacao_capturada"] = publicada [nao verificado]

            fase = "regra_real"
            real = do_dia_real(**kw)
            c["regra_real_h"] = valores(real)

            fase = "regra_sem_publicacao"
            sem = (
                do_dia_real(**dict(kw, he_publicada=None))
                if publicada else real [nao verificado]
            )

            c["regra_sem_publicacao_h"] = valores(sem)
            fase = "consumidor"

            return real

        try:
            insumos = A.insumos_do_calculador(
                colab, resultado, ini, fim,
                celulas=loc["_cels_lote"],
            )

            fase = "consumidor"

            with patch.object(R, "do_dia", observar_dia):
                respostas = consumidor(
                    colab,
                    resultado,
                    ini,
                    fim,
                    insumos=insumos,
                    celulas=loc["_cels_lote"],
                    certa_cache=dict(cache),
                    tipo_escala=loc["tipo_escala"],
                    escala_colaborador=loc["esc"],
                    feriados=loc["feriados"],
                    part

[truncado em 20000 de 35143 caracteres]

## 20/12 20:43 · sessao 73ecf4c18106 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: corrigir a ordem das travas e a identificação das filhas legadas | onde: app/ponto/portas/celula.py:280

## 1. Bloqueios

### B1 — BLOQUEIA: espera circular entre Empresa e célula

Confirmado o achado do construtor. Dois atos acessíveis pelas telas de produção permitem esta sequência, sobre uma mesma célula futura gerada, em competência aberta.

| Ato A — salvar calendário | Ato B — feriado vira trabalho |
|---|---|
| Trava a célula. `app/ponto/services/cadastro_futuro.py:32` | Trava a Empresa. `app/ponto/portas/celula.py:731` |
| Solicita a Empresa. `app/ponto/portas/celula.py:281` | Solicita a célula. `app/ponto/portas/celula.py:761` |

O ato A chega pela tela `app/escala/views.py:591`, passando pelo atomic de `app/escala/folgas.py:627` e pela seleção travada de `app/escala/folgas.py:671`. O ato B chega por `app/ponto/views.py:3649`.

A espera circular existe mesmo sem cobrança viva. Adquirir somente a trava adicional da Empresa, conforme D1 ajustada, continua compatível com a necessidade de adquiri-la antes da célula. `app/ponto/portas/celula.py:276-293`

### B2 — BLOQUEIA: transferência durante regeneração composta

A regeneração composta sem cobrança toma a Empresa, relê a filiação e consulta K9, mas dispensa a trava do colaborador. `app/ponto/portas/celula.py:272-293`

Contraexemplo concreto:

1. O calendário regenera amanhã de um colaborador da empresa A, cuja competência está aberta.
2. Depois da leitura de K9, o cadastro transfere o colaborador para B, cuja competência está paga.
3. A transferência consegue confirmar, pois sua porta trava o colaborador e salva o cadastro. `app/colaboradores/services/colaborador.py:84-91` `app/colaboradores/services/colaborador.py:152-161`
4. A regeneração conserva `_exp` da empresa A e reescreve o DNA. `app/ponto/portas/celula.py:349-370`

A própria tela permite alterar essa filiação. `app/colaboradores/views.py:1432` `app/colaboradores/views.py:1461`

D1 precisa ser preservada mediante serialização da transferência com a guarda da Empresa. O caminho atual permite alterar uma célula cuja competência da filiação corrente está paga.

### B3 — BLOQUEIA: publicador adquire Empresas fora da ordem global [nao verificado]

O publicador adquire Empresas em ordem crescente, depois colaboradores e, finalmente, Empresas descobertas na releitura. `app/holerite/management/commands/processar_lote_holerite.py:138-145`

Isso permite dois ciclos.

- **Empresa × Colaborador.** O publicador seleciona C na empresa A. Uma transferência confirma C na empresa B. O publicador trava A e C. Uma edição trava B e espera C. O publicador relê C e espera B. `app/holerite/management/commands/processar_lote_holerite.py:139-145` `app/ponto/portas/celula.py:726-736`
- **Empresa × Empresa.** Considere empresas 2 e 3. O lote A seleciona um titular da 3, transferido para a 2 antes da trava do dono. A trava inicial fica na 3. O lote B, com titulares distintos das empresas 2 e 3, trava a 2 e espera a 3. O lote A solicita a 2 na segunda aquisição. `app/holerite/management/commands/processar_lote_holerite.py:139-145`

O segundo ciclo permanece possível com lotes multiempresa e titulares distintos. A ordenação individual dos dois conjuntos permite uma aquisição global decrescente.

Há uma consequência adicional. Os documentos já podem estar confirmados pelo atomic do motor quando o publicador entra no atomic final. Se este sofrer deadlock, o carimbo do lote pode ficar ausente apesar dos documentos existentes. `app/holerite/motor.py:409-411` `app/holerite/management/commands/processar_lote_holerite.py:124-147`

### B4 — BLOQUEIA: identidade legada inferida pelo nome atual

O reconhecimento usa a unicidade do nome no cadastro corrente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-175`

Contraexemplos:

- **Supressão silenciosa.** A filha antiga diz `Pessoa A: 25/10`. Seu titular passa a se chamar Pessoa B. Outro colaborador passa a se chamar Pessoa A e entra no beco em 25/10. O nome é atualmente único e a filha necessária é suprimida.
- **Duplicação.** Dois colaboradores passam a ter o mesmo nome. A filha legada deixa de ser reconhecida. O titular original recebe novamente uma filha pelo dia já pautado.
- **Renomeação simples.** O titular muda de nome e recebe novamente os dias da filha antiga.

A alteração de nome existe na tela de cadastro. `app/colaboradores/views.py:1430` A regra de deduplicação responsável pelos três casos está em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178`.

A segunda execução é idempotente para as novas filhas identificadas por `col<ID>`. Isso não recupera a identidade histórica das filhas legadas.

### B5 — BLOQUEIA: abandono consulta K10 com filiação anterior

O comando materializa candidatos, trava as Empresas daqueles objetos e posteriormente consulta K10 com `colab.empresa_id` da seleção original. A leitura e a criação da ausência usam esse cadastro carregado. `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105`

Contraexemplo: candidato transferido de A aberta para B paga entre a seleção e a aquisição das travas. O pagamento consultado continua sendo o de A, permitindo alcançar a criação da falta adicional que K10 deveria vetar.

A transferência está disponível pela porta de cadastro e o comando de abandono dispõe de `--apply`. `app/colaboradores/views.py:1432-1461` `app/ponto/management/commands/marcar_abandono_provisorio.py:18-20`

## 2. Certificação das portas

| Porta | Resultado |
|---|---|
| Edição | K9 passou para dentro do atomic, após releitura da filiação. A aquisição tardia de Empresa ainda permite inversão. `app/ponto/portas/celula.py:722-738` |
| Regeneração autônoma | Toma Empresa e colaborador, relê a empresa e consulta K9. `app/ponto/portas/celula.py:272-293` |
| Regeneração composta | Guarda parcialmente corrigida. Permanecem B1 e B2. |
| Reversão | Consulta K9 dentro do atomic. O UPDATE condicional preserva a proteção contra reversão de uma fotografia superada. `app/ponto/portas/celula.py:1381-1408` |
| Tela de feriado | Delega à edição e reconfirma a condição de folga sob a trava da célula. `app/ponto/views.py:3649` `app/ponto/portas/celula.py:761-763` |
| Pauta | Relê Empresa, atividade, filiação e beco sob E → C. A falha remanescente está na identidade legada. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105-132` |
| Admin da marca | As escritas convergem para `marcar` e `desfazer`, que tomam a Empresa. `app/folha/admin.py:48-56` `app/folha/services/competencia_paga.py:101-144` |
| Reata | Reconfirma pai, cadastro, competência aberta e perguntas antes da costura. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112-137` |
| Publicador | Serializa K9 no caso de filiação estável. Permanece B3. | [nao verificado]

A cabeça corrente feita pelo DP é preservada. A consulta inclui pautas feitas, seleciona a cabeça existente e escreve somente as novas filhas. `app/pautas/models.py:60-64` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-148` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`

A correspondência exata com os quatro bloqueios numerados de `x_3` ficou [nao verificado], pois seu conteúdo não consta do recorte recebido.

## 3. Publicador e leitores de dinheiro [nao verificado]

O caminho de seleção dos titulares e gravação dos PDFs antecede as novas travas. O documento mantém a empresa impressa no PDF. `app/holerite/motor.py:489-513`

O carimbo `publicado_em` do lote já existia no contexto do diff fornecido. A alteração acrescenta espera antes desse carimbo. `app/holerite/management/commands/processar_lote_holerite.py:138-147`

A tela dos próprios holerites consulta os documentos diretamente. Consequentemente, eles podem estar visíveis enquanto o lote ainda aguarda a trava para concluir sua publicação. `app/holerite/views.py:1225-1227`

A resposta de `exportada` continua vindo de K6. O marco `paga` continua lendo os holerites de lotes carimbados. `app/ponto/services/fechamento.py:1911-1923`

Alteração efetiva de valores monetários em produção [nao verificado].

### F1 — FILA: consumidor legado de pagamento

`materializar_turnos` utiliza os marcos `exportada` e `paga` para recusar o backfill. Uma empresa com marca externa ativa, sem TXT e sem holerite publicado, recebe K10 verdadeiro e passa por essa guarda legada. `app/ponto/management/commands/materializar_turnos.py:37-48` `app/ponto/services/fechamento.py:1916-1919`

É um comando avulso sob ordem. `app/config/crons.py:1519` A inclusão desse consumidor no escopo D1–D6 ficou [nao verificado].

## 4. REDs, mutantes e sentinela m9

Os sete testes novos são localizáveis: [nao verificado]

| Testes | Comportamento exigido | [nao verificado]
|---|---|
| T8a | A marca concorrente espera a regeneração composta, sem trava adicional do colaborador. `app/folha/tests/test_consumidores_competencia_paga.py:1075-1097` |
| T8b × 3 | Edição, regeneração autônoma e reversão consultam a empresa transferida. `app/folha/tests/test_consumidores_competencia_paga.py:1140` `app/folha/tests/test_consumidores_competencia_paga.py:1163` `app/folha/tests/test_consumidores_competencia_paga.py:1179` |
| T8c × 2 | Complementação da pauta corrente e reconhecimento da filha legada. `app/folha/tests/test_consumidores_competencia_paga.py:607` `app/folha/tests/test_consumidores_competencia_paga.py:672` |
| T8d | Publicador espera a Empresa do titular e a edição posterior encontra K9 fechada. `app/folha/tests/test_consumidores_competencia_paga.py:1195-1236` |

**A espera concorrente tem mordida.** O teste exige PIDs distintos, observa o PID bloqueador via `pg_blocking_pids`, confere a tabela Empresa no SQL bloqueado e exige o registro da trava. Uma execução em que o escritor simplesmente termine antes não satisfaz esses asserts. `app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`

Os testes possuem limites de espera, portanto a estabilidade temporal absoluta ficou [nao verificado]. Eles exercitam a serialização em uma direção, deixando sem testemunha os ciclos de B1 e B3. [nao verificado]

O T8d substitui o motor por um dublê e prepara os documentos antecipadamente. Assim, certifica a fase final do publicador. `app/folha/tests/test_consumidores_competencia_paga.py:1208-1223`

Os sete REDs terem falhado pelo motivo exato e os oito mutantes terem morrido pelos respectivos asserts ficaram [nao verificado]. A nota fornecida informa o resultado agregado, mas o placar detalhado `x_7` está ausente do recorte.

**Sentinela da m9 — procedente.** `_TravaDaEntrega` representa a aquisição da Empresa na transação e seu callback retorna `None`. O callback do E2 executa a rejunção e a reavaliação. São responsabilidades distintas. `app/folha/export.py:582-618` `app/ponto/portas/celula.py:625-639`

A m9 exige exatamente dois callbacks, identifica o sentinela, confere a Empresa e executa ambos sob o teto de quatro consultas. Isso preserva a mordida do teste de custo. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

A contagem alcança o custo dos callbacks. O custo da aquisição da trava ocorre antes desse trecho medido.

## 5. Juízes e conclusão

K10 compõe K6 com a marca ativa e K9 acrescenta a autoridade individual do holerite. A eleição do TXT continua centralizada. `app/folha/services/competencia_paga.py:52-69` `app/folha/export.py:728-739`

A guarda de pagamento tem origem definida. As lacunas verificadas estão na serialização, na identidade histórica da pauta e no cadastro carregado pelo abandono.

Superação integral das classes de órfão e derivação paralela da obra inteira, resultado da suíte e estado real da produção [nao verificado]. [nao verificado]

**Parecer: m9 reprovada pelos cinco bloqueios acima.**

## 20/12 20:41 · sessao 48e2c182df2a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: lacuna | proximo: executar a sonda aud.py abaixo | onde: app/ponto/services/veredito_celula.py:534

## 1. Formato histórico

A cópia não contém `.git`. Os comandos `git log` e `git blame` retornaram `not a git repository`. Histórico e commits [nao verificado]. [nao verificado]

| Evidência | Referência |
|---|---|
| O BUG 120 documenta a mudança da identificação do ato para o texto da descrição. | `app/ponto/services/veredito_celula.py:531-536` |
| A descrição atual contém veredito, ID do colaborador, data e ações. | `app/ponto/services/veredito_celula.py:535` |
| O JSON atual contém `veredito`, `acoes` e `erros`. | `app/ponto/services/veredito_celula.py:536` |
| A cópia congelada da c11 já contém o formato atual. | `app/chamados/tests/e4b_c12_base.json:30` |
| O leitor canônico reconhece o ato do Resolver pela presença de `acoes` e identifica seu dia pelo vínculo com a célula. | `app/chamados/juizes.py:1473-1484` |
| As outras duas gravações da mesma ação pertencem à lavra. | `app/ponto/portas/celula.py:1719-1738` |

**Formato exato anterior da descrição, chaves anteriores do JSON e commit da mudança** [nao verificado]. [nao verificado]

A sonda recupera a identidade dos candidatos pela associação `LogAuditoria.objeto_id → CelulaDia.pk → (colaborador_id, data)`, seguindo o leitor canônico. Células ausentes ou posteriores ao ato impedem a conclusão. `app/chamados/juizes.py:1473-1484`, `app/escala/models.py:1839-1843`, `app/escala/models.py:1860`.

## 2. Sonda aud.py

Preserva o envelope da x_1 fornecida e a competência definida pela empresa (`app/ponto/janelas.py:22-60`). A correspondência integral da coorte original permanece [nao verificado], pois o x_2 fornece somente sua quantidade e três PKs.

```python
import datetime as dt
import hashlib
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.medida_turno_do_par import censo
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia

from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    dia_do_fato,
    pergunta_respondida,
    pergunta_viva,
)
from chamados.models import (
    ChamadoColaborador,
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.reconciliador import turnos_abertos_de
from chamados.services import materializacao
from chamados.services.disputa_emissao import (
    chamado_orfao_e_regularizavel,
)

from ponto import janelas
from ponto.models import Batida, FechamentoMensal, TurnoMaterializado
from ponto.propositor import dia_posicional_completo
from ponto.services.simular_dia import grade_dia, dia_perfeito
from ponto.services.veredito_celula import _marcos_do_dia, _abs_marcos
from ponto.turnos import dia_do_turno_da_batida


ANO = 2026
MESES = (10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
UM_DIA = dt.timedelta(days=1)
PRAZO = 420
MAX_IDS_ERRO = 3000

ESPERADAS = 381
AMOSTRA_X2 = {18701, 22186, 22189}
ATOS_X2 = {10: 311, 11: 203, 12: 16}
PARCIAIS_X2 = {10: 0, 11: 0, 12: 0}

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()

# app/ponto/services/veredito_celula.py:534-536
RE_AUDITORIA = re.compile(
    r"^veredito \S+ do colab #(\d+) em "
    r"(\d{4}-\d{2}-\d{2}):"
)

CHAVES = (
    "D1_atos_auditados",
    "D1_parcial",
)

MOTIVOS = (
    "sem_celula",
    "celula_posterior_ao_ato",
    "b",
    "c",
    "e",
)

# app/ponto/services/veredito_celula.py:536-544
# app/ponto/portas/celula.py:1719-1738
CHAVES_PUBLICAVEIS = {
    "veredito", "acoes", "erros", "via",
    "protestos", "status_dia", "ok",
    "datas_aviso_abono",
}

PONTUACAO = set(
    """ !"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~"""
)


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


motivos = Counter({m: 0 for m in MOTIVOS})
desfechos = Counter()
amostras = {m: [] for m in MOTIVOS}

formas = Counter()
pk_por_forma = defaultdict(list)
grupos_chaves = Counter()
candidatos = []
pks_candidatos = set()

erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
contexto = [0, "inicio"]

cortes = {}
periodos = {}
fechamentos = {}
universo = defaultdict(Counter)
minutos = {}

total_colabs = 0
auditorias_lidas = 0
fim_auditoria = False
fim_classificacao = False
fim_normal = False
interrupcao = 0


def nova_metrica():
    return {
        "colabs": set(),
        "dias_fato": set(),
        "registros": set(),
    }


metricas = defaultdict(nova_metrica)


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1

    if len(erros_colab) + sum(motivos.values()) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto

        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()

    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def forma(texto):
    partes = []

    for ch in (texto or "")[:80]:
        if ch.isnumeric():
            partes.append("9")
        elif ch.isalpha():
            partes.append("a")
        elif ch.isspace():
            partes.append(" ")
        elif ch in PONTUACAO:
            partes.append(ch)
        else:
            partes.append("?")

    return "".join(partes)


def chave_publicavel(chave):
    if chave in CHAVES_PUBLICAVEIS:
        return chave
    return "forma:" + forma(chave)


# app/ponto/janelas.py:36-45
def competencia(cid, dia):
    if dia is None:
        return None

    fim = janelas.periodo_apuracao_atual(
        dia, cortes[cid]
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.month
    return None


def carregar_universo():
    global total_colabs, fechamentos

    cols = list(
        Colaborador.objects
        .select_related("empresa", "usuario")
        .order_by("pk")
    )
    total_colabs = len(cols)

    # app/ponto/janelas.py:22-60
    for c in cols:
        cid = c.pk
        corte = janelas.corte_da_empresa(c.empresa)
        cortes[cid] = corte

        periodos[cid] = {
            mes: janelas.periodo_apuracao(mes, ANO, corte)
            for mes in MESES
        }

        for mes, (ini, fim) in periodos[cid].items():
            universo[mes]["colabs_existentes"] += 1
            universo[mes]["colab_dias_calendario"] += (
                fim - ini
            ).days + 1

    fechamentos = {
        (cid, ano, mes): status
        for cid, ano, mes, status in (
            FechamentoMensal.objects.filter(
                Q(ano=ANO, mes__in=MESES)
                | Q(ano=ANO + 1, mes=1)
            ).values_list(
                "colaborador_id", "ano", "mes", "status"
            )
        )
    }

    for (cid, ano, mes), status in fechamentos.items():
        if ano == ANO and mes in MESES and status == "exportado":
            universo[mes]["colabs_com_exportada_hoje"] += 1

    return {c.pk: c for c in cols}


def registrar(mes, chave, cid, dia, pk):
    m = metricas[(mes, chave)]
    m["colabs"].add(cid)
    m["dias_fato"].add((cid, dia))
    m["registros"].add(pk)


def carregar_auditorias():
    global fim_auditoria, auditorias_lidas

    # Mesmo filtro e motivo (a) da x_1 fornecida.
    qs = LogAuditoria.objects.filter(
        acao="veredito_celula",
        modelo="CelulaDia",
    ).order_by("pk").values_list(
        "pk", "descricao", "valor_depois",
        "objeto_id", "criado_em",
    )

    for pk, descricao, depois, oid, criado in qs.iterator(
        chunk_size=500
    ):
        contexto[:] = [0, "auditoria"]
        auditorias_lidas += 1

        if RE_AUDITORIA.match(descricao or ""):
            continue

        if not isinstance(depois, dict) or "acoes" not in depois:
            continue

        f = forma(descricao)
        formas[f] += 1

        if len(pk_por_forma[f]) < 3:
            pk_por_forma[f].append(pk)

        grupos_chaves[tuple(sorted(depois))] += 1

        candidatos.append((pk, oid, criado, depois))
        pks_candidatos.add(pk)

    fim_auditoria = True


def carregar_celulas():
    # app/chamados/juizes.py:1473-1484
    ids = sorted({
        oid for _, oid, _, _ in candidatos
        if isinstance(oid, int) and oid > 0
    })

    return {
        pk: (cid, dia, gerada)
        for pk, cid, dia, gerada in (
            CelulaDia.objects.filter(pk__in=ids)
            .values_list(
                "pk", "colaborador_id", "data", "gerada_em"
            )
        )
    }


def classificar(pk, oid, criado, depois, celulas):
    cid = 0

    try:
        # Assinatura do Resolver:
        # app/chamados/juizes.py:1476-1479.
        # Identidade pela celula: linhas 1473-1484.
        cel = celulas.get(oid)

        if cel is None:
            return "sem_celula", cid

        cid, dia, gerada = cel

        # app/escala/models.py:1860
        if gerada > criado:
            return "celula_posterior_ao_ato", cid

        if cid not in cortes:
            return "b", cid

        mes = competencia(cid, dia)

        if mes is None:
            return "fora_competencia", cid

        if (
            not isinstance(depois.get("acoes"), list)
            or not isinstance(depois.get("erros"), list)
        ):
            return "c", cid

        # Mesmo criterio D1 da x_1.
        # app/ponto/services/veredito_celula.py:487-536
        parcial = bool(depois["acoes"] and depois["erros"])

        registrar(mes, "D1_atos_auditados", cid, dia, pk)

        if parcial:
            registrar(mes, "D1_parcial", cid, dia, pk)

        return "aceita_D1", cid

    except Exception:
        return "e", cid


def classificar_candidatos(celulas):
    global fim_classificacao

    for pk, oid, criado, depois in candidatos:
        contexto[:] = [0, "classificacao"]

        motivo, cid = classificar(
            pk, oid, criado, depois, celulas
        )

        desfechos[motivo] += 1

        if motivo in MOTIVOS:
            motivos[motivo] += 1

            if len(amostras[motivo]) < 3:
                amostras[motivo].append(pk)

            erro(cid, "classificacao")

    fim_classificacao = True


def medir_minutos(colaboradores):
    # app/escala/utils.py:2395
    dias = set()

    for mes in MESES:
        dias.update(
            metricas[(mes, "D1_parcial")]["dias_fato"]
        )

    for cid, dia in sorted(dias):
        contexto[:] = [cid, "minutos"]

        try:
            minutos[(cid, dia)] = minutos_previstos_do_dia(
                colaboradores[cid], dia
            )
        except Exception:
            erro(cid, "minutos")


def resumir(mes, chave):
    m = metricas.get((mes, chave), nova_metrica())
    dias = m["dias_fato"]

    r = {
        "colabs": len(m["colabs"]),
        "dias_fato": len(dias),
        "dias_referencia": len(dias),
        "registros": len(m["registros"]),
        "sem_dia_forte": 0,
        "dias_em_exportada_hoje": sum(
            fechamentos.get((cid, ANO, mes)) == "exportado"
            for cid, dia in dias
        ),
    }

    if chave == "D1_parcial":
        conhecidos = dias.intersection(minutos)

        r.update({
            "minutos_previstos_medidos": sum(
                minutos[d] for d in conhecidos
            ),
            "dias_com_minutos_medidos": len(conhecidos),
            "dias_sem_medida_minutos": len(dias - conhecidos),
        })

    return r


signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, PRAZO)

try:
    with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
        with timezone.override(TZ):
            with connection.execute_wrapper(so_select):
                contexto[:] = [0, "ambiente"]

                with connection.cursor() as cur:
                    cur.execute(
                        "SELECT current_user, current_schema(), "
                        "current_setting('transaction_read_only')"
                    )
                    role, schema, leitura = cur.fetchone()

                    if (
                        role != "leitor"
                        or schema != "juliani"
                        or leitura != "on"
                    ):
                        raise RuntimeError("Ambiente invalido")

                    cur.execute(
                        "SELECT set_config("
                        "'statement_timeout', '8000', false)"
                    )
                    cur.execute(
                        "SELECT set_config("
                        "'lock_timeout', '2000', false)"
                    )

                contexto[:] = [0, "universo"]
                colaboradores = carregar_universo()

                contexto[:] = [0, "auditoria"]
                carregar_auditorias()

                contexto[:] = [0, "celulas"]
                celulas = carregar_celulas()

                contexto[:] = [0, "classificacao"]
                classificar_candidatos(celulas)

                contexto[:] = [0, "minutos"]
                medir_minutos(colaboradores)

                fim_normal = True

except PrazoAtingido:
    interrupcao = 1
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

except LimiteErros:
    interrupcao = 2

except Exception:
    interrupcao = 3
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)


coorte_compativel = (
    fim_auditoria
    and len(pks_candidatos) == ESPERADAS
    and AMOSTRA_X2.issubset(pks_candidatos)
)

classificadas = (
    desfechos["aceita_D1"]
    + desfechos["fora_competencia"]
)

completa = int(
    fim_normal
    and fim_classificacao
    and coorte_compativel
    and classificadas == ESPERADAS
    and not erros_colab
)

saida = {
    "data_consulta": HOJE.isoformat(),
    "segundos": round(time.monotonic() - INICIO, 2),
    "completa": completa,
    "interrupcao": interrupcao,
    "universo_colabs": total_colabs,
    "varredura_auditoria_completa": int(fim_auditoria),
    "auditorias_lidas": auditorias_lidas,
    "candidatos_esperados": ESPERADAS,
    "candidatos_encontrados": len(pks_candidatos),
    "amostra_x2_presente": int(
        AMOSTRA_X2.issubset(pks_candidatos)
    ),
    "coorte_compativel_x2": int(coorte_compativel),
    "candidatos_classificados": classificadas,
    "candidatos_pendentes": (
        len(pks_candidatos) - classificadas
    ),
    "desfechos_candidatos": dict(desfechos),
    "auditorias_por_motivo_pendente": dict(motivos),
    "pk_por_motivo": amostras,
    "erros_quantidade": sum(erros_colab.values()),
    "colabs_com_erro": sum(cid != 0 for cid in erros_colab),
    "erros_por_etapa": dict(erros_etapa),
    "avisos_internos_por_etapa": dict(avisos_internos),
    "formas_descricao": [
        {
            "forma": f,
            "quantidade": quantidade,
            "pks": pk_por_forma[f],
        }
        for f, quantidade in sorted(formas.items())
    ],
    "grupos_chaves_valor_depois": [
        {
            "chaves": sorted(
                chave_publicavel(chave) for chave in chaves
            ),
            "quantidade": quantidade,
        }
        for chaves, quantidade in sorted(grupos_chaves.items())
    ],
    "competencias": {},
}

total_parciais = 0

for mes in MESES:
    medidas = {
        chave: resumir(mes, chave)
        for chave in CHAVES
    }

    atos_adicionais = medidas["D1_atos_auditados"]["registros"]
    parciais_adicionais = medidas["D1_parcial"]["registros"]

    atos_somados = ATOS_X2[mes] + atos_adicionais
    parciais_somados = PARCIAIS_X2[mes] + parciais_adicionais

    total_parciais += parciais_somados

    saida["competencias"][f"{ANO}-{mes:02d}"] = {
        "universo_limite_superior": dict(universo[mes]),
        "medidas_381": medidas,
        "D1_atos_auditados_somados_x2": atos_somados,
        "D1_parcial_somados_x2": parciais_somados,
        "minutos_efetivamente_corrigidos": None,
        "exportacoes_comprovadamente_erradas": None,
    }

if coorte_compativel and total_parciais > 0:
    saida["D1_jan4"] = "entra"
elif completa:
    saida["D1_jan4"] = "sai"
else:
    saida["D1_jan4"] = "pendente"

print(json.dumps(
    saida,
    ensure_ascii=True,
    separators=(",", ":"),
    sort_keys=True,
))
```

A recuperação pelo vínculo atual da célula fundamenta-se em `app/chamados/juizes.py:1473-1484`. Sua cobertura das 381 auditorias e a execução da sonda permanecem [nao verificado].

## 3. Critério de saída da jan4

| Competência | Atos x_2 fornecidos | Parciais x_2 fornecidos |
|---|---:|---:|
| 10/2026 | 311 | 0 |
| 11/2026 | 203 | 0 |
| 12/2026 | 16 | 0 |

Fonte: x_2 fornecido. Reprodução independente [nao verificado].

- **Sai:** `completa=1` e zero parciais nas três competências após incorporar as 381.
- **Entra:** pelo menos um parcial encontrado nas três competências.
- **Pendente:** zero parciais encontrados com classificação incompleta.

A condição de parcial permanece `bool(acoes and erros)`, conforme a medida D1 fornecida e `app/ponto/services/veredito_celula.py:487-536`.

**Situação definitiva de D1 na jan4:** [nao verificado].

## 20/12 20:40 · sessao c5f27a707eb5 · O38 · verificador · origem=Code

RESUMO: bloqueia 3, fila 4 | proximo: corrigir os motivos pelo estado final e preservar os detalhes do recibo | onde: app/chamados/services/validacao.py:1306,1314,1326

## 1. Bloqueios

### B1 — O aviso pode conservar uma causa superada por outro administrador

A dz10 atualiza a causa da irmã quando uma **nova tentativa do próprio clique** devolve outro erro. Na releitura final, verifica se a irmã continua sem materialização, mas recupera a causa exclusivamente do mapa acumulado. O motivo persistido mais recente não participa dessa decisão. `app/chamados/services/validacao.py:1256,1306-1307`.

**Contraexemplo pelo inline e pelo lote:**

1. Partir do cenário do RED da mudança de causa, com duas perguntas selecionadas, A e B, e uma irmã C anteriormente validada, com divergência de data e competência aprovada. `app/chamados/tests/test_validar_diz_o_desfecho.py:526-540`.
2. Validar A. A tentativa de materializar C registra `DATA_EM_DISPUTA`. `app/chamados/services/materializacao.py:2170-2189`.
3. Entre os itens, outro administrador confere a data de C e valida B pelo detalhe. Essa validação percorre novamente a disputa e registra `COMPETENCIA_APROVADA` em C, substituindo seu motivo persistido. `app/chamados/views.py:534,1348`, `app/chamados/services/validacao.py:1204-1214,889`, `app/chamados/services/materializacao.py:1927-1933,2506-2521`.
4. O clique original encontra B já validada e pula a tentativa. Consequentemente, não recolhe a nova causa de C. `app/chamados/views_cobrar.py:228-230`, `app/chamados/services/validacao.py:1405-1409`.
5. Na releitura final, C continua sem materialização. O recibo recupera `DATA_EM_DISPUTA` do mapa antigo e pede uma conferência de data já realizada. `app/chamados/services/validacao.py:1301-1307`.

| Informação | Estado final derivado |
|---|---|
| Motivo persistido de C | `COMPETENCIA_APROVADA` |
| Motivo apresentado em `avisos` | `DATA_EM_DISPUTA` |
| Validações atribuídas ao clique original | 1 |

`app/chamados/services/validacao.py:1256,1306-1311,1439`.

O RED existente cobre a mudança de causa devolvida pela segunda tentativa do próprio clique. A variante em que outro administrador executa essa tentativa permanece sem cobertura demonstrada. `app/chamados/tests/test_validar_diz_o_desfecho.py:542-568`.

A sequência é demonstrável pelas portas de produção e pela leitura do código. Sua execução independente e ocorrência em produção estão [nao verificado].

### B2 — A recusa própria pode sobreviver à resolução por outra pessoa

A identidade do ato exclui corretamente uma validação posterior feita por outra pessoa. O filtro dos avisos próprios conserva, entretanto, a mensagem anterior sempre que houve devolução da validação. `app/chamados/services/validacao.py:1310-1312`, `app/chamados/views_cobrar.py:234-249`.

**Contraexemplo:**

1. A é uma pergunta de hora em competência aprovada. Sua validação é devolvida, e a mensagem informa que a pergunta segue com o administrador. `app/chamados/tests/test_validar_diz_o_desfecho.py:842-849`, `app/chamados/catalogo/recusa.py:119-122`.
2. Entre os itens A e B, o DP reabre o fechamento e outro administrador valida A pela porta do detalhe, gravando a batida. `app/ponto/views.py:1456-1478`, `app/ponto/services/fechamento.py:1681-1687`, `app/chamados/views.py:515-534`.
3. O clique original valida B normalmente. A releitura exclui A da contagem porque sua nova validação tem outra identidade. `app/chamados/services/validacao.py:1310-1312`.
4. O inline conserva o aviso antigo, pois `devolvida=True` produz `precisa_validacao=False`. O lote conserva a mesma mensagem em `recusados`. `app/chamados/views_cobrar.py:234-249`, `app/chamados/services/validacao.py:1418,1437`.

O resultado pode apresentar A como uma pergunta que ainda exige decisão, embora sua validação e batida já tenham sido resolvidas pelo outro administrador. A contagem de autoria está correta, mas o motivo apresentado diverge do estado final. `app/chamados/services/validacao.py:1311`, `app/chamados/views_cobrar.py:246-249`.

A execução integral do contraexemplo está [nao verificado].

### B3 — Regressão na informação factual apresentada pelo recibo inline

O materializador informa a PK da pergunta, o tipo e a hora da batida reaproveitada, além da hora declarada pelo colaborador. `app/chamados/services/materializacao.py:1735-1740`.

O serviço individual ainda entrega essa informação. O novo agregador descarta o texto e conserva somente o tipo de plantio. A releitura final produz uma mensagem genérica. `app/chamados/services/validacao.py:963-966,1243-1245,1326-1328`.

Consequências concretas:

- A diferença entre a hora declarada e a hora efetivamente reaproveitada desaparece do recibo inline. `app/chamados/services/materializacao.py:1736-1740`, `app/chamados/services/validacao.py:1327-1328`.
- Dois reaproveitamentos distintos passam a produzir a mesma frase, que o toast reduz a uma única ocorrência. `app/templates/chamados/partials/_lista_chamados.html:170-177`.
- No aceite de folga, também desaparecem a data, a distinção entre folga nova e existente e as ações realizadas. Ambas as situações recebem a frase genérica de encerramento sem batida. `app/chamados/services/validacao.py:583-585,648-651,1329-1331`.

O contrato anterior apresentava o motivo da resposta da ação em `nao_gravados`, conforme a remoção registrada em x_1, `app/chamados/views_cobrar.py:233-241` da base.

É uma regressão de informação operacional. O administrador perde dados que identificavam o que efetivamente aconteceu com cada pergunta. A reprodução pelo navegador está [nao verificado].

## 2. Os três bloqueios do laudo dz7

| Bloqueio anterior | Veredito |
|---|---|
| B1 — Desfecho desatualizado quando outra iteração materializa a pergunta | **Curado no contraexemplo original.** O agregador incorpora desfechos posteriores sem exigir nova validação e consulta novamente a materialização. `app/chamados/services/validacao.py:1246-1249,1301-1337`. |
| B2 — Irmã materializada posteriormente ou com mudança de causa | **Curado parcialmente.** A materialização posterior suprime o aviso e uma nova tentativa atualiza a causa. Permanece o B1 deste laudo. `app/chamados/services/validacao.py:1256,1306`. |
| B3 — Botão do Copiloto omite avisos | **Curado.** Apresenta `avisos` e os motivos de `nao_gravados`. `app/templates/core/_copiloto.html:255-261`. |

Os REDs dos contraexemplos originais de B1 passam pelo POST inline e pelo POST do lote. `app/chamados/tests/test_validar_diz_o_desfecho.py:450-524`.

O RED original de B2 exercita ambas as portas, tanto para desaparecimento quanto para mudança de causa da recusa. `app/chamados/tests/test_validar_diz_o_desfecho.py:526-572`.

A execução independente está [nao verificado].

## 3. Recibo por pergunta

| Quadro | Resultado da conferência |
|---|---|
| Par criado pelo inline | As duas validações entram no mapa, e as duas PKs selecionadas contam. `app/chamados/services/validacao.py:690-715`, `app/chamados/views_cobrar.py:209,240-245`. |
| Par criado pelo lote | A segunda metade já validada pelo clique permanece elegível à contagem final. `app/chamados/services/validacao.py:1405-1409,1421-1429`. |
| Par desfeito | A identidade da irmã só é incorporada depois do sucesso do savepoint. `app/chamados/services/validacao.py:690-715`. |
| Reabertura entre itens | A validação compensada deixa de contar. `app/chamados/services/validacao.py:1310-1312`. |
| Validação posterior por outra pessoa, inclusive no mesmo instante | A PK do ato distingue as duas validações. O RED cobre esse empate. `app/chamados/services/validacao.py:1277-1281,1311`, `app/chamados/tests/test_validar_diz_o_desfecho.py:424-447`. Permanece B2 quanto à mensagem da recusa anterior. |
| Folga nova ou existente | A identidade é recolhida e o encerramento por `admin_decidiu` permite `resolvida_sem_batida`. `app/chamados/services/validacao.py:569-585,601-651`, `app/chamados/models.py:3741`, `app/chamados/juizes.py:785-788`. Permanece B3 quanto à informação apresentada. |
| Pergunta sem cartório | O plantio conserva as derivações existentes do dia. A impossibilidade de consultar K6 nos casos sujeitos à guarda tem recusa explícita. `app/chamados/services/materializacao.py:623-650,883-889`. Divergência adicional introduzida pela dz10 [nao verificado]. |
| Posto | Pode conservar a validação com recusa de materialização. Está fora da classe A. `app/chamados/tests/test_validar_diz_o_desfecho.py:935-945`, `app/chamados/services/validacao.py:1534-1535`. |
| Irmã recusada | A deduplicação por dono e o agrupamento por causa estão implementados. Permanece B1 para mudança de causa fora do próprio clique. `app/chamados/services/validacao.py:1001-1024,1256,1306`. |

Os testes dos pares exercitam os dois POSTs e conferem o recibo completo e o espelho. `app/chamados/tests/test_bug_par_projetado.py:164-184`.

### Identidade da validação

A identidade usada no recibo provém da linha escrita pelo próprio ato. `_carimbar_validacao` acrescenta a nova validação ao fim do lote, `registrar` devolve as instâncias criadas, e `_recibo_do_carimbo` recolhe a última. `app/chamados/services/validacao.py:172-186`, `app/chamados/models.py:5238-5266,5342-5359`.

A fonte SQL exclui as validações compensadas e desempata pelo instante e pela PK. A releitura confronta essa identidade com a composta. `app/chamados/models.py:4182-4204`, `app/chamados/services/validacao.py:1277-1281,1310-1312`.

## 4. Juízes e selo de vitalidade

**A escolha dos juízes da dz10 procede.**

- `_decisao_materializacao_de_fato` é a autoridade cujo resultado booleano alimenta `_pergunta_materializada_de_fato`. O explicador da Central também consome diretamente seus ramos e `RAMOS_COM_BATIDA`. `app/chamados/juizes.py:738-752`, `app/chamados/services/explicador.py:98,123-125`.
- `pergunta_sem_lastro_ou_viva` é a regra usada por `perguntas_corrigiveis`. Sua combinação com o juiz de materialização é necessária porque C6 considera a pergunta validada imediatamente morta. `app/chamados/juizes.py:1605-1606,1698-1703,1966-1971`.
- `_VIAS_DE_RECUSA` é a mesma fonte usada pelo estado de aplicação apresentado no fio. `app/chamados/services/materializacao.py:936-967`.

### Divergências entre carimbo e juiz

| Quadro | Resultado correto |
|---|---|
| Batida retratada, carimbo mantido, sem outra testemunha | `sem_plantio`. A batida retratada perde força probatória. `app/chamados/juizes.py:817-825,889-891`, `app/chamados/services/validacao.py:1313-1322`. |
| Batida retratada com trilha de encerramento | `ja_materializada`, sem prova de batida viva. O ramo `retratacao_com_trilha` fica fora de `RAMOS_COM_BATIDA`. `app/chamados/juizes.py:744-752`, `app/chamados/services/validacao.py:1332-1334`. |
| Via de recusa | A pergunta pode estar encerrada, e a aplicação continua recusada. `app/chamados/services/materializacao.py:936-967`, `app/chamados/services/validacao.py:1301`. |

Existe porta real de retratação de batida. Ela retira a marca da apuração e grava sua trilha. `app/ponto/views.py:3448-3457`, `app/ponto/registro_batida.py:392-400`.

O RED da dz10 demonstra os dois quadros de retratação para batidas criadas e reaproveitadas mediante atualização direta da batida e inserção da trilha. A sequência integral pela porta humana, incluindo suas cascatas, está [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:573-611`.

### O `continue` antecipado

Não altera a composição dos avisos para o universo recebido. A condição exclui somente perguntas que não são donas de avisos e que tampouco possuem simultaneamente seleção e recibo. Os erros sem dono já foram recolhidos antes do laço. `app/chamados/services/validacao.py:1295-1309`.

O selo continua exigindo os juízes de vitalidade e rejeitando comparações diretas pelos carimbos. `app/chamados/tests/test_contract_leitores_vitalidade.py:2-10,366-369`.

## 5. Travas e transações

A releitura final toma a trava do colaborador dentro de um atomic próprio. O inline trava um colaborador. O lote trava o conjunto dos colaboradores alcançados. `app/chamados/views_cobrar.py:237-245`, `app/chamados/services/validacao.py:1424-1429`.

A autoridade `trava_na_ordem` normaliza os identificadores e adquire as travas por PK crescente, segundo a ordem Colaborador → Disputa → Chamado → Pergunta. A releitura final solicita somente a primeira dessas classes. `app/chamados/models.py:3239-3263,3272-3337`.

| Porta concorrente | Trava observada |
|---|---|
| Validação e plantio | Colaborador antes das demais linhas, com reconferência do universo. `app/chamados/services/materializacao.py:2372-2393`. |
| Conferência de data | Trava do colaborador antes da releitura e escrita. `app/chamados/services/validacao.py:1191-1207`. |
| Reabertura de pergunta | Colaboradores ordenados antes da compensação. `app/chamados/services/disputa_emissao.py:1840-1848`. |
| Retratação de batida | Colaborador antes da Batida. `app/ponto/registro_batida.py:346-348`. |

Os atomics por item terminam antes da aquisição final nas duas portas. `app/chamados/views_cobrar.py:218-237`, `app/chamados/services/validacao.py:1396-1425`.

As configurações apresentadas de SaaS e produção não estabelecem `ATOMIC_REQUESTS`. A configuração efetivamente implantada está [nao verificado]. `app/config/settings/saas.py:83-92`, `app/config/settings/prod.py:9-18`.

A trava final fornece uma leitura protegida contra as portas que compartilham essa trava. A classificação incorreta de B1 e B2 acontece mesmo depois de obtê-la, pois os textos recuperados pertencem às tentativas anteriores. `app/chamados/services/validacao.py:1306-1317`, `app/chamados/views_cobrar.py:246-249`.

Inversão nova de ordem ou deadlock reproduzido [nao verificado].

## 6. Copiloto e demais consumidores

### Botão e chat

O botão consome o JSON do endpoint `validar_lote`. O chat chama diretamente o mesmo serviço e produz outro JSON, contendo a frase construída pelo backend. Ambos compartilham o escritor e o resultado de origem. `app/templates/core/_copiloto.html:248-261`, `app/chamados/views_cobrar.py:300-308`, `app/core/views_ia.py:174-189`.

No fluxo normal de proposta não vazia, o botão apresenta “Todos entraram” somente quando `recusados`, `avisos` e `nao_gravados` estão vazios. `app/chamados/views_cobrar.py:330-345`, `app/templates/core/_copiloto.html:234-243,255-258`.

O RED executa o JavaScript para as quatro combinações correspondentes. `app/chamados/tests/test_validar_diz_o_desfecho.py:613-642`.

### Censo dos leitores

| Consumidor | Conferência |
|---|---|
| Toast inline | Lê `avisos`, `nao_gravados` e `pendentes`. Reaproveitamento e encerramento legítimo sem batida conservam o estilo de sucesso. `app/templates/chamados/partials/_lista_chamados.html:168-177`. Regressão B3. |
| JSON do lote | Preserva as chaves anteriores e acrescenta `avisos` quando necessário. `app/chamados/views_cobrar.py:301-308`. |
| Prévia do lote | Apresenta recusados, não gravados e avisos. `app/templates/chamados/partials/_lote_preview.html:6-11`. |
| Chat | Incorpora os avisos à frase do resultado. `app/core/views_ia.py:196-209`. |
| Detalhe e fio | Mantêm a mensagem própria acompanhada dos avisos das irmãs. `app/chamados/services/acoes_disputa.py:34-53`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`. |

Os outros leitores diretos de `validar_pergunta` são declaração textual, correção administrativa, veredito da célula, foto recebida e comando de validação classe A. As chaves de retorno anteriores continuam presentes nos caminhos alterados. `app/chamados/services/declaracao_texto.py:747`, `app/chamados/services/acoes_disputa.py:458`, `app/ponto/services/veredito_celula.py:310`, `app/api/foto_recebida.py:96`, `app/chamados/management/commands/validar_classe_a.py:132`, `app/chamados/services/validacao.py:944-987`.

Regressão adicional nesses consumidores diretos [nao verificado].

## 7. Fila

**F1 — Mutantes históricos com âncoras desatualizadas.** `lote_entrada` ainda busca `recusados.append`, `lote_releitura` busca `validadas += 1`, e `lote_entrada_sem_prefetch` exige ocorrência única onde atualmente existem duas. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:33-59`, `app/chamados/services/validacao.py:1371-1386,1400-1401,1429-1439`.

**F2 — Catracas nominais desatualizadas.** A allowlist conserva `_validacao_ficou`, função removida. A catraca nominal da composta ainda não inclui `validacoes_que_ficaram`. `app/chamados/tests/test_contract_leitores_vitalidade.py:300-301`, `app/chamados/tests/test_e4c_f5_selo_catraca.py:17-29`.

**F3 — Cobertura da retratação e procedência da batida.** O novo teste chama o agregador diretamente. O recibo conserva a identidade da validação e a espécie do plantio, enquanto a testemunha final da batida é descartada. Uma substituição da batida original por outra testemunha válida merece teste pelas portas reais. Divergência efetivamente alcançável nessa variante [nao verificado]. `app/chamados/tests/test_validar_diz_o_desfecho.py:590-610`, `app/chamados/services/validacao.py:1243-1245,1304,1323-1328`.

**F4 — Envelope de erro do Copiloto.** O endpoint pode responder HTTP 200 com `ok=False` e `erros` quando não há referências. O botão ignora esses campos e nesse envelope apresenta “Todos entraram”. A proposta normal impede a criação desse pedido vazio. Alcance desse quadro pela interface regular [nao verificado]. `app/chamados/views_cobrar.py:301-303`, `app/templates/core/_copiloto.html:234-238,252-261`.

## 8. Placar e decisão de pouso [nao verificado]

Segundo os anexos fornecidos:

- Controle — 546 testes verdes. `x_5_placar.txt:1`. [nao verificado]
- RED e M7 — cinco falhas cada, nas quatro verificações de retratação e no selo de vitalidade. `x_5_placar.txt:2-3`.
- Volta dz10 — hash solicitado, 21.016 testes, zero vermelhos e Ruff zero. `x_6_volta.txt:1`. [nao verificado]

A correção B023 vincula as três variáveis do laço à função interna, preservando as asserções. `app/chamados/tests/test_validar_diz_o_desfecho.py:590-610`.

A execução independente, a certificação dos mutantes históricos e a identidade Git da cópia estão [nao verificado].

**Decisão de pouso: bloqueia.** A contagem por identidade e a consulta ao juiz resolvem os contraexemplos centrais da dz7. Restam dois caminhos que apresentam motivos superados e uma regressão de informação factual do recibo. `app/chamados/services/validacao.py:1306-1307,1326-1331`, `app/chamados/views_cobrar.py:246-249`.

Laudo por leitura estática, sem subagentes, sem alteração de arquivos e sem execução da suíte. Ocorrências efetivas dos novos contraexemplos no banco de produção [nao verificado]. [nao verificado]

## 20/12 20:38 · sessao ffdf37384b5c · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: reduzir e resolver a incompatibilidade de versoes antes do pouso | onde: app/chamados/services/acoes_disputa.py:30

## 1. Independência da REABRIR

**SIM. A P14 recomposta cumpre seu contrato quando executada integralmente na versão mi7.** `app/chamados/services/validacao.py:795-885`.

- **Motivo obrigatório:** confirmação sem texto, com espaços ou com mais de 300 caracteres é recusada pelo escritor existente. `app/chamados/services/validacao.py:795-806`.
- **Trilha antes do plantio:** registra autor, IP, horários, diferença e motivo antes do carimbo. Se a trilha falhar, recusa o ato. A devolução retira o aceite da tentativa. `app/chamados/services/validacao.py:814-842,870-885`.
- **Aviso parcial:** os dois canais comunicam a pendência restante mediante a mesma função, consumida pelo detalhe e pelo fio. `app/chamados/services/acoes_disputa.py:131-189`, `app/chamados/services/fio.py:946-954`.
- **Declaração textual:** eliminada a confirmação automática da implausibilidade. `app/chamados/services/declaracao_texto.py:747`.

### Dependências de rq1–rq3

| Ponto examinado | Resultado |
|---|---|
| Anúncio do Reabrir | Voltou à contagem numérica pelo juiz existente. A P14 acrescenta somente o campo de motivo no formulário de validação. `app/templates/chamados/partials/modal_fio.html:308,410-418`, `app/chamados/templatetags/chamados_tags.py:252-269`. |
| Leitura composta | Autoridade anterior à REABRIR, utilizada normalmente pela validação e materialização. `app/chamados/models.py:5150-5163`, `app/chamados/services/validacao.py:773-782`. |
| `test_e3_porta_A_reabrir_nao_planta_segunda` | Exercita o escritor comum de reabertura. A alteração P14 fornece motivo nos horários implausíveis para alcançar as guardas contra plantio duplicado. `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:111-149,152-180`. |
| Teste do anúncio | Conserva a expectativa anterior de anúncio numérico e consulta ao juiz. `app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:104-119`. |

Nenhuma dependência funcional de rq1–rq3 identificada nos trechos que pousam. A comparação histórica dos cinco cherry-picks permanece [nao verificado], pois a cópia carece de metadados Git.

## 2. Preservação das mudanças da main

**SIM, nos quatro arquivos, conforme o delta x_7 fornecido e a conferência da cópia.**

| Arquivo | Evidência da coexistência |
|---|---|
| `chamados/services/fio.py` | Preserva a propagação de `hoje` à autoridade de vitalidade e incorpora a declaração textual e o aviso parcial. `app/chamados/services/fio.py:226-237,827-830,946-954`. |
| `chamados/views.py` | Conserva a permissão do contador de HE e a proteção da reabertura, junto da nova delegação da declaração textual. `app/chamados/views.py:511-513,793-805,1438-1458`. |
| `chamados/tests/test_saida_noturna_c45_sem_banco.py` | Preserva a simulação da permissão e do seletor de corrigíveis, acrescentando as verificações dos dois pushes. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:250-263,343-373`. |
| `ponto/services/veredito_celula.py` | Preserva trava, releitura da empresa, veto por competência e seleção da pergunta. Acrescenta o transporte do motivo ao escritor. `app/ponto/services/veredito_celula.py:249-277,310-316`. |

A identidade integral das mudanças de `90bcd7bdb..02f8a79ea` permanece [nao verificado].

## 3. Classe que encerrou a REABRIR

**BLOQUEIA 1 — a mesma classe de incompatibilidade entre módulos residentes reaparece na P14.** `bin/deploy.sh:4-14`.

| Chamador novo | Módulo antigo residente | Consequência deduzida do delta |
|---|---|---|
| `acoes_disputa` | `validacao` | `TypeError` pelo argumento novo `motivo_implausivel`, inclusive em validação de hora plausível. `app/chamados/services/acoes_disputa.py:25-31`. |
| `veredito_celula` | `validacao` | Mesmo erro pela porta Resolver. `app/ponto/services/veredito_celula.py:310-316`. |
| `views` ou `fio` | `acoes_disputa` | `ImportError` de `acao_aplicar_declaracao_texto`. `app/chamados/views.py:512`, `app/chamados/services/fio.py:829`. |
| `fio` | `acoes_disputa` | `ImportError` de `avisar_regularizacao` depois da chamada ao materializador e do registro de auditoria. `app/chamados/services/fio.py:946-954`. |

**Há caminho pelas portas reais para a residência anterior dos módulos.**

- A conferência da data importa `validacao` antes de conferir sequer o método HTTP. Uma requisição anterior à publicação pode deixar esse módulo residente. `app/chamados/views.py:1343-1349`.
- A validação inline importa `acoes_disputa` antes da recusa departamental e antes de importar `fio`. Uma recusa pode deixar o primeiro módulo residente, permitindo a importação posterior do segundo. `app/chamados/views_cobrar.py:154-162`.

Os templates acrescentam campos HTML comuns, sem exigir tag nova. `app/templates/chamados/partials/_pergunta_card.html:83-91`, `app/templates/chamados/partials/modal_fio.html:303-311`, `app/templates/ponto/partials/_veredito_dia.html:24-33`.

A reprodução com versões misturadas permanece [nao verificado]. O PRINCIPIO determina que essa dúvida bloqueia. `CLAUDE.md:162-167`.

## 4. ENTRADA-COM-APETITE-V2

O corte `ENTRADA-COM-APETITE-V2-2012-1905` e seu texto literal em `logs/AVAIS-2012/` permanecem [nao verificado]. Aplico a lei disponível na cópia.

- **(1) Já faz?** A main aceita a confirmação sem motivo. A necessidade de correção foi reconhecida na entrada anterior. A incidência histórica não é reconstruível pela trilha existente. `app/docs/BACKLOG.md:1142`, `app/docs/RELATO.md:12042`.
- **(3) Cabe na saída existente?** Sim. A porta `validar_pergunta` comporta a exigência de motivo e trilha. A entrada da P14 já decidiu por essa correção simples. `app/docs/RELATO.md:11907`, `app/chamados/services/validacao.py:795-837`.
- **(5) Teto:** sete voltas informadas no pedido. O teto normativo do novo corte permanece [nao verificado].

**DECIDIDO PELA LEI — ENTRADA-DE-OBRA e MENOS-E-MAIS: reduzir ao contrato aprovado na porta existente, resolver a incompatibilidade de publicação e conservar as entregas da P14 | contestável.** `CLAUDE.md:176-180,233-237`, `app/docs/CORTES.md:854-857`.

A abertura automática de mi8 deve aguardar a decisão sobre a classe de bloqueio e a conferência do teto vigente. `CLAUDE.md:214-220`.

## 5. LEI-AKITA e PRINCIPIO

- **Origem e escritor único:** atendidos na árvore mi7. O escritor canônico conserva a decisão e consulta o juiz existente. `app/docs/JUIZES.md:43`, `app/chamados/services/validacao.py:795-842`.
- **Dinheiro:** preservado o veto K6 antes do plantio e a reconferência posterior. Impacto em minutos ou reais da frota [nao verificado]. `app/chamados/services/validacao.py:214-230,811-813,876-898`.
- **Mão única:** obrigatório pelo arquivo `app/ponto/services/veredito_celula.py:313`, conforme `CLAUDE.md:159-175`. Opus final [nao verificado].
- **Regressão funcional:** o dado fornecido comprova controle com 167 testes verdes, RED e morte dos mutantes M1–M3. `x_4_placar.txt:1-5`. A volta registra 21.129 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]
- **Regressão de deploy:** permanece o bloqueio descrito no item 3. A suite fornecida não demonstra compatibilidade entre versões residentes. `bin/deploy.sh:9-14`, `CLAUDE.md:162-167`.

### Fila

Mantida a contagem de seis itens informada no enunciado para mi6. O conteúdo integral de `x_9_verif_mi6.md` permanece [nao verificado].

**Veredito:** a retirada da REABRIR preservou a cura funcional da P14. O pouso da mi7 permanece bloqueado pela incompatibilidade de contratos entre módulos durante a publicação. `app/chamados/services/acoes_disputa.py:25-31`, `app/chamados/services/fio.py:946-954`, `CLAUDE.md:162-167`.

## 20/12 20:36 · sessao 9c2e883ed499 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO de T15/T16 | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:440

**Cura construída — cinco arquivos tocados**

- `app/pautas/services.py:216` — D1. A complementação devolve `True` quando grava e `False` quando perde a corrida.
- `app/chamados/services/fabrica_da_celula.py:339` — D1. O juiz exige texto posterior e prazo nas pautas fechadas. A fábrica cria nova pauta se a complementação falhar, sob a mesma trava (`:420`).
- `app/chamados/services/fabrica_da_celula.py:402` — D2. Releitura do colaborador após a trava e descarte do diagnóstico posterior superado.
- `app/escala/management/commands/lavrar_previsto_cego.py:79` — Propagação da indicação nominal do fato posterior.
- `app/escala/tests/test_o143_batida_sem_vinculo.py:440` — T15 e T16 escritos antes da cura.
- `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:219` — D3. Selo adaptado à guarda de complementação condicionada.

**Mutantes para certificação**

| Mutante | Alteração | Mordida esperada |
|---|---|---|
| M15a | Devolver `True` quando o UPDATE afeta zero linhas (`pautas/services.py:229`). | T15, ausência da nova pauta, `test_o143_batida_sem_vinculo.py:485`. |
| M15b | Retirar `posterior=posterior` da consulta de fechadas (`fabrica_da_celula.py:363`). | T15, fechamento antigo impede entrega. |
| M15c | Retirar a exigência de prazo preenchido (`fabrica_da_celula.py:345`). | T15, texto posterior sem prazo impede entrega. |
| M16a | Retirar `refresh_from_db()` (`fabrica_da_celula.py:404`). | T16, reativação imediatamente antes da trava. |
| M16b | Retirar a guarda `posterior_lavrado and not posterior` (`fabrica_da_celula.py:406`). | T16, diagnóstico falso após reativação. |
| M17 | Restaurar escrita direta da pauta na fábrica. | `test_censo_escritas.py:298`. |
| M18 | Introduzir `select_for_update` fora da trava canônica. | `test_e1_v7_catracas.py:387`. |

Morte efetiva dos mutantes [nao verificado].

**Prova local**

- E4 C20 — **6 testes verdes**. `app/chamados/tests/test_e4_c20.py:52`.
- Catracas, selo do juiz e asserção do escritor único — **37 testes verdes**, executados com `unittest.TestCase` em memória devido à ausência de Django completo. `test_e1_v7_catracas.py:387`, `test_juiz_pauta_cadastro_sem_turno.py:301`, `test_censo_escritas.py:298`. [nao verificado]
- Censo adicional — 21 verdes, um erro de importação e dois dependentes do registro Django. `test_censo_escritas.py:215`, `:325`, `:347`.
- Cinco fontes compiladas em memória. `git diff --check` limpo.
- RED material na base, T15/T16 verdes na cura, T10–T14 e Ruff [nao verificado]. A tentativa anterior à cura falhou na importação de `django.contrib` (`test_o143_batida_sem_vinculo.py:5`).

**D4.** A corrida inversa segue na fila do laudo, conforme o brief (`app/pautas/services.py:272`).

LEI-AKITA: origem=app/chamados/services/fabrica_da_celula.py:402, testemunha=app/pautas/services.py:216 e app/escala/services/leitor_celula.py:38, RED=T15/T16 pendentes de certificação, quem-mais-le=lista DP e chip (app/pautas/services.py:351 e :374), juizes novos=0, padrao=escritor unico (app/docs/GLOSSARIO.md:12)

## 20/12 20:31 · sessao 1b499bac1e47 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: lista ao DP e completar a medida dos 31 dias pendentes | onde: x_1_total.txt:271, x_5_sonda_destinos.md:332

## 1. Explicação da lacuna 12/43

**A lacuna é de medição da sonda.** Os 43 dias foram individualizados nas duas árvores, mas a i3 deixou de capturar a resposta da regra em 31 deles. `x_1_total.txt:271`

| Competência | Cobertura i3 | Dias mistos | Comparáveis | Publicação nula | Regra real e sem publicação nulas | Dias só na main |
|---|---:|---:|---:|---:|---:|---:|
| 2026-10 | 698/698 | 16 | 0 | 16 | 16 | 0 |
| 2026-11 | 654/654 | 13 | 4 | 9 | 9 | 0 |
| 2026-12 | 603/603 | 14 | 8 | 6 | 6 | 0 |
| **Total** | **1955/1955** | **43** | **12** | **31** | **31** | **0** |

Fonte da tabela: `x_3_lotes_i3.txt:1-41`, `x_2_main.txt:4,12,20`, `x_1_total.txt:253-271`.

### Onde a sonda perde a medida

- `observar_dia` registra a resposta real e a contraprova com `he_publicada=None`. `x_5_sonda_destinos.md:279-296`
- O `except Exception: respostas.clear()` pode apagar todas as capturas daquele colaborador na competência, permitindo que a apuração prossiga. `x_5_sonda_destinos.md:298-333`
- Quando `respostas.get(d)` devolve `None`, a sonda atribui `None` à publicação e às duas respostas da regra. `x_5_sonda_destinos.md:335-345`
- A consolidação depende de valores numéricos em `regra_sem_publicacao_h` e `main_h`. Sem eles, produz `PENDENTE_DE_MEDIDA`. `x_5_sonda_destinos.md:35`, função `consolidar`.

A causa concreta da ausência de cada captura, seja exceção ou dia não visitado pelo consumidor, permanece [nao verificado].

Os 31 dias podem ter destino determinável mediante uma captura completa. Sua impossibilidade de destinação permanece [nao verificado].

## 2. LISTA AO DP

### Rubricas com diferença medida

Delta positivo significa `regra_sem_publicacao_h − main_h`. A coluna h+min está arredondada ao minuto mais próximo. A equivalência dessa contraprova com a cura integral permanece [nao verificado]. `x_5_sonda_destinos.md:39`

| Colab ID | Data | Competência | Rubrica | Delta (min) | h+min | Estado | Fonte |
|---:|---|---|---|---:|---|---|---|
| 174 | 2026-11-14 | 2026-11 | HE50 | +32,9277 | 0h33 | nao_entregue | `x_1_total.txt:94` |
| 382 | 2026-12-18 | 2026-12 | HE50 | +117,9199 | 1h58 | nao_entregue | `x_1_total.txt:159` |
| 474 | 2026-12-17 | 2026-12 | HE50 | +84,9439 | 1h25 | nao_entregue | `x_1_total.txt:164` |
| 474 | 2026-12-18 | 2026-12 | HE50 | +85,4946 | 1h25 | nao_entregue | `x_1_total.txt:169` |
| 627 | 2026-12-17 | 2026-12 | HE50 | +120,0000 | 2h00 | nao_entregue | `x_1_total.txt:174` |
| 627 | 2026-12-17 | 2026-12 | HE100 | +530,1094 | 8h50 | nao_entregue | `x_1_total.txt:175` |
| 922 | 2026-10-25 | 2026-11 | HE100 | +319,4984 | 5h19 | nao_entregue | `x_1_total.txt:135` |
| 922 | 2026-10-27 | 2026-11 | HE100 | +457,8244 | 7h38 | nao_entregue | `x_1_total.txt:140` |
| 922 | 2026-12-15 | 2026-12 | HE100 | +360,8350 | 6h01 | nao_entregue | `x_1_total.txt:185` |
| 922 | 2026-12-18 | 2026-12 | HE50 | +120,0000 | 2h00 | nao_entregue | `x_1_total.txt:189` |
| 922 | 2026-12-18 | 2026-12 | HE100 | +173,8702 | 2h54 | nao_entregue | `x_1_total.txt:190` |

**Destino: `DP_CONFERIR_RUBRICA` — 11 diferenças, 9 dias, 5 colaboradores distintos.** `x_1_total.txt:94-218`

### Totais medidos por competência e rubrica

| Competência | HE50 | HE100 | HE100 feriado | HE50 noturna | HE100 noturna |
|---|---:|---:|---:|---:|---:|
| 2026-10 | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| 2026-11 | 32,9277 min (0h33) | 777,3228 min (12h57) | 0 | 0 | 0 |
| 2026-12 | 528,3585 min (8h48) | 1064,8146 min (17h45) | 0 | 0 | 0 |
| **Total medido** | **561,2862 min (9h21)** | **1842,1373 min (30h42)** | **0** | **0** | **0** |

Fonte: `x_1_total.txt:256-270`.

| Competência | HE50 + HE100 | h+min |
|---|---:|---:|
| 2026-10 | [nao verificado] | [nao verificado] |
| 2026-11 | 810,2505 min | 13h30 |
| 2026-12 | 1593,1731 min | 26h33 |
| **Total medido** | **2403,4235 min** | **40h03** |

Fonte: `x_1_total.txt:256-270`. A diferença de 0,0001 min na soma das competências decorre do arredondamento independente dos totais. `x_5_sonda_destinos.md:35`, função `consolidar`.

### Pendências de medida para o DP

Nas 31 linhas abaixo, as cinco rubricas têm delta em minutos e h+min [nao verificado]. O destino informado pela sonda é `PENDENTE_DE_MEDIDA`. `x_1_total.txt:4-218`

| Colab ID | Data | Competência | Rubrica | Estado | Fonte |
|---:|---|---|---|---|---|
| 277 | 2026-10-02 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:4-8` |
| 277 | 2026-10-18 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:9-13` |
| 384 | 2026-09-26 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:14-18` |
| 439 | 2026-10-10 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:19-23` |
| 516 | 2026-09-22 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:24-28` |
| 820 | 2026-10-05 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:29-33` |
| 879 | 2026-10-16 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:34-38` |
| 922 | 2026-09-26 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:39-43` |
| 932 | 2026-10-07 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:44-48` |
| 932 | 2026-10-09 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:49-53` |
| 932 | 2026-10-15 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:54-58` |
| 932 | 2026-10-17 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:59-63` |
| 932 | 2026-10-19 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:64-68` |
| 944 | 2026-10-11 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:69-73` |
| 949 | 2026-10-16 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:74-78` |
| 962 | 2026-10-11 | 2026-10 | 5 HE | nao_entregue | `x_1_total.txt:79-83` |
| 81 | 2026-11-11 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:84-88` |
| 130 | 2026-10-29 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:89-93` |
| 220 | 2026-11-10 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:104-108` |
| 250 | 2026-11-06 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:109-113` |
| 515 | 2026-10-27 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:114-118` |
| 788 | 2026-11-02 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:119-123` |
| 820 | 2026-10-28 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:124-128` |
| 820 | 2026-11-03 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:129-133` |
| 1011 | 2026-11-03 | 2026-11 | 5 HE | nao_entregue | `x_1_total.txt:144-148` |
| 250 | 2026-12-18 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:149-153` |
| 282 | 2026-12-08 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:154-158` |
| 865 | 2026-12-13 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:179-183` |
| 1052 | 2026-12-12 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:199-203` |
| 1102 | 2026-12-18 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:209-213` |
| 1105 | 2026-12-18 | 2026-12 | 5 HE | nao_entregue | `x_1_total.txt:214-218` |

### Dias comparados com delta zero

| Colab ID | Data | Competência | Rubrica | Delta | Estado | Fonte |
|---:|---|---|---|---|---|---|
| 219 | 2026-11-13 | 2026-11 | 5 HE | 0 min (0h00) | nao_entregue | `x_1_total.txt:99-103` |
| 992 | 2026-12-18 | 2026-12 | 5 HE | 0 min (0h00) | nao_entregue | `x_1_total.txt:194-198` |
| 1069 | 2026-12-08 | 2026-12 | 5 HE | 0 min (0h00) | nao_entregue | `x_1_total.txt:204-208` |

Conferência de cobertura da lista: **9 dias com diferença + 31 pendentes + 3 com delta zero = 43 dias.** `x_1_total.txt:271`

### Achados adicionais dos lotes

Há divergências mensais entre fechamento lido e gravado na passagem main que merecem conferência própria.

| Colab ID | Competência | Rubrica | Delta mensal (min) | Estado |
|---:|---|---|---:|---|
| 384 | 2026-10 | HE100/feriado | +441,6 | nao_entregue |
| 944 | 2026-10 | HE100/feriado | +422,4 | nao_entregue |
| 962 | 2026-10 | HE100/feriado | +439,8 | nao_entregue |

Fonte: `x_2_main.txt:4`. A atribuição desses minutos aos dias mistos está [nao verificado].

O ID 282, em 08/12, também apresenta divergência entre oráculo e motor gravados de **158,9319 min de HE100 e 120 min de HE50**, embora sua contraprova permaneça pendente. `x_2_main.txt:20`, `x_3_lotes_i3.txt:32`.

### Conferência da entrega

**Confirmado nos anexos:** todos os 43 dias e os 34 pares colaborador/competência apresentam `entregue=false`, `exportacao_id=null` e estado `nao_entregue`. `x_1_total.txt:219-252`, `x_2_main.txt:4,12,20`

O juiz de entrega verifica a existência de exportação vigente por empresa e competência. Exportações históricas revogadas e pagamentos efetivamente realizados permanecem [nao verificado]. `app/folha/export.py:668-686,700-706`

## 3. O corte x_4 é contrariado?

| Critério | Resultado |
|---|---|
| Diferença em competência entregue | Zero casos identificados. `x_1_total.txt:219-252` |
| 10 ou mais colaboradores com diferença pela contraprova | Cinco identificados, com nove dias afetados. `x_1_total.txt:94-218` |
| Impacto financeiro dos 31 dias restantes | [nao verificado] |
| Dinheiro efetivamente pago incorretamente | [nao verificado] |

A ENTRADA-DE-OBRA, item 2, encaminha ao DP os casos abaixo de dez colaboradores e sem dinheiro errado já exportado. `CLAUDE.md:233-238`

**Nenhum número da contraprova disponível contraria o encerramento determinado pelo x_4.** A ressalva é que a medida incompleta impede certificar o impacto integral abaixo do limite de dez colaboradores. `x_1_total.txt:271`, `x_4_confere_encerra2.md:63,85`

O encaminhamento sustentado pelos dados é manter o encerramento sem pouso, encaminhar as diferenças medidas ao DP e registrar os 31 dias pendentes. `x_4_confere_encerra2.md:63,77-85` [nao verificado]

## 20/12 20:26 · sessao 164d5e63809f · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 2, fila 5 | proximo: fechar a corrida de entrega ao DP e preservar o diagnóstico nominal durante o encaminhamento | onde: app/pautas/services.py:223

## 1. Bloqueios

### B1 — Entrega perdida silenciosamente quando o DP fecha a pauta

A cura da D9 funciona em execução sequencial. A concorrência entre a fábrica e o DP ainda permite perder a entrega obrigatória. `app/chamados/services/fabrica_da_celula.py:409-419`

Contraexemplo pela porta real:

1. Existe uma pauta cadastral viva, sem prazo, para um colaborador com batida posterior ao desligamento. A fábrica trava o colaborador e seleciona essa pauta. `app/chamados/services/fabrica_da_celula.py:397,409-412`
2. O DP marca a pauta antiga como feita. O endpoint chama `marcar_feita`, que atualiza a pauta sem adquirir a trava do colaborador. `app/pautas/views.py:101-104`, `app/pautas/services.py:270-290`
3. O `UPDATE` condicionado da complementação afeta zero linhas. A função termina normalmente, sem trilha da ocorrência posterior e sem comunicar o resultado à fábrica. `app/pautas/services.py:216-227`
4. A fábrica retorna `False`. O comando termina normalmente, tendo inclusive gravado o snapshot nominal. `app/chamados/services/fabrica_da_celula.py:414-416`, `app/escala/management/commands/lavrar_previsto_cego.py:49-57,80-83`
5. Nas lavras seguintes, a pauta antiga fechada continua impedindo nova entrega para aquele dia, pois o juiz considera suficiente um fechamento ocorrido em data igual ou posterior à ocorrência. `app/chamados/services/fabrica_da_celula.py:345-364`

**O que o DP vê:** a C14 permanece na lista Cadastro x Realidade, enquanto a aba de pautas pendentes e o chip do colaborador deixam de apresentar a pauta fechada. Consultando as feitas, o DP encontra o texto antigo, ainda sem prazo. `app/escala/services/cadastro_realidade.py:1365-1377`, `app/pautas/services.py:349-376`, `app/pautas/views.py:37-43`

A ordem inversa também merece correção. O DP pode fechar pelo identificador uma pauta cujo conteúdo acabou de ser complementado, usando uma tela que apresentava o conteúdo anterior. A porta de fechamento não verifica a versão do texto recebido. `app/pautas/views.py:101-104`, `app/pautas/services.py:278-290`

**Bloqueia por perda da entrega do fato posterior com prazo.** A execução efetiva dessa concorrência está [nao verificado].

### B2 — O diagnóstico nominal pode ser trocado por informação falsa no encaminhamento

A lavra identifica o fato posterior e grava `data_desligamento` no item nominal. O encaminhamento utiliza outra leitura do colaborador e descarta essa informação ao chamar a fábrica. `app/escala/services/previsto_cego.py:161-170`, `app/escala/management/commands/lavrar_previsto_cego.py:70-83`

Contraexemplo:

- A lavra encontra uma batida posterior ao desligamento em dia coberto por vínculo.
- Entre a medida nominal e o encaminhamento, o colaborador é reativado pela porta existente.
- A fábrica recebe o colaborador reativado, calcula `posterior=False` e grava a mensagem que afirma ausência de vínculo, embora o vínculo cubra o dia.

A reativação efetivamente limpa a data de demissão e restaura a situação ativa. A fábrica escolhe o texto exclusivamente pelo objeto recebido. `app/colaboradores/services/desligamento.py:315-327`, `app/chamados/services/fabrica_da_celula.py:398-419`

Existe ainda uma janela entre o `in_bulk` do comando e a aquisição da trava. O objeto utilizado pela fábrica não é relido depois da trava, embora o contrato da trava preveja essa releitura quando necessária. `app/escala/management/commands/lavrar_previsto_cego.py:70`, `app/chamados/models.py:3249`, `app/chamados/services/fabrica_da_celula.py:397-398`

**Bloqueia por possibilidade de gravar diagnóstico falso na pauta.** A ocorrência em produção está [nao verificado].

## 2. Reexame dos cinco bloqueios da c16

| Bloqueio original | Parecer |
|---|---|
| B1 — Texto falso | Curado no contraexemplo estável. Pauta, assinatura e agrupador utilizam `texto_c14`. T10 verifica inclusive o HTML e a convivência dos dois rótulos. Persiste a inconsistência concorrente descrita acima. `app/escala/services/previsto_cego.py:64-70`, `app/chamados/services/fabrica_da_celula.py:310-319,403-406`, `app/escala/tests/test_o143_batida_sem_vinculo.py:320-343` |
| B2 — Pauta viva sem prazo | Curado sequencialmente, com preservação do identificador. Persiste a perda silenciosa descrita no primeiro bloqueio. `app/pautas/services.py:223-227`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365` |
| B3 — C14 promovida sobrevive à retração | Curado na origem. A permanência agora exige batida atribuída ao dia, inclusive para a assinatura originalmente ordinária. T12 cobre a transição e o controle ativo. `app/escala/services/cadastro_realidade.py:1365-1379`, `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380` |
| B4 — Horizonte temporal diferente | Curado para a alimentação do fato posterior. T13 verifica a medida, a lista e o carregador unitário. `app/ponto/supra_juiz.py:233-235`, `app/escala/services/cadastro_realidade.py:1355`, `app/escala/tests/test_o143_batida_sem_vinculo.py:383-407` |
| B5 — Consulta cadastral individual na C14 | Curado no ramo da C14. A lista carrega por empresa, reutiliza o histórico e entrega as marcas ao juiz. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:198-203` |

Os cinco contraexemplos sequenciais possuem selos correspondentes. A execução independente desses testes nesta verificação está [nao verificado]. [nao verificado]

## 3. D9 e a porta canônica da c18

### Escrita, trilha e contador

`complementar_pauta_sem_prazo` está no módulo proprietário da escrita. Usa `_trilha` e `lavrar`, os mesmos mecanismos utilizados por `escrever` e, indiretamente, por `responder`. A alteração da pauta, sua trilha e a relavra estão dentro de `transaction.atomic`. `app/pautas/services.py:203-238,422-426`

Em caso de sucesso, preserva:

- PK, âncora, autoria, destinatário, data de criação e estado de leitura, pois atualiza somente texto e prazo. `app/pautas/services.py:223-224`
- Reconhecimento da pauta pelo seletor e pelo contador cadastral, pois o novo formato integra a expressão regular da família. `app/chamados/services/fabrica_da_celula.py:329-342,367-379`
- Contador departamental, recalculado pela própria porta `lavrar`. `app/pautas/services.py:227,397-412`

Uma pauta anteriormente lida continua lida após a complementação. Seu texto e prazo novos aparecem na consulta, mas ela não volta a contribuir para o número de não lidas. `app/pautas/services.py:223,409`, `app/pautas/views.py:37-43`

### Ordem das travas

| Caminho | Ordem observada |
|---|---|
| Fábrica O50/O143 | Colaborador → seleção da pauta → `UPDATE` ou criação → contador. `app/chamados/services/fabrica_da_celula.py:396-419`, `app/pautas/services.py:223-227` |
| DP marca feita ou lida | Atualização da pauta → contador. `app/pautas/services.py:242-257,271-290` |
| Sistema marca feita ou autor cancela | Atualização da pauta → contador. `app/pautas/services.py:294-336` |
| Escrita manual e resposta | Criação de pauta → contador. A resposta cria uma filha. `app/pautas/views.py:72-88,109-115`, `app/pautas/services.py:203-238` |
| Agrupador E4B | Contador DP → travas das âncoras de competência → criação. `app/chamados/services/fecho_runtime.py:105-110,130-142` |

**Duas fábricas para o mesmo colaborador ficam serializadas.** A trava efetiva da linha existe em `trava_na_ordem`, e ambas consultam o juiz somente depois dela. O `select_for_update` adicional sobre Pauta era dispensável para essa exclusão mútua específica. `app/chamados/models.py:3241-3249,3301-3306`, `app/chamados/services/fabrica_da_celula.py:396-419`

A garantia é da fábrica cooperante. A criação manual aceita texto e âncora próprios, e o modelo possui índice de âncora, sem restrição de unicidade para essa família de pautas. `app/pautas/views.py:72-82`, `app/pautas/models.py:113-133`

### Selo da fábrica

A mordida original sobre trava, juiz, escrita e bloco atômico foi preservada. A c18 ainda passou a rejeitar qualquer chamada a `save` dentro da fábrica. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:205-250`

O novo ramo, entretanto, admite uma chamada a `complementar_pauta_sem_prazo` em qualquer descendente AST do `if posterior`. Uma chamada enterrada em `if False`, ou uma seleção que perdeu o filtro da âncora, pode satisfazer o selo estrutural. T11 protege o comportamento sequencial, com apenas um colaborador neste cenário. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:214-226`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365`

Essa lacuna fica na fila.

## 4. D10/D11 e alcance dos consumidores

### C14

| Fotografia atual | Resultado |
|---|---|
| Desligado, batida atribuída ao dia posterior | Permanece, inclusive com vínculo. |
| Desligado, batida retratada, futura ou atribuída a outro dia | Sai. |
| Ativo, assinatura ordinária, batida atual, sem vínculo | Permanece ordinária. |
| Ativo, assinatura ordinária, batida retirada ou vínculo corrigido | Sai. |
| Reativado, assinatura originalmente posterior | Sai. |

`app/escala/services/cadastro_realidade.py:1365-1379`, `app/ponto/supra_juiz.py:229-243`

A mudança para quem não está desligado é a revalidação da existência da batida na C14 ordinária, prevista pela D10 e comprovada pelo controle de T12. Os insumos ordinários do juiz conservam seus critérios. `app/escala/tests/test_o143_batida_sem_vinculo.py:367-380`, `app/ponto/supra_juiz.py:244-253`, `app/ponto/management/commands/e6_oraculo.py:102-115`

### Horizonte

O limite chega aos dois carregadores do fato posterior e à consulta histórica que filtra `timestamp__lte=ate`. `app/ponto/management/commands/e6_oraculo.py:199`, `app/ponto/supra_juiz.py:234-235`, `app/escala/services/cadastro_realidade.py:1355`, `app/ponto/turnos.py:3158-3160`

O oráculo de minutos e a consulta de turnos continuam com suas janelas próprias. Portanto, a correção demonstrada refere-se ao insumo `data_desligamento_com_batida`. A correção temporal de todos os demais insumos do juiz está [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:154-173,204-213`

### Consumidores do censo

| Consumidor | Efeito verificado |
|---|---|
| Teto/C9 | Pode alterar o dono publicado para o par separado. Grava resultado diagnóstico em `MetricaSnapshot`. `app/ponto/services/teto_na_lista.py:68-86,110-116` |
| CXR/C12 | Pode alterar o dono do item publicado pelo motor. Grava resultado diagnóstico em `MetricaSnapshot`. `app/ponto/services/cxr_na_lista.py:79-103,142-148` |
| Censo de fase | Pode alterar o dono dos dias lavrados para C10. A composição do dono ocorre depois da eventual chamada de cura. `app/ponto/management/commands/censo_fase_12x36.py:268-302` |
| Férias com batida | Pode alterar a coluna de dono no relatório emitido pelo comando. `app/ferias/management/commands/listar_ferias_com_batida.py:41-70` |
| C5 e C11 | Recebem o horizonte. Seus universos excluem desligados. `app/escala/services/cadastro_realidade.py:169-175,202,233-243,538-541,573-593` |
| Retenção | Continua perguntando ao juiz exclusivamente pelo defeito de folga. `app/folha/portas_retencao.py:375-388` |

Os quatro primeiros podem mudar no sentido correto quanto à presença do fato posterior. O dono final ainda depende dos demais insumos. Quantos efetivamente mudariam na frota está [nao verificado].

### Dinheiro, retenção e exportações

O caminho direto da lavra O143 grava snapshot e pauta. T5 compara integralmente o fechamento mensal, a exportação Domínio e as células antes e depois da lavra. `app/escala/management/commands/lavrar_previsto_cego.py:45-53,80-83`, `app/escala/tests/test_o143_batida_sem_vinculo.py:440-459`

Há alteração possível no conteúdo do PDF diagnóstico e do CSV do E6, que consomem o rótulo, detalhe ou dono. `app/escala/services/cadastro_realidade.py:1493-1496`, `app/ponto/management/commands/e6_oraculo.py:396-399,460-469`

Alteração monetária, retenção incorreta ou alteração do TXT entregue em produção [nao verificado].

## 5. D12/T14 — consultas

A alimentação da C14 deixou de consultar o cadastro individualmente por dia. O carregamento de colaboradores ocorre em lote, seguido de uma `CargaDaJanela` por empresa. As consultas ao histórico são reutilizadas para os colaboradores da carga. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/turnos.py:3304-3351`

O caminho rápido do juiz evita consultar folga, turnos, oráculo e fase quando já possui o fato posterior atribuído. `app/ponto/supra_juiz.py:238-243`, `app/ponto/management/commands/e6_oraculo.py:198-203`

**T14 mede a lista inteira do cenário**, com:

- Duas pessoas e um dia cada, totalizando duas ocorrências.
- Duas pessoas e três dias cada, totalizando seis ocorrências.
- Três pessoas e três dias cada, totalizando nove ocorrências.

As duas expansões exigem exatamente a quantidade inicial de consultas e verificam o dono publicado. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`

É um selo de crescimento dentro de uma empresa, com vínculos 6x1 e células preparadas. O helper chama `lista()` com a leitura da lavra do esmeril substituída. `app/escala/tests/test_o143_batida_sem_vinculo.py:93-95,410-424`

Fora desse ramo, há consultas residuais por vínculo/mês e consulta de existência de batida solta por dia. Constância de consultas para uma composição heterogênea da frota permanece [nao verificado]. `app/ponto/supra_juiz.py:249-251`, `app/escala/models.py:1388-1397`, `app/ponto/management/commands/e6_oraculo.py:204-206,225-230`

## 6. Adequação dos selos e mutantes

A seção 5 referida na pergunta está no relato da c17, x_9, fornecido no texto. As três adequações são estas:

| Selo | Parecer |
|---|---|
| Fábrica | Preserva a ordem e as contraprovas antigas. O ramo adicional tem a lacuna estrutural descrita na seção 3. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:209-250,322-384` |
| O66 | Preserva as asserções de furo, retração e classe T4.2. O dublê representa as marcas do fixture às 08h e passa a respeitar o horizonte. `app/chamados/tests/test_o66_classe_c_memoria.py:110-113,132-135,283-308` |
| Teto | Preserva a falha provocada na segunda consulta, a exigência de saída com erro e a ausência de item parcial. Encaminha `agora` à implementação original. `app/ponto/tests/test_col129_teto_vira_lista.py:126-137` |

A testemunha da C14 preserva a pergunta pelo colaborador e dia, agora pelo carregador em lote. `app/escala/tests/test_o143_batida_sem_vinculo.py:896-918`

Na c18, o E4 mantém a exigência de uma única escrita e acrescenta a recusa explícita da complementação ordinária. O dublê do beco confere `agora == AGORA` e conserva as asserções originais. `app/chamados/tests/test_e4_c20.py:81-109`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:112-119,234-241`

### Os oito mutantes da c17

O exame estático aponta estas mordidas:

| Mutante | Asserção material esperada |
|---|---|
| M10a | Texto verdadeiro da pauta. `app/escala/tests/test_o143_batida_sem_vinculo.py:328-329` |
| M10b | Rótulo correto do agrupador e HTML. `app/escala/tests/test_o143_batida_sem_vinculo.py:330-343` |
| M11 | Prazo preenchido na pauta existente. Também pode morrer pelo selo estrutural que exige `posterior`. `app/escala/tests/test_o143_batida_sem_vinculo.py:358`, `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:224-226` |
| M11-prazo | Prazo persistido. O patch da c17 precisa acompanhar a transferência da escrita para o serviço na c18. `app/escala/tests/test_o143_batida_sem_vinculo.py:358`, `app/pautas/services.py:223-227` |
| M12 | Retirada das duas C14 após retração. `app/escala/tests/test_o143_batida_sem_vinculo.py:377-380` |
| M13-lote | A futura não sustenta C14. `app/escala/tests/test_o143_batida_sem_vinculo.py:401-402` |
| M13-unitário | Ausência do insumo posterior na chamada ao juiz. `app/escala/tests/test_o143_batida_sem_vinculo.py:404-407` |
| M14 | Crescimento das consultas. Também pode morrer pela testemunha que exige a carga em lote. `app/escala/tests/test_o143_batida_sem_vinculo.py:426-438,913-915` |

**O placar fornecido tem somente M15 e M16.** Registra uma falha no censo dos escritores e uma na catraca de travas, respectivamente. Também registra controle de 401 testes verdes e RED com três resultados vermelhos. `x_5_placar.txt:1-4` [nao verificado]

A morte efetiva dos oito mutantes da c17, a asserção que matou cada um e a certificação RED de T10–T14 sobre c16 estão [nao verificado].

A volta integral fornecida registra **21.094 testes, zero vermelhos e Ruff zero**, para o hash solicitado. `x_6_volta.txt:1` [nao verificado]

## 7. Fila

1. **Pauta residual após correção do fato.** A C14 sai quando a batida é retratada ou a demissão desfeita. Pauta anterior pode permanecer viva porque a lavra vazia não atua sobre ela. `app/escala/services/cadastro_realidade.py:1378-1379`, `app/escala/management/commands/lavrar_previsto_cego.py:60-64`

2. **Resultado da complementação para pauta anteriormente lida.** O DP encontra o novo conteúdo, mas o evento novo não reacende a condição de não lida. A necessidade desse comportamento adicional está [nao verificado]. `app/pautas/services.py:223-227,409`

3. **Apertar o selo do ramo de complementação.** Cobrir seleção da mesma âncora, execução efetiva da chamada e preservação da pauta de outro colaborador. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:214-226`, `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365`

4. **Alcance do custo fora do cenário T14.** O carregador unitário ainda consulta o colaborador e pode carregar histórico individualmente. Medir consumidores unitários e composição mista da lista permanece [nao verificado]. `app/ponto/supra_juiz.py:205-212,231-235`, `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`

5. **Certificação dos oito mutantes da c17.** O anexo atual só permite conferir o resultado informado de M15 e M16. `x_5_placar.txt:3-4`

## Parecer final

As voltas 17 e 18 corrigiram os contraexemplos sequenciais B1–B5 e restabeleceram o escritor único da Pauta. Ainda há dois bloqueios de integridade na entrega ao DP, ambos identificados pela composição das portas reais. `app/chamados/services/fabrica_da_celula.py:397-419`, `app/pautas/services.py:223-227`, `app/escala/management/commands/lavrar_previsto_cego.py:70-83`

A ocorrência desses quadros em produção está [nao verificado].

Verificação exclusivamente por leitura, sem subagentes, sem execução de testes e sem criação, edição ou remoção de arquivos. Duas janelas de leitura ultrapassaram o limite aproximado solicitado sem justificativa prévia. `app/pautas/services.py:294-433`, `app/ponto/management/commands/e6_oraculo.py:101-232`

## 20/12 20:24 · sessao 7ea26ee9ed80 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: vermelho | proximo: validar o formato histórico das 381 recusas | onde: app/ponto/services/veredito_celula.py:535

## 1. JSON integral

Transcrição da execução fornecida no DADO RASPADO. Nova execução em produção [nao verificado].

```json
{"auditorias_invalidas_quantidade":381,"auditorias_lidas":665318,"auditorias_por_escritor":{"candidato_resolver":381,"lavra_status":58318,"lavra_veredito":605919,"nao_identificado":0,"resolver":700},"auditorias_por_motivo":{"a":381,"b":0,"c":0,"d":0,"e":0},"avisos_internos_por_etapa":{"auditoria_de_outra_porta":664237},"cobertura_colabs_por_etapa":{"D1":1016},"colabs_com_erro":0,"competencias":{"2026-10":{"exportacoes_comprovadamente_erradas":null,"medidas":{"D1_atos_auditados":{"colabs":65,"dias_em_exportada_hoje":0,"dias_fato":207,"dias_referencia":207,"registros":311,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}},"2026-11":{"exportacoes_comprovadamente_erradas":null,"medidas":{"D1_atos_auditados":{"colabs":28,"dias_em_exportada_hoje":0,"dias_fato":135,"dias_referencia":135,"registros":203,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":31496,"colabs_existentes":1016}},"2026-12":{"exportacoes_comprovadamente_erradas":null,"medidas":{"D1_atos_auditados":{"colabs":5,"dias_em_exportada_hoje":0,"dias_fato":13,"dias_referencia":13,"registros":16,"sem_dia_forte":0},"D1_parcial":{"colabs":0,"dias_com_minutos_medidos":0,"dias_em_exportada_hoje":0,"dias_fato":0,"dias_referencia":0,"dias_sem_medida_minutos":0,"minutos_previstos_medidos":0,"registros":0,"sem_dia_forte":0}},"minutos_efetivamente_corrigidos":null,"universo_limite_superior":{"colab_dias_calendario":30480,"colabs_existentes":1016}}},"completa":0,"data_consulta":"2026-12-20","desfechos_por_escritor":{"candidato_resolver":{"a":381},"lavra_status":{"outra_porta":58318},"lavra_veredito":{"outra_porta":605919},"nao_identificado":{},"resolver":{"aceita_D1":530,"fora_competencia":170}},"erros_por_etapa":{"auditoria":381},"erros_quantidade":381,"excluidas_lavra_identificada":664237,"ignoradas_x1_sem_acoes":664237,"interrupcao":0,"pk_por_motivo":{"a":[18701,22186,22189],"b":[],"c":[],"d":[],"e":[],"sem_assinatura":[]},"segundos":4.88,"sem_assinatura_identificada":0,"sem_competencia_forte_nas_tres_coortes":{},"universo_colabs":1016,"varredura_auditoria_completa":1}
```

## 2. Completude

**`completa=0`**, conforme JSON fornecido.

| Indicador | Resultado |
|---|---:|
| Varredura completa | 1 |
| Interrupção | 0 |
| Auditorias lidas | 665.318 |
| Cobertura de colaboradores D1 | 1.016/1.016 |
| Erros na etapa auditoria | 381 |
| Motivo (a) | 381 |
| Motivos (b), (c), (d), (e) | 0 cada |
| Tempo | 4,88 s |

Fonte dos números: DADO RASPADO fornecido. Reprodução independente [nao verificado].

As 381 recusas correspondem a candidatos a atos do Resolver cuja descrição falhou na expressão regular do formato atual. `app/ponto/services/veredito_celula.py:534-536`.

## 3. Classificação das recusas

| Classificação | Quantidade | Evidência |
|---|---:|---|
| Exclusão legítima — lavra de status | 58.318 | `app/ponto/portas/celula.py:1719-1723` |
| Exclusão legítima — lavra de veredito | 605.919 | `app/ponto/portas/celula.py:1734-1738` |
| Colaborador fora do universo (b) | 0 | JSON fornecido |
| Fora das competências pesquisadas | 170 | `app/ponto/janelas.py:36-45` |
| Candidato a defeito do filtro (a) | 381 | `app/ponto/services/veredito_celula.py:534-536` |

Quantidades extraídas do dado fornecido. Reprodução independente [nao verificado].

- **Exclusões legítimas de outra porta: 664.237.** A lavra e a auditoria do Resolver podem representar o mesmo ato. `app/ponto/services/veredito_celula.py:119-120`.
- **Das 381 recusas, nenhuma foi identificada como exclusão legítima.** Todas são candidatas a defeito do filtro. PKs de amostra fornecidas: **18701, 22186, 22189**.
- Confirmação de que as 381 pertencem a um formato histórico legítimo do Resolver: [nao verificado].

## 4. D1 e escopo da jan4

| Competência | Colabs | Dias auditados | Atos auditados | Parciais |
|---|---:|---:|---:|---:|
| 10/2026 | 65 | 207 | 311 | 0 |
| 11/2026 | 28 | 135 | 203 | 0 |
| 12/2026 | 5 | 13 | 16 | 0 |
| **Total** | | **355** | **530** | **0** |

Fonte dos números: DADO RASPADO fornecido. Reprodução independente [nao verificado].

**D1 medido sai do escopo da jan4 pelo critério de zero parciais nas três competências.**

A exclusão definitiva de D1 permanece [nao verificado], pois as 381 recusas ainda podem conter atos parciais pertencentes às competências pesquisadas.

## 20/12 20:07 · sessao 22237258d3dd · BO-ROTULO-FILA-DO-LAUDO-J1 · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED, mutante e volta | onde: app/folha/retrato_folha.py:1158

### Cura

- **D1:** a gaveta publica `Colab · não sei agora (autoridade sem resposta)` quando o C19 informa desconhecimento. Mapeamento único do envelope vigente. `app/folha/retrato_folha.py:1155-1162`.
- **D2:** RED escrito com foto canônica mista, perda das lâmpadas, falha da autoridade do calendário e abertura pela URL real. Exige o rótulo no resumo e no HTML, a ausência da negativa certa e a integridade da foto. `app/folha/tests/test_dono_cadastral_do_dia.py:519-543`.

### D3 — Mutante

Remover o tratamento de `nao_sei`, fazendo o desconhecimento cair em `sem_acao_exigivel`. Falha esperada na asserção do rótulo em `app/folha/tests/test_dono_cadastral_do_dia.py:539`.

```diff
diff --git a/app/folha/retrato_folha.py b/app/folha/retrato_folha.py
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1155,8 +1155,6 @@
                     porta = porta_da_tarefa(carga.tarefa(colab, data))
                     if porta and porta['rota'] == 'porta_app':
                         rotulo = 'Responder no app'
-                    elif porta and porta['nao_sei']:
-                        rotulo = 'não sei agora (autoridade sem resposta)'
                     else:
                         rotulo = ROTULOS_DO_BOTAO_DA_DATA['sem_acao_exigivel']
                     dias[data.isoformat()]['rotulo'] = rotulo
```

### D4 — Fila

- Duplicação de carga C19 na gaveta. `app/folha/retrato_folha.py:1120,1153`, `app/folha/portas_retencao.py:298`.
- Divergência da contagem de donos no recorte temporal. `app/folha/retrato_folha.py:622-629,1492-1498`.

### Prova

Sintaxe Python aprovada por compilação em memória dos dois arquivos alterados. RED, morte do mutante e suíte [nao verificado]. [nao verificado]

## 20/12 20:05 · sessao fdfd3541c5fc · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: executar aud.py e classificar as 381 recusas | onde: app/ponto/services/veredito_celula.py:534

## 1. Censo dos escritores

**Dois módulos escritores, três sítios de emissão** encontrados no código de produção da cópia.

| Sítio | `descricao` | `valor_depois` |
|---|---|---|
| `app/ponto/services/veredito_celula.py:534-536` | `veredito %s do colab #%s em %s: %s` | `{'veredito': veredito, 'acoes': acoes, 'erros': erros}` |
| `app/ponto/portas/celula.py:1719-1723` | `status do dia %s -> %s (veredito %s via %s)` | `{'veredito': v, 'via': via, 'protestos': protestos, 'status_dia': _alvo[0]}` |
| `app/ponto/portas/celula.py:1734-1738` | `veredito %s -> %s via %s` | `{'veredito': v, 'via': via, 'protestos': list(cel.protestos or []), 'status_dia': cel.status_dia}` |

Os três sítios desembocam no escritor físico `core.observ.evento`, que persiste integralmente a descrição e o JSON recebidos. `app/core/auditoria.py:17-20`, `app/core/observ.py:140-152`.

A constante `ACAO_TRILHA` é usada para leitura em `app/ponto/services/veredito_celula.py:75,116`. A constante `TOQUE_RESOLVER_DIA` também é usada para leitura em `app/chamados/juizes.py:1230,1476`.

O próprio leitor do dia decidido reconhece que a lavra e o log do Resolver podem descrever o mesmo ato. Contar ambos duplicaria atos de D1. `app/ponto/services/veredito_celula.py:119-120`.

Escritores históricos que já desapareceram da cópia [nao verificado].

## 2. Diagnóstico das recusas

| Escritor | Resultado esperado na x_1 | Decisão |
|---|---|---|
| Resolver | Passa pela expressão regular e pelo teste das listas | Incluir em D1. `app/ponto/services/veredito_celula.py:534-536` |
| Lavra de status | Expressão regular falha, chave `acoes` ausente, segue pelo `continue` | Exclusão legítima. `app/ponto/portas/celula.py:1719-1723` |
| Lavra de veredito | Expressão regular falha, chave `acoes` ausente, segue pelo `continue` | Exclusão legítima. `app/ponto/portas/celula.py:1734-1738` |

**Nenhum dos três formatos atuais explica diretamente as 381 recusas.** `x_1_sonda_2012b.py:318-362`, `app/ponto/services/veredito_celula.py:534-536`, `app/ponto/portas/celula.py:1719-1738`.

| Motivo | Interpretação |
|---|---|
| (a) | Candidato a ato do Resolver com descrição incompatível. Defeito do filtro se confirmada a legitimidade do formato histórico. |
| (b) | Colaborador ausente do universo atual. Exclusão coerente com `cortes`, com impacto histórico pendente de identificação. |
| (c) | Estrutura incompatível com as duas listas que o Resolver grava. |
| (d) | Data reconhecida pela expressão regular, porém inválida no calendário. |
| (e) | Exceção inesperada durante a classificação. |

Fonte da classificação e da ordem das recusas: `x_1_sonda_2012b.py:318-362`.

O laudo informa 381 erros sem atribuição a colaborador. Isso é compatível com falhas anteriores à atribuição de `cid`, inclusive (a). A distribuição verdadeira entre os cinco motivos permanece [nao verificado]. `x_2_laudo_2012b.md:5-9`, `x_1_sonda_2012b.py:318-362`.

## 3. Sonda `aud.py`

Preserva a ordem de classificação da x_1 para permitir comparar os 381 erros. Reconhece as duas assinaturas de lavra e contabiliza separadamente registros sem assinatura identificável que a x_1 ignoraria. Mantém D1 restrito aos atos com identidade, data e listas reconhecidas. `x_1_sonda_2012b.py:318-362`, `app/ponto/portas/celula.py:1719-1738`, `app/ponto/services/veredito_celula.py:534-536`.

Sonda proposta, execução [nao verificado].

```python
import datetime as dt
import hashlib
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.db import connection
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.medida_turno_do_par import censo
from escala.models import CelulaDia
from escala.utils import minutos_previstos_do_dia

from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    _dia_de_turno_da_pergunta,
    dia_do_fato,
    pergunta_respondida,
    pergunta_viva,
)
from chamados.models import (
    ChamadoColaborador,
    DecisaoPergunta,
    DisputaSupervisao,
    PerguntaDisputa,
)
from chamados.reconciliador import turnos_abertos_de
from chamados.services import materializacao
from chamados.services.disputa_emissao import (
    chamado_orfao_e_regularizavel,
)

from ponto import janelas
from ponto.models import Batida, FechamentoMensal, TurnoMaterializado
from ponto.propositor import dia_posicional_completo
from ponto.services.simular_dia import grade_dia, dia_perfeito
from ponto.services.veredito_celula import _marcos_do_dia, _abs_marcos
from ponto.turnos import dia_do_turno_da_batida


ANO = 2026
MESES = (10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
UM_DIA = dt.timedelta(days=1)
PRAZO = 420
MAX_IDS_ERRO = 3000

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()

# app/ponto/services/veredito_celula.py:534-536
RE_AUDITORIA = re.compile(
    r"^veredito \S+ do colab #(\d+) em "
    r"(\d{4}-\d{2}-\d{2}):"
)

# app/ponto/portas/celula.py:1719-1723
RE_LAVRA_STATUS = re.compile(
    r"^status do dia .* -> .* "
    r"\(veredito .* via (admin|cartorio)\)$"
)

# app/ponto/portas/celula.py:1734-1738
RE_LAVRA_VEREDITO = re.compile(
    r"^veredito .* -> .* via (admin|cartorio)$"
)

MOTIVOS = ("a", "b", "c", "d", "e")
ESCRITORES = (
    "resolver",
    "lavra_status",
    "lavra_veredito",
    "candidato_resolver",
    "nao_identificado",
)

CHAVES = (
    "D1_atos_auditados",
    "D1_parcial",
)


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


motivos = Counter({m: 0 for m in MOTIVOS})
escritores = Counter({e: 0 for e in ESCRITORES})
desfechos = defaultdict(Counter)
amostras = {
    m: [] for m in (*MOTIVOS, "sem_assinatura")
}

erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
contexto = [0, "inicio"]

cortes = {}
periodos = {}
fechamentos = {}
universo = defaultdict(Counter)
minutos = {}

total_colabs = 0
fim_auditoria = False
fim_normal = False
interrupcao = 0


def nova_metrica():
    return {
        "colabs": set(),
        "dias_fato": set(),
        "registros": set(),
    }


metricas = defaultdict(nova_metrica)


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1

    if len(erros_colab) + sum(motivos.values()) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()

    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


# Mesma funcao de competencia da x_1.
# app/ponto/janelas.py:36-45
def competencia(cid, dia):
    if dia is None:
        return None

    fim = janelas.periodo_apuracao_atual(
        dia, cortes[cid]
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.month
    return None


def carregar_universo():
    global total_colabs, fechamentos

    cols = list(
        Colaborador.objects
        .select_related("empresa", "usuario")
        .order_by("pk")
    )
    total_colabs = len(cols)

    # Mesmo universo de colaboradores e cortes da x_1.
    # app/ponto/janelas.py:22-60
    for c in cols:
        cid = c.pk
        corte = janelas.corte_da_empresa(c.empresa)
        cortes[cid] = corte

        periodos[cid] = {
            mes: janelas.periodo_apuracao(mes, ANO, corte)
            for mes in MESES
        }

        for mes, (ini, fim) in periodos[cid].items():
            universo[mes]["colabs_existentes"] += 1
            universo[mes]["colab_dias_calendario"] += (
                fim - ini
            ).days + 1

    fechamentos = {
        (cid, ano, mes): status
        for cid, ano, mes, status in (
            FechamentoMensal.objects.filter(
                Q(ano=ANO, mes__in=MESES)
                | Q(ano=ANO + 1, mes=1)
            ).values_list(
                "colaborador_id", "ano", "mes", "status"
            )
        )
    }

    for (cid, ano, mes), status in fechamentos.items():
        if ano == ANO and mes in MESES and status == "exportado":
            universo[mes]["colabs_com_exportada_hoje"] += 1

    return {c.pk: c for c in cols}


def identificar_escritor(match, descricao, depois):
    if match is not None:
        return "resolver"

    if not isinstance(depois, dict):
        return "nao_identificado"

    if "acoes" in depois:
        return "candidato_resolver"

    # Assinaturas da lavra.
    # app/ponto/portas/celula.py:1719-1738
    if (
        "veredito" not in depois
        or not isinstance(depois.get("protestos"), list)
    ):
        return "nao_identificado"

    via = depois.get("via")
    if via not in ("admin", "cartorio"):
        return "nao_identificado"

    for escritor, expressao in (
        ("lavra_status", RE_LAVRA_STATUS),
        ("lavra_veredito", RE_LAVRA_VEREDITO),
    ):
        m = expressao.fullmatch(descricao or "")
        if m is not None and m.group(1) == via:
            return escritor

    return "nao_identificado"


def registrar(mes, chave, cid, dia, pk):
    m = metricas[(mes, chave)]
    m["colabs"].add(cid)
    m["dias_fato"].add((cid, dia))
    m["registros"].add(pk)


def classificar_auditoria(pk, descricao, depois):
    cid = 0
    escritor = "nao_identificado"

    try:
        # Preserva a ordem das recusas da x_1:318-362.
        match = RE_AUDITORIA.match(descricao or "")
        escritor = identificar_escritor(match, descricao, depois)

        if match is None:
            if isinstance(depois, dict) and "acoes" in depois:
                return escritor, "a", cid

            if escritor in ("lavra_status", "lavra_veredito"):
                return escritor, "outra_porta", cid

            return escritor, "sem_assinatura", cid

        cid = int(match.group(1))

        try:
            dia = dt.date.fromisoformat(match.group(2))
        except ValueError:
            return escritor, "d", cid

        if cid not in cortes:
            return escritor, "b", cid

        mes = competencia(cid, dia)
        if mes is None:
            return escritor, "fora_competencia", cid

        if (
            not isinstance(depois, dict)
            or not isinstance(depois.get("acoes"), list)
            or not isinstance(depois.get("erros"), list)
        ):
            return escritor, "c", cid

        # app/ponto/services/veredito_celula.py:487-536
        parcial = bool(depois["acoes"] and depois["erros"])

        registrar(mes, "D1_atos_auditados", cid, dia, pk)

        if parcial:
            registrar(mes, "D1_parcial", cid, dia, pk)

        return escritor, "aceita_D1", cid

    except Exception:
        # O chamador contabiliza toda excecao como motivo (e).
        return escritor, "e", cid


def guardar_amostra(motivo, pk):
    if len(amostras[motivo]) < 3:
        amostras[motivo].append(pk)


def carregar_auditorias():
    global fim_auditoria

    # Sem corte por criado_em, conforme x_1:318-362.
    qs = LogAuditoria.objects.filter(
        acao="veredito_celula",
        modelo="CelulaDia",
    ).order_by("pk").values_list(
        "pk", "descricao", "valor_depois"
    )

    for pk, descricao, depois in qs.iterator(chunk_size=500):
        contexto[:] = [0, "auditoria"]

        escritor, motivo, cid = classificar_auditoria(
            pk, descricao, depois
        )

        escritores[escritor] += 1
        desfechos[escritor][motivo] += 1

        if motivo in MOTIVOS:
            motivos[motivo] += 1
            guardar_amostra(motivo, pk)
            erro(cid, "auditoria")

        elif motivo == "outra_porta":
            avisos_internos["auditoria_de_outra_porta"] += 1

        elif motivo == "sem_assinatura":
            avisos_internos["auditoria_sem_assinatura"] += 1
            guardar_amostra(motivo, pk)

    fim_auditoria = True


def medir_minutos(colaboradores):
    # Mesma medida de jornada prevista usada pela x_1.
    # app/escala/utils.py:2395
    dias = set()

    for mes in MESES:
        dias.update(
            metricas[(mes, "D1_parcial")]["dias_fato"]
        )

    for cid, dia in sorted(dias):
        contexto[:] = [cid, "minutos"]

        try:
            minutos[(cid, dia)] = minutos_previstos_do_dia(
                colaboradores[cid], dia
            )
        except Exception:
            erro(cid, "minutos")


def resumir(mes, chave):
    m = metricas.get((mes, chave), nova_metrica())
    dias = m["dias_fato"]

    r = {
        "colabs": len(m["colabs"]),
        "dias_fato": len(dias),
        "dias_referencia": len(dias),
        "registros": len(m["registros"]),
        "sem_dia_forte": 0,
        "dias_em_exportada_hoje": sum(
            fechamentos.get((cid, ANO, mes)) == "exportado"
            for cid, dia in dias
        ),
    }

    if chave == "D1_parcial":
        conhecidos = dias.intersection(minutos)

        r.update({
            "minutos_previstos_medidos": sum(
                minutos[d] for d in conhecidos
            ),
            "dias_com_minutos_medidos": len(conhecidos),
            "dias_sem_medida_minutos": len(dias - conhecidos),
        })

    return r


signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, PRAZO)

try:
    with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
        with timezone.override(TZ):
            with connection.execute_wrapper(so_select):
                contexto[:] = [0, "ambiente"]

                with connection.cursor() as cur:
                    cur.execute(
                        "SELECT current_user, current_schema(), "
                        "current_setting('transaction_read_only')"
                    )
                    role, schema, leitura = cur.fetchone()

                    if (
                        role != "leitor"
                        or schema != "juliani"
                        or leitura != "on"
                    ):
                        raise RuntimeError("Ambiente invalido")

                    cur.execute(
                        "SELECT set_config("
                        "'statement_timeout', '8000', false)"
                    )
                    cur.execute(
                        "SELECT set_config("
                        "'lock_timeout', '2000', false)"
                    )

                contexto[:] = [0, "universo"]
                colaboradores = carregar_universo()

                contexto[:] = [0, "auditoria"]
                carregar_auditorias()

                contexto[:] = [0, "minutos"]
                medir_minutos(colaboradores)

                fim_normal = True

except PrazoAtingido:
    interrupcao = 1
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

except LimiteErros:
    interrupcao = 2

except Exception:
    interrupcao = 3
    erros_colab[contexto[0]] += 1
    erros_etapa[contexto[1]] += 1

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)


sem_assinatura = sum(
    c["sem_assinatura"] for c in desfechos.values()
)

outra_porta = sum(
    c["outra_porta"] for c in desfechos.values()
)

saida = {
    "data_consulta": HOJE.isoformat(),
    "segundos": round(time.monotonic() - INICIO, 2),
    "completa": int(
        fim_normal
        and not erros_colab
        and sem_assinatura == 0
    ),
    "interrupcao": interrupcao,
    "universo_colabs": total_colabs,
    "varredura_auditoria_completa": int(fim_auditoria),
    "auditorias_lidas": sum(escritores.values()),
    "cobertura_colabs_por_etapa": {
        "D1": total_colabs if fim_auditoria else 0,
    },
    "erros_quantidade": sum(erros_colab.values()),
    "colabs_com_erro": sum(cid != 0 for cid in erros_colab),
    "erros_por_etapa": dict(erros_etapa),
    "avisos_internos_por_etapa": dict(avisos_internos),
    "auditorias_invalidas_quantidade": sum(motivos.values()),
    "auditorias_por_motivo": dict(motivos),
    "auditorias_por_escritor": dict(escritores),
    "desfechos_por_escritor": {
        e: dict(desfechos[e]) for e in ESCRITORES
    },
    "pk_por_motivo": amostras,
    "ignoradas_x1_sem_acoes": outra_porta + sem_assinatura,
    "excluidas_lavra_identificada": outra_porta,
    "sem_assinatura_identificada": sem_assinatura,
    "competencias": {},
    "sem_competencia_forte_nas_tres_coortes": {},
}

for mes in MESES:
    saida["competencias"][f"{ANO}-{mes:02d}"] = {
        "universo_limite_superior": dict(universo[mes]),
        "medidas": {
            chave: resumir(mes, chave)
            for chave in CHAVES
        },
        "minutos_efetivamente_corrigidos": None,
        "exportacoes_comprovadamente_erradas": None,
    }

print(json.dumps(
    saida,
    ensure_ascii=True,
    separators=(",", ":"),
    sort_keys=True,
))
```

A quantidade verdadeira de parciais em 10, 11 e 12/2026 continua [nao verificado].

## 20/12 20:05 · sessao a8a98f60cd47 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir HJ-068 na raia wt-ui | onde: app/chamados/services/fio.py:448

## (1) JÁ FAZ?

**Parcialmente.**

- **Fio somente com acionáveis: não.** O montador carrega todos os chamados do colaborador e o template percorre a lista inteira. `app/chamados/services/fio.py:464-472`, `app/templates/chamados/partials/modal_fio.html:69`
- **Histórico explícito: não.** As disputas encerradas continuam dentro dos cartões do mesmo fio. `app/templates/chamados/partials/modal_fio.html:417-457`
- **Contador: sim, na renderização completa.** Já conta pelo juiz `qs_na_fila`. Na renderização parcial, o contexto omite os contadores. `app/chamados/views.py:938-940,983-985`, `app/chamados/services/fio.py:721-742`

O juiz existente do acionável é `qs_na_fila`, que seleciona `COBRANCA` (aberto e em análise) e exclui o silêncio vigente. O contador completo já o lê. O fio ainda carrega o acervo integral, infringindo a LEI-AKITA 2. `app/chamados/services/painel.py:158-190`, `app/chamados/catalogo/motor.py:24-31`, `CLAUDE.md:14-16`

Há também uma divergência entre a pertença à fila e a partição por verbos. A própria composição das portas estabelece `qs_na_fila` como autoridade da pertença. `app/chamados/juizes.py:1813-1819,1839-1848`

## (2) QUANTO AFETA?

Consolidação das três partes de x_1 e x_2, com **997/997 colaboradores cobertos**.

| Medida | Colabs | Colab-dias | Colab-dias exportados |
|---|---:|---:|---:|
| `2.3_lista` — divergência da lista | 993 | 23.030 | 9.420 |
| `2.3_acionaveis` — acionáveis ausentes do fio | 0 | 0 | 0 |
| `2.2` — encerrados no fio | 871 | 22.304 | 9.286 |
| `2.3_parcial` — exposição potencial à perda do contador | 562 | 4.848 | 803 |
| `divergencia_juizes` | 14 | 14 | 7 |

Fonte da classificação — `app/chamados/services/fio.py:464-472`, `app/chamados/services/painel.py:188-190`, `app/chamados/services/verbos.py:30-62`, `app/folha/export.py:668-706`.

Como `2.3_acionaveis = 0` nas três partes, os **993 colaboradores e 23.030 colab-dias excedentes** de `2.3_lista` correspondem ao universo não acionável pelo juiz da fila. O resultado coincide com `2.1`. Medida x_1/x_2.

Dos excedentes, **40,9% dos colab-dias** pertencem a competências exportadas.

| Competência exportada | Colabs | Colab-dias |
|---|---:|---:|
| 06/2026 | 27 | 283 |
| 07/2026 | 157 | 960 |
| 08/2026 | 423 | 4.281 |
| 09/2026 | 515 | 3.896 |

Medida x_1/x_2, `2.3_lista`. O total de colaboradores distintos entre competências exportadas é [nao verificado].

**Dinheiro errado exportado: não demonstrado.** A sonda verifica a existência de TXT vigente na competência do fato. Ela não compara valores de rubricas, devido e pago. Prejuízo financeiro [nao verificado]. `app/chamados/juizes.py:177-237`, `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-706`

A medida também identifica 4.057 chamados excedentes sem dia do fato, cuja competência é [nao verificado]. Medida `2.3_lista`, x_1/x_2.

## (3) CABE NA ORIGEM?

**Sim. Basta corrigir a composição do leitor existente.**

Ler `qs_na_fila` uma vez, derivar dela a lista operacional, o contador e a âncora da próxima ação. Preservar o acervo em Histórico explícito. O juiz dos encerrados também existe, em `ENCERRADOS`. `app/chamados/services/painel.py:188-190`, `app/chamados/services/fio.py:683-694`, `app/chamados/catalogo/motor.py:30`

Um aviso sozinho deixaria a divergência entre lista e contador. A cura realiza a L-002. `app/docs/LEIS.md:60`

## (5)/(6) APETITE

**Estimativa de teto pequeno:** uma volta de construção e uma de verificação, quatro arquivos de produção e um de teste, estimativa [nao verificado]. [nao verificado]

**ARQUIVOS**

- `app/chamados/services/fio.py:697` — contexto comum e partição pelo juiz.
- `app/chamados/views.py:920` — renderização completa consumindo a mesma composição.
- `app/templates/chamados/partials/modal_fio.html:15,69` — contador, acionáveis e Histórico.
- `app/templates/chamados/painel_gestao.html:562-570` — preservar a abertura e navegação para cartões históricos.
- `app/chamados/tests/test_fio_contador_ativos_pela_fila.py:43-65` — ampliar o teste existente para igualdade entre lista e contador, inclusive após renderização parcial.

A navegação e o HTMX já existem no template do painel, permitindo estimar zero alterações em `static/`. `app/templates/chamados/painel_gestao.html:556-576`

Existe consulta ao Histórico e aos Arquivados no painel principal, mas ela não corrige a composição do fio lateral. `app/templates/chamados/painel_gestao.html:153-163,433-444`

O literal do corte ENTRADA-COM-APETITE-V2-2012-1905 permanece [nao verificado] na cópia.

## CONCLUSÃO — OBRA

Passou nas três condições da ENTRADA-DE-OBRA: defeito existente, 993 colaboradores afetados e cura pequena na origem do leitor. Escopo exclusivo de tela, conforme HJ-068. `CLAUDE.md:233-238`, `app/docs/BACKLOG.md:3451`

**DECIDIDO PELA LEI PARADA 3 (ENTRADA-DE-OBRA) + L-002: OBRA | contestavel**

## 20/12 20:01 · sessao e4844b22076d · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:335

### D1 — Cura entregue

O segundo callback registra a trava da Empresa, necessária para B1 da m8. Sua permanência na fila permite verificar a posse da trava durante a transação (`app/folha/export.py:582-627`).

O selo agora exige exatamente dois callbacks, confere o sentinela e a identidade da Empresa, executa ambos e preserva o teto de quatro consultas (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:335-342`).

### D2 — RED e mutantes

Sítios reconstruídos pelo diff da m8 e pelos testes que mataram os mutantes em x_3. Os patches individuais originais estão [nao verificado]. [nao verificado]

| Mutante | Sítio correspondente | Encostado |
|---|---|---|
| M1 | `app/ponto/portas/celula.py:280-289` — trava na regeneração composta | Não |
| M2 | `app/ponto/portas/celula.py:734-736` — edição | Não |
| M3 | `app/ponto/portas/celula.py:285-289` — regeneração autônoma | Não |
| M4 | `app/ponto/portas/celula.py:1387-1389` — reversão | Não |
| M5–M7 | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:152-199` e `app/escala/services/cadastro_realidade.py:652,1121` — cabeça, deduplicação e C11. Associação individual [nao verificado]. | Não |
| M8 | `app/holerite/management/commands/processar_lote_holerite.py:139-147` — publicação | Não |

Os sete testes T8 permanecem intactos (`app/folha/tests/test_consumidores_competencia_paga.py:607-1225`). Nova execução dos mutantes [nao verificado].

**RED esperado do selo ajustado:** na m7d, uma entrada na fila provoca falha na igualdade com dois (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:335`).

**Mutante para o Code:** substituir por `pass` o registro `conn.on_commit(_TravaDaEntrega(empresa_id))` em `app/folha/export.py:618`. O selo deve falhar por ausência do segundo callback. Execução [nao verificado].

### D3 — Escopo preservado

Único arquivo alterado — `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:324-342`. K9/K10, travas e selo c30 preservados.

`ast.parse` e `git diff --check` passaram. Suite e selos [nao verificado], conforme o brief. A certificação permanece com o Code e o opus verificador. [nao verificado]

_5929 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
