# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 09:39** · publicado em **03/12/2026 09:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 09:39 · sessao 5cc147643041 · SITUACAO-LEITOR-CRU · construtor · origem=Code

**RESUMO —** A4d, F1p e os oito filtros passaram a consultar `esta_desligado`. Na c5, os dois testes do auditor contaram `2` em vez de `1`, e o selo apontou os dez sítios. Na c6, os quatro testes locais passaram, `rc=0`, e as dez reversões individuais falharam no selo, cada uma com `rc=1`. A integração dos módulos vizinhos segue [nao verificado]. `colaboradores/services/desligamento.py:25–52`, `chamados/tests/test_auditor_desligamento.py:44–63`, `core/tests/test_selo_leitores_de_desligamento.py:183–215`

| Item | Sítio | RED | Mutante | rc | Muda valor? |
|---|---|---|---|---|---|
| a | `chamados/management/commands/auditar_invariantes_chamados.py:1502` | A4d contou o afastado junto com o desligado | Restaurar `situacao != 'ativo'` | RED 1, c6 0, mutante 1 | Sim. Na fixture, A4d passa de 2 para 1 e o afastado segue para A4. `chamados/tests/test_auditor_desligamento.py:44–54` |
| a | `chamados/management/commands/auditar_invariantes_chamados.py:1689` | F1p contou o afastado junto com o desligado | Restaurar `situacao != 'ativo'` | RED 1, c6 0, mutante 1 | Sim. Na fixture, F1p passa de 2 para 1 e o afastado segue para o recorte sem dia. `chamados/tests/test_auditor_desligamento.py:56–63` |
| b | `relatorios/views.py:1613–1616` | Selo da árvore | Restaurar a tupla em `situacao__in` | Mutante 1 | O universo contado pode aumentar. |
| b | `relatorios/furos.py:123–132` | Selo da árvore | Restaurar a tupla em `situacao__in` | Mutante 1 | O conjunto avaliado pode aumentar. |
| b | `relatorios/services.py:106–112`, `:172`, `:224` | Selo da árvore | Restaurar a tupla padrão encaminhada ao filtro | Mutante 1 | A fila padrão pode aumentar. A lista explícita continua sendo aplicada quando fornecida. |
| b | `inteligencia/views.py:64–83` | Selo da árvore | Restaurar a lista em `situacao__in` | Mutante 1 | A contagem de afastamentos pode aumentar se houver ausência que cubra o dia. |
| b | `inteligencia/views.py:210–233`, `:261`, `:294` | Selo da árvore | Restaurar a lista em `situacao__in` | Mutante 1 | O filtro inicial muda. As saídas que o usam continuam exigindo `situacao='ativo'`. |
| b | `inteligencia/views.py:513–535`, `:579` | Selo da árvore | Restaurar a lista em `situacao__in` | Mutante 1 | A contagem de afastamentos e o nome da empresa no PDF podem mudar. |
| b | `inteligencia/calculadores.py:39–41`, `:140–142` | Selo da árvore nos dois sítios | Restaurar a tupla em cada filtro, em rodadas individuais | Mutante 1 em cada | O conjunto avaliado por ambas as métricas pode aumentar. |
| c | `core/tests/test_selo_leitores_de_desligamento.py:71–158`, `:183–215` | O selo apontou dez sítios na c5 | Restaurar o analisador da c5. Cinco casos positivos deixaram de ser detectados. | RED 1, c6 0, mutante 1 | O selo verifica `==` e `!=` nos ramos que alimentam o contador rotulado e a coleção em qualquer ordem. |

As quatro escolhas mantêm a mesma seleção nos oito filtros. Todos passam a incluir valores fora das escolhas, caso existam. O campo tem `null=False`, `blank=False` e `default="ativo"`. A quantidade de registros fora das escolhas e o efeito em produção estão [nao verificado]. `colaboradores/models.py:295–300`, `:323`, `colaboradores/services/desligamento.py:36–46`

Os módulos vizinhos pararam na importação do Django, antes dos testes. A certificação permanece com Code e opus [nao verificado]. `requirements.txt:13`, `docs/LEIS.md:147`

- Chamados auditor, `rc=1`. `chamados/tests/test_selo_a4_um_juiz.py:35`, `chamados/tests/test_selo_a4_turno_do_chamado.py:34`, `chamados/tests/test_selo_f1_cego.py:37`
- Relatórios, `rc=1`. `relatorios/tests/test_relatorios.py:3`, `relatorios/tests/test_e4_8_furos_le_a_lavra.py:31`, `relatorios/tests/test_selo_job_lote_espelho.py:39`
- Inteligência, `rc=1`. `inteligencia/tests/test_intel_juiz.py:7`, `inteligencia/tests/test_metrica_preenchimento.py:10`, `inteligencia/tests/test_metrica_marcos.py:9`

```text
OBRA: SITUACAO-LEITOR-CRU
LEI-AKITA origem=auditar_invariantes_chamados.py:1502, testemunha=esta_desligado, RED=test_auditor_desligamento.py:44 e :56 + test_selo_leitores_de_desligamento.py:183 e :200, quem-mais-le=F1p/relatorios/inteligencia, juizes novos=0, padrao=Single Source of Truth
```

- Achado fora do escopo. O teste antigo do F1 ainda procura `+ N de colaborador DESLIGADO`. O rótulo atual usa `PISO do F1: N de colaborador DESLIGADO`. `chamados/tests/test_selo_f1_cego.py:152`, `chamados/management/commands/auditar_invariantes_chamados.py:1754`

## 03/12 09:39 · sessao f2bf4ee160ce · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO: cura implementada na cópia. C1–C7 passaram em memória. A suíte com banco e a certificação pelo Code e pelo opus ficam [nao verificado]. `app/ponto/tests/test_resolver_passa_na_frente.py:266`

| Caso | Sítio | rc sem cura | rc com cura | Mutante |
|---|---|---:|---:|---|
| C1 — encerra, lavra a célula e registra as três trilhas | `app/ponto/tests/test_resolver_passa_na_frente.py:266` | 1 | 0 | Remove a frase fixa e conserva o motivo. C1 falha, rc 1. |
| C2 — resposta posterior preserva o silêncio | `app/ponto/tests/test_resolver_passa_na_frente.py:285` | 1 | 0 | Descarta a seleção anterior à escrita e usa só o C6 posterior. O `SILENCIO` some, rc 1. |
| C3 — viva com resposta segue sem oferta | `app/ponto/tests/test_resolver_passa_na_frente.py:337` | 0 | 0 | Remove em memória a exclusão por pergunta viva. A oferta aparece, rc 1. |
| C4 — branco recusa com pergunta aberta, avulso e lote | `app/ponto/tests/test_resolver_passa_na_frente.py:296` | 1 | 0 | Remove a recusa por branco. O POST resolve o dia, rc 1. |
| C5 — lote recusa só o trancado | `app/ponto/tests/test_resolver_passa_na_frente.py:343` | 1 | 0 | Remove a guarda da tranca. O lote devolve sucesso integral, rc 1. |
| C6 — competência corrente segue sem oferta | `app/ponto/tests/test_resolver_passa_na_frente.py:361` | 0 | 0 | Remove em memória o corte de competência da oferta. A oferta aparece, rc 1. |
| C7 — histórico exige célula admin e expira na virada | `app/ponto/tests/test_resolver_passa_na_frente.py:313` | 1 | 0 | Remove a exigência da célula admin. A pergunta aparece indevidamente, rc 1. Remover apenas o recorte da competência também dá rc 1. |

C3 e C6 são controles da regra já presente na base. A matriz cobre esquecimento com horário e intervalo primeiro. Escala × jornada praticada e atestado ficaram fora. `app/colaboradores/services/calendario.py:117`, `app/ponto/tests/test_resolver_passa_na_frente.py:18`

| Caminho | Escritor único |
|---|---|
| Resolver | `fechar_o_fio_do_dia` entrega a `fechar_por_admin` a seleção feita sob a trava. O fechamento ocorre depois da escrita do dia. `app/ponto/services/veredito_celula.py:268`, `app/ponto/services/veredito_celula.py:220`, `app/ponto/services/veredito_celula.py:421` |
| C7 administrativa | `DisputaSupervisao.fechar` também chama `fechar_por_admin`. A C7 conduz a seleção e o estado da disputa. O carimbo e o `SILENCIO` convergem em `DecisaoPergunta.registrar`. `app/chamados/models.py:2304`, `app/chamados/models.py:2327`, `app/chamados/models.py:3752` |

**Censo quem-mais-lê**

- A grade continua a ler a oferta existente para o botão e o checkbox. Os formulários enviam o motivo, e a porta o exige só quando o C6 encontra pergunta aberta sem resposta. `app/colaboradores/services/calendario.py:117`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/ponto/views.py:3546`, `app/ponto/services/veredito_celula.py:278`
- O modal administrativo e o histórico do chamado leem a nota. O modal lê `ato_motivo` nas linhas que recebe de `respostas_anteriores`. A tela de auditoria lê a descrição, e o calendário lê autor e hora da decisão. `app/templates/chamados/partials/modal_fio.html:214`, `app/templates/chamados/partials/modal_fio.html:513`, `app/chamados/services/historico.py:80`, `app/templates/core/log_auditoria.html:73`, `app/ponto/services/veredito_celula.py:118`
- O GET do app lê o `SILENCIO` do Resolver e a célula admin na competência vigente. Cobrança e aviso de pendência seguem lendo a partição de pendentes. A renderização no cliente nativo está [nao verificado]. `app/api/views.py:2596`, `app/chamados/services/pergunta_no_app.py:80`, `app/chamados/services/cobranca.py:45`, `app/chamados/services/aviso_pendencia.py:7`
- A reconciliação final recebe trechos contíguos de dias aceitos, inclusive em lotes com datas esparsas. Retomar o intervalo inteiro ou recompor o turno vizinho trancado fez C5 falhar, rc 1 para cada mutante. `app/ponto/views.py:3550`, `app/ponto/nucleo.py:46`, `app/ponto/tests/test_resolver_passa_na_frente.py:343`

O recorte de vizinhos com `--only --seco` retornou rc 0. A matriz e os vizinhos executáveis sem banco somaram 21 testes verdes. A execução do recorte via `--only` usa a pista por rede ou Docker com banco, fora das permissões desta volta. `bin/suite.sh:302`, `bin/suite.sh:321`, `bin/suite.sh:564`, `app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:87`, `app/chamados/tests/test_e3_r3_c5_sem_banco.py:270`

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Exigir motivo no Resolver com pergunta aberta e publicar o encerramento no histórico do app

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:268, testemunha=app/docs/CORTES.md:634 e app/docs/RELATO.md:1059, RED=app/ponto/tests/test_resolver_passa_na_frente.py:266, quem-mais-le=grade do calendário e auditoria e fio do chamado e histórico do app e cobrança e reconciliação pós-vínculo, juizes novos=0, padrao=escritor unico
```

## 03/12 09:38 · sessao 9b646624e12b · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

**RESUMO** Atualizei a referência do teste para o `main` `57796e460`. O teste isolado passou com `rc 0` e falhou com o mutante em memória com `rc 1`. O patch ficou restrito ao comentário e ao hash de `MotorTurnoPartido`. [app/ponto/tests/test_ramo2b_c2u_escopo.py:73](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_c2u_escopo.py:73)

| item | sítio | RED | mutante | rc |
|---|---|---|---|---|
| SHA-256 do corpo das duas classes | `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79` | O literal de `59600163c` falhou na igualdade de `MotorTurnoPartido`, na linha 79. O recálculo confirmou o literal de `MotorTurnoPartidoNoturno` na linha 76. Fonte dos dois hashes: `57796e460:app/ponto/motor_calculo_v2.py:3062,3755`. | Em memória, troquei `AUT_INTRA_MAX_S = 0` por `AUT_INTRA_MAX_S = 1` em `MotorTurnoPartido`, na linha `app/ponto/motor_calculo_v2.py:3165`. A igualdade falhou na linha 79 do teste. | Referência antiga **1** · corrigida **0** · mutante **1** |

O motor e o RED da c2y ficaram intactos no diff. A execução direta parou no import de `django.test`. Os três resultados da tabela vieram de `unittest` com a asserção original e as classes da cópia. Execução pelo Django e suíte completa **[nao verificado]**. `app/ponto/tests/test_ramo2b_c2u_escopo.py:8,79`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:509,524`.

```text
RAMO2-B c2z atualiza a referência dos motores partidos

OBRA: RAMO2-B-EM-TURNO-QUE-CRUZA
LEI-AKITA: origem=app/ponto/tests/test_ramo2b_c2u_escopo.py:73-75, testemunha=corpo das classes no main 57796e460, RED=referência antiga falha para MotorTurnoPartido em app/ponto/tests/test_ramo2b_c2u_escopo.py:79, quem-mais-le=app/ponto/tests/test_ramo2b_c2u_escopo.py:79, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 09:35 · sessao 6178eb83240b · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**RESUMO — 9 da obra | 0 de ambiente atribuídas | próximo: c2 construtor com dublê da carga da tarefa, atualização da cadeia da porta mantendo o teto de três e lastro no único `append` de `_retem`.** [app/folha/tests/test_retrato_por_que_por_dia.py:350] [app/folha/tests/test_retrato_por_que_por_dia.py:1363] [app/folha/export.py:1395]

| Teste | Causa | Sítio | Cura | [nao verificado]
|---|---|---|---|
| `test_RED_a_lavra_grava_motivos_por_dia_com_os_3_pares_da_fonte` | **Fixture.** `AttributeError` em `carga.tarefa` antes de comparar `motivos_por_dia` com `PARES`. A lista esperada tem quatro pares. | `app/folha/tests/test_retrato_por_que_por_dia.py:66`, `:352`, `:360`, `:362` · `app/chamados/services/tarefa_do_dia.py:909` | Em `_lavra`, devolver `_Carga()` no patch de `_carga` e retirar o patch de `_porta`. `_Carga().tarefa(...)` já devolve uma tarefa sem rota. `app/folha/tests/test_retrato_por_que_por_dia.py:352` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:33`, `:51` |
| `test_RED_a_linha_gravada_e_JSON_puro` | **Fixture.** Mesmo `AttributeError`, antes de conferir a chave e o round-trip JSON. | `app/folha/tests/test_retrato_por_que_por_dia.py:389`, `:391`, `:392` · `app/chamados/services/tarefa_do_dia.py:909` | Corrigir o dublê compartilhado em `_lavra` e manter a comparação da linha inteira após `json.dumps` e `json.loads`. `app/folha/tests/test_retrato_por_que_por_dia.py:352`, `:392` |
| `test_a_lavra_NAO_chama_o_retentor_de_novo` | **Fixture.** Mesmo `AttributeError`, antes de `assertEqual(1, _ret.call_count)` e das checagens de datas. | `app/folha/tests/test_retrato_por_que_por_dia.py:372`, `:373`, `:374` · `app/chamados/services/tarefa_do_dia.py:909` | Corrigir o dublê compartilhado e manter a expectativa de uma chamada ao retentor. `app/folha/tests/test_retrato_por_que_por_dia.py:352`, `:373` |
| `test_ferias_segue_com_as_datas_planas_e_SEM_par` | **Fixture.** O furo da mesma bancada dispara o `AttributeError` antes de o teste chegar à linha de férias e conferir as datas e a ausência de pares. | `app/folha/tests/test_retrato_por_que_por_dia.py:345`, `:380`, `:382`, `:383` · `app/folha/fora_da_folha.py:221` · `app/chamados/services/tarefa_do_dia.py:909` | Corrigir o mesmo dublê em `_lavra` e manter as duas asserções de férias. `app/folha/tests/test_retrato_por_que_por_dia.py:352`, `:382`, `:383` |
| `test_a_lavra_REAL_faz_NO_MAXIMO_as_TRES_chamadas_medidas_ao_laco_cada_uma_com_dono` | **Teste com cadeia antiga.** A asserção exige que cada cadeia observada esteja na lista permitida. A terceira ainda exige `fora_da_folha._porta`, que saiu desse caminho na c1. A contagem e a pilha efetivas da pista ficam [não verificado]. | `app/folha/tests/test_retrato_por_que_por_dia.py:1368`, `:1450`, `:1472` · `app/folha/fora_da_folha.py:221` · `app/chamados/services/tarefa_do_dia.py:909` | Fazer o coletor incluir o quadro `tarefa_do_dia.publicacao_da_retencao` e usá-lo no lugar de `_porta` na terceira cadeia esperada. Manter o teto, uma ocorrência por cadeia, a antivacuidade e zero chamadas para o isento. `app/folha/tests/test_retrato_por_que_por_dia.py:1368`, `:1373`, `:1450`, `:1475`, `:1480` |
| `test_a_fonte_REAL_passa_o_fecho` | **Produção da c1.** A primeira asserção recebe `DENTRO DE _retem` pela segunda escrita na coleção, `dias[-1]['chamados_acusadores'] = …`. | `app/folha/tests/test_retrato_por_que_por_dia.py:638`, `:723`, `:1107` · `app/folha/export.py:1397`, `:1400` | Preencher `chamados_acusadores` no próprio dicionário do único `dias.append`. Usar a tupla lida da ata quando `com_lastro` e `espelho_cobranca_indevida` se aplicarem, e `()` nos demais casos. Remover a escrita posterior. `app/folha/export.py:1395` |
| `test_RED_todo_codigo_emitido_tem_rotulo_no_mapa_de_export` | **Produção da c1.** `assertEqual([], _problemas(...))` recebe `FORMA NAO RESOLVIDA` pela mesma escrita posterior. Os oito códigos têm rótulo. | `app/folha/tests/test_retrato_por_que_por_dia.py:981`, `:1005` · `app/folha/export.py:1355`, `:1400` · `app/escala/models.py:1780` | Montar o lastro no `append` de `_retem` e manter o mapa e a asserção. `app/folha/export.py:1355`, `:1397` · `app/folha/tests/test_retrato_por_que_por_dia.py:1005` |
| `test_a_varredura_real_NAO_e_vazia` | **Produção da c1.** Falha em `assertEqual([], _nr)`. A varredura encontra os oito códigos e também acusa a escrita posterior. | `app/folha/tests/test_retrato_por_que_por_dia.py:586`, `:1019`, `:1020` · `app/folha/export.py:1400` | Montar o lastro no `append` de `_retem` e manter a verificação da varredura contra `VEREDITOS_ACUSAM`. `app/folha/export.py:1397` · `app/folha/tests/test_retrato_por_que_por_dia.py:1019`, `:1020` |
| `test_o_selo_FICA_verde_com_mapa_completo` | **Produção da c1.** `assertEqual([], _problemas(..., self._falso()))` recebe a mesma `FORMA NAO RESOLVIDA`, mesmo com o mapa sintético completo. | `app/folha/tests/test_retrato_por_que_por_dia.py:981`, `:1025`, `:1028` · `app/folha/export.py:1400` | Montar o lastro no `append` de `_retem` e manter o selo do mapa completo. `app/folha/export.py:1397` · `app/folha/tests/test_retrato_por_que_por_dia.py:1028` |

**Os quatro `ERROR` têm a mesma causa reproduzível na c1.** A fixture entrega `None` como carga e intercepta `_porta`. A lavra chama `publicacao_da_retencao` diretamente. Executei esse corpo isolado com a carga da fixture e reproduzi `AttributeError: 'NoneType' object has no attribute 'tarefa'` na linha 909. Os tracebacks da pista ficam [não verificado]. [app/folha/tests/test_retrato_por_que_por_dia.py:350] [app/folha/fora_da_folha.py:208] [app/folha/fora_da_folha.py:221] [app/chamados/services/tarefa_do_dia.py:909] [nao verificado]

**Ambiente e base.** O anexo também lista os testes de pares e de JSON como `ERROR` no `RED_base`. No pai `8cca5719b`, o caminho passa pela `_porta` que a fixture intercepta. A causa dos dois erros do pai e qualquer efeito do repouso C7 `57796e460` sobre o resultado da pista ficam [não verificado]. A checagem isolada dos quatro selos passou com o produtor do pai, falhou com o da c1 e passou com a cura proposta em memória. [8cca5719b/app/folha/fora_da_folha.py:233] [app/folha/tests/test_retrato_por_que_por_dia.py:353] [app/folha/tests/test_retrato_por_que_por_dia.py:977] [app/folha/export.py:1395]

## 03/12 09:33 · sessao 862edb03cea5 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

**RESUMO** Referência antiga no teste, com a divergência já presente na base da c2y (`59600163c:app/ponto/motor_calculo_v2.py:3213`, `039c869f3:app/ponto/motor_calculo_v2.py:3432`) | Cura em `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–75` | Próximo passo proposto: **c2z construtor, só no teste**.

1. **O que o teste compara.** Para cada classe, calcula o SHA-256 do texto-fonte inteiro retornado por `inspect.getsource`, retirando as quebras de linha finais, e compara com um hash literal. Os dois literais foram extraídos de `59600163c`. O teste consulta o fonte das classes importadas na execução e usa os hashes fixos como referência. `app/ponto/tests/test_ramo2b_c2u_escopo.py:13,72–79`, `59600163c:app/ponto/motor_calculo_v2.py:2975,3677`.

2. **Por que caiu e de quem é a queda.** No corpo antigo de `MotorTurnoPartido`, o laço registrava todos os minutos trabalhados de cada período na dobra do feriado e o alerta usava `trab_dia`. Na c2y, o bloco chama `_escrever_dobra_do_dia(periodos_dia)`, que exclui o suprimido da dobra, e o alerta usa `_dobra`. A mudança veio de `20d14dfaa` e entrou no `main` em `03e430f59`, antes da C7. Os corpos das duas classes são idênticos no `main` usado no encaixe (`bf674e931`), na base `039c869f3`, na c2y e em `57796e460`. A falha registrada é do teste com a referência antiga. `59600163c:app/ponto/motor_calculo_v2.py:3213–3228`, `20d14dfaa:app/ponto/motor_calculo_v2.py:3272`, `03e430f59:app/ponto/motor_calculo_v2.py:3287`, `bf674e931:app/ponto/motor_calculo_v2.py:3062,3755`, `039c869f3:app/ponto/motor_calculo_v2.py:3193,3902`, `f4ac27a9c:app/ponto/motor_calculo_v2.py:3164,3402–3411,3873`, `57796e460:app/ponto/motor_calculo_v2.py:3062,3755`, `green_falha.txt:18–32`.

3. **Cura exata.** Na linha 73, documentar `bf674e931:app/ponto/motor_calculo_v2.py` como fonte dos hashes. Na linha 75, trocar o esperado de `MotorTurnoPartido` por `1f7ea603d29fdfbd9c499be22f1b1c63db9b870a14ce7e068d8a6decfbde0152`. Preservar o hash de `MotorTurnoPartidoNoturno` e a igualdade exata do SHA-256 do fonte inteiro para as duas classes. O recálculo em leitura bateu para ambas na base e na c2y. `app/ponto/tests/test_ramo2b_c2u_escopo.py:73–79`, `bf674e931:app/ponto/motor_calculo_v2.py:3062,3755`, `039c869f3:app/ponto/motor_calculo_v2.py:3193,3902`, `f4ac27a9c:app/ponto/motor_calculo_v2.py:3164,3873`. Placar da pista após a cura: [nao verificado].

## 03/12 09:32 · sessao 06ff8a0ae23c · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 2 | próximo: tratar falhas CDP durante o encerramento e ajustar os controles de falha esperada | onde: [smoke_feriado_chromium_sonda.js:107](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:107), [test_smoke_clique_feriado_vira_trabalho.py:611](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:611)

### 1. Os três bloqueios da c9

1. **Aceite sem medição concluída — curado no lançador, com regressão nos testes consumidores.** Na c9, o coletor de console podia emitir `pronto: true` com `motivo` antes de o corpo da medição rodar, e o lançador aceitava esse sinal. A c10 exige a etapa final e `motivo` nulo ou ausente. A rejeição preserva as medidas, grava `pronto: false` e marca saída `1`. Com isso, os três controles de falha esperada — gatilho ausente, drawer fechado e exceção na medição — param na exigência de saída `0`, antes de conferir o diagnóstico. O validador desses controles também exige `pronto: true`. [Coletor:44](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:44) · [Lançador:182](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:182) · [Validador:532](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:532) · [Controles:634](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:634)
2. **Erros CDP e de pipe — cura parcial.** O auxiliar da c9 aceitava `exceptionDetails` com texto vazio, o prazo podia terminar com saída `0` e JSON inválido ou falhas dos pipes herdados escapavam do diagnóstico estruturado. A c10 trata esses casos e invalida o sinal se a limpeza do auxiliar falhar. Ainda há uma saída `0` com erro de CDP no encerramento, descrita no item 3. [Resposta CDP:58](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:58) · [Leitura e escrita:27](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:27) · [Prazo:318](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:318) · [Limpeza:264](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_controlado.js:264)
3. **Ponte de ações do feriado — curada.** Na c9, a string local `acao`, lida do JSON, encobria a função da ponte. A c10 usa `pedeAcao` nas chamadas geradas. Em memória, a fonte atual pediu `temDrawer`, `abreDrawer` e `fechaDrawer` tanto para `feriado` quanto para `batida`. Com o nome antigo, as duas variantes falharam antes do primeiro pedido com `acao is not a function`. [String local:136](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:136) · [Ponte:190](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:190) · [Transformação:237](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:237)

### 2. A página consegue produzir sucesso sem a sonda?

**Nenhum caminho encontrado no código revisado.** O aceite exige o binding nativo do mundo isolado, na sessão e no frame esperados. O lançador ainda compara a identidade do documento. Atribuições a `window.*` e `postMessage` ficam fora desse caminho. O encaminhamento do console chama o coletor isolado com um texto serializado e produz um `motivo`, inclusive quando o texto é vazio. A c10 rejeita esse terminal. O simulador pode fabricar um evento de binding sem executar a medição, por construção. Esse evento vem do filho CDP controlado. Chromium real fica [nao verificado]. [Registro do binding:292](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:292) · [Identidade:165](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:165) · [Console:243](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium.js:243) · [Simulador:88](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_controlado.js:88)

### 3. Diagnóstico e código de saída

- **Saída `0` com erro confirmado em memória.** Após publicar `pronto: true`, o lançador entra em encerramento. A guarda `!encerrando` descarta `Inspector.targetCrashed` mesmo na sessão correta. Com o filho fechando em `0` e os pipes completos, o lançador também termina em `0`, sem diagnóstico do crash. A ocorrência dessa sequência em Chromium real fica [nao verificado]. [Guarda:105](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:105) · [Fechamento:129](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:129)
- **Saída `1` com diagnóstico incompleto, também confirmado em memória.** Um quadro inválido aborta o laço de leitura do lote. Um erro válido de `Runtime.evaluate` que venha logo depois, no mesmo trecho, é descartado. Só o erro de JSON do `CDP fd 4` aparece. [Parser:27](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:27)

### 4. Onde os testes novos mordem [nao verificado]

Os resultados e diagnósticos esperados apareceram em memória, com CDP e pipes simulados. A execução integral da suíte em Node e Chromium fica [nao verificado]. [nao verificado]

| Caso | Primeira asserção que acusa a falta da cura |
|---|---|
| Três terminais inválidos | Espera saída `1`. Sem a guarda, os três saem `0`. [Teste:166](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:166) |
| Prazo sem medição e com parcial | O motivo já existia. A diferença é a saída `1`. A largura parcial também é conferida. [Teste:180](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:180) |
| Alvo fechado com Chromium vivo | Exige o par `Target.detachedFromTarget` e motivo. Sem o tratamento, só aparece o prazo. [Caso:186](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:186) · [Asserção:560](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:560) |
| JSON inválido | Exige diagnóstico estruturado de `CDP fd 4`. Na c9 o parser lançava antes do diagnóstico. [Teste:232](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:232) |
| Exceção CDP com texto vazio | Exige o diagnóstico de `Runtime.evaluate`. Sem a cura, o sinal sobrevive e a saída é `0`. [Teste:258](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:258) |
| Pipes herdados, fd 3 e fd 4 | Exige o canal e o motivo no diagnóstico do simulador. Na c9 faltava o tratador de leitura e a escrita síncrona podia lançar direto. [Teste:289](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:289) |
| Ponte do drawer, nas duas ações | Com o nome antigo, o processo ainda sai `0`. A comparação dos pedidos e do motivo acusa a regressão. [Teste:335](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:335) · [Asserção:338](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/test_smoke_feriado_chromium.py:338) |

### 5. Capturas e escopo

Os novos tratadores de rejeição registram por método ou canal, ou devolvem o erro como resposta CDP. A deduplicação suprime a repetição do mesmo objeto de erro após o primeiro registro. Os silêncios que encontrei são a guarda de encerramento e o descarte do restante do lote. [Deduplicação:17](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_sonda.js:17) · [Resposta do auxiliar:335](/home/ronald/codex_ws/f3327e376a12575f7b0cc3042b8744e2e98a1339/app/core/tests/smoke_feriado_chromium_controlado.js:335)

Os quatro blobs da cópia conferem com o `delta.diff` anexo e estão no escopo autorizado. O `HEAD~1..HEAD` completo e a ausência de alterações fora do anexo ficam [nao verificado].

## 03/12 09:31 · sessao 20583d251025 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — A c17 verifica por AST as duas chamadas da cadeia `montar_chamados_fio → carga_dos_cartoes_do_fio → chamado_que_lista`. O selo passou com rc 0 e caiu com rc 1 em cada mutante. O diff ficou restrito ao teste. `app/chamados/tests/test_validar_pergunta_listada.py:83`

| item | sitio | RED | mutante | rc |
|---|---|---|---|---:|
| c16 | `dfb96e003:app/chamados/tests/test_validar_pergunta_listada.py:87` | A busca textual falha porque a chamada ao juiz está no helper. | — | 1 |
| c17 | `app/chamados/tests/test_validar_pergunta_listada.py:89` | — | — | 0 |
| Helper → juiz | `app/chamados/services/fio.py:346` | A asserção da linha 98 acusa a falta de `chamado_que_lista`. | Usa só `p.chamado_destino_id` e deixa a chamada original em comentário. | 1 |
| Montador → helper | `app/chamados/services/fio.py:377` | A asserção da linha 98 acusa a falta de `carga_dos_cartoes_do_fio`. | Atribui cinco dicionários vazios e deixa a chamada original em comentário. | 1 |

Executei apenas `test_um_juiz_tres_consumidores` com `unittest`, sem banco e com os mutantes em memória. O módulo completo no runner Django fica [nao verificado]. `app/chamados/tests/test_validar_pergunta_listada.py:54` · `app/chamados/tests/test_validar_pergunta_listada.py:83`

```text
OBRA: E4C-F5-82-FALTA

Verifica por AST a cadeia de chamadas do fio ao juiz da âncora

LEI-AKITA origem=app/chamados/tests/test_validar_pergunta_listada.py:87, testemunha=chamado_que_lista, RED=c16 falha na busca textual e a c17 falha pela chamada ausente em cada mutante (rc 1), quem-mais-le=processar_post_fio (app/chamados/services/fio.py:784) e detalhe_local (app/chamados/views.py:506), juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 09:31 · sessao 921f61ae5795 · FIO-DUP · leitura · origem=Code

**RESUMO — 13 falhas: 4 tetos de queries excedidos após a ampliação do gate, 1 teste novo de ressurreição que registrou zero chamadas à porta e 7 falhas de OS6 ligadas ao mesmo dublê incompleto. Nenhuma queda em `8cca5719b` está demonstrada [nao verificado].** `app/ponto/tests/test_selo_chokepoint_escrita.py:349`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:622`, `app/ponto/tests/test_os6_turno_aberto_saida.py:481`, `app/chamados/models.py:733`.

| teste | causa | sítio | da c3? | [nao verificado]
|---|---|---|---|
| `test_gate_da_premissa_fecha_com_dia_e_celula` | Teto **64 > 62**. O fechamento passou na asserção anterior. `app/ponto/tests/test_selo_chokepoint_escrita.py:453–454` | **Código:** reduzir as leituras do gate de conversa em `app/chamados/models.py:735–736` e `app/ponto/supra_juiz.py:572–575`. O teto está em `app/ponto/tests/test_selo_chokepoint_escrita.py:134`. | **Sim, pelo caminho de código.** A categoria `Ausencia` antes pulava o gate. `app/ponto/tests/test_selo_chokepoint_escrita.py:439–442`, `8cca5719b:app/chamados/models.py:743`. |
| `test_gravar_estado_sem_pergunta` | Teto **32 > 30**. Apesar do nome, a captura envolve `reconciliar()` inteiro, que chama o gate antes de gravar o estado. `app/ponto/tests/test_selo_chokepoint_escrita.py:417–421`, `app/chamados/models.py:678–682`, `:713` | **Código:** mesmo gate e mesmas leituras. O teto está em `app/ponto/tests/test_selo_chokepoint_escrita.py:124`. | **Sim, pelo caminho de código.** A categoria `turno_aberto` antes pulava o gate. `app/ponto/tests/test_selo_chokepoint_escrita.py:356–360`, `8cca5719b:app/chamados/models.py:743`. |
| `test_registrar_batida_com_1_furo_vivo_que_ela_fecha` | Teto **255 > 254**. O chamado fechou. `app/ponto/tests/test_selo_chokepoint_escrita.py:491–494` | **Código:** reaproveitar a carga de destino do cartório e tratar em lote a leitura de origem que hoje roda no gate de cada chamado. `app/ponto/services/cartorio.py:145–146`, `:1583–1587`, `app/ponto/supra_juiz.py:552–575`. Teto em `app/ponto/tests/test_selo_chokepoint_escrita.py:218`. | **Sim, pelo caminho de código.** A batida leva um chamado `Ausencia` ao gate ampliado. `app/ponto/tests/test_selo_chokepoint_escrita.py:472–485`, `app/chamados/models.py:733–736`. |
| `test_registrar_batida_com_3_furos_vivos_que_ela_fecha` | Teto **321 > 318**. Os três chamados fecharam. O excesso de **+3**, ante **+1** com um chamado, é compatível com a consulta de origem por chamado. A atribuição de cada SQL é [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:491–499`, `app/ponto/supra_juiz.py:558`, `:573` | **Código:** mesma correção em lote. `app/ponto/services/cartorio.py:145–146`, `:1583–1587`, `app/ponto/supra_juiz.py:572–575`. Teto em `app/ponto/tests/test_selo_chokepoint_escrita.py:254`. | **Sim, pelo caminho de código.** O lote chama `reconciliar()` para cada candidato. `app/ponto/services/cartorio.py:1587`, `app/chamados/models.py:713`, `:733–736`. |
| `test_fio_dup_pula_sem_resolvedora_e_fio_vivo_mas_ressuscita_fio_morto` | **Zero chamadas** a `ressuscitar_perguntas`. A fixture prova que `p` morreu, mas o cartório decide pelo conjunto de resolvedoras e pelo estado do chamado. O desvio exato antes da chamada é [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:602–622`, `app/ponto/services/cartorio.py:1697–1728` | **Teste:** montar o caso positivo com chamado vivo, fio inteiro morto, sem resposta e com uma pergunta elegível. Há uma fixture de referência em `app/ponto/tests/test_o261_cobrado_le_o_fio.py:267–291`. Validar essas pré-condições antes da segunda chamada e incluir `out` e `linhas` no diagnóstico em `app/ponto/tests/test_fechar3_troca_escala_gate.py:602–629`. | **O teste é novo na c3.** A porta de ressurreição fica fora do gate alterado. Regressão funcional da c3 [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:589`, `app/ponto/services/cartorio.py:1705–1728`. |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | `ImportError` na retratação de premissa. O dublê de `ponto.supra_juiz` omite `perguntas_que_seguram_csf`. `app/ponto/tests/test_os6_turno_aberto_saida.py:481`, `:587` | **Teste:** fornecer essa função no dublê, com `**corte` e retorno `[]` para o cenário sem resposta pendente. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`, `app/chamados/models.py:735–738`. | **Sim, efeito da c3 sobre a fixture.** |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | Mesmo `ImportError` na segunda passada, após a falha de C7 injetada. `app/ponto/tests/test_os6_turno_aberto_saida.py:544–545`, `:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | Mesmo `ImportError` na repetição após a falha de carimbo injetada. `app/ponto/tests/test_os6_turno_aberto_saida.py:180–185`, `:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | Mesmo `ImportError` na repetição após a falha de C6 injetada. `app/ponto/tests/test_os6_turno_aberto_saida.py:546–554`, `:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | Mesmo `ImportError` no consumidor, antes das asserções finais de retenção. `app/ponto/tests/test_os6_turno_aberto_saida.py:586–605` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | O trace mostra o chamado ainda `aberto`. O código explica o sintoma: a retratação captura o erro da premissa e o consumidor ainda chega à fábrica. A falha injetada da fábrica, o carimbo e o fecho da disputa passam nas asserções anteriores. `app/chamados/reconciliador.py:1655–1660`, `:1532–1546`, `app/ponto/tests/test_os6_turno_aberto_saida.py:558–567` | **Teste:** completar o mesmo dublê e manter a asserção de fechamento. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`, `:567`. | **Sim, por inferência da mesma lacuna no dublê.** O trace deste caso mostra o status, e o import vem do gate. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`, `:567`, `app/chamados/models.py:733–736`. |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | Mesmo `ImportError` na repetição, depois das asserções sobre a falha de inserção K6. `app/ponto/tests/test_os6_turno_aberto_saida.py:570–587` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | Mesmo `ImportError` no evento corrente. O teste cai antes de conferir que o evento futuro ficou pendente. `app/ponto/tests/test_os6_turno_aberto_saida.py:555–557`, `:586–592` | **Teste:** completar o mesmo dublê. `app/ponto/tests/test_os6_turno_aberto_saida.py:481–482`. | **Sim, mesmo gate.** `app/chamados/models.py:733–736`. |

Os sete testes OS6 **já estão em `8cca5719b`**. Nessa base, o gate retorna antes do import para a categoria `turno_aberto` usada pela fixture. Isso explica por que o dublê passou a quebrar com a c3. O resultado da suíte na base segue [nao verificado]. `8cca5719b:app/ponto/tests/test_os6_turno_aberto_saida.py:91–113`, `8cca5719b:app/chamados/models.py:743–746`, `app/ponto/management/commands/processar_alertas_turno.py:335–345`.

Para os quatro tetos, a c4 deve preservar a proteção de **origem e destino** e medir o custo após reduzir as leituras. Se sobrar um custo legítimo, C8 exige justificar a subida ao lado de cada teto. `app/ponto/supra_juiz.py:561–576`, `PLANO_PISCADA.md:10–15`.

## 03/12 09:28 · sessao 42db9795c9cf · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO — A c16 quebrou a asserção textual da linha 87 ao extrair a carga do fio para um helper. A base da worktree já satisfazia essa asserção. A cura é no teste. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/services/fio.py:346` · `app/chamados/services/fio.py:377` · `dc4b9867d:app/chamados/services/fio.py:332`

1. **Causa.** O trace falha no `assertIn` que procura `chamado_que_lista` no fonte de `montar_chamados_fio`. Na c16, o montador chama `carga_dos_cartoes_do_fio` na linha 377. O helper chama `chamado_que_lista` na linha 346 e usa o resultado para agrupar as perguntas por cartão na linha 349. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/services/fio.py:377` · `app/chamados/services/fio.py:346` · `app/chamados/services/fio.py:349`

2. **Efeito da c16.** Conferi as três buscas textuais no fonte. Todas são satisfeitas na base `dc4b9867d` e no pai imediato `5b3135424`. Na c16, só a busca da linha 87 falha. A chamada direta ainda estava dentro do montador na linha 332 da base e na linha 354 do pai. Execução do teste Django nesses dois commits [nao verificado]. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/tests/test_validar_pergunta_listada.py:88` · `app/chamados/tests/test_validar_pergunta_listada.py:89` · `dc4b9867d:app/chamados/services/fio.py:332` · `5b3135424:app/chamados/services/fio.py:354`

3. **Cura.** Na linha 87, verificar a cadeia `montar_chamados_fio` → `carga_dos_cartoes_do_fio` → `chamado_que_lista`. A **Lei Única da Âncora** exige que a listagem e a validação usem a mesma regra: a pergunta fica no `chamado_destino` quando ele existe e cai no chamado da disputa quando falta destino. A listagem em lote e as duas portas de validação já leem essa regra. `app/chamados/tests/test_validar_pergunta_listada.py:87` · `app/chamados/services/fio.py:100` · `app/chamados/services/fio.py:117` · `app/chamados/services/fio.py:377` · `app/chamados/services/fio.py:346` · `app/chamados/services/fio.py:784` · `app/chamados/views.py:506`

## 03/12 09:27 · sessao 7f64aad74f38 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

RESUMO — A `ESPERA_UNICA` já detecta a chegada do `.rc`. O rascunho põe o disparo em `bin/acorda.py`, fora do turno da sessão, para executar uma vez o `lanca.sh` que a sessão armou no `PROXIMO.md`. O diff passou em `git apply --check` contra a cópia. A identidade do HEAD e a meta de 6 h estão [nao verificado]. `bin/disjuntor.py:2767–2774` · `app/docs/PROMPTS.md:3402–3404`

## 1. Onde o rc chega

- **`ESPERA_UNICA` é o ponto que já vê a chegada.** Ela consulta os órfãos ao entrar, procura `.rc` por `ctime` para pegar publicação por `rename`, e lista os caminhos encontrados. Seu laço depende de um comando da sessão e só entra se a consulta inicial devolver `0`. Há registro de `rc 3` por OCIOSA impedindo que ela durma. Serve como referência de observação. O escritor único do disparo proposto é o executor destacado. `bin/disjuntor.py:2767–2774` · `app/docs/RELATO.md:87`
- **`rc_sem_colher.py` é a consulta.** Ele seleciona o `.rc` mais recente da obra e cruza caminho, hora e marcas de colheita. O Stop prova `ESPERANDO` e libera ou avisa no fechamento do turno. O wrapper publica um sidecar terminal do construtor, uma borda específica desse produtor. `bin/rc_sem_colher.py:135–181,441–467` · `bin/hook_stop_fila1.py:896–905,1818–1828` · `bin/codex_pergunta.sh:723–744`

## 2. O mínimo no `PROXIMO.md`

A sessão admite a obra, prepara a cópia e escreve o lançador. Para esta fatia, proponho armar **RED-CERTO e inteira pré-Opus**. O RED pode ser armado quando o produtor publicar um `r.rc` verde que certifique que `mut.json` e os insumos foram preparados. A inteira pode ser armada no `r.rc` verde do RED-CERTO da mesma candidata congelada. Chamadas Codex ficam com a sessão nesta entrega. A entrada interna ainda precisa da porta comum de anexos e B3 e da vinculação da reserva ao início efetivo. `app/docs/PROMPTS.md:3364,3402–3404` · `app/docs/RELATO.md:72–79` · `bin/disjuntor.py:2340–2379,3078–3102` · `bin/codex_pergunta.sh:938–984`

Formato proposto, com caminhos relativos a `logs/<OBRA>/`. Os literais `armada` e `pista` são a adesão explícita ao disparo. Os valores dos arquivos vivos estão [nao verificado]. `app/docs/PROMPTS.md:3404` · `app/docs/RELATO.md:75` · `bin/acorda.py:19–42` no diff

```markdown
- estado: armada
- quem: pista
- travada por: red19/r.rc
- proximo: inteira pre-opus da volta 19
- lanca: inteira19/lanca.sh
```

A sessão publica o cabeçalho por `rename` sob `logs/acorda/lanca.lock`. Para passo armado, `travada por` aponta para **um recibo terminal exato**, publicado por `rename` com `rc=0` ou `0`. Se houver várias condições, a sessão aponta para um recibo que já as certifique ou deixa a etapa para despacho manual. Cada execução usa caminhos novos e imutáveis, inclusive para o recibo e o lançador. A sessão deixa `ACORDA_SHA` fixado no lançador para cada chamada à suite. `proximo` é texto para a sessão. `bin/acorda.py:19–42,52–91` no diff · `bin/suite.sh:344–365` no diff · `app/docs/PROMPTS.md:3404`

## 3. Rascunho do patch

Depois do gatilho autorizado, a sessão pode subir o executor destacado a partir da raiz com `mkdir -p logs/acorda && setsid -f python3 bin/acorda.py </dev/null >>logs/acorda/observador.log 2>&1`. Ele confere os planos armados a cada 5 s, inclusive na retomada, sem ordenar obras ou inferir etapas. A `ESPERA_UNICA` desta cópia continua podendo acordar por `.rc`. O disparo automático independe desse turno. O re-pouso que autoriza a ativação está [nao verificado]. `app/docs/PROMPTS.md:3402` · `bin/disjuntor.py:2767–2774` · `bin/acorda.py:52–112` no diff

- **Uma vez e com trilha.** Sob a mesma trava, `RESERVADO` grava e sincroniza a marca antes de abrir o shell. Tanto o caminho do `rc` quanto o do `lanca.sh` impedem repetição. `LANCADO` grava data, `HH:MM:SS`, PID do executor e do shell, recibo e lançador. Prova de início do job vem do ID e do recibo da suite. Uma reserva sem confirmação fica pendente de reconciliação. A trilha fica em `logs/acorda/disparos.tsv`, fora da pasta da obra que o leitor usa para inferir colheita. `bin/acorda.py:45–91` no diff · `bin/suite.sh:446–498` · `bin/rc_sem_colher.py:135–181`
- **Banco e sombra.** A VM já passa por `trava_teste.sh`. A rota remota chama `pista3 pede` e acompanha o ID aceito. O executor remoto e a exclusão por banco na pista viva estão [nao verificado]. A sombra já usa `logs/sombra.lock` para `--refazer`, `--bloco` e `--com-a-sombra`. O rascunho reaproveita as filas existentes, sem acrescentar trava de banco ou de sombra. A trava nova ordena reserva, pausa e envio. O ajuste na suite fecha a ida à VM quando a rota automática encontra um aceite incerto. A ordem do portão da sombra segue sendo uma decisão da sessão. `bin/suite.sh:441–453,501–507,559–570` · `bin/trava_teste.sh:21–42` · `bin/sombra_trava.sh:15–38` · `bin/sombra.sh:436–461` · `app/docs/PROMPTS.md:3403`
- **Verificação.** A cópia veio sem `.git`. Conferi a aplicação do diff em modo de checagem, a sintaxe e, em memória, o disparo, as recusas e a deduplicação com `Popen` simulado. Pista, concorrência real e recuperação após queda estão [nao verificado]. `bin/acorda.py:19–91` no diff · `bin/tests/test_suite_rota_pista.sh:189–213`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
new file mode 100644
--- /dev/null
+++ b/bin/acorda.py
@@ -0,0 +1,112 @@
+#!/usr/bin/env python3
+"""Dispara passos mecanicos ja armados no PROXIMO.md da obra."""
+import argparse
+import fcntl
+import os
+import re
+import subprocess
+import time
+from pathlib import Path
+
+
+_CAMPOS = {'- estado', '- quem', '- travada por', '- lanca'}
+
+
+def _arquivo(p):
+    return p.is_file() and p.resolve() == p
+
+
+def _plano(p):
+    if not _arquivo(p):
+        return None
+    campos = {}
+    for linha in p.read_text().splitlines():
+        chave, _, valor = linha.partition(':')
+        if chave in _CAMPOS:
+            if chave in campos:
+                return None
+            campos[chave] = valor.strip()
+    if (campos.get('- estado'), campos.get('- quem')) != ('armada', 'pista'):
+        return None
+
+    etapa = r'[A-Za-z0-9][A-Za-z0-9_.-]*'
+    rc = campos.get('- travada por', '')
+    lanca = campos.get('- lanca', '')
+    if not re.fullmatch(etapa + r'/r\.rc', rc) or not re.fullmatch(etapa + r'/lanca\.sh', lanca):
+        return None
+    rc, lanca = p.parent / rc, p.parent / lanca
+    if rc.parent == lanca.parent or os.path.lexists(lanca.with_name('r.rc')):
+        return None
+    if _arquivo(rc) and _arquivo(lanca) and rc.read_text().strip() in ('rc=0', '0'):
+        return rc, lanca
+    return None
+
+
+def _registra(trilha, evento, rc, lanca, geracao, filho='-'):
+    hora = time.strftime('%Y-%m-%d %H:%M:%S')
+    trilha.write(f'{hora}\t{evento}\tacorda:{os.getpid()}\t{rc}\t{lanca}\t{geracao}\t{filho}\n')
+    trilha.flush()
+    os.fsync(trilha.fileno())
+
+
+def _passagem(raiz, registro, filhos):
+    with (registro / 'lanca.lock').open('a') as trava:
+        fcntl.flock(trava, fcntl.LOCK_EX)
+        if os.path.lexists(registro / 'pausada'):
+            return
+        seq = registro / 'geracao'
+        geracao = seq.read_text().strip() if seq.exists() else '0'
+        if not re.fullmatch(r'[0-9]+', geracao):
+            raise ValueError('acorda: geracao invalida')
+
+        with (registro / 'disparos.tsv').open('a+') as trilha:
+            trilha.seek(0)
+            rcs, lancas = set(), set()
+            for linha in trilha:
+                if not linha.endswith('\n'):
+                    raise ValueError('acorda: trilha incompleta')
+                _, evento, _, rc, lanca, _, _ = linha.rstrip('\n').split('\t')
+                if evento == 'RESERVADO':
+                    rcs.add(rc)
+                    lancas.add(lanca)
+
+            for p in (raiz / 'logs').glob('*/PROXIMO.md'):
+                if not re.fullmatch(r'[A-Z0-9][A-Z0-9-]+', p.parent.name):
+                    continue
+                plano = _plano(p)
+                if plano is None:
+                    continue
+                rc, lanca = plano
+                rc_rel, lanca_rel = str(rc.relative_to(raiz)), str(lanca.relative_to(raiz))
+                if rc_rel in rcs or lanca_rel in lancas:
+                    continue
+                with (registro / f'{p.parent.name}.{lanca.parent.name}.out').open('ab') as saida:
+                    _registra(trilha, 'RESERVADO', rc_rel, lanca_rel, geracao)
+                    filho = subprocess.Popen(
+                        ['/bin/bash', str(lanca)], cwd=raiz, start_new_session=True,
+                        env=dict(os.environ, ACORDA_GERACAO=geracao),
+                        stdin=subprocess.DEVNULL, stdout=saida, stderr=subprocess.STDOUT,
+                    )
+                _registra(trilha, 'LANCADO', rc_rel, lanca_rel, geracao, filho.pid)
+                filhos.append(filho)
+
+
+def main():
+    parser = argparse.ArgumentParser(description=__doc__)
+    parser.add_argument('--raiz', type=Path, default=Path(__file__).resolve().parent.parent)
+    parser.add_argument('--uma-vez', action='store_true')
+    args = parser.parse_args()
+    raiz = args.raiz.resolve()
+    registro = raiz / 'logs' / 'acorda'
+    registro.mkdir(parents=True, exist_ok=True)
+    filhos = []
+    while True:
+        _passagem(raiz, registro, filhos)
+        filhos[:] = [filho for filho in filhos if filho.poll() is None]
+        if args.uma_vez:
+            return
+        time.sleep(5)
+
+
+if __name__ == '__main__':
+    main()
diff --git a/bin/pausar.sh b/bin/pausar.sh
--- a/bin/pausar.sh
+++ b/bin/pausar.sh
@@ -30,4 +30,14 @@
   flock -w 30 "$_PM" || { echo "pausar: meta-trava $_VG/meta.lock nao veio em 30 s: nada mudou" >&2; exit 3; }   #V:meta
 }
 
+_ACORDA_SEQ=''
+_meta_acorda() {
+  local registro="$RAIZ/logs/acorda"
+  [ "$(realpath -m -- "$1")" = "$registro/pausada" ] || return 0
+  exec {_PA}>>"$registro/lanca.lock" && flock -w 75 "$_PA" || {
+    echo "pausar: trava do ACORDA indisponivel" >&2; exit 3;
+  }
+  _ACORDA_SEQ="$registro/geracao"
+}
+
 case "${1:-}" in
@@ -39,3 +49,4 @@
   --soltar)
     f="${2:?uso: --soltar <arquivo> \"<quem>\"}"; quem="${3:-?}"
+    _meta_acorda "$f"
     [ -f "$f" ] || { echo "nao estava pausado: $f"; exit 0; }
@@ -62,3 +73,10 @@
 cobre="${5:-}"
+_meta_acorda "$f"
+if [ -n "$_ACORDA_SEQ" ]; then
+  s=0
+  [ ! -e "$_ACORDA_SEQ" ] || s=$(cat "$_ACORDA_SEQ") || exit 3
+  [[ "$s" =~ ^[0-9]+$ ]] || exit 3
+  printf '%s\n' "$((10#$s + 1))" > "$_ACORDA_SEQ.novo" && mv -fT "$_ACORDA_SEQ.novo" "$_ACORDA_SEQ" || exit 3
+fi
 {
   echo "QUEM=$quem"
diff --git a/bin/suite.sh b/bin/suite.sh
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -344,7 +344,21 @@
 _RP_SSH=(ssh -o BatchMode=yes -o ConnectTimeout=5)
 _RP_VM=''
 _rota_vm() { echo "ROTA VM: $*"; _RP_VM=1; }
 _rota_infra() { echo "ERRO-INFRA PISTA: $*"; echo "bin/suite.sh: ERRO-INFRA PISTA: $* -- rc 71, nao cai na VM" >&2; return 71; } [nao verificado]
+_pede_pista() (
+  local sha_pedido="$1" registro="$RAIZ/logs/acorda" geracao=0
+  shift
+  if [ -n "${ACORDA_GERACAO:-}" ]; then
+    [ "$sha_pedido" = "${ACORDA_SHA:-}" ] || { echo "ACORDA: SHA fora do plano" >&2; return 71; }
+    exec 9>>"$registro/lanca.lock" && flock -w 75 9 || return 71
+    [ ! -e "$registro/geracao" ] || geracao=$(cat "$registro/geracao") || return 71
+    if [ -e "$registro/pausada" ] || [ -L "$registro/pausada" ] || [ "$geracao" != "$ACORDA_GERACAO" ]; then
+      echo "ACORDA: pausa ou geracao superada" >&2
+      return 71
+    fi
+  fi
+  timeout -k 5 60 "${_RP_SSH[@]}" pista3 "$@" 2>&1
+)
 _rp_ts() {   # "AAAA-MM-DD HH:MM:SS" -> epoch; saida vazia = nao leu (o `date -d ""` do GNU daria a meia-noite)
   [[ "$1" =~ ^[0-9]{4}-[0-9]{2}-[0-9]{2}\ [0-9]{2}:[0-9]{2}:[0-9]{2}$ ]] || return 0
   date -d "$1" +%s 2>/dev/null
@@ -369,3 +383,7 @@
   st=$(timeout -k 5 30 git --no-optional-locks -C "$DIR" status --porcelain --ignore-submodules=none --untracked-files=all --ignored=matching 2>/dev/null) \
     || { _rota_vm "git status de '$DIR' falhou"; return; }
+  if [ -n "${ACORDA_GERACAO:-}" ] && [ -n "$(sed '/^!! /d' <<< "$st")" ]; then
+    _rota_infra "ACORDA: copia suja"
+    return 71
+  fi
   # o run da VM monta app/ inteiro; a foto so leva o que o git ve: IGNORADO em app/ (fora __pycache__/.pyc e o
@@ -443,5 +461,5 @@
   # --only por ultimo: o resto sao labels (ja na forma de label, sem glob: set -f). Sem recorte (a inteira pre-opus) vao as
   # LABELS da regua, a MESMA fonte que o executor da VM usa (${ONLY:-$LABELS}); recorte explicito leva o argv que a VM receberia
   args+=(--only ${ONLY:-$LABELS})
-  out=$(timeout -k 5 60 "${_RP_SSH[@]}" pista3 "${args[@]}" 2>&1); rc=$?
+  out=$(_pede_pista "$sha" "${args[@]}" 2>&1); rc=$?
   id=$(/bin/grep -xE "[0-9]{10}_${sha:0:8}" <<< "$out" | tail -1)   # a linha do id; aviso no stderr nao a apaga
@@ -505,6 +523,10 @@
   case "$MOTIVO" in pouso*) _rota_vm "--motivo '$MOTIVO': pouso fica na VM (a pista nao certifica pouso por esta porta)" ;; [nao verificado]
     *) _rota_pista; _rp=$? ;; esac
   [ -n "$_RP_VM" ] || exit "$_rp"   # aceito: o rc e o do job (ou 71 ERRO-INFRA); so ROTA VM segue para a trava
 fi
+if [ -n "${ACORDA_GERACAO:-}" ]; then
+  _rota_infra "ACORDA: pedido de pista sem comprovacao de execucao"
+  exit 71
+fi
 
 # A SENHA SO PELO ARQUIVO, NUNCA NO ARGV (corte 25/09 08:4x, SEGREDO-FORA-DO-ARGV): argv e publico e
```

## 4. RED e mutantes

Num selo de host, usar uma árvore descartável, um `lanca.sh` que só acrescente uma linha a um contador e `acorda.py --raiz <árvore> --uma-vez`. Esperar o contador aparecer antes de concluir o positivo. Nos negativos, usar o mesmo lançador e terminar com um controle positivo para provar que o preparo estava válido. Para a suite, reaproveitar o SSH e a trava simulados do selo da rota. Os resultados abaixo são asserções propostas. O ensaio ponta a ponta está [nao verificado]. `bin/acorda.py:82–108` no diff · `bin/tests/test_rc_sem_colher.sh:835–843` · `bin/tests/test_suite_rota_pista.sh:189–213`

| caso | sitio | sem patch | com patch |
|---|---|---|---|
| Publicar por `rename` o `r.rc` verde nomeado no plano armado | `bin/disjuntor.py:2767–2774` · `bin/acorda.py:19–42,73–91` no diff | A espera vê o rc. Contador `0`, RED. | Contador `1`, uma reserva e um lançamento para o par. Morre o mutante que só registra e omite `Popen`. |
| Chega `outro/r.rc`, enquanto `travada por: red/r.rc` segue ausente | `bin/acorda.py:32–42` no diff | Contador `0`. Controle negativo. | Contador `0` e zero reservas. Ao publicar `red/r.rc` verde, sobe para `1`. Morrem os mutantes que usam qualquer rc da obra ou dispensam o rc da trava. |
| O rc da trava chega vermelho | `bin/acorda.py:36–42` no diff | Contador `0`. Controle negativo. | Contador `0`. Morre o mutante que aceita qualquer conteúdo terminal. |
| Repetir a observação, inclusive com dois executores concorrentes. Depois trocar só o rc ou só o lançador | `bin/acorda.py:52–91` no diff | Contador `0`, RED na asserção de exatamente um. | Contador `1`. Morrem os mutantes que retiram a trava, registram só depois de abrir o shell ou deduplicam apenas pelo par completo. |
| Simular queda após persistir `RESERVADO`, antes de `LANCADO` | `bin/acorda.py:45–50,63–91` no diff | A reserva inexiste. | A retomada conserva a reserva. Morre o mutante que deduplica só por `LANCADO`. |
| `PROXIMO.md` sem `lanca`, escrito antes do rc órfão | `bin/rc_sem_colher.py:168–181,447–454` · `bin/acorda.py:32–42` no diff | Contador `0` e `RC SEM COLHER`. Controle de regressão. | Mesma saída e zero reservas. Morre o mutante que descobre um lançador por conta própria. |
| A pista pode ter aceitado o pedido, mas a resposta vem sem ID | `bin/suite.sh:446–453,501–507` · `bin/suite.sh:523–532` no diff | A rota atual pode chegar à trava da VM. | Um `pede`, zero idas à VM, `rc 71`. Morre o mutante que restaura o fallback no disparo armado. |
| Pausar e soltar entre a abertura do shell e o envio à pista | `bin/pausar.sh:73–82` · `bin/suite.sh:348–361` no diff | A borda de envio desconhece a geração do piloto. | Zero `pede` para a geração anterior. Morre o mutante que confere só a presença atual do arquivo de pausa. |

## 5. Medida do PRONTO

Medir **do `fim` da tentativa anterior ao `ini` da seguinte, na mesma obra**, com os dois `ini` dentro da janela de 6 h. O comando casa `ini` e `fim` pela chave do wrapper, conta sobreposição como zero espera e informa pares cujo `fim` ficou fora da janela ou faltou. `chamadas.log` mede tentativas do wrapper. Os disparos mecânicos têm prova na trilha do ACORDA. A linha de base publicada informa 70 passagens e mediana de 16 min. O algoritmo usado para produzi-la e o resultado pós-patch estão [nao verificado]. `bin/codex_pergunta.sh:709–714,729–734,772–773` · `app/docs/PROMPTS.md:3402` · `bin/acorda.py:45–50,82–91` no diff

Rodar na raiz, no relógio local do log, ao fechar as 6 h de uso. Para repetir a mesma janela, substituir `$(date '+%F %T')` pelo fim impresso na primeira execução. A saída é `0` para mediana **estritamente abaixo** de 5 min, `1` para 5 min ou mais e `2` para janela sem pares mensuráveis. `bin/codex_pergunta.sh:729–734,772–773` · `app/docs/PROMPTS.md:3402`

```bash
python3 - logs/codex/chamadas.log "$(date '+%F %T')" <<'PY'
from collections import defaultdict
from datetime import datetime, timedelta
from itertools import pairwise
from statistics import median
import sys

fim = datetime.fromisoformat(sys.argv[2])
inicio = fim - timedelta(hours=6)
por_obra = defaultdict(list)
pendentes = {}

with open(sys.argv[1], encoding='utf-8', errors='replace') as entrada:
    for linha in entrada:
        p = linha.split('\t', 6)
        if len(p) < 7 or p[5] not in ('ini', 'fim'):
            continue
        hora = datetime.fromisoformat(p[0])
        chave = (p[1], p[3], p[4])
        if p[5] == 'ini':
            chamada = [hora, None]
            pendentes[chave] = chamada
            if inicio <= hora < fim:
                por_obra[p[1]].append(chamada)
        elif chave in pendentes:
            pendentes.pop(chave)[1] = hora

intervalos = []
sem_fim = sobrepostas = 0
for chamadas in por_obra.values():
    chamadas.sort(key=lambda c: c[0])
    for anterior, atual in pairwise(chamadas):
        if anterior[1] is None or anterior[1] >= fim:
            sem_fim += 1
            continue
        segundos = (atual[0] - anterior[1]).total_seconds()
        sobrepostas += segundos < 0
        intervalos.append(max(0, segundos))

print(f'janela=[{inicio}, {fim}) n={len(intervalos)} sem_fim_na_janela={sem_fim} sobrepostas={sobrepostas}')
if not intervalos:
    raise SystemExit(2)
m = median(intervalos)
print(f'mediana_min={m / 60:.3f} pronto={int(m < 300)}')
raise SystemExit(0 if m < 300 else 1)
PY
```

## 03/12 09:22 · sessao 1ba597f117a7 · C7-TELA-ADMIN-ENCERRA · sonda · origem=Code

RESUMO — Melhor candidato da saída: colab `1058`, disputa `8649`. Marcar só `#66135` e observar `#66136`. Competência aberta, ausência de tranca no dia e elegibilidade de `#66135` para o encerramento em produção [nao verificado].

**Por que esse caso.** O recorte lista exatamente duas vivas, ambas em `02/12/2026`, o par mais recente entre os casos com duas vivas [nao verificado]. O juiz elimina perguntas quando a tranca se aplica, mas um toque administrativo posterior pode devolver a pergunta à fila mesmo com a competência trancada. A seleção também pode ser recusada se `#66135` tiver resposta sem veredito. `app/chamados/juizes.py:1132`, `app/chamados/juizes.py:1141`, `app/chamados/juizes.py:1515`, `app/chamados/models.py:2215`

**Antes.** `/chamados/colaborador/1058/disputas/` lista as disputas abertas. O cartão `#8649` mostra todas as perguntas com caixa de seleção, estado, marco, dia e texto. Marcar só `#66135`, preencher o motivo e enviar. `app/chamados/urls.py:23`, `app/chamados/views_disputa_admin.py:43`, `app/templates/chamados/disputa_admin.html:13`

**Depois, se o ato for aceito e `#66136` seguir viva.** O cartão `#8649` continua na tela com `#66135` como **Resolvida** e `#66136` ainda listada. O aviso exibe `_SEGUE_ABERTA` seguido de `_ENCERRADAS`: “O motivo ficou registrado. A disputa segue aberta: ainda há pergunta viva ou resposta sem veredito. Perguntas encerradas: #66135.” `app/chamados/models.py:2325`, `app/chamados/models.py:3518`, `app/templates/chamados/disputa_admin.html:21`, `app/chamados/views_disputa_admin.py:28`, `app/chamados/views_disputa_admin.py:83`, `app/chamados/views_disputa_admin.py:105`

**Sonda.** Não sei se falhou. O recorte termina em `TOTAL`. `rc`, eventual erro e hash da cópia [nao verificado].

## 03/12 09:17 · sessao 060175cf84e7 · RESOLVER-PASSA-NA-FRENTE · censo · origem=Code

RESUMO: achado 3 | proximo: c1 construtor | onde: app/ponto/services/veredito_celula.py:216

## CENSO

leitores:

- Oferta do Resolver. `resolver_dia_oferecido` lê último recurso, data passada e status do dia. O cálculo de último recurso exclui dia com pergunta viva. A grade lê a oferta para exibir o botão avulso e o checkbox do lote. app/colaboradores/services/calendario.py:97 app/colaboradores/services/calendario.py:117 app/colaboradores/services/calendario.py:779 app/templates/colaboradores/partials/_calendario_grade.html:138
- Perguntas do dia. `fechar_o_fio_do_dia` lê as candidatas por colaborador e dia do turno, exclui conversas e confirma a vitalidade pelo C6 sob a trava. O app identifica pendência pela leitura composta, pelo juiz `pergunta_respondida` e pela disputa aberta. app/ponto/services/veredito_celula.py:176 app/ponto/services/veredito_celula.py:180 app/ponto/services/veredito_celula.py:193 app/chamados/services/pergunta_no_app.py:88
- `ato_motivo`. O modal do fio exibe esse campo nas linhas que recebe de `respostas_anteriores`. Essa seleção inclui respostas superadas, reaberturas e recusas. O `SILENCIO` gravado pelo Resolver fica fora dessa seleção. app/templates/chamados/partials/modal_fio.html:207 app/templates/chamados/partials/modal_fio.html:214 app/chamados/models.py:4197 app/chamados/models.py:4585
- Nota do chamado. O modal administrativo mostra `FollowupChamado.conteudo` e o histórico do chamado lê o mesmo conteúdo. A API de chamados também lê os followups, mas o filtro do colaborador só deixa passar nota de sistema que contenha `justificativa`. app/templates/chamados/partials/modal_fio.html:501 app/templates/chamados/partials/modal_fio.html:513 app/chamados/services/historico.py:80 app/api/views.py:1118 app/api/views.py:62
- `LogAuditoria` do Resolver. A tela de auditoria consulta as linhas e exibe `descricao`. O leitor `decisao_do_dia` busca a ação `veredito_celula` para obter autor e hora. app/core/views.py:709 app/templates/core/log_auditoria.html:73 app/ponto/services/veredito_celula.py:74 app/ponto/services/veredito_celula.py:115
- HISTÓRICO do app. `GET disputa/perguntas/` serializa `consulta_do_app()['historico']` com `DecisaoPergunta.composta`. Hoje a partição começa pelo universo vivo do C6, portanto o histórico atual não retém as perguntas encerradas pelo Resolver. app/api/urls.py:92 app/api/views.py:2553 app/api/views.py:2585 app/chamados/services/pergunta_no_app.py:65 app/chamados/services/pergunta_no_app.py:77
- Célula decidida pelo admin. `decisao_do_dia` lê `CelulaDia.veredito`, `veredito_via` e `veredito_em`, seleciona a via `admin` e já alimenta o calendário. `janela_atual(data, empresa)` dá o fim da competência que contém o dia. app/ponto/services/veredito_celula.py:76 app/ponto/services/veredito_celula.py:85 app/ponto/services/veredito_celula.py:107 app/colaboradores/services/calendario.py:445 app/ponto/janelas.py:60
- Trava e exportação. `competencia_trancada` lê a linha viva de `PeriodoFechado`. `competencia_entregue` lê o TXT vigente. A guarda de batida e flip consulta `ponto.janelas.competencia_fechada`, que lê `FechamentoMensal` aprovado ou exportado. O POST do Resolver segue direto ao serviço sem recusa geral de competência, e o C6 só consulta a tranca no fechamento das perguntas. app/ponto/services/fechamento.py:1600 app/folha/export.py:661 app/ponto/janelas.py:75 app/ponto/registro_batida.py:156 app/ponto/services/flip_batida.py:37 app/ponto/views.py:3546 app/ponto/services/veredito_celula.py:189 app/chamados/juizes.py:1515
- `VIAS_QUE_VENCEM_A_RESPOSTA` mora em `PerguntaDisputa`. Leem a tupla o C6 em `_pergunta_viva_calc` e a face SQL `q_vivas`. app/chamados/models.py:2981 app/chamados/juizes.py:1522 app/chamados/models.py:4004

escritores:

- Porta do Resolver. `POST celula/veredito/` recebe `data` no avulso ou `datas` no lote, exige `regularizar_batida` e despacha uma vez por dia distinto. Hoje o despacho segue sem ler ou passar motivo. app/ponto/urls.py:58 app/ponto/views.py:3524 app/ponto/views.py:3528 app/ponto/views.py:3548
- Fechamento de sempre do Resolver. `veredito_celula` chama `fechar_o_fio_do_dia`, que monta o `SILENCIO` com `ato_motivo` hoje fixado em `dia_decidido_pelo_admin: <data>`. `PerguntaDisputa.fechar_por_admin` carimba `admin_decidiu` por `carimbar_identidade`, que entrega projeção e ato ao mesmo `DecisaoPergunta.registrar`. app/ponto/services/veredito_celula.py:352 app/ponto/services/veredito_celula.py:200 app/chamados/models.py:3524 app/chamados/models.py:3752 app/chamados/models.py:5068
- Encerramento da C7. `encerrar_disputa_admin` lê o motivo e as perguntas escolhidas, chama `DisputaSupervisao.admin_encerra` e chega a `DisputaSupervisao.fechar`. A C7 monta seu `SILENCIO` e chama o mesmo `fechar_por_admin`. A view grava auditoria própria quando o ato fecha a disputa. app/chamados/views_disputa_admin.py:74 app/chamados/models.py:2350 app/chamados/models.py:2304 app/chamados/views_disputa_admin.py:88
- Chamado e nota. O fechamento do dia chama `transicionar_com_pauta` com `ChamadoColaborador.reconciliar`, que passa por `_gravar_estado`. Quando a transição ocorre, o fechamento chama `nota.anexar_ocorrencia` para gravar o `FollowupChamado`. O sinal da disputa fechada também passa por `reconciliar` para o chamado-pai e usa a mesma porta de nota. app/ponto/services/veredito_celula.py:207 app/chamados/models.py:682 app/chamados/models.py:213 app/chamados/services/nota.py:75 app/chamados/signals.py:44
- Célula e auditoria. O Resolver pede `lavrar_veredito(via='admin')` à porta da célula e registra o ato via `registrar_log`, que delega a `core.observ.evento`. A lavra também emite `veredito_celula` para a célula. app/ponto/services/veredito_celula.py:357 app/ponto/services/veredito_celula.py:361 app/ponto/portas/celula.py:1137 app/core/auditoria.py:19 app/core/observ.py:152

decisoes:

- Contrato V2 (1). Exigir motivo no avulso e no lote quando o dia tem pergunta aberta. Conferir a abertura antes das escritas do Resolver. app/ponto/views.py:3528 app/ponto/views.py:3548 app/ponto/services/veredito_celula.py:229 app/docs/RELATO.md:1059
- Contrato V2 (2). Com motivo, gravar `resolvido pelo supervisor antes da resposta` no `LogAuditoria`, na nota do chamado e no `ato_motivo` das perguntas encerradas pelo ato. app/ponto/services/veredito_celula.py:200 app/ponto/services/veredito_celula.py:210 app/ponto/services/veredito_celula.py:361 app/docs/BACKLOG.md:2107
- Contrato V2 (3). Mostrar `resolvido pelo supervisor` no HISTÓRICO do app até o fim da competência do dia, lendo a célula decidida pelo admin. app/api/views.py:2585 app/ponto/services/veredito_celula.py:85 app/ponto/janelas.py:60
- Contrato V2 (4). Recusar o dia trancado na porta, antes da primeira escrita, pela competência do dia. No lote, a reconciliação final hoje recebe o intervalo de todas as datas pedidas quando alguma tem sucesso. Esse caminho também precisa respeitar a recusa. app/ponto/services/veredito_celula.py:229 app/ponto/services/fechamento.py:1600 app/folha/export.py:661 app/ponto/views.py:3558 app/colaboradores/services/pos_vinculo.py:64
- Fechar pelo escritor de sempre deixado pela C7, sem fechamento novo. Manter `fechar_o_fio_do_dia` no Resolver e a cadeia comum `fechar_por_admin` → `carimbar_identidade` → `DecisaoPergunta.registrar`. Usar os escritores atuais de estado e de nota do chamado. app/ponto/services/veredito_celula.py:200 app/ponto/services/veredito_celula.py:208 app/chamados/models.py:2304 app/chamados/models.py:3541 app/chamados/models.py:3752
- Motivo só com pergunta aberta. Dia sem pergunta aberta segue pelo Resolver sem exigência de motivo e sem a frase reservada ao encerramento antes da resposta. app/ponto/views.py:3548 app/ponto/services/veredito_celula.py:180 app/docs/RELATO.md:1059
- Zero juiz novo. Reusar o C6, a leitura da célula e os juízes de competência existentes. app/chamados/juizes.py:919 app/ponto/services/veredito_celula.py:85 app/ponto/services/fechamento.py:1600 app/folha/export.py:661
- Zero migration. Usar os campos existentes de `DecisaoPergunta`, `FollowupChamado`, `LogAuditoria` e `CelulaDia`. app/chamados/models.py:4596 app/chamados/models.py:1834 app/core/models.py:285 app/escala/models.py:1783
- Sem tocar `VIAS_QUE_VENCEM_A_RESPOSTA` nem a oferta. A conferência da oferta no POST está registrada sem vez. app/chamados/models.py:2981 app/colaboradores/services/calendario.py:97 app/docs/BACKLOG.md:2108
- RED primeiro pela matriz C1-C7, cobrindo as portas e leitores do contrato V2. O requisito da matriz consta na cópia. O conteúdo de cada caso está [nao verificado]. app/docs/BACKLOG.md:2107 app/docs/RELATO.md:1059

Perguntas de lei: 0

## NOTAS

Há **um escritor de encerramento da pergunta e dois caminhos que o chamam**. O Resolver fecha o fio do dia por `fechar_o_fio_do_dia`. A C7 encerra as perguntas selecionadas por `DisputaSupervisao.fechar`, que também grava o estado da disputa quando ela pode fechar. Ambos chegam a `fechar_por_admin` e `DecisaoPergunta.registrar`. app/ponto/services/veredito_celula.py:160 app/ponto/services/veredito_celula.py:200 app/chamados/models.py:2304 app/chamados/models.py:2327 app/chamados/models.py:2340 app/chamados/models.py:3752

Censo por leitura estática da cópia entregue. Hash Git e execução dos fluxos [nao verificado].

## 03/12 09:17 · sessao 69cfb681f295 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO — Quatro módulos caem no RED_base em memória. Os casos #1 e #2 falham pelas asserções esperadas. Cada `antes` ocorre uma vez em `ea98b6dc9` e cada troca compila isoladamente. A propriedade HTML × PDF reutiliza o mutante #2 e sua execução com banco fica [nao verificado]. O mutante da folha derrubou a sonda em memória e seu módulo dotted fica [nao verificado]. O censo S3 passou nas duas versões, sem mutante de código para a edição de comentários. O teste vizinho do calendário ainda exige o título antigo e sua execução fica [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:128`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:145`, `app/colaboradores/tests/test_calendario_le_dia_pago.py:276`, `app/escala/tests/test_contract_juiz_escala.py:162`, `app/ponto/tests/test_impar_em_aberto.py:94`, `app/ponto/tests/test_razao_sobra_leitores.py:127`, `app/ponto/tests/test_razao_sobra_leitores.py:177`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:88`, `app/ponto/tests/test_contract_juiz_turno.py:24`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:25`, `app/ponto/tests/test_impar_tela.py:61`, `app/colaboradores/tests/test_espuria_tela_retratar_orfa.py:39`, `app/relatorios/tests/test_cartao_pela_celula.py:63`, `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:331`, `app/relatorios/tests/test_palavra_do_dia.py:228`, `app/relatorios/tests/test_r3_em_aberto_alcanca_turno_aberto.py:247`. O RED_base remove o juiz novo. `app/ponto/juiz_dia_aberto.py:4`. Sítios das trocas e do diff em `app/core/juizes.py:221`, `app/core/juizes.py:1337`, `app/ponto/juiz_dia_aberto.py:14`, `app/ponto/services/espelho.py:677`, `app/ponto/services/espelho.py:797`, `app/ponto/services/espelho.py:830`, `app/colaboradores/services/calendario.py:600`, `app/ponto/services/dia_decidido.py:324`, `app/relatorios/cartao_pela_celula.py:353`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:85`, `app/relatorios/pdf_espelho.py:551`, `app/relatorios/pdf_espelho.py:630`, `app/templates/colaboradores/partials/_calendario_grade.html:132` e `app/templates/ponto/espelho.html:209`.

```json
{
  "fs": [
    "app/colaboradores/services/calendario.py",
    "app/core/juizes.py",
    "app/ponto/juiz_dia_aberto.py",
    "app/ponto/services/dia_decidido.py",
    "app/ponto/services/espelho.py",
    "app/relatorios/cartao_pela_celula.py",
    "app/relatorios/management/commands/pdf_x_espelho_divergentes.py",
    "app/relatorios/pdf_espelho.py",
    "app/templates/colaboradores/partials/_calendario_grade.html",
    "app/templates/ponto/espelho.html"
  ],
  "novos": [
    "app/ponto/juiz_dia_aberto.py"
  ],
  "modulos": [
    "colaboradores.tests.test_calendario_le_dia_pago",
    "colaboradores.tests.test_espuria_tela_retratar_orfa",
    "escala.tests.test_contract_juiz_escala",
    "ponto.tests.test_c7_razao_sobra_sem_banco",
    "ponto.tests.test_contract_juiz_turno",
    "ponto.tests.test_impar_em_aberto",
    "ponto.tests.test_impar_tela",
    "ponto.tests.test_razao_sobra_c11_sem_banco",
    "ponto.tests.test_razao_sobra_leitores",
    "ponto.tests.test_s3_leitor_nao_chama_motor",
    "relatorios.tests.test_cartao_pela_celula",
    "relatorios.tests.test_o197_futuro_nao_e_em_aberto",
    "relatorios.tests.test_palavra_do_dia",
    "relatorios.tests.test_r3_em_aberto_alcanca_turno_aberto"
  ],
  "red_base_deve_cair": [
    "colaboradores.tests.test_calendario_le_dia_pago",
    "escala.tests.test_contract_juiz_escala",
    "ponto.tests.test_impar_em_aberto",
    "ponto.tests.test_razao_sobra_c11_sem_banco"
  ],
  "mutantes": [
    {
      "nome": "MUT_REGISTRO_RAZAO",
      "arquivo": "app/core/juizes.py",
      "antes": "                    _E2: 'escala/alimentacao.py::vinculo_cobre_a_data',\n                    # ORDEM-ACERTO-0303-0850-RAZAO-1, item 4.\n                    'qual a razao desta ocorrencia que sobrou na grade?': 'escala/orfa_classe.py::razao_da_sobra'}",
      "depois": "                    _E2: 'escala/alimentacao.py::vinculo_cobre_a_data'}",
      "deve_cair": "escala.tests.test_contract_juiz_escala"
    },
    {
      "nome": "MUT_REGISTRO_DIA_ABERTO",
      "arquivo": "app/core/juizes.py",
      "antes": "        'este dia tem turno aberto descontada a sobra?': 'ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra',",
      "depois": "        'este dia tem turno aberto descontada a sobra?': 'ponto/juiz_dia_aberto.py::turno_aberto_de',",
      "deve_cair": "ponto.tests.test_contract_juiz_turno"
    },
    {
      "nome": "MUT_PK31_SEM_PROJECAO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        if any(not marco.get('missing') and marco['hora'] in horas_de_sobras_vinculadas\n               for marco in _real_grade):",
      "depois": "        if False:",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_ABERTO_BRUTO_NO_ESPELHO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        n_abertos = sum(p.entrada in entradas_abertas for p in turnos_dia)",
      "depois": "        n_abertos = sum(p.turno_aberto for p in turnos_dia)",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_HTML_PDF_ABERTO_BRUTO_NO_ESPELHO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        n_abertos = sum(p.entrada in entradas_abertas for p in turnos_dia)",
      "depois": "        n_abertos = sum(p.turno_aberto for p in turnos_dia)",
      "deve_cair": "ponto.tests.test_razao_sobra_leitores"
    },
    {
      "nome": "MUT_JUIZ_ACEITA_ENTRADA_VINCULADA",
      "arquivo": "app/ponto/juiz_dia_aberto.py",
      "antes": "    return [periodo for periodo in periodos\n            if periodo.turno_aberto and periodo.entrada not in entradas_vetadas]",
      "depois": "    return [periodo for periodo in periodos if periodo.turno_aberto]",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_CALENDARIO_SEM_JUIZ",
      "arquivo": "app/colaboradores/services/calendario.py",
      "antes": "            abertos = dia_aberto_descontada_a_sobra(\n                _aut.resultado.periodos + _aut.resultado.periodos_ft,\n                (vinculo for sobras in sobras_por_data.values() for vinculo in sobras),\n            )",
      "depois": "            abertos = [periodo for periodo in _aut.resultado.periodos + _aut.resultado.periodos_ft\n                       if periodo.turno_aberto]",
      "deve_cair": "colaboradores.tests.test_calendario_le_dia_pago"
    },
    {
      "nome": "MUT_PUBLICA_ABERTO_BRUTO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "            'realizado_aberto': dia_aberto,",
      "depois": "            'realizado_aberto': _real_dia.aberto,",
      "deve_cair": "ponto.tests.test_impar_em_aberto"
    },
    {
      "nome": "MUT_PDF_IGNORA_PLACAR",
      "arquivo": "app/relatorios/pdf_espelho.py",
      "antes": "            if periodo.entrada not in entradas_abertas:\n                continue\n            yield 'turno aberto'",
      "depois": "            yield 'turno aberto'",
      "deve_cair": "ponto.tests.test_c7_razao_sobra_sem_banco"
    },
    {
      "nome": "MUT_FOLHA_SOBRESCREVE_ABERTOS",
      "arquivo": "app/relatorios/cartao_pela_celula.py",
      "antes": "        if _tot:\n            _tot = {chave: valor for chave, valor in _tot.items() if chave != 'turnos_abertos'}\n        aplicar_nos_totais(resumo, _tot)",
      "depois": "        aplicar_nos_totais(resumo, _tot)",
      "deve_cair": "[nao verificado]"
    }
  ]
}
```

## 03/12 09:15 · sessao d092438498a2 · ABONO-X-SAIDA-ANTECIPADA · verificador · origem=Code

RESUMO — `RED_base` derrubou os dois módulos em memória, com substitutos para Django e ORM (`app/escala/tests/test_abono_parcial_sem_par_fechado.py:173`, `app/escala/tests/test_abono_parcial_sem_par_fechado.py:181`, `app/core/tests/test_medida_turno_do_par.py:567`). O diff tem um arquivo de produção e zero novos. Os cinco trechos são únicos no SHA e cada troca compila e derruba o teste indicado (`app/escala/utils.py:1298`, `app/escala/utils.py:1299`, `app/escala/utils.py:2157`, `app/escala/utils.py:2167`, `app/ponto/services/credito_parcial.py:122`). Suíte oficial [nao verificado].

```json
{
  "fs": ["app/escala/utils.py"],
  "novos": [],
  "modulos": [
    "core.tests.test_medida_turno_do_par",
    "escala.tests.test_abono_parcial_sem_par_fechado"
  ],
  "red_base_deve_cair": [
    "core.tests.test_medida_turno_do_par",
    "escala.tests.test_abono_parcial_sem_par_fechado"
  ],
  "mutantes": [
    {
      "nome": "MUT_C4_ZERA_ABONO_TURNO_ABERTO",
      "arquivo": "app/escala/utils.py",
      "antes": "            _dia['minutos_abonados'] = round(min(saldo, coberto), 2)",
      "depois": "            _dia['minutos_abonados'] = 0 if trabalhado and _real.aberto else round(min(saldo, coberto), 2)",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_C5_REMOVE_DESLOCAMENTO_MADRUGADA",
      "arquivo": "app/ponto/services/credito_parcial.py",
      "antes": "            deslocamento = (data - dia).days * 1440",
      "depois": "            deslocamento = 0",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_C6_ESTENDE_ULTIMA_PONTA_ATE_MEIA_NOITE",
      "arquivo": "app/escala/utils.py",
      "antes": "                trechos = ([(ini, min(fim, entrada)) for ini, fim in trechos]\n                           + [(max(ini, saida), fim) for ini, fim in trechos])",
      "depois": "                trechos = ([(ini, min(fim, entrada)) for ini, fim in trechos]\n                           + [(max(ini, saida), (fim + datetime.timedelta(days=1)).replace(hour=0, minute=0, second=0, microsecond=0)\n                               if fim == trechos[-1][1] else fim) for ini, fim in trechos])",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_OVERLAY_RESTAURA_ZERO_INCONDICIONAL",
      "arquivo": "app/escala/utils.py",
      "antes": "                if turnos is None or d not in pontas_abonadas or dia.get('tipo_dia') != 'trabalho':",
      "depois": "                if True:",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_CATRACA_DESLOCA_LINHAS_DA_GRADE",
      "arquivo": "app/escala/utils.py",
      "antes": "                # Na grade por turno, o abono da ponta paga sai depois do realizado.\n",
      "depois": "",
      "deve_cair": "core.tests.test_medida_turno_do_par"
    }
  ]
}
```

## 03/12 09:11 · sessao 9ebbd91132d8 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO | PISTA3-CHROMIUM-SAI c10 construída sobre a c9. Sucesso exige medição concluída, falhas CDP passam pelo tratamento comum e o feriado usa `pedeAcao` na ponte. [Lançador:165](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:165) · [CDP:12](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:12) · [Ponte:237](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:237)

A coluna **rc** mostra o resultado das asserções em simulação, na ordem **c9 → c10 → mutante**. Os sete testes novos falharam por asserção na c9 e nos mutantes. Os 28 testes anteriores exercitados com CDP simulado passaram. A suíte com Node e Chromium reais fica [nao verificado]. [Testes novos:158](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:158) · [Regressões:340](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:340) [nao verificado]

| item | sitio | RED | mutante | rc |
|---|---|---|---|---|
| 1 | [Publicação:182](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:182) | A c9 sai 0 com sinal terminal sem etapa final ou com motivo de erro. [Teste:158](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:158) | Remover a validação da etapa final e do motivo. | 1 → 0 → 1 | [nao verificado]
| 1 | [Prazo:318](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:318) | A c9 sai 0 quando o prazo vence com payload ausente ou parcial. [Teste:171](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:171) | No vencimento, emitir `fim` com o diagnóstico sem chamar `falha`. | 1 → 0 → 1 | [nao verificado]
| 1 | [Sessão CDP:104](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:104) | A página fecha com o Chromium vivo e a c9 chega ao prazo sem diagnosticar o fechamento da sessão. [Teste:184](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:184) | Remover o encaminhamento do fechamento da sessão para `falha`. | 1 → 0 → 1 | [nao verificado]
| 2 | [Leitura CDP:27](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:27) | JSON inválido na c9 estoura sem diagnóstico estruturado do fd 4. [Teste:220](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:220) | Voltar à leitura síncrona sem encaminhar a falha de decodificação. | 1 → 0 → 1 | [nao verificado]
| 2 | [Resposta CDP:58](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:58) | A c9 preserva o sinal e sai 0 com `Runtime.evaluate` contendo `exceptionDetails.text` vazio. [Teste:238](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:238) | Aceitar `exceptionDetails` quando texto e descrição estiverem vazios. | 1 → 0 → 1 | [nao verificado]
| 2 | [Pipes do simulador:290](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:290) | Erros nos fds 3 e 4 da c9 chegam sem canal e motivo estruturados. [Teste:263](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:263) | Retirar os dois listeners de erro do canal comum. | 1 → 0 → 1 | [nao verificado]
| 3 | [Transformação do feriado:237](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:237) | `feriado` e `batida` lançam `acao is not a function` antes do primeiro pedido à ponte. [Teste:293](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:293) | Restaurar o nome `acao` na ponte e nas chamadas geradas. | 1 → 0 → 1 | [nao verificado]

```text
Exige medição concluída para aprovar o smoke do Chromium

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: padrao=n/a (instrumento)
```

**FILA** — Code certifica a suíte, os RED e os mutantes com Node e Chromium. Depois, Opus verifica a c10. A execução real segue [nao verificado]. O smoke de clique exige saída 0 antes de conferir motivos esperados dos controles negativos. Essa expectativa precisa ser conferida na suíte com o novo contrato de saída 1 para medição incompleta. [Smoke de clique:611](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:611) · [Controles:796](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:796) [nao verificado]

## 03/12 09:09 · sessao a31b0efdaf3b · PERGUNTA-DUPLICATA-1110 · leitura · origem=Code

RESUMO: A D8 já determina que a pergunta COM episódio fica, mas o HEAD ainda protege as duas. A E4d pousou em `bd8973793`. A obra espera a FIO-DUP, tem sobreposição em `fio.py` com a E4C e deixa uma pergunta de lei sobre mérito administrativo. `app/docs/BACKLOG.md:831`, `app/docs/BACKLOG.md:1962`, `app/docs/BACKLOG.md:2555`, `app/chamados/services/fio.py:1515–1524`, `app/docs/RELATO.md:24`

# PERGUNTA-DUPLICATA-1110 — Dossiê antes do construtor

**Base** `3f8f5dfd1fc6e9f52a003543192bb40add720e07`. Leitura entregue aqui, sem criar `r.md`. A ordem põe a obra na ESPINHA depois de FIO-DUP e manda pular obra com arquivo em comum com outra em voo. `app/docs/BACKLOG.md:1962`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3`, `.claude/skills/fila-e-dossie/SKILL.md:28–32`

## 1. Mapa do HEAD

| Ponto | Comportamento atual |
|---|---|
| `grupos_de_colisao` | BATIDA agrupa por `(batida_origem_id, motivo)`. Uma linha COM episódio no horizonte também vira candidata se houver uma SEM episódio pela chave gravada de colaborador, dia e motivo. O grupo devolvido passa pelo fecho do fato. A chave gravada encontra vizinhos e o juiz do dia do turno delimita quem entra. `app/chamados/services/fio.py:1769–1772`, `app/chamados/services/fio.py:1866–1895`, `app/chamados/services/fio.py:2342–2412` |
| `canonica_do_grupo` | Elege a primeira por PK entre as respondidas, ou a de menor PK se nenhuma respondeu. Resposta é instante e texto pela leitura composta. A SEM pode ser eleita mesmo com a COM presente. `app/chamados/services/fio.py:1448–1459`, `app/chamados/models.py:4753–4766`, `app/chamados/juizes.py:1652–1661` |
| `plano_de_retratacao` | Examina primeiro o veto de mérito e depois o de episódios distintos no fecho. Se qualquer lado for BATIDA sem episódio, põe a perdedora em `sem_episodio_intocada`. Logo, mesmo quando a COM ganha a eleição, a SEM do mesmo fato continua no fato. Esse ramo ainda cita como aberta a pergunta que o corte de 13/11 respondeu. `app/chamados/services/fio.py:1486–1525`, `logs/AVAIS-1313/sexta_noite_1311.txt:1` |
| `retratar_para_canonica` | Recusa conversa, trava colaborador → disputa → pergunta e escreve apenas a lista `retrata`, em uma transação. `retratar_duplicata` chama `carimbar_identidade` com `VIA_DUPLICATA`, registra o PK da canônica em `recusa_motivo` e conserva instante e autor de carimbo já existente. `app/chamados/services/fio.py:1716–1760`, `app/chamados/models.py:3583–3617` |
| `VIAS_FORA_DO_FATO` | É a lista `('duplicata', 'motivo_retratado')`. A porta de saída é `carimbar_identidade`. A via tira a linha do domínio e dos índices parciais, e o carimbo terminal a tira do C6 antes da resposta. A resposta permanece na própria linha e na sua trilha. `app/chamados/models.py:2714–2718`, `app/chamados/models.py:3050–3058`, `app/chamados/models.py:3583–3591`, `app/chamados/models.py:4037–4049`, `app/chamados/juizes.py:1517–1529` |

**D8 no HEAD:** falta aplicar a preferência pela COM na eleição e permitir a saída da SEM quando há prova positiva de mesmo fato. O fecho existente dá a base para a prova. O teste atual de haver no máximo um episódio no fecho, isoladamente, é insuficiente, pois também admite zero episódios. `app/docs/BACKLOG.md:2555`, `app/chamados/services/fio.py:1457–1459`, `app/chamados/services/fio.py:1511–1524`, `app/chamados/services/fio.py:2155–2199`

### Sonda

```bash
cd app && python3 -B manage.py shell -c '
from django.db import connection, transaction
from chamados.models import PerguntaDisputa
from chamados.services.fio import grupos_de_colisao

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")
    grupos = grupos_de_colisao()
    abertas = set(PerguntaDisputa.objects.filter(
        disputa__fechada_em__isnull=True
    ).values_list("pk", flat=True))
    tamanhos = [len(pks) for _, _, pks in grupos]
    tamanhos_abertos = [sum(pk in abertas for pk in pks) for _, _, pks in grupos]
    for recorte, ns in (("universo_real", tamanhos), ("disputas_abertas", tamanhos_abertos)):
        colisoes = [n for n in ns if n > 1]
        print(recorte, "grupos=", len(colisoes), "excedentes=", sum(n - 1 for n in colisoes))
'
```

## 2. Censo fechado

A unidade do censo de decisão é o sítio de chamada dos cinco símbolos do mapa anterior. No HEAD seguem **23 sítios, 19 leituras e 4 delegações de escrita**, incluindo o alias `_canonica`. O censo de estado abaixo cobre as portas e os consumidores de `duplicata`, `motivo_retratado` e sua trilha. `logs/MAPA-FILA-BO/mapa.r:946–956`, `app/chamados/models.py:3243–3259`, `app/chamados/tests/test_e1_v7_catracas.py:309–348`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:555–575`

| Sítio | Chamadas |
|---|---|
| `app/chamados/services/fio.py` | 6 leituras em `:1180`, `:1191`, `:1737`, `:2250`, `:2574`, `:2577`. 3 delegações em `:1127`, `:1738`, `:2599`. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py` | 7 leituras em `:306`, `:320`, `:427`, `:430`, `:519`, `:542`, `:546`. 1 delegação em `:365`. |
| `app/chamados/management/commands/dedup_perguntas_fato.py` | 3 leituras em `:59`, `:77`, `:82`. O apply passa pelo backfill em `:105–106`. |
| `app/chamados/services/declaracao_texto.py` e `app/chamados/models.py` | 2 leituras na declaração em `declaracao_texto.py:255` e `declaracao_texto.py:277`. 1 no nascimento em `models.py:3259`. |

**Escritores do estado e da trilha**

- `duplicata` tem um escritor funcional, `retratar_duplicata`. Chegam à porta a datação em `reapontar_resolvedora`, a migração de resolvedoras e o apply de acervo. O apply acrescenta evento com via anterior e PK canônico. A persistência comum grava via, instante, autor e motivo. O lote vazio salva a projeção sem criar `DecisaoPergunta` própria. `app/chamados/services/fio.py:1127`, `app/chamados/services/fio.py:1737–1759`, `app/chamados/services/fio.py:2599`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–377`, `app/chamados/models.py:3448–3452`, `app/chamados/models.py:3607–3617`, `app/chamados/models.py:4887–4901`
- `motivo_retratado` tem um escritor funcional, `DisputaSupervisao.remover_motivo`, chamado pela reativação de posto e pela calibração de âncora. Grava também `DecisaoPergunta.RETRATACAO`, com a resposta e a via anterior. As portas de carimbo, descarimbo e encerramento por fato no espelho protegem a saída terminal. `app/chamados/models.py:2338–2346`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`, `app/chamados/models.py:3483–3487`, `app/chamados/models.py:3600–3606`, `app/chamados/models.py:3629–3638`, `app/chamados/models.py:3708–3727`
- A coluna `recusa_motivo` também recebe recusa humana, pendência de materialização, recusa de materialização e resposta de escape. `app/chamados/services/validacao.py:980–986`, `app/chamados/services/validacao.py:1016–1017`, `app/chamados/services/materializacao.py:1482–1483`, `app/chamados/services/materializacao.py:1816–1820`, `app/chamados/services/disputa_emissao.py:1561–1563`

**Leitores do estado e da trilha**

| Uso | Sítios |
|---|---|
| Domínio, índice, fecho e contadores | `app/chamados/models.py:3057`, `app/chamados/models.py:3088`, `app/chamados/models.py:4041`, `app/chamados/models.py:4047`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:27–43`, `app/chamados/services/fio.py:1323`, `app/chamados/services/fio.py:1390`, `app/chamados/services/fio.py:1747`, `app/chamados/services/fio.py:1830`, `app/chamados/services/fio.py:2271`, `app/chamados/services/fio.py:2307`, `app/chamados/services/fio.py:2329`, `app/chamados/services/fio.py:2375` |
| Reuso, emissão e correção | `app/chamados/services/declaracao_texto.py:252–277`, `app/chamados/services/declaracao_texto.py:302`, `app/chamados/services/declaracao_texto.py:502`, `app/chamados/services/declaracao_texto.py:615`, `app/chamados/services/declaracao_texto.py:662`, `app/chamados/services/disputa_emissao.py:337`, `app/chamados/services/disputa_emissao.py:409`, `app/chamados/services/disputa_emissao.py:428`, `app/chamados/services/disputa_emissao.py:446`, `app/chamados/services/disputa_emissao.py:1693`, `app/chamados/services/disputa_emissao.py:1714`, `app/chamados/services/fabrica_da_celula.py:145–149`, `app/chamados/services/pergunta_no_app.py:186` |
| Lastro, vitalidade, reabertura e efeito no pai | `app/chamados/juizes.py:737–749`, `app/chamados/juizes.py:1484–1551`, `app/chamados/models.py:1562`, `app/chamados/models.py:1686`, `app/chamados/models.py:1731`, `app/chamados/models.py:2044–2052`, `app/chamados/models.py:3858–3882`, `app/ponto/supra_juiz.py:561–589`, `app/chamados/services/relavra_via.py:241–247` |
| Validação, materialização, tarefa, foto e cartório | `app/chamados/services/validacao.py:436–437`, `app/chamados/services/validacao.py:980–986`, `app/chamados/services/acoes_disputa.py:100`, `app/chamados/services/materializacao.py:154`, `app/chamados/services/tarefa_do_dia.py:257–275`, `app/chamados/services/tarefa_do_dia.py:396–413`, `app/api/foto_recebida.py:39–45`, `app/ponto/services/cartorio.py:1690–1706`. No corte passado, `motivo_retratado` pode ceder pelo instante do ato. A duplicata é lida pela via atual. `app/chamados/services/tarefa_do_dia.py:261–275` |
| Exibição, auditoria e evento | `app/chamados/services/explicador.py:120–125`, `app/templates/chamados/partials/modal_fio.html:233`, `app/chamados/management/commands/auditar_invariantes_chamados.py:47–48`, `app/chamados/management/commands/auditar_invariantes_chamados.py:539–546`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1085`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1136`, `app/chamados/management/commands/bug_par_103.py:67–70`, `app/chamados/signals.py:250–269` |

## 3. Leis herdadas

| Lei | Consequência para a obra |
|---|---|
| L-001, L-002, L-003, L-007 | Curar na origem, compartilhar a autoridade entre leitores, medir chamando a função real e escrever pela porta com trilha. `app/docs/LEIS.md:59–65` |
| D8 — SEXTA-NOITE-1311 (3) | Com prova do mesmo fato pelo juiz de batida, dia e motivo, fica a COM e sai a SEM com trilha. Sem prova, ficam as duas. O corte responde à pergunta aberta no mapa de 10/11. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/docs/BACKLOG.md:2555`, `logs/MAPA-FILA-BO/mapa.r:964–966` |
| O168 | A guarda de conversa vale no evento e na varredura. Resposta ainda sem veredito impede fechamento automático pelo juiz comum, que lê origem e destino. `app/docs/BACKLOG.md:1582`, `app/chamados/models.py:726–753`, `app/ponto/supra_juiz.py:561–589` |
| O326 | `PerguntaDisputa` nasce sem carimbo próprio de criação. Data do fato, abertura da disputa e carimbos de resposta, validação ou materialização medem outros eventos. Idade exata da pergunta com esses dados [nao verificado]. `app/docs/BACKLOG.md:1822`, `app/chamados/models.py:2741–2750`, `app/chamados/models.py:2772–2784` |
| FIO-E0-V4 E1 | Núcleo pousado em `a8a692f55`. Herda a chave por família, o fecho inteiro para eleição, a saída terminal com histórico e o veto de mérito da porta única. Horizonte e competência limitam a escrita do acervo. `app/docs/BACKLOG.md:2431`, `logs/fio_e0_v4/aval_desenho_v5_e1.txt:1`, `logs/fio_e0_v4/aval_e1_v9_veto_unico.txt:1`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:145`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:276–327` |
| FIO-E0-V4 E4 e E4d | A sequência é E4a EXPAND → E4b BACKFILL → E4c LEITORES → E4d CONTRACT. **E4d pousou** no re-pouso `bd8973793`, que restaura a árvore do merge `a6b4feb71`, com deploy registrado. O commit é ancestral do HEAD pedido e a ordem de 03/12 trata a dependência como satisfeita. `app/docs/BACKLOG.md:2458`, `app/docs/RELATO.md:5535`, `app/docs/BACKLOG.md:831`, `app/docs/RELATO.md:16691`, `app/docs/RELATO.md:16698`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3` |
| FATO-A06 | O fato próprio de duplicata/identidade está registrado em obra separada. Até ele existir, a projeção continua como fonte lida para essa via. A trilha disponível hoje é o carimbo com `recusa_motivo` e, no apply, o evento adicional de acervo. `app/docs/BACKLOG.md:2464`, `app/chamados/services/fio.py:1754–1759`, `app/chamados/models.py:4894–4901`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–370` |

## 4. Contrato de entrada

- **Fonte e unidade.** `PerguntaDisputa` persistida, sua disputa, o motivo catalogado, `batida_origem` e o dia do turno pelo juiz existente. Unidade de decisão: grupo do mesmo fato inteiro. Unidade de escrita: PK da SEM que sai. Unidade de medida: grupo com pelo menos duas linhas e número de excedentes, `n−1`. `app/chamados/models.py:2731–2766`, `app/chamados/services/fio.py:1769–1772`, `app/chamados/services/fio.py:1866–1895`, `app/chamados/services/fio.py:2323–2349`, `app/docs/BACKLOG.md:2555`
- **Universo e exclusões.** A D8 se aplica à dupla BATIDA COM/SEM com prova da mesma identidade pelo fecho. Conversa, linha já fora do fato, motivo diferente, dia de turno distinto, origem sem dia válido e ponte ambígua ficam fora da autorização de retratar. O agrupador lê o fato inteiro, exige membro da chave no horizonte e a escrita do acervo recorta perdedoras a partir de **21/09/2026**, mantendo fora o grupo com competência exportada. `app/chamados/services/fio.py:1826–1833`, `app/chamados/services/fio.py:2009–2023`, `app/chamados/services/fio.py:2173–2199`, `app/chamados/services/fio.py:2351–2399`, `app/chamados/models.py:2720–2728`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:276–313`
- **Escala.** **486 grupos / 848 excedentes** veio da leitura de 10/11 em disputa aberta. O script original agrupava por `(disputa_id, data_evento, motivo)`, incluindo todas as perguntas do recorte. A cifra pelo agrupador atual e o efeito sobre os contadores do app estão [nao verificado]. O app passa por C6 e classifica como pendente a viva sem resposta em disputa aberta. `logs/aval_medida_disputas_1110.txt:1`, `/tmp/par2.py:4–8`, `/tmp/par2.py:17`, `app/chamados/services/pergunta_no_app.py:45–91`

## 5. Matriz de transições — REDs especificados

| RED | Entrada | Resposta da regra |
|---|---|---|
| 1 | Uma BATIDA COM e uma SEM, com prova de mesmo fato, elegíveis para escrita | Fica a COM. A SEM recebe `duplicata`, sai do fato e deixa trilha com o PK da COM. Repetir o ato produz zero nova retratação. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/chamados/services/fio.py:1716–1759` |
| 2 | Duas BATIDA SEM episódio | Ficam as duas por D8. A chave de dia sozinha não fornece o episódio que prova a duplicata. `app/chamados/services/fio.py:1474–1483`, `app/chamados/services/fio.py:1514–1524`, `app/docs/BACKLOG.md:2555` |
| 3 | Duas BATIDA COM episódios distintos, ainda que do mesmo dia e motivo | Ficam as duas. Uma SEM de acervo como ponte também não autoriza retratar um episódio em favor do outro. `app/chamados/services/fio.py:1496–1502`, `app/chamados/services/fio.py:1514–1522`, `app/chamados/services/fio.py:1769–1772` |
| 4 | Mesmo dia, motivos diferentes | Fatos separados. A porta não grava retratação entre elas. `app/chamados/models.py:3053–3057`, `app/chamados/models.py:3086–3088`, `app/chamados/services/fio.py:2181–2195` |
| 5 | COM e SEM com chave gravada parecida, mas sem prova pelo juiz, por exemplo origem sem dia válido ou SEM que liga turnos distintos | Ficam as duas. A recusa de origem ou a ambiguidade impede a retratação. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/chamados/services/fio.py:1898–1941`, `app/chamados/services/fio.py:2146–2154` |
| 6 | Mesmo fato provado, SEM respondeu e COM está sem resposta | A COM fica. A SEM sai com a própria resposta preservada na trilha. O RED deve verificar também que, havendo resposta sem veredito protegida por O168, o carimbo de duplicata não é tomado como decisão humana para soltar o pai. Hoje `sem_veredito_entre` deixa de contar a pergunta quando há `materializada_em`. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/chamados/models.py:3583–3591`, `app/chamados/models.py:2044–2052`, `app/ponto/supra_juiz.py:579–589` |

## 6. Padrão nomeado

**Idempotência pela chave do fato.** É o termo do glossário e do mapa anterior. Nascimento, reuso e dedup leem a mesma identidade. O ato de saída repetido é idempotente. `app/docs/GLOSSARIO.md:30`, `logs/MAPA-FILA-BO/mapa.r:960`, `app/chamados/models.py:3243–3259`, `app/chamados/services/fio.py:1742–1748`, `app/chamados/services/fio.py:2323–2331`

## 7. Arquivos candidatos × obras em voo

Núcleo candidato em `app/chamados/services/fio.py` e `app/chamados/models.py`. Os dois commands de acervo são consumidores da eleição e do plano e precisam entrar na conferência da mudança. Comparei `git -C <wt> diff --stat`, `--cached` e o delta versionado `<hash>...HEAD` nas worktrees listadas pelo Git. `app/chamados/services/fio.py:1448–1525`, `app/chamados/models.py:3243–3259`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:306–327`, `app/chamados/management/commands/dedup_perguntas_fato.py:74–94`, `app/docs/RELATO.md:3–10`

| Obra / worktree | Diff e encontro |
|---|---|
| FIO-DUP · `wt-codex-fio-dup-084834` · `b41a8cc78` | Local `models.py` +19/−9 em `_gate_conversa_do_pai`. Delta versionado de 2 arquivos, incluindo `models.py`. Arquivo comum e precedência expressa. `app/chamados/models.py:726`, `logs/FIO-DUP/c3/q.md:2`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3` |
| E4C-F5-82-FALTA · `wt-codex-e4c-f5-82-falta-042408` · `dfb96e003` | Local vazio, delta de 27 arquivos. `fio.py` tem 229 linhas de diff no eleitor/cartão, nos hunks anteriores ao dedup. É arquivo comum para a regra da fila. `app/docs/RELATO.md:24`, `app/docs/RELATO.md:65`, `app/chamados/services/fio.py:1448`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3` |
| ABONO-X-SAIDA-ANTECIPADA · `wt-codex-abono-x-saida-antecipada-045441` · `0fd313130` | 3 arquivos locais, 22 no delta versionado. O delta inclui `chamados/juizes.py`. Sem encontro com os dois arquivos candidatos. `logs/ABONO-X-SAIDA-ANTECIPADA/volta19/q.md:2`, `app/docs/RELATO.md:57`, `app/docs/RELATO.md:73` |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · `wt-codex-fim-de-semana-ja-os-6-do-retrato-080355` · `7a6449c79` | 8 arquivos locais, 20 no delta versionado. Toca `tarefa_do_dia.py`, `vigia_fio.py` e `fora_da_folha.py`. Sem encontro com `fio.py` ou `models.py`. `app/docs/RELATO.md:51`, `app/docs/RELATO.md:60`, `app/chamados/services/tarefa_do_dia.py:899` |
| RAZAO-DA-SOBRA · `wt-codex-razao-da-sobra-121013` · `02e4a6339` | 16 arquivos locais, 26 no delta versionado. Encontro em `models.py` no comentário de `HORIZONTE_DO_FATO`. `logs/RAZAO-DA-SOBRA/c15/q.md:2`, `app/chamados/models.py:2720–2728`, `app/docs/RELATO.md:17325` |
| RAMO2-B-EM-TURNO-QUE-CRUZA · `wt-codex-ramo2-b-em-turno-que-cruza-084712` · `f4ac27a9c` | Local vazio, delta de 32 arquivos. A cópia-base da ordem, `wt-ramo2b-c2y-022237` em `039c869f3`, tem delta de 29. Nenhuma das duas cruza `fio.py` ou `models.py`. `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:4`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/c2y/q.md:2` |
| SITUACAO-LEITOR-CRU · `wt-codex-situacao-leitor-cru-050637` · `90e4e083a` | Local vazio, delta de 39 arquivos, incluindo API e desligamento. Sem encontro com os dois arquivos candidatos. `app/docs/RELATO.md:53`, `app/docs/RELATO.md:84` |
| DESLIGADOS-RETIDOS-UNIVERSO · `wt-codex-desligados-retidos-universo-044647` · `a1835862a` | Local vazio, delta de `folha/fora_da_folha.py` e dois testes. O encontro é com OS6 em `fora_da_folha.py`. `app/docs/RELATO.md:60`, `app/docs/RELATO.md:66`, `app/docs/BACKLOG.md:1962` |

## 8. Mão única ou dupla

**Mão dupla no escopo conferido.** `bin/mao_unica.py` retornou `0` para `fio.py`, `models.py` e os dois commands de acervo. Vale a classificação do diff efetivo. Incluir `ponto/`, `folha/` ou migrations muda o resultado para mão única. `bin/mao_unica.py:22–34`, `bin/mao_unica.py:199–237`, `bin/mao_unica.py:281–285`

## 9. Perguntas de lei

**Zero para a eleição D8 e os seis REDs. Uma para o universo integral**, pois a entrada pedida não exclui a SEM com decisão 

[truncado em 20000 de 21894 caracteres]

## 03/12 09:07 · sessao 9217a70c6d7d · RAMO2-B-EM-TURNO-QUE-CRUZA · verificador · origem=Code

RESUMO — Quatro trocas únicas compilam e fazem os testes indicados falhar em memória. A L-111 detecta o campo órfão, a entrada efetiva perde a pausa nos dois recortes, o gozo no marco cai de 20 para 0 min e o censo acusa a chamada movida de 550 para 551 (`app/ponto/motor_calculo_v2.py:241`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:746`, `app/ponto/calculador/periodo.py:296`, `app/ponto/calculador/periodo.py:299`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:43`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:51`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:77`, `app/ponto/motor_calculo_v2.py:550`, `app/core/tests/test_medida_turno_do_par.py:262`, `app/core/tests/test_medida_turno_do_par.py:570`). Aridade — sem mutante de codigo: o `TypeError` volta ao retirar `parciais_por_dia={}` da chamada no teste, que passa nos dois commits com o argumento (`app/ponto/tests/test_feriado_um_juiz.py:814`, `app/ponto/calculador/periodo.py:537`, `039c869f3:app/ponto/calculador/periodo.py:542`). Hash do Partido — sem mutante de codigo: os corpos têm os mesmos hashes nos dois commits e o selo de `MotorTurnoPartido` já falha em ambos, com `1f7ea603…` medido e `7970b507…` esperado (`039c869f3:app/ponto/motor_calculo_v2.py:3193`, `039c869f3:app/ponto/motor_calculo_v2.py:3902`, `app/ponto/motor_calculo_v2.py:3164`, `app/ponto/motor_calculo_v2.py:3873`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:79`). Em `RED_base`, quatro módulos param porque o escritor antigo exige `ganho_noturno` (`039c869f3:app/ponto/motor_calculo_v2.py:2014`, `app/ponto/tests/test_ramo2b_c2h_saida.py:205`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:92`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:31`, `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:52`). A lista inclui o controle de janela e os quatro executores de mutantes tocados (`app/ponto/tests/test_ramo2b_c2x_janela.py:50`, `app/ponto/tests/ramo2b_c2h_mutantes.py:57`, `app/ponto/tests/ramo2b_c2l_mutantes.py:52`, `app/ponto/tests/ramo2b_c2n_mutantes.py:43`, `app/ponto/tests/ramo2b_c2t_mutantes.py:21`). Execução integral com Django [nao verificado].

```json
{
  "modulos": [
    "core.tests.test_medida_turno_do_par",
    "ponto.tests.ramo2b_c2h_mutantes",
    "ponto.tests.ramo2b_c2l_mutantes",
    "ponto.tests.ramo2b_c2n_mutantes",
    "ponto.tests.ramo2b_c2t_mutantes",
    "ponto.tests.test_feriado_um_juiz",
    "ponto.tests.test_ramo2b_c2_base_da_he",
    "ponto.tests.test_ramo2b_c2h_saida",
    "ponto.tests.test_ramo2b_c2l_red_motor",
    "ponto.tests.test_ramo2b_c2t_escopo",
    "ponto.tests.test_ramo2b_c2u_escopo",
    "ponto.tests.test_ramo2b_c2x_janela",
    "ponto.tests.test_ramo2b_porta_7a_testemunha"
  ],
  "red_base_deve_cair": [
    "core.tests.test_medida_turno_do_par",
    "ponto.tests.test_ramo2b_c2_base_da_he",
    "ponto.tests.test_ramo2b_c2h_saida",
    "ponto.tests.test_ramo2b_c2l_red_motor",
    "ponto.tests.test_ramo2b_c2t_escopo",
    "ponto.tests.test_ramo2b_c2u_escopo",
    "ponto.tests.test_ramo2b_porta_7a_testemunha"
  ],
  "mutantes": [
    {
      "nome": "MUT_ARIDADE",
      "arquivo": null,
      "antes": null,
      "depois": null,
      "deve_cair": "ponto.tests.test_feriado_um_juiz"
    },
    {
      "nome": "MUT_L111",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "    # Historia da retirada do ganho noturno: docs/LAPIDES.md#lap-74 (L-111).\n    minutos_base_da_he: Optional[float] = None\n    saida_da_base_da_he: Optional[datetime.datetime] = None",
      "depois": "    minutos_base_da_he: Optional[float] = None\n    saida_da_base_da_he: Optional[datetime.datetime] = None\n    ganho_noturno_da_base_da_he: Optional[float] = None",
      "deve_cair": "ponto.tests.test_ramo2b_c2_base_da_he"
    },
    {
      "nome": "MUT_ENTRADA_EFETIVA",
      "arquivo": "app/ponto/calculador/periodo.py",
      "antes": "        if ini <= a < z <= saida:",
      "depois": "        if ini < a < z <= saida:",
      "deve_cair": "ponto.tests.test_ramo2b_c2t_escopo"
    },
    {
      "nome": "MUT_MARCO_DA_BASE",
      "arquivo": "app/ponto/calculador/periodo.py",
      "antes": "            if ini == a or z == saida:",
      "depois": "            if ini == a:",
      "deve_cair": "ponto.tests.test_ramo2b_c2t_escopo"
    },
    {
      "nome": "MUT_HASH_DO_PARTIDO",
      "arquivo": null,
      "antes": null,
      "depois": null,
      "deve_cair": "ponto.tests.test_ramo2b_c2u_escopo"
    },
    {
      "nome": "MUT_CENSO_AST",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "    return parear_turnos(batidas, marcos_intervalo=_mi, marcos_borda=_mb, marcos_por_dia=_mpd,\n                         intra_max_s=motor.AUT_INTRA_MAX_S,\n                         cont_max_s=motor.AUT_CONT_MAX_S,\n                         papel_por_minuto=_papel)",
      "depois": "    return (\n        parear_turnos(batidas, marcos_intervalo=_mi, marcos_borda=_mb, marcos_por_dia=_mpd,\n                      intra_max_s=motor.AUT_INTRA_MAX_S, cont_max_s=motor.AUT_CONT_MAX_S,\n                      papel_por_minuto=_papel))",
      "deve_cair": "core.tests.test_medida_turno_do_par"
    }
  ]
}
```

## 03/12 09:07 · sessao 5bc8dfe43895 · - · - · origem=Ronald (tmux)

- **L-001, L-002, L-003 e L-007** exigem cura na origem, leitores da mesma autoridade, medida pela função real e escritor canônico com trilha. `app/docs/LEIS.md:59`, `:60`, `:61`, `:65`.
- **D8** resolveu a pergunta aberta no mapa de 10/11. No par BATIDA com e sem episódio, com prova de identidade pelo mesmo juiz, a COM fica e a SEM sai pela via de identidade com trilha. Sem prova, ambas ficam. O comentário de lei aberta e o veto bilateral no código ainda refletem a regra anterior. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/docs/BACKLOG.md:2555`, `logs/MAPA-FILA-BO/mapa.r:964`, `app/chamados/services/fio.py:1501`, `:1521`.
- **O168** exige a mesma guarda de resposta sem veredito no evento e na varredura ao fechar cobrança sem furo. O gate do pai lê a lista do mesmo juiz. **O326** registra que idade de nascimento da pergunta medida por carimbo do vizinho é PISO. **FATO-A06** reserva para outra obra o fato próprio da duplicata, cuja via continua na projeção atual. `app/docs/BACKLOG.md:1582`, `:1822`, `:2464`, `app/ponto/supra_juiz.py:561`, `app/chamados/models.py:726`, `:3616`, `:4896`.
- **E1** pousou em `a8a692f55` e fixa eleição única sobre o grupo inteiro, limites da identidade, veto de mérito e terminalidade da duplicata. O horizonte restringe escrita do lote, sem recortar a eleição. **E4** adota EXPAND → BACKFILL → LEITORES → CONTRACT. **E4d** consta no ar desde 29/11 06:03 em `bd8973793aafff6b2b7494781c3ddbdf09c876cc`, ancestral confirmado de `3f8f5dfd1fc6e9f52a003543192bb40add720e07`, com marco publicado em `b4d598f24`. `app/docs/BACKLOG.md:2431`, `:2458`, `:831`, `:1981`, `app/docs/RELATO.md:16691`, `:16698`, `app/chamados/services/fio.py:2351`, `logs/fio_e0_v4/aval_desenho_v5_e1.txt:1`, `logs/fio_e0_v4/aval_e1_v9_veto_unico.txt:1`.
- **Padrão**: idempotência pela chave do fato. `app/docs/GLOSSARIO.md:30`, `logs/MAPA-FILA-BO/mapa.r:960`.
- **Perguntas para os seis REDs: 0.** D8 já ordena a prioridade no caso de resposta comum na SEM. L-130 determina como reconhecer resposta, e o carimbo terminal deixa a resposta existente na trilha. A decisão ADMIN de mérito COM resposta é um caso adicional protegido por veto literal anterior e distinto. Se a construção precisar resolver a coexistência de D8 com esse veto, a pergunta específica é qual efeito o mérito conserva após a saída da SEM. D8 não responde porque ordena saída com trilha sem dar destino ao efeito de mérito. E1-V9 não responde porque protege a permanência do mérito antes de D8, sem especificar efeito fora do fato. `CLAUDE.md:182`, `app/docs/LEIS.md:151`, `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `logs/fio_e0_v4/aval_e1_v9_veto_unico.txt:1`, `app/chamados/models.py:3583`, `app/chamados/services/fio.py:1462`.
- **Escala histórica recuperada.** O aval remete a `/tmp/par2.py`, cuja consulta considera todas as perguntas de disputas abertas, agrupadas por `(disputa_id, data_evento, motivo)`, com contagem dos grupos acima de um e soma de `n−1`. A chave diverge do agrupador vivo e os 486/848 não são números confirmados da função real. `logs/aval_medida_disputas_1110.txt:1`, `/tmp/par2.py:4`, `:8`, `:17`, `app/chamados/services/fio.py:2342`.

## 03/12 09:06 · sessao ab829b01b013 · - · - · origem=Ronald (tmux)

Censo fechado das portas que escrevem `duplicata` e `motivo_retratado`, e dos leitores que interpretam essas vias no código disponível. A catraca AST identifica os escritores por via. `app/chamados/tests/test_o261e_f2_porta_carimbo.py:555–575`, `app/chamados/tests/test_e1_v7_catracas.py:309–348`.

- **Duplicata.** `retratar_duplicata` é o único escritor. Grava `VIA_DUPLICATA` com `recusa_motivo` apontando à canônica, mantém carimbo anterior quando presente e usa `carimbar_identidade`. `retratar_para_canonica` é a única chamadora. Entradas pela datação em `reapontar_resolvedora`, pela migração de resolvedoras e pelo apply de acervo, compartilhado com `dedup_perguntas_fato`. O acervo grava log por pergunta com a via anterior e o ID da canônica. `app/chamados/services/fio.py:1127,1728–1760,2528–2535,2574–2599`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–377`, `app/chamados/management/commands/dedup_perguntas_fato.py:100–106`.
- **Motivo retratado.** `DisputaSupervisao.remover_motivo` grava `VIA_MOTIVO_RETRATADO` e a decisão `RETRATACAO`, com a resposta e a via anterior. Os dois gatilhos são reativação de posto e calibração de âncora. `app/chamados/models.py:2305–2346`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`.
- **Persistência e proteção dos terminais.** `carimbar_identidade` escreve o trio via/instante/autor e opcionalmente `recusa_motivo`. O lote vazio da duplicata salva a projeção sem criar uma decisão própria. `carimbar`, `descarimbar`, `descarimbar_em_lote` e `encerrar_por_fato_no_espelho` protegem as vias terminais. `app/chamados/models.py:3448–3452,3483–3487,3583–3638,3708–3727,4887–4901`.
- **Demais escritores da coluna da trilha.** Recusa humana, pendência e recusa da materialização, resposta de escape. A recusa humana tem guarda explícita de fora do fato. `app/chamados/services/validacao.py:980–986,1016–1017`, `app/chamados/services/materializacao.py:1482–1483,1816–1820`, `app/chamados/services/disputa_emissao.py:1561–1563`.
- **Identidade, índice e medição.** `do_fato`, `q_dos_fatos`, os índices parciais e a migração 0053 excluem as vias. O FIO lê a via na guarda idempotente, no universo, na vizinhança e nos contadores. Declaração, pergunta no app e fábrica leem o domínio pelas APIs de identidade. `app/chamados/models.py:3057,3088,4041,4047`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:27–43,55–66`, `app/chamados/services/fio.py:1323,1390,1747,1830,2271,2307,2329,2375`, `app/chamados/services/declaracao_texto.py:252–255,272–277,302,502,615,662`, `app/chamados/services/pergunta_no_app.py:186`, `app/chamados/services/fabrica_da_celula.py:145,149`.
- **Vitalidade e efeitos.** Leitores incluem juiz de lastro, C6 e sua face SQL, reabertura e ressuscitação, emissão/correção, validação, materialização, tarefa, foto e cartório. Na tarefa, uma retratação de motivo posterior ao corte pode ceder. A duplicata é lida na via atual. Um carimbo pode acordar o outbox da célula. `app/chamados/juizes.py:737,749,1494–1523,1549–1551`, `app/chamados/models.py:1562,1686,1731,3646–3648,3858–3882`, `app/chamados/services/disputa_emissao.py:337,409,428,446,1693,1714`, `app/chamados/services/validacao.py:436,980`, `app/chamados/services/materializacao.py:154`, `app/chamados/services/tarefa_do_dia.py:257–275,396–413`, `app/api/foto_recebida.py:39–45`, `app/ponto/services/cartorio.py:1690–1706`, `app/chamados/signals.py:250–269`.
- **Trilha e auditoria.** Explicador, modal, auditoria, backfill e ferramenta de inspeção BUG-PAR leem via ou motivo. `app/chamados/services/explicador.py:120–125`, `app/templates/chamados/partials/modal_fio.html:233`, `app/chamados/management/commands/auditar_invariantes_chamados.py:47–48,204–208,435,539–546,1085,1136`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–370,432–438`, `app/chamados/management/commands/bug_par_103.py:67–70`.

Para a sonda, chamar `grupos_de_colisao()` diretamente. O DRY do backfill chama `aplicar()` dentro de uma transação revertida. O DRY de `dedup_perguntas_fato` usa `--ate 2026-08-24` e conta apenas o plano retratável. O recorte histórico da cifra é disputa aberta e a correspondência com o estoque atual está [não verificado]. `app/chamados/management/commands/backfill_decisoes_pergunta.py:614–620`, `app/chamados/management/commands/dedup_perguntas_fato.py:43–59,78–94`, `app/docs/BACKLOG.md:2555`, `app/docs/RELATO.md:5259–5260`.

`bin/mao_unica.py` devolveu `mão dupla`, rc 0, para `fio.py`, `models.py` e os dois comandos de acervo. Classificação condicionada aos caminhos do diff real. `bin/mao_unica.py:23–24,199–220`.

## 03/12 09:06 · sessao bbaf06c7e2f2 · - · - · origem=Ronald (tmux)

`git worktree list` confirmou o HEAD `3f8f5dfd1fc6e9f52a003543192bb40add720e07` no Git associado ao recorte. Os resultados abaixo combinam `git diff --stat`, `git diff --stat --cached` e `git diff --stat <hash>...HEAD` nas worktrees. O índice estava vazio nas oito. A ordem das obras consta em `app/docs/BACKLOG.md:1962`.

| Obra | Worktree e evidência |
|---|---|
| FIO-DUP | `wt-codex-fio-dup-084834` em `b41a8cc78`. O diff local muda `_gate_conversa_do_pai`, 19 inserções e 9 exclusões em `models.py`. O delta versionado toca o mesmo arquivo e um teste em `ponto/`. Precede PERGUNTA-DUPLICATA-1110. `app/chamados/models.py:726`, `logs/FIO-DUP/c3/q.md:2`, `app/docs/RELATO.md:51`. |
| E4C-F5-82-FALTA | `wt-codex-e4c-f5-82-falta-042408` em `dfb96e003`. Diff local vazio. Delta versionado de 27 arquivos, 229 linhas de diff em `fio.py`, nos hunks do HEAD entre `:136` e `:498`. Compartilha arquivo, com hunks do eleitor e do cartão, antes do bloco de dedup. `app/docs/RELATO.md:24`, `app/docs/RELATO.md:65`, `app/chamados/services/fio.py:1448`. |
| ABONO-X-SAIDA-ANTECIPADA | `wt-codex-abono-x-saida-antecipada-045441` em `0fd313130`. Três arquivos locais, `escala/utils.py` e testes. Delta versionado de 22 arquivos inclui `chamados/juizes.py`, sem `models.py` e `fio.py`. `logs/ABONO-X-SAIDA-ANTECIPADA/volta19/q.md:2`, `logs/ABONO-X-SAIDA-ANTECIPADA/volta19/r.md:1`, `app/docs/RELATO.md:57`. |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | `wt-codex-fim-de-semana-ja-os-6-do-retrato-080355` em `7a6449c79`. Oito arquivos locais, 20 versionados. Inclui `tarefa_do_dia.py`, `vigia_fio.py` e `fora_da_folha.py`. Sem hunks em `fio.py` e `models.py`. `app/docs/RELATO.md:51`, `app/docs/RELATO.md:60`, `app/chamados/services/tarefa_do_dia.py:899`. |
| RAZAO-DA-SOBRA | `wt-codex-razao-da-sobra-121013` em `02e4a6339`. 16 arquivos locais, 26 versionados. Há sobreposição versionada em `models.py` no comentário do `HORIZONTE_DO_FATO`, sem hunks em `fio.py`. `logs/RAZAO-DA-SOBRA/c15/q.md:2`, `app/chamados/models.py:2720`, `app/docs/RELATO.md:17325`. |
| RAMO2-B-EM-TURNO-QUE-CRUZA | `wt-codex-ramo2-b-em-turno-que-cruza-084712` em `f4ac27a9c`. Diff local vazio, 32 arquivos versionados, inclui motor. Sem `chamados/models.py` e `fio.py`. `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/c2y/q.md:2`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/c2y/r.md:1`. |
| SITUACAO-LEITOR-CRU | `wt-codex-situacao-leitor-cru-050637` em `90e4e083a`. Diff local vazio, 39 arquivos versionados, inclui API, desligamento e adesão. Sem `chamados/models.py` e `fio.py`. `app/docs/RELATO.md:53`, `app/docs/RELATO.md:84`. |
| DESLIGADOS-RETIDOS-UNIVERSO | `wt-codex-desligados-retidos-universo-044647` em `a1835862a`. Diff local vazio, delta versionado de `folha/fora_da_folha.py` e dois testes. Compartilha `fora_da_folha.py` com a OS6. `app/docs/BACKLOG.md:1962`, `app/docs/RELATO.md:66`. |

**Mão dupla** para o conjunto candidato `app/chamados/services/fio.py` e `app/chamados/models.py`, confirmado pela CLI com `python3 -B bin/mao_unica.py` e rc 0. O juiz reclassifica pelo diff efetivo e trata diff ou registro ilegível como mão única. `bin/mao_unica.py:22`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `bin/mao_unica.py:281`.

A sonda histórica original usa `(disputa_id, data_evento, motivo)` em todas as perguntas de disputas abertas, conta grupos com `n > 1` e excedentes com `sum(n-1)`. Os 486/848 não são uma previsão do contador de identidade atual. `/tmp/par2.py:4`, `/tmp/par2.py:8`, `/tmp/par2.py:17`, `logs/aval_medida_disputas_1110.txt:1`, `app/chamados/services/fio.py:2342`.

_9833 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
