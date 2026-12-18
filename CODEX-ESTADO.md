# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 09:47** · publicado em **18/12/2026 09:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 09:47 · sessao 7c0195f5b2d6 · O317 · construtor · origem=Code

RESUMO: achado 1 | proximo: certificar R14-R18 e os quatro mutantes | onde: app/ponto/services/fechamento.py:2233

## Cura entregue

- D1–D2. O mapa nasce também na competência aberta e recebe a prova produzida pelo escritor no pós-commit. `app/chamados/services/passivo_validado.py:536` · `app/ponto/services/fechamento.py:2239`
- D3. A reutilização exige a conferência dos insumos sob trava. A publicação continua condicionada à lavra completa. `app/ponto/services/fechamento.py:636,1554,2234`
- D4. O mapa permanece restrito ao ato, com restauração dos atributos ao sair do contexto. `app/ponto/registro_batida.py:255-264`
- D5. Renomeação para `lavras_do_ato`, incluindo os repasses da célula, da REGEN e o teste correspondente. `app/ponto/portas/celula.py:1400` · `app/ponto/portas/regen_exportada.py:211` · `app/chamados/tests/test_dia_batida_c1.py:110`

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:536, testemunha=app/ponto/services/fechamento.py:1554, RED=app/chamados/tests/test_o317_b1_lavra_unica.py:747-868, quem-mais-le=app/ponto/registro_batida.py:274 e app/ponto/services/fechamento.py:2234, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## RED-CERTO

| RED | Expectativa | Onde |
|---|---|---|
| R14 | Uma lavra e mensal igual ao recálculo completo | `test_o317_b1_lavra_unica.py:747` |
| R15 | Segunda tentativa recupera a falha e cobre a terceira batida | `test_o317_b1_lavra_unica.py:763` |
| R16 | Feriado alterado exige nova lavra | `test_o317_b1_lavra_unica.py:786` |
| R17 | Uma lavra por ato e nova lavra fora dele | `test_o317_b1_lavra_unica.py:819` |
| R18 | Uma lavra por competência, inclusive compartilhando o mapa | `test_o317_b1_lavra_unica.py:840` |

Sintaxe Python e `git diff --check` conferidos. Os quatro patches passaram em `git apply --check`. Suite, RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

## Mutantes

**b11_mapa_so_exportada** — R14 deve falhar por duas lavras efetivas. `app/chamados/tests/test_o317_b1_lavra_unica.py:755`

```diff
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -533,7 +533,7 @@
 
     dias_do_par = _dias_do_par(itens)
     titulares = [p.disputa.colaborador for _dia, grupo in dias_do_par for p, _ts, _ in grupo]
-    with acompanhar_lavras_do_ato([colab, *titulares], {}):
+    with acompanhar_lavras_do_ato([colab, *titulares] if exportada else (), {}):
         for dia, grupo in dias_do_par:
             _plantar_o_dia(colab, dia, grupo, user, local, disputas, n_por_disputa)
         if not exportada or not local['plantada']:
```

**b11_chave_sem_lavra** — R15 deve falhar porque a publicação indevida impede a segunda tentativa. `app/chamados/tests/test_o317_b1_lavra_unica.py:779`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1549,14 +1549,14 @@
                                         falha_lavra = _e_or
                 if falha_lavra is None and not somente_leitura and avisar_dp:
                     pauta = _publicar_movimento_exportado(colab, mes, ano, motivo_exportada, hash_antes, antes)
+            if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
+                janela = (_data_ini, _data_fim)
+                lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
+                    'janela': [d.isoformat() for d in janela],
+                    'feriados': _feriados_da_lavra(janela, _feriados_lote),
+                }
             if falha_lavra is None:
                 processados += 1
-                if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
-                    janela = (_data_ini, _data_fim)
-                    lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
-                        'janela': [d.isoformat() for d in janela],
-                        'feriados': _feriados_da_lavra(janela, _feriados_lote),
-                    }
                 if pauta is not None and pautas_dp is not None:
                     pautas_dp.append({'mes': mes, 'ano': ano, 'pauta_id': pauta.pk})
             elif propagar_falha:
```

**b11_sem_conferencia_insumos** — R16 deve falhar pela ausência da segunda lavra após a alteração do feriado. `app/chamados/tests/test_o317_b1_lavra_unica.py:814`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2231,8 +2231,7 @@
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     if lavras_do_ato is not None:
                         chave_da_lavra = (atual.empresa_id, colaborador_id, _m, _a)
-                        if lavras_do_ato and _insumos_da_lavra_conferem(
-                                atual, _m, _a, lavras_do_ato.get(chave_da_lavra)):
+                        if lavras_do_ato and chave_da_lavra in lavras_do_ato:
                             competencias.add(chave)
                             continue
                         lavras_do_ato.pop(chave_da_lavra, None)
```

**b11_mapa_sobrevive_ato** — R17 deve falhar porque a prova do primeiro ato impede a lavra do segundo. `app/chamados/tests/test_o317_b1_lavra_unica.py:829`

```diff
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -519,7 +519,7 @@
 
 
 def _trabalhar_o_par(colab, mes, ano, itens, exportada, user, local, disputas, n_por_disputa,
-                     causa=None, *, hoje, agora=None):
+                     causa=None, *, hoje, agora=None, lavras_do_ato={}):
     """UM par (colaborador, competencia) dentro de UM atomic: plantio -> regen -> pauta.
 
     Os tres juntos ou nenhum. Consertar o `FechamentoMensal` e deixar a Pauta de fora e a
@@ -533,7 +533,7 @@
 
     dias_do_par = _dias_do_par(itens)
     titulares = [p.disputa.colaborador for _dia, grupo in dias_do_par for p, _ts, _ in grupo]
-    with acompanhar_lavras_do_ato([colab, *titulares], {}):
+    with acompanhar_lavras_do_ato([colab, *titulares], lavras_do_ato):
         for dia, grupo in dias_do_par:
             _plantar_o_dia(colab, dia, grupo, user, local, disputas, n_por_disputa)
         if not exportada or not local['plantada']:
```

Construção entregue na cópia, sem commit e sem execução do Django. Certificação pendente pela sessão. [nao verificado]

## 18/12 09:41 · sessao b31e6915df46 · BACKLOG-LINHAS-FEITAS · censo · origem=Code

RESUMO: achado | feitas 14 | em parte 9 | abertas 1 | proximo: conferir as provas de PRONTO restantes | onde: app/docs/BACKLOG.md:861

| ID | PRONTO escrito na linha | Prova | Veredito | O que falta |
|---|---|---|---|---|
| LEI-DESLIGADO-NAO-TRAVA | Desligado nunca retém, informativo ao DP, contador zero, ativo e afastado preservados. `app/docs/BACKLOG.md:740` | `app/folha/export.py:1386`, `:1405`, `app/folha/tests/test_lei_desligado_nao_trava.py:67`, `:79`. Zero retidos registrado em `app/docs/BACKLOG.md:749`. | FEITA | — |
| RC1-3-FRACAO-14 | Texto exige uma fração de pelo menos 14 dias. `app/docs/BACKLOG.md:771` | `app/templates/ferias/agendar.html:10`, `app/ferias/test_frac5_texto_agendar.py:35`. | FEITA | — |
| LANCAR-AUSENCIA-AFASTA-DESLIGADO | POST recusa desligado. `app/docs/BACKLOG.md:811` | `app/ponto/views.py:2608`, `:2637`. Recusa antes da escrita. | FEITA | — |
| TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA | Exibir e gravar horários por dia, inclusive domingo. `app/docs/BACKLOG.md:827` | `app/templates/escala/wizard_tipo_escala.html:234`, `:264`, `:460`, `app/escala/views_wizard.py:108`. | FEITA | — |
| UI-EDITOR-CAL-REPETIR-CONFIRMA | Confirmar substituição de grade preenchida e preservar quebras do modal. `app/docs/BACKLOG.md:862` | `app/templates/escala/folga_calendario_editar.html:131`, `app/templates/core/_dialogo.html:123`. Smoke registrado, `e38d3001c`. | FEITA | — |
| BUG-PAR-F6-EXPORTADO | Caso de teste F6 com FechamentoMensal exportado. `app/docs/BACKLOG.md:861` | A guarda cobre ambos os estados em `app/ponto/janelas.py:102`. O fixture usa aprovado em `app/chamados/tests/test_bug_par_volta.py:223`. | ABERTA | Caso nominal com status exportado. |
| UI-VINCULO-MOSTRA-O-CALENDARIO | Dias do calendário selecionado nos dois meses, link, título e calendário padrão. `app/docs/BACKLOG.md:870` | `app/colaboradores/views.py:311`, `app/templates/colaboradores/partials/painel_vinculo.html:198`, `:205`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:420`. | EM PARTE | Conclusão do smoke [nao verificado]. |
| AUSENCIA-EFEITO-PELO-ESTADO | Coluna, chips e filtro pelo veredito do registro. `app/docs/BACKLOG.md:857` | `app/ponto/views.py:2271`, `:2334`, `:2420`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:135`. | EM PARTE | Mordida do C4(c) ainda apontada na linha. |
| TERMOMETRO-GRAVA-SEM-TRILHA | Trilha do escore com antes/depois, autor, motivo e comentário por avaliação. `app/docs/BACKLOG.md:877` | `app/colaboradores/services/vinculo.py:1102`, `app/escala/regua_defesa.py:763`, `app/escala/tests/test_termometro_grava_com_trilha.py:35`. | EM PARTE | Primeiro efeito real da trilha do termômetro [nao verificado]. |
| JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | JustificativaAdmin somente leitura. `app/docs/BACKLOG.md:953` | `app/ponto/admin.py:19`, `app/core/admin.py:59`, `app/core/tests/test_admin_so_leitura.py:194`. | FEITA | — |
| E4CAL-CARD-LE-NUCLEO | Cards de status leem os rótulos do núcleo. `app/docs/BACKLOG.md:1020` | `app/templates/colaboradores/partials/_calendario_grade.html:176`, `:204`, `app/core/templatetags/hasner_filters.py:14`, `:21`. | FEITA | — |
| GRUPO-1-DATA-SAIDA-ESPERADA | Autoridade do dia, RED com troca de vínculo e investigação da pergunta 51310. `app/docs/BACKLOG.md:1220` | Função antiga eliminada em `app/escala/utils.py:1001`. Chamador delegado em `app/escala/servico_jornada.py:509`. | EM PARTE | RED da troca de vínculo e medida da pergunta 51310 [nao verificado]. |
| FASE-12X36-SEM-PAPEL-DA-ATA | Pareamento pelo juiz do turno para pauta, fila e propositor. `app/docs/BACKLOG.md:1178` | `app/ponto/management/commands/censo_fase_12x36.py:180`, `app/escala/services/fase_12x36.py:225`, `app/chamados/services/fila_por_causa.py:184`, `app/escala/services/propositor.py:493`. | FEITA | — |
| API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE | Porta de anexar e tratamento dos dois achados vizinhos. `app/docs/BACKLOG.md:1245` | Rota em `app/api/urls.py:83`, guarda e anexação em `app/api/views.py:3081`, `:3111`, instrumentação em `:1885`. | EM PARTE | PWA ainda renderiza a exceção com HTTP 200 (`app/ponto/views.py:2796`, `app/core/respostas.py:190`). Uso pelo APK [nao verificado]. |
| O101 | Motivo obrigatório, trilha estruturada e falha de trilha visível. `app/docs/BACKLOG.md:1427` | `app/colaboradores/views.py:172`, `:191`, `:208`, `app/colaboradores/tests/test_passe_livre_trilha.py:64`. | FEITA | — |
| O12 | Eliminar classificação descartada ou mostrar feriado trabalhado. `app/docs/BACKLOG.md:1442` | `app/relatorios/pdf_espelho.py:256`, `:449`, `:563`, `app/relatorios/cartao_pela_celula.py:165`. | FEITA | — |
| O13 | Batidas e cards pelo juiz, retirar laço próprio, DIFF e smoke. `app/docs/BACKLOG.md:1469` | `app/ponto/services/espelho.py:365`, `:483`, `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:228`. Selo registrado em `6e4251a6`. | EM PARTE | DIFF conclusivo e smoke [nao verificado]. |
| O14 | App lê dia do turno, DIFF sem perda de batidas e smoke no celular. `app/docs/BACKLOG.md:1470` | `app/api/views.py:1418`, `:1430`, `:1446`. Medida registrada em `099fa332`. | EM PARTE | Smoke no celular explicitamente pendente. |
| O22 | Reverter rejeição com motivo, trilha, preservação do registro e cobertura correta. `app/docs/BACKLOG.md:1478` | `app/ponto/services/ausencia.py:1493`, `:1507`, `app/ponto/urls.py:70`, `app/ponto/tests/test_reverter_rejeicao.py:86`, `:112`. | FEITA | — |
| O25 | Piso pelo cadastro, RED col905 e igualdade de dias previstos com contador zero. `app/docs/BACKLOG.md:1483` | `app/ponto/services/espelho.py:44`, `app/ponto/tests/test_caracterizacao_espelho_unit.py:170`. | EM PARTE | Contador `espelho_x_fechamento_dias` igual a zero e RED completo [nao verificado]. |
| O108 | Alimentação com previstos, vínculos do período, justificadas e suprimidos, DIFF e autorização. `app/docs/BACKLOG.md:1420` | `app/ponto/services/espelho.py:1103`, `:1118`, `:1164`. DIFF completo registrado na linha. | EM PARTE | Autorização final indicada pelo `!` [nao verificado]. |
| O154 | Busca pelo texto exibido, fallback numérico e quatro casos nominais. `app/docs/BACKLOG.md:1603` | `app/escala/views.py:456`, `:463`, `app/escala/tests/test_o154_busca_le_o_que_mostra.py:81`, `:88`, `:95`, `:103`. | FEITA | — |
| O169 | Chamado de cluster fecha exclusivamente pelo lastro. `app/docs/BACKLOG.md:1620` | `app/ponto/services/cluster_espurio.py:76`, `:78`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74`. | FEITA | — |
| UI-PILULAS-QUEBRAM-LINHA | Quebra nas duas fileiras e selo de elementos dentro da célula. `app/docs/BACKLOG.md:1740` | `app/templates/colaboradores/partials/_calendario_grade.html:84`, `:150`, `app/colaboradores/tests/test_ui_pilulas_quebram_linha.py:67`. | FEITA | — |

Histórico independente dos commits do anexo x_3 [nao verificado]. Os hashes usados constam nas respectivas linhas do BACKLOG. [nao verificado]

## 18/12 09:38 · sessao e2479cb28458 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: continuar | onde: app/ponto/motor_calculo_v2.py:745

## 0. Caso de origem e medida da sombra

O caso de origem é col868, 14/11, e col934, 15/11. A pausa pré-assinalada de 60 minutos, quando alcançada integralmente e sem batida de intervalo, deve produzir desconto de 60, indenização zero e HE decorrente da ausência de marcação zero. A existência de pausa efetivamente batida nesses dois casos está [nao verificado]. `x_8_caso_de_origem.txt:1`, `app/docs/RELATO-ARQUIVO.md:48548`, `app/docs/LEIS.md:79-82`.

A c63 corrige dois defeitos da c62.

- **Procedência do dia.** Nos 22 dias investigados anteriormente, a entrada estava gravada como S e o mapa não publicava seu dia reconhecido. A c63 passa a publicá-lo, permitindo consultar o cadastro da pausa. `x_5_clausulas.md:11`, `app/ponto/motor_calculo_v2.py:578-592,2069-2114`.
- **Jornada curta fora da pausa.** Uma janela fixa inteiramente fora de uma jornada efetiva de até quatro horas passa a receber o mesmo tratamento da duração declarada, zerando o devido quando não houve pausa batida. `x_4_cura_c63.patch`, `app/ponto/motor_calculo_v2.py:2144-2153,2179`.

A sombra registra **34 colaboradores e 55 dias com diferenças**. Entre as diferenças observadas estão os seguintes casos. `x_3_diff_55_dias.txt:1-20`.

| Evidência | Quantidade | Fonte |
|---|---:|---|
| Aumento de atraso e redução de normais | 12 dias | x_3:5 |
| Aumento de atraso e saída antecipada, redução de normais | 10 dias | x_3:6 |
| Aumento exclusivamente de intrajornada indenizada | 9 dias | x_3:7 |
| Redução exclusivamente de intrajornada indenizada | 5 dias | x_3:9 |

Os dois movimentos de intrajornada são compatíveis com as mudanças de D1 e D3. A atribuição individual da causa de cada um dos 55 dias permanece [nao verificado].

A medida ainda não certifica os dois casos de origem, que não aparecem na relação de diferenças fornecida. A certificação vem dos cenários pela regra. `x_3_diff_55_dias.txt`, `app/docs/LEIS.md:159`.

## Decisão do LAÇO (c)

**DECIDIDO PELA LEI L-001, L-002, L-020 e PARADA 3(c): CONTINUAR | contestavel.**

A passagem de zero para três bloqueios dispara o LAÇO conforme `x_2_laudo_c62.md:1`, `x_1_laudo_c63.md:1` e `CLAUDE.md:212-225`.

A continuação se justifica porque os dois defeitos procedentes admitem correções localizadas na publicação do dia já julgado e no consumo da fonte já classificada do intervalo. `app/ponto/motor_calculo_v2.py:745-749,2144-2153`, `app/ponto/juiz_batida.py:149-150`.

O escopo continua sendo o da INTERVALO sobre a main sem a PAR, conforme o corte REAPONTA-SEM-PAR. A revisão geral da atribuição geométrica pertence à MOTOR-LE-O-TURNO. `app/docs/CORTES.md:688-689`, `app/docs/BACKLOG.md:2131,2538,2901`.

## 1. Bloqueio 1 — procedente

**Alcançável pela porta de produção.** O caminho foi demonstrado estaticamente. Execução do contraexemplo e incidência na frota [nao verificado].

A cadeia é esta.

1. A grade processa os dias em ordem reversa e pode casar as batidas S de 00h e 06h com os marcos exatos de D. `app/escala/utils.py:217-252,617-706,1543,1849-1850`.
2. O cartório produz a ata e o fechamento alimenta seus papéis ao motor. `app/ponto/services/cartorio.py:1365-1376,1607-1609,2181-2186`, `app/ponto/services/fechamento.py:397-418`.
3. O pareador reconhece a entrada, mas pode atribuir o turno à véspera pelo envelope noturno. A c63 publica essa resposta. `app/ponto/turnos.py:292-331,1240-1290`, `app/ponto/motor_calculo_v2.py:578-592`.
4. A substituição pela ata de D conserva o período atribuído a D−1 e acrescenta novamente o par. `app/ponto/motor_calculo_v2.py:745-749`.

### Cura mínima na origem

Para o par **efetivamente aceito pela ata**, prevalece o dia da célula que o reconheceu. A L-020 declara a soberania da célula e a L-087 atribui à ata o papel da batida. O próprio pareador explicita que o dia da célula é o dia do turno. `app/docs/LEIS.md:71,121`, `app/ponto/turnos.py:3100-3103`.

A publicação deve ocorrer após todas as guardas de aceitação e imediatamente antes do filtro de substituição.

- Usar a entrada real não-E encontrada em `por_minuto`.
- Publicar `entrada → dia da célula aceita` no próprio `_dia_juiz_para_marco`, inclusive quando o dicionário está vazio.
- Sobrescrever a publicação geométrica divergente desse instante.

`app/ponto/motor_calculo_v2.py:654-670,729-749`.

A cobertura declarada para dias sem ata aceita e para o partido continua regida pela geometria. `app/ponto/motor_calculo_v2.py:606-631`.

A cura também alcança a entrada ausente do mapa quando a substituição pela ata produz o par reconhecido. `app/ponto/motor_calculo_v2.py:693-749`.

## 2. Bloqueio 2 — procedente

**Alcançável por cadastro real.** A recusa do horário escalar degenerado é insuficiente para provar sua impossibilidade no DNA.

O admin permite cadastrar horários por dia e a flag indenizável. Seu escritor passa pelo `save()` com `full_clean()`. `app/escala/admin.py:8-28`, `app/escala/services/cadastro_tipo.py:376-384`, `app/escala/models.py:920-927`.

A validação geométrica rejeita a igualdade dos horários escalares, mas o HPD exige o par completo e valida seu piso. Com flag True, a exigência de 60 minutos é dispensada. Assim, um HPD 08h–17h com `hii=hfi=12:00` atravessa essas guardas. `app/escala/models.py:594-607,645-670,676-703,758-770`.

O gerador congela esses marcos e o leitor pode produzir simultaneamente `fonte='sem intervalo declarado'` e uma janela de comprimento zero. `app/escala/models.py:335-354`, `app/ponto/management/commands/gerar_celulas.py:88-112`, `app/ponto/juiz_batida.py:149-150,166-173,230-241`.

Ocorrência na frota [nao verificado].

**Condição exata do defeito.**

- Fonte `sem intervalo declarado`.
- `janelas` não vazia.
- Nenhuma interseção positiva com os pares.
- Ausência de pausa batida.
- Total efetivo de até 14.400 segundos.

`app/ponto/motor_calculo_v2.py:2144-2153,2269-2273`.

Para haver perda de indenização, o devido da c62 precisa ser positivo, como no caso de previsto superior a seis horas e flag True. `app/ponto/motor_calculo_v2.py:2042-2050,2063-2068,2179-2182`.

A menor cura consiste em exigir a classificação que a autoridade já entregou.

```python
dia_curto_sem_batida = (
    not tem_batida
    and sum(segundos_por_par) <= 240 * 60
    and (
        por_duracao
        or (fonte == 'janela declarada'
            and janelas
            and not any(janelas_por_par))
    )
)
```

A fonte positiva continua válida quando existe uma segunda pausa de comprimento positivo. `app/ponto/juiz_batida.py:149-150`.

A irregularidade cadastral segue a lista do DP pela L-099. A correção do predicado pertence à candidata porque a regressão nasceu na c63. `app/docs/LEIS.md:124`, `CLAUDE.md:164-180`.

## 3. Bloqueio 3 — retirar dos bloqueios

**É D7 aplicado a um dia que passou a receber cadastro por D1.** [nao verificado]

Para um dia já julgado, a c62 descontava a interseção de 30 minutos do exemplo 12h45–19h, com pausa 12h–13h15. A c63 conserva a mesma operação. Quando a entrada S passa a ter dia publicado, esse mesmo cálculo passa a alcançá-la. `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742`, `app/ponto/motor_calculo_v2.py:578-592,2144-2174,2269-2273`.

A pergunta quantitativa já está integralmente coberta pelo x_6.

| Medida da lacuna | Dias | Colaboradores | Diferença A/B |
|---|---:|---:|---:|
| Recorte suspeito da c62 | 69 | 45 | 2.767 min |
| Somente comp 11 | 34 | 25 | 1.460 min |

Fonte fornecida `x_6_lei_aberta.txt:1`. Medição independente [nao verificado].

A pergunta continua esperando Ronald. D7 determina a conservação do comportamento existente enquanto ela está aberta. A cura da procedência pode prosseguir e o item 3, por si só, deixa de bloquear o pouso. A decisão sobre a quantidade definitiva continua pendente. `x_5_clausulas.md:18`, `x_6_lei_aberta.txt:1`, `CLAUDE.md:193-202`. [nao verificado]

## 4. Sonda somente leitura

A sonda usa o universo oficial do fechamento e a janela de cada empresa. Compara duas execuções sobre a mesma fotografia transacional, revertendo em memória os dois hunks funcionais do x_4 para obter a c62. `app/ponto/services/fechamento.py:505-568,627-655,830-833`, `x_4_cura_c63.patch`.

A divergência da ata é observada nos pontos reais de aceitação. A duplicação conserva a multiplicidade dos pares e o desconto vem do campo publicado pelo motor, inclusive no R3. `app/ponto/turnos.py:1820`, `app/ponto/motor_calculo_v2.py:737,749,2204,2739,3026-3031`.

Executar no shell Django da sombra já inicializado, conforme x_7. Execução da sonda abaixo e seus resultados [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import inspect
import logging
import re
from collections import Counter, defaultdict
from datetime import timedelta
from textwrap import dedent
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
import ponto.turnos as t
import ponto.juiz_batida as j

from escala.models import CelulaDia
from ponto.adaptador_motor import periodos_de_turnos
from ponto.janelas import janela_fechamento
from ponto.services import dia_pago
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
    apurar_por_fatia,
)

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('a sonda exige transacao propria')

real_mes = m.MotorBase.calcular_mes
real_i = m.MotorBase._intervalos_da_jornada
real_cad = m.MotorBase._cadastro_intervalo_da_jornada
real_g = m.turnos_via_autoridade
real_p = m._periodos_pelo_marco
real_montagem = m._periodos_via_autoridade
real_ata = t.papel_por_minuto_da_ata
real_fatia = apurar_por_fatia
real_fechamento = recalcular_fechamento_mes

loc = m.localizar
ANO = 2026
COMPS = (10, 11)


# Confere os pontos observados desta copia.
def conferir_linha(funcao, numero, esperado):
    linhas, inicio = inspect.getsourcelines(funcao)
    if linhas[numero - inicio].strip() != esperado:
        raise RuntimeError('sitio de observacao mudou')


conferir_linha(real_ata, 1820, 'out.update(_reiv)')
conferir_linha(real_p, 737, 'motor._dias_pelo_marco += 1')

if 'mapa.setdefault(localizar(entrada.timestamp), turno.data_turno)' \
        not in inspect.getsource(real_montagem):
    raise RuntimeError('montagem diferente da c63')


# x_4: reversao funcional dos dois hunks, somente em memoria.
def montagem62(motor, batidas):
    return m._periodos_pelo_marco(
        motor, batidas,
        periodos_de_turnos(m.turnos_via_autoridade(motor, batidas)),
    )


fonte63 = dedent(inspect.getsource(real_i))
inicio = fonte63.index('    janelas_por_par = ')
fim = fonte63.index('    descontar_cadastro = ', inicio)

if 'por_duracao or (janelas and not any(janelas_por_par))' \
        not in fonte63[inicio:fim]:
    raise RuntimeError('predicado diferente da c63')

fonte62 = (
    fonte63[:inicio]
    + '    dia_curto_sem_batida = not tem_batida and por_duracao '
      'and sum(segundos_por_par) <= 240 * 60\n'
    + fonte63[fim:]
)

fonte62, n = re.subn(
    r'(?m)^    for \(_, _, janela, _\), dentro, vao, segundos, '
    r'cadastradas in zip\(\n'
    r'[ \t]+pares, internos, vaos, segundos_por_par, janelas_por_par\):$',
    '    for (_, _, janela, _), dentro, vao, segundos in '
    'zip(pares, internos, vaos, segundos_por_par):',
    fonte62,
)
assert n == 1

antigo = 'pausas = cadastradas if descontar_cadastro else dentro'
assert fonte62.count(antigo) == 1
fonte62 = fonte62.replace(
    antigo,
    'pausas = self._intervalos_na_janela(e, s, janelas) '
    'if descontar_cadastro else dentro',
)

funcoes = {}
exec(compile(fonte62, '<c62-em-memoria>', 'exec'), vars(m), funcoes)
intervalo62 = funcoes['_intervalos_da_jornada']


def par(e, s):
    return loc(e), loc(s)


def minuto(x):
    return loc(x).replace(tzinfo=None, second=0, microsecond=0)


def quadro(f, codigo):
    while f is not None and f.f_code is not codigo:
        f = f.f_back
    return f


def uniao(intervalos):
    resposta = []
    for a, z in sorted(set(intervalos)):
        if not resposta or a > resposta[-1][1]:
            resposta.append((a, z))
        else:
            resposta[-1] = (resposta[-1][0], max(z, resposta[-1][1]))
    return resposta


def estado():
    return dict(
        vistos=set(),
        erro_ata=set(),
        conflitos=set(),
        conflitos_entrada=set(),
        duplicados_montagem=set(),
        duplicados_apurados=set(),
        zero_curto=set(),
        zero_exposto=set(),
        parciais=set(),
        parcial_pares=set(),
        pares_sem_dia=set(),
        desconto=Counter(),
        indenizado=Counter(),
    )


def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')


universo = set()
ids_por_mes = {}
zeros = {}
dna_nao_lidos = set()
falhas = set()
resultados = {62: estado(), 63: estado()}


def coletar(mes, versao, ids):
    R = estado()
    impl_i = intervalo62 if versao == 62 else real_i
    impl_m = montagem62 if versao == 62 else real_montagem

    papeis = {}
    geometrias = {}
    cadastros = {}

    codigos = {
        real_ata.__code__, real_g.__code__, real_p.__code__,
        real_mes.__code__, real_fatia.__code__,
        real_cad.__code__, impl_i.__code__,
    }

    def contexto(f):
        base = quadro(f, real_mes.__code__)
        if base is None:
            return None

        rec = quadro(base.f_back, real_fechamento.__code__)
        fatia = quadro(base.f_back, real_fatia.__code__)

        if rec is None:
            return None

        orfa = fatia is None
        if orfa and not 1039 <= rec.f_lineno <= 1042:
            return None

        cid = base.f_locals['colaborador_id']
        return base, rec, orfa, cid

    def conflito(cid, b, dia_ata, turno):
        if (
            b is None
            or getattr(b, 'pk', None) is None
            or (getattr(b, 'tipo', '') or '').upper()[:1] == 'E'
            or turno.data_turno is None
            or turno.data_turno == dia_ata
            or (mes, cid, dia_ata) not in universo
        ):
            return

        registro = (mes, cid, b.pk, dia_ata, turno.data_turno)
        R['conflitos'].add(registro)

        if getattr(turno.entrada, 'pk', None) == b.pk:
            R['conflitos_entrada'].add(registro)

    def trace(f, evento, arg):
        codigo = f.f_code
        if evento == 'call':
            return trace if codigo in codigos else None

        l = f.f_locals

        # Reivindicacao aceita na autoridade da ata.
        # turnos.py:1813-1820
        if codigo is real_ata.__code__:
            if evento == 'line' and f.f_lineno == 1820:
                mapa = l['out']
                guardado = papeis.setdefault(id(mapa), (mapa, {}))
                if l['_reiv'].get(l['_ini_vao']) == 'E':
                    guardado[1][l['_ini_vao']] = l['_d']
            return trace

        # Cobertura real de dias das fatias.
        # fechamento.py:330-333,440
        if codigo is real_fatia.__code__:
            if evento == 'return' and arg is not None:
                cid = l['colab'].pk
                R['vistos'].update(
                    (mes, cid, d) for d in arg.dias_cobertos
                    if (mes, cid, d) in universo
                )
            return trace

        ctx = contexto(f)
        if ctx is None:
            return trace

        base, rec, orfa, cid = ctx

        # Geometria real, ja alimentada com os papeis da ata.
        # motor_calculo_v2.py:505-557
        if codigo is real_g.__code__:
            if evento == 'return' and arg is not None:
                geometrias[id(base)] = arg

                mapa = l.get('_papel')
                _, dias = papeis.get(id(mapa), (None, {}))

                if mapa is not None:
                    for turno in arg:
                        for b in turno.batidas:
                            mi = minuto(b.timestamp)
                            if mi in dias and mapa.get(mi) == 'E':
                                conflito(cid, b, dias[mi], turno)
            return trace

        # Captura tambem a aceitacao direta do periodo pela ata.
        # motor_calculo_v2.py:677,737
        if codigo is real_p.__code__:
            if evento == 'exception' and f.f_lineno == 677:
                R['erro_ata'].add((mes, cid, l['dia']))

            if evento == 'line' and f.f_lineno == 737:
                mi = loc(l['ent']).replace(second=0, microsecond=0)
                b = l['por_minuto'].get(mi)

                if b is not None:
                    for turno in geometrias.get(id(base), ()):
                        if any(
                            getattr(x, 'pk', None) == b.pk
                            for x in turno.batidas
                        ):
                            conflito(cid, b, l['dia'], turno)
            return trace

        # Testemunha da identidade do cadastro efetivamente julgado.
        # motor_calculo_v2.py:2070-2114
        if codigo is real_cad.__code__:
            if evento == 'return' and arg is not None:
                frame_i = quadro(f.f_back, impl_i.__code__)
                if frame_i is not None:
                    cadastros[id(frame_i)] = (
                        getattr(l['celula'], 'pk', None),
                        getattr(l['vinculo_julgado'], 'pk', None),
                    )
            return trace

        # Medidas da pausa calculadas pelo motor real.
        # motor_calculo_v2.py:2132-2190
        if codigo is impl_i.__code__:
            if evento != 'return' or arg is None:
                return trace

            cadastro = cadastros.pop(id(f), None)
            dia = l['dia']
            chave = (mes, cid, dia)
            segundos = sum(l['segundos_por_par'])

            if dia is None:
                R['pares_sem_dia'].update(
                    (mes, cid, par(e, s))
                    for e, s, _, _ in l['pares']
                )
                return trace

            if chave not in universo:
                return trace

            if orfa and dia not in rec.f_locals.get('_alvo', ()):
                return trace

            if (
                chave in zeros
                and zeros[chave][1] is not None
                and cadastro == zeros[chave]
                and 0 < segundos <= 240 * 60
            ):
                R['zero_curto'].add(chave)

                if (
                    l['fonte'] == 'sem intervalo declarado'
                    and l['janelas']
                    and not l['tem_batida']
                    and not any(
                        l['self']._intervalos_na_janela(
                            janela[0], janela[1], l['janelas']
                        )
                        for _, _, janela, _ in l['pares']
                    )
                ):
                    R['zero_exposto'].add(chave)

            # Classificacao de alcance parcial por janela.
            # Le a pausa que o proprio motor descontou.
            if (
                l['fonte'] == 'janela declarada'
                and not l['indenizavel']
                and not l['tem_batida']
                and l['desconto_sem_batida'] > 0
            ):
                motor = l['self']
                pausas = uniao(
                    (loc(a), loc(z))
                    for medida in arg
                    for a, z in medida.pausas
                )

                parcial = any(
                    0 < motor._intra_real(
                        motor._intervalos_na_janela(a, z, pausas)
                    ) < motor._intra_real(((a, z),))
                    for a, z in l['janelas']
                )

                if parcial:
                    R['parciais'].add(chave)
                    for (e, s, _, _), medida in zip(l['pares'], arg):
                        if medida.sem_batida > 0:
 

[truncado em 20000 de 31664 caracteres]

## 18/12 09:33 · sessao 7e4ab9119203 · - · - · origem=Ronald (tmux)

Sonda estática conferida, com o desenho e os pontos de instrumentação encaminhados ao agente principal.

- Universo pela autoridade da competência e janela da empresa. `app/ponto/services/fechamento.py:505-568,830-833`
- Dias visitados pela cobertura real das fatias e pela passada órfã. `app/ponto/services/fechamento.py:330-333,1039-1055`
- Duplicação pelos pares crus dos períodos retornados, preservando multiplicidade. `app/ponto/motor_calculo_v2.py:3237,3346,3603`
- Desconto efetivo sem batida pela medida publicada pelo período, incluindo R3. `app/ponto/motor_calculo_v2.py:2204,3025-3031`
- Comparação c62/c63 pela reversão em memória dos dois hunks funcionais de x_4.
- Execução apenas na sombra, em transação PostgreSQL somente leitura, com falhas identificadas por PK.

Execução da sonda e resultados na frota [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 18/12 09:32 · sessao b058da5eccf4 · - · - · origem=Ronald (tmux)

**Bloqueio 1 procedente, com alcance estático pela porta de produção.** A incidência na frota permanece [nao verificado].

- A grade percorre os dias em ordem reversa e pode casar as duas batidas S com as bordas exatas do dia D, consumindo-as antes da véspera. `app/escala/utils.py:217-252,617-706,1543,1849-1850`
- O cartório monta e lavra essa ata. O fechamento alimenta seus papéis ao motor real. `app/ponto/services/cartorio.py:1365-1376,1607-1609,2181-2186`; `app/ponto/services/fechamento.py:397-418`
- O pareador reconhece a entrada, mas o envelope pode atribuí-la à véspera. A publicação da c63 conserva essa atribuição e o filtro posterior acrescenta o par novamente. `app/ponto/turnos.py:292-331,1240-1290,1384-1416`; `app/ponto/motor_calculo_v2.py:578-592,745-749`

**DECIDIDO PELA LEI L-020/L-087 e pelo juiz único.** Para o período cuja substituição pela ata foi aceita, publique o dia da célula no mesmo mapa antes do filtro. O próprio código define o dia da célula como dia do turno. O juiz dos períodos responde pela ata aceita e a geometria mantém sua cobertura declarada. `app/docs/LEIS.md:71,121`; `app/ponto/turnos.py:3100-3103`; `app/core/juizes.py:215-216,1219-1221`; `app/ponto/motor_calculo_v2.py:606-617`

A publicação usa a entrada real não-E de `por_minuto`, após as guardas existentes e antes da remoção dos períodos. Deve usar a referência original ao mapa, inclusive quando vazio. `app/ponto/motor_calculo_v2.py:654-670,693-706,729-749`

**D9 RED:** D−1 com cadastro 19h–07h e pausa 22h–23h, sem batidas. D com cadastro 00h–06h e pausa 02h–03h, flag False, duas batidas gravadas S às 00h e 06h. Pela ata válida de D, exigir um período, 360 minutos brutos, desconto 60, trabalhado 300, intra zero, nenhuma HE pela ausência de marcação da pausa. Conferir o dia da lavra. `app/escala/models.py:335-354,672-711`; `app/docs/LEIS.md:79-82,121`; `app/ponto/services/dia_pago.py:198-210`

**Mutante:** omitir a publicação da resposta aceita ou usar `setdefault`, conservando D−1 antes do filtro. O RED deve detectar a duplicação e o dia incorreto. `app/ponto/motor_calculo_v2.py:590,745-749` Execução [nao verificado].

A correção localizada cabe em CONTINUAR. A unificação geral das geometrias pertence à MOTOR-LE-O-TURNO, observados os limites do encerramento da PAR. `app/docs/BACKLOG.md:2131,2538,2901`; `app/docs/CORTES.md:688-689`

## 18/12 09:31 · sessao 4fd620fc51b5 · - · - · origem=Ronald (tmux)

**Bloqueio 2 confirmado por alcance estático de uma porta de produção.** Ocorrência na frota [nao verificado].

- O admin permite editar `TipoEscala`, incluindo a flag e o HPD. Sua gravação chama `save()` com `full_clean()`. `app/config/urls.py:24`, `app/escala/admin.py:8-28`, `app/escala/services/cadastro_tipo.py:376-384`, `app/escala/models.py:107,202-210,920-927`.
- A geometria rejeita igualdade nos horários escalares. O HPD exige presença de ambos os horários e valida o piso, cuja exigência de 60 minutos é dispensada quando a flag é True. Assim, o override `08:00–17:00`, `hii=hfi=12:00`, com flag True, atravessa essas guardas. `app/escala/models.py:594-607,645-670,676-703,758-770`.
- O gerador congela os horários do override, incluindo o par degenerado. O leitor produz `fonte='sem intervalo declarado'` e uma janela de comprimento zero. `app/escala/models.py:335-354`, `app/ponto/management/commands/gerar_celulas.py:88-112`, `app/ponto/juiz_batida.py:149-150,166-173,230-241`.

A menor cura é exigir a fonte já julgada, literalmente `fonte == 'janela declarada'`, no ramo novo de D3. Uma segunda pausa positiva continua qualificando o cadastro, pois a fonte resulta da soma dos comprimentos. `app/ponto/juiz_batida.py:149-150`, `app/ponto/motor_calculo_v2.py:2144-2153`.

**RED proposto:** tipo com HPD acima, célula congelada, flag True, ata válida e batidas E08:00 S11:00. Previsto 540, efetivo 180, desconto zero, devido/suprimido/indenizado 60. O mutante que retira a verificação da fonte volta a zerar os três últimos valores. `app/escala/utils.py:2419-2435,2466-2481`, `app/ponto/motor_calculo_v2.py:2042-2050,2063-2068,2179-2182`. Execução [nao verificado].

Na sonda, a identidade do vínculo deve ser `escala_geradora_id`, referencial escolhido pelo juiz de vínculo. Para detectar a degeneração, `any(i == f for i, f in _pausas_do_dna(marcos))` usa a normalização do leitor real e exclui pares ausentes. `app/escala/alimentacao.py:243-259,281-302`, `app/ponto/juiz_batida.py:75-86,166-173`.

## 18/12 09:30 · sessao 28773047f64e · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 55 | proximo: executar sonda na sombra c63 | onde: x_1_deltas.txt:21

## 1. Classificação pela regra

Os 55 dias admitem uma classificação provisória por mecanismo. A certificação individual exige conhecer a flag, o cadastro vigente e os períodos efetivamente trabalhados. [x_1_deltas.txt:21–75; nao verificado]

| Classe | Dias | Resultado exigido pela regra |
|---|---:|---|
| A. Desconto novo | 28 | Flag False, pausa integral alcançada de 60 minutos, desconto 60, indenização zero e HE da pausa zero. D1/D6. |
| B. Indenização nova | 9 | Flag True, pausa devida de 60 minutos sem gozo, indenização 60 e desconto zero. |
| C. Turno curto | 5 | D3, devido, desconto, suprimido e indenizado iguais a zero. |
| D. Reatribuição de jornada | 7 | Publicar o trabalho no dia julgado pela autoridade, respeitando a competência. D1. |
| E. Outros ou mistos | 6 | Exigem explicação adicional. |
| **Total** | **55** | |

[x_1_deltas.txt:21–75; x_5_clausulas.md:11–18]

### A — 28 dias

Os 16 candidatos a desconto integral e os 12 candidatos a desconto parcial estão discriminados na seção 3. A redução de HE é compatível com D6 quando elimina excedente correspondente à pausa. A existência desse excedente precisa ser demonstrada individualmente. [x_5_clausulas.md:12,17–18]

### B — 9 dias

Todos apresentam exclusivamente `intra 0 → 60`.

- **Comp. 10** — col129 21/09, col922 21/09, 22/09, 23/09, 01/10 e 13/10.
- **Comp. 11** — col94 28/10, col389 28/10 e col866 04/11.

[x_1_deltas.txt:21,33–37,49,56,71]

Fecham com a regra se a pausa devida for 60, a flag for True e o gozo for zero. [nao verificado]

### C — 5 dias

| Competência | Colab | Dias |
|---|---:|---|
| 10 | 723 | 03/10, 13/10 |
| 10 | 892 | 28/09 |
| 11 | 723 | 26/10, 27/10 |

[x_1_deltas.txt:27–28,30,65–66]

Os cinco têm `intra 60 → 0`. D3 autoriza esse resultado nas condições de turno curto sem oportunidade de gozo ou ausência de par fechado. As durações e janelas desses cinco dias ainda precisam ser confirmadas. [x_5_clausulas.md:14; nao verificado]

### D — 7 dias

| Colab | Dia que ganha trabalho | Dia cuja linha desaparece |
|---|---|---|
| 37 | 14/11 | 15/11 |
| 200 | 29/10 | 30/10 |
| 302 | 20/11 | [nao verificado] |
| 727 | 10/11 | 11/11 |

[x_1_deltas.txt:46–47,50–52,67–68]

A associação é compatível com D1. Os três registros subsequentes têm todas as rubricas zeradas nas duas candidatas. A transferência dos períodos e a conservação do trabalho ainda precisam ser demonstradas. [x_1_deltas.txt:47,51,68; nao verificado]

### E — 6 dias que não fecham integralmente com um mecanismo isolado

| Competência | Colab e dia | Delta que exige explicação |
|---|---|---|
| 10 | 297 02/10 | Normais +6,25 e noturno +7,14 |
| 10 | 297 12/10 | Normais e HE100 +4,27, noturno +4,88 |
| 10 | 354 24/09 | Normais anteriores mascaradas |
| 10 | 478 29/09 | Intra +60 juntamente com normais +4,10 |
| 11 | 865 09/11 | Nascimento de HE50 de 18,51 |
| 11 | 999 10/11 | Intra +10 juntamente com normais +3,56 |

[x_1_deltas.txt:22,24–26,70,73]

O componente de indenização do col478 é compatível com B. Seu ganho de trabalho exige uma segunda explicação. O col999 pode ser compatível com D5 se houver alteração legítima da pausa devida ou do gozo reconhecido. [x_5_clausulas.md:16; nao verificado]

**Divergência do censo:** dos 22 casos de x_4, 21 constam em x_1. O col727 de 25/10, competência 11, aparece somente em x_4. [x_4_procedencia.txt:21; x_1_deltas.txt:21–75]

## 2. Explicação dos casos estranhos no código

Os caminhos abaixo existem na cópia da candidata. A passagem efetiva de cada colaborador por esses caminhos permanece [nao verificado].

### Col37, col200, col302 e col727 — trabalho que sai de zero

Existem dois efeitos possíveis da mesma cura.

1. A c63 publica o dia da entrada reconhecida pela ata antes de converter os turnos em períodos. O juiz pode atribuir uma entrada de madrugada à jornada da véspera. A correção altera tanto o filtro de substituição dos períodos pela ata quanto a atribuição à competência. [app/ponto/motor_calculo_v2.py:581–592,745–749,2809–2810,2861–2864; app/ponto/turnos.py:287–316]

2. O dia julgado também posiciona os marcos da janela de HE. Com o marco na data civil errada, uma entrada de madrugada pode acabar efetivamente deslocada para depois da saída. A duração fica zerada. Com o dia correto, o período recupera trabalho e noturno. [app/ponto/janela_he.py:20–60; app/ponto/motor_calculo_v2.py:1702–1720,3247–3259,1087–1090]

Há um teste específico da c63 com entrada gravada S às 00h00, pertencente à véspera, que exige 420 minutos trabalhados, desconto 60 e publicação no dia correto. [app/ponto/tests/test_intervalo_pre_assinalado.py:156–180] [nao verificado]

A hipótese explica os quatro nascimentos e as três linhas subsequentes que somem. A correspondência exata entre os períodos anteriores e posteriores está [nao verificado].

### Precedência entre os dois juízos — D1

O mapa inicial publica somente as batidas gravadas E. A alimentação da c63 acrescenta as entradas reconhecidas pelo motor que possuem outro tipo gravado, excluindo as atas recusadas. Usa `setdefault`, preservando valores que já existam para o instante. [app/ponto/motor_calculo_v2.py:970–980,582–591]

Portanto, para uma chave já publicada prevalece o dia do juiz inicial. Para uma entrada S cuja chave estava ausente prevalece o dia do turno reconhecido pela autoridade alimentada pela ata. [app/ponto/motor_calculo_v2.py:590–591,976–979] [nao verificado]

O teste de divergência simula um julgamento anterior com entrada S. Como essa entrada fica fora da publicação inicial, o teste verifica a segunda situação. Uma colisão real de E e S no mesmo instante permanece [nao verificado]. [app/ponto/tests/test_intervalo_pre_assinalado.py:123–150] [nao verificado]

### Col446 — 20/11

O trabalho cai de 327,94 para 267,94 minutos e a HE100 acompanha exatamente os mesmos 60 minutos. [x_1_deltas.txt:61]

Isso é compatível com a dobra calculada sobre o trabalho efetivo. Primeiro a pausa reduz os minutos trabalhados. Se houver feriado sujeito à dobra, a HE100 é calculada sobre essa base, descontado eventual intervalo indenizado. [app/ponto/motor_calculo_v2.py:1980–1998,3247–3249,3272–3278]

A regra de D6 permite retirar os 60 minutos da pausa de ambas as rubricas. O enquadramento efetivo desse dia na dobra está [nao verificado]. [x_5_clausulas.md:17]

### Col865 — 09/11

O resultado de 498,5140865 minutos trabalhados contém exatamente 18,5140865 minutos acima de 480, valor da HE50 que nasce. [x_1_deltas.txt:70]

O motor calcula o excedente sobre o limite da jornada, ajustado pelo intervalo suprimido indenizado, e descarta excedentes dentro da tolerância. [app/ponto/motor_calculo_v2.py:2001–2039,3529–3546,3766–3779]

Se o previsto aplicável for 480 e o ganho corresponder a trabalho efetivo, o nascimento da HE50 fecha com D6. A origem desse ganho, o previsto e a magnitude anterior de trabalho estão [nao verificado].

### Col999 — 10/11

O aumento da indenização é exatamente 10 minutos. O aumento de normais é 3,56088 minutos. [x_1_deltas.txt:73]

Em x_4 aparece o número 56,922203, sem identificação explícita do campo. [x_4_procedencia.txt:27]

A conta permite duas hipóteses.

| Devido | Gozado | Indenizado |
|---:|---:|---:|
| 60 | 56,922203 | 3,077797 |
| 70 | 56,922203 | 13,077797 |
| 60 | 46,922203 | 13,077797 |

[x_1_deltas.txt:73; x_4_procedencia.txt:27]

A recuperação do cadastro pode alterar o devido. A mudança da janela efetiva ou de sua base pode alterar o gozo computado. Ambos os mecanismos estão no cálculo do intervalo. [app/ponto/motor_calculo_v2.py:2042–2068,2161–2189]

D5 exige preservar a indenização correspondente ao déficit efetivo. Qual das hipóteses ocorreu está [nao verificado].

### Col944 — 11/10

A redução é exatamente 53 minutos. [x_1_deltas.txt:44]

A candidata recorta a pausa cadastrada pela interseção com a janela efetiva do par. Também admite duração declarada e cadastros com quantidades diferentes de 60 minutos. [app/ponto/motor_calculo_v2.py:2145–2173,2266–2274]

Pode ser uma pausa de 60 alcançada durante 53 minutos. Também pode decorrer de outra duração cadastrada ou de alteração concomitante das pontas efetivas. [nao verificado]

### Demais ganhos de trabalho

Os aumentos do col297 em 02/10 e 12/10 têm variação de noturno proporcional a `60/52,5`. Isso é compatível com recuperação de minutos efetivos noturnos pela janela corrigida. O col478 também pode ter ganho minutos na janela simultaneamente à recuperação do cadastro indenizável. [x_1_deltas.txt:22,24,26; app/ponto/motor_calculo_v2.py:1087–1095,1843–1881]

A causa individual desses ganhos e a do col354 estão [nao verificado].

## 3. Alcance parcial da pausa — D7

### Os 12 candidatos a desconto parcial

| Comp. | Colab | Dia | Queda de normais (min) | Referência |
|---|---:|---|---:|---|
| 10 | 944 | 11/10 | 53,00 | x_1_deltas.txt:44 |
| 11 | 32 | 09/11 | 36,76 | x_1_deltas.txt:45 |
| 11 | 328 | 29/10 | 58,79 | x_1_deltas.txt:53 |
| 11 | 358 | 30/10 | 57,74 | x_1_deltas.txt:54 |
| 11 | 362 | 06/11 | 57,67 | x_1_deltas.txt:55 |
| 11 | 428 | 10/11 | 47,85 | x_1_deltas.txt:57 |
| 11 | 444 | 31/10 | 58,44 | x_1_deltas.txt:58 |
| 11 | 469 | 31/10 | 59,52 | x_1_deltas.txt:62 |
| 11 | 567 | 19/11 | 56,62 | x_1_deltas.txt:64 |
| 11 | 850 | 15/11 | 59,24 | x_1_deltas.txt:69 |
| 11 | 911 | 01/11 | 40,10 | x_1_deltas.txt:72 |
| 11 | 1051 | 19/11 | 46,88 | x_1_deltas.txt:75 |

### Os 16 candidatos a desconto integral de 60

- **Comp. 10** — col297 05/10, col820 29/09, col915 10/10 e 16/10, col924 23/09, 02/10, 03/10, 08/10, 09/10 e 14/10. [x_1_deltas.txt:23,29,31–32,38–43]
- **Comp. 11** — col60 10/11, col446 25/10, 27/10 e 20/11, col469 13/11, col1036 14/11. [x_1_deltas.txt:48,59–61,63,74]

**Impacto da decisão aberta.** Se os 12 candidatos tiverem pausa fixa de 60, flag False, ausência de pausa batida e queda de normais correspondente à interseção, a opção B retiraria outros **87,40 minutos** no conjunto. Essas condições ainda estão [nao verificado]. [x_6_lei_aberta.txt:1; x_1_deltas.txt:44–45,53–55,57–58,62,64,69,72,75]

A lista definitiva dos dias afetados depende da sonda. Uma queda inferior a 60 também pode decorrer de cadastro menor ou de alteração da janela, inclusive em dias com outros deltas. [nao verificado]

D7 exige conservar a regra enquanto a pergunta estiver aberta. O teste existente contempla pausa de 75 minutos, alcance parcial de 30 e ausência de alcance. [x_5_clausulas.md:18; app/ponto/tests/test_intervalo_pre_assinalado.py:726–742]

Os dois exemplos da pergunta de lei, col1023 em 06/11 e col446 em 01/11, estão fora dos 55 alvos. [x_6_lei_aberta.txt:1; x_1_deltas.txt:21–75]

## 4. Sonda única de leitura — c63

A sonda incorpora os 55 alvos, conserva o protocolo transacional do x_3 e captura tanto o cadastro vigente quanto aquele efetivamente consultado pelo motor, inclusive quando a consulta recebe `dia=None`. [x_3_sonda_modelo.py; app/ponto/motor_calculo_v2.py:2070–2134]

Usa `calcular_devido=True`, disponível na cópia, para alcançar também as empresas guardadas em modo leitura. Os dias sem períodos são contabilizados pela cobertura da fatia. [app/ponto/services/fechamento.py:627–651,413–444,766–784]

A compatibilidade foi conferida por leitura do código. Execução na sombra [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import logging
logging.disable(logging.CRITICAL)

import json
from collections import defaultdict
from datetime import date, datetime, time, timedelta
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
from ponto.models import Batida
from ponto.services import dia_pago, fechamento as f

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

lista = {
    10: {
        129: '09-21',
        297: '10-02 10-05 10-12',
        354: '09-24',
        478: '09-29',
        723: '10-03 10-13',
        820: '09-29',
        892: '09-28',
        915: '10-10 10-16',
        922: '09-21 09-22 09-23 10-01 10-13',
        924: '09-23 10-02 10-03 10-08 10-09 10-14',
        944: '10-11',
    },
    11: {
        32: '11-09',
        37: '11-14 11-15',
        60: '11-10',
        94: '10-28',
        200: '10-29 10-30',
        302: '11-20',
        328: '10-29',
        358: '10-30',
        362: '11-06',
        389: '10-28',
        428: '11-10',
        444: '10-31',
        446: '10-25 10-27 11-20',
        469: '10-31 11-13',
        567: '11-19',
        723: '10-26 10-27',
        727: '11-10 11-11',
        850: '11-15',
        865: '11-09',
        866: '11-04',
        911: '11-01',
        999: '11-10',
        1036: '11-14',
        1051: '11-19',
    },
}

alvo = {
    (mm, cid, date.fromisoformat('2026-' + d))
    for mm, colabs in lista.items()
    for cid, ds in colabs.items()
    for d in ds.split()
}
assert len(alvo) == 55

loc = m.localizar
real_g = m.turnos_via_autoridade
real_i = m.MotorBase._intervalos_da_jornada
real_c = m.MotorBase._cadastro_intervalo_da_jornada
real_mes = m.MotorBase.calcular_mes
real_ap = f.apurar_por_fatia
real_fech = f.recalcular_fechamento_mes

mes = [None]
um = timedelta(days=1)

papeis = defaultdict(list)
geometria = defaultdict(list)
usadas = defaultdict(list)
mapas = defaultdict(list)
respostas = {}
orfas = {}
cad_lido = []
vistos = set()

campos = dict(
    devido='intra_devida',
    gozado='intra_gozada',
    desconto='intra_descontada',
    suprimido='intra_suprimida',
    indenizado='minutos_intrajornada_indenizada',
)


def ts(t):
    return loc(t).isoformat() if t is not None else None


def cadastro(r):
    n, fonte, janelas, flag = r
    return dict(
        minutos=n,
        fonte=fonte,
        flag=flag,
        janela=[(ts(e), ts(s)) for e, s in janelas],
    )


def bat(b):
    if b is None:
        return None
    return dict(
        pk=b.pk,
        hora=ts(b.timestamp),
        tipo=b.tipo,
        papel=getattr(b, '_papel_ata', None),
        is_intervalo=getattr(b, 'is_intervalo', None),
    )


def c(self, dia, escala, vinculo):
    r = real_c(self, dia, escala, vinculo)
    cad_lido.append(cadastro(r))
    return r


def g(self, batidas):
    r = real_g(self, batidas)
    cid = self._colab_do_calculo
    vinculo = getattr(getattr(self, '_ec', None), 'pk', None)

    for b in getattr(r, 'batidas', ()):
        papeis[mes[0], cid, b.pk].append(dict(
            vinculo=vinculo,
            papel=getattr(b, '_papel_ata', None),
        ))

    for t in r:
        geometria[mes[0], cid].append(dict(
            dia=t.data_turno,
            vinculo=vinculo,
            recusada=t.data_turno in getattr(r, 'atas_recusadas', ()),
            entrada=bat(t.entrada),
            saida=bat(t.saida),
            batidas=[bat(b) for b in t.batidas],
        ))
    return r


def i(self, dia, pares, reconhecidos, escala, vinculo,
      pausas_posicionais=None):
    n = len(cad_lido)

    r = real_i(
        self, dia, pares, reconhecidos, escala,
        vinculo, pausas_posicionais,
    )

    fr = sys._getframe(1)
    while fr and fr.f_code is not real_mes.__code__:
        fr = fr.f_back

    cid = getattr(vinculo, 'colaborador_id', None)
    cid = cid or self._colab_do_calculo
    atribuicoes = {}

    if fr:
        l = fr.f_locals
        atribuicoes = {
            (loc(e), loc(s)): d
            for e, s, d, *_ in l.get('pares_atribuidos', ())
            if s is not None
        }

        for d, trechos in l.get(
            'trechos_abertos_por_dia', {}
        ).items():
            for e, s, *_ in trechos:
                atribuicoes.setdefault((loc(e), loc(s)), d)

    for (e, s, janela, intervalos), med in zip(pares, r):
        d = atribuicoes.get((loc(e), loc(s)), dia)
        k = (mes[0], cid, d)

        if k not in alvo:
            continue

        usadas[k].append(dict(
            dia_consultado=dia,
            vinculo=getattr(vinculo, 'pk', None),
            par=[ts(e), ts(s)],
            efetivo=[ts(janela[0]), ts(janela[1])],
            fim_base=ts(janela[4]) if len(janela) == 5 else
                     ts(janela[1]),
            cadastro=cad_lido[n:],
            intervalos_reconhecidos=[
                (ts(a), ts(z)) for a, z in intervalos
            ],
            pausas_descontadas=[
                (ts(a), ts(z)) for a, z in med.pausas
            ],
            devido=med.devido,
            gozado=med.gozado,
            desconto=med.desconto,
            desconto_sem_batida=med.sem_batida,
            suprimido=med.suprimido,
            indenizado=med.indenizado,
        ))

    return r


def calcular_mes(self, batidas, data_ini, data_fim,
                 tipo_escala=None, escala_colaborador=None,
                 colaborador_id=None):
    r = real_mes(
        self, batidas, data_ini, data_fim,
        tipo_escala=tipo_escala,
        escala_colaborador=escala_colaborador,
        colaborador_id=colaborador_id,
    )

    cid = colaborador_id or self._colab_do_calculo

    for e, d in (
        getattr(self, '_dia_turno_juiz_calc', None) or {}
    ).items():
        mapas[mes[0], cid].append(dict(
            entrada=ts(e),
            dia=d,
            fatia=[data_ini, data_fim],
        ))

    # Passada O85 de dias descobertos pelo vínculo.
    fr = sys._getframe(1)
    while fr and fr.f_code is not real_fech.__code__:
        fr = fr.f_back

    if fr and fr.f_locals.get('_motor_orfa') is self:
        for d in fr.f_locals.get('_alvo', ()):
            k = (mes[0], cid, d)
            if k in alvo:
                orfas[k] = r
                vistos.add(k)

    return r


def ap(colab, ini, fim, batidas, escalas, celulas,
       montar_motor, **kw):
    r = real_ap(
        colab, ini, fim, batidas, escalas,
        celulas, montar_motor, **kw,
    )

    for k in alvo:
        mm, cid, d = k
        if mm == mes[0] and cid == colab.pk and ini <= d <= fim:
            coberto = d in r.dias_cobertos
            respostas[k] = (r.resultado, coberto)
            if coberto:
                vistos.add(k)

    return r


def periodo(p, d):
    return dict(
        dia=d,
        entrada=ts(p.entrada),
        saida=ts(p.saida),
        efetivo=[ts(p.efetivo_entrada), ts(p.efetivo_saida)],
        pausas=[
            (ts(e), ts(s)) for e, s in p.intervalos_do_motor
        ],
        aberto=p.turno_aberto,
        ft=p.folga_trabalhada,
        trabalhado=p.minutos_trabalhados,
        HE50=p.minutos_extra_50,
        HE100=p.minutos_extra_100,
        noturno=p.minutos_noturnos_legais,
        atraso=p.minutos_atraso,
        saida_antecipada=p.minutos_saida_antecipada,
        **{k: getattr(p, v) for k, v in campos.items()},
    )


def periodos_proximos(r, ds):
    ps = []

    for p in r.periodos + r.periodos_ft:
        dia = r.dia_da_jornada.get(id(p))
        civil_e = loc(p.entrada).date()
        civil_s = loc(p.saida).date() if p.saida else None

        if dia in ds or civil_e in ds or civil_s in ds:
            ps.append(periodo(p, dia))

    return ps


def imprimir(k):
    mm, cid, d = k
    ds = (d, d + um)

    # Pergunta independente ao mesmo leitor do cadastro.
    # Funciona também para dia sem par fechado.
    leitor = m.MotorBase()
    leitor._colab_do_calculo = cid
    vigente = cadastro(real_c(leitor, d, None, None))

    ini = loc(datetime.combine(d, time.min))
    fim = loc(datetime.combine(d + 2 * um, time.min))

    bs = [
        dict(
            pk=b.pk,
            hora=ts(b.timestamp),
            tipo=b.tipo,
            aprovada=b.aprovada,
            is_intervalo=b.is_intervalo,
            retratada_em=ts(b.retratada_em),
            papel_ata=papeis.get((mm, cid, b.pk), []),
        )
        for b in Batida.objects.filter(
            colaborador_id=cid,
            timestamp__gte=ini,
            timestamp__lt=fim,


[truncado em 20000 de 22771 caracteres]

## 18/12 09:27 · sessao f2e678f3b319 · - · - · origem=Ronald (tmux)

Sonda completa enviada ao agente principal, com os 55 alvos, guardas de leitura da sombra, cadastro vigente, batidas raspadas, papéis da ata, períodos atribuídos, medidas e contagem de cobertura real pelo motor. Conferida estaticamente, sem execução na sombra. [nao verificado]

## 18/12 09:27 · sessao 6ecc2dc6dde2 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir D1 e fechar as fronteiras D3/D7 | onde: app/ponto/motor_calculo_v2.py:745

## BLOQUEIO

**1. D1 — a complementação do mapa pode duplicar um período.**

Contraexemplo deduzido pela regra:

- Véspera D−1 com DNA 19h–07h, sem batidas. Dia D com DNA 00h–06h e ata válida reconhecendo `00:00 S → 06:00 S`.
- A autoridade reconhece a entrada gravada S, mas atribui o turno à véspera pelo envelope noturno. `app/ponto/turnos.py:292-316,1241-1290`
- A c63 publica `entrada → D−1`. Ao processar a ata de D, o filtro conserva o período da geometria, pois sua chave aponta para D−1, e acrescenta novamente o mesmo par. `app/ponto/motor_calculo_v2.py:590,745-749`
- A c62, com chave ausente, removia o período pela data civil D antes de acrescentá-lo. A duplicação é nova. Ambos os períodos podem chegar à apuração e à lavra. `app/ponto/motor_calculo_v2.py:2806-2809,2898-2899,2963-2973,3007`

Execução desse contraexemplo e ocorrência na frota [nao verificado].

**2. D3/D4 — a condição alcança uma terceira fonte.**

A condição exige `janelas` preenchidas, independentemente do valor de `fonte`. Um DNA congelado com `hii=hfi=12:00` produz `fonte='sem intervalo declarado'`, mas pode entregar uma janela de comprimento zero. Com 180 minutos efetivos, previsto superior a 360 e flag True, a c62 apurava devido de 60 e a c63 passa a zero. `app/ponto/juiz_batida.py:149-150,166-173,230-241`; `app/ponto/motor_calculo_v2.py:2042-2050,2151-2152,2179`

O cadastro nominal rejeita esse par degenerado. O leitor do DNA congelado admite sua representação. A existência desses registros em produção está [nao verificado]. `app/escala/models.py:661-670`

**3. D7 — a regra de interseção foi preservada, mas D1 altera resultados parcialmente alcançados.**

Tomando o próprio caso comercial de janela 12h–13h15 e jornada 12h45–19h, com entrada gravada S reconhecida pela ata:

| Versão | Trabalhado | Desconto | Indenização |
|---|---:|---:|---:|
| c62, chave ausente | 375 | 0 | 0 |
| c63, dia publicado | 345 | 30 | 0 | [nao verificado]

Dedução por `app/ponto/motor_calculo_v2.py:587-590,2076-2111,2797-2803,2158-2174` e gabarito parcial em `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742`.

A mudança decorre da correção de procedência de D1. Pela exigência expressa de conservar o resultado parcial em D7, a combinação das duas cláusulas precisa ser resolvida antes do pouso. Execução [nao verificado]. [nao verificado]

## Conferência D1

A complementação ocorre no **mesmo dicionário**, antes do adaptador e da substituição pela ata. O chamador sem `_dia_juiz_para_marco` conserva o comportamento da montagem. `app/ponto/motor_calculo_v2.py:578-592,2733-2741`

A ordem dos leitores está correta.

| Leitor | Evidência |
|---|---|
| Substituição pela ata | `app/ponto/motor_calculo_v2.py:745-749` |
| L-097 e L-084 | `app/ponto/motor_calculo_v2.py:1702-1754` |
| Folga e feriado | `app/ponto/motor_calculo_v2.py:2884-2898,3263,3624` |
| Cauda R3 | `app/ponto/motor_calculo_v2.py:2938-2955` |
| DSR | `app/ponto/motor_calculo_v2.py:3063,3123-3128` |
| Partido e Comercial | `app/ponto/motor_calculo_v2.py:3388-3399,3684-3690` |
| Lavra | `app/ponto/services/dia_pago.py:198-210` |

L-084, R3 e a confirmação da virada continuam consultando também os turnos do juiz anterior à ata. A completude do mapa, portanto, não garante concordância entre todas as geometrias. `app/ponto/motor_calculo_v2.py:1752-1762,2768-2790,2903-2923`

### Casos de fronteira

- **Ata recusada:** a publicação exclui `data_turno` recusada, e o adaptador exclui as entradas recusadas. `app/ponto/motor_calculo_v2.py:584-590`; `app/ponto/adaptador_motor.py:54-81`
- **Batida reivindicada por dois turnos:** prevalece a primeira reivindicação da ata. A segunda é recusada. `app/ponto/turnos.py:1813-1820`
- **Duas entradas no mesmo instante:** duplicatas consecutivas do mesmo tipo são eliminadas. Minuto com mais de uma batida impede a alimentação pela ata. `app/ponto/motor_calculo_v2.py:983-998`; `app/ponto/turnos.py:1624-1629,1671-1672`
- **Troca de vínculo:** permanece a exigência de confirmação das duas pontas pelos dois juízos. Na divergência, permanece a herança. O bloqueio 1 demonstra que a nova publicação pode produzir conflito antes dessa etapa. `app/ponto/motor_calculo_v2.py:2823-2844`
- **Partido:** recebe a complementação antes de retornar pela guarda que exclui a substituição pela ata. Conserva a geometria dos blocos. `app/ponto/motor_calculo_v2.py:527-531,582-592,620-631,3328-3343`
- **Sem julgamento genuíno:** a chave da pausa continua exigindo procedência julgada. D2 preservado. `app/ponto/motor_calculo_v2.py:2797-2803,2843-2844`

## Conferência D3/D4/D7

- Dois pares somando até 240 minutos entram na condição se ambos estiverem fora da janela e não houver pausa reconhecida. Uma interseção positiva em qualquer par impede a condição. `app/ponto/motor_calculo_v2.py:2144-2153`
- Encostar exatamente na borda equivale a interseção vazia, porque o recorte exige `_f > _i`. `app/ponto/motor_calculo_v2.py:2269-2273`
- Acima de 240 minutos, a fórmula da pausa permanece equivalente à c62 para os mesmos pares e cadastro. `app/ponto/motor_calculo_v2.py:2144-2179`
- Para uma pausa parcialmente alcançada com procedência já julgada, D7 preserva o recorte de 30 minutos. O teste anterior permanece intacto. `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742`

## RED e certificação

O anexo registra candidata com rc=0 e 621 testes, contra RED com rc=1, 13 falhas e 12 falhas esperadas. `x_9_red.txt:1-15` [nao verificado]

Os gabaritos de desconto 60, indenização zero e HE efetiva de 30 derivam da L-031/L-032. O piso zero até quatro horas consta na autoridade legal do cadastro. `app/docs/LEIS.md:79-82`; `app/escala/models.py:6-20`

O dublê `juiz_com_a_mesma_entrada` comprova a precedência do preenchimento de S diante de uma resposta anterior divergente. Ele não comprova que essa divergência seja produzida pelo juiz real, nem cobre o conflito entre dia da ata e dia da geometria do bloqueio 1. `app/ponto/tests/test_intervalo_pre_assinalado.py:124-154`

Tracebacks completos dos REDs, execução independente dos mutantes e texto literal de INTERVALO-TURNO-CURTO-1712-1710 [nao verificado].

## FILA

1. **Entrada S consumida como intervalo:** se a geometria não produzir `Turno.entrada`, mas a substituição posterior pela ata reconhecer o par, a chave pode continuar ausente. Furo preexistente, preservado pela c63. `app/ponto/turnos.py:1378-1383`; `app/ponto/motor_calculo_v2.py:585-590,697-749`
2. **Quantidade da pausa parcialmente alcançada:** permanece a pergunta de lei registrada no x_6. O recorte quantitativo da c62 continua no código. `app/ponto/motor_calculo_v2.py:2164-2174,2269-2273`

## Escopo e proteção

O delta fornecido abrange somente os dois arquivos autorizados. A cura introduz uma publicação em memória e nenhuma operação de escrita. O caminho existente de fechamento pode persistir valores alterados, quando autorizado pela guarda. `x_1_delta_c62_c63.patch`; `app/ponto/services/fechamento.py:1079-1087,1425-1442`; `app/ponto/services/dia_pago.py:393-395`

GUARDA_COMPETENCIA permanece no escritor existente. Efeito numérico sobre competências exportadas, DIFF na sombra dos 22 alvos e identidade Git do hash solicitado [nao verificado].

Nenhum arquivo foi criado, editado ou apagado.

## 18/12 09:26 · sessao 14ade0e0a6f1 · - · - · origem=Ronald (tmux)

**Classificação condicional dos 55 registros**, pelas cláusulas fornecidas.

| Classe | Dias | Fundamentação |
|---|---:|---|
| A | 28 | Queda de normais compatível com desconto recuperado. D1/D6 exigem flag False, desconto da pausa alcançada e HE da pausa zero. |
| B | 10 | Nove valores intra exclusivamente de 0 para 60, mais col478, que também apresenta aumento de normais. |
| C | 5 | Intra de 60 para zero, compatível com D3 se comprovado turno curto sem pausa batida, janela inteiramente fora do turno ou ausência de par fechado. |
| D | 7 | Quatro dias com trabalho anteriormente zerado e três registros subsequentes zerados em ambas as candidatas. Exigem confrontar os períodos atribuídos. |
| E | 5 | col297 02/10 e 12/10, col354 24/09, col865 09/11, col999 10/11. |

Referências: x_1_deltas.txt:21-75, x_5_clausulas.md:11-18. Flags, cadastros e geometria integral dos dias [nao verificado].

A classe B contém nove casos puros (x_1_deltas.txt:21,33-37,49,56,71). O col478 (x_1_deltas.txt:26) também exige explicação para +4,09958 minutos normais. Se a classificação exigir mecanismo exclusivo, resulta B=9 e E=6.

**Pausa parcial.** As 16 quedas de exatamente 60 estão em x_1_deltas.txt:23,29,31-32,38-43,48,59-61,63,74. Os 12 candidatos a desconto parcial são:

| Colab | Dia | Queda |
|---|---|---:|
| 944 | 11/10 | 53,00 |
| 32 | 09/11 | 36,76 |
| 328 | 29/10 | 58,79 |
| 358 | 30/10 | 57,74 |
| 362 | 06/11 | 57,67 |
| 428 | 10/11 | 47,85 |
| 444 | 31/10 | 58,44 |
| 469 | 31/10 | 59,52 |
| 567 | 19/11 | 56,62 |
| 850 | 15/11 | 59,24 |
| 911 | 01/11 | 40,10 |
| 1051 | 19/11 | 46,88 |

Referências: x_1_deltas.txt:44,45,53-55,57-58,62,64,69,72,75.

Se todos tiverem cadastro de 60 minutos, flag False e a queda de normais representar a interseção efetiva, a opção B descontaria mais 87,40 minutos. Essa equivalência depende dos dados cadastrais e das batidas [nao verificado]. A D7 conserva o comportamento enquanto a questão estiver aberta. (x_5_clausulas.md:18, x_6_lei_aberta.txt:1.)

**Divergências do material.**

- A interseção entre os 22 casos x4 e os 55 casos x1 é 21. Col727 25/10, comp11, encontra-se somente em x4. (x_4_procedencia.txt:21, x_1_deltas.txt:21-75.)
- Os valores anteriores de normais dos col354 e col865 foram mascarados como `[cpf]`. A magnitude das mudanças permanece [nao verificado]. (x_1_deltas.txt:25,70.)
- As linhas subsequentes dos col37, col200 e col727 têm nove rubricas iguais a zero em ambas as versões. A transferência de trabalho necessita dos períodos atribuídos. (x_1_deltas.txt:47,51,68.)
- Os exemplos col1023 06/11 e col446 01/11 da pergunta de lei estão fora dos 55. Os 69 dias medidos em outro universo não determinam a incidência da questão neste conjunto. (x_6_lei_aberta.txt:1, x_1_deltas.txt:21-75.)

## 18/12 09:16 · sessao b614b0eaf4ef · O156 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar teste e mutantes c2 | onde: app/chamados/veredito_lavrado.py:90

- D1 cumprida. O teste exige cabeçalho, uma linha por data publicada em ordem e uma linha `Total Trabalhado`. (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:364-370`)
- D2 cumprida. Alteração restrita ao teste indicado. (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:364-370`)
- Execução local interrompida por ausência de `django.db`. Resultado verde e morte dos mutantes [nao verificado]. [nao verificado]
- Ambos os diffs passaram em `git apply --check`. (`app/relatorios/pdf_espelho.py:695-702`)

### c2_duplica_dia

RED esperado pela repetição da primeira data (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:369`).

```diff
diff --git a/app/relatorios/pdf_espelho.py b/app/relatorios/pdf_espelho.py
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -695,6 +695,7 @@
     if len(rows) == 1:
         rows.append(['—', '', 'Sem batidas no mes', ''] + ['']*len(_rub_on) + [''])
     else:
+        rows.insert(2, rows[1][:])
         # O156: soma dos minutos de cada dia que a coluna imprime. A folga e uma parcela do total.
         totais = [('Total Trabalhado', total_min)]
         if folga_min:
```

### c2_omite_total

RED esperado pela ausência do rótulo final (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:368`).

```diff
diff --git a/app/relatorios/pdf_espelho.py b/app/relatorios/pdf_espelho.py
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -696,7 +696,7 @@
         rows.append(['—', '', 'Sem batidas no mes', ''] + ['']*len(_rub_on) + [''])
     else:
         # O156: soma dos minutos de cada dia que a coluna imprime. A folga e uma parcela do total.
-        totais = [('Total Trabalhado', total_min)]
+        totais = []
         if folga_min:
             totais.append(('Folga trabalhada (incluída no total)', folga_min))
         for rotulo, minutos in totais:
```

## 18/12 09:07 · sessao 7d79d4796003 · O156 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executa suite real e confere RED/mutantes | onde: app/manage.py:11

## O156 — cura entregue

D1 a D6 implementadas nos cinco arquivos autorizados.

- Total da coluna calculado pela soma dos minutos inteiros exibidos diariamente. `app/relatorios/pdf_espelho.py:327,618,699`
- Parcela de folga trabalhada, incluindo folga-feriado, derivada na origem e publicada pelo espelho. `app/ponto/services/dia_pago.py:913,953`, `app/ponto/services/espelho.py:804,851`
- Travessões contribuem zero. Tabela vazia conserva sua apresentação. `app/relatorios/pdf_espelho.py:617,695`
- Badge Trabalhadas preservado. `app/relatorios/pdf_espelho.py:448`

## RED e verificação local

| Caso | Resultado esperado | Referência |
|---|---|---|
| col37, 09/2026 | Badge 153h56, total 153h58 | `test_janela_exata.py:80` |
| Normal 10h + folga 3h30 | Total 13h30, folga 3h30 | `test_pdf_linha_do_dia_e_o_pago.py:191` |
| Folga-feriado | Total 15h45, folga 5h45 | `test_pdf_linha_do_dia_e_o_pago.py:207` |
| Dois dias de 0,006h | 0h01 por dia, total 0h02 | `test_pdf_linha_do_dia_e_o_pago.py:225` |

Em execução suplementar da montagem e das derivações reais, com bordas de ORM e ReportLab simuladas em memória, os quatro casos falharam na base e passaram com a cura. Os quatro mutantes produziram falhas de asserção. Certificação pela suíte real [nao verificado]. [nao verificado]

- `_h` apresentou resultados idênticos à base em 60.018 comparações. `app/relatorios/pdf_espelho.py:339`
- `pago_do_dia` apresentou resultados idênticos à base em 20.003 comparações. A ordem original das somas foi preservada. `app/ponto/services/dia_pago.py:913,953`

## Mutantes c1

### c1_total_horas_cruas

Derrubado pelos casos col37 e 0,006h na execução suplementar. `test_janela_exata.py:80`, `test_pdf_linha_do_dia_e_o_pago.py:225`

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -618,1 +618,1 @@
-            total_min += _minutos_inteiros(_pago_h)
+            total_min += _pago_h
@@ -699,1 +699,1 @@
-        totais = [('Total Trabalhado', total_min)]
+        totais = [('Total Trabalhado', _minutos_inteiros(total_min))]
```

### c1_total_badge

Derrubado pelos quatro casos na execução suplementar. `test_janela_exata.py:80`, `test_pdf_linha_do_dia_e_o_pago.py:191,207,225`

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -699,1 +699,1 @@
-        totais = [('Total Trabalhado', total_min)]
+        totais = [('Total Trabalhado', _minutos_inteiros(r['total_trabalhadas']))]
```

### c1_folga_sem_feriado

Derrubado pelo caso da folga-feriado na execução suplementar. `test_pdf_linha_do_dia_e_o_pago.py:207`

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -804,1 +804,1 @@
-            _folga_paga_h = round(folga_paga_do_dia(_linha_paga), 2)
+            _folga_paga_h = round(float(_linha_paga.horas_folga_trabalhada or 0), 2)
```

### c1_folga_dupla

Derrubado pelos dois casos de folga na execução suplementar. `test_pdf_linha_do_dia_e_o_pago.py:191,207`

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -699,1 +699,1 @@
-        totais = [('Total Trabalhado', total_min)]
+        totais = [('Total Trabalhado', total_min + folga_min)]
```

## Pendência de execução

A suíte `relatorios.tests` e os 11 módulos consumidores de ponto foram solicitados ao runner, mas faltou `django.core` na máquina. `app/manage.py:11`

Na execução direta dos testes sem banco, 15 passaram e um foi impedido pela ausência de Django. A bateria `test_razao_sobra_c11_sem_banco` também apresentou erros por dependências ausentes. Certificação integral [nao verificado]. [nao verificado]

## Entrega ao Code

Os dois commits ficam pendentes, conforme a proibição expressa de `git commit` ao construtor. [nao verificado]

**OBRA: O156**

**LEI-AKITA:** origem=`app/ponto/services/dia_pago.py:913`, testemunha=`app/relatorios/pdf_espelho.py:618`, RED=`app/relatorios/tests/test_janela_exata.py:80`, juízes novos=0, padrão=Single Source of Truth.

## 18/12 09:01 · sessao 18784fcae098 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar suíte Django e certificar RED e mutantes | onde: app/manage.py:11

## c63 — INTERVALO-PRE-ASSINALADO-CONTRATO

Cura entregue nos dois arquivos autorizados. AST válido e 109 testes verdes em ensaio em memória, com infraestrutura simulada. Certificação oficial [nao verificado]. [nao verificado]

### Decisões executadas

| Decisão | Resultado | Evidência |
|---|---|---|
| D1 | Entrada gravada S recebe o dia julgado pela autoridade alimentada pela ata. | `motor_calculo_v2.py:579-592` |
| D2 | C1 e c62 passam. | `test_intervalo_pre_assinalado.py:182-233` |
| D3 | Turnos curtos sem alcance da janela têm devido, desconto, suprimido e indenização zero. | `test_intervalo_pre_assinalado.py:416-441` |
| D4 | 180 minutos trabalhados, desconto e indenização zero. O RED adicional detecta o devido indevido de 60. | `test_intervalo_pre_assinalado.py:423-436` |
| D5 | Déficits 40 e 10 preservados nas duas flags. Caso 15 preservado. | `test_intervalo_pre_assinalado.py:554-625` |
| D6 | Jornada integral com HE zero e excedente efetivo de 30 minutos conferidos no motor e no leitor. | `test_intervalo_pre_assinalado.py:146-154` |
| D7 | Interseção parcial de 30 minutos preservada. | `test_intervalo_pre_assinalado.py:726-743` |

**Precedência em D1.** As E conservam o dia publicado por `_dia_do_turno`. Para a entrada S, vale `Turno.data_turno` da autoridade que montou o período com os papéis da ata. A complementação ocorre no mapa existente, antes da conversão dos turnos em períodos. `motor_calculo_v2.py:554-592,970-980,2733-2741` [nao verificado]

A variante de divergência entre os dias dos dois juízos utiliza um dublê da resposta anterior. A montagem efetiva e a leitura da ata são reais. `test_intervalo_pre_assinalado.py:124-154`

### RED-CERTO

| Execução em memória | Resultado |
|---|---|
| Motor anterior + REDs finais | 11 falhas por asserção |
| Cura | 33 testes do contrato verdes | [nao verificado]
| Controles complementares | 76 testes verdes | [nao verificado]
| `c63_mapa_so_E` | 6 falhas por asserção |
| `c63_indeniza_turno_curto` | 5 falhas por asserção |

`test_intervalo_pre_assinalado.py:100-180,416-441`

A lavra foi executada com persistência simulada e publicou o dia da véspera, 7 horas trabalhadas e indenização zero. A integração adicional com fechamento, motor e calculador está preparada, com execução Django [nao verificado]. `test_intervalo_pre_assinalado.py:156-180,775-856`

### Mutante `c63_mapa_so_E`

Remove a publicação das entradas reconhecidas pela ata. Retornam 720/0/0/60 em vez de 660/60/0/0 e desaparece o período pertencente à véspera. `test_intervalo_pre_assinalado.py:146,168`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -576,18 +576,6 @@
     # S->E sao intrajornada e o motor jogava fora a resposta para re-parear as
     # batidas cruas sozinho, sem borda e sem piso.
     turnos = turnos_via_autoridade(motor, batidas)
-    # A entrada que a ata reconheceu pode estar gravada S. Publique a resposta
-    # do Turno no mapa único, antes de o adaptador perder data_turno e de a ata
-    # poder trocar o par. As E continuam com o dia do juiz de turno.
-    mapa = getattr(motor, '_dia_juiz_para_marco', None)
-    if mapa is not None:
-        recusadas = getattr(turnos, 'atas_recusadas', ())
-        for turno in turnos:
-            entrada = turno.entrada
-            if (entrada is not None and turno.data_turno is not None
-                    and turno.data_turno not in recusadas
-                    and (getattr(entrada, 'tipo', '') or '').upper()[:1] != 'E'):
-                mapa.setdefault(localizar(entrada.timestamp), turno.data_turno)
     trio = periodos_de_turnos(turnos)
     return _periodos_pelo_marco(motor, batidas, trio)
```

Os três caminhos solicitados em D1 utilizam o mesmo ramo de publicação e falham com esse mutante. `test_intervalo_pre_assinalado.py:100-154`

### Mutante `c63_indeniza_turno_curto`

Restaura a guarda restrita à duração declarada. Os quatro casos True voltam a indenizar 60 minutos. `test_intervalo_pre_assinalado.py:416-436`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2148,8 +2148,7 @@
                            for _, _, janela, _ in pares]
         # L-031/L-032: até 4 h efetivas sem pausa batida, a duração declarada
         # ou a janela fixa inteiramente fora dos pares não geram pausa devida.
-        dia_curto_sem_batida = (not tem_batida and sum(segundos_por_par) <= 240 * 60
-                                and (por_duracao or (janelas and not any(janelas_por_par))))
+        dia_curto_sem_batida = not tem_batida and por_duracao and sum(segundos_por_par) <= 240 * 60
         descontar_cadastro = not tem_batida and not indenizavel and not dia_curto_sem_batida
         saldo_sem_horario = cadastrado if descontar_cadastro and por_duracao else 0
         medidas = []
```

### Censo para o DIFF na sombra

| Leitor | Onde |
|---|---|
| Substituição pela ata | `motor_calculo_v2.py:745-750` |
| Janela L-097 | `motor_calculo_v2.py:1702-1730` |
| L-084 | `motor_calculo_v2.py:1752-1789,2381` |
| Competência e herança | `motor_calculo_v2.py:2809-2868` |
| Folga trabalhada | `motor_calculo_v2.py:2884-2895` |
| Feriado | `motor_calculo_v2.py:3263,3624` |
| Cauda R3 | `motor_calculo_v2.py:2949-2956` |
| DSR e pontualidade | `motor_calculo_v2.py:3063,3123-3128,3178-3203` |
| HE Partido | `motor_calculo_v2.py:3388-3399` |
| HE Comercial, banco e DSR | `motor_calculo_v2.py:3684-3690,3806-3867` |
| Lavra | `motor_calculo_v2.py:3202`, `dia_pago.py:198-208` |

Variação numérica na frota [nao verificado].

### Módulos e impedimento

A execução oficial dos módulos identificáveis no x_3 foi tentada, além de `test_o68b_papel_da_ata_no_motor`. Bloqueio por ausência de `django.core`. `app/manage.py:11`

Em memória passaram:

- `test_intervalo_pre_assinalado`, 33 testes simples. [nao verificado]
- `test_e3_metade_intervalo_cadastrado`, 10.
- `test_motor_pareia_pelo_dna`, 4.
- `test_feriado_um_juiz`, 11 selecionados.
- `test_ramo2_heranca_vao`, 6 selecionados.
- `test_composicao_de_fatias_e_total`, 11.
- `test_o68b_papel_da_ata_no_motor`, 34.

Bateria O280, integração Django, módulos restantes do conjunto de 13 citado no anexo e conferência independente do hash [nao verificado].

### Entrega ao Code

Arquivos preparados:

- [test_intervalo_pre_assinalado.py](ponto/tests/test_intervalo_pre_assinalado.py)
- [motor_calculo_v2.py](ponto/motor_calculo_v2.py)

Os commits ficam reservados ao Code, conforme a proibição expressa do brief. [nao verificado]

Corpo preparado para a cura:

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=Turno.entrada e Turno.data_turno,
testemunha=_dia_turno_juiz e DiaPago,
RED=c63, juizes novos=0, padrao=juiz unico
```

Certificação Code e Opus [nao verificado].

## 18/12 08:55 · sessao fa8067cbf558 · O156 · leitura · origem=Code

RESUMO: achado | proximo: RED do total exibido no PDF e sonda da causa c | onde: app/relatorios/pdf_espelho.py:677

## 1. ENTRADA-DE-OBRA

1. **Já faz?** Não. O PDF imprime a coluna diária e o badge, mas sua tabela termina sem linha própria de total. `app/relatorios/pdf_espelho.py:438,677-731`
2. **Quanto afeta?** Comp. 10: 388/697 colaboradores, 11.640 dias nos cartões divergentes. Comp. 11: 345/653 colaboradores, 10.695 dias nos cartões divergentes. `x_2_medida.txt:1-4`
3. **Cabe na origem?** Sim. A apresentação diária e a construção da tabela pertencem ao PDF, exatamente o sítio indicado pelo corte. `app/relatorios/pdf_espelho.py:327-338,674-677`, `app/docs/BACKLOG.md:1605`, `CLAUDE.md:233-238`

## 2. Causa c na competência 10

**A diferença está entre duas fontes anteriores ao desenho do cartão.**

| Parcela | Fonte |
|---|---|
| Coluna Trabalhado | `DiaPago` por intervalo de datas → `pago_do_dia` → `pago_h` → `_h`. `app/ponto/services/dia_pago.py:879-944`, `app/ponto/services/espelho.py:836-843` |
| Badge Trabalhadas | `_ler_folha` → `fechamento_lido` → `_totais_do_fechamento`. `app/relatorios/cartao_pela_celula.py:55-70,105-109` |

Pela decomposição da sonda, quando a fonte é folha ou lavratura, **c = minutos das horas normais lavradas dos dias impressos − minutos do badge**. As parcelas de arredondamento e folga trabalhada já foram descontadas. `x_3_regra_da_sonda.md:82-98`

| Competência | Causa a | Causa b | Causa c |
|---|---:|---:|---:|
| 10/2026 | 202 colabs / 487 min | 0 | 186 colabs / 11.115 min |
| 11/2026 | 265 colabs / 496 min | 33 colabs / 26.518 min | 47 colabs / 47 min |

Minutos em valor absoluto, conforme `x_2_medida.txt:1,3`.

**Atenção à competência exportada.** A indicação `fonte=folha` da sonda também ocorre quando `fechamento_lido` deriva o fechamento online. A guarda vigente na cópia contém a competência 09. A retirada da guarda da 10 está registrada no código. `app/ponto/services/fechamento.py:39-53,767-781,2135-2143`

O corte de 17/12 determina que as competências 10 e 11 seguem a L-113. O estado de entrega de cada empresa no instante da sonda é [nao verificado]. `app/docs/CORTES.md:714`

**Dona:** a divergência de origem pertence à família BUG-LINHA-X-BADGE/O219. O contador da exportada tem tratamento próprio, atribuído à O269. A causa material dos 186 colaboradores atuais permanece [nao verificado]. `app/docs/BACKLOG.md:1374,1687`, `app/folha/porta_export.py:506-524,729-754`

### Sonda de leitura que decide

Para cada colaborador cuja causa é c, na mesma janela e com o mesmo `agora` de x₂:

1. Consultar entrega e guarda pelos juízes existentes. `app/ponto/services/fechamento.py:1833-1875`, `app/folha/export.py:668-705`
2. Colher o `FechamentoMensal` gravado, o objeto devolvido por `fechamento_lido` e o badge efetivamente coletado pelo PDF. `app/ponto/services/fechamento.py:2135-2143`, `app/relatorios/pdf_espelho.py:314-323`
3. Comparar a soma normal dos `DiaPago` dos dias impressos com `soma_da_competencia`, incluindo identificação de tipos, datas, competências, versões, `lavrado_em` e `derivado_em`. `app/ponto/services/dia_pago.py:583-603,879-904`, `app/ponto/models.py:379-385,469`
4. Cruzar o resultado com `linha_x_badge` e `regua_das_linhas`, preservando a diferença entre a comparação normal de x₃ e a comparação combinada normal+folga daquele contador. `app/folha/porta_export.py:247-293`

Se divergir o recorte, investigar a seleção das linhas. Se divergir a lavratura do fechamento online, investigar a origem da lavratura. Se a diferença decorrer do gravado legitimamente protegido, conservar os dois números conforme a guarda. A atribuição final segue L-099 e o corte FOLHA-ESTRATIFICA. `app/docs/LEIS.md:124,161`, `app/docs/CORTES.md:713`

A O156 pode fechar sua soma independentemente desse diagnóstico. Seu corte preserva coluna, badge e dinheiro. `app/docs/BACKLOG.md:1605`

## 3. Censo de escritores e leitores

### Escritores e projeções

| Sítio | Responsabilidade |
|---|---|
| `app/ponto/services/dia_pago.py:160,913-944` | Lavratura e derivação do pago diário. |
| `app/ponto/services/espelho.py:54-100,477` | Total do motor no fallback, incluindo folga. |
| `app/ponto/services/espelho.py:836-844` | Projeção `pago_h` diária. |
| `app/ponto/services/espelho.py:939-941,1299-1360` | Total do relógio, resumo, saldo e publicação da autoridade da folha. |
| `app/relatorios/cartao_pela_celula.py:73-115,146-201,377-392` | Totais do fechamento ou lavratura, aplicação ao resumo e saldo. |
| `app/relatorios/pdf_espelho.py:198-240,250-251,282-323` | Resumo e seleção dos dias que efetivamente entram no PDF. |
| `app/relatorios/pdf_espelho.py:438,604,677` | Desenho do badge e da última coluna. |

### Leitores

| Leitor | Referência |
|---|---|
| PDF por competência, informacional e rescisão | `app/relatorios/pdf_espelho.py:739-816` |
| Emissão avulsa, serviço e lote | `app/relatorios/services.py:51-72,101-110,263-282`, `app/relatorios/lote_espelho.py:206` |
| Tela do espelho | `app/ponto/views.py:157-164,219`, `app/templates/ponto/espelho.html:39-55,290-314` |
| Espelho do app | `app/api/views.py:1410,1422,1629` |
| Ficha do colaborador | `app/colaboradores/services/ficha.py:200-210` |
| Detalhamento diário | `app/relatorios/services.py:139-184` |
| Rescisão | `app/folha/services/rescisao.py:104,124`, `app/templates/folha/_rescisao_posicao.html:30`, `app/folha/views_rescisao.py:100` |
| TXT | `app/folha/export.py:419-464,802-846` |
| Comparação cartão x TXT | `app/relatorios/cartao_pela_celula.py:204-266` |

O TXT lê as rubricas do fechamento e os eventos próprios de exportação. A folga trabalhada possui rubrica própria. `app/folha/export.py:419-464,802-846`

### Testes e selos consumidores [nao verificado]

- Janela, total histórico e RED col37. `app/relatorios/tests/test_janela_exata.py:33-82`
- Coluna paga, folga e travessão. `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:85-129,163-186`, `app/relatorios/tests/test_pdf_realizado_do_dia.py:105-145`
- Totais, decomposição, fallback, lavratura parcial e fonte. `app/relatorios/tests/test_cartao_auditavel.py:64-96`, `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:215-264,379-395`, `app/relatorios/tests/test_cartao_pela_celula.py:53-109,191-234`, `app/relatorios/tests/test_lavratura_parcial.py:27-105`
- Leitores da folga e fonte publicada. `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:82-93`, `app/relatorios/tests/test_fonte_dos_totais_tem_leitor.py:42-53,83-118`
- Tela, app, ficha e rescisão. `app/core/tests/test_espelho_tela_le_a_folha.py:73,107,121`, `app/ponto/tests/test_e5_topo_soma_das_linhas.py:27-82`, `app/api/tests/test_bug139_espelho_app_mesma_fonte.py:103-117`, `app/colaboradores/tests/test_ficha_fonte_dos_totais.py:94-97`, `app/folha/tests/test_rescisao.py:228,259,478,699`
- Contadores `linha_x_badge`, `tela_x_pdf`, `topo_x_coluna`, `cartao_x_txt`. `app/folha/porta_export.py:253-284,547-564,693-754`
- Comandos de confronto. `app/relatorios/management/commands/diff_pdf_x_espelho.py:76-108`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:76-104`, `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:48-75`
- Selo e placar R4. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:138-166`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:37,56-61`, `app/core/placar_estrutural.py:214-231`

**Lacuna importante:** os nomes `cartao_x_fechamento_total` e `cartao_rodape_x_fechamento` aparecem no registro histórico e no teste de referência. Implementação executável desses dois contadores [nao verificado]. `cortes.alarme.pausado:13-14`, `app/relatorios/tests/test_janela_exata.py:5`

### Fonte única do minuto inteiro

A autoridade da hora paga é `pago_do_dia`. A conversão para o minuto exibido está em `_h`. A função compartilhada que entrega o inteiro para a coluna e para o novo total ainda precisa nascer da extração dessa conversão. `app/ponto/services/dia_pago.py:913-944`, `app/relatorios/pdf_espelho.py:327-338`

Preservar a projeção atual de `pago_h`, que já usa duas casas decimais. Arredondar diretamente o bruto pode alterar o minuto hoje impresso. Exemplo sintético, `0,006h` resulta em `0h01` pelo caminho atual e em zero minuto pelo arredondamento direto. `app/ponto/services/espelho.py:842-843`, `app/relatorios/pdf_espelho.py:327-338`

## 4. Contrato e RED

| Item | Contrato |
|---|---|
| Fonte | Os valores diários efetivamente desenhados pelo PDF. `app/relatorios/pdf_espelho.py:604,677` |
| Unidade | Minuto inteiro por dia, acumulado em inteiro e formatado ao final. `app/docs/CORTES.md:386`, `app/docs/BACKLOG.md:1605` |
| Universo | Todos os dias integrantes da tabela, na janela da competência ou do período solicitado, limitados a ontem. `app/relatorios/pdf_espelho.py:196,250-251,314-323` |
| Folga | Parcelas lavradas de folga trabalhada e folga-feriado que compõem o pago diário. `app/ponto/services/dia_pago.py:913-944` |
| Exclusões | Dias fora do período, linhas de ajuste, versões alternativas, ausência de lavratura e travessões. `app/ponto/services/dia_pago.py:879-944` |

A linha de folga deve mostrar sua parcela, já contida no total Trabalhado. A decisão técnica proposta é somar seus minutos diários pela mesma conversão de apresentação, sem incorporar ao seu valor os resíduos a e c. `app/docs/BACKLOG.md:1605`, `app/ponto/services/dia_pago.py:940-944`

### Casos RED

| Caso | Badge preservado | Novo total esperado |
|---|---:|---:|
| col37, 09/2026, referência x₁ | 153h56 | **153h58** (9.238 min) |
| col32, 10/2026, causa a | 148h49 | **148h50** (8.930 min) |
| col43, 10/2026, causa c | 184h04 | **188h01** (11.281 min) |
| Colaborador sintético, causa b, normal 10h + folga 3h30 | 10h00 | **13h30** (810 min), linha folga **3h30** |
| Dia sem lavratura | Conforme fonte vigente | Travessão preservado e zero contribuição à soma |

Referências respectivas: `app/relatorios/tests/test_janela_exata.py:33-82`, `x_2_medida.txt:7,12`, `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:204-232`, `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:180-186`.

O anexo identifica 33 colaboradores de causa b, mas não individualiza nenhum deles. Um colNN real para esse RED está [nao verificado]. `x_2_medida.txt:3,15-24`

O RED de col37 deve exercitar a construção real do PDF. O teste existente apenas conserva números históricos em uma constante. `app/relatorios/tests/test_janela_exata.py:33-82`

**Invariantes de preservação exigidos pelo corte**

- Coluna e demais rubricas impressas com os mesmos valores.
- Badge Trabalhadas com a mesma autoridade e valor.
- TXT, `DiaPago`, `FechamentoMensal` e rubricas monetárias preservados.

`app/docs/PENDENTES_RONALD.json:68`, `app/docs/BACKLOG.md:1605`, `app/docs/LEIS.md:115`

O selo novo `cartao_total_x_linhas` deve exigir igualdade exata em minutos. A igualdade histórica badge/fechamento conserva sua própria verificação. Obrigar o novo total da coluna a igualar o fechamento contrariaria o corte posterior da opção (c). `app/docs/CORTES.md:379,386`, `app/docs/PENDENTES_RONALD.json:68`

## 5. Arquivos e cruzamentos

Recorte proposto para o construtor:

| Arquivo | Mudança |
|---|---|
| `app/relatorios/pdf_espelho.py:327-338,674-731` | Conversão única de apresentação, total e linha de folga. |
| `app/relatorios/tests/test_janela_exata.py:63-82` | RED pela nova regra. |
| `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:100-129,163-186` | Casos de folga, equivalência da coluna e ausência. |

**Mão dupla**, pela classificação do recorte PDF + testes de relatório. A inclusão de `ponto/services/espelho.py` ou de caminho da família célula mudaria a classificação para mão única. `bin/mao_unica.py:23-34,200-238`

| Obra vizinha | Cruzamento |
|---|---|
| INTERVALO | A montante, pela apuração de pausas. `app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:702,708` |
| MOTOR | A montante, por turno, pareamento e lavratura. `app/docs/BACKLOG.md:2538`, `app/docs/CORTES.md:704,710` |
| O317 | A montante, por regeneração, evento e materialização. `app/docs/BACKLOG.md:1809`, `app/docs/CORTES.md:701` |
| DESLIGADO | A montante, por vínculo e regeneração de células. O PDF também é usado pela rescisão. `app/docs/BACKLOG.md:1509-1512,1604`, `app/folha/views_rescisao.py:100` |

O recorte proposto evita cruzamento direto com os arquivos nomeados nessas quatro obras. Os diffs efetivos concorrentes estão [nao verificado].

## 6. Perguntas de lei

**0.** A opção (c) resolve a escolha de apresentação. L-002 e L-095 determinam a leitura da autoridade existente. L-004 delimita o escopo. L-099 e L-113 resolvem a atribuição da divergência de origem e o tratamento da guarda. `app/docs/PENDENTES_RONALD.json:68`, `app/docs/LEIS.md:60,62,115,124,160-161`

A identificação dos 186 colaboradores de causa c e de um caso individual b depende da sonda de leitura descrita acima [nao verificado].

**LEI-AKITA:** origem=`pdf_espelho.py:327-338,677`, testemunha=`dia_pago.py:913-944`, RED=`test_janela_exata.py:70-82`, quem-mais-le=censo da seção 3, juízes novos=0, padrão=Single Source of Truth. `CLAUDE.md:59-65`, `app/docs/PLANO-PADROES.md:49`

## 18/12 08:53 · sessao 02fe1b887d01 · - · - · origem=Ronald (tmux)

Censo concluído e transmitido ao agente principal. O PDF atual tem badge de trabalhadas e coluna diária, sem linha de total no rodapé. `app/relatorios/pdf_espelho.py:438,557-559,674-729`.

A origem do valor exibido é `pago_do_dia`, projetado em `pago_h` e formatado por `_h`. A conversão inteira diária ainda precisa ser compartilhada entre coluna e novo total. `app/ponto/services/dia_pago.py:913-944`, `app/ponto/services/espelho.py:836-843`, `app/relatorios/pdf_espelho.py:327-338`.

A divergência monetária da competência exportada possui contador próprio e pertence à O269. Sua atribuição individual aos 186 colaboradores exige a sonda proposta. `app/folha/porta_export.py:506-524,729-754`.

## 18/12 08:52 · sessao 94d5ebac36d3 · - · - · origem=Ronald (tmux)

**Leis e escopo**

- Entrada de obra aprovada pelos três critérios de `CLAUDE.md:233-238`. O PDF ainda imprime badge e coluna de fontes distintas, sem total próprio na tabela (`app/relatorios/pdf_espelho.py:438,677-731`). Impacto informado superior a dez colaboradores. A origem é o próprio PDF (`app/docs/BACKLOG.md:1605`).
- DECIDIDO PELA LEI L-002 e pelo corte literal da O156. O novo total soma os minutos exibidos, e a apresentação do badge conserva seu significado (`app/docs/LEIS.md:60`, `app/docs/PENDENTES_RONALD.json:68`).
- Comp. 10 sem guarda na cópia. O código registra a retirada da guarda da competência 10, paga manualmente e sem TXT (`app/ponto/services/fechamento.py:39-53`). O corte posterior declara 10/11 recalculáveis pela L-113 e preserva a guarda da 09 (`app/docs/CORTES.md:714`). A entrega atual deve ser confirmada por `marcos_da_competencia()['exportada']` (`app/ponto/services/fechamento.py:1833-1875`).
- A causa c entre a lavratura e o fechamento online precisa ser estratificada antes de receber dona. A O219/BUG-LINHA-X-BADGE teve cura histórica dessa família (`app/docs/BACKLOG.md:1374,1687`), insuficiente para atribuir os resíduos atuais. A regra vigente destina o que chegou ao TXT ao DP, cadastro ao admin e motor à obra responsável (`app/docs/CORTES.md:713`, `app/docs/LEIS.md:124,160`).

**Arquivos e mãos**

- Recorte mínimo em `app/relatorios/pdf_espelho.py` e `app/relatorios/tests/test_janela_exata.py` = mão dupla, confirmado pela execução de `bin/mao_unica.py:200-238`.
- Incluir `app/ponto/services/espelho.py` = mão única. Caminhos contendo `celula`, mesmo sob `relatorios/`, também são classificados como mão única (`bin/mao_unica.py:23-34,200-238`).
- INTERVALO altera apuração de pausa/motor (`app/docs/BACKLOG.md:2903`, `app/docs/CORTES.md:702,708`).
- MOTOR altera pareamento, atribuição do dia e DiaPago (`app/docs/BACKLOG.md:2538`, `app/docs/CORTES.md:704,710`).
- O317 altera materialização, regeneração e evento da batida (`app/docs/BACKLOG.md:1809`, `app/docs/CORTES.md:701`).
- DESLIGADO altera vínculo e geração/regeneração de células, condicionando O155 (`app/docs/BACKLOG.md:1509-1512,1604`).

O recorte mínimo do PDF evita cruzamento com os arquivos nomeados nessas obras. As quatro podem alterar os insumos consumidos pelo cartão. Os diffs efetivos dos construtores concorrentes estão [nao verificado].

**Perguntas de lei** — 0. L-002, L-004, L-095, L-099, L-092 e L-113, juntamente com o corte da O156, disciplinam a apresentação, a preservação do gravado e a atribuição por causa (`app/docs/LEIS.md:60,62,115,124,127,160`, `app/docs/PENDENTES_RONALD.json:68`). O resíduo da causa c exige diagnóstico de dados e encaixe técnico, conforme `CLAUDE.md:199-202`.

## 18/12 08:52 · sessao d51a3195afa2 · - · - · origem=Ronald (tmux)

- **Causa c** — para fonte `folha`, a expressão de x₃ equivale à diferença, em minutos, entre a soma das horas normais lavradas dos dias exibidos e o badge. A coluna lê `DiaPago` versão `motor`, tipo dia, por intervalo de datas, incluindo folga certa e folga-feriado. O badge lê `fechamento_lido`. `app/ponto/services/dia_pago.py:879-944`, `app/relatorios/cartao_pela_celula.py:55-70,105-109`.

- **Competência 10** — `fechamento_lido` devolve o gravado nas competências guardadas e deriva as demais pelos fatos. A guarda vigente contém setembro. A lápide de outubro documenta pagamento manual sem TXT em 25/11. A presença de `fonte=folha` não comprova exportação nem leitura do gravado. Situação atual de exportação [nao verificado]. `app/ponto/services/fechamento.py:22-52,767-781,2135-2143`.

- **Dona da diferença** — `BUG-LINHA-X-BADGE` já mede divergência entre lavratura e badge, com contador independente na exportada. A lavratura histórica da exportada pode preservar rubricas monetárias de outra idade, porque o retrato copia grade e ajustes. A causa material dos 186 colaboradores exige sonda. `app/folha/porta_export.py:247-293,458-529,735-757`, `app/ponto/services/dia_pago.py:440-476,496-535`.

- **Sonda** — para os 186 casos c, consultar o K6 por empresa, a guarda, o mensal gravado, o objeto de `fechamento_lido`, a soma da competência e a soma dos dias efetivamente impressos. Comparar normais, folga, folga-feriado, versões, carimbos e pertencimento à competência. Reusar `linha_x_badge` e `regua_das_linhas`, observando que comparam um par diferente de c. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1833-1855,2135-2143`, `app/ponto/services/dia_pago.py:583-603`, `app/folha/porta_export.py:258-293`, `app/ponto/models.py:379-385,469`.

- **Fonte única proposta** — projeção de minuto inteiro para a apresentação em `pdf_espelho.py`, preservando exatamente a equivalência de `_h(pago_h)` e reutilizada na coluna e na soma. Hoje `pago_h` é arredondado a duas casas, seguido do arredondamento para minuto dentro de `_h`. Arredondar diretamente o bruto pode mover números da coluna. `app/ponto/services/espelho.py:836-843`, `app/relatorios/pdf_espelho.py:327-338,604,677`.

- **Rodapé** — a tabela termina no laço de dias e segue para a legenda. O total histórico é o badge. `app/relatorios/pdf_espelho.py:438,674-731`, `app/docs/BACKLOG.md:1491,1605`.

- **RED b** — nenhum colNN individual de causa b no anexo [nao verificado]. A fixture existente traz normal zero e folga 3h30, com coluna 3h30 e relógio 12h20. Para um cartão de um dia com essa configuração, badge normal `—`, soma exibida 3h30 e linha folga trabalhada 3h30. `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:101-128`, `app/relatorios/pdf_espelho.py:327-338`.

- **Questão residual** — se a folga for apresentada como parcela aditiva do total, falta definir o tratamento do resíduo de arredondamento em dia que mistura trabalho normal e folga. A soma arredondada das parcelas pode diferir do minuto total exibido. O corte estabelece preservar a coluna, mas não define a atribuição do resíduo. `app/docs/BACKLOG.md:1605`, `app/ponto/services/dia_pago.py:940-944`.

## 18/12 08:41 · sessao fec00b3650d4 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: sondar a procedencia dos 22 alvos, curar a origem do mapa na c63 e decidir o alcance parcial | onde: app/ponto/motor_calculo_v2.py:2783

## 1. Origem da perda do dia julgado

**ACHADO: o mapa é construído antes de o motor concluir quais são os períodos efetivamente apuráveis. As duas operações recebem alimentações diferentes.** `app/ponto/motor_calculo_v2.py:944-971,505-559,2717-2727`.

### Caminho da carga até a pausa

1. O fechamento carrega `batidas_apuraveis`, excluindo as retratadas. `app/ponto/services/fechamento.py:833-844`, `app/ponto/turnos.py:2992-3024`.

2. `apurar_por_fatia` recorta as batidas pela vigência, pelo dono da célula e pelas bordas da fatia. Alimenta os papéis da ata e chama `motor.calcular_mes`. `app/ponto/services/fechamento.py:294-418`.

3. `_turnos_do_juiz` chama `turnos_de_batidas`, que pareia cópias, marca ecos de flush e utiliza os marcos do template e do DNA. Essa chamada ocorre sem `papel_por_minuto`. `app/ponto/motor_calculo_v2.py:944-959`, `app/ponto/turnos.py:1526-1544`.

4. `_dia_do_turno` constrói o mapa:

   ```python
   out.setdefault(localizar(b.timestamp), t.data_turno)
   ```

   Só entram batidas de **tipo gravado E**, pertencentes a turnos com entrada e dia definidos. A chave conserva segundos e microssegundos. `app/ponto/motor_calculo_v2.py:73-79,961-971`.

5. `montar_periodos` passa por `turnos_via_autoridade`, desta vez com os papéis da ata. Em seguida, `_periodos_pelo_marco` pode substituir os períodos pelo par reconhecido em `periodos_do_dia`. O adaptador recebe `Turno.data_turno`, mas entrega os pares como instantes de entrada e saída. `app/ponto/motor_calculo_v2.py:505-584,666-742,3211-3221,3584-3586`, `app/ponto/adaptador_motor.py:36-75`.

6. O laço procura `localizar(entrada)` no mapa anterior. `chave_da_pausa` exige simultaneamente a presença dessa chave e a procedência julgada da atribuição. Se falhar, entrega `(None, entrada_local)` à apuração da pausa. `app/ponto/motor_calculo_v2.py:2783-2830,2884-2885,2943-2948`.

### Causas permitidas pelo código

| Causa candidata | O que precisa ocorrer nos dados | Onde |
|---|---|---|
| **Papel invertido pela ata** | Batida gravada S reconhecida como entrada do período efetivo. O mapa publica apenas E gravadas. | `motor_calculo_v2.py:554-559,961-971`; `turnos.py:1390-1410` |
| **Entrada consumida pelo primeiro pareamento** | E absorvida como intervalo ou eco quando inexiste turno corrente, reaproveitada como entrada pelo caminho efetivo. | `turnos.py:1369-1408,1526-1544` |
| **Par substituído pela ata** | Ata explica as batidas, ambas as pontas reais são encontradas, e sua entrada não consta no mapa anterior. | `motor_calculo_v2.py:649-742` |
| **Herança de procedência civil** | A chave existe, porém o par herda o dia de um par anterior cuja origem era civil. | `motor_calculo_v2.py:2783-2828` |
| **Virada de vínculo** | Os dois juízos de borda confirmam o dia do par, mas sua entrada continua ausente do mapa da fatia. | `fechamento.py:343-394`; `motor_calculo_v2.py:2811-2828` |
| **Cauda R3** | A autoridade reconhece um trecho posicional cuja entrada não foi publicada no mapa. | `motor_calculo_v2.py:2919-2941` | [nao verificado]

**Hipóteses que exigem evidência adicional:**

- **Portaria ou retratação:** a exibição admite batidas retratadas. A carga do fechamento as exclui. Uma inclusão regularizada válida participa normalmente do lote. A procedência da marcação só explica o furo se provocar uma das divergências acima. `app/ponto/models.py:12-72`, `app/ponto/turnos.py:2992-3024`.
- **Edição:** teria de produzir divergência de papel, geometria ou identidade da ponta efetivamente aceita. A edição concreta nos 22 alvos está [nao verificado].
- **Arredondamento:** a ata usa o minuto para localizar a batida original. As duas pontas precisam corresponder a batidas reais para a substituição ser aceita. Havendo colisão de minuto, é necessário verificar qual instante foi selecionado. `app/ponto/motor_calculo_v2.py:641-695`.
- **Par fechado somente pelo motor:** a divergência de fechamento, isoladamente, é insuficiente. O mapa também publica E pertencentes a turnos abertos. A entrada precisa estar ausente ou ter sua procedência rejeitada. `app/ponto/motor_calculo_v2.py:961-971,2783-2828`.

### Limitação do x_1

O `x_4` guarda as chamadas pela chave `(competência, colab_id, str(dia))`. Todas as ocorrências `None` daquele colaborador na competência são recuperadas para cada data procurada. Isso explica a repetição do trecho 13→14 nos cinco alvos do pk922 e do trecho do dia 20 nos dois alvos do pk446. `x_4_sonda.txt:26-37,47-51`, `x_1_rastro.txt:14-26,38-44`.

O dado fornecido registra 22 dias-alvo e 17 colaboradores, com aproximadamente 143 minutos de HE50 nos três casos B. A entrada exata causadora de cada ocorrência e sua causa individual permanecem [nao verificado]. `x_1_rastro.txt:1-60`.

## 2. Por que a lavra encontra a data

A lavra recebe outra representação da atribuição, produzida pelo próprio laço.

- O motor resolve `data_jornada` pelo mapa, pela herança, pela confirmação da virada ou pela degradação para a data civil. `app/ponto/motor_calculo_v2.py:2795-2830`.
- Publica essa data em `_dia_jornada_por_periodo[id(periodo)]` e em `resultado.dia_da_jornada`. `app/ponto/motor_calculo_v2.py:2959,3188`.
- O fechamento compõe os mapas das fatias e entrega o resultado à lavra. `app/ponto/services/fechamento.py:431-440,1435-1451`.
- `_dia_de` lê o mapa pelo identificador do período e `lavrar` escreve `DiaPago.data`. `app/ponto/services/dia_pago.py:109-131,198,250,262,276,377`.

A data lavrada pode, portanto, existir mesmo quando sua procedência julgada está ausente. A presença da célula nesse dia não basta para autorizar o cadastro da pausa. `app/ponto/motor_calculo_v2.py:2061-2105,2783-2830`.

**C1 e c62 continuam corretas.** Seus testes exigem ausência de desconto cadastral quando o dia está efetivamente sem julgamento ou resulta de herança civil. A falha investigada está na alimentação anterior à chave, quando uma resposta válida já existe e ainda precisa chegar ao mapa. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`, `app/ponto/motor_calculo_v2.py:734-742,961-971`.

## 3. Cura mínima na origem

A cura depende do ramo confirmado pela sonda.

1. **Entrada reconhecida com tipo gravado S:** publicar também a própria `Turno.entrada.timestamp` quando a autoridade a reconheceu, preservando as E internas que outros leitores utilizam. `app/ponto/motor_calculo_v2.py:961-971,2919-2941`.

2. **Divergência de alimentação:** aproveitar o papel da ata já presente no ato do fechamento. `papel_por_minuto_da_ata` tem caminho para devolver a alimentação do ato. `app/ponto/services/fechamento.py:397-413`, `app/ponto/turnos.py:1583-1591`.

3. **Par substituído pela ata:** publicar sua entrada real e o dia da célula no mapa existente no mesmo ato que aceita o par. `app/ponto/motor_calculo_v2.py:666-742`.

4. **Par emitido pela geometria:** transportar o `data_turno` que a autoridade já entregou ao adaptador, aproveitando o mapa existente. Diante de dois dias julgados divergentes, é necessário estabelecer qual resposta tem autoridade. `app/ponto/adaptador_motor.py:36-75`, `app/ponto/motor_calculo_v2.py:944-971`.

5. **Virada ou R3:** se confirmados, transportar a procedência da resposta já obtida pelo ramo que reconhece o par. `app/ponto/motor_calculo_v2.py:2811-2828,2919-2941`.

### Arquivos candidatos

- `app/ponto/motor_calculo_v2.py:505-584,734-742,944-971`.
- `app/ponto/adaptador_motor.py:36-75`, se o adaptador estiver descartando a resposta necessária.
- `app/ponto/turnos.py:1526-1544`, se a divergência estiver na alimentação do juiz.
- `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134,648-705`.

O conjunto mínimo definitivo depende do resultado da sonda [nao verificado].

### Outros leitores atingidos

| Leitor | Possível efeito da correção |
|---|---|
| Filtro de substituição pela ata | Seleção do período a substituir. `app/ponto/motor_calculo_v2.py:734-739` |
| Janela L-097 | Marcos efetivos e base da HE. `app/ponto/motor_calculo_v2.py:1690-1721` |
| L-084 | Cadastro × realidade e diagnóstico diário. `app/ponto/motor_calculo_v2.py:1743-1785,2367` |
| Feriado, folga e competência | Atribuição do par ao dia. `app/ponto/motor_calculo_v2.py:2795-2874,3249,3610` |
| DSR e pontualidade | Agrupamento diário e semanal. `app/ponto/motor_calculo_v2.py:3049,3109,3164-3189` |
| HE comercial e partido | Agregação pelo dia da jornada. `app/ponto/motor_calculo_v2.py:3385,3676` |
| Lavra | Data e valores publicados por período. `app/ponto/services/fechamento.py:1451`, `app/ponto/services/dia_pago.py:198` |

O DIFF desses leitores deve integrar a conferência da c63. Sua variação numérica concreta está [nao verificado].

## 4. Sonda de procedência

A sonda abaixo utiliza `pares_atribuidos` e `trechos_abertos_por_dia` para correlacionar a chamada `None` com o dia realmente atribuído pelo motor. Captura também a geometria anterior à substituição pela ata, os carimbos das batidas e a rejeição por herança civil. `app/ponto/motor_calculo_v2.py:2783-2830,2884-2885,2940-2948`.

Utiliza o mesmo insumo e a mesma proteção de leitura do x_4. Código proposto, execução [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import json
from bisect import bisect_left
from unittest.mock import patch
from django.conf import settings
from django.db import connection, transaction
import ponto.motor_calculo_v2 as m
from ponto.services import dia_pago
from ponto.services.fechamento import recalcular_fechamento_mes

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

with open('/sombra/intervalo_naovistos.json') as arq:
    alvo = {(s[1], s[2], s[3]) for s in json.load(arq)}

real_i = m.MotorBase._intervalos_da_jornada
real_g = m.turnos_via_autoridade
real_p = m._periodos_pelo_marco
real_mes = m.MotorBase.calcular_mes
loc = m.localizar
vistos, geo, pares_antes = set(), {}, {}
mes = [None]

def par(e, s):
    return loc(e), loc(s)

def bat(b):
    if b is None:
        return None
    campos = (
        'pk', 'timestamp', 'tipo', 'origem', 'tipo_registro',
        'is_intervalo', 'retratada_em', '_intra_dur',
        '_eco_flush', '_papel_ata',
    )
    return {k: getattr(b, k, None) for k in campos}

def turnos_com_ponta(turnos, e):
    return [
        [t.data_turno, bat(t.entrada), bat(t.saida),
         [bat(b) for b in t.batidas]]
        for t in turnos or ()
        if any(loc(b.timestamp) == e for b in t.batidas)
    ]

def g(self, batidas):
    r = real_g(self, batidas)
    geo[id(self)] = r
    return r

def p(self, batidas, trio):
    pares_antes[id(self)] = {par(e, s) for e, s in trio[0]}
    return real_p(self, batidas, trio)

def i(self, dia, pares, reconhecidos, escala, vinculo,
      pausas_posicionais=None):
    r = real_i(self, dia, pares, reconhecidos, escala,
               vinculo, pausas_posicionais)
    if dia is not None:
        return r

    f = sys._getframe(1)
    while f and f.f_code is not real_mes.__code__:
        f = f.f_back
    if f is None:
        return r

    l = f.f_locals
    atribuidos = {
        par(e, s): d for e, s, d, *_ in l['pares_atribuidos']
    }
    for d, trechos in l['trechos_abertos_por_dia'].items():
        for e, s, *_ in trechos:
            atribuidos.setdefault(par(e, s), d)

    cid = getattr(vinculo, 'colaborador_id', None)
    cid = cid or self._colab_do_calculo
    mapa = l['_dia_turno_juiz']
    chaves = sorted(mapa)
    juiz = l['_turnos_juiz']
    finais = {par(e, s) for e, s in l['periodos']}

    for (entrada, saida, *_), medida in zip(pares, r):
        e, s = par(entrada, saida)
        k = (mes[0], cid, str(atribuidos.get((e, s))))
        if k not in alvo:
            continue

        vistos.add(k)
        n = bisect_left(chaves, e)
        jb = [b for b in getattr(juiz, 'batidas', ())
              if loc(b.timestamp) == e]
        jt = turnos_com_ponta(juiz, e)
        causas = []

        if e in l['entradas_com_dia_civil']:
            causas.append('procedencia civil')
        if e not in mapa:
            causas.append('chave ausente')
        if jb and all(b.tipo != 'E' for b in jb):
            causas.append('tipo gravado diferente de E')
        if jb and not jt:
            causas.append('batida fora dos turnos do juiz')
        if jt and all(t[1] is None for t in jt):
            causas.append('somente turno sem entrada')
        if not jb:
            causas.append('instante ausente no lote do juiz')

        fonte = 'R3'
        if (e, s) in finais:
            fonte = ('geometria compativel'
                     if (e, s) in pares_antes.get(id(self), set())
                     else 'substituicao pela ata')

        print(json.dumps(dict(
            alvo=k, vinculo=getattr(vinculo, 'pk', None),
            fatia=[l['data_ini'], l['data_fim']],
            par=[e, s], chave=e, dia_mapa=mapa.get(e),
            vizinhas=[(q, mapa[q])
                      for q in chaves[max(0, n-2):n+3]],
            causa=causas, fonte_par=fonte,
            batidas_juiz=[bat(b) for b in jb],
            turno_juiz=jt,
            turno_motor=turnos_com_ponta(geo.get(id(self)), e),
            desconto=medida.desconto,
            indenizacao=medida.indenizado,
        ), default=str))
    return r

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute('SET TRANSACTION READ ONLY')
    with (
        patch.object(m, 'turnos_via_autoridade', g),
        patch.object(m, '_periodos_pelo_marco', p),
        patch.object(m.MotorBase, '_intervalos_da_jornada', i),
        patch.object(dia_pago, 'lavrar', lambda *a, **k: 0),
    ):
        for mes[0] in (10, 11):
            ids = sorted({cid for mm, cid, _ in alvo
                          if mm == mes[0]})
            recalcular_fechamento_mes(
                mes[0], 2026, colaborador_ids=ids,
                somente_leitura=True, retornar_objeto=True,
                propagar_falha=True,
            )

print('FIM alvo=%d vistos=%d faltam=%s' %
      (len(alvo), len(vistos), sorted(alvo - vistos)))
```

O fechamento da investigação exige que a sonda encontre os 22 dias e identifique quantos pares sem procedência pertencem a cada um. A quantidade de pares distintos está [nao verificado].

## 5. Flag True e jornada de até quatro horas

O gabarito do dia interrompido sem pausa batida, até 240 minutos, sem oportunidade de gozo da pausa devida, é **indenização zero**. O piso é zero inclusive nas quatro horas exatas, e a L-031 indeniza somente o suprimido. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`, `app/escala/models.py:6-20`.

| Classe A/True | Dias | Gabarito sob essas condições |
|---|---:|---|
| Entrou depois | 1 | I = 0 |
| Entrou no meio | 1 | I = 0, se não houve oportunidade de gozar a pausa devida |
| Saiu antes | 3 | I = 0 |
| Sem par fechado | 1 | I = 0 |

`x_2_classes.txt:2-8`, `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-80`.

**Ressalva do sexto dia:** o corte trata expressamente a duração sem horário e a impossibilidade de gozo. Para a entrada no meio da janela fixa, sua aplicação pressupõe que a fração alcançada não tornou exigível uma pausa contratual. O bruto efetivo, a ausência de pausa batida e essa oportunidade concreta estão [nao verificado].

Na c62, `dia_curto_sem_batida` está limitado a `por_duracao`. A janela fixa pode, portanto, gerar devido de 60 minutos e indenização, mesmo num par de duração reduzida. `app/ponto/motor_calculo_v2.py:2033-2059,2133-2140,2165-2176`.

Pela premissa fornecida de zero dias True com janela inteira contida nas quatro horas, aquela hipótese do x_3 encontra-se sem caso na amostra. Há uma limitação no recorte fornecido: as classes exibidas somam 232 dias, enquanto o cabeçalho informa 259 vistos. Os 27 restantes estão [nao verificado]. `x_2_classes.txt:1-24`.

## 6. Pausa parcialmente alcançada, flag False

**LACUNA quanto à quantidade descontável. DECIDIDO PELA LEI L-031 + L-032 quanto à proibição de a própria pausa gerar HE.** `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

### Candidatas examinadas

| Regra | Resposta e limite |
|---|---|
| L-032 | Determina o desconto cadastrado. A ressalva posterior do corte de turno curto deixa indeterminado quanto descontar quando a oportunidade foi parcial. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:708` |
| INTERVALO-PRE-ASSINALADO-CONTRATO-V2 | Manda deduzir o cadastrado. Carece de definição sobre alcance parcial. `app/docs/PROMPTS.md:2901`, `app/docs/BACKLOG.md:2903` |
| L031-E-PARADAS | Reafirma False sem HE e sem indenização para pausa não batida. Carece de regra quantitativa para interseção parcial. `app/docs/PROMPTS.md:3419` |
| O49 | Dedução do intervalo cadastrado faltante. A ressalva de impossibilidade do corte posterior continua exigindo interpretação. `app/docs/BACKLOG.md:1507`, `app/docs/CORTES.md:708` |
| L-031 complemento | Determina o déficit da pausa efetivamente batida, inclusive com flag False. A hipótese é distinta da pausa apenas pré-assinalada e parcialmente alcançada. `app/docs/LEIS.md:80` |
| ORACULO-E6-R1-NOTURNO-L032-0712-1040 | Determina o horário em que posicionar a pausa. Carece de regra para a quantidade quando só parte da janela foi alcançada. `app/docs/PROMPTS.md:3629` |
| L-020, L-093, L-097 e L-131 | Disciplinam a origem do cadastro, a pontualidade, as pontas de HE e o destinatário da indenização, respectivamente. `app/docs/LEIS.md:71,113,117,154` |
| INTERVALO-LEIS-1-4-2611 | Registra quatro leis respondidas. Seus conteúdos literais estão [nao verificado]. `app/docs/PROMPTS.md:3026` |

### Consequência para HE

A c62 desconta a interseção com a janela. `_limite_com_suprimido` recompõe o limite pelo suprimido indenizado, limitado ao intervalo já descontado do previsto. Com flag False e ausência de indenização, pode aparecer uma diferença de HE decorrente da assimetria entre previsto e realizado. `app/ponto/motor_calculo_v2.py:1992-2031,2150-2176`.

A lei veda atribuir HE à própria pausa. A classificação da fração não descontada como pausa ou trabalho efetivo exige a decisão de alcance ainda ausente. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

O teste atual fixa uma interseção de 30 minutos diante de uma janela de 75. Esse é o comportamento escolhido na c62, com gabarito parcial ainda pendente de decisão de lei. `app/ponto/tests/test_intervalo_pre_assinalado.py:599-616`.

## 7. Contrato c63 — cláusulas decididas

### D1. A pausa recebe o dia da entrada efetivamente julgada

**RED:** pelo caminho real de montagem dos períodos, uma entrada reconhecida pela ata, gravada como S, deve receber o dia julgado. Com janela integralmente alcançada de 60 minutos e flag False, descontar 60, indenizar zero e excluir a HE atribuível à pausa. Conferir a publicação do mesmo dia na lavra. `app/ponto/motor_calculo_v2.py:505-584,734-742,961-971`, `app/docs/LEIS.md:79-82`.

Acrescentar a variante de geometria, virada ou R3 que a sonda confirmar [nao verificado].

### D2. Ausência genuína de julgamento

**RED:** conservar as duas entradas sem dia julgado como apurações independentes. Conservar também a rejeição da herança de origem civil. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

### D3. Turno curto sem pausa exigível

**RED:** flag True, janela 12h–13h, turno de 34, 180 ou 240 minutos encerrado antes das 12h, sem pausa batida. Devido, desconto, suprimido e indenização iguais a zero. Incluir entrada depois da pausa e dia sem par fechado, sem gerar indenização fictícia. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79`, `app/escala/models.py:6-20`.

### D4. Flag False sem alcance da pausa

**RED:** 08h–11h, janela 12h–13h. Trabalhado 180, desconto zero, indenização zero. Preservar a dedução integral quando toda a pausa está alcançada e é aplicável. `app/docs/CORTES.md:708`, `app/docs/LEIS.md:79-82`.


[truncado em 20000 de 22393 caracteres]

## 18/12 08:39 · sessao edc289a1ecc8 · CASO-DE-ORIGEM-1812-0825 · leitura · origem=Code

RESUMO: achado | proximo: completar os casos sem pessoa/dia/competencia e incorporar as linhas nas obras donas | onde: app/docs/BACKLOG.md:2903

As competências inferidas seguem a janela de 21 a 20 da L-026. O eventual corte diferente cadastrado por empresa é [nao verificado]. Os laudos originais referenciados em `logs/` não estão disponíveis para conferência independente [nao verificado]. (app/docs/LEIS.md:77; app/ponto/janelas.py:63)

## Obras vivas prioritárias

- INTERVALO-PRE-ASSINALADO-CONTRATO — CASO-DE-ORIGEM: col868, 14/11/2026, comp 11; col934, 15/11/2026, comp 11 -> intervalo cadastrado pré-assinalado sem batidas de pausa: deduzir os 60 min, zero intrajornada indenizada e zero HE decorrente dessa ausência de marcação. Existência de pausa efetivamente batida nesses dois dias [nao verificado]. L-031, L-032 e corte V2. (app/docs/RELATO-ARQUIVO.md:48548; app/docs/BACKLOG.md:2903; app/docs/LEIS.md:79-82)

- MOTOR-LE-O-TURNO — CASO-DE-ORIGEM: col129 e col155, domingos de 25/10 a 29/11/2026, comps 11 e 12 -> entrada 17:30 pertence à jornada do domingo, com saída na segunda-feira. As quatro horas anteriores ao marco chegam à Gestão de HE. Teto previsto + 4h gera aviso, limite de 26h permanece. Dez ocorrências registradas, distribuição individual por domingo [nao verificado]. L-085 e corte TETO-VIRA-AVISO-1712-1805. (app/docs/CORTES.md:707,710,714; app/docs/LEIS.md:119)

- O317 — CASO-DE-ORIGEM: col516, 22/10/2026, comp 11 -> duas perguntas validadas sem plantio da célula 137166 entram pela porta oficial com hora já validada, trilha e uma única lavratura da competência após o ato. L-007 e corte O306-PASSIVO. (app/docs/RELATO-ARQUIVO.md:49571; app/docs/BACKLOG.md:1809; app/docs/PROMPTS.md:1260; app/docs/LEIS.md:65)

- DESLIGADO-PORTA-DO-CHAMADO — CASO-DE-ORIGEM: [caso nao escrito] faltam dias e identificação individual dos 31 chamados dos quatro desligados da comp 11 -> portas consultam `esta_desligado`, perguntas sem veredito encerram pelo desligamento com trilha, S89 permanece informativo ao DP. Corte DESLIGADO-PORTA-DO-CHAMADO-2711-1655. (app/docs/BACKLOG.md:2351,2365; app/docs/PROMPTS.md:3163)

- PREVISTO-ZERADO-SEM-GUARDA — CASO-DE-ORIGEM: col612 e col935, ato de 04/12/2026, comp 09 -> edição do vínculo preserva os carimbos do fechamento guardado. Escrita excepcional pela REGEN autorizada, com trilha. L-092, L-113 e corte RESPOSTA-09-0512-2305. (app/docs/BACKLOG.md:1533; app/docs/PROMPTS.md:3554; app/docs/LEIS.md:127,161)

- UI-SETAS-CLASSE — CASO-DE-ORIGEM: [caso nao escrito] laudo de tela de 21/11, itens UI-01 a UI-08, UI-12 e UI-13. Faltam pessoa, dia do fato e competência -> Up respeita a hierarquia, Back retorna à origem pelo mecanismo de voltar. Corte UI-SETAS-2111-1520. (app/docs/BACKLOG.md:3380; app/docs/PROMPTS.md:2743,2747)

- PORTA-DO-EXPORT-SEM-BECO — CASO-DE-ORIGEM: [caso nao escrito] recusa do TXT da comp 11 em 17/11 por ausência de carimbo diário; faltam pessoas e dias nominais -> medir em segundo plano no clique, publicar estado e resultado por empresa/competência. HE pendente retém somente o colaborador correspondente. L-097 e cortes RESPOSTAS-1711-1005 e HE-RETEM-SO-O-COLAB-1712-1445. (app/docs/RELATO-ARQUIVO.md:45296; app/docs/BACKLOG.md:2513; app/docs/CORTES.md:620,703; app/docs/LEIS.md:117)

- O122-ETAPA-2 — nao nasceu de caso. Origem no plano de reformulação da tela de escalas, com filtro universal pelo universo de vínculos vigentes. (app/docs/BACKLOG.md:1916; app/docs/PROMPTS.md:1524; app/docs/LEIS.md:60)

- COMPETENCIA-PAGA-UM-JUIZ — nao nasceu de caso individual. Origem no corte de autoridade única para competência entregue, incluindo pagamento fora do sistema. (app/docs/BACKLOG.md:2531; app/docs/CORTES.md:606; app/docs/LEIS.md:60,161)

- VAO-DA-JORNADA-JUIZ — nao nasceu de caso. Origem no censo do derivador de dia da jornada pelo vão de seis horas. (app/docs/BACKLOG.md:2397; app/docs/PROMPTS.md:3545,3609)

- EC141-JORNADA-42H-1012-1110 — nao nasceu de caso. Origem no corte de vigência da jornada de 42h desde 16/12/2026, abrangendo os dias 16 a 20 da comp 12. (app/docs/BACKLOG.md:2011; app/docs/PROMPTS.md:3651,3751)

- RECALCULO-APAGA-APROVACAO — CASO-DE-ORIGEM: [caso nao escrito] defeito B8 do encerramento da PAR, faltam pessoa, dia e competência -> recálculo concorrente preserva a aprovação humana e atualiza os números de sua responsabilidade. L-007 e corte PAR-ENCERRA-1712-1430. (app/docs/BACKLOG.md:3346; app/docs/CORTES.md:701; app/docs/LEIS.md:65)

- NOTURNO-NAO-APURADO — CASO-DE-ORIGEM: col174, 11/11/2026, comp 11 -> pares fechados de turno aberto recebem o adicional noturno correspondente ao mesmo trabalho reconhecido, pela régua cadastrada. Valor exato devido [nao verificado]. L-035 e corte NOTURNO-NAO-APURADO-MOTOR-2311-1620. (app/docs/RELATO.md:10759,10761; app/docs/PROMPTS.md:2836; app/docs/LEIS.md:85)

## Demais obras abertas com caso identificado

- LAUDO-[nome]-COL94-1610 — CASO-DE-ORIGEM: col94, 16/10/2026, comp 10 -> batida #129417 exerce o papel de saída pelo juiz do par. Pergunta viva permanece alcançável mesmo com disputa encerrada. Escolha entre 18:54 e 19:01 exige decisão humana. L-002 e L-007. (app/docs/BACKLOG.md:874; app/docs/CORTES.md:473-474; app/docs/LEIS.md:60,65)

- COBPARC-ATA-DEFASADA-09 — CASO-DE-ORIGEM: col211, 03/09/2026, comp 09 -> 660 min devidos contra 599 do código; diferença de ESTRUTURA encaminhada ao DP, respeitada a guarda da 09. L-099 e L-092. (app/docs/BACKLOG.md:928,1369; app/docs/LEIS.md:124,127)

- MOTOR-PASSA-O-TURNO-A-VOLTA — CASO-DE-ORIGEM: col911, 06/10/2026, comp 10 -> volta do intervalo julgada no contexto do turno inteiro, pela L-084. (app/docs/BACKLOG.md:951; app/docs/LEIS.md:118)

- O261-COMPLEMENTO-[nome] — CASO-DE-ORIGEM: col292, 21/09/2026, comp 10 -> perguntas #34412 e #51322 alcançáveis pelo canal correspondente e materialização com resposta e veredito. L-007 e L-120. (app/docs/BACKLOG.md:954; app/docs/LEIS.md:65,143)

- COBPARC-FILA-H10-COL926 — CASO-DE-ORIGEM: col926, 03/09/2026, comp 09 -> divergência de BATIDA entregue à Pauta DP. L-099 e L-092. (app/docs/BACKLOG.md:1007; app/docs/LEIS.md:124,127)

- O261-V-FASE-NA-LISTA — CASO-DE-ORIGEM: col451, 23/10/2026, comp 11 -> fase deslocada em 12x36 é CADASTRO, encaminhada à lista do administrador. L-099. (app/docs/BACKLOG.md:1153; app/docs/PROMPTS.md:1658; app/docs/LEIS.md:124)

- DONO-NAO-VE-FASE-DESLOCADA — CASO-DE-ORIGEM: col451, 21/10, 25/10 e 27/10/2026, comp 11 -> classificar os dias como CADASTRO pela fase deslocada. L-099. (app/docs/BACKLOG.md:1155; app/docs/LEIS.md:124)

- FOLGA-TRABALHADA-RESOLVE — CASO-DE-ORIGEM: col502, 10/10/2026, comp 10 -> chamado #35892 resolvido pela decisão humana com marcas pares ordenadas E/S, trilha e recusa motivada se quantidade ímpar. L-007. (app/docs/BACKLOG.md:1156; app/docs/LEIS.md:65)

- COL309-09-RECALCULO-DEPOIS-DO-ADMIN — CASO-DE-ORIGEM: col309, 23/08, 04/09, 06/09 e 11/09/2026, comp 09 -> administrador decide os quatro dias pela tela; fechamento recalculado pela porta autorizada. L-092 e aval 30/10. (app/docs/BACKLOG.md:1183; app/docs/LEIS.md:127,161)

- PORTAO-DE-FATURAMENTO — CASO-DE-ORIGEM: col204, 29/09/2026, comp 10 -> administrador tem porta para declarar o turno autorizado da tarde e resolver a retenção. L-120. (app/docs/BACKLOG.md:1219; app/docs/LEIS.md:143)

- GRUPO-1-DATA-SAIDA-ESPERADA — CASO-DE-ORIGEM: col949, 13/10 e 14/10/2026, comp 10 -> saída esperada pelo vínculo do dia, considerando a troca do noturno para o diurno. L-002. (app/docs/BACKLOG.md:1220; app/docs/LEIS.md:60)

- [nome]-NOTURNO-DIA-CIVIL — CASO-DE-ORIGEM: col960, 30/09/2026, comp 10 -> entrada #116594 pertence à jornada iniciada em 30/09; plantio indevido em folga encaminhado ao administrador para retratação. L-085 e L-099. (app/docs/BACKLOG.md:1222; app/docs/LEIS.md:119,124)

- GATE10-ESTRUTURA-EM-4-RUBRICAS-DA-10 — CASO-DE-ORIGEM: col79, 29/09/2026, comp 10 -> divergência de 4,25h na rubrica 8069, dono ESTRUTURA. Resultado líquido definitivo [nao verificado]. L-099. (app/docs/BACKLOG.md:1241; app/docs/LEIS.md:124)

- VIGENCIA-SOBREPOSTA-COL515 — CASO-DE-ORIGEM: col515, 22/08 a 01/09/2026, comp 09 -> preservar histórico dos vínculos inativos e recusar reativação que crie sobreposição. Corte de 20/11. (app/docs/BACKLOG.md:1261; app/docs/PROMPTS.md:2698)

- COL882-O-PROXIMO-COL515 — CASO-DE-ORIGEM: col502, 21 a 25/08/2026, comp 09 -> lacuna de vigência encaminhada ao cadastro para decisão sobre qual vínculo cobre os cinco dias. L-099. (app/docs/BACKLOG.md:1301; app/docs/LEIS.md:124)

- DISPUTA-4418-ABERTA-COM-TUDO-RESOLVIDO — CASO-DE-ORIGEM: col900, 01/09/2026, comp 09 -> disputa #4418 com zero perguntas vivas deve ser encerrada pela porta. L-007. (app/docs/BACKLOG.md:1297; app/docs/LEIS.md:65)

- CHAMADO-NASCE-EM-EXPORTADA — CASO-DE-ORIGEM: col900, 01/09/2026, comp 09 -> chamado #27308 deve obedecer à autoridade de competência entregue e à guarda vigente. Destino individual definitivo depende da regra aplicável à abertura. (app/docs/BACKLOG.md:1296; app/docs/LEIS.md:160-161)

- BO-354 — CASO-DE-ORIGEM: col354, 23 a 25/09/2026, comp 10 -> perguntas P36049/P36550 indevidas diante dos quatro marcos atendidos; P35636 deve cobrar o marco de volta faltante. L-087. (app/docs/BACKLOG.md:1320; app/docs/LEIS.md:184)

- PAR-NAO-ADJACENTE — CASO-DE-ORIGEM: col211, 03/09/2026, comp 09 -> conservar o par externo reconhecido pelo juiz, 660 min, absorvendo o interno conforme LEI-PAR-ANINHADO. (app/docs/BACKLOG.md:1369)

- O105 — CASO-DE-ORIGEM: col881, 02/09/2026, comp 09 -> TXT reproduz o valor da fonte gravada autorizada; divergência entre uma falta e meia falta encaminhada para apuração pelo DP. L-002 e L-092. (app/docs/BACKLOG.md:1423; app/docs/LEIS.md:60,127)

- PREVISTO-EM-DUAS-[nome] — CASO-DE-ORIGEM: col221, 01/10/2026, comp 10 -> previsto de 660 min pela autoridade do cadastro, realizado parcial de 139 min, mantida a distinção entre essas grandezas. L-002 e L-093. (app/docs/BACKLOG.md:1453; app/docs/LEIS.md:60,113)

- FOLGA-TRABALHADA-TRES-NUMEROS — CASO-DE-ORIGEM: col882, 21, 23, 25, 27, 29/09 e 01/10/2026, comp 10 -> confirmar a vigência e a fase antes de classificar os plantões como folga trabalhada. Dono CADASTRO. L-099. (app/docs/BACKLOG.md:1459; app/docs/LEIS.md:124)

- LOTE-1-PENDENTES — CASO-DE-ORIGEM: col935, 05 e 06/09/2026, comp 09 -> batidas anteriores à admissão e 9,11h noturnas apresentadas ao DP para decisão. L-099. (app/docs/BACKLOG.md:1456; app/docs/LEIS.md:124)

- O50-COMPLEMENTO-LAUDO-1311 — CASO-DE-ORIGEM: col373, desligamento 31/10/2026, comp 11 -> cessar previsão após fim do vínculo, preservar último turno trabalhado e marcas anteriores. L-021 e corte LEI-DESLIGADO-NAO-TRAVA. (app/docs/BACKLOG.md:1512,740; app/docs/LEIS.md:72)

- O51b — CASO-DE-ORIGEM: col39, 24/08/2026, comp 09 -> coluna de saída antecipada lê o valor da autoridade da folha. RED original de 300 min deixou de reproduzir; valor atual do dia [nao verificado]. L-002. (app/docs/BACKLOG.md:1551; app/docs/RELATO-ARQUIVO.md:6850-6854; app/docs/LEIS.md:60)

- O88 — CASO-DE-ORIGEM: col599, 02, 04, 06 e 08/09/2026, comp 09 -> reconhecer os pares completos e encaminhar o horário integralmente deslocado ao Cadastro x Realidade. L-084. (app/docs/BACKLOG.md:1564; app/docs/LEIS.md:118)

- O172 — CASO-DE-ORIGEM: col369, 26 e 27/09/2026, comp 10 -> identidade da impressão dos insumos distingue os dois dias ou tem a exceção expressamente fundamentada. Corte da obra e L-002. (app/docs/BACKLOG.md:1623; app/docs/LEIS.md:60)

- O229 — CASO-DE-ORIGEM: col51, 24/09/2026, comp 10; col204, 29/09/2026, comp 10 -> as pontas de saída de 116 e 130 min chegam à lista correspondente da Gestão de HE. L-097. (app/docs/BACKLOG.md:1662; app/docs/LEIS.md:117)

- O215 — CASO-DE-ORIGEM: col382, 20/09/2026, comp 09 -> jornada de 389 min pertence ao dia de início e a diferença pago/devido chega à Pauta DP. L-085 e L-092. (app/docs/BACKLOG.md:1663; app/docs/LEIS.md:119,127)

- O270 — CASO-DE-ORIGEM: col881, 23/08/2026, comp 09; col123, 08/09/2026, comp 09; col138, 10/09/2026, comp 09 -> indenizar o suprimido devido na jornada efetiva superior a 4h e até 6h, observada a convenção cadastrada. Valor individual [nao verificado]. CLT art. 71 e corte de 13/10. (app/docs/BACKLOG.md:1752)

- O276 — CASO-DE-ORIGEM: col243, 24/08/2026, comp 09; col556, 14/09/2026, comp 09; col945, 12/09/2026, comp 09 -> julgar os pares longos pelo juiz do turno e pelo corte vigente de 26h, com aviso de duração acima do teto e decisão sobre HE. Corte TETO-VIRA-AVISO-1712-1805. (app/docs/BACKLOG.md:1758; app/docs/CORTES.md:710)

- CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES — CASO-DE-ORIGEM: col518, 21/07/2026, comp 08 -> com plantio zero, separar a variação causada pela regeneração e relavratura. L-003. (app/docs/BACKLOG.md:1825; app/docs/RELATO-ARQUIVO.md:43954; app/docs/LEIS.md:61)

- BO-CARTAO-ESTRELA-X-REALIZADO — CASO-DE-ORIGEM: col1128, 29/08/2026, comp 09 -> saída de 06:32 integrante do par reconhecido e realizado de 9h03 representados coerentemente. L-037 e L-038. (app/docs/BACKLOG.md:1826; app/docs/LEIS.md:87-88)

- BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 — CASO-DE-ORIGEM: col1128, 29/08/2026, comp 09 -> estrela de órfã corrigida na fonte do pareamento; noturno pela régua CLT aplicável à jornada. L-035 e L-002. (app/docs/BACKLOG.md:1832; app/docs/LEIS.md:60,85)

- FALTA-EM-FOLGA-VIRA-NUNCA-BATEU — CASO-DE-ORIGEM: col268, 12/08/2026, comp 08 -> folga sem jornada exigível; lançamento incompatível encaminhado ao cadastro, sem acusação de nunca bateu por esse motivo. L-088 e L-099. (app/docs/BACKLOG.md:1873; app/docs/LEIS.md:122,124)

- O249-RETRATADOR-NO-DIA-IMPERFEITO — CASO-DE-ORIGEM: col112, 13/10/2026, comp 10; col962, 25/09/2026, comp 10 -> pares de 23s e 14s julgados pelo predicado de par-relâmpago, com retratação pela porta se comprovada a condição. L-030 e L-007. (app/docs/BACKLOG.md:1890; app/docs/LEIS.md:65,78)

- LOTE-VAZA-ENTRE-COLABS — CASO-DE-ORIGEM: col922, 21/09/2026, comp 10 -> lavratura em lote igual à individual, com os 7,86h reconhecidos pela autoridade. L-002. (app/docs/BACKLOG.md:1907; app/docs/LEIS.md:60)

- EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO — CASO-DE-ORIGEM: col868, 06/10/2026, comp 10; 24/10/2026, comp 11 -> chamados #29292 e #34548 julgados pelo marco da jornada que lhes pertence, reconhecendo batidas existentes. L-085 e L-061. (app/docs/BACKLOG.md:1914; app/docs/LEIS.md:97,119)

- ATA-X-TURNO-PAUSA — CASO-DE-ORIGEM: col841, 20/10/2026, comp 10 -> reconhecer pausa efetiva de 21:44 a 22:41 e realizado de 681 min conforme juiz do turno. L-002 e L-032. (app/docs/BACKLOG.md:1930; app/docs/LEIS.md:60,82)

- V-FASE-FILA-DONO-DEPENDE-DA-JANELA — CASO-DE-ORIGEM: col451, 10/10/2026, comp 10 -> dono CADASTRO permanece estável quando a janela de consulta avança. L-099. (app/docs/BACKLOG.md:1973,1976; app/docs/LEIS.md:124)

- V-FASE-DONO-AS-OF — CASO-DE-ORIGEM: col451, 10/10/2026, comp 10 -> CADASTRO pela última lavra que cobriu aquele dia, com nova lavra se o fato mudar. Corte de 30/10. (app/docs/BACKLOG.md:1976)

- CL14-FERIADO — CASO-DE-ORIGEM: col968, 02 e 15/11/2026; col334, 02/11/2026; col1036, 20/11/2026, comp 11 -> distinguir feriado trabalhado devido de cadastro incorreto pelo vínculo e posto vigentes. L-086 e L-099. Dono individual definitivo [nao verificado]. (app/docs/BACKLOG.md:2118; app/docs/LEIS.md:124)

- MOTOR-LE-O-TURNO-DIA-DO-PAR — CASO-DE-ORIGEM: col922, 29/10/2026, comp 11; col1010, 05/11/2026, comp 11 -> atribuir os pares ao dia do turno, preservar marcações originais e encaminhar a divergência nominal de HE ao DP. L-085 e corte R1-NOTURNO-LEIS-1-2-V3-2611. (app/docs/BACKLOG.md:2132,2317; app/docs/LEIS.md:119)

- A4-FILA-TEXTO — CASO-DE-ORIGEM: col82, 25/11/2026, comp 12; col631, 04/06/2026, comp 06 -> texto “Atestado (Aguardando decisão do DP)” vindo da autoridade do dia decidido. L-002. (app/docs/BACKLOG.md:2146; app/docs/LEIS.md:60)

- RAZAO-CASO-COL306 — CASO-DE-ORIGEM: col306, 24/11/2026, comp 12 pela janela padrão -> 474 min realizados, marco de saída dispensado; sobra de 15:54 com razão de início de ausência parcial. Corte RAZAO-CASO-COL306-2611. (app/docs/BACKLOG.md:2245; app/docs/PROMPTS.md:3009)

- SAIDA-MADRUGADA-VESPERA-DSTL1-7 — CASO-DE-ORIGEM: col130, 30/10/2026; col227, 03/11/2026; col250, 07/11/2026, comp 11 -> saída da madrugada pertence ao turno da véspera; motor e DiaPago leem o mesmo par. L-085. (app/docs/BACKLOG.md:2264; app/docs/LEIS.md:119)

- FOLHA-JULGA-DIA-ORFAO-COL741 — CASO-DE-ORIGEM: col741, 15/11/2026, comp 11 -> reconhecer os 718 min apurados sob a mesma autoridade e encaminhar a ausência de vínculo ao cadastro. L-002 e L-099. (app/docs/BACKLOG.md:2266; app/docs/LEIS.md:60,124)

- COL451-VIGIA-X-ATO-DO-DIA — CASO-DE-ORIGEM: col451, 21, 25 e 27/10/2026, comp 11 -> vigia e ato do dia apresentam a mesma porta e o mesmo dono. L-002 e L-099. (app/docs/BACKLOG.md:2308; app/docs/LEIS.md:60,124)

- FURO-COM-ABONO-NO-MESMO-DIA — CASO-DE-ORIGEM: col298, 31/10/2026, comp 11 -> cobertura ABONA explica o período aprovado; acusação de furo somente sobre marco efetivamente descoberto. L-039 e L-002. (app/docs/BACKLOG.md:2310; app/docs/LEIS.md:60,89)

- FIM-DE-SEMANA-JA-OS-7-E-O-296 — CASO-DE-ORIGEM: col296, 10/11/2026, comp 11 -> chamado #38343 indevido deixa de reter a folha pela porta existente. L-120. (app/docs/BACKLOG.md:2349; app/docs/LEIS.md:143)

- JUSTIFICATIVA-PAGA-O-PERIODO — CASO-DE-ORIGEM: col789, 11/10/2026, comp 10 -> justificativa aprovada complementa o trabalhado até o previsto; falta integral e perda de DSR indevidas. Complemento HJ-093: col1004, 27/10/2026, comp 11, pergunta respondida sem veredito segue viva. Corte COBERTURA-ABONO-DO-PERIODO e O168. (app/docs/BACKLOG.md:2534,809; app/docs/CORTES.md:591)

- V2-I2-COL270-DONO — CASO-DE-ORIGEM: col270, 27/09/2026, comp 10 -> confirmar causa dos 420 min adicionais de previsto pela autoridade e pelo dono antes do apply. L-099. (app/docs/BACKLOG.md:2537; app/docs/LEIS.md:124)

- E3-COL962-C6-X-LAMPADA — CASO-DE-ORIGEM: col962, 25/10/2026, comp 11 -> pergunta de intervalo saída com quatro marcos acesos julgada pelo lastro da lâmpada. L-002 e L-099. (app/docs/BACKLOG.md:2578; app/docs/RELATO-ARQUIVO.md:46947-46948; app/docs/LEIS.md:60,124)

- INTERMITENTE-SEM-CONVOCACAO — CASO-DE-ORIGEM: col348, 11/10/2026, comp 10 -> célula representa o dia efetivamente convocado; par reconhecido de 665 min. Rubricas devidas [nao verificado]. CLT art. 452-A e L-020. (app/docs/BACKLOG.md:2582,2785; app/docs/LEIS.md:71)

- RAIZ-DA-DISPUTA — CASO-DE-ORIGEM: col407, 22/10 a 03/11/2026, comp 11 -> disputa #7279 e chamado #33492 seguem o agregado e seus juízes; pergunta viva exige canal alcançável. L-007 e L-120. (app/docs/BACKLOG.md:2605,3426; app/docs/RELATO-ARQUIVO.md:49354; app/docs/LEIS.md:65,143)

- REGULARIZAR-TRAVA-PELO-DIA — CASO-DE-ORIGEM: col999, 29/10/2026, comp 11 -> disputa #7445 do dia 22/10 não impede regularização do dia 29/10. L-120. (app/docs/BACKLOG.md:2606; app/docs/LEIS.md:143)

- DECLARADO-X-GRAVADO-PASSIVO-11 — CASO-DE-ORIGEM: col707, 27/10/2026, comp 11 -> correção da hora declarada pela porta com trilha, DIFF e autorização. Horas exatas [nao verificado]. (app/docs/BACKLOG.md:2613; app/docs/RELATO.md:10647,10663; app/docs/CORTES.md:680)

- ABSOLVIDA-PELA-FOLGA — CASO-DE-ORIGEM: col999, 28/10/2026, comp 11 -> pergunta #51407 da saída pertence à jornada de 28/10, julgada pela célula correspondente. L-085. (app/docs/BACKLOG.md:2725; app/docs/LEIS.md:119)

- BO-0611-07-E4B-COBRE — CASO-DE-ORIGEM: col836, 14/10/2026, comp 10 -> residual do O261 recebe canal alcançável pela L-120. (app/docs/BACKLOG.md:2728; app/docs/RELATO-ARQUIVO.md:46989; app/docs/LEIS.md:143)

- PERGUNTA-VIVA-COM-CELULA-ABSOLVEU — CASO-DE-ORIGEM: col237, 07/11/2026, comp 11 -> pergunta #54831 julgada pelo fato e pelo estado da célula, com decisão humana quando houver resposta sem veredito. L-002 e L-007. (app/docs/BACKLOG.md:2753; app/docs/LEIS.md:60,65)

- O10-TROCA-DE-PLANTAO-ENTRA, complemento DIA-CONVOCADO — CASO-DE-ORIGEM: col945, 02/11/2026, comp 

[truncado em 20000 de 48137 caracteres]

## 18/12 08:38 · sessao bc2275ba4f7a · - · - · origem=Ronald (tmux)

**Origem comprovada.** Há dois caminhos de alimentação do pareador. A chave da pausa usa o mapa produzido antes da montagem dos períodos, enquanto os períodos efetivamente pagos podem incorporar respostas posteriores da ata. `app/ponto/motor_calculo_v2.py:944-970,505-559,586-740,2717-2727,2783-2944`.

- O fechamento carrega batidas apuráveis, excluindo retratadas, recorta pela vigência e passa o lote à fatia. `app/ponto/services/fechamento.py:833-844,252-254,294-394,397-418`.
- `_turnos_do_juiz` usa `turnos_de_batidas`, que marca ecos e pareia sem o papel da ata. `_dia_do_turno` publica somente batidas gravadas com tipo E pertencentes a turnos com entrada e dia. A chave é o timestamp cru localizado. `app/ponto/turnos.py:1526-1544`, `app/ponto/motor_calculo_v2.py:944-970`.
- `turnos_via_autoridade` fornece papel da ata, parâmetros do motor e DNA pela extensão das batidas. `_periodos_pelo_marco` ainda pode substituir os pares pela resposta de `periodos_do_dia`, recuperando as marcas reais. `app/ponto/motor_calculo_v2.py:505-559,641-740`.
- Assim, uma S gravada reconhecida como entrada pela ata fica fora do mapa. Uma E consumida pelo juiz como intervalo ou eco quando nenhum turno está aberto também pode ficar fora. A simples divergência quanto ao fechamento do turno é insuficiente, pois o mapa inclui as E de turnos abertos. `app/ponto/motor_calculo_v2.py:961-970`, `app/ponto/turnos.py:1369-1408`.
- A rejeição também pode ocorrer com a chave presente, quando o par herda data de origem civil. A virada pode estabelecer origem julgada, mas a pausa ainda exige chave própria. `app/ponto/motor_calculo_v2.py:2783-2830`.
- Retratadas ficam fora da carga. Inclusão ou edição somente constituem causas indiretas quando mudam alguma condição acima. O instante arredondado da ata serve para buscar a marca real e as duas pontas precisam ser encontradas. `app/ponto/turnos.py:2993-3024`, `app/ponto/motor_calculo_v2.py:649-695`.

**Lavra.** O período recebe `data_jornada` do laço, que admite atribuição civil, herança e virada. Essa data é publicada em `resultado.dia_da_jornada[id(periodo)]`, composta entre fatias e passada à lavra. `app/ponto/motor_calculo_v2.py:2795-2830,2959,3188`, `app/ponto/services/fechamento.py:124,435,1435-1451`. A lavra consulta o mapa e escreve `data=d`. `app/ponto/services/dia_pago.py:109-131,198,250,262,276,377`. A existência da data não comprova procedência julgada. Os testes c1 e c62 protegem justamente essa diferença. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-134`.

**Cura proposta.** Publicar a resposta julgada do par no mapa existente na mesma operação que aceita a resposta da ata. Alimentar a porta do juiz pelo papel já disponível em `atas_no_ato`, sem consulta adicional, e publicar a entrada reconhecida mesmo se seu tipo gravado for S. Tratar a prova da virada e a entrada posicional R3 no ramo produtor, caso a sonda confirme essas causas. `app/ponto/motor_calculo_v2.py:666-740,944-970,2811-2828,2919-2941`, `app/ponto/turnos.py:1583-1591`, `app/ponto/services/fechamento.py:397-413`. A causa concreta de cada alvo permanece [nao verificado].

Os leitores potencialmente afetados incluem filtro de substituição da ata, janela de HE L-097, L-084 diária, acusação Cadastro x Realidade, feriado, folga, competência, DSR, pontualidade, HE diária e lavra. `app/ponto/motor_calculo_v2.py:734-739,1013-1028,1693-1785,2181,2367,2795-2874,3049,3109,3164-3189,3249,3385,3610,3676`.

**Limitação da sonda anterior.** O x4 agrupa todas as chamadas sem dia por competência e colaborador. Consequentemente, o mesmo par aparece repetidamente sob diferentes datas-alvo, como pk922. A sonda seguinte precisa associar cada chamada sem dia à `data_jornada` efetivamente atribuída em `pares_atribuidos` ou `trechos_abertos_por_dia`, registrar `entradas_com_dia_civil` e comparar os turnos produzidos pelos dois caminhos. `app/ponto/motor_calculo_v2.py:2829-2830,2884-2885,2940-2944`. A correspondência individual dos 22 alvos permanece [nao verificado].

_4147 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
