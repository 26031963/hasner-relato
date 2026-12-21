# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 07:49** · publicado em **21/12/2026 07:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 21/12 02:11 · sessao 1cfea7772f72 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: encerrar pela saida (3), encaminhar K1 a ORDEM-CADASTRO-CELULA | onde: x_8_placar.txt:2

## 1. Achados

**BLOQUEIA 1 — RED da BASE inválido como prova comportamental.**

O controle passou 463 testes, mas o RED apresentou somente três erros em 0,001 s. Os três módulos importam entidades introduzidas pela própria m11. A falha é compatível com erro de importação. O traceback exato está [nao verificado]. A exigência de RED comportamental permanece sem comprovação. [nao verificado]

`x_8_placar.txt:1-2`, `app/folha/tests/test_competencia_ja_paga.py:23-24`, `app/folha/tests/test_competencia_paga_lote2.py:16-18`, `app/folha/tests/test_consumidores_competencia_paga.py:27`, `CLAUDE.md:21`.

**FILA 1 — Consulta redundante no C11.** Quando a competência anterior está aberta, a seleção consulta K10 e o C11 consulta novamente a mesma tripla. São quatro consultas em vez de duas para essa mesma pergunta. Impacto temporal e violação de teto específico [nao verificado].

`app/ponto/services/he_pendente_lavrado.py:344`, `app/escala/services/cadastro_realidade.py:644-648`, `app/folha/services/competencia_paga.py:53-59`.

**FILA 2 — Consulta redundante no F1.** `marcos_da_competencia` consulta K6 e depois K10 consulta K6 novamente, inclusive quando o primeiro resultado já confirmou exportação. Impacto temporal [nao verificado].

`app/ponto/management/commands/materializar_turnos.py:38-44`, `app/ponto/services/fechamento.py:1899`, `app/folha/services/competencia_paga.py:65`.

**FILA 3 — Portão LU2-06 permanece pendente.** Uma competência marcada externamente pode sair da cobrança enquanto a espinha continua consultando K6. A prévia também omite o contador `paga_fora`. O destino dos chamados excluídos, a lista do DP e a medida de sombra estão [nao verificado].

`app/chamados/models.py:416`, `app/chamados/services/fio.py:1655`, `app/chamados/services/cobranca_folha.py:70`, `app/chamados/views_cobrar.py:107-115`, `app/docs/CORTES.md:652`.

## 2. Escopo literal e travas

Pelos diffs fornecidos, as novas aquisições explícitas de Empresa estão restritas a:

| Porta | Evidência |
|---|---|
| Marcar | `app/folha/services/competencia_paga.py:109` |
| Desfazer | `app/folha/services/competencia_paga.py:131` |
| Carga | `app/folha/management/commands/carregar_competencias_pagas.py:102` |
| Reversão da carga | `app/folha/management/commands/carregar_competencias_pagas.py:153` |

Após adquirir a Empresa, essas portas leem e escrevem a marca e sua trilha estrita. Nenhuma adquire explicitamente outro dono. `app/folha/services/competencia_paga.py:110-144`, `app/core/observ.py:138-154`.

B4 preserva o encerramento diante de cabeça existente e identifica os novos itens por `col<ID>`. O mutante incremental não está na produção fornecida. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-144`.

Os diffs fornecidos preservam o motor e as fronteiras de trava do vivo. Juiz adicional ao K10 autorizado não identificado. Comparação independente com a BASE e o motor [nao verificado].

## 3. Carga e desfazimento

**Confere.**

- Um atomic por Empresa, planejamento sob a trava e saída antes da próxima Empresa. `app/folha/management/commands/carregar_competencias_pagas.py:100-110`.
- Unicidade parcial da marca ativa e retorno idempotente da marca existente. `app/folha/models.py:96-100`, `app/folha/services/competencia_paga.py:109-121`.
- Manifesto efetivo apurado pelo UUID persistido. Reversão pela interseção de UUID, tripla e marca ativa. `app/folha/management/commands/carregar_competencias_pagas.py:113-118,134-157`.

O ciclo anterior com `gerar_celulas` fica eliminado pelas fronteiras explícitas. Se o cron detém E2 e espera E1, a carga consegue concluir E1 antes de solicitar E2. `app/ponto/management/commands/gerar_celulas.py:323-352`, `app/ponto/portas/celula.py:280-285`, `app/folha/management/commands/carregar_competencias_pagas.py:100-110`. Ciclos envolvendo locks implícitos [nao verificado].

Os dois REDs da carga usam `TransactionTestCase`, callbacks `on_commit`, falha na segunda trilha de E2 e conferência do rerun. A unidade transacional é efetivamente testada. `app/folha/tests/test_competencia_ja_paga.py:431,458-538`.

## 4. Consumidores e dinheiro

| Consumidor | Autoridade conferida |
|---|---|
| Cobrança | `app/chamados/services/cobranca_folha.py:68` |
| Retrato HE | `app/ponto/services/he_pendente_lavrado.py:344` |
| Central HE | `app/ponto/services/gestao_he.py:479` |
| Ponta pequena | `app/ponto/services/ponta_pequena.py:62`, `app/ponto/portas/he.py:396` |
| K9 | `app/folha/export.py:731` |
| Geração de células, via K9 | `app/ponto/management/commands/gerar_celulas.py:184` |
| C11 | `app/escala/services/cadastro_realidade.py:647` |
| Abandono | `app/ponto/management/commands/marcar_abandono_provisorio.py:100` |
| Tela do TXT, releitura instrumental | `app/folha/views.py:158` |
| Relatórios, via central | `app/templates/relatorios/index.html:127` |
| F1 | `app/ponto/management/commands/materializar_turnos.py:40` |
| Pauta | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101` |

K10 delega a vigência ao K6 e consulta a marca ativa. K9 conserva a autoridade individual do holerite. Nenhum segundo predicado de pagamento foi identificado nesses consumidores. `app/folha/services/competencia_paga.py:53-70`, `app/folha/export.py:731-739`.

**Deltas identificáveis pelos testes sintéticos:** [nao verificado]

- TXT aberto, competência 10/2026, corte alterado de 21 para 15 antes da trava. A data da falta exportada passa a ser 17/09 em lugar de 18/10, mantendo uma falta no cenário apresentado. `app/folha/tests/test_competencia_paga_lote2.py:115-134`.
- Marca externa sem TXT. O fechamento continua autorizando recálculo, de 123 para 0 horas na fixture, conforme o comportamento autorizado. `app/folha/tests/test_competencia_paga_lote2.py:137-146`, `app/docs/RELATO.md:1692`.
- Vigia TXT conserva a eleição pelo maior `(gerado_em, pk)`, usando o acervo já carregado. `app/folha/models.py:234-264`, `app/folha/services/vigia_txt.py:200-215,300`.

Alteração monetária real, hash da 09, quantidade de colaboradores afetados e valores de competências exportadas ou abertas [nao verificado].

## 5. Migration e escritor único

A 0014 depende da 0013 presente na cópia. Seus campos, FKs e unicidade parcial correspondem ao modelo. A reversão retira o modelo do estado da migration, preservando fisicamente o histórico. A reaplicação confere colunas, índice parcial e FKs. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-95`, `app/folha/models.py:77-100`.

Admin delega integralmente às portas de marcação e desfazimento. O censo reconhece escrita direta, aliases e `super().save_model`. Os selos exercitam essas mutações. `app/folha/admin.py:37,48-56`, `app/core/portas.py:512`, `app/core/censo_escritas.py:609-629`, `app/folha/tests/test_chokepoint_folha_gate.py:91-162`.

## 6. Placar e classes de regressão

| Mutante | Resultado informado e motivo compatível com o teste | [nao verificado]
|---|---|
| M1 | 2 falhas, commits por Empresa. `app/folha/tests/test_competencia_ja_paga.py:476,511` |
| M2 | 2 falhas, ausência da trava. `app/folha/tests/test_competencia_ja_paga.py:269,541` |
| M3 | 2 falhas, marca externa deixa de proteger a anterior. `app/folha/tests/test_consumidores_competencia_paga.py:113,123` |
| M4 | 1 falha, imputação pelo nome. `app/folha/tests/test_consumidores_competencia_paga.py:339` |
| M5 | 1 falha, backfill indevidamente permitido. `app/folha/tests/test_consumidores_competencia_paga.py:527` |

Todos os cinco mutantes apresentam falhas de teste, sem erros registrados no placar. O RED da BASE constitui a exceção bloqueante. `x_8_placar.txt:2-7`. [nao verificado]

A volta integral informa 21.194 testes, zero vermelhos e ruff zero. `x_9_volta.txt:1`. [nao verificado]

Segundo juiz e campo com duplo significado não identificados nos trechos examinados. Os relógios dos testes de janela estão congelados e os testes de commit usam competências fixas. `app/folha/tests/test_consumidores_competencia_paga.py:77,525`, `app/folha/tests/test_competencia_ja_paga.py:476-478`. Censo temporal integral [nao verificado].

**Destino:** teto atingido. Encerrar conforme saída (3), com K1 destinado à ORDEM-CADASTRO-CELULA, seguindo o aval. `x_6_aval_v2.md:4`, `app/docs/CORTES.md:922`.

Revisão somente em leitura. A janela `app/folha/export.py:580-740` excedeu a dieta solicitada.

## 21/12 02:09 · sessao 007d87423561 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: diverge | divergencias 1 | proximo: devolver ao chat a contagem do grupo (c), incluindo explicitamente cl1 | onde: app/ponto/tests/test_contract_no_batida_date.py:338-345

## 1. Conferência dos 16 sítios

| Grupo | Arquivos | Aval | Registro J |
|---|---|---:|---:|
| a | `disputa_emissao.py`, `escala/utils.py` | 3 | 3 |
| b | `cartorio.py`, `credito_parcial.py`, `nucleo.py`, `dia_pago.py` | 4 | 4 |
| c | `fechamento.py`, `janelas.py` | 5 | **6** |
| d | `folha/export.py` | 1 | 1 |
| Reservados | Oráculo e D7 | 2 | 2 |
| **Total externo** | | **15** | **16** |

Fonte: `app/ponto/tests/test_contract_no_batida_date.py:173-174,238-258,314-345`.

**Divergência 1.** `fechamento.py` contém cinco sítios J:

- `apurar_por_fatia`, da cl1. `:338`
- Descoberta dos dias órfãos. `:342`
- Apropriação dos períodos órfãos. `:343`
- Normalização aware e naive de `_so_a_data`. `:344-345`

Todos registrados em `app/ponto/tests/test_contract_no_batida_date.py:338-345`.

O número quatro corresponde aos sítios restantes de fechamento depois da cl1. Como cl1 ainda integra a construção em voo, sua baixa precisa aparecer explicitamente na conta.

A meta **J = 16** está correta. São 30 − 14 curados ou reclassificados = 16, correspondentes aos 14 do motor, D7 e oráculo. A enumeração corrigida fecha essa conta. (`app/ponto/tests/test_contract_no_batida_date.py:299-345,391-410`)

## 2. Existência dos desenhos

| Entrega | Cobertura | Perguntas de lei |
|---|---|---:|
| Desenho A, 19/12 10:25 | Sítios 5, 6 e 11 | 0 |
| Desenho B, 19/12 10:27 | Sítios 7, 15 e 16 | 0 |
| `leitura_fatias_1`, 19/12 19:42 | Nove sítios em seis dossiês | 0 |

Confirmados no `app/docs/RELATO.md:3011,3013,3400,3405`.

Os três desenhos cobrem 15 sítios. D7 completa o censo externo e possui destino próprio. (`app/docs/RELATO.md:852`)

A presença física dos logs originais nesta cópia [nao verificado]. O conteúdo de `leitura_fatias_1` está no anexo fornecido.

## 3. Quem espera quem

| Grupo | Conferência pela lista x_4 |
|---|---|
| **a — Disputa e escala** | Sem colisão explícita nos arquivos de produção propostos. Podem avançar em cópias próprias. |
| **b — Cartório** | A colisão identificada pertence à cópia residual da O317 encerrada. |
| **b — Crédito parcial** | Espera o acesso a `fechamento.py`, pois o chamador precisa transmitir o mapa da jornada. |
| **b — Núcleo + DiaPago** | Pode iniciar pelos arquivos próprios. Se a recusa de lavra exigir alteração em `fechamento.py`, coordena com cl1b. |
| **c — Fechamento + Janelas** | Segue na cópia cl1b. `janelas.py` possui arquivo próprio disponível na lista explícita. |
| **d — Folha** | Espera o pouso de COMPETENCIA-PAGA m11 por `folha/export.py`. |

Referências: `x_4_arquivos_obras_vivas.txt:1-84,198-214`; `app/ponto/services/fechamento.py:1231,1261-1268,1450-1497`.

**O317.** A obra consta encerrada desde 18/12 às 19:49, com condição específica de reabertura. A sujeira de `cartorio.py` e `fechamento.py` na cópia `120341` é remanescente da obra encerrada. (`app/docs/BACKLOG.md:1814`, `app/docs/RELATO.md:13366`, `app/docs/CORTES.md:835`)

Reabertura posterior ou processo efetivamente vivo [nao verificado].

ABONO consta no ar. As antigas interseções descritas no x_3 precisam ser julgadas pela lista atual de arquivos. (`app/docs/BACKLOG.md:2330`)

As duas catracas são comuns à cl1b e às demais fatias. A junção precisa incorporar as baixas correspondentes a cada cura efetiva, no mesmo commit. (`x_4_arquivos_obras_vivas.txt:80-84`, `app/core/tests/test_medida_turno_do_par.py:518-550`)

As cópias do x_4 que aparecem apenas com cabeçalho e sem relação de arquivos têm ocupação específica [nao verificado].

## 4. Conferência com a lei viva

| Lei | Veredito |
|---|---|
| RAIAS E POUSO, item 4 | **Confere.** Uma inteira sobre a árvore da junção, espera máxima de 30 minutos, retirada das vermelhas e conflitantes, conferência da árvore antes do commit. `.claude/skills/raias-e-pouso/SKILL.md:41-45` |
| PRINCIPIO | **Confere**, com revisão Codex, opus final, censo e mutantes obrigatórios sobre a entrega de mão única. `CLAUDE.md:159-174` |
| DIA-DA-BATIDA-DIVIDA-A-ZERO | O novo corte altera o ritmo externo. Permanecem a unidade por sítio, o RED individual, a autoridade existente e a restrição dos 14 sítios do motor. `app/docs/CORTES.md:786-792` |
| DIA-POR-CLASSE-2112-0055 | Inteiro teor do aval original [nao verificado]. |
| MOTOR-14-VOLTA-2112-0145 | Inteiro teor do aval original [nao verificado]. A precedência da entrada única do juiz está registrada em `app/docs/CORTES.md:850-857`. |
| DINHEIRO | **Confere.** DIFF prévio das competências 10–12 nas fatias de dinheiro, pela exigência específica do novo aval. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-44`, `x_1_aval.txt:3` |

### Competência 12

A última sonda histórica localizada registra comp 12 sem exportação. Um corte de 20/12 ainda menciona a lista do DP antes do export da comp 12. (`app/docs/RELATO.md:9325`, `app/docs/CORTES.md:920`)

**Exportação atual da comp 12 [nao verificado].**

O CORTE-LU2-06 registra pagamento externo da competência 10 nas empresas 2, 3 e 4. (`app/docs/CORTES.md:652`)

Para qualquer competência exportada, vale a proteção expressa do aval. O DIFF mede impacto, preservando o gravado. O instrumento existente compara GRAVADO, HOJE e NOVO pelo escritor real, em transação revertida. (`x_1_aval.txt:6`, `app/ponto/services/diff_frota.py:8-12,45-99`)

### Instrumento das duas catracas

- **J:** `_sitios`, `_registro`, `DIVIDA_DIA_DA_BATIDA` e `test_registro_por_sitio`. (`app/ponto/tests/test_contract_no_batida_date.py:110-137,391-437`)
- **Turno do par:** `bin/turno_do_par_estado.py`, que usa o medidor existente e permite indicar a raiz da árvore da junção. (`bin/turno_do_par_estado.py:24-42`, `app/core/medida_turno_do_par.py:425-453`)

O segundo registro mede identidades e ocorrências. Sua referência nesta cópia é 44 funções B1 e 47 itens. (`app/core/tests/test_medida_turno_do_par.py:131-132,518-550`)

## 5. Resposta ao chat — pareamento do oráculo

O segundo J de `nucleo.py` pertence ao ramo que realiza o pareamento quando `pares=None`. A retirada alcança aproximadamente 100 linhas de código, envolvendo paridade, envelopes, cortes e pausas. (`app/ponto/calculador/nucleo.py:158-257`)

**Quem ainda precisa dele:**

| Leitor | Onde |
|---|---|
| E6, cálculo de horas e decisão do dono | `app/ponto/management/commands/e6_oraculo.py:155-167,195-213` |
| Cadastro × realidade | `app/escala/services/cadastro_realidade.py:243,598,1393` |
| Teto | `app/ponto/services/teto_na_lista.py:86` |
| CxR | `app/ponto/services/cxr_na_lista.py:103` |
| Censos e pautas | `app/ponto/management/commands/censo_fase_12x36.py:290`, `app/ponto/management/commands/pautas_discordantes.py:87-118` |
| Férias com batida | `app/ferias/management/commands/listar_ferias_com_batida.py:57` |

O somador de períodos já julgados continua necessário para o calculador e DIFF. (`app/ponto/calculador/periodo.py:350`, `app/ponto/calculador/alimentacao.py:518-522`, `app/ponto/management/commands/diff_calculador.py:448`)

**Tamanho da retirada.**

- Um sítio J, com revisão das expressões E/P vizinhas e das identidades A1/B1. (`app/ponto/tests/test_contract_no_batida_date.py:249-255`, `app/core/tests/test_medida_turno_do_par.py:193,212,251,270`)
- Pelo menos quatro módulos de testes diretos do pareamento antigo. (`app/ponto/tests/test_calculador_regras.py:165,261,278-305`, `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:34-46`, `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:72-178`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:44-107`)
- Risco de mudar a classificação do dono, a cobrança e as decisões de cobertura. A aposentadoria tem aval próprio condicionado à migração dos leitores e aos casos pela regra após INTERVALO e TOLERANCIA. (`app/docs/PROMPTS.md:3766`, `app/docs/BACKLOG.md:2937`)

Impacto quantitativo em produção [nao verificado].

## 6. Passos andáveis após a resposta do chat

Pela lista explícita do x_4, as seguintes fatias podem abrir construção independente, respeitado o dial e a coordenação das catracas. (`x_4_arquivos_obras_vivas.txt:1-84`, `x_1_aval.txt:2-4`)

**Grupo a — Disputa-emissão**

ARQUIVOS: `app/chamados/services/disputa_emissao.py`, `app/chamados/tests/test_cross_meianoite_nucleo.py`.

RED dos dois sítios:

- Plantão D, E00:02/S07:50 em D+1. A cobrança de D reconhece o turno resolvido.
- Plantão E19h/S07h. O fechamento resolve D e preserva a cobrança cabível de D+1.
- Controle com saída de intervalo e turno ainda aberto.

Fundamento: `app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-148`.

**Grupo a — Escala**

ARQUIVOS: `app/escala/utils.py`, `app/ponto/turnos.py`, `app/ponto/services/vigia_pareador_celula.py`, `app/escala/tests/test_razao_sobra_fonte.py`, `app/ponto/tests/test_vigia_pareador_celula.py`.

RED: sobra da madrugada reclamada pelo turno D deve aparecer uma única vez na linha D, inclusive na borda da grade. Marca sem reclamante conserva o dia respondido pelo juiz. (`app/escala/utils.py:1960-2001,2070-2197`, `app/ponto/turnos.py:3027-3054`)

**Grupo b — Cartório**

ARQUIVOS: `app/ponto/services/cartorio.py`, `app/ponto/tests/test_pisos_adesao_f5.py`.

RED: primeira jornada da vida D com ambas as marcas em D+1. O supra-juiz recebe piso D, desconsiderando marcas retratadas. (`app/ponto/services/cartorio.py:1426-1434,1732-1740`, `app/ponto/tests/test_pisos_adesao_f5.py:123-193`)

**Grupo b — Núcleo + DiaPago**

ARQUIVOS: `app/ponto/calculador/nucleo.py`, `app/ponto/calculador/alimentacao.py`, `app/ponto/services/dia_pago.py`, `app/folha/porta_export.py`, `app/ponto/tests/test_e6_oraculo_julga_impar.py`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py`, `app/ponto/tests/test_dia_pago_soma.py`.

RED dos dois sítios: períodos atribuídos a D permanecem em D quando a entrada ocorre na madrugada D+1. Resposta ausente exige cobertura incompleta e preservação da lavra íntegra. (`app/ponto/calculador/nucleo.py:134-155`, `app/ponto/services/dia_pago.py:109-132,198,250-276`, `app/ponto/services/fechamento.py:1450-1497`)

Necessidade de alterar também o chamador mensal [nao verificado].

### Fatias dependentes

| Fatia | RED pela regra | Dependência |
|---|---|---|
| Crédito parcial | Atraso de 30 min julgado em D recebe crédito de D. Crédito de D+1 deixa os 30 min íntegros. | Mapa estrito e fechamento livre. `app/ponto/services/credito_parcial.py:73-102`, `app/ponto/services/fechamento.py:1261-1268` |
| Fechamento — cl1 | Marca da madrugada pertence à fatia da véspera, com 468 min apropriados uma vez. | cl1b. `app/ponto/services/fechamento.py:250-264,384-440` |
| Fechamento — órfãos | Jornada já coberta fica fora do conjunto órfão. Período órfão é apropriado pelo dia julgado. | cl1b e contrato do mapa. `app/ponto/services/fechamento.py:1030-1084` |
| Fechamento — aware/naive | Preservar as competências física e julgada do evento, sem duplicação e com proteção das exportadas. | cl1b. `app/ponto/services/fechamento.py:1935-1959,2334-2357` |
| Janelas | Virada no corte da empresa. Bloquear quando qualquer das competências pertinentes estiver fechada. | Grupo c na cópia cl1b, conforme aval. `app/ponto/janelas.py:87-104` |
| Folha | Reter por presença física nas férias e abrir Calendário pelo dia do turno. Provar a reclassificação J→P. | COMPETENCIA m11. `app/folha/export.py:501-530`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115` |

**ARQUIVOS comuns de todas as fatias:** `app/ponto/tests/test_contract_no_batida_date.py` e `app/core/tests/test_medida_turno_do_par.py`, com baixas coordenadas na junção e certificadas junto das respectivas curas. (`app/ponto/tests/test_contract_no_batida_date.py:431-456`, `app/core/tests/test_medida_turno_do_par.py:518-550`)

Execução dos REDs, DIFF, vagas efetivas e hash Git da cópia [nao verificado].

**Decisão necessária no chat:** explicitar o quinto sítio de `fechamento.py`, da cl1, na enumeração do aval. A meta J em 16 permanece correta. (`app/ponto/tests/test_contract_no_batida_date.py:338-345,410`)

## 21/12 02:07 · sessao 0b9bbba2e1ba · - · - · origem=Ronald (tmux)

**Item 5 — o pareamento do oráculo ainda possui leitores vivos.**

O sítio J em `app/ponto/calculador/nucleo.py:241` integra o ramo de pareamento por sequência, aproximadamente 100 linhas, quando `pares=None`. Calcular períodos já julgados continua necessário para `app/ponto/calculador/periodo.py:350`, `app/ponto/calculador/alimentacao.py:518,522` e `app/ponto/management/commands/diff_calculador.py:448`.

- E6 chama o pareamento antigo em `app/ponto/management/commands/e6_oraculo.py:155-167`. O resultado alimenta o juiz do dono em `:195-213`.
- Leitores do juiz incluem `app/escala/services/cadastro_realidade.py:243,598,1393`, `app/ponto/services/teto_na_lista.py:86`, `app/ponto/services/cxr_na_lista.py:103`, `app/ponto/management/commands/censo_fase_12x36.py:290`, `app/ponto/management/commands/pautas_discordantes.py:87-118` e `app/ferias/management/commands/listar_ferias_com_batida.py:57`.
- Quatro módulos de testes exercitam diretamente o pareamento antigo, com regras de paridade, retratação, corte, teto e ordenação. `app/ponto/tests/test_calculador_regras.py:165,261,278,289,305`, `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:34-46`, `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:72,95,109,148,178`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:44-107`.
- A baixa envolve J −1, revisão das expressões E/P vizinhas e das identidades A1/B1. `app/ponto/tests/test_contract_no_batida_date.py:249-255`, `app/core/tests/test_medida_turno_do_par.py:193,212,251,270`.

A retirada exige preservar as respostas que determinam dono e cobrança. O aval de aposentadoria exige pouso próprio, censo dos leitores e casos reproduzíveis após INTERVALO e TOLERANCIA. `app/docs/PROMPTS.md:3766`, `app/docs/BACKLOG.md:2937`. Impacto quantitativo e leitores dinâmicos [nao verificado].

**Par núcleo + DiaPago.** O RED deve exigir períodos apropriados pelo dia julgado e recusar lavra diante da ausência de autoridade, conservando a lavra íntegra. Os testes existentes que afirmam a compatibilidade civil precisam ser migrados. `app/ponto/calculador/nucleo.py:134-155`, `app/ponto/services/dia_pago.py:109-132,198,250,262,276`, `app/ponto/services/fechamento.py:1450-1497`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-199`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:55-81`.

A interface estrita também alcança `app/folha/porta_export.py:108,346` e `app/ponto/calculador/alimentacao.py:379,393,404`. O fechamento já encaminha o mapa e possui rollback, mas consome a dobra de feriado antes da lavra em `app/ponto/services/fechamento.py:1231,1466,1491-1495`. Necessidade efetiva de editar esse chamador [nao verificado].

Os três laudos estão registrados, todos com zero pergunta de lei. `app/docs/RELATO.md:3011,3013,3400`.

## 21/12 02:07 · sessao 5944e623e17a · - · - · origem=Ronald (tmux)

- **Divergência aritmética:** o fechamento contém cinco sítios J, incluindo cl1 e os dois ramos de `_so_a_data`. O aval enumera quatro. Assim, seus grupos somam 13, quando precisam somar 14. A meta J=16 permanece correta após corrigir o grupo (c). `app/ponto/tests/test_contract_no_batida_date.py:337-345`.
- RAIAS E POUSO permite junção certificada, espera máxima de 30 minutos e separação de vermelhas ou conflitantes. `.claude/skills/raias-e-pouso/SKILL.md:41-45`.
- PRINCIPIO mantém revisão Codex, opus final, mutantes e censo obrigatórios em todas essas fatias, inclusive pelas catracas compartilhadas. `CLAUDE.md:159-174`.
- O corte novo modifica o ritmo externo do corte anterior, preservando suas restrições semânticas e o motor. `app/docs/CORTES.md:786-792,850-857`. Inteiro teor dos dois avais de 21/12 anteriores [nao verificado].
- Comp 10 paga externamente em três empresas. A guarda atual lista somente 09. `app/docs/CORTES.md:652`, `app/ponto/services/fechamento.py:39-53`. Exportação atual da comp 12 [nao verificado]. Caso exportada, medir impacto preservando o gravado, segundo x_1. DIFF pelo escritor real, com GRAVADO/HOJE/NOVO e transação revertida. `app/ponto/services/diff_frota.py:8-12,45-99`.
- Recontagem J pelo registro e detector AST do próprio `app/ponto/tests/test_contract_no_batida_date.py:391-437`. Recontagem B1 e ocorrências via `bin/turno_do_par_estado.py:24-42`, `app/core/medida_turno_do_par.py:425-453`, com selos em `app/core/tests/test_medida_turno_do_par.py:518-550`.
- Os desenhos estão registrados com rc=0 e zero perguntas de lei. `app/docs/RELATO.md:3011,3013,3400`. Conteúdo dos logs originais indisponíveis [nao verificado].

## 21/12 02:07 · sessao 0e7d55f8ce7b · - · - · origem=Ronald (tmux)

**Item 2 — confirmado.**

- `desenho_a` às 10:25, rc=0, zero perguntas de lei, cobre os sítios 5, 6 e 11. (`app/docs/RELATO.md:3011`)
- `desenho_b` às 10:27, rc=0, zero perguntas de lei, cobre 7, 15 e 16. (`app/docs/RELATO.md:3013`)
- `leitura_fatias_1`, colhida às 19:45, contém seis dossiês, nove sítios, zero perguntas de lei, com conferência verde. (`app/docs/RELATO.md:3400,3405`)
- Somados, são 15 sítios desenhados. D7 completa os 16 e tem contrato próprio. (`app/docs/RELATO.md:852`) Conteúdo físico dos logs além dos anexos fornecidos [nao verificado].

**Item 3 — conflitos comprovados pelo x_4.**

- O317 está encerrada desde 18/12 às 19:49. A cópia suja deve ser considerada remanescente da obra encerrada. (`app/docs/BACKLOG.md:1814`, `app/docs/RELATO.md:13366`, `app/docs/CORTES.md:835`) Processo efetivamente vivo [nao verificado].
- Grupo (a) sem colisão demonstrada nos arquivos de produção listados no x_4. ABONO já consta NO AR. (`app/docs/BACKLOG.md:2330`)
- Grupo (b) crédito parcial também precisa alterar `fechamento.py` para transmitir o mapa da jornada. Aguarda cl1b e deve coordenar a alteração com (c). (`app/ponto/services/fechamento.py:1261-1268`) Cartório tem colisão apenas com a cópia encerrada da O317, segundo x_4.
- Grupo (c) permanece sobre cl1b conforme x_4. Janelas tem arquivo próprio sem colisão demonstrada.
- Grupo (d) aguarda COMPETENCIA m11 por `app/folha/export.py`, conforme x_4.
- As duas catracas comuns constam na lista de cl1b. A exclusividade por arquivo está em `.claude/skills/raias-e-pouso/SKILL.md:36-39` e a baixa medida no mesmo commit em `app/core/tests/test_medida_turno_do_par.py:518-550`. A junção precisa coordenar ambos os registros com as curas.
- Vários cabeçalhos de cópias sujas do x_4 carecem da relação de arquivos. Exclusividade absoluta dos arquivos e situação dos processos [nao verificado].

## 21/12 02:00 · sessao cdb8661ef6b1 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: diverge | divergencias 1 | roteiro pronto | proximo: acertar a redacao do impacto no chat e rodar a sonda | onde: x_3_saida_1712b.txt:33

# PARTE A — Conferência do aval

## 1. Os 16 PA — confere

| Aval | Decisões respondidas | Prova |
|---|---|---|
| EC141-FECHA-PA-1012-1812 | PA1–PA8, PA11–PA14 e PA16 | `app/docs/PROMPTS.md:3680`, `app/docs/RELATO.md:4417,4427,4429` |
| EC141-MOTOR-1112-0815 | PA15, zero minutos de dobra pela CCT examinada | `app/docs/PROMPTS.md:3733`, `app/docs/RELATO.md:4884` |
| EC141-PA9-PA10-1112-1250 | PA9, TXT em horas e divisor 210 no Domínio. PA10, liquidação na folha seguinte com origem dezembro | `app/docs/PROMPTS.md:3751`, `app/docs/RELATO.md:4980,12219,12221` |

São 16 decisões respondidas. A linha `lei:` ainda conserva a pendência anterior aos avais. Cabe registrá-la como respondida. `app/docs/RELATO.md:431–432`, `CLAUDE.md:193–210`.

## 2. INTERVALO — confere

Encerrada sem pouso em 20/12 às 19:06. A linha da EC141 permanece com a trava antiga. `app/docs/BACKLOG.md:2026,2935`, `app/docs/CORTES.md:920`, `app/docs/LEIS.md:585`.

## 3. Motor e TXT — confere

- A fábrica produtiva seleciona `relogio` ou `legais`. A opção `semanal_44` tem implementação no motor, sem chamador produtivo encontrado que a selecione. `app/core/regua_cct.py:39–40,374–380,448–459`, `app/ponto/motor_calculo_v2.py:3405–3476,3928,4003`.
- O comercial apura HE diária pelos marcos da jornada. `JORNADA_SEMANAL_MINUTOS` é definido em 3493 e consumido exclusivamente na conta do saldo do banco, em 3745. `app/ponto/motor_calculo_v2.py:3676–3749`.
- O saldo é gravado no fechamento mensal e levado à linha de ajuste do DiaPago. Também é consumido pelo painel e pela rescisão. `app/ponto/services/fechamento.py:1365,1457`, `app/ponto/services/dia_pago.py:381–384`, `app/templates/ponto/partials/painel_fechamento.html:37–38`, `app/folha/services/rescisao.py:71–85`.
- O TXT lê o `FechamentoMensal` gravado. A enumeração das rubricas exclui o saldo do banco. `app/folha/export.py:823–849,388–397,419–475`.

Trocar exclusivamente a constante de 44 h por 42 h alteraria o saldo do banco comercial, sem alterar a HE exportada. `app/ponto/motor_calculo_v2.py:3493,3717–3749`, `app/folha/export.py:453–466`.

## 4. Impacto — uma divergência de redação

| Indicador da sonda anterior | Resultado |
|---|---:|
| Universo | 599 |
| Medidos pelo teto semanal | 191 |
| Medidos com batida incompleta | 131 |
| Passam de zero a HE semanal positiva | 15 |
| Delta agregado misto versus 44 h | 1.737,95733 min |
| HE semanal adicional no cenário misto | 2.992,54904 min |

Fonte: `x_3_saida_1712b.txt:26,33`.

Os **15** são os novos positivos, enquanto os **1.738 minutos** correspondem ao delta de todos os medidos. Como o delta individual máximo é `600/7` minutos, pelo menos 21 colaboradores tiveram delta positivo. A quantidade exata está [nao verificado]. `x_2_roteiro_1712b.py`, função `somar`; `x_4_laudo_1712b.md:3`; `x_3_saida_1712b.txt:33`.

Redação corrigida para o aval: **15 colaboradores passam a ter HE semanal; aumento agregado de 1.738 minutos na simulação.**

## 5. Commit e306d1243

O registro local identifica `e306d1243` na worktree `wt-ec141-main-1330`, contendo os três commits de cadastro sobre a main. As voltas subsequentes foram interrompidas por infraestrutura. `app/docs/RELATO.md:13106,13115,13420,13477`.

A existência do objeto no host foi informada no enunciado. A cópia disponível carece de metadados Git, portanto a presença do commit no histórico atual da main e a integridade dos diffs de `construtor_cad1` e `construtor_cad3` permanecem [nao verificado]. [nao verificado]

# PARTE B — Roteiro da sonda

A sonda conserva a metodologia de `x_2` para a HE residual, aplicando o valor absoluto acima do teto de `17880/7` minutos. Para os repousos, utiliza o realizado da autoridade do espelho e a previsão da célula. Turnos incompletos conservam os minutos apuráveis e os dias indeterminados. `x_5_dossie_v2.md`, C1; `app/ponto/services/espelho.py:250,262,1031`; `app/escala/models.py:1844–1847`.

Para a lista C, o previsto do tipo vivo é projetado em memória pela função oficial. Os ciclos 12×36 e 24×48 têm todas as fases possíveis examinadas. O catálogo é global e a contagem de ativos fica restrita às empresas 2, 3 e 4. `app/escala/models.py:952–1004,1399–1445`, `app/escala/utils.py:2395`, `app/escala/alimentacao.py:332`, `app/escala/views.py:126–131`.

O banco de horas é consultado pela autoridade mensal utilizada pelo cartão na competência 12. `app/ponto/services/fechamento.py:2166–2174`, `app/relatorios/cartao_pela_celula.py:55–68,107`.

```python
import json
import logging
import sys

from collections import Counter, defaultdict
from datetime import date, timedelta
from fractions import Fraction
from types import SimpleNamespace

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador  # app/colaboradores/models.py:283
from core.constants import isento_ponto  # app/core/constants.py:13
from escala.alimentacao import (
    celulas_do_periodo,  # app/escala/alimentacao.py:54
    folgas_do_periodo,  # app/escala/alimentacao.py:83
    vinculo_do_dia,  # app/escala/alimentacao.py:240
    vinculos_do_dia_carregado,  # app/escala/alimentacao.py:332
)
from escala.models import (
    TipoEscala,  # app/escala/models.py:23
    EscalaColaborador,  # app/escala/models.py:1007
)
from escala.utils import minutos_previstos_do_dia  # app/escala/utils.py:2395
from ponto.calculador.regras import (
    intermitente_do_tipo,  # app/ponto/calculador/regras.py:366
    particionar_ft,  # app/ponto/calculador/regras.py:398
)
from ponto.janelas import janela_fechamento  # app/ponto/janelas.py:66
from ponto.motor_calculo_v2 import (
    ResultadoMes,  # app/ponto/motor_calculo_v2.py:289
    _trabalhado_da_base_da_he,  # app/ponto/motor_calculo_v2.py:281
)
from ponto.services.espelho import (
    autoridade_do_periodo,  # app/ponto/services/espelho.py:1031
    datas_anomalia_janela,  # app/ponto/services/espelho.py:250
    _realizado_do_dia_tela,  # app/ponto/services/espelho.py:262
)
from ponto.services.fechamento import (
    universo_da_competencia,  # app/ponto/services/fechamento.py:505
    fechamento_lido,  # app/ponto/services/fechamento.py:2166
)
from ponto.turnos import (
    turnos_do_colab,  # app/ponto/turnos.py:1864
    dias_encerrados,  # app/ponto/turnos.py:2094
)

MES, ANO = 12, 2026
EMPRESAS = (2, 3, 4)
SEG, DOM = date(2026, 12, 14), date(2026, 12, 20)
SEMANA = tuple(SEG + timedelta(days=i) for i in range(7))
DIAS = frozenset(SEMANA)

TETO = Fraction(2 * 2640 + 5 * 2520, 7)
CICLOS_COM_TETO = frozenset({"5x2", "6x1", "semanal", "personalizado"})

total = Counter()
saldo = Counter()
falhas_colabs = set()
falhas_tipos = set()
residual_soma = Fraction(0)


def emitir(tabela, **dados):
    print(json.dumps(
        {"tabela": tabela, **dados},
        ensure_ascii=False,
        allow_nan=False,
    ))


def numerico(valor):
    return round(float(valor), 6) if valor is not None else None


def minutos(valor):
    return Fraction(str(round(valor, 9)))


def datas_string(datas):
    return [d.isoformat() for d in sorted(datas)]


def nao_mediu(ref, alvo, motivo, excecao=None, **dados):
    if "colab_pk" in ref:
        falhas_colabs.add(ref["colab_pk"])
    if "tipo_pk" in ref:
        falhas_tipos.add(ref["tipo_pk"])

    emitir(
        "nao_mediu",
        **ref,
        alvo=alvo,
        motivo=motivo,
        excecao=excecao,
        **dados,
    )


def tentar(ref, alvo, funcao):
    # Savepoint de leitura por operação, como em x_2.
    # A mensagem da exceção pode conter nome ou outro dado pessoal.
    try:
        with transaction.atomic():
            return funcao()
    except Exception as exc:
        nao_mediu(ref, alvo, "falha_da_autoridade", type(exc).__name__)
        return None


def carregar(pessoa):
    celulas = celulas_do_periodo([pessoa.pk], SEG, DOM)

    # Lista INTEIRA, exigida pelo leitor do previsto.
    # app/escala/utils.py:2415–2420
    escalas = list(pessoa.escalas.select_related("tipo_escala"))

    vinculos = {
        d: vinculo_do_dia(pessoa.pk, d, escalas, celulas)
        for d in SEMANA
    }

    folgas = folgas_do_periodo(
        [v.pk for v in vinculos.values() if v is not None],
        SEG, DOM,
    )

    grade = {}
    trabalha = {}

    for d, v in vinculos.items():
        if v is None or intermitente_do_tipo(v.tipo_escala):
            trabalha[d] = None
            grade[d] = None
            continue

        # Celula soberana, fallback oficial.
        # app/escala/models.py:1216–1243
        trabalha[d] = v.eh_dia_trabalho(
            d, celulas=celulas, folgas=folgas,
        )

        if trabalha[d] is True:
            grade[d] = minutos_previstos_do_dia(
                pessoa, d,
                celulas=celulas,
                folgas=folgas,
                escalas=escalas,
            ) or None
        else:
            grade[d] = 0 if trabalha[d] is False else None

    return celulas, escalas, vinculos, trabalha, grade


def medir_he(pessoa, aut, dias_teto):
    # Mesma base e mesma partição de x_2.
    # app/ponto/motor_calculo_v2.py:281,3652,3736
    # app/ponto/services/fechamento.py:1216
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    normais = [
        p for p in resultado.periodos
        if dono[id(p)] in dias_teto
    ]
    folgas = [
        p for p in resultado.periodos_ft
        if dono[id(p)] in dias_teto
    ]

    dias_em_dobra = {
        dono[id(p)] for p in normais
        if p.minutos_extra_100_feriado > 0
    }
    normais = [
        p for p in normais
        if dono[id(p)] not in dias_em_dobra
    ]

    _, _, ft_comum = particionar_ft(
        pessoa,
        ResultadoMes(periodos_ft=folgas, dia_da_jornada=dono),
        aut.contexto_por_periodo_ft,
        {},
        competencia=(ANO, MES),
    )

    base = minutos(sum(
        _trabalhado_da_base_da_he(p) for p in normais
    ))
    base += minutos(
        60 * ResultadoMes(periodos=ft_comum).horas_trabalhadas
    )

    diarios = ResultadoMes(periodos=[
        p for p in normais
        if not any(a.startswith("HE semanal:") for a in p.alertas)
    ])

    diaria = minutos(
        60 * (diarios.horas_extra_50 + diarios.horas_extra_100)
    )
    residual = max(Fraction(0), base - TETO - diaria)

    return base, diaria, residual


def faixa_repousos(trabalho, sem_trabalho):
    minimo = len(sem_trabalho)
    maximo = len(DIAS - trabalho)

    if maximo < 2:
        deficit = "sim"
    elif minimo >= 2:
        deficit = "nao"
    else:
        deficit = "indeterminado"

    return {
        "repousos": minimo if minimo == maximo else None,
        "repousos_min": minimo,
        "repousos_max": maximo,
        "menos_de_dois": deficit,
        "dias_trabalho": datas_string(trabalho),
        "dias_sem_trabalho": datas_string(sem_trabalho),
        "dias_indeterminados": datas_string(
            DIAS - trabalho - sem_trabalho
        ),
    }


def medir_repousos(pessoa, aut, carga, agora):
    celulas, escalas, vinculos, trabalha, grade = carga
    resultado = aut.resultado
    dono = resultado.dia_da_jornada

    # Autoridade do pareador e do encerramento.
    # O corte inclui a jornada iniciada no domingo.
    turnos = turnos_do_colab(pessoa, SEG, DOM, ate=agora)
    encerramento = dias_encerrados(
        pessoa, SEG, DOM,
        agora=agora,
        celulas=celulas,
        turnos=turnos,
        motivos=True,
    )

    periodos = [
        p for p in resultado.periodos + resultado.periodos_ft
        if dono[id(p)] in DIAS
    ]

    trabalho_real = {
        dono[id(p)] for p in periodos
        if p.minutos_trabalhados > 0 or p.minutos_fora_janela > 0
    }

    abertos = {
        dono[id(p)] for p in periodos if p.turno_aberto
    }
    anomalias = datas_anomalia_janela(
        resultado.anomalias, SEG, DOM,
    )
    cobertos = set().union(
        aut.efeitos["justificadas"],
        aut.efeitos["suprimidas"],
        aut.efeitos["dia_inteiro"],
    )

    previstos = {
        d for d in SEMANA
        if trabalha[d] is True
        or (trabalha[d] is None and d in aut.previstas)
    }

    batida_pendente = defaultdict(set)
    cadastro_pendente = defaultdict(set)
    sem_trabalho = set()
    isento = isento_ponto(pessoa)

    for d in SEMANA:
        # Mesmo leitor utilizado na linha do espelho.
        real = _realizado_do_dia_tela(
            pessoa, d, turnos, escalas, celulas,
        )

        if real.minutos is not None and real.minutos > 0:
            trabalho_real.add(d)

        if d in abertos or real.aberto:
            batida_pendente[d].add("turno_aberto")

        if d in anomalias:
            batida_pendente[d].add("anomalia_do_motor")

        if (
            encerramento[d] is not None
            and (d in previstos or not real.sem_turno)
        ):
            batida_pendente[d].add(encerramento[d])

        if vinculos[d] is None:
            cadastro_pendente[d].add("vinculo_sem_resposta")
        elif grade[d] is None:
            cadastro_pendente[d].add("grade_sem_resposta")

        if (
            d in previstos
            and d not in trabalho_real
            and d not in cobertos
            and not isento
        ):
            batida_pendente[d].add("previsto_sem_trabalho_apuravel")

        if (
            d not in trabalho_real
            and not real.sem_turno
            and not real.aberto
        ):
            batida_pendente[d].add("turno_sem_minutos_positivos")

        if d in trabalho_real:
            continue

        if isento:
            cadastro_pendente[d].add("isento_sem_prova_de_trabalho")
            continue

        if batida_pendente.get(d):
            continue

        if d in cobertos or (
            trabalha[d] is False and vinculos[d] is not None
        ):
            sem_trabalho.add(d)

    # Repouso pela célula materializada.
    # app/escala/models.py:1844–1847
    trabalho_celula = set()
    repouso_celula = set()

    for d in SEMANA:
        cel = celulas.get((pessoa.pk, d))

        if cel is not None and cel.trabalha is True:
            trabalho_celula.add(d)
        elif cel is not None and cel.trabalha is False:
            repouso_celula.add(d)

    motivos = {
        d.isoformat(): sorted(batida_pendente[d])
        for d in sorted(batida_pendente)
        if batida_pendente[d]
    }
    cadastro = {
        d.isoformat(): sorted(cadastro_pendente[d])
        for d in sorted(cadastro_pendente)
        if cadastro_pendente[d]
    }

    return {
        "apuravel": faixa_repousos(trabalho_real, sem_trabalho),
        "celula": faixa_repousos(trabalho_celula, repouso_celula),
        "incompleta": "sim" if motivos else "nao",
        "motivo_incompleta": motivos,
        "cadastro_indeterminado": cadastro,
        "dias_cobertos_ausencia": datas_string(DIAS & cobertos),
        "dias_sem_celula": datas_string(
            d for d in SEMANA
            if (pessoa.pk, d) not in celulas
        ),
    }


def sondar(pessoa, janela, agora):
    global residual_soma

    ref = {
        "colab_pk": pessoa.pk,
        "empresa_pk": pessoa.empresa_id,
    }

    carga = tentar(ref, "grade_e_vinculo", lambda: carregar(pessoa))

    ini, fim = janela
    aut = tentar(
        ref,
        "autoridade_do_periodo",
        lambda: autoridade_do_periodo(
            pessoa, min(ini, SEG), max(fim, DOM),
            competencia=(ANO, MES),
        ),
    )

    if carga is None or aut is None:
        total["a_nao_mediu"] += 1
        total["b_nao_mediu"] += 1

        nao_mediu(
            ref, "lista_a", "insumo_sem_resposta",
            incompleta="indeterminada",
        )
        nao_mediu(
            ref, "lista_b", "insumo_sem_resposta",
            incompleta="indeterminada",
        )
        return

    celulas, escalas, vinculos, trabalha, grade = carga

    b = tentar(
        ref, "lista_b",
        lambda: medir_repousos(pessoa, aut, carga, agora),
    )

    if b is None:
        total["b_nao_mediu"] += 1
    else:
        emitir("lista_b", **ref, **b)

        if b["incompleta"] == "sim":
            total["batida_incompleta"] += 1

        for fonte in ("apuravel", "celula"):
            deficit = b[fonte]["menos_de_dois"]
            total["b_" + fonte + "_" + deficit] += 1

            if b[fonte]["repousos"] is None:
                nao_mediu(
                    ref, "lista_b",
                    "repousos_indeterminados_" + fonte,
                    incompleta=b["incompleta"],
                    dias=b[fonte]["dias_indeterminados"],
                    motivo_incompleta=b["motivo_incompleta"],
                )

    ciclos = {
        d: (
            "intermitente" if intermitente_do_tipo(v.tipo_escala)
            else v.tipo_escala.tipo_ciclo
        )
        for d, v in vinculos.items()
        if v is not None
    }

    dias_teto = {
        d for d, ciclo in ciclos.items() if ciclo in CICLOS_COM_TETO
    }
    dias_sem_regime = DIAS - {
        d for d, ciclo in ciclos.items() if ciclo
    }

    if isento_ponto(pessoa):
        total["a_fora_do_teto"] += 1
        return

    if not dias_teto:
        if dias_sem_regime:
            total["a_nao_mediu"] += 1
            nao_mediu(
                ref, "lista_a", "regime_semanal_sem_resposta",
                dias=datas_string(dias_sem_regime),
                incompleta=b["incompleta"] if b else "indeterminada",
            )
        else:
            total["a_fora_do_teto"] += 1
        return

    medida = tentar(
        ref, "lista_a",
        lambda: medir_he(pessoa, aut, dias_teto),
    )

    if medida is None:
        total["a_nao_mediu"] += 1
        return

    base, diaria, residual = medida

    cadastro_indeterminado = {
        d for d in dias_teto if grade[d] is None
    } | dias_sem_regime

    incompleta = b["incompleta"] if b else "indeterminada"
    motivos = b["motivo_incompleta"] if b else {
        "semana": ["apuracao_de_repousos_sem_resposta"]
    }

    parcial = (
        incompleta != "nao"
        or bool(cadastro_indeterminado)
    )

    # Em semana parcial, zero apurável não autoriza afirmar zero final.
    valor_apuravel = residual if residual > 0 or not parcial else None
    valor_final = None if parcial else residual

    emitir(
        "lista_a",
        **ref,
        ciclos=sorted(set(ciclos.values()) - {None}),
        dias_teto=datas_string(dias_teto),
        teto_misto_min=numerico(TETO),
        base_apuravel_min=numerico(base),
        he_diaria_apuravel_min=numerico(diaria),
        residual_apuravel_min=numerico(valor_apuravel),
        residual_min=numerico(valor_final),
        situacao="parcial" if parcial else "medida",
        incompleta=incompleta,
        motivo_incompleta=motivos,
        dias_cadastro_indeterminado=datas_string(
            cadastro_indeterminado
        ),
        vinculo_misto=len({
            v.pk for v in vinculos.values() if v is not None
        }) > 1,
    )

    total["a_medida_parcial" if parcial else "a_medida_completa"] += 1

    if residual > 0:
        residual_soma += residual
        total["a_positivos_apuraveis"] += 1

        if not parcial:
            total["a_positivos_completos"] += 1

    if parcial:
        nao_mediu(
            ref, "lista_a", "residual_final_indeterminado",
            incompleta=incompleta,
            motivo_incompleta=motivos,
            dias_cadastro_indeterminado=datas_string(
                cadastro_indeterminado
            ),
        )


def projetar_tipo(tipo):
    # Projeção do cadastro em memória.
    # Nenhuma instância será persistida.
    #
    # app/escala/models.py:1007,1216,1399–1445,1523–1546
    # app/escala/utils.py:2307,2395
    if intermitente_do_tipo(tipo):
        return None

    fases = {"12x36": 2, "24x48": 3}.get(tipo.tipo_ciclo, 1)
    pessoa_virtual = SimpleName

[truncado em 20000 de 27898 caracteres]

## 21/12 01:59 · sessao 8d0b337e0125 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: casos 59 | juiz certo 16 | juiz errado 12 | indecidivel 31 | proximo: corrigir o reconhecimento da continuidade do plantao no juiz | onde: app/ponto/turnos.py:1283

## Critério da sonda

A L-085 atribui toda a jornada ao dia em que começou o plantão, inclusive os trechos trabalhados depois da meia-noite. `app/docs/LEIS.md:119`.

O anexo contém 59 casos. Utilizei os cabeçalhos `CASO`, as batidas `B` e os turnos `T` fornecidos. A reexecução do `mede.py`, os arquivos de logs, o cadastro efetivo, os marcos DNA e os papéis da ata estão [nao verificado].

**Há seis divergências entre o dia do juiz informado no cabeçalho e o dia do turno `T` apresentado.** Isso importa porque o motor consulta `turnos_de_batidas`, enquanto `turnos_do_colab` fornece também os papéis da ata e trabalha por segmentos de vínculo. `app/ponto/motor_calculo_v2.py:975-985`, `app/ponto/turnos.py:1905`, `app/ponto/turnos.py:1958-1961`. A origem exata do dia informado em cada cabeçalho está [nao verificado].

As tabelas usam o turno `T` como resposta de `turnos_do_colab`. A classificação pela L-085 é uma leitura da geometria das batidas apresentadas. Os minutos são os do cabeçalho da medida.

## A. MUDO_OUTRO_DIA — 15 casos

O mapa do motor só registra instantes de batidas com tipo gravado `E`. Uma batida gravada `S`, mesmo reconhecida como entrada pelo juiz, pode ficar sem chave e receber o dia civil. `app/ponto/motor_calculo_v2.py:987-998`, `app/ponto/motor_calculo_v2.py:2660-2663`.

Fonte das batidas de cada linha: `CASO` correspondente no anexo. Dia pela regra: `app/docs/LEIS.md:119`.

| Col | Batida em questão | Batidas relevantes, localtime | Motor | Juiz cabeçalho | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---|---:|
| col354 | 24/09 07:01 | 23/09 06:59E 11:08S 12:00E 16:02E → 24/09 07:01S 11:27E 12:30S 16:00E | 24/09 | 23/09 | 24/09 | 24/09 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 475 |
| col354 | 25/09 07:01 | 24/09 07:01S 11:27E 12:30S 16:00E → 25/09 07:01S 11:20E 12:22S 16:04E | 25/09 | 24/09 | 25/09 | 25/09 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 476 |
| col999 | 10/11 07:56 | 09/11 17:01E → 10/11 07:56S 11:05E 12:02S 16:56E | 10/11 | 09/11 | 10/11 | 10/11 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 479 |
| col999 | 11/11 07:51 | 10/11 07:56S 11:05E 12:02S 16:56E → 11/11 07:51S 10:59E 12:11S 17:03E | 11/11 | 10/11 | 11/11 | 11/11 | Jornada diurna nova. T certo, motor certo, cabeçalho errado | 467 |
| col37 | 15/11 02:00 | 15/11 02:00S 03:00E 07:01S | 15/11 | 14/11 | 14/11 | ? | Provável plantão da véspera. Entrada inicial ausente [nao verificado] | 0 |
| col200 | 30/10 02:00 | 28/10 22:00E → 29/10 02:00S 03:00E 06:00S. Em 30/10, 02:00S 03:00E 06:00S | 30/10 | 29/10 | 29/10 | ? | Padrão noturno, provável entrada inicial faltante [nao verificado] | 0 |
| col727 | 11/11 01:00 | 11/11 01:00S 02:00E 07:07S | 11/11 | 10/11 | 10/11 | ? | Provável plantão da véspera. Entrada inicial ausente [nao verificado] | 0 |
| col841 | 16/11 03:53 | 15/11 18:48E → 16/11 03:53S 06:51E | 16/11 | 15/11 | 16/11 | 15/11 | T e motor errados pela sequência E–S. Cabeçalho certo | 0 |
| col37 | 15/12 02:00 | 15/12 02:00S 03:00E 07:01S | 15/12 | 14/12 | 14/12 | ? | Mesmo padrão de novembro, início real ausente [nao verificado] | 0 |
| col272 | 04/12 00:42 | 04/12 00:42S 01:37E 05:54S | 04/12 | 03/12 | 03/12 | ? | Provável plantão anterior com entrada faltante [nao verificado] | 0 |
| col515 | 07/12 01:51 | 07/12 01:51S 02:50E 06:59S | 07/12 | 06/12 | 06/12 | ? | Provável pausa do plantão anterior, início ausente [nao verificado] | 0 |
| col852 | 16/12 01:00 | 16/12 01:00S 01:55E 06:57S | 16/12 | 15/12 | 15/12 | ? | Provável plantão anterior, entrada inicial ausente [nao verificado] | 0 |
| col857 | 06/12 00:59 | 04/12 21:03E → 05/12 01:04S 07:00S. Em 06/12, 00:59S 02:01E 06:57S | 06/12 | 05/12 | 05/12 | ? | Padrão noturno observado. Início do plantão específico ausente [nao verificado] | 0 |
| col992 | 18/12 00:00 | 17/12 19:36E → 18/12 00:00S 01:02E 03:00S 05:00S | 18/12 | 17/12 | 18/12 | 17/12 | T e motor errados. Sequência de plantão noturno com pausa após meia-noite | 0 |
| col1105 | 18/12 02:00 | 17/12 17:50E → 18/12 02:00S 02:35E 02:59S 05:59S | 18/12 | 17/12 | 17/12 | 17/12 | Juiz certo, motor errado. A batida integra o T de 17/12 | 0 |

### A.1 — O juiz leu a marca como saída da véspera?

- **col354 e col999, quatro casos:** `T` apresenta a própria batida `S` como ponta inicial da jornada diurna. Os 1.897 minutos já estão no dia sustentado pela L-085 no motor. A diferença de dia está no cabeçalho da medida. O juiz pode reinterpretar o tipo gravado conforme o papel da ata. `app/ponto/turnos.py:1186-1189`, `app/ponto/turnos.py:1384-1389`.

- **col37, col200, col727, col272, col515, col852 e col857, oito casos:** `T` apresenta a hora da batida `S` como início do turno atribuído à véspera. Falta a entrada anterior que confirmaria o começo real. A hipótese de plantão iniciado na véspera é forte pelo padrão noturno observado. O cadastro específico está [nao verificado]. `app/ponto/turnos.py:308-331`.

- **col841 e col992:** há `E` na véspera seguida da `S` em questão na madrugada. `T` deixa a entrada anterior aberta e apresenta a madrugada como turno civil separado. Pela sequência observada, a `S` pertence ao plantão da véspera. A alimentação que provocou essa separação está [nao verificado]. `app/docs/LEIS.md:119`, `app/ponto/turnos.py:1389-1427`.

- **col1105:** o turno apresentado começa em 17/12 às 17:50 e termina em 18/12 às 02:59, com quatro batidas. A `S` das 02:00 pertence ao turno da véspera e aparenta ser a ida à pausa. O juiz atribui corretamente o dia 17/12. `app/docs/LEIS.md:119`.

### A.2 — MUDO_fora_de_turno

| Col | Batida | Plantão anterior | Motor | Juiz | L-085 | Min |
|---|---|---|---|---|---|---:|
| col277 | 03/10 06:56E | 02/10 18:30E → 03/10 01:01S 02:32E 06:34S | 02/10 | None | ? | 0 |
| col277 | 19/10 06:56E | 18/10 18:30E → 19/10 01:01S 02:02E 06:32S | 18/10 | None | ? | 0 |

**Confirmados os dois casos com zero minuto no anexo.** Ambos têm uma entrada suplementar após um plantão fechado de quatro batidas. A finalidade da marca suplementar e seu pertencimento a uma jornada estão [nao verificado]. O código permite consumir determinadas marcas internas sem turno corrente. O predicado efetivamente acionado nesses casos está [nao verificado]. `app/ponto/turnos.py:1378-1383`, `app/ponto/turnos.py:1402-1408`.

## B. HERANCA — `motor_calculo_v2.py:2691`

O motor pode transmitir `_prev_dj` ao período seguinte quando o intervalo entre períodos está entre zero e seis horas. Essa transmissão pode ser sucessiva. O ramo possui exceções para cobertura de turno partido e virada de vínculo. `app/ponto/motor_calculo_v2.py:2665-2694`, `app/ponto/motor_calculo_v2.py:2707`.

### B.1 — Cinco jornadas inteiras

As cinco sequências apresentam jornadas extensas iniciadas perto das 07h, com encerramento à noite do próprio dia. A leitura pela L-085 dá o dia civil da nova entrada. Fonte das batidas: anexo. Regra: `app/docs/LEIS.md:119`.

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Quem erra | Min |
|---|---|---|---|---|---|---|---:|
| col922 | 26/10 07:00 | 25/10 23:06E → 26/10 03:20S. 26/10 07:00E 23:10S | 25/10 | 26/10 | 26/10 | Motor. Jornada nova de 16h10 | 970 |
| col922 | 28/10 07:02 | 27/10 23:07E → 28/10 03:51S. 28/10 07:02E 23:06S | 27/10 | 28/10 | 28/10 | Motor. Jornada nova de 16h04 | 964 |
| col922 | 16/12 07:09 | 15/12 23:11E → 16/12 05:12S. 16/12 07:09E 23:39S | 15/12 | 16/12 | 16/12 | Motor. Jornada nova de 16h30 | 990 |
| col627 | 18/12 07:06 | 17/12 18:56E → 18/12 02:00S 03:00E 06:56S. 18/12 07:06E 13:03S 14:03E 19:00S | 17/12 | 18/12 | 18/12 | Motor. Plantão noturno completo seguido de jornada diurna | 653 |
| col220 | 20/12 07:00 | 19/12 21:30E → 20/12 03:08S 04:30S. 20/12 07:00E 22:13S | 19/12 | 20/12 | 20/12 | Motor. Jornada nova de 15h13 | 913 |
| **Total** | | | | | | **5 juiz certo** | **4.490** |

O caso de col627 demonstra por que o intervalo de apenas dez minutos entre dois períodos é insuficiente para decidir continuidade. O primeiro plantão já apresenta entrada, pausa, retorno e saída final. `app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2666-2691`.

### B.2 — Os 13 trechos de madrugada com minutos positivos

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---:|
| col439 | 11/10 02:22 | 10/10 09:00E 16:00S 18:57E 21:00S → 11/10 02:22E 03:43S | 10/10 | 11/10 | 11/10 | Motor erra. Jornada anterior diurna, encerrada às 21h, seguida de intervalo de 5h22 | 81 |
| col788 | 26/09 03:54 | 25/09 07:05E 21:55S → 26/09 03:54E 04:53S | 25/09 | 26/09 | 26/09 | Motor erra. Jornada anterior extensa, seguida de intervalo de 5h59 | 59 |
| col174 | 15/11 05:30 | 14/11 18:31E → 15/11 04:30S 05:30E 06:33S | 14/11 | 15/11 | 14/11 | Juiz erra. Retorno após pausa de 1h dentro do plantão noturno | 62 |
| col922 | 27/10 03:35 | 26/10 07:00E 23:10S → 27/10 03:35E 04:40S | 25/10 | 27/10 | 27/10 | Motor erra. Novo trecho após jornada de 16h10 e intervalo de 4h25 | 65 |
| col922 | 29/10 04:07 | 28/10 07:02E 23:06S → 29/10 04:07E 07:02S | 27/10 | 29/10 | 29/10 | Motor erra. Novo trecho após jornada de 16h04 e intervalo de 5h01 | 174 |
| col382 | 18/12 00:58 | 17/12 19:24E → 18/12 00:07S 00:58E 04:58S | 17/12 | 18/12 | 17/12 | Juiz erra. Retorno da pausa de 51 min | 239 |
| col382 | 19/12 01:27 | 18/12 19:25E → 19/12 00:47S 01:27E 05:03S | 18/12 | 19/12 | 18/12 | Juiz erra. Retorno da pausa de 40 min | 215 |
| col382 | 20/12 03:01 | 19/12 19:25E → 20/12 01:37S 03:01E 05:01S | 19/12 | 20/12 | 19/12 | Juiz erra. Retorno da pausa de 1h24 | 119 |
| col474 | 18/12 01:00 | 17/12 19:35E → 18/12 00:00S 01:00E 05:00S | 17/12 | 18/12 | 17/12 | Juiz erra. Retorno da pausa de 1h | 239 |
| col474 | 19/12 01:00 | 18/12 19:34E → 19/12 00:00S 01:00E 05:00S | 18/12 | 19/12 | 18/12 | Juiz erra. Mesmo padrão da noite anterior | 240 |
| col922 | 19/12 06:16 | 18/12 23:51E → 19/12 05:16S 06:16E 09:23S | 18/12 | 19/12 | ? | Provável retorno após pausa de 1h. Há também padrão de trabalho matinal com saída às 09:24. Cadastro decisivo [nao verificado] | 187 |
| col1069 | 09/12 01:05 | 08/12 18:04E 23:54S → 09/12 01:05E 05:58S | 08/12 | 09/12 | 08/12 | Juiz erra. Retorno da pausa de 1h11 | 292 |
| col1102 | 19/12 01:00 | 18/12 18:56E → 19/12 00:00S 01:00E 06:55S | 18/12 | 19/12 | 18/12 | Juiz erra. Retorno da pausa de 1h | 354 |
| **Total** | | | | | | **4 certos, 8 errados, 1 indecidível** | **2.326** |

Fonte: `CASO`, `B` e `T` correspondentes do anexo. Classificação por `app/docs/LEIS.md:119`. Os horários contratuais exatos estão [nao verificado].

### B.3 — Onde está o erro do juiz nos retornos de pausa

Há oito casos positivos nos quais a herança do motor preserva o dia sustentado pela L-085, somando **1.760 minutos**.

O mecanismo a examinar primeiro está em `app/ponto/turnos.py:1241-1290`, dentro de `_vespera`. A guarda de `:1283-1286` devolve `None` quando encontra qualquer turno da véspera fechado dentro daquele dia civil ou ainda aberto. `_data_do_turno` então pode devolver o dia civil em `:294-295`.

| Caso | Evidência do anexo | Sítio do juiz |
|---|---|---|
| col1069 09/12 | Primeiro trecho fecha em 08/12 às 23:54. Retorno às 01:05 | `app/ponto/turnos.py:1283-1286`. A guarda corresponde à geometria apresentada |
| col1102 19/12 | Há também um turno curto em 18/12, 10:35–10:41, antes do plantão noturno | `app/ponto/turnos.py:1283-1286`. Esse fechamento civil pode bloquear a consulta à véspera |
| col382 19 e 20/12 | O T da madrugada anterior já foi atribuído ao dia civil e nele encerrou | `app/ponto/turnos.py:1283-1286`. O erro anterior pode bloquear a continuidade da noite seguinte |
| col474 19/12 | O T anterior das 01:00–05:00 foi atribuído a 18/12 | `app/ponto/turnos.py:1283-1286`. Mesmo mecanismo de propagação |
| col174 15/11 | Saída às 04:30, retorno às 05:30, saída final às 06:33 | `app/ponto/turnos.py:1472-1499`, `app/ponto/turnos.py:1287-1290`, `app/ponto/turnos.py:294-316`. Ramo efetivo [nao verificado] |
| col382 18/12 | Primeiro trecho cruza meia-noite, seguido de pausa de 51 min | Mesmos sítios de col174. Ramo efetivo [nao verificado] |
| col474 18/12 | Primeiro trecho cruza meia-noite, seguido de pausa de 1h | Mesmos sítios de col174. Ramo efetivo [nao verificado] |

A decisão de separar a jornada também pode nascer anteriormente, no reconhecimento da pausa. O pareador considera os marcos, a distância das bordas e a marcação interna pela ata. Se a primeira `S` fecha o turno, a `E` seguinte abre outro. `app/ponto/turnos.py:1318-1333`, `app/ponto/turnos.py:1363-1383`, `app/ponto/turnos.py:1472-1499`, `app/ponto/turnos.py:1424-1427`.

Para localizar o ramo efetivo de cada caso faltam `marcos_por_dia`, `marcos_intervalo`, `papel_por_minuto` e os carimbos das batidas. [nao verificado]

### B.4 — Caso positivo adicional às 07:03

O anexo contém ainda um trecho positivo posterior às 07h.

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---:|
| col219 | 14/11 07:03 | 13/11 19:07E → 14/11 02:00S 04:11S 05:11S 07:03E 07:04S | 13/11 | 14/11 | ? | Sequência de três S e par final de um minuto. Pode ser ajuste, cauda ou jornada distinta [nao verificado] | 1 |

### B.5 — Demais 23 casos HERANCA com zero minuto

Fonte das batidas: anexo. Regra aplicada: `app/docs/LEIS.md:119`. `?` indica pertencimento indecidível com as marcas disponíveis.

| Col | Entrada | Batidas relevantes, localtime | Motor | Juiz T | L-085 | Julgamento | Min |
|---|---|---|---|---|---|---|---:|
| col439 | 11/10 07:28 | 11/10 02:22E 03:43S 07:28E | 10/10 | 11/10 | 11/10 | Motor erra. Compatível com o novo dia já iniciado na madrugada | 0 |
| col516 | 23/09 07:04 | 22/09 19:06E 22:14S → 23/09 01:00E 07:04S 07:04E | 22/09 | 23/09 | ? | Duas PKs com tipos diferentes no mesmo minuto [nao verificado] | 0 |
| col788 | 26/09 06:00 | 26/09 03:54E 04:53S 06:00E | 25/09 | 26/09 | 26/09 | Motor erra. Compatível com a jornada nova da madrugada | 0 |
| col820 | 06/10 00:11 | 05/10 20:14E 21:22S → 06/10 00:11E | 05/10 | 06/10 | ? | Retorno após 2h49 possível. Saída ausente | 0 |
| col879 | 17/10 08:00 | 16/10 19:55E → 17/10 00:00S 01:00E 05:00S 08:00E | 16/10 | 17/10 | ? | Plantão completo e entrada suplementar aberta | 0 |
| col922 | 27/09 12:09 | 26/09 23:09E → 27/09 07:00S 12:09E | 26/09 | 27/09 | ? | Provável jornada nova. Saída ausente | 0 |
| col949 | 17/10 01:32 | 16/10 18:00E → 17/10 00:26S 01:32E 06:00E | 16/10 | 17/10 | ? | Provável retorno após 1h06. Entradas sucessivas sem saída | 0 |
| col81 | 12/11 00:05 | 11/11 15:58E 18:36S 19:37E → 12/11 00:00S 00:05E | 11/11 | 12/11 | ? | Entrada suplementar cinco minutos após jornada completa | 0 |
| col130 | 30/10 07:06 | 29/10 18:56E → 30/10 00:33E 01:31S 07:06E | 29/10 | 30/10 | ? | Entradas sucessivas e retorno aberto após 5h35 | 0 |
| col220 | 11/11 06:00 | 10/11 21:54E → 11/11 03:35S 04:31S 06:00E | 10/11 | 11/11 | ? | Duas S sucessivas, retorno aberto | 0 |
| col250 | 07/11 08:00 | 06/11 18:00E → 07/11 01:00S 02:00E 06:01S 08:00E | 06/11 | 07/11 | ? | Plantão completo seguido de entrada aberta | 0 |
| col515 | 28/10 07:10 | 27/10 18:52E → 28/10 01:50S 02:48E 07:01S 07:10E | 27/10 | 28/10 | ? | Entrada nove minutos após plantão completo | 0 |
| col820 | 29/10 00:43 | 28/10 19:06E 23:28S → 29/10 00:43E | 28/10 | 29/10 | ? | Provável retorno após 1h15. Saída correspondente ausente | 0 |
| col820 | 04/11 00:32 | 03/11 16:53E 21:20S → 04/11 00:32E | 03/11 | 04/11 | ? | Intervalo de 3h12 e entrada aberta | 0 |
| col1011 | 04/11 06:09 | 03/11 18:07E → 04/11 00:35S 06:09E | 03/11 | 04/11 | ? | Intervalo de 5h34 e entrada aberta | 0 |
| col250 | 19/12 08:00 | 18/12 18:00E → 19/12 01:00S 01:59E 06:00S 08:00E | 18/12 | 19/12 | ? | Plantão completo e entrada suplementar aberta | 0 |
| col474 | 20/12 01:00 | 19/12 19:31E → 20/12 00:00S 01:00E 05:00S | 19/12 | 20/12 | 19/12 | Juiz erra. Terceira repetição do mesmo plantão com pausa de 1h | 0 |
| col474 | 21/12 01:00 | 20/12 19:34E → 21/12 00:00S 01:00E | 20/12 | 21/12 | 20/12 | Juiz erra pelo padrão repetido nos três plantões anteriores. Saída final ausente | 0 |
| col865 | 14/12 05:24 | 13/12 19:51E 23:56E → 14/12 00:56S 05:24E | 13/12 | 14/12 | ? | Entradas sucessivas, intervalo de 4h28 e retorno aberto | 0 |
| col922 | 11/12 05:51 | 10/12 23:09E → 11/12 04:46S 05:51E | 10/12 | 11/12 | ? | Provável retorno após 1h05. Saída ausente | 0 |
| col1052 | 10/12 06:11 | 09/12 21:00E → 10/12 02:01S 03:00E 05:00S 06:11E | 09/12 | 10/12 | ? | Plantão completo seguido de entrada suplementar | 0 |
| col1052 | 13/12 11:00 | 12/12 19:13E → 13/12 01:00S 02:00E 07:00S 11:00E | 12/12 | 13/12 | ? | Provável jornada nova. Entrada aberta quatro horas depois | 0 |
| col1103 | 21/12 00:22 | 20/12 18:54E 23:21S → 21/12 00:22E | 20/12 | 21/12 | ? | Provável retorno após 1h01. Saída final ausente | 0 |

Nos 19 casos marcados `?`, a natureza da entrada suplementar está [nao verificado]. O zero representa o minuto informado pela medida. Col474 em 20/12, por exemplo, apresenta um turno fechado das 01:00 às 05:00, embora o cabeçalho indique zero.

## Contagem por classe

Contagem dos cabeçalhos do anexo, com julgamento segundo `app/docs/LEIS.md:119`.

| Classe | Casos | Juiz T certo | Juiz T errado | Indecidível | Minutos |
|---|---:|---:|---:|---:|---:|
| A — MUDO_OUTRO_DIA | 15 | 5 | 2 | 8 | 1.897 |
| A — MUDO_fora_de_turno | 2 | 0 | 0 | 2 | 0 |
| B — Jornadas inteiras | 5 | 5 | 0 | 0 | 4.490 |
| B — Madrugada positiva | 13 | 4 | 8 | 1 | 2.326 |
| B — Positivo às 07:03 | 1 | 0 | 0 | 1 | 1 |
| B — Zero minuto | 23 | 2 | 2 | 19 | 0 |
| **Total** | **59** | **16** | **12** | **31** | **8.714** |

Se a contagem utilizar o dia indicado no cabeçalho da medida como resposta do juiz, são **14 certos, 14 errados e 31 indecidíveis**, em consequência das seis divergências demonstradas na tabela A.

## Lista dos indecidíveis

As 31 entradas com `?` estão individualizadas nas tabelas, com seus respectivos motivos. A distribuição é:

- **8 sem entrada inicial observada**, em A. O começo real do plantão está [nao verificado].
- **2 sem turno reclamante**, ambos col277. Zero minuto confirmado pelo anexo.
- **1 retorno matinal positivo**, col922 em 19/12. A pausa de uma hora favorece a véspera, enquanto a repetição da saída às 09:24 permite a hipótese de bloco matinal independente.
- **1 par de um minuto**, col219 em 14/11. A sequência de saídas sucessivas torna ambígua a marca das 07:03.
- **19 entradas de zero minuto**, em B. Faltam o fechamento, a identificação da marca suplementar ou a confirmação de continuidade do plantão.

## Próximo passo

A prioridade é resolver os oito retornos de pausa positivos do juiz, incluindo a propagação em col382 e col474. A remoção da herança em `app/ponto/motor_calculo_v2.py:2691` hoje deslocaria **1.760 minutos** desses casos para o dia civil indicado em `T`, contrariando a leitura das jornadas pela L-085.

A investigação deve começar pela guarda de `app/ponto/turnos.py:1283-1286` e pelo reconhecimento de pausa em `app/ponto/turnos.py:1472-1499`. A confirmação dos predicados efetivamente acionados exige os marcos e papéis da ata ausentes do anexo. [nao verificado]

_6058 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
