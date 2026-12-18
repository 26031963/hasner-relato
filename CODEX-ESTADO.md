# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 01:05** · publicado em **18/12/2026 01:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 01:05 · sessao e85ff94cd183 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir o I6 e distinguir o encerramento por desligamento dos demais fechamentos por cascade | onde: app/chamados/management/commands/auditar_invariantes_chamados.py:539

## BLOQUEIO

**1. O I6 passa a acusar desligamentos corretamente executados.**

A via `desligamento` produz deliberadamente `False` no juiz de materialização de fato. O I6 seleciona perguntas de disputas fechadas sem `recusa_motivo` que recebem esse veredito. A via nova também está ausente dos dois conjuntos que determinam o piso do I6.

Consequentemente, uma liquidação bem-sucedida pode aumentar o número de violações. O próprio teste da liquidação exige o veredito `False`, fornecendo o cenário necessário para a contraprova. [nao verificado]

`app/chamados/juizes.py:774` · `app/chamados/models.py:4690` · `app/chamados/models.py:4726` · `app/chamados/management/commands/auditar_invariantes_chamados.py:49` · `:539` · `:745` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:305`

**2. O veto central de `VIA_CASCADE` impede reaberturas legítimas de colaboradores ativos.**

A via `cascade` possui produtores além do desligamento:

- Ajuste retroativo de turno, inclusive `batida_ausente`. `app/ponto/services/justificativa.py:71` · `:583`
- Liberação de bloqueio de entrada por justificativa. `app/ponto/services/justificativa.py:108`
- Materialização de regularização externa. `app/chamados/services/regularizacao_ext.py:209`
- Substituição de aceite de escala. `app/colaboradores/services/vinculo.py:417`
- Liquidação do desligamento. `app/colaboradores/services/desligamento.py:252`

Todos convergem para `encerrar`, cujo evento grava `cascade`. A nova recusa automática trata igualmente essas origens. `app/chamados/reconciliador.py:547` · `app/chamados/models.py:1844` · `app/chamados/catalogo/motor.py:95` · `app/chamados/models.py:1440`

Há consumidor real que precisa dessa distinção. Se a grade volta a acusar um dia anteriormente regularizado por saída retroativa, ela reutiliza o chamado `batida_ausente` encerrado e tenta `reabrir()`. O novo veto impede essa recuperação mesmo quando a premissa voltou a ser verdadeira. `app/ponto/management/commands/reconciliar_grade.py:507` · `:530`

A troca das fixtures para `VIA_LEGADO` preserva as asserções genéricas de visibilidade, mas retira precisamente essa combinação de via e reabertura dos testes. `app/chamados/tests/test_b2d_resposta_visivel.py:22` · `:80` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:269`

**3. A emissão confunde identidade recusada com identidade viva deduplicada.**

Considere dois dias do mesmo motivo após readmissão. O primeiro tem identidade encerrada por desligamento. O segundo já possui pergunta viva na disputa atual.

- O primeiro retorna `None` e entra em `identidades_recusadas`.
- O segundo é pulado pelo dedup anterior à porta e fica ausente da lista `perguntas`.
- Se a leitura dos pendentes encontra novamente essas mesmas identidades, a condição final desfaz a atualização e devolve `None`.

`app/chamados/services/disputa_emissao.py:434` · `:471` · `:739` · `:747`

O detector entrega vários dias no mesmo motivo. A API interpreta esse retorno como `em_disputa=False` e esvazia os motivos da resposta, embora exista disputa viva com pergunta daquele dia. `app/chamados/detector_anomalias.py:35` · `:50` · `app/api/views.py:759` · `:813`

Falta distinguir o dedup bem-sucedido da recusa da identidade para cumprir a condição de desfazer **somente quando todas foram recusadas**. Incidência em produção [nao verificado].

**4. O painel amplia a autorização de leitura das respostas.**

O informativo integral passou a ser renderizado por um endpoint que exige apenas `ver_cadastro`. A tela anterior de auditoria exige `ver_saude_sistema`. O fio de chamados exige perfil gestor, enquanto o detalhe restringe o acesso do usuário comum ao próprio chamado. [nao verificado]

`app/colaboradores/views.py:272` · `:320` · `app/templates/colaboradores/partials/painel_vinculo.html:66` · `app/core/views.py:684` · `app/chamados/views.py:37` · `:371` · `:674`

As permissões podem ser concedidas individualmente por setor. Portanto, existe combinação autorizada pelo código para leitura cadastral sem acesso anterior às respostas daqueles colaboradores. A existência de usuários de produção nessa combinação permanece [nao verificado]. `app/colaboradores/mixins.py:322` · `:352`

## FILA

1. **Cronologia desconhecida invisível no auditor.** A k8 exclui do I5a os chamados cuja efetivação não possui instante comprovado. O dry continua contando essas linhas. Essa distribuição está prevista no recorte x_4, mas o auditor isolado perde a cobertura anterior dos casos incertos. `app/chamados/services/trilha_reabertura.py:60` · `:84` · `app/chamados/management/commands/auditar_invariantes_chamados.py:662` · `app/chamados/management/commands/reparar_passivo_desligamento.py:52`

2. **Escritores manuais com fotografia antiga.** `encerrar_perguntas_com_fato` seleciona o lote antes da escrita, e sua porta pode substituir a via sem reler sob C. `relavrar_via_i6` também entrega instâncias previamente carregadas ao escritor. A sobreposição com a cascata exige verificação. A primeira deficiência já consta no backlog da base. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41` · `:67` · `app/chamados/models.py:4112` · `app/chamados/management/commands/relavrar_via_i6.py:102` · `app/docs/BACKLOG.md:3333`

3. **Ampliação tardia do conjunto de travas na reabertura.** O resolver pode chegar à reabertura depois de travar D e Ch. A nova releitura amplia o conjunto por `fecho_do_repasse`, inclusive para disputas históricas. A ocorrência de ciclo efetivo com outro dono permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:2158` · `:2336` · `app/chamados/models.py:1564` · `app/chamados/services/disputa_emissao.py:1074`

4. **Sobras de documentação e de predicado.** A docstring de `abrir` ainda promete devolver intacta a pergunta encerrada, embora a porta devolva `None`. A declaração em texto também conserva uma comparação própria de via, equivalente ao método `encerrada_no_desligamento`. `app/chamados/models.py:3427` · `:3581` · `:3079` · `app/chamados/services/declaracao_texto.py:290`

5. **Limitação dos selos textuais.** O selo F3 da k9 verifica a existência da chamada ao juiz, mas não o efeito da guarda. O selo de saída identifica as duas guardas pela expressão AST, sem demonstrar semanticamente que elas foram executadas sob a trava correta. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142`

## 1–2. Retorno aos seis bloqueios da k4

| Bloqueio k4 | Resultado na k8/k9 | Evidência |
|---|---|---|
| B1. Retomada confirmada | Resolvido por cura | `app/chamados/signals.py:133` |
| B2. Identidade encerrada com dia divergente | Resolvido por volta do reuso à base, com recusa explícita | `app/chamados/models.py:3468` · `:3581` |
| B3. Costura e rechaveamento | Resolvido por cura | `app/chamados/services/fio.py:1184` · `:1344` |
| B4. Recusa por motivo e repasse vazio | Parcialmente resolvido por volta à base. Resta o bloqueio 3 deste laudo | `app/chamados/services/disputa_emissao.py:739` · `:1397` |
| B5. Mensagem descartada | Resolvido por volta à base | `app/chamados/services/acoes_chamado.py:298` · `app/chamados/services/fio.py:987` |
| B6. Informativo truncado | Conteúdo integral resolvido por cura. Resta o bloqueio 4 deste laudo | `app/colaboradores/services/desligamento.py:264` · `app/colaboradores/views.py:325` |

No recorte da emissão, `identidades_recusadas` tem leitor efetivo. O `encerrados` restante pertence à consulta de estoque usada pela trava. O catálogo de `desligamento_revisao` conserva utilidade na apresentação do acervo histórico. `app/chamados/services/disputa_emissao.py:261` · `:669` · `:747` · `app/chamados/services/janela_colab.py:36`

A sobra concreta relativa à identidade encerrada é a documentação apontada na fila 4. A confirmação integral dos imports, argumentos e hunks retirados contra a base fica [nao verificado].

## 3–9. Portas e execução

**3. Emissão e repasse.** Quando o segundo dia ainda precisa nascer, a primeira recusa executa `continue`, e a leitura dos dias pendentes continua. Se o segundo retorna uma pergunta, o agregado confirma. O caso em que o segundo já existe apresenta o bloqueio 3. `app/chamados/services/disputa_emissao.py:284` · `:471` · `:743`

`RepasseSemPerguntas` sai do atomic antes de registrar `repasse_recusado`, com `estrito=True`. A estrutura assegura uma trilha por execução recusada, sujeita ao eventual rollback do atomic externo. `app/chamados/services/disputa_emissao.py:1204` · `:1400` · `:1423`

Para ativo que jamais sofreu desligamento, as duas guardas de nascimento recusado exigem situação desligada ou identidade com a via própria. Não encontrei produtor ordinário dessa via para o ativo sem desligamento. `app/chamados/models.py:3503` · `:3581` · `:3830` · `app/colaboradores/services/desligamento.py:244`

**4. Consumidores de `None`.** Os chamadores diretos encontrados tratam a recusa.

| Chamador | Tratamento | Onde |
|---|---|---|
| `abrir` e `abrir_conversa` | Propagam o par | `app/chamados/models.py:3437` · `:3449` |
| Emissão | Acumula a identidade e continua | `app/chamados/services/disputa_emissao.py:471` |
| `_criar_pergunta_se_couber` | Retorna indicador falso | `app/chamados/services/disputa_emissao.py:904` · `:915` |
| Declaração e aplicação em texto | Recusa declarada | `app/chamados/services/declaracao_texto.py:407` · `:714` |
| Âncora | Desfaz a operação | `app/chamados/services/disputa_emissao.py:1517` |
| Reabertura administrativa | Levanta recusa no atomic | `app/chamados/services/acoes_disputa.py:284` |
| Selfie retroativa | Incrementa apenas com disputa devolvida | `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` |
| Foto recebida | Confere via relida | `app/api/foto_recebida.py:71` |

**5. N5.** Os caminhos de silêncio, ausência coberta, nascimento recusado e follow-up já existente continuam saindo sem push ou incremento. A urgência ainda é examinada antes do dedup diário. O nascimento e a atualização efetiva continuam incrementando `processados`. O push fica depois do atomic local, seguido pelo repasse de órfãos no ramo de nascimento. `app/ponto/management/commands/processar_alertas_avancados.py:102` · `:120` · `:150` · `:163` · `:179` · `:206`

**6. Retomada pós-commit.** O receiver volta a agendar a retomada quando a última disputa fecha pela cascata. O materializador exige lote confirmado, procura disputa aberta e registra somente os horários dos itens confirmados, passando pelo chokepoint da batida. `app/chamados/signals.py:133` · `app/chamados/services/regularizacao_ext.py:53` · `:64` · `:121` · `:214`

Assim, a batida anteriormente confirmada pode entrar depois do desligamento. A origem continua `reg_externa`. O teste exige a materialização somente depois do callback e exatamente uma batida. `app/chamados/tests/test_reg_externa_disputa_beco.py:184` · `:201` · `app/ponto/registro_batida.py:171`

**7. Releitura da costura.** A guarda agora antecede a preparação do dia, inclusive na volta para destino nulo. O rechaveamento relê a linha e recusa a mesma via. `app/chamados/services/fio.py:1183` · `:1343`

Os chamadores examinados entregam dia e destino por argumentos ou usam instâncias carregadas do banco. O agrupamento grava seu contexto antes da costura. Não encontrei mudança ainda não gravada de pergunta que precise sobreviver ao novo `refresh_from_db`. `app/chamados/services/declaracao_texto.py:399` · `app/chamados/services/limbo_folgas.py:245` · `:277` · `app/chamados/reconciliador.py:1144` · `:2003` · `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135`

**8. Painel.** Há uma consulta adicional a `LogAuditoria` quando existe desligamento entre as seis linhas recentes do histórico. Sem essas linhas, são zero consultas adicionais. O acesso aos textos é em lote, sem consulta por pergunta. A ampliação de autorização constitui o bloqueio 4. `app/colaboradores/views.py:314` · `:320` · `:337`

**9. Passivo.** O comando usa `fecho_do_repasse` e `universo_da_liquidacao`, as mesmas funções usadas pelo executor. O dry emprega um retrato de leitura, o executor recalcula e confirma o universo sob trava. `--apply` levanta `CommandError` antes de consultar ou escrever. `app/chamados/management/commands/reparar_passivo_desligamento.py:22` · `:37` · `app/colaboradores/services/desligamento.py:172` · `:225`

O teste exige ausência de `INSERT`, `UPDATE`, `DELETE` e `FOR UPDATE`, além de zero consultas no apply recusado. `app/chamados/tests/test_reparar_passivo_desligamento.py:50` · `:69`

## 10–19. Selos, auditor e deltas

**10. Testes retirados ou ajustados.** As asserções da retomada, da costura, do informativo integral, do repasse e do POST combinado permanecem representadas na árvore. `app/chamados/tests/test_reg_externa_disputa_beco.py:172` · `app/chamados/tests/test_raiz_disputa_costura.py:178` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:282` · `app/chamados/tests/test_desligado_porta_do_chamado.py:293` · `:398`

A perda relevante está nas fixtures que deixaram de testar a via `cascade` com reabertura automática, conforme bloqueio 2. O inventário completo de todas as afirmações removidas no x_2 fica [nao verificado].

**11. Classes que já reprovaram a obra.**

| Classe | Achado |
|---|---|
| Juiz duplicado | A declaração conserva comparação equivalente ao método da pergunta. Fila 4. `app/chamados/services/declaracao_texto.py:290` |
| Escritor fora da porta | Comandos manuais da fila 2. `app/chamados/models.py:4107` |
| Relógio fora da borda | Tela e cron entregam `hoje`; o executor passa o instante do fecho. `app/colaboradores/views.py:1574` · `app/colaboradores/services/desligamento.py:181` |
| Derivação paralela | Dry e cascata leem a mesma seleção. `app/chamados/management/commands/reparar_passivo_desligamento.py:37` |
| Selo sem mordida | Limitações textuais na fila 5. Os mutantes desta volta ainda estão [nao verificado]. |
| Campo com dois significados | `via_encerramento='cascade'` ainda significa encerramentos de naturezas distintas. Bloqueio 2. `app/chamados/catalogo/motor.py:95` |
| Ordem de trava invertida | Ampliação tardia descrita na fila 3. `app/chamados/services/disputa_emissao.py:2336` |

**12. Auditor.** I23 está publicado na árvore. I5b–I5d permanecem, I5f conta automáticos e I5g é apresentado como informativo. `app/chamados/management/commands/auditar_invariantes_chamados.py:675` · `:680` · `:1136` · `:1871`

O caso de cronologia desconhecida sai de I5a/I5f/I5g e é contabilizado no dry. A alteração indireta de contagem do I6 é bloqueante, mesmo com seu bloco textual preservado. `app/chamados/services/trilha_reabertura.py:84` · `app/chamados/management/commands/reparar_passivo_desligamento.py:56` · `app/chamados/management/commands/auditar_invariantes_chamados.py:539`

**13. Contrato de saída.** O selo continua exigindo dia do ponto único para as demais saídas e rejeita uma tupla literal sem linha fora das duas guardas. Também conserva o mutante que troca a guarda da canônica por materialização genérica. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` · `:155` · `:214`

O que o selo deixa passar é uma implementação incorreta do predicado invocado, ou uma localização indevida da guarda com a mesma expressão AST. O contrato runtime continua conferindo as saídas com linha. `app/chamados/models.py:3471` · `app/chamados/services/fio.py:1472`

**14. Fixture do repasse parcial.** A inclusão do par anterior preserva a prova. Os dois dias continuam com os dois marcos faltantes. O teste exige via própria nas perguntas antigas, recusa do primeiro repasse com a trilha `identidades_recusadas`, ausência de disputa nova vazia e nascimento dos dois marcos exclusivamente no outro dia. `app/chamados/tests/test_desligado_porta_do_chamado.py:310` · `:325` · `:349` · `:376` · `:389`

O caso de repetição quando a pergunta do outro dia **já existe** permanece descoberto por essa fixture, conforme bloqueio 3.

**15. Troca de vias nas fixtures.** A alteração do helper efetivamente alcança testes herdados de visibilidade, pendências, projeção, disputa muda e entradas pendentes. `app/chamados/tests/test_b2d_resposta_visivel.py:22` · `app/chamados/tests/test_relatorio_pendencias_lei.py:12` · `app/chamados/tests/test_b5_pergunta_projecao.py:8` · `app/chamados/tests/test_hx_disputa_muda.py:14` · `app/chamados/tests/test_hx_entradas_pendentes.py:15`

A troca para `VIA_SISTEMA` conserva o teste da travessia terminal→terminal e do receiver. A cobertura de `cascade` nesse percurso diminui. Há produtores reais da via para ativos, enumerados no bloqueio 2. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:260` · `:269`

**16. F4e.** A testemunha conserva a verificação pelo PID bloqueador e exige que o comando observado seja o mesmo antes e depois da consulta. O classificador passa a consumir o SQL registrado pelo wrapper em execução. `app/ponto/tests/test_f4e_ordem_batida.py:133` · `:270` · `:284`

A prova de ordem permanece nas asserções reais: trava de C antes do `UPDATE` no flip e conclusão do `INSERT` do app enquanto a correção segura C. `app/ponto/tests/test_f4e_ordem_batida.py:326` · `:334` · `:395` · `:422`

**17. C20.** A mudança pode afetar um colaborador ativo cuja instância carregada ainda contém empresa desatualizada. A releitura passa a acontecer também na entrada interna de declaração de falta. O caminho continua usando os juízes existentes. `app/ponto/services/veredito_celula.py:371` · `:501` · `app/ponto/services/declarar_dia.py:215` · `app/chamados/services/trava_do_colaborador.py:146`

Mudança concreta de veredito de dia ativo na frota [nao verificado].

**18. Relógio e inventário.** Os quatro arquivos possuem congelamento real:

- `app/chamados/tests/test_reg_externa_disputa_beco.py:184`
- `app/colaboradores/tests/test_desligar_guards.py:13`
- `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96`
- `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139`

A retirada da lista corresponde ao critério por arquivo do selo. Isso não certifica congelamento de todos os métodos individuais. `app/core/tests/test_selo_teste_sem_relogio.py:34`

A entrada de `FORA_DE_PIPELINE` descreve corretamente JSON, dry padrão, apply recusado e ausência de agendamento. `app/config/crons.py:827` · `app/chamados/management/commands/reparar_passivo_desligamento.py:19`

**19. Delta do cursor F4e.** O teste injeta um cursor cujo `fetchone()` devolve o PID bloqueador e a fotografia SQL anterior. A asserção exige `('trava', COLABORADOR)` e verifica que o wrapper limpa `comando_em_execucao`. `app/ponto/tests/test_f4e_ordem_batida.py:158`

As chamadas concorrentes continuam omitindo `cursor`, o que executa `connection.cursor()`. A costura preserva esse caminho. `app/ponto/tests/test_f4e_ordem_batida.py:257` · `:316` · `:413` · `:459`

**K9:** a asserção textual agora corresponde à chamada real do juiz e preserva a proibição de `dia_em_competencia_exportada`. A correção é procedente. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/services/disputa_emissao.py:1560`

## Censo dos campos e portas alcançados

| Campos | Quem escreve | Quem lê |
|---|---|---|
| `situacao`, `data_demissao`, `motivo_desligamento` | Agendamento, efetivação e reativação. `app/colaboradores/services/desligamento.py:201` · `:230` · `:322` | Juiz, cron, guarda sob C. `app/colaboradores/services/desligamento.py:34` · `:161` · `app/chamados/services/trilha_reabertura.py:8` |
| `empresa`, `empresa_id`, situação relida | Cadastro e entrega da instância relida. `app/colaboradores/services/colaborador.py:126` · `app/chamados/services/trava_do_colaborador.py:146` | Juízes de competência e C20. `app/chamados/juizes.py:1130` · `app/ponto/services/veredito_celula.py:371` |
| `statu

[truncado em 20000 de 25587 caracteres]

## 18/12 01:00 · sessao 855b0876ce33 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: executar a rodada 5 na sombra e conferir as tres competencias | onde: app/escala/services/escala_certa.py:31

## 1. Causa dos 17 FN

O atributo causal encontrado para testar a régua é **`escala_certa_do_dia_alterada_apos_lavra`**. Sua incidência efetiva nos 17 FN permanece [nao verificado].

### Os nove candidatos da 10 e os quatro da 12

| Etapa | Evidência |
|---|---|
| Determinação da classe | `app/escala/regua_defesa.py:761-767` |
| Escrita com fotos antes/depois | `app/colaboradores/services/vinculo.py:1074-1089` |
| Resolução do vínculo dono do dia | `app/escala/alimentacao.py:281-298` |
| Consumo da classe pelo juiz | `app/escala/services/escala_certa.py:31-51` |
| Efeito no bloqueio da jornada | `app/ponto/motor_calculo_v2.py:1637-1667` |
| Efeito na classificação da folga | `app/ponto/calculador/regras.py:398-455` |
| Materialização mensal | `app/ponto/services/fechamento.py:1195-1223` |

A contraprova precisa reunir quatro condições.

- Foto aplicável da classe anterior à mudança posterior à lavra. `app/colaboradores/services/vinculo.py:1074-1089`.
- Vínculo efetivamente responsável pelo dia julgado. `app/escala/servico_jornada.py:37-66`.
- Mudança do booleano retornado por `escala_certa_no_dia`. As assinaturas A2/A8 podem conservar a resposta falsa mesmo quando o vínculo deixa LIMBO. `app/escala/services/escala_certa.py:31-51`.
- Efeito monetário mensal ao reapurar com a classe anterior em memória. `app/ponto/services/fechamento.py:627-651`.

A quantidade de FN recuperados e de FP produzidos por esse atributo é [nao verificado].

### Os demais insumos da 10

O resíduo contém divergências que exigem investigar outros caminhos do motor.

| Campo divergente | Colabs | Minutos absolutos |
|---|---:|---:|
| Banco de horas | 4 | 610,2 |
| Abonos | 2 | 1.014 |
| Saída antecipada | 2 | 570,6 |
| Atraso | 1 | 60,6 |

Fonte: `x_4_saida_estrat4.txt:3`, `2026-10.r4_residuo`.

Há três insumos adicionais concretos para testar.

| Atributo causal | Escrita e consumo |
|---|---|
| Alteração efetiva da previsão diária consumida no banco semanal | `app/ponto/portas/celula.py:731-752`; `app/escala/models.py:1208-1235`; `app/ponto/motor_calculo_v2.py:3713-3749` |
| Alteração efetiva das ausências parciais pagas consumidas pelo teto de pontualidade | `app/ponto/services/ausencia.py:1131-1142`; `app/ponto/services/credito_parcial.py:15-68`; `app/ponto/motor_calculo_v2.py:1283-1306` |
| Alteração efetiva dos insumos monetários da ata consumida pela grade | `app/ponto/services/cartorio.py:763-797`; `app/escala/services/leitor_celula.py:515-552`; `app/ponto/services/dia_pago.py:399-436` |

O banco semanal pergunta pelos sete dias da semana, inclusive os dias além dos limites da fatia mensal. A comparação diária da rodada 4 estava limitada à janela da competência. `app/ponto/motor_calculo_v2.py:3726-3749`, `x_2_roteiro_estrat4.py:19`.

A relação individual desses três atributos com os quatro FN restantes da 10 é [nao verificado]. As contagens por campo divulgadas são sobrepostas.

## 2. Impedimentos de fonte

| Impedimento observado na R4 | FN da 10 | FN da 12 |
|---|---:|---:|
| Referência histórica ausente | 1 | 0 |
| Com referência e sem par de fotos aplicável | 2 | 0 |
| Fora dessas faixas | 10 | 4 |

Fonte: `x_3_leitura_estrat4.md`, tabela da seção 2, e `x_4_saida_estrat4.txt:3`.

- **Um FN da 10** apresenta efeito contrafactual da cauda, mas falta provar que sua lavra antecedeu o pouso. A invalidação pode eliminar o carimbo da derivação. `x_4_saida_estrat4.txt:3`, `app/ponto/services/fechamento.py:2007`.
- **Dois FN da 10** apresentam fotos de vínculo inaplicáveis na leitura anterior. A existência de fonte alternativa e a interseção desses dois casos com os nove candidatos à régua são [nao verificado].
- A trilha da régua entrou em produção em 28/10. Uma lavra anterior pode ter sofrido mudanças de classe sem fotografia histórica. `app/docs/BACKLOG.md:877`.
- A relavratura ordinária da ata guarda o conteúdo atual, enquanto sua trilha registra veredito, via, protestos e status. O conteúdo monetário anterior pode estar perdido. `app/ponto/portas/celula.py:1633-1707`.

Portanto, existem **três FN com impedimento de fonte demonstrado na rodada 4**. O número de casos definitivamente irrecuperáveis após testar as fontes adicionais é [nao verificado].

## 3. Controle quantitativo

| Comp. | Universo comparável | VP R4 | FP R4 | FN R4 | VN R4 |
|---|---:|---:|---:|---:|---:|
| 10 | 653 | 148 | 0 | 13 | 492 |
| 11 | 614 | 0 | 0 | 0 | 614 |
| 12 | 591 | 0 | 0 | 4 | 587 |

Fonte: `x_3_leitura_estrat4.md:8-10`.

A tabela da rodada 5 e a atribuição individual dos 17 dependem da execução do roteiro abaixo. [nao verificado].

## 4. Roteiro completo

Roteiro autônomo, derivado dos predicados e contraprovas da R4. A execução mensal utiliza a mesma porta real de leitura, com as três competências e o corte temporal original. `app/ponto/services/fechamento.py:627-651`. Execução do roteiro [nao verificado].

```python roteiro_estrat5
# OBRA FOLHA-ESTRATIFICA-1712-1845
# RODADA 5
# HASH INFORMADO: a6537934bd648650c71d478a5e99dc91ce5e879f
# AVAL: x_1_aval.txt:1
# BASE: x_2_roteiro_estrat4.py
# Execucao: [nao verificado]

import sys

sys.dont_write_bytecode = True

import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from datetime import datetime, timedelta
from decimal import Decimal
from unittest.mock import patch

ANO = 2026
MESES = (10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
ZERO = Decimal(0)

CAUDA = "cauda_do_turno"
DOBRA = "dobra_de_feriado"
L097 = "liberacao_l097"
CLASSE = "escala_certa_do_dia_alterada_apos_lavra"
BANCO = "previsao_diaria_da_borda_semanal_alterada_apos_lavra"
PARCIAIS = "insumo_das_parciais_pagas_alterado_apos_lavra"
ATA = "insumo_monetario_da_ata_alterado_apos_lavra"

DONAS = (CAUDA, DOBRA, L097)
NOVAS = (CLASSE, BANCO, PARCIAIS, ATA)
CAUSAS = DONAS + NOVAS

# Pousos herdados de x2.
POUSOS = {
    CAUDA: ("2026-12-05T11:40:41", "2026-12-05T11:40:41"),
    DOBRA: ("2026-11-29T09:20:00", "2026-11-29T09:22:00"),
    L097: ("2026-11-29T20:30:00", "2026-11-29T21:02:00"),
}
POUSOS = {
    causa: tuple(datetime.fromisoformat(t + "-03:00") for t in tempos)
    for causa, tempos in POUSOS.items()
}

# Limite superior conservador da entrada da trilha.
# app/docs/BACKLOG.md:877
TRILHA_REGUA = datetime.fromisoformat(
    "2026-10-28T04:40:00-03:00"
)

# Mesmo juiz numerico do x2.
# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
FATORES = {
    campo: 60
    for campo in (
        "horas_trabalhadas",
        "horas_noturnas",
        "horas_extras",
        "horas_extras_50",
        "horas_extras_50_noturna",
        "horas_extras_100",
        "horas_extras_100_feriado",
        "horas_extras_100_noturna",
        "horas_folga_trabalhada",
        "horas_atraso",
        "horas_saida_antecipada",
        "horas_falta",
        "horas_intra_indenizada",
        "horas_reflexo_dsr",
        "saldo_banco_horas",
    )
}
FATORES.update({
    "minutos_previstos": 1,
    "minutos_abonados": 1,
    "minutos_realizados": 1,
})

# Controle posterior ao rotulo, nunca filtro.
R4 = {
    10: (653, 148, 0, 13, 492),
    11: (614, 0, 0, 0, 614),
    12: (591, 0, 0, 4, 587),
}
DONAS_R4 = {
    10: (133, 8, 11),
    11: (0, 0, 0),
    12: (0, 0, 0),
}

ESTRUTURA_VINCULO = {
    "tipo_escala", "posto", "ativa",
    "data_inicio", "data_fim", "data_ancora_colaborador",
    "origem_ancora", "folga_calendario", "trabalha_em_feriado",
}

INDETERMINADO = object()


class Prazo(BaseException):
    pass


class Descartar(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def dec(valor):
    return None if valor is None else Decimal(str(valor))


def publicar(valor):
    return float(round(valor, 6))


def por_pessoa(objetos):
    grupos = defaultdict(list)
    for obj in objetos:
        grupos[obj.colaborador_id].append(obj)
    return grupos


def posterior(instante, ref):
    return bool(ref and instante and ref < instante <= AGORA)


def toca_apos(obj, campos, ref):
    return any(
        getattr(obj, campo, None)
        and getattr(obj, campo) > ref
        for campo in campos
    )


def vetor(fechamento):
    return tuple(
        dec(getattr(fechamento, campo))
        for campo in FATORES
    )


def efeito(atual, anterior):
    return vetor(atual) != vetor(anterior)


def matriz(universo, selecionados, afetados):
    return {
        "VP": len(selecionados & afetados),
        "FP": len(selecionados - afetados),
        "FN": len(afetados - selecionados),
        "VN": len(universo - selecionados - afetados),
    }


def blocos_txt(linhas):
    from folha.export import partes_da_linha

    blocos = defaultdict(Counter)
    dono = rubrica = None
    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("TXT ilegivel")
        if p["reg"] == "10":
            dono, rubrica = p["matricula"], p["rubrica"]
        elif dono is None or rubrica != "8792":
            raise ValueError("Bloco TXT sem dono")
        blocos[dono][linha] += 1
    return blocos


def referencia_txt(mes, gravados):
    # Recupera a referencia usada pelas donas do motor na R4.
    # app/folha/export.py:568,668,802,876
    from colaboradores.models import Colaborador
    from folha.models import ExportacaoDominio
    from folha import export as fx

    registros = list(
        ExportacaoDominio.objects.filter(
            mes=mes, ano=ANO, gerado_em__lte=AGORA
        ).select_related("empresa").order_by("gerado_em", "pk")
    )
    if not registros:
        return {}

    indices = defaultdict(lambda: defaultdict(set))
    for cid, empresa_id, codigo in Colaborador.objects.values_list(
        "pk", "empresa_id", "codigo_dominio"
    ):
        if codigo and codigo.strip():
            indices[empresa_id][codigo.strip().zfill(10)].add(cid)

    por_empresa = defaultdict(dict)
    for cid, f in gravados.items():
        por_empresa[f.colaborador.empresa_id][cid] = f

    projecoes = {}
    referencias = {}

    for reg in registros:
        emp = reg.empresa
        grupo = por_empresa[emp.pk]

        if not grupo or not reg.conteudo or not reg.hash_sha256:
            continue

        if fx.hash_do_txt(reg.conteudo) != reg.hash_sha256:
            continue

        if emp.pk not in projecoes:
            objetos = list(grupo.values())
            itens = fx.classificar_export(
                emp, mes, ANO,
                fechamentos=objetos,
                abertos_gravados={
                    cid: f.turnos_abertos for cid, f in grupo.items()
                },
            )
            linhas, _ = fx.montar_linhas_export(
                emp, mes, ANO, itens=itens, fechamentos=objetos
            )
            projecoes[emp.pk] = (
                None if fx.validar_layout_dominio(linhas)
                else blocos_txt(linhas)
            )

        atual = projecoes[emp.pk]
        if atual is None:
            continue

        entregue = blocos_txt(reg.conteudo.splitlines())

        for bloco, linhas in atual.items():
            candidatos = indices[emp.pk].get(bloco, set())
            if len(candidatos) != 1:
                continue

            cid = next(iter(candidatos))
            f = grupo.get(cid)
            if (
                f is not None
                and linhas
                and entregue.get(bloco) == linhas
                and f.criado_em <= reg.gerado_em
            ):
                referencias.setdefault(cid, reg.gerado_em)

    return referencias


def copiar_objeto(obj):
    novo = copy(obj)
    novo._state = copy(obj._state)
    novo._state.fields_cache = dict(obj._state.fields_cache)
    return novo


def valor_campo(obj, nome, valor):
    campo = obj._meta.get_field(nome)
    if campo.is_relation:
        return valor.get("id") if isinstance(valor, dict) else valor
    if campo.null and valor in ("", "None"):
        return None
    return campo.to_python(valor)


def campos_da_foto(log):
    a = log.valor_antes
    z = log.valor_depois
    return (
        set(a) if isinstance(a, dict) else set()
    ) | (
        set(z) if isinstance(z, dict) else set()
    )


def aconteceu(log, ref):
    return log.criado_em > ref


def retroceder(obj, logs, campos, ref):
    """
    Reverte cadeia de fotos aplicaveis, do estado vivo para a lavra.
    Reconhece apenas campos presentes nos dois lados.
    """
    anterior = copiar_objeto(obj)
    atos = []

    for log in logs:
        if not aconteceu(log, ref):
            continue

        presentes = campos & campos_da_foto(log)
        if not presentes:
            continue

        a, z = log.valor_antes, log.valor_depois

        if (
            log.criado_em > AGORA
            or not isinstance(a, dict)
            or not isinstance(z, dict)
            or not presentes <= a.keys() & z.keys()
        ):
            return INDETERMINADO, []

        try:
            for nome in presentes:
                campo = obj._meta.get_field(nome)
                atributo = campo.attname
                esperado = valor_campo(obj, nome, z[nome])

                if getattr(anterior, atributo) != esperado:
                    return INDETERMINADO, []

                setattr(
                    anterior, atributo,
                    valor_campo(obj, nome, a[nome])
                )
        except (ValueError, TypeError, KeyError):
            return INDETERMINADO, []

        atos.append(log.criado_em)

    return anterior, atos


class Evidencias:
    def __init__(self, mes, gravados, comuns, janelas):
        from django.db.models import Q
        from core.models import LogAuditoria
        from escala.models import CelulaDia, EscalaColaborador
        from ponto.models import Ausencia

        self.mes = mes
        self.gravados = gravados
        self.comuns = comuns
        self.janelas = janelas
        self.lacunas = defaultdict(set)
        self.dias = defaultdict(lambda: defaultdict(set))

        self.refs = {
            cid: gravados[cid].derivado_em
            for cid in comuns
            if gravados[cid].derivado_em
            and gravados[cid].derivado_em <= AGORA
        }

        txt = referencia_txt(mes, gravados)
        self.refs_motor = {
            cid: self.refs.get(cid) or txt.get(cid)
            for cid in comuns
        }

        for cid in comuns:
            if cid not in self.refs:
                self.lacunas[cid].add("sem_derivacao_mensal")
            if self.refs_motor[cid] is None:
                self.lacunas[cid].add("sem_referencia_da_lavra")

        ini = min(a for a, _ in janelas.values())
        fim = max(z for _, z in janelas.values())

        # Bordas efetivamente consumidas pelo banco da competencia.
        # app/ponto/motor_calculo_v2.py:3726-3749
        self.celulas = {
            (c.colaborador_id, c.data): c
            for c in CelulaDia.objects.filter(
                colaborador_id__in=comuns,
                data__range=(ini - 6 * DIA, fim + 6 * DIA),
            )
        }

        geradoras = {
            c.escala_geradora_id for c in self.celulas.values()
            if c.escala_geradora_id
        }

        ecs = list(
            EscalaColaborador.objects.filter(
                Q(colaborador_id__in=comuns) | Q(pk__in=geradoras)
            ).select_related("tipo_escala", "posto")
        )

        self.vinculos = por_pessoa(ecs)
        self.por_ec = {ec.pk: ec for ec in ecs}

        ausencias = list(Ausencia.objects.filter(
            colaborador_id__in=comuns,
            data__range=(ini, fim),
        ))
        self.ausencias = por_pessoa(ausencias)

        desde = min(self.refs.values(), default=AGORA)

        self.logs = defaultdict(list)
        auditoria = LogAuditoria.objects.filter(
            criado_em__gt=desde,
        ).filter(
            Q(modelo="EscalaColaborador", objeto_id__in=self.por_ec)
            | Q(modelo="CelulaDia", objeto_id__in=[
                c.pk for c in self.celulas.values()
            ])
            | Q(modelo="Ausencia", objeto_id__in=[
                a.pk for a in ausencias
            ])
        ).order_by("-criado_em", "-pk")

        for log in auditoria.only(
            "modelo", "objeto_id", "acao",
            "criado_em", "valor_antes", "valor_depois"
        ):
            self.logs[log.modelo, log.objeto_id].append(log)

    def dentro(self, cid, dia):
        return (
            cid in self.janelas
            and self.janelas[cid][0] <= dia <= self.janelas[cid][1]
        )

    def exposicao(self, cid, causa):
        ref = self.refs_motor.get(cid)
        inicio, fim = POUSOS[causa]

        if ref is None:
            self.lacunas[cid].add("efeito_sem_referencia_" + causa)
        elif inicio <= ref <= fim:
            self.lacunas[cid].add("lavra_na_faixa_do_pouso_" + causa)

        return bool(ref and ref < inicio and fim <= AGORA)

    def logs_ec(self, ec):
        return self.logs["EscalaColaborador", ec.pk]

    def dono_estavel(self, cid, dia, ec):
        ref = self.refs[cid]
        cel = self.celulas.get((cid, dia))

        if cel is not None and toca_apos(
            cel, ("gerada_em", "regenerada_em", "editada_em"), ref
        ):
            self.lacunas[cid].add("dono_do_dia_sem_foto_conjunta")
            return False

        relevantes = (
            [ec] if cel is not None and cel.escala_geradora_id
            else self.vinculos[cid]
        )

        for v in relevantes:
            for log in self.logs_ec(v):
                if aconteceu(log, ref) and (
                    log.acao in ("criar", "deletar", "excluir")
                    or ESTRUTURA_VINCULO & campos_da_foto(log)
                ):
                    self.lacunas[cid].add(
                        "vigencia_historica_do_dono_indeterminada"
                    )
                    return False

        return True


def recalcular(mes, universo):
    from ponto.services.fechamento import recalcular_fechamento_mes

    # app/ponto/services/fechamento.py:627-651
    apurado = recalcular_fechamento_mes(
        mes, ANO,
        somente_leitura=True,
        calcular_devido=True,
        retornar_objeto=True,
        propagar_falha=True,
        lavrar_dias_pagos=False,
        agora=AGORA,
    )

    if set(apurado) != universo:
        raise RuntimeError("Universo incompleto")

    return apurado


def apurar_donas(e, universo):
    from ponto import motor_calculo_v2 as m
    from ponto.models import DecisaoHE
    from escala.services.escala_certa import escala_certa_no_dia

    grupos = {causa: set() for causa in DONAS}
    alternativas = {}
    bloqueio_original = m.MotorBase._dia_sem_previsto_fora_da_janela

    def observar_l097(motor, dia, entrada, periodo):
        cid = (
            getattr(motor, "_colab_do_calculo", None)
            or getattr(getattr(motor, "_ec", None), "colaborador_id", None)
        )

        # Mesma exposicao R4.
        # app/ponto/motor_calculo_v2.py:1612-1653
        if (
            e.dentro(cid, dia)
            and entrada is not None
            and periodo.saida is not None
            and entrada < periodo.saida
            and float(periodo.minutos_trabalhados or 0) > 0
            and motor._empresa_da_janela_do_dia(dia) is not None
            and motor._previsto_do_dia(dia) == 0
        ):
            local = m.localizar(entrada)
            folga = bool(getattr(motor, "_folga_do_par", {}).get(local))

            if (
                folga
                and motor.eh_feriado(dia)
                and getattr(motor.escala, "tipo_ciclo", None)
                    not in m.CICLOS_FERIADO_SIMPLES
                and escala_certa_no_dia(
                    cid, dia, getattr(motor, "_escala_certa_cache", None)
                )
        

[truncado em 20000 de 42305 caracteres]

## 18/12 00:58 · sessao f6d70098e92d · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

**c8b concluída.** Os três arquivos foram restaurados integralmente e conferidos byte a byte contra `a6537934b`.

- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:232`
- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:118`
- `app/ponto/tests/test_juiz_unico_eventos.py:142`

Somente esses três arquivos apresentam alterações.

**Grep final**

Nenhum teste restante exige `relavrar_colaborador` pela batida (`app/ponto/registro_batida.py:261`).

Referências remanescentes nos testes: [nao verificado]

- `app/ponto/tests/test_juiz_unico_eventos.py:650`
- `app/ponto/tests/test_feriado_l097_c11.py:159,376,379,395`
- `app/ponto/tests/test_feriado_um_juiz_porta.py:995`
- `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:451,453`
- `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:253`
- `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:100`

**RED e mutante:** permanece o mutante c7, que retira o callback da batida (`app/ponto/registro_batida.py:254-262`). Execução dos testes [nao verificado].

**Mensagem proposta para o commit único**, cuja execução fica pendente pela proibição expressa de `git commit` ao construtor. [nao verificado]

```text
PORTA-DO-EXPORT-SEM-BECO c8b: retira os três órfãos do callback da batida

OBRA: PORTA-DO-EXPORT-SEM-BECO
L-111.
LEI-AKITA: origem=app/ponto/registro_batida.py::_fechamento_por_evento, testemunha=três testes restaurados à main a6537934b, RED=x_1_candidata.txt (mutante c7), quem-mais-le=recalcular_por_evento, juizes novos=0, padrao=Single Writer Principle
```

## 18/12 00:56 · sessao 3796a72e8e55 · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

**c8 interrompida conforme solicitado.**

Arquivo restaurado integralmente ao conteúdo de `a6537934b`. O diff confirma exatamente três exclusões. (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:85,252-253`, linhas da c7.)

Encontrei outras referências ao callback da batida.

- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:121` — ainda exige `apos_lavra=relavrar_colaborador`.
- `app/ponto/tests/test_juiz_unico_eventos.py:143` — mantém o dublê no ambiente de testes de `registro_batida`.

O callback foi retirado em `app/ponto/registro_batida.py:261-262`.

Alteração restrita ao arquivo autorizado. Testes [não verificado]. Sem commit, conforme a ordem de parar. [nao verificado]

## 18/12 00:55 · sessao 7a048e9661f0 · - · - · origem=Ronald (tmux)

- Na comp. 10, **um FN tem efeito contrafactual da cauda comprovado, mas carece de referência temporal**. É o único caso sem `derivado_em`, necessariamente fora dos nove candidatos à alteração da régua, porque o leitor R4 pula vínculos sem referência. Dados `x_4_saida_estrat4.txt:3` e `x_2_roteiro_estrat4.py`, funções `ler_vinculos` e `confirmar_motor_mensal`.

- Dois FN têm referência, mas carecem de par de fotos aplicável. Sua interseção com os nove candidatos à régua permanece [nao verificado]. `HistoricoVinculo` guarda textos de/para e vigência, sem snapshots integrais. `app/colaboradores/models.py:548-587`. Existe uma fonte alternativa parcial através de `snapshot_ecs`, exclusivamente para atos com aceite, cuja ocorrência nesses casos é [nao verificado]. `app/colaboradores/services/vinculo.py:106-116`, `:408-424`.

- A régua isolada muda o tratamento da folga. Não explica diretamente os quatro FN com diferença de banco, os dois com saída antecipada ou os dois com abono. `app/ponto/motor_calculo_v2.py:1637-1653`, `:2725-2778`, `:368-382`, `:3620-3625`, `:3710-3749`; `app/ponto/services/dia_pago.py:425-435`. A correspondência desses campos com os quatro FN restantes é [nao verificado].

- Outros atributos causais testáveis incluem mudança efetiva das parciais pagas, contemplando todas as ausências consumidas pelo motor, e mudança de dia previsto na semana limítrofe para banco. `app/ponto/turnos.py:2611-2623`, `:2901-2918`; `app/ponto/services/credito_parcial.py:15-68`; `app/ponto/motor_calculo_v2.py:1283-1306`, `:1356-1372`, `:3710-3749`.

- A impressão histórica da CCT contém quatro insumos identificáveis do motor. A contraprova pode compará-los com os atuais, desde que o vínculo entre o DiaPago e a lavra mensal seja demonstrado. `app/core/regua_cct.py:396-425`; `app/ponto/services/fechamento.py:341-348`, `:1454-1462`. O carimbo `lavrado_em` também pode mudar por backfill de furo e não comprova isoladamente essa vinculação. `app/ponto/services/dia_pago.py:699-712`.

A distribuição do resíduo impede identificar individualmente os quatro colaboradores e provar a inexistência definitiva de fontes alternativas. [nao verificado]

## 18/12 00:54 · sessao cfddea1ef130 · - · - · origem=Ronald (tmux)

A contraprova correta da régua exige transição efetiva do booleano de `escala_certa_no_dia`, no vínculo que responde pelo dia, com fotos posteriores à derivação e efeito mensal demonstrado pela execução do motor. `app/colaboradores/services/vinculo.py:1074-1089`, `app/escala/alimentacao.py:281-298`, `app/escala/services/escala_certa.py:19-51`.

O efeito de `LIMBO` pode ser neutralizado pelas assinaturas A2/A8. A mera troca de classe permanece insuficiente. `app/ponto/services/esmeril_espelho.py:66-76,101-111`.

Outros caminhos causais para investigação dos quatro restantes da 10 são a mudança dos insumos da ata da célula usados no abono e a mudança da jornada proporcional semanal usada pelo banco de horas. `app/ponto/services/cartorio.py:763-797`, `app/ponto/services/dia_pago.py:399-431`, `app/ponto/motor_calculo_v2.py:3717-3749`. A incidência individual é [nao verificado].

A ata anterior não integra a trilha produzida nessa porta. O registro de julgamento guarda veredito, via, protestos e status. `app/ponto/portas/celula.py:1635-1669,1693-1707`. O outbox guarda identidade e carimbos, sem a fotografia histórica da ata. `app/escala/models.py:1987-2009`.

A sonda deve ser autossuficiente, dado que o executor monta somente a cópia do aplicativo e o roteiro escolhido. `bin/sonda_leitura.sh:235-240`. As orientações detalhadas de implementação e as fontes foram enviadas ao agente principal.

## 18/12 00:54 · sessao a74954e1d452 · - · - · origem=Ronald (tmux)

A causa testável é a alteração efetiva de `escala_certa_no_dia`, mediante reversão integral das fotos posteriores à lavra e contraprova mensal pelo motor real.

- Escrita da classe e auditoria: `app/escala/regua_defesa.py:761-767`, `app/colaboradores/services/vinculo.py:1056-1090`.
- Leitura do vínculo dono do dia e teste LIMBO/A2/A8: `app/escala/services/escala_certa.py:19-51`, `app/escala/alimentacao.py:281-298`, `app/ponto/services/esmeril_espelho.py:70-76`.
- Efeito no dinheiro: `app/ponto/motor_calculo_v2.py:1612-1667`, `app/ponto/calculador/regras.py:398-455`, `app/ponto/services/fechamento.py:1195-1223`.
- Histórico da classe anterior à introdução da trilha, em 28/10, fica indeterminado quando necessário. `app/docs/BACKLOG.md:877`.

Pelo menos quatro FN da comp. 10 apresentam alterações de banco de horas que exigem investigar outro insumo. A classe consumida pelo juiz da folga não altera diretamente o banco semanal, composto pelos períodos comuns. A interseção com os nove candidatos é [nao verificado]. `app/ponto/motor_calculo_v2.py:3620-3632`, `:3736-3749`, `x_4_saida_estrat4.txt:3`.

As duas pessoas com abono alterado exigem examinar a ata da célula que alimenta a grade. A trilha ordinária de relavratura guarda o veredito, mas não preserva o par de fotos do conteúdo monetário da ata. `app/ponto/portas/celula.py:1633-1707`, `app/escala/services/leitor_celula.py:515-550`, `app/ponto/services/dia_pago.py:399-440`.

Quantos dos 17 serão recuperados pelo novo predicado, sua incidência individual e FP/FN zero permanecem [nao verificado].

## 18/12 00:36 · sessao 6db8131b2404 · O317 · construtor · origem=Code

## O317 b7 — cura entregue

### Leitura da b6

- `_emitir_pedido_recalculo` ganhou uma leitura interna de `timezone.now()`, excedendo o teto zero da catraca. `app/ponto/portas/celula.py:1542` (b6), `app/ponto/tests/test_cadastro_futuro_c5e.py:597`.
- `baixar_pedido_recalculo` centralizou a escrita financeira, mas ficou fora das quatro operações declaradas. `app/ponto/portas/celula.py:1516` (b6), `app/ponto/tests/test_chokepoint_celula_gate.py:70`.

### Cura

O instante capturado pelo comando agora desce por parâmetro até o emissor. O escritor único da baixa pertence à operação `lavrar_veredito`. A catraca e a allowlist foram preservadas. `app/chamados/management/commands/materializar_passivo_validado.py:87`, `app/ponto/portas/regen_exportada.py:304`, `app/ponto/portas/celula.py:84`, `app/ponto/portas/celula.py:1544`.

### RED-CERTO

| Prova | b6 | b7 |
|---|---|---|
| Catraca (`test_cadastro_futuro_c5e.py:597`) | 59 FAIL | 0 FAIL |
| Chokepoint (`test_chokepoint_celula_gate.py:70`) | 1 FAIL | 0 FAIL |

Os 30 testes de `test_cadastro_futuro_c5e` passaram localmente. O chokepoint foi executado com o censo AST real e a declaração da porta extraída, pois o ambiente carece de Django completo. [nao verificado]

R13 ganhou a verificação do instante injetado. Sua execução integral permanece **[nao verificado]**, reservada ao Code. `app/chamados/tests/test_o317_b1_lavra_unica.py:572`.

### Mutantes

`b7_relogio_interior` reproduziu as 59 falhas.

```diff b7_relogio_interior
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1541,7 +1541,7 @@
         # A entrega da célula continua pendente, inclusive para a competência lavrada.
         if chave == chave_lavrada:
             # Chamadores que fornecem só `hoje` já têm o instante do INSERT no evento.
-            baixar_pedido_recalculo(evento, agora if agora is not None else evento.criado_em)
+            baixar_pedido_recalculo(evento, timezone.now())
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
```

`b7_baixa_fora_da_operacao` reproduziu a falha do chokepoint.

```diff b7_baixa_fora_da_operacao
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -81,8 +81,7 @@
     # O-OUTBOX: o save do veredito/ata e o INSERT do evento moram juntos em `salvar_e_emitir` (mesmo atomic)
     # D1 (aval Ronald BUG-CADASTRO-D1-D3 item 1, 12/11): desfazer o julgamento da FUTURA e o avesso da lavra -- mesmos
     # campos, mesmo `salvar_e_emitir`, mesma trilha -- e por isso mora nesta operacao, nao numa quinta.
-    'lavrar_veredito': ('lavrar_veredito', 'salvar_e_emitir', 'emitir_evento_celula', 'desfazer_julgamento_da_futura',
-                        'baixar_pedido_recalculo'),
+    'lavrar_veredito': ('lavrar_veredito', 'salvar_e_emitir', 'emitir_evento_celula', 'desfazer_julgamento_da_futura'),
     'carimbar': ('carimbar', 'carimbar_precedencia', 'carimbar_insumos_em_lote',
                  'gravar_furos'),
     # O10-B (aval LEI-O10-B -> (A), 06/11): a edicao humana do dia e a troca de plantao, que e o par dela
```

Os diffs nomeados dos mutantes da b6 não foram fornecidos. Sua reaplicação permanece **[nao verificado]**. Os sítios alterados estão em `app/ponto/portas/celula.py:1544` e `app/ponto/portas/regen_exportada.py:304`.

### Mensagem para o commit único [nao verificado]

Entregue como texto, conforme a proibição de executar `git commit`. [nao verificado]

```text
O317 b7: injeta o instante da baixa pela borda e declara o escritor da etapa financeira

OBRA: O317
LEI-AKITA: origem=materializar_passivo_validado.py::handle, testemunha=celula.py::baixar_pedido_recalculo, RED=catraca+chokepoint+R13, juizes novos=0, padrao=Clock Injection + Single Writer Principle
```

Certificação integral pendente do Code e do Opus verificador.

## 18/12 00:21 · sessao dbe036986423 · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

**C7 construída na cópia autorizada.**

- B1: retidos por HE passam pelas testemunhas estruturais, inclusive cartão x TXT. `folha/porta_export.py:535`, `relatorios/management/commands/cartao_x_txt_divergentes.py:57`.
- B3: removido o callback da batida. `ponto/registro_batida.py:254`.
- Medição em passada única. `relatorios/management/commands/selo_leitores_no_mesmo_numero.py:252`.
- B8: asserção da docstring restaurada. `folha/tests/test_b1_portao_he_nasce_desligado.py:70`.
- L-111: documentação corrigida. `ponto/services/he_pendente_lavrado.py:14`.

O [r.md](./r.md) contém os seis mutantes nomeados, seus RED esperados, as expectativas antigas retiradas pelo corte e a mensagem do commit com `LEI-AKITA` e `OBRA`.

A sintaxe dos nove arquivos Python e a aplicabilidade dos seis diffs foram conferidas. Suíte, RED executado e morte dos mutantes: **[nao verificado]**, pendentes da certificação pelo Code. [nao verificado]

O commit fica a cargo do fluxo autorizado, conforme a proibição expressa do construtor. [nao verificado]

## 18/12 00:14 · sessao 6ef1b42b20b6 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

### c58 — cura construída

Na `main`, o dia órfão recebe cadastro nominal de zero minutos e aplica o piso pela jornada efetiva. (`ponto/services/fechamento.py:1030`, `ponto/motor_calculo_v2.py:2077`, na main.)

A L-020 determina que a pausa siga o DNA congelado da célula. A cura consulta a geradora histórica pela própria juíza de vínculo. (`docs/LEIS.md:71`, `escala/alimentacao.py:298`.)

O `ValueError` fica reservado à ausência simultânea da geradora e do tipo identificado pelo DNA. (`ponto/motor_calculo_v2.py:2089`.)

### RED-CERTO

- Dois testes próprios passaram com modelos simulados. Na c57 e sob o mutante, ambos reproduziram o `ValueError`. (`ponto/tests/test_intervalo_pre_assinalado.py:295`, `:338`.)
- Aplicabilidade dos 16 mutantes anteriores e suíte Django **[nao verificado]**. [nao verificado]

O [r.md](r.md) contém os quatro casos D1, o mutante `c58_sem_autoridade_da_celula`, o diff de compatibilidade e a mensagem LEI-AKITA para o commit único pelo Code. [nao verificado]

Certificação pendente do Code e do opus **[nao verificado]**.

## 18/12 00:07 · sessao a7b01ad9d05b · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: bloqueia 8 | fila 4 | proximo: corrigir as portas reais e repetir os mutantes individualmente | onde: app/folha/views.py:136

## Bloqueios

**B1. Uma decisão posterior à medição pode liberar quem não passou pelas testemunhas estruturais.** [nao verificado]

A c4 repete a medição quando a relavra altera o universo durante o comando. Entretanto, depois do carimbo, uma decisão de HE libera imediatamente o colaborador. O POST continua aceitando o carimbo anterior, embora aquela pessoa tenha sido excluída das testemunhas estruturais.

O contraexemplo combina dois testes existentes. O primeiro estabelece uma divergência de builder que fecha a porta caso o colaborador entre. O segundo demonstra que uma decisão posterior ao carimbo permite incluí-lo no TXT. `app/folha/porta_export.py:533`, `app/folha/porta_export.py:569`, `app/folha/views.py:136`, `app/folha/export.py:1134`, `app/folha/tests/test_he_retem_so_o_colab.py:168`, `app/folha/tests/test_he_retem_so_o_colab.py:199`.

Reprodução executada dessa combinação [nao verificado].

**B2. Existe uma corrida entre a batida e o POST, mesmo com a cura da c4.**

A batida agenda o recálculo em `on_commit`. A relavra de HE ocorre **depois de sair do contexto que serializa Empresa e Colaborador**. O POST pode adquirir a trava nesse intervalo, ler o retrato anterior e incluir o colaborador cuja batida criou HE pendente. `app/ponto/services/fechamento.py:2185`, `app/ponto/services/fechamento.py:2197`, `app/ponto/services/fechamento.py:2200`, `app/ponto/services/fechamento.py:2216`, `app/folha/views.py:136`.

O teste da c4 executa todos os callbacks antes de gerar o TXT. A concorrência permanece descoberta. A porta de exclusão de batida também continua chamando o recálculo sem fornecer a relavra. `app/folha/tests/test_he_retem_so_o_colab.py:399`, `app/ponto/registro_batida.py:433`.

**B3. O novo callback pode gravar retrato de competência exportada.**

A batida fornece `relavrar_colaborador` sem verificar entrega, cadastro de retenção ou janela ativa. A função chamada também não verifica entrega. Existindo retrato e linha de HE, grava novamente o snapshot. A guarda especial do fechamento alcança setembro de 2026, enquanto o recálculo das demais competências exportadas continua permitido pela L-113. `app/ponto/registro_batida.py:264`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:2200`, `app/ponto/services/he_pendente_lavrado.py:285`, `app/ponto/services/he_pendente_lavrado.py:306`.

É uma escrita adicional introduzida pela c4 em competência exportada, contrariando o aval. `app/docs/CORTES.md:690`.

**B4. O comando de regeração pode deixar passar HE quando o retrato está ausente ou desatualizado.**

`regerar_txt_dominio` monta o TXT diretamente pelo juiz, sem exigir a medição que garante o retrato conferido. Retrato ausente produz lista vazia de pendências. O comando pode inclusive registrar o novo TXT com `--aplicar`. `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/folha/management/commands/regerar_txt_dominio.py:123`, `app/folha/export.py:1127`.

Além disso, depois da primeira entrega parcial, o comando de medição deixa de atualizar o retrato de toda a competência, inclusive dos colaboradores que ficaram fora. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40`.

**B5. A dispensa por matrícula pode atingir outra pessoa da mesma empresa.**

O modelo permite códigos Domínio repetidos. Dois colaboradores com códigos `127` e `000127` compartilham a mesma matrícula normalizada. Se um deles estiver no TXT vigente, o outro pode escapar da retenção de HE pela comparação da c4. `app/colaboradores/models.py:311`, `app/folha/export.py:841`, `app/folha/export.py:1120`.

A ocorrência desses cadastros em produção [nao verificado].

**B6. O Retrato da Folha pode apresentar retenção antiga como atualizada.**

A tela lê `RetratoFolha.linhas` gravadas. Seu indicador de frescor confere somente a última atualização de `FechamentoMensal`. A medição agora altera o snapshot de HE sem atualizar necessariamente o mensal. Assim, o TXT e a prévia podem reclassificar uma pessoa enquanto o retrato continua mostrando o veredito anterior como atualizado. `app/folha/views_retrato.py:194`, `app/folha/retrato_folha.py:1434`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:50`.

O teste dos leitores chama `montar_linhas` diretamente, deixando a leitura do retrato persistido descoberta. `app/folha/tests/test_he_retem_so_o_colab.py:510`.

**B7. O PDF do ranking permanece sem os destinos de HE.**

O HTML recebeu o link exigido. O ramo `pdf=1` continua levando somente `folha_motivo` à coluna Folha, descartando os dias, minutos e destinos publicados pela própria view. `app/relatorios/views.py:1738`, `app/relatorios/views.py:1744`, `app/templates/relatorios/ranking_furos.html:79`.

O teste verifica o HTML do ranking e o PDF dos retidos, deixando o PDF do ranking descoberto. `app/folha/tests/test_he_retem_so_o_colab.py:530`.

**B8. Uma asserção independente foi removida do teste B1.** [nao verificado]

O diff fornecido elimina a exigência de existência da docstring de `conferir`. A substituição da recusa empresarial por retenção individual autoriza mudar as asserções sobre HE. A retirada da asserção sobre documentação permanece sem regra que a autorize. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/folha/porta_export.py:828`, `app/docs/CORTES.md:690`.

A classificação dos oito achados segue o PRINCÍPIO e a exigência expressa de preservar os testes alheios à mudança de regra. `CLAUDE.md:162`. [nao verificado]

## Conferência das perguntas

### 1. Portas de geração

| Porta | Leitura encontrada |
|---|---|
| POST `gerar_txt` | Juiz e montagem pelos mesmos itens. Vulnerável aos B1–B2. `app/folha/views.py:188`, `app/folha/views.py:239`. |
| Prévia do export | Consome o juiz pelo universo dos retidos. `app/folha/views.py:338`, `app/folha/fora_da_folha.py:151`. |
| PDF de validação | Juiz e montador comuns. `app/folha/validacao_pdf.py:65`. |
| `simular_folha` | Juiz e montador comuns. `app/folha/management/commands/simular_folha.py:133`. |
| `regerar_txt_dominio` | Montador comum, com o problema de frescor do B4. `app/folha/management/commands/regerar_txt_dominio.py:90`. |
| TXT parcial de retificação | Montador comum sobre os fechamentos selecionados. `app/chamados/management/commands/materializar_passivo_validado.py:293`. |
| Download histórico | Entrega o conteúdo anteriormente registrado. `app/folha/views.py:576`. |

O montador efetivamente exclui todos os IDs classificados como `fora`. O problema está na validade do veredito que recebe. `app/folha/export.py:828`, `app/folha/export.py:839`.

### 2. Recusas estruturais

As cinco testemunhas continuam na soma, assim como `cartao_x_txt`. Permanecem as recusas por falha de medição, tentativa inválida e divergência. Carimbos antigos que somavam HE exigem nova conferência. `app/folha/porta_export.py:717`, `app/folha/porta_export.py:1248`, `app/folha/porta_export.py:1396`, `app/folha/porta_export.py:1405`.

A cobertura efetiva dessas testemunhas fica comprometida pelo B1.

### 3. Decisão viva e retrato

Os minutos vêm do retrato. O estado vem de `DecisaoHE.objects.vigentes()`. Sim e não liberam. Uma decisão revogada deixa de valer. O limite continua estrito. `app/folha/export.py:1127`, `app/ponto/services/gestao_he.py:90`, `app/folha/porta_export.py:234`.

As corridas identificadas estão nos B1–B2.

### 4. Leitores

| Leitor | Veredito |
|---|---|
| Prévia principal | Consome motivo e destino publicados. `app/folha/views.py:411`. |
| PDF dos retidos | Publica dias, minutos e links. `app/folha/retidos_pdf.py:96`. |
| Retrato | Mapeamento correto na montagem, com defeito de frescor B6. `app/folha/retrato_folha.py:1235`. |
| Lista do fechamento | Consome o juiz e apresenta links. `app/ponto/services/fechamento_lista.py:84`, `app/templates/ponto/_fech_linha.html:27`. |
| Ranking | HTML curado. PDF com B7. `app/templates/relatorios/ranking_furos.html:79`, `app/relatorios/views.py:1744`. |
| Tarefa do dia | `publicacao_do_bloqueio` transporta os dias, dono, minutos e destino do item. `app/chamados/services/tarefa_do_dia.py:1241`. |
| Prévia da proposta | Inclui o retido por HE mesmo com jornada completa. `app/folha/previa.py:117`. |

Nas projeções acima, o cálculo da retenção permanece concentrado em `classificar_export` e no predicado existente. `app/folha/export.py:1134`, `app/folha/portas_retencao.py:81`.

### 5. Cadastro desligado

**O comportamento integral difere da main.**

A classificação anterior é preservada quando o cadastro está desligado. A medição agora exclui desligados da coleta de HE, o comando pode atualizar o retrato mesmo com o cadastro desligado e a batida fornece o callback independentemente dele. `app/folha/export.py:1109`, `app/folha/porta_export.py:541`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40`, `app/ponto/registro_batida.py:264`.

### 6. Escritas

Com todos retidos, a lista de aprovação fica vazia. A resposta específica antecede a trilha de exportação e `ExportacaoDominio.registrar`. `app/folha/views.py:217`, `app/folha/views.py:244`, `app/folha/views.py:270`, `app/folha/views.py:279`.

A nova escrita em competência exportada está no B3.

### 7. Teste `test_b1_portao_he_nasce_desligado` [nao verificado]

| Caso anterior | Conferência |
|---|---|
| Cadastro nasce desligado e tem descrição | Preservado. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:11`. |
| Desligado soma zero | Coberto pela matriz de geração. `app/folha/tests/test_he_retem_so_o_colab.py:234`. |
| Ligado soma um | Inversão autorizada. A matriz exige zero falha empresarial e retenção individual. `app/docs/CORTES.md:690`, `app/folha/tests/test_he_retem_so_o_colab.py:168`. |
| Dia pequeno libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:84`. |
| Decisão `nao` libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:76`. |
| Fonte da medição | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:34`. |
| Identificação das pontas | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:74`. |
| Mensagem empresarial de HE | Inversão autorizada, com cobertura da mensagem individual. `app/folha/tests/test_he_retem_so_o_colab.py:154`. |
| Existência da docstring | Removida, B8. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`. |

### 8. Multiempresa, dado pessoal e N+1

- O TXT vigente e o retrato de HE são consultados pela empresa e competência. As decisões são limitadas aos IDs candidatos. `app/folha/export.py:698`, `app/ponto/services/he_pendente_lavrado.py:262`, `app/ponto/services/gestao_he.py:94`.
- Os nomes são exibidos conforme o aval, com escape no HTML. O aviso novo do download informa quantidade de retidos. `app/folha/views.py:247`, `app/folha/views.py:290`.
- A lista de fechamento continua fazendo uma chamada ao juiz por empresa selecionada. A projeção de HE utiliza os itens carregados, sem consulta individual de HE. `app/ponto/services/fechamento_lista.py:81`, `app/folha/portas_retencao.py:96`.

### 9. Dublês e vocabulário

`nome` e `motivo` são inicializados na criação de cada item, antes das saídas antecipadas. O rótulo de HE é constante do módulo real. Os dublês corrigidos reproduzem esse contrato. `app/folha/export.py:876`, `app/folha/export.py:954`.

A c3 acrescenta o motivo coerente com a batida sem par. A c6 passa a cobrar o callback recebido nas duas chamadas. `app/ponto/tests/test_atela_pergunta_sem_par.py:329`, `app/ponto/tests/test_resolver_passa_na_frente.py:476`.

A mudança de oito para nove tipos é autorizada pela inclusão de Hora extra. A igualdade da soma de bloqueados continua exigida. `app/docs/CORTES.md:690`, `app/folha/tests/test_retrato_folha_quadros.py:1085`.

### 10. Os cinco bloqueios do laudo c3

| Bloqueio anterior | Cura na cópia | Teste que morde | Resultado | [nao verificado]
|---|---|---|---|
| B1 — Segunda geração | `app/folha/export.py:1119` | `test_segundo_txt_e_previa_ainda_retem_a_he_da_primeira_geracao`, linha 318 | Cura o caso nominal, sujeita aos atuais B4–B5. |
| B2 — Medição × retrato | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:260` | `test_medicao_confere_o_builder_de_quem_sai_da_retencao_na_relavra`, linha 328 | Cura durante a medição. Permanece o atual B1. |
| B3 — Batida × POST | `app/ponto/registro_batida.py:264` | `test_relavra_por_evento_entre_medicao_e_post_retem_sem_novo_carimbo`, linha 372 | Cura sequencial. Permanece a corrida do atual B2. |
| B4 — Ranking sem link | `app/templates/relatorios/ranking_furos.html:79` | `test_leitores_publicam_titulo_dono_e_destino_da_gestao`, linha 530 | HTML curado. PDF com atual B7. |
| B5 — Prévia vazia | `app/folha/previa.py:117` | `test_previa_da_proposta_mostra_he_com_jornada_completa`, linha 409 | Cura presente no HTML e CSV. |

Os cinco testes estão em `app/folha/tests/test_he_retem_so_o_colab.py`. Morte individual dos mutantes [nao verificado].

### 11. Chave do registro 10

A normalização é a mesma. O juiz faz `strip()` e `zfill(10)`, o gerador escreve esse código e o parser devolve as posições 2 a 12. `app/folha/export.py:957`, `app/folha/export.py:1125`, `app/folha/export.py:841`, `app/folha/export.py:251`.

- Código vazio sai antes da HE por `sem_codigo_dominio`. `app/folha/export.py:989`.
- Matrícula repetida entre empresas fica isolada pela consulta do TXT vigente da empresa. `app/folha/export.py:698`.
- Repetição ou reutilização dentro da mesma empresa produz o B5.

### 12. Exceção e custo da relavra na batida

Uma exceção comum da relavra é capturada dentro do callback e convertida em warning. Falhas de importação, assinatura ou agendamento também são capturadas. Por esse caminho, a batida permanece gravada. `app/ponto/registro_batida.py:223`, `app/ponto/registro_batida.py:244`, `app/ponto/services/fechamento.py:2205`, `app/ponto/services/fechamento.py:2217`.

O acréscimo de custo inclui trava do snapshot, consulta das decisões, montagem de um espelho completo e atualização da coleção do retrato por competência efetivamente recalculada. `app/ponto/services/he_pendente_lavrado.py:292`, `app/ponto/services/he_pendente_lavrado.py:298`, `app/ponto/services/he_pendente_lavrado.py:82`.

Latência adicional medida e comportamento sob contenção [nao verificado].

### 13. Segunda mudança do retrato

O `RuntimeError` é capturado pelo comando. A tentativa passa a `FALHOU`, com o motivo registrado. Na tela, o usuário recebe a mensagem genérica de falha, com orientação de nova tentativa e suporte se repetir. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:270`, `app/folha/porta_export.py:1091`, `app/folha/porta_export.py:939`.

As duas atualizações do retrato podem ter sido efetivadas, pois cada `continue` sai normalmente do `atomic`. O novo carimbo não é gravado, porque `concluir` não é alcançado. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`.

### 14. Dublê da c5

O selo da c5 testa a agregação da saída do comando. A simulação de `atomic` e `_atualizar_retrato_he=False` evita a fronteira de escrita naquele `SimpleTestCase`. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:111`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134`.

Há cobertura com banco, comando, transação, medição e escritores reais nos testes das linhas 328, 348 e 364. Os fornecedores da apuração são simulados. `app/folha/tests/test_he_retem_so_o_colab.py:106`.

A c5 não constitui bloqueio independente. A falha de cobertura relevante está na liberação posterior ao carimbo, B1.

## Extra c6 — Censo de `recalcular_por_evento`

Encontrei uma definição de produção. Ela aceita `apos_lavra=None`. `app/ponto/services/fechamento.py:2145`.

Chamadores e wrappers de produção:

| Caminho | Local |
|---|---|
| Batida e alteração de batida, `_fechamento_por_evento` | `app/ponto/registro_batida.py:254` |
| Exclusão de batida | `app/ponto/registro_batida.py:433` |
| Decisão de HE | `app/ponto/portas/he.py:250` |
| Revogação da recusa do sistema | `app/ponto/portas/he.py:549` |
| Agenda mensal das células | `app/ponto/portas/celula.py:1387` |
| Lavra de célula | `app/ponto/portas/celula.py:1546` |
| Aceite de folga | `app/chamados/services/validacao.py:635` |
| Validação da pergunta | `app/chamados/services/validacao.py:816` |
| Wrapper do callback mensal | `app/ponto/services/fechamento.py:2214`, `app/ponto/services/efeito_mensal.py:6` |

Dublês e wrappers específicos encontrados:

- `app/ponto/tests/test_resolver_passa_na_frente.py:461` aceita `apos_lavra` e verifica o valor recebido.
- `app/ponto/tests/test_feriado_l097_c11.py:376` aceita `apos_lavra` no cenário específico de revogação.
- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80` carrega a função real.
- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:178` carrega a função real.
- `app/chamados/tests/test_e4b_c4v7_memoria.py:212` carrega a função real.
- `app/ponto/tests/test_f4e_ordem_batida.py:483` utiliza `wraps` da função real.
- `app/ponto/tests/test_resolver_f1a.py:141` utiliza `Mock`, com efeito que aceita argumentos arbitrários na linha 268.

Nenhum incompatível de produção encontrado no censo da cópia. A assinatura nova da c6 está correta. Execução da inteira [nao verificado].

## Fila

1. Medir o custo adicional por batida, inclusive com o cadastro desligado. `app/ponto/services/he_pendente_lavrado.py:298`.
2. Conferir transferência concorrente entre empresas durante a relavra. A busca dos colaboradores desatualizados utiliza IDs sem confirmar novamente a empresa original. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:57`.
3. Conferir o DIFF da medição com cadastro desligado, especialmente a exclusão de colaboradores desligados. `app/folha/porta_export.py:541`.
4. Certificar a inteira, os mutantes individualmente e o PRONTO das três empresas com os 18 dias exigidos pelo aval. `app/docs/CORTES.md:690`. [nao verificado].

O recorte fornecido registra 101 testes verdes e RED combinado de 7 falhas e 24 erros. Esse resultado não individualiza a morte dos mutantes. A comprovação da suíte inteira e da sonda nominal de produção permanece [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos oito bloqueios.** `CLAUDE.md:162`.

## 17/12 23:56 · sessao 174a164dfa41 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t6 | onde: app/ponto/tests/test_contract_no_batida_date.py:401

Removida exclusivamente a entrada obsoleta do contrato.

**Causa:** a expressão desapareceu de `parear_turnos`. As chamadas restantes estão em `ponto/turnos.py:1221`, `:1229` e `:1253`. O índice depende da expressão AST, conforme `ponto/tests/test_contract_no_batida_date.py:121-128`.

**RED:** `test_registro_por_sitio` reproduziu a falha antes da remoção e passou depois dela, usando `unittest.TestCase` em memória. Execução com Django [nao verificado]. [nao verificado]

**Mutante aplicável:** restaura o registro obsoleto e derruba o mesmo teste. [nao verificado]

```diff
--- a/app/ponto/tests/test_contract_no_batida_date.py
+++ b/app/ponto/tests/test_contract_no_batida_date.py
@@ -400,2 +400,3 @@
 P | parear_turnos._vespera | 1 | data_local(t.saida.timestamp) | Geometria, elegibilidade de marcos ou tetos internos do pareador.
+P | parear_turnos | 1 | timezone.localdate(cur['entrada'].timestamp) | Geometria, elegibilidade de marcos ou tetos internos do pareador.
 P | papel_por_minuto_da_ata | 1 | timestamp__date__range=(ini, fim) | Carga de ata, batidas ou turnos com borda, dentro da autoridade.
```

Mensagem preparada para o commit único, cuja execução está proibida pelo brief. [nao verificado]

```text
Retira registro obsoleto do contrato de data da batida

LEI-AKITA: padrao=n/a (instrumento)
OBRA: MOTOR-LE-O-TURNO
```

## 17/12 23:53 · sessao 167b7f3ef603 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: identificar o dono da trava e medir com commit real | onde: app/folha/export.py:612

## 1. Quem é o PID 810576?

**É uma sessão bloqueadora externa ao conjunto conhecido do roteiro.** Seu programa de origem permanece [nao verificado]. Foram 527,1 s estimados de bloqueio em 16 aquisições, com `application_name` vazio. Os PIDs conhecidos do roteiro são 811670 e 811673. (`x_1_bloqueadores_v4.md:9,82-93`)

### Pela porta da batida

| Caminho | Constatação |
|---|---|
| `registrar_batida` | Criação ORM seguida do agendamento do fechamento. `app/ponto/registro_batida.py:222-262` |
| Cartório | Executado sincronamente pelo `post_save`. `app/ponto/signals.py:97-114,167-171` |
| Mensal | `on_commit(_rodar)` chama diretamente o recálculo. `app/ponto/services/fechamento.py:2178-2216` |
| Travas | Empresa → colaborador, na conexão transacional corrente. `app/ponto/services/cartorio.py:1064-1091`, `app/ponto/services/fechamento.py:2243-2263` |

Nenhuma abertura de outra conexão escritora foi encontrada nesses caminhos. O `threading.local()` do cartório guarda contexto local. O `atomic(using=...)` do signal contempla savepoint na conexão existente. A configuração SaaS declara apenas o alias `default`. (`app/ponto/services/cartorio.py:37`, `app/ponto/signals.py:97-114`, `app/config/settings/saas.py:83-93`)

### Pelo envelope e instrumento

- `--rodar` executa sequencialmente a guarda, a importação da lavra e o roteiro. (`bin/sombra.sh:136-167,618-628`)
- Preparo, porta e drenagem manual dos callbacks compartilham o atomic exterior, encerrado por rollback. (`decomp_c4.py:2143-2232`)
- O observador possui conexão independente, declarada somente leitura, com seu PID registrado no conjunto conhecido do roteiro. (`x_2`, função `Observador.abrir`, linha [nao verificado]; `x_1_bloqueadores_v4.md:9`)

**Há um candidato concreto a concorrência na sombra.** `bin/r5_idempotencia_frota.sh:7-27` abre diretamente um container sem adquirir o `flock` da sombra e executa cartório e fechamento mensal, alcançando a trava da Empresa. Sua execução durante a v4 e sua identidade com 810576 são [nao verificado]. (`bin/r5_idempotencia_frota.py:104-119`, `app/ponto/services/cartorio.py:1064-1091`)

**Os `xact_start` coincidem com o início das batidas?** [nao verificado]. O extrato agrega seis timestamps distintos em 16 aquisições, sem associação temporal absoluta por batida. O roteiro utiliza relógio monotônico e tempos relativos. (`x_1_bloqueadores_v4.md:13-93`, `decomp_c4.py:2112,2352`)

## 2. A espera acontece em PROD?

A v4 demonstra bloqueio **na sombra**.

| Fase | Segundos |
|---|---:|
| Aquisição da trava da Empresa | 529,38 |
| Bloqueio estimado pelo PID 810576 | 527,1 |
| Mensal | 47,15 |
| Cartório | 30,19 |

Fonte: `x_1_bloqueadores_v4.md:7,82-93`.

O SQL registrado do bloqueador é recortado. A identidade do escritor, o comando que originalmente adquiriu a trava e sua cadeia de bloqueio permanecem [nao verificado].

O mecanismo de disputa existe no código vivo, pois cartório e mensal adquirem a mesma trava da Empresa. Sua contribuição causal à latência em PROD permanece [nao verificado]. (`app/ponto/services/cartorio.py:1067`, `app/ponto/services/fechamento.py:2256`, `app/folha/export.py:612-613`, `x_1_bloqueadores_v4.md:9`)

**Faltam três passos:**

1. Repetir em sombra isolada, com fotografia anterior e commit efetivo. Identificar todas as conexões, registrar início absoluto de cada batida e capturar a posse e a espera em `pg_locks`. (`decomp_c4.py:2143-2232`) [nao verificado]
2. Correlacionar em PROD, por sonda de leitura, PID, empresa, request ou comando, aquisição e liberação da trava. Causa em PROD [nao verificado]. (`app/folha/export.py:599-627`)
3. Estratificar o alcance causal por colaborador e dia no universo integral, conferindo a competência anterior. O estrato lento continua incompleto. (`x_1_bloqueadores_v4.md:5,9`, `app/docs/CORTES.md:713`)

## 3. ENTRADA-DE-OBRA

**Obra registrada, abertura da cura pendente.** (`app/docs/BACKLOG.md:819`, `CLAUDE.md:233-239`)

| Pergunta | Resposta |
|---|---|
| **JÁ FAZ?** | O mensal recalcula e deduplica competências. A execução fora da pilha é candidata. `app/ponto/services/fechamento.py:2178-2216` |
| **QUANTO AFETA?** | Houve 68 batidas medidas entre 931 do universo. Alcance causal em PROD [nao verificado]. `x_1_bloqueadores_v4.md:5,9` |
| **CABE NA ORIGEM?** | Sítio candidato no agendamento de `recalcular_por_evento`, chamado pela porta da batida. Sua eficácia sobre a contenção depende da identificação do bloqueador. `app/ponto/registro_batida.py:254-262` |

O padrão candidato é **Transactional Outbox — O-OUTBOX**. Já existem `EventoCelula`, `pedido_recalculo`, `recalculado_em` e consumidor financeiro para regenerações. O reaproveitamento deve ser avaliado no contrato de entrada do padrão. (`app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10-22`, `app/escala/models.py:1987-2017`, `app/chamados/reconciliador.py:1635-1660`)

**Decisão pela lei viva:** medir a identidade e a posse do bloqueador antes de abrir a cura. (`CLAUDE.md:233-239`, `app/docs/CORTES.md:713`)

Somente leitura. Linhas do roteiro contadas a partir do anexo. Hash Git da cópia [nao verificado].

## 17/12 23:53 · sessao a0f498214b87 · - · - · origem=Ronald (tmux)

**PID 810576 permanece sem identidade confirmada.** O anexo identifica uma sessão externa aos PIDs conhecidos do roteiro, com 527,1 s estimados de bloqueio em 16 aquisições (`x_1_bloqueadores_v4.md:85-93`).

- A execução normal do envelope é sequencial. A guarda consulta `current_database()`, a lavra importa snapshots em processo separado e termina antes da execução do roteiro (`bin/sombra.sh:80,136-167,182-192,618-628`).
- O observador utiliza uma conexão independente identificada em `PIDS_ROTEIRO`, com autocommit e leitura exclusiva. O preparo, a porta e a drenagem executam no mesmo atomic exterior (`x_2`, `Observador.abrir`, linha [nao verificado], `decomp_c4.py:2143-2232`).
- Existe um caminho concorrente concreto na cópia, `bin/r5_idempotencia_frota.sh:7-27`, que executa diretamente na sombra sem adquirir o flock. Ele chama cartório e fechamento (`bin/r5_idempotencia_frota.py:104-119`), alcançando a trava da Empresa (`app/ponto/management/commands/processar_cartorio.py:55-70`, `app/ponto/services/cartorio.py:1064-1091`). Sua execução contemporânea ao roteiro e sua identidade com 810576 permanecem [nao verificado].
- A coincidência entre `xact_start` e os inícios das batidas está [nao verificado]. O extrato agrega os timestamps do bloqueador, enquanto o roteiro utiliza `perf_counter()` e emite tempos relativos (`x_1_bloqueadores_v4.md:14-93`, `decomp_c4.py:2112,2352`).

A próxima medida precisa identificar a origem da conexão, correlacionar ambos os lados da espera por timestamp absoluto e caracterizar a trava disputada. A ocorrência e frequência do mesmo fenômeno em produção continuam [nao verificado].

As referências de `decomp_c4.py` foram contadas a partir do texto fornecido e ancoradas na linha 2493 registrada no anexo. Não houve escrita em arquivos.

## 17/12 23:51 · sessao 0ccfa8e6471d · - · - · origem=Ronald (tmux)

- A porta `registrar_batida` executa a criação ORM e o agendamento mensal sequencialmente. O cartório roda síncrono no `post_save`, e o mensal usa `on_commit`, cujo callback chama o recálculo diretamente. (`app/ponto/registro_batida.py:222-230,254-262`, `app/ponto/signals.py:97-114,167-171`, `app/ponto/services/fechamento.py:2178-2216`)
- Os dois caminhos adquirem Empresa → Colaborador usando `transaction.atomic()` na conexão corrente. As sentinelas são registros nessa própria fila transacional. (`app/ponto/services/cartorio.py:1064-1091`, `app/ponto/services/fechamento.py:2243-2263`, `app/folha/export.py:599-627`, `app/chamados/models.py:3196-3203`)
- O `atomic(using=...)` dos signals condiciona-se a uma conexão previamente em atomic, e o signal da batida deixa esse argumento no padrão `None`. `threading.local()` do cartório guarda contexto local. A configuração SaaS tem somente `default`, cujo banco é substituído pela sombra. (`app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:34-37`, `app/config/settings/saas.py:83-93`, `app/config/settings/sombra.py:47-51`)
- Há subprocesso em `fechamento.py` para trancar período, acionado pela view administrativa, sem caminho encontrado a partir da batida. (`app/ponto/services/fechamento.py:1706,1725-1734`, `app/chamados/services/competencia_trancada.py:305-326`, `app/ponto/views.py:1391`)
- A busca e leitura da pilha nomeada não encontraram abertura de outra conexão escritora. Identidade funcional do PID 810576, SQL que adquiriu a trava e correlação temporal de seus `xact_start` com cada batida permanecem [nao verificado].

## 17/12 23:51 · sessao 11d0d3b4254a · - · - · origem=Ronald (tmux)

**Obra registrada, entrada da cura pendente.** O BACKLOG já identifica o fechamento inline como candidato ao O-OUTBOX e exige medir a latência real em produção antes de propor mudança. (`app/docs/BACKLOG.md:819`)

- **Já faz?** O fechamento mensal calcula e deduplica competências, mas ainda agenda a execução via `on_commit`. (`app/ponto/services/fechamento.py:2178-2216`)
- **Quanto afeta?** A espera em produção e o alcance causal por colaborador e dia permanecem [nao verificado]. A ENTRADA-DE-OBRA exige alcance medido, e o corte vigente exige estratificação causal no universo integral, com conferência na competência anterior. (`CLAUDE.md:233-239`, `app/docs/CORTES.md:713`)
- **Cabe na origem?** O sítio candidato é o agendamento em `recalcular_por_evento`, chamado pela porta da batida e também pela lavra da célula. (`app/ponto/registro_batida.py:254-262`, `app/ponto/services/fechamento.py:2178-2216`, `app/ponto/portas/celula.py:1526-1546`)

O padrão é **Transactional Outbox — O-OUTBOX**. Já existem o escritor `emitir_evento_celula`, os campos `pedido_recalculo` e `recalculado_em`, e o consumidor financeiro de regenerações, que reaproveita `recalcular_fechamento_mes`. A migração do fechamento da batida para esse mecanismo é candidata, com identidade do fato, atomicidade e idempotência a demonstrar. (`app/docs/GLOSSARIO.md:17`, `app/ponto/portas/celula.py:1488-1514`, `app/escala/models.py:1987-2017`, `app/chamados/reconciliador.py:1591-1592,1635-1660`)

O plano exige contrato de entrada com tabela, chave de idempotência, consumidores e vigias, custo antes/depois pela porta real e capacidade de processamento. (`app/docs/PLANO-PADROES.md:10,15-22`)

## 17/12 23:50 · sessao 1e7c1425df69 · O122-ETAPA-2 · construtor · origem=Code

**O122-ETAPA-2 c9 — cura entregue na cópia.**

- **B1:** busca pelo nome canônico, descritor do desenho e horários das pausas, mantendo a proteção do cadastro legado. `app/core/templatetags/hasner_filters.py:212`
- **B2:** aviso com os tipos inalcançáveis, suas pessoas e respectivos contadores. `app/escala/views.py:236` · `app/templates/escala/_tipos_resultado.html:66`

**RED-CERTO**

- `m18_busca_sem_texto_exibido_e_canonico` restaura a busca reduzida da c8. Selo em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:398`.
- `m19_omitir_tipos_inalcancaveis` suprime o aviso, mantendo a divergência do contador. Selo em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:251`.

A sonda em memória reproduziu ambos os defeitos na c8 e nos respectivos mutantes. Os dois diffs passaram no `git apply --check`. `app/r.md:11`

A suíte Django, os REDs executados e a aplicação de m01–m17 permanecem **[nao verificado]**. `app/r.md:9`

Mutantes e mensagem do commit único com `LEI-AKITA` entregues em [r.md](/home/ronald/wt-codex-o122-etapa-2-234358/app/r.md). [nao verificado]

## 17/12 23:44 · sessao 131b3e307dd4 · O122-ETAPA-2 · sonda · origem=Code

RESUMO: verde | proximo: registrar zero afetados | onde: CLAUDE.md:235 [nao verificado]

**Catálogo:** 408 tipos. **Universo hoje:** 573 colaboradores.

| Ocorrência | Tipos | IDs tipos | Colabs hoje | IDs colabs |
|---|---:|---|---:|---|
| Hierarquia cíclica | 0 | [] | 0 | [] |
| Inalcançáveis por ciclo | 0 | [] | 0 | [] |
| Dias fora de 0..6 | 0 | [] | 0 | [] |
| CSV ilegível | 0 | [] | 0 | [] |
| **Total afetados** | **0** | **[]** | **0** | **[]** |

Fonte de todos os números: saída raspada fornecida. Reexecução em produção [nao verificado].

**L-099:** Sim. Abaixo de 10 colabs e sem dinheiro errado já exportado, o cadastral segue para correção ou lista do admin/DP (`CLAUDE.md:235-236`, `app/docs/ESTRUTURAL.md:38-39`). Dinheiro exportado [nao verificado].

## 17/12 23:43 · sessao 67e26363a1b8 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: reduzir escopo e colher sonda | onde: app/escala/views.py:98

## 1. Origem dos bloqueios

| Bloqueio | Veredito | Prova na main |
|---|---|---|
| B1 — Busca perde termos pesquisáveis | Regressão da obra. A c8 acrescentou uma perda à que já existia na c7. | `app/templates/escala/tipos_lista.html:116` e `:218` |
| B2 — Hierarquia cíclica invisível | Defeito cadastral preexistente. | `app/escala/models.py:383` e `app/templates/escala/tipos_lista.html:82` |
| B2 — Contador diverge da árvore | Regressão de apresentação introduzida pela obra. | `app/escala/views.py:91` (main) e `:232` (c8, x_6) |

**B1.** Na main, as filhas eram pesquisadas pelo nome canônico, enquanto as raízes eram pesquisadas pelo texto do cabeçalho. A c8 perde composições como `Equipe · Semanal`, além de continuar omitindo o descritor do desenho e os horários das pausas. `app/templates/escala/tipos_lista.html:116` e `:218` · `app/static/js/hasner-filter.js:37` · `app/core/templatetags/hasner_filters.py:108` e `:218`

Há uma distinção importante. `Equipe · Semanal` era uma composição pesquisável do nome canônico. O rótulo visual apresenta primeiro a pílula do ciclo e depois o apelido. `app/escala/models.py:436` · `app/core/templatetags/hasner_filters.py:85`

**B2.** A main já omitia tipos pertencentes a ciclos porque começava exclusivamente pelas raízes sem pai. A c8 passou a incluir essas pessoas no contador universal, criando a divergência da L1. `app/templates/escala/tipos_lista.html:82` e `:114` · `app/escala/views.py:168` e `:232` (c8, x_6) · `app/docs/LEIS-UI.md:12`

O dono do cadastro cíclico é **CADASTRO**, pela L-099. A origem permite o contraexemplo porque `_validar_hierarquia()` verifica o ciclo e o nível do pai, porém omite a comparação de PK. A porta do admin chega a `save()`. Reprodução efetiva pelo admin [nao verificado]. `app/escala/models.py:383` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:379` · `app/docs/LEIS.md:124`

## 2. QUANTO AFETA?

| Medida | Resultado |
|---|---|
| Mudança geral de contagem da obra | 5 colabs e 5 tipos (`app/docs/BACKLOG.md:1916`) |
| Tipos com hierarquia cíclica | [nao verificado] |
| Tipos com dias fora de 0..6 | [nao verificado] |
| Colabs atingidos pelos bloqueios | [nao verificado] |
| Minutos de folha alterados diretamente pelos GETs, por competência | 0 (`app/escala/views.py:187` e `:274`, c8, x_6) |
| Dinheiro anteriormente exportado errado por esses cadastros | [nao verificado] |

Os cinco colabs medidos correspondem à mudança geral de contagem da obra. A exposição específica aos dois bloqueios permanece [nao verificado]. `app/docs/BACKLOG.md:1916`

**Sonda avulsa, somente leitura.** Conta membros dos ciclos, tipos cuja cadeia de pais termina em ciclo e dias inválidos. Mede a população pela mesma juíza utilizada pela obra. `app/escala/models.py:146` e `:410` · `app/escala/alimentacao.py:332`

```python
from django.utils import timezone
from colaboradores.models import Colaborador
from escala.models import TipoEscala
from escala.alimentacao import vinculos_do_dia_carregado

tipos = list(TipoEscala.objects.values_list(
    "pk", "template_pai_id", "dias_trabalho_semana"
))
pais = {pk: pai for pk, pai, _ in tipos}

ciclos = set()
inalcancaveis = set()
fora = set()
ilegiveis = set()

for pk, _, csv in tipos:
    caminho = []
    visitados = {}
    atual = pk

    while atual in pais and atual not in visitados:
        visitados[atual] = len(caminho)
        caminho.append(atual)
        atual = pais[atual]

    if atual in visitados:
        ciclos.update(caminho[visitados[atual]:])
        inalcancaveis.add(pk)

    for trecho in (csv or "").split(","):
        if not trecho.strip():
            continue
        try:
            dia = int(trecho)
        except ValueError:
            ilegiveis.add(pk)
            continue
        if not 0 <= dia <= 6:
            fora.add(pk)

vinculos = vinculos_do_dia_carregado(
    Colaborador.objects.values_list("pk", flat=True),
    timezone.localdate(),
)

def resumo(ids):
    colabs = {
        cid for cid, v in vinculos.items()
        if v is not None and v.tipo_escala_id in ids
    }
    return {
        "tipos": len(ids),
        "ids_tipos": sorted(ids),
        "colabs_hoje": len(colabs),
        "ids_colabs": sorted(colabs),
    }

print({
    "total_catalogo": len(tipos),
    "universo_hoje": sum(v is not None for v in vinculos.values()),
    "membros_de_ciclo": resumo(ciclos),
    "inalcancaveis_por_ciclo": resumo(inalcancaveis),
    "dias_fora_0_6": resumo(fora),
    "csv_ilegivel": resumo(ilegiveis),
    "total_afetados": resumo(inalcancaveis | fora | ilegiveis),
})
```

Resultado da sonda [nao verificado].

## 3. Decisão pela lei viva

**Reduzir o escopo.** O terceiro laço deve aplicar a MENOS-E-MAIS e devolver os defeitos cadastrais ao seu dono. O corte quantitativo depende da sonda. A c8 permanece bloqueada até a medida e a resolução das regressões de apresentação. `CLAUDE.md:162`, `:168`, `:175` e `:233` · `app/docs/CORTES.md:706`

- **B1 fica na obra.** A busca deve incluir o texto efetivamente exibido da escala e preservar as composições anteriormente pesquisáveis. A fonte é `nome_canonico_partes()`, pelo leitor protegido `rotulo_escala_texto()`, incluindo os descritores de `rotulo_do_desenho()` e os horários de `pausas_cadastradas()`. Preservar a captura de exceção e o retorno do nome cadastrado ou descrição. `app/core/templatetags/hasner_filters.py:79`, `:108` e `:209` · `app/escala/servico_jornada.py:167` · `app/escala/models.py:271`
- **B2 cadastral sai da obra.** IDs encontrados seguem para a lista do admin pela L-099. Registrar no BACKLOG a trava na origem, com recusa de `self.pk == self.template_pai_id` em `_validar_hierarquia()`. A mesma destinação vale para a regularização dos CSVs legados. `app/docs/LEIS.md:124` · `CLAUDE.md:175` · `app/escala/models.py:383`
- **B2 estrutural fica restrito à L1.** Um aviso simples com os tipos inalcançáveis e suas pessoas, lidos do agrupamento existente, basta para preservar a igualdade entre contador e universo, dispensando reconstrução cadastral da hierarquia pela tela. `app/docs/LEIS-UI.md:12` · `app/escala/views.py:199` e `:232` (c8, x_6)

A redução de escopo decorre da origem cadastral demonstrada. A aplicação do limite de dez colabs exige a medida ainda pendente, conforme o aval. `app/docs/CORTES.md:706` · `CLAUDE.md:233`

**DECIDIDO PELA LEI 7b: reduzir | contestavel**

Fundamento também na L-099 e na L-117. `app/docs/LEIS.md:124` e `:140`

Conferência exclusivamente em leitura. A cópia corresponde aos trechos anteriores às alterações do diff x_6. Identidade criptográfica do hash [nao verificado].

## 17/12 23:39 · sessao 1ebb0beb616d · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: preservar a busca pelo texto visível e fechar a divergência da árvore | onde: app/escala/views.py:98

## 1. Veredito da c8

**O bloqueio específico da c7 está curado.** A busca passou a chamar `rotulo_escala_texto()`, que captura a exceção de `nome_canonico_partes()` e recupera o nome cadastrado ou a descrição. A proteção alcança lista, fragmento e JSON pelo agrupador comum. `app/escala/views.py:98` · `app/core/templatetags/hasner_filters.py:209` · `app/escala/views.py:276`

O RED fornecido registra 32 testes verdes na candidata e três erros ao retirar a cura, todos no teste do cadastro legado. O contraexemplo corresponde ao acesso a `_WD[7]` da implementação anterior. Tracebacks completos e reexecução independente [nao verificado]. `x_9_red.txt:1` · `app/escala/models.py:434` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`

### BLOQUEIO 1 — A busca perdeu texto pesquisável que continua visível

O construtor está correto quanto à mudança de composição:

| Consulta | Antes, c7 | c8 |
|---|---|---|
| `Equipe · Semanal` | Casa | Pode deixar de casar |
| `12x36 · 08:00-12:00` | Casa | Pode deixar de casar |
| `Seg/Dom 08:00-12:00` | Casa | Continua casando |
| `AUTO-GERENCIADA` | Ausente do nome canônico padrão | Passa a casar |

`app/escala/models.py:436` · `app/escala/models.py:495` · `app/core/templatetags/hasner_filters.py:218`

A perda das duas primeiras composições decorre da decisão expressa do laço. Há, porém, uma regressão adicional da obra inteira contra a main.

A busca antiga das **raízes** recorria ao texto visível do cabeçalho. A candidata pesquisa código, nome, descrição, apelido, ciclo e `rotulo_escala_texto()`. Esse leitor omite o descritor do desenho e os horários das pausas. `x_1_diff.txt:1` (hunk de `tipos_lista.html`, função `buscaGlobalEscalas`) · `app/static/js/hasner-filter.js:37` · `app/escala/views.py:96` · `app/core/templatetags/hasner_filters.py:218`

Contraexemplo com uma raiz cujo nome cadastrado seja `Equipe`:

- A tela mostra `Jornada continua`, produzido pelo desenho do turno.
- A busca antiga encontrava esse texto no cabeçalho.
- A busca atual por `Jornada continua` deixa de encontrar a escala quando seus campos cadastrais não contêm a expressão.

O mesmo acontece com o horário de pausa exibido no rótulo. A c8 acrescenta a palavra `PAUSA`, mas omite seus horários. `app/escala/servico_jornada.py:167` · `app/templates/escala/_tipos_resultado.html:17` · `app/core/templatetags/hasner_filters.py:98` · `app/core/templatetags/hasner_filters.py:218`

Essa perda já estava na c7 e permanece na c8. Cabe preservar a proteção do cadastro legado e selar os termos visíveis que anteriormente eram pesquisáveis. `CLAUDE.md:162`

### Ainda existe caminho para 500?

- Nas três leituras examinadas, não encontrei chamada direta desprotegida de `nome_canonico()`. O nome visual e o textual protegem a leitura das partes. `app/core/templatetags/hasner_filters.py:79` · `app/core/templatetags/hasner_filters.py:214`
- O dia semanal legado `7` já não derruba essas leituras pelo erro da c7. `app/escala/views.py:98`
- O quadro DP captura erros de validação e de interpretação do CSV, apresentando o problema cadastral. `app/relatorios/pendencias.py:150`
- Permanece a chamada desprotegida em `TipoEscala.__str__()`, fora do caminho identificado das três leituras. `app/escala/models.py:937`
- Há possibilidade de `KeyError` se um posto desaparecer entre o carregamento dos vínculos e o dos postos. A referência é protegida e o admin de postos é somente leitura. Porta de produção que concretize essa corrida e ocorrência de 500 na frota [nao verificado]. `app/escala/views.py:118` · `app/escala/views.py:125` · `app/escala/models.py:1009` · `app/colaboradores/admin.py:33`

## 2. Universo de pessoas

O universo corresponde ao contrato da obra, que é a existência de vínculo decidido pela juíza do dia. `app/docs/BACKLOG.md:1913` · `app/escala/views.py:115`

| Caso | Resultado |
|---|---|
| Desligado | Conta enquanto houver vínculo decidido para hoje. |
| Afastado | Conta se houver vínculo decidido. |
| Sem vínculo | Fica fora. |
| Dois vínculos, sem geradora | Vence o maior par `(ativa, data_inicio)` entre os vigentes. |
| Célula com outra escala geradora válida | Conta na escala da geradora. |
| Geradora pertencente a outra pessoa | A juíza devolve `None`. |
| Vínculo futuro | Fica fora. |
| Encerrado antes de hoje | Fica fora. |
| Encerrado hoje | Ainda conta. |

`app/escala/views.py:115` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:224` · `app/escala/alimentacao.py:281` · `app/escala/alimentacao.py:294`

O desligamento normalmente encerra os vínculos iniciados, preservando eventuais vínculos futuros para correção cadastral. A tela, corretamente, continua perguntando à juíza. `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853`

A medida fornecida registra **5 pessoas e 5 tipos com contagem alterada**. Causas individuais, situação dessas pessoas e universo total da frota [nao verificado]. `x_4_medida.txt:3`

## 3. Filtro

Praça E posto do vínculo decidido E `q`. O recorte utiliza o aplicador universal. `app/escala/views.py:126` · `app/escala/views.py:135` · `app/core/filtro.py:181`

| Entrada | Comportamento |
|---|---|
| Posto inexistente ou inválido | Zero pessoas. |
| Praça incompatível com posto | Zero pessoas. |
| `q` com acento | Comparação em maiúsculas, preservando acentos. |
| Apenas espaços | Filtro descartado. |
| Aspas | Caracteres literais, sem interpretação especial. |
| Um ou dois dígitos até 23 | Faixa da hora inicial exclusivamente. |
| Dois termos separados | Exige trecho contínuo na busca textual. |

`app/core/filtro.py:68` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/escala/views.py:140`

A busca antiga dobrava acentos e aceitava termos separados. A semântica textual atual acompanha o aplicador universal. A interpretação horária conserva a decisão da c3 e a faixa do JS anterior. `app/static/js/hasner-filter.js:4` · `app/escala/views.py:101` · `x_2_brief.md:18`

## 4. Partial compartilhado

Localizei três consumidores:

- Plano de Escalas — `app/templates/escala/tipos_lista.html:71`
- Drawer do Holerite — `app/templates/holerite/_drawer_celula.html:49`
- Retrato da Folha — `app/templates/folha/retrato_folha.html:50`

Somente o Plano fornece as chaves novas para ocultação dos campos e alteração do rótulo. As outras telas conservam os valores padrão pelo próprio template. Comparação renderizada independente [nao verificado]. `app/escala/views.py:230` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/templates/core/_filtro_campos.html:101`

## 5. JS, IDs e funcionalidades retiradas

A busca na árvore não encontrou outro leitor executável de `toggleRaiz`, `toggleForm`, `buscaGlobalEscalas`, `filtrarFilhos`, `abrirColabs`, `ativarLinha` ou `_escalaAbaColabs`. Os testes conhecidos que dependem de `form-raiz-*` e `filho-row-*` continuam atendidos. `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/_tipos_resultado.html:31`

| Funcionalidade | Estado na c8 |
|---|---|
| Lembrar grupos abertos | Preservada, com a mesma chave de armazenamento. |
| Busca por horário | Preservada. |
| Busca dentro do grupo | Retirada por decisão expressa da c3. |
| Dica visível sobre busca horária | Retirada. |
| Clique genérico na linha | Retirado. O contador fornece a navegação. |

`app/templates/escala/tipos_lista.html:89` · `app/escala/views.py:101` · `app/templates/escala/_tipos_resultado.html:33` · `app/templates/core/_filtro_campos.html:107` · `x_2_brief.md:20`

## 6. Gestos com e sem JS

| Controle | Com JS | Sem JS |
|---|---|---|
| Contador | Solicita fragmento e conserva o estado dos grupos. | Navega pelo `href`. |
| Lápis | Interrompe propagação e abre o wizard. | Navega pelo `href`. |
| `+` | Interrompe propagação e abre o wizard. | Inerte. |
| Lixeira | Executa a confirmação da casa. Fica fora do `summary`. | Navega diretamente ao GET de exclusão. |
| `summary` | Expansão nativa com memória. | Expansão nativa. |

`app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/templates/escala/tipos_lista.html:108`

Os selos do contador verificam grupos abertos, fechados, recarga e troca HTMX. Prova independente dos gestos de lápis, `+`, lixeira e execução sem JS [nao verificado]. `app/escala/tests/test_o122_etapa2_clique.py:194`

## 7. Permissões e dados pessoais

As três leituras exigem `ver_escalas`. Para autenticado sem a ação, lista e JSON comuns retornam 302, enquanto a requisição HTMX retorna 204 com aviso de acesso negado. `app/escala/views.py:187` · `app/escala/views.py:274` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159`

O JSON acrescentou o **posto do vínculo decidido**. O painel apresenta ID, nome, matrícula, empresa e posto. O CPF serve de critério de busca, podendo o valor digitado reaparecer no input, chip e URL do contador. O CPF cadastrado não integra a serialização da pessoa. `app/escala/views.py:279` · `app/templates/escala/_tipos_resultado.html:81` · `app/templates/core/_filtro_campos.html:107` · `app/escala/views.py:226`

## 8. Custo e hierarquia

| Leitura | Consultas de dados previstas |
|---|---:|
| Lista e fragmento | Até 7 |
| Lista DP | Até 8 |
| JSON sem texto | Até 5 |
| JSON textual | Até 6 |

São tetos deduzidos do carregamento em lote, com consultas de catálogo e blocos, além da eventual busca suplementar de geradoras. Os testes excluem consultas da casca. `app/escala/alimentacao.py:354` · `app/escala/views.py:115` · `app/escala/views.py:195` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:480`

A memória cresce com colaboradores, células do dia, vínculos candidatos, postos, tipos e blocos. Mesmo o JSON de uma única escala carrega a população inteira. Quantidade efetiva de consultas, duração e memória em bytes na frota [nao verificado]. `app/escala/views.py:116` · `app/escala/views.py:276`

### BLOQUEIO 2 — L1 violada por hierarquia cíclica

A recursão começa exclusivamente nos tipos com pai nulo. Um ciclo fica inalcançável, portanto não provoca recursão infinita nesse percurso. `app/escala/views.py:168`

Entretanto, um tipo cíclico com uma pessoa vinculada entra em `uso` e em `fu.n`, sem produzir linha na árvore. O contador universal pode mostrar uma pessoa e a árvore mostrar zero. `app/escala/views.py:199` · `app/escala/views.py:225` · `app/escala/views.py:232`

Há ainda uma fragilidade na origem que impede presumir a impossibilidade desse cadastro. `_validar_hierarquia()` compara ciclo e nível do pai, mas não compara seu PK com o PK do próprio tipo. Um tipo raiz pode receber como pai uma instância separadamente carregada dele próprio, ainda com nível zero. O admin oferece o cadastro pela porta que chama `save()`. `app/escala/models.py:382` · `app/escala/models.py:913` · `app/escala/admin.py:24`

A execução desse contraexemplo pelo admin e a existência de ciclos na frota [nao verificado].

Reclassifico a FILA 8 da c7 como bloqueio de consistência da obra. A invisibilidade da hierarquia defeituosa já existia. A divergência com o novo contador universal é introduzida pela candidata. `app/docs/LEIS-UI.md:10` · `app/escala/views.py:232`

## 9. Selos e mutantes

O caderno c8 fornece RED executado para a retirada da proteção do cadastro legado. Para os demais testes, a leitura dos asserts permite identificar os mutantes que devem derrubar. Seus resultados individuais nesta volta [nao verificado]. `x_9_red.txt:1` [nao verificado]

| Teste ou grupo | Mutação combatida | [nao verificado]
|---|---|
| Cadastro legado | Restaurar chamada direta a `nome_canonico()`. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413` |
| Validação dos dias | Retirar recusa de valores fora do domínio ou ilegíveis. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` |
| Wizard | Permitir gravação inválida ou recusar o CSV válido com espaços. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376` |
| Vigência e geradora | Restaurar contagem por `ativa=True` ou ignorar a geradora. `app/escala/tests/test_escala_roster.py:49` |
| Paridade das leituras | Usar posto cadastral ou recortes diferentes. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:118` |
| Criação concorrente | Materializar catálogo antes dos vínculos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:148` |
| Exclusão concorrente | Conservar tipos excluídos na população, no painel ou no total. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` |
| Só em uso | Eliminar raiz que tenha uso próprio ou de filha. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:251` |
| Busca de pessoa e tipo | Retirar abertura de painel, destaque ou pesquisa por código/nome. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:274` |
| Horários | Buscar fim do turno, igualdade de hora ou texto numérico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:309` |
| Dias e horários no nome | Retirar o rótulo pesquisável. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:359` |
| Praça e posto | Retirar uma das condições cumulativas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:441` |
| Virada local | Usar data UTC em lugar da data local. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:451` |
| Lixeira | Decidir exclusivamente pelo uso filtrado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:463` |
| Consultas | Reintroduzir consultas individuais de vínculos ou blocos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:480` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:532` |
| Permissão e URL | Retirar a proteção, fragmento ou endereço navegável do contador. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:560` |
| Seis testes de clique | Retirar memória, preservação durante swap, tratamento de grupo fechado ou condicional de abertura do painel. `app/escala/tests/test_o122_etapa2_clique.py:194` |

**Mutantes e contraexemplos faltantes:**

- Retirar da busca o descritor visível de uma raiz e os horários da pausa, como ocorre atualmente. `app/core/templatetags/hasner_filters.py:148` · `app/escala/views.py:98`
- Manter no total uma pessoa de tipo inalcançável pela árvore. `app/escala/views.py:168` · `app/escala/views.py:232`
- Descartar silenciosamente a pessoa da escala legada inválida. O RED atual busca a escala válida, deixando a legada com contador zero. Falta buscar a própria legada pelo código e exigir sua pessoa. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- Excluir concorrentemente a única pessoa de praça/posto distintos. O cenário atual usa o mesmo posto. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:190`

## 10. Classes de falha e FILA

A contagem diária utiliza a juíza existente, e o relógio é lido na borda. A interpretação numérica de `q` foi expressamente decidida na c3. L1 permanece com o bloqueio acima. L6 usa o aplicador universal e L8 usa o diálogo da casa. L5 depende de medição de duração [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:140` · `app/escala/views.py:190` · `app/escala/views.py:276` · `app/templates/escala/_tipos_resultado.html:50`

**FILA — sete itens:**

1. **Juiz duplicado, L2 e L4.** Elegibilidade da lixeira calculada na apresentação e reconsultada na porta. Controles de escrita continuam visíveis para leitores sem edição. Filha de sistema oferece lápis que recebe 400. `app/escala/views.py:195` · `app/escala/views.py:309` · `app/escala/views_wizard.py:67` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS.** `+` inerte e GET de exclusão sem confirmação, herdados. `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `x_1_diff.txt:1`
3. **L7 e L10.** Legenda embarcada e emojis de lua, cópia e lixeira, herdados. `app/templates/escala/_tipos_resultado.html:42` · `app/templates/escala/_tipos_resultado.html:65`
4. **Relógio legado.** Desvínculo ainda utiliza `datetime.date.today()`. `app/escala/views.py:422`
5. **CSV com leitores divergentes.** A validação aceita vírgula final, enquanto `eh_dia_trabalho()` pode lançar `ValueError`. O campo permanece oculto no wizard, dificultando a correção de legado inválido. `app/escala/models.py:410` · `app/escala/models.py:969` · `app/templates/escala/wizard_tipo_escala.html:21`
6. **Derivação paralela de rótulo no modelo.** Continua existindo diferença entre `nome_canonico()` e `nome_canonico_partes()` para personalizadas sem blocos. A c8 resolveu essa divergência na busca do Plano. `app/escala/models.py:449` · `app/escala/models.py:517` · `app/escala/views.py:98`
7. **Opções fora da população final.** Praça e posto podem sobreviver à exclusão concorrente do último tipo que lhes fornecia pessoa. `app/escala/views.py:120` · `app/escala/views.py:132`

## 11. Portas de gravação de TipoEscala

| Porta | Escrita |
|---|---|
| Wizard, criação e edição | `app/escala/views_wizard.py:108` → `app/escala/services/cadastro_tipo.py:309` |
| Correção de folgas pelo chamado | `app/chamados/services/limbo_folgas.py:92` |
| Admin | `app/escala/admin.py:24` → `app/escala/services/cadastro_tipo.py:379` |
| Cópia | `app/escala/services/cadastro_tipo.py:393` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:84` → `app/escala/services/cadastro_tipo.py:440` |
| Reclassificação | `app/escala/services/cadastro_tipo.py:136` |

Todas essas gravações chegam a `TipoEscala.save()`, que executa `full_clean()`, incluindo `clean()` e `_validar_semanal()`. `app/escala/models.py:356` · `app/escala/models.py:837` · `app/escala/models.py:934`

| Cadastro | Resultado |
|---|---|
| Dias válidos com espaços | Aceito. |
| Dias válidos com vírgula sobrando | Aceito, mantendo o problema do leitor legado. |
| Campo vazio em ciclo não semanal | Aceito. |
| Campo herdado com dias válidos | Aceito em qualquer ciclo. |
| Campo herdado inválido em ciclo não semanal | Recusado, inclusive em edição de outro atributo. |
| Escala antiga com CSV inválido | Edição, cópia e derivação podem ser recusadas. |
| CSV contendo apenas vírgulas | Ainda pode passar pela validação, pois produz conjunto vazio. |

`app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:265` · `app/escala/services/cadastro_tipo.py:406`

O wizard preserva o CSV num campo oculto, portanto a recusa de um CSV inválido legado pode exigir outra porta de correção cadastral. A existência de escala legítima na frota atingida por esse caso [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/views_wizard.py:46`

`update()`, `bulk_create()`, `bulk_update()` e carregamento bruto de fixtures podem contornar `save()`. O próprio RED c8 demonstra a possibilidade por `update()`. Nenhuma porta normal de produção que grave esse CSV por esses caminhos foi identificada na leitura. Fixtures, sementes e quantidade de cadastros afetados [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:423` · `app/escala/tests/test_chokepoint_escala_gate.py:56`

---

Conferência realizada somente em leitura, em série e sem subagentes. A cópia contém a cura e o RED da c8. `app/escala/views.py:98` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`

Identidade criptográfica do HEAD, suíte geral da c8, medidas reais da frota e smoke final do usuário [nao verificado]. [nao verificado]

_4032 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
