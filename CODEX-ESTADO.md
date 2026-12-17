# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 11:09** · publicado em **17/12/2026 11:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 11:09 · sessao 944d6bf76fbe · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir os REDs e rodar os testes com banco | onde: app/ponto/services/fechamento.py:1219

Resolvi as 13 marcas em 11 arquivos e mantive a base `0181d8ddf6d1ad7e2b0d4c4e1dde3b0263e3b739`. A rodada sem banco passou com 280 testes. A rodada final de 36 testes dirigida aos pontos da junção também passou. Os dez mutantes abaixo falharam por asserção em memória. A certificação pelo Code, a verificação pelo opus e os casos com banco ficam **[nao verificado]**. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117`, `app/ponto/tests/test_razao_sobra_fechamento.py:240`

| Marca ou ponto do brief | Main preservada | c92 preservada | Teste que cobra | [nao verificado]
|---|---|---|---|
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:529` | `atomic` dentro do lote, isolando a falha SQL do dia | A porta usa a guarda também no dry. Com TXT fora da guarda, o teste mostra que usar o critério legado impediria a reabertura | `app/chamados/tests/test_e4b_classe_e_memoria.py:763`. Erro SQL real em `app/chamados/tests/test_e4b_c4_orm.py:258` **[nao verificado]** |
| `app/chamados/veredito_lavrado.py:290` | A lavra estrita propaga a falha | A unidade registra a exceção e a nota S2 antes de propagá-la | `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:204` e `:214` |
| `app/ponto/services/ausencia.py:42`, `:665` e `:693` | O anexo recém-gravado é limpo quando o ato falha | `_acorda` chega ao lançamento. O espelho lê e entrega o insumo em lote | `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117` e `:128` |
| `app/ponto/services/ausencia.py:1197` | A abertura do ato trava Empresa, Colaborador e a linha de ausência | A decisão compara o insumo antes e depois em um só ato. A invalidação reutiliza a trava de Empresa adquirida na abertura | `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:37` e `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:243` |
| `app/ponto/services/cadastro_futuro.py:53` | O recorte de datas entra antes da trava e a seleção respeita o dono | O DIFF e a regeneração usam o mesmo seletor. A regeneração entrega `dias_afetados` | `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823` |
| `app/ponto/services/fechamento.py:1216` | A trava da linha fica no `atomic` da escrita, inclusive no recálculo manual | A leitura da linha para escrita ocorre uma vez por ramo. A lavra comum usa `get_or_create`, a conferência de estoque usa `get`, e a comparação preserva os carimbos quando os valores são iguais | `app/ponto/tests/test_razao_sobra_fechamento.py:240` e `:266` |
| `app/core/tests/test_regua_volta_motivo_nao_se_copia.py:32` e `:75` | `TransactionTestCase`, autocommit e asserção do `FOR UPDATE` | Data explícita nas duas chamadas de cadastro e nas duas de desativação | O próprio teste em `:75` **[nao verificado]** |
| `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:379` | A segunda aprovação levanta `EstadoDaAusenciaMudou` | O teste entrega callbacks e exige uma invalidação no primeiro ato e zero na repetição | O próprio teste em `:379` **[nao verificado]** |
| Dublês de `atomic` | Aceitam `savepoint` | Aceitam `using` e, onde necessário, expõem a conexão | `app/chamados/tests/test_e4b_c6_memoria.py:37`, `app/ponto/tests/test_cadastro_futuro_c3.py:79`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:359`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:109` |

### Achados da decisão 9

- A invalidação dentro da decisão repetia a tomada de Empresa. Passei a consultar as travas já adquiridas antes de chamar `travar_entrega`. O teste cobre a primeira tomada e o reaproveitamento. `app/ponto/services/ausencia.py:75`, `app/ponto/services/fechamento.py:2123`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:243`
- Os testes sem banco do carimbo e do E4B precisavam expor a unidade S2 e a transição de estado. O teste da decisão também precisava executar o decorador `atomic` e a abertura do ato. Ajustei essas fronteiras dos dublês. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:70`, `app/chamados/tests/test_e4_backfill_porta_c3.py:569`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:22`
- O censo estático distinguiu os carimbos de aprovação do mensal e as escritas de descrição, prazo e origem da ausência. Nesses sítios, os campos gravados ficam fora do insumo de cálculo. `app/ponto/services/fechamento.py:1638`, `app/ponto/services/fechamento.py:1666`, `app/ponto/services/ausencia.py:168`, `app/ponto/services/ausencia.py:1499`, `app/ponto/services/ausencia.py:1780`
- O grafo local ficou com uma folha em cada app. A `0081` de ponto depende da `0080`, e a `0046` de escala depende da `0045`. Atualizei as duas referências à migration de ponto. Execução das migrations e das sondas **[nao verificado]**. `app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:5`, `app/escala/migrations/0046_eventocelula_sem_celula.py:5`, `app/ponto/tests/folha_c20_custo_e_diff.py:30`, `app/ponto/tests/folha_c89_sonda.py:33`
- O diff de `motor_calculo_v2.py` ficou vazio contra a base e contra os dois pais. Os leitores do mensal e do espelho seguem nos pontos do censo. `app/ponto/motor_calculo_v2.py:1`, `app/ponto/services/fechamento.py:2231`, `app/ponto/services/espelho.py:1213`

### Mutantes

**Backfill, perde a main.** Remove o `atomic` do dia. O teste observa apenas a transação do lote na entrada da porta. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -528,9 +528,8 @@
                                     continue
                                 cel = CelulaDia.objects.get(pk=p['cel_id'])
                                 # Isola falhas SQL da porta antes do rollback do savepoint manual do dia.
-                                with transaction.atomic():
-                                    nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
-                                                        pela_guarda=True)
+                                nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
+                                                    pela_guarda=True)
                                 if nao and nao[0].startswith('bang:'):
                                     p['res'] = nao[0]
                                     del previstos[inicio_push:]
```

**Backfill, perde a c92.** Restringe a guarda ao apply. O dry recusa o credor por causa do TXT e segue sem porta. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -530,7 +530,7 @@
                                 # Isola falhas SQL da porta antes do rollback do savepoint manual do dia.
                                 with transaction.atomic():
                                     nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
-                                                        pela_guarda=True)
+                                                        pela_guarda=o['aplicar'])
                                 if nao and nao[0].startswith('bang:'):
                                     p['res'] = nao[0]
                                     del previstos[inicio_push:]
```

**Veredito, perde a main.** A falha da lavra estrita fora de uma unidade deixa de subir. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:204`

```diff
--- a/app/chamados/veredito_lavrado.py
+++ b/app/chamados/veredito_lavrado.py
@@ -291,7 +291,7 @@
         if unidade is not None:
             exc.add_note(f'S2 juiz pergunta={p.pk}')
             unidade.falhas_s2.append(exc)
-        if estrito or unidade is not None:
+        if unidade is not None:
             raise
         from core.observ import registrar_engolido
         registrar_engolido('chamados.veredito_lavrado', 'juiz_indisponivel', exc,
```

**Veredito, perde a c92.** A falha do juiz fica sem registro na unidade e deixa de subir pela lavra comum. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:214`

```diff
--- a/app/chamados/veredito_lavrado.py
+++ b/app/chamados/veredito_lavrado.py
@@ -288,10 +288,7 @@
         veredito = (PerguntaDisputa.VL_SIM if _pergunta_materializada_de_fato(p, **corte)
                     else PerguntaDisputa.VL_NAO)
     except Exception as exc:
-        if unidade is not None:
-            exc.add_note(f'S2 juiz pergunta={p.pk}')
-            unidade.falhas_s2.append(exc)
-        if estrito or unidade is not None:
+        if estrito:
             raise
         from core.observ import registrar_engolido
         registrar_engolido('chamados.veredito_lavrado', 'juiz_indisponivel', exc,
```

**Ausência, perde a main.** Uma falha de trilha após o insert deixa o upload sem a chamada de limpeza. `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:128`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -708,8 +708,6 @@
         a._criada = True
     except Exception:
         # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
-        if agendamento_ferias is None:
-            _apagar_anexo_escrito_agora(a, _nome_antes)
         raise
     return a
 
```

**Ausência, perde a c92.** Cada dia de férias volta a ler e acordar a projeção sozinho, além da entrega do lote. `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -665,8 +665,7 @@
     try:
         with _tx.atomic():
             a.save()
-            if _acorda:
-                insumo_depois = _insumo_da_folha([a.pk])
+            insumo_depois = _insumo_da_folha([a.pk])
     except Exception as _exc:                            # noqa: BLE001
         _anexo_orfao_apagado = _apagar_anexo_escrito_agora(a, _nome_antes)
         if not (isinstance(_exc, _IE)
@@ -703,8 +702,7 @@
         # LOTE 7: o fato NASCEU (inclusive ja aprovado, e o espelho de ferias) -- a projecao das competencias dele acorda.
         # Os caminhos que devolvem linha existente (`retornar*`, `_reabrir`) nao passam aqui: nada nasceu, ou quem muda e
         # `mudar_estado`, que acorda por si.
-        if _acorda:
-            _acordar_projecao(colaborador, {}, insumo_depois, motivo='ausencia criada #%s' % a.pk)
+        _acordar_projecao(colaborador, {}, insumo_depois, motivo='ausencia criada #%s' % a.pk)
         a._criada = True
     except Exception:
         # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
```

**Cadastro, perde a main.** Retira o recorte anterior à trava e desliga o filtro de dono. O teste encontra datas fora do recorte na trava. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823`

```diff
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -67,11 +67,10 @@
     """Seleção de dias compartilhada pelo DIFF e pela regeneração do cadastro."""
     existentes = alcance_celulas_geradas(
         hoje=hoje, colaborador_id=ec.colaborador_id, travar=travar,
-        desde=desde, datas=datas,
     )
     # Não filtrar pela geradora: amanhã ainda pode nomear o vínculo velho.
     dias = existentes if travar else list(existentes.order_by('data').values_list('data', flat=True))
-    if dias and not substitui_dono:
+    if False:
         from escala.alimentacao import vinculos_dos_dias
 
         pares = [(ec.colaborador_id, d) for d in dias]
```

**Cadastro, perde a c92.** A regeneração escreve o dia, mas o conjunto que informa o alcance do ato fica vazio. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823`

```diff
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -53,8 +53,6 @@
     with transaction.atomic():
         dias = dias_futuros_do_cadastro(ec, hoje=hoje, desde=desde, datas=datas,
                                       substitui_dono=substitui_dono, travar=True)
-        if dias_afetados is not None:
-            dias_afetados.update(dias)
         total = 0
         for dia in dias:
             total += regenerar_celulas_vinculo(
```

**Mensal, perde a main.** A leitura para escrita deixa de adquirir a trava da linha antes da foto anterior. `app/ponto/tests/test_razao_sobra_fechamento.py:240`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1216,7 +1216,7 @@
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
                     # O atomic da escrita conserva a trava mensal -> DiaPago e
                     # serializa a comparação, inclusive no recálculo manual.
-                    mensais = FechamentoMensal.objects.select_for_update()
+                    mensais = FechamentoMensal.objects
                     chave_mensal = dict(colaborador=colab, mes=mes, ano=ano)
                     if conferir_estoque is None:
                         fechamento, criado = mensais.get_or_create(**chave_mensal, defaults={'status': 'aberto'})
```

**Mensal, perde a c92.** Força a escrita após uma lavra idêntica. O teste vê o carimbo avançar tanto no mensal aberto quanto no aprovado. `app/ponto/tests/test_razao_sobra_fechamento.py:266`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1417,9 +1417,7 @@
                     # F3.4 L3: cadaver if-False removido — historia no git.
                 fechamento.projecao_lavrada = True
                 def persistir_mensal(fechamento, criado, previsto_valido, valores_anteriores):
-                    if (criado or fechamento.derivado_em is None
-                            or previsto_valido != (fechamento.previsto_em is not None)
-                            or _mudou_lavra_mensal(valores_anteriores, _valores_da_lavra_mensal(fechamento))):
+                    if True:
                         fechamento.derivado_em = timezone.now()
                         if fechamento.status == 'aberto':
                             fechamento.save()
```

## 17/12 11:07 · sessao e8ff32fa06af · O155 · leitura · origem=Code

RESUMO: achado | proximo: levar as divergencias a mesa e conferir a foto historica da 09 | onde: app/docs/BACKLOG.md:1601

**Os totais anunciados conferem.** O x_2 contou 1.906 mensais. Em 1.712 havia número dos dois lados para comparar o recálculo com a célula. Desses, 507 divergem. A troca isolada do contador mudou 26 respostas de Prontidão, zero conteúdos de TXT simulado e zero elegibilidades, em nove simulações empresa–competência. `x_2_medida.txt:3`, `x_3_sonda.py:103`, `x_3_sonda.py:130`, `x_3_sonda.py:140`

| Competência | Mensais | Recálculo × célula comparáveis | Divergentes | Dias de diferença absoluta | Prontidão muda |
|---|---:|---:|---:|---:|---:|
| 09 guardada e paga | 604 | 554 | 179 | 918 | 8 · `x_2_medida.txt:3` |
| 10 sem TXT vigente | 680 | 571 | 155 = 4 aberta + 151 paga | 1.265 | 10, no grupo pago · `x_2_medida.txt:3` |
| 11 aberta e sem TXT vigente | 622 | 587 | 173 | 1.195 | 8 · `x_2_medida.txt:3` |
| **Total** | **1.906** | **1.712** | **507** | **3.378** | **26** · `x_2_medida.txt:3` |

Os **522** são outra comparação, **gravado × célula atual**, em 1.772 mensais comparáveis. Já as linhas `dia:*` incluem mensais com célula mesmo quando o recálculo ficou sem resposta. Elas medem parcelas do dia e podem se compensar no mensal. O x_2 também deixa a autoria e a sequência histórica de cada divergência [nao verificado]. `x_2_medida.txt:3`, `x_3_sonda.py:114`, `x_3_sonda.py:124`, `x_3_sonda.py:136`

### 1. O que entra no contador

**A lei decide as seis parcelas.** Na mesma janela da empresa, cada célula existente com `trabalha=True` vale um dia. Hoje o escritor conta os rótulos `trabalho` e `ausencia` da grade, que primeiro aplica a borda e depois prefere o tipo da ata. Uma janela sem resposta continua `None`. `app/docs/PROMPTS.md:668`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:125`, `app/escala/services/leitor_celula.py:517`, `app/ponto/services/fechamento.py:1289`, `app/ponto/services/fechamento.py:1341`

| Parcela | Hoje → O155, por dia | Dias da parcela em 09 / 10 / 11 |
|---|---|---:|
| **(a)** Ausência aprovada sobre célula de folga ou indeterminada | **1 → 0.** Férias, afastamento e outras ausências podem receber o rótulo `ausencia`. A L-089 rege o efeito de abono ou desconto. A O155 rege a contagem. | 414 / 553 / 506 · `app/escala/utils.py:1328`, `app/docs/LEIS.md:123`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(b)** Falta sobre célula de trabalho | **0 → 1.** O dia segue previsto. A falta decidida e o desconto têm regra própria. | 147 / 120 / 138 · `app/docs/LEIS.md:89`, `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(c)** Célula `True` pós-demissão, classificada fora do vínculo | **0 → 1 enquanto o bit estiver gravado assim.** A correção do dado tem dono e porta próprios. | 340 / 1.064 / 707 · `app/escala/services/leitor_celula.py:45`, `app/docs/BACKLOG.md:1601`, `app/docs/PROMPTS.md:3551`, `x_2_medida.txt:3` |
| **(d)** Borda do vínculo, classe `fora_na_borda` | **0 → 1 se `True`.** O T4.2 classifica a borda antes da admissão ou no dia da demissão, conforme o fato lavrado. O x_2 agrega as duas pontas. | 23 / 31 / 56 · `app/escala/services/leitor_celula.py:60`, `app/docs/PROMPTS.md:3567`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(e)** Ata `trabalho` sobre célula `False` ou `None` | **1 → 0.** O `None` medido é o bit indeterminado de uma célula existente. | 87 / 81 / 74 · `app/escala/models.py:1825`, `app/escala/services/leitor_celula.py:522`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(f)** Ata `folga` sobre célula `True` | **0 → 1.** O confronto entre ata e escala pode ser apurado à parte. | 87 / 20 / 23 · `app/escala/services/leitor_celula.py:525`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |

### 2. Pós-demissão tem dono na origem

O `True` pós-demissão entra **na medição literal da divergência**. O tratamento é na origem. A O50 manda o desligamento encerrar os vínculos e tratar as futuras pela porta. A LU-13 ressalva exportada, editada e dia com batida. A LU-14 dá a direção de remoção com trilha e exige `!` próprio para o passivo. A porta de regeneração já tem um ramo que põe `trabalha=False` em célula gerada sem cobertura, sob suas guardas. Alterar escala ou vínculo exige `!` do Ronald. `app/docs/BACKLOG.md:1506`, `app/docs/CORTES.md:563`, `app/docs/CORTES.md:564`, `app/ponto/portas/celula.py:281`, `app/ponto/portas/celula.py:303`, `app/docs/LEIS.md:67`, `CLAUDE.md:189`

O aval da O66 já decide o encaminhamento. **Sem batida apurável pós-demissão**, o dia é inexigível e cabe cura na origem. **Com batida apurável pós-demissão**, cabe lista ao DP para revisar o cadastro, inclusive eventual readmissão. O T4.2 classifica pela existência de batida após a saída do colaborador, então `pos_demissao_dp` não prova batida em cada um dos dias da classe. O x_2 mede **1.876 dias em 106–147 mensais** na classe `cura` e **235 dias em 11–16 mensais** na classe `dp`. As faixas vêm da possível repetição entre carimbos. Quais células passam pelas guardas da porta e quais vínculos individuais precisam de correção ficam [nao verificado]. `app/docs/PROMPTS.md:3551`, `app/docs/BACKLOG.md:1592`, `app/escala/services/leitor_celula.py:45`, `x_2_medida.txt:3`

### 3. Quem lê e o que muda

- **Tela e Prontidão.** O leitor funcional direto é `folha.export.prontidao`. Com carimbo e minutos previstos positivos, cruzar zero em `dias_previstos` alterna entre percentual e `cego`, cujo motivo interno pode ser `sem_escala` ou `rescisao`. A lista do Fechamento, com empresa selecionada, renderiza percentual ou “sem vigência” e usa o resultado na faixa da linha. Os 26 são mudanças nesse retorno em memória. Direção, percentual, identidade e efeito efetivo na tela de cada mensal ficam [nao verificado]. `app/folha/export.py:1165`, `app/folha/export.py:1182`, `app/folha/export.py:1199`, `app/folha/export.py:1226`, `app/ponto/services/fechamento_lista.py:89`, `app/ponto/services/fechamento_lista.py:115`, `app/templates/ponto/_fech_linha.html:5`, `x_2_medida.txt:3`
- **RAZÃO.** Na RAZÃO-da-Sobra, `turnos_abertos` vem do juiz de períodos e sobras. No razão de pagamentos, `DiaPago` trata `dias_previstos` como contagem derivada, fora das rubricas. A troca isolada do inteiro deixa esses cálculos iguais. `app/docs/PROMPTS.md:3445`, `app/ponto/services/fechamento.py:1245`, `app/ponto/services/dia_pago.py:99`, `x_3_sonda.py:130`
- **TXT e dinheiro.** A montagem usa o veredito de exportação, eventos em horas e datas de falta. A troca do inteiro teve efeito zero nas simulações. O x_2 compara dois objetos recalculados, e o impacto contra o TXT entregue, o holerite ou o pago fora do sistema fica [nao verificado]. Corrigir células, vínculos ou atas é outro ato, cujo efeito financeiro também fica [nao verificado]. `app/folha/export.py:826`, `app/folha/export.py:843`, `app/docs/PROMPTS.md:2970`, `x_3_sonda.py:130`, `x_2_medida.txt:3`
- **Auditoria e DP.** O campo passa pela leitura genérica do mensal, entra no antes/depois e no hash da porta de retificação, e aparece no diagnóstico do piso. Assim, uma troca isolada pode alterar a foto do mensal e aparecer na Pauta DP. `app/ponto/services/fechamento.py:2097`, `app/ponto/services/fechamento.py:613`, `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/portas/regen_exportada.py:77`, `app/ponto/management/commands/e6_piso_autopsia.py:124`

### 4. Guarda da 09 e decisão que sobra

**A cura pode ficar em 10 e 11 nesta rodada.** A 09 tem guarda de escrita e a leitura padrão devolve o gravado. Outubro pago sem TXT segue o corte GUARDA-10-B, com diferença entre devido e pago encaminhada ao DP. No recorte 10–11, a troca simulada alcança **328 mensais, 2.460 dias de diferença absoluta e 18 mudanças de Prontidão**. O selo O155 continua exigindo **zero para todo colaborador na mesma janela**. Um resultado limpo em 10–11 comprova esse recorte. Para dar verde geral, falta demonstrar a igualdade da 09 ou resolver seu passivo pela via autorizada. `app/docs/LEIS.md:161`, `app/docs/PROMPTS.md:2967`, `app/docs/PROMPTS.md:3714`, `app/ponto/services/fechamento.py:1084`, `app/ponto/services/fechamento.py:2104`, `app/docs/CORTES.md:359`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3`

A questão em aberto é **qual evidência permite aferir o selo da 09 guardada**. Há duas leituras possíveis para a mesa, com custos diferentes. `app/docs/BACKLOG.md:1601`, `app/docs/LEIS.md:161`, `x_2_medida.txt:3`

| Opção | Mensais e dias | Custo |
|---|---|---|
| Aferir o gravado contra a célula atual | **169 de 572 comparáveis, 892 dias absolutos**. Outros 32 dos 604 estão sem célula. | Comparação disponível agora. O resultado da 09 fica vermelho e reúne diferenças de critério e de época cuja atribuição individual está [nao verificado]. `x_2_medida.txt:3`, `app/ponto/services/fechamento.py:766` |
| Aferir mensal e célula da mesma foto histórica | Universo da 09 **604**. Cobertura recuperável, divergentes e dias nessa foto ficam [nao verificado]. | Localizar e provar a foto pareada. O TXT guardado prova o conteúdo entregue. Enquanto faltar a foto das células, o resultado histórico fica pendente. `app/folha/models.py:75`, `app/docs/LEIS.md:147`, `x_2_medida.txt:3` |

A O25/O155 fixa a janela, a fonte e o zero, mas deixa sem definição a foto histórica do selo. A L-020 rege a célula e sua reescrita com trilha, mas a recuperação integral da foto está [nao verificado]. A L-124 preserva o passado como foto, mas não identifica a fotografia pareada da 09. A L-113 e a guarda decidem escrita, TXT e aviso ao DP, mas não definem a referência histórica desse contador. `app/docs/CORTES.md:359`, `app/docs/BACKLOG.md:1601`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`

### 5. O que vai à mesa

**“Vai para a mesa antes de qualquer cura” exige apresentar a divergência antes do ato.** A regra de parada manda registrar **DECIDIDO PELA LEI** quando a lei escrita responde. Assim, a cura decidida da O155 é o contador no escritor existente. Entram no registro da mesa os 26 efeitos de Prontidão, a divergência da 09 e os conflitos de borda, ata e cadastro para apuração pelo dono. Alteração de escala, vínculo ou gravado guardado segue a exigência de `!`. A questão do selo histórico permanece aberta. As seis parcelas já têm resposta para a contagem. `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:124`, `app/ponto/services/fechamento.py:1330`, `CLAUDE.md:189`, `CLAUDE.md:193`

## 17/12 11:00 · sessao a948c3fb8a54 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: alinhar o relógio do piso e provar o aviso de zero contra o Salvar | onde: app/colaboradores/views_fase.py:106

## BLOQUEIO

1. **O GET ainda pode oferecer Salvar para uma data que o POST recusa.** Às 22h de 14/10 em São Paulo, com o processo já em 15/10 e corte 15, o GET usa `timezone.localdate()` e calcula piso de **15/08**. O POST usa `datetime.date.today()` e calcula **15/09**. Para D = **14/09**, a tela promete vigência e manda o botão. A porta recusa antes de escrever. Com os dois calendários no mesmo dia civil, o piso coincide. O teste das 01h UTC exige que o GET ofereça Salvar. O teste que compara a mensagem avança apenas o GET para 04h UTC. É o bloqueio 1 da c3, ainda aberto, com efeito em L2 e L4. Fuso efetivo do processo em produção [nao verificado]. `app/colaboradores/views_fase.py:56`, `app/colaboradores/views_fase.py:106`, `app/colaboradores/services/vinculo.py:88`, `app/ponto/janelas.py:78`, `app/colaboradores/tests/test_fase_12x36_tela.py:341`, `app/colaboradores/tests/test_fase_12x36_tela.py:348`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`

2. **O mesmo tipo ainda pode dar zero na prévia e mudar plantão ao salvar.** Contraexemplo pela leitura do código, em competência aberta. O ativo começa em 10/10, trabalha nos pares e tem calendário próprio com folgas nos ímpares. O calendário padrão **do mesmo tipo** manda folgar em 14/10. Em 15/10, declare D = âncora = 12/10. A grade compara pares com pares e anuncia zero. Como 12/10 é uma nova vigência, a porta cria outro vínculo, copia o calendário padrão, materializa a folga de 14/10 e a regeneração grava esse dia como folga se a célula for gerada ou estiver ausente. As guardas da c5 suprimem os dois exemplos da c3, D anterior ao ativo e troca de tipo, mas deixam passar este. A comparação usa os mesmos dias da grade. O cenário projetado a partir de D ainda diverge do cenário que a porta grava. `app/escala/services/fase_na_tela.py:224`, `app/escala/services/propositor.py:218`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:169`, `app/colaboradores/services/vinculo.py:306`, `app/escala/folgas.py:210`, `app/escala/folgas.py:533`, `app/escala/models.py:1448`, `app/ponto/portas/celula.py:337`, `app/docs/LEIS-UI.md:12`

3. **O lote introduziu uma segunda decisão de feriado na prévia.** Ele repete o predicado de `feriado_vira_folga`, altera `trabalha_em_feriado` numa cópia do vínculo e aplica o filtro por fora. Hoje os resultados coincidem para o mesmo vínculo. Uma mudança no predicado do modelo pode alterar a leitura diária e a geração sem alterar o lote. A duplicação entrou no diff contra a base e fura L2 mesmo com os dois mutantes de feriado mortos. `app/escala/services/fase_na_tela.py:183`, `app/escala/models.py:1508`, `app/escala/models.py:1528`, `app/docs/LEIS-UI.md:23`, `x_9_red.txt:4`, `x_9_red.txt:6`

## FILA

1. **Exportada, edição manual e folga na parte proposta.** Nos três rádios, a grade usa a paridade proposta a partir de D. Já a gravação pode aceitar a vigência e preservar a célula por TXT vigente, holerite publicado ou edição manual. A porta usa o cálculo do vínculo para os dias regeneráveis, incluindo a foto de folgas, e devolve o bloqueio da regeneração depois do ato. Essa diferença da grade já existia na base. O novo aviso categórico de zero é o bloqueio 2 acima. O207 tem o caso de exportada com aviso posterior e célula preservada. `app/escala/services/fase_na_tela.py:215`, `app/escala/services/fase_na_tela.py:224`, `app/colaboradores/services/vinculo.py:344`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:332`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330`
2. **Outras recusas e estado sem vínculo.** O GET antecipa o piso para o tipo proposto 12x36. O POST ainda verifica permissão, posto, desligamento e âncora. Sem ativo, a tela pode propor criação, deixa os dias anteriores a D sem plantão se não tiver o ativo para consultá-los e omite o zero. Isso também pode ocultar plantões de um vínculo já encerrado. Com tipo proposto sem ciclo de fase, o campo de início fica editável, o botão volta e o piso fica a cargo do POST. `app/colaboradores/views.py:425`, `app/colaboradores/views_fase.py:47`, `app/colaboradores/views_fase.py:105`, `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:229`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:144`, `app/templates/colaboradores/partials/_fase_12x36.html:55`
3. **Alvo do POST no drawer.** O alvo OOB do botão existe no formulário compartilhado. O `hx-post` continua apontando para `#row-<cid>`, que a lista renderiza. Num drawer aberto em página sem essa linha, o HTMX sai com `htmx:targetError` antes do envio. O alvo já era esse na base. `app/templates/colaboradores/partials/painel_vinculo.html:136`, `app/templates/colaboradores/partials/vinculo_row.html:2`, `app/templates/core/_drawer_generico.html:26`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`
4. **24x48.** Segue com `% 2` na projeção e `% 3` no vínculo. O novo resumo, o piso antecipado, o zero e a legenda ficam no 12x36. Quantidade de vínculos 24x48 ativos em produção [nao verificado]. `app/colaboradores/views_fase.py:98`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1432`

## Contratos conferidos

- **Datas e escrita.** O painel semeia `data_inicio` e `data_ancora` com o gravado. O GET lê `data_inicio` para a marcação, calcula D por opção e devolve a âncora no campo oculto. O script do parcial coloca D no campo enviado. `julgar_vinculo` lê ambos e `executar_vinculo` grava D ao criar a vigência e a âncora explícita em `data_ancora_colaborador` ao criar ou atualizar. Pelo diff, o POST preservou o `<` estrito, a mensagem e a ordem. Lê template, D, âncora e modo, checa piso antes de posto e desligamento, decide a ação e valida a âncora. GET e POST leem o mesmo cálculo de piso em memória, com o corte da empresa. O POST continua a única porta de escrita deste painel. `app/templates/colaboradores/partials/painel_vinculo.html:155`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `app/templates/colaboradores/partials/_fase_12x36.html:54`, `app/colaboradores/views_fase.py:57`, `app/colaboradores/services/vinculo.py:53`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:299`, `app/colaboradores/services/vinculo.py:306`, `app/colaboradores/views.py:454`
- **Opções e avisos.** **Mudança** envia a vigência derivada das batidas, limitada a hoje, com a âncora marcada. **Vínculo** envia o início da vigência que cobre o plantão contraditório, com a mesma âncora. **Declarada** envia a data digitada nos dois campos. Início da vigência e início do turno continuam conceitos distintos. A recusa selecionada preserva D, omite Salvar e deixa grade e furos hipotéticos visíveis. `calendario_de_fase` produz `dias_que_mudam` pela diferença simétrica, somente para o mesmo tipo ativo com D a partir do seu início. A view dá prioridade ao aviso de mês inteiro antes de D e usa o zero da opção selecionada. O valor positivo fica interno. Mesmo com a recusa exibida, o cálculo do aviso continua. `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:83`, `app/colaboradores/views_fase.py:102`, `app/colaboradores/views_fase.py:115`, `app/escala/services/fase_na_tela.py:225`, `app/templates/colaboradores/partials/_fase_12x36.html:33`, `app/templates/colaboradores/partials/_salvar_vinculo.html:3`
- **Lote contra dia a dia.** Para o **mesmo vínculo**, a margem cobre a referência de folga. Com folga no próprio mês, há uma candidata a até 30 dias e a regra escolhe a mais próxima, com desempate pela mais antiga. Em 01/10, com folgas em 30/09 e 03/10, ambos dão plantão. Vale também na borda seguinte e nos saltos janeiro–março. A 31 dias, a vizinha já fica atrás de alguma candidata do próprio mês. Sem folga no próprio mês, só as vizinhas ficam fora da decisão e vale a âncora, se houver. Num 5x2 elegível, feriado sem célula e `trabalha_em_feriado=False` vira folga. Com `True`, vale o ciclo. Célula gravada `True` ou `False` prevalece em ambos. Em 12x36, feriado por si só não inverte o ciclo. O contraexemplo é **trocar o vínculo consultado**. Com o anterior de 01 a 09/10 nos ímpares e o ativo desde 10/10 nos pares, o dono de 03/10 dá plantão. O lote do ativo dá folga. A grade e a janela de furos ainda consultam o ativo para esse passado. `app/escala/alimentacao.py:281`, `app/escala/models.py:1226`, `app/escala/models.py:1419`, `app/escala/models.py:1490`, `app/escala/models.py:1528`, `app/escala/services/fase_na_tela.py:179`, `app/escala/services/fase_na_tela.py:216`, `app/colaboradores/tests/test_fase_12x36_tela.py:438`
- **Consultas.** A margem da c5 acrescenta **0 consultas** sobre a c3. Amplia a faixa da mesma consulta de `FolgaDia`, arredondada para meses inteiros. Por GET da fase 12x36, o lote faz uma leitura de células do mês e uma de folgas, mais uma de feriados quando o vínculo atual se enquadra. As três opções compartilham o lote. Sem ativo, são zero consultas desse lote. A janela de furos continua com as leituras diárias anteriores. Latência para L5 [nao verificado]. `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:94`, `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:216`, `app/colaboradores/views_fase.py:99`, `app/core/feriados.py:81`
- **Botão, Enter e dependências.** Lista, drawer, Retrato, Retenção e Tarefa do Dia chegam ao mesmo painel. A casca web do app inclui o mesmo drawer. Por painel montado, o HTML inicial traz um Salvar de escala, a recusa devolve o alvo OOB vazio e a volta aceita ou sem fase devolve um botão com o mesmo `onclick` de trilha. Com a recusa instalada, a estrutura do form tem zero submits e múltiplos campos que bloqueiam a submissão implícita por Enter. Se um POST com D abaixo do piso chega à porta, ela recusa, inclusive sem `modo`, que cai em `direto`. O207 simula o POST a partir dos campos do HTML e verifica a ausência de escrita. Enter e swap no navegador [nao verificado]. O teste antigo de um botão continua aplicável e o de “Rejulga todos os dias” passou a selecionar uma opção aceita. O editor de tipo usa a mesma grade sem receber a legenda. O endpoint de escala do app nativo segue caminho próprio. Interface nativa [nao verificado]. L7 mantém os novos estados no contexto e a legenda no componente compartilhado. L8 mantém a confirmação inline. `app/templates/colaboradores/vincular.html:145`, `app/templates/core/_drawer_generico.html:26`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/folha/retrato_folha.py:1003`, `app/folha/portas_retencao.py:38`, `app/chamados/services/tarefa_do_dia.py:941`, `app/templates/colaboradores/partials/painel_vinculo.html:142`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/colaboradores/services/vinculo.py:86`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236`, `app/colaboradores/tests/test_fase_12x36_tela.py:142`, `app/colaboradores/tests/test_fase_12x36_tela.py:222`, `app/templates/colaboradores/partials/_fase_ciclo.html:4`, `app/api/views.py:888`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:87`

## Selos e saldo da c3

- **Onde o anexo mostra mordida.** `m01` pega a igualdade do piso. `n1` e `n2` pegam a assinatura e a recusa de `None`. `n3` e `n4` amarram o relógio local do GET e, com isso, selam o comportamento divergente do POST. `m11` e `m12` pegam a precedência célula–feriado. `p1`–`p4` pegam o corte da margem nas duas pontas. `p5` e `p6` pegam a retirada de cada guarda de zero. `p7` pega a supressão indiscriminada do zero. O anexo registra 109 testes verdes na candidata. Os rastros truncados deixam a causa exata dos `ERROR` [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:4`, `x_9_red.txt:8`, `x_9_red.txt:12`, `x_9_red.txt:16`, `x_9_red.txt:26`, `x_9_red.txt:30` [nao verificado]
- **O que falta provar.** Os testes de D e âncora por rádio, conjuntos com totais de furos iguais, mês anterior, legenda e retorno do botão verificam as saídas correspondentes. Vermelho individual sem a cura para cada asserção [nao verificado]. Os falsos devolvem o mesmo ativo para filtros diferentes, separam a célula do lote da leitura diária e fixam o feriado sem conferir município ou intervalo. O teste de vínculo anterior prova a escolha do dono isoladamente e depois testa apenas o HTML. A igualdade no piso termina em `no_op`. Faltaram o GET e o POST **no mesmo instante**, o zero com **mesmo tipo e calendário padrão diferente**, a foto só no mês vizinho, a célula `False` no feriado, uma mudança no juiz de feriado que tenha de chegar ao lote e o swap com submit real nos carregadores. O smoke antigo das cascas testa a caixa de folgas. `app/colaboradores/tests/test_fase_12x36_tela.py:289`, `app/colaboradores/tests/test_fase_12x36_tela.py:348`, `app/colaboradores/tests/test_fase_12x36_tela.py:370`, `app/colaboradores/tests/test_fase_12x36_tela.py:438`, `app/colaboradores/tests/test_fase_12x36_tela.py:468`, `app/colaboradores/tests/test_fase_12x36_tela.py:491`, `app/colaboradores/tests/test_fase_12x36_tela.py:508`, `app/colaboradores/tests/test_fase_12x36_tela.py:523`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:363`
- **Saldo.** Dos quatro bloqueios da c3, o relógio segue aberto, a borda do lote foi corrigida, o zero foi corrigido para os dois casos demonstrados e segue aberto para o mesmo tipo com outra foto de folgas, e o relógio solto dos testes foi tratado com congelamento nas classes. O selo geral ainda aceita o arquivo inteiro pela presença textual de `freeze_time`. As quatro filas da c3 permanecem. A classe adicional de bloqueio encontrada no diff é a decisão duplicada de feriado. A extração do piso preserva o escritor, e os campos do POST conservam seus papéis. `app/colaboradores/views_fase.py:106`, `app/escala/services/fase_na_tela.py:180`, `app/escala/services/fase_na_tela.py:184`, `app/escala/services/fase_na_tela.py:230`, `app/colaboradores/tests/test_fase_12x36_tela.py:33`, `app/colaboradores/tests/test_fase_12x36_tela.py:156`, `app/colaboradores/tests/test_fase_12x36_tela.py:176`, `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/colaboradores/views.py:454`

A leitura foi estática, em série e sem alterações. A cópia não oferece metadados Git para confirmar o hash, e a suíte e o navegador nesta cópia ficam [nao verificado]. O dado fornecido relata 360 pessoas em 12x36, 83 candidatas anteriores à janela corrente e 63 abaixo do piso. Entre as 20 restantes, quem passa pela porta, muda célula regenerável ou afeta valores fica [nao verificado]. `x_1_medidas.txt:3` [nao verificado]

## 17/12 11:00 · sessao 8ed5c7f946f1 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar o RED e encaminhar ao opus | onde: app/folha/tests/test_retrato_porta_pelo_motivo.py:136

**Sem banco, 34/34 passaram na cópia.** Foram 4 casos do botão do dia, 24 do fio único e 6 do BO-[nome]. Na base `37c5c68facaa50986b8161f748d97e9be25eeaa2`, a mesma rodada teve 26 aprovações e 8 erros na chamada à carga. [app/folha/tests/test_os6_botao_do_dia.py:126] [app/folha/tests/test_os6_fio_unico_sem_banco.py:202] [app/folha/tests/test_bo_deise_destrava.py:185] [app/folha/fora_da_folha.py:203]

| Caso | Dublê completado | Arquivo:linha |
|---|---|---|
| JA-995, validar fora da fila | Carga do cadastro com folga definida | [app/folha/tests/test_os6_botao_do_dia.py:126] |
| JA-941, validar a pergunta escolhida pelo C19 | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:130] |
| JA-1039, validar no cartão que lista a pergunta | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:136] |
| SP-876, decidir no chamado do turno | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:140] |
| Retenção em lista | Mesma carga e asserção de ausência de `folga_do_mes` | [app/folha/tests/test_os6_fio_unico_sem_banco.py:240] |
| Retrato, Plano de Folgas | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:466] |
| Retrato, Decidir no fio | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:468] |
| Retrato, Validar no fio | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:470] |

O dublê compartilhado fornece `_carga_do_cadastro(por_jan, col)` com o par de mapas e o leitor por dia da função real. [app/folha/tests/test_os6_botao_do_dia.py:19] [app/escala/services/cadastro_realidade.py:186]

**Mutante em memória.** Troquei `if dono_folga is not None` por `if True` na gravação. A execução produziu uma falha e zero erros. A nova asserção encontrou `folga_do_mes` numa publicação com folga definida. [app/folha/fora_da_folha.py:285] [app/folha/tests/test_os6_fio_unico_sem_banco.py:245]

**Achado fora do recorte.** Em `test_retrato_porta_pelo_motivo.py`, sete métodos, somando nove cenários, chegaram à leitura ORM da mesma carga. Interceptei a leitura antes de qualquer consulta. O arquivo ficou fora do diff. Execução integral desses casos no Django [nao verificado]. [app/folha/tests/test_retrato_porta_pelo_motivo.py:136] [app/escala/alimentacao.py:75]

- Col97 sem vínculo e na gaveta. [app/folha/tests/test_retrato_porta_pelo_motivo.py:232] [app/folha/tests/test_retrato_porta_pelo_motivo.py:307]
- Col476 no editor, no Plano de outubro, no fragmento e na gaveta. [app/folha/tests/test_retrato_porta_pelo_motivo.py:238] [app/folha/tests/test_retrato_porta_pelo_motivo.py:245] [app/folha/tests/test_retrato_porta_pelo_motivo.py:260] [app/folha/tests/test_retrato_porta_pelo_motivo.py:310]
- Parcial identificada pela carga da tarefa. [app/folha/tests/test_retrato_porta_pelo_motivo.py:511]

## 17/12 10:56 · sessao aa674258c2c4 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o selo, os dois mutantes e os testes de consultas | onde: app/escala/views.py:188

A lista e o fragmento agora materializam o catálogo depois de carregar os vínculos do dia. O selo cria o tipo e o vínculo vigente no gancho da leitura e exige HTTP 200, a pessoa no painel do tipo novo e contadores coerentes com a árvore, com busca textual, por hora e sem busca. [app/escala/views.py:188](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:188) · [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:145)

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Catálogo após os vínculos | [views.py:188](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:188) | [Gancho e HTTP 200 nas duas rotas](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:159) | [Busca textual e horária](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:136) |
| Árvore, painel e contadores | [views.py:195](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:195) · [views.py:226](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:226) | [Linha da filha, pessoa, contador e total](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:170) | [Resultado de escalas](/home/ronald/wt-codex-o122-etapa-2-105156/app/templates/escala/_tipos_resultado.html:44) · [Resumo do filtro](/home/ronald/wt-codex-o122-etapa-2-105156/app/templates/core/_filtro_ativos.html:11) |
| JSON de controle | [views.py:270](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:270) | [HTTP 200, total e ID da pessoa](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:179) | [Agrupador compartilhado](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:114) |

Validei a sintaxe dos dois arquivos e simulei as leituras em memória. A cura manteve o tipo e a pessoa nas duas entradas HTML nos três modos, e o JSON retornou a pessoa em todos os cenários. Rotas Django com banco, RED integrado, HEAD e ocorrência em produção [nao verificado]. Os tetos de 7 consultas na lista ou fragmento, 8 na lista DP e 5 no JSON, com até 1 adicional na busca textual do JSON, também ficam [nao verificado]. [Teste de custo das rotas](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:388) · [Teste de blocos no JSON textual](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:440) [nao verificado]

**Mutante 1. Ordem da c5.** Na simulação, a busca textual deu `KeyError` ao consultar `textos`, a busca por hora perdeu o tipo e, sem busca, o painel solicitado deu `KeyError` ao consultar `por_id`. [views.py:142](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:142) · [views.py:149](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:149) · [views.py:199](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:199)

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -185,11 +185,10 @@
     hoje = timezone.localdate()
     filtro = _filtro_tipos(request.GET)
     # ordem canonica da lista: agrupa por CICLO, pais/irmaos juntos
-    # A primeira iteração avalia o catálogo depois de carregar os vínculos do dia.
-    tipos = TipoEscala.objects.annotate(
+    tipos = list(TipoEscala.objects.annotate(
         tem_vinculo=Exists(EscalaColaborador.objects.filter(tipo_escala_id=OuterRef('pk'))),
         tem_filha=Exists(TipoEscala.objects.filter(template_pai_id=OuterRef('pk'))),
-    ).prefetch_related('blocos_ciclo').order_by('tipo_ciclo', 'codigo')
+    ).prefetch_related('blocos_ciclo').order_by('tipo_ciclo', 'codigo'))
     pessoas, dados = _pessoas_por_tipo(filtro, hoje, tipos=tipos)
     por_id = {tipo.pk: tipo for tipo in tipos}
     uso = {tipo.pk: len(pessoas.get(tipo.pk, ())) for tipo in tipos}
```

**Mutante 2. Descarte silencioso.** A leitura antecipada dos IDs materializa o catálogo e deixa o tipo novo de fora. Na simulação, a pessoa sumiu nos três modos e o total caiu de 2 para 1. O selo exige a presença da filha na árvore antes de conferir o total. [views.py:114](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/views.py:114) · [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:171](/home/ronald/wt-codex-o122-etapa-2-105156/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:171)

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -112,6 +112,7 @@
 
 
 def _pessoas_por_tipo(filtro, hoje, *, tipos=None):
+    ids_catalogo = {tipo.pk for tipo in tipos} if tipos is not None else None
     colabs = list(Colaborador.objects.select_related('empresa').order_by('nome', 'pk'))
     vinculos = vinculos_do_dia_carregado([c.pk for c in colabs], hoje)
     postos = Posto.objects.select_related('praca').in_bulk(
@@ -121,7 +122,7 @@
     populacao = []
     for colab in colabs:
         vinculo = vinculos[colab.pk]
-        if vinculo is not None:
+        if vinculo is not None and (ids_catalogo is None or vinculo.tipo_escala_id in ids_catalogo):
             posto = postos[vinculo.posto_id]
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
```

## 17/12 10:55 · sessao 931cbe61f6d9 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: registrar o V2 corrigido, reapontar as travas e fechar o dossie antes do construtor | onde: CLAUDE.md:222 [nao verificado]

A opção **(b)** pode seguir com as três correções registradas. O erro de referência está sanado, B7 cabe na fatia do escritor único, e `7/7` pode identificar a fatia no registro. O laudo e a cópia sustentam **cinco caminhos alcançáveis na main descrita pelo laudo**. A incidência em produção e a identidade da main viva ficam [nao verificado]. `x_lei.txt:1` · `x_aval.txt:1` · `x_correcoes.txt:2` · `x_correcoes.txt:3` · `x_correcoes.txt:4` · `x_triagem.md:5`

### As três correções

1. **Referências de código.** A chamada da REGEN a `recalcular_fechamento_mes` fica em **`:274`**, dentro do `atomic` de `:264`. A `:276` é comentário. **`registro_batida.py:254`** confere como entrada do evento. Ele passa os dias da jornada em `:261`, chama o mesmo recálculo em `fechamento.py:2195` e, nesse ramo, agenda em **`:2216`**. Use `:274` onde a referência pretende apontar a chamada da REGEN. `app/ponto/portas/regen_exportada.py:264` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:276` · `app/ponto/registro_batida.py:254` · `app/ponto/registro_batida.py:261` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216`
2. **B7 dentro da fatia.** A correção se sustenta. O aval anterior separou o comando. O V2 responde à opção **(b)** e inclui expressamente a Pauta da 09 entre os cinco casos. Pelo rito vivo, o escopo do chat passa pela conferência da lei e do laudo. Aqui, o laudo sustenta o defeito e a lei permite obter o devido em memória preservando a GUARDA. A inclusão muda o encaixe do comando e preserva os três casos ao DP com o valor refeito junto do gravado. Registre em `PAUTA-09-TERCEIRO-LADO` **“B7 encaminhado à fatia do escritor único da lavra da PAR-PELO-TURNO. Devido em memória, gravado da 09 intacto.”** A precedência decorre da decisão expressa sobre esse ponto e da sua compatibilidade com as regras vivas. O aviso às 10:46 e a sequência de recebimento são relatados no anexo e ficam [nao verificado]. `x_aval_pauta_09.txt:1` · `x_aval.txt:1` · `x_correcoes.txt:3` · `CLAUDE.md:204` · `app/docs/PROMPTS.md:3730` · `app/docs/PROMPTS.md:3913` · `app/docs/BACKLOG.md:3335` · `app/ponto/services/fechamento.py:650`
3. **`7/7` como rótulo.** O nome canônico é `PAR-PELO-TURNO`. A cópia registra as seis fatias anteriores, e a convenção põe `k/N` fora da identidade. Pode-se registrar `7/7` como rótulo, com a ordem explícita **escritor único primeiro, HE por jornada e C9 oficial depois**. A gravação do novo rótulo na árvore viva fica [nao verificado]. `x_aval.txt:1` · `x_correcoes.txt:4` · `app/docs/BACKLOG.md:2160` · `app/docs/BACKLOG.md:3334` · `app/docs/PROMPTS.md:3848` · `.claude/skills/cura-e-selos/SKILL.md:49`

### Os cinco casos e o limite da cura

| Caso | O que a cópia e o laudo sustentam | O que cabe no V2 |
|---|---|---|
| **A1 · Crédito dobrado** | Duas fatias com vigências sobrepostas e sem célula podem admitir o mesmo par. Cada uma calcula e a composição concatena os períodos. O vetor do laudo dá 480 min para um par de 240 min. `x_triagem.md:9` · `app/ponto/services/fechamento.py:330` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:429` | Cabe impedir a dupla admissão no serviço pela autoridade existente. Alterar dados de escala ou vínculo, ou criar regra de desempate fora do pedido, exige `!`. `x_triagem.md:11` · `app/escala/alimentacao.py:281` · `CLAUDE.md:189` |
| **B1 · Dupla lavra do passivo** | Com plantio novo admitido em mensal aberto de competência entregue fora da GUARDA, a REGEN pode lavrar no `atomic` e a batida pode lavrar de novo após o commit. As 121 perguntas em 64 mensais são exposição informada. Dupla lavra efetiva e dobro da cifra em produção ficam [nao verificado]. `x_lei.txt:1` · `x_triagem.md:31` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/janelas.py:102` · `app/ponto/services/fechamento.py:2216` | Cabe coordenar **uma lavra por pessoa e competência no mesmo ato**, com Pauta, trilha e efeitos das demais janelas. O `--apply` fica vedado antes do pouso. Depois dele, plantar passivo em competência exportada ou tocar deliberadamente seu gravado ainda exige o `!` pertinente. `x_aval.txt:1` · `x_triagem.md:33` · `app/docs/BACKLOG.md:1806` · `CLAUDE.md:189` |
| **B3 · TXT recusado após aprovação** | Com matrícula de 11 dígitos e rubrica emitível, `zfill(10)` conserva o dígito extra. O POST carimba antes de montar e recusar a linha de 44 caracteres. `x_triagem.md:39` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:841` · `app/folha/export.py:273` · `app/folha/views.py:221` · `app/folha/views.py:244` | Cabe validar formato e presença de linhas antes do carimbo pela porta existente. O limite no cadastro tem item próprio, fechado sem obra na medição registrada. Reemissão histórica fica fora da fatia e retificação do gravado exportado exige `!`. `x_triagem.md:41` · `app/docs/BACKLOG.md:2181` · `CLAUDE.md:189` |
| **B7 · Pauta da 09 compara o pago consigo mesmo** | O comando lê o pago e pede `somente_leitura=True` sem `calcular_devido`. Na 09 entregue, a GUARDA devolve o mesmo gravado e a comparação cai em `sem_movimento`. `x_triagem.md:51` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` · `app/ponto/services/fechamento.py:766` | Cabe comparar o devido em memória pela versão pretendida, só para a Pauta, com o hash do gravado intacto. O laudo mostra que ligar `calcular_devido` sozinho ainda seleciona a versão de HE da 09. Relavrar a 09 ou editar motor fora dos três sítios exige `!`. Se a comparação exigir antecipar a implementação oficial de HE ou C9, a ampliação volta ao chat. `x_correcoes.txt:3` · `x_triagem.md:51` · `x_triagem.md:53` · `app/ponto/services/fechamento.py:650` · `app/docs/PROMPTS.md:3938` · `CLAUDE.md:189` |
| **B8 · Recálculo apaga aprovação** | No ramo aberto, o recálculo pode carregar o mensal sem trava e salvar a instância inteira depois de outra aprovação. O modelo aceita a instância antiga com status `aberto`. Na cópia, a aprovação individual também usa `save()` integral. A corrida em banco fica [nao verificado]. `x_triagem.md:55` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:502` | Cabe corrigir a concorrência no escritor existente e provar a preservação das cifras e da aprovação nos dois sentidos. Recompor carimbos no gravado exportado exige `!`. `x_aval.txt:1` · `x_triagem.md:57` · `CLAUDE.md:189` |

### Travas e próximo passo

**Reapontar as quatro travas é compatível com a regra viva.** Para INTERVALO-PRE-ASSINALADO-CONTRATO, FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, TOLERANCIA-SEM-LEITOR e PREVISTO-ZERADO-SEM-GUARDA, registre o pré-requisito de código e a fatia que o entrega. Havendo dependência real, vale `PUXA <obra> -> <pré-requisito>: <por que>`. Ordem de pouso ou arquivo comum, por si sós, permitem adiantar o passo elegível em cópia própria, preservados a ordem de pouso e os portões próprios. Isso inclui respeitar o recorte de **só leitura** da preparação da TOLERANCIA. Qual das quatro pode avançar agora fica [nao verificado]. `x_aval.txt:1` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `.claude/skills/fila-e-dossie/SKILL.md:35` · `.claude/skills/raias-e-pouso/SKILL.md:36` · `app/docs/PROMPTS.md:3677` · `app/docs/PROMPTS.md:3921` · `app/docs/CORTES.md:675`

**O limite literal** é guardar `f7b7d8cc0` sem pouso, recortar em cópia da main viva e preparar o mapa curto e a matriz dos cinco casos antes do construtor. Reabrir a candidata para construção ou pouso, abrir o construtor antes do dossiê, antecipar HE/C9, aplicar o passivo antes do pouso ou mexer no motor fora dos três sítios ultrapassa o aval. A lei escrita que resolver uma divergência orienta a correção e o registro. Lacuna real ou ampliação volta ao chat. `x_aval.txt:1` · `x_aval.txt:2` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:63` · `CLAUDE.md:222` · `app/docs/PROMPTS.md:3938`

**Notas de regras herdadas.** Seguem o dossiê completo de mão única, o censo, a matriz com população fixa e testes classificados, os REDs com mutante, a prova transacional, a inteira verde, o opus final, o B3 quando aplicável e a reconferência com recibo válido quando exigível. A L-113 mantém a relavra ordinária por fato novo fora da GUARDA, com trilha e aviso ao DP quando houver mudança. A 09 segue guardada. Estado dos portões, guarda material da candidata e execução dos atos ficam [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:34` · `.claude/skills/cura-e-selos/SKILL.md:38` · `.claude/skills/cura-e-selos/SKILL.md:50` · `app/docs/PROMPTS.md:3937` · `CLAUDE.md:223` · `app/docs/LEIS.md:160` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:671` · `app/ponto/services/fechamento.py:39`

## 17/12 10:55 · sessao e0443954b4c0 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: vermelho | proximo: Code completar os dublês dos dois módulos antigos, rodar a suíte e encaminhar ao opus | onde: app/folha/tests/test_os6_botao_do_dia.py:87

A lavra grava `folga_do_mes` em `tarefas_retencao` da própria data. A gaveta mostra “Definir a folga do mês no cadastro”, oferece o Plano do mês civil pelo portão existente e orienta o encaminhamento ao administrador quando o perfil não pode editar. Na linha mista, a resposta do colaborador fica na data em que é devida. [app/folha/fora_da_folha.py:284] [app/folha/retrato_folha.py:1054] [app/colaboradores/views.py:991]

Usei `cadastro_do_dia` pela carga de janela existente. Ele compartilha a apuração do defeito com `cadastro_do_dia_carregado`, que carrega um dia por chamada. Pelo código, uma lavra com candidatas acrescenta 2 a 3 consultas em lote, mais 1 para o LIMBO quando há folga indefinida. A verificação de `FolgaDia` ainda custa 1 consulta por vínculo 6x1 sem folga semanal e por mês civil, com cache na janela. Contagem em banco [nao verificado]. [app/escala/services/cadastro_realidade.py:186] [app/escala/alimentacao.py:107] [app/ponto/supra_juiz.py:190] [app/ponto/supra_juiz.py:221] [app/escala/models.py:1380] [app/chamados/services/limbo_folgas.py:214]

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Veredito por data, Plano do mês civil e referência ao LIMBO vivo | `app/folha/fora_da_folha.py:190`, `app/folha/portas_retencao.py:289` | `test_admin_recebe_plano_do_mes_civil_da_data` em `app/folha/tests/test_bo_deise_destrava.py:185` | Montagem do retrato em `app/folha/retrato_folha.py:1253` |
| Encaminhamento para DP sem edição | `app/folha/retrato_folha.py:1054` | `test_dp_recebe_encaminhamento_sem_link_de_edicao` em `app/folha/tests/test_bo_deise_destrava.py:210` | Portão em `app/colaboradores/views.py:991` e partial em `app/templates/folha/_retrato_o_que_fazer.html:93` |
| Resposta devida na linha mista | `app/folha/portas_retencao.py:259`, `app/folha/retrato_folha.py:1117` | `test_linha_mista_mantem_resposta_na_data_devida_quando_admin_pode_validar` em `app/folha/tests/test_bo_deise_destrava.py:219` | Gaveta em `app/colaboradores/views.py:1079` |
| Período parcial, falta de vínculo e LIMBO encerrado | `app/folha/fora_da_folha.py:192`, `app/folha/fora_da_folha.py:204` | `test_outras_indefinidas_mantem_portas_e_limbo_encerrado_fica_fora` em `app/folha/tests/test_bo_deise_destrava.py:229` | Portas da indefinida em `app/folha/portas_retencao.py:14` |
| Foto anterior à chave e relavra | `app/folha/portas_retencao.py:249`, `app/folha/retrato_folha.py:1122` | `test_foto_antiga_abre_com_fio_gravado_e_relavra_acrescenta_orientacao` em `app/folha/tests/test_bo_deise_destrava.py:243` | Lavrador em `app/folha/management/commands/lavrar_retrato_folha.py:77` |
| Abertura sem consultar cadastro, juiz, espelho ou motor para a orientação | `app/folha/retrato_folha.py:1042` | `test_abrir_le_a_orientacao_gravada_sem_cadastro_juiz_espelho_ou_motor` em `app/folha/tests/test_bo_deise_destrava.py:253` | Sonda em `app/folha/management/commands/sondar_botoes_do_retrato.py:69` |

**RED-CERTO.** Os seis testes novos passaram com a cura e falharam na base por falta da orientação na data ou da frase de resposta na linha mista. O mutante que apaga a chave derrubou os seis. Os testes executam a view registrada na URL e o comando de lavra, com persistência, cargas e renderização em memória. [app/folha/tests/test_bo_deise_destrava.py:34] [app/folha/tests/test_bo_deise_destrava.py:164] [app/folha/tests/test_bo_deise_destrava.py:185] [nao verificado]

A rodada sem banco teve 135 casos, com 123 aprovados, 4 pulados e 8 erros. Os erros estão em dois módulos antigos cujos dublês não fornecem a carga de cadastro. Em uma segunda execução, os 28 casos desses módulos passaram com o cadastro sem defeito fornecido em memória. Os dois arquivos ficam fora do recorte autorizado. Suíte com banco, HTML renderizado pelo Django e perfil DP na sombra [nao verificado]. [app/folha/fora_da_folha.py:203] [app/folha/tests/test_os6_botao_do_dia.py:87] [app/folha/tests/test_os6_fio_unico_sem_banco.py:130] [app/folha/tests/test_os6_fio_unico_sem_banco.py:526] [nao verificado]

### Mutantes rejeitados

**1. Chave não gravada.** Os seis testes perderam a orientação gravada ou a frase devida na linha mista. [app/folha/tests/test_bo_deise_destrava.py:185] [nao verificado]

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -281,10 +281,6 @@
             _data, _f, _acao = (_publicacao[k] for k in ('data', 'fio', 'acao'))
             _datas.append(_data)
             if com_motivos_por_dia:
-                dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
-                    _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
-                        dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
             if _f == 'nao_sei':
```

**2. Frase pelo fio mensal.** O teste da linha mista encontrou a frase de resposta na data da folga. [app/folha/tests/test_bo_deise_destrava.py:219] [nao verificado]

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1058,8 +1058,8 @@
                 planos.append(plano)
             else:
                 dias[data] = estado_da_data(data, 'sem_portao', rotulo=f'{DEFINIR_FOLGA_DO_MES}. {ENCAMINHAR_FOLGA}')
-        if folgas:
-            for data in sorted(datas_de_resposta_gravadas(linha, folgas)):
+        if folgas and fio == 'colab':
+            for data in sorted(folgas.keys() | datas_de_resposta_gravadas(linha, folgas)):
                 dias[data] = estado_da_data(data, 'sem_acao_exigivel', rotulo=DESTRAVA['colab'])
         if somente_estados:
             return [], dias
```

**3. Toda indefinida vira cadastro de folga.** O teste das demais causas encontrou Plano de Folgas no dia de ausência parcial. [app/folha/tests/test_bo_deise_destrava.py:235] [nao verificado]

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -189,8 +189,7 @@
 
 def _folgas_do_mes(colabs, por_colab):
     """Lê o mesmo cadastro de `cadastro_do_dia_carregado` com carga de janela."""
-    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida'
-                       and 'PARCIAL_SEM_PERIODO' not in (d.get('protestos') or ())]
+    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida']
                   for cid, (_, dias) in por_colab.items()}
     candidatas = {cid: dias for cid, dias in candidatas.items() if dias}
     if not candidatas:
@@ -201,8 +200,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = candidatas
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

**4. Link sem portão.** O teste de DP recebeu o link de edição. [app/folha/tests/test_bo_deise_destrava.py:214] [nao verificado]

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -1053,7 +1053,7 @@
             dias[data] = estado_da_data(data, 'sem_acao_exigivel')
         planos = []
         for data, plano in folgas.items():
-            if pode_abrir(plano['tela']):
+            if plano:
                 dias[data] = estado_da_data(data, 'com_botao', rotulo=DEFINIR_FOLGA_DO_MES)
                 planos.append(plano)
             else:
```

**5. Gaveta recalcula o veredito.** O teste de abertura interceptou a consulta de cadastro após a lavra. [app/folha/tests/test_bo_deise_destrava.py:253] [nao verificado]

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -248,11 +248,18 @@
 
 def folgas_do_mes_gravadas(linha):
     """Orientações de folga que chegaram do cadastro na lavra."""
+    from datetime import date
+    from ponto.management.commands.e6_oraculo import dono_da_divergencia
+    from ponto.supra_juiz import cadastro_do_dia_carregado
+
     folgas = {}
     for registro in linha.get('tarefas_retencao') or ():
-        folga = registro.get('folga_do_mes') or {}
-        if registro.get('data') and folga.get('dono_divergencia') == 'CADASTRO':
-            folgas[registro['data']] = folga['plano_folgas']
+        folga = registro.get('folga_do_mes')
+        if registro.get('data') and folga:
+            dia = date.fromisoformat(registro['data'])
+            insumo = cadastro_do_dia_carregado(linha['colab'], dia)
+            if dono_da_divergencia((), False, folga_nao_definida=insumo['folga_nao_definida']) == 'CADASTRO':
+                folgas[registro['data']] = folga['plano_folgas']
     return folgas
 
 
```

## 17/12 10:51 · sessao 48f8ea65afbc · - · - · origem=Ronald (tmux)

RESUMO: verde | proximo: registrar a fatia 7/7 com B7, fechar o dossiê e reapontar as travas antes do construtor | onde: app/docs/BACKLOG.md:3335

### Conferência das correções

- **REGEN.** A correção 1 confere. A chamada a `recalcular_fechamento_mes` dentro do `atomic` está em `app/ponto/portas/regen_exportada.py:274`. A linha 276 é comentário. `app/ponto/registro_batida.py:254` confere como entrada do evento. Ele chega ao recálculo em `app/ponto/services/fechamento.py:2195`, agendado pós-commit em `app/ponto/services/fechamento.py:2216`. `x_correcoes.txt:2` · `app/ponto/portas/regen_exportada.py:264` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:276` · `app/ponto/registro_batida.py:254`
- **B7 fica na 7/7.** A correção 2 se sustenta pela sequência fornecida. O aval de 14/12 pôs o comando em item próprio. Depois de advertido sobre esse ponto, Ronald respondeu à pergunta de lei no V2 e incluiu expressamente os cinco na mesma fatia. O aval de chat passa pela conferência de escopo da PARADA 3. Aqui a decisão posterior resolve o **encaixe daquele item**, conforme o escopo literal, sem criar lei nova nem conceder `!`. A correção exata do registro é **“PAUTA-09-TERCEIRO-LADO → PAR-PELO-TURNO, fatia 7/7. Comparação em memória, gravado da 09 intacto.”** A lista dos três casos ao DP continua devida pelo aval anterior. A hora e a sequência efetiva do chat, fora do relato fornecido, ficam [nao verificado]. `x_aval_pauta_09.txt:1` · `x_aval.txt:1` · `x_correcoes.txt:3` · `CLAUDE.md:208` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:140` · `app/docs/PROMPTS.md:3913` · `app/docs/BACKLOG.md:3335`

### Os cinco casos

A redação factual para o dossiê é **“cinco caminhos alcançáveis na main descrita pelo laudo”**. A cópia sustenta os mecanismos abaixo. A identidade Git da cópia e a incidência efetiva em produção ficam [nao verificado]. O dado raspado relata **121 perguntas em 64 mensais expostos** se o passivo for aplicado, zero no recorte de sobreposição sem célula e zero matrículas longas em 870. `x_triagem.md:5` · `x_lei.txt:1` [nao verificado]

| Caso | O que a cópia confirma | Até onde cabe a cura |
|---|---|---|
| **A1 · Crédito dobrado** | Sem célula, duas fatias podem admitir o mesmo par, apurá-lo separadamente e concatenar os períodos. O vetor do laudo dá **480 min para um par de 240 min**. `x_triagem.md:9` · `app/ponto/services/fechamento.py:278` · `app/ponto/services/fechamento.py:330` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:423` | Cabe impedir a segunda admissão no serviço pela autoridade existente. Alterar dado de escala ou vínculo, inventar critério de desempate ou retificar gravado exportado exige `!`. `app/ponto/services/fechamento.py:292` · `app/docs/BACKLOG.md:1549` · `CLAUDE.md:189` |
| **B1 · Dupla lavra do passivo** | Com plantio novo admitido em mensal aberto de competência entregue fora da GUARDA, a REGEN chama o escritor no ato e o evento da batida pode chamar o mesmo escritor após o commit. São duas lavras possíveis. Dobro do valor devido [nao verificado]. `x_triagem.md:31` · `app/ponto/janelas.py:102` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/services/fechamento.py:2195` | Cabe coordenar **uma lavra por pessoa e competência no mesmo ato**, com prova de commit e preservação da Pauta, da trilha e dos efeitos nas demais janelas. O `--apply` do passivo é vedado antes do pouso. Depois do pouso, o V2 por si só não dá o `!` para plantar em competência exportada ou tocar seu gravado. `x_aval.txt:1` · `x_triagem.md:33` · `app/docs/BACKLOG.md:1806` · `CLAUDE.md:189` |
| **B3 · TXT recusado depois de aprovar** | Com matrícula de 11 dígitos e rubrica emitível, `zfill(10)` conserva o dígito excedente. O POST carimba o lote antes de a validação recusar a linha de 44 caracteres. `x_triagem.md:39` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:36` · `app/folha/export.py:273` · `app/folha/views.py:221` · `app/folha/views.py:244` | Cabe validar o layout na porta existente antes do carimbo, incluindo a saída por arquivo vazio. O limite da matrícula no cadastro tem item próprio, fechado sem obra pela medição registrada. Retificar carimbos exportados ou reemitir TXT do acervo sai do recorte. `app/folha/views.py:237` · `app/docs/BACKLOG.md:2181` · `CLAUDE.md:189` |
| **B7 · Pauta da 09 compara o pago consigo mesmo** | O comando lê o pago e pede `somente_leitura=True` sem `calcular_devido`. Para a 09 entregue e guardada, recebe o gravado e cai em `sem_movimento`. `x_triagem.md:51` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` · `app/ponto/services/fechamento.py:766` | Cabe calcular o devido em memória e usar a versão pretendida só nessa comparação. `calcular_devido=True` permite ler além do gravado, mas por si só não seleciona essa versão. Relavrar a 09, afrouxar a GUARDA ou editar motor fora da lista exige `!`. `x_correcoes.txt:3` · `x_triagem.md:53` · `app/ponto/services/fechamento.py:650` · `app/docs/LEIS.md:161` · `CLAUDE.md:189` |
| **B8 · Recálculo apaga aprovação** | No ramo aberto, o recálculo lê o mensal sem trava de linha e salva a instância inteira. Se a aprovação entrar nesse intervalo, a guarda do modelo aceita o `save()` da instância antiga como `aberto`. Na cópia, a aprovação individual também faz `save()` integral. A releitura sob trava descrita no laudo é da candidata. A corrida em banco fica [nao verificado]. `x_triagem.md:55` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:496` | Cabe corrigir a concorrência no escritor existente e provar os dois sentidos, preservando aprovação, cifras e a recusa da segunda aprovação. Restaurar carimbos já perdidos em gravado exportado exige `!`. `x_triagem.md:57` · `app/ponto/models.py:502` · `CLAUDE.md:189` |

### Limite literal e as quatro travas

- **O V2 manda** guardar `f7b7d8cc0` sem pouso, recortar sobre a main viva com o nome canônico e a fatia `7/7` no registro, e preparar mapa curto e matriz da classe antes do construtor. HE por jornada e C9 oficial ficam para a fatia seguinte. Pousar a candidata, antecipar HE/C9, aplicar o passivo antes do pouso da 7/7 ou editar motor fora dos três sítios ultrapassa o aval. A lista é da base `309f5bca4`. Linha fora dela pede `!` próprio. `x_aval.txt:1` · `x_correcoes.txt:3` · `app/docs/PROMPTS.md:3938` · `app/docs/RELATO.md:8112` · `CLAUDE.md:189`
- **Reapontar as quatro travas cabe no rito.** Para INTERVALO-PRE-ASSINALADO-CONTRATO, FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO, TOLERANCIA-SEM-LEITOR e PREVISTO-ZERADO-SEM-GUARDA, registre qual contrato de código exige a lavra ou a HE por jornada, com `arquivo:linha`. Onde houver só ordem ou arquivo em comum, pode andar o passo independente em cópia própria, respeitada a ordem de pouso e os portões próprios. O BACKLOG registra espera de árvore para INTERVALO, uma preparação só de leitura para TOLERANCIA e um saldo de aprovação para PREVISTO. Qual das quatro tem **apenas** trava de ordem ou arquivo em comum na árvore viva fica [nao verificado]. `x_aval.txt:1` · `.claude/skills/paradas-e-avais/SKILL.md:40` · `.claude/skills/fila-e-dossie/SKILL.md:35` · `app/docs/PROMPTS.md:3677` · `app/docs/PROMPTS.md:3732` · `app/docs/CORTES.md:675` · `app/docs/BACKLOG.md:2896` · `app/docs/BACKLOG.md:3361` · `app/docs/BACKLOG.md:1530`
- **Notas de regra viva.** A fatia é mão única. Continuam exigíveis o dossiê completo, a matriz de população fixa, a prova transacional, os portões de pouso e, quando exigível, a reconferência verde pelo wrapper com recibo válido ou dispensa literal. A L-113 mantém a relavra ordinária por fato novo fora da GUARDA, com trilha e aviso ao DP quando o gravado muda. A 09 segue guardada. O estado da candidata, dos portões e dos recibos fica [nao verificado]. `CLAUDE.md:159` · `CLAUDE.md:171` · `CLAUDE.md:223` · `.claude/skills/fila-e-dossie/SKILL.md:34` · `app/docs/PROMPTS.md:3937` · `app/docs/LEIS.md:160` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:671`

## 17/12 10:51 · sessao 4c44dd323aeb · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | andam ja 1 | proximo: preparar a renumeracao da 0079 da FOLHA sobre a 0080 da copia | onde: app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6

| Obra | O que precisa da PAR e tipo da trava | Outras travas vivas | Veredito | Texto exato para `travada por` |
|---|---|---|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | **(a) 1/7**, HE por jornada e C9 oficial no 12x36 atual. A INTERVALO usa o par julgado e assume a dedução da pausa cadastrada e a escrita da intra, inclusive os casos 12, 14 e 15. A cópia já passa `dia_jornada` ao cálculo e soma as pausas julgadas, mas o motor ainda deixa a flag `intervalo_indenizavel` fora da decisão. **2/7** só para a parte que precisar do C9 oficial em Partido e Comercial. `x_backlog.md:3,5,7` `app/ponto/motor_calculo_v2.py:925,2145,2742` | Medir **540/0/540** na main nova antes do construtor. Se falhar, o dono é a PAR, em fatia própria de atribuição, ou a lista ao DP. Número dessa fatia e resultado da medida [nao verificado]. Conferir o `!` nos trechos de motor da base nova e medir o DIFF da comp. 11 na sombra. O B3 c5p foi superado e o caso 15 já tem lei, **I 0/0/30**. `x_proximos.md:2–4` `app/docs/PROMPTS.md:3916` `app/docs/RELATO.md:256` `app/docs/LEIS.md:154` `x_backlog.md:5` | **Espera a fatia 1/7.** Na retomada, medir a troca de vínculo e refazer o escopo dos casos 12, 14 e 15 sobre a main nova. `x_proximos.md:2–3` | `PAR-PELO-TURNO 1/7 (HE por jornada/C9 no 12x36); medir 540/0/540 antes do construtor, conferir ! do motor e DIFF comp. 11. C9 oficial em Partido/Comercial, se exigido, espera 2/7.` |
| FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | **Nenhuma fatia para avançar a c92. (b)** A sombra foi cedida à PAR e o DIFF ficou para a base nova. **(c)** Os arquivos apontados são `app/ponto/services/fechamento.py` e `app/ponto/motor_calculo_v2.py`. Fechamento é comum à lavra e à projeção. Identidade dos trechos da c92 [nao verificado]. Motor é comum à base do DIFF, e o corte da FOLHA deixou a cura do motor com FERIADO-L097-MOTOR. **(a) 7/7** para aplicar o passivo. `x_proximos.md:145–146` `app/docs/RELATO.md:2172,3779` `app/ponto/services/fechamento.py:2145` `x_aval.txt:1` | Renumerar `0079_fechamentomensal_projecao_lavrada` depois de ORIGEM-DISPUTA-S84-RETRO. A cópia já tem a `0080` dependente da `0079` da ORIGEM. Conferir também a `0046` de Escala e pousar com `migrate`. Faltam DIFF na sombra por ID de evento, verificador, inteira, opus final e APROVA-DIFF para o B3 do merge. A espera pessoal do c25 foi superada. `x_proximos.md:103,121,136,144–146` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6` `app/docs/RELATO.md:194,5120,5438` | **Anda já.** Preparar a renumeração e conferir as dependências das duas migrations para remontar a c92. **A aplicação do passivo espera a 7/7.** `x_proximos.md:103,121` `x_aval.txt:1` | `Renumerar ponto 0079 apos ORIGEM-DISPUTA-S84-RETRO; conferir escala 0046; DIFF por evento na sombra, verificador, inteira, opus final/APROVA-DIFF e B3 do merge com migrate. Aplicar passivo so apos PAR 7/7.` |
| TOLERANCIA-SEM-LEITOR | **(a) 1/7** para integrar o dia julgado e as pontas de HE publicados no 12x36. O p31 entra como caso de teste. Caso 13, `08:09 E`, **0 × 9 min** de atraso, e a ligação de `Sindicato.tolerancia_marcacao_min` e `tolerancia_dia_min` a `regua_para` pertencem à TOLERANCIA. Na cópia, os campos existem e o motor ainda usa constante. A mesma publicação oficial em Partido e Comercial é **2/7**, se exigida nessa frente. `x_backlog.md:2–3,7` `x_proximos.md:149–150` `app/core/models.py:59` `app/core/regua_cct.py:72,297` `app/ponto/motor_calculo_v2.py:2259` | A valoração da pausa depende da INTERVALO. Seguem a conferência dos pontos de motor pelo `!`, as cinco divergências encaminhadas a Ronald e o DIFF da comp. 11 por colaborador, dia e rubrica. Linhas nominais da medida **4/6/8**, de **2–8 min**, [nao verificado]. `x_proximos.md:149–153` `app/docs/PROMPTS.md:3921` `app/docs/RELATO.md:5979` | **Espera a fatia 1/7** para o construtor. A preparação de leitura anda já: conferir os seis REDs da v2 e preparar o caso 13 com os dois cadastros de teste. `x_proximos.md:149–153` `app/docs/BACKLOG.md:1843,3361` | `PAR-PELO-TURNO 1/7 (dia julgado e pontas publicadas); INTERVALO na valoracao da pausa; conferir ! do motor e divergencias da v2; matriz nominal e DIFF comp. 11.` |
| PREVISTO-ZERADO-SEM-GUARDA | **(a) 7/7**, para integrar a guarda ao escritor único da competência. O `post_save` de vínculo chama `invalidar_previsto`, que zera `previsto_em` e avança `atualizado_em` sem consultar a guarda. A PREVISTO conserva a prova e a cura residual dos invalidadores e das portas administrativas, inclusive `reabrir_periodo` e retorno parcial. `x_backlog.md:1,6` `app/escala/signals.py:137` `app/ponto/services/fechamento.py:1738,1758,1954,2007` | Seguem **DESLIGADO-PORTA-DO-CHAMADO** e a remontagem sobre a **FOLHA** certificada, com `fechamento.py` em comum. Trechos coincidentes com a candidata atual da FOLHA [nao verificado]. O anexo cita “outras quatro” sem enumerá-las nessa linha. Restaurar o gravado da 09 exige `!` de Ronald. O PRONTO exige RED, mutante e hash da 09 estável após editar vínculo. `x_proximos.md:256,285` `app/docs/RELATO.md:4332` `app/docs/BACKLOG.md:1530–1531` | **Espera a fatia 7/7** e as demais travas da c12. A leitura anda já: conferir o brief e preparar a prova vínculo × entrega pelas portas reais, para reapurar o saldo sobre o escritor que pousar. `x_previsto_c12.md:1` `app/escala/signals.py:137` `app/folha/export.py:599,700` | `PAR-PELO-TURNO 7/7 (escritor da competencia); DESLIGADO-PORTA-DO-CHAMADO, FOLHA-ONLINE certificada e demais pousos citados no PROXIMO c12; RED/mutante e hash 09 estavel. Restaurar 09 so com ! Ronald.` |

**Dono da sobreposição.** A **PAR 7/7** é a única dona da preservação da aprovação na lavra, inclusive da correção do `save()` inteiro de `aprovar` quando ele regrava os carimbos. A PREVISTO mantém a prova de regressão e o veto à escrita administrativa em competência guardada, incluindo a reabertura e o retorno parcial. O aval mantém com a 7/7 os cinco casos da lavra, inclusive a recusa de layout após a aprovação e a Pauta 09 comparando o pago consigo mesmo. A leitura do TXT pela lavra publicada é a entrega posterior da 3/7. `x_aval.txt:1` `x_backlog.md:1,6,9,12` `app/docs/RELATO.md:5` `app/ponto/services/fechamento.py:1370,1602,1755`

O recorte segue **7/7 → 1/7** sobre a main viva, com a candidata `f7b7d8cc0` guardada. O veto à aplicação do passivo antes da 7/7 cobre **121 perguntas em 64 mensais entregues**, segundo o aval. Identidade Git da cópia e efeitos em produção além do dado raspado [nao verificado]. `x_aval.txt:1` `x_backlog.md:3,6`

## 17/12 10:51 · sessao ec4fd56d0d1c · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: tornar consistente a leitura do catálogo e dos vínculos | onde: app/escala/views.py:149

## BLOQUEIO

1. **Um cadastro concorrente pode derrubar a busca textual da lista e do fragmento.** A view materializa o catálogo e só depois carrega os vínculos do dia. Se um tipo novo e seu vínculo vigente forem gravados entre essas leituras, a pessoa entra no recorte com um ID ausente de `textos`. O acesso `textos[p['escala'].pk]` lança `KeyError`. A lista e o fragmento compartilham esse caminho. O JSON monta `textos` a partir dos tipos dos próprios vínculos carregados e escapa desse caso. As duas gravações têm portas normais na árvore. Ocorrência na frota [nao verificado]. `app/escala/views.py:114` · `app/escala/views.py:136` · `app/escala/views.py:146` · `app/escala/views.py:188` · `app/escala/views.py:229` · `app/escala/services/cadastro_tipo.py:309` · `app/colaboradores/services/vinculo.py:289`.

## O que virou cada bloqueio da c4b

- **Dia inválido cadastrado normalmente — fechado nas portas com `save()`.** A c5 barra inteiro fora de `0..6` e texto não numérico em qualquer ciclo, reaproveitando o parser do modelo. O teste exige a mensagem, a ausência da raiz recusada e a busca textual funcionando para outra escala em HTML e JSON. Um registro antigo ou gravado por fora do `save()` ainda pode disparar o `IndexError`. O brief relata 407 tipos, zero nomes que quebram e zero dias fora da faixa na medição informada. Abrangência da medição sobre CSV com texto [nao verificado]. `app/escala/models.py:410` · `app/escala/models.py:433` · `app/escala/models.py:837` · `app/escala/models.py:934` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:269` · `x_8_brief_c5.md:8`.
- **Contador novo antes do *settle* — fechado pelo teste.** A sonda clica no link recém-inserido em `htmx:afterSwap`, deixa o evento chegar à delegação e só então cancela a navegação no `document`. O teste exige que A siga aberta e guardada e que o clique ainda esteja sem o handler do HTMX. O RED fornecido registra a queda do m01 nesse teste. `app/templates/escala/tipos_lista.html:108` · `app/escala/tests/test_o122_etapa2_clique.py:87` · `app/escala/tests/test_o122_etapa2_clique.py:201` · `x_9_red.txt:2`.
- **Item 5 da fila c4b — fechado.** O teste do JSON textual compara um tipo personalizado com quatro, verifica as pessoas retornadas e permite no máximo uma consulta adicional à tabela de blocos. O RED registra a queda do m15 ao retirar o *prefetch*. `app/escala/views.py:136` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:397` · `x_9_red.txt:1`.

## Conferência da tela

| Ponto | Veredito |
|---|---|
| **Quem produz e quem lê** | `_pessoas_por_tipo` agrupa as pessoas em memória. A view tira `uso` pelo comprimento de cada grupo e entrega esses grupos ao painel. O fragmento usa a mesma view, e o JSON chama o mesmo agrupador e conta as linhas que serializa. O template lê os contadores e as pessoas. A oferta da lixeira lê `editavel`, `tem_vinculo` e `tem_filha`. A exclusão grava pelo `delete()`. Sobram os dois `COUNT`s cadastrais da exclusão e a consulta de vigência do quadro DP, com finalidades próprias. A memória visual grava em `localStorage`. `app/escala/views.py:153` · `app/escala/views.py:188` · `app/escala/views.py:254` · `app/escala/views.py:269` · `app/escala/views.py:311` · `app/templates/escala/_tipos_resultado.html:23` · `app/templates/escala/_tipos_resultado.html:49` · `app/templates/escala/_tipos_resultado.html:76` · `app/templates/escala/tipos_lista.html:114` · `app/escala/services/cadastro_tipo.py:415`. |
| **Universo** | Entra uma pessoa por vínculo decidido no dia, inclusive afastado ou desligado se ainda houver vínculo válido. O desligamento fecha os ativos já começados e o último dia conta. Um vínculo futuro já cadastrado pode sobreviver ao desligamento e só passa a valer ao começar. Sem vínculo decidido, a pessoa fica fora. Entre dois vínculos, ganha a geradora válida da célula. Geradora futura, encerrada antes do dia ou de outra pessoa deixa o dia sem vínculo, mesmo com concorrente. Sem geradora, vence o maior par `(ativa, data_inicio)` entre os vigentes. Uma célula ainda pode dar autoridade a uma geradora inativa sem fim, pela regra existente. `app/escala/views.py:114` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:213` · `app/escala/alimentacao.py:281` · `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853` · `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:151`. |
| **Filtro** | Praça **E** posto recortam o vínculo escolhido. Posto inexistente ou malformado zera as pessoas e aparece pelo valor recebido no chip. Vazio ou `todos` desliga o posto. `q` só com espaços é descartado. O texto usa trecho contínuo em maiúsculas, preserva acentos e trata aspas literalmente. Pode casar nome, CPF ou texto da escala. O JS antigo removia acentos e aceitava termos separados. Um ou dois dígitos ASCII até 23 ativam exclusivamente a faixa do início, com a mesma regra horária do JS. `app/core/filtro.py:68` · `app/core/filtro.py:159` · `app/core/filtro.py:232` · `app/escala/views.py:95` · `app/escala/views.py:124` · `app/static/js/hasner-filter.js:4`. |
| **Partial compartilhado** | `_filtro_campos.html` chega via `_filtro_universal.html` ao Plano, ao drawer do Holerite e ao Retrato da Folha. Só o Plano fornece as chaves novas. Os demais seguem pelos ramos padrão de faixa, seletor de escala e rótulo. Comparação do HTML byte a byte [nao verificado]. `app/templates/core/_filtro_universal.html:22` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/templates/core/_filtro_campos.html:101` · `app/templates/escala/tipos_lista.html:71` · `app/escala/views.py:221` · `app/templates/holerite/_drawer_celula.html:49` · `app/holerite/views.py:457` · `app/templates/folha/retrato_folha.html:50` · `app/folha/views_retrato.py:298`. |
| **JS e IDs removidos** | Zero leitores executáveis encontrados no wizard, em static, nos testes ou em outra casca para as funções e IDs retirados. Os selos antigos ainda leem `form-raiz-*` e `filho-row-*`, ambos presentes. A memória continua com a chave antiga. A faixa horária continua no `q` global. Saíram a busca dentro do grupo e o clique genérico na linha. O `q` global destaca as correspondências, e “Só em uso” retira linhas sem uso no recorte. `x_1_diff.txt:1` · `x_2_brief.md:13` · `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/_tipos_resultado.html:31` · `app/templates/escala/tipos_lista.html:89` · `app/escala/views.py:130` · `app/escala/views.py:162`. |
| **Gestos** | Com HTMX, o contador abre o painel e repõe os estados aberto e fechado. Lápis e `+` na raiz abrem o wizard e interrompem a propagação. A lixeira está na linha da filha, fora de `summary`, com diálogo da casa. Sem JS, `details` abre nativamente, contador e lápis navegam pelo `href`, `+` fica inerte e a lixeira vai direto ao GET de exclusão. O teste antes do *settle* prova a preservação do grupo e da memória naquele instante. A navegação real nesse intervalo e os quatro gestos com JS desligado em Chromium [nao verificado]. `app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:49` · `app/templates/escala/tipos_lista.html:106` · `app/escala/tests/test_o122_etapa2_clique.py:92`. |
| **Permissão e dados** | Para usuário autenticado sem `ver_escalas`, lista e JSON comuns retornam 302 e o fragmento retorna 204 com aviso. A rota existe na casca de UI e fica fora da casca core. O JSON ganha o **posto do vínculo**. O painel HTML entrega ID, nome, matrícula, empresa e posto. O CPF cadastrado serve à busca, sem campo próprio na saída. Um CPF digitado em `q` pode voltar no input, no chip e nas URLs dos contadores. `app/escala/views.py:181` · `app/escala/views.py:267` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:425` · `app/templates/escala/_tipos_resultado.html:81` · `app/templates/core/_filtro_ativos.html:14` · `app/templates/core/_filtro_campos.html:106`. |
| **Custo e ciclo** | Teto de consultas de dados, excluída a casca: **7** na lista ou fragmento, **8** na lista DP e **5** no JSON. O `q` textual acrescenta até **1** ao JSON para os blocos, e zero à lista e ao fragmento. Mesmo o JSON de um único tipo carrega todos os colaboradores. A memória cresce com colaboradores, células do dia, vínculos, postos e, conforme a leitura, catálogo, blocos e textos. Pico em bytes e SQL observado na frota inteira [nao verificado]. Um ciclo de pais fica fora da travessia iniciada em pais nulos. Seus tipos podem sumir da árvore e suas pessoas ainda entrar no total. `app/escala/views.py:114` · `app/escala/views.py:136` · `app/escala/views.py:162` · `app/escala/views.py:188` · `app/escala/views.py:225` · `app/escala/views.py:254` · `app/escala/alimentacao.py:332` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:345`. |

## Portas de `TipoEscala` e selos

- **Passam por `clean()`:** wizard de criação e edição, serviço chamado pela correção de folgas, admin, cópia, derivação automática e reclassificação de base, inclusive com `update_fields`. Todos chegam ao `save()` com `full_clean()`. O preview apenas monta um objeto em memória. O `bulk_create` do teste de hierarquia demonstra uma via fora do `save()`. `update`, `bulk_update` e a carga bruta de fixtures também contornam a validação do modelo. Nas portas de aplicação localizadas, zero gravações diretas do CSV por essas vias. Fixture ou semente com valor inválido efetivamente carregada [nao verificado]. `app/escala/urls.py:26` · `app/escala/views_wizard.py:98` · `app/escala/views_wizard.py:226` · `app/chamados/services/limbo_folgas.py:92` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/services/cadastro_tipo.py:393` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/models.py:934` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:331`.
- **Compatibilidade observável:** espaços e vírgula final com dias válidos passam no cadastro. Um ciclo não semanal aceita campo vazio ou CSV válido, inclusive se trazido da origem na cópia. Um valor antigo inválido, mesmo sem uso naquele ciclo, passa a barrar edição, cópia e reclassificação até ser corrigido. O wizard de edição devolve esse campo em input oculto. Cadastro legítimo existente atingido na frota [nao verificado]. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/services/cadastro_tipo.py:406` · `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:275`.
- **Os REDs da c5 mordem:** m01 no estado do grupo antes do *settle*, m13 nos limites `-1` e `7`, m14 no texto inválido, m15 no custo de blocos. O teste do wizard também exige o toast de erro e a ausência da gravação. No m13, a busca final tem um `ERROR` adicional relatado. Traceback e assert exato de cada execução [nao verificado]. `app/escala/tests/test_o122_etapa2_clique.py:201` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:35` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:285` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:397` · `x_9_red.txt:1`.
- **Restante da bateria:** m02–m05 cobrem grupo fechado, recarga, filtro e painel ausente sem clique. m06–m09 cobrem início, faixa, prioridade numérica e nome canônico. m10–m12 cobrem praça cumulativa e virada local nas duas portas. Os demais testes do diff têm asserts para vigência e geradora, paridade das três leituras, busca e destaque, lixeira, custo, permissão e URL do contador. RED isolado de cada um contra a base, pelo assert pretendido [nao verificado]. **Mutante que faltou:** trocar a leitura consistente por um catálogo que omite o tipo de um vínculo já visível, para prender o bloqueio acima. A bateria de cadastro também deixa descoberto um registro inválido já presente via carga bruta. `x_9_red.txt:1` · `app/escala/tests/test_escala_roster.py:49` · `app/escala/tests/test_o122_etapa2_clique.py:194` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:114` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:328` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:443` · `app/escala/views.py:146`.

## FILA

A leitura diária usa uma só juíza e recebe o dia local na borda. O contador e o painel atendem L1 no mesmo recorte, sujeito ao bloqueio de leitura concorrente. O aplicador de L6 é o da casa, com a interpretação horária prevista no pedido c3. O diálogo da casa atende L8. L5 acima de um segundo [nao verificado]. `app/escala/alimentacao.py:362` · `app/escala/views.py:129` · `app/escala/views.py:185` · `app/escala/views.py:194` · `app/escala/views.py:271` · `app/templates/core/_dialogo.html:223` · `x_2_brief.md:15`.

1. **L2 e L4.** A lixeira e a porta derivam elegibilidade separadamente. Quem só lê ainda vê controles de escrita, e a filha de sistema ainda oferece lápis que recebe 400. `app/escala/views.py:188` · `app/escala/views.py:302` · `app/escala/views_wizard.py:63` · `app/templates/escala/_tipos_resultado.html:37`.
2. **Sem JS.** `+` inerte e lixeira com exclusão direta por GET, herdados da base. `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:49` · `app/escala/views.py:302` · `x_7_laudo_c4b.md:13`.
3. **L7 e L10.** Legenda embarcada e emojis de lua, cópia e lixeira. `app/docs/LEIS-UI.md:77` · `app/docs/LEIS-UI.md:120` · `app/templates/escala/_tipos_resultado.html:42` · `app/templates/escala/_tipos_resultado.html:48` · `app/templates/escala/_tipos_resultado.html:64`.
4. **Relógio legado do desvínculo.** A ação ainda chama `datetime.date.today()`. `app/escala/views.py:415`.
5. **Dois leitores do CSV semanal.** Cadastro e rótulo aceitam vírgula sobrando. `eh_dia_trabalho()` ainda tenta `int('')` e falha nessa entrada, e o teste novo cobre cadastro e busca. Só vírgulas também passam pelo teste de preenchimento do `clean()`. Ambos os comportamentos já existiam na base. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/models.py:967` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:275` · `x_6_delta_c5.txt:1`.
6. **Derivação paralela do rótulo personalizado.** Sem blocos legados, o rótulo pode mostrar dias e horários de `horarios_por_dia` que a busca por `nome_canonico()` deixa de fora. A busca da base já lia `nome_canonico()`, e o selo novo exercita o caminho com bloco legado. `app/escala/models.py:449` · `app/escala/models.py:495` · `app/escala/views.py:95` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:252` · `x_1_diff.txt:1`.

A sombra informa **5 pessoas e 5 tipos com contagem alterada**. Identidades, direção e causa de cada diferença [nao verificado]. O anexo relata **1.587 testes verdes** na candidata. A conferência ficou em leitura, sem executar a suíte nem alterar arquivos. A cópia veio sem `.git`, portanto a confirmação independente do HEAD pedido fica [nao verificado]. `x_4_medida.txt:3` · `x_9_red.txt:1`. [nao verificado]

## 17/12 10:49 · sessao e78b199119bf · O155 · leitura · origem=Code

RESUMO: achado | proximo: abrir cura e selo O155 no escritor do mensal | onde: app/ponto/services/fechamento.py:1292

### 1. O que o código explica

Usei **Δ = dias_previstos gravado − dias com `CelulaDia.trabalha is True`**, na janela inteira de cada empresa. `recalcular_fechamento_mes` grava a quantidade de dias que a grade classifica como `trabalho` ou `ausencia`. `grade_da_celula` aplica a borda do vínculo, prefere o `tipo_dia` da ata e consulta o bit da célula como fallback quando a ata não tem tipo. O corte O155 manda usar o bit da célula para esse contador. `app/ponto/services/fechamento.py:1292`, `app/ponto/services/fechamento.py:1330`, `app/escala/services/leitor_celula.py:517`, `app/docs/BACKLOG.md:1601`

| Parcela medida | 09/26 | 10/26 | 11/26 | Função e lei |
|---|---:|---:|---:|---|
| Férias aprovadas | +245 | +266 | +186 | `_marcar_ausencias` dá o tipo `ausencia` mesmo em folga, pela precedência do dia. O mensal soma 1 onde o bit soma 0. A cobertura aprovada sustenta o rótulo e o O155 decide o contador. `x_medida.txt:1`, `app/escala/utils.py:1328`, `app/ponto/precedencia.py:46`, `app/docs/BACKLOG.md:1601` |
| Afastamento aprovado | +28 | +238 | +246 | Mesma passagem por `ausencia`. A L-089 restringe o efeito de abono ou desconto ao dia previsto de trabalho. A soma de 1 no contador vem do filtro do mensal. `x_medida.txt:1`, `app/escala/utils.py:1342`, `app/ponto/services/fechamento.py:1292`, `app/docs/LEIS.md:123` |
| Outra ausência aprovada | +116 | +43 | +73 | Mesma passagem por `ausencia`, inclusive quando a cobertura é parcial. `cobertura_ausencia_periodo(..., para="folha")` seleciona cobertura aprovada atual. A sonda usa essa cobertura para rotular a parcela. O ato histórico que gerou a ata fica [nao verificado]. `x_medida.txt:1`, `app/ponto/turnos.py:2608`, `app/ponto/turnos.py:2876`, `app/escala/utils.py:1342` |
| Falta aprovada | −142 | −116 | −138 | `_marcar_ausencias` dá o tipo `falta` em dia de trabalho, e o filtro do mensal deixa esse dia de fora. A célula com bit `True` continua valendo 1 para o O155. L-039 e L-088 sustentam a falta decidida e seu desconto, enquanto o O155 sustenta o dia previsto. `x_medida.txt:1`, `app/escala/utils.py:1328`, `app/ponto/services/fechamento.py:1292`, `app/docs/LEIS.md:89`, `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:1601` |
| Antes da admissão | −4 | −10 | −28 | `_fora` pode classificar o dia anterior à admissão como `fora_vinculo` quando falta fato lavrado. O mensal soma 0 e a célula com bit `True` soma 1. A borda está no leitor. A autoridade do contador está na L-020 e no O155. `x_medida.txt:1`, `app/escala/services/leitor_celula.py:60`, `app/escala/services/leitor_celula.py:520`, `app/docs/LEIS.md:71`, `app/docs/BACKLOG.md:1601` |
| Borda da demissão | −265 | −938 | −480 | `_fora` aplica a borda no dia da demissão sem fato lavrado e trata o pós-demissão pelo estado de desligamento e pelas batidas apuráveis. `fora_vinculo` fica fora da soma do mensal. A regra da borda está nesse leitor, e o O155 manda contar o bit na janela comum. A correção cadastral de cada célula da borda fica [nao verificado]. `x_medida.txt:1`, `app/escala/services/leitor_celula.py:38`, `app/escala/services/leitor_celula.py:520`, `app/ponto/services/fechamento.py:1292`, `app/docs/BACKLOG.md:1601` |

Os sinais da tabela são das **parcelas**. Em setembro, por exemplo, há +1 dia de férias em fechamento com Δ negativo e −21 dias de borda de demissão em fechamentos com Δ positivo. A cauda depois de ontem ficou vazia entre os 522 divergentes. O teto pertence ao espelho de período exato e ao cartão. A comparação da sonda e a fórmula mensal usam a janela inteira da empresa. A data da rodada fica [nao verificado]. `x_medida.txt:1`, `app/ponto/services/espelho.py:1286`, `app/relatorios/cartao_pela_celula.py:37`, `app/folha/export.py:329`, `app/docs/LEIS.md:125`

### 2. O que sobra por competência

Cada valor entre parênteses é o número de **linhas do mensal** naquela parcela. Pessoas podem se repetir entre parcelas e entre competências. Os dias abaixo são assinados e podem se compensar. `x_medida.txt:1`

| Competência | `outro_delta_grade_celula` | `saldo_sem_atribuicao` | `saldo_sem_carimbo` | `celula_nascida_apos_carimbo` |
|---|---:|---:|---:|---:|
| 09/26 · guardada | +87 (8), −24 (4) | +35 (6), −15 (4) | +24 (3), −1 (1) | 0 · `x_medida.txt:1` |
| 10/26 · sem TXT vigente | +81 (8), −20 (5) | +21 (2) | 0 | 0 · `x_medida.txt:1` |
| 11/26 · sem TXT vigente | +74 (7), −23 (8) | +9 (1) | 0 | −17 (1) · `x_medida.txt:1` |

- **`outro_delta_grade_celula` já é diferença de critério na leitura atual.** O sítio é `grade_da_celula`, que prefere o tipo lavrado, seguido pelo filtro `trabalho/ausencia` do mensal. Uma ata `trabalho` sobre bit `False` ou `None` dá +1. Uma ata `folga` sobre bit `True` dá −1. Os pares concretos que compõem cada subtotal ficam [nao verificado]. A classificação do contador pode divergir mesmo após recalcular. `app/escala/services/leitor_celula.py:520`, `app/ponto/services/fechamento.py:1292`, `x_medida.txt:1`
- **Os dois `saldo_sem_*` são diferenças contra uma base reconstruída pela sonda.** Com carimbo, ela retira as células nascidas depois e usa as atas atuais das restantes. Sem carimbo, falta a referência temporal. Há rotas de ausência e justificativa que invalidam `derivado_em` sem recalcular, enquanto `fechamento_lido` deriva em memória fora da guarda. Em setembro, a guarda preserva o gravado e a leitura padrão o devolve. Qual rota aconteceu em cada linha e se o gravado ficou para trás ficam [nao verificado]. `x_medida.txt:1`, `app/ponto/services/fechamento.py:766`, `app/ponto/services/fechamento.py:1963`, `app/ponto/services/fechamento.py:2007`, `app/ponto/services/fechamento.py:2104`
- **Em novembro, os −17 dias de células nascidas depois estão numa única linha**, junto de +9 sem atribuição e −9 de borda. `gerada_em` data a criação. `regenerada_em`, `editada_em` e `julgada_em` registram outros atos. A sonda comparou a criação com `previsto_em` ou, na falta dele, `derivado_em`. O valor que um recálculo retornaria nessa linha e a ata da época ficam [nao verificado]. `x_medida.txt:1`, `app/escala/models.py:1841`, `app/escala/models.py:1857`, `app/escala/models.py:1884`, `app/ponto/models.py:457`

### 3. Entrada de Obra

**Já faz?** O25 já usa DIO e início da escala no piso, sem elevar o início pela primeira batida. O escritor ainda diverge do O155. O contraexemplo é uma folga corretamente cadastrada com ausência corretamente lavrada. A classificação do dia pode estar certa e o contador ainda somar 1 onde a célula soma 0. `app/ponto/services/espelho.py:17`, `app/docs/CORTES.md:359`, `app/ponto/services/fechamento.py:1292`, `app/docs/BACKLOG.md:1601`

**Quanto afeta?** Foram **522 de 1.772 mensais comparáveis**, **350 colaboradores distintos** e **3.793 dias absolutos**. O piso conservador abaixo usa só grupos compostos de férias, afastamento e outra ausência, sem saldo ou outra classe na partição. Em cada competência, o mensal tem uma linha por colaborador. Pode haver repetição de pessoas entre competências. `x_medida.txt:1`, `app/ponto/models.py:489`

| Competência | Divergência gravada | Piso medido da diferença de critério |
|---|---:|---:|
| 09/26 · exportada e guardada | 169 mensais, 892 dias absolutos | 71 colaboradores, +343 dias · `x_medida.txt:1` |
| 10/26 · sem TXT vigente | 179 mensais, 1.689 dias absolutos | 70 colaboradores, +544 dias · `x_medida.txt:1` |
| 11/26 · sem TXT vigente | 174 mensais, 1.212 dias absolutos | 64 colaboradores, +480 dias · `x_medida.txt:1` |

O piso supera dez colaboradores em cada competência sem TXT vigente. O marco formal `aberta` por empresa e o impacto exato do recálculo ficam [nao verificado]. A quantidade de dias pode mudar a Prontidão quando cruza zero e pode entrar no antes/depois da Pauta DP. Dinheiro errado já exportado e igualdade dos bytes do TXT ficam [nao verificado]. Na 09, a guarda barra a escrita. Fora dela, a L-113 prevê recálculo com trilha, preservação do TXT anterior e aviso ao DP quando houver mudança. `CLAUDE.md:233`, `app/ponto/services/fechamento.py:1084`, `app/ponto/services/fechamento.py:1827`, `app/folha/export.py:1182`, `app/ponto/services/fechamento.py:613`, `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`

**Cabe na origem?** Sim. A menor cura é fazer `recalcular_fechamento_mes` gravar em `dias_previstos` a soma do bit `trabalha=True` na mesma janela, conservando o tratamento de ausência de resposta e a grade de minutos, abonos e realizado. Cadastro resolve as bordas em que a célula estiver comprovadamente errada. Aviso ao DP cabe para a diferença entre a foto guardada e a célula atual. Para selar a 09 histórica, a foto comum a usar fica [nao verificado]. `CLAUDE.md:11`, `CLAUDE.md:233`, `app/ponto/services/fechamento.py:1289`, `app/ponto/services/fechamento.py:1306`, `app/ponto/services/fechamento.py:766`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2283`

### 4. Sonda complementar

Para `bin/sonda_leitura.sh --sombra <arquivo.py>`. A sonda compara **gravado − recalculado** e **recalculado − célula** na mesma transação de leitura. Inclui mensais com Δ zero para encontrar cancelamentos, discrimina os pares de tipo e bit pelos carimbos disponíveis e testa o efeito isolado do contador na Prontidão e no TXT simulado. Cada linha de `medidas` traz competência, estado do TXT, marco, métrica, sinal, colaboradores distintos e soma. A simulação usa os mesmos objetos recalculados antes e depois da troca do contador. Execução na sombra e reconstrução da ata histórica ficam [nao verificado]. `bin/sonda_leitura.sh:56`, `app/ponto/services/fechamento.py:627`, `app/escala/services/leitor_celula.py:517`, `app/folha/export.py:551`, `app/folha/export.py:802`, `app/folha/export.py:1156`

```python
import json
import logging
from collections import Counter, defaultdict
from copy import copy

from django.db import DatabaseError, connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.models import CelulaDia
from escala.services.leitor_celula import grade_da_celula
from folha.export import conteudo_do_txt, montar_linhas_export, prontidao
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.fechamento import (
    empresas_com_competencia_guardada, marcos_da_competencia, recalcular_fechamento_mes,
)
from relatorios.cartao_pela_celula import ate_ontem

TIPOS = {"trabalho", "ausencia", "falta", "folga", "indefinido", "feriado",
         "fora_vinculo", "fora_envelope", "sem_celula", "isento"}
CASOS = {(False, False): "igual_nos_tres", (True, False): "difere_so_gravado",
         (False, True): "difere_so_regra", (True, True): "diferem_os_dois"}


def registrar(tabela, escopo, pessoa, medidas):
    for metrica, valor in medidas.items():
        sinal = "+" if valor > 0 else "-" if valor < 0 else "0"
        grupo = tabela[(*escopo, metrica, sinal)]
        grupo[0].add(pessoa)
        grupo[1] += valor


def medir_dias(fech, ini, fim, celulas):
    medidas = Counter()
    try:
        grade = grade_da_celula(fech.colaborador, ini, fim, celulas=celulas)
    except DatabaseError:
        raise
    except Exception:
        return Counter({"falha_ao_ler_grade": 1})

    carimbo = fech.previsto_em or fech.derivado_em
    for dia in grade["dias"]:
        cel = celulas.get(dia["data"])
        if cel is None:
            continue
        tipo = dia["tipo_dia"]
        bit = cel.trabalha is True
        parcela = int(tipo in ("trabalho", "ausencia")) - int(bit)
        if not carimbo:
            tempo = "sem_carimbo"
        elif cel.gerada_em > carimbo:
            tempo = "nascida_depois"
            medidas["trabalhos_nascidos_depois"] += int(bit)
        elif any(t is not None and t > carimbo for t in
                 (cel.julgada_em, cel.editada_em, cel.regenerada_em)):
            tempo = "julgada_ou_reescrita_depois"
        else:
            tempo = "sem_marca_posterior"
        if parcela:
            classe = dia["classe_vinculo"].value
            tipo = tipo if tipo in TIPOS else "outro_tipo"
            medidas[f"dia:{tipo}:{cel.trabalha}:{classe}:{tempo}"] += parcela
    return medidas


def medir():
    tabela = defaultdict(lambda: [set(), 0])
    txt = defaultdict(Counter)
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '600s'")
        agora = timezone.now()
        hoje = timezone.localdate(agora)
        ano = 2026
        for empresa in Empresa.objects.filter(pk__in=(2, 3, 4)):
            for mes in (9, 10, 11):
                ini, fim = janela_fechamento(mes, ano, empresa)
                teto = ate_ontem(fim, hoje=hoje)
                marcos = marcos_da_competencia(empresa.pk, mes, ano)
                guardada = empresas_com_competencia_guardada(mes, ano, empresa_id=empresa.pk)
                estado = ("guardada" if guardada else "exportada_sem_guarda"
                          if marcos["exportada"] else "sem_txt_vigente")
                escopo = (f"{ano}-{mes:02d}", estado, marcos["marco"])
                gravados = list(FechamentoMensal.objects.filter(
                    colaborador__empresa=empresa, mes=mes, ano=ano,
                ).select_related("colaborador", "colaborador__empresa").order_by("colaborador_id"))
                ids = [f.colaborador_id for f in gravados]
                devidos = recalcular_fechamento_mes(
                    mes, ano, empresa_id=empresa.pk, colaborador_ids=ids,
                    somente_leitura=True, calcular_devido=True, retornar_objeto=True,
                    propagar_falha=True, agora=agora,
                )
                por_pessoa = defaultdict(dict)
                for cel in CelulaDia.objects.filter(colaborador_id__in=ids, data__range=(ini, fim)):
                    por_pessoa[cel.colaborador_id][cel.data] = cel

                com_cura = {}
                for f in gravados:
                    cid = f.colaborador_id
                    celulas = por_pessoa[cid]
                    g = f.dias_previstos
                    devido = devidos.get(cid)
                    r = devido.dias_previstos if devido is not None else None
                    c = sum(cel.trabalha is True for cel in celulas.values()) if celulas else None
                    medidas = {"mensais": 1}
                    if c is None:
                        medidas["sem_celula"] = 1
                    if g is None:
                        medidas["sem_previsto_gravado"] = 1
                    if r is None:
                        medidas["sem_resposta_do_recalculo"] = 1
                    if c is not None and g is not None:
                        medidas["gravado_menos_celula"] = g - c
                        medidas["trabalho_apos_teto"] = sum(
                            dia > teto and cel.trabalha is True for dia, cel in celulas.items())
                    if r is not None and g is not None:
                        a = g - r
                        medidas["gravado_menos_recalculado"] = a
                        if a:
                            carimbo = f.previsto_em or f.derivado_em
                            medidas["saldo_com_carimbo" if carimbo else "saldo_sem_carimbo"] = a
                    if r is not None and c is not None:
                        b = r - c
                        medidas["recalculado_menos_celula"] = b
                        if g is not None:
                            assert g - c == a + b
                            medidas[CASOS[(a != 0, b != 0)]] = 1
                        if b:
                            novo = copy(devido)
                            novo.dias_previstos = c
                            com_cura[cid] = novo
                            if prontidao(devido) != prontidao(novo):
                                medidas["prontidao_mudou"] = 1
                    if celulas:
                        medidas.update(medir_dias(f, ini, fim, celulas))
                    registrar(tabela, escopo, cid, medidas)

                antes, entra_antes = montar_linhas_export(
                    empresa, mes, ano, fechamentos=list(devidos.values()))
                depois, entra_depois = montar_linhas_export(
                    empresa, mes, ano, fechamentos=[com_cura.get(cid, f) for cid, f in devidos.items()])
                txt[escopo]["empresas"] += 1
                txt[escopo]["empresas_txt_mudou"] += conteudo_do_txt(antes) != conteudo_do_txt(depois)
                txt[escopo]["colabs_elegibilidade_mudou"] += len(entra_antes ^ entra_depois)
    return {
        "hoje": hoje.isoformat(),
        "erros": 0,
        "timeouts": 0,
        "medidas": [(*chave, len(pessoas), valor)
                    for chave, (pessoas, valor) in sorted(tabela.items())],
        "txt_simulado": [(*chave, dict(valores)) for chave, valores in sorted(txt.items())],
    }


logging.disable(logging.CRITICAL)
try:
    saida = medir()
except Exception as erro:
    causa = erro
    while causa.__cause__ is not None:
        causa = causa.__cause__
    timeout = (getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)) == "57014"
    saida = {"erros": int(not timeout), "timeouts": int(timeout)}
print(json.dumps(saida, ensure_ascii=True))
```

Uma janela de leitura excedeu a dieta sem justificativa prévia. Foi a de `app/ponto/services/fechamento.py:1248` a `app/ponto/services/fechamento.py:1414`.

**Menor saída:** corrigir o contador no escritor existente e selar `espelho_x_fechamento_dias`, a quantidade de mensais em que o gravado diverge do bit da célula na mesma janela e na mesma foto. **Esperado 0.** O anexo mede 522 divergências comparáveis entre gravado e célula atual. `app/ponto/services/fechamento.py:1292`, `app/docs/BACKLOG.md:1601`, `x_medida.txt:1`

obra abre sim

## 17/12 10:47 · sessao 15fc5582b8bd · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: abrir o RED do passivo pela porta real, com commit observado | onde: app/chamados/services/passivo_validado.py:534

## 1. Mapa curto

Usei a cópia indicada como main de `bf4bc1a3a74d8cb42ec9023f61eca3040fa4ae4c`. A confirmação independente do hash pelo Git ficou [nao verificado]. O aval anexado referencia `RELATO.md:2`, mas nesta cópia a parada anterior da PAR está na linha 5. A autorização para o recorte 7/7 vem do aval anexado. `x_aval.txt:1` · `app/docs/RELATO.md:5`

| Já faz | O que atravessa |
|---|---|
| **Um núcleo para calcular e lavrar.** O fechamento compõe as fatias e entrega o resultado ao mensal e ao `DiaPago motor`. O ajuste de banco e DSR é uma linha de `DiaPago`, inclusive quando vale zero. O oráculo tem versão própria. | Apuração por fatia → mensal → diária oficial e ajuste → Pauta de movimento quando cabível. Falha na diária oficial reverte o mensal daquela pessoa. A subida do erro ao chamador depende de `propagar_falha`. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1425` · `app/ponto/services/fechamento.py:1463` · `app/ponto/services/fechamento.py:1522` · `app/ponto/services/dia_pago.py:380` |
| **A batida já absorve a lavra síncrona da célula.** Durante a escrita da marca, a porta recolhe os dias da célula cobertos pelo mesmo evento. O callback deduplica competências dentro daquela execução. | Criar, anotar ou excluir marca → dias afetados pelo pareador e pelas células → `on_commit` → Empresa → Colaborador → fechamento. A deduplicação local termina no callback. `app/ponto/registro_batida.py:30` · `app/ponto/registro_batida.py:222` · `app/ponto/registro_batida.py:254` · `app/ponto/registro_batida.py:361` · `app/ponto/registro_batida.py:418` · `app/ponto/portas/celula.py:1124` · `app/ponto/services/fechamento.py:2178` · `app/ponto/services/fechamento.py:2243` |
| **A célula já tem dois modos de entregar o efeito financeiro.** Com cobrança viva, a REGEN ordinária pode gravar um pedido no outbox. Com `apos_julgar`, pode entregar os dias ao próprio ato, como no Plano de Folgas. | Regenerar e julgar → callback ou `EventoCelula` → mesmo fechamento. O consumidor trava o evento e só o confirma após lavra ou veto definitivo da GUARDA. Na folga, o ato agrupa por competência e lavra antes da Pauta. `app/ponto/portas/celula.py:267` · `app/ponto/portas/celula.py:403` · `app/ponto/portas/celula.py:563` · `app/chamados/reconciliador.py:1635` · `app/escala/folgas.py:395` · `app/escala/folgas.py:831` |
| **O passivo ainda pode cruzar essas rotas.** A REGEN desta cópia usa os defaults da célula, chama o fechamento no ato e ainda chama o retrato parcial. | `materializar_passivo_validado --apply` → atomic por pessoa e competência → plantio real → REGEN → fechamento → retrato → Pauta e trilha. O plantio deixou o callback da batida. Se a REGEN tocar células, elas também podem encaminhar recálculo. O número de lavras efetivas em um commit real está [nao verificado]. `app/chamados/management/commands/materializar_passivo_validado.py:113` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/materializacao.py:1703` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/regen_exportada.py:283` |

**Quanto se usa.** A sonda anexada contou **121 perguntas em 64 mensais abertos de competências entregues**, em três empresas, num universo de 677 mensais abertos de competências entregues. Traz 15.385 classificadas, 751 sem plantio, 751 de hora, 318 validadas e 157 com mensal que bate. Para sobreposição, registrou 303 no universo, 303 com célula e zero pares no recorte sem célula. Registrou também zero matrícula numérica com mais de dez dígitos, zero turno aberto com HE respondida e zero empresa, colaborador ou dia-colaborador na 11 paga sem TXT com recusa automática vigente. Incidência dos cinco defeitos, frequência por porta e corridas efetivas em produção ficam [nao verificado]. `x_medida_raiz.txt:3`

| Medida que falta | Função real para medir |
|---|---|
| Pares admitidos duas vezes e diferença em minutos | `apurar_por_fatia`, com os PKs de entrada e saída por fatia, e `soma_da_competencia` para conferir a publicação. Comparar apenas mensal com diária pode deixar passar a mesma duplicação nos dois. `app/ponto/services/fechamento.py:167` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/dia_pago.py:583` |
| Quantas lavras e quais escritas saem de um passivo aceito | `reparar` pela porta do lote, observando o commit e o consumo dos efeitos. A testemunha existente de DML é `capturar_escritas`. Para o universo elegível, `classificar` e `_dia_admitido_no_lote`. `app/chamados/services/passivo_validado.py:316` · `app/chamados/services/passivo_validado.py:105` · `app/chamados/services/foto_e4b.py:97` · `app/chamados/services/vigia_carimbo.py:82` |
| Layout, diferenças da 09 e corrida de aprovação | `montar_linhas_export` e `validar_layout_dominio` sobre as linhas que o POST enviaria. `Command._medir` e `hash_do_gravado` para a 09. Para a corrida, dois atos concorrentes pelas views reais, com releitura de mensal e diária após o commit. `app/folha/export.py:802` · `app/folha/export.py:266` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98` · `app/ponto/portas/regen_exportada.py:62` · `app/ponto/views.py:1263` · `app/ponto/views.py:1485` |
| Custo, frescor e vetos | `medir_p95_juiz_unico` mede o fechamento real em ensaio com rollback. `projecoes_vencidas` mede frescor, `barrados_pela_guarda` mede vetos e `folha.porta_export.medir` mede divergências entre testemunhas. `app/ponto/management/commands/medir_p95_juiz_unico.py:60` · `app/ponto/services/fechamento.py:2055` · `app/ponto/services/fechamento.py:70` · `app/folha/porta_export.py:374` |

## 2. Censo fechado na cópia

**Travas do núcleo.** O escritor carrega e calcula antes do `atomic` por pessoa. Na competência com linha na GUARDA, verifica K6, toma ou confere **Empresa → Colaborador**, relê a empresa e barra inversão. Fora desse ramo, há trava explícita do mensal se a empresa já entregou e o escritor vai publicar sua própria Pauta. O ramo aberto comum e o ramo com Pauta própria do chamador usam `get_or_create` sem essa releitura travada. `app/ponto/services/fechamento.py:747` · `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1089` · `app/ponto/services/fechamento.py:1158`

### Entradas de lavra e agendadores

| Entrada | Quando roda e ordem observável |
|---|---|
| **POST Recalcular**, comando **`recalcular_fechamento --apply`**, **`simular_folha --recalcular`**, **`aplicar_janela_he_total`** e instrumento **R5** | Entram pelo escritor e usam a trava do núcleo. `aplicar_janela_he_total` entra pelo comando de recálculo. O modo de simulação sem `--recalcular` lê em memória. `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/folha/management/commands/simular_folha.py:123` · `app/folha/management/commands/simular_folha.py:130` · `app/ponto/management/commands/aplicar_janela_he_total.py:145` · `bin/r5_idempotencia_frota.py:117` |
| **Frota, ensaios e aplicações nominais** | `recalcular_fechamento_frota` repassa ao núcleo. `aplicar_09_corte_b`, `celula_veredito_velho`, `diff_reclassificar_partido` e `medir_p95_juiz_unico` o chamam em `atomic`. `diff_reclassificar_partido` também tem chamada direta de captura e toma Empresa no ramo guardado. `plano_b_no_dinheiro`, `folga_que_sumiu` e `desvio_o68b` chamam diretamente em ensaio revertido. `app/ponto/services/fechamento.py:569` · `app/ponto/management/commands/aplicar_09_corte_b.py:228` · `app/ponto/management/commands/celula_veredito_velho.py:155` · `app/ponto/management/commands/diff_reclassificar_partido.py:193` · `app/ponto/management/commands/diff_reclassificar_partido.py:235` · `app/ponto/management/commands/medir_p95_juiz_unico.py:60` · `app/ponto/management/commands/plano_b_no_dinheiro.py:109` · `app/ponto/management/commands/folga_que_sumiu.py:69` · `app/ponto/management/commands/desvio_o68b.py:93` |
| **Passivo e REGEN de exportada** | Dentro do ato, **Colaborador → Disputa → Chamado → Pergunta** antes do plantio. Com cobrança viva, a REGEN de célula pode então pedir Empresa, ordem inversa à do evento e da revisão. REGEN → escritor → retrato, ainda no atomic do par. O POST do TXT desta cópia toma Empresa e não há aquisição de Colaborador no trecho que monta a foto. O ciclo específico com o POST descrito no laudo está [nao verificado]. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/materializacao.py:2365` · `app/chamados/models.py:3150` · `app/ponto/portas/celula.py:263` · `app/ponto/portas/regen_exportada.py:264` · `app/folha/views.py:135` · `app/folha/views.py:181` |
| **Plano de Folgas**, **revisão administrativa de batida** e **cerca E4B** | Folgas toma Empresas e Colaboradores em ordem e lê antes/lavra depois no ato. Revisão toma **Empresa → Colaborador → Batida** e recalcula no mesmo atomic, com propagação. E4B toma Empresa e Colaborador antes de consumir, ainda no ato, o `EfeitoMensalDeUmDia` da competência admitida. A cerca rejeita efeito fora do alvo. `app/escala/views_plano_folgas.py:119` · `app/escala/folgas.py:788` · `app/escala/folgas.py:839` · `app/ponto/services/par_relampago_na_lista.py:172` · `app/ponto/registro_batida.py:389` · `app/ponto/services/fechamento.py:2266` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:471` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:547` · `app/chamados/services/foto_e4b.py:75` · `app/ponto/services/fechamento.py:2222` |
| **Batida e célula por callback** | Agendam no ato e executam após commit, ou imediatamente em autocommit. Na edição e exclusão de batida, a escrita toma **Colaborador → Batida**, e a lavra posterior toma **Empresa → Colaborador**. As saídas da célula são `salvar_e_emitir`, a cauda de regeneração/edição, `gerar_celulas_periodo` e as reversões de vínculo que chamam `agendar_mensal_das_celulas`. As reversões travam vínculo e células no ato, antes do callback serializado. `app/ponto/registro_batida.py:331` · `app/ponto/registro_batida.py:418` · `app/ponto/services/fechamento.py:2211` · `app/ponto/services/fechamento.py:2254` · `app/ponto/portas/celula.py:563` · `app/ponto/portas/celula.py:599` · `app/ponto/portas/celula.py:975` · `app/ponto/portas/celula.py:1066` · `app/ponto/portas/celula.py:1114` · `app/colaboradores/services/vinculo.py:1026` · `app/colaboradores/services/vinculo.py:1043` · `app/colaboradores/services/vinculo.py:1139` · `app/colaboradores/services/vinculo.py:1146` |
| **Célula por outbox** | A REGEN com cobrança viva pode gravar o pedido ainda no ato. O cron `consumir_eventos_celula` toma **EventoCelula → travas do escritor**, em atomic durável separado da reconciliação sob Colaborador. O veto transitório mantém o pedido para nova tentativa. O `processar_cartorio --apply` também chega ao agendador de célula pelas lavras do cartório. `app/ponto/portas/celula.py:277` · `app/ponto/portas/celula.py:403` · `app/ponto/portas/celula.py:1090` · `app/config/crons.py:429` · `app/config/crons.py:671` · `app/chamados/reconciliador.py:1592` · `app/chamados/reconciliador.py:1643` |
| **Validação de chamado, folga aceita e HE explícita** | Validação agenda dentro do ato de validação, sob a ordem do plantio, e pode deixar também o evento de uma batida que plantou. Aceite de folga agenda após seu atomic interno. HE explícita toma **Colaborador → DecisaoHE**. Esses três chamam `recalcular_por_evento` sem `serializar=True`, e o callback usa as travas do núcleo. `app/chamados/services/validacao.py:588` · `app/chamados/services/validacao.py:634` · `app/chamados/services/validacao.py:755` · `app/chamados/services/validacao.py:804` · `app/ponto/portas/he.py:151` · `app/ponto/portas/he.py:214` · `app/ponto/portas/he.py:249` · `app/ponto/services/fechamento.py:2185` |
| **Revogação automática de recusa de HE** | `lavrar_he_pendente --apply` mede, chega à porta de revogação e toma **Empresa quando exigida pela guarda → Colaborador → DecisaoHE → escritor → RetratoHE**. Decisão, relavra e foto parcial têm o mesmo commit quando há lavra. O erro técnico sobe. O veto `competencia_entregue` é exceção explícita para a revogação seguir sem foto parcial. A recusa automática inicial não agenda essa relavra. `app/config/crons.py:1691` · `app/ponto/services/he_pendente_lavrado.py:184` · `app/ponto/portas/he.py:151` · `app/ponto/portas/he.py:317` · `app/ponto/portas/he.py:513` · `app/ponto/portas/he.py:549` · `app/ponto/services/fechamento.py:2162` · `app/ponto/services/he_pendente_lavrado.py:266` |

### Outros escritores e leitores afetados

- **Aprovação e reabertura.** Botão em lote e TXT chamam `aprovar_lote`, que atualiza só carimbos sobre o filtro de abertos. O POST do TXT retém Empresa durante o ato. Aprovação individual lê sem trava explícita e salva a linha inteira. Reabertura individual altera só os três campos de carimbo e a reabertura em lote usa `UPDATE`. `trancar_periodo` e `reabrir_periodo` operam o marco de período. `app/ponto/views.py:1386` · `app/ponto/views.py:1391` · `app/ponto/views.py:1447` · `app/ponto/views.py:1476` · `app/ponto/views.py:1494` · `app/ponto/views.py:1539` · `app/folha/views.py:135` · `app/folha/views.py:221` · `app/ponto/services/fechamento.py:1590` · `app/ponto/services/fechamento.py:1611` · `app/ponto/services/fechamento.py:1706` · `app/ponto/services/fechamento.py:1738`
- **Diária e ajuste em manutenção.** `lavrar_dias_pagos` usa `somente_leitura=True, lavrar_dias_pagos=True` para escrever a diária e o ajuste sem mensal, e chama `retratar_exportada` no ramo de retrato. `lavrar` substitui as linhas por versão em atomic. O retrato lê o mensal e atualiza grade e ajuste em atomic próprio, sem trava explícita da linha mensal nessa função. `apurar_furo_da_exportada` deriva o furo em leitura e tem escrita restrita ao campo e ao carimbo. `diff_calculador` entra com a flag de lavra, mas substitui `lavrar` por uma função sem escrita durante a captura. `app/ponto/management/commands/lavrar_dias_pagos.py:108` · `app/ponto/management/commands/lavrar_dias_pagos.py:125` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:440` · `app/ponto/services/dia_pago.py:537` · `app/ponto/services/dia_pago.py:567` · `app/ponto/management/commands/apurar_furo_da_exportada.py:111` · `app/ponto/services/dia_pago.py:708` · `app/ponto/management/commands/diff_calculador.py:138`
- **Restauros e invalidação.** `restaurar_fechamento` trava mensal e escreve campos nomeados, com guarda e trilha. Chamam-no `aplicar_09_corte_b`, `diff_reclassificar_partido`, `desvio_o68b` e `aplicar_09_he_intra`. `regen_previsto_exato` tem escopo próprio e toma **Empresa → Colaborador → mensal**. Sinal de vínculo, frota de célula, ausências e justificativas invalidam carimbos por `UPDATE`; esses atos não são agendamento de recálculo. `app/ponto/services/fechamento.py:1645` · `app/ponto/services/fechamento.py:1686` · `app/ponto/management/commands/aplicar_09_corte_b.py:249` · `app/ponto/management/commands/aplicar_09_corte_b.py:296` · `app/ponto/management/commands/diff_reclassificar_partido.py:285` · `app/ponto/management/commands/desvio_o68b.py:197` · `app/ponto/management/commands/aplicar_09_he_intra.py:147` · `app/ponto/management/commands/regen_previsto_exato.py:67` · `app/ponto/portas/regen_exportada.py:146` · `app/ponto/services/fechamento.py:1954` · `app/ponto/services/fechamento.py:2001` · `app/escala/signals.py:146` · `app/ponto/portas/celula.py:129` · `app/ponto/services/ausencia.py:233` · `app/ponto/services/justificativa.py:242` · `app/ponto/services/justificativa.py:571` · `app/ponto/views.py:1884`
- **Chamadores de leitura.** `fechamento_lido`, POST do TXT, simulação, Pauta e os instrumentos `diff_frota`, `medir_custo_frota_razao` e `diff_o118_col221` entram pelo modo em memória. A Pauta muda qual resposta pede. O TXT muda quando carimba. Painel e aprovação leem `fechamento_lido`. Espelho e seus consumidores recebem a correção da admissão por `apurar_por_fatia`. Selo do TXT, calendário, cartão e Gestão HE recebem os efeitos da diária corrigida pelos leitores existentes. `app/ponto/services/fechamento.py:2104` · `app/folha/views.py:181` · `app/folha/management/commands/simular_folha.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/ponto/services/diff_frota.py:84` · `app/scripts/medir_custo_frota_razao.py:58` · `bin/diff_o118_col221.py:16` · `app/ponto/views.py:1015` · `app/ponto/views.py:1504` · `app/ponto/services/espelho.py:1213` · `app/folha/porta_export.py:624` · `app/colaboradores/services/calendario.py:395` · `app/relatorios/cartao_pela_celula.py:418` · `app/ponto/services/gestao_he.py:256`

## 3. Dono único

**É possível com `recalcular_fechamento_mes` como dono das cifras da competência.** O serviço já possui a apuração, a escrita do mensal e a chamada da diária e do ajuste. Aprovação, reabertura e restauro continuam nas operações da mesma porta, com propriedade explícita de campos. A serialização do mensal deve cobrir a releitura que decide o ramo e a aprovação deve persistir só o carimbo, preservando o `ValueError` da segunda aprovação individual. `app/ponto/services/fechamento.py:627` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1425` · `app/ponto/services/fechamento.py:1583` · `app/ponto/models.py:496` · `app/docs/RELATO.md:8069`

- **No passivo**, agregar os efeitos dos plantios aceitos e das células julgadas pela chave do ato, empresa, colaborador e competência. A REGEN entrega os dias julgados, motivo e autor e chama o escritor uma vez para o alvo dentro do atomic. Antes/depois, grade, ajuste, Pauta e trilha pertencem a esse mesmo resultado. Exigir sucesso explícito do escritor antes de confirmar e incorporar a necessidade de retrato ao fluxo dessa passagem, provando equivalência dos campos que a REGEN hoje retrata. É uma mudança localizada no ato do passivo, com Empresa antes de Colaborador quando o ato usar ambas. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/ponto/portas/regen_exportada.py:211` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/portas/celula.py:563` · `app/escala/folgas.py:395` · `app/docs/PROMPTS.md:3574`
- **O evento da batida passa a entregar o efeito, inclusive os dias de borda.** Suprimir apenas o pedido financeiro da mesma chave consumida com sucesso no ato. Dias de outra competência mantêm seu encaminhamento. Se o savepoint do dia ou o atomic do par voltar, o consumo do efeito volta junto. Para a batida de chão, permanece a entrega após commit. Já existem a coleta de dias da batida, `apos_julgar` da célula, efeito consumível no ato e pedido durável por competência. Esses mecanismos permitem a coordenação com os juízes e o motor existentes. `app/ponto/registro_batida.py:30` · `app/ponto/registro_batida.py:254` · `app/chamados/services/passivo_validado.py:606` · `app/ponto/portas/celula.py:563` · `app/ponto/portas/celula.py:1090` · `app/ponto/services/fechamento.py:2211` · `app/ponto/services/fechamento.py:2222` · `app/docs/LEIS.md:78`

## 4. Matriz de transições e REDs

**Os estados podem coexistir.** `aberto` e `aprovado` são estados do mensal individual. Entregue vem do K6 e paga, no contador de marcos, de holerite de lote publicado. Um mensal aberto pode pertencer a uma competência entregue, como na sonda. A linha da GUARDA nesta cópia é 09/2026 e age nas empresas entregues. A 10 paga à mão sem TXT tem decisão escrita própria. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1827` · `app/ponto/services/fechamento.py:1867` · `app/folha/export.py:668` · `app/docs/PROMPTS.md:2967` · `x_medida

[truncado em 20000 de 34704 caracteres]

## 17/12 10:47 · sessao e5960b683046 · A4-HISTORICO-UMA-ESPERA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar R3 e R4 e certificar a suíte, o RED e os mutantes para revisão do Opus | onde: app/ponto/services/dia_decidido.py:675

O Histórico agora diz **Atestado aguardando documento** ou **Atestado aguardando decisao do DP**. Os dois estados passam pelo mesmo compositor. Para um estado aberto fora de `ESPERA`, a frase usa `get_status_display()`. [dia_decidido.py:675](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/services/dia_decidido.py:675)

O ramo `espera=None` ficou como padrão para chamadas diretas e tem uma asserção explícita. Na cópia, os dois caminhos de produção que compõem a frase pendente, `do_dia` e `linha_do_tempo`, passam a espera. [dia_decidido.py:266](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/services/dia_decidido.py:266), [dia_decidido.py:478](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/services/dia_decidido.py:478), [dia_decidido.py:675](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/services/dia_decidido.py:675), [test_a4_palavra_espera_da_ausencia.py:146](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:146)

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| R1 · Frase, amarelo e metadados para 17 tipos, com e sem anexo e com zero ou 90 minutos | `app/ponto/services/dia_decidido.py:671` | Os dois selos invertidos em `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121` e `:124` | Histórico em `app/ponto/views.py:2104` e lote em `app/ponto/services/atestados_lote.py:57` |
| R2 · Mapa `ESPERA`, nome inteiro `Exame (tr.)` e fallback | `app/ponto/services/dia_decidido.py:246` e `:676` | Sentinelas dos dois estados em `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:127` e fallback em `:140` | `do_dia` também passa a espera do mapa em `app/ponto/services/dia_decidido.py:478` |
| R3 · Guia pela rota real, com as duas frases na linha e no lightbox e uma linha por intervalo | `app/ponto/views.py:2201` | `app/ponto/tests/test_drawer_ausencia_no_molde.py:117` [nao verificado] | Linha em `app/templates/ponto/partials/painel_ausencia.html:198` e título em `:228` |
| R4 · Prévia, Documentos faltando e CSV com `status=todos`, com aprovadas como controle do filtro padrão | `app/relatorios/views.py:380` | `app/relatorios/tests/test_atestados_lote_tela.py:156` [nao verificado] | Prévia em `app/templates/relatorios/atestados_lote.html:79` e `:94`, CSV em `app/ponto/services/atestados_lote.py:128` |
| R5 · Dois abertos, um aprovado e um rejeitado na mesma chamada, incluindo `rejeitado, sem anexo` | `app/ponto/services/dia_decidido.py:249` e `:672` | `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:148` | Histórico em `app/ponto/views.py:2104` e lote em `app/ponto/services/atestados_lote.py:57` |

Na execução isolada com `unittest` e dublês de ORM, a base teve 140 falhas de asserção nos cinco métodos do Histórico. A causa foi o texto duplicado ou o nome cortado. Com a cura, os 11 métodos passaram. Os cinco mutantes foram exercitados em memória e os patches passaram em `git apply --check`. A suíte Django e os REDs das duas rotas ficam [nao verificado]. [test_a4_palavra_espera_da_ausencia.py:106](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:106), [dia_decidido.py:675](/home/ronald/wt-codex-a4-historico-uma-espera-104015/app/ponto/services/dia_decidido.py:675) [nao verificado]

### Mutantes

**M1 · Volta a colagem antiga.** Os dois selos invertidos voltam a receber o prefixo com a espera entre parênteses. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121` e `:124`

```diff
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -672,8 +672,8 @@
         if v != cartao['veredito']:
             # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
             cartao = dict(cartao, veredito=v, cor=CORES[v],
-                          rotulo=palavra_do_dia(v, tipo=a.tipo,
-                                                espera=ESPERA.get(a.status, a.get_status_display())))
+                          rotulo='%s (%s)' % (palavra_do_dia(v, tipo=a.tipo).split(' (')[0],
+                                              ESPERA.get(a.status, a.get_status_display())))
         fim = a.data_fim or a.data
         out.append(dict(
             cartao,
```

**M2 · Copia o mapa.** A troca das duas entradas de `ESPERA` deixa de chegar ao rótulo. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:127`

```diff
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -673,7 +673,9 @@
             # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
             cartao = dict(cartao, veredito=v, cor=CORES[v],
                           rotulo=palavra_do_dia(v, tipo=a.tipo,
-                                                espera=ESPERA.get(a.status, a.get_status_display())))
+                                                espera={'aguardando_documento': 'aguardando documento',
+                                                        'aguardando_decisao': 'aguardando decisao do DP'}
+                                                .get(a.status, a.get_status_display())))
         fim = a.data_fim or a.data
         out.append(dict(
             cartao,
```

**M3 · Usa a espera do DP nos dois estados.** O selo de documento recebe `Atestado aguardando decisao do DP`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:121`

```diff
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -673,7 +673,7 @@
             # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
             cartao = dict(cartao, veredito=v, cor=CORES[v],
                           rotulo=palavra_do_dia(v, tipo=a.tipo,
-                                                espera=ESPERA.get(a.status, a.get_status_display())))
+                                                espera=ESPERA.get('aguardando_decisao', a.get_status_display())))
         fim = a.data_fim or a.data
         out.append(dict(
             cartao,
```

**M4 · Restaura o corte por parêntese.** O nome cadastrado vira `Exame` e a espera some. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:127`

```diff
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -673,7 +673,7 @@
             # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
             cartao = dict(cartao, veredito=v, cor=CORES[v],
                           rotulo=palavra_do_dia(v, tipo=a.tipo,
-                                                espera=ESPERA.get(a.status, a.get_status_display())))
+                                                espera=ESPERA.get(a.status, a.get_status_display())).split(' (')[0])
         fim = a.data_fim or a.data
         out.append(dict(
             cartao,
```

**M5 · Aplica a composição da espera ao rejeitado.** A linha perde `rejeitado, sem anexo`. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:148`

```diff
--- a/app/ponto/services/dia_decidido.py
+++ b/app/ponto/services/dia_decidido.py
@@ -669,10 +669,10 @@
         # (2 gravados como `.jpg`).
         cartao['tipo_doc'] = a.tipo_real
         v = veredito_do_lancamento(a)
-        if v != cartao['veredito']:
+        if v != cartao['veredito'] or v == REJEITADO:
             # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
             cartao = dict(cartao, veredito=v, cor=CORES[v],
-                          rotulo=palavra_do_dia(v, tipo=a.tipo,
+                          rotulo=palavra_do_dia(PENDENTE, tipo=a.tipo,
                                                 espera=ESPERA.get(a.status, a.get_status_display())))
         fim = a.data_fim or a.data
         out.append(dict(
```

## 17/12 10:47 · sessao 3606a955b09c · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: retirar 7/7 e 1/7 do texto, preservar a ordem relativa e reconferir antes do construtor | onde: app/docs/BACKLOG.md:2160

**A opção (b) e as duas correções da primeira conferência conferem.** Sobra uma alteração de escopo no registro. O texto introduz “7/7, que vem antes da 1/7” e usa `7/7` nos itens seguintes. O aval original manda registrar o nome canônico e a fatia `k/N`, sem fixar números. O BACKLOG registra o núcleo como `1/6`, e a regra de registro põe `k/N` fora do campo de identidade. A correção exata é escrever **“Fatia seguinte: escritor único da lavra da competência”** no item 2 e usar **“essa fatia”** nos itens 3, 5 e 7. Assim ficam preservados o adiamento de HE por jornada e C9 oficial e a proibição de aplicar o passivo antes do pouso. `x_texto_corrigido.txt:3` `x_texto_corrigido.txt:4` `x_texto_corrigido.txt:6` `x_texto_corrigido.txt:8` `x_aval.txt:1` `app/docs/BACKLOG.md:2160` `app/docs/PROMPTS.md:3848` `app/docs/LEIS.md:62`

- **Referências de código.** A REGEN chama `recalcular_fechamento_mes` em `:274`, dentro do `atomic` de `:264`. A `:276` é comentário. A entrada do evento é `registro_batida.py:254`, e, para essa chamada, `fechamento.py:2195` chama o mesmo escritor e `:2216` agenda a execução pós-commit. O aceite de B1 é uma execução da lavra por pessoa e competência no mesmo ato. `app/ponto/portas/regen_exportada.py:264` `app/ponto/portas/regen_exportada.py:274` `app/ponto/portas/regen_exportada.py:276` `app/ponto/registro_batida.py:254` `app/ponto/registro_batida.py:261` `app/ponto/services/fechamento.py:2195` `app/ponto/services/fechamento.py:2216` `x_triagem.md:33`
- **B7 e preservação do aval.** O item 4 remete corretamente B7 a `PAUTA-09-TERCEIRO-LADO`, com o devido calculado em memória e o gravado intacto. A entrada desse item segue depois do núcleo, e a lista dos três casos ao DP, com o número refeito e o gravado ao lado, segue pelo aval próprio. Fora da numeração acrescentada, a cláusula “o resto do aval vale literal” preserva o mapa curto com suas três perguntas, a matriz pelo laudo e o rito de conferência. `x_texto_corrigido.txt:1` `x_texto_corrigido.txt:5` `x_texto_corrigido.txt:7` `app/docs/BACKLOG.md:3335` `app/docs/PROMPTS.md:3913` `x_aval.txt:1` `x_aval.txt:2`

| Caso | O que a cópia e o laudo sustentam | Limite da cura |
|---|---|---|
| **A1 — Crédito dobrado** | Duas fatias sobrepostas sem célula podem admitir o mesmo par. Cada fatia apura e a composição concatena os períodos. O vetor do laudo dá 480 min para um par de 240 min. `app/ponto/services/fechamento.py:278` `app/ponto/services/fechamento.py:394` `app/ponto/services/fechamento.py:429` `x_triagem.md:9` | Cabe impedir a segunda admissão usando a autoridade existente. Alterar dado de escala ou vínculo ou criar regra de negócio fora do pedido exige `!`. `app/escala/alimentacao.py:281` `app/docs/BACKLOG.md:1549` `CLAUDE.md:189` |
| **B1 — Dupla lavra do passivo** | Com plantio novo admitido em mensal aberto de competência entregue fora da GUARDA, a REGEN pode lavrar dentro da transação e o evento pode lavrar de novo depois do commit. O dado indica exposição de 121 perguntas em 64 mensais. `app/chamados/services/passivo_validado.py:426` `app/chamados/services/passivo_validado.py:534` `app/ponto/janelas.py:102` `app/ponto/services/fechamento.py:2216` `x_lei.txt:1` | Cabe coordenar as duas chamadas em código, preservando Pauta, trilha e efeitos nas outras janelas. O `--apply` fica proibido antes do pouso. Plantar em competência exportada ou tocar deliberadamente seu gravado exige o `!` pertinente, inclusive depois do pouso. `x_triagem.md:33` `x_aval.txt:1` `app/docs/BACKLOG.md:1806` `CLAUDE.md:189` |
| **B3 — TXT recusado após aprovação** | Com matrícula de 11 dígitos e rubrica emitível, `zfill(10)` conserva o dígito extra. O POST carimba antes de validar o comprimento da linha. `app/colaboradores/services/cadastro.py:53` `app/folha/export.py:841` `app/folha/export.py:273` `app/folha/views.py:221` `app/folha/views.py:244` `x_triagem.md:39` | Cabe validar formato e ausência de linhas antes do carimbo, pela porta existente. Imposição de limite no cadastro e reemissão histórica ficam fora da fatia. Retificar gravado exportado exige `!`. `x_triagem.md:41` `app/docs/BACKLOG.md:2181` `CLAUDE.md:189` |
| **B7 — Pauta da 09 compara o pago consigo mesmo** | O comando pede leitura sem `calcular_devido`. Na 09 entregue, a GUARDA devolve o gravado e a comparação cai em `sem_movimento`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` `app/ponto/services/fechamento.py:766` `x_triagem.md:51` | Cabe na obra própria calcular em memória o devido com a regra pretendida, só para essa comparação. Essa leitura dispensa `!`. Relavrar o gravado da 09 ou editar o motor fora dos três sítios exige `!`. `app/docs/BACKLOG.md:3335` `app/ponto/services/fechamento.py:650` `app/docs/PROMPTS.md:3938` `CLAUDE.md:189` |
| **B8 — Recálculo apaga aprovação** | No ramo aberto, o recálculo pode carregar o mensal sem trava e salvá-lo inteiro depois de uma aprovação concorrente. O modelo aceita a instância antiga com status `aberto`. `app/ponto/services/fechamento.py:1171` `app/ponto/services/fechamento.py:1370` `app/ponto/models.py:501` `x_triagem.md:55` | Cabe corrigir a concorrência no escritor e provar que cifras e aprovação sobrevivem nos dois sentidos. Recompor carimbos no gravado exportado exige `!`. `x_triagem.md:57` `x_texto_corrigido.txt:4` `CLAUDE.md:189` |

**Limite literal.** O aval manda guardar `f7b7d8cc0` sem pouso, recortar sobre a main viva e preparar mapa e matriz antes do construtor. Reabrir a candidata, incluir B7 nessa construção, antecipar HE ou C9, aplicar o passivo antes do pouso ou editar o motor fora dos três sítios ultrapassa o recorte. `x_aval.txt:1` `x_texto_corrigido.txt:2` `app/docs/BACKLOG.md:3335` `app/docs/PROMPTS.md:3938`

**Regras que seguem valendo.** Dossiê de mão única, matriz com população fixa, testes classificados, prova transacional, portões de pouso e reconferência verde com recibo válido quando exigível. A L-113 mantém a relavra ordinária por fato novo fora da GUARDA, com trilha e aviso ao DP quando houver mudança. O aval desta fatia preserva esse caminho e mantém a 09 guardada. `.claude/skills/fila-e-dossie/SKILL.md:32` `.claude/skills/cura-e-selos/SKILL.md:49` `app/docs/PROMPTS.md:3937` `CLAUDE.md:223` `app/docs/LEIS.md:160` `app/docs/LEIS.md:161` `app/docs/CORTES.md:671` `app/ponto/services/fechamento.py:39`

Incidência efetiva em produção, corrida em banco, identidade do HEAD vivo, guarda material da candidata e estado dos portões [nao verificado]. `x_triagem.md:5` `x_triagem.md:61`

## 17/12 10:45 · sessao 5c5770fe05f6 · - · - · origem=Ronald (tmux)

**Censo da cópia.** O serviço canônico das cifras é `recalcular_fechamento_mes`. A transação por colaborador publica o mensal, `DiaPago` oficial e linha de ajuste de banco/DSR. Há um módulo exclusivo para as operações de aprovação e reabertura, com chaves e efeitos distintos. `app/core/portas.py:503` · `app/ponto/services/fechamento.py:627,1077,1363,1386,1417,1523,1583` · `app/ponto/services/dia_pago.py:384,389–395`.

**Escrituras síncronas e ordem de travas**

- POST Recalcular e comando `--apply` chamam o escritor sem atomic externo explícito. Na GUARDA o escritor pode tomar Empresa→Colaborador e reler o empregador. A frota em atomic externo toma Empresas em PK crescente e passa pelo laço em ordem de Colaborador. Fora desse recorte, a trava explícita do mensal separa o ramo de exportada que precisa da sua própria Pauta. O ramo da competência aberta faz `get_or_create` comum, então o `save` integral pode repor o carimbo antigo. `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/services/fechamento.py:569–585,747–765,1077–1111,1159–1173,1363–1370`.
- A aprovação individual, nesta cópia, também lê sem trava e salva a instância inteira. Portanto os dois sentidos de perda pedem RED. O modelo consulta o status sem trava e veta somente `aprovado→aprovado` nessa proteção. Aprovação em lote e automática do TXT atualizam apenas os carimbos. O TXT primeiro toma Empresa, sem a trava de Colaborador atribuída pelo laudo a outra árvore. Reabrir individual escreve só os três campos, e reabrir em lote ou por período faz `UPDATE`. `app/ponto/views.py:1386,1447,1475,1494,1504,1539` · `app/ponto/models.py:496–507` · `app/ponto/services/fechamento.py:1590–1621,1755–1758` · `app/folha/views.py:104,135,221`.
- Passivo trava Colaborador→Disputa→Chamado→Pergunta no atomic do par, confirma os dados, planta com savepoint do dia, chama a REGEN de entregue e publica Pauta própria. A regeneração da célula de cobrança tenta Empresa→Colaborador, inversão alcançável em relação ao pai. A REGEN atual usa os parâmetros padrão de agendamento da célula, chama o mensal sem `propagar_falha`/`retornar_barrados` e chama também o retrato da diária. Pode haver até três caminhos de cálculo do mesmo ato, condicionados ao plantio e aos dias de célula efetivamente tocados. A corrida concreta e seu número real ficam [nao verificado]. `app/chamados/services/passivo_validado.py:426–443,526–548,606` · `app/chamados/services/materializacao.py:2365–2372` · `app/ponto/portas/regen_exportada.py:264–283` · `app/ponto/portas/celula.py:263–277,403–407,452–455,563–566`.
- Plano de folgas é o molde de coordenação existente. Trava Empresas e Colaboradores no início, calcula a foto anterior em memória, coleta dias em `apos_julgar`, agrupa pela competência real, lavra e publica Pauta. Revisão de batida administrativa toma Empresa→Colaborador→Batida e recalcula no atomic, com propagação da falha. E4B toma Empresa e trava o universo de Colaborador, consome o callback tipado `EfeitoMensalDeUmDia` em sua cerca e o escritor é o mesmo. `app/escala/views_plano_folgas.py:121–123,167–175,239–252` · `app/escala/folgas.py:395–401,776–791,831–865` · `app/ponto/services/par_relampago_na_lista.py:184–185` · `app/ponto/registro_batida.py:389–405` · `app/ponto/services/fechamento.py:2222–2239,2266–2289` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:327–338,471–474,547` · `app/chamados/services/foto_e4b.py:70–92`.
- HE humana toma Colaborador→Decisão e agenda depois do commit. A revogação pelo cron toma Empresa antes quando a GUARDA puder exigir, depois Colaborador→Decisão, chama o mensal síncrono, e o RetratoHE por último. Falha/ausência de lavra já sobe salvo veto `competencia_entregue`. O retrato tem trava de linha ou advisory transaction lock quando ainda ausente. `app/config/crons.py:1691` · `app/ponto/portas/he.py:151–167,177–178,214–215,249–250,460,513–515,542–550` · `app/ponto/services/fechamento.py:2162–2171` · `app/ponto/services/he_pendente_lavrado.py:266–292`.

**Agendadores e fronteiras**

- Batida criada, alterada/retratada ou excluída entrega os dias julgados e dispara um callback serializado. A `ContextVar` absorve lavras síncronas de célula ligadas ao save/delete, e o callback deduplica competências só dentro daquela execução. No callback, Empresa→Colaborador, releitura da empresa e depois cálculo. Anotação/exclusão tomam Colaborador→Batida dentro do ato. A marca de chão permanece se o callback falha. `app/ponto/registro_batida.py:26–51,221–229,254–262,331–373,418–432` · `app/ponto/portas/celula.py:1124–1134` · `app/ponto/services/fechamento.py:2178–2219,2243–2263`.
- Célula agrupa dias por competência no rabo da porta e nos geradores. O outbox financeiro para cobrança viva tem pedido por competência, consumidor com atomic durável `EventoCelula→writer`, separado da transação de reconciliação de Colaborador. Sucesso ou Guarda definitiva marcam o pedido como recalculado; veto transitório fica para tentativa posterior. Outros emissores são a gravação de veredito, cron de gerar grade, reposição de dia e restauração do cadastro. `app/ponto/portas/celula.py:452–455,554–566,968–984,1066,1090–1102,1124–1134` · `app/colaboradores/services/vinculo.py:1043,1146` · `app/config/crons.py:429,467` · `app/chamados/reconciliador.py:1592–1598,1643–1660`.
- Validação humana agenda dentro do atomic Colaborador→Disputa→Chamado→Pergunta antes do plantio. O código documenta dois callbacks possíveis quando cria Batida. Aceite de folga agenda depois do atomic interno, podendo herdar o atomic externo. Esses dois callbacks e o da HE humana usam o ramo sem `serializar`. `app/chamados/services/validacao.py:588–595,634–635,755–758,804–817` · `app/ponto/portas/he.py:249–250` · `app/ponto/services/fechamento.py:2184–2186,2211–2216`.

**Demais chamadores do fechamento.** Em `app/ponto/management/commands/`, `aplicar_09_corte_b.py:228–230` usa atomic e frota; `diff_reclassificar_partido.py:193–194,235–256`, `celula_veredito_velho.py:155–176`, `medir_p95_juiz_unico.py:60–65`, `folga_que_sumiu.py:69–70`, `plano_b_no_dinheiro.py:109–110` e `desvio_o68b.py:93–94` são ensaios com atomic/rollback. `lavrar_dias_pagos.py:108–109` e `diff_calculador.py:141` usam `somente_leitura+lavrar_dias_pagos` e escrevem diária/ajuste; o backfill também chama diretamente o retrato em `lavrar_dias_pagos.py:125`. `apurar_furo_da_exportada.py:111,138,195` lê os furos pelo escritor e grava o campo por `app/ponto/services/dia_pago.py:631,708–712`. `app/folha/management/commands/simular_folha.py:123,130` tem ramos de gravação em sombra e memória. `bin/r5_idempotencia_frota.py:104–119` escreve na sombra, sem atomic explícito externo. `bin/diff_o118_col221.py:16`, `app/scripts/medir_custo_frota_razao.py:58`, `app/ponto/services/diff_frota.py:84–87`, `app/ponto/services/fechamento.py:2104–2113` e `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` são leituras.

**Outras escritas delimitadas.** Restauros dirigidos tomam o mensal e atualizam os campos permitidos, chamados por `app/ponto/management/commands/aplicar_09_corte_b.py:249,296`, `diff_reclassificar_partido.py:285`, `desvio_o68b.py:192–197` e `aplicar_09_he_intra.py:147,161–168`. Reposição do previsto, comandos de apagar em ensaio e invalidações de carimbo são caminhos diretos do módulo, sem recálculo financeiro próprio. `app/ponto/services/fechamento.py:1633–1642,1686–1703,1954–2018,2115` · `app/ponto/portas/regen_exportada.py:146–152` · `app/ponto/management/commands/regen_previsto_exato.py:67` · `app/ponto/management/commands/zerar_dados_operacionais.py:93` · `app/ponto/services/ausencia.py:233` · `app/ponto/services/justificativa.py:242,571` · `app/ponto/views.py:1884` · `app/ponto/portas/celula.py:115–129` · `app/escala/signals.py:146`.

**Leitores afetados.** O leitor que precisa trocar ramo é o da Pauta 09. TXT, painel, aprovação, espelho, calendário, app, cartão/relatórios e Gestão de HE recebem a cifra ou a foto coerente pela origem. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:115–132` · `app/folha/views.py:156,187` · `app/folha/export.py:802,876` · `app/ponto/views.py:1015,1504` · `app/ponto/services/espelho.py:462–464,1359` · `app/colaboradores/services/calendario.py:25–26,395–396` · `app/api/views.py:1421` · `app/relatorios/cartao_pela_celula.py:133–134,333,418` · `app/relatorios/views.py:551–552` · `app/ponto/services/gestao_he.py:256`. Frequência real por porta e confirmação do hash Git ficam [nao verificado].

## 17/12 10:44 · sessao ba2de3e6ade9 · - · - · origem=Ronald (tmux)

**Perguntas de lei: 0 para o recorte de coordenação.** A regra determina um escritor por estado, uma lavra oficial do dinheiro diário e trilha do ato. `recalcular_fechamento_mes` já é o escritor composto, e as operações existentes de aprovação e reabertura devem preservar as cifras sob a mesma serialização. A segunda aprovação individual continua recusada. `app/docs/LEIS.md:65` · `app/docs/LEIS.md:115` · `app/docs/RELATO.md:8037` · `app/ponto/services/fechamento.py:182` · `app/ponto/services/fechamento.py:1590` · `app/ponto/models.py:496`

- **B1 e B8** são o núcleo. No passivo, uma lavra por ato, pessoa e competência, com os efeitos das outras janelas preservados. A main já dispõe de pedido durável por competência, com consumo e confirmação no mesmo atomic. A REGEN chama o escritor sem `propagar_falha=True` e ainda tenta retrato parcial e auditoria. A aprovação individual e o mensal aberto também fazem `save()` integral, permitindo a corrida nos dois sentidos. `app/ponto/portas/celula.py:1090` · `app/chamados/reconciliador.py:1635` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1602`
- **A1** tem causa própria na admissão do mesmo par em duas fatias. A juíza declarada decide a atribuição financeira, inclusive sem célula pela precedência já existente. Cadastro da REGEN é outra pergunta, pois precisa contar e reter dias com dois vínculos cobrindo a data. O RED deve usar dois vínculos e um par de 240 minutos, obter 240 no mensal e na diária, e matar o mutante que alimenta as duas fatias. `app/docs/CORTES.md:443` · `app/docs/CORTES.md:446` · `app/escala/alimentacao.py:240` · `app/escala/alimentacao.py:297` · `app/ponto/services/fechamento.py:278` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:423` · `app/ponto/portas/regen_exportada.py:218`
- **B3** é ordem na porta do TXT. O corte define o carimbo automático pela entrada no TXT, e existe validador de layout. O RED de um lote com matrícula de 11 dígitos, rubrica emitível e outro mensal apto deve matar a validação depois do carimbo, inclusive quando o arquivo final é vazio. Restringir matrícula no cadastro tem dono próprio, separado do ordenamento da porta. `app/docs/PROMPTS.md:503` · `app/docs/CORTES.md:407` · `app/docs/CORTES.md:409` · `app/folha/export.py:266` · `app/docs/BACKLOG.md:2181`
- **B7** é defeito da leitura. O comando deve pedir devido pela apuração real em modo leitura, com `calcular_devido=True`. A comparação com a versão nova em memória na 09 e origem por rubrica já foi escrita. O horizonte normal é 11 e a regra de HE por jornada fica para depois pelo aval. A versão nova ainda precisa existir para o RED financeiro final, enquanto o RED que mata a devolução do pago pela GUARDA pode ser feito agora. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/cartorio.py:162` · `app/docs/PROMPTS.md:3840` · `app/docs/PROMPTS.md:3841` · `x_aval.txt:1`
- **Acervo e falhas.** Aberta e entregue fora da GUARDA admitem fatos pelas portas vigentes. A 09 guardada protege o gravado, com diferença em Pauta e exceção por aval nominal. A paga manual sem TXT foi explicitamente distinguida na 10. O desenho E4B vigente proíbe adquirir Empresa em toda REGEN e requer recusa com trilha. O recorte pode tocar a relavra legítima de entregue fora da guarda a partir de fato admitido. Alterar o gravado da 09 ou fazer apply do passivo no pouso excede o aval. `app/docs/LEIS.md:127` · `app/docs/LEIS.md:147` · `app/docs/LEIS.md:160` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/docs/PROMPTS.md:2967` · `app/docs/PROMPTS.md:3574` · `app/docs/RELATO.md:313` · `x_aval.txt:1`

**Padrão** `Single Writer Principle`. Para a parte durável, `Transactional Outbox` já dá nome ao mecanismo em uso. O hash não pôde ser conferido independentemente porque a cópia não contém metadados Git. `app/docs/GLOSSARIO.md:12` · `app/docs/GLOSSARIO.md:17` · `app/ponto/portas/celula.py:1076` · [nao verificado]

## 17/12 10:43 · sessao 9852a02b70c5 · - · - · origem=Ronald (tmux)

- **Crédito dobrado.** `apurar_por_fatia` atribui o dia pelo vínculo quando a célula indica geradora. Sem dias julgados, cada fatia cobre sua vigência inteira, pode admitir o mesmo par e soma ou concatena antes de alimentar mensal e diária oficial. O RED deve exigir 240 min uma vez, pela porta real, com permutação da ordem das vigências, controle com célula e virada L-132. Mata a segunda admissão e a deduplicação tardia. A juíza existente resolve geradora válida e fallback por ativa e início. A lei da unicidade não escolhe rubrica no empate exato e a REGEN trata dois candidatos como ambíguos. `app/ponto/services/fechamento.py:237`, `:278`, `:292`, `:330`, `:394`, `:423`, `:965`, `:1425` · `app/escala/alimentacao.py:281`, `:298` · `app/ponto/portas/regen_exportada.py:241` · `app/docs/LEIS.md:115`, `:155` · `app/docs/BACKLOG.md:2227`.

- **Passivo.** A main planta sob a trava canônica, chama REGEN no atomic do par e ainda deixa o evento da batida agendado. A REGEN desta cópia também regenera com os defaults da célula, sem `apos_julgar`, e chama o fechamento sem propagação ou verificação de lavra. Depois retrata três colunas de `DiaPago`. O RED deve observar commit real por pessoa e competência, Pauta e trilha, preservar outra janela e provocar falha no escritor e na Pauta. Há forma existente de efeito de célula consumível no ato e um precedente de coleta de dias na folga. `app/chamados/services/passivo_validado.py:426`, `:449`, `:526`, `:534`, `:539` · `app/ponto/portas/regen_exportada.py:264`, `:274`, `:283` · `app/ponto/portas/celula.py:139`, `:277`, `:563` · `app/ponto/registro_batida.py:254` · `app/ponto/services/fechamento.py:2211`, `:2222` · `app/chamados/services/foto_e4b.py:75` · `app/escala/folgas.py:395`.

- **TXT.** O POST toma Empresa, calcula em leitura, carimba e audita, só depois monta as linhas e retorna normalmente em arquivo vazio ou layout inválido. A matrícula de 11 dígitos passa pelo predicado ASCII numérico, `zfill(10)` conserva os 11 e a validação exige registro 10 de 43 caracteres. O command já valida antes de escrever `NOVO` e antes de registrar. Registro direto cria sem validar. RED com duas matrículas, uma longa e outra válida, lote vazio e falha injetada em `registrar`. A recusa mantém o carimbo, a auditoria e a versão prévia tal como estavam. O controle verde carimba apenas quem a casa considera apto. Causa própria, ordem do commit e validação. `app/folha/views.py:104`, `:135`, `:181`, `:215`, `:237`, `:244`, `:266` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:266`, `:841` · `app/folha/models.py:173` · `app/folha/management/commands/regerar_txt_dominio.py:90`, `:123` · `app/docs/PROMPTS.md:1177` · `app/docs/BACKLOG.md:2181`.

- **Pauta 09.** `_medir` chama o mesmo fechamento em leitura sem `calcular_devido=True`, então para empresa guardada compara o gravado consigo próprio. O parâmetro existente reabre só derivação em memória. O corte escrito mantém o terceiro lado por HE por jornada em obra própria e manda os três casos para lista DP, sem motor. RED com empresa entregue em 09, pago sentinela e devido real distinto, dry e escrita/retry, hashes intactos, e falha no filho ou no arquivo de reversão. Mata a remoção do flag, a substituição por escrita e a comparação do mesmo lado. Causa própria, porta de leitura. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:98`, `:126`, `:156`, `:179`, `:218` · `app/ponto/services/fechamento.py:39`, `:650`, `:766`, `:947` · `app/docs/PROMPTS.md:3913` · `app/docs/BACKLOG.md:3335`.

- **Aprovação concorrente.** A main lê a linha sem lock também no POST individual e o serviço aprova com `save()` integral. O recálculo ordinário usa `get_or_create` sem reread travado e também salva integralmente no ramo aberto. Os dois sentidos de sobrescrita são alcançáveis. Após a primeira aprovação, o contrato continua sendo `ValueError` para a segunda aprovação individual. RED com duas conexões nos dois interleavings, conferindo status, autor, hora e observação de um lado, e cifras de mensal/diária do outro. Mata `save()` integral antigo em qualquer ponta e barreira sem releitura. `app/ponto/views.py:1494`, `:1539` · `app/ponto/services/fechamento.py:1158`, `:1171`, `:1363`, `:1386`, `:1602` · `app/ponto/models.py:496` · `app/docs/RELATO.md:8037`, `:8069`.

- **Cron vizinho.** A main propaga erro técnico no modo transacional para rollback da decisão, porém permite ausência de lavra com veto `competencia_entregue` e omite então o callback que relavra retrato. O cron inclui atual e anterior sem entrega, sem critério de pago nessa seleção. A foto inteira tem transação e trava próprias após as decisões individuais. `app/ponto/portas/he.py:511`, `:542`, `:549` · `app/ponto/services/fechamento.py:2162` · `app/ponto/services/he_pendente_lavrado.py:184`, `:222`, `:329`.

O hash não pôde ser verificado pelo Git porque a cópia não contém `.git`. Os caminhos foram conferidos na cópia especificada. Interleavings, produção e execução dos REDs são [nao verificado].

## 17/12 10:42 · sessao 73226ae31d18 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a referencia da REGEN, retirar a Pauta da 09 desta fatia e reconferir antes do construtor | onde: app/docs/BACKLOG.md:3335

A opção **(b)** fica de pé. O texto precisa de duas correções antes do construtor. `x_lei.txt:1` · `x_aval.txt:1` · `CLAUDE.md:222`

- **Pauta da 09.** Trocar “curando os 5” por “curando A1, B1, B3 e B8, com B7 registrado em PAUTA-09-TERCEIRO-LADO”. O aval anterior pôs o comando da Pauta em linha própria, depois do núcleo, com os dois números para o DP e o gravado da 09 intacto. O aval do chat entra como hipótese de escopo pelo rito do Codex. Para trazer B7 de volta à primeira fatia, é preciso um corte literal que altere esse escopo. `app/docs/PROMPTS.md:3913` · `app/docs/BACKLOG.md:3335` · `CLAUDE.md:208` · `app/docs/LEIS.md:62`
- **Referências de código.** Na cópia, trocar `app/ponto/portas/regen_exportada.py:276` por `app/ponto/portas/regen_exportada.py:274`. A primeira linha é um comentário e a segunda chama `recalcular_fechamento_mes` dentro do `atomic`. `app/ponto/registro_batida.py:254` confere como entrada do evento. A chamada da segunda lavra está em `fechamento.py:2195` e o agendamento pós-commit em `fechamento.py:2216`. `app/ponto/portas/regen_exportada.py:264` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/registro_batida.py:254` · `app/ponto/services/fechamento.py:2216`

### Os cinco casos e o limite da cura

| Caso | O que o laudo e a cópia sustentam | O que cabe no aval |
|---|---|---|
| **A1 · Crédito dobrado** | Alcançável quando duas fatias sem célula admitem o mesmo par. Cada fatia apura e a composição concatena os períodos. O vetor do laudo dá 480 min para um par de 240 min. `x_triagem.md:9` · `app/ponto/services/fechamento.py:331` · `app/ponto/services/fechamento.py:394` · `app/ponto/services/fechamento.py:429` | Cabe impedir a segunda admissão no serviço, pela autoridade existente. Alterar dado de escala ou vínculo, criar regra de desempate fora do pedido ou aplicar a cura sobre gravado exportado exige `!`. `app/escala/alimentacao.py:281` · `app/docs/BACKLOG.md:1549` · `CLAUDE.md:189` |
| **B1 · Dupla lavra do passivo** | Alcançável com plantio novo admitido em mensal aberto de competência entregue fora da GUARDA. O passivo chama a REGEN no `atomic` e a batida agenda outra passagem pelo mesmo recálculo. `x_triagem.md:31` · `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/janelas.py:102` · `app/ponto/services/fechamento.py:2195` | É o centro da fatia. Cabe provar **uma execução da lavra por pessoa e competência no mesmo ato**, preservando a Pauta, a trilha e os efeitos nas demais janelas. O `--apply` do passivo fica vedado antes do pouso. Depois, o aval por si só tampouco dá o `!` para plantar em competência exportada ou tocar seu gravado. `x_aval.txt:1` · `x_triagem.md:33` · `app/docs/BACKLOG.md:1806` · `CLAUDE.md:189` |
| **B3 · TXT recusado depois de aprovar** | Alcançável com matrícula de 11 dígitos e rubrica emitível. `zfill(10)` conserva o dígito excedente, o POST carimba o lote e a validação de comprimento recusa o arquivo. `x_triagem.md:39` · `app/colaboradores/services/cadastro.py:53` · `app/folha/export.py:841` · `app/folha/export.py:271` · `app/folha/views.py:221` · `app/folha/views.py:244` | Cabe validar o layout e a ausência de linhas antes do carimbo, na porta existente. O limite no cadastro tem item próprio, fechado sem obra pela medição de zero. Reemitir TXT ou retificar carimbos e gravados antigos fica fora desta cura. `x_aval.txt:1` · `x_triagem.md:41` · `app/docs/BACKLOG.md:2181` · `CLAUDE.md:189` |
| **B7 · Pauta da 09 compara o pago consigo mesmo** | Confirmado no caminho da 09 entregue. O comando lê o pago e chama `somente_leitura=True` sem `calcular_devido`. A GUARDA devolve o mesmo gravado e a comparação cai em `sem_movimento`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/ponto/services/fechamento.py:766` · `x_triagem.md:51` | A cura fica na fatia própria. Ali cabe calcular o devido em memória, com a regra pretendida só nessa comparação e o hash da 09 intacto. Essa leitura dispensa `!`. Relavrar a 09, alterar a GUARDA ou mexer no motor fora da lista exige `!`. `app/docs/BACKLOG.md:3335` · `app/docs/PROMPTS.md:3913` · `app/ponto/services/fechamento.py:650` · `CLAUDE.md:189` |
| **B8 · Recálculo apaga aprovação** | Alcançável em competência aberta. O recálculo lê o mensal sem trava nesse ramo e salva a instância inteira. Se a aprovação entrar no intervalo, o modelo aceita o `save()` da instância antiga com status `aberto`. Na cópia, a aprovação individual chama `aprovar`, que também faz `save()` integral. `x_triagem.md:55` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:496` | Cabe corrigir a concorrência no escritor existente e provar que a aprovação e as cifras sobrevivem nos dois sentidos. Recompor carimbos já perdidos em gravado exportado exige `!`. `x_aval.txt:1` · `x_triagem.md:57` · `CLAUDE.md:189` |

### Alcance literal e regras que seguem valendo

- **O aval manda** guardar `f7b7d8cc0` sem pouso, recortar sobre a main viva, registrar nome canônico e fatia `k/N`, e preparar mapa curto e matriz antes do construtor. Adia HE por jornada e C9 oficial para a fatia seguinte. **Veda** aplicar o passivo antes do pouso e mexer no motor fora dos três sítios do aval nominal. Reabrir a candidata, abrir o construtor com B7 no recorte ou antecipar HE/C9 ultrapassa esse limite. `x_aval.txt:1` · `app/docs/PROMPTS.md:3938` · `app/docs/BACKLOG.md:3335`
- **Continuam valendo, sem contar como divergência:** dossiê completo de mão única, matriz com população fixa e testes classificados, prova transacional, portões de pouso e reconferência verde com recibo válido quando exigível. A L-113 mantém a relavra ordinária por fato novo fora da GUARDA, com trilha e aviso ao DP quando muda. A 09 segue guardada, e a cura em código não libera aplicação sobre o acervo. `.claude/skills/fila-e-dossie/SKILL.md:32` · `app/docs/PROMPTS.md:3937` · `CLAUDE.md:223` · `app/docs/LEIS.md:160` · `app/docs/LEIS.md:161` · `app/docs/CORTES.md:671`
- **Limite da evidência.** O dado fornecido relata exposição de 121 perguntas em 64 mensais, zero no recorte de sobreposição sem célula e zero matrículas longas em 870. A redação factual para o aval é **“cinco caminhos alcançáveis na main”**. Incidência efetiva em produção, corrida em banco, identidade do HEAD, guarda material da candidata e estado dos portões ficam [nao verificado]. `x_lei.txt:1` · `x_triagem.md:5` · `x_triagem.md:61`

## 17/12 10:36 · sessao 9c583e40c37b · O155 · leitura · origem=Code

RESUMO: achado | obra abre nao | proximo: medir o saldo estrutural por competencia e sinal na sombra | onde: app/ponto/services/fechamento.py:1292

O código confirma um contraexemplo ao O155. Uma célula de folga pode ter a ata classificada como `ausencia`. O mensal soma um dia e a célula soma zero pelo critério `trabalha=True`. O BACKLOG já registra essa classe e associa sua cura ao selo O155. A sonda fornecida mediu **522 de 1.772 fechamentos comparáveis, 350 colaboradores e 3.793 dias de diferença absoluta**. Quantos desses colaboradores têm o defeito estrutural, por competência e sinal, fica **[nao verificado]**. `app/escala/utils.py:1330`, `app/escala/services/leitor_celula.py:525`, `app/ponto/services/fechamento.py:1292`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `x_sonda_saida.txt:3`

## 1. O que conta, quem grava e quem lê

`dias_previstos` é a quantidade de dias com `tipo_dia` igual a `trabalho` ou `ausencia` na grade da **janela inteira da empresa**. A grade lê o tipo da ata e, na falta dele, usa `CelulaDia.trabalha`. Um dia pode entrar com zero minutos. Se a grade falha ou todos os dias dentro do vínculo estão sem célula, o resultado é `None`. A mesma lista alimenta outros cálculos, inclusive a soma de `minutos_previstos`, e precisa conservar sua semântica própria. `app/ponto/models.py:450`, `app/folha/export.py:329`, `app/escala/services/leitor_celula.py:520`, `app/ponto/services/fechamento.py:1289`, `app/ponto/services/fechamento.py:1333`

O escritor da fórmula é `recalcular_fechamento_mes`. Ele grava por `save()` na linha aberta e por `update()` nas demais linhas alcançadas. O botão **Recalcular**, o comando `recalcular_fechamento`, o recálculo por evento e `regenerar_em_exportada` passam por ele. `fechamento_lido` entrega o mesmo cálculo em memória ou lê o gravado sob guarda. `restaurar_fechamento` pode repor um valor de snapshot. A aprovação individual também persiste a coluna como parte do `save()` inteiro. `app/ponto/services/fechamento.py:1356`, `app/ponto/services/fechamento.py:1386`, `app/ponto/services/fechamento.py:1408`, `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/services/fechamento.py:2145`, `app/ponto/portas/regen_exportada.py:274`, `app/ponto/services/fechamento.py:2104`, `app/ponto/services/fechamento.py:1696`, `app/ponto/services/fechamento.py:1602`

| Leitor na cópia | Como usa o campo |
|---|---|
| **Fechamento Mensal → Prontidão**, na lista inicial e nas linhas carregadas em lote | `prontidao` usa a coluna no teste zero/nulo do snapshot, junto com os minutos previstos. A porcentagem usa horas. O tique **Entra na folha** vem de `classificar_export`. `app/templates/ponto/fechamento.html:255`, `app/ponto/views.py:1107`, `app/ponto/views.py:1175`, `app/ponto/services/fechamento_lista.py:89`, `app/folha/export.py:1176`, `app/folha/export.py:1207` |
| **Simulação da folha** (`simular_folha`) | Publica a mesma prontidão no diagnóstico. `app/folha/management/commands/simular_folha.py:72`, `app/folha/management/commands/simular_folha.py:87` |
| **Pauta DP de competência exportada** e **trilha de regeneração** | Lê o campo via `CAMPOS`, no antes/depois e no hash. Uma mudança pode entrar na pauta. O comando `pauta_pago_x_devido_exportada` compara os valores por `_diferente`, que hoje equipara `None` e zero. `app/ponto/management/commands/aplicar_09_corte_b.py:71`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/portas/regen_exportada.py:77`, `app/ponto/portas/regen_exportada.py:285`, `app/ponto/portas/regen_exportada.py:342`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`, `app/ponto/services/fechamento.py:613` |
| **Fotos, comparadores e provas de integridade** | A projeção em dicionário de `recalcular_fechamento_mes`, as fotos de `recalcular_fechamento`, `aplicar_09_corte_b` e `aplicar_09_he_intra`, os comparadores `diff_janela_he_total`, `diff_col900` e `diff_passivo_s84`, e a autópsia `e6_piso_autopsia` carregam ou leem o campo. `foto_e4b`, `carimbo_gravado` e `lavrar_dias_pagos` o capturam entre os campos concretos. `app/ponto/services/fechamento.py:2097`, `app/ponto/management/commands/recalcular_fechamento.py:54`, `app/ponto/management/commands/aplicar_09_corte_b.py:205`, `app/ponto/management/commands/aplicar_09_he_intra.py:128`, `app/ponto/management/commands/diff_janela_he_total.py:87`, `app/ponto/management/commands/diff_col900.py:38`, `app/ponto/management/commands/diff_passivo_s84.py:42`, `app/ponto/management/commands/e6_piso_autopsia.py:124`, `app/chamados/services/foto_e4b.py:262`, `app/chamados/services/foto_e4b.py:301`, `app/ponto/management/commands/carimbo_gravado.py:36`, `app/ponto/management/commands/lavrar_dias_pagos.py:70` |
| **Scripts operacionais de foto, reversão e comparação** | `snapshot_relavratura_10_2026`, `restore_relavratura_10_2026`, `snapshot_o263_comp10`, `restore_o263_comp10` e `diff_o118_col221` carregam `CAMPOS`. `bin/snapshot_relavratura_10_2026.py:22`, `bin/restore_relavratura_10_2026.py:29`, `bin/snapshot_o263_comp10.py:38`, `bin/restore_o263_comp10.py:21`, `bin/diff_o118_col221.py:13` |

**Dinheiro.** Nenhum leitor encontrado usa essa coluna para calcular rubrica ou decidir entrada no TXT. **Exportar para Domínio** usa o veredito de `classificar_export`, eventos em horas e datas de falta. O **PDF de Validação da Exportação** usa o mesmo montador e lê sua referência diária das células. O **PDF da Exportação** traduz o TXT gravado. O **Espelho de Ponto** e o **Cartão de Ponto em PDF** usam dias do espelho e totais em horas e rubricas. `DiaPago` também exclui `dias_previstos` do censo de pagamento. O efeito confirmado da coluna é na exibição de Prontidão e na detecção de diferenças para a Pauta DP. As chaves homônimas de `folha/causas.py` e `escala/services/propositor.py` têm fórmulas próprias. `app/folha/export.py:419`, `app/folha/export.py:826`, `app/folha/export.py:852`, `app/folha/export.py:1093`, `app/folha/validacao_pdf.py:44`, `app/folha/validacao_pdf.py:65`, `app/folha/pdf_export.py:185`, `app/ponto/views.py:212`, `app/relatorios/pdf_espelho.py:241`, `app/relatorios/cartao_pela_celula.py:73`, `app/ponto/services/dia_pago.py:99`, `app/folha/export.py:1182`, `app/ponto/services/fechamento.py:613`, `app/folha/causas.py:182`, `app/escala/services/propositor.py:559`

## 2. Diferenças explicáveis

Adoto **Δ = gravado − células de trabalho**. A saída recebida só mostra `sum(abs(Δ))`. O saldo líquido e a distribuição por sinal ficam **[nao verificado]**. `x_sonda.py:34`, `x_sonda_saida.txt:3`

| Situação | O que a regra atual permite concluir |
|---|---|
| **Férias, afastamento e outra ausência aprovada** | Se a ata fica `ausencia` e a célula trabalha, ambos somam um. Se a ata fica `ausencia` em célula de folga ou indeterminada, o mensal soma um a mais. Isso é compatível com a classificação da grade e viola a definição do **contador** O155. Uma falta aprovada em célula de trabalho pode dar o sinal contrário, pois o tipo vira `falta`. Uma `Justificativa` aprovada pode limpar o furo sem mudar o tipo do dia. `app/ponto/turnos.py:2608`, `app/escala/utils.py:1314`, `app/escala/utils.py:1330`, `app/ponto/services/fechamento.py:1292`, `app/docs/BACKLOG.md:1601` |
| **Admissão ou demissão no meio da janela** | Pode dar Δ negativo se a contagem bruta encontrar `trabalha=True` onde a grade diz `fora_vinculo`. O leitor trata a borda da demissão e a presença de fato na ata. Se as células respeitam a borda e os dois lados enxergam os mesmos dias, a admissão ou a demissão por si só produz Δ zero. `app/escala/services/leitor_celula.py:38`, `app/escala/services/leitor_celula.py:520`, `x_sonda.py:20` |
| **Novembro aberto, teto em ontem** | O teto existe no espelho de período exato e no cartão/PDF. O escritor atual dos dias previstos e a sonda original usam o fim da janela da empresa. Logo, o teto explica uma diferença ao comparar com o **visual recortado**. A parcela atribuível a ele nas 522 linhas fica **[nao verificado]**, e a saída tampouco traz o dia da captura ou o estado de 11 por empresa. `app/ponto/services/espelho.py:1281`, `app/relatorios/cartao_pela_celula.py:37`, `app/relatorios/pdf_espelho.py:196`, `app/folha/export.py:329`, `x_sonda.py:16`, `x_sonda_saida.txt:3` |
| **Célula nascida após o mensal** | Uma célula hoje `trabalha=True` com `gerada_em` posterior ao carimbo do mensal pode explicar Δ negativo. `previsto_em` e `derivado_em` são referências disponíveis. `atualizado_em` também muda por toque. O estado completo da ata e da célula na época fica **[nao verificado]**. `app/escala/models.py:1841`, `app/escala/models.py:1854`, `app/ponto/models.py:457`, `app/ponto/services/fechamento.py:1954` |
| **Competência já exportada** | O TXT vigente é apurado por empresa e competência. A guarda desta cópia barra o recálculo da 09/2026 nas empresas que entregaram a competência, e a leitura padrão devolve o gravado. Fora da guarda, a L-113 permite recalcular com trilha e preservação da versão anterior do TXT. A guarda explica por que uma diferença com a célula atual pode **persistir**. A causa original dessa diferença fica **[nao verificado]**. `app/folha/export.py:668`, `app/ponto/services/fechamento.py:22`, `app/ponto/services/fechamento.py:745`, `app/ponto/services/fechamento.py:764`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161` |

## 3. Entrada de obra

**O25 já faz certo quanto ao piso.** `piso_visual` deriva o início do DIO e do vínculo, sem consultar a primeira batida. **O155 ainda falha no contador** quando a grade e a célula respondem ao mesmo dia com os critérios diferentes demonstrados acima. Corrigir cadastro cabe se a célula descreve errado o vínculo ou a escala. Um aviso cabe quando o DP vê juntos um histórico sob guarda e a célula atual. Célula em folga corretamente cadastrada, com ausência corretamente aprovada e somada a `dias_previstos`, é **ESTRUTURA** pela regra O155. `app/ponto/services/espelho.py:42`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:124`, `CLAUDE.md:233`

Minha decisão de **não abrir agora** aplica a Entrada de Obra ao recorte fornecido. Os 350 colaboradores e os 3.793 dias medem a divergência bruta. O alcance da classe estrutural e eventual dinheiro errado já exportado ficam **[nao verificado]**. A entrada pede o alcance da classe que a cura resolve. O BACKLOG já indica a fila e o escopo de **cura + selo O155**. `x_sonda_saida.txt:3`, `CLAUDE.md:233`, `app/docs/BACKLOG.md:2283`

## 4. Sonda de leitura

Para `bin/sonda_leitura.sh --sombra <arquivo.py>`. O Python emite um JSON. O lançador emite seu próprio cabeçalho e usa arquivos auxiliares. A sonda abaixo teve a sintaxe e a reconciliação conferidas em memória. A execução na sombra fica **[nao verificado]**. `bin/sonda_leitura.sh:56`, `bin/sonda_leitura.sh:129`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:221`

`particao` conta cada fechamento divergente uma vez. `componentes` reconcilia o Δ com parcelas assinadas, que podem se compensar. Os colaboradores são distintos por grupo. `depois_de_ontem` mede a cauda visual à parte, usando o dia da execução por padrão. Os rótulos de ausência usam a cobertura aprovada atual. Retirar células nascidas após o carimbo aproxima a base antiga com o estado que ainda existe. O restante fica explícito em `saldo_sem_atribuicao` ou `saldo_sem_carimbo`. A guarda é contexto, sem atribuição automática de causa. `app/ponto/services/fechamento.py:1292`, `app/ponto/turnos.py:2876`, `app/ponto/models.py:457`, `app/escala/models.py:1841`, `app/relatorios/cartao_pela_celula.py:37`, `app/ponto/services/fechamento.py:745`

```python
import json
from collections import Counter, defaultdict

from django.db import DatabaseError, connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.models import CelulaDia
from escala.services.leitor_celula import AtaAgregadaSemMarcos, grade_da_celula
from folha.export import competencia_entregue
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.fechamento import GUARDA_COMPETENCIA
from ponto.turnos import TIPOS_AFASTADO, cobertura_ausencia_periodo
from relatorios.cartao_pela_celula import ate_ontem

HOJE_DA_SONDA_ORIGINAL = None  # Troque por uma data comprovada para reproduzir o teto antigo.


def sinal(n):
    return "positivo" if n > 0 else "negativo"


def somar(tabela, chave, pessoa, dias):
    linhas, pessoas, acumulado = tabela.get(chave, (0, set(), 0))
    pessoas.add(pessoa)
    tabela[chave] = linhas + 1, pessoas, acumulado + dias


def decompor(fech, inicio, fim, celulas, diferenca):
    # Reproduz apenas o predicado do escritor (fechamento.py:1292).
    try:
        grade = grade_da_celula(fech.colaborador, inicio, fim, celulas=celulas)
    except AtaAgregadaSemMarcos:
        return Counter({("grade_sem_marcos_lavrados", sinal(diferenca)): abs(diferenca)})
    carimbo = fech.previsto_em or fech.derivado_em
    cobertura, base = None, 0
    partes = Counter()
    for dia in grade["dias"]:
        data = dia["data"]
        celula = celulas.get(data)
        if celula is None:
            continue
        trabalho = int(celula.trabalha is True)
        if carimbo and celula.gerada_em > carimbo:
            if trabalho:
                partes["celula_nascida_apos_carimbo", "negativo"] += 1
            continue
        tipo = dia["tipo_dia"]
        conta = int(tipo in ("trabalho", "ausencia"))
        base += conta
        delta = conta - trabalho
        if not delta:
            continue
        if tipo == "fora_vinculo":
            admissao = fech.colaborador.data_admissao
            causa = "antes_admissao" if admissao and data < admissao else "borda_demissao"
        elif tipo in ("ausencia", "falta"):
            if cobertura is None:
                cobertura = cobertura_ausencia_periodo(fech.colaborador, inicio, fim, para="folha")
            ausencia = cobertura.get(data)
            if ausencia is None:
                causa = "ata_sem_ausencia_aprovada_atual"
            elif ausencia.tipo == "ferias":
                causa = "ferias_aprovadas_atuais"
            elif ausencia.tipo in TIPOS_AFASTADO or ausencia.tipo == "atestado_inss":
                causa = "afastamento_aprovado_atual"
            elif ausencia.tipo == "falta":
                causa = "falta_aprovada_atual"
            else:
                causa = "outra_ausencia_aprovada_atual"
        else:
            causa = "outro_delta_grade_celula"
        partes[causa, sinal(delta)] += abs(delta)
    saldo = fech.dias_previstos - base
    if saldo:
        causa = "saldo_sem_carimbo" if carimbo is None else "saldo_sem_atribuicao"
        partes[causa, sinal(saldo)] += abs(saldo)
    return partes


def tabela(dados, colunas):
    return [
        dict(zip(colunas, chave), linhas=n, colaboradores=len(pessoas), dias=dias)
        for chave, (n, pessoas, dias) in sorted(dados.items())
    ]


def medir():
    totais, pessoas, divergentes = Counter(), set(), set()
    particao, componentes, horizonte = {}, {}, {}
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '600s'")
        hoje = HOJE_DA_SONDA_ORIGINAL or timezone.localdate()
        for empresa in Empresa.objects.filter(pk__in=(2, 3, 4)):
            for mes in (9, 10, 11):
                inicio, fim = janela_fechamento(mes, 2026, empresa)
                fechamentos = list(FechamentoMensal.objects.filter(
                    colaborador__empresa=empresa, mes=mes, ano=2026,
                ).select_related("colaborador", "colaborador__empresa"))
                por_pessoa = defaultdict(dict)
                for celula in CelulaDia.objects.filter(
                    colaborador_id__in=[f.colaborador_id for f in fechamentos],
                    data__range=(inicio, fim),
                ):
                    por_pessoa[celula.colaborador_id][celula.data] = celula
                entregue = competencia_entregue(empresa.pk, mes, 2026)
                estado = ("guardada" if (mes, 2026) in GUARDA_COMPETENCIA
                          else "exportada_sem_guarda") if entregue else "sem_txt_vigente"
                teto = ate_ontem(fim, hoje=hoje)
                for fech in fechamentos:
                    cid = fech.colaborador_id
                    pessoas.add(cid)
                    celulas = por_pessoa.get(cid, {})
                    totais["linhas"] += 1
                    totais["sem_celula"] += not celulas
                    totais["sem_previsto_gravado"] += fech.dias_previstos is None
                    if not celulas or fech.dias_previstos is None:
                        continue
                    trabalho = sum(c.trabalha is True for c in celulas.values())
                    delta = fech.dias_previstos - trabalho
                    totais["comparaveis"] += 1
                    totais["dias_colab_trabalho"] += trabalho
                    if not delta:
                        continue
                    divergentes.add(cid)
                    totais["linhas_divergentes"] += 1
                    totais["delta_absoluto_dias"] += abs(delta)
                    partes = decompor(fech, inicio, fim, celulas, delta)
                    assert delta == sum(n if s == "positivo" else -n for (_, s), n in partes.items())
                    chave = (f"2026-{mes:02d}", sinal(delta), estado)
                    causas = "+".join(sorted({causa for causa, _ in partes}))
                    cauda = sum(c.trabalha is True for d, c in celulas.items() if d > teto)
                    recorte = "com_trabalho_apos_teto" if cauda else "sem_trabalho_apos_teto"
                    somar(particao, (*chave, causas, recorte), cid, abs(delta))
                    for (causa, direcao), n in partes.items():
                        somar(componentes, (*chave, causa, direcao), cid, n)
                    if cauda:
                        somar(horizonte, chave, cid, cauda)
    prefixo = ("competencia", "sinal_diferenca", "estado_txt")
    chaves = ("linhas", "comparaveis", "sem_celula", "sem_previsto_gravado",
              "dias_colab_trabalho", "linhas_divergentes", "delta_absoluto_dias")
    return {
        "totais": dict({k: totais[k] for k in chaves}, colabs=len(pessoas),
                       colabs_divergentes=len(divergentes)),
        "particao": tabela(particao, (*prefixo, "causas", "horizonte")),
        "componentes": tabela(componentes, (*prefixo, "causa", "sinal_parcela")),
        "depois_de_ontem": tabela(horizonte, prefixo),
        "erros": 0, "timeouts": 0,
    }


try:
    saida = medir()
except DatabaseError as erro:
    causa = erro.__cause__
    timeout = (getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)) == "57014"
    saida = dict(erros=int(not timeout), timeouts=int(timeout))
except Exception:
    saida = dict(erros=1, timeouts=0)
print(json.dumps(saida, ensure_ascii=True))
```

## 5. Cura, REDs e leis

**Menor cura candidata.** No escritor do mensal, contar `CelulaDia.trabalha is True` na janela do selo. Manter a lista atual da grade para os minutos, abonos e realizado. Na Prontidão, verificar se o denominador em minutos já responde por inteiro à condição de cegueira, pois uma mudança isolada do contador de positivo para zero hoje pode mudar o indicador mesmo com minutos positivos. Selar a leitura e a gravação pelo caminho real e medir o TXT byte a byte para o mesmo recorte. Nenhum juiz novo. Padrão literal **`Single Source of Truth / Aggregate Root`**, alias **`celula soberana / fonte unica`**. **Mão única**, pelo escritor em `ponto/` e pelo leitor em `folha/`. `app/docs/BACKLOG.md:1601`, `app/ponto/services/fechamento.py:1292`, `app/ponto/services/fechamento.py:1306`, `app/folha/export.py:1176`, `app/docs/GLOSSARIO.md:11`, `CLAUDE.md:11`, `CL

[truncado em 20000 de 22548 caracteres]

## 17/12 10:33 · sessao 0c58c918b407 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: reavaliar O196 quando a PAR liberar dia_pago.py | onde: app/docs/RELATO.md:4445

Percorri da **1626 (O177)** até a **1778 (O297)**, última linha completa do anexo. A **1779 (O298)** começa com a baixa de 11/12 e termina truncada. Usei a numeração do anexo para a ordem. A identidade Git da cópia com o hash informado fica [nao verificado]. `x_lista_1712aa.md:3` · `x_backlog_vivo.md:1626,1778–1779` · `app/docs/BACKLOG.md:1625,1777–1778`

A **O196 é a primeira obra que passa na entrada**, com o defeito ainda presente na cópia. A colisão com a PAR impede abrir a vaga agora. A moratória geral de ferramentas caiu com o comboio. O placar registra **19/20**, então os itens condicionados ao 20/20 seguem esperando. O B3 vale **por obra, no merge de mão única**. Estado individual de B3 fora dos registros citados [nao verificado]. `CLAUDE.md:233–238` · `app/docs/RELATO.md:4445,4469` · `app/docs/HANDOFF-SESSAO.md:35` · `bin/disjuntor.py:2374–2382,2400–2418`

### Linhas abertas ou com saldo, na ordem do anexo

| Linha | Julgamento |
|---|---|
| **O178 · O179 · O180** | **O178** fica na saída simples. O dado mais recente traz **2 colaboradores sem pauta**, uma BATIDA e um CADASTRO, e **0 pautas sem prazo**. Dias [nao verificado]. **O179** vai ao DP, com **2 colaboradores e 3 dias** na 10, sem TXT vigente no recorte. **O180** é CADASTRO pela L-099. A triagem de 10 a 12 mede **3.670 dias**, **3.628 sem vínculo válido** e **42 com outro vínculo válido em 6 colaboradores**. O censo mais amplo, de **5.531 dias em 213 colaboradores**, é outro recorte. A origem já veta plantio além da vigência, e a intervenção retroativa segue pela porta do DP e pelo `!` indicado na linha. `x_backlog_vivo.md:1627–1629` · `app/docs/LEIS.md:124` |
| **O184 · O185** | **O184** já teve a função retirada, com lápide na origem. **O185** perdeu o objeto com a retirada da `janela_auth` do deploy, inclusive o ramo de `--forcar` que motivava a fatia. `x_backlog_vivo.md:1633–1634` · `app/escala/utils.py:2287` · `app/docs/RELATO.md:3343,3404` |
| **O190 · O192 · O193** | **O190** espera a integração do `cert-ast`. **O192** pertence ao mesmo pouso. Hoje a porta arquiva só `app` e emite os três `tmpfs` para `/app`. Os **19 vestígios de root** e as **20 de 31 cópias** são medidas históricas do instrumento. A reprodução atual no caminho de dois projetos [nao verificado]. **O193** já consulta a pausa com dono, tanto para inibir alarme e cura quanto para resolver o alarme aberto. `x_backlog_vivo.md:1639,1641–1642` · `app/docs/BACKLOG.md:1336` · `bin/arvore_do_push.sh:80–81,97–100` · `app/core/esteira_vigia.py:521–531,588–601` |
| **O194 · O196** | **O194** cruza `cartorio.py` e `turnos.py` da PAR. A entrada unitária ainda distingue folga na guarda do dia corrente, enquanto o julgamento já recebe o encerramento do turno. O congelamento descrito na forma antiga [nao verificado]. O anexo mede **13 dias-colab** e identifica **1 colaborador em 2 dias** como caso, sem total de pessoas [nao verificado]. **O196** tem defeito vigente na foto e espera a PAR em `dia_pago.py`. A conferência está abaixo. `x_backlog_vivo.md:1643,1645` · `x_arquivos_em_voo.md:115–116,122` · `app/ponto/services/cartorio.py:1628–1637,2448–2456` · `app/ponto/supra_juiz.py:304` |
| **O201** | O selo de turno ainda procura a impressão no texto cru. A troca uniforme já foi descartada na própria linha. O censo histórico mede **5 de 268 pendentes só em prosa**, com **2** cuja própria impressão é comentário e **30 sítios** fora do alcance do removedor. A definição do que o selo deve reconhecer segue aberta. `x_backlog_vivo.md:1650` · `app/ponto/tests/test_contract_juiz_turno.py:29–35` · `app/ponto/tests/test_contract_juiz_celula.py:70–76` |
| **O206 · O210** | **O206** pousou. O saldo de prévia e clique cruza o `modal_fio.html` de DESLIGADO. **O210** é execução pela porta existente e cruza `fechamento.py` da PAR e de PREVISTO. Os **174 de 572 fechamentos** antecedem o apply dos três. Dias e recorte atual para outro apply [nao verificado]. `x_backlog_vivo.md:1655,1658` · `x_arquivos_em_voo.md:41,118,124` · `app/ponto/management/commands/recalcular_fechamento.py:114–134` |
| **O229** | Os itens de espelho cruzam HJ-071 e PAR. O item da borda de 60 min cruza o motor protegido. Os itens de atribuição e geometria pedem censo próprio, e a proposta de um juiz da chave esbarra no veto a juiz novo da própria linha. O anexo mede **16 dias em 9 pessoas** para atribuição silenciosa e **17 dias em 9** para falta de célula, sem união dos grupos [nao verificado]. O calendário segue no item nomeado pela linha, O197. `x_backlog_vivo.md:1660` · `x_arquivos_em_voo.md:48–49,113,117,122` · `app/ponto/services/espelho.py:1306–1308` |
| **O215 · O217 · O230** | **O215** pede medição TXT × TXT e pauta ao DP, com a 09 preservada. Há **1 linha** exemplificada, e o total [nao verificado]. **O217** já teve a medição de convergência. A bateria e a cura pertencem à O218, e o pareador cruza PAR. **O230** tem pouso 1 baixado. O pouso 2 é saldo de instrumento, com os RED c/d/f e o selo pendentes no anexo. `x_backlog_vivo.md:1661,1663–1664` · `x_arquivos_em_voo.md:122` | [nao verificado]
| **O243 · O246** | **O243** espera **20/20** para a obra de validação. O primeiro passo admitido antes do gatilho é cronometrar e publicar os **30 testes mais lentos**. **O246** espera O48 passo 2, RECALC-09 e O219. O censo histórico mede **112 dias em 60 colaboradores**, com **9 vetos** para o admin. Competência exportada fica sob o portão da L-113. `x_backlog_vivo.md:1668,1672` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/LEIS.md:160–161` |
| **O248 · O249 · O250** | **O248/O249** são complementos da O258. A cópia já tem `dia_encerrado` e `par_completo`, e o relâmpago chama o segundo. O saldo de selo da segunda porta [nao verificado]. Mexer nos juízes cruza `turnos.py` da PAR. **O250** já tem o escritor e o leitor ligado ao gerador do estado. O anexo registra saldo de pouso de instrumento. `x_backlog_vivo.md:1674–1676` · `x_arquivos_em_voo.md:122` · `app/ponto/turnos.py:2008,2191` · `app/ponto/management/commands/detectar_par_relampago.py:165–178` · `bin/raia_agente.sh:10–16` · `bin/gerar_estado.py:195–197` |
| **O252 · O257 · O258 · O260** | **O252** já tem a aprovação lendo `classificar_export`. O saldo cruza `folha/views.py` de UI-SETAS e PAR, além da sequência escrita com O48 passo 5. **O257** já delega a autoridade de TXT/holerite no caminho de `fonte_da_lavra`. A obra foi autorizada na sequência da fila, com `core/juizes.py` reservado. **O258** tem os dois juízes na cópia. A cauda é o censo e os crons que pedem predicado, com `turnos.py` e `core/juizes.py` em voo. **O260** já devolve o par de listas no retorno antecipado de `com_dias=True`. `x_backlog_vivo.md:1678,1681–1682,1684` · `x_arquivos_em_voo.md:53–54,122` · `app/folha/views.py:185–202` · `app/ponto/management/commands/gerar_celulas.py:192–215` · `app/ponto/turnos.py:2008,2191` · `app/folha/export.py:1342–1347` |
| **C7-DISPUTA · BUG-DIA-SEM-SAIDA** | **C7-DISPUTA** cruza `chamados/models.py` e `chamados/juizes.py` de DESLIGADO e `core/juizes.py` de UI-SETAS. **BUG-DIA-SEM-SAIDA** já tem dois passos no ar. O saldo de **25 sem pai e 30 com defeito curado** fica na fila de limbo/chamados, com `limbo_folgas.py` reservado. O achado original mede **26 dias**, com total de pessoas [nao verificado]. `x_backlog_vivo.md:1690–1691` · `x_arquivos_em_voo.md:5,9,53,137–138` |
| **BUG-RETRATO-VELHO · RETRATO-PDF-HORA** | A tela já consulta a autoridade de frescor. A invalidação por evento segue depois do **20/20** e cruza a frente de UI. No PDF, a origem do rótulo é o instante da geração, enquanto o recorte já tem acesso ao instante da lavra. Cabe aviso simples no leitor. O exemplo mede **1 colaborador**, com dias [nao verificado]. `x_backlog_vivo.md:1692–1693` · `x_arquivos_em_voo.md:55` · `app/folha/views_retrato.py:205–212,476–481` · `app/relatorios/pdf_base.py:70–74,145–151` |
| **BO-ATESTADO-409 · BO-B-DIAPAGO · INTERVALO-DECLARADO · HE-NAO-POR-MINUTO** | **ATESTADO** deixa recontagem, reenvio real e release do app. **BO-B** espera BO-A e `!` no motor da PAR, com **1.305 dias em 268 pessoas**. **INTERVALO** espera os BOs em curso. São **132 dias em 84 pessoas**, com emissão pela lâmpada e materialização cruzando DESLIGADO. **HE** é o saldo de tela que devolve a decisão quando entram minutos novos, com `ponto/views.py` reservado e **1 caso** nomeado. `x_backlog_vivo.md:1695–1696,1698–1699` · `x_arquivos_em_voo.md:15–18,39,113` |
| **VARREDURA-VIRA-EVENTO · CONTRATOS-RESTANTES · CARIMBO-SEM-VIGENCIA** | **VARREDURA** já está em curso. Os lotes têm pré-requisitos próprios, e os de geofence, cartório e ausência cruzam arquivos em voo. **CONTRATOS-RESTANTES** já deu baixa em E2/K6. O saldo E1 tem a condição do export da 10 e o saldo Folha tem a lei registrada como pendente. **CARIMBO** cruza `cartorio.py` da PAR. Pessoas e dias com edição posterior à lavra [nao verificado]. `x_backlog_vivo.md:1700–1701,1704` · `x_arquivos_em_voo.md:33–34,104,115` |
| **CONTADOR-PAREADOR · CONTADOR-AUSENCIA · TURNO-ABERTO-UM-EMISSOR** | Os dois contadores constam como no ar na linha-pai. O saldo D2 do pareador cruza `turnos.py` e a grade. O saldo em competência exportada do contador de ausência tem `!`. **TURNO-ABERTO** tem o item 3 no ar, o item 4 parado em lei (**469 de 3.550**) e os grupos A/C suspensos. `x_backlog_vivo.md:1701,1705–1706,1708` · `x_arquivos_em_voo.md:115,122` |
| **VIVA-DELEGA · Q-VIVAS-LEITORES** | **VIVA-DELEGA** está construída segundo o anexo. O saldo cruza `chamados/models.py` e `chamados/juizes.py` de DESLIGADO. **Q-VIVAS** começa pelo escritor em `veredito_celula.py`, reservado por PREVISTO. As **160 perguntas generosas na 10+11** e **2.963 na frota** são o universo do pré-filtro. Pessoas e dias efetivamente fechados pelo escritor [nao verificado]. `x_backlog_vivo.md:1713,1716` · `x_arquivos_em_voo.md:5,9,141` · `app/ponto/services/veredito_celula.py:218` |
| **VARREDURA-TRIAGEM · INTERMITENTE-K · INTERMITENTE-CONVOCACAO** | **VARREDURA-TRIAGEM** já tem a triagem e o primeiro lote. O saldo pede segunda medida dos vigias e depende dos eventos da obra maior. **INTERMITENTE-K** ainda lê o template vivo. A linha condiciona o brief ao censo e mantém a decisão de desenho, e a triagem registrada aponta saída ao DP. Pessoas e dias com mudança de largura [nao verificado]. **INTERMITENTE-CONVOCACAO** segue como cadastro na origem e cruza a porta da célula. `x_backlog_vivo.md:1718,1722–1723` · `app/docs/RELATO.md:2464` · `app/escala/utils.py:1479–1494` · `x_arquivos_em_voo.md:96,125` |
| **FERIADO-DIA-CHAVE · BUG-117 · O137-8932 · O137-K6** | **FERIADO-DIA-CHAVE** cruza `fechamento.py` e a régua da PAR. O calculador ainda exige `k in _feriados`; os dias efetivamente divergentes [nao verificado]. **BUG-117** cruza `chamados/juizes.py` de DESLIGADO, com **51 perguntas** no censo histórico e pessoas/dias [nao verificado]. **O137-8932** é baixa pela L-111, com a cadeia ainda na cópia e `folha/export.py` reservado. **O137-K6** já delega a `competencia_entregue`. `x_backlog_vivo.md:1727–1728,1730–1731` · `x_arquivos_em_voo.md:5,104,108,118` · `app/ponto/calculador/alimentacao.py:611–613` · `app/folha/export.py:165,193–205` · `app/chamados/services/passivo_validado.py:132–145` · `app/docs/LEIS.md:139` |
| **PORTAO-FATURAMENTO-RESTO · FALTA-ACIMA-DO-PREVISTO · GEOFENCE · AUTORIDADE-DE-FOTO · CRON-SOMBRA** | **PORTAO** espera o lote EVENTO. **FALTA** é verificação de dono para **1 colaborador em 1 dia**, e a eventual cura vai à família de feriado da PAR. **GEOFENCE** já tem a migração no leitor de alertas e no ping; o censo antigo traz **0 de 261 ocorrências** mudando no primeiro e **5 pings** no segundo, sem total de pessoas e dias [nao verificado]. **FOTO** espera autoridade declarada e cruza `foto_recebida.py`. **CRON-SOMBRA** já ganhou outra janela na obra da virada. Recorrência atual do estouro [nao verificado]. `x_backlog_vivo.md:1733,1735–1737,1739` · `x_arquivos_em_voo.md:2,34,39,104,118` · `app/ponto/services/geofence.py:410–435` · `app/ponto/views.py:3236–3240` · `app/config/crons.py:229–242` |
| **O262 · O265 · O266 · O267 · O268** | **O262** já declarou a célula. O saldo de migração tem o portão do export e os **1.256 dias-colab/47 pessoas na 10** e **1.329/68 na 09** históricos. **O265** está condicionado ao export da 10; a satisfação desse portão para a fatia [nao verificado]. **O266** já tem `_outro_vinculo_cobre` delegando; mexer no registro cruza `core/juizes.py`. **O267** já tem a coluna e a fonte, com **1.546 dias** na medida da linha. **O268** tem o portão do export e cruza `detectar_ausencias.py` de DESLIGADO e `ausencia.py` de PREVISTO. `x_backlog_vivo.md:1741,1746–1749` · `x_arquivos_em_voo.md:33,53,139` · `app/ponto/management/commands/gerar_celulas.py:269–280` · `app/templates/folha/_retrato_lista.html:31` · `app/folha/fora_da_folha.py:129–139` |
| **O269 · O270 · O275 · O276 · O277 · O279** | **O269** ainda tem a prova do leitor do TXT e o DIFF antes do apply, e cruza `dia_pago.py`. **O270** cruza o motor e as regras da PAR. A medida é **15 dias em 4 pessoas**, com CCT por confirmar; o cadastro de 60 min de um caso já tem saída ao admin. **O275** espera a lei FORMA A × B e cruza cadastro de escala, reservado. **O276** já testa o teto no fecho do par; eventual saldo cruza `turnos.py` da PAR, com **8 dias em 6 pessoas** no achado original. **O277** depende da O275 e cruza o motor. **O279** segue parado pela decisão registrada sobre a automação da sessão; a medida refere-se a **37 ticks**, com colaboradores e dias de produto [nao verificado]. `x_backlog_vivo.md:1750–1751,1756–1759` · `x_arquivos_em_voo.md:85,110,113,116,122,135–136` · `app/ponto/turnos.py:1433–1460` |
| **O280 · V3-BATERIA · O281 · O282 · O284 · O285 · O287** | **O280/V3-BATERIA/O287** formam a mesma obra. A troca espera bateria, esmeril e `!`, e cruza o motor da PAR. **O281** ainda é censo, com os ramos de motor reservados. **O282** depende da medida do item 3 da O281 e cruza fechamento e geofence. **O284 A** já usa job e deixa clique; **B** pertence à O280. **O285** ainda força `--recalcular`, embora o command ofereça `--lido` na origem. Cabe encaminhar a opção existente; pessoas e dias cujo gravado foi alterado pelo uso do wrapper [nao verificado]. O pouso foi associado ao instrumento da O250. `x_backlog_vivo.md:1676,1760–1766,1768` · `x_arquivos_em_voo.md:34,113,118` · `app/relatorios/views.py:1287–1307` · `bin/simular_folha.sh:67–77,96–99` · `app/folha/management/commands/simular_folha.py:94–131` |
| **O293 · O294 · O296** | **O293** fica sem obra. As parcelas batem, com **100 carimbos antigos** sem as parcelas. **O294** fica no registro da 09 exportada. O dado traz **1 linha vigente contra 13 na conta**, sem a troca de rubrica do relato antigo. **O296** cabe em edição simples de comentário, com `!` no sítio protegido do motor, também reservado por PAR. A medida é **10 comentários**, sem alcance em dias [nao verificado]. `x_backlog_vivo.md:1774–1775,1777` · `x_arquivos_em_voo.md:113` |

As demais linhas completas do trecho têm baixa, pouso, absorção, premissa refutada ou medição concluída no anexo. Isso inclui **O177, O181–O183, O186–O189, O191, O195, O197–O200, O202–O205, O207, O209, O213, O216, O231, O233, O235, RELATO-CURTO-SELO, O244–O245, O247, O251, O253–O254, O259, BUG-LINHA-X-BADGE, BUG-SOBRA e seu saldo, O261, BO-FERIADO, C7-TELA, PORTA-CELULA, E6-NONE, GRADE-ESC, REGEN-EXPORTADA, HOOK-PAREI, ATA-NAO-DISPENSA, CONCORDE-B/PREVISTO, SONDA-PARA-O-RONALD, FOLGA-CONTESTA, ESPELHO-VERDADE, os dois bugs de célula/folga, INTERMITENTE-BATIDA-SOLTA, C5, HAIKU, ESPELHO-FERIADO, LISTA-POR-COMPETENCIA, PORTAO-A1, SOMBRA-SH, UI-PILULAS, VIGIA-FIO, O263/O263-FT, O264, O271–O274, O278, O283, O286, O288–O292, O295 e O297**. `x_backlog_vivo.md:1626–1778` [nao verificado]

### O196, pronta pela entrada e travada pela PAR

- **Defeito e medida.** `foto()` só lê `FechamentoMensal`. O `--apply` fotografa antes e depois de chamar a porta que também relavra `DiaPago`. A medida raspada tem **597 colaboradores com linha diária e 625 na foto mensal**. O total de dias distintos fica [nao verificado]. Um aviso pode expor a limitação, mas a evidência que falta é o antes/depois das linhas diárias. Cadastro fica fora da origem deste defeito. `x_backlog_vivo.md:1645` · `app/ponto/management/commands/recalcular_fechamento.py:57–70,121–146` · `app/ponto/services/fechamento.py:1425–1452,1488–1507`
- **Arquivos e campo.** A cura prevista passa pelo command que escreve a foto e pelo contrato de `ponto/services/dia_pago.py::lavrar`, que substitui linhas por colaborador, competência e versão. A porta chama a versão `motor` e também `oraculo` a partir da 10/2026. O calendário e o portão da folha leem a diária de `motor`. O snapshot avulso é o consumidor a migrar para a foto da porta. O arquivo em comum é **`app/ponto/services/dia_pago.py`**, reservado pela PAR. `app/ponto/management/commands/recalcular_fechamento.py:130–146` · `app/ponto/services/dia_pago.py:394–395,879` · `app/ponto/services/fechamento.py:1425–1452,1473–1507` · `app/colaboradores/services/calendario.py:395–411` · `app/folha/porta_export.py:290` · `bin/snapshot_relavratura_10_2026.py:4–12,25–38` · `app/docs/RELATO.md:4445` · `x_arquivos_em_voo.md:116`
- **RED pela regra.** Em teste da porta, uma relavratura que altere uma diária e deixe as rubricas mensais iguais tem de aparecer na foto com o dia e a versão alterados. A foto atual acusa zero nesse caso porque só compara rubricas mensais. O teste da O208 já dá o molde do caso em que muda um único campo. **Mão única**, pelos caminhos em `ponto/`. O B3 incide no merge se estiver armado para a obra. `x_backlog_vivo.md:1645` · `app/docs/LEIS.md:138` · `app/ponto/management/commands/recalcular_fechamento.py:156–164` · `app/ponto/tests/test_o208_contador_do_recalculo.py:60–82` · `bin/mao_unica.py:199–213` · `bin/disjuntor.py:2374–2382`

Nenhuma sonda nova é indispensável para decidir esta vaga. O alcance da O196 já passa na entrada, e uma contagem adicional deixa a mesma colisão com a PAR. As medições de O215 e O243 são os próprios próximos passos dessas linhas, sem abertura de obra de construção. `x_backlog_vivo.md:1645,1661,1668` · `app/docs/RELATO.md:4445`

_3715 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
