# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 15:26** · publicado em **31/12/2026 15:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 15:26 · sessao 65ab28f9a4a5 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: executar mutante e suíte | onde: app/chamados/tests/test_smoke_central_limpa.py:124

1. **Escopo correto.** O patch fornecido altera somente duas linhas do teste, nas linhas 124 e 297. Comparação independente por Git [nao verificado]. [nao verificado]
2. **Espera válida.** O HTMX adiciona `htmx-settling` antes de `afterSwap` e remove a classe no assentamento, cujo prazo padrão é 20 ms. `app/static/js/htmx-1.9.10.min.js:1`
3. **Prazo finito.** `esperar` consulta a cada 10 ms, aguarda mais 30 ms quando satisfeita e lança erro ao vencer o prazo. `app/core/tests/test_smoke_resolver_portas.py:52`
4. **Prova preservada.** A espera antecede a medição e o clique. Continuam exigidos marca azul, foco, diferença máxima de 2 px ao abrir e fechar e ausência de novo pedido da lista. `app/chamados/tests/test_smoke_central_limpa.py:53,59,124,207`
5. **Nenhuma afirmativa apagada.** Saíram duas esperas por quadro de animação. Permanecem a retenção da pessoa, o total 26 e a verificação da troca de página. `app/chamados/tests/test_smoke_central_limpa.py:297-299`

Saltos transitórios entre medições e resultado efetivo do navegador [nao verificado].

Fila anterior mantida conforme o anexo x_5. Nenhum novo bloqueio identificado.

## 31/12 15:25 · sessao 58e7065f463f · - · - · origem=Ronald (tmux)

**B, C e F.** A proveniência do par pode ser guardada na trilha existente, sem campo novo. `LogAuditoria` comporta as duas PKs, identificador do colaborador, estado anterior/posterior, motivo, autor e instante. Há precedente de trilha de par em `app/ponto/services/par_relampago_na_lista.py:543-560` e estrutura em `app/core/models.py:349-378`. A retenção permanente dessa trilha está [nao verificado].

A única criação explicitamente marcada encontrada ocorre na resolução que materializa marcos internos, em `app/ponto/services/veredito_celula.py:470,618-619`. A porta de criação recebe a flag por `**campos`, mas o dedup devolve a batida existente sem alterá-la (`app/ponto/registro_batida.py:171-172,193-204,229-232`). O teste exige a preservação dessa origem em `app/ponto/tests/test_veredito_view.py:371-372`.

Para o ato novo, usar a porta canônica `registro_batida.py`, com trava Empresa → Colaborador → duas Batidas em ordem de PK, conforme `app/ponto/services/par_relampago_na_lista.py:176-192`. Uma trilha de par com `core.observ.evento(..., estrito=True)` propaga falha e desfaz a transação, preservando a semântica do registrador das demais telas (`app/core/observ.py:94-153`, `app/core/auditoria.py:17-27`). A nova ação precisa distinguir marca vigente, desfazer e invalidação. A eventual repetição consulta esse estado sob trava.

A invalidação deve convergir no mesmo helper da porta, acionado antes do núcleo e dos consumidores pelo `post_save` e `post_delete`. A inversão, retratação, restauração, ajuste e exclusão passam pelas portas em `app/ponto/services/flip_batida.py:80-83`, `app/ponto/registro_batida.py:399-459` e `app/chamados/services/regularizacao_ext.py:138-164`. A ordem existente está selada em `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83-103`.

Há dois obstáculos à garantia inteira dentro do teto:

- A batida de chão precisa entrar embora a trilha da invalidação falhe. A criação ocorre antes do recálculo defensivo (`app/ponto/registro_batida.py:229-235,251-284`), respeitando L-030 (`app/docs/LEIS.md:78`), enquanto L-007 exige trilha do ato crítico (`app/docs/LEIS.md:65`). O comportamento de recuperação e a invalidação posterior à entrega merecem decisão.
- O núcleo recebeu os turnos julgados, e a carga crua se perdeu na projeção (`app/ponto/nucleo.py:40-57`, `app/ponto/turnos.py:2074-2095`). Uma consulta adicional indiscriminada para encontrar um par confirmado aumenta o custo do chão, cujo selo tem teto 26 e folga declarada zero (`app/ponto/tests/test_selo_chokepoint_escrita.py:110,380-387`). Uma solução que abra o carregador do juiz conflita com o corte em `app/docs/CORTES.md:3754`.

Estimativa B/C/F de 160 linhas de produto [nao verificado], sem garantia de solução para esses dois obstáculos.

## 31/12 15:24 · sessao 6e57140d2af2 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: seguir a fila sem esperar 05/01 | onde: app/docs/CORTES.md:4719

- Retirar a espera por cota respeita a regra viva. .claude/skills/paradas-e-avais/SKILL.md:14.
- O corte Ronald pode decidir a ordem nos limites do aval. CLAUDE.md:214.
- A ordem da Central, do Vincular, da Pirâmide e do catálogo permanece correta. app/docs/CORTES.md:4603,4658,4691,4719.
- O passo 2 da Pirâmide conserva sua própria espera. app/docs/CORTES.md:4691.
- Rito, Teto, Proibido e Pronto permanecem obrigatórios. app/docs/CORTES.md:4720-4723.
- A execução descrita respeita o alcance da emenda fornecida. app/docs/CORTES.md:4703,4719.

Observações:

1. A cópia ainda contém a data antiga em BACKLOG.md:3134, LEIS.md:893, PROMPTS.md:4737 e CORTES.md:649,4703. Atualização posterior [nao verificado]. Preservar o literal antigo.
2. Anexos locais e hash da cópia não puderam ser confirmados. Usei o texto fornecido [nao verificado].
3. Disponibilidade efetiva da vaga, conclusão dos predecessores e impacto em produção [nao verificado].

## 31/12 15:24 · sessao f25d3f93fd1a · - · - · origem=Ronald (tmux)

**G — a tela e os avisos**

- O Espelho da ficha e o da Resolver carregam a mesma rota e o mesmo partial. O contrato precisa atualizar a referência da gaveta para `app/templates/chamados/partials/_resolver_pessoa.html:227-231`, que recebe a URL de `app/chamados/views_resolver.py:594-608`. A ficha chama a mesma rota em `app/templates/colaboradores/detalhe.html:207-215`. Ambas chegam a `app/templates/colaboradores/calendario_partial.html:74`.
- A oferta pode consumir o lote cru e os turnos já carregados pelo calendário, usando o mesmo serviço de elegibilidade no GET e POST. O botão fica no popover das marcações, com CSRF, motivo obrigatório e confirmação dos dois horários. `app/colaboradores/services/calendario.py:462-489,1019-1025,1064-1087`; `app/templates/colaboradores/partials/_calendario_grade.html:142`.
- O JS atual já intercepta formulários POST do Espelho, envia `X-Resolver`, trava os controles, mostra feedback e relê a gaveta. Não precisa outro JS. `app/templates/chamados/partials/_js_resolver_gaveta.html:107-113,165-197,217-255,269-272`. A lista e os contadores são atualizados em `_js_resolver.html:551-577`.
- Incluir a nova rota na classificação de atos e emitir aviso pelo mecanismo F4, observando que alterações exclusivas de `is_intervalo` ainda são ignoradas. `app/chamados/services/lista_resolver_lavrada.py:301-325,328-338`; `app/chamados/signals.py:454-457`. A página consulta os avisos e recompõe o universo afetado em `app/chamados/services/resolver_lavrado.py:30-45,122-150`. A gaveta relê diretamente o universo vivo em `app/chamados/views_resolver.py:531-560`.
- DP já abre compositor ancorado em pessoa e dia. O caminho existente está na ficha, condicionado por `resolver_dia_oferecido` e `not na_gaveta`. `app/templates/colaboradores/partials/_calendario_grade.html:161`; `app/templates/core/_copiloto.html:640-658`. O teste atual exige que a gaveta comum não contenha `hxPautasAbrir`. `app/colaboradores/tests/test_calendario_na_gaveta.py:64-74`.
- LEIS-UI exige mesma função para oferta e ato, ausência de botão quando o ato não cabe, ajuda derivada do juiz, bloqueio e feedback durante ação lenta, confirmação da casa e preservação da aparência. `app/docs/LEIS-UI.md:23-29,39-66,77-93,203-227`.
- Estimativa da interface e atualização: 49–77 linhas P e 35–50 T [nao verificado].

**K — obras concorrentes e rito**

- HEAD declarado da cópia é `79116a7610`, c67. O280 fatias 3 e 4 no ar, 5 aprovada, 6 reprovada e aguarda Ronald, 7 depende da 6. A troca do motor ainda não ocorreu. `app/docs/HANDOFF-SESSAO.md:6,23`; `app/docs/BACKLOG.md:1785`; `app/docs/RELATO.md:31905`.
- SDF-CADASTRO construída sobre as fatias 5–7, com voltas esgotadas e erro para intermitente. Aguarda nova volta. A folha atual não lê a marca. `app/docs/RELATO.md:6,31867,31880,31912`; `app/docs/BACKLOG.md:2980`.
- Central peça 1 e Vincular gaveta compõem c68, ainda em prova. O registro confirma ausência de arquivos comuns entre essas duas peças, não entre elas e a obra proposta. Central tem verificação verde com prova pendente. Vincular já tem passo 1 e acerto do aplicativo no ar. `app/docs/RELATO.md:31836,31850,31908,31913`; `app/docs/BACKLOG.md:3034,3122`. Inventário exato dos arquivos dos candidatos c68 [nao verificado].
- RESOLVER-F1 consta como EM VOO, com código já no ar aguardando smoke segundo os registros. A nova fatia deve usar seus juízes e portas. Dependência de juiz/célula/entrada de juiz em obra exige virar fatia da dona. `app/docs/BACKLOG.md:2599`; `app/docs/RELATO.md:1924,1953`; `CLAUDE.md:270-281`.
- Raia paralela exige ausência de arquivo comum. Comboio certifica uma árvore, separa conflito e não espera mais de 30 min. `.claude/skills/raias-e-pouso/SKILL.md:36-55`.
- Mão única por tocar ponto e fechamento. RED, censo, mutantes, verificação, suíte inteira verde e opus final nessa ordem. Prova de frota sem clique, POUSO-REGRAVA se conta mudar. `CLAUDE.md:163-177`; `.claude/skills/cura-e-selos/SKILL.md:13-19,31-57`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-35`.

## 31/12 15:24 · sessao b03aba572899 · - · - · origem=Ronald (tmux)

**D — guardas em ordem**

1. Obter as marcas vivas ordenadas pelo dia da jornada com `batidas_do_dia_turno`, selecionar saída e retorno consecutivos, ambos internos. `app/ponto/turnos.py:3571-3599`.
2. Ler a indenização efetivamente lavrada em `linhas_do_periodo`, versão `motor`, campo `horas_intra_indenizada`. `app/ponto/services/dia_pago.py:917-939`, `app/ponto/models.py:433`.
3. Consultar `_intra_minima` pela mesma fábrica `get_motor_cct` e pelo previsto do dia. A regra inclui cadastro, piso, eventual perfil e duração bruta quando falta previsto. Aplicar a constante existente `TOLERANCIA_INTRA_MIN`. Não duplicar o mínimo no serviço. `app/ponto/motor_calculo_v2.py:69,948-978,1461-1510,2166-2192`, `app/core/regua_cct.py:511-555`, `app/ponto/services/fechamento.py:977-1005`.
4. Aplicar o teto de 120 minutos do aval fornecido [nao verificado]. O teto geral do pareador é de três horas. `app/ponto/turnos.py:389`.
5. Resolver a competência com `competencia_do_fato`, inclusive na virada. `app/ponto/services/fechamento.py:2015-2022`.
6. Consultar K10 sob trava de Empresa, além das guardas de ato humano. K10 reconhece TXT vigente e pagamento externo. A guarda genérica permite certas intervenções após TXT. `app/folha/services/competencia_paga.py:23-63,94-115`, `app/ponto/services/fechamento.py:2048-2116`.
7. Ensaiar com histórico apurável completo e cópias novas mantendo PKs. Comparar antes/depois dos turnos fora do alvo, incluindo identidade, dias, bordas, abertura e intervalos reconhecidos. `turnos_do_colab` aceita `batidas_exibicao` em memória, e `grade_dia` fornece o juízo dos marcos. `dia_perfeito` isoladamente não testa turno aberto nem garante que o par confirmado seja o intervalo reconhecido. `app/ponto/turnos.py:1993-2016,3283-3374,3412-3421,499-544`, `app/ponto/services/simular_dia.py:5-25`, `app/escala/utils.py:2230-2264`.

**E — relavra**

`recalcular_por_evento(no_atomic_do_ato=True)` usa uma data por competência, com propagação de falha técnica. Porém, a recusa `sem_dia_da_jornada` preserva o DiaPago anterior e pode atualizar o mensal. Isso é comportamento deliberadamente testado. `app/ponto/services/fechamento.py:2323-2386,1511-1515,1573-1586`, `app/ponto/tests/test_dia_causa_c.py:224-250`.

Para este ato, exigir chave em `lavras_completas`, mensal com grade válida, linha DiaPago e célula atualizadas antes do commit. A própria montagem da grade pode falhar e gerar campos `None` sem propagar exceção. `app/ponto/services/fechamento.py:1366-1380,1577-1583`.

O núcleo, cartório e reconciliador dos signals são defensivos. Reusar suas portas diretamente no estado final do par sob as travas, em uma transação administrativa, com recusa propagada. `app/ponto/signals.py:19-33,97-119,245-258`, `app/ponto/nucleo.py:40-65`, `app/ponto/services/cartorio.py:2423-2545`.

`lavrar_efeito_mensal_no_ato` não fornece certificação suficiente, pois retorna `None` mesmo em competência trancada e não exige `lavras_completas`. Seu consumidor é a cerca E4B. `app/ponto/services/fechamento.py:2441-2459`, `app/chamados/services/foto_e4b.py:75-90`.

**H — casos**

- Col468. A L-115 pode fechar a última entrada por posição quando existe uma pausa fechada, uma única marca candidata sem saída nem papel contrário da ata, DNA com ambas as bordas, proximidade adequada e envelope respeitado. Se continuar aberto, o ensaio exigido pelo contrato recusa. Os quatro resultados concretos são [nao verificado]. `app/docs/LEIS.md:158`, `app/ponto/turnos.py:942-1104`.
- Col922. Competência 11 já é inelegível pelo aval fornecido [nao verificado]. Para o ensaio hipotético, o teto ordinário é jornada prevista mais quatro horas. A exceção L-084 pode aplicar envelope de 26 horas quando ambas as pontas divergem do cadastro. A extensão de 24h10 não permite provar isoladamente o resultado ou os dois serviços. `app/ponto/turnos.py:73-89,1492-1515`.

**Estimativa D/E.** 145–175 linhas de produto, sujeita à construção [nao verificado]. Os 140 do contrato ficam apertados devido à validação do ensaio, relavra completa e preservação dos comportamentos anteriores.

**Perguntas de lei.** Confirmar a prioridade entre recusar dia aberto e aceitar a pausa do col468, e entre invalidar automaticamente o par após fato de chão e proteger a competência paga. A L-115 disciplina o fechamento posicional e a L-030/L-113 disciplinam entrada do fato novo, sem responder integralmente a essas duas combinações. `app/docs/LEIS.md:78,158,160`.

## 31/12 15:24 · sessao e4a521921742 · - · - · origem=Ronald (tmux)

RESUMO: verde | 0 divergências | próximo: registrar HAIKU-SEM-DATA-3112-1530 | onde: `.claude/skills/paradas-e-avais/SKILL.md:14`

A retirada da espera por 05/01 está de acordo com a regra vigente de que a cota do Codex serve como informação, sem frear a obra. O corte Ronald tem autoridade sobre a ordem da fila. (`CLAUDE.md:211-217`)

A vez continua condicionada às peças da Central e do Vincular, à vaga disponível e à precedência condicional do passo 2 da Pirâmide. A espera própria da Pirâmide por 05/01 permanece vigente. (`app/docs/CORTES.md:4691,4719`)

**Registros a acompanhar a emenda**

- Fonte dos cortes — `app/docs/CORTES.json:5433-5436`.
- CORTES gerado — `app/docs/CORTES.md:649,4703,4719`.
- LEIS — `app/docs/LEIS.md:893`.
- BACKLOG — `app/docs/BACKLOG.md:3134`.
- PROMPTS — `app/docs/PROMPTS.md:4737`.
- RELATO — registrar a superação da espera, preservando o histórico. (`app/docs/RELATO.md:31650,31657`; `.claude/skills/relato-e-pendentes/SKILL.md:15-17`)

O gerador atualiza o CORTES e a tabela correspondente do RELATO a partir do JSON. (`bin/gerar_cortes.py:116-119`)

Disponibilidade real da vaga, conclusão dos pré-requisitos e existência das referências guardadas — [nao verificado].

**Conferência somente de leitura.** Uma janela de `CLAUDE.md:156-319` excedeu o limite solicitado. Nenhum arquivo foi alterado.

## 31/12 15:20 · sessao a50407903253 · SENHA-ERRADA-MEDE-O-LIMITE · leitura · origem=Code

RESUMO: [nao verificado] | estimativa [nao verificado]/180 e [nao verificado]/250 | proximo: conferir instrumentação e retenção em revisão defensiva | onde: app/api/login_helpers.py:130 (anexo)

O dado fornecido sustenta a necessidade de medição por conta. Uma rede compartilhada apresentou 29 recusas diárias e até dez pessoas distintas. O impacto individual de um limite permanece [nao verificado]. (Anexos x_1 e x_2.)

A fatia 1 está autorizada exclusivamente para medição durante 30 dias. (Anexo x_3.)

**Dossiê incompleto.** A árvore atual não foi conferida. O censo integral dos caminhos de autenticação, as exclusões, a estimativa por arquivo e a concorrência entre obras permanecem [nao verificado].

PERGUNTAS DE LEI: [nao verificado]

## 31/12 15:19 · sessao 1c68a12d93dc · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: seguir a fila sem esperar 05/01 | onde: .claude/skills/paradas-e-avais/SKILL.md:14

- A retirada da espera por cota respeita a regra viva. O corte Ronald vale nos seus limites (CLAUDE.md:214).
- As quatro condições da VEZ e a reserva da vaga do motor permanecem (app/docs/CORTES.md:4691).
- A leitura prévia do item (2.2), o rito, o teto, o Proibido e o Pronto permanecem (app/docs/CORTES.md:4684-4696).
- A P4 continua fechada e o ponto cego permanece destinado ao ESMERIL-V2 (app/docs/CORTES.md:1836,4685,4689).
- O Haiku conserva sua própria espera e precedência condicional (app/docs/CORTES.md:4719).

Observações

1. A cópia ainda contém a data antiga nos três registros. A atualização indicada pela sessão está [nao verificado] (app/docs/CORTES.md:647, app/docs/LEIS.md:899, app/docs/BACKLOG.md:2434).
2. O cumprimento atual das quatro condições e a disponibilidade da vaga estão [nao verificado].

A execução proposta respeita o escopo da emenda fornecida e do aval anterior (app/docs/CORTES.md:4689-4696).

## 31/12 15:17 · sessao 4b90b36668f6 · SDF-CADASTRO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes | onde: app/ponto/management/commands/gerar_celulas.py:132

- **S-1:** marca SDF gravada independentemente de `trabalha`. `app/ponto/management/commands/gerar_celulas.py:132`
- **S-2:** teste renomeado para `test_dna_em_todo_dia_marcado`, exigindo `sdf=True` na folga. `app/escala/tests/test_sdf_cadastro.py:55,66`
- **S-3:** seis resultados preservados em 18 subcasos, com trabalho em 12/12, folga em 13/12 e intermitente em 12/12. `app/ponto/tests/test_v3_intrajornada_julgada.py:52-74`

**Contagem verificada pelo Git**

| Arquivo | Entram | Saem |
|---|---:|---:|
| gerar_celulas.py | 1 | 1 |
| test_sdf_cadastro.py | 2 | 2 |
| test_v3_intrajornada_julgada.py | 23 | 23 |
| **Total** | **26** | **26** |

**Mutantes para o RED-CERTO**

Na linha 132, substituir o trecho literal:

```python
if getattr(te, 'intervalo_pago_na_parcela_sdf', False):
```

1. `if trabalha is True and getattr(te, 'intervalo_pago_na_parcela_sdf', False):` — deve derrubar o teste da folga (`test_sdf_cadastro.py:66`) e o da indenização intermitente (`test_v3_intrajornada_julgada.py:69`). [nao verificado]
2. `if True:` — deve derrubar a igualdade do DNA desmarcado (`test_sdf_cadastro.py:63`).

Diff entregue na cópia, sem commit. Suíte, RED e mutantes [nao verificado], reservados ao Code. Usei o anexo fornecido porque `x_1_laco.md` não estava disponível na cópia. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 15:17 · sessao 511a53a72e11 · - · - · origem=Ronald (tmux)

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: registrar conferencia e fechar dossie da fatia 1 | onde: app/docs/CORTES.md:3776

**Não falta outra palavra do Ronald para a fatia 1.** A resposta literal corresponde à autorização pedida no aviso, inclusive quanto aos 30 dias e ao teto de 180/250/1. x_1_aval.txt:1 e x_2_o_aviso_respondido.txt:1 (raspados).

A fatia 2 continua dependendo de novo aval. CLAUDE.md:31–32.

O rito proposto é compatível com a mão única exigida pela migration. CLAUDE.md:175–178; .claude/skills/codex-e-agentes/SKILL.md:24–33.

**Observações para a sessão:**

1. A entrada pelo código ou alias já existe na cópia. O censo precisa incluir também o `/admin/`. app/core/signals.py:101–125; app/docs/CORTES.md:3935.
2. Preservar as exclusões do contador, o sigilo e a ausência de novas recusas. x_3_contrato.md:38–48 (raspado).
3. Cumprir o expurgo de 30 dias respeitando a proibição de cron novo pelo construtor Codex. .claude/skills/codex-e-agentes/SKILL.md:42.
4. A suíte inteira deve estar verde antes do opus final. .claude/skills/cura-e-selos/SKILL.md:50–51.
5. A janela obrigatória de autenticação por horário foi retirada em 06/12. bin/deploy.sh:127–130.
6. O pouso efetivo das contas em 30/12 é [nao verificado]. A resolução dos aliases consta no código da cópia. app/core/signals.py:101–125.
7. Os arquivos dos anexos e o registro de 31/12 na árvore estão [nao verificado]. O aval de origem foi localizado em app/docs/CORTES.md:3330,3776.

**Pode seguir com a fatia 1**, registrando a conferência pelo rito vigente. bin/disjuntor.py:3395–3414.

## 31/12 15:17 · sessao b8b7f5b76db2 · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar aval e fechar dossiê da fatia 1 | onde: app/docs/BACKLOG.md:2960

**Não falta outra palavra do Ronald para a fatia 1.** A resposta autoriza exatamente a medição por conta durante 30 dias, no teto de 180/250/1. x_1_aval.txt:1; x_2_o_aviso_respondido.txt:1.

A fatia 2 continua dependente de novo aval. x_2_o_aviso_respondido.txt:1.

A espera das contas está documentalmente satisfeita desde 30/12, às 13:14. app/docs/BACKLOG.md:2959. Produção efetiva [nao verificado].

**Observações:**

1. Registrar a resposta de 31/12, cuja inclusão no CORTES.md está [nao verificado].
2. O censo deve abranger site, APIs e `/admin/`, considerando código e alias da mesma conta. app/core/views.py:58; app/api/views_core.py:204; app/api/views.py:225; app/core/admin.py:144; app/core/signals.py:100.
3. Preservar no brief todas as exclusões, o sigilo, o escritor único e as perguntas da entrada de obra. x_3_contrato.md:38–48; CLAUDE.md:263–283.
4. A suíte inteira da cópia deve estar verde antes do opus final, com APROVA-DIFF correspondente à migration. .claude/skills/cura-e-selos/SKILL.md:50–55; .claude/skills/codex-e-agentes/SKILL.md:28–31.
5. A janela de autenticação por horário foi retirada em 06/12. Conferi-la é compatível com o rito vigente. bin/deploy.sh:127–130.

O merge e o deploy no mesmo ato seguem a L-107. app/docs/LEIS.md:135.

Pode seguir a fatia 1 dentro do aval recebido.

## 31/12 15:17 · sessao 4bfcc4c090b9 · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar aval e fechar dossie | onde: app/docs/BACKLOG.md:2954

A resposta contém exatamente a autorização que faltava. Pode construir, sem outra palavra do Ronald. (x_1_aval.txt:1; app/docs/BACKLOG.md:2954)

O ato administrativo, o recálculo, o Desfazer e o encaixe na RESOLVER-F1 respeitam o corte de origem. (app/docs/CORTES.md:3750; app/docs/BACKLOG.md:2599)

**Observações para o brief**

1. Preservar todas as condições de elegibilidade, inclusive a tolerância de 10 minutos e o ensaio dos dias vizinhos. (app/docs/LEIS.md:80; x_2, fornecido no prompt)
2. A invalidação deve identificar o par confirmado pelo admin. Já existem outras batidas gravadas com `is_intervalo`. (app/ponto/services/veredito_celula.py:619)
3. Usar a competência do fato, consultar K10 sob trava e manter as guardas existentes, inclusive no Desfazer. (app/ponto/services/fechamento.py:2015; app/folha/services/competencia_paga.py:23-63)
4. A suíte inteira da obra deve estar verde antes do opus final. (.claude/skills/cura-e-selos/SKILL.md:51)
5. A prova de dinheiro igual sem clique deve abranger a frota. Se houver alteração de conta no pouso, aplica-se POUSO-REGRAVA. (.claude/skills/dinheiro-e-exportacao/SKILL.md:22-35)
6. O aval de 31/12 e os anexos foram fornecidos no prompt, mas não encontrados na cópia. Os números de produção, o estado atual das competências e as provas futuras permanecem [nao verificado].

Nenhuma dessas observações exige novo aval para iniciar a construção. (CLAUDE.md:190-207; .claude/skills/paradas-e-avais/SKILL.md:39-45)

## 31/12 15:17 · sessao e8776f73b891 · - · - · origem=Ronald (tmux)

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar aval conferido e fechar dossie | onde: app/docs/BACKLOG.md:2954

**Pode construir.** A frase recebida é exatamente a que o registro da obra exigia. Nenhuma palavra adicional do Ronald é necessária para o escopo aprovado. (x_1_aval.txt:1, raspado; app/docs/BACKLOG.md:2954)

O corte de origem confirma o botão, o Desfazer, o limite de 120 minutos e o encaminhamento ao DP. O campo e o escritor único já existem. (app/docs/CORTES.md:3750; app/ponto/models.py:31; app/ponto/registro_batida.py:337)

**Observações para o brief:**

1. Preservar a exigência de pausa paga, a tolerância de 10 minutos e o ensaio pelo dia da jornada, inclusive à meia-noite. (app/docs/CORTES.md:3750; app/docs/LEIS.md:80; app/ponto/turnos.py:3571)
2. Aplicar o início em 12/2026 pela competência da empresa. Consultar K10 e as guardas existentes também no Desfazer, sob trava. (app/ponto/services/fechamento.py:2015; app/folha/services/competencia_paga.py:23-63)
3. A invalidação posterior do par deve respeitar a competência entregue. Conflito segue ao DP. A batida de chão continua entrando normalmente. (CLAUDE.md:190-193; app/docs/LEIS.md:78)
4. Preservar o juiz do turno e o motor. Nos dias terminados em entrada, deixar a última marca sob a autoridade existente. (app/docs/CORTES.md:3750-3754; app/docs/LEIS.md:158)
5. Estourado o teto, reduzir ao que cabe ou encerrar pela lista ao DP e comunicar Ronald. (CLAUDE.md:277-283)
6. Registrar o recibo do aval conferido. A suíte inteira da cópia precede o opus final, e a árvore que pousa deve ser certificada. (bin/disjuntor.py:3395; .claude/skills/cura-e-selos/SKILL.md:47-52; .claude/skills/raias-e-pouso/SKILL.md:41-45)

**[nao verificado]** Os anexos físicos e o registro do aval de 31/12 não estão disponíveis na cópia. O aval de origem foi localizado em app/docs/CORTES.md:3750.

A medida raspada informa 12 pessoas, 17 dias e 1.040 minutos na competência 12. A estratificação completa e a prova do dinheiro igual ainda estão [nao verificado].

## 31/12 15:14 · sessao fb3e84810551 · UNIFORMES · leitura · origem=Code

RESUMO: cabe | estimativa de 57/70 linhas de produto e 118/120 de teste | proximo: RED depois das obras anteriores | onde: app/colaboradores/views_uniformes.py:43

O aval foi lido pelo texto fornecido. O arquivo `x_1_aval.txt` não está presente na cópia, e ela não contém `.git`. O hash e os números de produção são [nao verificado].

## A. Os motivos

- A lista do celular nasce em `MOTIVOS_PROPRIOS`, que exclui deliberadamente `primeira_entrega`. `meus()` entrega essa lista ao template, que monta os botões. `app/colaboradores/services/uniformes.py:34`, `app/colaboradores/views_uniformes.py:224`, `app/templates/colaboradores/uniformes/meus.html:50`.
- O POST chama `u.pedir(..., proprio=True)`. A porta valida o motivo contra `MOTIVOS_PROPRIOS` e depois contra as opções do modelo, gravando pedido e autor. `app/colaboradores/views_uniformes.py:214`, `app/colaboradores/services/uniformes.py:74-104`.
- Basta acrescentar `('primeira_entrega', 'Ainda não recebi')` no início da lista própria. O valor aceito já existe no modelo, dispensando migration. `app/colaboradores/services/uniformes.py:34`, `app/colaboradores/models.py:1182-1189`.
- Hoje, Meus pedidos usa diretamente `get_motivo_display`. Para primeira entrega, mostrar **Ainda não recebi** em Pedido e Separado. Em Entregue, mostrar somente a situação. Em Recusado, preservar a situação e o motivo visível da recusa. `app/templates/colaboradores/uniformes/meus.html:60-62`.
- Central e Histórico usam `get_motivo_display`, assim como PDF e gaveta. Os quatro já mostram **Primeira entrega** para esse valor. `app/templates/colaboradores/uniformes/lista.html:22`, `app/colaboradores/views_uniformes.py:65`, `app/templates/colaboradores/uniformes/_gaveta.html:3`.
- Os contadores encontrados contam pedidos por estado, independentemente do motivo. Uma contagem específica de primeiras entregas como trocas é [nao verificado]. `app/colaboradores/services/uniformes.py:251-257`, `app/colaboradores/views_uniformes.py:70-74`.
- Os sete motivos inadequados entre nove pedidos são o relato fornecido. Quantos eram efetivamente primeiras entregas é [nao verificado].

## B. Uma pessoa, um bloco

- `ler_pedidos` carrega colaborador, peça, posto, município e passos com seus autores, além dos feriados em lote. O universo aberto contém Pedido e Separado. `app/colaboradores/services/uniformes.py:32`, `:226-245`.
- A ordem atual é posto Exigente primeiro, data de criação crescente e PK crescente como desempate. O Histórico usa a data do último passo em ordem decrescente. `app/colaboradores/services/uniformes.py:247-248`.
- **Ponto de agrupamento:** depois de `cf.aplicar` e do retorno antecipado do PDF, antes de renderizar. Uma passagem pelas linhas ordenadas, com dicionário pela chave `(colaborador_id, posto_id)`, reúne as peças na ordem da primeira ocorrência. `app/colaboradores/views_uniformes.py:43-67`, `:91-102`.
- Preservar `linhas` como lista plana. Entregar adicionalmente os blocos ao template, com nome e posto na primeira linha e `rowspan` correspondente às peças visíveis. O nome abre o primeiro pedido e cada peça, seu próprio pedido. `app/templates/colaboradores/uniformes/lista.html:18-32`.
- Filtrar antes de agrupar garante que uma camisa escondida pelo filtro não deixe a calça sem identificação. Os contadores continuam usando `len(linhas)` e `len(universo)`. `app/core/filtro.py:171-226`, `app/colaboradores/views_uniformes.py:86-90`.
- O servidor já entrega todos os abertos. A paginação Django de 50 existe somente no Histórico. `app/colaboradores/views_uniformes.py:91`.
- A tabela comum pagina automaticamente `.hx-table` dentro de `.hx-table-wrapper`. O tamanho padrão é 50 e a unidade é cada `tr`, que é ocultado pelo índice. `app/static/js/hasner-table.js:287-305`, `:360-365`.
- A busca local usa `#hx-search`, texto da linha e `data-filtered`. A ordenação movimenta linhas individualmente por `th[data-col]`. `app/static/js/hasner-table.js:201-243`. Esses controles não estão definidos na tabela de Uniformes. `app/templates/colaboradores/uniformes/lista.html:15-19`.
- Com `rowspan`, a paginação atual pode esconder a linha que contém o nome e deixar outra peça visível. Vários `tbody` também seriam inadequados, pois a paginação seleciona somente o primeiro. `app/static/js/hasner-table.js:288-305`.
- Não existe opção explícita de desativar a paginação. Acrescentar uma condição para `data-no-pagination` no inicializador e usar o atributo somente nos abertos é suficiente. `app/static/js/hasner-table.js:360-365`.
- **Divergência com a premissa da troca de uma linha por HTMX:** o servidor grava somente o pedido acionado, mas devolve `HX-Redirect`, que recarrega a página inteira e reabre a gaveta. `app/colaboradores/services/uniformes.py:142-168`, `app/colaboradores/views_uniformes.py:117-139`, `app/core/respostas.py:179-192`.
- Reagrupar na recarga resolve o bloco. Separar conserva a peça no universo aberto, Entregar a remove. Sob filtro Pedidos, a peça separada deve desaparecer da seleção. Hoje o redirecionamento descarta esse filtro, ponto a considerar no acerto. `app/colaboradores/services/uniformes.py:32`, `:178-186`, `app/colaboradores/views_uniformes.py:117-120`.

## C. Quem pediu

- A condição exata é `passo.autor_id == colaborador.usuario_id`, aplicada ao passo original `pedido`. A conta de gestão usa nome completo ou username. `app/colaboradores/services/uniformes.py:220-224`, `:243-245`.
- Acrescentar esse indicador à leitura já carregada permite exibir **A própria pessoa** somente nos abertos, sem consulta adicional. `app/colaboradores/services/uniformes.py:228-245`.
- A coluna sai de `p.pedido_por` na lista e no Histórico. O PDF usa o mesmo atributo. A gaveta usa `passo.nome_autor` para cada passo. `app/templates/colaboradores/uniformes/lista.html:23`, `app/colaboradores/views_uniformes.py:65`, `app/templates/colaboradores/uniformes/_gaveta.html:10`.
- Conservar esses nomes nos três últimos atende ao corte anterior que substituiu CPF por nome. `app/docs/CORTES.md:4538`.

## D. O botão

- Vence o seletor `button[type="submit"]`, com padding `6px 14px` e letra `12.5px`. Sua especificidade supera `.hx-btn-sm`, que define `3px 8px` e `11px`. `app/static/css/hasner-ponto.css:377-405`.
- A classe correta já é `.hx-btn-sm`. Acrescentar um seletor restrito a `#uniformes-lista` à declaração existente resolve a precedência com a mesma medida da casa, preservando o formulário de envio. `app/static/css/hasner-ponto.css:405`, `app/templates/colaboradores/uniformes/lista.html:28`.
- O indicador atual é um `div` separado, que ocupa uma linha adicional. O HTMX controla sua opacidade. `app/templates/colaboradores/uniformes/lista.html:27-29`, `app/static/js/htmx-1.9.10.min.js:1`.
- Usar alinhamento flexível e feedback no espaço reservado, com `hx-disabled-elt`, `hx-indicator` e o par de rótulos da casa. `app/static/css/hasner-ponto.css:537-539`, `app/docs/LEIS-UI.md:56-59`.

## E. PDF na faixa

- Acrescentar uma opção `fu.pdf_ativos_url`, ausente por padrão, e incluir `_btn_pdf.html` na faixa quando ela existir, alinhado à direita. `app/templates/core/_filtro_ativos.html:9-29`, `app/templates/core/_btn_pdf.html:44`.
- Usar opção própria dessa faixa porque `fu.pdf_url` já é consumido pelos campos do filtro. `app/templates/core/_filtro_campos.html:148-153`.
- O filtro recalcula a URL do PDF a partir dos campos selecionados. A resposta HTMX atualiza `#fu-ativos` por OOB. Assim o PDF novo acompanha a seleção. `app/colaboradores/views_uniformes.py:68-102`, `app/templates/colaboradores/uniformes/lista.html:7`.
- O PDF recebe todas as linhas filtradas antes da paginação, inclusive no Histórico. `app/colaboradores/views_uniformes.py:60-67`.

Consumidores da faixa comum:

| Tela | Referência |
|---|---|
| Uniformes e Histórico | `app/templates/colaboradores/uniformes/lista.html:10` |
| Tipos de escala | `app/templates/escala/tipos_lista.html:54`, `_tipos_resultado.html:67` |
| Célula do holerite | `app/templates/holerite/_drawer_celula.html:49`, `_celula_parcial.html:10` |
| Retrato da folha | `app/templates/folha/retrato_folha.html:50`, `_retrato_parcial.html:10` |
| Gestão da folha | `app/templates/folha/gestao.html:28`, `_gestao_parcial.html:6` |
| Contas e setores | `app/templates/core/config/contas_setores.html:61`, `_contas_setores_contas.html:38` |

## F. Voltar

- Vincular e Central perguntam `tem_contexto_volta` antes de renderizar `{% voltar %}`. `app/templates/colaboradores/vincular.html:25-27`, `app/templates/chamados/painel_gestao.html:11-12`.
- O componente lê `contexto_volta` ou os parâmetros legados e resolve o destino pela função comum. `app/core/templatetags/nav_extras.py:42-51`, `app/core/respostas.py:38-48`.
- A lista de Uniformes hoje não tem Voltar. Meus pedidos tem retorno próprio ao dashboard. O Histórico tem o atalho Abertos. `app/templates/colaboradores/uniformes/lista.html:4-6`, `meus.html:27`, `app/colaboradores/views_uniformes.py:76-85`.
- A linha da pílula a alterar é `app/colaboradores/services/uniformes.py:257`. Acrescentar a origem do Painel, cujo endereço é `/`. `app/core/urls.py:21`, `app/colaboradores/views.py:2893-2901`.
- Propagar a origem por filtros, pílulas, gavetas e redirecionamentos. O modelo existente está em `app/colaboradores/views.py:121-138`.
- Dois cuidados: `contexto_volta` lê POST pelo corpo, enquanto Uniformes passa extras pela URL, e o atual `{% if extra %}` liga `app=1` sempre que houver qualquer extra. Ambos precisam ser considerados. `app/core/respostas.py:38-48`, `app/templates/colaboradores/uniformes/lista.html:8`.
- O próprio menu ainda está guardado na cópia, conforme teste explícito. Sua disponibilidade em produção é [nao verificado]. `app/colaboradores/tests/test_uniformes.py:350`.

## G. Testes [nao verificado]

Os dois testes autorizados pelo aval que precisam mudar: [nao verificado]

- `test_primeira_entrega_tamanho_e_inativo`, **linha 97**, exige ausência de pedido após submeter primeira entrega. Conservar as recusas por tamanho e situação inválidos. `app/colaboradores/tests/test_uniformes_pessoa.py:94-102`.
- `test_nome_do_autor_na_central`, **linha 66**, exige o nome na célula de autor. Alterar a expectativa para os abertos, conservando as verificações da gaveta e PDF. `app/colaboradores/tests/test_uniformes_pessoa.py:52-73`.

Outras dependências:

- Manter `context['linhas']` plano evita quebrar `app/colaboradores/tests/test_uniformes.py:244`, `:274-275`, `:331`.
- Se o feedback entrar dentro do botão, a busca por `textContent` do smoke móvel terá de acompanhar a mudança. `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:20-23`.
- O smoke central exige botão travado e indicador dentro do formulário, além de provar o PDF filtrado. `app/colaboradores/tests/test_smoke_uniformes.py:69`, `:165-169`.

Testes de consultas: [nao verificado]

- Igualdade de consultas para 1 e 500 pedidos e ordem Exigente. `app/colaboradores/tests/test_uniformes.py:253-268`.
- Painel sem direito não consulta Uniformes. `app/colaboradores/tests/test_uniformes.py:316-318`.
- `/api/me/` faz uma consulta COUNT para o número do celular. `app/colaboradores/tests/test_uniformes_pessoa.py:210-225`.
- Aplicador de filtros com zero consultas. `app/core/tests/test_contract_filtro_universal.py:148`.
- Acrescentar prova de consultas constantes da própria view agrupada. Execução dos testes nesta leitura [nao verificado]. [nao verificado]

## H. Quatro contra-exemplos

1. Pessoa pede três peças pela primeira vez. As três gravam `primeira_entrega`, aparecem num bloco e contam três pedidos. `app/colaboradores/models.py:1183`, `app/colaboradores/views_uniformes.py:89`.
2. Pessoa mudou de posto entre dois pedidos. Deve ter dois blocos, pois o posto é o registrado em cada pedido. `app/colaboradores/services/uniformes.py:84-87`, `:102-103`.
3. Pedido mais antigo fica fora do filtro, ou o bloco cruza a posição 50. O primeiro pedido visível leva o nome e nenhuma peça fica órfã. `app/core/filtro.py:190-226`, `app/static/js/hasner-table.js:297-305`.
4. Conta da central com nome igual ao colaborador pediu uma peça. Continua mostrando o nome da conta. Somente a igualdade dos IDs identifica pedido próprio. `app/colaboradores/services/uniformes.py:220-223`.

## I. Teto estimado

| Arquivo de produto | Linhas |
|---|---:|
| `app/colaboradores/services/uniformes.py:34` | 4 |
| `app/colaboradores/views_uniformes.py:43` | 21 |
| `app/templates/colaboradores/uniformes/lista.html:18` | 19 |
| `app/templates/colaboradores/uniformes/meus.html:60` | 3 |
| `app/templates/core/_filtro_ativos.html:29` | 4 |
| `app/static/js/hasner-table.js:363` | 1 |
| `app/static/css/hasner-ponto.css:405` | 5 |
| **Total estimado** | **57/70** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| `app/colaboradores/tests/test_uniformes_pessoa.py:52` | 14 |
| `app/colaboradores/tests/test_uniformes.py:253` | 32 |
| `app/colaboradores/tests/test_smoke_uniformes.py:107` | 32 |
| `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:49` | 30 |
| `app/core/tests/test_contract_filtro_universal.py:376` | 10 |
| **Total estimado** | **118/120** |

Cabe com margem de 13 linhas de produto e apenas duas de teste. A contagem do diff efetivo é [nao verificado]. [nao verificado]

## J. Obras em voo e rito

- **VINCULAR-UI:** toca `hasner-ponto.css` na peça 1. A gaveta está destinada ao c68. `app/docs/CORTES.md:4647`, `app/docs/BACKLOG.md:3034`.
- **CENTRAL-DE-ACAO-LISTA-F5:** sua peça 2 muda o componente de campos do filtro e a barra. Aguarda a peça 1. `app/docs/CORTES.md:4594-4600`, `app/docs/RELATO.md:31764`.
- **PILULA-UMA-MEDIDA:** as duas fatias constam como já publicadas, com medidas comuns que este acerto deve respeitar. `app/docs/BACKLOG.md:3125`, `app/docs/LEIS-UI.md:203-227`.
- O cruzamento dos diffs das obras em voo é [nao verificado].
- **Mão dupla.** Executei o classificador sobre os doze caminhos estimados, com resultado `mao dupla`. O rito decorre de `bin/mao_unica.py:254-293` e `CLAUDE.md:162-164`.
- A mudança do JavaScript exige smoke nas duas cascas e a conferência do JS próprio. `.claude/skills/front-ui/SKILL.md:14-17`.
- O aval novo emenda expressamente a restrição anterior de primeira entrega exclusivamente pela Central. As leis L5, L6 e L9 permitem o desenho descrito. `app/docs/CORTES.md:4348`, `app/docs/LEIS-UI.md:56-75`, `:95-115`.

PERGUNTAS DE LEI: 0

## 31/12 15:12 · sessao 4f6800cb999e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED-CERTO, hashes e navegador | onde: app/chamados/tests/test_central_filtro.py:39

Construção entregue na cópia, sem commit. Sintaxe Python conferida por AST e `git diff --check HEAD` limpo. Suíte, navegador e mutantes [nao verificado]. [nao verificado]

## Entrega

| Item | Implementação |
|---|---|
| F-1 | Filtro compartilhado com `fu.uma_linha` opcional. `app/templates/core/_filtro_campos.html:26` |
| F-2 | Contexto da Central com os oito campos e IDs originais. `app/chamados/views.py:875` |
| F-3 | Busca independente de formulário e urgências sem emoji. `app/templates/core/_filtro_busca.html:7` |
| F-4 | Etiquetas e botões dentro do quadro. `app/templates/chamados/partials/_acoes_filtro.html:1` |
| F-5 | Altura medida antes de compensar a rolagem. `app/templates/chamados/painel_gestao.html:421` |
| F-6 | Singular e plural centralizados. `app/templates/chamados/painel_gestao.html:206` |
| F-7 | Situacional, com dica preservada. `app/colaboradores/views.py:138`, `app/templates/core/manual.html:108` |
| F-8 | Comunicados com `icon-message`. `app/templates/core/_icone_barra.html:8` |
| F-9 | Contrato renderizado, medidas da casa e retrato atualizado. `app/chamados/tests/test_contract_filtros_painel.py:24` |
| F-10 | Oito recortes, endereços, hashes e provas de navegador escritos. `app/chamados/tests/test_central_filtro.py:39` |
| F-11 | Equipe com duas linhas fixas e seis números visíveis. `app/templates/chamados/painel_gestao.html:133` |

**Decisão de implementação:** `_filtro_praca.html` já existia na base, com consumidores próprios. A extração foi feita em `_filtro_campo_praca.html`, preservando o arquivo existente. `app/templates/core/_filtro_campos.html:32`

## Teto

| Categoria | Linhas que entram | Transferências literais | Contagem final |
|---|---:|---:|---:|
| Produto | 170 | 96 | **74/124** |
| Testes | 188 | 0 | **188/188** | [nao verificado]

Contagem pelo `git diff --numstat HEAD`, complementada pelo numstat dos seis arquivos novos.

## Afirmações dos testes emendados [nao verificado]

| Teste | Antes | Depois | [nao verificado]
|---|---|---|
| Contrato 01 | Existência de `hx-include` | Quatro disparadores renderizados com os oito IDs |
| Contrato 02 | ID existente na fonte | ID presente exatamente uma vez na página |
| Contrato 03 | Placar lê recorte efetivo | Mesma afirmação sobre o JavaScript servido |
| Contrato 04 | Partial Detalhada publica filtros | Respostas reais dos dois modos publicam filtros |
| Contrato 05 | Campo encontrado tem autocomplete desligado | Os oito campos existem e têm autocomplete desligado |

Referência dos cinco testes: `app/chamados/tests/test_contract_filtros_painel.py:28`.

- **Modelo da casa:** padding vertical de 5 px e lateral de 8/10 px passa para altura de 30 px, padding de 4/8 px e pertencimento ao quadro universal. `app/core/tests/test_modelo_da_casa.py:73`
- **Retrato O122 bruto:** `6920/6987` → `6734/6801`. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:242`
- **Retrato O122 sem espaços:** `6720/6888` → `6534/6702`. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:257`

## Nove defeitos para plantar

Mutantes especificados para execução pela sessão. Resultado de cada mutante [nao verificado].

| Nº | Trecho e troca literal | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `_filtro_campos.html:26`, `if fu.uma_linha` → `if fu.uma_linha or not fu.uma_linha` | `test_bytes_dos_consumidores` |
| 2 | `_filtro_campos.html:32`, inverter os includes de Empresa e Praça | `test_linha_tab_foco_e_equipe` |
| 3 | `chamados/views.py:881`, `'nome_praca': 'praca_id'` → `'nome_praca': 'praca'` | `test_recortes_e_enderecos` |
| 4 | `chamados/views.py:882`, retirar `,#f-modo` | `test_01_todo_hx_include_carrega_o_conjunto_completo` |
| 5 | `painel_gestao.html:148`, `hx-target="#lista-chamados"` → `hx-target="#fu-campos"` | `test_linha_tab_foco_e_equipe` |
| 6 | `painel_gestao.html:261`, `p.set(k, fe.dataset[k])` → `p.set(k, k === 'empresa_id' ? document.getElementById('f-empresa').value : fe.dataset[k])` | `test_linha_tab_foco_e_equipe` |
| 7 | `painel_gestao.html:208`, `Number(n) === 1 ? 'pessoa' : 'pessoas'` → `'pessoas'` | `test_linha_tab_foco_e_equipe` |
| 8 | `_icone_barra.html:8`, `href="#icon-message"` → `href="#icon-bell"` | `test_linha_tab_foco_e_equipe` |
| 9 | `painel_gestao.html:135`, `line-height:1.15` → `line-height:1.5` | `test_linha_tab_foco_e_equipe` |

## Pendência de certificação

Os dez hashes foram obtidos do molde da base com contextos representativos dos produtores. A comparação isolada produziu bytes iguais antes e depois. A confirmação pelo Django e pelos contextos efetivamente produzidos pelas oito telas está [nao verificado]. `app/chamados/tests/test_central_filtro.py:16`

**LEI-AKITA:** origem=app/templates/core/_filtro_campos.html, testemunha=montar_contexto_painel, RED=app/chamados/tests/test_central_filtro.py, quem-mais-le=oito consumidores do filtro, Painel Operacional, Vincular e Painel Situacional, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 31/12 15:11 · sessao 6e468a9f564c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: validar Página 2 na sessão | onde: app/chamados/tests/test_smoke_central_limpa.py:124

**A-1** ([linha 124](chamados/tests/test_smoke_central_limpa.py:124))

```javascript
async function ativar(el, segundaLinha = false, alvo = el.closest('.hx-resumo-chamado') || el) { let topo; await esperar('Tela assentada', () => !um('.htmx-settling'));
```

**A-2** ([linha 297](chamados/tests/test_smoke_central_limpa.py:297))

```javascript
await fetch('/hora/?central_pagina=1'); await atualizarListaCentral(); confere(pessoa(f.id) && n(msg)===26, 'Pessoa fica na página original');
```

Diff verificado: 2 inserções, 2 remoções, somente no arquivo autorizado. `git diff --check HEAD` limpo.

**Mutante proposto:** retirar a espera `Tela assentada` da linha 124.

Anexo consultado pelo texto fornecido. RED e resultado do navegador [nao verificado].

## 31/12 15:10 · sessao 7a83e5d38b33 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO | onde: app/ponto/calculador/intrajornada.py:35

**Cura entregue**

- **I-1:** piso zero implica intervalo devido zero. `app/ponto/calculador/intrajornada.py:35`.
- **I-2:** B01 cobre ambas as escalas com cadastro de 60 minutos, preservando os quatro casos existentes. `app/ponto/tests/test_v3_intrajornada_julgada.py:55-57`.

**Teto conferido — `git diff --numstat HEAD`**

| Arquivo | Entram | Saem |
|---|---:|---:|
| `intrajornada.py:35` | 1 | 1 |
| `test_v3_intrajornada_julgada.py:55-57` | 3 | 3 |

Saldo líquido zero.

**Mutantes propostos para a linha 35**

Trecho vigente: `if trabalho and piso else 0`.

1. Trocar por `if trabalho else 0`. B01 deve falhar nas duas escalas.
2. Trocar por `if trabalho and (piso or not c.vinculo.tipo_escala.intervalo_indenizavel) else 0`. B01 deve falhar na escala não marcada.

Ambos detectáveis pela asserção em `app/ponto/tests/test_v3_intrajornada_julgada.py:57`. Execução dos mutantes e RED [nao verificado], conforme reservado ao Code.

Utilizado o x_1 fornecido no brief. Arquivo local ausente. Suíte não executada, conforme solicitado. Diff sem commit. [nao verificado]

## 31/12 15:10 · sessao e5df3183b007 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: cabe | estimativa 70/70 linhas de produto e 130/130 de teste [nao verificado] | proximo: abrir o RED sobre a peça 2 publicada | onde: app/chamados/services/painel.py:113

A leitura foi feita sobre a cópia indicada. Os dois anexos foram lidos pelo texto fornecido. Seus arquivos e a confirmação independente do HEAD estão [nao verificado].

## A. Censo do recorte

| Leitor | Mudança necessária |
|---|---|
| Entrada da Central | `painel_gestao` recebe `supervisor_id` e repassa ao contexto. `app/chamados/views.py:855` |
| Consulta comum | `montar_qs_filtrado` aplica o recorte pelo posto da ficha do colaborador. `app/chamados/services/painel.py:113` |
| Universo vivo | `qs_vivos` aceita e repassa o novo filtro. `app/chamados/services/painel.py:135` |
| Fila | `qs_na_fila` repassa o filtro ao universo vivo. `app/chamados/services/painel.py:158` |
| Lista por pessoa | `_ctx_resumo` recebe os chamados já recortados e publica `f_supervisor`. `app/chamados/services/painel.py:469,540` |
| Detalhada | `montar_contexto_painel` recorta antes da ordenação e paginação, e publica `f_supervisor`. `app/chamados/services/painel.py:200,361,456` |
| Contadores de estados | Herdam o queryset comum. `app/chamados/services/painel.py:218` |
| Pílulas | A partição recebe o queryset recortado. `app/chamados/services/painel.py:236` |
| Mensagens | A contagem de pessoas não lidas herda a partição recortada. `app/chamados/services/painel.py:237` |
| Equipe, resoluções humanas e automáticas | Herdam o queryset comum, pelas janelas de resolução. `app/chamados/services/painel.py:261,270,293` |
| Equipe, validações | `_valid_base` precisa receber expressamente o mesmo recorte através de `disputa__colaborador`. Hoje tem filtro próprio de empresa e praça. `app/chamados/services/painel.py:278–283` |
| Placar vivo, navegador | `atualizarPlacar` acrescenta `supervisor_id` aos campos lidos de `#filtros-efetivos`. `app/templates/chamados/painel_gestao.html:344,352` |
| Placar vivo, servidor | `placar_json` acrescenta o supervisor à tupla `filtros` e à chamada de contexto. `app/chamados/views.py:969,1015` |
| Marca de mudança, ETag | O supervisor entra na tupla que já alimenta o hash. Convém incluir também os postos efetivos, para distinguir redistribuição de postos no mesmo intervalo de tempo. `app/chamados/services/painel.py:79,91` |
| Gravado, página inteira | Acrescentar `f_supervisor` ao `not any(...)` que autoriza ler o gravado de Equipe. `app/chamados/services/painel.py:246` |
| Gravado, placar | A nova posição em `filtros` faz `_sem_filtro` ficar falso quando houver supervisor escolhido. `app/chamados/views.py:996` |
| Paginação por pessoa | Acrescentar supervisor aos dois `href` e aos dois `hx-get`, com valor codificado para URL. `app/templates/chamados/partials/_lista_resumo.html:12,17` |
| Paginação Detalhada | Mesma alteração. `app/templates/chamados/partials/_paginacao_chamados.html:6,11` |
| Recorte efetivo | Acrescentar `data-supervisor_id` e `supervisor_id` em `data-volta-filtros-pagina`, nos dois modos. `app/templates/chamados/partials/_lista_resumo.html:2,4` e `app/templates/chamados/partials/_lista_chamados.html:2,4` |
| Volta de contexto | Já mistura os parâmetros publicados pela lista. Receberá o novo campo automaticamente. `app/templates/core/_posicao_volta.html:65–66` |
| Memória de Mensagens | `chaveLista` ganha supervisor para trocar a memória de pessoas retidas quando muda o recorte. `app/templates/chamados/painel_gestao.html:298–299` |
| Pessoas retidas | A interseção com os grupos já recortados impede que um ID de outro supervisor volte à lista. `app/chamados/services/painel.py:352,505–508` |
| Contador ao abrir o fio | `recorteMensagens` envia `fio_supervisor_id`. `_resp_modal_full` recebe e passa ao contexto `so_mensagens=True`. `app/templates/chamados/painel_gestao.html:301,555` e `app/chamados/views.py:1050–1053` |
| Cobrar TODOS, navegador | `cobrarMassa` acrescenta `supervisor_id` ao corpo comum da prévia e do envio. `app/templates/chamados/painel_gestao.html:62,67,79` |
| Cobrar TODOS, servidor | `cobrar_massa` acrescenta o sexto valor aos filtros da Central. A prévia assina esse recorte e o envio reaplica a consulta. `app/chamados/views_cobrar.py:163,167,174,235–236` |
| Arquivar em lote | `arquivar_lote` recebe o supervisor no POST e repassa à consulta comum. `app/chamados/views_arquivar.py:135–142` |
| Busca, pedidos da lista | O `hx-include` canônico ganha `#f-supervisor`. `filtrosDaTela` já lê esse atributo da Busca. `app/templates/chamados/painel_gestao.html:151,454–460` |
| Troca Detalhada/Resumo, etiqueta e Limpar | Herdam `filtrosDaTela` ou `pedirLista`. `app/templates/chamados/painel_gestao.html:438,703,709` |

**O gravado do sistema inteiro** nasce em `lavrar_badge_navbar`, que chama o contexto sem filtros e grava `PlacarNavbar.payload_placar`. A peça 3 só restringe seus dois leitores na Central. `app/core/management/commands/lavrar_badge_navbar.py:40–42,93`.

O Raio-X continua com sua conta de aceite por empresa, conforme a exclusão do aval. `app/chamados/services/painel.py:316` e `app/chamados/services/verbos.py:287`.

## B. A conta única

Proposta de `recorte_supervisor(valor)` em `app/colaboradores/services/estrutura.py`, junto de `donos_dos_postos` e `recorte_gestao_campo`. `app/colaboradores/services/estrutura.py:242,441`.

| Valor recebido | Resultado da função |
|---|---|
| Vazio | Sem restrição, zero consultas. |
| ID válido | Conjunto dos postos cujo dono efetivo tem aquele ID. |
| `sem` | Conjunto dos postos ativos com dono, usado como exclusão. |
| ID desconhecido, sem postos ou torto | Conjunto vazio, usado como inclusão. |

A fonte para os conjuntos é `donos_dos_postos`, que já exige posto ativo, vínculo ativo, exclui dono desligado e resolve vínculos concorrentes pelo maior PK. `app/colaboradores/services/estrutura.py:242–257`.

**Custo estimado:** uma consulta para obter o mapa de donos, passando os IDs candidatos como subconsulta, à maneira do leitor móvel existente. Zero consultas para valor ausente ou sintaticamente inválido. `app/colaboradores/services/estrutura.py:248,446–449`.

A partir do conjunto:

- Supervisor escolhido: `Colaborador.objects.filter(posto_id__in=postos)`.
- Sem supervisor: `Colaborador.objects.exclude(posto_id__in=postos_com_dono)`. Inclui posto nulo, posto sem dono e posto inativo, pois nenhum deles aparece entre as chaves do mapa. `app/colaboradores/models.py:324` e `app/colaboradores/services/estrutura.py:242–257`.
- Usar os IDs desses colaboradores como subconsulta para chamados e validações. Materializar o recorte uma vez por requisição, inclusive quando o placar precisa do ETag. `app/chamados/services/painel.py:200,278–283` e `app/chamados/views.py:976`.

**A armadilha da praça:** `if f_praca.isdigit()` ignora o valor torto e deixa a consulta sem esse filtro, tanto nos chamados quanto nas validações. O supervisor precisa distinguir ausência de valor inválido. `app/chamados/services/painel.py:129–130,282–283`.

Preservar o valor inválido na tela, nos pedidos e nas URLs para que uma troca de página ou de pílula continue devolvendo zero pessoas. `app/templates/chamados/partials/_lista_resumo.html:2,12,17`.

## C. As pessoas do campo

`supervisores(postos_e_donos(), com_equipe=False, com_situacao=False)` é a chamada apropriada na abertura da página inteira.

| Leitura | Consultas estimadas |
|---|---:|
| Postos ativos | 1 — `app/core/views_supervisao_campo.py:26–30` |
| Donos dos postos | 1 — `app/core/views_supervisao_campo.py:31` |
| Ligações vivas de Campo e usuário | 1 — `app/core/views_supervisao_campo.py:66` |
| Motivos para receber postos | 1 — `app/colaboradores/services/estrutura.py:458–459` |
| Afastamentos, quando solicitados | 1 — `app/core/views_supervisao_campo.py:76` |
| Férias, quando solicitadas | 1 — `app/core/views_supervisao_campo.py:77` |

Total estimado de **4 consultas sem situação e 6 com situação**, podendo cair em universos vazios. Medição executada [nao verificado].

Dispensar equipe e situação elimina trabalho que o campo não exibe. A função ainda calcula motivos, mesmo com essas opções desligadas. `app/core/views_supervisao_campo.py:44–77`.

A lista deve aproveitar todos os nomes devolvidos por `supervisores`, ordenados por nome. A rota `lista` da gaveta tem permissão própria e exclui destinos com motivo de recusa. `app/core/views_supervisao_campo.py:56–90,111–119`.

**Quem abre a Central recebe os nomes**, inclusive sem direito à Gestão de campo. A função de leitura não recebe usuário nem consulta permissões. A autorização da Central continua em `_is_gestor`. `app/core/views_supervisao_campo.py:56` e `app/chamados/views.py:53,848–852`.

Carregar as opções depois do retorno antecipado HTMX mantém esse custo fora das trocas da lista. `app/chamados/views.py:870–874`.

## D. A tela

- Opção `fu.mostrar_supervisor`, desligada por ausência, na peça de filtro, com uma definição do campo. `app/templates/core/_filtro_campos.html:26,73`.
- Na ordem da peça 2, inserir Supervisor entre Praça e Urgência. Usar `id="f-supervisor"`, `name="supervisor_id"`, `autocomplete="off"` e título pequeno. `app/docs/CORTES.md:4594–4596` e `app/templates/chamados/painel_gestao.html:199`.
- Opções vazia, `sem` e IDs dos colaboradores devolvidos por `supervisores`. Para valor ausente das opções, acrescentar a opção selecionada **Supervisor fora da lista**, com o valor recebido preservado. `app/core/views_supervisao_campo.py:56–90`.
- Pessoa com conta de Campo ativa e zero postos continua aparecendo pelo nome. Escolhê-la devolve lista vazia. `app/core/views_supervisao_campo.py:67–72`.
- A opção desligada deve preservar inclusive os espaços e quebras de linha dos outros usos do componente. `app/docs/CORTES.md:4594`.

**Grade desktop estimada**

| Largura | Gaveta fechada | Gaveta aberta |
|---|---|---|
| 1920 | Cinco campos e ações na mesma linha | Cerca de 1448 px antes das margens, pode quebrar em duas linhas |
| 1366 | Cinco campos, ações podendo quebrar | Cerca de 894 px antes das margens, duas linhas previstas |

O desconto da gaveta é 472 px no painel esquerdo. `app/templates/chamados/painel_gestao.html:272,542,599`. A peça 2 já permite quebra nos espaços menores e mede a altura superior. `app/docs/CORTES.md:4597`. A grade final e suas larguras reais estão [nao verificado], pois a peça 2 ainda está em construção.

## E. Botão Resolver

Em `abrirResolver`, acrescentar `f-supervisor` à lista literal da linha 669. O laço já usa o nome do campo para substituir ou retirar o parâmetro no endereço da Central. `history.replaceState` efetiva a volta na linha 675. `app/templates/chamados/painel_gestao.html:669–675`.

O endereço de destino da Resolver continua sendo montado separadamente, pelas linhas 676–684, sem receber supervisor. `app/templates/chamados/painel_gestao.html:676`.

## F. Testes [nao verificado]

| Arquivo | Afirmação que ganha o supervisor |
|---|---|
| `app/chamados/tests/test_contract_filtros_painel.py:25–27` | Nono ID no canônico, sexto campo no placar. Cobrir a publicação nos dois modos, linha 67. |
| `app/chamados/tests/test_central_rapida.py:72,81` | Novos recortes no gabarito das pílulas e chamada de Mensagens. |
| `app/chamados/tests/test_central_rapida.py:176,185` | Retenção pelo supervisor e `fio_supervisor_id`. |
| `app/chamados/tests/test_central_rapida.py:263` | Acrescentar `f-supervisor` ao conjunto lido por Cobrar TODOS. |
| `app/chamados/tests/test_e5b_cobrar_massa.py:124,140` | Sexto campo `supervisor_id` no corpo esperado, na prévia e confirmação. |
| `app/chamados/tests/test_smoke_central_limpa.py:411,451` | Supervisor no endereço de troca de modo e conjunto permitido do placar. |
| `app/chamados/tests/test_smoke_central_abre_resolver.py:19,62,72–74` | Trocar A por B antes da resposta, verificar B na volta e ausência no destino. |
| `app/core/tests/test_contract_filtro_universal.py:290,350` | Provar ausência do campo nas telas antigas e funcionamento da opção ligada. |
| `app/core/tests/test_modelo_da_casa.py:87` | Prova da Central passa a medir cinco campos na peça. |
| `app/chamados/tests/test_f4_arquivar_lote.py:39` | Lote respeita supervisor e idade, inclusive recorte vazio. |
| `app/chamados/tests/test_selo_cadeia_placar.py:60,90` | ETag de A difere de B e muda quando muda seu conjunto de postos. |
| `app/core/tests/test_selo_placar_lavrado.py:99,135` | Supervisor ligado recomputa e estreita o resultado. |

O `core/filtro.py` não precisa ganhar outro aplicador. O corte da peça 2 adota só a peça visual e mantém a consulta própria da Central. `app/docs/CORTES.md:4594` e `app/core/filtro.py:34–36,68`.

**Teto de consultas a conferir**

- `app/chamados/tests/test_central_rapida.py:101` — 85 na página cheia, 65 no HTMX, além da igualdade entre tamanhos de frota. Previsão de +4 na página sem supervisor e +1 nos leitores com recorte.
- `app/chamados/tests/test_central_rapida.py:186,191` — diferença atual de quatro consultas em Mensagens. Com supervisor, previsão de cinco.
- `app/core/tests/test_selo_performance.py:118,145,153` — tetos de 36 para placar, 54 para Central e 92 para modal.
- `app/chamados/tests/test_selo_cadeia_placar.py:72` — conservar as duas consultas do marcador sem filtro.
- `app/chamados/tests/test_selo_teto_placar.py:46` — teto de 45. Acrescentar medição do caminho filtrado.
- `app/core/tests/test_supervisao_campo.py:428` — precedente para provar consultas constantes por posto e supervisor.

## G. Quatro contraexemplos

1. Pessoa sem posto, outra em posto solto e outra em posto inativo com vínculo antigo. As três entram em `sem`. `app/colaboradores/models.py:324` e `app/colaboradores/services/estrutura.py:248`.
2. Posto com dois vínculos ativos históricos para A e B. Vale o dono devolvido pela autoridade, inclusive seu desempate. `app/colaboradores/services/estrutura.py:245–257`.
3. ID torto ou supervisor com conta ativa e zero postos. Lista, pílulas, Equipe, prévia e lote devolvem zero. O caso da praça malformada evidencia o defeito a evitar. `app/chamados/services/painel.py:129,282`.
4. Escolher A, abrir Mensagens, trocar para B e clicar Resolver antes da resposta. Os retidos de A saem do recorte e a volta guarda B. `app/templates/chamados/painel_gestao.html:298,669` e `app/chamados/services/painel.py:508`.

## H. Teto estimado

São linhas acrescentadas ou substituídas, estimadas antes da construção [nao verificado].

| Produto | Linhas |
|---|---:|
| `app/colaboradores/services/estrutura.py:242` | 11 |
| `app/chamados/services/painel.py:113` | 18 |
| `app/chamados/views.py:855` | 12 |
| `app/chamados/views_cobrar.py:163` | 3 |
| `app/chamados/views_arquivar.py:135` | 1 |
| `app/templates/core/_filtro_campos.html:26` | 11 |
| Peça 2, ajuste do include canônico em Busca | 1 |
| `app/templates/chamados/painel_gestao.html:62` | 5 |
| `app/templates/chamados/partials/_lista_resumo.html:2` | 4 |
| `app/templates/chamados/partials/_lista_chamados.html:2` | 2 |
| `app/templates/chamados/partials/_paginacao_chamados.html:6` | 2 |
| **Total** | **70/70** |

Testes estimados nos arquivos do item F, na ordem em que aparecem, agrupando Central Rápida: 4 + 34 + 18 + 8 + 10 + 6 + 2 + 10 + 13 + 6 = 111. Mais 19 nas provas de navegador e combinações da peça 2. **130/130** [nao verificado]. [nao verificado]

Cabe no limite, sem folga. A estimativa pressupõe que a peça 2 concentre o `hx-include` em uma configuração compartilhada. Se mantiver quatro cópias literais, a conta sobe para pelo menos 73 linhas [nao verificado]. O excesso precisa voltar ao Ronald.

## I. Obras em voo e leis

- Peça 2 toca diretamente `_filtro_campos.html`, `painel_gestao.html`, `views.py`, os contratos de filtros e Central Rápida. O quadro Equipe entra nessa mesma peça. `app/docs/CORTES.md:4594–4601,4739`.
- Vincular, peça 2, reutilizará a grade de uma linha, com Posto. Supervisor precisa permanecer uma opção desligada nessa tela. `app/docs/CORTES.md:4648,4658`.
- Modelo da casa modifica a prova dos campos da Central. A peça 3 deve partir do teste já emendado. `app/docs/CORTES.md:4558,4601`.
- Conversa em um segundo pode coincidir em `modal_fio_colaborador`. Seu diff em construção está [nao verificado]. `app/docs/CORTES.md:4513,4735`.

**Divergências e limites:** a L6 prevê um contrato universal, porém o corte da peça 2 autoriza expressamente os nomes e o aplicador próprios da Central. `app/docs/LEIS-UI.md:68` e `app/docs/CORTES.md:4594`. Nenhuma divergência de lei encontrada. Equipe hoje aplica busca e urgência às resoluções, enquanto as validações aplicam empresa e praça. Acrescentar supervisor preservando essa diferença existente. `app/chamados/services/painel.py:200,261,278–283`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:242, testemunha=app/chamados/services/painel.py:113, RED=app/chamados/tests/test_central_rapida.py:66, quem-mais-le=item A, juízes novos=0, padrão=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 15:09 · sessao c2793834746f · UNIFORMES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registro e dossie | onde: CLAUDE.md:29 [nao verificado]

(1) Verde. `primeira_entrega` já existe no modelo e na migration original. A exclusão do celular está na porta de escrita e foi expressamente emendada. app/colaboradores/models.py:1183, app/colaboradores/services/uniformes.py:34,78.

(2) Verde. Agrupar a apresentação preservando pedidos, contadores e ordem respeita a L1. app/docs/LEIS-UI.md:12, app/colaboradores/services/uniformes.py:248.
Obs. 1 — A paginação atual corta por linha. Existe precedente da tabela `hx-table-modelo` sem paginação automática. Se tocar no JS comum, exige clique do Ronald nas duas cascas. app/static/js/hasner-table.js:304, app/docs/CORTES.md:4557, .claude/skills/front-ui/SKILL.md:15.

(3) Verde. A autoria continua identificada na origem, com alteração de apresentação autorizada. app/colaboradores/services/uniformes.py:220, app/docs/CORTES.md:4538.

(4) Verde. A medida pequena já existe. O feedback de envio continua obrigatório pela L5. app/static/css/hasner-ponto.css:405, app/docs/LEIS-UI.md:56.

(5) Verde. Respeita o filtro universal e o botão PDF da casa. app/docs/LEIS-UI.md:68,95.
Obs. 2 — Conferir a atualização do PDF ao filtrar e limpar, inclusive na troca da faixa por HTMX. app/templates/core/_filtro_universal.html:7, app/colaboradores/tests/test_smoke_uniformes.py:168.

(6) Verde. Segue a mesma porta de Voltar do Vincular e da Central. app/templates/colaboradores/vincular.html:22, app/templates/chamados/painel_gestao.html:11.
Obs. 3 — Preservar a origem durante filtros e ações. app/core/respostas.py:38, app/colaboradores/views_uniformes.py:117.

EMENDA — Verde. Os três cortes foram localizados e as alterações estão delimitadas. Nenhuma contradição interna encontrada. app/docs/CORTES.md:3844,4348,4538.
Obs. 4 — A pílula permanece no quadro Atalhos, conforme o corte posterior. app/docs/CORTES.md:4373.

ENTRADA — Verde. A exceção abaixo de dez colaboradores foi expressamente autorizada por Ronald. CLAUDE.md:270. [nao verificado]
Obs. 5 — Os números de produção foram informados no anexo, sem confirmação independente. [nao verificado]

TETO — Verde. Há limite de linhas e voltas. Os dois testes nominados correspondem às mudanças autorizadas. CLAUDE.md:280, app/colaboradores/tests/test_uniformes_pessoa.py:52,94.
Obs. 6 — Caber nas 70 linhas de produto e 120 de teste ainda precisa ser demonstrado. [nao verificado] [nao verificado]

## 31/12 15:04 · sessao 9b9c34e3fefe · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar conferencia e abrir a volta da fatia 6 | onde: CLAUDE.md:239 [nao verificado]

**(1) O280 — VERDE.** [nao verificado]

- Uma volta adicional, nos tetos 94 e 170, com subida conjunta das três fatias, está expressamente autorizada (anexo x_1_aval.txt:2).
- Refazer a fatia 7 sobre a 6, preservando seu conteúdo, é encaixe técnico permitido (.claude/skills/paradas-e-avais/SKILL.md:40).
- A saída pela opção (b) está autorizada. A fatia 8 recebe o achado como saldo, respeitando a autorização futura de construção (anexo x_1_aval.txt:2; app/docs/CORTES.md:4629).
- O piso zero até quatro horas está confirmado (app/escala/models.py:10-24).

**(2) SDF-CADASTRO — VERDE.** [nao verificado]

- A volta adicional, nos tetos 90 e 170, e a subida atrás do motor estão autorizadas (anexo x_1_aval.txt:3).
- A cura descrita atende à L-031. A saída pela opção (b), pela mesma causa, foi expressamente autorizada (app/docs/LEIS.md:81; anexo x_1_aval.txt:3).

**Observações**

1. Originais dos anexos, registro local do aval da tarde, código candidato, contagem efetiva de linhas e dados de produção [nao verificado].
2. A liberação automática do B3 exige classificação pertinente, opus independente e aprovação da árvore que efetivamente sobe, inclusive se a fatia 5 subir sozinha (.claude/skills/paradas-e-avais/SKILL.md:20-34).
3. Na saída excepcional da SDF, o rearme pelo Ronald continua obrigatório. Se houver migration ou outro caminho guardado, também será exigido o recibo APROVA-DIFF (bin/disjuntor.py:2576-2601,2651-2693). Presença desses caminhos [nao verificado].
4. A prova do dinheiro deve cobrir as competências 10/2026 a 01/2027, campo a campo, no mesmo banco e horário (app/docs/CORTES.md:3913). Resultado futuro [nao verificado].



_2591 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
