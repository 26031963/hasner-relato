# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 08:10** · publicado em **21/12/2026 08:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 08:10 · sessao d328bbdf54ba · - · - · origem=Ronald (tmux)

**LOTE** solta para a fila de vaga. Os 16 sítios da DIA fora do motor estão enumerados em `app/docs/RELATO.md:1172`, sem `validacao.py` ou `materializacao.py`. O50-c21 e RF2b também não apresentam esses arquivos nos respectivos escopos documentados (`RELATO.md:1122`, `1246`; `CORTES.md:931`). Diffs completos e testes compartilhados [nao verificado].

- P14 fechada após pouso às 03:06 (`app/docs/RELATO.md:1251`).
- O38 pousada em `a682f237e`, deploy às 03:55:50 (`app/docs/RELATO.md:1228`).
- ABSOLVIDA toca `disputa_emissao.py` e `fabrica_da_celula.py` (`app/docs/RELATO.md:1772`).
- BUG-ORFAO volta ao emissor (`app/docs/RELATO.md:1926`), onde os dois sítios J constam em `app/ponto/tests/test_contract_no_batida_date.py:172-174`. A atribuição desses sítios especificamente ao grupo (a) [nao verificado] sem o texto integral do aval 0205.

**Entrada única** é a fatia k/N da DIA que incorporou MOTOR-LE-O-TURNO, encerrada sem pouso. Unifica a entrada do juiz utilizada pelo espelho, fechamento e C9, com os REDs e casos da MOTOR. Aguarda as classes fora do motor, conforme `app/docs/CORTES.md:855-856`, `928` e `app/docs/RELATO.md:1192`, `1246`.

A jan4 encerrou sem pouso (`RELATO.md:1146`). APP-MSG-0 pousou e soltou ABSOLVIDA (`RELATO.md:1070`, `1496`). DESLIGADO teve sua fatia de prevenção pousada (`RELATO.md:13203`), restando o tratamento do passivo (`BACKLOG.md:2370`). Dependência desse passivo para BUG-ORFAO [nao verificado]. [nao verificado]

A lista de competências entregues segue vinculada ao `!` (`BACKLOG.md:2748`; `RELATO.md:1986`).

## 21/12 08:10 · sessao 55a3034b76a8 · - · - · origem=Ronald (tmux)

- Rubrica `adicional_noturno` vem de `FechamentoMensal.horas_noturnas`; seu código efetivo é resolvido por empresa, com fallback global. TXT usa horas centesimais. `app/folha/export.py:35-45`, `:461`, `:844-854`, `:1154-1161`.
- Minutos legais = minutos de relógio descontados os intervalos × fator 1 ou 60/52,5. O campo mensal divide por 60 e arredonda em duas casas. `app/ponto/motor_calculo_v2.py:1089-1112`, `:324-341`, `app/ponto/services/fechamento.py:1215`.
- Excluir diferença inferior a 0,6 minuto legal (0,01 h), conforme lista anterior. `app/docs/RELATO.md:13115`.
- Folga com HE recusada ou pendente e entrada antecipada somente em turno previsto que cruza meia-noite, 12x36 ou Comercial. `app/docs/CORTES.md:755`, `:766`, `app/escala/servico_jornada.py:104`.
- Par aberto/repetido segue ao admin. Duplicação causada pelo motor também exige tratamento estrutural e bloqueia lançamento. `app/docs/PROMPTS.md:3992`, `app/docs/RELATO.md:13116`.
- HE autorizada posteriormente pode recompor o noturno. Registrar estado efetivamente lido pelo motor, distinguindo consulta ausente de decisão pendente. `app/ponto/motor_calculo_v2.py:1569-1592`, `:1613-1620`, `:1880-1893`.
- Conciliação diária usa minutos legais armazenados como horas sem arredondamento diário; a mensal usa duas casas. `app/ponto/services/dia_pago.py:197-203`, `:238-240`, `app/ponto/models.py:332`, `:418`.

## 21/12 08:10 · sessao 2442e6aadd2c · - · - · origem=Ronald (tmux)

- NOTURNO solta desde 20/12 19:06 e reconstrução sobre a main procede. O e4 herdou falhas da INTERVALO, ficando o patch guardado sem commit. `app/docs/CORTES.md:925`, `app/docs/RELATO.md:802,12529,12643,12664`.
- O `!` NOTURNO-NAO-APURADO-V2-2311-1700 existe e autoriza a cura dentro do mesmo pareamento. Os cortes posteriores explicitam folga e entrada, limitando esta aos turnos Comercial e 12x36 que cruzam meia-noite. O diff completo do e4 permanece [nao verificado]. `app/docs/PROMPTS.md:2838`, `app/docs/CORTES.md:755,766`, `CLAUDE.md:119`.
- NOTURNO **travada por: vaga** para construção. Lista de leitura liberada pelo x1. `app/docs/CORTES.md:925`.
- ATA-X-TURNO-PAUSA **travada por: entrada única da DIA + NOTURNO**. O aval omite a primeira dependência, expressamente registrada em `app/docs/RELATO.md:1689`. ABONO já pousou (`app/docs/BACKLOG.md:2330`). O pouso exige também 10/10 pausas explicadas e dinheiro igual, pelo `!` próprio (`app/docs/CORTES.md:531`).
- EC141 **travada por: roteiro da lista DP** conforme x3. A leitura é imediata e a comp 01 foi decidida pelo cadastro. Construção permanece suspensa, com nova medida em 05/01 e sobra remetida ao chat. `app/docs/CORTES.md:929,931`. A menção antiga à INTERVALO no `app/docs/BACKLOG.md:2026` é redação residual. A precedência da B3 para trabalhos que tomem vaga segue escrita em `app/docs/CORTES.md:843`.
- O código confirma recorte da entrada e tratamento da saída em `app/ponto/janela_he.py:107,174`. A EC141 confirma o uso de `legais` na régua CCT (`app/core/regua_cct.py:378`) e do teto semanal no saldo de banco (`app/ponto/motor_calculo_v2.py:3745`).

## 21/12 08:09 · sessao ede47457eb5e · - · - · origem=Ronald (tmux)

- Folga comum trabalhada paga noturno com HE pendente ou recusada. A entrada antecipada entra somente em turno previsto que cruza a meia-noite, nos motores 12x36 e Comercial. `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`.
- Reutilizar `turno_cruza_meia_noite(j['hi'], j['hf'])` e a flag `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`, conforme o tratamento da saída. `app/ponto/motor_calculo_v2.py:1944`.
- Detectar possível D+1 consultando `_data_do_turno` com os marcos previstos da véspera. Excluir quando a resposta indicar véspera, mas a apuração atribuir o período ao dia civil. `app/ponto/turnos.py:292`, `app/ponto/turnos.py:1241`. A certeza da atribuição individual permanece [nao verificado].
- Par aberto, repetido ou sobreposto impede lançamento manual e segue para conferência administrativa. `app/docs/LEIS.md:124`, `app/docs/RELATO.md:13115`.
- Resolver rubrica por empresa, com fallback global. `app/folha/export.py:1154`. Excluir diferenças inferiores a 0,6 minuto legal, conforme o critério de 0,01 hora do anexo x₂. [nao verificado]

## 21/12 08:09 · sessao a416b25cdfd6 · - · - · origem=Ronald (tmux)

- Universo integral da competência: `fechamento.universo_da_competencia(12, 2026).select_related("empresa").order_by("pk")`. O filtro considera desligamento pela janela da empresa. `app/ponto/services/fechamento.py:505-566`.
- Recorte 21/11–20/12: `periodo_apuracao(12, 2026, 21)`. Conferir o corte efetivo por empresa em `janela_fechamento`. `app/ponto/janelas.py:22-33`, `:66-69`.
- Preservar `somente_leitura=True`, `lavrar_dias_pagos=False`, `retornar_objeto=True`, `calcular_devido=True` e `propagar_falha=True`. `app/ponto/services/fechamento.py:648-676`, `:746-753`.
- Para exclusão D+1, confrontar o dia usado pela janela, retornado por `_dia_do_turno_do_par`, com o dia da jornada recebido no hook após a herança. `app/ponto/motor_calculo_v2.py:1039-1054`, `:2663-2691`, `:2742-2745`. Divergência pertence à MOTOR-LE-O-TURNO, conforme `app/docs/CORTES.md:755`.
- A entrada antecipada exige motor 12x36 ou Comercial e turno previsto que cruza meia-noite. Usar `turno_cruza_meia_noite(hi, hf)` e excluir Partido, Plantão e Intermitente. `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1944-1947`, `:3805-3877`, `app/escala/servico_jornada.py:104-111`.
- Rubrica deve ser consultada por empresa, com fallback global. `app/folha/export.py:1154-1161`. Horas centesimais conforme `app/folha/export.py:34-45`. O piso da lista anterior de 0,01 h corresponde a 0,6 minuto legal [nao verificado no dado de dezembro].
- O executor tem role leitor, transação somente leitura por padrão e árvore montada RO. `bin/sonda_leitura.sh:142`, `:178-179`, `:235-240`.

## 21/12 08:09 · sessao bc58ac6b0c14 · - · - · origem=Ronald (tmux)

- **A-TELA-PARTE-2:** travada por FOLGA-TRABALHADA-RESOLVE. A leitura `at1` confirmou o juiz compartilhado e determinou que a obra vire fatia da FOLGA após seu pouso. `app/docs/RELATO.md:3595`, `app/docs/BACKLOG.md:1160,2187`. O código confirma a dependência em `app/colaboradores/services/calendario.py:93-105,782-783,897-901` e `app/templates/colaboradores/partials/_calendario_grade.html:154-158`. Dossiê original [nao verificado].

- **FOLGA-TRABALHADA-RESOLVE:** travada por DIA e ORDEM-CADASTRO-CELULA (K1). O aval omite a dependência viva da DIA. `app/docs/RELATO.md:1585,1726,1202`, `app/docs/BACKLOG.md:2217`, x_3 PROXIMO 21/12 07:50.

- **ORDEM-CADASTRO-CELULA:** travada por vaga. A COMPETENCIA encerrou sem pouso e transferiu K1 e fila residual. `app/docs/RELATO.md:1202,1246`, `app/docs/BACKLOG.md:2217`. A ordem de aquisição tem lastro em `app/ponto/portas/celula.py:267-282`. Ausência do PROXIMO em produção [nao verificado], embora declarado no aval e omitido no x_3.

## 21/12 07:51 · sessao 4ecd97a77058 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: diverge 9 | aval confere; brief tem 6 divergências de fundo e 3 de redação (x_1_aval_0750.txt:1; x_3_brief_c420.md:12-17).

## 1. Fatos do aval

Todos conferem na cópia.

| Fato | Evidência |
|---|---|
| Cura (a) decidida pela lei às 01:37 | app/docs/RELATO.md:1185; app/docs/CORTES.md:821 |
| Teto exclusivo de 420 s | bin/suite_impacto_host.sh:18-27; bin/tests/test_suite_impacto.py:957-987 |
| 168 mutantes | 168 declarações `_mutante` e inventário obrigatório de 8 origens, 8 controles e 168 mutantes. bin/tests/test_censo_antes_da_vaga.sh:34,157-160 |
| Terceira cura | Pousos registrados em 18/12 (`8338ce24e`) e 19/12 (`90bcd7bdb`). app/docs/BACKLOG.md:1532 |
| Selo pétreo, construção pelo Codex | Nomeia `disjuntor.py`, integrante da JUIZ-FECHADA. Exige mão única, opus final e APROVA-DIFF. bin/tests/test_censo_antes_da_vaga.sh:25; bin/codex_pergunta.sh:345-358; CLAUDE.md:293-305 |

A queda da VÍNCULO com carga inferior a 4 na largada consta do RELATO. A execução original e os tempos atuais permanecem [nao verificado]. (app/docs/RELATO.md:1236)

## 2. Conferência do brief

**O escopo de arquivos e os PROIBIDOS conferem.** Basta alterar o selo. D1-D3 preservam o teto, os mutantes, a bateria e os julgamentos independentes. (x_3_brief_c420.md:5,12-14; app/docs/CORTES.md:766,821)

### Divergências de fundo (6)

1. **Três medidas ausentes.** D4 pede uma medição antes e depois. Deve exigir três execuções verdes da candidata, todas em até 360 s sob carga normal, com tempos registrados no RELATO. (x_1_aval_0750.txt:1; x_3_brief_c420.md:15)
2. **Fechamento incompleto.** Falta exigir a `volta_a16c` julgada e explicitar o limite de uma volta de construtor e verificador. (x_1_aval_0750.txt:1; x_3_brief_c420.md:15-17)
3. **Commit pelo construtor proibido.** D6 manda commitar na cópia. O wrapper recusa avanço do HEAD. A mensagem LEI-AKITA deve ser entregue à sessão ou à porta `--encadeia`, que fará o commit. (bin/codex_pergunta.sh:413,677-694,962-964)
4. **Censo de leitores incompleto.** Faltam `bin/codex_pergunta.sh`, que lê o texto do selo para classificar a permissão, e `bin/mao_unica.py`, que o lê para julgar a petreidade. (bin/codex_pergunta.sh:406-416; bin/mao_unica.py:254-289)
5. **RED insuficientemente especificado.** D5 deve produzir vermelho pela asserção afetada pelo reaproveitamento, com evidência anterior à cura. Falha do executor não serve como mutante morto. A prova adicional cabe no rito existente, preservados os 168 mutantes. (CLAUDE.md:22-23; bin/tests/test_censo_antes_da_vaga.sh:2245-2256)
6. **Recortes ausentes no material fornecido.** O corte CONSTRUTOR-COM-RECORTE exige anexar as linhas de código recortadas pela leitura anterior. Os anexos fornecidos trazem referências. A presença dos recortes na chamada efetiva permanece [nao verificado]. (app/docs/CORTES.md:872)

### Divergências de redação (3)

1. Os anexos estão invertidos no brief. `x_1` contém o aval e `x_2` a leitura. As referências antigas `CORTES.md:762,817` correspondem hoje a `:766,821`. (x_3_brief_c420.md:2,13)
2. Os payloads `_pl_agent` e `_pl_bash` pertencem às demais famílias. As 113 passadas de `casos_rc` concentram a repetição da bateria de aval. O campo `origem` da LEI-AKITA deve refletir os sítios efetivamente alterados. (bin/tests/test_censo_antes_da_vaga.sh:956,1488-1489,1549-2050; CLAUDE.md:59)
3. D4 diz **abaixo de 360 s**. O aval autoriza **até 360 s**, inclusive. (x_1_aval_0750.txt:1; x_3_brief_c420.md:15)

## 3. Comando para medir o PRONTO

Na raiz da cópia candidata, na VM sob carga normal:

```bash
for rodada in 1 2 3; do
  printf 'Rodada %s\n' "$rodada"
  cat /proc/loadavg
  TIMEFORMAT='Parede: %3R s'
  time env -u SO_CASOS -u SO_BIN PYTHONDONTWRITEBYTECODE=1 \
    timeout -v --foreground -k 5 420 \
    bash bin/tests/test_censo_antes_da_vaga.sh
  printf 'rc=%s\n' "$?"
  cat /proc/loadavg
done
```

O comando usa o selo integral e o teto existente. Cada rodada exige rc 0, 168 mutantes mortos e tempo de parede ≤ 360 s. A carga durante as execuções precisa ser comprovada pela medição da VM. (bin/suite_impacto_host.sh:47-48; bin/tests/test_censo_antes_da_vaga.sh:157-160,2212-2216)

Resultado das três medições [nao verificado]. Toda a conferência aplica as regras existentes, conforme L-117. (app/docs/LEIS.md:140)

## 21/12 07:49 · sessao 89d5ddc0a883 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 (ambiente de teste) | proximo: Code executar RED-CERTO | onde: app/manage.py:11

Cura aplicada em [fechamento.py:319](ponto/services/fechamento.py:319). O juiz do dia recebe `escalas_ata=None`. O motor conserva sua carga explícita e seu teto (`fechamento.py:463-464`).

O [RED](ponto/tests/test_premarcacao_sem_marcos.py:235) protege os papéis e a recusa quando a geradora da véspera está fora da competência.

**Resultados**

| Verificação | Resultado |
|---|---|
| Ruff 0.17.4, disponível no cache local | All checks passed! |
| Compilação dos dois arquivos | OK |
| J (`test_contract_no_batida_date.py:409`) | 29, zero divergências |
| Catraca (`test_medida_turno_do_par.py:131`) | 47 |
| B1 de `apurar_por_fatia` | 1 |

**RED e mutante**

Comando executado antes da cura, depois da cura e com o mutante:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_premarcacao_sem_marcos.PremarcacaoSemMarcosTest.test_RED_fechamento_juiz_do_dia_le_geradora_da_vespera_fora_da_competencia --settings=config.settings.base --noinput
```

As três execuções retornaram rc 1:

```text
ModuleNotFoundError: No module named 'django.core'
```

Vermelho pela regra, verde após a cura e morte do mutante **[nao verificado]**. [nao verificado]

Mutante aplicado e revertido: [nao verificado]

```diff
-                                  colab.pk, escalas_ata=None)
+                                  colab.pk, escalas_ata={colab.pk: escalas})
```

Os quatro módulos solicitados também foram chamados e pararam na mesma importação (`app/manage.py:11`).

**Entrega para o commit** [nao verificado]

Base: `8e9537b4260c9ff0fc2bbebcf1a0febcc862234e`. Diff nos dois arquivos autorizados. O commit fica pendente pela proibição expressa do wrapper.

```text
DIA cl1d: restaura a leitura das geradoras das células pelo juiz do dia

LEI-AKITA: origem=app/ponto/services/fechamento.py::apurar_por_fatia, testemunha=ata do dia com os vinculos das celulas (turnos.py:1600-1604), RED=test_RED_fechamento_juiz_do_dia_le_geradora_da_vespera_fora_da_competencia, quem-mais-le=fechamento.py:1048 e espelho.py:1224, juizes novos=0, padrao=juiz unico
```

## 21/12 07:47 · sessao 89168ea3876e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: diverge 1 | 1 de redação na premissa do pouso, 0 de fundo no aval | grupos a, b parcial e d liberados | app/docs/RELATO.md:1202, app/docs/BACKLOG.md:2552

## A. Conferência do aval

### Divergências de contagem ou redação

**1. COMPETENCIA-PAGA-UM-JUIZ:** encerrou às 02:12 **sem pouso**. A m11, `799a61f00`, ficou guardada fora da main. O registro libera expressamente `folha/export.py` e transfere K1 e três itens da fila à ORDEM-CADASTRO-CELULA. A redação do item (1) do aval, que diz «fechou», está correta. A premissa de pouso da consulta precisa dessa correção. (`app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2552`)

A conferência pelo `git log main` ficou [nao verificado]. A cópia disponibilizada carece dos metadados Git.

### Conferência dos cinco itens

**(1) DIA-EM-PARALELO — confere.**

| Grupo | Sítios J | Fonte |
|---|---:|---|
| a — disputa e escala | 3 | `app/ponto/tests/test_contract_no_batida_date.py:173-174,238` |
| b — cartório, crédito, núcleo e DiaPago | 4 | `app/ponto/tests/test_contract_no_batida_date.py:251,320,324,327` |
| c — fechamento e janelas | 6 | `app/ponto/tests/test_contract_no_batida_date.py:258,338-345` |
| d — folha | 1 | `app/ponto/tests/test_contract_no_batida_date.py:244` |
| **Total abrangido** | **14** | Mesmos registros |
| Reservados — oráculo e D7 | 2 | `app/ponto/tests/test_contract_no_batida_date.py:255,314` |
| Motor | 14 | `app/ponto/tests/test_contract_no_batida_date.py:299-310` |

Os cinco de fechamento são cl1, descoberta de órfãos, apropriação de períodos órfãos e as duas normalizações de `_so_a_data`. A meta **J = 30 − 14 = 16** confere, condicionada à baixa efetiva dos 14. Se a cl1 cair novamente, seu sítio permanece na dívida. (`app/ponto/tests/test_contract_no_batida_date.py:338-345,391-410`, `x_1_aval_0745.txt:1`)

**(2) cl1 — confere.** A segunda volta resolve exatamente a regressão dos vínculos da ata. O juiz existente recebe `escalas_ata=None` e busca também os vínculos geradores das células carregadas, incluindo a geradora da véspera. A recusa anterior está registrada às 03:13. (`app/ponto/turnos.py:3140-3143,3214-3225`, `app/docs/RELATO.md:1217`)

**(3) RF2 — confere.** `DecisaoPergunta.composta()` cita expressamente o item 1c do RESPOSTAS-F5-CONSTROI-1911-1735. Na leitura vigente, o texto vem de `p.resposta_colab`, da projeção, enquanto `respondida_em` e `validada_em` vêm do ato. A unificação posterior pertence à E4D-PROJECAO-UM-ESCRITOR. (`app/chamados/models.py:5150-5163`, `app/docs/BACKLOG.md:2433`)

O aval original está referenciado em `app/docs/PROMPTS.md:2657`. Seu anexo integral [nao verificado].

**(4) EC141 — confere.** O corte anterior deixou cadastro e cálculo guardados e reservou a escolha da comp 01. O novo aval resolve essa escolha pelo cadastro, com lista ao DP e nova medida em 05/01. (`app/docs/CORTES.md:927`, `app/docs/BACKLOG.md:2026`, `x_1_aval_0745.txt:1`)

**(5) Destravas — confere.** A saída da COMPETENCIA libera as dependências de ocupação de arquivo. As dependências funcionais recebem as novas travas indicadas na seção D. (`app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2217,2552`)

### Divergências de fundo

**Zero no aval literal.** O item (5) já prevê atribuir um passo ou uma nova trava a cada obra. A correção da premissa de pouso permite aplicar o corte conforme a PARADA 3, sem nova consulta ao Ronald. (`CLAUDE.md:194-228`, `app/docs/LEIS.md:140`)

## B. Briefs prontos

### Decisões comuns aos briefs B1–B4

Incorporar estas decisões em cada despacho.

- **D1.** Escrever os casos pela regra e evidenciar o RED antes da cura. Executar mutantes específicos, controles e censo de quem mais lê. Incluir a linha LEI-AKITA no commit. (`CLAUDE.md:10-65`) [nao verificado]
- **D2.** Construir em cópia própria, executar ruff nos Python tocados e os módulos indicados. Revisão Codex, opus final e inteira sobre a árvore que pousará. (`CLAUDE.md:158-174`)
- **D3.** Nas fatias de dinheiro, DIFF de impacto das comps 10, 11 e 12 conforme o aval anterior. Certificação pelos casos da regra. (`x_2_conferencia_par1.md`, `app/docs/LEIS.md:159`, `app/ponto/services/diff_frota.py:45-99`)
- **D4.** PROIBIDOS do aval: tocar motor, dados de escala ou vínculo, competência exportada, criar juiz ou afrouxar catraca ou teste. (`x_1_aval_0745.txt:1`, `CLAUDE.md:189-192`) [nao verificado]
- **D5.** Coordenar as baixas das duas catracas na junção, no commit da respectiva cura. Uma inteira por árvore, espera máxima de 30 minutos para comboio. (`app/ponto/tests/test_contract_no_batida_date.py:431-437`, `app/core/tests/test_medida_turno_do_par.py:518-550`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`)

A BASE dos grupos externos é o SHA completo fornecido na consulta. A identidade Git local desse SHA [nao verificado].

### B1. Grupo (a) — disputa e escala

**PAPEL:** construir  
**OBRA:** DIA-DA-BATIDA-JUIZ-UNICO — grupo (a)  
**BASE:** `0d12b213d9c3cfb736dccab4cf7f48f31d33989c`

**ARQUIVOS:**

- `app/chamados/services/disputa_emissao.py`
- `app/chamados/tests/test_cross_meianoite_nucleo.py`
- `app/escala/utils.py`
- `app/ponto/turnos.py`
- `app/ponto/services/vigia_pareador_celula.py`
- `app/escala/tests/test_razao_sobra_fonte.py`
- `app/ponto/tests/test_vigia_pareador_celula.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

Escopo conforme `x_2_conferencia_par1.md`, seção 6, e os três sítios em `app/ponto/tests/test_contract_no_batida_date.py:173-174,238`.

**DECISÕES:** D1–D5 comuns, mais:

- **D6.** Disputa: plantão D com E00:02/S07:50 em D+1 resolve a cobrança de D. Plantão E19h/S07h resolve D, preservando a cobrança cabível de D+1. Controle de saída de intervalo e turno ainda aberto. Mutante restaura as datas civis como autoridade da cobrança. (`app/chamados/services/disputa_emissao.py:786-814`)
- **D7.** Grade: sobra reclamada pelo turno D aparece uma vez na linha D, inclusive na borda. Marca sem reclamante conserva o dia respondido pelo juiz. Reutilizar mapa por identidade da batida. Mutante restaura a escolha civil da linha. (`app/escala/utils.py:1960-2001,2070-2197`, `app/ponto/turnos.py:3027-3054`)
- **D8.** Baixa esperada: três J. (`app/ponto/tests/test_contract_no_batida_date.py:173-174,238`)

**Módulos:** `chamados.tests.test_cross_meianoite_nucleo`, `escala.tests.test_razao_sobra_fonte`, `ponto.tests.test_vigia_pareador_celula`, `ponto.tests.test_instrumentos_dia_do_turno` e as duas catracas.

**Perguntas de lei:** 0.

### B2. Grupo (b) — cartório, núcleo e DiaPago

**PAPEL:** construir  
**OBRA:** DIA-DA-BATIDA-JUIZ-UNICO — grupo (b) parcial  
**BASE:** `0d12b213d9c3cfb736dccab4cf7f48f31d33989c`

**ARQUIVOS:**

- `app/ponto/services/cartorio.py`
- `app/ponto/tests/test_pisos_adesao_f5.py`
- `app/ponto/calculador/nucleo.py`
- `app/ponto/calculador/alimentacao.py`
- `app/ponto/services/dia_pago.py`
- `app/folha/porta_export.py`
- `app/ponto/tests/test_e6_oraculo_julga_impar.py`
- `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py`
- `app/ponto/tests/test_dia_pago_soma.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

Escopo conforme `x_2_conferencia_par1.md`, seção 6. `credito_parcial.py` espera `fechamento.py`, conforme `app/ponto/services/fechamento.py:1261-1268`.

**DECISÕES:** D1–D5 comuns, mais:

- **D6.** Cartório: primeira jornada da vida D, ambas as marcas em D+1. O supra-juiz recebe piso D, excluídas marcas retratadas. Mutante restaura a data civil da primeira marca. (`app/ponto/services/cartorio.py:1426-1434,1732-1740`)
- **D7.** Núcleo: nos pares já julgados, exigir o dia atribuído. Caso de jornada D com cauda em D+1 conserva todos os minutos em D. Resposta ausente declara cobertura incompleta. O pareamento antigo do oráculo permanece reservado. (`app/ponto/calculador/nucleo.py:134-158,251-255`, `app/ponto/calculador/alimentacao.py:87-95`)
- **D8.** DiaPago: mapa atribui D ao período iniciado civilmente em D+1. Todas as rubricas seguem D. Ausência de autoridade precisa preservar a lavra íntegra e ser declarada nas testemunhas. Usar a fronteira existente de recusa e rollback. Mutante restaura `_dia_de` pela entrada civil. (`app/ponto/services/dia_pago.py:109-135,198,250-276`, `app/ponto/services/fechamento.py:1450-1497`)
- **D9.** Os testes antigos que afirmam a derivação civil documentam o contrato substituído nestes sítios. Substituir pelas exigências mais fortes de autoridade e ausência explícita, com mutantes que mordam. (`app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:55-77`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-194`)
- **D10.** Se a cura precisar alterar o chamador mensal, devolver esse encaixe para a junção com a cl1d. Baixa esperada desta entrega: três J. (`app/ponto/services/fechamento.py:1450-1497`, `app/ponto/tests/test_contract_no_batida_date.py:251,320,327`)

**Módulos:** `ponto.tests.test_pisos_adesao_f5`, `ponto.tests.test_e6_oraculo_julga_impar`, `ponto.tests.test_o116_lavratura_le_o_dia_do_motor`, `ponto.tests.test_dia_pago_soma` e as duas catracas.

**Perguntas de lei:** 0.

### B3. Grupo (d) — folha

**PAPEL:** construir  
**OBRA:** DIA-DA-BATIDA-JUIZ-UNICO — grupo (d)  
**BASE:** `0d12b213d9c3cfb736dccab4cf7f48f31d33989c`

**ARQUIVOS:**

- `app/folha/export.py`
- `app/folha/tests/test_ferias_com_batida.py`
- `app/folha/tests/test_retrato_portas_ferias_com_batida.py`
- `app/ponto/tests/test_contract_no_batida_date.py`
- `app/core/tests/test_medida_turno_do_par.py`

O arquivo foi liberado pelo encerramento da COMPETENCIA. Incluí o teste da porta real de retenção para certificar a fonte. (`app/docs/RELATO.md:1202`, `app/folha/tests/test_ferias_com_batida.py:74-80`)

**DECISÕES:** D1–D5 comuns, mais:

- **D6.** Caso pela regra: entrada em 06/11, saída em 07/11, primeiro dia de férias em 07/11. A presença física retém o TXT; a porta do Calendário abre 06/11. (`app/folha/export.py:501-530`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`)
- **D7.** Evidenciar RED por mutante que use o dia do turno para selecionar presença física em férias. Controle de batida retratada e de competência na borda.
- **D8.** A implementação atual já distingue presença física e dia do turno. Certificar essa distinção e reclassificar o sítio de J para P. A baixa esperada é um J. Qualquer mudança funcional adicional exige prova específica. (`app/folha/export.py:513-528`, `app/ponto/tests/test_contract_no_batida_date.py:244`)

**Módulos:** `folha.tests.test_ferias_com_batida`, `folha.tests.test_retrato_portas_ferias_com_batida`, `folha.tests.test_contrato_export_um_juiz` e as duas catracas.

**Perguntas de lei:** 0.

### B4. RF2 — volta após o laudo i10b

**PAPEL:** construir  
**OBRA:** BO-ROTULO-FILA-DO-VERIF-RF2  
**BASE:** i10b, commit `4d7a522c1`, árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757`  
**CÓPIA:** `/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503`

Usar o SHA completo que `git rev-parse HEAD` confirmar nessa cópia. O SHA completo do commit [nao verificado]. A RF2 saiu do comboio in4; sua base de trabalho continua sendo a i10b. (`x_4_proximo_rf2.md:1-3`, `app/docs/RELATO.md:1227-1231`)

**ARQUIVOS:**

- `app/chamados/services/fio.py`
- `app/api/tests/test_rotulo_da_espera_no_app.py`
- `app/folha/tests/test_os6_botao_do_dia_c6.py`

**DECISÕES:** D1–D2 e D4 comuns, mais:

- **D6.** RED pelo GET: ato com resposta `07:13`, projeção vazia. App e web mostram espera, C6 julga pelo texto vigente da projeção, instante e validação permanecem os do ato. Controle com textos diferentes nas duas fontes. (`app/chamados/tests/test_e4c_f2_leitura_do_ato.py:546-569`, `app/chamados/models.py:5150-5163`)
- **D7.** `_PerguntaDoApp.resposta_colab` entrega o texto da projeção. Preservar as demais curas B1, B2 e B3 da i10, inclusive a ausência de escrita do par no ORM. A cura B2 recua exclusivamente quanto ao texto. (`app/docs/RELATO.md:1210-1211`, `app/chamados/models.py:5150-5163`)
- **D8.** Aceitar a janela consulta–prefetch de uma leitura e provar a convergência na seguinte. Registrar essa pendência na linha E4D-PROJECAO-UM-ESCRITOR do BACKLOG pela sessão coordenadora. (`x_1_aval_0745.txt:1`, `app/docs/BACKLOG.md:2433`)
- **D9.** Remover `perguntas_julgadas={}` órfão no mesmo commit. Preservar as três asserções do teste folha. (`app/folha/tests/test_os6_botao_do_dia_c6.py:301-325`, `app/docs/LEIS.md:139`)
- **D10.** Mutante restaura texto do ato no wrapper; o RED deve mordê-lo. Uma volta, nova inteira e novo opus final. Nova reprovação DESENHO estaciona RF2 na E4D. (`x_1_aval_0745.txt:1`, `CLAUDE.md:158-174`)

**Módulos:** `api.tests.test_rotulo_da_espera_no_app`, `chamados.tests.test_e4c_f2_leitura_do_ato`, `chamados.tests.test_e4c_f5_opus_models`, `folha.tests.test_os6_botao_do_dia_c6`, `api.tests.test_chamados_v2_destino`, `api.tests.test_f2_teto_consultas_app`, `api.tests.test_hx_api_chamado_vivo`.

**Perguntas de lei:** 0.

### Paralelismo

| Brief | Com os demais | Com cl1d |
|---|---|---|
| B1 | Produção disjunta | Sim, pelo escopo da cl1d |
| B2 | Produção disjunta | Sim, condicionado ao chamador mensal |
| B3 | Produção disjunta | Sim |
| B4 | Produção e testes disjuntos | Sim | [nao verificado]

A conclusão decorre das listas acima e do escopo da cl1 em `app/docs/RELATO.md:1217`. B1–B3 e cl1d compartilham as duas catracas. As baixas precisam ser coordenadas na junção. A ocupação efetiva das cópias [nao verificado].

Permanece o dial registrado de duas vagas Codex, cedidas pela ordem viva, preservando os construtores em voo. (`app/docs/CORTES.md:809`)

## C. EC141 — roteiro da sonda de leitura

**Destino na VM:** `logs/EC141-JORNADA-42H-1012-1110/listas_comp12/lista_dp.md`.

### C1. Preparação

Reutilizar o roteiro da corrida anterior e os TSV `lista_a_acima_do_teto.tsv`, `lista_b_menos_de_dois_repousos.tsv` e `lista_c_tipos_de_escala.tsv`. Os anexos x_5 e x_6 fornecem o inventário e a especificação. O conteúdo individual das listas [nao verificado]. (`app/docs/RELATO.md:1196-1203`)

Executar na VM:

```bash
bin/sonda_leitura.sh <caminho-do-roteiro.py>
```

Produção, empresas 2, 3 e 4, role `leitor`, horário local impresso e confirmação de `transaction_read_only`. Renderizar a saída em `lista_dp.md`, fora do app. (`bin/sonda_leitura.sh:4-15,35-45,156-183`)

### C2. Listas a e b

| Lista | Apuração | Ação do DP |
|---|---|---|
| a — excesso semanal | Semana 14–20/12. Residual por colab: `max(0, base − 42h34min17s − HE diária reconhecida)` | Conferir residual comprovado e encaminhar pela via vigente; ajustar cadastro para a comp 01. |
| b — repousos | Por dia, registrar separadamente repouso pela célula e pelas batidas apuráveis | Conciliar trabalho efetivo com cadastro e tratar repousos conforme o regime correspondente. |
| Incompletos e sem resposta | Dia, motivo e valor parcial, quando disponível | Regularizar a pendência e repetir a medida antes de concluir. |

Fontes da apuração: `x_6_listas_comp12_q.md`, `app/ponto/services/espelho.py:54-119,971-990,1031-1129`, `app/escala/models.py:1216-1244`.

O relatório individual deve conter PK do colab, dia, vínculo, escala, minutos trabalhados, HE diária reconhecida, estado de repouso pelas duas fontes, incompletude, motivo e ação DP. O residual semanal fica em linha própria do colaborador. (`app/ponto/services/espelho.py:1031-1129`, `app/docs/CORTES.md:927`)

Reusar `autoridade_do_periodo`, seu mapa `resultado.dia_da_jornada` e `somar_periodos`, preservando a base e a fórmula da sonda anterior. (`app/ponto/services/espelho.py:54-119,1220-1230`, `app/ponto/motor_calculo_v2.py:208-313`)

### C3. Refazer a lista c

Recontar todo o universo de escalas.

| Lista | Regra de seleção | Ação do DP |
|---|---|---|
| c1 — semana fixa | Semanal, 5x2, 6x1 e personalizada comprovadamente semanal. Previsto acima de 2.520 min ou menos de dois repousos | Ajustar carga para 42 h e dois repousos pelo cadastro. |
| c2 — ciclos | 12x36, 24x48 e demais ciclos comprovados. Somar o previsto por mês completo, pela fase e pelo vínculo vigentes | Conferir o cadastro pela resposta mensal das PA do dossiê v3. |

Fontes cadastrais: `app/escala/models.py:25-42,449-468,1399-1500`, `app/escala/utils.py:2395-2485`, `app/escala/alimentacao.py:54,83,165,240-290`.

Para c2, abrir na VM a resposta literal das PA do DOSSIE_v3 e aplicar seu critério mensal. O limiar mensal exato desse dossiê [nao verificado]. O divisor 210 registrado na PA9 tem finalidade monetária. (`app/docs/PROMPTS.md:3680,3751`)

A lista c2 deve mostrar mês, tipo de escala, PK, fase, dias previstos, minutos previstos e repousos. Regimes ou fases indeterminados entram com motivo em `nao_mediu`. O mês de avaliação dos ciclos e a competência empresarial 21–20 precisam estar identificados. (`app/escala/models.py:1399-1500`, `app/ponto/janelas.py:22-34`)

### C4. Contagens para o RELATO

Referência histórica da sonda anterior, sem nomes. (`app/docs/RELATO.md:1203`)

| Medida | Resultado anterior |
|---|---:|
| Colaboradores | 600 |
| a — completos | 14 / 3.434 min |
| a — incompletos | 15 / 1.193 min parciais |
| b — pela célula | 143 |
| b — pelas batidas | 59 |
| b — por ambas | 53 |
| b — indeterminados, célula / batidas | 13 / 168 |
| c — tipos sinalizados no critério antigo | 314 de 408 |
| c — tipos com ativos / colaboradores | 170 / 526 |
| Saldo de banco diferente de zero | 176 |

Novas contagens de c1 e c2 [nao verificado].

Em 05/01, repetir a sonda, conservar a referência histórica e destacar o remanescente na comp 01 pelos dias já encerrados, com avaliação cadastral mensal dos ciclos. O que sobrar volta ao chat com números. (`x_1_aval_0745.txt:1`)

## D. Destravas após o encerramento da COMPETENCIA

### Obras do x_8 — texto para o PROXIMO

| Obra | Passo ou nova trava |
|---|---|
| BECO-FATIA-3-EXPORT-FORA | Completar sonda 11/12 e situação dos TXT. Aguarda liberação de `folha/export.py` pelo grupo (d). DINHEIRO 1 antes do ato. (`app/docs/RELATO.md:1858,1869,1921`, `app/docs/BACKLOG.md:1550`) |
| DIA-FILA-ABANDONO-COMPETENCIA | Recompor ab4 sobre a main viva, conferir junção, inteira, opus final APROVA-DIFF e pouso. Apply continua condicionado à conferência das competências. (`app/docs/RELATO.md:1959-1960,2302`, `app/docs/BACKLOG.md:1932`) |
| FOLGA-TRABALHADA-RESOLVE | Contrato ft6 pronto. Aguarda DIA e ORDEM-CADASTRO-CELULA, que recebeu K1 e a ordem das travas. (`app/docs/RELATO.md:1709-1718`, `app/docs/BACKLOG.md:1160,2217`) |
| FURO-APURADO-FALSE-EM-VEZ-DE-NONE | Dossiê pronto, 328 linhas/296 pessoas. Aguarda grupo (c) por `fechamento.py` e grupo (b) por `dia_pago.py`. Depois, brief existente de sete arquivos. (`app/docs/RELATO.md:685-687`, `app/docs/BACKLOG.md:1855`) |
| SAIDA-NOTURNA-NO-DIA-CERTO — D3 | D1/D2 no ar. D3 guardada em `129db3b1b`. Aguarda K1 e ordem das travas da ORDEM-CADASTRO-CELULA. (`app/docs/RELATO.md:7418-7420,9031`, `app/docs/BACKLOG.md:3362`) |
| COMPETENCIA-PAGA-UM-JUIZ | Terminal desde 02:12. K1 e fila de três itens transferidos à ORDEM-CADASTRO-CELULA. (`app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2552`) |

### Dependências adicionais encontradas no BACKLOG

- **ORDEM-CADASTRO-CELULA:** entrada e contrato andáveis, incorporando K1 e a ordem B1/B2/B3/B5 das travas. P4-SYNC-FERIADO permanece dependente dela. (`app/docs/BACKLOG.md:2215,2217`)
- **RELAVRA-11-DOS-50:** recompor foto e reversão após liberar os arquivos compartilhados pela DIA, com as provas de TXT, hash e dinheiro. Situação atual dos 47 [nao verificado]. (`app/docs/BACKLOG.md:2429`)
- **E4B-NOS-24:** releitura andável. Apply dos sete dias da competência 10 paga externamente permanece condicionado à solução de competência paga. (`app/docs/BACKLOG.md:2430`)
- **CARTORIO-CALLBACK-ROBUSTO** está fechada desde 13/12 e **PAGA-COM-CHAMADO-EM-ANALISE** foi absorvida. (`app/docs/BACKLOG.md:2553-2554`)

**Conclusão:** aval conferido com a correção factual do encerramento sem pouso. Os quatro briefs estão entregues para despacho. A execução da sonda, as novas contagens e a ocupação atual das raias permanecem [nao 

[truncado em 20000 de 20078 caracteres]

## 21/12 07:45 · sessao 0179202796a1 · - · - · origem=Ronald (tmux)

**A(1)** Confere a contagem corrigida, 3 + 4 + 6 + 1 = 14 sítios tratáveis, mais 2 reservados. Dívida J 30 → 16 quando todas as baixas ocorrerem. `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251-258,299-327,338-345`

Divergência de redação sobre o pouso: a COMPETENCIA encerrou às 02:12 **sem pouso**, m11 guardada fora da main. A liberação de `folha/export.py` confere. `app/docs/BACKLOG.md:2552`, `app/docs/RELATO.md:1202`. Git log [nao verificado], cópia sem metadados Git.

**A(2)** Confere. A autoridade existente recebe `escalas_ata=None` e carrega os vínculos das células, inclusive suas geradoras. `app/ponto/turnos.py:3027-3054,3140,3214-3225`; `app/docs/RELATO.md:4,1217`.

**A(3)** Confere. O compositor cita nominalmente o item 1c e implementa instante e validação do ato, texto vigente da projeção e texto histórico do ato. `app/chamados/models.py:5150-5163`. Literal original [nao verificado], referenciado em `app/docs/PROMPTS.md:2657`. Unificação futura registrada em `app/docs/BACKLOG.md:2433`.

**B4**

PAPEL: construir  
OBRA: BO-ROTULO-FILA-DO-VERIF-RF2  
BASE: i10b `4d7a522c1`, cópia `/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503`, árvore `a3f751dcf74afc91d59f9c2d7ae025db6b05f757` (x_3 e x_4, `app/docs/RELATO.md:1227-1230`). SHA completo [nao verificado].

ARQUIVOS:

- `app/chamados/services/fio.py`
- `app/api/tests/test_rotulo_da_espera_no_app.py`
- `app/folha/tests/test_os6_botao_do_dia_c6.py`

Censo do delta pelo x_3. Registro pela sessão em `app/docs/BACKLOG.md:2433`.

DECISOES:

- D1. RED pelo GET real, resposta só no ato e projeção vazia, espera igual à web. Controle com texto divergente e nova leitura após a corrida. `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:535-569`.
- D2. A propriedade do wrapper devolve o texto da projeção. Preservar os instantes do ato, o C6 e os leitores históricos. `app/chamados/models.py:5150-5163`, `app/chamados/services/fio.py:240-252`.
- D3. Registrar a janela aceita de consulta/prefetch na linha da E4D. `app/docs/BACKLOG.md:2433`, x_1 item 3.
- D4. Retirar `perguntas_julgadas={}` no mesmo commit, preservando os três asserts. `app/docs/LEIS.md:139`, `app/folha/tests/test_os6_botao_do_dia_c6.py:301-325`, x_3 F1.
- D5. Mutante devolve texto do ato novamente. Ruff, recorte nos módulos dos três arquivos, `chamados.tests.test_e4c_f5_opus_models`, `chamados.tests.test_e4c_f2_leitura_do_ato`, `api.tests.test_chamados_v2_destino`, `api.tests.test_f2_teto_consultas_app`, `api.tests.test_hx_api_chamado_vivo`. Inteira e novo opus final de mão única. `CLAUDE.md:159-174`, x_1 item 3.
- D6. PROIBIDOS do aval. Uma volta, nova reprovação por desenho estaciona na E4D. x_1 item 3.

Perguntas de lei: 0.

Paralelo com a, b, d e cl1d pelos arquivos delimitados no x_2 e x_3. Vagas e ocupação real [nao verificado].

## 21/12 07:45 · sessao 19147aacbc3a · - · - · origem=Ronald (tmux)

**A4 — Confere.** O corte anterior deixou o cadastro e o cálculo guardados, aguardando a escolha da comp 01. O aval x_1:1 escolhe cadastro, sem construtor. `app/docs/CORTES.md:927`, `app/docs/BACKLOG.md:2026`, `app/docs/RELATO.md:449`.

**C — Roteiro para Code na VM**

1. Reutilizar `logs/EC141-JORNADA-42H-1012-1110/listas_comp12/corrida/roteiro.py` e os TSV de x_5, preservando a seleção das empresas 2, 3 e 4. Executar `bin/sonda_leitura.sh <roteiro.py>` em produção, role `leitor`, com horário local e verificação de transação somente leitura. Renderizar o resultado em `lista_dp.md`. `bin/sonda_leitura.sh:4-15,35-45`, `app/docs/RELATO.md:1196-1203`.
2. **A:** semana 14–20/12, residual por colaborador `max(0, base − 42h34min17s − HE diária reconhecida)`. Acrescentar linhas por dia com minutos, escala/vínculo, HE reconhecida, incompletude e motivo. O DP verifica o residual para liquidação pela via vigente e regulariza as pendências de batidas antes de concluir. Preservar a fórmula e os campos da sonda original. `x_6`, `app/ponto/services/espelho.py:54-119,1031-1080`, `app/ponto/motor_calculo_v2.py:208-285,313`.
3. **B:** por colaborador/dia, registrar repouso pela célula e pela batida apurável, separadamente, com indeterminados. O DP concilia as fontes, resolve pendências e trata os repousos pelo regime correspondente. `app/ponto/services/espelho.py:1081-1129`, `app/escala/models.py:1216-1244`.
4. **C1:** recontar todo o universo de tipos e respectivos colaboradores ativos. Escalas de semana fixa, incluindo personalizados de semana fixa comprovada, sinalizadas por previsto superior a 2.520 minutos ou menos de dois repousos. DP ajusta a grade cadastrada. `app/escala/models.py:25-42,449-468`, `app/escala/utils.py:2395-2485`.
5. **C2:** 12x36, 24x48 e demais ciclos, por colaborador, vínculo e fase, somando os dias do mês completo. Aplicar literalmente o critério mensal do DOSSIE_v3/PA, que o Code deve conferir na VM. Limite mensal literal [nao verificado]. O divisor monetário 210 da PA9 não determina esse limite. `app/escala/models.py:1399-1500`, `app/docs/PROMPTS.md:3680,3751`. Sem regime/fase/marcos respondidos, registrar indeterminado.
6. Repetir em 05/01, preservando a base histórica para comparação e destacando o que permanece na comp 01. Usar os dias encerrados nas medições de batidas e mês completo na avaliação cadastral dos ciclos. `x_1`, `app/ponto/janelas.py:22-34`.

**Contagens históricas disponíveis** — 600 colaboradores. A: 14 completos/3.434 min e 15 incompletos/1.193 min parciais. B: 143 pela célula, 59 pelas batidas, 53 por ambos, respectivamente 13 e 168 indeterminados. C anterior: 314/408 tipos, 170 tipos com ativos/526 colaboradores. Banco: 176/600 com saldo diferente de zero. `app/docs/RELATO.md:1203`.

Identidades, dia a dia, critério mensal literal do dossiê e novas contagens C1/C2 [nao verificado]. Nenhum arquivo criado ou alterado.

## 21/12 07:45 · sessao 45433ce08046 · - · - · origem=Ronald (tmux)

**A — item (5).** Confere a liberação das dependências de arquivo. A COMPETENCIA-PAGA-UM-JUIZ encerrou às 02:12 **sem pouso**, com m11 `799a61f00` guardada fora da main. O grupo (d) foi liberado expressamente. Dependências funcionais do juiz continuam pendentes. `app/docs/RELATO.md:1202`, `app/docs/BACKLOG.md:2552`. Histórico Git [nao verificado], pois a cópia não contém repositório Git.

**D — textos para o PROXIMO**

| Obra | Passo ou trava |
|---|---|
| BECO-FATIA-3-EXPORT-FORA | Completar medidas 11/12 e verificar entrega dos TXT. Serializar o construtor com grupo (d), ambos em `folha/export.py`. DINHEIRO 1 e lista antes. `RELATO.md:1858,1869,1921`, `BACKLOG.md:1550`, `.claude/skills/raias-e-pouso/SKILL.md:36-39`. |
| DIA-FILA-ABANDONO-COMPETENCIA | Recompor ab4 sobre main, verificar junção, inteira, opus final APROVA-DIFF e pouso. Nenhum apply. A guarda vigente cobre entrega por TXT. `RELATO.md:720,1959,2302`, `BACKLOG.md:1932`, `app/folha/export.py:668-707`. |
| FOLGA-TRABALHADA-RESOLVE | Contrato ft6 pronto. Trava DIA e ORDEM-CADASTRO-CELULA, que recebeu K1 e a ordem das travas. `RELATO.md:1572-1577,1709-1718`, `BACKLOG.md:1160,2217`. |
| FURO-APURADO-FALSE-EM-VEZ-DE-NONE | Dossiê pronto, 328 linhas/296 pessoas. Espera cl1d/grupo (c) por `fechamento.py` e grupo (b) por `dia_pago.py`. Depois, brief de sete arquivos, sem migration. `RELATO.md:685-687`, `BACKLOG.md:1855`. |
| SAIDA-NOTURNA-NO-DIA-CERTO | D1/D2 pousadas. D3 guardada em `129db3b1b`, espera K1/juiz de competência paga e ordem em ORDEM-CADASTRO-CELULA. `RELATO.md:5106,5114,7418-7420,9031`, `BACKLOG.md:3362`. |
| COMPETENCIA-PAGA-UM-JUIZ | Terminal. K1 e fila de três itens transferidos à ORDEM-CADASTRO-CELULA. `RELATO.md:1202`, `BACKLOG.md:2552`. |

Dependências adicionais registradas no BACKLOG:

- ORDEM-CADASTRO-CELULA disponível para entrada e contrato com escopo acrescido de K1 e travas B1/B2/B3/B5. Base histórica m11, fila K10/K6 C11/F1 e portão LU2-06. P4-SYNC-FERIADO espera essa obra. `BACKLOG.md:2215,2217`.
- RELAVRA-11-DOS-50 pode recompor foto/reversão após liberar os arquivos compartilhados pela DIA, com provas de TXT/hash/dinheiro. Situação atual dos 47 [nao verificado]. `BACKLOG.md:2429`.
- E4B-NOS-24 registra 14 dias abertos aplicados e sete da competência 10 paga fora jamais aplicados. O portão de apply permanece dependente da solução de competência paga. `BACKLOG.md:2430`. [nao verificado]
- CARTORIO-CALLBACK-ROBUSTO fechada em 13/12 e PAGA-COM-CHAMADO-EM-ANALISE absorvida. `BACKLOG.md:2553-2554`.

Os caminhos curtos `BACKLOG.md` e `RELATO.md` acima correspondem aos arquivos em `app/docs/`.

## 21/12 03:55 · sessao 6bfc8877e9e1 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 0 | proximo: opus final | onde: app/chamados/services/fio.py:419

## 1. As três causas do laço i9

**Curadas pela origem.**

| Causa | Veredito | Evidência |
|---|---|---|
| Escritor do par em memória | Curada | `fio.py:314-330,419` |
| `q_vivas` fora da janela | Curada | `pergunta_no_app.py:21,46-54` |
| Dependências ausentes no dublê col265 | Curada | `test_raiz_disputa_col265.py:94-97`, `e4_apoio.py:14-20` |

Os censos de escritores e a asserção dos 600 caracteres permanecem íntegros. `test_contract_escritores_estado.py:203-210`, `test_e3_porta_A_escritor_do_par.py:244-247`, `test_contract_pergunta_viva.py:158-160`.

O placar fornecido confirma a eficácia das curas.

- Controle com 399 testes verdes. `x_4_placar.txt:1` [nao verificado]
- RED com três falhas esperadas. `x_4_placar.txt:2`
- M1 com os dois selos de escrita mordendo. `x_4_placar.txt:3`
- M2 com os seis erros do col265 reproduzidos. `x_4_placar.txt:4`

## 2. Equivalência da leitura entre i9 e i10

**Preservada.** As propriedades devolvem exatamente os dois valores de `DecisaoPergunta.leitura(p)` que a i9 atribuía à instância ORM. A mesma representação segue para o fio, a consulta e a janela. `app/chamados/services/fio.py:314-330,419-424`.

Conferência dos leitores

- **GET v2:** os campos serializados recebem o par reduzido. `resposta_display` continua recorrendo à leitura da sequência carregada, inclusive ao tratamento do passivo. `app/api/views.py:1150-1152`, `app/chamados/models.py:4477-4500,5024-5055`.
- **Detalhe HTML:** continua pela carga convencional, sem ativar `_PerguntaDoApp`. `app/chamados/views.py:235-236`, `app/chamados/services/fio.py:350-353,425-426`.
- **Porta de correção:** permanece na carga convencional e no mesmo juiz de disponibilidade. `app/chamados/models.py:2700-2706,2725-2729`.
- **Janela:** recebe as mesmas instâncias usadas na consulta, com reaproveitamento do julgamento C6. `app/chamados/services/janela_colab.py:94-126`, `app/chamados/juizes.py:964-976`.
- **Demais leitores de `consulta_do_app`:** conservam o caminho convencional. `app/chamados/services/pergunta_no_app.py:82-83`.

A distinção entre texto da projeção e texto do ato continua relevante para o estoque divergente previsto pelos selos F5. A equivalência i9/i10 está preservada também nesse ponto. A ocorrência desse estoque em produção está [nao verificado]. `app/chamados/models.py:5150-5163`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:546-569`.

## 3. Preservação de B1, B2 e B3

| Cura | Veredito | Testemunha |
|---|---|---|
| B1 — reabertura antes da consulta | Preservada | `app/chamados/services/fio.py:355-380`, `app/api/tests/test_rotulo_da_espera_no_app.py:428-458` |
| B2 — resposta entre consulta e prefetch | Preservada | `app/chamados/services/fio.py:305-330,419`, `app/api/tests/test_rotulo_da_espera_no_app.py:477-495` |
| B2 — correção entre consulta e prefetch | Preservada | `app/api/tests/test_rotulo_da_espera_no_app.py:497-520` |
| B3 — carga e julgamento únicos por PK | Preservada | `app/chamados/services/pergunta_no_app.py:86-89`, `app/api/tests/test_rotulo_da_espera_no_app.py:522-561` |

As entregas da main viva também estão presentes na cópia.

- **mi7a2c:** exigência de motivo e registro da confirmação antes do plantio. `app/chamados/services/validacao.py:795-842`.
- **O50 c20:** complemento da pauta viva e exigência do fato apurável do dia posterior. `app/chamados/services/fabrica_da_celula.py:416-445`.
- **rd5:** preservação do desconhecimento na gaveta. `app/folha/retrato_folha.py:1155-1162`, `app/folha/tests/test_dono_cadastral_do_dia.py:519-543`.

## 4. Delta inteiro e regressões

Nenhuma regressão bloqueante identificada nos caminhos conferidos. Os leitores convencionais conservam a carga anterior, inclusive o teto de consultas e a identidade compartilhada por chamado e disputa. `app/api/tests/test_rotulo_da_espera_no_app.py:380-395`.

A volta fornecida registra **21.168 testes, zero vermelhos e Ruff zero**, no hash solicitado. `x_5_volta.txt:1`. [nao verificado]

A conferência independente da ancestralidade Git e o laudo x_8 estão [nao verificado].

**DECIDIDO PELO PRINCIPIO:** liberado para o opus final, pelo rito aplicável à concorrência. `CLAUDE.md:162-174`.

## 21/12 03:32 · sessao b20703001994 · O38 · verificador · origem=Code

RESUMO: limpo | bloqueia 0 | fila 1 | proximo: pouso e encerramento da O38 | onde: app/chamados/services/validacao.py:948

1. **Vínculo correto para a fatia.** `batidas_plantadas` é a relação reversa de `Batida.pergunta_origem`, gravada pelo materializador. O vínculo também abrange batidas reutilizadas, portanto sua existência indica associação à pergunta. O ramo `escolha` resolve sem plantar batida por desenho. Não encontrei escolha que plante sem gravar o vínculo. (`app/ponto/models.py:45-49`, `app/chamados/services/materializacao.py:1740-1749`, `:1865-1884`)

   **Fila 1, fora do escopo.** O ramo `data_hora` pode reutilizar uma entrada existente e alcançar a mensagem genérica de ponto gravado. O juiz aceita a batida existente no slot. (`app/ponto/registro_batida.py:192-194`, `app/chamados/services/materializacao.py:1809-1862`, `app/chamados/juizes.py:883-886`, `app/chamados/services/validacao.py:951-952`)

2. **Ordem correta.** As recusas, devoluções, aceite de folga, reúsos e retorno do par do intervalo precedem o novo ramo. (`app/chamados/services/validacao.py:746-813`, `:835-837`, `:890-950`)

3. **Leitores conferidos.** Ações repassa a mensagem e acrescenta o aviso das irmãs quando necessário. Declaração repassa `ok`, `estado` e `msg`. Veredito repassa `ok` e prioriza os erros. Nenhum dos três decide pelo texto “ponto gravado”. (`app/chamados/services/acoes_disputa.py:67-81`, `app/chamados/services/declaracao_texto.py:749`, `app/ponto/services/veredito_celula.py:310-316`)

**Prova:** o teste novo exercita a porta real, exige materialização, ausência de batida e mensagem correta. Controle verde, RED e M1 mordem exclusivamente o teste novo. A volta fornecida registra 21.157 testes, zero vermelhos e Ruff verde. (`app/chamados/tests/test_validar_diz_o_seu.py:107-123`, `x_4_placar.txt:1-3`, `x_5_volta.txt:1`)

**Veredito:** aprovado pelo PRINCÍPIO. O saldo identificado segue para a fila, conforme `CLAUDE.md:162-170`. Identidade Git da cópia e reprodução independente dos testes [nao verificado]. [nao verificado]

## 21/12 03:12 · sessao 8164e1c6b94f · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 0 | proximo: Code corrigir a carga de vínculos do juiz do dia | onde: app/ponto/services/fechamento.py:307

**1. MOTOR — confere.**

- A cl1c restaura os argumentos da base para a ata do motor, incluindo teto, células, batidas e janela `ini..fim`. Papéis e recusas seguem juntos. (`app/ponto/services/fechamento.py:274-283,445-453`)
- A janela está implícita no cache, pois `ini` e `fim` pertencem à mesma chamada de `apurar_por_fatia`. As referências conservadas impedem a reutilização de `id()` por objetos coletados enquanto o cache existir. (`app/ponto/services/fechamento.py:267-283`)

**2. JUIZ DO DIA — bloqueia.**

A troca de janela e de cópias por originais é equivalente para a leitura da ata. Com cargas explícitas, a janela dispensa consultas e o papel depende dos minutos das batidas apuráveis. (`app/ponto/turnos.py:1594-1635,3015-3017`)

Porém, mudou a alimentação dos **vínculos geradores**. A leitura anterior com `escalas_ata=None` podia usar as relações carregadas nas células. A cl1c impõe `{cid: escalas}`. (`app/ponto/turnos.py:1601-1611,1905`; `app/ponto/services/fechamento.py:277-279,307-311`)

Há caminho de produção para a divergência. O espelho carrega células do pad, mas inclui nos candidatos os vínculos da competência e as geradoras das células interiores. Uma geradora válida da véspera pode faltar nessa lista, causando recusa por desalinhamento da ata. (`app/ponto/services/espelho.py:1107-1116,1224-1226`; `app/ponto/juiz_batida.py:217-222,250-262`)

Se duas atas reivindicam o mesmo minuto, retirar a ata da véspera pode inverter o papel vencedor e a recusa. (`app/ponto/turnos.py:1793-1802`) Ocorrência concreta em produção [nao verificado].

Bloqueia pela regressão de alimentação e pela dúvida no caminho do dinheiro. (`CLAUDE.md:162-168`)

**3. DINHEIRO**

| Perfil | Veredito |
|---|---|
| Partido | Teto zero restaurado. RED protege os dois períodos (`app/ponto/motor_calculo_v2.py:3172`; `app/ponto/tests/test_premarcacao_sem_marcos.py:234-271`). |
| Plantão | Teto de 8 h restaurado (`app/ponto/motor_calculo_v2.py:3806`; `app/ponto/services/fechamento.py:451-452`). |
| 12x36 | Teto de 3 h preservado. RED exige apropriação única dos 468 minutos (`app/ponto/motor_calculo_v2.py:826`; `app/ponto/tests/test_composicao_de_fatias_e_total.py:367-374`). |

Igualdade monetária de crédito e fechamento por perfil [nao verificado]. A seleção das batidas alimenta diretamente os períodos usados nessas contas. (`app/ponto/services/fechamento.py:440-461,1292-1313`)

**4. CATRACAS — conferem.**

- J 30 → 29, sendo 15 fora do motor e 14 no motor. (`app/ponto/tests/test_contract_no_batida_date.py:173-344`)
- Catraca secundária 47, com B1 de `apurar_por_fatia` reduzido de 2 para 1. (`app/core/tests/test_medida_turno_do_par.py:131-132,236,294`)
- Volta fornecida verde, 21.140 testes, Ruff zero e zero fora da catraca. M5 equivalente conforme nota fornecida. (`x_5_volta.txt:1`; `x_7_nota_M5.txt:1`) [nao verificado]

**Decisão:** um bloqueio na alimentação da ata do juiz do dia. Nenhum achado novo para a fila. (`app/ponto/services/fechamento.py:307`; `CLAUDE.md:162-168`)

## 21/12 03:11 · sessao 261b985316ac · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutante e suite | onde: app/chamados/services/validacao.py:948

### Decisões

- **D1.** A escolha sem batida materializada recebe a mensagem “Pergunta validada. Nenhuma marcação foi criada com esta escolha.” A frase anterior permanece para batida criada. `app/chamados/services/validacao.py:948-952`
- **D2.** Uma frase e um teste. A asserção existente sobre ponto gravado permanece válida por inspeção. O teste da O199 exige a mensagem de FOLGA no aceite. `app/chamados/tests/test_validar_diz_o_seu.py:87,107-123` e `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:287-299`
- **D3.** Zero juízes novos. A mensagem consulta o vínculo `batidas_plantadas` já persistido pelo escritor. `app/ponto/models.py:45-49` e `app/chamados/services/materializacao.py:1745-1749`

### RED-CERTO

O teste novo chama `validar_pergunta`, exige sucesso, materialização sem batida e ausência de “ponto gravado” na mensagem. `app/chamados/tests/test_validar_diz_o_seu.py:107-123`

Comando exato, a partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test chamados.tests.test_validar_diz_o_seu.ValidarDizOSeu.test_05_RED_escolha_sem_batida_nao_diz_ponto_gravado --settings=config.settings.ci --noinput
```

**Mutante:** remove o retorno específico da escolha, fazendo a execução alcançar novamente a mensagem “ponto gravado no espelho”. A asserção da linha 122 deve falhar [nao verificado].

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -948,3 +948,0 @@
-    if perg.tipo_resposta == 'escolha' and not perg.batidas_plantadas.exists():
-        return {'ok': True, 'estado': 'validada',
-                'msg': 'Pergunta validada. Nenhuma marcação foi criada com esta escolha.', 'erros': [], 'irmas': irmas}
```

### Conferência

- `python3 -m py_compile` passou nos dois arquivos alterados. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Mutante conferido com `git apply --check --recount --unidiff-zero`.
- Árvore entregue com apenas os dois arquivos autorizados modificados e sem bytecode gerado.
- RED, GREEN e execução do mutante [nao verificado]. Certificação reservada ao Code e ao opus verificador.

**LEI-AKITA:** origem=app/chamados/services/validacao.py:948, testemunha=app/ponto/models.py:45, RED=app/chamados/tests/test_validar_diz_o_seu.py:107, quem-mais-le=app/chamados/services/acoes_disputa.py:77-81, app/chamados/services/declaracao_texto.py:749, app/ponto/services/veredito_celula.py:315, juizes novos=0, padrao=Single Source of Truth.

## 21/12 02:56 · sessao 8ffab41bfab6 · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar recorte, mutantes e volta | onde: app/chamados/services/fio.py:419

Construção concluída sobre `ac613c244f794668fe14897c7551c0dfd2b86fa2`. Compilação bem-sucedida. Resultado dos testes e morte dos mutantes [nao verificado].

## Decisões

- **D1 — Escritor do par.** `_PerguntaDoApp` expõe os dois atributos por propriedades de leitura. A carga compartilha essa representação entre o fio, a janela e a consulta, utilizando `DecisaoPergunta.leitura` sobre a instância original. Zero atribuições ao par na carga, conforme inspeção AST. `app/chamados/services/fio.py:314-330,419-424`.

- **D2 — Endpoint.** Import de `partial` movido para o módulo. `q_vivas` começa na posição 587, satisfazendo a janela de 600 caracteres do selo. `app/chamados/services/pergunta_no_app.py:21,54`, `app/chamados/tests/test_contract_pergunta_viva.py:159`.

- **D3 — Col265.** Os dois auxiliares passaram a integrar o ambiente compartilhado do dublê mediante o carregador existente. `app/chamados/tests/test_raiz_disputa_col265.py:95-97`, `app/chamados/tests/e4_apoio.py:14-20`. O código confirma a ausência anterior dos nomes. O traceback fornecido termina antes da exceção final, cuja confirmação permanece [nao verificado].

- **D4 — Preservação.** As curas B1, B2 e B3 e suas asserções foram preservadas em `app/api/tests/test_rotulo_da_espera_no_app.py:428,477,497,522`. O comportamento em execução permanece [nao verificado].

## Prova

`python3 -m py_compile` concluído com código 0. Cache temporário removido. `git diff --check` limpo.

O diff contém três arquivos:

- `app/chamados/services/fio.py:314`
- `app/chamados/services/pergunta_no_app.py:21`
- `app/chamados/tests/test_raiz_disputa_col265.py:95`

Comando do recorte para o Code, a partir da raiz da cópia:

```bash
bash bin/suite.sh --dir "$PWD" --only "chamados.tests.test_raiz_disputa_col265 folha.tests.test_retrato_porta_pelo_motivo chamados.tests.test_contract_pergunta_viva core.tests.test_contract_escritores_estado chamados.tests.test_e3_porta_A_escritor_do_par api.tests.test_rotulo_da_espera_no_app"
```

Os nove vermelhos da i9 constituem os REDs desta volta. As asserções existentes foram preservadas.

## Mutantes

Ambos conferidos com `git apply --check --recount --unidiff-zero`. Execução dos testes sobre os mutantes [nao verificado]. [nao verificado]

### D1 — Restaurar a escrita em memória

Deve reativar P13 e SETE. `app/core/tests/test_contract_escritores_estado.py:203-210`, `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:244-247`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -419 +419,4 @@
-            p = _PerguntaDoApp(p, DecisaoPergunta.leitura(p))
+            leitura = DecisaoPergunta.leitura(p)
+            p.resposta_colab = leitura.resposta_colab
+            p.respondida_em = leitura.respondida_em
+            p = _PerguntaDoApp(p, leitura)
```

### D3 — Retirar o auxiliar do dublê

Deve reproduzir a falha de resolução de `_abertas_por_container`, chamado em `app/chamados/services/fio.py:154`, nos ensaios col265.

```diff
diff --git a/app/chamados/tests/test_raiz_disputa_col265.py b/app/chamados/tests/test_raiz_disputa_col265.py
--- a/app/chamados/tests/test_raiz_disputa_col265.py
+++ b/app/chamados/tests/test_raiz_disputa_col265.py
@@ -95 +95 @@
-                for nome in ('_abertas_por_container', '_disputas_e_abertas_por_container',
+                for nome in ('_disputas_e_abertas_por_container',
```

LEI-AKITA: origem=app/chamados/services/fio.py:419, testemunha=chamados.juizes.pergunta_viva, RED=volta_i9 e app/api/tests/test_rotulo_da_espera_no_app.py, quem-mais-le=censo do brief, juizes novos=0, padrao=Single Source of Truth.

## 21/12 02:49 · sessao 7ba7144b2bd0 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: a | da_i9 9 | da_base 0 | onde: app/chamados/services/fio.py:154

**Os nove vermelhos são atribuíveis à i9.** Há três causas localizadas, e uma reaplicação literal da i9 sobre a main viva conservaria essas causas. `app/chamados/services/fio.py:154,277,404-405`, `app/chamados/services/pergunta_no_app.py:45-54`.

## 1. Classificação dos vermelhos

| Teste e casos | Quantidade | Origem | Teste na main `c63a2ec85` |
|---|---:|---|---|
| `test_RED_col265_passivo_com_ancora_publica_decisao` — ambos os subtestes | 2 | i9 | Existe. Causa ausente. `app/chamados/tests/test_raiz_disputa_col265.py:155` |
| `test_RED_col265_passivo_e_misto_preservam_os_dias_sem_leitura` | 1 | i9 | Existe. Causa ausente. `app/folha/tests/test_retrato_porta_pelo_motivo.py:422-430` |
| `test_RED_col265_validar_exige_a_pergunta_do_modal_viva_e_sem_ato_no_instante` | 1 | i9 | Existe. Causa ausente. `app/chamados/tests/test_raiz_disputa_col265.py:174-175` |
| `test_controle_col265_sem_ancora_conserva_desconhecimento` — resposta branca e outro ato | 2 | i9 | Existe. Causa ausente. `app/chamados/tests/test_raiz_disputa_col265.py:160-165` |
| `test_endpoint_do_app_filtra_por_q_vivas` | 1 | i9 | Existe. A asserção em questão passa por inspeção. `app/chamados/tests/test_contract_pergunta_viva.py:142-160` |
| `test_nenhum_escritor_fora_do_censo` | 1 | i9 | Existe. Causa ausente. `app/core/tests/test_contract_escritores_estado.py:203-210` |
| `test_o_par_so_se_escreve_nos_sete` | 1 | i9 | Existe. Causa ausente. `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:244-247` |

Conferidos os mesmos testes por `git show c63a2ec85:<arquivo>`. O resultado de uma execução integral na main está [nao verificado].

### Col265 — seis erros

O dublê carrega exatamente três funções do fio em seu ambiente. A i9 extraiu duas dependências adicionais, `_abertas_por_container` e `_universo_das_disputas_do_fio`, que ficaram ausentes desse ambiente. `app/chamados/tests/test_raiz_disputa_col265.py:94-96`, `app/chamados/tests/e4_apoio.py:14-20`, `app/chamados/services/fio.py:154,277`.

Na base e na main viva, os respectivos corpos estavam contidos nas funções carregadas pelo dublê. A análise indica erro de resolução de nome no ensaio. A exceção final do traceback está [nao verificado]. `7ee6c8afc:app/chamados/services/fio.py:137-158,268-284`, `c63a2ec85:app/chamados/services/fio.py:137-158,260-276`.

### Endpoint — um vermelho

O teste procura literalmente `q_vivas` nos primeiros 600 caracteres da função. A posição inicial da palavra, contada a partir de `def`, é: [nao verificado]

| Versão | Posição | Asserção | Referência |
|---|---:|---|---|
| Main viva | 551 | Passa | `c63a2ec85:app/chamados/services/pergunta_no_app.py:45-54` |
| Base i8 | 576 | Passa | `7ee6c8afc:app/chamados/services/pergunta_no_app.py:45-53` |
| i9 | 621 | Falha | `app/chamados/services/pergunta_no_app.py:45-54` |

A inclusão de `hoje=None` e do import de `partial` pela i9 deslocou o filtro para fora da janela textual. O controle vermelho de x_2 é compatível com essa regressão. `app/chamados/tests/test_contract_pergunta_viva.py:158-160`, `app/chamados/services/pergunta_no_app.py:45-54`.

## 2. Selos de escritores — dois vermelhos

A i9 introduziu um novo sítio de atribuição ao par, dentro de `carga_dos_cartoes_do_fio`. `app/chamados/services/fio.py:401-405`.

- **P13:** a atribuição a `respondida_em` casa diretamente com a expressão regular do censo. `app/core/tests/test_contract_escritores_estado.py:165-183`.
- **SETE:** ambas as atribuições são detectadas pela varredura AST, e o sítio está ausente das permissões de escrita e memória. `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:50-63,132-139,213-233`.

A main viva liga a carga diretamente ao agrupamento das perguntas, sem essas duas atribuições. O censo da base permanece coerente quanto a esse sítio. `c63a2ec85:app/chamados/services/fio.py:330-349`.

Se forem mantidas as atribuições em memória, será necessário declarar e justificar o sítio nos dois selos. A persistência indevida do par está [nao verificado]. `app/core/tests/test_contract_escritores_estado.py:203-210`, `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:224-233`.

## 3. Decisão pelo LAÇO

**DECIDIDO PELA LEI CLAUDE.md 7b, PARADA 3(c): CONTINUAR | contestavel.** `CLAUDE.md:212-219`.

Refazer a junção sobre `c63a2ec85`, com cura localizada das três causas identificadas, e repetir o recorte e a volta. A intervenção preserva os REDs de B1, B2 e B3 exigidos pelo laço_i8. `app/api/tests/test_rotulo_da_espera_no_app.py:428,477,497,522`.

- **Reduzir:** deixaria pendentes as obrigações do laço_i8. `CLAUDE.md:163-167`.
- **Redesenhar:** as causas identificadas admitem correções localizadas, de acordo com MENOS-E-MAIS. `CLAUDE.md:175-179`.
- **Pouso:** condicionado à suite verde. `CLAUDE.md:171-174`. [nao verificado]

Custo executado da cura e resultado da nova volta [nao verificado].

## 21/12 02:44 · sessao 8912337be139 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code executar Ruff, quatro módulos e RED-CERTO | onde: app/ponto/services/fechamento.py:451

## Entrega cl1b

- Papéis e recusas são reaproveitados quando coincidem o teto, as células e as batidas, consideradas sua identidade e ordem. Cada motor conserva seu `AUT_INTRA_MAX_S` e a janela `ini..fim`. (`app/ponto/services/fechamento.py:269-283,447-453`)
- O juiz do dia conserva a carga selecionada pelo pad. A consulta à ata recebe células e batidas explícitas, tornando desnecessária a busca por janela. (`app/ponto/services/fechamento.py:299-312`, `app/ponto/turnos.py:1594-1621`)
- B023 corrigido pela vinculação de `recebidas` como argumento padrão. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:351`)

## RED novo — D10

`test_RED_fechamento_conserva_o_papel_da_ata_do_motor_partido`, escrito antes da cura.

Batidas `08:00 E`, `12:00 S`, `13:00 E`, `17:00 S`, com apenas as bordas externas acesas. O teto zero do partido exige mapa de papéis vazio e dois períodos independentes. O teto de 3 h publicaria `E, X, X, S`, derrubando a asserção do papel recebido pelo motor. (`app/ponto/motor_calculo_v2.py:3172`, `app/ponto/turnos.py:1774-1802`, `app/ponto/tests/test_premarcacao_sem_marcos.py:234-271`)

O RED original continua discriminante. Na base anterior à cl1, o filtro civil excluiria as PKs 201 e 202 da fatia A. O teste exige ambas e a apropriação única de 468 minutos. (`86c488ede:app/ponto/services/fechamento.py:394-396`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:367-374`)

Execução comportamental dos REDs [nao verificado].

## Catracas medidas

| Medida | Antes da cl1 | HEAD e4ca | Cópia curada |
|---|---:|---:|---:|
| Dívida J | 30 | 29 | 29 |
| J fora do motor | 16 | 15 | 15 |
| J no motor | 14 | 14 | 14 |
| B1 de `apurar_por_fatia` | 2 | 1 | 1 |
| Catraca secundária | 47 | 47 | 47 |

Censo AST executado sobre a cópia final, sem sítios novos ou obsoletos. Os registros conferem. (`app/ponto/tests/test_contract_no_batida_date.py:338,409,430-436`, `app/core/medida_turno_do_par.py:335,425-438`, `app/core/tests/test_medida_turno_do_par.py:131,236,294`)

A célula turno/marcos segue vermelha com 29 sítios J. (`app/ponto/tests/test_contract_no_batida_date.py:599-605`)

## Provas

- `python3 -m py_compile` passou nos três arquivos alterados. Cache temporário removido. `git diff --check` passou. [nao verificado]
- Ruff tentou executar e encontrou o executável ausente. Resultado [nao verificado].
- Os quatro módulos solicitados foram chamados por `unittest` e falharam na importação de `django.conf` ou `django.test`. Resultado [nao verificado].
- O selo existente continua exigindo `[24/10, 25/10]`, zero chamadas a `_escalas_da_ata` e 420 minutos. Execução [nao verificado]. (`app/ponto/tests/test_premarcacao_sem_marcos.py:209-232`)

## Mutantes

Os seis diffs passaram individualmente em `git apply --check --recount` sobre a cópia curada. Morte comportamental [nao verificado].

### M1 — seleção pelo dia civil

Deve derrubar a asserção das PKs da fatia A. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -439,8 +439,7 @@
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
                              if fatia_ini_busca <= dia <= fatia_fim_busca
-                             and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
-                                  or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
+                             and (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)]
             ata_do_ato = nullcontext()
             if isinstance(motor, MotorBase):
                 celulas_da_ata = {dia: celula for (cid, dia), celula in
```

### M2 — dia julgado no recorte físico

Deve excluir indevidamente as PKs 101 e 102. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:339-367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -438,7 +438,7 @@
             # Na sobreposição, a fatia recebe as jornadas do vínculo e o contexto
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
-                             if fatia_ini_busca <= dia <= fatia_fim_busca
+                             if fatia_ini_busca <= dias_julgados[chaves[id(b)]] <= fatia_fim_busca
                              and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
                                   or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
             ata_do_ato = nullcontext()
```

### M3 — apropriação duplicada

Amplia a janela de apropriação ao pad esquerdo. Deve derrubar a asserção do período único. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -456,7 +456,7 @@
                 _leitura_do_corte_da_virada(motor, turnos_na_virada) if turnos_na_virada else nullcontext(),
             ):
                 r_fatia = motor.calcular_mes(
-                    batidas_fatia, fatia_ini, fatia_fim,
+                    batidas_fatia, fatia_ini_busca, fatia_fim,
                     tipo_escala=tipo_escala,
                     escala_colaborador=esc,
                     colaborador_id=colab.id,
```

### M4 — julgamento duplicado

Restaura a chamada direta à autoridade na fatia. Deve produzir quatro julgamentos no selo que exige dois. (`app/ponto/tests/test_premarcacao_sem_marcos.py:229`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -448,8 +448,10 @@
                 if celulas_da_ata:
                     # Julga as reivindicacoes com as batidas do lote. O corte por vigencia pode
                     # deixar uma das atas fora da fatia, mas a batida continua pertencendo a ela.
-                    papeis = ler_papeis_da_ata(celulas_da_ata, [b for b, _ in batidas_com_dia],
-                                              motor.AUT_INTRA_MAX_S, colab.id)
+                    papeis = papel_por_minuto_da_ata(
+                        colab, ini, fim, celulas=celulas_da_ata, batidas=[b for b, _ in batidas_com_dia],
+                        intra_max_s=motor.AUT_INTRA_MAX_S, escalas={colab.id: escalas},
+                    )
                     ata_do_ato = atas_no_ato(colab.id, papeis, celulas_da_ata)
             with (
                 ata_do_ato,
```

### M5 — B023

Retira a vinculação da variável de laço e reproduz o achado de x_4. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:351-352`)

```diff
diff --git a/app/ponto/tests/test_composicao_de_fatias_e_total.py b/app/ponto/tests/test_composicao_de_fatias_e_total.py
--- a/app/ponto/tests/test_composicao_de_fatias_e_total.py
+++ b/app/ponto/tests/test_composicao_de_fatias_e_total.py
@@ -348,7 +348,7 @@
                 recebidas = {}

                 class MotorQueGuarda(Motor12x36):
-                    def calcular_mes(self, batidas, ini, fim, *, recebidas=recebidas, **kw):
+                    def calcular_mes(self, batidas, ini, fim, **kw):
                         recebidas[kw['escala_colaborador'].pk] = list(batidas)
                         return super().calcular_mes(batidas, ini, fim, **kw)

```

### M_teto — substituir o teto do motor

Deve derrubar a asserção do mapa vazio no RED novo. (`app/ponto/tests/test_premarcacao_sem_marcos.py:261`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -449,7 +449,7 @@
                     # Julga as reivindicacoes com as batidas do lote. O corte por vigencia pode
                     # deixar uma das atas fora da fatia, mas a batida continua pertencendo a ela.
                     papeis = ler_papeis_da_ata(celulas_da_ata, [b for b, _ in batidas_com_dia],
-                                              motor.AUT_INTRA_MAX_S, colab.id)
+                                              TETO_PAUSA_SEGUNDOS, colab.id)
                     ata_do_ato = atas_no_ato(colab.id, papeis, celulas_da_ata)
             with (
                 ata_do_ato,
```

LEI-AKITA: origem=app/ponto/services/fechamento.py:440, testemunha=app/ponto/turnos.py:3105, RED=test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera, quem-mais-le=app/ponto/services/fechamento.py:465,1036,1494,2252 e app/ponto/services/espelho.py:1224, juizes novos=0, padrao=juiz unico.

Certificação RED-CERTO, suíte e commit ficam com a sessão. [nao verificado]

## 21/12 02:32 · sessao 5cd7d69ce307 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code executar Ruff e os quatro modulos | onde: app/ponto/services/fechamento.py:291

## Entrega cl1b

- Papéis e recusas da ata são julgados uma vez por lote. O juiz do dia por PK e os motores das fatias consomem essa resposta pelo contexto existente `atas_no_ato`. (`app/ponto/services/fechamento.py:291-299,431-432`)
- B023 corrigido mediante argumento padrão que vincula `recebidas`. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:351`)
- Recorte físico, seleção pelo dia julgado e composição preservados. (`app/ponto/services/fechamento.py:427-430,443-463`)

A resposta compartilhada utiliza o teto de pausa da autoridade do dia. Os motores partido e plantão possuem tetos próprios de pareamento. O efeito dessa composição nesses perfis permanece [nao verificado]. (`app/ponto/turnos.py:389`, `app/ponto/motor_calculo_v2.py:552,3172,3806`)

## Catracas medidas

| Medida | BASE | HEAD cl1 | cl1b |
|---|---:|---:|---:|
| Dívida J | 30 | 29 | 29 |
| J fora do motor | 16 | 15 | 15 |
| J no motor | 14 | 14 | 14 |
| B1 de `apurar_por_fatia` | 2 | 1 | 1 |
| Catraca secundária | 47 | 47 | 47 |

Instrumentos AST executados. Registros, identidades e contagens conferem. A célula turno/marcos segue vermelha com 29 sítios J. (`app/core/medida_turno_do_par.py:335,425-438`, `app/ponto/tests/test_contract_no_batida_date.py:338,409,599-605`)

## RED deduzido

Na BASE, as PKs 201 e 202 seriam excluídas da fatia A pelo filtro civil. O RED exige ambas as marcas e exatamente um período de 468 minutos atribuído a D. (`app/ponto/services/fechamento.py:394-396` da BASE, `app/ponto/tests/test_composicao_de_fatias_e_total.py:339-374`)

Para a regressão cl1b, o selo existente exige os dias julgados `[24/10, 25/10]`, nenhuma chamada a `_escalas_da_ata` e 420 minutos realizados. (`app/ponto/tests/test_premarcacao_sem_marcos.py:209-232`)

## Provas

- `python3 -m py_compile` passou nos dois arquivos alterados. Cache temporário removido. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Censo AST completo sem sítios novos ou obsoletos.
- Ruff tentou executar e encontrou o executável ausente. Resultado [nao verificado].
- Os quatro módulos pedidos foram chamados por `unittest`. A importação falhou por ausência de Django. Resultado [nao verificado].

## Mutantes

Os cinco diffs abaixo passaram em `git apply --check --recount`. Morte comportamental [nao verificado].

### M1 — restaurar a seleção civil

A asserção das PKs da fatia A deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -426,8 +426,7 @@
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
                              if fatia_ini_busca <= dia <= fatia_fim_busca
-                             and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
-                                  or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
+                             and (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)]
             ata_do_ato = (atas_no_ato(colab.pk, papeis_da_ata, celulas_do_colab)
                           if isinstance(motor, MotorBase) and papeis_da_ata is not None else nullcontext())
             with (
```

### M2 — usar o dia julgado no pad físico

As PKs 101 e 102 devem desaparecer indevidamente da carga. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:339-367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -425,7 +425,7 @@
             # Na sobreposição, a fatia recebe as jornadas do vínculo e o contexto
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
-                             if fatia_ini_busca <= dia <= fatia_fim_busca
+                             if fatia_ini_busca <= dias_julgados[chaves[id(b)]] <= fatia_fim_busca
                              and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
                                   or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
             ata_do_ato = (atas_no_ato(colab.pk, papeis_da_ata, celulas_do_colab)
```

### M3 — apropriar o par na fatia vizinha

Amplia a janela de apropriação. Deve derrubar a asserção do período único. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -435,7 +435,7 @@
                 _leitura_do_corte_da_virada(motor, turnos_na_virada) if turnos_na_virada else nullcontext(),
             ):
                 r_fatia = motor.calcular_mes(
-                    batidas_fatia, fatia_ini, fatia_fim,
+                    batidas_fatia, fatia_ini_busca, fatia_fim,
                     tipo_escala=tipo_escala,
                     escala_colaborador=esc,
                     colaborador_id=colab.id,
```

### M4 — restaurar o julgamento duplicado

Fornecer novamente `escalas_ata` faz o juiz ultrapassar a leitura do contexto e repetir o julgamento da ata. Deve derrubar a asserção dos dois dias julgados. (`app/ponto/turnos.py:1586-1590,1645,1905`, `app/ponto/tests/test_premarcacao_sem_marcos.py:229`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -294,7 +294,7 @@
         )
         with atas_no_ato(colab.pk, papeis_da_ata, celulas_do_colab):
             turnos = _turnos_do_colab_puro(colab, inicio_turnos, fim_turnos, marcas_ordenadas,
-                                           celulas_do_colab, escalas, None,
+                                           celulas_do_colab, escalas, {colab.pk: escalas},
                                            marcas_ordenadas[-1].timestamp, lambda: dna or None)
         dias_julgados = _dia_das_batidas_puro(turnos, dias_por_pk)
     donos_dos_turnos = {}
```

### M5 — restaurar B023

Retira a vinculação da variável de laço, reproduzindo o achado de x_4. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:351-352`)

```diff
diff --git a/app/ponto/tests/test_composicao_de_fatias_e_total.py b/app/ponto/tests/test_composicao_de_fatias_e_total.py
--- a/app/ponto/tests/test_composicao_de_fatias_e_total.py
+++ b/app/ponto/tests/test_composicao_de_fatias_e_total.py
@@ -348,7 +348,7 @@
                 recebidas = {}

                 class MotorQueGuarda(Motor12x36):
-                    def calcular_mes(self, batidas, ini, fim, *, recebidas=recebidas, **kw):
+                    def calcular_mes(self, batidas, ini, fim, **kw):
                         recebidas[kw['escala_colaborador'].pk] = list(batidas)
                         return super().calcular_mes(batidas, ini, fim, **kw)

```

LEI-AKITA: origem=app/ponto/services/fechamento.py:291, testemunha=app/ponto/turnos.py:1586,3105, RED=test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera, quem-mais-le=app/ponto/services/fechamento.py:443-463,1015,1473,1537, juizes novos=0, padrao=juiz unico.

Certificação RED-CERTO e commit ficam com a sessão. [nao verificado]

_6065 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
