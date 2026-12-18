# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 12:43** · publicado em **18/12/2026 12:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 12:43 · sessao e00391bc4e95 · - · - · origem=Ronald (tmux)

Partes (b) e (d) enviadas ao agente principal, com referências e classificação de cada família identificada.

Nas cinco categorias adicionais de x_1, contei 139 registros visíveis.

| Tipo | Ambiente | Código | Superada/cancelada | Indeterminado | Minutos ambiente |
|---|---:|---:|---:|---:|---:|
| Outro | 21 | 0 | 22 | 49 | 142 |
| Pouso | 4 | 0 | 2 | 4 | 54 | [nao verificado]
| Leitura | 0 | 0 | 0 | 2 | 0 |
| Sonda sombra | 2 | 0 | 1 | 18 | 115 |
| Selos host | 2 | 0 | 0 | 12 | 211 |
| Total | 29 | 0 | 25 | 85 | 522 |

Fonte x_1, corroborada quando possível por x_4. Dezoito registros de ambiente nas categorias examinadas têm duração conhecida? **13 têm duração conhecida, 16 não têm.** O agregado contém 38 vermelhos adicionais sem linha individual [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 18/12 12:43 · sessao 8a94e4cb77c3 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: decidir o alcance da fatia e resolver o PRONTO de frota | onde: app/docs/CORTES.md:710

## 1. HE paga que sobe

**A dobra é devida pela lei. A condição literal do PRONTO não fica cumprida.** `app/docs/LEIS.md:117`, `x_2_aval_reduz.txt:1`.

A L-097, lida com suas emendas, determina:

- 30/09 — bloqueio da HE das pontas sem autorização, com vigência desde a competência 09.
- 25/11 — a saída após o marco conta no trabalhado e no noturno, com HE pendente.
- 27/11 — “feriado trabalhado e lei, paga direto pelo ciclo, nao entra no filtro de autorizar HE”.
- 29/11 — consulta vazia de decisões difere de consulta não realizada.
- 17/12 — a HE pendente acima do limite retém somente o colaborador. `app/docs/LEIS.md:117`.

A L-086 teve sua cláusula de feriado previsto revogada. A dobra segue o ciclo cadastrado, com pagamento simples no 12x36 por padrão e possibilidade de dobra pela CCT. `app/docs/LEIS.md:120`, `app/core/regua_cct.py:477-478`.

**Conferência na main:** o motor já aplica a dobra diretamente quando há par fechado, duração positiva e feriado devido pelo ciclo. O escritor registra HE100 e HE100-feriado. Existe teste com 480 minutos previstos e trabalhados que exige 480 minutos de dobra. Pagamentos concretos de outros colaboradores em produção ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:1037`, `app/ponto/motor_calculo_v2.py:2012`, `app/ponto/motor_calculo_v2.py:3121-3127`, `app/ponto/tests/test_o280_bateria_da_lei.py:1520-1534`.

| Colab | Aumento de HE100 em A e B | Fonte |
|---|---:|---|
| col129 | 1.296 min | `x_1_numeros.md:8`, `x_1_numeros.md:12` |
| col155 | 432 min | `x_1_numeros.md:14`, `x_1_numeros.md:16` |
| **Total** | **1.728 min** | `x_1_numeros.md:17`, `x_1_numeros.md:19` |

A dobra dispensa autorização pela L-097. Contudo, integra contabilmente a HE100 paga sem decisão, e o aval x_2 não contém exceção para essa rubrica. A LEI-AKITA 9 exige o cumprimento literal da condição. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:2012`, `CLAUDE.md:31-32`, `x_2_aval_reduz.txt:1`.

## 2. Alcance

**Existe lacuna para conciliar o alcance autorizado com a regra de negócio.** O corte TETO-VIRA-AVISO determina a cura pela regra e proíbe restringi-la aos dez casos. O aval posterior reduz expressamente a construção aos 11 pares. A L-123 continua exigindo cura pela classe. `app/docs/CORTES.md:710`, `x_2_aval_reduz.txt:1`, `app/docs/LEIS.md:146`.

Não foi localizado predicado existente que separe os 11 dos três domingos adicionais. `turno_cruza_meia_noite` compara os marcos previstos, enquanto o pareador considera batidas, duração e envelope. Uma distinção adicional pela geometria ou pelo cadastro fica [nao verificado]. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:1437-1463`.

**A opção A pode atingir o gravado da competência 10 por evento.** A única competência na `GUARDA_COMPETENCIA` é 09/2026. O recálculo genérico escreve nas demais, conforme a L-113 e o corte COMP11-SEM-TRAVA. `app/ponto/services/fechamento.py:39-54`, `app/ponto/services/fechamento.py:773-775`, `app/ponto/services/fechamento.py:1390-1420`, `app/ponto/services/fechamento.py:2255-2267`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:714`.

A trava da célula protege seu DNA. O mensal continua sujeito ao recálculo. `app/ponto/portas/celula.py:336-345`, `app/ponto/services/fechamento.py:1390-1420`.

## 3. Leis candidatas que não resolvem a questão restante

- L-085 nao responde porque define o dia de pertença da jornada. `app/docs/LEIS.md:119`.
- L-086 nao responde porque define quando a dobra é devida, sem definir a exceção ao PRONTO de frota. `app/docs/LEIS.md:120`.
- CORTE-CADERNO-1330-4 nao responde porque trata do cadastro de trabalho em feriado. `app/docs/CORTES.md:649`.
- RAMO2-LEI-A nao responde porque trata da herança entre pares. `app/docs/CORTES.md:683`.
- LEI-AKITA 4 nao responde porque manda procurar a lei existente, sem resolver a divergência de alcance. `CLAUDE.md:19-21`.
- LEI-AKITA 9 nao responde porque delimita o aval, sem fornecer o predicado dos 11 pares. `CLAUDE.md:31-32`.
- L-123 nao responde porque exige cura pela classe, sem determinar uma classe menor que separe os três domingos adicionais. `app/docs/LEIS.md:146`.
- L-099 nao responde porque distingue os donos das divergências, sem distinguir esses conjuntos de pares. `app/docs/LEIS.md:124`.
- L-020 nao responde porque congela os marcos da célula. `app/docs/LEIS.md:71`.
- L-113 nao responde porque disciplina o recálculo e a preservação do TXT anterior. `app/docs/LEIS.md:160-161`.

## 4. Pergunta de alcance

Qual alcance vale nesta fatia, diante da L-123 e do aval reduzido? `app/docs/LEIS.md:146`, `x_2_aval_reduz.txt:1`.  
**A:** pela classe, mais três domingos na comp 10, dois colabs, +1.626,6 min trabalhados, +1.755,6 noturnos e +180 de intrajornada. `x_1_numeros.md:18`.  
**B:** somente os 11 pares, zero de alteração medida na comp 10, três domingos conservados no corte atual e dois colabs atingidos por essa diferença. Predicado de separação [nao verificado]. `x_1_numeros.md:19-22`.  
Em ambas, +1.728 min de HE100 devida em dois colabs na comp 11. Os dois pares da comp 12 ficaram fora da medição. `x_1_numeros.md:3`, `x_1_numeros.md:17-19`.

**RESPOSTA 1: nao cumprida** — L-097 e L-004. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:62`.

**RESPOSTA 2: lacuna** — L-123, LEI-AKITA 9 e divergência entre o corte anterior e o aval reduzido. `app/docs/LEIS.md:146`, `CLAUDE.md:31-32`, `app/docs/CORTES.md:710`, `x_2_aval_reduz.txt:1`.

## 18/12 12:43 · sessao 006a817c96b6 · - · - · origem=Ronald (tmux)

Inventários concluídos e enviados ao agente principal.

- `bin/disjuntor.py:1-4947` — 220/220 declarações classificadas.
- `bin/hook_stop_fila1.py:1-1977` — 87/87 declarações classificadas.
- Inteira, anexo x1 — 12 ambiente, 1 código, 148 superadas/canceladas, 12 indeterminadas. Uma linha do agregado permanece [nao verificado].
- Volta, anexo x1 — 14 ambiente, 0 código, 6 superadas/canceladas, 94 indeterminadas.

Leitura exclusivamente estática. Nenhum arquivo criado, editado ou apagado.

## 18/12 12:43 · sessao a84070c0e745 · - · - · origem=Ronald (tmux)

Leitura concluída. Enviei ao coordenador os 32 blocos do wrapper, 14 da suite, 11 do `rc_sem_colher` e 10 da ACORDA, com referências, classificação, cortes mistos e contagens reconciliadas. Incluí os três executáveis auxiliares ligados à ACORDA. [nao verificado]

No x_1, identifiquei 355 registros visíveis de recorte, dos quais 1 AMBIENTE (6 minutos), 7 CÓDIGO, 11 SUPERADA/CANCELADA e 336 INDETERMINADO. Os quatro registros visíveis de mutantes permanecem INDETERMINADOS. As divergências perante os agregados foram explicitadas.

Nenhum arquivo criado, editado ou apagado.

## 18/12 12:42 · sessao 9fdf40c872e7 · - · - · origem=Ronald (tmux)

**Q2 — lacuna de alcance.**

- `turno_cruza_meia_noite` classifica exclusivamente pelos marcos previstos, mediante `hf <= hi`. O pareador recebe batidas, marcos e papéis da ata. Não recebe o estado da competência. `app/escala/servico_jornada.py:104`, `app/ponto/turnos.py:1177`, `app/ponto/turnos.py:1958`.
- Não encontrei predicado de regra que separe exatamente os onze pares dos três domingos adicionais. O predicado de competência entregue tampouco separa os conjuntos, pois o aval de origem identifica a comp 11 como exportada. `app/folha/export.py:668`, `app/docs/CORTES.md:707`.
- A opção A pode alterar o gravado da comp 10 quando houver recálculo por evento. `GUARDA_COMPETENCIA` contém exclusivamente 09/2026, e o recálculo consulta essa guarda antes de escrever. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:773`, `app/ponto/services/fechamento.py:1940`, `app/ponto/services/fechamento.py:2266`.
- A guarda de regeneração da célula protege seu DNA. O escritor mensal continua autorizado a gravar `FechamentoMensal` e `DiaPago` de competências exportadas fora da guarda temporária. `app/ponto/portas/celula.py:336`, `app/ponto/services/fechamento.py:698`, `app/ponto/services/fechamento.py:1417`, `app/ponto/services/fechamento.py:1462`.
- O corte de 17/12 manda curar pela regra e proíbe limitar aos casos de origem. O corte seguinte autoriza expressamente os recálculos das comps 10 e 11 por evento. O aval x_2 posterior reduz a construção aos onze pares e proíbe tocar exportada. A tensão com L-123 permanece sem predicado de regra demonstrado. `app/docs/CORTES.md:710`, `app/docs/CORTES.md:714`, `app/docs/LEIS.md:146`, `CLAUDE.md:31`.

O custo adicional de A, segundo x_1, alcança dois colaboradores na comp 10, com 1.626,6 min trabalhados, 1.755,6 min de noturno e 180 min de intrajornada. B apresenta zero nesses deltas adicionais. A antecipação dos três domingos adicionais fica [nao verificado].

## 18/12 12:42 · sessao f3f71326527f · - · - · origem=Ronald (tmux)

**Questão 2: lacuna.** O aval x_2 restringe a autorização aos 11 pares. A LEI-AKITA 9 exige escopo literal (`CLAUDE.md:31-32`), enquanto a L-123 exige cura pela classe (`app/docs/LEIS.md:146`). O corte anterior determinou expressamente a cura pela regra e proibiu restringi-la aos dez casos (`app/docs/CORTES.md:710`). O aval posterior restringe o escopo sem fornecer um predicado que concilie essas exigências.

- L-099 não responde porque distingue donos de divergências, sem distinguir os 11 pares dos três adicionais (`app/docs/LEIS.md:124`).
- L-020 não responde porque congela dia e marcos da célula, enquanto o realizado é apurado pelo juiz (`app/docs/LEIS.md:71`, `app/ponto/turnos.py:1437-1463`).
- L-113 não responde porque disciplina recálculo e trilha, sem separar as classes de pares (`app/docs/LEIS.md:160-161`).
- L-124 não responde porque o passado fica congelado até fato novo, que permite recálculo (`app/docs/LEIS.md:147`).

**A comp 10 pode ser regravada por evento.** A guarda contém somente 09/2026 e a comp 10 foi expressamente retirada (`app/ponto/services/fechamento.py:39-54`). O recálculo por evento escreve o mensal fora dessa guarda (`app/ponto/services/fechamento.py:773-775`, `:1390-1420`, `:2255-2267`). A L-113 e o corte vigente permitem esse recálculo (`app/docs/LEIS.md:161`, `app/docs/CORTES.md:714`).

Não foi encontrado predicado que separe os 11 dos três adicionais. O predicado dado compara os marcos do turno previsto (`app/escala/servico_jornada.py:104-111`). Uma distinção geométrica adicional fica [nao verificado].

## 18/12 12:42 · sessao 2e3fd0a4d682 · - · - · origem=Ronald (tmux)

**RESPOSTA 1: nao cumprida.** A L-097 manda pagar diretamente o feriado devido pelo ciclo, sem autorização. O escritor registra esse pagamento nos campos HE100 e HE100-feriado. O aval literal não exclui essa rubrica, que subiu 1.728 minutos em dois colaboradores nas duas opções. Portanto, a dobra está correta pela lei e a comparação literal do PRONTO falha. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:2012`, `x_1_numeros.md:5-14`.

A main já calcula diretamente essa dobra quando existe par fechado, base efetiva positiva e feriado devido pelo ciclo. Há testes escritos com 480 minutos de dobra para 480 minutos previstos e realizados, inclusive com escala prevista. Outros pagamentos concretos em produção ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:3045-3057`, `app/ponto/motor_calculo_v2.py:3121-3127`, `app/ponto/tests/test_o280_bateria_da_lei.py:1520-1534`, `app/ponto/tests/test_o280_bateria_da_lei.py:1550-1565`.

O ciclo 12x36 paga horas simples por padrão, com possível exceção declarada em CCT. `app/docs/LEIS.md:120`, `app/ponto/motor_calculo_v2.py:3925`, `app/core/regua_cct.py:477-478`.

- L-085 nao responde porque define o dia de pertença da jornada. `app/docs/LEIS.md:119`.
- CORTE-CADERNO-1330-4 nao responde porque define o alcance do cadastro de trabalho em feriado. `app/docs/CORTES.md:649`.
- RAMO2-LEI-A nao responde porque define herança de pares no feriado. `app/docs/CORTES.md:683`.
- AVISO-12X36-CLAUSULA-LIGADA nao responde porque trata especificamente folga-feriado no 12x36 com dobra ligada por CCT. `app/docs/BACKLOG.md:3354`.

## 18/12 12:40 · sessao 65654ec4e4a5 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte de 950 testes e RED-CERTO | onde: app/ponto/services/efeito_mensal.py:95

## O317 f4 — causa e cura dos três vermelhos

### 1. `test_r5_vizinha_mantem_pedido_duravel`

O contexto autorizava o despacho tardio quando encontrava uma lavra de qualquer competência. Isso explica a lavra antecipada da vizinha observada no x_1.

A cura passa a consultar a chave completa `(empresa, colaborador, mês, ano)` pela prova existente no contexto do ato. O escritor mensal continua responsável pela conferência dos insumos e pela baixa do pedido. `app/ponto/services/efeito_mensal.py:83,95` · `app/ponto/portas/celula.py:1538,1550` · `app/ponto/services/fechamento.py:774,1060`

As asserções do R5 foram preservadas. O D6 continua exigindo baixa do pedido tardio no mesmo ato, com exatamente uma lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:231,1427`

### 2. `test_RED_mensal_da_celula_lavrado_sob_cerca`

O escritor já recebe `ato=contexto_da_lavra()`. A fixture passou a executar o contexto real sobre a mesma fila transacional simulada e a capturar o contexto pertencente ao efeito agendado. [nao verificado]

A asserção exige todos os argumentos anteriores, uma única chamada e a identidade do `ContextoDaLavra` daquele ato. `app/ponto/services/fechamento.py:2542` · `app/chamados/tests/test_e4b_c4v7_memoria.py:207,233,248`

### 3. `test_cerca_do_posto_retrata_e_julga_no_contexto_do_ato`

O x_1 apresenta atas idênticas, ambas com 540 minutos previstos. A fixture agora apresenta uma ata com zero minutos previstos e impressão vencida, exigindo julgamento inclusive pelo caminho `nunca_bateu`.

O teste exige a correção para **540 minutos previstos**, o chamado resolvido, pelo menos dois despachos e exatamente uma lavra mensal e diária. `app/ponto/services/cartorio.py:775,1477` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1606,1616`

A rota de produção liga a reavaliação do posto à retratação e ao julgamento pelo signal do chamado. Se a ata continuar incorreta após esse ajuste, o defeito será nessa rota de produção. Sua execução efetiva permanece **[nao verificado]**. `app/ponto/signals.py:333` · `app/ponto/services/geofence.py:452` · `app/chamados/signals.py:243`

## Quem mais produz pedido durável

A emissão está concentrada em `_emitir_pedido_recalculo`, por dois caminhos da regeneração. `app/ponto/portas/celula.py:413,420,1543`

| Produtor | Efeito da cura |
|---|---|
| Regeneração ordinária | Registra o pedido no contexto. Despacha imediatamente se sua chave já possui prova. `app/ponto/portas/celula.py:414,1550` |
| REGEN exportada | Conserva a baixa direta da chave confirmada. Os demais pedidos passam pela regra da chave específica. `app/ponto/portas/regen_exportada.py:299,304` |
| Alteração do vínculo, vigência, âncora, trabalho em feriado e correção retroativa | Recebem a cura pela porta comum de regeneração. `app/colaboradores/services/vinculo.py:357,943` · `app/escala/signals.py:73,125` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233` |
| Foto de folgas e regeneração por dia | Recebem a mesma regra quando produzem pedido durável. `app/escala/folgas.py:308` · `app/ponto/portas/celula.py:1299` |

As chamadas explicitamente futuras da escala automática, as regenerações com `recalculo=False` e as correções que fornecem `apos_julgar` seguem suas respectivas rotas existentes. A condição de emissão durável permanece em `app/ponto/portas/celula.py:281`. Chamadores em `app/escala/services/escala_auto_executor.py:107,147` · `app/colaboradores/services/vinculo.py:992` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/folgas.py:393,408`.

## Mutantes f4

Cada bloco é independente. Todos passaram em `git apply --check`. A morte por asserção será aferida pelo Code **[nao verificado]**.

### `f4_qualquer_pedido`

Restaura a causa da regressão. O R5 deve acusar a lavra antecipada da competência vizinha em `app/chamados/tests/test_o317_b1_lavra_unica.py:231`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -96,7 +96,8 @@
         self._registrar(_PedidoDoAto(pk))
         # Só a lavra já confirmada desta pessoa e competência justifica o
         # despacho tardio no ato. O escritor ainda confere os insumos e dá baixa.
-        return self.prova(chave) is not None
+        conn = transaction.get_connection()
+        return bool(self.confirmadas) or any(isinstance(e[1], _RegistroDaLavra) for e in conn.run_on_commit)
 
     def pedidos_pendentes(self):
         conn = transaction.get_connection()
```

### `f4_nunca_despacha`

Elimina o despacho de qualquer pedido tardio. O D6 deve acusar a ausência da baixa em `app/chamados/tests/test_o317_b1_lavra_unica.py:1429`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -96,7 +96,7 @@
         self._registrar(_PedidoDoAto(pk))
         # Só a lavra já confirmada desta pessoa e competência justifica o
         # despacho tardio no ato. O escritor ainda confere os insumos e dá baixa.
-        return self.prova(chave) is not None
+        return False
 
     def pedidos_pendentes(self):
         conn = transaction.get_connection()
```

### `f4_ato_alheio`

Entrega ao escritor um contexto recém-criado. O teste mensal sob a cerca deve acusar a identidade incorreta do argumento em `app/chamados/tests/test_e4b_c4v7_memoria.py:250`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2535,11 +2535,11 @@
         return 'exportada'
     if competencia_trancada(empresa_id, mes, ano):
         return None
-    from ponto.services.efeito_mensal import contexto_da_lavra
+    from ponto.services.efeito_mensal import ContextoDaLavra
 
     _, barrados = recalcular_fechamento_mes(
         mes, ano, empresa_id=empresa_id, colaborador_ids=[colaborador.pk],
-        propagar_falha=True, retornar_barrados=True, ato=contexto_da_lavra())
+        propagar_falha=True, retornar_barrados=True, ato=ContextoDaLavra())
     return barrados.get(colaborador.pk)
 
 
```

Para a cerca do posto, o mutante D10b do x_2 continua aplicável. A testemunha é a contagem de lavras em `app/chamados/tests/test_o317_b1_lavra_unica.py:1620`.

## Mutantes do x_2 que deixaram de aplicar

Dos 16 blocos fornecidos, D3 e D6c precisaram ser refeitos devido à nova assinatura de `registrar_pedido`. Os outros 14 passaram individualmente em `git apply --check`.

### D3 refeito

Testemunha do rollback de savepoint. `app/chamados/tests/test_o317_b1_lavra_unica.py:922`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -90,7 +90,7 @@
         return self.confirmadas.get(chave)
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk, chave):
         self._registrar(_PedidoDoAto(pk))
```

### D6c refeito

Testemunha do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1429`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1547,7 +1547,7 @@
             baixar_pedido_recalculo(evento, agora)
         else:
             eventos.append(evento)
-            if contexto_da_lavra().registrar_pedido(evento.pk, chave):
+            if contexto_da_lavra().registrar_pedido(evento.pk, chave) and False:
                 from ponto.services.fechamento import recalcular_por_evento
 
                 recalcular_por_evento(colaborador, evento.data, motivo=motivo, serializar=True)
```

## Entrega

AST dos quatro arquivos alterados e `git diff --check` passaram. Os três mutantes f4 e os dois blocos refeitos passaram individualmente na verificação de aplicabilidade. Suíte, RED por asserção, morte dos mutantes e igualdade financeira **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=`ponto/services/efeito_mensal.py:95`, testemunha=competência confirmada no contexto, RED=`test_r5_vizinha_mantem_pedido_duravel`, quem-mais-le=`ponto/portas/celula.py:1550`, `ponto/services/fechamento.py:1060`, juizes novos=0, padrao=escritor único.

**Perguntas de lei: 0.**

## 18/12 12:35 · sessao e645d12c2bfc · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**RESUMO: achado | proximo: Code rodar RED-CERTO, suíte e mutantes | onde: [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-122517/app/r.md:1)** [nao verificado]

Construção c70 entregue, com os 21 vermelhos de x_1 documentados.

Três mutantes preparados:

- `c70_b_i28_sem_relato_do_par` — suprime a linha CxR da cauda.
- `c70_b_o272b_sem_releitura` — elimina a segunda publicação CxR.
- `c70_c62_heranca_reescreve_bordas` — reintroduz a mistura de bordas pela herança.

Os três passaram em `git apply --check`. [Diffs e RED esperado](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-122517/app/r.md:67).

**Achado:** três casos L-084 conservam divergências da grade do espelho. As contas e expectativas estão registradas no [laudo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-122517/app/r.md:15).

Sintaxe, censo estático e hashes conferidos. Suíte, mypy, morte dos mutantes, aplicabilidade exata dos mutantes c69 e impacto na frota [nao verificado]. [nao verificado]

## 18/12 12:32 · sessao d719e0acc94e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/ponto/turnos.py:1440-1457

```python
# MOTOR-LE-O-TURNO — MOTOR-REDUZ-1812-1135.
# Executar pelo shell Django da sombra.
# Execucao e tempo de processamento [nao verificado].

import datetime as dt
import json
import linecache
import logging
import sys
from collections import Counter, defaultdict
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core import feriados as FER
from escala.alimentacao import vinculo_do_dia_carregado
from escala.regua_defesa import perto_do_marco, RAIO_DO_MARCO_MIN
from escala.servico_jornada import turno_cruza_meia_noite
from folha.export import (
    competencia_entregue,
    eventos_do_fechamento_da_competencia,
)
from ponto import turnos as T, janela_he as J, janelas
from ponto import motor_calculo_v2 as MV
from ponto.models import Batida, DecisaoHE
from ponto.services import fechamento as F, dia_pago as DP
from ponto.services import he_pendente_lavrado as H
from ponto.services.veredito_celula import _marcos_do_dia

D = dt.date
M = MV.MotorBase
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
COMPS = ((2026, 10), (2026, 11))
NV = '[nao verificado]'
EPS = 1e-6

# Identidades exatas do x_1, inclusive os tres pares da comp12.
# Estes tres entram na selecao B e na conferencia de identidade.
# A publicacao financeira fica nas comps10/11.
ORIGEM = {
    (129, '2026-10-25T17:30:12.069865-03:00',
          '2026-10-26T06:30:29.198318-03:00'),
    (129, '2026-11-01T17:30:07.744000-03:00',
          '2026-11-02T06:30:08.116367-03:00'),
    (129, '2026-11-02T17:31:11.878543-03:00',
          '2026-11-03T06:30:12.590370-03:00'),
    (129, '2026-11-08T17:30:08.944000-03:00',
          '2026-11-09T06:30:26.084000-03:00'),
    (129, '2026-11-15T17:30:15.037536-03:00',
          '2026-11-16T06:30:14.485000-03:00'),
    (129, '2026-11-29T17:32:25.652000-03:00',
          '2026-11-30T06:32:26.137000-03:00'),
    (155, '2026-10-25T17:28:22.965000-03:00',
          '2026-10-26T06:29:24.327000-03:00'),
    (155, '2026-11-01T17:29:30.681000-03:00',
          '2026-11-02T06:31:13.210000-03:00'),
    (155, '2026-11-15T17:29:21.626000-03:00',
          '2026-11-16T06:32:10.963000-03:00'),
    (155, '2026-11-22T17:30:10.497000-03:00',
          '2026-11-23T06:28:55.920000-03:00'),
    (155, '2026-11-29T17:28:59.316000-03:00',
          '2026-11-30T06:29:03.287000-03:00'),
}

NOMINAIS = defaultdict(set)
for cid, e, s in ORIGEM:
    NOMINAIS[cid].add(dt.datetime.fromisoformat(e).date())

TETO = T._teto_da_jornada
PAREAR = T.parear_turnos
APURAR = F.apurar_por_fatia
RECALC = F.recalcular_fechamento_mes
FORMA = F._forma_da_leitura
LAVRAR = DP.lavrar
DOBRA = DP.dobra_da_folga_feriado
MES = M.calcular_mes
JPAR = M._janela_do_par
JDIA = M._janela_do_dia
SETATTR = MV.PeriodoCalculo.__setattr__

falhas = []
origens_vistas = Counter()
frota = {'A': {}, 'B': {}}
impacto10 = {'A': defaultdict(list), 'B': defaultdict(list)}
contagem = {'A': Counter(), 'B': Counter()}


def col(cid):
    return f'col{cid:03d}'


def emitir(rotulo, obj):
    print(rotulo, json.dumps(
        obj, default=lambda v: v.isoformat(),
        ensure_ascii=True, sort_keys=True,
    ))


def erro(cid, etapa, exc):
    falhas.append(dict(
        colab=col(cid) if cid is not None else None,
        etapa=etapa,
        tipo=type(exc).__name__,
        causa=type(exc.__cause__).__name__ if exc.__cause__ else None,
    ))


def verificar(condicao, cid, etapa, **dados):
    if not condicao:
        falhas.append(dict(
            colab=col(cid) if cid is not None else None,
            etapa=etapa, **dados,
        ))


def local(b):
    return timezone.localtime(b.timestamp)


def chave(p):
    return p['entrada'].pk, p['saida'].pk


def instantes(p):
    return local(p['entrada']), local(p['saida'])


def identidade(cid, p):
    e, s = instantes(p)
    return cid, e.isoformat(), s.isoformat()


def competencia(d, emp):
    fim = janelas.janela_atual(d, emp)[1]
    return fim.year, fim.month


def texto_comp(comp):
    return f'{comp[1]:02d}/{comp[0]}'


def teto_seletivo(alvos):
    # PROVA DO SITIO:
    # app/ponto/turnos.py:1440 recebe o teto quando o pareador
    # tem simultaneamente cur["entrada"] e b (a saida).
    # :1441-1452 preserva a L-084.
    # :1453-1462 efetua o corte e carimba o excesso.
    # Os outros leitores do teto (:70 e pos-passagens) ficam
    # integralmente sujeitos ao retorno original.
    # A dispensa exige a DUPLA exata de PKs e vao <= 26h.
    # Nenhuma alteracao em Batida, cadastro ou timestamp.

    alvos = frozenset(alvos)

    def ler(marcos, envelope):
        teto, do_dia = TETO(marcos, envelope)
        f = sys._getframe(1)

        if (f.f_code is PAREAR.__code__
                and f.f_lineno == 1440
                and envelope == T.ENVELOPE_FECHO_SEGUNDOS):
            e = f.f_locals['cur']['entrada']
            s = f.f_locals['b']
            vao = (s.timestamp - e.timestamp).total_seconds()

            if ((e.pk, s.pk) in alvos
                    and do_dia and teto < vao <= envelope):
                return envelope, False

        return teto, do_dia

    return patch.object(T, '_teto_da_jornada', ler)


def ler_c9(c, ini, fim):
    # Mesmo leitor de itens C9.
    # app/ponto/services/teto_na_lista.py:39-84
    # app/ponto/turnos.py:190-213,1864
    turnos = T.turnos_do_colab(c.pk, ini, fim, ate=AGORA)

    pares = {}
    for p in T.pares_separados_pelo_teto(turnos):
        p['comp'] = competencia(p['data_turno'], c.empresa)
        pares[chave(p)] = p

    fechados = {
        (t.entrada.pk, t.saida.pk)
        for t in turnos
        if t.entrada is not None and t.saida is not None
    }
    return pares, fechados


def censo():
    grupos = []

    # Mesmo universo por batidas e empresa de x_2.
    # app/ponto/janelas.py:66
    # app/ponto/services/teto_na_lista.py:39-62
    for emp in Empresa.objects.all().order_by('pk'):
        ini = janelas.janela_fechamento(10, 2026, emp)[0]
        fim = min(janelas.janela_fechamento(11, 2026, emp)[1], HOJE)
        lo, hi = T.janela_com_pad(ini, fim)

        ids = set(Batida.objects.filter(
            colaborador__empresa_id=emp.pk,
            timestamp__gte=timezone.make_aware(
                dt.datetime.combine(lo, dt.time.min)),
            timestamp__lt=timezone.make_aware(
                dt.datetime.combine(
                    hi + dt.timedelta(days=1), dt.time.min)),
            timestamp__lte=AGORA,
        ).order_by().values_list('colaborador_id', flat=True))

        ids.update(Colaborador._base_manager.filter(
            empresa_id=emp.pk,
            pk__in=NOMINAIS,
        ).values_list('pk', flat=True))

        for cid in sorted(ids):
            try:
                with transaction.atomic():
                    c = Colaborador._base_manager.get(pk=cid)
                    a = min({ini} | NOMINAIS[cid])
                    z = min(HOJE, max({fim} | NOMINAIS[cid]))

                    pares, fechados = ler_c9(c, a, z)
                    for p in pares.values():
                        ident = identidade(cid, p)
                        if ident in ORIGEM:
                            origens_vistas[ident] += 1

                    if any(p['comp'] in COMPS for p in pares.values()):
                        grupos.append((c, a, z, pares, fechados))

            except Exception as exc:
                erro(cid, 'censo', exc)

    for cid, e, s in sorted(ORIGEM):
        verificar(
            origens_vistas[(cid, e, s)] == 1,
            cid, 'cardinalidade_origem',
            entrada=e, saida=s,
            encontrados=origens_vistas[(cid, e, s)],
        )

    return grupos


def geometria(c, p):
    # Criterio ii e tipo estrito de x_2.
    # app/ponto/turnos.py:73,172,2485,2512
    # app/ponto/services/veredito_celula.py:23
    # app/escala/regua_defesa.py:437
    d = p['data_turno']
    e, s = instantes(p)
    _, mk_flip, _ = _marcos_do_dia(c, d)
    mk = p['saida']._separada_pelo_teto[1]
    hi, hf = (mk or (None, None))[:2]

    teto, do_dia = TETO(mk, T.ENVELOPE_FECHO_SEGUNDOS)
    me = J.marco_no_dia(e, hi, d)
    ms = J.marco_de_saida(s, hi, hf, e, dia=d)
    vao = (s - e).total_seconds()
    vao_marco = (s - me).total_seconds() if me else None

    perto = perto_do_marco(ms, s)
    ancorado = bool(
        ms and abs((s - ms).total_seconds()) <= RAIO_DO_MARCO_MIN * 60
    )
    cabe = bool(
        do_dia and vao_marco is not None and 0 <= vao_marco <= teto
    )
    ii = bool(
        do_dia and vao > teto and me and e < me
        and perto and ancorado and cabe
    )

    tipos = [
        T.decidir_tipo_estrito(mk_flip, local(b), b.tipo)
        for b in (p['entrada'], p['saida'])
    ]

    return dict(
        marcos=dict(
            cadastro_carimbado=mk,
            flip=mk_flip,
            entrada=me,
            saida=ms,
        ),
        teto=dict(minutos=teto / 60, do_dia=do_dia),
        vao_min=vao / 60,
        ii=ii,
        tipos_estritos=tipos,
        coerente=bool(mk_flip and tipos == ['E', 'S']),
        # app/escala/servico_jornada.py:104-111
        cruza=turno_cruza_meia_noite(hi, hf),
    )


def pendencia(c, ano, mes):
    # Mesmo leitor da Gestao de HE de x_2.
    # app/ponto/services/he_pendente_lavrado.py:60-118
    ini, fim = janelas.janela_fechamento(mes, ano, c.empresa)
    decisoes = {
        (c.pk, q.data): q
        for q in DecisaoHE.objects.vigentes().filter(
            colaborador_id=c.pk, data__range=(ini, fim))
    }

    dias = H.dias_na_janela(c, ini, fim, ano, AGORA)
    retrato = H._linha_do_colaborador(c, dias, decisoes)
    publicados = { [nao verificado]
        D.fromisoformat(v['data']): v
        for v in (retrato or {}).get('dias', [])
    }

    estados = {
        d: getattr(q, 'estado', None)
        for (_, d), q in decisoes.items()
    }
    pend = {}

    for d, dia_esp in dias:
        estado = estados.get(d) or 'sem_decisao'
        v = publicados.get(d, {}) [nao verificado]
        minutos = H.minutos_fora_do_dia(dia_esp)

        pend[d] = dict(
            estado=estado,
            minutos_fora=minutos,
            minutos_sem_decisao=(
                minutos if estado == 'sem_decisao' else 0
            ),
            pontas=v.get('pontas', []),
        )

    return pend, estados


class CapturaLavra(Exception):
    pass


def dias_em_memoria(L, mensal):
    # A propria lavra monta as rubricas diarias.
    # app/ponto/services/fechamento.py:1461-1489
    # app/ponto/services/dia_pago.py:202-307,372-395
    # Interromper ANTES do atomic que contem delete/bulk_create.

    arquivo = LAVRAR.__code__.co_filename
    if (linecache.getline(arquivo, 393).strip()
            != 'with transaction.atomic():'):
        raise RuntimeError('sitio da lavra diverge da copia')

    if '.delete()' not in linecache.getline(arquivo, 394):
        raise RuntimeError('sitio da escrita diverge da copia')

    novas = []

    def trace(frame, event, arg):
        if frame.f_code is not LAVRAR.__code__:
            return None

        if event == 'line' and frame.f_lineno == 393:
            novas.extend(frame.f_locals['novas'])
            raise CapturaLavra()

        return trace

    r = L['resultado']
    anterior = sys.gettrace()
    sys.settrace(trace)

    try:
        LAVRAR(
            L['colab'], L['mes'], L['ano'],
            periodos=r.periodos,
            ft_certa=L['_ft_certa'],
            ft_feriado=L['_ft_feriado'],
            ft_sem_escala=L['_ft_sem_escala'],
            orfaos_por_dia=L['_orfaos_por_dia'],
            faltas_por_dia=L['_faltas_por_dia'],
            atraso_por_dia=L['_atrasos_dia'],
            credito_por_dia=L['_creditos_dia'],
            reflexo_dsr=mensal.horas_reflexo_dsr,
            banco=mensal.saldo_banco_horas,
            abono_por_dia=L['_abono_dia'],
            previsto_por_dia=L['_prev_dia_m'],
            realizado_por_dia=L['_real_dia_m'],
            dia_da_jornada=r.dia_da_jornada,
            furos_do_motor=L['_furos_afirmaveis'],
            regua_por_dia=L['_regua_por_dia'],
            versao='motor',
        )
        raise RuntimeError('lavra nao interceptada')

    except CapturaLavra:
        if not novas:
            raise RuntimeError('captura da lavra vazia')

    finally:
        sys.settrace(anterior)

    return {v.data: v for v in novas if v.data is not None}


def minutos(obj, campo):
    valor = getattr(obj, campo)
    if valor is None:
        return None
    fator = 1 if campo.startswith('minutos_') else 60
    return float(valor) * fator


def calcular(c, ano, mes, alvos):
    capturas = []
    apuracoes = []
    motores_dia = defaultdict(list)
    contexto = {}
    escritores = {}
    janelas_lidas = {}
    observacoes = defaultdict(list)
    dobras = []

    def apurar(colab, ini, fim, batidas, escalas, celulas,
               montar_motor, **kw):

        def montar(esc, a, z):
            motor = montar_motor(esc, a, z)
            frame = sys._getframe(1)

            # Dias efetivamente atribuidos pelo juiz da fatia.
            # app/ponto/services/fechamento.py:318-344
            if frame.f_code is APURAR.__code__:
                for d in frame.f_locals['_dias_da_fatia']:
                    motores_dia[d].append((motor, esc))

            return motor

        r = APURAR(
            colab, ini, fim, batidas, escalas, celulas,
            montar, **kw,
        )

        if colab.pk == c.pk and kw.get('competencia') == (ano, mes):
            apuracoes.append(r)

        return r

    def forma(fechamento, retornar_objeto):
        # Captura os insumos da lavra no ramo somente_leitura.
        # app/ponto/services/fechamento.py:1383-1389
        f = sys._getframe(1)

        if (f.f_code is RECALC.__code__
                and f.f_lineno == 1389
                and fechamento.colaborador_id == c.pk):
            capturas.append(dict(f.f_locals))

        return FORMA(fechamento, retornar_objeto)

    def mes_motor(self, *a, **kw):
        r = MES(self, *a, **kw)

        # Identidade preservada na composicao das fatias.
        # app/ponto/services/fechamento.py:420-440
        for p in r.periodos + r.periodos_ft:
            contexto[id(p)] = (p, self)

        return r

    def escrever(p, campo, valor):
        SETATTR(p, campo, valor)

        # Registrar o escritor efetivo de HE100 ate a ultima
        # atribuicao, inclusive quando outro ramo a zera.
        if campo == 'minutos_extra_100':
            f = sys._getframe(1)
            escritores[id(p)] = (
                p, f.f_code.co_name,
                f.f_lineno, f.f_code.co_filename,
            )

    def janela(self, entrada, saida=None):
        j = JDIA(self, entrada, saida)
        janelas_lidas[(id(self), entrada, saida)] = j
        return j

    def observar(self, entrada, saida=None, *, com_base_da_he=False):
        r = JPAR(
            self, entrada, saida,
            com_base_da_he=com_base_da_he,
        )

        # app/ponto/motor_calculo_v2.py:1950-1976
        k = (id(self), entrada, saida)
        j = janelas_lidas[k]

        leitura = dict(
            janela=j,
            entrada_efetiva=r[0],
            saida_efetiva=r[1],
            minutos_fora_antes=r[2],
            minutos_fora_depois=r[3],
            saida_base_he=r[4] if com_base_da_he else r[1],
            autorizado=j['autorizado'] if j else None,
            decisoes_lidas=(
                getattr(self, '_he_decisoes', None) is not None
            ),
        )

        if leitura not in observacoes[k]:
            observacoes[k].append(leitura)

        return r

    def dobra(*a, **kw):
        r = DOBRA(*a, **kw)
        dobras.extend(r)
        return r

    # Nova carga ORM e novos motores em cada passagem.
    # app/ponto/services/fechamento.py:648,961-991
    with teto_seletivo(alvos):
        with (
            patch.object(F, 'apurar_por_fatia', apurar),
            patch.object(F, '_forma_da_leitura', forma),
            patch.object(M, 'calcular_mes', mes_motor),
            patch.object(M, '_janela_do_dia', janela),
            patch.object(M, '_janela_do_par', observar),
            patch.object(MV.PeriodoCalculo, '__setattr__', escrever),
            patch.object(DP, 'dobra_da_folga_feriado', dobra),
        ):
            mensal = RECALC(
                mes, ano,
                colaborador_ids=[c.pk],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                retornar_objeto=True,
                propagar_falha=True,
                calcular_devido=True,
                agora=AGORA,
            )

        if (c.pk not in mensal
                or len(apuracoes) != 1
                or len(capturas) != 1):
            raise RuntimeError('apuracao ausente ou ambigua')

        mensal = mensal[c.pk]
        L = capturas[0]
        diarios = dias_em_memoria(L, mensal)
        pend, estados = pendencia(c, ano, mes)

    r = apuracoes[0].resultado
    periodos_dia = defaultdict(list)
    fechados = defaultdict(list)
    causas = defaultdict(list)
    ft_ids = {id(p) for p in r.periodos_ft}

    def estado_motor(motor, d):
        # Inclui a recusa do sistema que o motor ainda considera.
        # app/ponto/motor_calculo_v2.py:1569-1592
        motor._carregar_decisoes_he()
        if motor._he_decisoes is None:
            raise RuntimeError('decisoes HE indisponiveis no motor')
        return motor._he_decisoes.get(d, 'sem_decisao')

    for p in r.periodos + r.periodos_ft:
        d = DP._dia_de(p, r.dia_da_jornada)
        if d is None:
            continue

        motor = contexto[id(p)][1]
        periodos_dia[d].append(p)

        if p.entrada is not None and p.saida is not None:
            fechados[(p.entrada, p.saida)].append(d)

        # FT segue a particao e a dobra reais do fechamento.
        # app/ponto/services/fechamento.py:1222-1248
        if id(p) in ft_ids:
            continue

        he50 = float(p.minutos_extra_50 or 0)
        he100 = float(p.minutos_extra_100 or 0)
        fer = float(p.minutos_extra_100_feriado or 0)

        if he50 + he100 <= EPS:
            continue

        base = MV._trabalhado_da_base_da_he(p)
        fonte = None

        if he100 > EPS:
            _, funcao, linha, arquivo = escritores[id(p)]
            fonte = dict(
                funcao=funcao,
                onde=f'app/ponto/motor_calculo_v2.py:{linha}',
            )

            if arquivo != MV.__file__:
                raise RuntimeError('escritor HE100 inesperado')

            if funcao == '_escrever_dobra_do_dia' and linha == 2012:
                classe = 'feriado_devido_pelo_ciclo'
                desconto = base - fer

                verificar(
                    motor._feriado_dobra_no_dia(d)
                    and abs(he100 - fer) <= EPS,
                    c.pk, 'classificacao_dobra_divergente',
                    comp=texto_comp((ano, mes)), dia=d,
                )

            elif linha in (3165, 3443, 3587, 3713):
                classe = 'HE_excedente_apos_juizo_da_janela'
                desconto = 0.0

            else:
                classe = NV
                desconto = None
                verificar(
                    False, c.pk, 'escritor_HE100_nao_classificado',
                    comp=texto_comp((ano, mes)), dia=d, fonte=fonte,
                )

        else:
            classe = 'HE_excedente_apos_juizo_da_janela'
            desconto = 0.0

        obs = observacoes.get(
            (id(motor), p.entrada, p.saida), []
        )

        causas[d].append(dict(
            classe=classe,
            escritor_he100=fonte,
            entrada=p.entrada,
            saida=p.saida,
            he50=he50,
            he100=he100,
            he100_feriado=fer,
            base_efetiva=base,
            intra_suprimida_descontada=de

[truncado em 20000 de 44100 caracteres]

## 18/12 12:26 · sessao 99711f382bf5 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar a suite candidata, RED-CERTO e mutantes | onde: app/ponto/services/fechamento.py:834

## O317 f3 — construção

Cura entregue na cópia, sobre a base `0e568a55086144f0d9336d16fbb017b9885c81fd`.

- A consulta e a publicação da cobertura permanecem no escritor mensal, sob a trava do colaborador. `app/ponto/services/fechamento.py:796,1060,1792`
- O callback financeiro passou a carregar a própria sentinela transacional, eliminando o registro adicional no `on_commit` da batida. `app/ponto/services/efeito_mensal.py:132`
- A fotografia inicial foi recortada pela janela de apuração. A conferência ocorre na solicitação seguinte. `app/ponto/services/fechamento.py:636,734`
- A correção retroativa recebeu atomic externo. A recusa de âncora precede as escritas. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165`

Verificação estática executada nos 16 arquivos alterados. AST e `git diff --check` passaram. Os 16 patches de mutação abaixo passaram individualmente em `git apply --check`.

**Suite, RED por asserção, morte dos mutantes e igualdade financeira em banco [nao verificado].** A certificação pertence ao Code. [nao verificado]

## 1. Vermelhos do x_7

### A. Transporte de argumentos

O escritor recebe `lavras_completas` quando existe obrigação de confirmação da lavra. As chamadas ordinárias recuperaram a assinatura esperada pelos testes anteriores. `app/ponto/services/fechamento.py:2492`

| Teste em `app/ponto/tests/test_juiz_unico_eventos.py` | Linha |
|---|---:|
| `test_f4h_he_recalcula_e_relavra_dentro_do_ato` | 644 |
| `test_f4l_conflito_revisado_lavra_o_dia_informado_e_o_dia_julgado` | 801 |
| `test_f4n_regularizacao_que_move_saida_lavra_os_dois_meses` | 1011 |
| `test_f4n_regularizacao_que_remove_saida_lavra_o_dia_do_turno` | 1027 |
| `test_f4n_retratar_saida_com_instancia_obsoleta` | 849 |
| `test_f4p_correcao_so_do_instante_lavra_as_duas_competencias` | 311 |
| `test_f5_exclusao_preserva_as_duas_competencias_se_o_juiz_pos_delete_falhar` | 429 |
| `test_r5b_evento` | 774 |
| `test_r5b_mudanca_do_dono_agenda_duas_competencias` | 791 |
| `test_r5b_retratacao_agenda_a_competencia_anterior` | 816 |
| `test_rf4_3_apagar_agenda_competencia_do_dia_da_saida` | 365 |
| `test_rf4b_a_controle_overnight` | 421 |
| `test_rf4b_a_marca_viva_sem_dias_do_post_delete` | 497 |
| `test_rf4b_a_uniao_no_corte` | 401 |
| `test_rf4c_k2_apagar_julga_e_exclui_a_linha_relida` | 508 |
| `test_rf4c_k3_outro_dia_retenta_quando_a_excecao_sobe_ao_callback` | 621 |
| `test_rf4d_b3_info_registra_zero_processados` | 633 |

No teste síncrono de HE, adaptei os argumentos esperados à confirmação da cobertura, preservando a sequência mensal e relavratura. Nas demais chamadas, as expectativas anteriores foram preservadas mediante a retirada do argumento desnecessário. `app/ponto/tests/test_juiz_unico_eventos.py:644` · `app/ponto/services/fechamento.py:2460,2492`

Resultado dos 17 testes [nao verificado]. [nao verificado]

### B. Travas vivas

| Teste | Cura | [nao verificado]
|---|---|
| `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes` | A fotografia consulta `DecisaoHE.objects.vigentes()`. `app/ponto/services/fechamento.py:700` |
| `test_registrar_batida_sem_pergunta` | A própria função registrada transporta o contexto. A descoberta de contexto durante o agendamento dispensa uma sentinela adicional na fila. `app/ponto/services/efeito_mensal.py:117,132` |

Os dois selos conservam suas asserções. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:556` · `app/ponto/tests/test_selo_chokepoint_escrita.py:387`

### C. Suspeitas de lavra perdida

Os dez vermelhos de `EventoDoMensalTest` possuem a mesma incompatibilidade de chamada. Seu escritor substituto aceita `pautas_dp`, enquanto a f2 acrescentava `lavras_completas`. A exceção era absorvida pelo tratamento do callback financeiro. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:128` · `app/ponto/services/fechamento.py:2492,2509`

| Teste em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py` | Linha |
|---|---:|
| `test_entrada_depois_do_recalculo_publica_um_aberto` | 170 |
| `test_saida_depois_de_gravado_tres_publica_zero` | 181 |
| `test_batida_retroativa_em_exportada_sem_guarda_publica_um_aberto` | 196 |
| `test_batida_retroativa_em_trancada_publica_e_a_guardada_conserva_o_gravado` | 204 |
| `test_anotacao_que_destroca_tipo_publica_o_mensal` | 214 |
| `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` | 234 |
| `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` | 254 |
| `test_geracao_publica_uma_vez_por_competencia` | 269 |
| `test_regeneracao_em_frota_publica_mesmo_sem_julgamento_previo` | 305 |
| `test_regeneracao_sem_julgamento_usa_um_evento_pos_commit` | 313 |

Os demais casos do grupo C:

- `test_c32_red_batida_serializa_a_competencia_dos_dias_julgados` possui a mesma incompatibilidade na assinatura do escritor substituto. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:156`
- `test_PROVA_a_MORDE_a_porta_sem_savepoint_agenda_on_commit` verifica a chamada por mock com os argumentos anteriores. `app/colaboradores/tests/test_feriado_previa_da_marca.py:195`
- `test_troca_municipio_do_posto_hoje_e_futuro` construía um vínculo cujo padrão é trabalhar em feriado. A fixture passou a estabelecer um vínculo que folga em feriado e exigir a mudança efetiva da célula, além da contagem financeira. `app/escala/models.py:1032` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1384`

Provas preparadas com escrituras reais de banco:

- Batida e anotação, pelo escritor financeiro real. `app/chamados/tests/test_o317_b1_lavra_unica.py:1578`
- Geração e julgamento. `app/chamados/tests/test_o317_b1_lavra_unica.py:1187`
- Propagação da marca de feriado, contando a lavratura de `DiaPago`. `app/colaboradores/tests/test_feriado_previa_da_marca.py:210`
- Troca de município com alteração efetiva do trabalho no dia. `app/chamados/tests/test_o317_b1_lavra_unica.py:1384`

A caracterização definitiva desses vermelhos como artefatos de teste depende da execução dessas provas com banco. **Lavra perdida [nao verificado].** [nao verificado]

### Erros de execução do x_7

- `test_RED_c32_carimbo_nao_decide_despacho_da_folga`, suas duas ocorrências, `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` e `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` receberam PK no evento durável da fixture. `app/ponto/tests/test_e4b_c5_sem_banco.py:975,1472,1479,1492`
- `test_r28_pedido_ordinario_e_lavra_direta_no_mesmo_ato` recebeu o filtro correto `colaborador_id`, também corrigido no escritor da baixa. `app/chamados/tests/test_o317_b1_lavra_unica.py:1024` · `app/ponto/services/fechamento.py:774`

Resultados [nao verificado].

## 2. Pendências do x_6

| Pendência | Construção e prova preparada |
|---|---|
| D10, correção retroativa | Atomic envolvendo o comando inteiro, com teste de rollback e unicidade por competência. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1508` |
| D10, ausência | Captura do contexto no consumidor. Teste de decisão, encerramento do chamado e julgamento da célula. `app/ponto/signals.py:313` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1546` |
| R32 | Conservado o caso de aplicação do command. `app/chamados/tests/test_o317_b1_lavra_unica.py:1325` |
| R37 | Julgamento realmente adiado, mudança da ata, conferência recusada e duas lavras efetivas esperadas. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226` |
| D6 | Pedido durável emitido após a lavra equivalente, com baixa esperada no mesmo ato e uma única lavra. `app/ponto/portas/celula.py:1550` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1411` |
| D7 | Ensaio direto revertido antes e depois de uma publicação válida. O teste exige execução do ensaio e preservação da prova pertencente ao ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:1433` |

### Cerca do posto

Recebeu contexto porque existe caminho financeiro pela retratação do chamado.

A reavaliação chama `retratar_com_motivo`, que executa a transição e rejeita justificativas vinculadas. O save do chamado com dia forte e o save da justificativa podem reativar o cartório, chegando ao mensal pela porta da célula. `app/ponto/services/geofence.py:452` · `app/chamados/reconciliador.py:647` · `app/chamados/signals.py:243` · `app/ponto/signals.py:197` · `app/ponto/portas/celula.py:1586`

O caso de teste utiliza chamado com dia identificável e ata que exige julgamento. `app/chamados/tests/test_o317_b1_lavra_unica.py:1593`

A ocorrência desse caminho nos chamados geofence de produção [nao verificado].

## 3. D11 — custo e prova dos insumos

A fotografia recorta batidas, células, ausências, justificativas, HE e agendas. Folgas usam o carregador existente, cuja janela inclui os meses civis necessários à autoridade da foto mensal. `app/ponto/services/fechamento.py:662,670,697,703` · `app/escala/alimentacao.py:83`

Há uma particularidade relevante para a D4. O pareador histórico pode atribuir marcas antigas a turnos apresentados na janela. Por isso, a conferência posterior também compara as saídas dos leitores de furos e sobras efetivamente consumidas pela lavra. Essas leituras complementares ocorrem quando há uma solicitação de cobertura. `app/ponto/turnos.py:3027` · `app/ponto/services/fechamento.py:734,1490,1795`

O teste D11 exige: [nao verificado]

- Uma fotografia na lavra com contexto.
- Sobrecusto máximo de 60 consultas em relação ao caminho financeiro sem cobertura, sob as mesmas travas.
- Sobrecusto igual antes e depois de acrescentar histórico fora da janela.
- Igualdade da fotografia após inserir registros históricos das famílias recortadas.

`app/chamados/tests/test_o317_b1_lavra_unica.py:1457`

O caminho financeiro sem cobertura é o controle utilizado pelo teste, confrontado estaticamente com o corpo do escritor de `2d9c78993`. O número absoluto de consultas da base e a execução do teste [nao verificado].

## 4. D2 — ContextVar

Mantive o `ContextVar`. O proprietário do contexto é a fila transacional. O `ContextVar` transporta a referência durante a execução do callback, com restauração do token no `finally`. `app/ponto/services/efeito_mensal.py:76,117,132`

A captura explícita do primeiro callback é insuficiente para o encadeamento em que ele chama uma porta que registra outro callback através de signals e serviços intermediários. O teste do callback encadeado exige uma lavra. Os testes de atos consecutivos exigem duas. `app/chamados/tests/test_o317_b1_lavra_unica.py:797,939,962`

A conformidade comportamental da implementação com D2 e a ausência de vazamento entre atos [nao verificado].

## 5. Mutantes RED-CERTO

Cada patch é independente e aplicável à cópia final. Os casos indicados são as testemunhas de morte esperada. A morte por asserção será verificada pelo Code.

### D1 — retirar a consulta central

Caso R14/R20. `app/chamados/tests/test_o317_b1_lavra_unica.py:755`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1058,5 +1058,5 @@
             # Em competência guardada a cobertura só pode ser usada depois
             # de percorrer o portão e suas verificações de precedência.
-            if (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
+            if False and (mes, ano) not in GUARDA_COMPETENCIA and prova and _insumos_da_lavra_conferem(colab, mes, ano, prova):
                 _entregar_cobertura(ato, colab, mes, ano, prova, _agora_da_passada, lavras_completas, pautas_dp)
                 continue
```

### D2 — retirar a propagação pelo callback

Caso do callback encadeado. `app/chamados/tests/test_o317_b1_lavra_unica.py:939`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2512,5 +2512,5 @@
 
     try:
-        callback = callback_do_ato(_rodar)
+        callback = _rodar
         if serializar and dias_da_jornada is None:
             _tx.on_commit(EfeitoMensalDeUmDia(colaborador_id, quando, callback))
```

### D3 — publicar fora da vida do savepoint

Caso de savepoint revertido. A asserção adicional exige que a prova exista dentro do savepoint e desapareça após rollback. `app/chamados/tests/test_o317_b1_lavra_unica.py:922`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -91,5 +91,5 @@
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk):
```

### D4 — aceitar prova sem conferir insumos

Casos R16, R34, R35 e R36/R37. `app/chamados/tests/test_o317_b1_lavra_unica.py:786,1061,1081,1226`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -739,4 +739,5 @@
     try:
         with transaction.atomic():
+            return True
             agora = timezone.now()
             if (insumos['entrada'] != _insumos_da_lavra(colab, mes, ano, agora=agora)
```

### D5 — publicar com grade incompleta

Caso R33. `app/chamados/tests/test_o317_b1_lavra_unica.py:903`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1781,7 +1781,5 @@
                 if pauta_lavrada is not None and pautas_dp is not None:
                     pautas_dp.append(pauta_lavrada)
-                if (not somente_leitura and not falhou_oraculo
-                        and all(getattr(fechamento, campo) is not None for campo in
-                                ('minutos_previstos', 'minutos_abonados', 'minutos_realizados'))):
+                if not somente_leitura and not falhou_oraculo:
                     completa = {'janela': [_data_ini.isoformat(), _data_fim.isoformat()],
                                 'feriados': _feriados_da_lavra((_data_ini, _data_fim), _feriados_lote)}
```

### D6a — perder a baixa durável na cobertura

Caso do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1411`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -787,5 +787,4 @@
 
 def _entregar_cobertura(ato, colab, mes, ano, prova, agora, lavras_completas, pautas_dp):
-    _baixar_pedidos_da_lavra(ato, colab, mes, ano, agora)
     if lavras_completas is not None:
         lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = prova
```

### D6b — perder `apos_lavra` na cobertura

Caso R24. `app/chamados/tests/test_o317_b1_lavra_unica.py:874`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2465,5 +2465,5 @@
             raise RuntimeError('evento %s sem lavra: colab=%s competencia=%02d/%s veto=%s'
                                % (motivo, colaborador.pk, _m, _a, barrados.get(colaborador.pk)))
-        if apos_lavra is not None and coberto:
+        if apos_lavra is not None and lavrados:
             apos_lavra(colaborador, _m, _a)
         _log.getLogger(__name__).info(
```

### D6c — deixar o pedido tardio sem despacho

Caso do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1411`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1548,5 +1548,5 @@
         else:
             eventos.append(evento)
-            if contexto_da_lavra().registrar_pedido(evento.pk):
+            if contexto_da_lavra().registrar_pedido(evento.pk) and False:
                 from ponto.services.fechamento import recalcular_por_evento
 
```

### D7a — compartilhar confirmações entre atos independentes

Caso R17. `app/chamados/tests/test_o317_b1_lavra_unica.py:797`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -69,6 +69,7 @@
 
 class ContextoDaLavra:
+    confirmadas = {}
+
     def __init__(self):
-        self.confirmadas = {}
         self.pedidos = set()
 
```

### D7b — incluir o ensaio direto na cobertura

Caso do ensaio revertido. `app/chamados/tests/test_o317_b1_lavra_unica.py:1433`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -939,5 +939,5 @@
             or not set(colaborador_ids) <= colaboradores_travados()):
         ato = None
-    elif ato is None and em_callback_da_lavra():
+    elif ato is None:
         ato = contexto_da_lavra()
 
```

### D11a — reintroduzir histórico inteiro na fotografia

Caso D11, igualdade da fotografia após acrescentar histórico. `app/chamados/tests/test_o317_b1_lavra_unica.py:1457`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -670,5 +670,5 @@
     aplicacoes = colab.empresa.aplicacoes_convencao.all()
     inicio_busca, fim_busca = limites_das_batidas_da_apuracao(ini, fim)
-    batidas = Batida.objects.filter(colaborador=colab, timestamp__range=(inicio_busca, fim_busca))
+    batidas = Batida.objects.filter(colaborador=colab)
     agendas = AgendaDia.objects.filter(colaborador=colab, data__range=(pad_ini, pad_fim))
     entrega = competencia_entregue(colab.empresa_id, mes, ano, registro=True)
```

### D11b — cobrar a segunda fotografia na primeira lavra

Caso D11, contagem de fotografias. `app/chamados/tests/test_o317_b1_lavra_unica.py:1482`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1789,5 +1789,6 @@
                                       and entrada_lavra['janela'] == completa['janela']
                                       and entrada_lavra['feriados'] == completa['feriados']
-                                      and bool(entrada_lavra['entrega']) == (colab.empresa_id in _exportadas))
+                                      and bool(entrada_lavra['entrega']) == (colab.empresa_id in _exportadas)
+                                      and entrada_lavra == _fotografar_insumos_da_lavra(colab, mes, ano, agora=timezone.now()))
                     if prova_completa:
                         completa.update(entrada=entrada_lavra, gravado=_gravado_da_lavra(colab, mes, ano),
```

### D12 — retirar o atomic externo

Caso da correção retroativa com falha após regeneração. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508`

```diff
--- a/app/colaboradores/management/commands/corrigir_escala_retroativa.py
+++ b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
@@ -163,5 +163,4 @@
         self._aplicar(colab, ec, novo, desde, ate, o)
 
-    @transaction.atomic
     def _aplicar(self, colab, ec, novo, desde, ate, o):
         import datetime as _dt
```

### D10a — perder o contexto do consumidor de ausência

Caso de encerramento do chamado de ausência. `app/chamados/tests/test_o317_b1_lavra_unica.py:1546`

```diff
--- a/app/ponto/signals.py
+++ b/app/ponto/signals.py
@@ -311,5 +311,5 @@
     from ponto.services.efeito_mensal import callback_do_ato
 
-    transaction.on_commit(callback_do_ato(_depois))
+    transaction.on_commit(_depois)
 
 
```

### D10b — perder o contexto da cerca do posto

Caso de retratação com julgamento. `app/chamados/tests/test_o317_b1_lavra_unica.py:1593`

```diff
--- a/app/ponto/signals.py
+++ b/app/ponto/signals.py
@@ -348,3 +348,3 @@
     from ponto.services.efeito_mensal import callback_do_ato
 
-    transaction.on_commit(callback_do_ato(_reavaliar))
+    transaction.on_commit(_reavaliar)
```

### Despacho — perder a lavra do fato

Casos de batida, anotação e marca de feriado pela porta real. `app/chamados/tests/test_o317_b1_lavra_unica.py:1578` · `app/colaboradores/tests/test_feriado_previa_da_marca.py:210`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2512,5 +2512,5 @@
 
     try:
-        callback = callback_do_ato(_rodar)
+        callback = callback_do_ato(lambda: None)
         if serializar and dias_da_jornada is None:
             _tx.on_commit(EfeitoMensalDeUmDia(colaborador_id, quando, callback))
```

## 6. Entrega ao Code

`LEI-AKITA: origem=ponto/services/fechamento.py::recalcular_fechamento_mes, testemunha=lavra mensal e diaria completa, RED=D1-D7,

[truncado em 20000 de 20306 caracteres]

## 18/12 12:25 · sessao be486c20d773 · - · - · origem=Ronald (tmux)

- Os números diários podem sair da `DiaPago.lavrar`, capturando os objetos `novas` antes da primeira operação de escrita. Os insumos são os próprios locais do recálculo mensal em leitura. `app/ponto/services/dia_pago.py:377-395`, `app/ponto/services/fechamento.py:1383-1389`, `:1461-1489`.
- Horas normais correspondem a `horas_trabalhadas` no leitor de pagamento. A função `pago_do_dia` inclui as folgas pagas. `app/ponto/services/dia_pago.py:913-953`.
- A competência 10 deve publicar tanto as rubricas mensais quanto os eventos do TXT retornados por `eventos_do_fechamento_da_competencia`. A guarda efetiva combina `GUARDA_COMPETENCIA` e entrega vigente. `app/folha/export.py:388-397`, `:668-706`, `app/ponto/services/fechamento.py:39-53`, `:1932-1945`.
- A contagem administrativa deve executar novamente `pares_separados_pelo_teto` sob cada cenário. `app/ponto/services/teto_na_lista.py:39-84`.
- O desempenho e a execução na sombra permanecem [nao verificado].

## 18/12 12:25 · sessao 8988d39341c3 · - · - · origem=Ronald (tmux)

- O calendário deve usar `core.feriados.feriados_do_colab`, com `lugar_do_vinculo` e `alcanca`, e conferir a decisão efetiva de `MotorBase.eh_feriado`. `app/core/feriados.py:57-83`, `:124-169`, `app/ponto/motor_calculo_v2.py:1076`.
- A origem da HE100 pode ser observada interceptando `PeriodoCalculo.__setattr__` em memória. Os escritores reais são `_escrever_dobra_do_dia` e os quatro ramos de excedente. `app/ponto/motor_calculo_v2.py:2012`, `:3165`, `:3443`, `:3587`, `:3713`.
- A dobra de folga tem escritor próprio e deve ser atribuída separadamente. `app/ponto/services/dia_pago.py:139-157`.
- As rubricas diárias podem ser obtidas pela própria `lavrar`, interrompida por sentinela antes de alcançar a transação de escrita, capturando os objetos ainda em memória. `app/ponto/services/dia_pago.py:372-395`.
- A execução e os resultados na sombra permanecem [nao verificado].

## 18/12 12:25 · sessao 39b390a6d8ca · - · - · origem=Ronald (tmux)

Patch seletivo proposto, com a guarda da chamada exata do pareador (`app/ponto/turnos.py:1440-1462`):

```python
TETO = T._teto_da_jornada
PAREAR = T.parear_turnos

def teto_seletivo(alvos):
    def ler(marcos, envelope):
        teto, do_dia = TETO(marcos, envelope)
        f = sys._getframe(1)
        if (f.f_code is PAREAR.__code__
                and f.f_lineno == 1440
                and envelope == T.ENVELOPE_FECHO_SEGUNDOS):
            e = f.f_locals['cur']['entrada']
            s = f.f_locals['b']
            vao = (s.timestamp - e.timestamp).total_seconds()
            if ((e.pk, s.pk) in alvos
                    and do_dia and teto < vao <= envelope):
                return envelope, False
        return teto, do_dia
    return patch.object(T, '_teto_da_jornada', ler)
```

- O motor e o juiz usam o mesmo pareador (`app/ponto/motor_calculo_v2.py:504-554`, `:971-985`). A identificação pelo PK permanece válida nas cópias (`app/ponto/turnos.py:1947-1960`).
- C9 lê a separação efetiva após as pós-passagens. Reexecutar `pares_separados_pelo_teto` sob cada cenário e conferir as identidades remanescentes (`app/ponto/turnos.py:190-213`).
- A exige `turno_cruza_meia_noite(*mk[:2])` e `iii_estrito`, incluindo o critério I sobre o recálculo seletivo (`app/escala/servico_jornada.py:104-111`, anexo x2).
- B abrange os 11 pares identificados no anexo, oito na competência 11 e três na competência 12. As publicações financeiras permanecem limitadas às competências 10 e 11 (anexo x1).

## 18/12 12:21 · sessao 08e383659070 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 1/N | proximo: decidir alcance da classe e medir a origem da HE100 nas comps 10/11 | onde: app/ponto/turnos.py:1453

Leitura da cópia fornecida. A identidade do hash permanece [nao verificado], pois a cópia não contém metadados Git. As linhas dos anexos correspondem à numeração do material fornecido.

## 1. Predicado que separa col788 dos 11

**LACUNA REAL.** Existem predicados que distinguem geometricamente os casos, mas nenhum dos examinados tem autorização escrita para selecionar quais pares excedentes devem fechar nesta fatia.

| Candidato | Resposta pela regra e pelo código |
|---|---|
| **(a) Pausa declarada e não batida** | Distingue col788 dos 11 na amostra. A L-032 admite intervalo pré-assinalado. A L-031 disciplina indenização e pergunta por batida faltante. O pareador já trata pausa fixa não batida por interseção com a janela declarada. Transformar sua ausência em cadastro que não descreve o dia seria uma condição nova. `app/docs/LEIS.md:79-82`, `app/ponto/turnos.py:694-703`, `:738-752`. |
| **(b) CADASTRO_NAO_DESCREVE_MIN** | A L-084 exige **ambas** as pontas a mais de 180 min dos respectivos marcos. Col788 e os 11 excedem somente na entrada. Aplicar a L-084 pela maior distância da entrada isolada alteraria a lei. `app/docs/LEIS.md:118`, `app/ponto/turnos.py:1441-1452`, `x_1_pares.txt:7-8`. |
| **(c) Janela de HE** | Ambos os grupos excedem os 60 min da entrada e recebem recorte. A L-097 responde quais minutos ficam pendentes. O raio de proximidade da saída também admite ambos. `app/docs/LEIS.md:117`, `app/ponto/janela_he.py:112-136`, `app/escala/regua_defesa.py:437-451`. |
| **Jornada máxima** | O limite existente de 14 h separaria os 11 dos dois casos de col788. Entretanto, `cont_max_s` governa a absorção de pausa. Promovê-lo a teto geral do par E→S seria uma aplicação nova. As 26 h preservadas pelo aval admitem ambos os grupos. `app/ponto/turnos.py:1178`, `:1356-1362`, `:1457`, `app/docs/CORTES.md:710`. |
| **Descanso** | As 11 h medem a distância entre jornadas consecutivas. O descanso de col788 em relação aos turnos vizinhos permanece [nao verificado]. `app/ponto/portas/celula.py:1070-1097`. |
| **Cruzamento da meia-noite** | É o discriminador objetivo já existente mais diretamente aplicável aos dados: `turno_cruza_meia_noite` distingue `21:30–05:42` de `14:00–22:00`. Seu uso como limite desta fatia exige decisão de alcance. O aval ENTRADA-IGUAL-SAIDA-V2 aplica essa distinção ao trabalhado e ao noturno. `app/escala/servico_jornada.py:104-111`, `app/ponto/janela_he.py:54-58`, `x_4_avais.txt:3980`. |

A **L-099** determina o destino administrativo de CADASTRO e BATIDA. O juiz existente `dono_da_divergencia` utiliza informações de vínculo, folga, fase, paridade, batida fora do turno e Cadastro x Realidade. O raspado não apresenta todos esses insumos julgados para col788. Seu dono efetivo permanece [nao verificado]. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:53-111`.

C9 também não resolve a seleção. Ele recebe os pares separados pelo teto e anexa o dono existente. A distinção entre jornada regular repetida e saída esquecida foi expressamente retirada desse leitor. `app/ponto/services/teto_na_lista.py:12-21`, `:68-83`.

## 2. Os três domingos adicionais e a competência 10

**Pela redação literal do MOTOR-REDUZ, vão à lista do admin**, pois estão fora dos 11 pares nomeados. Pela geometria e pelo tipo estrito, pertencem à mesma classe observada. Um filtro baseado nessa classe incluiria os três. `x_4_avais.txt:3995`, `x_1_pares.txt:1-3`, `:36-38`.

**O gravado da competência 10 pode mudar.**

- O COMP11-SEM-TRAVA retirou a restrição anterior e autorizou o recálculo das competências 10 e 11 pela L-113. A `GUARDA_COMPETENCIA` contém somente 09/2026. `app/docs/CORTES.md:714`, `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-53`.
- A sonda calcula em memória. A porta normal da batida chama `recalcular_por_evento`, que pode regravar `FechamentoMensal` e `DiaPago`. `x_2_sonda.py:315-329`, `app/ponto/registro_batida.py:267-277`, `app/ponto/services/fechamento.py:2266-2287`, `:1390-1427`, `:1453-1468`.
- A L-113 exige guardar a versão anterior do TXT e publicar o DIFF antes de ato de frota, com aviso ao DP. `app/docs/LEIS.md:160-161`.

Se já ocorreu regravação efetiva da competência 10 em produção, [nao verificado].

## 3. Os 432 minutos de HE100

### O que a sombra demonstrou

| Colaborador | Dia | HE100 com teto | HE100 sem teto | HE100_feriado sem teto |
|---|---|---:|---:|---:|
| col129 | 02/11 | 0 | 432 | 432 |
| col129 | 08/11 | 0 | 432 | 432 |
| col129 | 15/11 | 0 | 432 | 432 |
| col155 | 15/11 | 0 | 432 | 432 |

Fonte: `x_1_pares.txt:19-21`, `:24`.

A elevação ocorre integralmente na rubrica de feriado, que é componente da HE100. São **1.728 min adicionais**, contando cada minuto uma vez. `app/ponto/services/dia_pago.py:139`, `app/folha/export.py:383-397`, `x_1_pares.txt:19-21`, `:24`.

### A main já os paga por outro caminho?

O recálculo com teto encontrou **zero HE nos quatro dias**, somando os períodos e a dobra de folga em feriado. O período aberto possui caminho de crédito de trabalhado, sem gerar por si aquela HE100. Pagamento em horas normais, em outra rubrica, em outro dia ou no gravado permanece [nao verificado]. `x_2_sonda.py:335-369`, `app/ponto/motor_calculo_v2.py:2833-2857`, `:3044-3049`.

### Qual é a natureza desses minutos pela lei?

- **L-085:** feriado e domingo são julgados pelo dia de início da jornada. `app/docs/LEIS.md:119`.
- **L-086:** domingo previsto na escala não gera dobra pelo mero fato de ser domingo. Feriado segue a regra vigente do ciclo. `app/docs/LEIS.md:120`, `app/ponto/motor_calculo_v2.py:1017-1074`.
- **L-097:** o feriado trabalhado, quando devido pelo ciclo, paga diretamente. A HE das pontas segue sujeita à decisão. `app/docs/LEIS.md:117`.
- **TETO-VIRA-AVISO:** autoriza fechar a jornada válida e sinalizar o excesso. A autorização de HE continua pela janela. `app/docs/CORTES.md:710`, `x_4_avais.txt:3985`.

**Há uma explicação pelo código para os 432 min:** a base entre 21:30 e 05:42 tem 492 min. O cálculo atual pode descontar 60 min de intrajornada suprimida dessa base de dobra, chegando a **432 min**. A aplicação concreta do piso, a classificação do feriado e a regra do ciclo nesses quatro dias permanecem [nao verificado]. `app/escala/models.py:6-20`, `app/ponto/motor_calculo_v2.py:2058-2084`, `:3068-3094`, `:3121-3127`, `:774-812`.

Se confirmada essa origem, são horas devidas de feriado dentro da base do marco, abrangidas pela exceção da L-097. O feriado efetivamente cadastrado em 08/11 e o ciclo aplicável precisam ser demonstrados. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1076-1087`, `app/core/feriados.py:57-83`.

### Medida que fecha o PRONTO

Na sombra, comparar os dois cenários por colab, dia e identidade do par, publicando:

- Feriado julgado, ciclo, folga, decisão HE e base efetiva da dobra. `app/ponto/motor_calculo_v2.py:1017-1087`, `:3121-3127`.
- Trabalhadas, normais, intrajornada, HE50, HE100, HE100_feriado e dobra de folga. `app/ponto/services/fechamento.py:1217-1251`, `app/ponto/services/dia_pago.py:139`.
- Aumento de HE paga sem decisão em cada colaborador da frota 10/11, identificando expressamente as dobras devidas pela lei. `x_4_avais.txt:3995`.

A sonda atual retira o teto para toda a apuração do colaborador e apresenta aumentos também nos controles col879 e col924. A origem de cada aumento precisa ser julgada. O PRONTO permanece [nao verificado]. `x_2_sonda.py:59-62`, `:315-369`, `x_1_pares.txt:11`, `:13-14`.

Também falta provar a publicação do excesso como C9 após o fechamento, pois a sonda elimina a condição que produz o carimbo hoje lido pela lista. `app/ponto/turnos.py:190-213`, `app/ponto/services/teto_na_lista.py:68-83`.

## 4. LACUNA REAL — decisão de alcance

Duas opções de alcance para devolver ao aval, sem instituir lei nova.

- **A — Reconhecer expressamente a classe dos turnos que cruzam a meia-noite.** Aproveita o predicado existente e, na amostra que passou no critério estrito, alcança os 11 mais os três domingos, deixando os dois de col788 para o admin. Custo: ampliar a fatia e medir novamente o impacto na competência 10 e os demais casos da frota. `app/escala/servico_jornada.py:104-111`, `x_1_pares.txt:1-8`, `:36-38`.

- **B — Manter o alcance literal dos 11.** Aguardar evidência julgada por autoridade existente que permita estabelecer a distinção exigida pelo aval. Custo: a cura automática permanece bloqueada, inclusive para os 11, e os três domingos geometricamente equivalentes seguem para conferência administrativa. `x_4_avais.txt:3995`, `app/docs/LEIS.md:124`, `app/ponto/turnos.py:1453`.

**Veredito:** a sonda encontrou 11/11 na origem e cinco pares externos aprovados também pelo tipo estrito. Falta resolver a seleção da fatia e demonstrar o PRONTO financeiro. `x_1_pares.txt:36-38`.

## 18/12 12:21 · sessao d04a80580352 · - · - · origem=Ronald (tmux)

**Q3 — Dobra de feriado compatível com hora devida dentro do marco, ainda sem comprovação por par.**

- Os quatro aumentos de 432 min pertencem integralmente ao subconjunto `he100_feriado`. A janela recorta a entrada em 21:30 e limita a base da HE a 05:42. A dobra de 492 min menos 60 min de intrajornada indenizada explica os 432 min. A intrajornada mínima de 60 min pode existir mesmo sem pausa declarada. `x_1_pares.txt:19-21,24` (anexo fornecido), `app/ponto/motor_calculo_v2.py:3053-3094`, `:1994-2016`, `:774-812`, `:2058-2084`, `app/escala/models.py:6-20`. O perfil, a intra efetiva e a origem específica dos 432 min ficam [nao verificado].
- A presença da janela exclui folga para o par observado. Domingo previsto segue trabalho normal. A dobra de feriado depende do dia da jornada, ciclo e CCT. Em 08/11, a existência de feriado aplicável fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1713-1714`, `:1056-1087`, `:1017-1037`, `:3928-3996`, `app/core/feriados.py:57-83`.
- A main calcula zero HE50 e HE100 nos quatro dias. O turno aberto pode creditar trabalhadas dos pares fechados sem transportar HE. Folga comum e folga sem escala certa também têm outras rubricas. O dado deixa [nao verificado] se a main já pagava esses minutos por essas vias ou em outro dia. `app/ponto/motor_calculo_v2.py:3044-3049`, `:2833-2857`, `app/ponto/services/fechamento.py:1217-1251`, `x_1_pares.txt:19-21,24`.
- A sonda suspende o teto para todos os pares do colaborador na competência, soma HE por dia de períodos normais e FT-feriado e compara com o próprio mensal recalculado. O teste final exclui exatamente a dobra de feriado e verifica somente as 11 origens. O PRONTO permanece sem prova. `x_2_sonda.py:59-62`, `:315-329`, `:335-369`, `:560-569` (numeração contada do anexo). [nao verificado]
- Medida faltante na sombra: identificar cada período pelos pares e dia do juiz, comparar main e alteração restrita, ler previsto, folga, feriado aplicável, ciclo/CCT, decisão, base HE, intra e rubrica que recebe cada minuto. Reconciliar todas as rubricas e dias com os totais mensais de todos os colaboradores das competências 10 e 11. A dobra de feriado tem evento próprio no TXT, portanto exige comprovação da sua causa. `app/folha/export.py:437-460`, `app/ponto/services/fechamento.py:1217-1251`, `x_4_avais.txt:3995`.

## 18/12 12:19 · sessao 680190cc9d79 · - · - · origem=Ronald (tmux)

**Q1 — LACUNA REAL na seleção do fecho.** Há predicados existentes que distinguem os casos, mas seu emprego como condição para fechar o par excedente não está estabelecido nos respectivos contratos.

- **Pausa ausente:** pausa fixa declarada e não batida é reconhecida pelo próprio cálculo, com desconto da interseção da janela. A pausa livre não batida tem tratamento próprio. Isso não constitui L-084. O detector `furos_intervalo` exige também bordas acesas na ata, condição [nao verificado]. `app/ponto/turnos.py:694-703`, `:738-752`, `app/ponto/management/commands/detectar_intervalo_ausente.py:29-88`.
- **L-084:** exige **ambas** as pontas a mais de 180 minutos dos respectivos marcos. Pela sonda, os dois grupos excedem na entrada, mas têm saída próxima. Selecionar pela magnitude da entrada isolada alteraria o predicado. `app/ponto/turnos.py:1441-1452`, `:1714`, `app/ponto/motor_calculo_v2.py:2184`.
- **Janela de HE:** ambos excedem seu teto de entrada de 60 min e recebem recorte e sinalização. O raio de proximidade também admite ambos. `app/ponto/janela_he.py:112-136`, `app/escala/regua_defesa.py:387`, `:437-451`.
- **Duração:** ambos excedem previsto+240 e cabem em 26h. O limite existente de 14h discriminaria os brutos observados, mas pertence à absorção de pausa e aos caminhos com `cont_max_s`. Aplicá-lo ao fecho E→S geral criaria novo uso da regra. `app/ponto/turnos.py:73-89`, `:390`, `:1178`, `:1356-1362`, `:1440-1457`.
- **Dia/noite:** o predicado existente `turno_cruza_meia_noite` diferencia inequivocamente os marcos 21:30–05:42 de 14:00–22:00. A autoridade estabelece o encadeamento dos marcos. Usá-la como seletor da fatia depende de o aval efetivamente limitar esta cura à classe noturna. `app/escala/servico_jornada.py:104-111`, `app/ponto/janela_he.py:54-58`.
- **Descanso:** a guarda de 11h da permuta mede o intervalo entre dois turnos. Os vizinhos dos pares de col788 estão [nao verificado]. `app/ponto/portas/celula.py:957`, `:1070-1097`.
- **C9/C12:** C9 recebe todos os pares separados exclusivamente pelo teto e anexa o dono existente. A divisão entre repetição regular e saída esquecida foi expressamente retirada. C12 formata os sinais publicados pelo motor, incluindo chegada fora da janela, comum aos dois grupos. A sonda não comprova os insumos completos do dono. `app/ponto/services/teto_na_lista.py:12-21`, `:68-83`, `app/escala/services/cadastro_realidade.py:431-467`, `app/ponto/motor_calculo_v2.py:1896-1897`.

Diante disso, a decisão necessária é entre reconhecer documentalmente a classe objetiva de turnos que cruza a meia-noite como alcance da fatia, com nova medida para provar os limites, ou encaminhar os pares cuja distinção segue indeterminada ao admin, com custo de manter trabalho potencialmente válido em aberto até a confirmação. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:1453-1460`, `x_4_avais.txt:3995`.

## 18/12 12:18 · sessao f3ab23684642 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Construção c69 entregue na cópia autorizada.

- Julgamento diário da L-084 integrado à pausa e à janela. `app/ponto/motor_calculo_v2.py:1671`
- Oito casos da tabela G escritos e curas D9 preservadas. `app/ponto/tests/test_intervalo_pre_assinalado.py:1131`
- Quinze mutantes conferidos com `git apply --check`. [r.md](./r.md)

**Achado:** o contraexemplo de 90 minutos de HE paga permanece pela leitura do código, conforme o escopo autorizado. `app/ponto/motor_calculo_v2.py:3859`

RED executado, morte dos mutantes, suíte e impacto de frota [nao verificado]. Certificação reservada ao Code e ao opus. [nao verificado]

## 18/12 12:17 · sessao 305bf3018d6f · - · - · origem=Ronald (tmux)

**Questão 2.** O aval delimita nominalmente os 11 pares do caso de origem. Os outros três domingos têm a mesma geometria e coerência, segundo o raspado, mas estão fora da lista nominal. Pela redação vigente, vão à lista do admin até que a lacuna do predicado seja resolvida. `x_4_avais.txt:3995`.

A competência 10 pode ter seu gravado recalculado. O aval posterior libera 10 e 11 pela L-113, mantendo somente a guarda da 09. `x_4_avais.txt:3979`, `app/ponto/services/fechamento.py:39-53`.

- A sonda calcula em memória com `somente_leitura=True` e `lavrar_dias_pagos=False`. `app/ponto/services/fechamento.py:746`, `:1383-1389`.
- A porta automática da batida chama o escritor mensal, que pode persistir `FechamentoMensal` e `DiaPago`, inclusive em competência exportada. `app/ponto/registro_batida.py:267-277`, `app/ponto/services/fechamento.py:2266-2267`, `:1390-1427`, `:1453-1468`.
- A exportação anterior é preservada e mudanças do gravado são destinadas à Pauta DP. `app/ponto/services/fechamento.py:698-717`, `:613-624`, `:1559-1560`.
- A guarda da regeneração de célula e o veto E4B têm alcance próprio. `app/ponto/portas/celula.py:244-251`, `app/ponto/services/fechamento.py:2293-2309`.

Se ocorreu regravação efetiva em produção na competência 10, **[nao verificado]**.

## 18/12 11:56 · sessao 922e51d805df · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: retirar a excecao de HE da c68 e alimentar a pausa pelo julgamento diario da L-084 | onde: app/ponto/motor_calculo_v2.py:2186

## A. Conferência do aval INTERVALO-PERGUNTA-A-L084-1812-1145

| Referência | Conferência independente |
|---|---|
| L-084 | Correta. Exige ambas as pontas estritamente acima de 3 h dos marcos. `app/docs/LEIS.md:118` |
| Juiz único | Existe no sítio indicado. `app/ponto/motor_calculo_v2.py:2186` |
| Janela de HE | As chamadas existentes julgam o par e o dia, respectivamente. `app/ponto/motor_calculo_v2.py:1749,1790` |
| L-097 | O dia L-084 fica dispensado do recorte da janela. `app/docs/LEIS.md:117-118` |
| L-031 e complemento | Cadastro decide a pausa não batida. Pausa batida a menor indeniza sem tolerância pela regra geral. `app/docs/LEIS.md:79-81` |
| L-032 | Fundamenta o desconto cadastral nos dias descritos pelo cadastro. `app/docs/LEIS.md:82` |
| L-131 | Déficit diário atribuído ao período após o último vão reconhecido. `app/docs/LEIS.md:154` |
| L-099 | Cadastro inconsistente vai à lista do admin. `app/docs/LEIS.md:124` |
| ATA-X-TURNO-PAUSA | A referência existe e a obra está interrompida. `app/docs/BACKLOG.md:1930` |
| CLAUDE.md | Juiz único, escopo literal, RED, aval explícito do motor e proteção das exportadas conferem. `CLAUDE.md:12-43,119,162-180,189-212` |
| CORTES.md | Confirma o escopo sem PAR e o tratamento do turno curto. `app/docs/CORTES.md:702,708` |

**Sem DIVERGE no aval novo.** O corte literal estabelece a preservação do resultado da MAIN como exceção para o dia L-084, inclusive quanto à indenização. Sua aplicação prevalece dentro desse alcance. `x_1:item 1`, `CLAUDE.md:208-212`

**Sim, x_1 supera x_6 item 2 somente nos dias L-084.** Nos demais dias permanece o desconto da parcela alcançada e a regra normal de HE. `x_1:itens 1-2`, `x_6:item 2`

A confirmação independente do hash Git, o registro dos avais de 18/12 em CORTES.md e os números produtivos de col1023 estão [nao verificado].

## B. Complementos ao x_9

As fórmulas dos quatro motores conferem, com duas ressalvas:

- **Partido:** quando as batidas adjacentes pertencem ao mesmo turno, mas o vão não consta dos intervalos reconhecidos, a MAIN usa `gap_min = 0` e pode indenizar o mínimo integral. `app/ponto/motor_calculo_v2.py:3271-3297`
- O mínimo antigo consulta o previsto pela data de `e` no Comercial e 12x36, ou pela saída anterior no Partido. Trocar essa alimentação pelo dia atribuído pode alterar o resultado que x_1 manda preservar. `app/ponto/motor_calculo_v2.py:1399,3074,3286,3540`

## C. Complementos ao encaixe

Há dois pontos adicionais indispensáveis.

- **A publicação precisa sair do julgamento diário.** O ramo individual da janela apenas contabiliza a dispensa. A pontualidade pode eliminar o marco de saída por proximidade à pausa, impedindo a acusação posterior. Isso alcança justamente a geometria do exemplo col1023. `app/ponto/motor_calculo_v2.py:1749-1758,2426-2429`
- Separar a alimentação dos operandos da vigência da janela, reaproveitando o julgamento de `:1769-1814`. Entregar seu resultado à preparação dos pares e à apuração diária. Usar `_l084_do_dia_acusado` para publicar uma vez e impedir nova acusação pela pontualidade. O contador `_janela_fora_por_l084` continua contando os dias efetivamente dispensados da janela. `app/ponto/motor_calculo_v2.py:1792-1814,2241-2257,2556,2658`

Atenção a `chave_da_pausa`. Sua guarda atual pode perder um dia legitimamente herdado quando a entrada não consta originalmente do mapa. A resposta deve acompanhar `origem_julgada` e chegar também ao crédito R3. `x_2:motor_calculo_v2.py:2861-2867,2894-2908,3006-3028`

## D. Complemento ao descarte da c68

O descarte e a preservação enumerados em x_9 conferem.

A cura D9 da precedência tem alcance específico. A chave do par é publicada quando `_dmap.get(ent) == dia`. A família das entradas E com dia geométrico divergente permanece na fila descrita pelo x_4. `x_3:motor_calculo_v2.py:745-760`, `x_4:FILA item 1` [nao verificado]

A reivindicação exclusiva permanece necessária, com a substituição da comparação de distância pela chamada ao juiz existente. `x_3:turnos.py:1808-1823`, `app/escala/utils.py:636-642`

## E. Correção de precisão

O contraexemplo do x_9 confirma **+90 min de HE50 paga** dentro da janela efetiva após o desconto parcial. `app/ponto/motor_calculo_v2.py:3691-3715`, `x_2:motor_calculo_v2.py:2188-2240`

Os 60 min indicados como pendentes são seguramente `minutos_fora_janela` no motor. A publicação no espelho depende da atribuição das células e das guardas do relato. A pendência efetivamente publicada nesse cadastro legado está [nao verificado]. `app/ponto/janela_he.py:192-201,278-398`

A L-099 determina o destino do cadastro inválido. `app/docs/LEIS.md:124`

## F. Complementos ao censo

**leitores:**

- Medição e DIFF — `app/core/medida_leitor_do_dia.py:53`, `app/ponto/management/commands/diff_calculador.py:254`, `app/ponto/management/commands/diff_janela_he.py:70`, `app/ponto/management/commands/diff_reclassificar_partido.py:223`.
- Lista administrativa — `app/escala/services/cadastro_realidade.py:447-450`.

**escritores:**

- Apuração própria das rubricas no calculador — `app/ponto/calculador/regras.py:829-830,862-867`. Na obra passa a consumir os valores apurados pelo motor. `x_2:regras.py:775-797,850-860`.
- Composição efetiva da lista CxR — `app/ponto/services/fechamento.py:423`.

## G. Complementos aos REDs

| Caso | Asserção adicional em minutos |
|---|---|
| Pares partidos, figura col577 do x_9 | Comercial: trabalhado 438, desconto 0, devido 0, suprimido 0, indenizado 0. Os dois trechos de 267 e 171 minutos ficam abaixo do gatilho de indenização da MAIN. `app/ponto/motor_calculo_v2.py:2801-2855,3530-3551` |
| Janela desligada | Exigir uma publicação de L-084 em CxR, inclusive quando a própria pontualidade deixa de ter marco de saída. `app/ponto/motor_calculo_v2.py:1720-1722,2426-2429`, `x_1:item 1` |
| Partido com vão não reconhecido dentro do mesmo turno | Com mínimo 60, confirmar indenização 60 pela fórmula antiga quando `gap_min = 0`. `app/ponto/motor_calculo_v2.py:3271-3297` |

Pronto produtivo, partição dos 15 dias/814 minutos, impacto por competência e execução dos REDs [nao verificado].

perguntas de lei: 0

_4210 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
