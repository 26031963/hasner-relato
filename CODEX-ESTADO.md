# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 22:54** · publicado em **16/12/2026 22:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 22:54 · sessao 4d49dabc9422 · ORFAOS-DOS-CENSOS-DE-HOST · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: corrigir os dois falsos verdes e repetir os selos | onde: bin/esmeril_chamado_censo.py:101

**BLOQUEIA**

1. Os três censos ignoram uma chamada real no argumento padrão de um `def` homônimo. Em memória, `def com_dia_sem_celula(self, c=com_dia_sem_celula()): ...` deixou o dono sem vermelho nominal. O mesmo ocorreu com `pausas_de_celulas` em célula e turno. `bin/esmeril_chamado_censo.py:219`, `bin/esmeril_celula_censo.py:174`, `bin/esmeril_turno_censo.py:272`
2. `_vivas_entre` ainda deixa passar escrita. Redefini o método sob `if True` na própria classe, com `update(**{"status_local": novo})`. O censo completo deu `rc=0`, **0 escritas vermelhas e 2 exceções**, ambas do corpo antigo. O mesmo `update` no corpo original revoga a exceção. `bin/esmeril_chamado_censo.py:101`, `bin/esmeril_chamado_censo.py:143`, `app/chamados/models.py:376`

**FILA**

- Na base da célula, falta a menção do selo de chamado a `com_dia_sem_celula`. Turno bate fora do **0 → 2 SEM DONO** previsto. Chamado bate integralmente. O leitor de `FAMILIA` rodou com **5/7**. `bin/esmeril_celula_censo_de_hoje.txt:31`, `bin/tests/test_esmeril_chamado_censo.sh:221`, `bin/esmeril_turno_censo_de_hoje.txt:6`, `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/esmeril_familias.py:38`

Os plantios simples de remoção, chamada e redefinição sob `if`, `try` ou decorador deram vermelho nominal nos três censos. Os donos atuais existem nos sítios declarados, com motivos sustentados pelo código e pelos testes da cópia. As duas portas antigas saíram, exceção sem escrita deu vermelho e o desligamento já usa `.fechar()`. `bin/esmeril_celula_censo.py:180`, `bin/esmeril_turno_censo.py:280`, `bin/esmeril_chamado_censo.py:159`, `bin/esmeril_chamado_censo.py:225`, `bin/esmeril_chamado_censo.py:290`, `app/chamados/models.py:861`, `app/chamados/models.py:3624`, `app/colaboradores/services/desligamento.py:205`

Reexecução dos selos completos, confirmação do hash e comportamento em produção [nao verificado].

## 16/12 22:53 · sessao f79a54dbbfb5 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: resolver a catraca do juiz batida e o verificador compartilhado de praça, depois certificar no Code e no opus | onde: app/ponto/tests/test_contract_juiz_batida.py:355 e app/core/contrato_feriado.py:66

**Decisão 1 · L-086.** A guarda em `3168` consultava o valor já gravado. Agora consulta `_feriado_dobra_no_dia(dia)` para o dia do grupo. A primeira gravação consulta o mesmo juiz em `3506`. Os nove RED existentes passaram na execução local e voltaram a falhar com o mutante. A comparação em memória de dois pares fictícios no mesmo feriado manteve os minutos, tanto no ciclo com dobra quanto no ciclo simples. Gabarito completo do anexo [nao verificado]. A rubrica é lida pelo fechamento, pelo `DiaPago` e pelo calculador de período. [Regravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168) · [Primeira gravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3506) · [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385) · [Fechamento](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:1486) · [DiaPago](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/dia_pago.py:230) · [Calculador](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/calculador/periodo.py:795)

**Decisão 2 · R8.** `2001` e `2041` recebem a opção de publicar. `2036` e `2094` usam a opção só na emissão. `3394` documenta a distinção e `3395` a `3398` passam a decisão às duas pontas. Com `sim`, o recorte só mede a base e o alerta fica ausente. Com `não` ou silêncio, o recorte é aplicado e sai um alerta de 80 minutos. O RED conferiu **800 trabalhados, 420 noturnos, 80 HE50 no sim, 0 HE50 no não e no silêncio, e 0 HE100 em todos**. Os controles com `he_por_jornada=False` deram a mesma resposta na candidata e na `main`, inclusive no alerta. O fechamento agrega a lista publicada, que também é lida pelo espelho e por Cadastro x Realidade. [Entrada](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2001) · [Saída](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2094) · [Medição](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3393) · [RED](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_ramo2b_turno_que_cruza.py:172) · [Fechamento](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:127) · [Espelho](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/espelho.py:752) · [Cadastro x Realidade](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/cxr_na_lista.py:79) [nao verificado]

**Decisão 3 · Selos.**

- **O93.** Antes cobrava `saida` ou `None` como fim anterior. Agora cobra a saída julgada, com a saída do par como alternativa e `None` para o aberto. O selo passou na execução local. [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_o93_dia_da_jornada.py:109) · [Motor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2959) [nao verificado]
- **Juiz batida.** A cobrança segue em **13** auxiliares privados com `dia` ou `jornada` no nome. O censo mede **14** porque inclui `_apurar_he_por_jornada`, que distribui HE pelos pares do dia recebido. Atualizar o número exigiria subir a catraca. [Censo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_contract_juiz_batida.py:145) · [Catraca](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_contract_juiz_batida.py:355) · [Auxiliar](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2173)
- **Feriado com praça.** A cobrança segue em **zero** chamadas ao juiz sem lugar. O verificador compartilhado reconhece `self.eh_feriado`, mas acusa `motor.eh_feriado` no fechamento, onde `elegivel` identifica um `MotorBase` e a montagem injeta os feriados do colaborador. A correção do verificador compartilhado pede `app/core/contrato_feriado.py`, fora dos arquivos de escrita. [Selo](/home/ronald/wt-codex-par-pelo-turno-224101/app/core/tests/test_contract_feriado_com_praca.py:40) · [Verificador](/home/ronald/wt-codex-par-pelo-turno-224101/app/core/contrato_feriado.py:66) · [Tipo do motor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:472) · [Leitor](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:616) · [Injeção](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/services/fechamento.py:1185)

**Invariantes e verificação.** O diff reutiliza o juiz e o dia já resolvido. As mudanças do R8 controlam a emissão e preservam a medição da pausa, o cadastro que decide seu desconto e a indenização. A atribuição de `PeriodoCalculo.c9` segue no mesmo sítio. A comparação local usou a cópia e dados fictícios. Foram **46 de 48 testes** com adaptadores mínimos de Django em memória, com as duas falhas acima. Suíte Django, sombra integral do gabarito e certificação por Code e opus [nao verificado]. [Dia do grupo](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3150) · [Cadastro da pausa](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:992) · [Medição da pausa](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3439) · [C9](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3385) [nao verificado]

**Mutante 1 · Restaura a guarda pelo valor gravado.** [L-086](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3166,5 +3166,5 @@
                         for p in pares:
                             self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if self._feriado_dobra_no_dia(dia):
+                            if p.minutos_extra_100_feriado:
                                 self._escrever_dobra_do_dia([p], janelas=janelas)
                             elif p.minutos_extra:
```

**Mutante 2 · Restaura a emissão durante a medição da base.** Só o cenário elegível com `sim` voltou a falhar, pelo alerta de 80 minutos. [R8](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/tests/test_ramo2b_turno_que_cruza.py:207)

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3394,7 +3394,7 @@
             # Com o sim, o recorte mede a base. Sem o sim, ele também é a janela aplicada. [nao verificado]
             e, _min_fora_janela = self._entrada_efetiva(
-                periodo.entrada, periodo.saida, _j=padrao, publicar_alerta=not autorizado)
+                periodo.entrada, periodo.saida, _j=padrao)
             s, _min_fora_saida, _s_he = self._saida_efetiva(
-                periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True, publicar_alerta=not autorizado)
+                periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True)
             marco_da_ponta = _s_he
             if (periodo.c9 is not None and _s_he == periodo.saida
```

## 16/12 22:52 · sessao 52b8fea53526 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: incluir o arquivo da volta 6 no escopo da extração | onde: app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36

**153 testes em memória passaram.** A única asserção editada foi a de tipo de data no C5b. Os gabaritos de número e veredito foram preservados. `app/ponto/tests/test_cadastro_futuro_c5b.py:228`

1. **Dublês do cartório.** O66 e NB passaram a responder `entregas_travadas`. Adiamento, C13, OS6 e E4b receberam o sentinela e a consulta de ordem da entrega. E4b lê da fonte a versão aplicável ao dia e alimenta os casos sem vínculo elegível para HE por jornada. A tela usa essa mesma fixture. `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:158` · `app/ponto/tests/test_cartorio_adiamento.py:33` · `app/ponto/tests/test_cartorio_c13_sem_banco.py:35` · `app/ponto/tests/test_os6_turno_aberto_saida.py:469` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1253` · `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:24`
2. **C7.** A extração AST agora carrega a declaração anotada e as constantes de que `versao_para` depende. O teste e o cartório leem os valores da mesma fonte. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:56` · `app/ponto/services/cartorio.py:162` · `app/ponto/services/cartorio.py:288`
3. **Empresa e elegibilidade.** C15 usa uma empresa fictícia na trava em memória do retrato. Feriado e a testemunha compartilhada por C2L e C2U entregam elegibilidade vazia para os casos legados e `motivo=None` para os itens classificados como `entra`. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:54` · `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:354` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:26` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:9` · `app/ponto/tests/test_ramo2b_c2u_export.py:11` · `app/folha/porta_export.py:577`
4. **Fixture congelada.** A análise AST do selo ainda aponta um empréstimo. A extração precisa do arquivo que define o `setUp`, fora da lista autorizada. A volta 9 também toma esse setup. `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:115` · `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:30`
5. **Atos sucessivos.** Furo parcial e queda do veto passaram a `TransactionTestCase` com relógio fixo para que os registros de trava terminem no commit de cada ato. As cobranças esperadas continuam nas asserções originais. `app/ponto/tests/test_furo_parcial_sem_cobranca.py:35` · `app/ponto/tests/test_furo_parcial_sem_cobranca.py:122` · `app/ponto/tests/test_veto_que_cai_rejulga.py:26` · `app/ponto/tests/test_veto_que_cai_rejulga.py:146` · `app/chamados/services/trava_do_colaborador.py:58`
6. **C5b.** A asserção distingue dia civil de instante sem exigir identidade exata com a classe que o freeze substitui. Ela verifica o valor encaminhado pelo sinal de feriado. `app/ponto/tests/test_cadastro_futuro_c5b.py:228` · `app/core/signals.py:22`

A execução integral de porta do export, feriado, C2L, C2U, 7a, furo parcial e queda do veto fica **[nao verificado]**. A execução local usou os testes em memória e a extração da asserção pura do veto. A certificação cabe ao Code e ao Opus. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:8` · `app/ponto/tests/test_veto_que_cai_rejulga.py:135`

### RED do veto

A asserção extraída passou na candidata e falhou no mutante porque a impressão com veto ficou igual à impressão sem veto. `app/ponto/tests/test_veto_que_cai_rejulga.py:139` · `app/ponto/services/cartorio.py:533`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -530,8 +530,6 @@
         ','.join('%s:%s' % (c.pk, c.status_local) for c in chamados),
         str((dna or {}).get('dna_versao')) + str((dna or {}).get('marcos')),
     ]
-    if veto:
-        partes.append('veto:%s' % veto)
     # VIGIA-DE-HORA (18/09): o dia CORRENTE julgado ate o teto guarda quantos marcos ja venceram -- o relogio e insumo.
     # Sem isto o marco que vence as 13:30 nao mudava nada, a celula carimbada as 07:35 era pulada e o furo da tarde so
     # aparecia no cartorio de amanha. Dia passado (teto=None) guarda a impressao de sempre.
```

### RED da trava da entrega

O teste do lote passou na candidata e falhou no mutante porque a releitura encontrou zero chamadas à trava da empresa, quando exigia uma. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1280`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1108,8 +1108,6 @@
             # lavra ordinária pode prosseguir, sem tocar a ata sem par.
             if ato_unitario is not None and ato_unitario.ordem_inversa:
                 transacoes.enter_context(_tx_fecho.atomic())
-            else:
-                _travar_entrega()
             if ato_unitario is not None:
                 ato_unitario.em_transacao = True
             from chamados.services.trava_do_colaborador import colaboradores_travados
```

## 16/12 22:51 · sessao ef4ed3ae17f3 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: a ordem das travas barra G01, G03 e RED7 | proximo: corrigir as fixtures e medir o SQL incremental | onde: app/ponto/services/fechamento.py:1366 · app/ponto/services/dia_pago.py:172

### Onde a lavra para

| Caso | Caminho e decisão |
|---|---|
| **ESC_03** | `fechar` materializa e julga em lote, depois chama o mensal. O lote da fixture usa `reler_lote=False`; a fábrica ainda pode abrir disputa e registrar **Colaborador** antes de **Empresa**. O ramo compatível é `ordem_travas`. Primeiro registro e veto efetivo **[nao verificado]**. A sonda é `retornar_barrados=True` e a fila de sentinelas entre as duas chamadas. Confirmado esse ramo, curar a **fixture** com uma fronteira real entre os atos e preservar **480/660/0**. `app/ponto/tests/test_inventario_escala.py:159` · `app/folha/tests/_celulas.py:26` · `app/ponto/services/cartorio.py:1024` · `app/ponto/services/cartorio.py:1199` · `app/chamados/services/disputa_emissao.py:540` · `app/ponto/services/fechamento.py:1366` · `app/ponto/tests/test_inventario_escala.py:244` |
| **G01 e G03** | A matrícula automática trava o colaborador anterior ao criar o próximo. O `TestCase` retém essas travas e o mock executa o mensal antes do commit. A fatia 12x36 chega a `ordem_travas` por faltar **Empresa antes de Colaborador**. Ambos falham no controle, antes de `_trocar`. Curar a **fixture** com commits reais entre cadastro, controle e troca. Preservar o furo previsto do cedente, a folga trabalhada do controle e o adicional noturno do substituto. `app/ponto/tests/test_o10b_editar_dia_troca.py:69` · `app/ponto/tests/test_o10b_editar_dia_troca.py:87` · `app/colaboradores/models.py:427` · `app/chamados/services/trava_do_colaborador.py:58` · `app/ponto/tests/test_o10b_editar_dia_troca.py:119` · `app/ponto/services/fechamento.py:2562` · `app/ponto/services/fechamento.py:1366` · `app/ponto/tests/test_o10b_editar_dia_troca.py:146` · `app/ponto/tests/test_o10b_editar_dia_troca.py:170` |
| **RED7** | O cadastro em série também deixa **Colaborador** travado pela matrícula automática. A chamada avulsa de `lavrar` encontra a fatia 12x36 elegível, recusa a ordem e devolve `0` antes do `bulk_create`. O teste descarta esse retorno. Curar a **fixture** com matrículas explícitas ou transações separadas e exigir retorno positivo, **1.041 min e 0 HE**. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:184` · `app/colaboradores/models.py:427` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:291` · `app/ponto/services/dia_pago.py:164` · `app/ponto/services/dia_pago.py:417` |

A recusa é da passagem de **HE por jornada v6**, vigente a partir de 11/2026 na candidata. O diff exato com a **main** **[nao verificado]**. A sonda é comparar os escritores no SHA-base e repetir com a mesma fronteira transacional. O teste identifica **col1010 em 05/11** como origem da geometria do RED7. Colaborador real exposto ao veto de ordem **[nao verificado]**. A sonda é cruzar fatia elegível, competência aberta e a sequência de travas do ato real. `app/ponto/services/cartorio.py:162` · `app/ponto/services/fechamento.py:1350` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113`

### C8 e a rodada serial

- **C8.** O anexo registra **+1** nos quatro cenários. O `SELECT … FOR NO KEY UPDATE` de Empresa sai de `app/folha/export.py:628`, mas sua atribuição ao delta **[nao verificado]**. Os chamados do setup já disparam o cartório antes da captura. Outra fonte é a releitura de vínculos e células para julgar elegibilidade. Compare SQL normalizado com pilha e sentinelas nos quatro cenários. Se for releitura, reaproveite o cadastro e a célula relida sob trava. Se for o lock, preserve a aquisição de Empresa antes de Colaborador e teste se ela cabe numa leitura que já ocorre nessa fronteira. **Sem subir o teto nesta volta.** `x_serial.txt:554` · `x_serial.txt:573` · `x_serial.txt:592` · `x_serial.txt:611` · `app/chamados/signals.py:230` · `app/ponto/services/cartorio.py:1094` · `app/ponto/services/cartorio.py:1120` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1367` · `PLANO_PISCADA.md:10`
- **Ordem, freeze e paralelo.** A fuga identificável é `ParPeloTurnoVolta6Test.setUp(self)`, que inicia o freeze da classe emprestada sem o `tearDown` correspondente. O vínculo com as falhas da REGEN ou do Chromium **[nao verificado]**. A sonda é rodar isolado, depois imediatamente após `EmissaoVolta9Test` no mesmo processo e, por fim, no paralelo com traceback interno. O verde serial preserva `dry = projeção = gravado`. O smoke pulado segue sem veredito. O O66 já expõe em série o `ImportError` do dublê. `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:34` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4` · `app/ponto/tests/test_regen_previsto_exato_orm.py:85` · `app/core/tests/smoke_processo.py:54` · `app/ponto/services/cartorio.py:1319` · `app/chamados/tests/test_o66_classe_c_memoria.py:95`

### Brief da cura

**CENSO FECHADO**

leitores:
- `app/ponto/services/fechamento.py:1207`, `app/ponto/services/fechamento.py:1366`, `app/ponto/services/fechamento.py:1882`
- `app/ponto/services/dia_pago.py:172`, `app/ponto/services/cartorio.py:1325`, `app/escala/alimentacao.py:240`, `app/ponto/portas/regen_exportada.py:166`

escritores:
- `app/folha/export.py:628`, `app/chamados/models.py:3202`, `app/ponto/services/fechamento.py:1464`, `app/ponto/services/dia_pago.py:419`, `app/ponto/motor_calculo_v2.py:2094`

| DECISÕES | ARQUIVOS | RED, um mutante por cura |
|---|---|---|
| Separar os atos das fixtures e cobrar a lavra | `app/ponto/tests/test_inventario_escala.py:159` · `app/ponto/tests/test_o10b_editar_dia_troca.py:119` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:299` | Restaurar, respectivamente, o atomic compartilhado, o callback imediato e a matrícula automática no atomic. |
| Tratar C8 após identificar o SQL | `app/ponto/services/cartorio.py:1325` e `app/ponto/services/fechamento.py:2217` se for releitura. `app/folha/export.py:628` se for aquisição duplicada. | Reintroduzir a consulta identificada e fazer os quatro tetos morderem. `app/ponto/tests/test_selo_chokepoint_escrita.py:349` |
| Extrair setup sem freeze e completar os dublês do acervo | `app/folha/tests/test_porta_do_export.py:909` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:36` · `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:156` | Reemprestar o `setUp` decorado. Para os dublês, retirar `entregas_travadas` e reproduzir o erro. |
| Corrigir em produção o alerta provisório do R8 | Na cópia do motor, coordenar `_saida_efetiva` e o cálculo da base em `app/ponto/motor_calculo_v2.py:2094` e `app/ponto/motor_calculo_v2.py:3393`. Se C8 for releitura, coordenar o trecho de elegibilidade de `fechamento.py:2217` pelo leitor já existente em `app/escala/alimentacao.py:240`. | Voltar a publicar o alerta durante a medição provisória. O **sim** deve dar **800/420/80/0** e nenhum alerta. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:137` |

## 16/12 22:51 · sessao 566a6a3541d6 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs ORM e encaminhar ao opus | onde: app/folha/causas.py:119

A candidata está nos dois arquivos pedidos, sobre a base `766c4704b09feae2a4c458d2b8c164f13765a803`. O diff passa em `git diff --check`. [app/folha/causas.py:39](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-224104/app/folha/causas.py:39) · [app/folha/tests/test_causas.py:715](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-224104/app/folha/tests/test_causas.py:715)

### Decisões

| Decisão | Resultado na candidata | Fonte e demais leitores |
|---|---|---|
| **1. P** | Conserva o juiz e a previsão positiva lavrada para incluir a parcial com `trabalha=False`. O intermitente `360/360` entra em P. A folga `0/210` fica fora. `app/folha/causas.py:39` | Juiz em `app/chamados/juizes.py:507`. Projeção em `app/escala/services/leitor_celula.py:549`, consumida pelo fechamento em `app/folha/export.py:329`. |
| **2. F** | Conta datas previstas fora de CADASTRO pela mesma leitura do Raio-X. A ponta sem par conta com as nominais acesas. O `n_missing` cobre atas agregadas sem lâmpadas. `app/folha/causas.py:130` | `app/ponto/services/lastro.py:120` · `app/relatorios/furos.py:46` · `app/relatorios/furos.py:231` |
| **3. O e C** | O conta uma vez por data com sobra. C abrange toda parcial `sem_periodo` dentro da janela elegível. A folga trabalhada com duas sobras contribui uma data para O e uma para C. `app/folha/causas.py:127` · `app/folha/causas.py:139` | `app/escala/services/leitor_celula.py:249` · `app/escala/services/leitor_celula.py:559` · `app/ponto/supra_juiz.py:433` |
| **4. Promoções** | Saem `furos_sem_sinais` e as duas promoções. Os casos retestados passam a `indeterminado`, com a precedência da régua e da fase lavrada. `app/folha/causas.py:141` | O fechamento grava a causa em `app/ponto/services/fechamento.py:1326`. A lista e o Retrato leem o JSON gravado em `app/ponto/services/fechamento_lista.py:126` e `app/folha/retrato_folha.py:1173`. |
| **5. Evidência** | `indeterminado` registra a ponta sem par lavrada, o subtotal de CADASTRO e, quando presente, o realizado da parcial com zero previsto. A frase de `0/210` sai também com F=0. `app/folha/causas.py:164` | A linha e o lote exibem a evidência em `app/templates/ponto/_fech_linha.html:31` e `app/templates/ponto/_fech_lote.html:8`. |
| **6. Legado** | Fora da janela elegível, o classificador usa o mesmo bloco legado. A folga isolada tem asserção do JSON inteiro. Minutos, valores, retenção e TXT seguem por suas entradas próprias. `app/folha/causas.py:28` · `app/folha/causas.py:58` · `app/folha/tests/test_causas.py:907` | `app/folha/export.py:551` · `app/folha/export.py:838` · `app/folha/export.py:1093` · `app/folha/export.py:1448`. O hash lê o JSON gravado em `app/ponto/portas/regen_exportada.py:56`. |

### Casos RED

Os testes de integração usam aprovação pelo DP, cartório e leitura da ata com relógio fixo. A execução dessas portas com ORM fica **[nao verificado]**. `app/folha/tests/test_causas.py:430` · `app/folha/tests/test_causas.py:484` · `app/folha/tests/test_causas.py:522` · `app/folha/tests/test_causas.py:535`

| Caso | P/F/O/C | Causa e evidência esperadas | Teste | [nao verificado]
|---|---|---|---|
| Intermitente `360/360` com outra parcial furada | `2/1/1/0` | `indeterminado` | `app/folha/tests/test_causas.py:835` |
| Parcial fechada, com previsto e realizado positivos | `1/0/0/0` | `sem_furo` | `app/folha/tests/test_causas.py:755` |
| Nominais acesas e saída sem par lavrada | `1/1/0/0` | `indeterminado`, com a ponta na evidência | `app/folha/tests/test_causas.py:736` |
| Parcial furada e folga `0/210` com duas sobras na mesma data | `1/1/1/0` | `indeterminado`, com `0/210` | `app/folha/tests/test_causas.py:886` |
| Parcial dispensada e duas datas com sobra | `1/0/2/0` | `orfa_isolada` | `app/folha/tests/test_causas.py:945` |
| A mesma janela, com folga `0/210` na terceira data com sobra | `1/0/3/0` | `indeterminado`, com `0/210` | `app/folha/tests/test_causas.py:950` |
| Parcial furada e folga trabalhada sem período | `1/1/1/1` | `indeterminado`, com CADASTRO | `app/folha/tests/test_causas.py:913` |
| Parcial dispensada e parcial com um marco vencido apagado | `2/1/0/0` | `indeterminado`. Com `FASE_INVERTIDA`, `escala_fase_deslocada` | `app/folha/tests/test_causas.py:715` |
| Folga `0/210` isolada | `0/0/1/0` na montagem | JSON legado completo com `sem_previsao_escala` | `app/folha/tests/test_causas.py:907` |

**Testes antigos que perdem a promoção.** Cada caso mantém a asserção de contagem e passa a exigir `indeterminado`. [nao verificado]

- Parcial, dia comum e CADASTRO com ou sem sobra em folga, recorte do marco apagado fora de CADASTRO, marcador de isenção com furo e dia previsto sem ata. `app/folha/tests/test_causas.py:135` · `app/folha/tests/test_causas.py:144` · `app/folha/tests/test_causas.py:149` · `app/folha/tests/test_causas.py:231`
- Furo e sobra junto de outro furo, sinais coexistentes e realizado sem hora identificada junto de dia comum furado. `app/folha/tests/test_causas.py:330` · `app/folha/tests/test_causas.py:351` · `app/folha/tests/test_causas.py:356`
- Parcial dispensada junto da furada, folga com e sem sobra, intermitente com e sem parcial no dia da sobra e entrada isolada em folga intermitente. `app/folha/tests/test_causas.py:715` · `app/folha/tests/test_causas.py:774` · `app/folha/tests/test_causas.py:816` · `app/folha/tests/test_causas.py:835` · `app/folha/tests/test_causas.py:860`
- Dia comum antes de receber batidas, realizado noturno junto de furo comum, vencimento no teto inclusivo e sobra lavrada junto de outro dia furado. `app/folha/tests/test_causas.py:955` · `app/folha/tests/test_causas.py:971` · `app/folha/tests/test_causas.py:1010` · `app/folha/tests/test_causas.py:1053`

**Execução local.** Passaram 5 testes de `app/folha/tests/test_causas_sem_previsao.py:33`, 42 testes sem ORM de `app/folha/tests/test_causas.py:50` com dependências de Django isoladas e 10 comparações de JSON em memória com lavra e leitor reais sobre insumos fictícios. Cada mutante abaixo quebrou a comparação correspondente. A base já acertava P no caso `0/210`. Nesse caso o RED é contra o mutante, que eleva P de 1 para 2. Os outros quatro casos divergiram da candidata também na base. A suíte ORM, a certificação e o efeito em produção ficam **[nao verificado]**. `app/folha/causas.py:39` · `app/folha/causas.py:119` · `app/folha/tests/test_causas.py:715`

### Mutantes contra a candidata

**1. P pela guarda de batida casada com realizado.** A folga `0/210` entra em P e o placar vira `2/1/1/0`. `app/folha/tests/test_causas.py:886`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -39,7 +39,7 @@
     uteis = [d for d in (grade.get('dias') or []) if d and d.get('tipo_dia') not in IGNORADOS]
     if any(d.get('tipo_dia') == 'ausencia' for d in uteis):
         from chamados.juizes import ausencia_parcial_cobra_o_resto
-        from ponto.supra_juiz import _dia_sem_trabalho_pelo_juiz
+        from ponto.supra_juiz import _celulas_com_hora, _dia_sem_trabalho_pelo_juiz
 
         # O leitor entrega uma linha por data. Grades sem data usam a posicao da linha.
         dias = {d.get('data') or i: d for i, d in enumerate(uteis)}
@@ -47,7 +47,10 @@
         # A previsao lavrada distingue convocacao de folga trabalhada.
         parciais_previstas = {
             data for data in parciais
-            if not _dia_sem_trabalho_pelo_juiz(dias[data]) or (dias[data].get('minutos_previstos') or 0) > 0
+            if not _dia_sem_trabalho_pelo_juiz(dias[data]) or (
+                _celulas_com_hora(dias[data].get('celulas'))
+                and (dias[data].get('minutos_realizados') or 0) > 0
+            )
         }
         if parciais_previstas:
             return _classificar_com_parcial(dias, parciais, parciais_previstas, regua)
```

**2. F só por `missing`.** A ponta lavrada cai de F e a janela devolve `sem_furo`. `app/folha/tests/test_causas.py:736`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -129,8 +129,7 @@
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: dias previstos com lastro de furo fora do CADASTRO, e o recorte das parciais com periodo.
     faltas = {data: faltas_na_ata(d) for data, d in dias.items() if data in previstos and data not in cadastro}
-    furos = {data for data, marcos in faltas.items()
-             if marcos or (not atas[data].get('lampadas') and (atas[data].get('n_missing') or 0) > 0)}
+    furos = {data for data in previstos - cadastro if _miss(dias[data])}
     furos_parciais = {data for data in furos & parciais_previstas if dias[data].get('periodo_parcial')}
     # A e AP: dias do vinculo sem celula ou ata, e o recorte previsto.
     sem_apuracao = {data for data in dias if not atas.get(data)}
```

**3. C restrito a P.** O CADASTRO da folga desaparece e C cai de 1 para 0. `app/folha/tests/test_causas.py:913`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -125,7 +125,7 @@
     # P: dias de trabalho e parciais elegiveis.
     previstos = {data for data, d in dias.items() if d.get('tipo_dia') == 'trabalho'} | parciais_previstas
     # C e CA: parciais sem periodo na janela inteira, e quantas tem marco nominal apagado.
-    cadastro = {data for data in parciais if dias[data].get('periodo_parcial') == 'sem_periodo'}
+    cadastro = {data for data in parciais_previstas if dias[data].get('periodo_parcial') == 'sem_periodo'}
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: dias previstos com lastro de furo fora do CADASTRO, e o recorte das parciais com periodo.
     faltas = {data: faltas_na_ata(d) for data, d in dias.items() if data in previstos and data not in cadastro}
```

**4. Aviso condicionado a furo sem sinais.** Desaparece a frase de `0/210` na janela com três datas com sobra e F=0. `app/folha/tests/test_causas.py:930`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -117,7 +117,7 @@
 
 
 def _classificar_com_parcial(dias, parciais, parciais_previstas, regua):
-    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO
+    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO, _celulas_com_hora
     from relatorios.furos import faltas_na_ata
 
     atas = {data: d[INSUMO_DIA_SEM_TRABALHO]['ata'] for data, d in dias.items()
@@ -174,8 +174,14 @@
                 if marco.get('marco') == 'batida_sem_par':
                     _, detalhe = FURO_PARCIAL_SEM_PAR[marco['tipo']]
                     evidencia += f' {detalhe}.'
+        ha_furo_sem_sinais = any(
+            not (_celulas_com_hora(dias[d].get('celulas')) or d in orfas
+                 or any(c and c.get('pendente') for c in dias[d].get('celulas') or [])
+                 or (dias[d].get('minutos_realizados') or 0) > 0)
+            for d in furos
+        )
         for data, dia in dias.items():
-            if data in parciais and data not in parciais_previstas:
+            if ha_furo_sem_sinais and data in parciais and data not in parciais_previstas:
                 realizados = dia.get('minutos_realizados') or 0
                 if (dia.get('minutos_previstos') or 0) == 0 and realizados > 0:
                     evidencia += f' dia com parcial aprovada, 0 minuto previsto e {realizados} minutos realizados.'
```

**5. Furo sem sinal promovido a `falta_real`.** A janela `2/1/0/0` troca a causa mesmo com o mesmo placar. `app/folha/tests/test_causas.py:715`

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -117,7 +117,7 @@
 
 
 def _classificar_com_parcial(dias, parciais, parciais_previstas, regua):
-    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO
+    from ponto.supra_juiz import FURO_PARCIAL_SEM_PAR, INSUMO_DIA_SEM_TRABALHO, _celulas_com_hora
     from relatorios.furos import faltas_na_ata
 
     atas = {data: d[INSUMO_DIA_SEM_TRABALHO]['ata'] for data, d in dias.items()
@@ -158,6 +158,13 @@
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
         causa = 'sem_furo'  # (vii)
+    elif not (orfas - previstos) and any(
+        not (_celulas_com_hora(dias[d].get('celulas')) or d in orfas
+             or any(c and c.get('pendente') for c in dias[d].get('celulas') or [])
+             or (dias[d].get('minutos_realizados') or 0) > 0)
+        for d in furos
+    ):
+        causa = 'falta_real'
     else:
         causa = 'indeterminado'  # (ix)
 
```

## 16/12 22:50 · sessao a34f59604e8a · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde 11 | proximo: Code e opus verificarem a candidata | onde: app/ponto/services/fechamento.py:388

Passaram 10 testes do repositório e uma sonda de escrita e carimbo, em execução isolada com relógio fixo e dublês em memória. Os três mutantes produziram as falhas esperadas. Suíte Django completa e integração com banco [nao verificado]. `app/escala/tests/test_contract_juiz_escala.py:230` · `app/folha/tests/test_e4_parte5_dinheiro.py:120` · `app/folha/tests/test_porta_folha.py:58` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:49` · `app/ponto/tests/test_ramo2_heranca_vao.py:569`

1. **Vigência.** O fechamento comparava o fim da geradora com o dia. Agora consulta `vinculo_do_dia` para a geometria da troca, cuja confirmação continua governando o crédito. O censo identifica as duas linhas que carregam candidatas para o juiz da batida. O espelho também chama a apuração por fatia. Nos dois casos fictícios, o par rendeu 240 minutos uma vez, na geradora quando ela ainda cobria o dia e no vínculo escolhido pela vigência quando a edição apontava para a geradora já vencida. `app/ponto/services/fechamento.py:254` · `app/ponto/services/fechamento.py:385` · `app/ponto/services/fechamento.py:536` · `app/escala/alimentacao.py:297` · `app/escala/tests/test_contract_juiz_escala.py:89` · `app/ponto/juiz_batida.py:250` · `app/ponto/services/espelho.py:1218` · `app/folha/tests/test_e4_parte5_dinheiro.py:180`
2. **Segunda aprovação.** O retorno silencioso virou `ValueError` após a releitura travada, antes de chamar o relógio e o `save()`. A view consome essa porta. O teste da main passou com ORM em memória. `app/ponto/services/fechamento.py:1915` · `app/ponto/models.py:501` · `app/ponto/views.py:1539` · `app/folha/tests/test_porta_folha.py:58`
3. **Leitura.** O selo confundia `leitura.update(refeitos)` com persistência. Agora examina o alvo da chamada nos ramos de leitura. A apuração usa esse dicionário como retorno, e o leitor individual consome o resultado. O `QuerySet.update` plantado em memória foi detectado. `app/ponto/services/fechamento.py:1396` · `app/ponto/services/fechamento.py:1877` · `app/ponto/services/fechamento.py:2476` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:56`
4. **Herança da virada.** Os dublês do espelho e do PDF passaram a fornecer a empresa fictícia e a resposta de elegibilidade, e as chamadas da virada passaram o mapa por `_turnos_na_virada`. Os quatro testes passaram com as expectativas anteriores. O PDF lê o espelho, e o motor consome o mapa. `app/ponto/tests/test_ramo2_heranca_vao.py:580` · `app/ponto/tests/test_ramo2_heranca_vao.py:878` · `app/ponto/services/espelho.py:1068` · `app/relatorios/pdf_espelho.py:241` · `app/ponto/motor_calculo_v2.py:2867`

### Mutante 1 · devolve a comparação ao fechamento

Os selos acusaram a decisão local. O teste da juíza recebeu `None` para a edição vencida, e o teste do dinheiro acusou a ausência da consulta à juíza para a troca. `app/escala/tests/test_contract_juiz_escala.py:245` · `app/escala/tests/test_contract_juiz_escala.py:290` · `app/folha/tests/test_e4_parte5_dinheiro.py:185` · `app/folha/tests/test_e4_parte5_dinheiro.py:211`

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -295,8 +295,6 @@
         if e is None:
             return None
         if e.data_fim is not None and e.data_fim < data:
-            if para_troca and getattr(cel, 'origem', None) == 'editada':
-                return vinculo_do_dia(colaborador_id, data, escalas)
             return None
         if e.data_inicio is not None and e.data_inicio > data:
             return None
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -383,10 +383,13 @@
                     celulas_dos_turnos.update(celulas_do_periodo([colab.pk], dia, dia))
                 candidatos = escalas_do_dia(colab.pk, dia, celulas=celulas_dos_turnos)
             dono = vinculo_do_dia(colab.pk, dia, candidatos, celulas=celulas_dos_turnos)
+            celula = celulas_dos_turnos.get((colab.pk, dia))
             vinculo_da_edicao = dono
-            if dono is None:
-                vinculo_da_edicao = vinculo_do_dia(
-                    colab.pk, dia, candidatos, celulas=celulas_dos_turnos, para_troca=True)
+            if dono is None and getattr(celula, 'origem', None) == 'editada' and any(
+                e.pk == celula.escala_geradora_id and e.data_fim is not None and e.data_fim < dia
+                for e in candidatos
+            ):
+                vinculo_da_edicao = vinculo_do_dia(colab.pk, dia, candidatos)
             donos_dos_turnos[dia] = dono, vinculo_da_edicao
         return donos_dos_turnos[dia]
 
```

### Mutante 2 · devolve sucesso silencioso na segunda aprovação

A asserção que exige `ValueError` falhou. `app/folha/tests/test_porta_folha.py:64`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1917,9 +1917,7 @@
         if atual is None or atual.colaborador.empresa_id != empresa_id:
             return None
         if atual.status == 'aprovado':
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. Reabra explicitamente antes de editar.'
-            )
+            return atual
         atual.status = 'aprovado'
         atual.aprovado_por = por
         atual.aprovado_em = timezone.now()
```

### Mutante 3 · isenta todo `update`

O selo devolveu uma lista vazia diante do `QuerySet.update` plantado, e a asserção falhou. `app/ponto/tests/test_e5_fechamento_como_leitura.py:56` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:71`

```diff
diff --git a/app/ponto/tests/test_e5_fechamento_como_leitura.py b/app/ponto/tests/test_e5_fechamento_como_leitura.py
--- a/app/ponto/tests/test_e5_fechamento_como_leitura.py
+++ b/app/ponto/tests/test_e5_fechamento_como_leitura.py
@@ -64,9 +64,7 @@
             )
             gravacoes = [
                 ast.get_source_segment(codigo, n) for n in chamadas
-                if n.func.attr in ('save', 'update', 'create')
-                and not (n.func.attr == 'update' and isinstance(n.func.value, ast.Name)
-                         and n.func.value.id == 'leitura')
+                if n.func.attr in ('save', 'create')
             ]
             self.assertEqual(esperado, gravacoes)
 
```

## 16/12 22:46 · sessao 84dcc9aba351 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado | CONTINUAR | proximo: volta com host, inteira pre-opus e opus final | onde: bin/suite_impacto_host.sh:18

**Censo dos três bloqueios.** Os três nasceram no r3. A main do diff fornecido não criava arquivo de prova e devolvia `1` em qualquer falha do `timeout`. O laço disparou pelo mesmo arquivo e pela subida de 1 para 3 bloqueios. `bin/suite_impacto_host.sh:14–20` na preimagem de `x_diff_total.patch`; `x_laudo_r2.md:1`, `x_laudo_r3.md:1`, `CLAUDE.md:212–219`.

1. **Prova preenchida ou apagada.** O `rg` dos 138 `test_*.sh` não achou selo que escreva, apague ou varra o `/tmp` compartilhado de forma a atingir a prova. O `ls /tmp` é texto de fixture, e o `chmod` atua em pasta própria. Vagas e censo podem propagar `124` pelo prazo interno de 1800 s, depois dos tetos externos de 300/420 s, ou propagar `137` se o filho receber SIGKILL. Ocorrência na bateria [nao verificado]. Os outros `124/137` encontrados são internos a fixtures. `bin/suite_impacto_host.sh:8–17,68–75`, `bin/tests/test_censo_antes_da_vaga.sh:43–111,130,1874`, `bin/tests/test_codex_n_vagas.sh:38–106,123`, `bin/tests/test_rm_com_guarda.sh:237–240`, `bin/tests/test_acorda.sh:417–424`, `bin/tests/test_colher_rc.sh:431–440`.
2. **Abertura falha.** O redirecionamento acontece antes de iniciar o selo. Se falhar, sai `1` sem selo executado. Produtor real [nao verificado]. `bin/suite_impacto_host.sh:18–32`.
3. **Limpeza falha ou é interrompida.** O `rm` pode falhar e preservar `0`, deixando o arquivo. A interrupção pode deixar sobra na rota direta. Na jaula, o `/tmp` é da montagem. Ocorrência real [nao verificado]. `bin/suite_impacto_host.sh:34–44,68–79`.

**Quem lê o RC.** Impacto e `suite.sh --volta` abortam e propagam ambos. O wrapper grava `VOLTA_VERMELHA` para `1` e `VOLTA_INFRA` para `71`, salvo Ruff vermelho, que vence. Ambos barram a inteira quando vêm do host. ACORDA só avança com `0`, e o pouso exige recibo `0`. `1 → 71` esconde um selo vermelho sob infra. `71 → 1` manda ao construtor um vermelho sem veredito. `bin/suite_impacto.py:301–306`, `bin/vizinhos_da_volta.py:33`, `bin/suite.sh:266–277`, `bin/volta_intermediaria.sh:16–32,74–109`, `bin/acorda.py:81–101`, `bin/pista_certifica.sh:76–79`.

**Decisão.** O r3 preserva a prova do disparo e carrega os três riscos acima. Fechar só os casos com produtor demonstrado dá o mesmo delta: nenhum reparo adicional. Usar só `124/137` elimina o temporário e perde a distinção da saída espontânea. Preservar essa distinção sem arquivo exigiria outro canal para o stderr. Os três itens ficam em fila pelo PRINCÍPIO. `CLAUDE.md:162–179,233–238`, `app/docs/LEIS.md:103`, `app/docs/BACKLOG.md:1524,3350`, `bin/tests/test_suite_impacto.py:996–1033`.

**Construir: nenhum arquivo.** O r3 segue como está para volta com host, inteira e opus final. A sonda anexada registra RED na base e nos mutantes, com timeout real `124`. Volta com host, inteira e SHA certificado [nao verificado]. Os portões e tetos seguem os vigentes. Adiar a bateria da volta ou da inteira, ou afrouxar os tetos, exige palavra do Ronald. `x_red.txt:1–4`, `bin/tests/test_suite_impacto.py:1023–1033`, `CLAUDE.md:146–150,189–192`, `app/docs/CORTES.md:674,678`.

## 16/12 22:46 · sessao 3f16dc8ab3cf · ESMERIL-3B-V3-1612-2232 · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor Codex da fatia 1 para os arquivos fora da pétrea | onde: x_aval.txt:1 [nao verificado]

## Reconferência

As divergências da fatia 1 têm resposta no V3 ou na lei escrita. A abertura passa `--encadeia` na chamada efetiva da sessão. A ACORDA julga a cabeça e os elos pelo papel e pela execução, admite pré-verificador Codex em mão única e limita a triagem automática à leitura. A sessão mantém o aceite de RED novo e mutantes, o julgamento e destino de cada achado, o LAÇO, a escrita da triagem e os despachos vedados à ACORDA. O V3 libera a abertura antes do pouso da ACORDA-NA-PORTA-USO e mantém prioridade total da PAR-PELO-TURNO. `x_aval.txt:1`, `bin/acorda.py:85–105`, `bin/acorda.py:195–205`, `app/docs/PROMPTS.md:3659`, `CLAUDE.md:212–218`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `.claude/skills/cura-e-selos/SKILL.md:38–57`

**Ressalva ao item 8.** A guarda desta cópia recusa `bin/tests/test_acorda.sh` ao Codex. O V3 delega ao Code a escolha da via do selo sem parar a construção comum. A frase que fixa Opus na mesma cópia fica sujeita à vigência da pétrea. Para a parte entregue ao Codex em obra nova, a cláusula reserva ao Opus a conferência e condiciona a construção do selo ao pouso da mudança da guarda. Todo diff pétreo exige Opus final completo e `APROVA-DIFF`. A abertura do Codex para os arquivos comuns já tem autorização. `x_aval.txt:1`, `x_texto_corrigido.md:10`, `CLAUDE.md:293–305`, `bin/codex_pergunta.sh:297–302`, `bin/codex_pergunta.sh:347–357`, `bin/tests/test_acorda.sh:60–69`

**Item 4 — cabe com o wrapper atual.** A sessão usa o `r.rc` do verificador como gatilho de um **novo** `PROXIMO.md`, com a leitura como cabeça, e fornece a marca V6 e o candidato a `rito.py colheita` ou a `colher_rc.py` diretamente. `_prepara` confere obra, caminho e hora do recibo, avalia o candidato por `Acorda` e `proximo_colhido` e protege o plano anterior se ainda houver passo utilizável. `colher()` publica primeiro o plano e depois a marca, sob `lanca.lock`. O construtor precisa fazer o juiz compartilhado reconhecer e validar essa cabeça de leitura. A lista de tipos do `--encadeia` continua servindo ao plano original. `bin/rito.py:41–47`, `bin/colher_rc.py:94–125`, `bin/colher_rc.py:137–180`, `bin/rc_sem_colher.py:547–559`, `bin/acorda.py:93–105`, `bin/codex_pergunta.sh:576–594`

**Item 6 — a trilha prova o lançamento, e o recibo precisa de vínculo com ele.** `bin/acorda.py::_registra` grava hora, gatilho, lançador e geração. `_passagem` grava o SHA em `SHA_PLANO` e o PID em `LANCADO`. Obra e passos constam dos caminhos. `_trilha` hoje ignora `SHA_PLANO` e descarta geração e detalhe, então falta aproveitar esses campos no leitor. Para provar que o `r.rc` tardio veio daquela execução e daquela publicação, caminho e hora sozinhos são insuficientes. O escritor do `r.rc` é o `lanca.sh` produtor. A cópia identifica esse papel, mas o gravador efetivo de cada recibo real e um campo de vínculo já gravado nele ficam [nao verificado]. O `.id` do wrapper prova a identidade do laudo. `bin/acorda.py:109–113`, `bin/acorda.py:232–245`, `bin/rc_sem_colher.py:287–310`, `bin/rc_sem_colher.py:386–410`, `bin/codex_pergunta.sh:95–105`, `bin/codex_pergunta.sh:1171–1183`

**Fatia 4 — fica sem despacho e a 1 pode abrir.** A espera específica de 14/12 continua vigente. A substituição literal do V3 alcança os avais ESMERIL-3B de 16/12 e a ordem põe a fatia 4 depois da 3. Qualquer mudança nessa espera sobe ao Ronald para a fatia 4. `x_aval.txt:1`, `x_contrato_3b.md:55–58`, `app/docs/PROMPTS.md:3915`, `app/docs/BACKLOG.md:3332`, `app/docs/LEIS.md:62`, `CLAUDE.md:193–211`

## Brief do construtor Codex

**BASE** `35ae89c4287f9d4d77ae372b850938aa341160bd`, em cópia própria conforme LEI-AKITA 10. A exportação fornecida carece de metadados Git para confirmar o HEAD [nao verificado]. `CLAUDE.md:33–34`

**ARQUIVOS** `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py`, `bin/tests/test_rito.sh` e `bin/tests/test_colher_rc.sh`. Incluir `bin/colher_rc.py` somente se a publicação validada exigir ajuste na própria porta. `bin/tests/test_acorda.sh` segue o despacho pétreo do Code. Diff sem `app/`, sem mudança em `bin/codex_pergunta.sh`, sem juiz ou instrumento novo. A marca V6 em `app/docs/RELATO.md` é escrita operacional da porta existente. `x_texto_corrigido.md:10–11`, `x_aval.txt:1`, `bin/colher_rc.py:137–168`, `bin/codex_pergunta.sh:297–302`, `bin/tests/test_acorda.sh:60–69`

**Leitores**

- `bin/acorda.py:93` — seleciona o passo. Em `bin/acorda.py:232–245`, consulta a elegibilidade antes do GO.
- `bin/rc_sem_colher.py:287` — lê a trilha. `bin/rc_sem_colher.py:351–410` julga pendência e consumo, usados pela foto de recibos, pela colheita e pelas paradas. `bin/rc_sem_colher.py:273–277`, `bin/rc_sem_colher.py:547–559`, `bin/rc_sem_colher.py:650–653`
- `bin/colher_rc.py:104` — valida candidato e plano instalado pelo mesmo juiz. `bin/colher_rc.py:104–125`
- `bin/disjuntor.py:3929` — `ESPERA_UNICA` consulta o mesmo juiz. O rito prepara a consulta ao `vercode`. `bin/rito.py:86–101`
- `bin/hook_stop_fila1.py:1732` — autoridade para estacionamento da obra por `lei:` ou `PAREI: !`. `CLAUDE.md:187`
- `bin/disjuntor.py:1562` — lê o `.id`; a validação existente vincula papel e hash ao laudo. `bin/disjuntor.py:1603–1611`

**Escritores**

- `bin/codex_pergunta.sh:587` — escreve o plano da entrada pelo wrapper. `bin/codex_pergunta.sh:1185–1194`
- `bin/colher_rc.py:155` — publica o plano separado e a marca V6 sob a trava. `bin/colher_rc.py:155–168`
- `bin/acorda.py:109` — escreve `disparos.tsv`, com `SHA_PLANO`, `RESERVADO` e `LANCADO`. `bin/acorda.py:227–245`
- `bin/pausar.sh:74` — grava a geração e publica a pausa. `bin/pausar.sh:74–89`
- `bin/codex_pergunta.sh:98` — atribui o `r.rc` ao lançador da sessão. Caminhos dos produtores reais [nao verificado].
- `bin/codex_pergunta.sh:1175` — publica a identidade do laudo da chamada. `bin/codex_pergunta.sh:1175–1183`
- `bin/disjuntor.py:1580` — escreve o veredito de triagem pela chamada da sessão. `bin/disjuntor.py:1622–1628`, `bin/disjuntor.py:4822–4825`

**Decisões e provas exigidas**

| Nº | Decisão | RED | Um mutante |
|---|---|---|---|
| 1 | Armar na chamada efetiva. `rito.py` só prepara e a sessão passa a cadeia também na chamada direta. | Exercitar as duas entradas e verificar o plano armado com SHA e gatilho da volta. | Omitir `--encadeia` na chamada direta. `bin/rito.py:70–83`, `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:1185–1194` |
| 2 | Aplicar `< 180 s` desde a publicação para a cabeça e desde o recibo elegível para o elo tardio, no juiz compartilhado. | Recorte que termina aos 270 s abre o próximo elo. Aos 179 s da origem aplicável há pendência e aos 180 s há devolução. Exercitar cron, colheita e espera. | Usar o mtime do plano também para o elo tardio. `x_texto_corrigido.md:8`, `bin/rc_sem_colher.py:399–410`, `bin/disjuntor.py:3918–3932`, `bin/tests/test_colher_rc.sh:315–333` |
| 3 | Provar continuidade da mesma publicação, obra, volta, SHA e geração, ligando o recibo ao lançamento anterior. Respeitar pausa global e estacionamento da obra. | Zero novo em plano velho sem início provado, recibo reaproveitado, SHA ou geração trocados, plano substituído e obra pausada devolvem à sessão. | Aceitar zero recente como prova suficiente. `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:287–310`, `bin/hook_stop_fila1.py:1732–1750`, `x_texto_corrigido.md:8` |
| 4 | Reservar e deduplicar pelo par gatilho/lançador e identidade da execução, sob a trava existente. Só repetir reserva vencida com prova de que o GO anterior ficou sem execução. | Duas passagens concorrentes produzem um GO e um `LANCADO`. Par errado e reserva inconclusiva ficam sem prova de consumo. | Deduplicar só pelo lançador. `x_contrato_3b.md:42`, `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:386–397` |
| 5 | Validar papel e execução desde a cabeça, inclusive em plano legado. | Em ambas as mãos, testar construtor, Opus, pouso, deploy, apply, export, `!` e sonda de banco na cabeça e no elo. Incluir lançador com rótulo permitido e execução vedada. Todos ficam sem GO. | Restaurar a exceção da cabeça. `x_aval.txt:1`, `bin/acorda.py:64–105`, `bin/acorda.py:195–205`, `bin/codex_pergunta.sh:875–878`, `bin/sonda_leitura.sh:137–164` |
| 6 | Admitir pré-verificador Codex de leitura em mão única com diff identificado e aceite da mesma volta. | Controle em mão única lança o pré-verificador. Aceite ausente, diff ilegível e rota com sonda devolvem à sessão. | Restaurar mão dupla como requisito para o pré-verificador. `x_aval.txt:1`, `bin/acorda.py:85–90`, `bin/mao_unica.py:220–229`, `.claude/skills/cura-e-selos/SKILL.md:38–57` |
| 7 | Publicar a leitura da triagem pela colheita após o verificador. Vincular recibo, laudo e `.id` da chamada. | Laudo correspondente abre uma leitura pelo plano separado. Laudo ou `.id` trocado devolve. Achado novo chega à sessão sem escrita de veredito nem promoção da inteira. | Aceitar `rc=0` sem conferir a identidade do laudo. `bin/colher_rc.py:104–125`, `bin/colher_rc.py:155–168`, `bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1603–1628` |

**Pronto** exige `LANCADO > 0` no `vercode` para uma volta real de mão única, com hora, SHA e PID conferidos na trilha, sem pouso nem `!` disparado. Os 14 `LANCADO` do anexo são agregados de 03–05/12 e a mão das obras fica [nao verificado]. A régua antes/depois usa janelas comparáveis de 99 min. O antes registrado é de 276 turnos e 1,208 ponto de `%COTA` em `COLHE-AUTO`, contando todo o trabalho atribuído às janelas. O depois, o lançamento de aceite e os resultados dos REDs ficam [nao verificado]. `x_aval.txt:1`, `x_disparos.txt:2–9`, `x_contrato_3b.md:47–51`, `app/docs/RELATO.md:5843–5845`, `bin/acorda.py:242–245`

## 16/12 22:43 · sessao 0ee8cc96c93b · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: isolar a prova do selo e tratar falhas do temporário | onde: bin/suite_impacto_host.sh:18

**BLOQUEIA**

1. O falso `71` por `SECONDS` foi corrigido. O redirecionamento tira o stderr original do selo e dos filhos que o herdam, mas o temporário fica no `/tmp` gravável compartilhado com eles. Um selo com o mesmo UID pode preencher ou apagar a prova. Isso permite `1 → 71` na classificação de uma saída espontânea `124/137`, ou `71 → 1` num disparo real. `bin/suite_impacto_host.sh:18–32,68–75`
2. Se a abertura do temporário falhar após `mktemp`, o selo nem roda e a falha cai no ramo vermelho `1`. A falha do próprio `mktemp` tem diagnóstico e retorna `71`. `bin/suite_impacto_host.sh:18–34`
3. A falha de `rm` é ignorada e pode deixar o temporário para trás com retorno `0`. Também falta limpeza na interrupção após a criação. `bin/suite_impacto_host.sh:18–44`

A função exportada recebe a pasta por argumento e o `bwrap` fornece `/tmp` e `TMPDIR`. O anexo registra timeout real com `124`, mas só cobre a falsificação pelo stderr comum. Outros diagnósticos do GNU `timeout -v` junto de `124/137`, inclusive por sinal externo encaminhado, ficam [nao verificado]. `bin/suite_impacto_host.sh:6–7,68–75` `bin/tests/test_suite_impacto.py:1009–1033` `x_red.txt:1–4`

**FILA**

- Filho em segundo plano pode manter aberto o pipe de `saida` além do teto. `bin/suite_impacto_host.sh:24–25`
- `timeout` indisponível vira vermelho. `bin/suite_impacto_host.sh:24–32`
- A rota remota converte `75` em `1`. `bin/suite.sh:807`
- Falha ao gravar `.fim` pode preservar `0`. `bin/volta_intermediaria.sh:107–109`

Reexecução das sondas, `bwrap` real, hash e produção [nao verificado].

## 16/12 22:42 · sessao e2b493ea5636 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: liberar na tabela 2 a guarda da dobra e os pontos da medição provisória de R8 | onde: app/ponto/motor_calculo_v2.py:3168 e app/ponto/motor_calculo_v2.py:3393

- **L-086.** A faixa `3147–3167` da tabela 2 termina antes da guarda por `minutos_extra_100_feriado`. A cura exige liberar a linha `3168` para usar o mesmo juízo do dia que a primeira gravação já consulta na linha `3504`. [Guarda da regravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3168) · [Primeira gravação](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3504)
- **R8.** A janela provisória força `autorizado=False` antes de medir a saída. Essa medição pode publicar o alerta antes de o motor reaplicar o `sim`. A cura exige liberar o trecho da medição em `3393–3396` e o controle da emissão em `2094`, fora da tabela 2. [Medição provisória](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3393) · [Emissão](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:2094) · [Reaplicação do sim](/home/ronald/wt-codex-par-pelo-turno-224101/app/ponto/motor_calculo_v2.py:3412)

Parei antes da primeira edição. Candidata, ajustes dos selos, testes e patches dos mutantes ficaram pendentes. Execução e preservação dos minutos [nao verificado]. [nao verificado]

## 16/12 22:41 · sessao 936594b9019e · ESMERIL-3B-V3-1612-2232 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o brief da fatia 1 e resolver a ordem do corte | onde: bin/acorda.py:103

## 1. O que confere no V3

| Afirmação | Conferência |
|---|---|
| Só o verificador para por mão única | **Confere entre os tipos mecânicos admitidos.** `red`, `mutantes` e `inteira` passam sem consultar o diff. `verificador` exige mão dupla. `triagem` ainda fica fora em qualquer mão. A cabeça do plano geral passa sem julgamento de tipo, então “construtor, opus, pouso, deploy, apply, export e `!` continuam parando” ainda tem um furo na cópia. [bin/acorda.py:85](/home/ronald/codex_ws/35ae89c4287f9d4d77ae372b850938aa341160bd/bin/acorda.py:85), `bin/acorda.py:93–105`, `bin/mao_unica.py:220–229`. |
| `rito.py` abre sem `--encadeia` | **Confere.** `abertura` prepara e imprime o comando, e o parser carece dessa opção. A decisão QUATRO manda a sessão chamar o wrapper direto. Se o `lanca.sh` próprio já chama o wrapper, mudar só `rito.py` deixa essa chamada sem o flag. O lugar obrigatório é o comando efetivamente executado pela sessão. Quais lançadores reais usam cada caminho fica [nao verificado]. [bin/rito.py:50](/home/ronald/codex_ws/35ae89c4287f9d4d77ae372b850938aa341160bd/bin/rito.py:50), `bin/rito.py:70–83,115–125`, `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:95–105,1185–1194`. |
| O plano vence em 180 s e há passos de 270 a 704 s | **Confere com uma ressalva de medida.** O limite é estrito, `< 180 s` desde a publicação da versão do plano, inclusive para elos tardios. A própria ACORDA consulta esse predicado. O RELATO registra selos de **270 s** e **348 s**, e **704 s** como maior medição usada no despacho seguinte. Isso prova durações acima do teto. A execução desses três tempos em uma cadeia real armada e a causa de cada falta de `LANCADO` ficam [nao verificado]. `bin/rc_sem_colher.py:157,399–404`, `bin/acorda.py:232–245`, `app/docs/RELATO.md:5797,5809`. |
| Os dois acréscimos estavam mapeados e fora das fatias | **Confere.** O mapa já identifica a abertura sem flag, a devolução do verificador em mão única e a triagem pela sessão. A seção 6 original não manda corrigir a entrada nem automatizar esses dois passos em mão única. `x_contrato_3b.md:9,12,55–58`, `x_aval.txt:1`, `app/docs/BACKLOG.md:2616`. |

## 2. Contrato, ordem e corte do envelope

O contrato vale naquilo que o V3 incorpora. A frase que faz a construção esperar a **ACORDA-NA-PORTA-USO** foi superada expressamente. Nos passos das três primeiras fatias, a dependência de código é a porta `--encadeia`, que já existe na cópia, mais seus lançadores e recibos. A referência ao fluxo da ACORDA-NA-PORTA-USO fornece a ordem dos aceites. Nenhum passo descrito exige, por si, o merge daquela obra. A disponibilidade da rota real no host fica [nao verificado]. `x_aval.txt:1`, `x_contrato_3b.md:3,26,38,55–57`, `bin/codex_pergunta.sh:95–105,117,1185–1194`, `app/docs/BACKLOG.md:2539`.

A sequência **1 → 2 → 3** é executável com a fatia 1 ampliada e os portões da sessão preservados desde o início. Há uma correção de escopo no contrato: a linha que permite à ACORDA abrir uma tentativa de correção só cabe para um passo mecânico já autorizado. Se a tentativa abre **construtor**, a ACORDA devolve à sessão, mesmo com autorização prévia para a cura. O aceite de RED novo, o julgamento de achado e o LAÇO também continuam com a sessão. `x_aval.txt:1`, `x_contrato_3b.md:31–32,38,55–57`, `CLAUDE.md:212–218`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `.claude/skills/cura-e-selos/SKILL.md:42–53`.

**Fatia 4 tem choque de autorização.** O V3 põe as quatro fatias em ordem e manda a quarta pelo rito pétreo. O `ANEXO-CORTADO-ESPERA-1412-0015` é um aval próprio de **14/12** e deixa aquele corte só registrado, sem construtor e sem data. A substituição expressa do V3 alcança os avais ESMERIL-3B de **16/12**. Pela regra de escopo literal, as três primeiras concluídas estabelecem a vez no contrato, mas deixam em aberto se caiu a espera específica do corte. Eu manteria a fatia 4 sem despacho até essa ordem ser resolvida. O congelamento da troca em sete etapas é outro ponto e é compatível com uma futura cura localizada do `head -c 300000`. `x_aval.txt:1`, `x_aval_2012_corrigido.txt:6`, `x_contrato_3b.md:58,62–64`, [app/docs/PROMPTS.md:3915](/home/ronald/codex_ws/35ae89c4287f9d4d77ae372b850938aa341160bd/app/docs/PROMPTS.md:3915), `app/docs/BACKLOG.md:3332,3359`, `CLAUDE.md:31`, `app/docs/LEIS.md:62`, `bin/codex_pergunta.sh:873–884`.

## 3. O teto e as divergências de 19:53

Os 180 s limitam quanto tempo um zero fica tratado como “a ACORDA vai consumir” sem lançamento. Vencida a pendência, voltam a valer os critérios de escrita, marca e fim da obra. A decisão posterior fixou o relógio na **publicação do plano** para que um recibo antigo pudesse ser encaminhado por uma publicação nova e para que um recibo novo, sozinho, não reativasse um plano velho. Também mandou execução, colheita e espera lerem o mesmo juiz. O mapa antigo descreve uma cópia em que o executor podia lançar depois do teto. Nesta cópia, a ACORDA já chama `vai_consumir`. `app/docs/PROMPTS.md:3453,3600`, `app/docs/RELATO.md:275,847`, `bin/rc_sem_colher.py:76–86,386–410,487–500`, `bin/acorda.py:232–245`.

A mudança mínima mantém o relógio da publicação para admitir a **cabeça** e dá ao **elo tardio** 180 s desde um recibo elegível da execução já iniciada. Para isso, a trilha tem de provar o lançamento anterior da mesma obra, volta, SHA e geração, e o recibo tem de pertencer àquele lançamento. A trilha atual grava SHA e geração, mas o leitor descarta esses campos ao indexar os eventos. Plano velho sem início provado, plano substituído ou abandonado, recibo reaproveitado e obra pausada devolvem o passo. A pausa global já é lida pelos dois lados. Para `lei:` ou `PAREI !` da obra, a fonte existente é `_estacionadas`. A mesma decisão de elegibilidade serve ao cron, à colheita e ao vigia. Vaga, saúde e PID ainda determinam se houve lançamento efetivo. A espera recebe a devolução quando consulta o juiz, com o gatilho de `ctime` e o teto próprios dela. `x_contrato_3b.md:30,42,55`, `bin/rc_sem_colher.py:287–310,351–410,808`, `bin/acorda.py:218–245`, `bin/pausar.sh:74–85`, `bin/hook_stop_fila1.py:1732–1755`, `bin/disjuntor.py:3918–3932`, `app/docs/LEIS.md:59–65`.

1. **RED, mutantes e inteira já passam em mão única.** O V3 corrige a premissa anterior. `bin/acorda.py:85–90`, `x_aval.txt:1`.
2. **Triagem ainda falta como tipo.** A lei permite preparar a leitura do laudo e do `.id`. Conferir cada achado, decidir procedência e destino e gravar a triagem continuam com a sessão. `--triagem` é o escritor do veredito e do estado, portanto fica fora do lançador de leitura. Pré-verificador Codex em mão única cabe no rito. Opus final completo e `APROVA-DIFF` continuam exigidos onde a lei manda. `bin/codex_pergunta.sh:579–582,1171–1183`, `bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:38–57`, `CLAUDE.md:171–174,301–307`, `app/docs/LEIS.md:149`.
3. **A cabeça fora da guarda segue de pé.** A porta `--encadeia` exige RED na cabeça, mas o leitor geral aceita o caminho de um lançador sem verificar seu papel. A cura precisa cobrir também planos legados admitidos pela colheita. `bin/acorda.py:64–78,93–105`, `bin/codex_pergunta.sh:576–595`, `bin/colher_rc.py:104–125`.
4. **O rótulo sozinho ainda permite efeito proibido.** O executor passa o lançador ao Bash. A sonda padrão pode alterar papel ou privilégios no PostgreSQL de produção antes de o CLI entrar em leitura. A lei já decide a vedação. A fatia precisa vincular cada papel à execução admitida e excluir a sonda desse despacho automático. Uso concreto dessa rota pela ACORDA fica [nao verificado]. `bin/acorda.py:195–205`, `bin/codex_pergunta.sh:875–884,1088`, `bin/sonda_leitura.sh:93–97,137–164`, `CLAUDE.md:152–155,190–192`, `app/docs/LEIS.md:67`.

A **tf1 `568e1ba29`** entrega outra parte da família: uma leitura de pouso vigente no HEAD para `FIM DA OBRA` e `OBRA PARADA` nos ramos de pouso e prosa, com `Revert` reabrindo. O diff dado não cobre relógio, entrada `--encadeia`, verificador ou triagem. Na cópia lida, `encerradas` ainda consulta pousos e o ramo de trava por pouso em `paradas` ainda consulta o BACKLOG. Integração da tf1 ao hash fica [nao verificado]. `x_tf1.txt:3–15`, `app/docs/RELATO.md:423`, `bin/rc_sem_colher.py:431–455,630–645,899–903`.

## 4. Quem constrói

| Arquivo | Mão de construção |
|---|---|
| `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` | **Codex.** Fora da JUIZ-FECHADA. `bin/codex_pergunta.sh:297–303`, `CLAUDE.md:278–284`. |
| `bin/tests/test_rito.sh` e `bin/tests/test_colher_rc.sh`, se usados | **Codex** enquanto base e candidata ficarem fora do predicado da lista. O selo de `rito` já testa a separação entre preparar e executar. `bin/tests/test_rito.sh:124–159`, `bin/tests/test_colher_rc.sh:254–282,352–373`, `bin/codex_pergunta.sh:297–303,347–357`. |
| `bin/tests/test_acorda.sh` nas fatias 1 e 3, `bin/tests/test_rc_sem_colher.sh` na 2, e `bin/codex_pergunta.sh` com `bin/tests/test_codex_sonda.sh` na 4 | **Pétrea.** Os selos nomeiam itens fechados na base. Em obra nova, a cláusula entrega esses arquivos ao Codex após o pouso que efetiva a mudança da guarda. A guarda desta cópia ainda recusa. Para o selo da fatia 1, cabe à sessão escolher a via pétrea autorizada, com Opus enquanto a guarda recusa, conforme a saída expressa do V3. Todo diff pétreo exige Opus final completo e `APROVA-DIFF`. `bin/tests/test_acorda.sh:60–69`, `bin/tests/test_rc_sem_colher.sh:3–14,82–90`, `bin/tests/test_codex_sonda.sh:2–14`, `bin/codex_pergunta.sh:297–303,347–357`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `app/docs/LEIS.md:528–529`, `x_aval.txt:1`. |

**O flag em si dispensa mudança no wrapper.** Para `triagem` ser um elo autônomo da **mesma cadeia publicada por `--encadeia`**, a porta atual exige uma alteração pontual na lista de tipos, pelo rito pétreo. Com o wrapper atual, cabe preparar a leitura dentro do despacho admitido do verificador, ou publicar um passo separado pela colheita existente. Essas opções entregam formatos operacionais diferentes. Para o brief abaixo, adotei a interpretação de **elo autônomo no plano original**. `bin/codex_pergunta.sh:117,576–595`, `bin/colher_rc.py:104–125,146–168`, `x_aval.txt:1`.

## 5. Brief condicional da fatia 1 ampliada

**CENSO FECHADO** para o despacho, o relógio e seus recibos na cópia. Os comandos reais gerados no host e a instalação dos consumidores externos ficam [nao verificado]. `bin/codex_pergunta.sh:95–105`, `app/config/crons.py:345–347`, `bin/rito.py:86–91`.

leitores:

- `bin/acorda.py:93–105,215–245` — seleção, trava, admissão e GO.
- `bin/rc_sem_colher.py:287–410,547–558,576–593,630–653` — trilha, plano, `colheu`, `sem_proxima` e parada por caminho. `sem_colher` herda a seleção em `bin/rc_sem_colher.py:273–277,487–500`.
- `bin/colher_rc.py:104–125` — candidato, plano instalado e substituição. `bin/disjuntor.py:3918–3932` e `bin/rito.py:86–101` — espera e consulta. `vercodex` é chamado pelo rito em `bin/rito.py:87`. Sua implementação no host fica [nao verificado].
- `bin/tests/test_acorda.sh:724–813`, `bin/tests/test_colher_rc.sh:254–282,352–373`, `bin/tests/test_rc_sem_colher.sh:1042–1079`, `bin/tests/test_rito.sh:124–159` — leitores de prova.

escritores:

- `bin/codex_pergunta.sh:587–615,1185–1194` — plano da porta. `bin/colher_rc.py:66–81,137–168` — plano e marca V6 da colheita, sob a mesma trava.
- `bin/codex_pergunta.sh:95–105` — atribui o `r.rc` ao lançador da sessão. O produtor concreto de cada `r.rc` real fica [nao verificado].
- `bin/acorda.py:109–113,242–245` — trilha de disparo. `bin/pausar.sh:34–40,74–85` — pausa e geração. `bin/codex_pergunta.sh:1171–1183` — laudo e `.id`. `bin/disjuntor.py:1580–1628` — veredito de triagem da sessão.

**ARQUIVOS** — `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` se a sessão usa o preparador, o `lanca.sh` efetivamente despachado e seus lançadores mecânicos sob a obra, a alteração pontual de `bin/codex_pergunta.sh` para o elo `triagem`, e os selos existentes `bin/tests/test_acorda.sh`, `bin/tests/test_codex_pergunta.sh` e, para o preparador, `bin/tests/test_rito.sh`. Diff sem `app/`, sem juiz ou instrumento novo. `colher_rc` e `ESPERA_UNICA` exercitados como consumidores existentes. `x_aval.txt:1`, `bin/rito.py:70–83`, `bin/codex_pergunta.sh:576–582`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_pergunta.sh:1169`, `bin/tests/test_rito.sh:129`.

**DECISÕES, RED e mutantes**

| # | Decisão | RED e um mutante |
|---|---|---|
| 1 | A sessão passa `--encadeia` na chamada real, inclusive no lançador direto. O wrapper continua publicando. | **RED** O lançador direto arma com o SHA da volta e o `r.rc` certo. **Mutante** Retirar o flag só da chamada direta. `app/docs/PROMPTS.md:3659`, `bin/codex_pergunta.sh:587–615,1185–1194`. |
| 2 | Cabeça na janela da publicação. Elo em voo na janela do recibo elegível, pelo mesmo predicado nos dois leitores. | **RED** Recorte lançado em tempo termina aos 270 s e o próximo abre uma vez. Pendência aos 179 s ainda vale e aos 180 s devolve. **Mutante** Usar o mtime original do plano para todo elo. `bin/acorda.py:232–245`, `bin/rc_sem_colher.py:399–410`. |
| 3 | Exigir continuidade comprovada e respeitar pausa, geração e plano atual. | **RED** Plano abandonado com zero novo, recibo antigo ou de outro SHA, e obra pausada ficam sem GO e sem pendência automática. **Mutante** Aceitar o zero recente como prova suficiente de continuidade. `bin/rc_sem_colher.py:287–310,351–369`, `bin/acorda.py:218–245`, `bin/hook_stop_fila1.py:1732`. |
| 4 | Reservar e deduplicar por gatilho, lançador e identidade da volta sob a trava existente. Reserva inconclusiva não autoriza repetição. | **RED** Duas passagens concorrentes produzem um GO e um `LANCADO`. Retry com o par errado ou só reserva não prova consumo. **Mutante** Deduplicar sem o gatilho. `bin/acorda.py:218–245`, `bin/rc_sem_colher.py:386–397`. |
| 5 | Julgar papel e execução também na cabeça. | **RED** Casos separados para **construtor**, **opus**, **pouso**, **deploy**, **apply**, **export** e **`!`**, na cabeça e como próximo elo, em ambas as mãos. Em todos, zero GO. Acrescentar o caso de rótulo permitido com execução vedada. **Mutante** Restaurar a exceção da cabeça. `bin/acorda.py:64–78,93–105,195–205`, `bin/codex_pergunta.sh:579–582`. |
| 6 | Admitir o pré-verificador Codex em mão única pela rota de leitura admitida. Preservar aceite do RED e finais na sessão. | **RED** Com aceite da mesma volta, mão única lança o pré-verificador. Aceite ausente, rota com sonda e pedido de Opus final devolvem. **Mutante** Restaurar a exigência de mão dupla para o pré-verificador. `bin/acorda.py:85–90`, `bin/codex_pergunta.sh:875–884`, `.claude/skills/cura-e-selos/SKILL.md:38–57`. |
| 7 | Admitir triagem de leitura vinculada ao laudo da chamada. Julgamento e gravação seguem na sessão. | **RED** Laudo e `.id` correspondentes geram a leitura, sem alterar a trilha de triagem. Laudo trocado ou achado novo devolve sem promover a inteira. **Mutante** Promover pelo zero do verificador sem conferir a prova da chamada. `bin/codex_pergunta.sh:1171–1183`, `bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:42–53`. |

Para **`LANCADO > 0` em mão única**, além do código é preciso uma obra real admitida pela sessão, com a prioridade da PAR-PELO-TURNO respeitada, lançadores prontos, plano efetivamente armado, recibo elegível e os portões de execução disponíveis. O aceite é achar no vercode e na trilha o par real com hora, SHA e PID, ligar a obra ao veredito de mão única e registrar a prova no RELATO, sem disparo de pouso ou `!`. As 14 linhas `LANCADO` somadas no anexo são de 03–05/12 e não trazem a identidade ou a mão das obras. A base da seção 5 registra **276 turnos e 1,208 ponto de cota de COLHE-AUTO**, ou **72,8%** de 1,659, em 99 min. Ela mede todo o trabalho nas janelas atribuídas. O depois comparável e o `LANCADO` exigido pelo V3 ficam [nao verificado]. `x_aval.txt:1`, `x_disparos.txt:1–9`, `x_contrato_3b.md:47–51`, `app/docs/RELATO.md:5834`, `bin/acorda.py:232–245`.

A conferência foi só em leitura. Algumas janelas de código e de skills se sobrepuseram. Os selos, o hash da `main` e o estado do host ficam [nao verificado].

## 16/12 22:36 · sessao 44f0513ac7aa · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: corrigir o aval e reconferir a fatia 1 | onde: bin/colher_rc.py:163

## Conferência do aval

| Afirmação | Veredito |
|---|---|
| **Só o verificador para por mão única.** | Confere **entre os elos classificados**. `red`, `mutantes` e `inteira` passam sem consultar o diff. `verificador` exige mão dupla pelo juiz único, que trata diff ilegível como `NAO SEI = mão única`. `triagem` para em qualquer mão. A cabeça `- lanca` passa sem classificação de tipo. `bin/acorda.py:85–105`, `bin/mao_unica.py:220–229` |
| **`rito.py` e `colher_rc.py` não armam cadeia.** | Confere para `rito.py abertura`: ele imprime o comando, sem `--encadeia`. **Diverge para `colher_rc.py`**: ele valida e publica um `PROXIMO.md` candidato que pode conter cadeia, sob `lanca.lock`, antes da marca V6. A sessão também tem rota documentada por `lanca.sh` próprio que chama o wrapper direto. Mexer só no rito deixa essa rota de fora. Quais lançadores foram usados em 16/12: [nao verificado]. `bin/rito.py:70–83`, `bin/colher_rc.py:104–113`, `bin/colher_rc.py:146–168`, `app/docs/MODO-CHAT-CODEX.md:22–30`, `app/docs/PROMPTS.md:3659` |
| **A ACORDA exige menos de 180 s e há passos de 270 a 704 s.** | Confere o corte estrito: aos 180 s vence, pelo `mtime` da publicação **do plano inteiro**. O RELATO registra selos verdes de 270 s e 348 s e cita o maior de 704 s. Esses tempos demonstram que o teto pode vencer durante a execução. O vínculo de cada medição com uma cadeia armada que perdeu o elo seguinte em 16/12 fica [nao verificado]. `bin/rc_sem_colher.py:157`, `bin/rc_sem_colher.py:351–369`, `bin/rc_sem_colher.py:399–404`, `bin/acorda.py:233–245`, `app/docs/RELATO.md:5797`, `app/docs/RELATO.md:5806` |
| **Zero em 16/12, por essas duas causas e só por elas.** | O recorte lista **14 `LANCADO`, todos entre 03 e 05/12**, e traz zero linhas de 16/12. Cobertura integral do dia, zero real e atribuição exclusiva: [nao verificado]. As duas barreiras existem no código. Também podem impedir `LANCADO` a pausa, o recibo vermelho, a reserva, a falta de vaga e o portão de saúde. Ocorrência dessas condições no dia: [nao verificado]. `x_disparos.txt:1–9`, `bin/acorda.py:93–105`, `bin/acorda.py:147–189`, `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:355–368` |

O V3 substitui integralmente o aval das 20:12 e retira **daquele texto** a espera pelo pouso da ACORDA-NA-PORTA-USO. A opção `--encadeia` existe na cópia. Sua presença prova a disponibilidade da porta, e a ordem escrita ainda dá precedência à PAR-PELO-TURNO e preserva o contrato v2 da ACORDA-NA-PORTA-USO. Uma dependência concreta ou sobreposição de arquivos entre as candidatas precisa ser conferida antes do despacho. O pouso dessa obra após o último registro fornecido fica [nao verificado]. `x_aval.txt:1`, `bin/codex_pergunta.sh:95–106`, `app/docs/BACKLOG.md:2006`, `app/docs/PROMPTS.md:3883`, `.claude/skills/raias-e-pouso/SKILL.md:36–38`, `app/docs/RELATO.md:5920–5924`

## O que os 180 s protegem

A decisão da FATIA2 resolveu dois defeitos. Um rc antigo impedia publicar um plano novo, e um rc recém-chegado podia manter um plano velho como «a consumir» para a sessão enquanto o executor seguia outra regra. A publicação passou a dar a janela inicial de três passagens do cron. Sem `LANCADO` dentro da janela, o recibo volta à avaliação do vigia. O consumo já comprovado continua valendo pelo par exato e pela data do recibo. `app/docs/PROMPTS.md:3600`, `app/docs/RELATO.md:275`, `bin/rc_sem_colher.py:157`, `bin/rc_sem_colher.py:386–410`, `bin/rc_sem_colher.py:547–559`

Para o próximo elo, a menor mudança é **manter os 180 s para despachar e tirar a duração do trabalho anterior dessa conta**. A cabeça mantém o relógio da publicação. Cada elo posterior ganha sua janela quando chega o verde comprovado do predecessor lançado pela própria ACORDA, ligado à mesma obra, volta, versão do plano, SHA, par e geração. Um plano sem esse lastro vence pelo relógio original. Recibo antigo, refeito ou de outro par, plano substituído, pausa global ou obra estacionada devolvem o caso à sessão. Se o verde novo ficar 180 s sem despacho, a sessão volta a vê-lo. ACORDA, RC SEM COLHER e colheita consultam o mesmo veredito, com rechecagem sob a trava antes do GO. Hoje a trilha grava SHA e geração, mas seu leitor descarta esses campos. A prova precisa reaproveitar essa trilha e o escritor existente. `bin/rc_sem_colher.py:287–309`, `bin/rc_sem_colher.py:351–410`, `bin/colher_rc.py:104–124`, `bin/acorda.py:215–245`, `bin/pausar.sh:74–89`, `bin/hook_stop_fila1.py:1732–1750`

**TF1 `568e1ba29`: não.** O diff fornecido unifica a leitura de pouso vigente no HEAD para `FIM DA OBRA` e `OBRA PARADA` nos ramos (a)/(c), com os respectivos selos. É outra pergunta do mesmo juiz. O RELATO identifica o commit na cópia tf1. A presença do commit no histórico da main fica [nao verificado]; na cópia de leitura, os dois ramos de `paradas()` ainda consultam o BACKLOG. `x_tf1.txt:3–12`, `app/docs/RELATO.md:419–423`, `bin/rc_sem_colher.py:639–663`

## As quatro divergências das 19:53 e a lei

1. **RED, mutantes e inteira já passam.** A observação segue correta. O V3 já a incorporou, portanto esse ponto deixou de ser divergência do texto novo. Executar o passo mecânico cabe à ACORDA. Conferir o motivo do RED e a mordida do mutante continua no RED-CERTO da sessão. `x_aval.txt:1`, `bin/acorda.py:85–89`, `.claude/skills/codex-e-agentes/SKILL.md:21–28`
2. **Triagem continua ausente como tipo de elo.** Cabe leitura Codex que devolve achados e sugestão de classe, motivo e destino, inclusive como parte da pré-verificação. O Code confere, aceita e grava pela porta de triagem. `--triagem` escreve na trilha e atualiza o estado do B3. O pré-verificador Codex em mão única cabe no rito e antecede a inteira e o Opus final. O final continua obrigatório nesse caso. `bin/acorda.py:85–105`, `bin/codex_pergunta.sh:579–582`, `bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:35–57`, `CLAUDE.md:171–174`, `app/docs/PROMPTS.md:3420`
3. **A cabeça ainda escapa da classificação.** A porta F1 põe RED ali. O leitor geral e a colheita aceitam um plano cuja cabeça é só um caminho. A exigência de parada em qualquer obra precisa valer desde a cabeça, incluindo planos legados. `bin/acorda.py:64–73`, `bin/acorda.py:93–105`, `bin/codex_pergunta.sh:579–594`, `bin/colher_rc.py:104–113`, `CLAUDE.md:189–192`
4. **O rótulo ainda pode encobrir escrita.** A ACORDA entrega o lançador ao Bash. Um `verificador` com `--sonda` pode chegar ao envelope que executa `ALTER ROLE` e `GRANT` antes do sandbox de leitura. A lei já exige preservar a fronteira de produção e dinheiro. O selo precisa provar a rota executada, inclusive na cabeça. Execução desse caso em produção: [nao verificado]. `bin/acorda.py:195–200`, `bin/codex_pergunta.sh:877–884`, `bin/codex_pergunta.sh:1088`, `bin/sonda_leitura.sh:140–164`, `CLAUDE.md:152–154`, `app/docs/LEIS.md:149`

A frase «divergência volta ao chat» também precisa de correção. O Code confere e registra a solução já dada pela lei no RELATO. Sobe ao Ronald a lacuna real, com as candidatas lidas. Quando a guarda de aval se aplicar, o texto corrigido leva reconferência verde e recibo próprios. O recibo das 20:29 corresponde ao aval anterior. `x_aval.txt:1`, `CLAUDE.md:193–225`, `app/docs/LEIS.md:140`, `app/docs/RELATO.md:5841–5845`, `app/docs/RELATO.md:5859`

## Quem constrói e o limite do wrapper

| Arquivo | Mão |
|---|---|
| `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` e eventual ajuste em `bin/colher_rc.py` | **Codex construtor**, em cópia. São `bin/` comum. O Code confere. `CLAUDE.md:274–283`, `bin/codex_pergunta.sh:297–302` |
| `bin/tests/test_rito.sh`, `bin/tests/test_colher_rc.sh` | **Codex** pelo conteúdo atual. Se o diff passar a nomear item da fechada, cai na pétrea. O selo do rito já protege a chamada direta pela sessão. `bin/tests/test_rito.sh:124–159`, `bin/tests/test_colher_rc.sh:273–282`, `bin/codex_pergunta.sh:294–302` |
| `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_codex_pergunta.sh` | **Pétrea**. O selo da ACORDA já exige que o verificador em mão única pare, então precisa mudar nesta fatia. Em obra pétrea nova pós-0950, a cláusula entrega esses selos ao Codex **após** a habilitação da guarda. A cópia ainda os recusa. Obra pétrea anterior segue com Opus construtor. Em ambos os casos, Opus final completo e `APROVA-DIFF` da árvore do pouso. `bin/tests/test_acorda.sh:60–69`, `bin/tests/test_acorda.sh:750–794`, `bin/tests/test_rc_sem_colher.sh:3–14`, `bin/tests/test_codex_pergunta.sh:16`, `bin/codex_pergunta.sh:347–366`, `CLAUDE.md:293–307`, `app/docs/CORTES.md:681–682`, `app/docs/BACKLOG.md:3348` |
| `app/config/crons.py` | **Opus** se houver mudança. A fatia usa o cron já declarado. `CLAUDE.md:279–283`, `app/config/crons.py:345–347` |

A fatia cabe com o wrapper atual **se «triagem» for leitura no passo `verificador` e a sessão passar a cadeia nas aberturas Codex**. Um token `triagem=` próprio na entrada `--encadeia` exige mudar o wrapper. Obrigar também chamadas diretas que omitam a opção exige uma regra na porta comum ou adesão comprovada de todos os chamadores. A abertura Opus segue o rito próprio da sessão. O corte de 300.000 bytes fica registrado, sem construtor e sem data. `bin/codex_pergunta.sh:117–121`, `bin/codex_pergunta.sh:570–594`, `bin/codex_pergunta.sh:884`, `CLAUDE.md:241–249`, `app/docs/PROMPTS.md:3915`

## Brief mínimo da fatia 1, condicionado à reconferência

### CENSO FECHADO

leitores:

- `bin/acorda.py:93` · seleção de cabeça e elos; `bin/acorda.py:233` · despacho
- `bin/rc_sem_colher.py:271` · recibos; `bin/rc_sem_colher.py:557` · plano colhido; `bin/rc_sem_colher.py:587` · `SEM PROXIMA`; `bin/rc_sem_colher.py:650` · `OBRA PARADA`
- `bin/colher_rc.py:109` · candidato; `bin/colher_rc.py:120` · versão instalada; `bin/codex_pergunta.sh:607` · plano existente
- `bin/disjuntor.py:3929` · espera; `bin/rito.py:86` · estado; `bin/rito.py:94` · espera; `bin/suite.sh:420` · SHA, pausa e geração
- `bin/tests/test_rito.sh:129`, `bin/tests/test_colher_rc.sh:273`, `bin/tests/test_acorda.sh:723`, `bin/tests/test_rc_sem_colher.sh:1079`, `bin/tests/test_codex_pergunta.sh:16` · selos

escritores:

- `bin/codex_pergunta.sh:599` · `PROXIMO.md` F1; `bin/colher_rc.py:163` · `PROXIMO.md` pela colheita
- `bin/colher_rc.py:168` · marca V6; `app/docs/MODO-CHAT-CODEX.md:24` · lançador da sessão; `app/docs/MODO-CHAT-CODEX.md:28` · recibo da etapa
- `bin/acorda.py:109` · `disparos.tsv`; `bin/pausar.sh:74` · pausa e geração; `bin/disjuntor.py:1624` · aceite registrado pela sessão

decisoes:

1. **Armação na abertura Codex.** A sessão entrega `--encadeia` com lançadores preparados também na rota direta. `rito.py` só prepara o comando, quando usado. `NAO armou` devolve à sessão mesmo se o wrapper sair com zero. `bin/rito.py:70–83`, `app/docs/MODO-CHAT-CODEX.md:24–30`, `bin/codex_pergunta.sh:1185–1194`
2. **Janela por elo comprovado.** Preservar a janela de publicação da cabeça. Para elos posteriores, usar o verde fresco do predecessor comprovado na mesma versão do plano. Ambos os leitores aplicam a mesma regra. `bin/rc_sem_colher.py:351–410`, `bin/acorda.py:233–245`
3. **Plano abandonado, pausa e repetição.** Recusar identidade vencida, rc velho ou alheio, geração anterior e paralisação vigente. Preservar reserva e consumo pelo par. Sob a trava, passagem repetida ou concorrente produz um único `LANCADO`. `bin/rc_sem_colher.py:287–309`, `bin/rc_sem_colher.py:386–397`, `bin/acorda.py:215–245`, `bin/pausar.sh:74–89`, `bin/hook_stop_fila1.py:1732–1750`
4. **Só executar rotas mecânicas autorizadas.** Conferir a rota efetiva desde a cabeça e aceitar a pré-verificação e a recomendação de triagem em mão única. Preservar RED-CERTO e a conferência do laudo na sessão. Parar em construtor, Opus, pouso, deploy, apply, export e `!`, inclusive se o lançador vier com rótulo permitido. `bin/acorda.py:85–105`, `bin/acorda.py:195–200`, `.claude/skills/codex-e-agentes/SKILL.md:21–28`, `.claude/skills/cura-e-selos/SKILL.md:38–57`

### ARQUIVOS

`bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/rito.py` e os selos `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_rito.sh`. A colheita e o wrapper entram como controles de integração pelas portas atuais. A adoção do argumento no `lanca.sh` da sessão é parte da entrega operacional. Escopo em `bin/`, com os escritores e o cron existentes. `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:399–410`, `bin/rito.py:70–83`, `bin/colher_rc.py:104–124`, `bin/tests/test_acorda.sh:750–794`, `bin/tests/test_rc_sem_colher.sh:1440–1444`, `app/config/crons.py:345–347`, `x_aval.txt:1`

### RED e mutantes

| Decisão | RED | Um mutante |
|---|---|---|
| 1 | Abrir pelo rito e pelo `lanca.sh` direto. Em ambas as rotas, provar plano armado após entrega limpa e devolução se `NAO armou` vier com rc 0. | Omitir `--encadeia` na rota direta. `bin/rito.py:70–83`, `app/docs/MODO-CHAT-CODEX.md:24–30`, `bin/codex_pergunta.sh:1185–1194` |
| 2 | Predecessor leva 270 s e, em outro caso, 704 s. Ao sair verde, o vigia vê pendência e a ACORDA lança o próximo dentro da janela. Aos 180 s **desde o verde**, sem despacho, os dois devolvem. | Usar o `mtime` original do plano para todos os elos. `bin/rc_sem_colher.py:399–410`, `bin/acorda.py:233–245` |
| 3 | Plano abandonado com rc velho ou recém-refeito, par/SHA errado e obra pausada ficam em zero. No controle ativo, duas passagens concorrentes produzem um único `LANCADO`. | Renovar a janela por qualquer `r.rc` verde com `mtime` novo. `bin/rc_sem_colher.py:287–309`, `bin/rc_sem_colher.py:386–410`, `bin/acorda.py:215–245`, `bin/pausar.sh:74–89` |
| 4 | Sete casos separados, **construtor, Opus, pouso, deploy, apply, export e `!`**, cada um na cabeça e depois de rc verde. Zero `LANCADO` para o proibido, inclusive disfarçado, e devolução à sessão. Controles: pré-verificador em mão única lança, `--sonda` para e leitura de triagem deixa a trilha do B3 intacta. | Validar só os elos posteriores, pulando a cabeça. `bin/acorda.py:93–105`, `bin/acorda.py:195–200`, `bin/disjuntor.py:1603–1628`, `bin/tests/test_acorda.sh:750–794` |

**Para `LANCADO > 0` real**, falta uma volta elegível de mão única, com a sessão usando a rota armada, lançadores preparados, SHA e recibo verde da mesma volta, cron efetivamente rodando, vaga e pista disponíveis. O aceite é observar no vercode o `LANCADO` dessa obra, identificar a linha e a hora na trilha, conferir a devolução antes de qualquer passo proibido e registrar no RELATO. A medida antes/depois do veraval fica em janela comparável de `COLHE-AUTO`: o antes registrado é 276 turnos e 1,208 ponto percentual de cota, abrangendo todo o trabalho das janelas. Execução dos REDs, uso no host, primeiro efeito e medida depois: [nao verificado]. `bin/codex_pergunta.sh:1054–1066`, `bin/acorda.py:233–245`, `app/config/crons.py:345–347`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `app/docs/RELATO.md:5834`, `app/docs/RELATO.md:5844–5845`, `x_aval.txt:1`

## 16/12 22:33 · sessao e2acaaf5f3b6 · ORFAOS-DOS-CENSOS-DE-HOST · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: bin/tests/test_esmeril_chamado_censo.sh:222

| Família | Zero chamador, antes → depois | SEM DONO, antes → depois | Base SEM DONO | Censo / selo |
|---|---:|---:|---:|---|
| Célula | 8 → 8 | 2 → 2 | 0 | `rc=0` / `rc=1` esperado (`bin/esmeril_celula_censo_de_hoje.txt:5`, `bin/tests/test_esmeril_celula_censo.sh:39`) |
| Turno | 6 → 6 | 2 → 2 | 0 | `rc=0` / `rc=1` esperado (`bin/esmeril_turno_censo_de_hoje.txt:5`, `bin/tests/test_esmeril_turno_censo.sh:48`) |
| Chamado | 6 → 6 | 0 → 0 | 0 | `rc=0` / `rc=0` (`bin/esmeril_chamado_censo_de_hoje.txt:32`, `bin/tests/test_esmeril_chamado_censo.sh:46`) |

Os únicos vermelhos dos selos de célula e turno foram `_dia_encerrado_puro` e `contador_pk_multipla_reivindicacao`, os dois da fatia 3. Ambos os cabeçalhos registram a contagem por nome e incluem homônimo e apelido sem uso. (`app/ponto/turnos.py:2078`, `app/ponto/turnos.py:1882`, `bin/tests/test_esmeril_celula_censo.sh:6`, `bin/tests/test_esmeril_turno_censo.sh:6`)

Regravei a base do turno pela saída medida, com o SEM DONO em 0 conforme o brief. O turno deu **12** literais de teto, **0 de 15** juízes sem chamador externo e **6** menções fora de produção ao contador do cutover. A base do chamado bate integralmente com a saída, com **0** escritas vermelhas, **12** nas portas e **2** exceções. (`bin/esmeril_turno_censo_de_hoje.txt:6`, `bin/esmeril_turno_censo_de_hoje.txt:42`, `bin/esmeril_turno_censo_de_hoje.txt:46`, `bin/esmeril_turno_censo_de_hoje.txt:49`, `bin/esmeril_chamado_censo_de_hoje.txt:2`)

A busca confirmou a remoção de `superar` e `fechar_por_competencia_trancada`, registrada nas duas lápides. A cascata de desligamento já usa `.fechar()`, então retirei sua exceção. As duas atribuições temporárias de `_vivas_entre` continuam medidas no corpo atual. (`app/chamados/models.py:861`, `app/chamados/models.py:3624`, `app/colaboradores/services/desligamento.py:205`, `app/chamados/models.py:383`, `app/chamados/models.py:398`)

### RED observado

- A redefinição de `pausas_de_celulas` passava com `rc=0` na base. Com a correção, os dois censos rejeitam a redefinição pelo nome com `rc=1`. O mutante 1 fez as duas asserções falharem. (`bin/tests/test_esmeril_celula_censo.sh:144`, `bin/tests/test_esmeril_turno_censo.sh:185`)
- No chamado, dono removido, chamado ou duplicado passava com `rc=0`. Os três agora dão `rc=1` com o nome. Os homônimos internos `superar` e `com_dia_sem_celula` deram **1 → 1** na base e **1 → 3** com a correção. O mutante 2 reproduziu os quatro falsos verdes. (`bin/tests/test_esmeril_chamado_censo.sh:222`, `bin/tests/test_esmeril_chamado_censo.sh:226`, `bin/tests/test_esmeril_chamado_censo.sh:230`, `bin/tests/test_esmeril_chamado_censo.sh:252`)
- O apelido de `save`, o `getattr` e o `update(**kwargs)` mantinham **2** exceções na base. Agora cada plantio revoga as duas e leva as escritas vermelhas de **2 → 4** no cenário do selo. O `update` explícito leva a **5**. O mutante 4 fez falhar as cinco asserções de `_vivas_entre`. (`bin/tests/test_esmeril_chamado_censo.sh:183`, `bin/tests/test_esmeril_chamado_censo.sh:201`, `bin/tests/test_esmeril_chamado_censo.sh:205`)
- A exceção sem escrita medida passava com `rc=0` na base e agora dá `rc=1` com o nome. O mutante adicional `sem_escrita = set()` reproduziu o falso verde. (`bin/esmeril_chamado_censo.py:290`, `bin/tests/test_esmeril_chamado_censo.sh:256`)

### Diffs dos mutantes

**Decisão 1.** Retira a rejeição de dono duplicado em célula e turno. (`bin/esmeril_celula_censo.py:181`, `bin/esmeril_turno_censo.py:281`)

```diff
--- a/bin/esmeril_celula_censo.py
+++ b/bin/esmeril_celula_censo.py
@@ -180,5 +180,3 @@
     for chave in sorted(INTOCAVEIS):
-        if definicoes[chave] > 1:
-            erro = 'tem mais de uma definicao'
-        elif chave not in presentes:
+        if chave not in presentes:
             erro = 'sumiu dos candidatos'
--- a/bin/esmeril_turno_censo.py
+++ b/bin/esmeril_turno_censo.py
@@ -280,5 +280,3 @@
     for chave in sorted(INTOCAVEIS):
-        if definicoes[chave] > 1:
-            erro = 'tem mais de uma definicao'
-        elif chave not in presentes:
+        if chave not in presentes:
             erro = 'sumiu dos candidatos'
```

**Decisão 2.** Desliga a validação dos donos de chamado e restaura o casamento por nome curto, com o dono legado de `superar`. (`bin/esmeril_chamado_censo.py:222`, `bin/esmeril_chamado_censo.py:248`)

```diff
--- a/bin/esmeril_chamado_censo.py
+++ b/bin/esmeril_chamado_censo.py
@@
-    presentes = {(arq, qualificado): nome for nome, sitios in cand.items()
-                 for arq, _, qualificado in sitios}
     donos_invalidos = False
-    for chave in sorted(_SEM_CHAMADOR_DECLARADO):
-        if definicoes[chave] > 1:
-            erro = 'tem mais de uma definicao'
-        elif chave not in presentes:
-            erro = 'sumiu dos candidatos'
-        elif usos[presentes[chave]]:
-            erro = 'ganhou chamador de producao'
-        else:
-            continue
-        print('VERMELHO -- dono declarado %s::%s %s' % (*chave, erro), file=sys.stderr)
-        donos_invalidos = True
+    donos_por_nome = {nome.rsplit('.', 1)[-1]: motivo
+                      for (_, nome), motivo in _SEM_CHAMADOR_DECLARADO.items()}
+    donos_por_nome['superar'] = 'dono legado'
     sem = {n: cand[n] for n in sorted(cand) if not usos[n]}
-    sem_dono = sum((arq, qualificado) not in _SEM_CHAMADOR_DECLARADO
-                   for sitios in sem.values() for arq, _, qualificado in sitios)
+    sem_dono = sum(nome not in donos_por_nome
+                   for nome, sitios in sem.items() for _ in sitios)
@@
-            dono = _SEM_CHAMADOR_DECLARADO.get((arq, qualificado))
+            dono = donos_por_nome.get(nome)
```

**Decisão 4.** Retira a guarda de menções a `save` e aos verbos do ORM. (`bin/esmeril_chamado_censo.py:108`)

```diff
--- a/bin/esmeril_chamado_censo.py
+++ b/bin/esmeril_chamado_censo.py
@@ -107,8 +107,2 @@
     metodo, = metodos
-    for no in ast.walk(metodo):
-        for _, valor in ast.iter_fields(no):
-            nomes = valor if isinstance(valor, list) else (valor,)
-            if any(isinstance(nome, str) and nome.rsplit('.', 1)[-1] in _NOMES_DE_ESCRITA
-                   for nome in nomes):
-                return set()
 
```

Certificação pelo Code e pelo opus [nao verificado].

## 16/12 22:31 · sessao c52187ffe458 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: reduzir escopo ao diagnostico lavrado | onde: app/folha/causas.py:131

### 1. Os três bloqueios

O caminho comum é aprovação pelo DP ou batida pelo app → cartório → ata → grade do fechamento → `causa_espelho`. A ausência pode entrar pela PWA ou API. A batida e a ausência acionam o cartório pelos sinais. `app/ponto/views.py:2766` · `app/api/views.py:1777` · `app/api/views.py:660` · `app/ponto/services/ausencia.py:1069` · `app/ponto/signals.py:158` · `app/ponto/signals.py:170` · `app/folha/export.py:329` · `app/ponto/services/fechamento.py:1326`

| Achado | Julgamento pela 7b | Porta e contagem |
|---|---|---|
| **1. Furo lavrado vira `sem_furo`** | **BLOQUEIA** se uma parcial prevista com `batida_sem_par` lavrada sair com **F=0**. A base já ignorava a parcial e só via `missing` nos dias de trabalho. O falso `sem_furo` com **P=1/F=0** nasce no ramo desta obra. `x_4_diff_obra.txt:45` · `app/folha/causas.py:23` · `app/folha/causas.py:131` · `app/folha/causas.py:168` | Turno encerrado com ponta fora da cobertura → supra-juiz → cartório. O Raio-X lê a ponta. A sonda ficou fora desse universo de previstos. Casos em produção **[nao verificado]**. `app/ponto/supra_juiz.py:343` · `app/ponto/services/cartorio.py:1734` · `app/relatorios/furos.py:231` · `x_8_sonda_c13.txt:3` |
| **2. CADASTRO some na folga trabalhada** | **BLOQUEIA** se a ata trouxer `sem_periodo` nessa janela mista e o mensal gravar **C=0**. O contador nasceu na obra. O contrato dá a C o universo de parciais sem período, e o código o restringe às elegíveis de P. Devido **P=1/F=1/O=1/C=1**. `x_5_brief_c8.md:23` · `app/folha/causas.py:126` · `app/folha/causas.py:128` | DP aprova sem horas → grade carimba → supra-juiz acusa `PARCIAL_SEM_PERIODO` com fato no dia encerrado. A sonda achou **1** candidata comum com batida entre **4** e **0/4** com carimbo de parcial na grade lida. Janelas exatas **[nao verificado]**. `app/ponto/services/ausencia.py:1069` · `app/escala/utils.py:1351` · `app/ponto/supra_juiz.py:433` · `x_8_sonda_c13.txt:3` |
| **3. Some o aviso com a terceira data órfã** | **BLOQUEIA** quando a terceira data leva a `indeterminado` com **P=1/F=0/O=3** e some o fato **0 previsto/210 realizados**. O aviso é da c13 e a guarda `furos_sem_sinais` o impede justamente com F=0. A base, nessa janela só de parciais e sobras, chegava a `sem_previsao_escala`. `x_1_laudo_c13.md:7` · `app/folha/causas.py:61` · `app/folha/causas.py:70` · `app/folha/causas.py:166` · `app/folha/causas.py:184` | Batidas sobram na linha da folga, o juiz apura o realizado e a aprovação mantém a parcial na ata. A variante com intervalo tem **0** flags e **0** lâmpadas `I` na sonda. A janela com três datas órfãs e a execução integrada pela porta **[nao verificado]**. `app/escala/utils.py:1944` · `app/escala/utils.py:1969` · `app/escala/utils.py:2202` · `app/ponto/services/cartorio.py:773` · `x_8_sonda_c13.txt:3` |

### 2. O que muda para quem lê

A lista e o lote podem trocar a indicação de ação por **“a apurar”**, com os fatos no tooltip. No Retrato, quem já foi retido por `furo_espelho` pode passar de **Falta**, **Não bate** ou **Escala** para **Sem causa**. Pelo código, minutos, valores, retenção e TXT usam a grade, os campos próprios do mensal, o juiz de retenção e os eventos da competência. O JSON de diagnóstico entra no **hash** do gravado. Efeito em produção **[nao verificado]**. `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:266` · `app/folha/retrato_folha.py:416` · `app/ponto/services/fechamento.py:1308` · `app/folha/export.py:838` · `app/folha/export.py:1093` · `app/ponto/portas/regen_exportada.py:56`

### 3. A fonte de cada contador

A fonte comum é a **ata projetada pelo leitor**. Em `causas.py`, P já consulta o juiz e a previsão, O já lê as sobras, F usa uma leitura incompleta e C herda o recorte indevido de P. A cópia de julgamento está principalmente em `furos_sem_sinais` e nas causas inferidas a partir dele. `CLAUDE.md:14` · `app/escala/services/leitor_celula.py:549` · `app/folha/causas.py:49` · `app/folha/causas.py:126`

| Contador | Autoridade existente |
|---|---|
| **P** | Grade S133 e previsão lavrada. `ausencia_parcial_cobra_o_resto` identifica a parcial e `dia_sem_trabalho` lê a célula. Com `trabalha=False`, a previsão positiva lavrada distingue o intermitente da folga trabalhada. `app/docs/LEIS.md:75` · `app/chamados/juizes.py:494` · `app/chamados/juizes.py:520` · `app/escala/utils.py:2224` |
| **F** | `lastro.marcos_apagados`, pela mesma leitura `faltas_na_ata` do Raio-X, inclui a ponta sem par. Ata agregada pode provar o subtotal nominal por `n_missing`. Conte datas de P fora de CADASTRO. `app/ponto/services/lastro.py:120` · `app/relatorios/furos.py:46` · `app/escala/services/leitor_celula.py:226` · `x_5_brief_c8.md:23` |
| **O** | `sobras_da_ata`, projetado em `orfas`. Uma data com duas sobras soma **1**. `app/escala/services/leitor_celula.py:249` · `app/escala/services/leitor_celula.py:551` · `x_5_brief_c8.md:23` |
| **C** | `periodo_da_parcial_no_dia` responde `sem_periodo`, via grade e cartório. O supra-juiz confirma CADASTRO quando há fato; C lê o carimbo inclusive fora de P. `app/ponto/turnos.py:2732` · `app/escala/utils.py:1351` · `app/ponto/services/cartorio.py:805` · `app/ponto/supra_juiz.py:433` · `x_5_brief_c8.md:23` |

### 4. Decisão

**DECIDIDO PELA LEI L-002, L-024, L-061 e PRINCÍPIO 7b — reduzir escopo | contestável.** O contrato de contagens e o objetivo dos **23 dias omitidos, em 11 a 22 colaboradores**, cabem no diagnóstico factual. A redução altera expressamente o aceite literal da c8 nas linhas **(iii)** e **(viii)**: saem `furos_sem_sinais` e as promoções mensais a `adesao_zero` e `falta_real` por esse conjunto. Ficam o legado fora da janela elegível, P/F/O/C e seus subtotais, régua e fase lavrada, as saídas verificáveis e `indeterminado` com o fato quando faltar resposta. A ENTRADA-DE-OBRA sustenta corrigir o leitor já aberto. O CADASTRO tem lista no DP. A decisão dispensa número adicional de produção. **A c13 fica bloqueada. Vale fechar a obra após o RED da fatia reduzida**, aproveitando a previsão já corrigida e o legado preservado. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:75` · `app/docs/LEIS.md:97` · `app/docs/LEIS.md:122` · `CLAUDE.md:163` · `CLAUDE.md:175` · `CLAUDE.md:233` · `x_7_linha_backlog.md:1` · `x_5_brief_c8.md:21` · `x_5_brief_c8.md:24` · `app/ponto/services/cartorio.py:434` · `app/folha/tests/test_causas.py:812`

### 5. Brief da volta

**CENSO FECHADO**

```text
leitores:
- app/escala/services/leitor_celula.py:549
- app/ponto/services/lastro.py:120
- app/relatorios/furos.py:46
- app/folha/export.py:329
- app/folha/causas.py:39
- app/ponto/services/fechamento_lista.py:126
- app/templates/ponto/fechamento.html:268
- app/templates/ponto/_fech_linha.html:31
- app/templates/ponto/_fech_lote.html:8
- app/folha/retrato_folha.py:1173
- app/ponto/portas/regen_exportada.py:56
escritores:
- app/ponto/registro_batida.py:223
- app/ponto/services/ausencia.py:1102
- app/escala/utils.py:1351
- app/escala/utils.py:2224
- app/ponto/services/cartorio.py:2183
- app/escala/regua_defesa.py:764
- app/ponto/services/fechamento.py:1413
```

**ARQUIVOS** `app/folha/causas.py:39` e `app/folha/tests/test_causas.py:812`. O RED passa por aprovação, lavra e leitor, com resultado escrito à mão. `x_5_brief_c8.md:31` · `app/folha/tests/test_causas.py:509`

**DECISÕES E RED**

1. **Ler P da previsão e dos juízes existentes.** RED com a parcial intermitente de **360/360** e outra parcial furada dá **2/1/1/0**. Trocar o intermitente pela folga de **0/210**, com lâmpadas `I`, dá **1/1/1/0**. Mutante troca previsão positiva pela guarda de casada com realizado. `app/folha/tests/test_causas.py:812` · `app/folha/tests/test_causas.py:852`
2. **Ler F pelo lastro.** RED com todas as lâmpadas nominais acesas e ponta sem par lavrada dá **1/1/0/0**, `indeterminado`, com a ponta na evidência. Mutante volta a ler só `missing`. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` · `app/relatorios/furos.py:46`
3. **Contar C em todas as parciais carimbadas da janela elegível.** RED com folga trabalhada sem período e outra parcial furada dá **1/1/1/1**, `indeterminado`. Mutante restringe C a P. `x_5_brief_c8.md:23` · `app/ponto/supra_juiz.py:433` · `app/folha/causas.py:128`
4. **Exibir o fato da folga no indeterminado.** RED com a terceira data órfã dá **1/0/3/0** e a evidência **“dia com parcial aprovada, 0 minuto previsto e 210 minutos realizados”**. Mutante volta a exigir furo sem sinais. `x_1_laudo_c13.md:7` · `app/folha/causas.py:184`
5. **Reservar a causa específica para resposta sustentada.** RED com duas parciais previstas, uma dispensada e outra só com marco vencido apagado, dá **2/1/0/0**, `indeterminado`. Com `FASE_INVERTIDA`, dá os mesmos contadores e `escala_fase_deslocada`. Mutante volta a promover o furo sem sinais a `falta_real`. Compare também o JSON legado completo da folga isolada. `app/folha/tests/test_causas.py:723` · `app/folha/causas.py:158` · `app/folha/causas.py:172` · `app/folha/tests/test_causas.py:882`

| Combinação para o verificador | P | F | O | C | Causa devida na volta |
|---|---:|---:|---:|---:|---|
| Parcial com período, ata fechada, previsto e realizado positivos, sem pendências ou sobras | 1 | 0 | 0 | 0 | `sem_furo`. `x_5_brief_c8.md:24` |
| Parcial prevista, nominais acesas e ponta sem par lavrada | 1 | 1 | 0 | 0 | `indeterminado`, com a ponta. `x_1_laudo_c13.md:5` · `app/relatorios/furos.py:46` |
| Parcial furada + parcial em folga **0/210**, duas órfãs nessa mesma data | 1 | 1 | 1 | 0 | `indeterminado`, com **0/210**. `app/folha/tests/test_causas.py:852` |
| Parcial dispensada + órfã lavrada em duas datas | 1 | 0 | 2 | 0 | `orfa_isolada`. `x_5_brief_c8.md:24` · `x_1_laudo_c13.md:7` |
| Linha anterior + parcial em folga **0/210** como terceira data órfã | 1 | 0 | 3 | 0 | `indeterminado`, com **0/210**. `x_1_laudo_c13.md:7` |
| Parcial furada + parcial em folga trabalhada **sem período**, com sobra | 1 | 1 | 1 | 1 | `indeterminado`, com CADASTRO. `x_5_brief_c8.md:23` · `x_1_laudo_c13.md:6` |

Identidade Git da cópia, texto primário do brief c13, execução da suíte e dos REDs propostos **[nao verificado]**. [nao verificado]

## 16/12 22:31 · sessao 5295afd7d6a0 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: corrigir o aval e reconferir sobre a main | onde: bin/acorda.py:85

## 1. Conferência do aval

- **A entrada já existe.** A cópia recebe `--encadeia`, exige construtor, põe RED na cabeça e arma o `PROXIMO.md` no commit limpo. O BACKLOG registra a F1 pousada no merge `e52652852`. A identidade Git da cópia com o hash informado fica [nao verificado]. `bin/codex_pergunta.sh:117`, `bin/codex_pergunta.sh:146`, `bin/codex_pergunta.sh:579`, `bin/codex_pergunta.sh:1187`, `app/docs/BACKLOG.md:2538`
- **A fatia 1 pode partir dessa entrada.** O recorte registrado da ACORDA-NA-PORTA-USO conserva a volta pela própria candidata e o timeout como `71` de infra, com os tetos da main. O `laco_vp2/r.rc` em si foi `0`. A seleção da cadeia e a devolução à sessão já estão na cópia, sem dependência demonstrada desse recorte. O pouso efetivo e o diff final da candidata ficam [nao verificado]. `app/docs/RELATO.md:5920`, `app/docs/RELATO.md:5921`, `app/docs/RELATO.md:5924`, `bin/acorda.py:93`, `bin/rc_sem_colher.py:361`
- **Vale o `x_confere_1953` sobre mão única.** A documentação no topo de `acorda.py` induz à leitura ampla. No executável, RED, mutantes e inteira passam pelo filtro de tipo sem consultar o diff. Só o elo tipado `verificador` exige mão dupla. A cabeça `- lanca` passa fora desse filtro. O item de 10/12 segue `ABERTO` e o relato registra a devolução sem executar. Qualquer construção fora da cópia fica [nao verificado]. `bin/acorda.py:4`, `bin/acorda.py:85`, `bin/acorda.py:103`, `app/docs/BACKLOG.md:2616`, `app/docs/RELATO.md:1590`
- **16/12 tem zero `LANCADO` no extrato.** São 14 lançamentos listados, todos de 03 a 05/12. A cobertura integral da trilha em 16/12 e a causa do zero ficam [nao verificado]. Mão única por si só é insuficiente para explicar zero geral. O extrato também não conta planos publicados. Pode ter faltado plano elegível, ou um plano publicado pode ter ficado sem rc verde, vencido, sido deduplicado ou parado na admissão. O censo explícito de zero planos é de **05/12**, às 18:29. `x_disparos.txt:1`, `x_disparos.txt:9`, `bin/acorda.py:101`, `bin/rc_sem_colher.py:365`, `bin/rc_sem_colher.py:399`, `bin/acorda.py:239`, `app/docs/PROMPTS.md:3546`
- **“Muda só a ordem” diverge do texto.** O V2 também redefine a primeira fatia e põe `triagem` na lista de disparos, embora o 2012 corrigido a devolva à sessão. O congelamento das sete etapas do wrapper, a prioridade da PAR e o registro do corte conferem. O antes registrado é de 276 turnos e 1,208 ponto de cota estimada nas janelas `COLHE-AUTO`, que incluem todo o trabalho dessas janelas. A medição depois fica [nao verificado]. `x_aval.txt:1`, `x_aval_2012_corrigido.txt:3`, `app/docs/BACKLOG.md:3359`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:3332`, `app/docs/RELATO.md:5844`

## 2. TF1 `568e1ba29`

**Não.** O anexo identifica a mudança como fonte única de pouso vigente para `OBRA PARADA` e `FIM DA OBRA`. O commit registrado inclui os selos desse comportamento. A tf1 não entrega a mudança de despacho em mão única. Incide o ramo do aval que manda construir sobre a main, após a reconferência verde. `x_tf1.txt:1`, `x_tf1.txt:3`, `x_tf1.txt:6`, `app/docs/RELATO.md:423`, `x_aval.txt:1`

## 3. As quatro divergências e a lei escrita

| Achado | Conferência e decisão |
|---|---|
| **1. RED, mutantes e inteira já passam em mão única** | **De pé.** Corrigir a premissa do aval. A classificação vem de `mao_unica.py`, e o rito exige pré-verificação e Opus final quando aplicável. Despachar o **pré-verificador** elegível em mão única é a mudança pedida. O aceite do RED continua antes desse despacho, e o Opus continua final. `bin/acorda.py:85`, `bin/mao_unica.py:220`, `CLAUDE.md:159`, `app/docs/CORTES.md:646`, `app/docs/PROMPTS.md:3225`, `.claude/skills/cura-e-selos/SKILL.md:55` |
| **2. `triagem` não é elo aceito** | **De pé.** A porta e o seletor recusam o tipo. A sessão confere os achados, decide o veredito e usa o escritor existente. `--triagem` grava na trilha e atualiza estado. Leitura preparatória já cabe ao Codex. Se o V2 quer um novo elo automático de leitura, falta dizer qual entrada ele lê e qual saída entrega à sessão. Transferir o aceite exigiria mudar a regra escrita. `bin/codex_pergunta.sh:579`, `bin/acorda.py:85`, `bin/disjuntor.py:1622`, `CLAUDE.md:275`, `.claude/skills/cura-e-selos/SKILL.md:42`, `app/docs/RELATO.md:5843` |
| **3. A cabeça escapa ao filtro** | **De pé.** O wrapper valida o rótulo RED e grava só o caminho na cabeça. O leitor geral aceita caminho nesse campo e só aplica `_mecanico` nos elos seguintes. O escopo já manda barrar os atos finais em qualquer posição. Falta a guarda no seletor existente. `bin/codex_pergunta.sh:579`, `bin/codex_pergunta.sh:593`, `bin/acorda.py:64`, `bin/acorda.py:103`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:62`, `app/docs/PROMPTS.md:3692` |
| **4. O rótulo não garante operação sem escrita em prod** | **De pé.** A ACORDA entrega o arquivo ao Bash. A `--sonda` padrão prepara credencial e permissões no PostgreSQL antes do sandbox do Codex. A inteira canônica tem rota de teste, mas o rótulo sozinho não obriga seu uso. O veto já está escrito. Falta provar e impor o contrato do comando executado. Escrita real por um disparo fica [nao verificado]. `bin/acorda.py:195`, `bin/codex_pergunta.sh:876`, `bin/codex_pergunta.sh:1088`, `bin/sonda_leitura.sh:96`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:157`, `bin/sonda_leitura.sh:191`, `bin/suite.sh:821`, `CLAUDE.md:189`, `app/docs/LEIS.md:106`, `app/docs/PROMPTS.md:3692` |

A PARADA 3 já responde ao genérico “divergência volta ao chat”. Corrige-se e registra-se o que a lei resolve. O encaixe técnico segue pela PARADA 5. Ao Ronald sobe uma lacuna de lei demonstrada. Nos quatro achados, o ponto ainda sem contrato é o significado de uma **leitura automática de triagem**, se ela for mesmo uma entrega da fatia. O aceite humano já está decidido. `CLAUDE.md:193`, `CLAUDE.md:211`, `CLAUDE.md:218`, `app/docs/LEIS.md:140`, `app/docs/RELATO.md:5842`

## 4. Brief mínimo, condicionado à reconferência verde [nao verificado]

**CENSO FECHADO — interfaces afetadas na cópia** (`.claude/skills/fila-e-dossie/SKILL.md:32`)

leitores:
- `bin/acorda.py:44` e `bin/acorda.py:93` — plano, recibo e seleção. `bin/acorda.py:232` — despacho.
- `bin/rc_sem_colher.py:287`, `bin/rc_sem_colher.py:343`, `bin/rc_sem_colher.py:406` e `bin/rc_sem_colher.py:547` — trilha, plano, silêncio e devolução. `bin/disjuntor.py:3929` — espera pelo veredito.
- `bin/colher_rc.py:104` e `bin/rito.py:41` — publicação candidata e colheita da sessão. `bin/hook_stop_fila1.py:1732` — autoridade da trava por obra.
- `bin/codex_admissao.py:288` e `bin/suite.sh:417` — argumentos do executor e guarda de SHA, pausa e geração. Leitor instalado do contador do `vercode` [nao verificado]. `bin/rc_sem_colher.py:6`

escritores:
- `bin/codex_pergunta.sh:599` e `bin/codex_pergunta.sh:1187` — plano da porta. `bin/colher_rc.py:162` — plano da sessão e marca de colheita.
- `bin/codex_pergunta.sh:98` — lançador da sessão publica o `r.rc`. Conteúdo dos lançadores reais [nao verificado].
- `bin/acorda.py:109` e `bin/acorda.py:242` — eventos da trilha. `bin/pausar.sh:74` — pausa e geração.
- `app/docs/PROMPTS.md:3225` e `bin/disjuntor.py:1622` — aceite RED no RELATO pela sessão e veredito de triagem pelo escritor existente.

**ARQUIVOS** — `bin/acorda.py`, `bin/rc_sem_colher.py` e os selos existentes `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh` e `bin/tests/test_colher_rc.sh`. Os dois últimos já exercitam a seleção compartilhada com lançadores de fixture. Sem mudar o wrapper, `app/`, formato do plano, cron ou juiz. `bin/acorda.py:93`, `bin/rc_sem_colher.py:361`, `bin/tests/test_acorda.sh:787`, `bin/tests/test_rc_sem_colher.sh:1042`, `bin/tests/test_colher_rc.sh:167`, `x_aval.txt:1`

**Pétrea e construção.** `test_acorda.sh` e `test_rc_sem_colher.sh` são pétreos pelos nomes que citam. `acorda.py` e `rc_sem_colher.py` estão fora da lista. Tratando a fatia como continuação da obra aberta em 10/12, **Opus constrói a fatia com os selos**, com Opus final completo e `APROVA-DIFF`. Se a 3b for registrada como obra pétrea nova, aplica-se o rito pós-0950. Nessa hipótese, a parte entregue ao Codex depende do pouso próprio da mudança de guarda pétrea, que a cópia ainda recusa. `bin/codex_pergunta.sh:297`, `bin/codex_pergunta.sh:357`, `bin/tests/test_acorda.sh:60`, `bin/tests/test_rc_sem_colher.sh:90`, `app/docs/BACKLOG.md:2616`, `CLAUDE.md:297`, `CLAUDE.md:303`, `app/docs/CORTES.md:682`

**DECISOES**

1. **Validar a operação na cabeça e nos demais elos, no seletor compartilhado.** Vincular o comando efetivamente executado à etapa e ao SHA. Aceitar somente as rotas existentes de ensaio e o wrapper em papel `verificador`, sem `--sonda`. O executor deve receber a mesma operação validada, inclusive se o lançador for trocado antes do GO. **RED:** para cada um de `pouso`, `deploy`, `apply`, `export`, `opus`, `construtor` e `!`, testar a cabeça, o elo tipado e o ato disfarçado de mecânico. Exigir zero GO, zero `LANCADO` desse passo e recibo devolvido pelo juiz. Controle positivo com RED legítimo. **Mutante:** restaurar a exceção da cabeça em `_passo`. `bin/acorda.py:101`, `bin/acorda.py:195`, `bin/rc_sem_colher.py:361`, `bin/tests/test_acorda.sh:787`
2. **Liberar o pré-verificador armado de mão única depois do aceite RED-CERTO da mesma volta.** A sessão arma a continuação pela publicação existente após o aceite. Depois do laudo, a sessão decide a triagem antes de armar a inteira pre-opus. Reusar o juiz de mão única e devolver classificação incerta. **RED:** rc verde sozinho segura o pré-verificador. Com aceite da mesma volta, ele lança uma vez. Laudo verde sozinho segura a inteira até a decisão da sessão. **Mutante:** promover o pré-verificador só pelo `rc=0`. `bin/mao_unica.py:220`, `bin/colher_rc.py:157`, `app/docs/PROMPTS.md:3225`, `.claude/skills/cura-e-selos/SKILL.md:42`, `app/docs/BACKLOG.md:2539`
3. **Consultar a trava vigente da obra pelo juiz existente antes de reservar.** Usar o mesmo resultado no despacho e na espera. Preservar a trava da ACORDA, o teto atual, a deduplicação e o registro após PID. **RED:** `PAREI !` vigente segura até uma cabeça RED legítima daquela obra. Outra obra elegível anda, e duas passagens concorrentes produzem um único `LANCADO` para o par. **Mutante:** ignorar a trava vigente na seleção. `CLAUDE.md:187`, `bin/hook_stop_fila1.py:1732`, `bin/rc_sem_colher.py:808`, `bin/rc_sem_colher.py:399`, `bin/acorda.py:218`, `bin/acorda.py:245`

**O que falta além do código.** Na vez da fila, a sessão precisa escolher uma volta real de mão única, preparar os lançadores conferidos e publicar com `--encadeia` um plano que chegue a `armada`. Precisa haver rc gatilho verde, cron ativo dentro dos 180 s, vaga e `/health/` aptos, sem pausa nem reserva impeditiva. O pronto exige a linha real `LANCADO` com obra, etapa e hora na trilha, conferida com o SHA e registrada no RELATO, além do depois em janela comparável de `veraval`. Cron instalado, plano real, lançadores, efeito e medida depois ficam [nao verificado]. `app/docs/BACKLOG.md:9`, `bin/codex_pergunta.sh:1054`, `bin/codex_pergunta.sh:1187`, `bin/rc_sem_colher.py:157`, `bin/rc_sem_colher.py:355`, `bin/acorda.py:175`, `bin/acorda.py:242`, `app/config/crons.py:346`, `.claude/skills/raias-e-pouso/SKILL.md:68`, `x_aval_2012_corrigido.txt:5`

## 16/12 22:29 · sessao f074e6d7c323 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho 118 | proximo: isolar a suíte e corrigir os selos confirmados | onde: app/ponto/motor_calculo_v2.py:3169

## Triagem

O x_1 fecha em **74 erros + 44 falhas, 33 módulos**. Os nomes abaixo omitem `test_`. A classificação tem **83 (a), 17 (b), 1 (c), 11 (d) e 6 com causa final [nao verificado]**.

| N | Tipo e causa | Módulos e origem na candidata |
|---:|---|---|
| 21 | **a** `entregas_travadas` ausente | `o66_classe_c_memoria` 9, `e3_nb_impressao_memoria` 12. `app/ponto/services/cartorio.py:1319`; dublês em `app/chamados/tests/test_o66_classe_c_memoria.py:95` e `app/ponto/tests/test_e3_nb_impressao_memoria.py:156`. |
| 26 | **a** Dublê de trava incompleto | `atela_pergunta_sem_par_lote` 8, `cartorio_adiamento` 1, `cartorio_c13_sem_banco` 3, `e4b_c5_sem_banco` 6, `os6_turno_aberto_saida` 8. Imports em `app/ponto/services/cartorio.py:1080` e `app/ponto/services/cartorio.py:2471`. No OS6 e na frota E4b a falha é capturada e a célula fica sem nova lavra. `app/ponto/tests/test_os6_turno_aberto_saida.py:481` · `app/ponto/signals.py:99` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1193` · `app/escala/services/cadastro_tipo.py:325`. |
| 13 | **a** `versao_he_por_jornada` ausente | `atela_pergunta_sem_par_lote` 1, `e4b_c5_sem_banco` 12. `app/ponto/services/fechamento.py:2209` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1248`. |
| 4 | **a** Extração AST incompleta | `c7_razao_sobra_sem_banco`. A tabela agora depende de `VERSAO_HE_POR_JORNADA`. `app/ponto/services/cartorio.py:162` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:58`. |
| 3 | **a** Empresa fictícia chega à trava real | `e3_r3_c15_sem_banco`. `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/folha/export.py:631` · `app/chamados/tests/test_e3_r3_c15_sem_banco.py:55`. |
| 6 | **a** Dublê de medição incompleto | `feriado_sem_limite_do_suprimido` 2, falta `motivo`; `ramo2b_c2l_red_motor` 1, `ramo2b_c2u_export` 2, `ramo2b_porta_7a_testemunha` 1, elegibilidade real consulta o banco em `SimpleTestCase`. `app/folha/porta_export.py:444` · `app/folha/porta_export.py:577` · `app/ponto/janelas.py:123` · `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:27`. |
| 6 | **a** Forma nova da autoridade da virada | `ramo2_heranca_vao`: 5 sem `empresa`, 1 com argumento posicional antigo. `app/ponto/services/espelho.py:1068` · `app/ponto/services/fechamento.py:161` · `app/ponto/tests/test_ramo2_heranca_vao.py:872`. |
| 4 | **a** Leitores estruturais antigos | `contract_juiz_batida`: 14º auxiliar privado, `app/ponto/motor_calculo_v2.py:2173`. `contract_feriado_com_praca`: `motor.eh_feriado` lê feriados com praça já injetados, `app/ponto/services/fechamento.py:616` e `app/core/contrato_feriado.py:66`. `e5_fechamento_como_leitura`: `dict.update` contado como escrita, `app/ponto/services/fechamento.py:1400`. `o93_dia_da_jornada`: a expressão mudou e o aberto continua com fim `None`, `app/ponto/motor_calculo_v2.py:2959`. |
| 9 | **b** L-086 estrutural | `selo_l086_feriado_previsto_nao_dobra`. O escritor é chamado de novo sob guarda de valor já calculado, sem juízo positivo explícito para o dia. A primeira gravação consulta o juiz. Dobra indevida [nao verificado]. `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3504` · `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:163`. |
| 4 | **b** Teto de escrita excedido | `selo_chokepoint_escrita`: **+1 query** em cada cenário, com 1 ou 3 chamados. A trava da Empresa é candidata ao delta. SQL incremental [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:349` · `app/ponto/services/cartorio.py:1094` · `app/folha/export.py:628` · `PLANO_PISCADA.md:10`. |
| 2 | **b** Decisão de vigência por fora da juíza | `contract_juiz_escala` e `e4_parte5_dinheiro`. Dois achados do censo apenas alimentam o juiz. O terceiro compara geradora e fim de vigência para decidir a troca. `app/ponto/services/fechamento.py:254` · `app/ponto/services/fechamento.py:389` · `app/escala/alimentacao.py:240`. |
| 1 | **b** Setup congelado emprestado | `selo_freeze_setup_nao_emprestado`. `app/folha/tests/test_porta_do_export.py:912` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:1`. |
| 1 | **b** Resposta da segunda aprovação mudou | `porta_folha`. O contrato anterior exige `ValueError`. Hoje retorna sucesso sem nova escrita. O carimbo fica idempotente nos dois casos. Aval para mudar a resposta [nao verificado]. `app/folha/tests/test_porta_folha.py:58` · `app/ponto/services/fechamento.py:1923` · `app/ponto/views.py:1539`. |
| 1 | **c** R8 publica alerta durante cálculo da base | `ramo2b_turno_que_cruza`. A janela provisória força `autorizado=False` e acusa antes de reaplicar o sim. `app/ponto/motor_calculo_v2.py:3393` · `app/ponto/motor_calculo_v2.py:2094`. |
| 11 | **d** Relógio, serialização e fronteira de transação | `smoke_feriado_chromium_encerramento` 4, relógios incompatíveis nos subprocessos de teste, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:98`; `o66_classe_c_memoria` 3 e `regen_previsto_exato` 1, pickle do paralelo encobre a exceção interna, `app/chamados/tests/test_o66_classe_c_memoria.py:388` · `app/ponto/tests/test_regen_previsto_exato.py:314`; `cadastro_futuro_c5b` 1, identidade de classe `date` sob freeze, `app/ponto/tests/test_cadastro_futuro_c5b.py:228`; `furo_parcial_sem_cobranca` e `veto_que_cai_rejulga`, 1 cada, atos sucessivos no mesmo `TestCase` retêm sentinelas até o commit, `app/chamados/services/trava_do_colaborador.py:58` · `app/ponto/services/cartorio.py:1085`. Contaminação de cada worker [nao verificado]. |
| 6 | **c/d [nao verificado]** | `inventario_escala` 1 e `o10b_editar_dia_troca` 2, lavra ausente, veto efetivo desconhecido (`app/ponto/services/fechamento.py:1207` e `app/ponto/services/fechamento.py:1355`). `ramo2b_turno_que_cruza` 1, RED7 ignora o retorno de `lavrar`, que pode devolver zero (`app/ponto/tests/test_ramo2b_turno_que_cruza.py:299` · `app/ponto/services/dia_pago.py:417`). `regen_previsto_exato_orm` 2, projeção e leitura usam `repr` de datetime, sensível à representação. Causa da diferença [nao verificado]. `app/ponto/portas/regen_exportada.py:166` · `app/ponto/management/commands/lavrar_dias_pagos.py:79`. |

**Imports.** Atualizar `folha.export.entregas_travadas` nos dublês O66/NB, `_TravaDoColaborador` e `entrega_travada_antes` nos dublês da ordem, e `ponto.services.cartorio.versao_he_por_jornada` com `versao_para` no E4b. `sys.modules` já entrega os substitutos. Trocar o estilo do import mantém a dependência; um fallback inventaria ausência de trava ou de elegibilidade. No C7, extrair também as declarações usadas por `versao_para`. `app/chamados/tests/test_o66_classe_c_memoria.py:95` · `app/ponto/tests/test_cartorio_c13_sem_banco.py:32` · `app/ponto/tests/test_e4b_c5_sem_banco.py:1248` · `app/ponto/services/cartorio.py:162` · `app/ponto/services/cartorio.py:309`.

**SQL.** `7:2026-09-10` é injetado pelo teste BUG120 no `IntegerField`. A porta de célula usa `cel.pk`. Para `varchar(20)`, há teste que injeta `Justificativa(tipo='x' * 40)` para provar rollback. O x_1 não identifica a coluna ou a porta do aviso. Escrita inválida da obra [nao verificado]. `app/core/tests/test_bug120_trilha_nao_derruba_escrita.py:48` · `app/core/models.py:298` · `app/ponto/portas/celula.py:1276` · `app/ponto/tests/test_justificativa_encerra_origem.py:244` · `app/ponto/models.py:150`.

**Gabaritos.** R8 já passa com **800 trabalhados, 420 noturnos de relógio, 80 HE50 e 0 HE100**. Preservar a expectativa anterior de ausência do alerta após o sim. Aval para mudar o alerta [nao verificado]. RED7 conserva **1.041 min trabalhados e 0 HE**. No feriado do teste, o correto é **480 HE100 + 60 de intra**, com 540 trabalhados. A dobra segue o ciclo e o dia de início, conforme a emenda da L-086. ESC_03 conserva **480/660/0 previstos** pela vigência e pela grade, e a troca conserva cedente em folga sem desconto e substituto em dia normal com adicional noturno. Na REGEN o gabarito é **dry = projeção = gravado**. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:137` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:291` · `app/docs/PROMPTS.md:3052` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:120` · `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:370` · `app/ponto/tests/test_inventario_escala.py:244` · `app/ponto/tests/test_o10b_editar_dia_troca.py:181` · `app/ponto/tests/test_regen_previsto_exato_orm.py:85`.

## Brief da próxima volta

**CENSO FECHADO — pontos de mudança e diagnóstico**

leitores:
- app/ponto/services/fechamento.py:389
- app/core/contrato_feriado.py:66
- app/folha/porta_export.py:444
- app/ponto/services/espelho.py:1068
- app/ponto/management/commands/lavrar_dias_pagos.py:79

escritores:
- app/ponto/motor_calculo_v2.py:3169
- app/ponto/motor_calculo_v2.py:3393
- app/ponto/services/cartorio.py:1085
- app/ponto/services/fechamento.py:1923
- app/ponto/services/dia_pago.py:417

**DECISÕES**

1. Extrair a fixture compartilhada sem freeze. Completar os dublês da tabela e dar fronteiras reais aos dois testes de trava. Rodar serial para expor o erro interno dos quatro pickles e identificar os vetos das quatro lavras ausentes, usando `retornar_barrados` e o retorno de `lavrar`. `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/services/fechamento.py:882` · `app/ponto/services/dia_pago.py:417`.
2. **Toca `app/ponto/motor_calculo_v2.py`.** Guardar a regravação da dobra pelo juízo do mesmo dia e separar a medição da base do alerta R8. Centralizar a exceção da troca na juíza de escala e preservar a resposta anterior da segunda aprovação até aval. Medir o SQL extra antes de decidir C8. `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/motor_calculo_v2.py:3393` · `app/escala/alimentacao.py:240` · `app/folha/tests/test_porta_folha.py:64` · `PLANO_PISCADA.md:10`.
3. Repetir a REGEN após isolar o freeze. Se persistir, igualar a representação projetada à lida do ORM e provar compatibilidade com o hash histórico. `app/ponto/portas/regen_exportada.py:164` · `app/docs/BACKLOG.md:1531`.

**ARQUIVOS.** Cabem cópias disjuntas para **motor** e seus selos L-086/R8/O93/Juiz Batida, **fechamento e escala** com `fechamento.py`, `alimentacao.py` e seus selos, **fixtures/cartório** com os dublês e o freeze da tabela, e **REGEN** com `regen_exportada.py`, `lavrar_dias_pagos.py` e seus testes. A divisão do ajuste de performance depende do SQL identificado. `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/services/fechamento.py:389` · `app/folha/tests/test_porta_do_export.py:912` · `app/ponto/portas/regen_exportada.py:166` · `PLANO_PISCADA.md:10`.

**RED.** Manter os mutantes da dobra, o sim/não/silêncio do R8, os quatro tetos C8, a segunda aprovação e `dry = gravado`. A volta 9 ainda prova a contagem por PK/dia/competência em janelas reais, e a volta 18 prova os mesmos PKs creditados uma vez, **240 min**, nas duas ordens de vigência. Cobertura exclusiva do dublê removido [nao verificado]. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:412` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:129` · `app/ponto/tests/test_selo_chokepoint_escrita.py:494` · `app/folha/tests/test_porta_folha.py:64` · `app/ponto/tests/test_regen_previsto_exato_orm.py:87` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:135` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:76`.

## 16/12 22:29 · sessao bb052ef5f6b0 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suíte, RED e mutantes e encaminhar ao opus | onde: bin/suite_impacto_host.sh:24

O diff está na cópia. `timeout -v` grava seu próprio `stderr` em um temporário. A combinação de `124` ou `137` com arquivo preenchido dá `71`. Com arquivo vazio, ambos dão `1`. O executor limpa o temporário após cada selo e diagnostica falha de `mktemp` com `71`. `bin/suite_impacto_host.sh:18–37`

Na base, os selos que saíram sozinhos com `124` e `137` após 301 segundos simulados deram `71`. A linha forjada também deu `71`. O timeout real com teto de um segundo deu `1`, e a falha de `mktemp` deu `0`. Com a cura, os quatro testes passaram. O caso real também conferiu o caminho em `$0` e a saída dos dois fluxos no diagnóstico. `bin/tests/test_suite_impacto.py:996–1041`

Os 87 testes do módulo passaram a partir de `app/`, com `stdin` em `/dev/null` e temporários na cópia. A primeira execução, a partir de `bin/`, falhou no teste de publicação do ESTADO. `bash -n` e `git diff --check` passaram. `bin/tests/test_suite_impacto.py:1214–1232` `bin/suite_impacto_host.sh:1`

**Mutante 2.** Remover o redirecionamento interno deixou a linha forjada entrar no arquivo de prova. O teste recebeu `71` em vez de `1`. `bin/tests/test_suite_impacto.py:1020`

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -23,5 +23,5 @@
     # Só o stderr do timeout entra no arquivo usado como prova de disparo.
     saida="$(PYTHONDONTWRITEBYTECODE=1 timeout -v --foreground -k 5 "$teto" \
-      bash -c 'exec bash "$1" 2>&1' selo-host "$selo" 2>"$stderr_timeout")" || rc=$?
+      bash -c 'exec bash "$1"' selo-host "$selo" 2>"$stderr_timeout")" || rc=$?
     if [ "$rc" != 0 ]; then
       if { [ "$rc" = 124 ] || [ "$rc" = 137 ]; } && [ -s "$stderr_timeout" ]; then
```

**Mutante 3.** Remover a checagem de arquivo preenchido fez os quatro subcasos de saída espontânea receberem `71` em vez de `1`. `bin/tests/test_suite_impacto.py:996–1007`

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -25,5 +25,5 @@
       bash -c 'exec bash "$1" 2>&1' selo-host "$selo" 2>"$stderr_timeout")" || rc=$?
     if [ "$rc" != 0 ]; then
-      if { [ "$rc" = 124 ] || [ "$rc" = 137 ]; } && [ -s "$stderr_timeout" ]; then
+      if { [ "$rc" = 124 ] || [ "$rc" = 137 ]; }; then
         printf 'VOLTA_INFRA: selo %s atingiu o teto de %ss (rc %s)\n%s\n' "${selo##*/}" "$teto" "$rc" "$saida" >&2
         rc=71
```

As sondas adicionais também falharam ao retirar `-v`, a guarda de `mktemp` ou a limpeza. `bin/tests/test_suite_impacto.py:1023–1041`

A função exportada foi exercitada com dublê de `bwrap`. `bwrap` real, produção e certificação pelo Code e pelo opus ficam [nao verificado]. `bin/suite_impacto_host.sh:70` `bin/tests/test_suite_impacto.py:96`

## 16/12 22:28 · sessao fd014b00eef2 · - · - · origem=Ronald (tmux)

- **8 OS6 e 2 frota E4B — (a).** Os dublês não expõem `_TravaDoColaborador` nem `entrega_travada_antes`. O signal OS6 engole a exceção, deixando a célula `furo` fora do seletor de absolvição. A frota engole a causa em `salvar_tipo`. `app/ponto/tests/test_os6_turno_aberto_saida.py:165,368,466,481,578` · `app/ponto/signals.py:99` · `app/ponto/services/cartorio.py:2471` · `app/chamados/reconciliador.py:809` · `app/ponto/tests/test_e4b_c5_sem_banco.py:988,1193` · `app/escala/services/cadastro_tipo.py:325`.
- **6 herança da virada — (a).** Cinco dublês sem `empresa` e `empresa_id`; uma chamada antiga precisa fornecer `_turnos_na_virada=` e preservar o RED de saídas divergentes. `app/ponto/tests/test_ramo2_heranca_vao.py:580,622,685,872,881` · `app/ponto/services/espelho.py:1068` · `app/ponto/services/fechamento.py:161,577`.
- **4 Chromium, 1 FakeDate, 4 pickle — (d).** A suíte empresta setup congelado e cria vazamento; os quatro smokes exercitam subprocessos Python e relógios em threads, e o teste de feriado exige identidade exata de classe. O pickle do runner mascara quatro falhas internas. A origem de cada relógio por worker e as causas internas após rodada serial ficam [nao verificado]. `app/folha/tests/test_porta_do_export.py:912` · `app/core/tests/test_selo_freeze_setup_nao_emprestado.py:4` · `app/core/tests/smoke_processo.py:20,54` · `app/ponto/tests/test_cadastro_futuro_c5b.py:228` · `app/chamados/tests/test_o66_classe_c_memoria.py:225,335,388` · `app/ponto/tests/test_regen_previsto_exato.py:314`.
- **4 SimpleTestCase com consulta — (a).** O helper comum dos três módulos precisa simular também a elegibilidade e fornecer `motivo` na classificação. `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:18,27,40` · `app/folha/porta_export.py:444,577` · `app/ponto/services/fechamento.py:780,2216` · `app/ponto/janelas.py:123`.
- **R8.** Os 800 trabalhados, 420 noturnos e 80 HE50 passaram. O desvio é CxR, pois a nova passagem desautoriza temporariamente a janela antes de reaplicar a autorização. A L-097 respalda o pagamento, e a regra anterior suprime aquele alerta com `sim`. Aval para publicar CxR após autorização [nao verificado]. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:137,230` · `app/ponto/motor_calculo_v2.py:2073,2095,3393,3406` · `app/docs/LEIS.md:117`.
- **Mensagens de banco.** O ID composto literal é injetado no BUG120, e o escritor real usa `cel.pk`. Os testes de justificativa induzem `varchar(20)` salvando 40 caracteres em `Justificativa.tipo`. Atribuição de mensagem avulsa a uma execução específica [nao verificado]. `app/core/tests/test_bug120_trilha_nao_derruba_escrita.py:48,62` · `app/ponto/portas/celula.py:1276,1291` · `app/ponto/tests/test_justificativa_encerra_origem.py:244,264,372` · `app/ponto/models.py:150`.
- **Prova v6.18d.** Permanece comparação por PK, dia e competência entre lote e janelas vizinhas, mais a gravação dos 240 minutos uma vez nas duas ordens da vigência. Equivalência exata ao dublê removido [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:135` · `app/ponto/tests/test_par_pelo_turno_v6_volta18.py:76`.

## 16/12 22:27 · sessao c112d8e28a8a · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 3 | proximo: reduzir escopo e provar a leitura da ata no RED | onde: app/folha/causas.py:131

### 1. Os três bloqueios

A porta comum é o recálculo mensal. Ele lê a grade da ata e grava `causa_espelho`. A API registra batidas e ausências, o DP aprova a parcial e os sinais levam os fatos ao cartório. `app/api/views.py:660` · `app/api/views.py:1777` · `app/ponto/services/ausencia.py:1058` · `app/ponto/signals.py:97` · `app/ponto/signals.py:158` · `app/folha/export.py:329` · `app/ponto/services/fechamento.py:1326`

| Achado | Decisão pela 7b, origem e porta |
|---|---|
| 1. Ponta lavrada vira `sem_furo` | **BLOQUEIA.** Quando a parcial prevista tem `batida_sem_par` lavrada e as lâmpadas nominais estão acesas, deve sair **P=1, F=1**. O cartório grava a ponta e o Raio-X a lê. A base já omitia a parcial e só lia `missing` nos dias de trabalho. A obra passou a contar a parcial em P e criou a contradição `sem_furo` nesse caso. Produção [nao verificado]. `app/ponto/services/cartorio.py:1730` · `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` · `app/relatorios/furos.py:231` · `app/folha/causas.py:60` · `app/folha/causas.py:131` |
| 2. CADASTRO some na folga trabalhada | **BLOQUEIA.** Quando outra parcial abre o diagnóstico mensal, a parcial sem período da folga entra em **C=1**, mesmo fora de P. A aprovação admite período ausente, a ata guarda `sem_periodo` e o juiz do dia acusa `PARCIAL_SEM_PERIODO` com fato no dia encerrado. A base já omitia esse cadastro. O erro de restringir o novo C às elegíveis nasceu na obra. O dado de cadastro vai à lista do admin, com dono **CADASTRO**. Produção [nao verificado]. `x_5_brief_c8.md:23` · `app/ponto/services/ausencia.py:1069` · `app/ponto/services/cartorio.py:801` · `app/ponto/services/cartorio.py:433` · `app/ponto/supra_juiz.py:433` · `app/folha/causas.py:128` |
| 3. O aviso some com a terceira data com órfã | **BLOQUEIA.** Com **P=1, F=0, O=3**, a c13 retorna `indeterminado`, mas a guarda de `furos_sem_sinais` suprime o fato dos **0 previstos e 210 realizados**. Essa guarda nasceu na obra. A base já omitia o fato e já tinha o limiar de duas datas quando havia previsão. O Resolver grava marcas internas em dia de trabalho e recusa a folga já formada. Uma correção de âncora pode regenerar a célula, e a grade aloca marcas `I` na folga. O percurso integrado, a incidência e o literal do brief c13 citado pelo laudo ficam [nao verificado]. `app/folha/causas.py:84` · `app/folha/causas.py:166` · `app/folha/causas.py:184` · `app/ponto/services/veredito_celula.py:399` · `app/ponto/services/veredito_celula.py:489` · `app/escala/signals.py:124` · `app/escala/utils.py:1969` · `x_1_laudo_c13.md:7` |

O anexo x_7 registra **23 dias com furo omitido, em 11 a 22 colaboradores**. Na cópia, o BACKLOG manda medir `folha/causas.py`. A saída do x_8 e os três cruzamentos individuais ficam **[nao verificado]**. O x_3 contém o código da sonda, sem resultados. Pela 7b, a falha no caminho da fatia, o descumprimento do contrato e a dúvida sustentam os bloqueios. `x_7_linha_backlog.md:1` · `app/docs/BACKLOG.md:929` · `CLAUDE.md:162`

### 2. Efeito na tela e fonte dos contadores

A lista e o lote podem trocar “falta”, “nunca bateu” ou “batida solta” por **“a apurar”**, com o fato na evidência. No Retrato, quem já foi retido por `furo_espelho` pode mudar de tipo para **“Sem causa”**. **Minutos, valores, retenção e TXT seguem entradas próprias.** O JSON diagnóstico entra no hash, então o hash pode mudar com o mesmo TXT. `app/templates/ponto/_fech_linha.html:29` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:277` · `app/folha/retrato_folha.py:416` · `app/ponto/services/fechamento.py:1292` · `app/folha/export.py:843` · `app/folha/export.py:1093` · `app/ponto/portas/regen_exportada.py:56`

A fonte comum é **a ata da célula**. O mensal já a recebe, mas usa só `missing` para F, limita C pelo conjunto de P e condiciona um fato lavrado a uma hipótese de falta. A previsão positiva da c13 e o O já são leituras da fonte. `app/folha/causas.py:47` · `app/folha/causas.py:125` · `app/folha/causas.py:138` · `app/folha/causas.py:184` · `app/docs/LEIS.md:60`

| Contador | Autoridade existente |
|---|---|
| **P** | A grade diz o previsto e a ata o conserva. `ausencia_parcial_cobra_o_resto` identifica a parcial. `dia_sem_trabalho` responde pela célula e retorna “sem trabalho” para a parcial com `trabalha=False`. A previsão positiva lavrada distingue o intermitente trabalhado da folga nesse caso. `app/docs/LEIS.md:75` · `app/ponto/services/cartorio.py:773` · `app/chamados/juizes.py:494` · `app/chamados/juizes.py:520` · `app/escala/utils.py:2225` |
| **F** | `faltas_na_ata`, usada pelo Raio-X, inclui a ponta sem par. Para ata agregada, o leitor já projeta o `n_missing` histórico. Contar uma vez por data prevista e excluir CADASTRO. `app/relatorios/furos.py:46` · `app/ponto/services/lastro.py:120` · `app/escala/services/leitor_celula.py:208` · `x_5_brief_c8.md:23` |
| **O** | `sobras_da_ata`, já projetada em `orfas`. Duas sobras na mesma data valem um dia. `app/escala/services/leitor_celula.py:249` · `app/escala/services/leitor_celula.py:548` |
| **C** | `batida_dentro_da_parcial` decide o período e a grade e a ata carregam `sem_periodo`. O cartório encaminha esse carimbo ao admin. `PARCIAL_SEM_PERIODO` confirma o dono quando o juiz do dia tem fato. `app/ponto/turnos.py:2743` · `app/escala/utils.py:1352` · `app/ponto/services/cartorio.py:801` · `app/ponto/services/cartorio.py:450` · `app/ponto/supra_juiz.py:433` |

### 3. Decisão e brief

**DECIDIDO PELA LEI L-002, L-061, L-088 e PRINCÍPIO 7b: REDUZIR ESCOPO | contestável.** O diagnóstico mínimo cobre a omissão de furos e os contadores do contrato. A tabela literal do c8 exige também rótulos sem veredito de origem, então a volta precisa registrar a substituição dessas linhas. Na janela com parcial elegível, ficam os fatos, a régua, a fase lavrada e `sem_furo` quando a ata sustenta a limpeza. Saem `furos_sem_sinais`, a inferência de `falta_real` e `adesao_zero`, o limiar de órfãs como causa de escala e a guarda que esconde o aviso. O restante fica `indeterminado` com os fatos. Vale fechar **depois** do RED curto. Fechar a c13 agora deixaria a omissão que abriu a fatia e dois defeitos de contrato. `CLAUDE.md:162` · `CLAUDE.md:175` · `CLAUDE.md:233` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:97` · `app/docs/LEIS.md:122` · `x_5_brief_c8.md:21` · `x_5_brief_c8.md:24` · `app/folha/causas.py:140`

**CENSO FECHADO** `app/ponto/services/fechamento.py:1315`

leitores:

- app/folha/causas.py:28
- app/relatorios/furos.py:231
- app/ponto/supra_juiz.py:433
- app/ponto/services/fechamento_lista.py:126
- app/templates/ponto/_fech_linha.html:29
- app/templates/ponto/_fech_lote.html:8
- app/folha/retrato_folha.py:1173
- app/ponto/portas/regen_exportada.py:56

escritores:

- app/ponto/services/ausencia.py:1102
- app/ponto/services/veredito_celula.py:490
- app/escala/utils.py:1352
- app/escala/utils.py:2225
- app/ponto/services/cartorio.py:2183
- app/escala/services/leitor_celula.py:549
- app/ponto/services/fechamento.py:1326
- app/ponto/services/fechamento.py:1413

**ARQUIVOS** — `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Conservar as chaves do JSON, FP/A/AP/CA, a projeção de pendência e a saída legada byte a byte quando faltar parcial elegível, houver isenção ou faltar a grade. A volta lê as atas existentes. `x_5_brief_c8.md:21` · `x_5_brief_c8.md:26` · `app/escala/services/leitor_celula.py:205` · `app/folha/causas.py:28`

**DECISÕES E RED** — valores escritos à mão para testes pela aprovação, lavra e leitor. Execução [nao verificado]. `x_5_brief_c8.md:30` [nao verificado]

1. **P vem da previsão.** RED com parcial furada e intermitente de **360/360 min** dá **2/1/1/0**. Trocar o intermitente por folga de **0/210 min** dá **1/1/1/0**. A folga isolada conserva `sem_previsao_escala` e P/F **0/0**. Mutante: admitir a folga pela marca casada e realizado positivo. `app/folha/tests/test_causas.py:812` · `app/folha/tests/test_causas.py:852`
2. **F inclui a ponta lavrada.** RED com parcial prevista, período `fora`, lâmpadas nominais acesas e ponta lavrada dá **1/1/0/0**, **FP=1** e `indeterminado`, com a ponta na evidência. Mutante: contar só `celulas[].missing`. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:53` · `app/relatorios/furos.py:46` · `app/folha/causas.py:131`
3. **C usa todos os dias úteis ao diagnóstico na janela mista.** RED com parcial furada e folga trabalhada com parcial sem período dá **1/1/1/1**, **CA=0** se a folga só tem marcas acesas de intervalo. Mutante: intersectar CADASTRO com P. `x_5_brief_c8.md:23` · `app/folha/causas.py:125` · `app/ponto/supra_juiz.py:433`
4. **A evidência acompanha o fato.** RED com parcial dispensada e três datas com órfã, uma delas na folga trabalhada, dá **1/0/3/0**, `indeterminado` e **“dia com parcial aprovada, 0 minuto previsto e 210 minutos realizados.”** Mutante: recolocar a guarda que exige furo para imprimir o fato. `app/folha/causas.py:166` · `app/folha/causas.py:184` · `app/folha/tests/test_causas.py:877`

Tabela de aceite da volta, sem veredito da régua e com ata nos dias previstos. O e C são contagens da evidência na janela mista. `x_5_brief_c8.md:22` · `app/folha/causas.py:158`

| Combinação | P | F | O | C | Causa devida |
|---|---:|---:|---:|---:|---|
| Parcial prevista, período declarado, marcos resolvidos e realizado positivo | 1 | 0 | 0 | 0 | `sem_furo`. `app/folha/causas.py:168` |
| Parcial prevista com ponta sem par lavrada | 1 | 1 | 0 | 0 | `indeterminado`, com a ponta em aberto. `app/relatorios/furos.py:46` · `app/docs/LEIS.md:122` |
| Parcial furada + folga trabalhada 0/210 com órfãs | 1 | 1 | 1 | 0 | `indeterminado`, com os minutos lavrados. `app/folha/tests/test_causas.py:866` |
| Parcial dispensada + duas datas com órfã | 1 | 0 | 2 | 0 | `indeterminado`, com duas datas. A retirada de `orfa_isolada` é mudança explícita do c8. `x_5_brief_c8.md:24` · `app/folha/retrato_folha.py:277` |
| Mesma janela + terceira data com órfã na folga 0/210 | 1 | 0 | 3 | 0 | `indeterminado`, com três datas e os minutos. `app/folha/causas.py:181` · `app/folha/causas.py:184` |
| Parcial furada + folga trabalhada com parcial sem período e órfãs | 1 | 1 | 1 | 1 | `indeterminado`, com o furo e o CADASTRO. `x_5_brief_c8.md:23` · `app/ponto/supra_juiz.py:433` |

### Sonda de leitura

Mede os três cruzamentos nos fechamentos existentes de **07 a 12/2026**, recorte escolhido para a sonda. Usa a grade corrente e a régua de referência da janela. Imprime apenas contagens de janelas, colaboradores e dias distintos. Execução e resultados [nao verificado]. `app/ponto/models.py:489` · `app/folha/export.py:329` · `app/ponto/services/fechamento.py:133`

```python
from django.db import connection as _c; _c.set_schema('juliani')
import json
from django.db import transaction
from chamados.juizes import ausencia_parcial_cobra_o_resto
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo
from folha.causas import classificar_causa
from folha.export import grade_do_fechamento, janela_competencia
from ponto.models import FechamentoMensal
from ponto.services.fechamento import vinculo_de_referencia
from ponto.supra_juiz import INSUMO_DIA_SEM_TRABALHO
from relatorios.furos import faltas_na_ata

medidas = {k: [set(), set(), set()] for k in (
    'ponta_lavrada_sem_furo', 'cadastro_fora_de_p', 'terceira_orfa_sem_aviso'
)}

with transaction.atomic():
    with _c.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    fechamentos = FechamentoMensal.objects.filter(
        ano=2026, mes__range=(7, 12)
    ).select_related('colaborador__empresa')
    for f in fechamentos.iterator(chunk_size=250):
        grade = grade_do_fechamento(f)
        dias = grade['dias']
        parciais = [d for d in dias if ausencia_parcial_cobra_o_resto(d)]
        if grade['isento_ponto'] or not parciais:
            continue
        cid = f.colaborador_id
        ini, fim = janela_competencia(f.colaborador.empresa, f.mes, f.ano)
        cels = celulas_do_periodo([cid], ini, fim)
        geradoras = {c.escala_geradora_id for c in cels.values() if c.escala_geradora_id}
        escalas = escalas_do_periodo(cid, ini, fim, mais=geradoras)
        ref = vinculo_de_referencia(cid, ini, fim, escalas, cels)
        regua = {'classe': getattr(ref, 'regua_classe', '')}
        r = classificar_causa(grade, regua=regua)
        orfas = [d for d in dias if d.get('orfas')]
        houve_parcial_furada = any(
            d.get('periodo_parcial') == 'fora' and d['minutos_previstos'] > 0
            and faltas_na_ata(d) for d in parciais
        )
        for d in parciais:
            insumo = d[INSUMO_DIA_SEM_TRABALHO]
            folga_trabalhada = (
                insumo['trabalha'] is False
                and insumo['ata'].get('minutos_previstos') == 0
                and d['minutos_realizados'] > 0 and bool(d['orfas'])
            )
            casos = []
            if r['causa'] == 'sem_furo' and d.get('periodo_parcial') == 'fora' and any(
                m.get('marco') == 'batida_sem_par' for m in faltas_na_ata(d)
            ):
                casos.append('ponta_lavrada_sem_furo')
            if (folga_trabalhada and d.get('periodo_parcial') == 'sem_periodo'
                    and r['dias_furo'] and houve_parcial_furada):
                casos.append('cadastro_fora_de_p')
            if (folga_trabalhada and len(orfas) == 3 and r['dias_furo'] == 0
                    and r['causa'] == 'indeterminado'):
                sem_folga = dict(grade, dias=[outro for outro in dias if outro is not d])
                if classificar_causa(sem_folga, regua=regua)['causa'] == 'orfa_isolada':
                    casos.append('terceira_orfa_sem_aviso')
            for caso in casos:
                janelas, colabs, datas = medidas[caso]
                janelas.add((cid, f.ano, f.mes))
                colabs.add(cid)
                datas.add((cid, d['data']))

print(json.dumps({
    k: dict(zip(('janelas', 'colabs', 'dias'), map(len, conjuntos)))
    for k, conjuntos in medidas.items()
}, sort_keys=True))
```

## 16/12 22:26 · sessao 0c589e657af0 · - · - · origem=Ronald (tmux)

- **L-086, 9 (b).** A chamada de `motor_calculo_v2.py:3169` regrava a dobra sob uma guarda monetária. O selo exige juízo positivo pelo dia (`test_selo_l086_feriado_previsto_nao_dobra.py:136–176`). A primeira gravação consulta o juiz (`motor_calculo_v2.py:3504`), então pagamento indevido permanece [nao verificado]. O feriado segue ciclo e dia de início, conforme `app/docs/LEIS.md:120`.
- **Chokepoint, 4 (b).** A saída excede cada teto por uma consulta, inclusive com 1 e 3 chamados (`test_selo_chokepoint_escrita.py:349,494,499,529,534`). A trava da empresa é candidata (`cartorio.py:1080–1095`, `folha/export.py:628`), SQL incremental [nao verificado]. C8 exige medir e justificar (`PLANO_PISCADA.md:10`).
- **Juiz Batida, 1 (a).** `_apurar_he_por_jornada` é o 14º privado e distribui HE sem declarar porta do dia (`motor_calculo_v2.py:2173`, `test_contract_juiz_batida.py:355–362`).
- **Juiz Escala e E4 parte 5, 2 (b).** Dois matches somente alimentam o juiz (`fechamento.py:254–260`, `juiz_batida.py:249–258`). O terceiro decide a exceção comparando geradora e `data_fim` manualmente (`fechamento.py:385–393`). Levar o predicado à autoridade de `escala/alimentacao.py:213,240`.
- **Feriado com praça, 1 (a).** O scanner ignora só `self.eh_feriado` (`core/contrato_feriado.py:66`). `motor.eh_feriado` em `fechamento.py:616` lê conjunto local injetado pelas duas portas (`fechamento.py:1092,1185`, `espelho.py:1081,1166`, `motor_calculo_v2.py:1160`).
- **Freeze, 1 (b).** `folha/tests/test_porta_do_export.py:912` empresta setup decorado (`ponto/tests/test_par_pelo_turno_v6_volta6.py:34`), deixando o relógio vazar (`core/tests/test_selo_freeze_setup_nao_emprestado.py:1–9`). Extrair fixture sem freeze.
- **Porta Folha, 1.** A segunda aprovação retorna aprovada sem escrita (`fechamento.py:1908–1928`). O legado exigia `ValueError` e registrava essa resposta na view (`test_porta_folha.py:58–65`). A volta 6 prova carimbo no primeiro ato, inclusive após entrega intercalada (`test_par_pelo_turno_v6_volta6.py:351–369`). Aval da nova resposta na repetição [nao verificado].
- **E5 e O93, 2 (a).** E5 captura `dict.update` fora da coleta canônica, dentro de `if grava` (`fechamento.py:1350,1399–1400,1649`, `test_e5_fechamento_como_leitura.py:48–58`). O93 procura expressão textual antiga, mas o fim permanece `None` sem saída (`motor_calculo_v2.py:2959–2960`, `test_o93_dia_da_jornada.py:109–116`).
- **R8, 1.** Os 800 min trabalhados, 420 noturnos e 80 HE50 já passaram antes de falhar no alerta (`test_ramo2b_turno_que_cruza.py:137–140,228–233`). Cálculo da base força `autorizado=False` e publica o alerta junto (`motor_calculo_v2.py:3393–3397,2094–2096`). O caminho autorizado antes pulava o alerta (`motor_calculo_v2.py:2074`). Aval para mudar o relato após o sim [nao verificado]. A próxima volta toca o motor nessa separação e na guarda da dobra.
- **Regen, 2.** A linha exata passa antes da divergência de hash (`test_regen_previsto_exato_orm.py:81–88`). Hash depende de `repr` do datetime (`lavrar_dias_pagos.py:76–80`, `regen_exportada.py:164–178`). Relação com `FakeDatetime` vazado precisa de isolamento [nao verificado]. A regra exige igualdade entre projeção e gravado e preservação do formato histórico (`app/docs/BACKLOG.md:1531`).
- **Prova da volta 9.** Contagem por PK, dia e competência permanece testada por janelas reais, incluindo borda e troca (`test_par_pelo_turno_v6_volta9.py:135–179`), e a volta 18 cobre vigências em ambas as ordens e uma única apropriação de 240 minutos (`test_par_pelo_turno_v6_volta18.py:76–119`). Forma exata do dublê removido [nao verificado].

_3440 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
