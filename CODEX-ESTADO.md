# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 04:00** · publicado em **29/12/2026 04:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 04:00 · sessao db5b9c30f311 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: decisao a | proximo: aplicar a redução e conferir F6 | onde: app/relatorios/cartao_pela_celula.py:439-452

1. **Histórico preservado.** A folga vencedora já exclui o dia das faltas do motor, independentemente da competência. O candidato conserva essa conta. `app/ponto/services/efeito_ausencia.py:53-65`, `app/ponto/motor_calculo_v2.py:3024-3047`.

- **F6:** 20/11 e 09/12 permanecem abonados, ausentes de `datas_falta`, contribuindo 0h. O cartão conserva os 13 dias apurados pelo motor: 13 × 480 = **104h**. A recomposição atual exige indevidamente 15,33h e acrescenta a falta histórica à palavra. `app/folha/tests/test_falta_coberta_por_abono.py:39-44,179-185`.
- **x_3:** 18/11 e 09/12 continuam contribuindo 0h no cartão livre. Na folha, 440 + 440 passam a 440 + 0 minutos. `app/folha/export.py:130-160`. Total integral do cartão x_3 [nao verificado].

2. **Sim.** A partir da vigência, a folha também exclui a falta coberta integralmente. O cartão livre já a excluía pelo motor. `app/folha/export.py:151-160,199-202,228-234`.

3. **Multiplicidade preexistente, portanto lista.** No primeiro cenário F6, o motor conta `[09/12,11/12]`, 16h. A folha conta `[09/12,11/12,11/12]`, 1.400 minutos. `app/ponto/motor_calculo_v2.py:3024-3047`, `app/folha/tests/test_falta_coberta_por_abono.py:174-178`. Zero casos produtivos dessa classe na 12 e 01, conforme `x_7_conta_em_producao.txt:24-36`. A exigência das três parcelas no cartão está no teste identificado com esta obra, `app/folha/tests/test_falta_coberta_por_abono.py:1,178`. Histórico Git [nao verificado].

4. **Nenhuma linha adicional** na competência ou lavratura parcial, condicionada à relavratura prevista no corte. As datas já são filtradas e as horas vêm do fechamento ou DiaPago. `app/relatorios/cartao_pela_celula.py:337,365,385,429-438`, `app/ponto/services/fechamento.py:1182-1184,1470-1475`. Relavratura efetiva [nao verificado].

5. **Redução exata.** Substituir `app/relatorios/cartao_pela_celula.py:439-452` por oito linhas:

```python
    if not somente_abertos and _comp is None and not lavratura_parcial:
        retirados = {d for _, d, _, desconta in parcelas if not desconta}
        retirados &= set(resumo.get('datas_falta') or ())
        if retirados:
            from escala.utils import minutos_previstos_do_dia
            datas = [d for d in resumo['datas_falta'] if d not in retirados]
            horas = resumo['horas_falta'] - sum(minutos_previstos_do_dia(colaborador, d) for d in retirados) / 60
            resumo.update(datas_falta=datas, dias_falta=len(datas), horas_falta=horas)
```

- Retirar `app/ponto/services/espelho.py:1397-1400`. A chave `datas_falta_com_abono` desaparece com as duas intervenções.
- F6: trocar a expectativa do cartão em 178, inserir três linhas antes de 181 capturando o resultado com horizonte 2027-01, substituir 183 por duas linhas conferindo palavra e ausência da data histórica, e 185 por três linhas comparando datas, dias e horas com a referência e excluindo 09/12. `app/folha/tests/test_falta_coberta_por_abono.py:178-185`.
- **Produto:** entram 8, saem 18. Diff resultante da obra: **149 adições**, 58 exclusões. **Teste:** entram 9, saem 3, arquivo passa de 275 para **281 linhas**. Cabem nos tetos de 160 e 320 por adições. `x_6_diff_produto.patch`, `app/folha/tests/test_falta_coberta_por_abono.py:275`. Métrica formal do teto e diff integral de testes [nao verificado].

6. **DECIDO (a), reduzir.** A substituição menor fecha o bloqueio histórico sem introduzir a divergência de multiplicidade. A lei autoriza essa redução. `CLAUDE.md:232-236,277-281`. Execução dos testes e medida final [nao verificado]. [nao verificado]

## 29/12 04:00 · sessao b568c7c8cb87 · - · - · origem=Ronald (tmux)

- Produto no anexo `x_6_diff_produto.patch`: +159/-58. Substituir `app/relatorios/cartao_pela_celula.py:439-452` por oito linhas e retirar `app/ponto/services/espelho.py:1397-1400` resulta em +8/-18 na redução, +149/-58 na obra, líquido 91. A métrica específica do teto [nao verificado].
- F6 identifica-se com esta obra `app/folha/tests/test_falta_coberta_por_abono.py:1,167-178`. Histórico Git [nao verificado].
- O ajuste de F6 troca as expectativas das linhas 178, 183 e 185, acrescenta duas linhas de captura do resultado com a competência guardada antes de 181 e uma linha afirmando ausência de ambas as datas abonadas em `datas_falta`. São +6/-3, levando o arquivo de 275 a 278 linhas. Outros testes alterados pela obra [nao verificado]. [nao verificado]
- A redução por substituição cabe na decisão prevista em `CLAUDE.md:277-281`.

## 29/12 03:59 · sessao 10b2a7ce7c92 · - · - · origem=Ronald (tmux)

F6 (19/11–09/12): motor exclui ambas as folgas vencedoras, preservando 13 dias × 480 min = 104h. Datas restantes: 19, 23–27 e 30/11; 1–4 e 7–8/12. O candidato mantém essa conta. `app/folha/tests/test_falta_coberta_por_abono.py:39-44,169-185`, `app/ponto/services/efeito_ausencia.py:53-65`, `app/ponto/motor_calculo_v2.py:3024-3047`.

20/11 e 09/12 continuam abonados, ausentes de `datas_falta` e contribuindo zero ao total do motor. A recomposição atual incorretamente exige `[19/11,20/11]`, 15,33h e acréscimo à palavra histórica. `app/folha/tests/test_falta_coberta_por_abono.py:183-185`, `app/ponto/services/dia_decidido.py:398-399,483-486`.

Em x_3, 18/11 e 09/12 também contribuem zero ao cartão livre antes e após o candidato. Na folha, 440+440 passam a 440+0. O total integral da janela x_3 permanece [nao verificado].

Multiplicidade do primeiro cenário F6: motor `[09/12,11/12]`, 16h, enquanto a folha tem `[09/12,11/12,11/12]`, 1.400 minutos. `app/folha/tests/test_falta_coberta_por_abono.py:174-178`, `app/ponto/motor_calculo_v2.py:3024-3047`.

Conferência estática, execução [nao verificado].

## 29/12 03:59 · sessao 677eb2cc58f6 · - · - · origem=Ronald (tmux)

Q4. Com fechamento, `_comp` já usa datas filtradas e horas do recálculo mensal; cartão:337,365,87,101,110; fechamento.py:1182-1184,1289,2278-2285.

Na lavratura parcial, as datas já vêm filtradas e as horas da soma do DiaPago; cartão:342-350,429-438; dia_pago.py:836-873. Após relavratura bem-sucedida, o mapa filtrado alimenta o DiaPago; fechamento.py:1470-1475; dia_pago.py:292-295. A execução dessa relavratura está [nao verificado].

O candidato dispensa alterações nesses caminhos, condicionado à relavratura prevista no corte. Se inexistirem fechamento e lavratura, permanece a apuração do motor, sob rótulo `sem apuracao ainda`; cartão:382-398. F6 comprova somente a lista financeira da rescisão, sem verificar suas horas parciais; test_falta_coberta_por_abono.py:188-191, rescisao.py:128.

## 29/12 03:57 · sessao 18d0769c0212 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: mesma classe sim | decisao b | proximo: encerrar e encaminhar os dois dias da 12 ao DP | onde: CLAUDE.md:280

**1. Mesma classe: sim.** Divergência da conta e da palavra no cartão livre.

- x_2: «Cartão livre perde a multiplicidade» e «A palavra do dia ainda pode omitir desconto». `x_2_leitura_anterior.md:5,11`
- x_3: «Alteração de dia histórico no cartão livre». A recomposição introduzida pela obra altera também o passado. `x_3_leitura_de_agora.md:3-7`

**2. Impacto em produção**

| Competência | Pessoas com falta sobreposta | Dias | Minutos |
|---|---:|---:|---:|
| 11/2026 | 4 | 5 | 2.340 |
| 12/2026 | 2 | 2 | 1.100 |

Fonte: `x_7_conta_em_producao.txt:4-34`.

- Interseção entre as duas listas: **0 pessoas**. Na 12, os números são 991 e 1034. Na 11, 43, 987, 992 e 137. `x_7_conta_em_producao.txt:4,18-23,29-30`
- Incidência produtiva do bloqueio específico nos cartões emitidos: [nao verificado].

**3. Redução incompleta.** x_4 mandou expressamente retirar a generalização por `alcancados`, `so_motor` e o acréscimo histórico. Os três permanecem. `x_4_decisao_que_mandou_reduzir.md:20`, `app/relatorios/cartao_pela_celula.py:441-450`, `app/ponto/services/espelho.py:1397-1400`.

Concordo que concluir a retirada já decidida constitui cumprimento da redução autorizada, sem consumir nova volta, desde que satisfaça os bloqueios obrigatórios. `CLAUDE.md:166-170,231-235,277-281`.

**4. DECIDIDO PELA LEI — opção (b) | contestável.**

A retirada pura apresenta dois impedimentos:

- Retirar `espelho.py:1397-1400` e `cartao_pela_celula.py:448-450` corrige a palavra, mas mantém os 440 minutos históricos indevidamente introduzidos pela recomposição. `app/relatorios/cartao_pela_celula.py:337,444-447`
- Retirar integralmente `cartao_pela_celula.py:439-452` elimina essa recomposição, porém reabre a multiplicidade. O motor conta dias únicos, enquanto F6 exige três parcelas em dois dias descontáveis. `app/ponto/motor_calculo_v2.py:3024-3047`, `app/folha/tests/test_falta_coberta_por_abono.py:174-178`

F6 exige que 20/11 conserve a palavra de folga e contribuição zero no cartão histórico, enquanto 09/12 deixa de descontar. A recomposição atual não possui a separação necessária entre essas duas contas. `app/ponto/services/efeito_ausencia.py:53-60`, `app/folha/tests/test_falta_coberta_por_abono.py:179-185`.

Com o teto consumido, não identifiquei retirada exclusiva de linhas que satisfaça simultaneamente as duas condições. A saída autorizada é encerrar e encaminhar ao DP os **440 + 660 minutos** da 12. `CLAUDE.md:270-281`, `x_7_conta_em_producao.txt:29-30`.

Identidade Git da cópia e execução dos testes: [nao verificado]. [nao verificado]

## 29/12 03:57 · sessao 0d45fc00fb76 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 6, médias 17, baixas 2, fora do teto 1 | proximo: eixo 2, segurança | onde: app/ponto/services/fechamento.py:1366

**ESMERIL-V2 — Eixo 1 de 8 — Estrutura Python**

Aval conferido com `app/docs/CORTES.md:3662`, `CLAUDE.md:327` e `.claude/skills/codex-e-agentes/SKILL.md:17`.

A medição estática abrangeu 827 módulos de produto e 6.440 declarações de função, sem erro de análise sintática. Foram identificados 2.878 arquivos de teste. As linhas das funções foram contadas pela AST, incluindo comentários e docstrings entre o início e o fim da declaração. [nao verificado]

Os 25 achados abaixo consolidam ocorrências do mesmo tipo, preservando os dois rankings de 12 maiores, os cinco comentários e os dez testes solicitados. [nao verificado]

## ACHADOS

| Nº | Gravidade | Arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `app/ponto/services/fechamento.py:1366` | Captura qualquer exceção na montagem da grade e prossegue atribuindo `None` a seis campos do fechamento, antes da persistência em `:1398`. | Preservar os dados mensais diante de falha técnica. | sem dona |
| 2 | Alta | `app/ponto/motor_calculo_v2.py:42` | Falha na consulta de feriado vira `False` silenciosamente, afetando a decisão da dobra em `:1048`. | Preservar a classificação correta da rubrica. | sem dona |
| 3 | Alta | `app/ponto/motor_calculo_v2.py:1645` | Falha na leitura da empresa vira ausência de configuração e permite dispensar a janela de HE em `:1709`. | Evitar decisão de pagamento sem conhecer o cadastro. | sem dona |
| 4 | Alta | `app/colaboradores/views.py:1385` | A guarda de coerência empresa/posto engole exceções e segue para a criação do colaborador em `:1415`. | Preservar a coerência cadastral e o vínculo empresarial. | sem dona |
| 5 | Alta | `app/ponto/motor_calculo_v2.py:1065` e `app/ponto/services/fechamento.py:1048`, `:1094` | Derivação do dia civil paralela à autoridade `app/ponto/turnos.py:3041`. A herança pelo vão de seis horas permanece no motor em `:2839`. | Evitar atribuir rubricas à jornada ou competência errada. | DIA-DA-BATIDA-JUIZ-UNICO (`app/docs/BACKLOG.md:1950`), O280 (`:1784`) e VAO-DA-JORNADA-JUIZ (`:2443`). |
| 6 | Alta | `app/api/views.py:1459` e `app/ponto/services/espelho.py:467` | Exceção ao ler `DiaPago` vira dicionário vazio. A API pode exibir a conta do motor em `app/api/views.py:1526`, confundindo falha de leitura com ausência de lavratura. | Preservar a autoridade do dinheiro lavrado, conforme L-095 (`app/docs/LEIS.md:115`). | O-DIA-PAGO S3 (`app/docs/BACKLOG.md:1296`), registrada como fechada, com risco residual. |
| 7 | Média | `app/folha/porta_export.py:410` | Falha na consulta de competências exportadas vira lista vazia, alterando o universo da medição dos contadores. | Confiabilidade da medição anterior à exportação. | sem dona |
| 8 | Média | `app/chamados/management/commands/arquivar_competencia_encerrada.py:178` e `app/colaboradores/views.py:616` | Repetem cálculo e limitação do dia de corte da competência, cuja autoridade está em `app/ponto/janelas.py:36`, `:49`. Pendência reconhecida em `app/core/juizes.py:515`. | Uma interpretação da competência para cadastros e relatórios. | sem dona |
| 9 | Média | `app/colaboradores/views.py:2960` | `painel_situacional` executa `.exists()` individualmente para colaboradores excluídos pela vigência, mesmo dispondo de alimentação em lote. | Reduzir consultas proporcionais à quantidade de colaboradores. | O113 (`app/docs/BACKLOG.md:1436`). |
| 10 | Média | `app/api/views.py:1213` | Até 24 holerites têm suas assinaturas consultadas individualmente. A relação está em `app/holerite/models.py:193`. | Carregamento conjunto e menor latência do aplicativo. | sem dona |
| 11 | Média | `app/relatorios/views.py:905`<br>`app/ponto/services/espelho.py:1348`<br>`app/templates/chamados/partials/modal_fio.html:412` | Consultas por elemento em três leitores. Contagem por posto, cálculo do previsto por dia (`app/escala/utils.py:2455`) e contagem de respostas por disputa (`app/chamados/templatetags/chamados_tags.py:253`). | Alimentação em lote, inclusive antes da renderização do template. | ESMERIL-V2, complemento CHECK-DE-TELA (`app/docs/BACKLOG.md:1966`). |
| 12 | Média | `app/ponto/services/espelho.py:1224`, `:1249`, `:479`, `:1372` | Leitor importa apuração do módulo escritor do fechamento, reapura rubricas e posteriormente pode substituí-las pelo gravado. | Evitar apuração descartada e explicitar a leitura do dinheiro. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 13 | Média | `app/chamados/reconciliador.py:2020` ↔ `app/chamados/services/fio.py:1403`<br>`app/folha/retrato_folha.py:87` ↔ `app/folha/views.py:142` | Dois ciclos de dependência contornados por imports locais. O segundo obriga um serviço a buscar um mapa de rótulos na camada de views. | Dependências previsíveis e módulos importáveis isoladamente. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 14 | Média | `app/ponto/services/fechamento.py:654`<br>`app/ponto/motor_calculo_v2.py:2690`<br>`app/folha/porta_export.py:378` | **Funções gigantes, posições 2, 8 e 11.** `recalcular_fechamento_mes` — **981 linhas**, guarda, alimentação, apuração, lavratura e persistência.<br>`calcular_mes` — **498**, pareamento, dia da jornada, cadastro e rubricas.<br>`medir` — **413**, comparações, validações e contadores da exportação. | Tornar os estágios financeiros verificáveis isoladamente. | O280 (`app/docs/BACKLOG.md:1784`) e ESMERIL-V2 (`:1966`). |
| 15 | Média | `app/chamados/management/commands/auditar_invariantes_chamados.py:559`<br>`app/ponto/management/commands/diff_calculador.py:62`<br>`app/ponto/management/commands/detectar_ausencias.py:61` | **Funções gigantes, posições 1, 6 e 12.** Respectivamente `handle` com **1.339**, **634** e **403 linhas**. Misturam consultas, classificação, exceções justificadas, contadores e apresentação. O terceiro também emite cobranças. | Testar cada verificação e cada estágio do comando separadamente. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 16 | Média | `app/escala/utils.py:1409`<br>`app/colaboradores/services/calendario.py:365`<br>`app/ponto/services/espelho.py:412` | **Funções gigantes, posições 4, 5 e 7.** `montar_grade_prevista_periodo_por_turno` — **857 linhas**, alimentação, pareamento e projeção.<br>`contexto_calendario` — **692**, janela, consultas, estado do dia e apresentação.<br>`montar_dias` — **557**, grade, ausências, dinheiro e resumo. | Simplificar a verificação de cada transformação dos dados de tela. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 17 | Média | `app/ponto/services/cartorio.py:1288` | **3ª maior função.** `_julgar_colab_corpo`, **979 linhas**, concentra guardas, alimentação, classificação, lavratura, emissão e fechamento. | Isolar as decisões e tornar mais localizadas as provas de escrita. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 18 | Média | `app/api/views_core.py:387`<br>`app/api/views.py:407` | **Funções gigantes, posições 9 e 10.** Duas implementações de `api_bater_ponto`, com **425** e **420 linhas**. Ambas concentram identificação, validações, anomalias, registro, geofence e resposta. As duas têm rota em `app/api/urls_core.py:14` e `app/api/urls.py:67`. | Reduzir a manutenção duplicada do fluxo de registro. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 19 | Média | `app/chamados/models.py:41`, `:2872`<br>`app/chamados/juizes.py:53`, `:2145`<br>`app/chamados/services/fio.py:336`<br>`app/chamados/services/materializacao.py:140` | **Módulos gigantes, posições 1, 7, 8 e 9.** `models.py` — **5.817 linhas**, 8 assuntos, primeiro candidato à extração são as exceções de domínio.<br>`juizes.py` — **3.029**, 7 assuntos, classificação de respostas por delta.<br>`fio.py` — **2.871**, 5 assuntos, montagem dos cartões.<br>`materializacao.py` — **2.634**, 6 assuntos, predicados de pareamento de intervalo. | Diminuir o acoplamento entre ciclo de vida, identidade, leitura e materialização. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 20 | Média | `app/ponto/motor_calculo_v2.py:82`<br>`app/ponto/turnos.py:2616`<br>`app/ponto/services/cartorio.py:2365`<br>`app/escala/utils.py:28` | **Módulos gigantes, posições 2, 4, 10 e 11.** `motor_calculo_v2` — **4.200 linhas**, 6 assuntos, cálculo noturno.<br>`turnos` — **3.593**, 7 assuntos, cobertura de ausências.<br>`cartorio` — **2.566**, 6 assuntos, contadores.<br>`escala/utils` — **2.545**, 6 assuntos, leitura do DNA. | Fronteiras menores entre cálculo, cobertura, julgamento e projeção. | O280 (`app/docs/BACKLOG.md:1784`) e ESMERIL-V2 (`:1966`). |
| 21 | Média | `app/ponto/views.py:1982`<br>`app/colaboradores/views.py:3401`<br>`app/api/views.py:1199` | **Módulos gigantes, posições 3, 5 e 6.** `ponto/views` — **3.748 linhas**, 9 assuntos, inscrições de notificações.<br>`colaboradores/views` — **3.538**, 8 assuntos, geocodificação.<br>`api/views` — **3.147**, 10 assuntos, holerites. | Reduzir a extensão das views e localizar responsabilidades por funcionalidade. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 22 | Média | `app/config/crons.py:326`, `:848`, `:1963`, `:2119`, `:2179` | **12º maior módulo, 2.533 linhas.** Seis assuntos: duração, horários, catálogo, exclusões, encadeamento e apresentação dos agendamentos. Primeiro candidato à extração é a apresentação. | Facilitar a inspeção do calendário operacional. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 23 | Média | Dez sítios detalhados abaixo. | Testes dependem do relógio real ou da representação textual da implementação. | Detectar regressões pela regra e pelo comportamento efetivo. | SELO-SEM-RELOGIO-JULGA-ARQUIVO (`app/docs/BACKLOG.md:2329`), INVENTARIO-SECAO-TESTES (`:2452`) e ESMERIL-V2 (`:1966`). |
| 24 | Baixa | `app/ponto/services/vigia_ausencia.py:284`<br>`app/folha/retrato_folha.py:1682`<br>`app/core/views_ia.py:236`, `:275`<br>`app/pautas/semanal.py:103` | Cinco funções órfãs na busca estática. `_empresa_do_dp`, `_colab_da_frase`, `_periodo_do_colab` e `_detalhe_util` têm somente a definição localizada. `retratos_desatualizados` tem chamadores em testes, como `app/folha/tests/test_frescor_do_retrato.py:122`, e nenhum de produto localizado. | Retirar caminhos sem uso e reduzir o código a compreender. | ESMERIL-7-ACHADOS (`app/docs/BACKLOG.md:1942`), R3-RETRATOS-DESATUALIZADOS-ORFAO (`:2682`), demais sem dona. |
| 25 | Baixa | Cinco sítios detalhados abaixo. | Comentários-arqueologia misturam o contrato vigente com relatos extensos de incidentes e tentativas anteriores. | Código legível para quem chega, com histórico preservado em seu registro apropriado. | ESMERIL-V2, complemento ACABAMENTO (`app/docs/BACKLOG.md:1966`). |

As quantidades de assuntos dos módulos são uma classificação qualitativa desta revisão. A preservação do comportamento nas extrações propostas permanece [nao verificado].

### Detalhamento do achado 23 — Dez testes frágeis [nao verificado]

| Arquivo:linha | Fragilidade |
|---|---|
| `app/core/tests/test_selo_teste_sem_relogio.py:32` | Uma ocorrência textual de congelamento do relógio pode absolver todos os testes do arquivo. |
| `app/ponto/tests/test_furos_sem_cobranca_portas.py:17` | Pode pular cinco testes conforme a competência corrente. |
| `app/ponto/tests/test_furo_parcial_sem_cobranca.py:208` | Pode pular três testes conforme o calendário. |
| `app/ponto/tests/test_furo_cobranca_morta_reabre.py:108` | O teste pode ser pulado em função da data real. |
| `app/chamados/tests/test_selo_resolucao_um_escritor.py:80`, `:142` | Lista de exceções identifica escritas por número de linha literal. |
| `app/chamados/tests/test_placar_equipe_staff.py:33` | Exige duas ocorrências de marcador em comentários do produto. |
| `app/core/tests/test_relance_pega.py:32` | Verifica uma frase sobre o teto sem medir o contador correspondente. |
| `app/ponto/tests/test_guardas_par_relampago.py:105` | Exige uma frase na docstring sem verificar o efeito descrito. |
| `app/folha/tests/test_porta_do_export.py:612` | Verifica a ordem da guarda pelo índice textual de uma chamada. |
| `app/folha/tests/test_cadastro_zero_com_batida.py:161` | Verifica precedência pela primeira menção textual de dois rótulos. |

### Detalhamento do achado 25 — Cinco comentários-arqueologia

| Arquivo:linha | Conteúdo histórico |
|---|---|
| `app/core/juizes.py:523–627` | Sucessivas baixas de pendências, placares e referências a medições. |
| `app/config/crons.py:608–661` | Histórico de colisões de horários e pesos medidos. |
| `app/ponto/services/cartorio.py:1920–1971` | Falhas anteriores do ressuscitador e respectivas exceções. |
| `app/ponto/services/dia_decidido.py:277–345` | Histórico de incidentes misturado ao contrato da função. |
| `app/ponto/juiz_batida.py:22–55` | Casos, medições e ocorrências antigas da frota. |

**Estimativa estática:** dos 29.510 comentários identificados, uma heurística baseada em marcadores de incidentes, avais, datas e voltas encontrou 1.585 blocos de comentários suspeitos, abrangendo 12.125 linhas, além de 1.039 docstrings suspeitas. Total estimado de **2.624 blocos**. A classificação semântica integral desse universo permanece [nao verificado].

### Fora do teto

Um achado adicional de teste frágil, de gravidade média, em `app/inteligencia/tests/test_t42_calculadores_celula.py:33`, que verifica a ausência de uma palavra no código-fonte como aproximação da ausência de consultas ao banco.

## PARA ADR

- **Domínio em português** — preserva a correspondência entre a terminologia operacional e as entidades de negócio. `app/ponto/services/cartorio.py:1015`.
- **Jargão da casa** — juiz, ata, cartório e lavratura possuem significado arquitetural que merece referência central. `app/docs/ADR/0002-celula-e-o-dia.md:12`.
- **Monolito modular Django** — concentração das rotas por domínio na aplicação principal. `app/config/urls.py:26`.
- **Comentários em português** — idioma consistente com o vocabulário do domínio. `app/escala/utils.py:1409`.
- **Piramide dos juízes** — escolha explícita de organização das autoridades, já documentada. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:30`.

O motivo histórico das escolhas sem ADR identificado permanece [nao verificado].

## NÃO LIDO

| Escopo | Motivo |
|---|---|
| Todas as funções fora das ocorrências selecionadas | Medição sintática realizada, leitura semântica integral pendente. |
| Demais capturas largas e regras repetidas | Cobertura estática parcial. Total restante [nao verificado]. |
| Grafo completo de dependências e imports dinâmicos | Rastreamento direcionado aos ciclos identificados. |
| Total de código morto | Busca de referências, aliases, rotas, templates, comandos e crons restrita aos candidatos examinados. |
| Todos os métodos dos 2.878 arquivos de teste | Seleção direcionada aos exemplos de fragilidade. | [nao verificado]
| Consultas SQL executadas, impacto financeiro e latência em produção | Ausência de acesso ao banco e aos logs. |
| Execução dos testes e equivalência comportamental das extrações | Trabalho autorizado exclusivamente para leitura. | [nao verificado]

A dívida dos 23 lugares permanece registrada com seus destinos nas linhas `app/docs/BACKLOG.md:1950` e `:1784`. A VAO-DA-JORNADA-JUIZ aguarda decisão posterior à revisão, conforme `app/docs/BACKLOG.md:2443`.

Nenhum arquivo criado, editado ou apagado.

## 29/12 03:55 · sessao f8bd95572a82 · - · - · origem=Ronald (tmux)

Itens 8 e 9 entregues ao principal, com 5 exemplos de comentário-arqueologia, estimativa por AST/tokenize e 10 testes frágeis referenciados. [nao verificado]

A estimativa encontrou 2.623 blocos suspeitos em 824 arquivos. A classificação semântica integral e a execução da suíte permanecem [nao verificado]. [nao verificado]

## 29/12 03:54 · sessao 648fb6922668 · - · - · origem=Ronald (tmux)

Oito achados confirmados por leitura estática, para consolidação:

| Gravidade | Arquivo:linha | Achado e ganho | Dona |
|---|---|---|---|
| Alta | app/ponto/services/fechamento.py:1366 | Captura qualquer exceção e segue zerando para `None` seis campos do mensal antes da persistência. Distinguir falha de ausência legítima preserva dados e diagnóstico. | sem dona |
| Alta | app/colaboradores/views.py:1385 | Silencia falhas da validação empresa/posto e segue à criação do colaborador. A recusa explícita preserva a coerência cadastral. | sem dona |
| Alta | app/ponto/motor_calculo_v2.py:42 | Falha no juiz de feriado vira `False` silenciosamente. Distinguir indisponibilidade de feriado inexistente protege rubricas. | sem dona |
| Alta | app/ponto/motor_calculo_v2.py:1645 | Falha ao consultar empresa vira ausência de configuração, dispensando a janela de HE em :1709–1711. A falha explícita protege a decisão de folha. | sem dona |
| Alta | app/ponto/motor_calculo_v2.py:1065; app/ponto/services/fechamento.py:1048,1094 | Derivam dia civil paralelamente ao juiz de app/ponto/turnos.py:3041. Centralizar evita imputação ao dia incorreto. | DIA-DA-BATIDA-JUIZ-UNICO, app/docs/BACKLOG.md:1950, destino O280, :1784 |
| Média | app/folha/porta_export.py:410 | Falha na leitura da situação da competência vira lista vazia e altera o universo dos contadores. A resposta explícita preserva a integridade da medição. | sem dona |
| Média | app/api/views.py:1213 | A assinatura de até 24 holerites é carregada individualmente, sem `select_related`. A carga conjunta reduz consultas. Relação em app/holerite/models.py:193. | sem dona |
| Média | app/chamados/management/commands/arquivar_competencia_encerrada.py:178; app/colaboradores/views.py:616 | Replicam a regra de competência e seu clamp, cuja autoridade está em app/ponto/janelas.py:36,49. Centralizar mantém relatórios coerentes. Pendentes registrados em app/core/juizes.py:515–517. | sem dona |

**Não lido:** demais capturas largas, consultas indiretas, outras famílias de juízes e caminhos integrais de leitura L-095. Total de candidatos restantes e ocorrência em produção [nao verificado].

A VAO-DA-JORNADA-JUIZ está registrada em app/docs/BACKLOG.md:2443. O comparador de seis horas em app/ponto/motor_calculo_v2.py:2839 está na dívida da DIA. Segundo comparador correspondente [nao verificado].

## 29/12 03:54 · sessao bc6c741a48fd · - · - · origem=Ronald (tmux)

Cobertura dos itens 5–7 concluída por rastreamento estático.

- **Alta, potencial**: `app/api/views.py:1459` e `app/ponto/services/espelho.py:467` convertem falha na consulta da lavratura em ausência de dados. A API pode exibir a conta do motor (`app/api/views.py:1526`, `app/ponto/services/espelho.py:135`). Dona `O-DIA-PAGO S3` (`app/docs/BACKLOG.md:1296`). Ocorrência em produção [nao verificado].
- **Média**: consultas dentro dos laços em `app/colaboradores/views.py:2960`, `app/relatorios/views.py:905`, `app/ponto/services/espelho.py:1348` e `app/templates/chamados/partials/modal_fio.html:412`. Donas `O113` (`app/docs/BACKLOG.md:1436`) para o situacional, `ESMERIL-V2` (`app/docs/BACKLOG.md:1966`) para os demais.
- **Média**: dependências circulares em `app/chamados/reconciliador.py:2020` ↔ `app/chamados/services/fio.py:1403` e `app/folha/retrato_folha.py:87` ↔ `app/folha/views.py:142`. Dona `ESMERIL-V2` (`app/docs/BACKLOG.md:1966`).
- **Baixa**: `_empresa_do_dp` sem referência além da definição (`app/ponto/services/vigia_ausencia.py:284`), dona `ESMERIL-7-ACHADOS` (`app/docs/BACKLOG.md:1942`).
- **Baixa**: `retratos_desatualizados` sem chamador de produto, preservado em testes (`app/folha/retrato_folha.py:1682`, `app/folha/tests/test_frescor_do_retrato.py:122`). Dona `R3-RETRATOS-DESATUALIZADOS-ORFAO` (`app/docs/BACKLOG.md:2682`).
- **Baixa**: funções auxiliares sem referências em `app/core/views_ia.py:236`, `app/core/views_ia.py:275` e `app/pautas/semanal.py:103`. Sem dona específica localizada.

Não lido integralmente: grafo de imports dinâmicos, consultas indiretas em todos os leitores e total de símbolos órfãos. Efeitos em produção [nao verificado].

## 29/12 03:53 · sessao f44f7c4c543e · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit 1d8d1073bf7f407c77dab5dbc18399d531cb677d | proximo: decisão do laço pelo teto consumido | onde: app/ponto/services/espelho.py:1400

### Bloqueio — Alteração de dia histórico no cartão livre

- **Reprodução:** numa empresa com corte dia 21, lançar falta de 440 minutos seguida de folga em 18/11 e novamente em 09/12. Emitir cartão avulso abrangendo ambos os dias. As portas admitem essa sequência. app/ponto/views.py:2583, app/ponto/precedencia.py:136, app/relatorios/views.py:1160
- A retirada da falta de dezembro ativa a recomposição dos totais, inclui a falta histórica e acrescenta `· Falta (desconta)` à palavra de novembro. Isso altera a apresentação histórica por causa da obra. app/relatorios/cartao_pela_celula.py:439-451, app/ponto/services/espelho.py:1397-1400
- **RED:** estender F6 comparando a palavra e a presença do dia histórico em `datas_falta` antes e depois da ativação da regra. Ambas devem permanecer iguais. O teste atual exige justamente o acréscimo histórico. app/folha/tests/test_falta_coberta_por_abono.py:179-185

### Respostas ao corte

1. **Redução incompleta.** A multiplicidade foi recuperada e a palavra rateada ganhou vigência. O acréscimo histórico que x_3 mandou retirar permanece. app/relatorios/cartao_pela_celula.py:439-451, app/ponto/services/dia_decidido.py:555-558
2. **Caso de origem correto pela leitura.** A falta integralmente abonada sai dos minutos, das datas do TXT e dos totais do espelho. F1 contempla as quatro saídas. app/folha/export.py:151-160,199-202,903-907, app/folha/tests/test_falta_coberta_por_abono.py:71-95
3. **Passado protegido na conta financeira.** O cartão de período misto viola essa proteção na apresentação, conforme o bloqueio. app/folha/export.py:130-136, app/ponto/services/espelho.py:1400
4. **Falta sem abono integral continua descontando.** O filtro exige falta aprovada, dia alcançado e cobertura abonadora integral. app/folha/export.py:151-160, app/ponto/turnos.py:2817-2834
5. **Exceção por empresa funciona na conta financeira**, quando preenchida. O mesmo bloqueio histórico pode atingir dezembro protegido se o cartão incluir uma falta retirada em janeiro. app/folha/export.py:127-136, app/folha/tests/test_falta_coberta_por_abono.py:161-165, app/relatorios/cartao_pela_celula.py:448-451

### Fila — 5 itens

1. **ESMERIL/DP:** divergências preexistentes de multiplicidade, abono parcial e palavra da ausência vencedora. app/ponto/motor_calculo_v2.py:3038, app/ponto/services/dia_decidido.py:485
2. **Construtor:** reforçar provas de atestado integral e exceção por empresa em todos os leitores. app/folha/tests/test_falta_coberta_por_abono.py:71,161
3. **Inteligência:** alertas antigos e desempate do ranking [nao verificado]. app/inteligencia/management/commands/gerar_alertas.py:22, app/inteligencia/views.py:16-27
4. **Desempenho:** custo da recomposição do cartão livre em escala de frota [nao verificado]. app/relatorios/cartao_pela_celula.py:446
5. **DP/Resolver:** concordância da gaveta após relavratura [nao verificado]. app/chamados/services/resolver.py:356

A reprodução do bloqueio usa duas faltas independentes. Nenhum registro precisa atravessar competências. A ausência desse cruzamento no dado raspado, portanto, não elimina o defeito do recorte misto. app/relatorios/cartao_pela_celula.py:439-451

Incidência efetiva desse bloqueio em produção, medida final da sonda e identidade Git da cópia [nao verificado]. Leitura exclusivamente estática.

## 29/12 03:50 · sessao 8089366d4724 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 0, teste +1 | proximo: Code certificar R1 | onde: app/static/js/contas-setores.js:2

**Cura:** a detecção inclui todos os formulários POST e o bloqueio exige `data-confirmar`. O filtro GET fica fora. `app/static/js/contas-setores.js:2-5`

**R1:** verifica gravação em curso, ausência de confirmação, aviso e novo envio após o assentamento. A sequência esperada ganha `pracas`. `app/core/tests/test_smoke_contas_setores.py:331-339,459`

**Mutante:** trocar exclusivamente `form[hx-post]` por `form[data-confirmar]` na linha 2 do JS. A queda esperada é «Confirmação durante a gravação de praças», na linha 333 do smoke. [nao verificado]

Diff e sintaxe Python conferidos. Nenhuma asserção removida. Suíte, RED e mutante aguardam execução pelo Code. [nao verificado] [nao verificado]

## 29/12 03:44 · sessao d33de596f802 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe sim | decisao a | proximo: corrigir seletor e repetir prova | onde: app/static/js/contas-setores.js:2-3

**1. Mesma classe? Sim.**

- Primeira leitura: «O segundo envio é descartado pela sincronização `drop`». x_1_primeira_leitura.md:7.
- Releitura: «seu envio é descartado pelo `drop`, sem aviso». x_2_releitura.md:11.
- Permanece a perda silenciosa de um ato confirmado.

**2. Quanto afeta?** Somente superusuário ativo alcança a sequência. `app/core/views_contas_setores.py:105-122,578-585`, `app/colaboradores/mixins.py:334-347`.
- Praças grava normalmente. Cobrir desaparece antes de chegar ao escritor, deixando a configuração pretendida incompleta. `app/core/views_contas_setores.py:613-623`, `app/templates/core/config/_contas_setores_conta.html:25-27`.
- A cobertura ainda está em sombra. Colaboradores, dias e minutos efetivamente afetados em produção [nao verificado]. `app/colaboradores/queries.py:114-116`.

**3. Segura o pouso? Sim.** O corte exige cobertura e trilha. x_6 mantém os critérios dos avais anteriores. `app/docs/CORTES.md:2890-2891`, x_6_corte_uac_na_frente.txt:7.
- x_4 remete ao contrato, cuja lista completa de bloqueios está [nao verificado]. x_4_pedido_do_bloco.md:5.
- Manda o PRINCIPIO, que bloqueia bug provado no caminho da fatia, independentemente do impacto financeiro. `CLAUDE.md:162-171`.

**4. Teto.** x_5 estabelece duas voltas para a fatia Tela. x_6 divide os pousos e conserva os tetos. `app/docs/CORTES.md:2891`, x_6_corte_uac_na_frente.txt:6-7.
- x_4 informa teto de linhas, sem fixar voltas. x_4_pedido_do_bloco.md:10.
- A única volta demonstrada de T2 não esgota duas. Consumo anterior de T1 e eventual teto específico de T2 [nao verificado].

**5. Decisão a — continuar.** A correção cabe no escopo e no PRINCIPIO. `CLAUDE.md:231-235,277-281`.
- Na linha 2, usar `:is(#contas-setores, #drawer-geral) form[hx-post]`. A linha 3 permanece. Procurar qualquer formulário prenderia também a leitura GET disparada pelo filtro. `app/templates/core/config/contas_setores.html:95-99`.
- Prova: substituir as quatro linhas 331-334 do smoke por cinco: função que preenche e envia Cobrir; envio de praças seguido imediatamente de Cobrir; conferência de gravação em curso, ausência de modal e aviso; espera da troca da gaveta; novo envio e confirmação.
- A praça existente já permite gravação real. Acrescentar `pracas` à sequência esperada na linha 458. Conservam-se todas as conferências anteriores, com saldo líquido de uma linha. `app/core/tests/test_smoke_contas_setores.py:331-338,458-472`, `app/colaboradores/services/contas_setores.py:320-327`.
- Total estimado pelo saldo informado: 507/540 linhas. Contagem final e prova executada [nao verificado].

## 29/12 03:36 · sessao 2b1c962650d2 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: pronto | produto 216 de 220, teste 208 de 210, estimados [nao verificado] | perguntas de lei: 0 | onde: app/core/views_gestao_campo.py:38-52

- A conta de campo ativa já é a autoridade de `gestao_campo`. A permissão antiga dada manualmente deixou de conceder acesso. `app/colaboradores/mixins.py:348-364`.
- `recorte_gestao_campo` já reúne ligação de campo vigente, conta ativa, donos efetivos dos postos e colaboradores ativos. `app/colaboradores/services/estrutura.py:349-357`.
- Postos e seu detalhe já têm portão, recorte, busca, equipe, escala, turno aberto e proteção contra gravação. `app/core/views_gestao_campo.py:11-52`.
- Falta tornar o integrante da equipe um link para Pessoa. `app/templates/core/gestao_campo.html:12-19`.
- A ficha, o relógio do dia, as batidas retratadas e a distância GPS têm leitores existentes. `app/colaboradores/services/ficha.py:267-272`, `app/chamados/services/resolver.py:344-390`.
- A tarefa tem uma face por pergunta que recebe somente as perguntas autorizadas, com zero escritores. `app/chamados/services/tarefa_do_dia.py:504-518`.
- Chegada, exibição, resposta e validação têm fontes distintas e leitores existentes. `app/chamados/services/pergunta_no_aparelho.py:59-88`, `app/chamados/services/apresentacao_resposta.py:18-41`.
- O calendário tem janela personalizada, mês civil, navegação e marcas de chamados. Falta permitir que essas marcas recebam o universo autorizado. `app/colaboradores/services/calendario.py:365-425,641-662,1032-1056`.
- O fio completo e o histórico existem. Seus textos e objetos precisam de projeção restrita para esta tela. `app/chamados/services/fio.py:576-601`, `app/chamados/services/historico.py:69-117`.
- Os testes da fatia 1 já oferecem contas CAMPO, dois supervisores, login pelo aplicativo, fiscalização SQL e navegador a 375 px. `app/core/tests/test_gestao_campo.py:39-45,168-274`.
- Falta implementar as portas Pessoa, dia, mês e histórico, a apresentação de leitura e as provas específicas de sigilo. `app/core/urls.py:26-27`.

=== PEDIDO

PAPEL: construir

# FATIA 2/3 — Pessoa, Hoje e No tempo

OBRA: GESTAO-DE-CAMPO-CELULAR.

APETITE: uma chamada de até 32 minutos, teto de 220 linhas de produto e 210 linhas de teste, contando somente adições. Uma volta depois da primeira leitura do verificador, conforme x_1. `CLAUDE.md:277-281`. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: em dados de teste, 28/12/2026, competência 01/2027, dois supervisores com contas CAMPO ativas, postos distintos e 100 pessoas. Um supervisor também trabalha no próprio posto e tem chamados comuns e internos no próprio nome. Incluir turno noturno aberto, batida retratada, alerta GPS, ausência, pergunta entregue e exibida, resposta validada e caso encerrado. Cada supervisor consulta exclusivamente as pessoas do seu recorte. O próprio titular fica sem acesso aos seus chamados internos. Nenhuma gravação funcional. `app/core/tests/test_gestao_campo.py:168-262`, `app/chamados/tests/test_chamado_interno_colab.py:94`, `app/chamados/services/resolver.py:360-390`.

ARQUIVOS:

- `app/core/views_gestao_campo.py`
- `app/core/urls.py`
- `app/templates/core/gestao_campo.html`
- `app/templates/core/_gestao_campo_pessoa.html`
- `app/colaboradores/services/calendario.py`
- `app/chamados/services/fio.py`
- `app/chamados/juizes.py`
- `app/chamados/services/verbos.py`
- `app/chamados/services/raiox.py`
- `app/core/tests/test_gestao_campo.py`

Distribuição prevista do teto, estimativa estática [nao verificado].

| Produto | Adições |
|---|---:|
| Portas e projeções de leitura | 110 |
| URLs | 4 |
| Link da equipe e template Pessoa | 68 |
| Universo autorizado no calendário | 14 |
| Leitura mínima do fio | 8 |
| Carga de perguntas vigentes e encerradas | 4 |
| Parametrização do crédito por pergunta autorizada | 8 |
| **Total** | **216** |

`app/core/views_gestao_campo.py:15-52`, `app/core/urls.py:26-27`, `app/templates/core/gestao_campo.html:12-19`, `app/colaboradores/services/calendario.py:641-662`, `app/chamados/services/fio.py:576-599`, `app/chamados/juizes.py:2702-2715`, `app/chamados/services/verbos.py:30-61`, `app/chamados/services/raiox.py:72-91`.

Teste: 43 linhas de preparação, 30 de portas e recorte, 65 de conteúdo e sigilo, 45 de fiscalização SQL e consultas, 25 de cascas e navegador. Total previsto 208 [nao verificado]. Reutilizar a preparação da fatia 1. `app/core/tests/test_gestao_campo.py:39-83,168-274`.

Se exceder o teto, cortar primeiro acabamento cosmético, ícones decorativos, cartões adicionais e repetição de legendas. Preservar os campos obrigatórios, todas as recusas, projeções de sigilo e provas. Persistindo o excesso, entregar o saldo e o bloqueio do pouso. `CLAUDE.md:11-34,277-281`. [nao verificado]

leitores:

- `app/core/views_gestao_campo.py:11-19` — autorização pelo direito, carimbo e resposta sem cache.
- `app/colaboradores/mixins.py:348-364` — direito derivado da conta de campo ativa.
- `app/colaboradores/services/estrutura.py:150-165,336-357` — ligação vigente, donos e recorte.
- `app/colaboradores/services/ficha.py:79-96,117-151,219-244,267-272` — cabeçalho, escala vigente e aplicativo.
- `app/core/canal.py:19-30` — existência de canal de aviso.
- `app/ponto/turnos.py:2332,2359-2452` — turno aberto e data do turno.
- `app/chamados/services/resolver.py:344-390` — relógio, batidas, retratadas e GPS.
- `app/chamados/services/tarefa_do_dia.py:143-148,504-518,1247-1252,1300-1311` — juiz da ação exigível e responsável.
- `app/chamados/services/verbos.py:30-61`, `app/chamados/services/raiox.py:72-91,159-177` — créditos e verbos dos casos.
- `app/chamados/utils.py:40-52` — departamento responsável.
- `app/chamados/services/apresentacao_resposta.py:18-41` — resposta e validação vigentes.
- `app/chamados/services/pergunta_no_aparelho.py:59-88` — chegada e exibição.
- `app/chamados/catalogo/modulos.py:204-221`, `app/chamados/catalogo/query.py:45-64` — motivo neutro e texto canônico da pergunta.
- `app/chamados/services/janela_colab.py:49-54` — universo acessível ao titular.
- `app/chamados/services/fio.py:98-118,576-601` — âncora da pergunta e chamados da pessoa.
- `app/chamados/juizes.py:197-253,1923-1934,2702-2731` — data do fato, dono residual e perguntas.
- `app/colaboradores/services/calendario.py:353-425,641-662,775-819,945-1056` — calendário, status, marcas e navegação.
- `app/core/templatetags/hasner_filters.py:9-14` — vocabulário do status do dia.
- `app/chamados/services/historico.py:69-117,147-160,185-194` — histórico de um caso.
- `app/core/context_processors.py:194-210`, `app/templates/core/_voltar.html:1-11` — cascas e retorno.

escritores:

- Nenhum escritor funcional será chamado pelas novas portas. O portão atual, `tem_acao` e o recorte consultam sessão, cookie e banco. `app/core/views_gestao_campo.py:11-19`, `app/core/utils.py:46-65`, `app/colaboradores/mixins.py:348-364`, `app/colaboradores/services/estrutura.py:349-357`.
- `ficha_do_cabecalho` consulta cadastro, vínculos, aparelho, token, batida e canal. Manter horas, proposta e pendências desligadas pelo próprio leitor. `app/colaboradores/services/ficha.py:117-151,267-272`, `app/core/canal.py:19-30`.
- `turno_aberto_de` e `dia_da_pessoa` leem turno, grade, marcações e alertas. Chamar diretamente os serviços, sem portas de correção. `app/ponto/turnos.py:2332`, `app/chamados/services/resolver.py:360-390`.
- A face `exigencia_das_perguntas` declara zero escritores. `particionar_verbos` e `creditos_perguntas` leem a fila e as perguntas; a lavratura foi retirada da leitura. `app/chamados/services/tarefa_do_dia.py:504-518`, `app/chamados/services/verbos.py:30-61`, `app/chamados/services/raiox.py:136-144`.
- `RespostaParaTela` lê a decisão composta. Aproveitar o prefetch das decisões. `app/chamados/services/apresentacao_resposta.py:18-41`, `app/chamados/models.py:5035-5061,5161-5174`.
- `anotar_para_o_admin` anota objetos em memória e consulta registros. `registrar_chegada`, `registrar_exibicao` e `_gravar_a_primeira_vez` são os escritores proibidos nesta tela. `app/chamados/services/pergunta_no_aparelho.py:28-88`.
- `contexto_calendario` será chamado com `com_resolver_f1a=False` e `datas_em_aberto=NAO_PERGUNTADO`, dispensando a leitura destinada às ofertas de resolução. O julgamento D4 continua presente. `app/colaboradores/services/calendario.py:353-358,775-819,999-1007`.
- `chamados_do_colab`, o ramo de lista mínima do fio, `dias_do_fato`, a carga de perguntas e `historico_do_chamado` fazem leituras. O ramo mínimo termina antes da preparação dos cartões e ações. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/fio.py:576-601`, `app/chamados/juizes.py:197-253,2702-2731`, `app/chamados/services/historico.py:69-117,147-160`.
- As views existentes de detalhe e modal do fio podem marcar mensagem como lida. Nenhuma delas será utilizada para abrir Pessoa ou seu histórico. `app/chamados/views.py:250-255,305-308,993-1001`.
- O login carimbado permanece na porta existente. Admite-se somente a sessão de login, os lembretes comuns expressamente ressalvados pelo corte e o registro existente de falha de leitor. `app/core/views.py:1273-1285`, `app/docs/CORTES.md:3181`, `app/core/observ.py:73-83`.

decisoes:

- D-1. Acrescentar as portas abaixo, todas pelo mesmo portão e pela mesma view de Pessoa. `app/core/urls.py:26-27`, `app/core/views_gestao_campo.py:11-19`.

  | Endereço relativo a `/webview/gestao-campo/` | Nome |
  |---|---|
  | `pessoa/<int:pk>/` | `gestao_campo_pessoa` |
  | `pessoa/<int:pk>/dia/<int:ano>/<int:mes>/<int:dia>/` | `gestao_campo_pessoa_dia` |
  | `pessoa/<int:pk>/mes/<int:ano>/<int:mes>/` | `gestao_campo_pessoa_mes` |
  | `pessoa/<int:pk>/chamado/<int:chamado_id>/` | `gestao_campo_pessoa_chamado` |

- D-2. A entrada exige `gestao_campo_liberada(request)`, que já consulta direito e carimbo do aplicativo. `app=1` e User-Agent isolados continuam insuficientes. `app/core/views_gestao_campo.py:11-12`, `app/core/utils.py:46-65`.
- D-3. As quatro portas aceitam exclusivamente GET e HEAD. Requisição autorizada com outro método recebe 405. `app/core/views_gestao_campo.py:23-26,39-42`.
- D-4. Buscar a pessoa pelo PK dentro do queryset devolvido por `recorte_gestao_campo(request.user)`. Pessoa alheia, desligada, inexistente e acesso sem direito ou carimbo recebem o mesmo 404 genérico. `app/colaboradores/services/estrutura.py:349-357`.
- D-5. Reconsultar o recorte em cada abertura. Conta CAMPO bloqueada retira o acesso, ainda que a SUP da mesma pessoa permaneça ativa. A regra do superusuário continua subordinada ao recorte territorial. `app/colaboradores/mixins.py:348-364`, `app/core/tests/test_gestao_campo.py:110-118,208-219`.
- D-6. Construir o universo de chamados depois de autorizar a pessoa. Se `colab.usuario_id == request.user.pk`, usar `chamados_do_colab(colab)` para todas as leituras de chamados. Nenhuma lista paralela de módulos internos. `app/chamados/services/janela_colab.py:49-54`.
- D-7. Para outra pessoa autorizada, usar o universo completo do fio administrativo da pessoa, inclusive chamados internos e encerrados. A casa permite a visualização administrativa independentemente da autorização departamental para agir. `app/chamados/services/fio.py:576-595`, `app/chamados/views.py:771-792`, `app/chamados/utils.py:76-80`.
- D-8. Acrescentar ao leitor `montar_chamados_fio` entrada opcional para o queryset autorizado e modo `so_lista`. Nesse modo, retornar os chamados com célula carregada, antes do prefetch de followups e preparação dos cartões. Os consumidores atuais conservam os argumentos e resultados existentes. `app/chamados/services/fio.py:576-601`.
- D-9. O cabeçalho apresenta `ficha.colaborador.nome`, `ficha.cabecalho.lotacao`, `escala`, `telefone` e `telefone_link`. A lotação vem do cadastro atual, já autorizado. O telefone usa o `tel:+55` da casa. `app/colaboradores/services/ficha.py:223-244`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:7-9`.
- D-10. A situação do aplicativo apresenta `ficha.app.plataforma`, `ultima_batida` e `recebe_aviso`. Ausência de canal tem o significado devolvido pelo leitor, sem deduzir desinstalação. `app/colaboradores/services/ficha.py:139-151`, `app/core/canal.py:19-30`.
- D-11. Hoje usa a data local do mesmo relógio da abertura. Havendo turno aberto, seu relógio usa `turno.data_turno`, inclusive quando iniciado na véspera. Identificar a data que está sendo apresentada. `app/ponto/turnos.py:2326-2332,2359-2452`.
- D-12. Entrada, saída do intervalo, volta e saída apresentam os marcos de `dia_da_pessoa()['relogio']`, com nome, previsto, batido e falta de marcação conforme o leitor. Respeitar escalas que tenham quantidade diferente de marcos. `app/chamados/services/resolver.py:344-358,367-382`.
- D-13. As marcações efetivas vêm de `dia_da_pessoa()['batidas']`, com hora, tipo e `retratada`. Retratadas aparecem identificadas, conservando a apresentação da casa. `app/chamados/services/resolver.py:365-382`.
- D-14. A distância vem exclusivamente do campo `gps` das batidas, já composto pelo tipo e distância gravados no alerta. Quando o leitor não fornece alerta, omitir esse campo. `app/chamados/services/resolver.py:369-390`.
- D-15. Hoje apresenta os casos com fato no dia atual ou no turno aberto e os casos vivos da pessoa. A data vem de `dias_do_fato`, e a vitalidade de caso de `qs_vivos`, sempre sobre o universo autorizado. `app/chamados/juizes.py:197-253`, `app/chamados/services/painel.py:135-155`.
- D-16. O problema e o assunto apresentados vêm de `motivo_do_modulo`, com o número do caso autorizado. O catálogo já fornece os rótulos Batida, GPS, Escala, Ausência, Pedido e Outros. `app/chamados/catalogo/modulos.py:204-221`.
- D-17. Carregar as perguntas partindo dos IDs dos chamados autorizados. Parametrizar `perguntas_dos_chamados` com `so_vivas=True` por padrão, permitindo ler as encerradas para os horários históricos. Confirmar também `colaborador_id` e a pertença da âncora de `chamado_que_lista` ao universo autorizado. `app/chamados/juizes.py:2702-2731`, `app/chamados/services/fio.py:98-118`.
- D-18. Mostrar a pergunta de marco pelo texto canônico de `texto_pergunta_com_data` e `instancia_do_motivo`. Para os demais textos, admitir somente os enunciados seguros já fixados no catálogo. `em_ferias` e perguntas de ausência recebem o rótulo neutro Ausência. Perguntas sem enunciado seguro aparecem identificadas como Pergunta, com a data disponível. Nenhum conteúdo de `p.pergunta` ou `p.opcoes` será entregue ao template. `app/chamados/catalogo/perguntas.py:34-138`, `app/chamados/catalogo/query.py:45-64`, `app/chamados/services/declaracao_texto.py:46-61`, `app/chamados/models.py:3031-3032`.
- D-19. O responsável pela pergunta vem de `exigencia_das_perguntas`, a face por pergunta do mesmo juiz `tarefa_do_dia`. Chamar uma vez em lote com perguntas autorizadas. Usar o campo `de` das ações exigíveis e conservar a associação ao caso autorizado. Não apresentar `razao`, `porta`, documento nem ofertas de ação. `app/chamados/services/tarefa_do_dia.py:143-148,504-518`.
- D-20. Para o responsável residual do caso, usar `particionar_verbos` no universo vivo autorizado, `fio_pelos_verbos` e `dono_e_acao_do_fio`. Quando o leitor aponta o admin, apresentar o departamento de `departamento_do_chamado`, se conhecido. Omitir o responsável quando o leitor não o determina. `app/chamados/services/verbos.py:30-61`, `app/chamados/juizes.py:1923-1934`, `app/chamados/services/tarefa_do_dia.py:1247-1252`, `app/chamados/utils.py:40-52`.
- D-21. A alimentação de `particionar_verbos` receberá opcionalmente os IDs de perguntas autorizadas, repassados a `creditos_perguntas` antes do cálculo existente. Isso impede dar a um chamado comum o crédito de pergunta cuja âncora é um interno excluído. O julgamento e os demais consumidores permanecem iguais. `app/chamados/services/verbos.py:30-47`, `app/chamados/services/raiox.py:72-91`.
- D-22. Chegada ao aparelho e aparecimento na tela vêm de `anotar_para_o_admin` sobre as perguntas vivas confirmadas em lote por C6. Mostrar exclusivamente o atributo `no_aparelho` quando presente. `ja_vivas=True` somente depois de `perguntas_vivas_em_lote`. `app/chamados/juizes.py:2717-2731`, `app/chamados/services/pergunta_no_aparelho.py:59-88`.
- D-23. Horários de resposta e validação vêm de `RespostaParaTela.respondida`, `respondida_em` e `validada_em`. A indicação **Respondeu** acompanha a hora confirmada pelo juiz. Os campos `resposta_colab` e `resposta_display` ficam excluídos da projeção. `app/chamados/services/apresentacao_resposta.py:18-54`.
- D-24. Os últimos 14 dias são a janela inclusiva entre hoje menos 13 dias e hoje, pelo modo `custom` de `contexto_calendario`. Cada dia é um link para sua porta de consulta. `app/colaboradores/services/calendario.py:406-420,945-964`.
- D-25. No tempo abre o mês civil atual. As setas usam `mes_ant`, `ano_ant`, `mes_prox` e `ano_prox` do calendário. A grade tem sete colunas e usa `cal_offset`. `app/colaboradores/services/calendario.py:418-420,991-997,1032-1056`.
- D-26. Validar ano e mês pelos limites de `ano_ou` e `mes_ou`. Validar a data completa do detalhe antes de chamar os leitores. Parâmetro inválido recebe 404. Construir os dicionários de janela no servidor, sem encaminhar o GET arbitrário. `app/core/sanitiza.py:11-35`, `app/core/filtro.py:110-121`, `app/colaboradores/services/calendario.py:373-425`.
- D-27. Casos do mês incluem os encerrados. Usar a data devolvida por `dias_do_fato` para selecionar o mês apresentado, sem substituir por `criado_em`. Caso sem data do fato permanece acessível conforme seu universo, sem ganhar dia fictício. O número de casos, se apresentado, é o tamanho da lista exibida. `app/chamados/juizes.py:197-253`, `app/docs/LEIS-UI.md:12-20`.
- D-28. O detalhe do dia mostra o calendário daquele dia, os marcos previstos, batidos, retratadas, GPS e os casos autorizados daquela data. `app/chamados/services/resolver.py:360-390`, `app/colaboradores/services/calendario.py:406-420,945-964`.
- D-29. A marca de chamado vivo do calendário continua vindo de `ticket_falta`. Parametrizar as três consultas que alimentam `_tickets` com o queryset autorizado, conservando o comportamento padrão. Verificar também a pertença do pai agrupador ao universo autorizado antes de atribuir sua marca ou número. `app/colaboradores/services/calendario.py:641-662`, `app/chamados/models.py:904-926`.
- D-30. O histórico abre exclusivamente um chamado encontrado no universo autorizado da pessoa. Chamado alheio ou interno do próprio titular recebe 404 inclusive por endereço direto. Chamar `historico_do_chamado` somente depois dessa seleção. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/historico.py:147-177`.
- D-31. No histórico, conservar ordem, horário, total de eventos e indicação de eventos omitidos pelo teto existente. Entregar somente rótulos neutros derivados de `tipo`: Chamado aberto, Respondeu, Validada, Registrada, Mensagem no chamado e Estado alterado. Um evento `fio` cujo autor é o colaborador aparece como Respondeu, com hora. `app/chamados/services/historico.py:38,47-66,76-117,185-194`.
- D-32. Ausência no calendário, na legenda e no detalhe do dia usa `status` e `rotulo_do_status`, que lê o vocabulário da autoridade D4. Quando houver ausência no dia, a distinção Falta/Ausência usa o booleano `ausencia.falta` já julgado pelo catálogo. `app/colaboradores/services/calendario.py:883-893,951-952`, `app/core/templatetags/hasner_filters.py:9-14`, `app/ponto/status_dia.py:37-43,299-325`.
- D-33. Excluir da projeção do calendário `ausencia.label`, `rotulo_curto`, `icone`, `id`, `fim`, `palavra_dia`, `recusa_precedencia`, `veredito_humano` e textos de procedência. Esses campos podem trazer o tipo, explicações ou referências privadas. `app/colaboradores/services/calendario.py:844-857,883-893,945-964`.
- D-34. Excluir `dia_da_pessoa.tipo_dia`, pois seu mapa contém Férias e admite valor cru. Chamar esse leitor sem argumento `chamado`, aproveitando somente relógio e b

[truncado em 20000 de 36243 caracteres]

## 29/12 03:35 · sessao e5ae3e004fb3 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | commit 99e5af49d155443bd8b08c432bb86a8021f4a008 | proximo: corrigir T2 e repetir a prova | onde: app/static/js/contas-setores.js:2-3

**1. Atividades — fechado.**

- O superusuário sem equipe passa a integrar a consulta. O colaborador comum sem marca de equipe e sem ContaEquipe continua excluído. `app/core/views_contas_setores.py:128`
- A mesma função alimenta Contas, Setores, Atividades, as gavetas e a consulta dos alvos de escrita. As portas continuam reservadas ao superusuário ativo. `app/core/views_contas_setores.py:108-122,335,412,562,590,634`

**2. Segundo ato — bloqueio parcialmente aberto.**

- Na gaveta do módulo, o segundo envio recebe o aviso. O ouvinte também alcança a gaveta da conta. A classe de gravação é administrada pelo HTMX, inclusive nas respostas com erro. `app/static/js/contas-setores.js:1-6`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`
- **Reprodução:** abrir uma conta classificada com titular, alterar suas praças, segurar a resposta e confirmar Cobrir. O primeiro formulário grava sem `data-confirmar`, portanto escapa à detecção de gravação. O segundo abre a confirmação e seu envio é descartado pelo `drop`, sem aviso. `app/core/views_contas_setores.py:488-504`, `app/colaboradores/services/contas_setores.py:235-246`, `app/templates/core/config/_contas_setores_conta.html:25-27`, `app/static/js/contas-setores.js:2-3`
- Falharia a extensão de `SmokeQuadroContasSetoresTest` que retivesse a resposta de `pracas` e exigisse gravação ou aviso explícito ao tentar Cobrir. `app/core/tests/test_smoke_contas_setores.py:328-338`
- As trocas de aba usam navegação normal e os demais eventos fora dos formulários selecionados passam pelo ouvinte. `app/templates/core/config/contas_setores.html:56`, `app/templates/core/_barra_gestao.html:68`, `app/static/js/contas-setores.js:1-6`

**3. Prova.** Os dois testes novos atacam corretamente os defeitos plantados. `app/core/tests/test_contas_setores_atividades.py:225-232`, `app/core/tests/test_smoke_contas_setores.py:386-406`. O anexo x_4 declara 50 testes verdes e as quedas esperadas. Execução independente e cenário concorrente de praças com cobertura [nao verificado].

## 29/12 03:34 · sessao beacc24ebe32 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe nao | decisao c | proximo: pedir autorizacao para uma volta curta | onde: CLAUDE.md:278-281

**1. Mesma classe?**
- x_3: “Gestão entra sem cumprir troca obrigatória”. Faltava marcar a conta criada no bootstrap. x_3_leitura_anterior_da_senha.md:5.
- x_1 e x_2: a marca foi corrigida, mas a trilha recupera o autor do esquema público. Outra falha no mesmo percurso. x_1_leitura_da_senha.md:6; x_2_leitura_da_tela.md:5.

**2. Quanto afeta?**
- A sonda mostra um superusuário público, identificador 1, e um cliente cuja primeira conta também tem identificador 1. x_6_producao.txt:3-5.
- O resultado esperado hoje é autoria errada. A migration cria a conta sistema antes do administrador inicial. Se o identificador não existir, o bootstrap falha. app/core/migrations/0003_user_sistema.py:9; app/core/models.py:359.
- Ocorrências reais, frequência e impacto em colaboradores ou minutos [nao verificado].
- O comando `criar_cliente` usa o mesmo provisionamento, mas fora da requisição recebe autoria do processo. app/tenants/management/commands/criar_cliente.py:23; app/core/observ.py:121.

**3. Segura o pouso?** Sim. A lista específica não enumera esse defeito, mas o PRINCÍPIO manda sobre as regras inferiores e bloqueia regressões criadas pela volta e mistura silenciosa de dados. x_4_corte_da_senha.txt:20; CLAUDE.md:162-170. A dependência segura também a tela que grava. x_5_corte_uac_na_frente.txt:6. [nao verificado]

**4. Decisão c.** A volta disponível foi consumida. Sobram 16 linhas de produto e zero de teste. CLAUDE.md:231-234,278-281; saldo informado no despacho. [nao verificado]
- A lei do apetite permite reduzir ou encerrar quando o teto se esgota. Retirar a chamada do bootstrap devolveria o defeito da marca ausente. app/docs/CORTES.md:1088; app/tenants/bootstrap.py:40.
- A LEI-AKITA exige cura na origem, mas não concede outra volta. A autorização precisa ser ampliada. CLAUDE.md:11-12,23-24,278-281.

**5. Cura proposta, se autorizada.**
- Origem certa: `evento`, condicionando a recuperação implícita do usuário à igualdade entre o esquema da requisição e o da conexão. Na divergência, registrar autoria de sistema e preservar o IP. Cabe em menos de 16 linhas, sem função nova. app/core/observ.py:108-127.
- Declarar apenas o autor no bootstrap deixaria aberta a mesma falha no escritor comum. app/core/observ.py:117-119.
- Prova: passar `test_novo_post_provisiona` pelo middleware real, informar o tenant público, manter o 302 e exigir no cliente a trilha com autoria de sistema. app/tenants/test_control_plane.py:36-45.
- Compensar cinco linhas de teste condensando a chamada existente do bootstrap de sete para três linhas e incorporando `get_user_model()` diretamente no `setUp`. Todas as conferências permanecem. app/tenants/tests.py:123-144; app/tenants/test_control_plane.py:20-21.
- Outros consumidores do contexto: pedido de recálculo, memória da tranca e resolução de chamados. app/ponto/portas/celula.py:1757; app/chamados/juizes.py:1306; app/chamados/services/lista_resolver_lavrada.py:311.
- Outra troca de esquema dentro de requisição não foi localizada. O iterador de tenants encontrado serve ao comando de saúde. app/tenants/cron.py:25; app/tenants/management/commands/cron_healthcheck.py:20.
- Execução da prova e contagem final de linhas [nao verificado].

## 29/12 03:33 · sessao cfcc4628a89b · ESMERIL-V2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar divida e disparar primeiro eixo | onde: app/docs/BACKLOG.md:1950

**DIVERGENCIA**

Nenhuma encontrada. As emendas são expressas. L-117, L-120 e a catraca permanecem vigentes. (app/docs/LEIS.md:140,143; x_1_aval.txt:5-8)

**OBSERVACAO**

1. Preservar a justificativa e o destino em ADR das escolhas de desenho. O teto de 25 achados por eixo deve indicar eventual excedente. (app/docs/BACKLOG.md:1966)
2. Registrar o DESPACHO e respeitar a precedência das obras de produto com passo pronto. (CLAUDE.md:326; x_1_aval.txt:9)
3. Medida A: obter os valores diários da lavratura refeita dentro da transação desfeita. (app/ponto/services/fechamento.py:654-657)
4. Medida B: pausa inferior ao devido em até 10 minutos entra na contagem. Acima de 10 minutos, fica separada. (app/docs/LEIS.md:80)
5. Contabilizar separadamente dias sem lavratura ou sem resposta do juiz. (app/ponto/services/dia_pago.py:994-1008; app/ponto/turnos.py:485)
6. A tabela confirma 40/46 dias fechados e quatro casos de pausa paga. Em col407, conferir também a diferença de 496 para 500 minutos. (x_11_tabela_da_conta_na_sombra.md:52)

**NAO VERIFICADO**

Registro local do aval de 29/12, pouso da parte (1), entrega do AVISO, estado efetivo da produção, disponibilidade das cópias guardadas e resultados das duas medidas. [nao verificado] [nao verificado]

**3. Os 23 lugares — conferem integralmente**

Motor, destino v3, 14 lugares em app/ponto/tests/test_contract_no_batida_date.py:

- `_periodos_pelo_marco` — :298, :299, :300; `_dia_do_turno_do_par` — :301; `_previsto_do_dia` — :302; `_intervalo_descontado_no_dia` — :303.
- `_julgar_pontualidade` — :304 (cinco ordinais), :305; `calcular_mes` — :306, :309.

Fechamento, destino pacote v3 — `apurar_por_fatia` :334; `recalcular_fechamento_mes` :338, :339. Todos no mesmo registro.

Seis sem vez — cobrança :173, :174; grade :238; oráculo :254; competência fechada :257; propositor :313. Todos no mesmo registro.

**4. Linhas adicionais a acertar**

- Ordem viva e caminho crítico do 20/20: app/docs/BACKLOG.md:9,13,2047; app/docs/CORTES.md:1030.
- Guarda e segunda cópia da cobrança: app/docs/BACKLOG.md:1952.
- O280, VAO, APOSENTA-ORACULO e ESMERIL-V2: app/docs/BACKLOG.md:1784,2443,2975,1966.
- Manter O243 parada e explicitar a suspensão de seus passos: app/docs/BACKLOG.md:1692.
- Exceção dos 23 à fila 1: registrar a remissão ao aval em .claude/skills/paradas-e-avais/SKILL.md:58. A moratória e o portão estrutural continuam vigentes. (app/docs/LEIS.md:140,143)

**5. Fontes da MEDIDA B**

- `DiaPago.horas_intra_indenizada` — app/ponto/models.py:342; app/ponto/services/dia_pago.py:1018.
- `turnos_do_colab`, `intervalos_do_turno`, `pausas_abaixo_do_piso` — app/ponto/turnos.py:1864,485,532.
- `intervalo_cadastrado`, `intervalo_declarado_do_dia`, `_intra_minima` — app/ponto/juiz_batida.py:136; app/escala/utils.py:2394; app/ponto/motor_calculo_v2.py:2166.

## 29/12 03:31 · sessao ebd5364a5685 · - · - · origem=Ronald (tmux)

- `ficha_do_cabecalho` já fornece nome, lotação cadastral, escala, telefone, link telefônico e situação do aplicativo. Usar `app.recebe_aviso` para capacidade de receber avisos. O leitor exclui horas, propostas e pendências e só consulta o banco. A escala textual não inclui o posto do vínculo. `app/colaboradores/services/ficha.py:79-96,139-149,219-242,267-273`, `app/core/canal.py:19-30`.
- `dia_da_pessoa` fornece relógio previsto/batido, marcas cruas, retratadas e distância do alerta GPS. Chamar sem `chamado`, descartando `tipo_dia` que pode expor férias e `respostas` que devolve objetos com texto. `app/chamados/services/resolver.py:28-30,344-390`.
- A face por pergunta do mesmo juiz T, `exigencia_das_perguntas`, é o caminho mais seguro. Recebe perguntas autorizadas, retorna razão e ações por PK, consulta somente as âncoras correspondentes na fila e tem zero escritores. Exibir apenas responsável e ação neutra, com ausência de responsável quando não há resposta do leitor. `app/chamados/services/tarefa_do_dia.py:143-148,387-518`.
- A tarefa inteira lê a fila global e agrega donos do dia. Seus campos `fio`, `fila`, `alvo`, `ausencia` e `acao` não servem para exibir o titular com garantia de sigilo. `app/chamados/services/tarefa_do_dia.py:750-787,815-924`, `app/chamados/juizes.py:1826-1852`.
- Perguntas partem do caso autorizado por `perguntas_dos_chamados`, com recorte adicional pela pessoa, data e âncora de `chamado_que_lista`. Confirmar C6 em lote, chamar `anotar_para_o_admin(ja_vivas=True)` e renderizar somente `no_aparelho`. `app/chamados/juizes.py:2702-2731`, `app/chamados/services/fio.py:98-118`, `app/chamados/services/pergunta_no_aparelho.py:59-88`.
- Para perguntas de marco, o texto canônico já existe em `texto_pergunta_com_data`, limitado por `instancia_do_motivo`. Para as demais, exibir existência da pergunta com rótulo neutro e data. O texto cru e as opções podem revelar dados. `app/chamados/catalogo/query.py:45-64`, `app/chamados/services/declaracao_texto.py:46-61`, `app/chamados/catalogo/perguntas.py:34-142`, `app/chamados/models.py:3031-3032`.
- `motivo_do_modulo` já rotula ambos os módulos de ausência como “Ausência”. Nunca usar assunto, título, descrição, subcategoria ou contexto do chamado como texto da Pessoa. O escritor de ausência preenche esses campos com informação privada. `app/chamados/catalogo/modulos.py:204-221`, `app/ponto/services/ausencia.py:977-1006`.
- `RespostaParaTela` lê decisão vigente, com `respondida`, `respondida_em` e `validada_em`. Excluir `resposta_colab` e `resposta_display`, inclusive de atributos HTML. Com decisões prefetched, não faz consultas por pergunta. `app/chamados/services/apresentacao_resposta.py:18-54`, `app/chamados/models.py:5035-5061,5161-5174`.
- `anotar_para_o_admin` apenas anota o objeto carregado e lê registros. Os escritores são `registrar_chegada` e `registrar_exibicao`, com `bulk_create` e `update`, proibidos nesta tela. `app/chamados/services/pergunta_no_aparelho.py:28-88`.
- Estimativa estática: cabeçalho 4–6 consultas, detalhe de dia com retratadas 7–11, exigência por pergunta em lote 9–10, perguntas candidatas 3 e anotação 1. C6 em lote pode acrescentar consultas. Teto existente do calendário 55. Total HTTP e latência efetiva [nao verificado]. `app/colaboradores/services/ficha.py:117-149`, `app/ponto/turnos.py:3131-3252`, `app/escala/alimentacao.py:54,111`, `app/chamados/veredito_lavrado.py:151`, `app/chamados/services/tarefa_do_dia.py:504-518`, `app/core/tests/test_selo_performance.py:260`.

## 29/12 03:29 · sessao 4c129aa25e62 · - · - · origem=Ronald (tmux)

- O calendário usa `contexto_calendario`, com janela controlada de 14 dias ou mês civil. A sentinela `NAO_PERGUNTADO` conserva o julgamento D4 e as marcas de chamados, dispensando a consulta destinada às ações do espelho. `app/colaboradores/services/calendario.py:353-425,638-662,775-819,945-1057`.
- A legenda deve ler `status` pelo filtro existente `rotulo_do_status`. Omitir `ausencia.label`, `ausencia.rotulo_curto`, `ausencia.icone`, `palavra_dia`, `recusa_precedencia` e textos de procedência das batidas. A indicação complementar de falta usa o booleano `ausencia.falta`, já julgado pelo catálogo. `app/colaboradores/services/calendario.py:883-893,945-964`, `app/core/templatetags/hasner_filters.py:9-14`.
- Parametrizar as três consultas de marcas do calendário pelo universo autorizado, controlando também a pertença do pai agrupador antes de mostrar seu número. `app/colaboradores/services/calendario.py:641-662`, `app/chamados/models.py:904-926`.
- Para casos mensais, acrescentar um modo de lista mínima a `montar_chamados_fio`, antes dos carregamentos de cartões e followups. Usar `dias_do_fato` sobre chamados com célula carregada e filtrar pelas datas devolvidas. `app/chamados/services/fio.py:576-599`, `app/chamados/juizes.py:197-253`.
- O assunto seguro pode vir de `motivo_do_modulo`, que classifica inclusive férias e ausência enviada pelo colaborador como **Ausência**. `app/chamados/catalogo/modulos.py:204-221`.
- O histórico de um caso autorizado vem de `historico_do_chamado`. Os eventos de nascimento, fio, estado, resposta, validação e materialização contêm textos sensíveis no campo `rotulo`. Projetar rótulos genéricos pelo campo `tipo` e respeitar `em`, sem apresentar as descrições. Preservar indicação de corte pelo teto de eventos existente. `app/chamados/services/historico.py:69-117,147-160,185-194`.
- Para o titular, o universo autorizado de chamados vem de `chamados_do_colab`, que inclui comuns antigos e arquivados. O fio completo administrativo mantém a visão de todos os chamados da pessoa. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/fio.py:576-599`, `app/chamados/views.py:771-790`.
- Teto proposto para a fixture do mês de uma pessoa de 80 consultas de produto, histórico isolado de 20. A casa guarda teto de calendário 55, mas há custos sensíveis aos dias batidos e aos fatos legados da pessoa. A comparação entre equipes de 1 e 100 deve preservar os dados da pessoa examinada. `app/core/tests/test_selo_performance.py:260,283-288`, `app/colaboradores/services/calendario.py:825`, `app/chamados/juizes.py:146-178`. Valores efetivos [nao verificado].

## 29/12 03:29 · sessao a4fe456f02db · - · - · origem=Ronald (tmux)

**Perguntas de lei: 0.** O corte x_1 e sua emenda x_7 determinam a visibilidade, o sigilo e a leitura exclusiva. CLAUDE.md:197-207, app/docs/CORTES.md:3521-3529, app/colaboradores/mixins.py:348-364.

- O fio da gestão mostra todos os chamados da pessoa. O departamento restringe ações, não a visualização. Na nova tela, restringir ao recorte e aplicar `chamados_do_colab` quando o alvo for o próprio titular. app/chamados/views.py:771-795, app/chamados/utils.py:76-80.
- As portas legadas do chamado e do modal gravam leitura. Consumir diretamente os serviços. app/chamados/views.py:250-255,993-1001.
- O calendário tem teto existente de 55 consultas, com acréscimo de até 20 por dia pendente. O limite das novas portas precisa considerar esse caminho. app/core/tests/test_selo_performance.py:260,285-288,477-493.
- Voltar deve usar URL do posto obtida pelo recorte. O componente comum esconde o link com `app=1`, parâmetro desnecessário após o carimbo. app/templates/core/_voltar.html:6-11, app/core/utils.py:84-94.
- O teste da casa usa navegador real ligado ao Client Django, executa callbacks e verifica ambas as cascas a 375 px. app/core/tests/navegador_com_portas.py:111-159, app/core/tests/test_smoke_contas_setores.py:125-155.
- A legenda de ausência também deve excluir o desenho específico do tipo, que hoje distingue falta, férias e atestado. app/docs/LEIS-UI.md:154-172, app/templates/colaboradores/partials/_calendario_grade.html:110.
- A ressalva de gravação dos lembretes comuns está em app/docs/CORTES.md:3181.
- O AVISO deve indicar Contas e setores → CAMPO → vincular pessoa → Gestão de campo → atribuir postos → abrir Gestão com login pessoal. app/core/urls.py:47-53, app/api/painel_do_app.py:58-60.

## 29/12 03:28 · sessao 598c20c8b374 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit cb4b31222fe20adfe4ebccf35d142d3c0aefd323 | proximo: corrigir encaixe da senha | onde: app/core/observ.py:117

**Bloqueio — abertura de cliente novo**

- O POST em `/painel/novo/` conserva o usuário autenticado do esquema público no contexto da trilha. Durante o bootstrap, `marcar_conta_criada(admin, None)` recupera esse autor público e tenta gravá-lo no tenant. app/tenants/views.py:43, app/tenants/bootstrap.py:40, app/core/middleware.py:106, app/core/observ.py:117.
- Reprodução: provisionar pelo painel com um superusuário público cujo identificador inexista no tenant novo. A FK impede a conclusão do bootstrap. Se o identificador coincidir, a trilha atribui o ato à conta errada. app/core/models.py:359, app/core/credenciais.py:353, app/tenants/bootstrap.py:26.
- Teste que falharia: `test_novo_post_provisiona`, passando pelo middleware real e exigindo criação concluída com autoria correta. O teste atual chama diretamente a view. app/tenants/test_control_plane.py:36. Execução [nao verificado].

**Pontos conferidos**

- T1.1 fechado. O admin exclui `is_active` dos campos editáveis em preparação, inclusive para superusuário. Preserva a edição das demais contas e dispensa a consulta no public. app/core/admin.py:150.
- As demais portas de reativação de contas de gestão passam pela recusa de preparação. Outra porta de ativação não identificada na cópia. app/core/views_usuarios.py:366, app/core/credenciais.py:457, app/colaboradores/services/contas_setores.py:408.
- T1.2 fechado. As duas travas usam `no_key=True`, preservando a ordem por identificador e eliminando o conflito com a FK da trilha descrito em x_1. app/core/credenciais.py:82,88.
- A exclusão continua delegada ao Django. A alteração de nome conserva a trava de nomes. Dependência adicional da trava forte ou corrida durante exclusão [nao verificado]. app/core/admin.py:184,224,232.
- Os REDs atacam os defeitos pedidos. O primeiro verifica a ativação indevida pelo POST; o segundo força a espera cruzada e propaga erro de banco. app/colaboradores/tests/test_contas_setores_escritor.py:458,661.
- A dispensa nova de autor está restrita à criação sem request. A marca da troca permanece dentro da criação atômica. app/core/credenciais.py:329,341,349.

**Fila**

- Dono: construtor T1. Permanece a concentração de regras de apresentação na view. app/core/views_contas_setores.py:43,183,262,301.

Execução dos testes e ocorrência em produção [nao verificado]. [nao verificado]

_8260 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
