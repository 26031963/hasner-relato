# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 13:39** · publicado em **03/12/2026 13:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 13:39 · sessao 4b195e024372 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

EXPORTADA: ESCREVE (nova)

| Escritor | Porta | Filtro de exportada (arquivo:linha) | Nova no delta? |
|---|---|---|---|
| Cartório, `lavrar_veredito` → `carimbar` | Cron → `processar_cartorio --apply` por empresa (`app/config/crons.py:616`) | **Não.** O cron usa a seleção do comando, que passa ao cartório as células anteriores a hoje (`app/ponto/management/commands/processar_cartorio.py:49`, `:61`, `:65`). | A chave é nova. A mesma porta já gravava `lampadas`, `minutos_previstos` e outros campos da ata na base (`8cca5719b`, `app/ponto/services/cartorio.py:757`, `:1905`, `:1930`). |
| Mesmo escritor | Comando `processar_cartorio` manual (`app/ponto/management/commands/processar_cartorio.py:25`) | **Não.** `--apply` habilita a escrita e `--forcar` permite rejulgar com impressão igual. Nenhuma das opções consulta o estado da exportação (`app/ponto/management/commands/processar_cartorio.py:27`, `:29`, `:61`, `:65`; `app/ponto/services/cartorio.py:1443`). | Chave nova na lavra já existente da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`, `:1930`). |
| Mesmo escritor, via `julgar_celula` | Signals de save/delete de batida e ausência e save de justificativa (`app/ponto/signals.py:85`, `:136`, `:143`, `:148`, `:155`, `:166`) | **Não.** O signal evita reentrada. `julgar_celula` verifica existência da célula e teto temporal, e chama o mesmo lote com uma célula (`app/ponto/signals.py:90`, `:93`; `app/ponto/services/cartorio.py:2095`, `:2103`, `:2116`). | Chave nova na lavra já existente da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`, `:2113`). |
| Mesmo escritor, via `julgar_celula` | Signal de criação ou mudança de `status_local` de chamado (`app/chamados/signals.py:195`, `:200`, `:224`) | **Não.** `dia_do_fato` escolhe o dia, e `em_julgamento()` evita reentrada. As operações que usam `cartorio.calado()` também suprimem esse signal (`app/chamados/signals.py:218`, `:221`; `app/chamados/services/competencia_trancada.py:202`, `:279`; `app/ponto/services/cartorio.py:120`). | Chave nova na mesma lavra da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | View **Cobrar este dia** → `cobrar_dia` (`app/chamados/views_cobrar.py:324`, `:343`) | **Não.** A view checa permissão e área. O serviço exige dia anterior a hoje e chama com `forcar=True, toque=True` (`app/chamados/views_cobrar.py:331`, `:334`; `app/chamados/services/cobrar_dia.py:28`, `:41`). | Chave nova na mesma lavra da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | View **Resolver dia** e edição de vínculo → `reconciliar_apos_vinculo` (`app/ponto/views.py:3558`, `:3560`; `app/colaboradores/views.py:448`; `app/colaboradores/services/vinculo.py:347`) | **Não** nesse rejulgamento. O serviço pula dias com veredito humano e dias já rejulgados, e força o julgamento dos demais. A lavra administrativa direta recebe só o veredito (`app/colaboradores/services/pos_vinculo.py:56`, `:62`, `:73`; `app/ponto/services/veredito_celula.py:357`). | Chave nova na lavra do cartório que já existia na base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | Regeneração de vínculo por signal ou correção de cadastro (`app/escala/signals.py:73`, `:125`; `app/colaboradores/services/vinculo.py:330`; `app/ponto/portas/celula.py:479`) | **Sim** na regeneração ordinária. `competencia_fechada_para_celula` consulta `competencia_entregue` ou holerite publicado. A regeneração pula as janelas protegidas. A retificação explícita usa `apesar_da_lavra` para abrir essa guarda (`app/folha/export.py:702`, `:723`; `app/ponto/management/commands/gerar_celulas.py:181`; `app/ponto/portas/celula.py:218`, `:275`, `:284`, `:338`; `app/ponto/portas/regen_exportada.py:179`). | Chave nova na mesma lavra da base, quando o dia chega ao cartório (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| Mesmo escritor, via `julgar_celula` | Cron `vigia_de_hora --apply` (`app/config/crons.py:367`; `app/ponto/management/commands/vigia_de_hora.py:28`) | **Não.** O recorte é hoje e ontem, com os critérios de turno e marcos vencidos (`app/ponto/services/vigia_de_hora.py:22`, `:30`, `:164`, `:182`). | Chave nova na mesma lavra da base (`8cca5719b`, `app/ponto/services/cartorio.py:1905`). |
| `carimbar_precedencia` | Depois de `julgar_celula`, nas portas que passam pelo julgamento avulso (`app/ponto/services/cartorio.py:2070`, `:2127`) | **Sem filtro próprio.** Se `precedencia` mudou, salva a ata inteira e conserva as chaves que já estavam nela (`app/ponto/portas/celula.py:1246`, `:1253`). | Já gravava `precedencia` na base. Pode regravar o JSON com `chamados_acusadores` presente. Os IDs são calculados pela lavra do cartório (`app/ponto/portas/celula.py:1249`; `app/ponto/services/cartorio.py:1910`). |

A escrita nova é a lista de IDs na ata. Com `apply_` e veredito efetivo `cobranca_indevida`, o cartório acrescenta a chave e entrega a ata a `lavrar_veredito`. A comparação do JSON em `celula.py:1095` basta para marcar a ata como alterada, e `carimbar` a inclui no `save`. Uma célula já julgada com impressão igual pode ser pulada antes da lavra. O piso do cartório rege a emissão de chamados. Ocorrência efetiva em produção [nao verificado]. `app/ponto/services/cartorio.py:1443`, `:1782`, `:1905`, `:1933`; `app/ponto/portas/celula.py:1095`, `:1127`, `:1236`, `:1000`.

**Leitores de `chamados_acusadores` — `git grep -w`**

- `app/folha/export.py:1411` é o único leitor direto da chave na ata. Copia os IDs para o detalhe de `espelho_cobranca_indevida` quando `com_lastro` está ativo, via `com_dias=True`. `app/folha/export.py:1336`, `:1412`; `app/folha/fora_da_folha.py:121`.
- `app/folha/portas_retencao.py:113` lê a cópia, cruza os IDs com a fila publicada e monta os destinos dos chamados. Esses destinos chegam ao retrato e a “O que segura”. `app/folha/portas_retencao.py:114`; `app/folha/fora_da_folha.py:222`, `:283`; `app/folha/retrato_folha.py:1037`.
- O restante do censo é a atribuição do cartório e ocorrências de teste. `app/ponto/services/cartorio.py:1910`; `app/ponto/tests/test_os6_lastro_sem_banco.py:39`, `:46`, `:62`; `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:19`, `:43`; `app/folha/tests/test_os6_fio_unico_sem_banco.py:141`.

**Dinheiro, TXT e holerite.** O censo da chave aponta para os links de retenção. O motor usa outros campos da ata, como `lampadas` e `orfas`. O TXT usa o veredito na classificação de elegibilidade e o `FechamentoMensal` na montagem dos valores. O download lê o conteúdo já registrado, e o holerite armazena o PDF recebido. `app/ponto/motor_calculo_v2.py:643`; `app/ponto/juiz_batida.py:162`; `app/folha/export.py:819`, `:836`, `:1086`, `:1442`; `app/folha/views.py:588`; `app/holerite/views.py:1251`, `:1259`.

## 03/12 13:38 · sessao c1dbc42ca6ac · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

**RESUMO** — Atualizei somente `app/core/tests/test_medida_turno_do_par.py`. Os 35 testes passaram com **rc 0**. Ao carregar em memória apenas esse arquivo da base `6ebf8989d`, os mesmos 35 testes deram **rc 1**, com duas falhas. [Procedimento de teste](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:28)

| Entrada | Antes | Depois | Sítio | rc do módulo |
|---|---|---|---|---|
| `_pares_marcados` · A1 | `[812]` | `[820]` | [turnos.py:820](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:820) | 1 → 0 |
| `_julgar_colab_corpo` · B1 | `[1238, 1395]` | `[1249, 1406]` | [cartorio.py:1249](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/services/cartorio.py:1249), [cartorio.py:1406](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/services/cartorio.py:1406) | 1 → 0 |
| `_dia_das_batidas_puro` · B1 | `[3058]` | `[3066]` | [turnos.py:3066](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:3066) | 1 → 0 |
| `dia_do_turno_da_batida` · B1 | `[3035]` | `[3043]` | [turnos.py:3043](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:3043) | 1 → 0 |
| `par_completo` · B1 | `[2237]` | `[2245]` | [turnos.py:2245](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:2245) | 1 → 0 |
| `Command._processar` · `B2_menos_B1` | Ausente | Registrado | [processar_cartorio.py:67](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/management/commands/processar_cartorio.py:67), [registro:452](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:452) | 1 → 0 |

As cinco entradas de linha têm chamadas idênticas na AST quando se desconsideram as coordenadas. Em `Command._processar`, a forma da chamada mudou de `_tz.localdate()` no antigo `Command.handle` (`fce03aeb3:app/ponto/management/commands/processar_cartorio.py:38`) para `agora.date()`. O operando vem do relógio local e `hoje` continua sendo o corte civil da fila. A nova forma entra em B2 pela chamada `.date()` e fica fora de B1 pela origem do operando. [Origem de `agora`](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/management/commands/processar_cartorio.py:66) [Filtro da fila](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/management/commands/processar_cartorio.py:77) [Critério AST](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/medida_turno_do_par.py:216)

**RED e mutantes.** Restaurar isoladamente cada um dos cinco valores da coluna **Antes** fez falhar a igualdade de `LINHAS_REGISTRADAS`. Remover apenas `Command._processar` de `CLASSIFICAR['B2_menos_B1']` fez falhar a igualdade de `CLASSIFICAR`. A reversão conjunta do arquivo reproduziu essas duas falhas no módulo completo. [Asserção de linhas](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:569) [Asserção de classificação](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/core/tests/test_medida_turno_do_par.py:575)

```text
OBRA: ABONO-X-SAIDA-ANTECIPADA

Atualiza as ocorrências AST registradas na catraca do turno do par

LEI-AKITA (origem=app/core/tests/test_medida_turno_do_par.py, testemunha=a catraca por AST, RED=modulo vermelho sem a volta, quem-mais-le=so a catraca, juizes novos=0, padrao=n/a (instrumento))

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 13:37 · sessao 307f46a78227 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

**RESUMO — c4 implementada.** O Resolver consulta o `_C20` antes de escrever em dia trancado, oferece a resolução de perguntas abertas em dias passados da competência corrente e restaura a reconciliação do intervalo do lote. O app mantém a pergunta resolvida no histórico até o fim da competência da decisão. A matriz local passou com 15 testes. [veredito_celula.py:271](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/veredito_celula.py:271) [calendario.py:97](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/calendario.py:97) [views.py:3560](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3560) [pergunta_no_app.py:80](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/pergunta_no_app.py:80) [matriz:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471) [nao verificado]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| R1 | `ponto/services/veredito_celula.py:271` | c3 recusou com zero chamadas ao `_C20`. c4 recusou com contagens de Batida e decisão iguais às iniciais. [teste:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471) | M1 gravou 2 batidas e 1 decisão na fixture. | c3 `1`, c4 `0`, M1 `1` |
| R2 | `colaboradores/services/calendario.py:816` | c3 devolveu oferta `False`. c4 ofereceu, resolveu e gravou o silêncio. [teste:496](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:496) | M2 restringe a oferta à competência passada. | c3 `1`, c4 `0`, M2 `1` |
| R3 | `chamados/services/pergunta_no_app.py:89` | c3 omitiu a pergunta no histórico em 18 e 20/11. c4 mostrou a pergunta nos dois dias e a retirou na virada de 21/11. [teste:504](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:504) | M3 volta a filtrar pela competência do dia da pergunta. | c3 `1`, c4 `0`, M3 `1` |
| R4 | `colaboradores/services/calendario.py:117` | Dia da competência corrente sem pergunta ficou sem oferta nas duas voltas. [teste:516](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:516) | M4 oferece independentemente da pergunta aberta. | c3 `0`, c4 `0`, M4 `1` |
| R5 | `ponto/views.py:3560` | c3 pulou o dia intermediário sem pergunta. c4 reconciliou o intervalo inteiro. [teste:521](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:521) | M5 suprime a reconciliação do lote. | c3 `1`, c4 `0`, M5 `1` |
| R6 | `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:377` | A porta tem registro próprio pelo aval. Os três testes estruturais O44 passaram via R6. [teste:530](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:530) | M6 devolve o recorte ao cartório. Caíram o selo do cartório e o inventário de leitores. | c4 `0`, M6 `1` |

O `_C20` lê o acervo fechado quando recebe o par colaborador e dia. A consulta por pergunta preserva o efeito do toque posterior sobre a vitalidade. A recusa do ato direto acontece na porta. A reconciliação do lote e o recompute voltam a receber seus intervalos completos, como no `main`. [juizes.py:1031](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1031) [views.py:3560](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3560) [nucleo.py:40](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/nucleo.py:40)

- **c4 local:** `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_resolver_passa_na_frente`, 15 testes, `rc=0`. Outros 23 testes do recorte de relógio, oferta e recompute também passaram com `rc=0`. Atualizei as expectativas vizinhas que exigiam o corte antigo. [matriz:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471) [test_e3_r3_c5_sem_banco.py:256](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e3_r3_c5_sem_banco.py:256) [test_e3_degrau_dono_e_porta.py:792](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_e3_degrau_dono_e_porta.py:792) [nao verificado]
- **c3 e mutantes:** executei os testes com as fontes de `e3bed7c83a2e2bbe25670ddc9bdc31ef8dbe3e9c` lidas por `git show` e substituídas em memória. R1, R2, R3 e R5 falharam por asserção, com dois subcasos em R3. R4 passou. Cada mutante caiu com `rc=1` nos alvos indicados, sem erros de execução. [e4_catracas.py:1](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/e4_catracas.py:1) [matriz:471](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:471)
- **`--only` e lint:** `PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir "$PWD/.." --only 'ponto.tests.test_resolver_passa_na_frente chamados.tests.test_o44_tranca_nao_barra_o_toque.O44SeloEstruturalTest' --seco` retornou `rc=0`. A rota real usa Git e SSH, então a execução ficou no modo seco. `ruff check --no-cache --config ruff.toml` nos Python alterados retornou `rc=0`. Suite Django, integração e produção [nao verificado]. [suite.sh:302](/home/ronald/wt-codex-resolver-passa-na-frente-130357/bin/suite.sh:302) [suite.sh:436](/home/ronald/wt-codex-resolver-passa-na-frente-130357/bin/suite.sh:436) [ruff.toml:1](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ruff.toml:1)

**Quem mais lê**

- `_C20` e sua forma em lote são lidos pelo C6, pelo reconciliador, pela emissão de disputa, pelo encerramento no modelo e pela tarefa do dia. [C6:1522](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1522) [reconciliador:804](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/reconciliador.py:804) [emissão:2115](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/disputa_emissao.py:2115) [modelo:2080](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/models.py:2080) [tarefa:600](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/tarefa_do_dia.py:600)
- A grade e a tarefa do dia leem a oferta. A API do app lê o histórico. Os formulários avulso e em lote usam a mesma URL do Resolver, e `declarar_dia` também usa o serviço de veredito. [grade:138](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/templates/colaboradores/partials/_calendario_grade.html:138) [tarefa:764](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/tarefa_do_dia.py:764) [API:2560](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/api/views.py:2560) [avulso:17](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/templates/ponto/partials/_veredito_dia.html:17) [lote:2](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/templates/ponto/partials/_veredito_lote_barra.html:2) [declarar_dia:215](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/declarar_dia.py:215)
- Os sinais e o flip chamam o recompute. Cobrar dia e pós-vínculo chamam o cartório. A exportação lê a janela de competência. [signals:27](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/signals.py:27) [flip:55](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/flip_batida.py:55) [cobrar_dia:41](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/services/cobrar_dia.py:41) [pós-vínculo:73](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/pos_vinculo.py:73) [exportação:50](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/folha/export.py:50)

**`mut.json`**

```json
[
  {
    "nome": "M1_SEM_C20",
    "arquivo": "ponto/services/veredito_celula.py",
    "antes": "if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):",
    "depois": "if False:",
    "deve_cair": ["test_r1_tranca_do_acervo_recusada_pelo_c20_antes_da_escrita"]
  },
  {
    "nome": "M2_SO_COMPETENCIA_PASSADA",
    "arquivo": "colaboradores/services/calendario.py",
    "antes": "pergunta_aberta=_dia['data'] in _perg_aberta",
    "depois": "pergunta_aberta=(_dia['data'] in _perg_aberta and _dia['data'] < _ini_comp_atual)",
    "deve_cair": ["test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve"]
  },
  {
    "nome": "M3_CORTE_PELA_DATA_DA_PERGUNTA",
    "arquivo": "chamados/services/pergunta_no_app.py",
    "antes": "inicio, _ = janela_atual(timezone.localdate(agora), colab.empresa)\n    inicio_da_competencia = timezone.make_aware(datetime.datetime.combine(inicio, datetime.time.min))\n    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, veredito_via=VIA_HUMANA)",
    "depois": "inicio, fim = janela_atual(timezone.localdate(agora), colab.empresa)\n    inicio_da_competencia = timezone.make_aware(datetime.datetime.combine(inicio, datetime.time.min))\n    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, data__range=(inicio, fim), veredito_via=VIA_HUMANA)",
    "deve_cair": ["test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao"]
  },
  {
    "nome": "M4_OFERECE_SEM_PERGUNTA",
    "arquivo": "colaboradores/services/calendario.py",
    "antes": "pergunta_aberta=_dia['data'] in _perg_aberta",
    "depois": "pergunta_aberta=True",
    "deve_cair": ["test_r4_competencia_corrente_sem_pergunta_segue_sem_oferta"]
  },
  {
    "nome": "M5_SEM_RECONCILIACAO_DO_LOTE",
    "arquivo": "ponto/views.py",
    "antes": "if oks:\n        from colaboradores.services.pos_vinculo import reconciliar_apos_vinculo\n        reconciliar_apos_vinculo(colab, min(datas), max(datas), autor=request.user, motivo='resolver_dia')",
    "depois": "if oks and min(datas) == max(datas):\n        from colaboradores.services.pos_vinculo import reconciliar_apos_vinculo\n        reconciliar_apos_vinculo(colab, min(datas), max(datas), autor=request.user, motivo='resolver_dia')",
    "deve_cair": ["test_r5_lote_reconcilia_intervalo_inclusive_dia_nao_selecionado_sem_pergunta"]
  },
  {
    "nome": "M6_CARTORIO_RECORTA",
    "arquivo": "ponto/services/cartorio.py",
    "antes": "from ponto.management.commands.detectar_ausencias import Command as _Emissor\n    hoje = _tz.localdate()",
    "depois": "from ponto.management.commands.detectar_ausencias import Command as _Emissor\n    from chamados.juizes import dia_da_pergunta_trancado\n    if apply_ and dia_da_pergunta_trancado(colaborador=colaborador, dia=data):\n        return None\n    hoje = _tz.localdate()",
    "deve_cair": [
      "test_r6_o44_registra_a_porta_e_rejeita_recorte_do_cartorio",
      "test_o_cartorio_nao_le_mais_a_TRANCA",
      "test_quem_le_a_tranca_em_producao"
    ]
  }
]
```

**Mensagem de commit** [nao verificado]

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Consulta a tranca na porta do Resolver e restaura a reconciliação do lote
Oferece o Resolver na competência corrente com pergunta aberta e publica o histórico pela competência da decisão

LEI-AKITA (origem=RESOLVER-B3-0312-1325 + CONTRATO-RESOLVER-REDUZIDO-V2-2411-1520, testemunha=chamados/juizes.py::dia_da_pergunta_trancado, RED=ponto/tests/test_resolver_passa_na_frente.py:471 R1-R6, quem-mais-le=chamados/juizes.py:1522 + chamados/reconciliador.py:804 + chamados/services/disputa_emissao.py:2115 + chamados/models.py:2080 + chamados/services/tarefa_do_dia.py:600, juizes novos=0, padrao=juiz unico)
```

## 03/12 13:34 · sessao 15e54bf4b1a7 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 2

1. **Selo sem mordida no `--volta`.** A frase põe `--only` e o recorte derivado de `--volta` sob a conversão `3/75 → 1`. Os casos e os dois mutantes de conversão usam apenas `--only appA`. O caso `--volta HEAD` exige o pedido `--only appA.tests`, `rc 0` e zero idas à trava. O código usa a mesma conversão nos dois recortes e na inteira `pre-opus`. `bin/tests/test_suite_rota_pista.sh:227–233,301–307,415–416,515–516,530` · `bin/suite.sh:210–226,654–677,683–686`
2. **Texto que promete o que o código não faz.** “A inteira de pouso […] só é verde pelo certificador” precisa limitar o verde à pista. O próprio selo exige `pede`, `espera` e `log` do job esperado, usa o certificador real e exige `certifica_rc=0`, `rc 0` e zero idas à trava. A recusa é exercitada em outro arquivo. Em caso de recusa com `espera` igual a `0`, a suite pode seguir para a VM e devolver o código da rodada pela trava, inclusive `0`. `bin/tests/test_suite_rota_pista.sh:37,309–324,530` · `bin/tests/test_suite_pouso_na_pista.sh:626–632` · `bin/suite.sh:654–663,691,758–761,820–821`

**Demais trechos conferidos no próprio selo**

- Com `--dir`, `--only appA` e o recorte de `--volta HEAD` têm pedido à pista assertado. A inteira `pre-opus` tem um `pede` para o SHA esperado, `espera` e `log` para o ID derivado desse pedido, e `rc 0`. A frase deixa a conversão fora da cláusula da inteira. `bin/tests/test_suite_rota_pista.sh:60–65,167–176,185–195,227–233,530`
- O recorte de pouso exige uma ida à trava e zero chamadas à pista. `--seco` exige zero chamadas a ambas e `rc 0` na inteira `pre-opus` e no recorte. `bin/tests/test_suite_rota_pista.sh:243–248,326–330`
- Sem `--dir`, com `REGUA_DB=test_raia` e com `-- --failfast`, os casos exigem uma ida à trava e zero chamadas à pista. A frase nomeia a flag exercitada e reserva a recusa por motivo inválido à inteira, cujo caso exige `rc 2` e zero chamadas a ambas. `bin/tests/test_suite_rota_pista.sh:237–250,530`

**Delta.** O blob da cópia bate com `c4413221e`. A reversão em memória do texto do `echo` reproduz `ca76c36fc`. As asserções, os mutantes, a condição `OK`/`RED` e `exit "$falhou"` são idênticos. `delta.diff:2,5–11` · `bin/tests/test_suite_rota_pista.sh:527–531`

Execução funcional do selo e dos mutantes [nao verificado].

## 03/12 13:31 · sessao 9a341b1c95e6 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

**DELTA — Atualize no mesmo commit as cinco entradas de `LINHAS_REGISTRADAS` e inclua `Command._processar` em `CLASSIFICAR['B2_menos_B1']`.** `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`

Rodei apenas o módulo da catraca em memória, pelo procedimento de `app/core/tests/test_medida_turno_do_par.py:28`. A wt `6ebf8989d` reproduziu as duas falhas em 35 testes. O `main` atual `bb88e1691` passou os 35, e os dois testes também passaram no ancestral comum `dc4b9867d`. A correção dessas falhas independe de recompor a wt com o `main`. `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`

A catraca lê os `.py` de produção sob `app/` e congela a linha da ocorrência na AST. O `812 → 820` do anexo é o mesmo `zip` de `_pares_marcados`: o delta da ABONO acrescentou oito linhas acima, e a entrada do registro continuou em `[812]`. O delta também alterou `cartorio.py`, `processar_cartorio.py` e parte do próprio registro. `app/core/medida_turno_do_par.py:203`, `app/core/medida_turno_do_par.py:448`, `app/ponto/turnos.py:820`, `app/ponto/services/cartorio.py:1249`, `app/ponto/management/commands/processar_cartorio.py:67`, `app/core/tests/test_medida_turno_do_par.py:259`, `app/core/tests/test_medida_turno_do_par.py:325`

| Entrada de `LINHAS_REGISTRADAS` | Registro na wt | Valor medido |
|---|---|---|
| `_pares_marcados` · A1 | `app/core/tests/test_medida_turno_do_par.py:259` | `[812]` → `[820]` em `app/ponto/turnos.py:820` |
| `_julgar_colab_corpo` · B1 | `app/core/tests/test_medida_turno_do_par.py:325` | `[1238, 1395]` → `[1249, 1406]` em `app/ponto/services/cartorio.py:1249` e `app/ponto/services/cartorio.py:1406` |
| `_dia_das_batidas_puro` · B1 | `app/core/tests/test_medida_turno_do_par.py:343` | `[3058]` → `[3066]` em `app/ponto/turnos.py:3066` |
| `dia_do_turno_da_batida` · B1 | `app/core/tests/test_medida_turno_do_par.py:344` | `[3035]` → `[3043]` em `app/ponto/turnos.py:3043` |
| `par_completo` · B1 | `app/core/tests/test_medida_turno_do_par.py:345` | `[2237]` → `[2245]` em `app/ponto/turnos.py:2245` |

Em `CLASSIFICAR['B2_menos_B1']`, insira `ponto/management/commands/processar_cartorio.py::Command._processar` entre as linhas 451 e 452. O `agora.date()` é a única entrada nova nessa lista. Com essas seis mudanças aplicadas só em memória, passaram os dois testes que falharam e os de contagem e composição, com as asserções originais. `app/core/tests/test_medida_turno_do_par.py:451`, `app/ponto/management/commands/processar_cartorio.py:67`, `app/core/tests/test_medida_turno_do_par.py:525`, `app/core/tests/test_medida_turno_do_par.py:551`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:574`

## 03/12 13:17 · sessao fd11daaba397 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 2

1. **Selo sem mordida.** A inteira `pre-opus` com `--dir` tem asserção de `pede`, `espera` e `log`, com `rc 0`. A conversão de `3` e `75` em `1` é exercitada pelos casos e mutantes somente com o recorte `--only appA`. O código aplica a conversão aos dois caminhos. No pouso, o selo usa o certificador real e exige `certifica_rc=0`, `rc 0` e zero chamadas à trava. A recusa do certificador é exercitada em outro arquivo. `bin/tests/test_suite_rota_pista.sh:37,185–198,301–307,309–324,415–416,515–516` · `bin/suite.sh:654–677,683–691` · `bin/tests/test_suite_pouso_na_pista.sh:626–632`
2. **Texto que promete o que o código não faz.** A frase limita corretamente a conversão de `3` e `75` ao recorte e ao `pre-opus` e retira a promessa de `ROTA VM` para a chamada sem `--dir`. Ainda generaliza a recusa por motivo inválido, que só vale para a inteira. Um recorte efetivo com `--motivo pre-opus` pode seguir para a pista. Também generaliza a ida à trava com flag após `--`. O caso usa `--failfast`, e uma flag fora da lista sai com `rc 2` antes da trava. `delta.diff:9–10` · `bin/tests/test_suite_rota_pista.sh:237–246` · `bin/suite.sh:243–259,283–309,431–432,675–691`

**Demais asserções no próprio arquivo**

- Com `--dir`, `--only appA` e o recorte derivado de `--volta` exigem pedido à pista. O recorte com motivo `pouso` exige uma ida à trava e zero chamadas à pista. A inteira de pouso exige `pede`, `espera` e `log` do job esperado. `bin/tests/test_suite_rota_pista.sh:164–176,227–233,309–330`
- `--seco` exige zero chamadas à pista e à trava, com `rc 0`, tanto na inteira `pre-opus` quanto no recorte. `bin/tests/test_suite_rota_pista.sh:243–248`
- Sem `--dir`, com `REGUA_DB=test_raia` e com `-- --failfast`, os casos exigem uma chamada à trava e zero à pista. A inteira com motivo inválido exige `rc 2` e zero chamadas a ambas. `bin/tests/test_suite_rota_pista.sh:237–250`

**Delta.** A reversão em memória da linha 530 reproduziu o prefixo do blob c19 (`60a0122ca`), e a cópia bate com o prefixo c20 (`ca76c36fc`). Só mudou o texto do `echo`. As asserções, os mutantes, a condição de `OK`/`RED` e `exit "$falhou"` ficaram iguais. `delta.diff:2,5–11` · `bin/tests/test_suite_rota_pista.sh:527–531`

Execução funcional do selo e dos mutantes [nao verificado].

## 03/12 13:14 · sessao 6072f7205fbc · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — Achados 2 e 5 corrigidos. Achados 1 e 4 bloqueados pela autorização de leitura da tranca na porta do Resolver. [Relato da volta](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/r.md:1)

| Achado | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 | [Selo O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360) | C5 compara as contagens antes e depois do pedido avulso trancado. Ao retirar a guarda, aparecem três escritas, um log e uma nota. [Asserção C5](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:380) | `m1` remove a recusa existente em c2. | 1 |
| 2 | [Dia do turno](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/services/veredito_celula.py:370) e [evento de fechamento](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/registro_batida.py:165) | C5b confirma que a saída às 05h do dia 21 pertence ao turno do dia 20. Os dois eventos de fechamento usam o dia 20. [Asserções C5b](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:428) | `m2` volta a decidir pela data civil e recusa a saída. | Base 1, mutante 1 |
| 4 | [Reconciliação do intervalo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/views.py:3559) | Restaurar `min(datas)..max(datas)` em memória fez C5 registrar reconciliação no dia trancado. [Asserção C5](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:388) | `m3` remove a reconciliação do intervalo após a cura. | Contraprova 1. Mutante [nao verificado] |
| 5 | [Leitor da API](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/api/views.py:2573) | C7 injeta `validada` na fronteira do modelo e uma ação de admin na tarefa. A API publica os dois valores. [Asserções C7](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:344) | `m4` força `resolvida` pela presença do rótulo. | Base 1, mutante 1 |

O O44 admite `periodo_trancado` na view para painel e reabertura, e `dia_em_competencia_trancada` para o cron. `dias_trancados` tem a exceção de toque do C6. A troca da guarda, a retirada dos recortes de c2 e a reconciliação integral ficam pendentes. O pós-vínculo grava e apaga furos no intervalo que recebe. [Papéis do O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:362) [Juiz do C6](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/juizes.py:1062) [Pós-vínculo](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/colaboradores/services/pos_vinculo.py:79)

**Matriz C1–C7** `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_resolver_passa_na_frente` — 9 testes, rc 0. O44 estrutural — 3 testes, rc 0. O44 integral — [nao verificado], requer as fixtures de banco. [Matriz](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/ponto/tests/test_resolver_passa_na_frente.py:110) [O44](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:60) [nao verificado]

Os quatro mutantes estão em [mut.json](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/mut.json:1), também incluído no [r.md](/home/ronald/wt-codex-resolver-passa-na-frente-130357/app/r.md:22).

```text
OBRA: RESOLVER-PASSA-NA-FRENTE
Usa o dia do turno no Resolver e o estado da pergunta no histórico do app

LEI-AKITA (origem=ponto/turnos.py:2971 e chamados/models.py:3503,
testemunha=ponto/tests/test_resolver_passa_na_frente.py:395 e :344,
RED=C5b/m2 e C7/m4,
quem-mais-le=ponto/services/espelho.py:470 e api/views.py:2573,
juizes novos=0, padrao=juiz unico)
```

## 03/12 13:09 · sessao fdc9f2a4755e · ESCALA-NAO-DESCREVE · leitura · origem=Code

RESUMO — A correção pontual de folga alcança o dia pela porta existente em qualquer competência, com DIFF antes de gravar. O K6 decide o efeito financeiro. Na 09/2026 guardada, a Pauta DP recebe a diferença e o gravado financeiro fica intacto. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:125,155,156` · `app/ponto/services/fechamento.py:37,1696`

**Leitura da matriz.** “Aberta” significa sem entrega pelo K6, inclusive quando a janela do dia já passou. “RED sim” indica uma divergência identificada por leitura. “RED não” indica uma contraprova ou um resultado que ainda depende de lei. Execução dos testes [nao verificado]. `app/docs/LEIS.md:136,154` · `app/docs/CORTES.md:422,657` · `app/ponto/janelas.py:60`

| Caso | Cadastro | Dia | Origem | Regra diz | Lei | Código hoje — impacto | RED sim/não |
|---|---|---|---|---|---|---|---|
| **1. K6 sem entrega** · ATRAVESSA | Escala prevê trabalho sem a folga errada. Vínculo cobre o dia. Competência anterior aberta. | Passado lavrado como folga, com batidas apuráveis de jornada. | Navegador individual | `alterar_folga` para retirar. Mostra o DIFF, aceita e re-lavra. O dia vale trabalho, o previsto vem dos marcos corrigidos e o realizado vem das batidas preservadas. | Corte da fatia, L-020, L-024, L-124. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71,75,145` | O navegador barra a célula antiga preenchida antes do POST. POST direto, com foto manual e vínculo ativo, devolve `competencia_anterior` na retirada. `app/templates/escala/plano_folgas.html:172,180` · `app/escala/views_plano_folgas.py:132,143` | **Sim** — retirar no fluxo real e conferir o dia relavrado. `app/docs/CORTES.md:657` |
| **2. K9 só holerite** · ATRAVESSA | Mesmo cadastro do caso 1, com holerite publicado do próprio colab e sem TXT vigente. Aberta pelo K6. | Passado lavrado como folga, com jornada batida. | Navegador individual | `alterar_folga` para retirar. Aceita e re-lavra com prévia, com o mesmo resultado do caso 1. Em um lançamento válido, só o holerite também deixa o K6 em “sem entrega”. | Corte da fatia e definição do K6. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:71` | A retirada antiga para antes. Isolando o K9, `alterar_folga` grava a foto antes de a re-lavra barrar a célula. No lançamento individual, `respeitar_k9=True` barra antes da foto. `app/escala/views_plano_folgas.py:140,143` · `app/escala/folgas.py:336,345,396` · `app/folha/export.py:723` · `app/ponto/portas/celula.py:284` | **Sim** — provar a retirada e o lançamento válido com holerite e sem TXT. `app/docs/CORTES.md:422,657` |
| **3. TORNEIRA** · ATRAVESSA | Escala previa trabalho, vínculo cobre o dia, competência anterior aberta. | Passado lavrado como trabalho, sem foto, batidas ou fato prevalente. | Lote | `lancar_folga` pelo ato de lote existente. DIFF antes de gravar, foto e re-lavra no mesmo ato. Vale folga, com zero minuto previsto. A célula registra a reescrita e o dia é rejulgado antes do dinheiro. | Corte da fatia, célula soberana L-020, escritor único L-007, TORNEIRA. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:65,71` · `app/escala/folgas.py:247` | O lote recusa com `competencia` antes da foto. Em datas aceitas, a re-lavra atual pode alcançar até hoje e futuras já geradas. Também pode rejulgar o mês que saiu do defeito de folga indefinida. `app/escala/folgas.py:267,283,293,298,427` · `app/ponto/portas/celula.py:305,467,490` | **Sim** — inverter a expectativa do selo de competência anterior. `app/escala/tests/test_bug136_plano_em_lote_relavra.py:75` · `app/docs/CORTES.md:657` |
| **4. C10, proposta de fase** · ATRAVESSA | 12×36 com âncora deslocada, vínculo do dia, competência anterior aberta e dono lavrado **CADASTRO**. | Passado lavrado, com plantões completos em folgas previstas e plantões previstos sem batida. | C10 | A linha oferece ação para o vínculo do dia. Quando o pedido é retirar uma `FolgaDia` errada, `alterar_folga` aceita com DIFF e re-lavra, mesmo antes do piso da proposta. Quando o ato é aceitar a proposta de fase, usa o aceite existente. A âncora aceita fornece o previsto e as batidas fornecem o realizado. | Corte da fatia, V-FASE-ACAO-DO-PASSADO, célula soberana e L-024. `app/docs/CORTES.md:657` · `app/docs/PROMPTS.md:1658,1669,1686` · `app/docs/LEIS.md:71,75` | Com `aplicavel=False`, C10 exibe “Competencia anterior: so listado”, sem ação. O censo marca `aplicavel` pelo piso. O aceite usa `aplicar_desde` por padrão e chama a correção retroativa do vínculo. `app/escala/services/cadastro_realidade.py:781,790` · `app/ponto/management/commands/censo_fase_12x36.py:235,241` · `app/escala/services/propositor.py:560,597,755,765` | **Sim** — a data antiga deixa de derrubar a ação da linha e a correção pontual alcança o dia. `app/docs/CORTES.md:657` |
| **5a. Entregue fora da guarda** · ATRAVESSA | Mesmo erro do caso 1, com TXT vigente para empresa e competência, fora da `GUARDA_COMPETENCIA`. | Passado lavrado, com mesmas batidas. | Lote | `alterar_folga` para retirar. Aceita e re-lavra após o DIFF do dia. Se a correção mudar o export, segue L-113 com trilha, TXT substituto, conteúdo e hash do anterior preservados e aviso ao DP com os dois valores. Em ato de frota, publica o DIFF de impacto antes. | Corte da fatia, K6 e L-113 com a emenda de 25/11. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:155,156` | Lote antigo devolve `competencia`. Se a data passa pelo filtro, a foto manual pode mudar antes de o K9 barrar a célula. O motor financeiro já admite recálculo fora da guarda quando acionado. `app/escala/folgas.py:427,431,437` · `app/ponto/portas/celula.py:218,284` · `app/ponto/services/fechamento.py:625,640,971` | **Sim** — provar que o pedido chega à re-lavra e que a mudança segue L-113. `app/docs/LEIS.md:155,156` · `app/docs/CORTES.md:657` |
| **5b. Entregue sob guarda** · ATRAVESSA | Mesmo erro, em **09/2026**, para empresa com TXT vigente. | Passado lavrado, com as mesmas batidas. | Lote | `alterar_folga` para retirar. Após o DIFF, a correção vale no dia e a célula é relavrada. Havendo diferença financeira, sai **Pauta DP** com pago e devido. `FechamentoMensal`, `DiaPago` e TXT vigente ficam intactos pelo ato. | Corte da fatia, L-020 e L-092 no alcance preservado pela L-113. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71,125,155,156` | O lote antigo para em `competencia`. A regeneração comum também barra a célula por K9. Quando chamados, o fechamento e o retrato de `DiaPago` barram a escrita financeira guardada. `app/escala/folgas.py:427` · `app/ponto/portas/celula.py:284` · `app/ponto/services/fechamento.py:37,975,1696` · `app/ponto/services/dia_pago.py:481,492` | **Sim** — cobrar dia corrigido, Pauta com os dois valores e gravado intacto no mesmo cenário. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:125,156` |
| **6. Caso-prova col991, 01/11** · ATRAVESSA | Escala `1425`, calendário `151`, `FolgaDia` `2405`. Vínculo, batidas, célula gravada e entrega efetiva [nao verificado]. `app/docs/BACKLOG.md:2742` | 01/11 pertence à competência 11 pela janela do fato. O anexo relata folga trabalhada. Estado lavrado em produção [nao verificado]. `app/ponto/janelas.py:24,36,60` | Navegador individual e lote, com folga de calendário | `alterar_folga` para desmentir **01/11**. DIFF à vista, correção pontual e re-lavra pelo cadastro do dia. O calendário e os outros dias ficam como estavam. Preservar as batidas. No teste, cobrir K6 sem entrega e K6 entregue fora da guarda, conforme casos 1 e 5a. Minutos e rubricas reais [nao verificado]. | Corte da fatia, L-020 e L-113. `app/docs/CORTES.md:508,657` · `app/docs/LEIS.md:71,155,156` | Com vínculo ativo e foto de origem `151`, em 03/12 o navegador barra a célula preenchida. O POST individual direto dá 409 de calendário antes do corte de data. O lote dá `competencia` primeiro. `app/templates/escala/plano_folgas.html:175` · `app/escala/views_plano_folgas.py:114,117,132` · `app/escala/folgas.py:427,432` | **Sim** — reproduzir os dois caminhos com os dados conhecidos e variar o K6 no banco de teste. `app/docs/BACKLOG.md:2742` · `app/docs/CORTES.md:657` |
| **7. Calendário volta a materializar** | Calendário vinculado ainda manda folga na data. O cadastro corrigido prevê trabalho nesse dia. Vínculo vigente, competência aberta. | Passado lavrado, com folga de calendário errada. | Calendário vinculado, correção pontual pelo Plano | `alterar_folga` aceita com DIFF e re-lavra só o dia corrigido. Se a rotina mensal rodar de novo, a folga continua desmentida e as demais datas do calendário conservam seu efeito. | Corte da fatia e GRADE-FOLGA-JUIZ. `app/docs/CORTES.md:508,657` | A alteração direta levanta `ValueError`. Se a linha simplesmente faltar quando a rotina mensal roda, o materializador a recria se o calendário ainda mandar aquela data. `app/escala/folgas.py:157,180,187,193,369` | **Sim** — corrigir e materializar novamente antes de conferir o dia e seus vizinhos. `app/docs/CORTES.md:657` |
| **8. Célula editada por pessoa** | Competência aberta, vínculo cobre o dia. O cadastro de folga diverge da edição humana. | Passado com `origem=editada`, marcando trabalho. | Navegador individual | A re-lavra de cadastro preserva o trabalho decidido pela edição humana. `lancar_folga` pede o resultado oposto. O destino da foto e a resposta do ato dependem da pergunta abaixo. | Célula soberana e edição humana. `app/docs/LEIS.md:71` · `CLAUDE.md:124,131` · `app/docs/PROMPTS.md:1901` | Num dia antigo vazio que passe pelo K9, `lancar_folga` cria a foto. A re-lavra comum só atualiza a célula existente de origem `gerada`. `app/escala/views_plano_folgas.py:135,140,152` · `app/escala/folgas.py:352,354` · `app/ponto/portas/celula.py:297` | **Não** para o ato inteiro, pendente da lei abaixo. A preservação da célula entra como contraprova. `app/docs/LEIS.md:71,136` |
| **9. Futuro já gerado** | Vínculo cobre o dia futuro, competência aberta, escala prevê trabalho. | Futuro com célula gerada de trabalho, sem foto anterior. | Lote | `lancar_folga` aceita após DIFF e atualiza a célula futura existente pela mesma porta no ato. O dia passa a prever folga. | Corte da fatia, L-020 e BUG-CADASTRO-NAO-ALCANCA-O-FUTURO. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:71` · `app/docs/BACKLOG.md:3172` | O lote grava e a TORNEIRA chama a regeneração das futuras geradas já existentes, pelo vínculo que responde pelo dia. `app/escala/folgas.py:298,431,437` · `app/ponto/services/cadastro_futuro.py:21,44,51,58` | **Não** para o alcance da célula futura. Cobrar a prévia comum nas propriedades. `app/docs/BACKLOG.md:3172` · `app/docs/CORTES.md:657` |
| **10. Fato humano prevalente** | Competência aberta, vínculo cobre o dia, atestado humano já lançado. | Passado lavrado, sem foto de folga. | Navegador individual | `lancar_folga` recusa com o motivo **atestado já lançado**. A folga e a re-lavra pedidas ficam sem efeito. | A2, precedência de fatos humanos. `app/ponto/precedencia.py:24,46,430,461` | A porta levanta `VetoDePrecedencia` antes da foto. O toggle chama a porta sem capturar essa exceção nesse trecho. `app/escala/folgas.py:352,354` · `app/escala/views_plano_folgas.py:129,156` | **Sim** para receber o motivo pelo Plano. A recusa na porta é contraprova. `app/ponto/precedencia.py:26,29,463` |
| **11. Vínculo encerrado hoje, vigente no dia** | Vínculo com fim declarado posterior ou igual à data do fato. Competência anterior aberta. | Passado lavrado como folga errada. | Navegador individual ou lote | `alterar_folga` aceita com DIFF e re-lavra pelo vínculo do dia. | Corte da fatia e regra de vigência do dia. `app/docs/CORTES.md:508,657` · `app/docs/LEIS.md:72` · `app/escala/alimentacao.py:205,228` | O grid omite o vínculo. O POST individual dá `vinculo`/404, e o lote marca `vinculo` antes de chamar a porta. `app/escala/views_plano_folgas.py:60,114,193` | **Sim** — o vínculo encerrado aparece e aceita o ato para a data que cobre. `app/docs/CORTES.md:657` · `app/escala/alimentacao.py:205` |
| **12. Vínculo sem vigência declarada** | Vínculo inativo sem data de fim. Competência aberta. | Passado, com pedido de alterar uma foto ligada ao vínculo. | Navegador individual | Recusa `alterar_folga` com motivo **vínculo sem vigência declarada**. A célula fica como está e o cadastro vai à ação C6. | PRECEDENCIA-VINCULO-ENCERRADO e E4-REGENERAR-VINCULO-SEM-VIGENCIA. `app/escala/alimentacao.py:189,205` · `app/ponto/portas/celula.py:147,162` | O Plano devolve `vinculo`/404. A regeneração, quando chamada diretamente nesse vínculo, registra a recusa com motivo. `app/escala/views_plano_folgas.py:114` · `app/ponto/portas/celula.py:153,162` | **Sim** para o motivo no Plano, com contraprova de célula intacta. `app/ponto/portas/celula.py:147,162` |

### Propriedades fixas e testes [nao verificado]

| Propriedade | Teste que mede | [nao verificado]
|---|---|
| **Idempotência** | Repetir o lançamento, a retirada e a troca para o mesmo tipo. Comparar o estado após a primeira e a segunda confirmação. Cobrar zero novas regenerações, trilhas de reescrita, Pautas ou versões de TXT para o mesmo efeito. No caso 7, repetir também a materialização. `app/docs/LEIS.md:136,154` · `app/escala/tests/test_bug136_plano_em_lote_relavra.py:84,105` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:244` |
| **Um escritor da célula** | Rodar o selo estrutural de `CelulaDia` e confirmar que ele acusa uma escrita direta fora da porta. Exercitar individual, lote, correção de calendário e entrada pelo C10 e observar que toda mudança de DNA passa pela porta da célula. Num dia passado reescrito, conferir DNA anterior, carimbo, contador e trilha de autor e motivo. `app/docs/LEIS.md:65,71` · `app/escala/tests/test_d3_guarda_da_linha_celula.py:199,215` · `app/ponto/portas/celula.py:297,305` |
| **Previsto independe do realizado** | Fixar escala, vínculo e célula num caso canônico da fatia. Variar somente as batidas de nenhuma para um turno completo. O previsto segue os mesmos marcos e o realizado muda. Em seguida, manter as batidas e corrigir a folga. Conferir o previsto pelos marcos da célula corrigida e o realizado pela apuração das mesmas batidas. `CLAUDE.md:39,42,123,133` · `app/docs/LEIS.md:75` · `app/escala/utils.py:2284,2320` · `app/ponto/turnos.py:774` |
| **Todo leitor lê o mesmo número** | Com a mesma competência e o mesmo dia corrigido, comparar previsto e realizado na ata, na grade, no espelho, no calendário e no PDF. Para folha e TXT, comparar a mesma rubrica e o mesmo período na versão correspondente. Na guardada, comparar separadamente a leitura do devido e a fotografia do pago com os valores da Pauta. `app/docs/LEIS.md:60,85,86,125,154,156` · `app/escala/services/leitor_celula.py:350` · `app/folha/export.py:795` |
| **Exportada intocada no alcance da guarda** | No caso 5b, capturar todas as linhas de `FechamentoMensal` e `DiaPago` do escopo e o identificador, conteúdo e hash do TXT vigente. Aplicar a correção e exigir igualdade desses dados, mudança na célula e Pauta com os dois valores. No caso 5a, exigir preservação do conteúdo e hash do TXT anterior e substituição do vigente quando o export mudar. `app/docs/LEIS.md:125,155,156` · `app/ponto/services/dia_pago.py:481` · `app/folha/models.py:149,174` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:99,185` |
| **DIFF antes de gravar** | Em competência aberta, entregue fora da guarda e guardada, abrir a prévia e conferir o antes e o depois do dia. Comparar foto, célula, batidas e financeiro antes e depois de abrir e cancelar. Após confirmar, o resultado do dia deve corresponder à prévia nas mesmas condições. `app/docs/CORTES.md:657` · `app/docs/LEIS.md:155,156` |
| **As partes somam o total** | Nos casos financeiros com movimento, somar os dias da mesma versão por rubrica e conferir com o mensal correspondente, usando a precisão de cada campo. Na guardada, fazer a conferência de pago e devido com as respectivas fontes. `CLAUDE.md:39,42` · `app/docs/LEIS.md:125,154` · `app/ponto/services/dia_pago.py:473` |

### Perguntas de lei (1)

`lei: DESTINO DA FOTO QUANDO A CÉLULA EDITADA CONTRADIZ O PEDIDO` — No caso 8, o ato inteiro é recusado com motivo ou a foto pode ser corrigida com a edição humana prevalecendo no dia? O **CORTES da fatia** diz que a correção pontual alcança o dia, mas silencia sobre uma edição humana conflitante. A **L-020 / célula soberana** autoriza reescrever passado errado por cadastro, mas não decide se a foto pode ser gravada quando a célula preserva uma decisão humana. O **P13 e o aval da edição humana** identificam o ato que edita a célula. A **L-007 / escritor único** identifica a autoridade de escrita e exige trilha. **K6, L-092 e L-113** decidem entrega e consequência financeira. Nenhuma dessas regras fixa o destino da foto nesse conflito. `app/docs/CORTES.md:422,657` · `app/docs/LEIS.md:65,71,125,155,156` · `CLAUDE.md:124,131` · `app/docs/PROMPTS.md:1901`

## 03/12 13:04 · sessao a420953bd72f · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

**RESUMO** O corte define `competencia_ja_paga` por empresa, mês e ano como **TXT vigente ou cadastro ativo de pagamento externo**. A cópia ainda usa holerite para o marco `paga`, uma tupla manual para a guarda da 09 e apenas entrega para parte da cobrança e do fio. A troca precisa pousar inteira, com a 09 intacta e a 10/2026 das emp2/3/4 reconhecida como paga e recalculável pela L-113. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:577` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:37,1667–1670`

## 1. Censo

Usei só a árvore fornecida e o anexo. `git rev-parse HEAD` e `git grep` retornaram `not a git repository`. As linhas abaixo são da cópia no diretório do hash pedido. A correspondência criptográfica ao commit é **[nao verificado]**. [nao verificado]

```sh
git grep -n -w -E 'competencia_ja_paga|competencia_entregue|competencia_fechada_para_celula|competencia_do_dia_entregue|marcos_da_competencia|GUARDA_COMPETENCIA|ExportacaoDominio|PeriodoFechado|FechamentoMensal|Holerite' 01ad290eb24e77a923f05377f0197125be5226fe -- app bin
rg -n -w 'competencia_ja_paga|GUARDA_COMPETENCIA|marcos_da_competencia|empresas_exportadas_no_escopo|periodo_trancado|competencia_fechada' app -g '*.py' -g '!**/tests/**' -g '!**/migrations/**'
rg -n -w 'competencia_entregue|competencia_fechada_para_celula|competencia_do_dia_entregue|so_vigentes|anotar_vigencia|ExportacaoDominio' app -g '*.py' -g '!**/tests/**' -g '!**/migrations/**'
```

Cruzei os resultados com `PYTHONDONTWRITEBYTECODE=1 python3 -B - <<'PY'`, usando `ast.parse` nos `.py` de `app`, `ast.walk` em `Import`, `ImportFrom`, `Name`, `Attribute` e `keyword`, e resolvendo `asname` pelo escopo. Isso capturou, por exemplo, `_FM`, `_exp_no_escopo`, `_periodo_trancado`, `_trancada` e `_ce8b`. `app/ponto/janelas.py:83–87` · `app/folha/porta_export.py:348–350` · `app/ponto/views.py:1157–1158` · `app/chamados/models.py:2195–2197` · `app/chamados/management/commands/auditar_invariantes_chamados.py:894,920,936`

### Sítios indicados no anexo

| Sítio na cópia | Predicado e leitor | Diferença em relação ao corte |
|---|---|---|
| `app/ponto/services/fechamento.py:37,513,640–677,971–1003,1410–1424,1688–1700` | A guarda efetiva combina `(9, 2026)` com K6 por empresa. O recálculo em lote escolhe o caminho de travas pela tupla, reconfere a empresa na escrita, devolve o mensal gravado na leitura protegida e registra os bloqueios. Evento, botão, CLI e `fechamento_lido` passam pela porta. `app/ponto/services/fechamento.py:28–34,1896–1904` | A tupla é a seleção manual que o corte manda retirar. Guarda do gravado tem alcance próprio pela L-113 × DINHEIRO 2. `app/docs/BACKLOG.md:2415` · `app/docs/LEIS.md:156` |
| `app/ponto/management/commands/recalcular_fechamento.py:99–108,117–138` | O DRY imprime linhas da guarda sem K6 em empresa ativa. O apply delega ao serviço e usa a tupla diretamente para imprimir contador e condição de saída. Leitor é o operador do comando. | O relatório pode chamar o mês de guardado pelo calendário, enquanto a porta decide por empresa. `app/ponto/services/fechamento.py:55–72,1688–1700` |
| `app/chamados/services/fio.py:1291–1295,1307–1334,1533–1543,1621,1710` | A linha 1307 abre o contador de reuso. O veto compartilhado dá `None` se algum dia é desconhecido, `True` se algum dia tem K6 e `False` nos demais casos. Reuso, migração de data, cerca de escrita e coletor leem esse resultado. | Pagamento externo sozinho passa pelo ramo de dia conhecido sem entrega. Dia desconhecido continua com resposta própria. `app/chamados/services/vigia_fio.py:833–855` · `app/docs/BACKLOG.md:2415` |
| `app/chamados/models.py:338–357,375–395` e `app/chamados/services/fio.py:809–836,913–958` | `models.py:364` hoje é comentário de SQL. `_vivas_entre` só manda ao C6 a pergunta de competência com K6 `is False`, nos gates do chamado. `fio.py:815` hoje é comentário sobre materialização, cujo POST delega em `:836`. Na costura, o ramo que pode recusar exige destino terminal, K6 `is False` e pergunta viva pelo C6. Reapontamento e reuso leem a costura. `app/chamados/models.py:237,409,3448–3449` · `app/chamados/services/fio.py:1115` | Cadastro externo sozinho continua no lado aberto desses filtros. Fechamento e costura precisam trocar juntos a leitura de pagamento. `app/docs/CORTES.md:577` · `app/docs/RELATO.md:4303` |
| `app/folha/export.py:620,647–658,661–699,702–733` | As coordenadas antigas `620/658` hoje ficam na infraestrutura da trava de entrega. O K6 lê o último TXT válido e oferece o próprio registro. O K9 compõe K6 com holerite de lote publicado do próprio colaborador. Preview, comparação do TXT e guarda de célula consomem essas respostas. `app/folha/views.py:376–390` · `app/folha/export.py:760` · `app/ponto/management/commands/gerar_celulas.py:170–214` | K6 responde entrega. No K9, pagamento externo sozinho fica de fora, e holerite isolado já protege aquela célula por corte próprio. `app/docs/CORTES.md:422–423` · `app/docs/BACKLOG.md:2415` |
| `app/folha/services/vigia_txt.py:207–224,231–259,367` | Q1 enumera a última versão por tripla, trata revogação sem substituta como `INCOMPARAVEL` e usa `txt_vigente_x_gravado` para comparar. O pacote do vigia e o cron leem Q1. `app/folha/export.py:736–783` · `app/config/crons.py:1617–1624` | A comparação exige arquivo. Cadastro externo sozinho não produz hash ou linha de Q1. A fila FURO4 muda a fonte das faltas no TXT guardado. `app/docs/PROMPTS.md:3341` · `app/folha/export.py:844–848` |
| `app/ponto/portas/celula.py:218–221,251–254,272–285,619–625,845–847` | Regenerar, editar e reverter consultam janelas de K9. A regeneração tem abertura motivada via `apesar_da_lavra`. Geração de células, folgas e instrumentos também leem a mesma família. `app/ponto/management/commands/gerar_celulas.py:135–188` · `app/escala/folgas.py:336–351` · `app/escala/services/vigencia_impossivel.py:42` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82` | Falta a metade cadastral. Hoje a enumeração parte de TXT ou holerite, portanto trocar apenas o booleano deixaria de fora as triplas que só têm cadastro. A fonte exibida também vem do K9. `app/ponto/management/commands/gerar_celulas.py:170–188,210–214` |

### Sítios fora da lista

| Sítio | Predicado, leitor e diferença |
|---|---|
| **Marco `paga`** | `marcos_da_competencia` usa holerite de lote publicado por `empresa_folha`, com fallback para a empresa do colaborador. `pre_fechamento` lê os marcos e violações, e `marco_da_competencia` seleciona o rótulo mais adiantado. Pode dar falso com TXT vigente e verdadeiro só com holerite. `app/ponto/services/fechamento.py:1648–1685` · `app/folha/management/commands/pre_fechamento.py:72–74` |
| **Restauração, HE, retrato e instrumentos da guarda** | A restauração barra pela tupla sozinha. A porta de HE a usa para precedência da trava de entrega. `aplicar_09_corte_b`, `celula_veredito_velho` e `diff_reclassificar_partido` a usam para selecionar regime de ensaio. `retratar_exportada`, `diff_calculador` e `_feriado_no_mensal` leem a guarda composta, respectivamente para DiaPago, leitura do gravado e ramo de cálculo do TXT. Todos precisam acompanhar a retirada da tupla, com a distinção entre guarda e pagamento. `app/ponto/services/fechamento.py:1507–1508` · `app/ponto/portas/he.py:151–167` · `app/ponto/management/commands/aplicar_09_corte_b.py:184–192` · `app/ponto/management/commands/celula_veredito_velho.py:60–68` · `app/ponto/management/commands/diff_reclassificar_partido.py:69–80,240–245` · `app/ponto/services/dia_pago.py:481–493` · `app/ponto/management/commands/diff_calculador.py:98` · `app/folha/export.py:392,822,897,1138–1143` |
| **Fechada para batida, F6** | Janela da empresa e `FechamentoMensal.status in ('aprovado', 'exportado')` para aquele colaborador. Alimenta registro e inversão de batida, materialização e foto de folgas. Pode recusar em competência sem TXT e sem marca externa. O corte do BUG-PAR preserva F6 como condição própria. `app/ponto/janelas.py:75–89` · `app/ponto/registro_batida.py:157–159` · `app/ponto/services/flip_batida.py:37–38` · `app/chamados/services/materializacao.py:874–876` · `app/escala/management/commands/lavrar_foto_folgas.py:92–95` · `app/docs/CORTES.md:578` |
| **Tranca viva, K4/K7 e projeção por dia** | `PeriodoFechado.reaberto_em IS NULL` já tem leituras direta, booleana e por janela. Alimenta telas de tranca/reabertura, C20 e fechamento por lastro. Uma competência trancada sem TXT e sem marca pode estar trancada e ter `paga=False`. `app/ponto/services/fechamento.py:1591–1607` · `app/ponto/views.py:1059,1157–1158,1572` · `app/chamados/juizes.py:1088,1136,2243–2261` · `app/chamados/services/competencia_trancada.py:88–95,350` |
| **Última versão, histórico e regeneração do TXT** | `e_vigente`/`so_vigentes` elegem o último registro, inclusive se revogado. Recentes, histórico e Haiku usam essa resposta. No regenerador, a seleção de `velho` usa esse último registro, mas o comparador retorna nenhum `export_id` quando ele foi revogado sem substituta. A guarda de igualdade aborta antes de registrar a nova versão. O aviso de reexportação usa qualquer histórico, por desenho. `app/folha/models.py:120–137,174–200,203–226` · `app/folha/views.py:305–314,472–479,568–572` · `app/folha/haiku_export.py:65–75,136,160` · `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129` |
| **Cobrança, tarefa e alcance do fio** | `muda_a_folha` exclui da prévia e do envio pelo K6, via `_exp_no_escopo` equivalente e janela do chamado. A tarefa do dia carrega K6 em lote e o usa para suprimir extensões da tarefa do admin. Reconciliador, fábrica, emissão, vigia e backfill E4B leem janela + K6 para alcance, balde ou destino. São consumidores do mesmo fato, com consequências distintas. Onde a pergunta é se ainda há cobrança ou destino interno de ressuscitada, o caso pago fora fica do lado errado. `app/chamados/services/cobranca_folha.py:39–72` · `app/chamados/views_cobrar.py:84–107` · `app/chamados/services/tarefa_do_dia.py:281–296,372–379,608–624,661–664` · `app/chamados/reconciliador.py:878–895` · `app/chamados/services/fabrica_da_celula.py:225–231` · `app/chamados/services/disputa_emissao.py:1955–1973` · `app/chamados/services/vigia_fio.py:821–855` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:195,335,385` · `app/docs/CORTES.md:594` |
| **Políticas que hoje leem K6** | Autorização de HE usa K6 no ramo que devolve `exportada` e gera Pauta DP, com consumidores no POST e na prévia. Passivo validado confere K6 na classificação e sob trava para decidir REGEN/Pauta. Ponta pequena usa K6 para recusar, e o cron de HE só inclui a anterior enquanto sem K6. Esses leitores distinguem aberta de entregue, mas não veem pagamento externo. O efeito de cada troca deve seguir o corte do ato, inclusive o recálculo da 10. `app/ponto/services/autorizacao_he_periodo.py:113–118,286–302` · `app/ponto/views.py:770–784` · `app/templates/ponto/gestao_he_periodo_previa.html:31` · `app/chamados/services/passivo_validado.py:121–134,405–410,479–506` · `app/ponto/services/ponta_pequena.py:58–59` · `app/ponto/portas/he.py:386–398` · `app/ponto/services/he_pendente_lavrado.py:328–344` · `app/docs/PROMPTS.md:2967` |
| **Leitores de entrega efetiva** | K6 alimenta o carimbo do ranking, o aviso com registro, a trilha de recálculo em exportada, os instrumentos BUG-PAR/par-relâmpago e pautas específicas de entregue. `porta_export._exp_no_escopo` usa K6 para o universo de comparação de DiaPago. A pauta pago × devido hoje rotula sem K6 como aberta e toma o mensal gravado como pago. Para a 10 externa, o corte já especificou outro número para a lista ao DP: o DIFF antes/depois do recálculo. `app/folha/services/ranking_he.py:80–90` · `app/folha/views.py:376–390` · `app/ponto/services/fechamento.py:621–632` · `app/chamados/services/materializacao.py:803–842` · `app/ponto/services/par_relampago_na_lista.py:190–202` · `app/folha/porta_export.py:346–352,429–435` · `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:93–96` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–141` · `app/docs/RELATO.md:1008` |
| **Sonda legada e horizonte** | `bin/gate_cobranca.sh` fixa 09/2026 e conta registros brutos de TXT, holerite e FM aprovado/exportado para o placar. `cartorio.sem_adesao_no_horizonte` usa um horizonte de versão para conservar a foto até a 10. São medidas ou limites de alcance, com respostas próprias. `bin/gate_cobranca.sh:29–34,59–70` · `app/ponto/services/cartorio.py:276–313,316–340` |

## 2. Autoridade viva e fonte do juiz

- **Entrega** é K6, `app/folha/export.py:661–699`. A seleção do último registro por `(gerado_em, pk)` mora em `app/folha/models.py:120–137,192–226`. K6 exige que o eleito esteja sem invalidação e devolve o registro quando pedido. A revogação do último sem substituta derruba a entrega, sem ressuscitar o anterior. `app/docs/CORTES.md:422` · `app/folha/tests/test_k6_competencia_entregue.py:65–91`
- **Pagamento pelo corte** deve compor K6 com a marca externa efetiva da mesma tripla. `marcos_da_competencia['paga']` passa a consumir essa resposta. `['exportada']` já consome K6, `['aprovada']` lê FM, e `['trancada']` lê a tranca viva. Os estados de FM são `aberto`, `aprovado` e `exportado`. `app/docs/BACKLOG.md:2415` · `app/ponto/services/fechamento.py:1662–1674` · `app/ponto/models.py:401–413`
- **Célula e dinheiro** têm condições adicionais escritas. O K9 deve incorporar a resposta de pagamento à leitura da célula e conservar a proteção do holerite individual. A guarda monetária tem seleção própria e a L-113 prevalece fora dela. Para a 10 sem TXT, o corte posterior manda recalcular e listar a diferença para o DP. `app/docs/CORTES.md:423` · `app/docs/LEIS.md:155–156` · `app/docs/PROMPTS.md:2967` · `app/docs/RELATO.md:1008`

## 3. Cadastro de pagamento externo

A busca na cópia não encontrou model, campo, migration ou tela para marcar pagamento externo. `ExportacaoDominio`, `FechamentoMensal`, `PeriodoFechado` e `Holerite` guardam fatos diferentes. O admin de folha está vazio e o admin de ponto registra outros modelos. Existência de cadastro externo em produção **[nao verificado]**. `app/folha/models.py:75–118` · `app/ponto/models.py:401–413,923–950` · `app/holerite/models.py:103–139` · `app/folha/admin.py:1–2` · `app/ponto/admin.py:1–48`

Faltam o model em `models/`, com um estado efetivo por empresa/mês/ano, a migration de esquema e a carga inicial das competências anteriores a 09/2026 de todas as empresas. A tela do admin precisa marcar e desfazer pela mesma porta, com usuário, antes, depois e motivo. Já existe infraestrutura de auditoria para esses dados. O registro de 10/2026 das emp2/3/4 é ato pela tela no pouso, com ensaio prévio na sombra usando o cadastro real. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:577` · `app/docs/LEIS.md:64–65` · `app/core/models.py:285–307` · `app/core/auditoria.py:8–22`

## 4. Colisões por arquivo

| Arquivo | Colisão registrada |
|---|---|
| `app/chamados/services/fio.py` | **E4C-F5-82-FALTA** disputa eleição, cartão e POST; a linha da obra manda esperar F5 em voo. O registro da cópia ainda aponta bloqueio de desenho mesmo após a inteira. **FIO-DUP** precede esta obra, com sobreposição confirmada em `app/chamados/models.py` no gate e na lista de perguntas de origem/destino. Hunk direto de FIO-DUP em `fio.py` **[nao verificado]**. A ordem incorporada pela 0950 é FIO-DUP → PERGUNTA-DUPLICATA-1110 → esta obra, depois da E4C-F5-82. `app/docs/BACKLOG.md:1963–1964,2155,2189,2415` · `app/docs/RELATO.md:18,36,82,189,194` |
| `app/folha/fora_da_folha.py` | Ordem registrada **OS6 → RAIOX C4 recomposta → DESLIGADOS c5**. O ponto comum é `dias_que_seguram`, que expõe retidos, dias e o contador `desligados_retidos`. O último desenho preserva a chave e restringe a contagem ao universo com dias. A RAIOX da cópia ainda deriva a matriz por `furos_por_dia` e recorte de demissão. `app/docs/BACKLOG.md:1964` · `app/docs/RELATO.md:25,71,201,209` · `app/folha/fora_da_folha.py:124–183` · `app/folha/views.py:613–643` |
| `app/ponto/services/veredito_celula.py` e `app/ponto/janelas.py` | **RESOLVER-PASSA-NA-FRENTE** cruza a porta do ato, a escrita de ausência, a tranca e a data. O delta registrado em `veredito_celula.py` usa o recorte da tranca e a data civil da porta. `janelas.py` é a dependência de competência e F6. Hunk direto de RESOLVER em `janelas.py` **[nao verificado]**. O aviso de ausência em entregue consulta K6 pelo corte do FURO4. `app/ponto/services/veredito_celula.py:216–232,336–364` · `app/ponto/janelas.py:60–89` · `app/docs/RELATO.md:117,120` · `app/docs/BACKLOG.md:2109` · `app/docs/PROMPTS.md:3341` |

## 5. Casos RED pela regra

São cenários de teste especificados para a obra. Execução dos REDs do juiz novo **[nao verificado]**. [nao verificado]

| Cadastro e competência | O leitor deve responder |
|---|---|
| **Emp2, 09/2026**, TXT vigente, sem marca externa e sem holerite | `competencia_ja_paga=True`, `marcos['paga']=True`, K6 retorna o TXT. Com a seleção da guarda da 09 efetiva, a leitura do recálculo fornece o gravado. `app/docs/BACKLOG.md:2415` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:659–672` |
| **Emp2, 10/2026**, marca externa ativa, sem TXT | `paga=True`, `entregue=False`. A ressuscitada vai à lista textual do DP. O recálculo da 10 segue pela L-113. Desfeita a marca, com trilha e ainda sem TXT, `paga=False`. Repita para emp3/4 e use outra empresa sem marca como controle de isolamento. `app/docs/CORTES.md:577,594` · `app/docs/PROMPTS.md:2967` |
| **Emp2, 11/2026**, sem TXT e sem marca | `paga=False` e `entregue=False`. A ressuscitada fica com o admin. Em controles separados, FM aprovado aciona F6, e holerite individual publicado aciona K9, com `paga=False` nos dois. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:423,594` · `app/ponto/janelas.py:75–89` |
| **Emp2, 09/2026**, última exportação revogada, sem substituta e sem marca | `paga=False`, K6 sem registro, Q1 `INCOMPARAVEL`. Ao registrar um novo TXT válido, K6 retorna o novo, `paga=True` e a versão anterior permanece no acervo. Com marca externa ativa, `paga=True` mesmo no intervalo sem TXT. Exercitar também o regenerador, cuja guarda atual de IDs barra o caso revogado antes do registro. `app/folha/tests/test_k6_competencia_entregue.py:72–91` · `app/folha/services/vigia_txt.py:215–224` · `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129` · `app/docs/BACKLOG.md:2415` |
| **Qualquer empresa, 08/2026**, carga inicial ativa e sem TXT | `paga=True` pelo cadastro. Controle de borda em 09/2026, outra tripla sem cadastro e sem TXT, `paga=False`. `app/docs/BACKLOG.md:2415` · `app/docs/PROMPTS.md:2416` |
| **09/2026 guardada**, ausência criada ou aprovada depois da entrega | A montagem lê a falta congelada e o ato gera aviso ao DP com os dois números. A cópia hoje monta o bloco de faltas pelas datas vigentes da janela. `app/docs/PROMPTS.md:3341` · `app/folha/export.py:169–185,844–848` · `app/ponto/services/ausencia.py:262,1057,1112–1125` |

## 6. Fatias e impacto

1. **Preparar cadastro, juiz e REDs no mesmo conjunto de entrega.** Cobrir a carga histórica, o ato reversível da 10, as duas origens do `True` e o lote de leitores por empresa/competência. A classificação paga alimenta os marcos. Entrega, aprovação, tranca e proteção individual continuam disponíveis para os leitores desses fatos. `app/docs/BACKLOG.md:2415` · `app/docs/CORTES.md:422–423,577` · `app/ponto/services/fechamento.py:1662–1685`
2. **Trocar a espinha inteira antes do pouso.** Migrar juntos o veto/reuso do fio, o gate de `models.py`, a costura, a tarefa, a cobrança e os leitores de célula que precisam perceber o cadastro. Medir por tripla, chamado com destino e colaborador afetado, incluindo janelas cujo único fato é a marca externa. Em 10/2026 emp2/3/4, usar **1.134 chamados vivos** e **620 colaboradores** como referências do anexo e registrar a diferença observada na sombra. Quantidades atuais por leitor, por emp

[truncado em 20000 de 21797 caracteres]

## 03/12 13:03 · sessao 66b9ee72bdd8 · PISTA3-NA-ESTEIRA · construtor · origem=Code

RESUMO — Alterei apenas o texto do `OK` em `bin/tests/test_suite_rota_pista.sh:530`. O selo de pouso retornou rc 0. `bin/tests/test_suite_pouso_na_pista.sh:1207`

| Item | Sítio | rc |
|---|---|---|
| Checagem de sintaxe com `bash -n` | `bin/tests/test_suite_rota_pista.sh:1–531` | 0 |
| Emissão isolada do novo `OK` | `bin/tests/test_suite_rota_pista.sh:530–531` | 0 |
| Selo de rota completo | `bin/tests/test_suite_rota_pista.sh:145–147,427` | [nao verificado] |
| Selo de pouso completo | `bin/tests/test_suite_pouso_na_pista.sh:1002–1207` | 0 |
| `git diff --check` | `bin/tests/test_suite_rota_pista.sh:530` | 0 |

A execução integral do selo de rota cria `.gitignore` e roda `git commit` na árvore temporária, operações proibidas nesta volta. `bin/tests/test_suite_rota_pista.sh:145–147,427`

O diff preserva cabeçalho, asserções, mutantes, condição e `exit`. RED novo é n/a para a alteração de texto. `bin/tests/test_suite_rota_pista.sh:1–531`

```text
 bin/tests/test_suite_rota_pista.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

```diff
diff --git a/bin/tests/test_suite_rota_pista.sh b/bin/tests/test_suite_rota_pista.sh
index 60a0122ca..2d8e3aaac 100755
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -530 +530 @@ _mutante recorte_de_pouso_vai_a_pista 'in 0:pouso*) _rota_vm' 'in 0:pousoXX*) _r [nao verificado]
-[ "$falhou" = 0 ] && echo "test_suite_rota_pista: OK -- --dir com recorte, a inteira pre-opus ou a inteira de pouso (certificada) vai a pista (pede/espera/log do mesmo id, sem trava; rc remoto 3 ou 75 vira 1), --seco nao fala com a pista nem com a trava, o resto vai a trava com ROTA VM, e no recorte e no pre-opus o aceite nao cai na VM" || echo RED [nao verificado]
+[ "$falhou" = 0 ] && echo "test_suite_rota_pista: OK -- Com --dir, o recorte sem motivo de pouso e a inteira pre-opus vao a pista, onde o rc remoto 3 ou 75 vira 1. A inteira de pouso vai a pista e so e verde pelo certificador. --seco nao fala com a pista nem com a trava. Chamada sem --dir, REGUA_DB e flag depois de -- vao a trava sem falar com a pista. A inteira com motivo invalido sai com rc 2 antes da pista e da trava." || echo RED [nao verificado]
```

```text
Corrige a mensagem de sucesso do selo de rota

OBRA: PISTA3-NA-ESTEIRA
LEI-AKITA: origem=bin/tests/test_suite_rota_pista.sh:530, testemunha=as assercoes do proprio selo, RED=n/a (texto), quem-mais-le=ninguem le a frase, juizes novos=0, padrao=n/a (instrumento).
```

## 03/12 13:02 · sessao f7e80f489cee · - · - · origem=Ronald (tmux)

O censo encontrou três decisões próprias sobre pagamento ou proteção do gravado. `GUARDA_COMPETENCIA` exige a tupla fixa `(9, 2026)` e entrega vigente, `marcos_da_competencia()['paga']` exige holerite de lote publicado por empresa, e K9 exige entrega vigente ou holerite de lote publicado do próprio colaborador. Nenhuma incorpora o cadastro externo previsto. `app/ponto/services/fechamento.py:37,1662-1674,1688-1700`; `app/folha/export.py:702-733`; `app/docs/BACKLOG.md:2415`.

- K6 é a autoridade existente para entrega. Usa a última exportação por `(gerado_em, pk)`, exige `invalidada_em` nulo e pode devolver o registro que sustenta a resposta. O juiz de paga pode compor K6 com o cadastro externo. A lei de K9 preserva o holerite como resposta sobre o papel que chegou à pessoa. `app/folha/export.py:661-699`; `app/folha/models.py:192-226`; `app/docs/CORTES.md:423,577`.
- A guarda por tupla aparece também na restauração do gravado, na ordem de travas da HE, no ramo histórico do TXT, no retrato de DiaPago e em comandos de ensaio. O enumerador de janelas de célula só visita triplas com exportação ou holerite e precisa conhecer a nova fonte, inclusive para edição, reversão e descrição da origem do bloqueio. `app/ponto/services/fechamento.py:513,1507`; `app/ponto/portas/he.py:157-163`; `app/folha/export.py:1138-1143`; `app/ponto/services/dia_pago.py:484-491`; `app/ponto/management/commands/aplicar_09_corte_b.py:187`; `app/ponto/management/commands/celula_veredito_velho.py:62`; `app/ponto/management/commands/diff_reclassificar_partido.py:75`; `app/ponto/management/commands/gerar_celulas.py:170-214`; `app/ponto/portas/celula.py:619,845`.
- A guarda F6 em `janelas.py` toma `FechamentoMensal.status` aprovado/exportado como condição para recusar ajustes de batida. Seus leitores são registro institucional, flip, testemunha da materialização e lavra da foto de folgas. O corte de folga de 03/12 especifica a mesma porta em qualquer competência e consequências de entrega pelo K6/L-113. `app/ponto/janelas.py:75-89`; `app/ponto/registro_batida.py:147-161`; `app/ponto/services/flip_batida.py:37-40`; `app/chamados/services/materializacao.py:862-879`; `app/escala/management/commands/lavrar_foto_folgas.py:92-95`; `app/docs/CORTES.md:657`.
- O comando de regeneração seleciona a linha mais recente mesmo revogada, mas confere se o K6 retornou o mesmo ID. Se a última linha estiver revogada e sem substituta, K6 devolve `None` e o comando recusa antes de registrar. O RED pode exigir que uma substituta vigente volte a contar como paga e distinguir essa resposta da limitação do comando atual. `app/folha/management/commands/regerar_txt_dominio.py:74-76,111-127`; `app/folha/export.py:693-699,760-763`; `app/folha/tests/test_k6_competencia_entregue.py:72-91`.
- FIO-DUP está confirmado em `chamados/models.py`; toque direto do FIO-DUP em `fio.py` [nao verificado]. O relato distingue a parte de FIO-DUP em `models.py` da E4C em `fio.py`. A ordem de pouso registrada para `fora_da_folha.py` é OS6, RAIOX C4 e DESLIGADOS. O relato registra mudança de RESOLVER em `veredito_celula.py`; alteração direta em `janelas.py` [nao verificado]. `app/docs/RELATO.md:63,120,189,194`; `app/docs/BACKLOG.md:1963-1964`.

Busca feita com `rg -n -w` e `python3 -B` sobre AST, restaurando aliases de `ImportFrom`, `Import`, `Assign` e `NamedExpr`. A confirmação criptográfica do SHA é [nao verificado], pois a cópia fornecida não tem metadados Git.

## 03/12 13:01 · sessao 7ec13bd71a09 · - · - · origem=Ronald (tmux)

A cópia permite localizar as decisões e colisões. A correspondência criptográfica ao SHA é [nao verificado], pois `git rev-parse HEAD` encontrou uma cópia sem `.git`.

**Colisões por arquivo**

- `app/chamados/services/fio.py` compartilha com E4C-F5-82-FALTA a eleição do cartão e o cálculo do botão. A ordem preserva FIO-DUP → PERGUNTA-DUPLICATA-1110 → COMPETENCIA-PAGA, depois da E4C-F5-82. O registro aponta o delta FIO-DUP para o gate em `chamados/models.py` e a lista compartilhada com o reconciliador. Hunk direto de FIO-DUP em `fio.py` [nao verificado]. `app/chamados/services/fio.py:120,136,509–511`, `app/docs/BACKLOG.md:1963–1964,2155,2189,2415`, `app/docs/RELATO.md:18,82,189,191,194`.
- `app/folha/fora_da_folha.py` é compartilhado por OS6, RAIOX C4 e DESLIGADOS c5. A ordem é OS6 → RAIOX recomposta → DESLIGADOS. A RAIOX consome `dias_que_seguram`; a última decisão de DESLIGADOS preserva a chave `desligados_retidos` e restringe a contagem a desligados que têm dias em `_por_colab`. `app/folha/fora_da_folha.py:124–183`, `app/docs/BACKLOG.md:1964`, `app/docs/RELATO.md:25,71,201,209,18119`.
- `app/ponto/services/veredito_celula.py` é a porta do ato, com escrita e trilha. RESOLVER c2 recorta a tranca por `trechos_do_resolver`/`marcos_da_competencia` e usa `_so_a_data`; mantém o aviso do FURO4 por K6. Em `app/ponto/janelas.py`, F6 usa janela da empresa e `FechamentoMensal.status`; o delta direto de RESOLVER em `janelas.py` é [nao verificado]. `app/ponto/services/veredito_celula.py:216–232,351–364`, `app/ponto/janelas.py:75–89`, `app/docs/RELATO.md:117,120`, `app/docs/PROMPTS.md:3341,3406`.

**Impacto e separação dos predicados**

- Paga fora e TXT entregue têm respostas diferentes em 10/2026 emp2/3/4. O corte de 25/11 manda recalcular a 10 pela L-113, mandar o devido ao DP e preservar a proteção da 09. Implantar o cadastro com o passado anterior a 09/2026 e a 10, testar/medir o impacto 1.134 chamados e 620 colaboradores, trocar as famílias sem pouso parcial, e aplicar o cadastro pela tela com trilha. O efeito em outros universos é [nao verificado]. `app/docs/BACKLOG.md:2415`, `app/docs/CORTES.json:1879`, `app/docs/RELATO.md:4275,4303`, `app/docs/LEIS.md:155–156`, `app/docs/PROMPTS.md:2967,2970`.
- Preserve a pergunta de K9 sobre holerite publicado como proteção da célula por colaborador. Seu enumerador precisa incluir as triplas cujo único fato de pagamento seja o cadastro para que a nova entrada seja consultada. preserve o arquivo e a vigência pelo K6 onde o consumidor precisa de TXT/hash. `app/folha/export.py:661–733`, `app/ponto/management/commands/gerar_celulas.py:170–182`.
- FURO4 já tem lei: falta congelada no TXT de guardada e aviso DP com dois números ao criar/aprovar ausência em entregue. O TXT atual lê a ausência vigente e o vigia classifica a célula atual. `app/docs/PROMPTS.md:3341`, `app/docs/BACKLOG.md:2415`, `app/folha/export.py:169–185,844,1129`, `app/folha/services/vigia_txt.py:225–244`.
- Revogação sem substituto dá falsa entrega por K6, mas a propriedade `e_vigente` seleciona o mais recente mesmo revogado. As telas e Haiku expõem esse rótulo. O comando de regenerar seleciona o anterior pela propriedade e recusa quando o K6 retorna `export_id=None`. Quando um novo válido existe, K6 lê o novo e o antigo mantém a trilha e a cópia. `app/folha/export.py:693–699`, `app/folha/models.py:121–170,192–225`, `app/folha/views.py:474,569–572`, `app/folha/haiku_export.py:65–75`, `app/folha/management/commands/regerar_txt_dominio.py:74–76,111–129`.

Se a retirada da tupla eliminar a própria fonte da proteção seletiva, a pergunta residual é de onde ler o escopo dessa proteção. A L-113 x DINHEIRO 2 manda preservar a seleção, a decisão posterior exclui 10 e o BACKLOG manda retirar a tupla manual. O conjunto de competências pagas sozinho não distingue as três regras. `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:2967`, `app/docs/BACKLOG.md:2415`.

## 03/12 13:00 · sessao 7ee1c53f4b18 · - · - · origem=Ronald (tmux)

O corte de pagamento está em `app/docs/BACKLOG.md:2415`. O juiz deve consultar o K6, `competencia_entregue`, e a marca efetiva do cadastro por empresa, mês e ano. O K6 consulta a última exportação pela ordem `(gerado_em, pk)` e exige `invalidada_em IS NULL`. A revogação da última sem substituta deixa a competência sem entrega, ainda que haja versões anteriores. `app/folha/export.py:661–699` `app/folha/models.py:192–226`

- `marcos_da_competencia['paga']` hoje consulta holerite de lote publicado, por `empresa_folha` ou pela empresa do cadastro como fallback. `['exportada']` já consulta K6. `['aprovada']` consulta `FechamentoMensal.status` aprovado/exportado. O status individual tem `aberto`, `aprovado` e `exportado`; a tranca K4/K7 consulta `PeriodoFechado.reaberto_em IS NULL`. `app/ponto/services/fechamento.py:1591–1607,1648–1685` `app/ponto/models.py:401–413`
- K9 combina K6 com holerite publicado do próprio colaborador. A condição do holerite tem corte próprio, referente ao papel que chegou à pessoa, e deve continuar distinta da resposta de pagamento. `app/folha/export.py:702–733` `app/core/juizes.py:341–360`
- A guarda de dinheiro combina a tupla manual `(9, 2026)` com K6. A L-113 permite recálculo de exportadas fora da guarda e o corte de 25/11 trata 10/2026 paga fora, sem TXT, pela L-113 e lista ao DP. O precedente de ampliar a guarda a todas as exportadas foi superado. `app/ponto/services/fechamento.py:37–51,1688–1700` `app/docs/LEIS.md:155–156` `app/docs/PROMPTS.md:2967` `app/docs/RELATO.md:1079`

Não localizei model, campo ou tela de pagamento externo. Os pontos consultados de admin são `app/folha/admin.py:1–2` e `app/ponto/admin.py:1–48`. A busca lexical por `competencia_ja_paga` e pagamento externo no código retornou somente comentários sobre o fato. `app/ponto/services/fechamento.py:585` `app/ponto/services/cartorio.py:298–313` `app/ponto/management/commands/passivo_disputa_retro.py:34–38`

O corte requer cadastro por tripla, migration, tela admin que permita marcar e desfazer pela mesma porta, trilha de usuário, antes, depois e motivo. A trilha pode usar a infraestrutura existente. A carga abrange competências anteriores a 09/2026 de todas as empresas, e o pouso prevê a marcação de 10/2026 das empresas 2, 3 e 4 na tela. `app/docs/BACKLOG.md:2415` `app/docs/CORTES.md:577` `app/docs/LEIS.md:64–65` `app/core/models.py:285–307` `app/core/observ.py:94–106,137–141`

Casos pela regra, em fixtures:

| Cadastro e competência | Resultado do leitor |
|---|---|
| Emp2, 09/2026, TXT vigente, sem marca e sem holerite | Paga. `app/docs/BACKLOG.md:2415` `app/folha/tests/test_k6_competencia_entregue.py:65–70` |
| Emp2, 10/2026, marca efetiva e sem TXT | Paga; K6 responde sem entrega. Desfeita a marca, deixa de ser paga se continuar sem TXT. `app/docs/CORTES.md:577` `app/folha/export.py:693–699` |
| Emp2, 11/2026, sem marca nem TXT, FM aprovado ou holerite isolado | Paga = falso; aprovação e holerite são fatos distintos. `app/docs/BACKLOG.md:2415` `app/ponto/services/fechamento.py:1663–1670` |
| Emp2, 09/2026, último TXT revogado sem marca; depois nova exportação vigente | Paga = falso após revogar, verdadeiro com a substituta. Com marca externa efetiva, a revogação não muda o resultado de paga. `app/docs/BACKLOG.md:2415` `app/folha/tests/test_k6_competencia_entregue.py:72–91` |
| Pergunta ressuscitada cujo dia é pago fora ou entregue, comparada à de competência aberta | Primeiro caso vai à lista textual do DP; segundo fica com o admin, que pode resolver ou cobrar. `app/docs/CORTES.md:594` |

Censo adicional de consumidores que podem confundir entrega com pagamento: autorização de HE consulta K6 para disparar Pauta DP. A pauta pago × devido recusa sem K6 como aberta e usa FM gravado como pago, portanto não prova o valor externo. O passivo validado consulta K6 para decidir REGEN e Pauta DP. `app/ponto/services/autorizacao_he_periodo.py:113–118,286–296` `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121–141` `app/chamados/services/passivo_validado.py:121–134,405–410,479–506`

A confirmação criptográfica do SHA ficou `[nao verificado]`: a pasta fornecida não possui metadados Git acessíveis.

## 03/12 12:58 · sessao ccc23ffe54f7 · FIO-DUP · construtor · origem=Code

**RESUMO — Retirada a única entrada pedida. O selo deu rc 1 com a linha e rc 0 após a retirada.** `app/core/tests/testes_sem_relogio.txt:90`, `app/core/tests/test_selo_teste_sem_relogio.py:72`

| item | sitio | RED | rc |
|---|---|---|---|
| Selo com a entrada | `app/core/tests/test_selo_teste_sem_relogio.py:74` | Mutante: manter a linha removida. Só `test_a_lista_so_encolhe` falhou e apontou a entrada obsoleta. | 1 |
| Selo após a retirada | `app/core/tests/test_selo_teste_sem_relogio.py:66` | Os três testes passaram. | 0 |
| `chamados.tests.test_fio_disputa_resolvido` | `app/chamados/tests/test_fio_disputa_resolvido.py:23` | Execução depende de banco. | [nao verificado] |

Os dois retornos do selo vieram das asserções originais, executadas com `unittest.TestCase` em memória porque o Django estava indisponível. O selo verifica a entrada individual e o placar também lê o arquivo para contar as entradas. `app/core/tests/test_selo_teste_sem_relogio.py:18`, `app/core/tests/test_selo_teste_sem_relogio.py:62`, `bin/placar_code.sh:458`

```text
OBRA: FIO-DUP

Retira a entrada obsoleta de test_fio_disputa_resolvido da lista de testes sem relógio. [nao verificado]

LEI-AKITA (origem=app/core/tests/testes_sem_relogio.txt:90, testemunha=core/tests/test_selo_teste_sem_relogio.py, RED=test_a_lista_so_encolhe, quem-mais-le=so o selo, juizes novos=0, padrao=n/a (instrumento))
```

## 03/12 12:57 · sessao c71b1004b153 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

RESUMO — c7 aplicada em três arquivos de teste. As 18 ocorrências de fixtures e do selo passaram localmente. O col476 publicou o Plano de Folgas na projeção em memória. Os quatro testes com banco e o `--only` completo ficam [nao verificado]. (`test_e3_degrau_dono_e_porta.py:365,636,757`, `test_retrato_por_que_por_dia.py:565–674`, `test_raiz_disputa_col476.py:119–148`) [nao verificado]

| item | sitio | antes | depois | rc |
|---|---|---|---|---|
| Fixtures C | `test_e3_degrau_dono_e_porta.py:365,636,757` | Nove `AttributeError` por falta de `_cels` | Três adições de `_cels={}`. Os seis métodos que cobrem as nove ocorrências passaram. | `1 → 0` |
| Col476 B | `test_raiz_disputa_col476.py:119–148,198–270` | `nada`, sem porta | `admin / porta_acao / plano_folgas` para 25/10, com as asserções FD preservadas. | Projeção `0`; clique e POST [nao verificado] |
| Selo AST B | `test_retrato_por_que_por_dia.py:565–674,1050–1061,1088–1095` | `motivo` caía em `FORMA NAO RESOLVIDA` | O scanner segue a atribuição e os retornos textuais do helper. A fonte real emite `sem_celula` e os sete códigos do modelo. Os 57 testes extraídos passaram. | `1 → 0` | [nao verificado]
| RED novo | `test_retrato_por_que_por_dia.py:1178–1194` | O scanner antigo rejeita a atribuição válida. | O teste exige `SEM ROTULO` para o literal novo e `FORMA NAO RESOLVIDA` para o retorno computado. O mutante que lê apenas o último `return` omite o literal e derruba o teste. | RED `1`, GREEN `0`, MUT `1` | [nao verificado]
| MORDE | `test_retrato_por_que_por_dia.py:547–552,1103–1125,1178–1363,1392–1395,1443–1447,1478–1485` | Mutações definidas pelos controles | Os 42 controles passaram. As sondas com as mutações em memória reprovaram nas asserções correspondentes. | Controles `0`, mutantes `1` |
| RED_base `90cc0adb0` | `test_os6_fio_unico_sem_banco.py:157–162,173–198` | Produção c5 com os testes da cópia c7 | Quatro falhas de asserção em três métodos, cobrindo o fio em duas datas, o bloqueio e o destino legado. | `1` em memória |

Reproduzi em memória cinco mutações da c6, todas com `rc 1` no alvo:

| item | sitio | antes | depois | rc |
|---|---|---|---|---|
| Fio único | `tarefa_do_dia.py:774–782`, `test_os6_fio_unico_sem_banco.py:159` | Publicação administrativa | Suprimir a publicação devolve `colab` e `nada` onde se espera `admin`. | `1` |
| Seletor da indefinida | `portas_retencao.py:49–52`, `test_os6_fio_unico_sem_banco.py:159` | Seletor da tela | Trocar o seletor por `True` provoca as mesmas duas falhas. | `1` |
| Escritor | `cartorio.py:1908–1911`, `test_os6_lastro_sem_banco.py:39` | Ata com `[41, 42]` | Suprimir a gravação retira `chamados_acusadores` da ata. | `1` |
| Propagador | `export.py:1410–1413`, `test_os6_lastro_sem_banco.py:62` | Dia retido com `(41, 42)` | Forçar `()` elimina os IDs da saída. | `1` |
| Legado | `portas_retencao.py:251–257`, `test_os6_fio_unico_sem_banco.py:194–198` | Link de ausência para o colaborador da linha | Esvaziar os destinos gravados faz a sonda receber “Validar no fio” em vez de “Conferir ausência”. | `1` |

A execução de `manage.py test` parou no import de `django.core`, com `rc 1`. O recorte de cópia por `suite.sh --only` usa `ssh`. O GREEN integral e a certificação pelo Code e pelo opus ficam [nao verificado]. (`manage.py:9–16`, `bin/suite.sh:320–329`)

```text
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO

Alinha as fixtures e o selo de rótulos ao fio publicado pela tarefa do dia [nao verificado]

LEI-AKITA (origem=chamados/services/tarefa_do_dia.py:774–782, testemunha=folha/tests/test_raiz_disputa_col476.py:119–148 e folha/tests/test_retrato_por_que_por_dia.py:1178–1194, RED=scanner anterior e mutante que lê apenas o último retorno rc 1 em memória e RED_base 90cc0adb0 rc 1 em memória, quem-mais-le=folha/fora_da_folha.py:70–83 e chamados/services/vigia_fio.py:391, juizes novos=0, padrao=juiz unico)
```

## 03/12 12:49 · sessao 33ae9c512174 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

RESUMO (A=0 B=13 C=9) — 22 ocorrências no GREEN, contando cada subteste caído. `placar.txt:31`, `GREEN_c6.log:32–688`.

**C.** Os nove erros vêm de três fixtures sem banco que chamam `tarefa` com um `SimpleNamespace` sem `_cels`. A carga real inicializa esse atributo, e a c6 o lê para localizar a célula do dia. A correção é acrescentar `_cels={}` às três fixtures, que simulam dias sem célula. `test_e3_degrau_dono_e_porta.py:363–369,634–639,755–760`, `tarefa_do_dia.py:565–566,774–779`, `turnos.py:3062–3073`.

**B, col476.** O dublê de `relavra` sempre publica `fio='nada'`, `rota=None` e `acao=None`. Pela c6, essa entrada dá `sem_acao_disponivel` para o dia passado. Para testar o Plano de Folgas, o dublê deve publicar a saída da tarefa para a célula indefinida 6×1: `fio='admin'`, `rota='porta_acao'`, `acao='plano_folgas'`. A asserção do balde exige `admin`, e a do botão exige `escala:plano_folgas` para o dia retido. `test_raiz_disputa_col476.py:96–102,119–147`, `fora_da_folha.py:70–91`, `retrato_folha.py:230–231,523–530`, `tarefa_do_dia.py:774–782`, `portas_retencao.py:14–30,49–52,117–121,164–167`.

**B, selo AST.** O scanner reconhece o literal e a concatenação inline. A c6 agora atribui `motivo_do_veredito_retido(c, protestos)` a `motivo` e passa essa variável a `_retem`. A correção comum é resolver essa atribuição no AST, seguir o retorno textual do helper e expandir `CelulaDia.VEREDITOS_ACUSAM`, preservando o diagnóstico para formas desconhecidas. O conjunto esperado tem oito códigos: `sem_celula` e os sete `espelho_…`. `test_retrato_por_que_por_dia.py:565–601,977–988,1015–1022`, `export.py:1355–1374,1422–1431`, `escala/models.py:1780–1781`.

| Teste | Classe | Sítio | Correção | [nao verificado]
|---|---|---|---|
| `test_M8_lote_so_sem_dono_uma_chamada_por_colab_memo_e_agora` | C | Fixture em `test_e3_degrau_dono_e_porta.py:634–639`. `AttributeError` em `GREEN_c6.log:43–49`. | Acrescentar `_cels={}` ao dublê do lote. |
| `test_tarefa_publica_o_app_pelas_pendentes_da_carga` | C | Fixture em `test_e3_degrau_dono_e_porta.py:363–369`. `AttributeError` em `GREEN_c6.log:63–69`. | Acrescentar `_cels={}` ao dublê das pendentes. |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=False`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:79–88`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_M8_carga_inteira_nao_engole_relogio` (`turno_aberto=True`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:98–107`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_falha_capturada_da_folha_nao_vira_negativa_certa` | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:121–130`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_falha_real_do_contexto_e_None_e_tarefa_nao_sei` | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:144–153`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_oferta_sim_nao_e_desconhecida_sao_tres_respostas` (`oferta=True`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:163–172`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_oferta_sim_nao_e_desconhecida_sao_tres_respostas` (`oferta=False`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:182–191`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_oferta_sim_nao_e_desconhecida_sao_tres_respostas` (`oferta=None`) | C | Fixture em `test_e3_degrau_dono_e_porta.py:755–761`. `AttributeError` em `GREEN_c6.log:201–210`. | Acrescentar `_cels={}` ao helper `carga`. |
| `test_RED_col476_admin_lanca_fd_pelo_controle_oferecido_pelo_retrato` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,223`. `GREEN_c6.log:231–246`. | Publicar `admin / porta_acao / plano_folgas` na tarefa do dublê para alcançar a verificação do controle FD. |
| `test_controle_col476_competencia_anterior_recusa_o_lote_e_conserva_a_prova` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,179,241`. `GREEN_c6.log:269–287`. | Publicar `admin / porta_acao / plano_folgas` para alcançar a asserção de recusa do lote em `test_raiz_disputa_col476.py:242–246`. |
| `test_controle_col476_lote_corrente_remove_a_causa_das_quatro_vivas` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,179,232`. `GREEN_c6.log:304–322`. | Publicar `admin / porta_acao / plano_folgas` para alcançar a asserção de gravação de FD em `test_raiz_disputa_col476.py:232–234`. |
| `test_dp_padrao_abre_o_plano_mas_nao_pode_editar_escalas` | B | `dono_da_linha == 'admin'` em `test_raiz_disputa_col476.py:140,259`. `GREEN_c6.log:339–354`. | Publicar `admin / porta_acao / plano_folgas` para alcançar as asserções de acesso e permissão em `test_raiz_disputa_col476.py:260–266`. |
| `test_MORDE_codigo_faltante_e_NOMEADO` | B | `assertIn` em `test_retrato_por_que_por_dia.py:1031–1032`. `GREEN_c6.log:371–380`. | Resolver a emissão pelo helper. Ao tirar `espelho_cobrado` do mapa, o diagnóstico esperado é `SEM ROTULO: espelho_cobrado`. |
| `test_MORDE_rotulo_cru` | B | `assertIn` em `test_retrato_por_que_por_dia.py:1050–1052`. `GREEN_c6.log:394–403`. | Resolver `espelho_furo` como código emitido. Com o rótulo adulterado, o esperado é `ROTULO CRU OU VAZIO: espelho_furo -> 'espelho_furo'`. |
| `test_RED_todo_codigo_emitido_tem_rotulo_no_mapa_de_export` | B | `assertEqual([], _problemas(...))` em `test_retrato_por_que_por_dia.py:1003–1005`. `GREEN_c6.log:417–446`. | Resolver o helper e comparar os oito códigos emitidos com o mapa real. Esperado `[]`. |
| `test_a_varredura_real_NAO_e_vazia` | B | `assertEqual([], _nr)` em `test_retrato_por_que_por_dia.py:1018–1022`. `GREEN_c6.log:461–484`. | Resolver a chamada com `motivo`. Esperados `_nr == []` e `_cod` com os oito códigos. |
| `test_o_selo_FICA_verde_com_mapa_completo` | B | `assertEqual([], _problemas(...))` em `test_retrato_por_que_por_dia.py:1024–1028`. `GREEN_c6.log:497–519`. | Fazer `_falso()` receber os oito códigos da fonte real. Esperado `[]`. |
| `test_MORDE_dicionario_literal` | B | `assertEqual([2], ...)` em `test_retrato_por_que_por_dia.py:1302–1304`. `GREEN_c6.log:533–557`. | Repor `espelho_furo` no conjunto que alimenta a busca. Esperado `[2]` para o literal na linha 2. |
| `test_MORDE_informativo_que_fabrica_linha` | B | Controle com retorno vazio em `test_retrato_por_que_por_dia.py:1268–1272`. `GREEN_c6.log:571–599`. | Completar `_mapa()` via scanner. Esperado `[]` para o retorno vazio e `FORMA NAO RESOLVIDA` para a linha fabricada. |
| `test_MORDE_nonlocal_aninhado_religa_o_parametro_DENTRO_do_retem` | B | Controle com `lambda motivo` em `test_retrato_por_que_por_dia.py:1254–1259`. `GREEN_c6.log:613–641`. | Completar `_mapa()` via scanner. Esperado `[]` para o `lambda` e `FORMA NAO RESOLVIDA` para a religação por `nonlocal`. |
| `test_o_molde_e_VERDE_antivacuidade` | B | `assertEqual([], _problemas(_PRODUTOR_MOLDE, self._mapa()))` em `test_retrato_por_que_por_dia.py:1090–1103`. `GREEN_c6.log:655–683`. | Fazer `_mapa()` cobrir os oito códigos que o molde emite. Esperado `[]`. |

**Mutantes.** Sim, os cinco produziram falhas novas no módulo indicado por `deve_cair`. Comparando os resultados por teste e parâmetros de subteste, cada MUT também repetiu as 22 ocorrências do GREEN. O `roda.sh` imprime a anotação `deve_cair` antes do bloco do respectivo mutante, por isso a associação vem de `mut.json`. `placar.txt:31–224`, `roda.sh:9,16–20`, `mut.json:4–36`. [nao verificado]

| Mutante | Ocorrências novas | Falha no alvo de `deve_cair` |
|---|---:|---|
| `MUT_FIO_UNICO_SUPRIME` | 27 | O teste do fio único recebeu `colab` em 10/11 e `nada` em 25/10, ambos onde exigia `admin`. `mut.json:4–8`, `placar.txt:55,103–104`, `MUT_FIO_UNICO_SUPRIME.log:1599–1645`. | [nao verificado]
| `MUT_TABELA_SEM_SELETOR_INDEFINIDA` | 20 | Sem o seletor de `espelho_indefinida`, o mesmo teste recebeu `colab` em 10/11 e `nada` em 25/10, ambos onde exigia `admin`. `mut.json:11–15`, `placar.txt:106,147–148`, `MUT_TABELA_SEM_SELETOR_INDEFINIDA.log:1308–1354`. | [nao verificado]
| `MUT_ESCRITOR_SEM_ACUSADORES` | 1 | `test_cartorio_lavra_ids_dos_chamados_que_protestaram` recebeu a ata sem `chamados_acusadores: [41, 42]`. `mut.json:18–22`, `placar.txt:150,173`, `MUT_ESCRITOR_SEM_ACUSADORES.log:688–713`. |
| `MUT_PROPAGADOR_VAZIO` | 1 | `test_export_propaga_ids_da_ata_para_os_dias_retidos` recebeu `()` no dia retido, com `(41, 42)` esperado. `mut.json:25–29`, `placar.txt:175,198`, `MUT_PROPAGADOR_VAZIO.log:688–721`. |
| `MUT_LEGADO_SEM_DESTINOS` | 2 | `test_retrato_gravado_com_id_historico_filtra_pelo_colab_DA_LINHA` recebeu o modal de chamados em vez da lista de ausências filtrada pelo colaborador da linha e pelo dia. `mut.json:32–36`, `placar.txt:200,223–224`, `MUT_LEGADO_SEM_DESTINOS.log:689–729`. |

A execução com as correções propostas e o resultado dos cliques e POSTs após `plano_oferecido` ficam [nao verificado].

## 03/12 12:42 · sessao ca72eca70f0e · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

APROVA

**(a) Os itens 1–3 estão fechados.** Na verificação em memória, removi uma condição por vez. Em cada cenário, o original deixou a trilha vazia e a remoção produziu `RESERVADO` e `LANCADO`, o que reprova o `_rastro` do caso. As âncoras abaixo conferem com o laudo. [bin/tests/test_acorda.sh:90](/home/ronald/codex_ws/82d263629f215d8fb69fba08465091a8a147d891/bin/tests/test_acorda.sh:90) · `bin/acorda.py:83–91`

| Item | Caso / mutante correspondente | Âncora conferida |
|---|---|---|
| 1 | Caso 9 / M9, rejeita `estado: aberta` | `bin/acorda.py:29–30` · `bin/tests/test_acorda.sh:427` |
| 1 | Caso 10 / M10, rejeita `quem: sessao` | `bin/acorda.py:29–30` · `bin/tests/test_acorda.sh:444` |
| 1 | Caso 11 / M11, rejeita `estado` duplicado | `bin/acorda.py:26–27` · `bin/tests/test_acorda.sh:461` |
| 2 | Caso 12 / M12, roda `_passa` com a pausa presente | `bin/acorda.py:55–56` · `bin/tests/test_acorda.sh:481` |
| 3 | Caso 13 / M13, rejeita `r.rc` já presente na etapa de destino | `bin/acorda.py:38`, lado `lexists` · `bin/tests/test_acorda.sh:502` |
| 3 | Caso 14 / M14, rejeita a mesma etapa. O teste mascara só a consulta ao recibo para isolar a igualdade dos diretórios. | `bin/acorda.py:38`, lado `rc.parent == lanca.parent` · `bin/tests/test_acorda.sh:519–548` |
| 3 | Caso 15 / M15, rejeita `lanca.sh` que é symlink | `bin/acorda.py:16`, condição `p.resolve() == p` · `bin/tests/test_acorda.sh:552` |

Os sete `rc=1` e a inteira com `18716 OK` são os resultados informados. A edição exata aplicada a cada mutante do placar e os resultados dos logs ficam [nao verificado]. O selo completo cria e remove arquivos temporários, por isso a conferência foi em memória. `bin/tests/test_acorda.sh:10–11`

**(b) As ressalvas do item 5 seguem iguais.** Erro de decodificação ou trilha curta pode encerrar o vigia. A reserva sem lançamento continua impedindo nova tentativa para o mesmo `rc` ou lançador. O vigia ainda decide pelo estado declarado no `PROXIMO.md`. A volta só acrescentou testes. O destino efetivo do erro em `observador.log` fica [nao verificado]. `bin/acorda.py:19–30,38–41,62–82,103–108` · `bin/tests/test_acorda.sh:426–581`

**(c) O item 4 segue contestável e, sozinho, não reprova.** O vigia executa o `lanca.sh` de um plano aceito, e `quem: pista` é um campo desse plano. A cerca de pista fica em `suite.sh`. O diff não remove trava de merge ou deploy. `bin/acorda.py:29–41,85–89` · `bin/suite.sh:348–360,527–530` · `bin/commit_msg.sh:29–41` · `bin/deploy.sh:293–317`

**(d) O diff inteiro tem zero `except` novo.** Além de `acorda.py` e do selo, o c1 integra a pausa e a geração em `pausar.sh` e os portões de pista em `suite.sh`, dentro da fatia 2. Há também a troca de vocabulário em `PROMPTS.md:3391`. O histórico registra rascunho e RED pelo Codex, com aplicação pela sessão. Os quatro commits têm `padrao=n/a (instrumento)` na linha `LEI-AKITA`. `bin/acorda.py:1–112` · `bin/pausar.sh:33–40,51,74–79` · `bin/suite.sh:348–360,385–388,464,527–530` · `bin/tests/test_acorda.sh:1–581` · `app/docs/PROMPTS.md:3391,3402` · mensagens Git `8e3fde286:3–5,17`, `99747e9ec:3–4,9`, `f3eec50ef:8` e `82d263629:5–9`

**(e) Há dependência de tempo decorrido.** Os casos usam `SECONDS`, `sleep` e `timeout`. Hora e data ficam fora das comparações. Os casos 9–15 usam dados e gravam resultados na árvore temporária, sem rede. Os acessos externos são a leitura dos scripts sob `$R` e o uso de ferramentas do host. `bin/tests/test_acorda.sh:5–13,26–63,90–98,484–495,525–539` · `bin/pausar.sh:62,83,90`

## 03/12 12:37 · sessao 49ee2218049a · PISTA3-CHROMIUM-SAI · leitura · origem=Code

RESUMO — Li os arquivos com `git -C /home/ronald/wt-codex-pista3-chromium-sai-175520 show "64856890c:$arquivo"`. `fonte.count(antes)` retornou `1, 1, 1, 1, 1, 1, 1` na ordem do JSON. As seis variantes `.py` passaram em `compile(mutado, arquivo, 'exec')` e o JavaScript alterado passou na verificação de sintaxe em V8. Com dublês, a inspeção de `TMPDIR` detectou o mutante, mas o teste indicado passou nas duas versões. O mutante de recarga emitiu a parcial e preservou o veredito terminal simulado. As quedas na suíte real ficam [nao verificado]. Sítios na ordem do JSON: `smoke_feriado_chromium_sonda.js:171`, `test_smoke_clique_feriado_vira_trabalho.py:403`, `test_smoke_clique_feriado_vira_trabalho.py:190`, `test_smoke_clique_ausencia_efeito.py:35`, `test_smoke_feriado_chromium.py:41`, `test_smoke_feriado_chromium.py:362`, `test_smoke_feriado_chromium.py:205`. Testes na mesma ordem: `test_smoke_feriado_chromium.py:78`, `test_smoke_clique_feriado_vira_trabalho.py:620`, `test_smoke_clique_feriado_vira_trabalho.py:623`, `test_smoke_clique_ausencia_efeito.py:172`, `test_smoke_feriado_chromium.py:127`, `test_smoke_feriado_chromium.py:345`, `test_smoke_feriado_chromium.py:194`.

```json
{
  "mutantes": [
    {
      "nome": "Fechamento CDP",
      "arquivo": "app/core/tests/smoke_feriado_chromium_sonda.js",
      "antes": "      if (medicaoValida && !canal.erro && !pendentes.size && sessao !== undefined) {\n        const evento = new Promise((resolve, reject) => { desanexo = {resolve, reject}; });\n        const resposta = comando('Target.detachFromTarget', {sessionId: sessao});\n        await Promise.all([resposta, evento]).then(undefined, erro => falha(erro, 'Target.detachFromTarget'));\n        desanexo = undefined;\n      }\n      return sinalizaFilho();",
      "depois": "      return sinalizaFilho();",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_desanexo_aguarda_resposta_e_evento_da_sessao_medida"
    },
    {
      "nome": "Drawer sem espaço",
      "arquivo": "app/core/tests/test_smoke_clique_feriado_vira_trabalho.py",
      "antes": "    if (alturaCurta !== 'sem espaço') return 'O clique não abriu um painel visível';\n    registra('medição concluída');\n    return;",
      "depois": "    if (alturaCurta !== 'sem espaço') return 'O clique não abriu um painel visível';\n    return;",
      "deve_cair": "core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas"
    },
    {
      "nome": "Histórico HTMX",
      "arquivo": "app/core/tests/test_smoke_clique_feriado_vira_trabalho.py",
      "antes": "  async function restaura(direcao) {\n    const executouScript = new Promise(resolve => {\n      function carregou(evento) {\n        if (!evento.target.matches?.(seletorScript)) return;\n        document.removeEventListener('load', carregou, true);\n        resolve();\n      }\n      document.addEventListener('load', carregou, true);\n    });\n    const restaurou = pedeAcao('restauraHistorico', direcao).then(conteudo => {\n      if (typeof conteudo !== 'string') throw new Error('Histórico HTMX sem snapshot no cache');\n      return conteudo;\n    });\n    const [conteudo] = await Promise.all([restaurou, executouScript]);\n    const snapshot = document.createElement('template');\n    snapshot.innerHTML = conteudo;",
      "depois": "  async function restaura(direcao) {\n    const restaurou = new Promise(resolve => {\n      document.addEventListener('htmx:historyRestore', resolve, {once: true});\n    });\n    const executouScript = new Promise(resolve => {\n      function carregou(evento) {\n        if (!evento.target.matches?.(seletorScript)) return;\n        document.removeEventListener('load', carregou, true);\n        resolve();\n      }\n      document.addEventListener('load', carregou, true);\n    });\n    history[direcao]();\n    const [evento] = await Promise.all([restaurou, executouScript]);\n    const snapshot = document.createElement('template');\n    snapshot.innerHTML = evento.detail.item.content;",
      "deve_cair": "core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_historico_htmx_do_feriado_e_de_inverter_retratar"
    },
    {
      "nome": "Recarga de ausência",
      "arquivo": "app/core/tests/test_smoke_clique_ausencia_efeito.py",
      "antes": "  const mede = () => window.smokeRegistra(JSON.stringify({\n    pronto: true,\n    etapa: 'lista recarregada',\n    inicio: JSON.parse(sessionStorage.getItem('ausencia-smoke-inicio')),\n    url: location.pathname + location.search,\n    efeito: efeito(),\n    chips: [...document.querySelectorAll('.chip-efeito strong')].map(el => Number(el.textContent)),\n    aprovadas: Number(document.querySelector('.status-card.aprovada:not(.chip-efeito) strong').textContent),\n    chipAtivo: document.querySelector('.chip-efeito.ativo')?.textContent.trim().split(/\\s+/)[0] ?? null,\n    vazia: document.querySelector('[data-key=\"ausencias\"] tbody').textContent.includes('Nenhuma ausência encontrada.'),\n    painelAberto: painelAberto(),\n    tipoNoPainel: form()?.elements.tipo.value ?? null,\n  }));\n\n  function aguardaFormulario() {\n    if (form()) return Promise.resolve(form());\n    return new Promise(resolve => {\n      const observa = new MutationObserver(() => {\n        if (form()) { observa.disconnect(); resolve(form()); }\n      });\n      observa.observe(document.getElementById('drawer-geral-corpo'), {childList: true, subtree: true});\n    });\n  }\n\n  window.addEventListener('load', async () => {\n    if (!dados.post) {\n      if (painelAberto()) await aguardaFormulario();\n      mede();\n      return;\n    }\n\n    // O documento inicial está em /p.html no servidor virtual do smoke.\n    history.replaceState(history.state, '', dados.url);\n    const fetchReal = window.fetch;\n    window.fetch = (url, opcoes) => {\n      const rota = new URL(url, location.href).pathname;\n      if (rota === dados.painel) return Promise.resolve(new Response(dados.htmlPainel));\n      if (rota === dados.editar && opcoes?.method === 'POST') {\n        sessionStorage.setItem('ausencia-smoke-inicio', JSON.stringify({\n          efeito: efeito(), tipo: opcoes.body.get('tipo'), data: opcoes.body.get('data'),\n          hx: opcoes.headers['HX-Request'],\n        }));\n        return Promise.resolve(new Response(null, {\n          status: 204, headers: {'HX-Trigger': dados.post},\n        }));\n      }\n      return fetchReal(url, opcoes);\n    };\n    linha().click();\n    const formulario = await aguardaFormulario();\n    formulario.elements.tipo.value = 'falta';\n    formulario.querySelector('button[type=\"submit\"]').click();",
      "depois": "  const mede = () => window.smokeRegistra(JSON.stringify({\n    pronto: !dados.post,\n    etapa: dados.post ? 'aguardando o GET após o clique' : 'lista recarregada',\n    inicio: JSON.parse(sessionStorage.getItem('ausencia-smoke-inicio')),\n    url: location.pathname + location.search,\n    efeito: efeito(),\n    chips: [...document.querySelectorAll('.chip-efeito strong')].map(el => Number(el.textContent)),\n    aprovadas: Number(document.querySelector('.status-card.aprovada:not(.chip-efeito) strong').textContent),\n    chipAtivo: document.querySelector('.chip-efeito.ativo')?.textContent.trim().split(/\\s+/)[0] ?? null,\n    vazia: document.querySelector('[data-key=\"ausencias\"] tbody').textContent.includes('Nenhuma ausência encontrada.'),\n    painelAberto: painelAberto(),\n    tipoNoPainel: form()?.elements.tipo.value ?? null,\n  }));\n\n  function aguardaFormulario() {\n    if (form()) return Promise.resolve(form());\n    return new Promise(resolve => {\n      const observa = new MutationObserver(() => {\n        if (form()) { observa.disconnect(); resolve(form()); }\n      });\n      observa.observe(document.getElementById('drawer-geral-corpo'), {childList: true, subtree: true});\n    });\n  }\n\n  window.addEventListener('load', async () => {\n    if (!dados.post) {\n      if (painelAberto()) await aguardaFormulario();\n      mede();\n      return;\n    }\n\n    // O documento inicial está em /p.html no servidor virtual do smoke.\n    history.replaceState(history.state, '', dados.url);\n    const fetchReal = window.fetch;\n    window.fetch = (url, opcoes) => {\n      const rota = new URL(url, location.href).pathname;\n      if (rota === dados.painel) return Promise.resolve(new Response(dados.htmlPainel));\n      if (rota === dados.editar && opcoes?.method === 'POST') {\n        sessionStorage.setItem('ausencia-smoke-inicio', JSON.stringify({\n          efeito: efeito(), tipo: opcoes.body.get('tipo'), data: opcoes.body.get('data'),\n          hx: opcoes.headers['HX-Request'],\n        }));\n        return Promise.resolve(new Response(null, {\n          status: 204, headers: {'HX-Trigger': dados.post},\n        }));\n      }\n      return fetchReal(url, opcoes);\n    };\n    linha().click();\n    const formulario = await aguardaFormulario();\n    formulario.elements.tipo.value = 'falta';\n    formulario.querySelector('button[type=\"submit\"]').click();\n    // Guarda o estado antigo como diagnóstico do caso em que o clique não recarrega.\n    await Promise.resolve();\n    mede();",
      "deve_cair": "core.tests.test_smoke_clique_ausencia_efeito.SmokeCliqueAusenciaEfeitoTest.test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel"
    },
    {
      "nome": "Temporário do Chromium",
      "arquivo": "app/core/tests/test_smoke_feriado_chromium.py",
      "antes": "                perfil = recursos.enter_context(TemporaryDirectory(dir='/tmp'))\n            if cenario == 'normal':\n                self.assertIsNotNone(CHROMIUM, 'Chromium é obrigatório para executar o documento servido')\n                ambiente.update(SMOKE_CDP_CHROMIUM=CHROMIUM, SMOKE_CDP_PERFIL=perfil,\n                                XDG_CONFIG_HOME=perfil, XDG_CACHE_HOME=perfil, TMPDIR=perfil)",
      "depois": "                perfil = recursos.enter_context(TemporaryDirectory(dir=LANCADOR.parents[2]))\n            if cenario == 'normal':\n                self.assertIsNotNone(CHROMIUM, 'Chromium é obrigatório para executar o documento servido')\n                ambiente.update(SMOKE_CDP_CHROMIUM=CHROMIUM, SMOKE_CDP_PERFIL=perfil,\n                                XDG_CONFIG_HOME=perfil, XDG_CACHE_HOME=perfil, TMPDIR=str(LANCADOR.parents[2]))",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_normal_publica_a_medicao_do_html_atendido"
    },
    {
      "nome": "Dublê Node",
      "arquivo": "app/core/tests/test_smoke_feriado_chromium.py",
      "antes": "                            document: {addEventListener, removeEventListener, getElementById: id => id === 'calendario-container' ? null : ({",
      "depois": "                            document: {addEventListener, removeEventListener, getElementById: id => ({",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_ponte_do_feriado_abre_e_fecha_o_drawer_para_as_duas_acoes"
    },
    {
      "nome": "Saída antecipada",
      "arquivo": "app/core/tests/test_smoke_feriado_chromium.py",
      "antes": "        saidas = [evento for evento in self._eventos(processo) if evento['evento'] == 'exit']\n        self.assertEqual(len(saidas), 1, diagnostico)\n        self.assertEqual(saidas[0]['codigo'], 0, diagnostico)\n        self.assertIn('Page.navigate', [pedido['method'] for pedido in saidas[0]['pendentes']], diagnostico)",
      "depois": "        self.assertIn('Chromium encerrou (0)', processo.stderr, diagnostico)",
      "deve_cair": "core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_saida_zero_antes_de_pronto_reprova_o_instrumento"
    }
  ]
}
```

## 03/12 12:25 · sessao 50477f881b10 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO — Apliquei as sete correções da c12. Nas provas locais com dublês, as sete curas deram rc 0 e os sete mutantes deram rc 1. Os três módulos deram rc 1 antes de carregar os testes, por falta de `django.core`. A inteira e os RED no Chromium real ficam [nao verificado]. [manage.py:11](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/manage.py:11) [nao verificado]

| Classe | Sítio | RED local | Mutante | rc cura / mutante |
|---|---|---|---|---|
| Fechamento CDP | [smoke_feriado_chromium_sonda.js:168](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:168) | O filho simulado devolve `Render process gone.` se receber SIGTERM com a sessão ainda ligada. O teste novo exige a resposta e o evento da sessão medida, nas duas ordens. [test_smoke_feriado_chromium.py:62](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:62) | Pular `Target.detachFromTarget` e sinalizar o filho imediatamente. | 0 / 1 | [nao verificado]
| Drawer sem espaço | [test_smoke_clique_feriado_vira_trabalho.py:401](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:401) | O ramo termina com `abriu=false`, medidas de fechamento e etapa concluída. O cenário que exige abertura ainda devolve o motivo de falha. | Retirar `registra('medição concluída')` antes do `return`. | 0 / 1 |
| Histórico HTMX | [smoke_feriado_chromium_sonda.js:256](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:256) | A ponte entrega a string do cache. Cache miss gera `Histórico HTMX sem snapshot no cache`. [test_smoke_clique_feriado_vira_trabalho.py:190](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:190) | Voltar a ler `evento.detail.item.content` no mundo isolado. | 0 / 1 |
| Recarga de ausência | [test_smoke_clique_ausencia_efeito.py:35](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_ausencia_efeito.py:35) | O submit não emite parcial. A recarga simulada entrega `inicio` no veredito terminal. | Recolocar a medição parcial logo após o clique de submit. | 0 / 1 |
| Temporário do Chromium | [test_smoke_feriado_chromium.py:39](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:39) | A chamada direta e a controlada recebem `TMPDIR` no temporário criado em `/tmp`. A prova inspeciona os argumentos e o ambiente, com o subprocesso simulado. | Restaurar o perfil e `TMPDIR` em `app`. | 0 / 1 |
| Dublê Node | [test_smoke_feriado_chromium.py:345](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:345) | As duas ações mantêm as três chamadas da ponte e o veredito `Drawer fechado`. | Devolver um objeto para `calendario-container`, gerando `addEventListener is not a function`. | 0 / 1 |
| Saída antecipada | [test_smoke_feriado_chromium.py:194](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:194) | Com EOF primeiro, o lançador dá rc 1, sem `pronto`, com motivo e evento `exit` de código 0 com `Page.navigate` pendente. | Restaurar a exigência textual `Chromium encerrou (0)` no stderr. | 0 / 1 |

Executei 31 cenários de protocolo em V8 com pipes simulados. Os 31 passaram, incluindo os controles de erro de comando, perda de contexto, crash e saída anormal. A execução integral dos RED c4–c11 fica [nao verificado]. [smoke_feriado_chromium_controlado.js:307](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:307) [nao verificado]

**Módulos.** `core.tests.test_smoke_feriado_chromium`, `core.tests.test_smoke_clique_feriado_vira_trabalho` e `core.tests.test_smoke_clique_ausencia_efeito` deram **rc 1 cada** na tentativa individual via `manage.py test`, por `ModuleNotFoundError: No module named 'django.core'`. A tentativa direta de dois controles via `unittest` também deu rc 1, por falta de `node`. [manage.py:11](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/manage.py:11) [test_smoke_feriado_chromium.py:52](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:52)

```text
PISTA3-CHROMIUM-SAI c12: corrige sete classes do instrumento Chromium

Aguarda o desanexo confirmado da sessão CDP e corrige os vereditos
do drawer, do histórico, da recarga e da saída antecipada. Move
perfil e TMPDIR para /tmp e ajusta o dublê do drawer fechado.

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium_sonda.js:168, testemunha=veredito JSON e eventos CDP, RED=app/core/tests/test_smoke_feriado_chromium.py:78, quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:620 e app/core/tests/test_smoke_clique_ausencia_efeito.py:172, juizes novos=0, padrao=n/a (instrumento)
```

**FILA** — Code roda a suite, confere o motivo de cada RED e aplica os mutantes. Opus verifica a volta c12. [nao verificado] [nao verificado]

## 03/12 12:22 · sessao 7fef3cce1408 · SITUACAO-LEITOR-CRU · construtor · origem=Code

**RESUMO — C7 ajustada nos dois testes. Ambos passaram na cópia e falharam com seus mutantes em memória.** `app/chamados/tests/test_e3_r3_c17_sem_banco.py:193` · `app/chamados/tests/test_selo_f3_celula_soberana.py:86`

| Item | Sítio | RED na c6 | Mutante | rc c6 / c7 / mutante |
|---|---|---|---|---|
| 1 | `test_07_dataset_exige_instante_e_transporta_identico_ao_D4_e_calendario` · `app/chamados/tests/test_e3_r3_c17_sem_banco.py:193` | `NameError` por falta do juiz no namespace. Injetar só o juiz expôs o `TypeError` do dublê que recusava a condição posicional. `6c5cf99ec:app/chamados/tests/test_e3_r3_c17_sem_banco.py:39` e `:216` | Trocar `Colaborador.objects.filter(~esta_desligado(filtro=True))` por `Colaborador.objects.all()` fez o próprio `test_07` falhar na nova asserção da condição negada. `app/relatorios/furos.py:123` · `app/chamados/tests/test_e3_r3_c17_sem_banco.py:227` | **1 / 0 / 1** |
| 2 | `test_so_o_DESLIGADO_sai_do_fio_mudo` · `app/chamados/tests/test_selo_f3_celula_soberana.py:86` | `AssertionError` porque o selo procurava a comparação antiga. `6c5cf99ec:app/chamados/tests/test_selo_f3_celula_soberana.py:93` | Restaurar `if getattr(_colab, 'situacao', '') != 'ativo':` no F1p fez o selo falhar pela ausência de `if esta_desligado(_colab):`. `app/chamados/management/commands/auditar_invariantes_chamados.py:1689` · `app/chamados/tests/test_selo_f3_celula_soberana.py:93` | **1 / 0 / 1** |

Os nove testes do módulo C17 passaram. Além do ajuste do anexo, acrescentei ao `test_07` a verificação da chamada ao juiz e da condição passada ao filtro. O selo F1 usou a fonte real do auditor com dublês locais do Django. Inteira oficial [nao verificado]. `app/chamados/tests/test_e3_r3_c17_sem_banco.py:96` e `:227` · `app/chamados/tests/test_selo_f3_celula_soberana.py:29` e `:82` · `bin/suite.sh:564`

```text
SITUACAO-LEITOR-CRU c7: alinhar os testes de dataset_furos e F1p a esta_desligado [nao verificado]

OBRA: SITUACAO-LEITOR-CRU
LEI-AKITA: origem=app/chamados/tests/test_e3_r3_c17_sem_banco.py:193 + app/chamados/tests/test_selo_f3_celula_soberana.py:86, testemunha=esta_desligado, RED=app/chamados/tests/test_e3_r3_c17_sem_banco.py:193 + app/chamados/tests/test_selo_f3_celula_soberana.py:86, quem-mais-le=app/relatorios/services.py:111 + app/inteligencia/calculadores.py:39 + app/colaboradores/services/vinculo.py:92, juizes novos=0, padrao=juiz unico
```

_9918 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
