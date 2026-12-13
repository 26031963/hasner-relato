# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 17:45** · publicado em **13/12/2026 17:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 17:45 · sessao 325f5a2a1509 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar mypy, selo do calendário e suíte integral | onde: app/ponto/tests/test_par_pelo_turno_he_c39.py:33

A sonda registrou 56 consultas no calendário, com teto 55. O `SELECT` de `DecisaoHE` e os dois comandos do savepoint vinham da leitura que `calcular_mes` disparava na entrada. Apliquei a D1 da he_c39 ao instante da foto, que o v5.2 descreve como o início do cálculo. Agora a primeira pergunta carrega a foto e a apuração seguinte começa com o estado limpo. Uma falha passa pelo mesmo savepoint e gera um aviso por dia consultado. O teto continua 55. [x_diagnostico.txt:5, x_contrato_v5_2.md:9, app/ponto/motor_calculo_v2.py:1630, app/ponto/motor_calculo_v2.py:1651, app/ponto/motor_calculo_v2.py:2621, app/core/tests/test_selo_performance.py:257]

**Censo.** O outro leitor em produção é `_dia_sem_previsto_fora_da_janela`, que verifica o mapa na guarda do feriado depois de perguntar pelo dia. Também há leituras diretas nos testes de feriado, herança e falha de consulta. O arquivo de mutantes contém a guarda como texto. [app/ponto/motor_calculo_v2.py:1737, app/ponto/motor_calculo_v2.py:1768, app/ponto/tests/test_feriado_um_juiz_porta.py:859, app/ponto/tests/test_ramo2_heranca_vao.py:114, app/ponto/tests/test_feriado_l097_c11.py:139, app/ponto/tests/test_feriado_l097_c11.py:185, app/ponto/tests/test_feriado_l097_c11.py:193, app/ponto/tests/feriado_um_juiz_mutantes.py:471]

**Tipagem e catracas.** `ultima_por_tipo` recebeu `dict[str, datetime.datetime]` e `marcas_julgadas` recebeu `set[tuple[str, int] | None]`. O medidor encontrou 8 pareadores e 52 derivações de dia, nos limites registrados, com A1/A2 em 5/13 e B1/B2 em 49/169. A composição ficou em 63. Entraram `copiar_batida_para_parear` e `identidade_da_batida`, saíram `folgas_do_periodo` e `_geometria_do_plantao`. Em `A2_menos_A1` entraram `segmentos_do_motor` e `reler`. [app/ponto/motor_calculo_v2.py:1071, app/ponto/adaptador_motor.py:87, app/core/tests/test_medida_turno_do_par.py:138, app/core/tests/test_medida_turno_do_par.py:140, app/core/tests/test_medida_turno_do_par.py:330]

**RED local.** Na base, os três testes novos falharam porque houve uma consulta sem pergunta, o primeiro dia recebeu 240 em vez de 270 minutos, e a consulta com falha ocorreu antes da primeira pergunta. Na cópia curada, passaram 52 testes em memória com interfaces do Django simuladas, incluindo os três novos, as catracas e as regressões do feriado. Mypy nesta cópia, contagem SQL do calendário, rollback em banco e suíte integral ficam [nao verificado]. [app/ponto/tests/test_par_pelo_turno_he_c39.py:23, app/ponto/tests/test_par_pelo_turno_he_c39.py:38, app/ponto/tests/test_par_pelo_turno_he_c39.py:55, app/ponto/tests/test_par_pelo_turno_he_c39.py:86, app/core/tests/test_medida_turno_do_par.py:49, app/ponto/tests/test_feriado_l097_c11.py:185]

**Mutantes.** Cada trecho abaixo é um patch independente para `git apply` a partir da raiz da cópia. Os três passaram em `git apply --check` e produziram, em memória, respectivamente uma consulta sem pergunta, duas consultas na mesma apuração e quatro avisos para dois dias. [app/ponto/tests/test_par_pelo_turno_he_c39.py:38, app/ponto/tests/test_par_pelo_turno_he_c39.py:54, app/ponto/tests/test_par_pelo_turno_he_c39.py:90]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2628,6 +2628,7 @@
         self._he_decisoes_lidas = False
         self._falha_decisoes_he = None
         self._dias_decisao_he_desconhecida.clear()
+        self._carregar_decisoes_he()
         # O89: a partir daqui o motor trabalha na COPIA, nunca na lista do chamador.
         batidas = batidas_apuraveis(None, batidas=self._copia_de_trabalho(batidas))
         resultado = ResultadoMes(colaborador_id=colaborador_id or 0)
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1649,7 +1649,7 @@
             colaborador_id=colaborador_id).only('data', 'estado')}
 
     def _decisao_he_no_dia(self, dia):
-        if self._he_decisoes is None and self._falha_decisoes_he is None:
+        if self._falha_decisoes_he is None:
             self._carregar_decisoes_he()
         if self._falha_decisoes_he:
             if dia not in self._dias_decisao_he_desconhecida:
```

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1652,7 +1652,7 @@
         if self._he_decisoes is None and self._falha_decisoes_he is None:
             self._carregar_decisoes_he()
         if self._falha_decisoes_he:
-            if dia not in self._dias_decisao_he_desconhecida:
+            if self._falha_decisoes_he is not None:
                 self._dias_decisao_he_desconhecida.add(dia)
                 cid = getattr(self, '_colab_do_calculo', None) or getattr(
                     getattr(self, '_ec', None), 'colaborador_id', None)
```

O mutante das catracas restaura os registros da base. `git diff -R HEAD -- app/core/tests/test_medida_turno_do_par.py | git apply` aplica essa reversão, que derrubou as duas catracas em memória. O mutante de tipagem restaura as duas inicializações sem anotação. O patch abaixo passou em `git apply --check`. Seu RED no mypy fica [nao verificado] nesta cópia. [app/core/tests/test_medida_turno_do_par.py:515, app/core/tests/test_medida_turno_do_par.py:639, x_diagnostico.txt:1]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -1068,7 +1068,7 @@
 
         batidas.sort(key=lambda b: (localizar(b.timestamp), identidade_da_batida(b)))
         limpas = []
-        ultima_por_tipo: dict[str, datetime.datetime] = {}
+        ultima_por_tipo = {}
         ultimas_antes_do_instante = {}
         tipo_oposto = {'E': 'S', 'S': 'E'}
         instante_anterior = None
--- a/app/ponto/adaptador_motor.py
+++ b/app/ponto/adaptador_motor.py
@@ -84,7 +84,7 @@
     vistos = set()
     envelopes_registrados = set()
     envelopes_com_blocos = []
-    marcas_julgadas: set[tuple[str, int] | None] = set()
+    marcas_julgadas = set()
     avisadas = set()
 
     def registrar(par, turno, intervalo):
```

## 13/12 17:44 · sessao 118a4c629a28 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: retirar as descrições manuais dos 138 IDs | onde: app/docs/LEIS.md:469

**1. Regra.** Basta o ID literal no bloco cabível, com a seta quando houver remissão a lei. A lei viva e o aval dispensam resumo do corte e histórico de alterações. Na parte anterior às inclusões, a cópia mostra ID puro (`RESPOSTAS-1711-1005`), descrição e substituição (`SIMPLIFICA-V3-2211-1726`), seta simples (`AUTORIZACAO-PREVIA` → L-008) e seta por item (`PLANO-PADROES`, i e ii). `app/docs/LEIS.md:54`, `app/docs/LEIS.md:215`, `app/docs/LEIS.md:225`, `app/docs/LEIS.md:539`, `app/docs/LEIS.md:554`, `app/docs/CORTES.md:3`, `x_aval.txt:1`

**2. Pelo 7b, um bloqueio e três itens de fila.** O bloqueio é a informação incorreta introduzida nesta volta. As três omissões dizem respeito ao histórico de remissões. `CLAUDE.md:162`, `x_verif_m6.md:5`

- **TRAVA-E-SITIO — fila.** A linha aponta para o texto original. A troca da ordem da trava e a revogação da reserva de cota estão registradas. `app/docs/LEIS.md:456`, `app/docs/BACKLOG.md:887`
- **POUSOS-CONDICIONAIS e complemento 1 — fila.** As linhas remetem ao que os cortes registraram. A correção da condição 3 e a exigência de suíte própria do LOTE7 na VM constam do complemento 2. `app/docs/LEIS.md:459`, `app/docs/LEIS.md:460`, `app/docs/CORTES.json:1855`
- **O10-D — bloqueio.** A m6 afirma que o aval de pouso está no corte. O corte autoriza construir e exige um `!` posterior de escala para pousar. `app/docs/LEIS.md:469`, `app/docs/CORTES.json:1921`
- **E3-V10-QUAL-MAIN — fila.** A seta para L-129 continua correta. A linha remete às condições originais. A releitura da condição 1 e a retirada da trava da condição 4 constam dos cortes seguintes. `app/docs/LEIS.md:151`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1533`

**3. REDUZIR ESCOPO.** O mesmo arquivo passou de dois bloqueios para quatro no laudo. Continuar custa revisar resumos e sucessores corte a corte. Reduzir custa uma conferência das 138 entradas e perde atalhos de leitura. Redesenhar custa alterar e provar outro formato ou selo. A redução cabe no aval e usa formatos existentes. `CLAUDE.md:212`, `x_verif_m5.md:1`, `x_verif_m6.md:1`, `x_aval.txt:1`, `app/docs/LEIS.md:225`

**4. Forma exata.** Use `` - `<ID literal>` `` para cada ID do `CORTES.json` ausente dos dois blocos do índice na base `96ad814d3`. As setas desses IDs entram na regra. Preserve a seta, o destino e o seletor de item, quando houver. Retire só a descrição manual. A composição exata do conjunto na base Git está [nao verificado]. `app/docs/RELATO.md:3`, `bin/tests/test_leis_indice.sh:37`, `app/docs/LEIS.md:537`, `x_aval.txt:1`

**5. Próxima verificação.** Cobrar os 138 IDs no bloco correto, setas e itens fiéis, diff restrito a essas entradas e os três selos verdes na main. Dispensar resumos, atalhos de implementação e menção a cortes posteriores. O selo do índice passou na cópia. Main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:44`, `bin/tests/test_leis_indice.sh:92`, `x_aval.txt:1`

## 13/12 17:43 · sessao ab713d3ab77c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: contar abertos nas duas listas e dar PK à fixture B22 | onde: app/ponto/tests/test_o280_bateria_da_lei.py:175

### 1. Batidas, escala e resposta do juiz

A fixture usa a N12, escala 12×36 noturna, com marcos de **19:00–07:00**, intervalo previsto de **01:00–02:00** e **660 min previstos**. A âncora é 01/08/2026. A busca começa em 01/09 e, pela fase do vínculo sem foto de folga, encontra **D = 02/09/2026**, dia de trabalho, e **D+1 = 03/09/2026**, folga. `app/ponto/tests/test_o280_bateria_da_lei.py:1119–1123` · `app/ponto/tests/test_o280_bateria_da_lei.py:1213–1225` · `app/escala/models.py:1291–1303`

| Marca da fixture | Resposta do juiz |
|---|---|
| `id=1`, **E 19:00 em D** | Entrada do turno de D, pareada com a marca 2. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:231–235` · `app/ponto/turnos.py:1441–1458` |
| `id=2`, **S 07:00 em D+1** | Saída do mesmo turno, atribuído a D. Fecha **720 min**, sem pausa julgada. O motor indeniza **60 min** de intervalo. `app/ponto/turnos.py:297–320` · `app/ponto/turnos.py:1502–1505` · `app/ponto/motor_calculo_v2.py:3233–3240` |
| `id=3`, **E 07:05 em D+1** | Entrada de outro turno, **aberto em D+1**, sem saída. O adaptador publica a pergunta “Entrada sem saída em 03/09 07:05.” em `anomalias`. `app/ponto/turnos.py:1508–1509` · `app/ponto/adaptador_motor.py:99–115` |

### 2. Listas antes e depois da releitura

- **Janela de D.** O par 1–2 entra em `periodos`, com 720 min trabalhados e 60 indenizados. O aberto 3 fica fora da janela pela guarda do fim. `periodos_ft` fica vazia. `app/ponto/motor_calculo_v2.py:2852–2876` · `app/ponto/motor_calculo_v2.py:2913–2939`
- **Janela de D+1.** O par 1–2 fica fora pela guarda do início. O aberto 3 conserva o dia do juiz porque a herança exige que o candidato tenha saída. O 12×36 publica `turno_aberto=True` e zero minutos. O vínculo responde folga, então o ramo de `:2913` marca `folga_trabalhada=True` e o `append` de `:2937` põe o aberto em `periodos_ft`. `periodos` fica vazia. A pergunta já está em `anomalias`, lista própria. `app/ponto/motor_calculo_v2.py:2717` · `app/ponto/motor_calculo_v2.py:2782–2788` · `app/ponto/motor_calculo_v2.py:2852–2871` · `app/ponto/motor_calculo_v2.py:2913–2939` · `app/ponto/motor_calculo_v2.py:3214–3221`
- **Depois de `reler`.** As listas conservam os mesmos períodos. A releitura percorre ambas e, ao encontrar o aberto de D+1, soma **1** em `censo.abertos` e segue adiante. `leitura()` conta abertos só em `periodos` e devolve **`(0, 0, 0.0)`**, contra **`(1, 0, 0)`** na asserção. `app/ponto/tests/test_o280_bateria_da_lei.py:4471–4478` · `app/ponto/calculador/periodo.py:615–622` · `app/ponto/calculador/periodo.py:653–655` · `app/ponto/calculador/periodo.py:847` · `app/ponto/tests/test_o280_bateria_da_lei.py:165–177` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:251–257`

### 3. Regra e primeiro desvio

A **L-088** manda tratar o furo como pergunta em aberto. A **L-115** só dá papel de saída à última batida pela posição quando há **pausa fechada antes dela**. Aqui o intervalo é previsto no cadastro e não foi batido. A E de 07:05 segue aberta. Pelo **R3**, o dia conserva a soma dos pares fechados: **720 em D** e **zero em D+1**, com um aberto em D+1. O corte **RAZAO-FT-0412-0840** manda expressamente contar abertos em `periodos` **e** `periodos_ft`. O primeiro desvio que produz o vermelho é a contagem da bateria em `:175`, que já dá zero antes da releitura. `app/docs/LEIS.md:122` · `app/docs/LEIS.md:158` · `app/docs/PROMPTS.md:376–377` · `app/docs/PROMPTS.md:3477` · `app/ponto/tests/test_o280_bateria_da_lei.py:175`

Há um segundo defeito encoberto pela primeira asserção. `_B` fornece `.id`, enquanto a asserção seguinte lê `b[-1].pk` e o adaptador preenche `batida_id` pelo `pk`. Na fixture atual, acessar `.pk` levanta `AttributeError` e a pergunta sai com `batida_id=None`. Com `pk=id` na fixture B22, a pergunta sai com **`(03/09/2026, 3)`**. `app/ponto/tests/test_o280_bateria_da_lei.py:105–123` · `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256–257` · `app/ponto/adaptador_motor.py:108–115`

### 4. Onde cabe a cura e o que compartilha o caminho

A cura mínima cabe em **`test_o280_bateria_da_lei.py:175`**, contando abertos nas duas listas, e em **`test_o287_leg2_absurdos_do_esmeril.py:234–235`**, dando PK às marcas do B22. O mesmo leitor atende B19, B23, B32, B-O271b e B-O276. A propriedade `ResultadoMes.turnos_abertos` repete a contagem incompleta. O escritor mensal e o espelho já entregam as duas listas ao juiz do dia aberto, e a prova de tela/PDF injeta um aberto em FT e cobra **1**. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:204–228` · `app/ponto/tests/test_o280_bateria_da_lei.py:2700` · `app/ponto/tests/test_o280_bateria_da_lei.py:2715` · `app/ponto/motor_calculo_v2.py:427–429` · `app/ponto/services/fechamento.py:1282–1288` · `app/ponto/services/espelho.py:357–369` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:333–356`

O ramo de classificação também recebe **FT fechada**, como B32 e C26. Mover abertos para `periodos` mudaria quem entra no crédito de trechos fechados do dia aberto e no laço de DSR. **F3b** passa pela mesma releitura com uma FT **fechada** e cobra outra coisa: zerar campos residuais de HE. Já **C24** exige preservar **540 min de dobra autorizada** em FT. A correção da contagem do B22 preserva esses caminhos. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222–228` · `app/ponto/tests/test_par_pelo_turno_he_c26.py:119–137` · `app/ponto/motor_calculo_v2.py:2961–2965` · `app/ponto/motor_calculo_v2.py:3018–3020` · `app/ponto/tests/test_o280_bateria_da_lei.py:4355–4376` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:109–129`

### 5. Main `07659dc8a`

**O B22 antigo passa na sonda com o gabarito antigo. A exigência atual de um aberto em D+1 falha na main por outro caminho.** O juiz também dá a E de 07:05 a D+1. O motor antigo, porém, aplica a herança de **5 min** mesmo ao candidato sem saída e muda o dia do aberto para D. Na janela de D, os dois períodos caem em `periodos`, com **1 aberto, 720 trabalhados e 60 indenizados**, exatamente o que o teste antigo cobrava. Na janela isolada de D+1, a guarda descarta os dois períodos por estarem atribuídos a D. A pergunta do adaptador ainda traz D+1. A releitura mantém as listas. `07659dc8a:app/ponto/motor_calculo_v2.py:2660–2691` · `07659dc8a:app/ponto/motor_calculo_v2.py:2713–2716` · `07659dc8a:app/ponto/motor_calculo_v2.py:2776–2778` · `07659dc8a:app/ponto/adaptador_motor.py:72–80` · `07659dc8a:app/ponto/calculador/periodo.py:609–615` · `07659dc8a:app/ponto/calculador/periodo.py:647–649` · `07659dc8a:app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209–214` · `07659dc8a:app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245–250`

Executei em Python `-B`, em memória e sem gravar arquivos, o juiz, o motor, `reler` e `leitura` nas duas cópias, com cadastro equivalente e consultas substituídas por entradas em memória. Na cópia atual, repeti a sonda contando as duas listas e dando `pk=id` às marcas. As asserções de D, D+1 e do ID 3 passaram nessa sonda. Suíte integral, reprodução por porta de produção e efeito em dinheiro gravado ficam [nao verificado]. O B22 segue como vermelho da bateria, na fila indicada pela triagem. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:245–257` · `x_triagem_he_c35.md:17` · `x_emenda_v3.txt:1`

## 13/12 17:42 · sessao c07f2ea53d58 · - · - · origem=Ronald (tmux)

O contador da bateria perde o aberto em `leitura`, que só conta `periodos`. A releitura passa pelas duas listas e conta o aberto no censo, sem trocar o recipiente. A gravação mensal e o espelho também leem as duas listas pelo juiz do dia aberto. [app/ponto/tests/test_o280_bateria_da_lei.py:165]( /home/ronald/codex_ws/70f0081206ec0b7128ebf13abe25af6c282c8dd1/app/ponto/tests/test_o280_bateria_da_lei.py:165) · `app/ponto/calculador/periodo.py:615`, `app/ponto/calculador/periodo.py:653`, `app/ponto/services/fechamento.py:1282`, `app/ponto/services/espelho.py:357`

A correção mínima da contagem cabe em `app/ponto/tests/test_o280_bateria_da_lei.py:175`. A fixture do B22 também precisa expor `pk=id` localmente para que a asserção seguinte receba a identidade 3. `_B` só oferece `id`, a asserção acessa `.pk` e o adaptador preenche `batida_id` pelo `pk`. Trocar a asserção isoladamente para `.id` perde a anomalia no filtro. `app/ponto/tests/test_o280_bateria_da_lei.py:105`, `app/ponto/tests/test_o280_bateria_da_lei.py:117`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:234`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:256`, `app/ponto/adaptador_motor.py:112`

A classificação do motor atende também aos pares fechados em folga de B32, E6 e C26. Mover os abertos de FT para `periodos` também muda os candidatos ao crédito parcial e ao DSR. F3b percorre a mesma releitura como FT fechada e trata de campos monetários residuais. A prova C24 da c35 exige que os 540 de HE autorizada sobrevivam em FT. `app/ponto/motor_calculo_v2.py:2913`, `app/ponto/motor_calculo_v2.py:2962`, `app/ponto/motor_calculo_v2.py:3019`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222`, `app/ponto/tests/test_par_pelo_turno_he_c28.py:145`, `app/ponto/tests/test_par_pelo_turno_he_c26.py:119`, `app/ponto/calculador/periodo.py:784`, `app/ponto/calculador/periodo.py:826`, `app/ponto/tests/test_o280_bateria_da_lei.py:4355`, `app/ponto/tests/test_par_pelo_turno_he_c35.py:109`

Executei em memória `_B`, `_bats`, `leitura` e `dia_aberto_descontada_a_sobra`, carregados por AST em Python 3 `-B`, com um aberto sintético de zero minutos em FT. A bateria devolveu `(0, 0, 0.0)`, o juiz devolveu um aberto e acessar `.pk` levantou `AttributeError`. O efeito na execução integral e em produção permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:105`, `app/ponto/tests/test_o280_bateria_da_lei.py:117`, `app/ponto/tests/test_o280_bateria_da_lei.py:165`, `app/ponto/juiz_dia_aberto.py:12`

## 13/12 17:41 · sessao 9116e53eb365 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir as remissões de pouso e trava | onde: app/docs/LEIS.md:456

**BLOQUEIA**

- `TRAVA-E-SITIO-1911` remete às ordens antigas de trava e cota. O corte seguinte substitui o item 2 e revoga a reserva do item 3. `app/docs/LEIS.md:456`, `app/docs/CORTES.json:1823`, `app/docs/BACKLOG.md:887`
- `POUSOS-CONDICIONAIS` e seu primeiro complemento remetem às condições originais. O segundo complemento corrige a condição 3 e exige suíte própria na VM para o LOTE7. `app/docs/LEIS.md:459`, `app/docs/LEIS.md:460`, `app/docs/CORTES.json:1855`
- `O10-D-CONSTROI-NA-VAGA` diz que o aval de pouso está no corte. O corte libera a construção e exige um `!` posterior para pousar. `app/docs/LEIS.md:469`, `app/docs/CORTES.json:1921`
- `E3-V10-QUAL-MAIN` remete às condições originais como regra de pouso. O complemento relê a condição 1, e o aval seguinte retira o bloqueio da condição 4. `app/docs/LEIS.md:574`, `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1526`, `app/docs/CORTES.json:1533`

**FILA**

- `EXCECAO-NOMINAL-7` pode identificar o estado da cura como histórico e citar o substituto do item 2. `app/docs/LEIS.md:464`, `app/docs/CORTES.json:1884`, `app/docs/CORTES.json:1914`
- `APPLY-DXG-PASSIVO-11` perdeu a menção explícita ao aval na descrição. O BACKLOG registra o aval recebido e a parada na porta. `app/docs/LEIS.md:507`, `app/docs/BACKLOG.md:2606`
- Saíram atalhos do índice, inclusive o da skill de vagas Codex e o de `_portas_da_tarefa` em `LU-01`. A separação dos tetos segue documentada na skill, e a decisão do residual segue no corte. `x_diff_m6.txt:2`, `app/docs/LEIS.md:491`, `.claude/skills/codex-e-agentes/SKILL.md:47`, `app/docs/LEIS.md:420`, `app/docs/CORTES.json:1540`

Conferi **71/71**. As 14 redações literais batem, inclusive os dois bloqueios anteriores. Reconstruí o blob anterior com o diff e conferi os dois blobs. IDs, ordem, números e texto das 101 leis foram preservados. `x_diff_m6.txt:2`, `x_laco_m5.md:10`, `x_laco_m5.md:27`, `app/docs/LEIS.md:404`

O selo lê os IDs do índice. `relato` publica o arquivo inteiro. PROTEGE e inventário leem a tabela. O disjuntor usa o nome do anexo. `bin/tests/test_leis_indice.sh:37`, `bin/relato.sh:232`, `bin/tests/test_lei_protege_sitio.sh:49`, `app/folha/tests/_inventario_bateria.py:139`, `bin/disjuntor.py:2995`

Os três selos passaram na cópia. Commit indicado, main, produção, avais disponíveis só por caminho e RED do construtor [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`

## 13/12 17:37 · sessao c4da3947250f · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o sítio da decisão no DESENHO | onde: app/chamados/models.py:3712

1. `app/chamados/models.py:3700` identifica a colisão. A linha `3701` encaminha as vias de identidade sem colisão para outra porta. A decisão citada no aval está em `3712–3714`, que recusa o carimbo com `RECUSA_SEM_LASTRO` se a lâmpada do próprio marco não retornar `True`. A âncora fica fora dessa guarda (`app/chamados/models.py:3708–3709`, `x_aval.txt:1–2`).
2. A **4a** manda a pergunta ler a lâmpada da célula por marco. O aval D2 já exige `fato_do_marco_no_espelho`, e o código mantém a pergunta viva diante de colisão sem essa prova. A regra do DESENHO confere (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`, `app/docs/LEIS.md:97`, `app/docs/PROMPTS.md:2161`, `app/chamados/models.py:3712–3714`).
3. Fora a referência errada, o aval é compatível com a lei lida e preserva a fila vigente. A soltura vale só para `e10c9ea563dce40e300bdd19aff9404bf7ac2dde`, junção da c58 sobre a TELA `9782c400f`. Se a junção mudar, o roteiro recusa o pouso. A nova árvore precisa de novo opus final e inteira verde antes do merge e do deploy (`x_aval.txt:1`, `app/docs/BACKLOG.md:2006`, `x_fatos.txt:2–3`, `x_laudo_c58b.md:3–6`, `x_laudo_c58b.md:14–15`).

**Outros achados**

- A soltura pelo `DESENHO` direto não grava vínculo de árvore no B3. A comparação do índice é a trava descrita no roteiro. Registro efetivo da soltura e inteira verde da junção em produção: [nao verificado] (`bin/disjuntor.py:1903–1918`, `x_fatos.txt:3`, `x_laudo_c58b.md:15–16`).
- Dois textos ainda descrevem colisão como terminal sem a ressalva da lâmpada (`app/chamados/services/validacao.py:260`, `app/chamados/catalogo/recusa.py:28`).

## 13/12 17:36 · sessao 9101d923ce10 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: achado | proximo: Code confere o RED e a suite, depois opus verifica | onde: app/docs/LEIS.md:404

Apliquei as **14 redações literais** e corrigi **57 remissões adicionais**, sendo 6 setas numeradas e 51 descrições. Conferi **138 de 138** entradas acrescentadas em relação a `24802d48a` contra os registros inteiros de `CORTES.json`. Das 124 entradas de D2, 67 dispensaram alteração. Os 138 IDs, a ordem e as 101 linhas de lei numeradas foram preservados. Só `app/docs/LEIS.md` mudou na cópia. `app/docs/LEIS.md:59`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:581`

As sete setas excluídas por D1 ficaram como estavam na referência local, com o número da lei e sem qualificador. Os avais mencionados apenas por caminho em `CORTES.json`, o estado da main atual e produção ficam [nao verificado]. `app/docs/LEIS.md:530`, `app/docs/LEIS.md:536`, `app/docs/CORTES.json:1494`, `app/docs/CORTES.json:1931`

**RED-CERTO na cópia.** Antes da edição, a prova em memória rejeitou 71 de 71 redações anteriores. Depois, aceitou as 71 novas. O mutante restaurou, uma linha por vez, a redação do hash-base, reinstalando o ponteiro antigo, removendo o qualificador da seta ou restaurando a descrição parcial. As 71 restaurações foram rejeitadas. A prova ficou em memória para manter a entrega em um arquivo. `app/docs/LEIS.md:402`, `app/docs/LEIS.md:404`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:581`

Os três selos passaram na cópia. `test_leis_indice` contou 101 leis, `test_inventario_gerador` passou 30 casos e `test_mapa_juizes` encontrou 78 referências em 6 famílias. A certificação fica com o Code e o opus. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`

### 14 trocas literais de D1

| Linha | Motivo | Corte |
|---|---|---|
| `app/docs/LEIS.md:404` | O corte reúne o recebimento sem comprovante e a correção do texto. | `app/docs/CORTES.json:1417` |
| `app/docs/LEIS.md:406` | O corte reúne a fração de 14 dias, a correção do template e a conferência do mínimo nas demais frações. | `app/docs/CORTES.json:1431` |
| `app/docs/LEIS.md:420` | O corte reúne dono admin, chamado e rota para o residual `decidir`. | `app/docs/CORTES.json:1536` |
| `app/docs/LEIS.md:421` | O corte registra o efeito de histórico e `None` sobre dono e porta. | `app/docs/CORTES.json:1543` |
| `app/docs/LEIS.md:424` | O corte institui o balde da Folha e substitui o mapeamento O261. | `app/docs/CORTES.json:1564` |
| `app/docs/LEIS.md:425` | A partição do app cobre uma cláusula. O corte também destina a resposta sem texto à cura no escritor. | `app/docs/CORTES.json:1571` |
| `app/docs/LEIS.md:426` | O corte registra qual porta a rota do dono deve alcançar. | `app/docs/CORTES.json:1578` |
| `app/docs/LEIS.md:428` | O corte registra a identificação por episódio e o efeito da foto fora do prazo. | `app/docs/CORTES.json:1592` |
| `app/docs/LEIS.md:440` | O corte explicita o reinício e o registro de cada recobrança. | `app/docs/CORTES.json:1676` |
| `app/docs/LEIS.md:452` | O corte reúne a leitura do status, o escritor único e a distinção antes do encerramento. | `app/docs/CORTES.json:1774` |
| `app/docs/LEIS.md:479` | O corte define a extensão do botão à proposta do proponente. | `app/docs/CORTES.json:1994` |
| `app/docs/LEIS.md:524` | O corte registra a entrada imediata, a aplicação a novas obras e as duas exceções de transição. | `app/docs/CORTES.json:2601` |
| `app/docs/LEIS.md:528` | A L-002 dá o lastro. O corte determina a chamada do cartório ao juiz. | `app/docs/CORTES.json:1987` |
| `app/docs/LEIS.md:529` | A L-002 dá o lastro. O corte define a semântica de GPS, os leitores e o escopo da migração. | `app/docs/CORTES.json:1788` |

### 57 correções encontradas em D2

| Linha | Motivo | Corte |
|---|---|---|
| `app/docs/LEIS.md:402` | A sucessão cobre a medida do predicado. A declaração e a pergunta vigente estão no corte. | `app/docs/CORTES.json:1403` |
| `app/docs/LEIS.md:410` | O sucessor retira o horário. As guardas do aval original estão no corte. | `app/docs/CORTES.json:1459` |
| `app/docs/LEIS.md:411` | Além do responsável, o corte define registro, prova e andamento da fila. | `app/docs/CORTES.json:1466` |
| `app/docs/LEIS.md:412` | O aval dos seis hashes inclui o push e a cura do hook. | `app/docs/CORTES.json:1473` |
| `app/docs/LEIS.md:413` | A suspensão também exige registro e medição para E3-RESTO-R2. | `app/docs/CORTES.json:1480` |
| `app/docs/LEIS.md:414` | O limite ao template vem com relato e guarda da cura. | `app/docs/CORTES.json:1487` |
| `app/docs/LEIS.md:415` | A substituição trata de P13/P14/P19. O corte indica o aval para os demais termos. | `app/docs/CORTES.json:1494` |
| `app/docs/LEIS.md:416` | A liberação de B3 inclui parada se o opus reprovar. | `app/docs/CORTES.json:1501` |
| `app/docs/LEIS.md:417` | A suite e o opus vêm com parada em caso de reprovação. | `app/docs/CORTES.json:1508` |
| `app/docs/LEIS.md:418` | O sucessor substitui o item 2. O corte conserva os demais itens. | `app/docs/CORTES.json:1522` |
| `app/docs/LEIS.md:432` | A direção B também define o que é futuro e suas exceções. | `app/docs/CORTES.json:1620` |
| `app/docs/LEIS.md:433` | A remoção com trilha depende de medição e aval próprio para retroativo. | `app/docs/CORTES.json:1627` |
| `app/docs/LEIS.md:441` | O encerramento das voltas também define guarda, matriz e efeito na fila. | `app/docs/CORTES.json:1690` |
| `app/docs/LEIS.md:443` | O estacionamento define os insumos da F1, sua posição na fila e o estado do B3. | `app/docs/CORTES.json:1704` |
| `app/docs/LEIS.md:444` | As condições de restart vêm com roteiro e prazo de três horas. | `app/docs/CORTES.json:1711` |
| `app/docs/LEIS.md:445` | A exceção também disciplina selo, histórico e conduta pós-HOOKMSG. | `app/docs/CORTES.json:1718` |
| `app/docs/LEIS.md:446` | A declaração e a forma em lote vêm com a migração do C6 e provas. | `app/docs/CORTES.json:1725` |
| `app/docs/LEIS.md:447` | A migração dos emissores também envolve predicado, supra e guardas. | `app/docs/CORTES.json:1732` |
| `app/docs/LEIS.md:448` | A unidade do corte anterior dá origem ao juiz. Predicado, leitores e selos estão neste corte. | `app/docs/CORTES.json:1739` |
| `app/docs/LEIS.md:455` | O registro das oito respostas vem com regras dos REDs e ordem de pouso. | `app/docs/CORTES.json:1802` |
| `app/docs/LEIS.md:456` | O brief da BUG-PAR recebe sítio e RED. As prioridades de trava e cota estão no corte. | `app/docs/CORTES.json:1810` |
| `app/docs/LEIS.md:457` | Os sucessores tratam da rota de aceite. O corte guarda a regra de uso e medição original. | `app/docs/CORTES.json:1818`, `app/docs/PROMPTS.md:2853`, `app/docs/PROMPTS.md:3435` |
| `app/docs/LEIS.md:458` | A dependência mais restritiva é uma cláusula. Há outros critérios de RED e decisões sobre posto e app. | `app/docs/CORTES.json:1826` |
| `app/docs/LEIS.md:459` | O corte também manda fazer o handoff e registra guardas próprias por lote. | `app/docs/CORTES.json:1834` |
| `app/docs/LEIS.md:460` | A ordem vem com condições de comboio e comparação entre VM e pista. | `app/docs/CORTES.json:1842` |
| `app/docs/LEIS.md:461` | O registro do juiz vem com provas de pouso, correção de condição e conduta para bloqueios. | `app/docs/CORTES.json:1850` |
| `app/docs/LEIS.md:462` | Os itens 1–3 pedem leitura além do registro. O item 4 tem condições e posição na fila. | `app/docs/CORTES.json:1858` |
| `app/docs/LEIS.md:463` | O pagamento registrado também exige cadastro em tela, trilha e medição. | `app/docs/CORTES.json:1874` |
| `app/docs/LEIS.md:464` | A exceção de um hash vem com selo e guarda do histórico. O registro também informa o estado da cura. | `app/docs/CORTES.json:1882` |
| `app/docs/LEIS.md:465` | A autoridade de `em_rollout` vem com tela, migração do vigia e guardas. | `app/docs/CORTES.json:1889` |
| `app/docs/LEIS.md:466` | A extensão a cinco fatias preserva a ordem e exige reconferência. | `app/docs/CORTES.json:1896` |
| `app/docs/LEIS.md:467` | A antecipação das leituras vem com medição e limite de tentativas da sonda. | `app/docs/CORTES.json:1903` |
| `app/docs/LEIS.md:468` | O corte também fixa os controles do RED e destina a cura do hook ao pré-desenho. | `app/docs/CORTES.json:1910` |
| `app/docs/LEIS.md:469` | O aval de construção inclui cruzamento de arquivos, provas e aval de pouso. | `app/docs/CORTES.json:1917` |
| `app/docs/LEIS.md:471` | O sucessor cobre os itens 2–4. O corte indica o aval para o restante. | `app/docs/CORTES.json:1931`, `app/docs/PROMPTS.md:2460` |
| `app/docs/LEIS.md:472` | A descrição nomeava o ensaio e a auditoria. O roteiro está no aval indicado. | `app/docs/CORTES.json:1938`, `app/docs/PROMPTS.md:2461` |
| `app/docs/LEIS.md:473` | A rota é a do pré-opus da espinha. Os itens 1, 2, 4 e 5 seguem pelo aval indicado. | `app/docs/CORTES.json:1945`, `app/docs/PROMPTS.md:2462` |
| `app/docs/LEIS.md:474` | Série, contador e folha são os assuntos. As decisões estão no aval indicado. | `app/docs/CORTES.json:1952`, `app/docs/PROMPTS.md:2463` |
| `app/docs/LEIS.md:481` | A janela também restringe quais pousos ficam suspensos. | `app/docs/CORTES.json:2015` |
| `app/docs/LEIS.md:482` | O ato fixa executor e horário, além da competência. | `app/docs/CORTES.json:2022` |
| `app/docs/LEIS.md:483` | A espera é do pouso. O corte determina que a preparação prossiga. | `app/docs/CORTES.json:2029` |
| `app/docs/LEIS.md:491` | O corte histórico fixa 1 opus e 3 Codex. A ordem citada trata do teto de opus. | `app/docs/CORTES.json:2225`, `app/docs/PROMPTS.md:3243` |
| `app/docs/LEIS.md:496` | O corte fixa a leitura do estado anterior ao ato e o destino da opção B. | `app/docs/CORTES.json:2353` |
| `app/docs/LEIS.md:499` | A reordenação vem com caso de prova e condição para o teto de jornada. | `app/docs/CORTES.json:2377` |
| `app/docs/LEIS.md:502` | O aval posterior substitui integralmente o limite da v5. | `app/docs/CORTES.json:2401`, `app/docs/PROMPTS.md:2853` |
| `app/docs/LEIS.md:504` | Além do censo de F6 e de M1, o corte aceita a leitura de M2. | `app/docs/CORTES.json:2417` |
| `app/docs/LEIS.md:506` | A via escolhida vem com guardas, migration e provas. | `app/docs/CORTES.json:2433` |
| `app/docs/LEIS.md:507` | O registro decide a prevalência da hora declarada e documenta o impedimento do apply. | `app/docs/CORTES.json:2449` |
| `app/docs/LEIS.md:517` | A retomada vem com ordem, pousos autorizados e prova do despacho. | `app/docs/CORTES.json:2545` |
| `app/docs/LEIS.md:521` | A limpeza é condicionada a censo de leitores, guardas e aceite. | `app/docs/CORTES.json:2577` |
| `app/docs/LEIS.md:522` | A retirada e o fechamento da cura vêm com lista de sítios, guardas e aceite. | `app/docs/CORTES.json:2585` |
| `app/docs/LEIS.md:574` | A L-129 registra dono e fio único. As condições de pouso estão no corte. | `app/docs/LEIS.md:151`, `app/docs/CORTES.json:1515` |
| `app/docs/LEIS.md:576` | A L-002 dá lastro ao juiz único. Porta, leitores e RED são específicos deste corte. | `app/docs/LEIS.md:60`, `app/docs/CORTES.json:1767` |
| `app/docs/LEIS.md:577` | A L-130 dá lastro à regra da resposta. O corte registra o nascimento do juiz e identifica a face SQL. | `app/docs/LEIS.md:153`, `app/docs/CORTES.json:1866` |
| `app/docs/LEIS.md:579` | A L-097 dá lastro à janela de HE. O corte fixa escopo da âncora, guardas e provas. | `app/docs/LEIS.md:117`, `app/docs/CORTES.json:2441` |
| `app/docs/LEIS.md:580` | A L-002 dá lastro ao juiz único. A classificação das sobras e seus leitores estão no corte. | `app/docs/LEIS.md:60`, `app/docs/CORTES.json:2481` |
| `app/docs/LEIS.md:581` | A L-002 dá lastro ao juiz único. O predicado do dia aberto descontada a sobra e seus leitores estão no corte. | `app/docs/LEIS.md:60`, `app/docs/CORTES.json:2489` |

## 13/12 17:29 · sessao c7dce332667f · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: vermelho | proximo: reduzir as remissões ao que cada destino sustenta | onde: app/docs/LEIS.md:404

1. **Regra.** O índice exige uma entrada por corte e origem fiel. A remissão ao próprio corte basta quando ele contém a decisão. Um destino apresentado como regra inteira precisa cobrir todas as cláusulas. Se uma `L-NNN` dá só o lastro, a linha deve explicitar isso. O aval autoriza editar o índice dos 138 IDs e preserva o texto das leis. O selo confere presença e estrutura. `app/docs/LEIS.md:3`, `app/docs/LEIS.md:140`, `app/docs/CORTES.md:3`, `app/docs/BACKLOG.md:899`, `x_aval.txt:1`, `bin/tests/test_leis_indice.sh:34`, `bin/tests/test_leis_indice.sh:65`, `x_verif_m5.md:5`

2. **REDUZIR ESCOPO.** Os bloqueios passaram de 1 para 2 no mesmo arquivo. **Continuar** com ponteiros de implementação preserva o atalho para o código, mas custa conferir cláusula por cláusula e deixa de fora o que o ponteiro omite. **Reduzir** custa revisar só as remissões abaixo e abre mão dos atalhos de implementação. **Redesenhar** custa mudar e provar o formato ou o selo, deixando a entrega imediata dependente de outro trabalho. A redução cabe no aval e mantém os 138 IDs. `CLAUDE.md:212`, `x_verif_m4.md:1`, `x_verif_m5.md:1`, `x_aval.txt:1`

3. **Texto exato das 12 remissões a substituir.** `app/docs/LEIS.md:404`, `app/docs/LEIS.md:524`, `app/docs/CORTES.md:534`, `app/docs/CORTES.md:536`

```markdown
- `RESPOSTAS-COERENCIA-1.1` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `RESPOSTAS-COERENCIA-1.3` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-01` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-02` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-05` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-06` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-07` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-09` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `LU-21` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `E3-STATUS-JUIZ (ADR 0002 D4)` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `END-L1-1800` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
- `PETREA-CODEX-JA-1212-0950` (regra escrita no proprio corte; sem L-NNN pela MORATORIA-DE-LEI)
```

4. **Fora dos 32.** Li as entradas de 106 IDs e confrontei as 11 setas numeradas com seus destinos. Nove setas dão lastro parcial. Por exemplo, L-130 trata da resposta, enquanto `CORTE-RESSUSCITAR-TEM-DONO` decide também quem recebe a pergunta e quando ela vai ao DP. As duas setas para L-131 e L-132 já declaram o item. A conferência cláusula por cláusula das demais entradas fica [nao verificado]. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:538`, `app/docs/LEIS.md:153`, `app/docs/CORTES.md:606`

```markdown
- `DST-L2-1800` -> **L-002** (lastro; decisao especifica no proprio corte)
- `JUIZ-TEM-GPS-NASCE` -> **L-002** (lastro; decisao especifica no proprio corte)
- `COMPLEMENTO-1-CORTE-U163-NO-K6` -> **L-092** (lastro; decisao especifica no proprio corte)
- `CORTE-U163-NO-K6` -> **L-092** (lastro; decisao especifica no proprio corte)
- `CORTE-BUG-PAR-FORA163` -> **L-092** (lastro; decisao especifica no proprio corte)
- `F5-L1-VALE-L130-1811` -> **L-130** (lastro; decisao especifica no proprio corte)
- `CORTE-RESSUSCITAR-TEM-DONO` -> **L-130** (lastro da resposta; dono e destino no proprio corte)
- `RESPOSTAS-1711-1050` -> **L-130** (lastro da ressuscitacao; demais decisoes no proprio corte)
- `CORTE-F2-RESSUSCITAR-GRAVA-ATO` -> **L-130** (lastro da resposta; ato e guardas no proprio corte)
```

5. **Fecho.** O próximo verificador deve cobrar os 138 IDs preservados, textos e numeração de lei intactos e cada remissão conferida contra o corte inteiro. Destino parcial deve declarar seu alcance e apontar para o corte. O pronto da obra exige os três selos verdes na main. Hash Git, main e produção [nao verificado]. `bin/tests/test_leis_indice.sh:42`, `x_verif_m5.md:15`, `x_aval.txt:1`

## 13/12 17:25 · sessao dd16e58ea193 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: remeter os dois cortes de coerência ao próprio texto | onde: app/docs/LEIS.md:404

**BLOQUEIA**

- `RESPOSTAS-COERENCIA-1.1`: `estado_inicial` cobre o recebimento sem anexo. O corte também manda corrigir o texto do modelo, que ainda diz que o lançamento é recusado. `app/docs/LEIS.md:404`, `app/docs/CORTES.json:1421`, `app/ponto/services/ausencia.py:926`, `app/ponto/models.py:587`
- `RESPOSTAS-COERENCIA-1.3`: `violacoes_de_fracionamento` cobre a regra dos 14 dias. O corte também manda corrigir o aviso da tela, cuja redação já foi ajustada no template. A remissão cobre só o predicado. `app/docs/LEIS.md:406`, `app/docs/CORTES.json:1435`, `app/ferias/models.py:264`, `app/templates/ferias/agendar.html:10`

**FILA**

- O leitor do selo aceitou `LU-15` dentro de comentário no teste em memória. `bin/tests/test_leis_indice.sh:37`
- Reproduzi em memória a segunda âncora HTML sem aspas ignorada e a pergunta duplicada da FILA reduzida à última ocorrência. Existência de produtor atual [nao verificado]. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`

**Conferido.** `LU-15` e `LEI-RESOLVER-COM-PERGUNTA-ABERTA` foram curados. Abri os 12 destinos mantidos e encontrei as duas remissões parciais acima. As 20 trocas retiraram endereços de código, alguns ausentes do próprio corte, como `folga_trabalhada_no_6x1` e `escopo_host`. As decisões seguem nos cortes. `app/docs/LEIS.md:404`, `app/docs/LEIS.md:524`, `app/docs/LEIS.md:434`, `app/docs/LEIS.md:492`, `app/docs/CORTES.json:2005`, `app/docs/CORTES.json:2571`

Os blobs do diff conferem. IDs, textos, números e ordem foram preservados. O selo passou com 101 leis e continua conferindo a presença dos IDs e a estrutura da tabela. `app/docs/LEIS.md:397`, `bin/tests/test_leis_indice.sh:37`, `bin/tests/test_leis_indice.sh:65`

O `relato` publica o arquivo inteiro. O selo de proteção e o inventário leem a tabela de leis. O disjuntor controla o anexo pelo nome. `bin/relato.sh:232`, `bin/tests/test_lei_protege_sitio.sh:49`, `app/folha/tests/_inventario_bateria.py:139`, `bin/disjuntor.py:2995`

Main, produção, demais selos e o RED do construtor [nao verificado].

## 13/12 17:21 · sessao d932dbfa67c9 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e os mutantes, depois opus verificar | onde: app/docs/LEIS.md:434

Das 32 entradas do anexo, 20 passaram a remeter ao próprio corte no formato de `CORTE-CADERNO-1330-3-DONO-DO-DIA`, e 12 conservaram a referência original. O diff tem apenas essas 20 substituições. Todos os IDs, textos e números de lei foram preservados. Entrega sem commit. [app/docs/LEIS.md:397](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-171700/app/docs/LEIS.md:397), [app/docs/LEIS.md:487](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-171700/app/docs/LEIS.md:487) [nao verificado]

### Censo das 32 entradas

| Linha | ID | Veredito e motivo |
|---|---|---|
| `app/docs/LEIS.md:397` | `PROPORCAO-POR-RISCO` | **Próprio corte.** `main` classifica o diff e rejeita B indevida. O corte também determina a sequência de verificações e o smoke. `bin/selo_proporcao.py:163`, `app/docs/CORTES.json:1372` |
| `app/docs/LEIS.md:398` | `PROPORCAO-POR-RISCO-B3-RESPOSTA` | **Próprio corte.** `motivo_b` classifica um caminho com a lista recebida. O corte exige que todos os arquivos da obra passem e condiciona a ampliação da lista a novo corte. `bin/selo_proporcao.py:110`, `bin/selo_proporcao.py:151`, `app/docs/CORTES.json:1379` |
| `app/docs/LEIS.md:399` | `PROPORCAO-POR-RISCO-DOCS-E-PWA` | **Próprio corte.** `motivo_b` aplica listas recebidas. O corte nomeia a inclusão de `app/docs/*.md` e as três exceções de PWA. `bin/selo_proporcao.py:110`, `app/docs/CORTES.json:1386` |
| `app/docs/LEIS.md:403` | `O168-JUIZ-DO-VEREDITO` | **Próprio corte.** O método lista respostas sem veredito. O corte também determina que o CSF use esse predicado para decidir sobre o pai ou destino seguro. `app/chamados/models.py:2022`, `app/ponto/supra_juiz.py:728`, `app/docs/CORTES.json:1414` |
| `app/docs/LEIS.md:404` | `RESPOSTAS-COERENCIA-1.1` | **Mantém.** `estado_inicial` recebe ausência sem anexo em `aguardando_documento` quando o tipo exige o comprovante. `app/ponto/services/ausencia.py:926`, `app/docs/CORTES.json:1421` |
| `app/docs/LEIS.md:405` | `RESPOSTAS-COERENCIA-1.2` | **Próprio corte.** `vencendo` só aceita períodos adquiridos na janela. A classe `vencido` e sua exibição separada também fazem parte do corte. `app/ferias/models.py:255`, `app/ferias/views.py:37`, `app/docs/CORTES.json:1428` |
| `app/docs/LEIS.md:406` | `RESPOSTAS-COERENCIA-1.3` | **Mantém.** O juiz cobra uma fração de pelo menos 14 dias pelo máximo da lista. As demais frações entram na contagem, sem mínimo individual nesse predicado. `app/ferias/models.py:251`, `app/ferias/models.py:264`, `app/docs/CORTES.json:1435` |
| `app/docs/LEIS.md:419` | `E3-V10-DEGRAU-DONO-E-PORTA` | **Próprio corte.** `_portas_da_tarefa` escolhe dono e rota a partir de ações e ofertas já apuradas. O corte também fixa o juiz do vencimento e manda contar os dias sem porta. `app/chamados/services/tarefa_do_dia.py:790`, `app/docs/CORTES.json:1533` |
| `app/docs/LEIS.md:420` | `LU-01` | **Mantém.** `_portas_da_tarefa` seleciona a porta do chamado e publica o dono do residual `decidir` pela escada de verbos. `app/chamados/services/tarefa_do_dia.py:839`, `app/chamados/services/tarefa_do_dia.py:864`, `app/chamados/juizes.py:1917`, `app/docs/CORTES.json:1540` |
| `app/docs/LEIS.md:421` | `LU-02` | **Mantém.** Residuais históricos ou `None` ficam fora da seleção. Sem outra ação alcançável, a rota fica vazia. `app/chamados/services/verbos.py:18`, `app/chamados/services/tarefa_do_dia.py:833`, `app/docs/CORTES.json:1547` |
| `app/docs/LEIS.md:422` | `LU-03` | **Próprio corte.** A função publica a ação direta do admin como porta. O corte também manda o vigia ler o juiz para preencher seus baldes. `app/chamados/services/tarefa_do_dia.py:852`, `app/chamados/services/vigia_fio.py:644`, `app/docs/CORTES.json:1554` |
| `app/docs/LEIS.md:424` | `LU-05` | **Mantém.** `DONO_DO_FIO` põe `ninguem` no balde próprio `sem_acao_disponivel` da Folha. `app/folha/retrato_folha.py:228`, `app/docs/CORTES.json:1568` |
| `app/docs/LEIS.md:425` | `LU-06` | **Mantém.** O corte nomeia `particao_do_app` como regra única e remete a cura de resposta sem texto a outro corte. A partição lê o juiz da resposta. `app/chamados/services/pergunta_no_app.py:106`, `app/docs/CORTES.json:1575` |
| `app/docs/LEIS.md:426` | `LU-07` | **Mantém.** `_portas_da_tarefa` publica `porta_app` quando o dono é o colaborador. `app/chamados/services/tarefa_do_dia.py:844`, `app/docs/CORTES.json:1582` |
| `app/docs/LEIS.md:428` | `LU-09` | **Mantém.** O fluxo seleciona a pergunta pela `batida_origem` e trata a foto mesmo fora do prazo. `app/api/foto_recebida.py:38`, `app/api/foto_recebida.py:99`, `app/docs/CORTES.json:1596` |
| `app/docs/LEIS.md:434` | `LU-15` | **Próprio corte.** `q_dos_fatos` filtra perguntas por motivo, data e marco. O corte define a identidade do chamado pela chave do catálogo e pelo dia do fato. `app/chamados/models.py:3283`, `app/docs/CORTES.json:1638` |
| `app/docs/LEIS.md:440` | `LU-21` | **Mantém.** `recobrar_questionario` renova o prazo do chamado e registra a recobrança na auditoria. `app/chamados/services/disputa_emissao.py:1872`, `app/chamados/services/disputa_emissao.py:1889`, `app/docs/CORTES.json:1680` |
| `app/docs/LEIS.md:449` | `GRADE-FOLGA-JUIZ (GRADE-v5)` | **Próprio corte.** O predicado julga uma folga candidata. O corte também fixa o universo da pessoa e nomeia o juiz que seleciona a folga do dia. `app/ponto/precedencia.py:206`, `app/ponto/precedencia.py:212`, `app/docs/CORTES.json:1750` |
| `app/docs/LEIS.md:450` | `VETO-EC-NONE + JUIZ-MOTIVO-DO-VETO` | **Próprio corte.** `motivo_do_veto` devolve a razão do veto. O corte abrange cinco módulos, o efeito de cadastro e a passagem do ato humano com trilha. `app/ponto/services/furos_vetados.py:30`, `app/docs/CORTES.json:1757` |
| `app/docs/LEIS.md:452` | `E3-STATUS-JUIZ (ADR 0002 D4)` | **Mantém.** `status_do_dia_lavrado` delega ao mesmo juiz em lote a decisão entre o estado lavrado e o anterior ao encerramento. `app/ponto/status_dia.py:201`, `app/docs/CORTES.json:1778` |
| `app/docs/LEIS.md:453` | `FIO-E0-V4 (FIO-COM-ASSENTO-E0)` | **Próprio corte.** `tarefa_do_dia` responde por ações, donos e portas. O corte também condiciona a existência do juiz à retirada certificada dos cinco respondedores anteriores. `app/chamados/services/tarefa_do_dia.py:1240`, `app/docs/CORTES.json:1785` |
| `app/docs/LEIS.md:479` | `END-L1-1800` | **Mantém.** `botao_da_proposta` decide a oferta a partir da proposta e do vínculo, inclusive para propostas fora da C7. `app/escala/services/cadastro_realidade.py:907`, `app/docs/CORTES.json:1998` |
| `app/docs/LEIS.md:480` | `END-L2-1800` | **Próprio corte.** O predicado identifica o 6x1 com A2 ou A8. A ação no Plano de Folgas e a supressão do botão de troca são decididas pelos consumidores. `app/escala/services/cadastro_realidade.py:795`, `app/escala/services/cadastro_realidade.py:886`, `app/escala/services/cadastro_realidade.py:922`, `app/docs/CORTES.json:2005` |
| `app/docs/LEIS.md:492` | `LEI-RESOLVER-COM-PERGUNTA-ABERTA-2311-1306` | **Próprio corte.** `veredito_celula` executa o ato sob trava. O calendário decide a oferta do botão, que também faz parte do corte. `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`, `app/docs/CORTES.json:2326` |
| `app/docs/LEIS.md:500` | `RESPOSTA-LEI-C20-PURO-2311-1450` | **Próprio corte.** A função confere a trava e relê o dono. O corte também muda o que o C20 consulta e situa a entrega depois da F5. `app/chamados/services/trava_do_colaborador.py:87`, `app/chamados/juizes.py:1174`, `app/docs/CORTES.json:2390` |
| `app/docs/LEIS.md:508` | `PARCIAL-BORDA-V2-2511` | **Próprio corte.** A função julga a borda da batida real pela direção. O corte também preserva a regra inclusiva do marco previsto e determina o uso do juiz pelo suprajuiz. `app/ponto/turnos.py:2743`, `app/docs/CORTES.json:2459` |
| `app/docs/LEIS.md:511` | `FOLGA-ALCANCA-O-DIA-0312-0950` | **Próprio corte.** `alterar_folga` é uma das portas. O corte abrange também `lancar_folga`, o DIFF antes da gravação e a decisão por competência. `app/escala/folgas.py:318`, `app/escala/folgas.py:422`, `app/docs/CORTES.json:2499` |
| `app/docs/LEIS.md:513` | `ESPELHO-ONLINE-0312-1810` | **Próprio corte.** O skill registra a premissa da folha on-line e os efeitos para o DP. O corte também decide três aplicações concretas, incluindo aviso e trilha no caso 8. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`, `app/docs/CORTES.json:2515` |
| `app/docs/LEIS.md:514` | `TELA-JUIZ-DESTINO-0312-2200` | **Próprio corte.** `destino_volta` valida o destino. O corte também manda todas as portas de volta e a ponte WebView consultarem o juiz. `app/core/respostas.py:80`, `app/core/views.py:1231`, `app/api/views.py:3007`, `app/docs/CORTES.json:2522` |
| `app/docs/LEIS.md:520` | `SELO-SO-QUANDO-MUDA-1212-0840` | **Próprio corte.** `escopo_host` decide o alcance da bateria intermediária. O corte também fixa a bateria completa no pouso e manda retirar a segunda execução do disjuntor. `bin/suite_impacto.py:199`, `app/docs/CORTES.json:2571` |
| `app/docs/LEIS.md:523` | `PETREA-CODEX-1212-0945` | **Próprio corte.** A cláusula atual incorpora a antecipação da reescrita pelo aval das 09:50. O prazo original das 09:45 fica registrado no próprio corte. `CLAUDE.md:293`, `CLAUDE.md:303`, `app/docs/CORTES.json:2595`, `app/docs/CORTES.json:2603` |
| `app/docs/LEIS.md:524` | `PETREA-CODEX-JA-1212-0950` | **Mantém.** A cláusula declara vigência imediata, aplica o marco de abertura das obras e cita DIETA-CODEX e HOOK-STOP-9G no rito anterior. `CLAUDE.md:297`, `CLAUDE.md:303`, `app/docs/CORTES.json:2603` |

### RED e verificações locais

- A checagem em memória acusou as 20 remissões na base e passou com a edição. Cada mutante restaurou, em uma cópia em memória, a antiga remissão `regra viva em ...` de uma única linha, preservando seu ID e as outras 19 correções. Cada mutante fez a checagem acusar exatamente a linha restaurada. Não há arquivo de teste novo na cópia. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:434`, `app/docs/LEIS.md:492`, `app/docs/LEIS.md:523`
- Passaram na cópia `test_leis_indice`, `test_inventario_gerador` (28 + 2 testes) e `test_mapa_juizes`. O selo do índice verifica os IDs e por isso também passou na base. `bin/tests/test_leis_indice.sh:34`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`
- Certificação pelo Code e pelo opus, execução na main e dados de produção [nao verificado].

## 13/12 17:11 · sessao fb1d0d4cdc4c · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte com Django e conferir os REDs pendentes | onde: app/chamados/veredito_lavrado.py:90

Ajustei somente os 14 arquivos de teste do brief. Os 377 métodos de teste foram preservados e os 14 arquivos compilam. O recorte direto sem banco passou com três testes. A suíte integral, os casos com banco e o Ruff ficam [nao verificado]. A rodada mais ampla encontrou `ModuleNotFoundError` para `django.db`. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:67` · `app/chamados/veredito_lavrado.py:90` · `app/core/tests/test_contract_esmeril.py:22`

| Bloco | Prova anterior → prova ajustada | Mutante |
|---|---|---|
| **D1 · col476 e folga 5a, 6 e K6** | A prévia e a guarda partiam de emissão sem conferência. As fixtures usam o escritor de teste existente para criar pedido concluído e carimbo da mesma tentativa, com versão reconhecida e lista vazia. A prévia ainda identifica o TXT vigente. A guarda ainda cobra o acervo intacto. `app/folha/tests/test_raiz_disputa_col476.py:281` · `app/escala/tests/test_folga_alcanca_o_dia.py:159` · `app/escala/tests/test_folga_alcanca_o_dia.py:241` · `app/escala/tests/test_folga_alcanca_o_dia.py:304` · `app/folha/porta_export.py:985` | Omitir a conferência volta à recusa antes do `create`, conforme a he_c35. `x_vermelhos_c35.txt:1` · `app/folha/models.py:179` |
| **D2 · ordem e carimbo** | A prova da view procurava a montagem no corpo antigo. Agora executa os caminhos de recusa e liberação até a delegação. A prova do carimbo segue o delegado e cobra os abertos gravados nos dois sentidos e a presença de registro. `app/folha/tests/test_porta_do_export.py:613` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14` · `app/folha/views.py:136` · `app/folha/views.py:202` | Em memória, ignorar a recusa, ler os abertos da apuração ou admitir colaborador sem registro derrubou as provas. `app/folha/views.py:137` · `app/folha/views.py:205` · `app/folha/views.py:225` |
| **D3 · C13** | As provas exigiam que a falha da sombra subisse. Agora cobram registro da falha de alimentação ou escrita, rollback da sombra e preservação do mensal e da lavra `motor`. A falha do motor ainda propaga e desfaz a revisão. `app/ponto/tests/test_feriado_um_juiz.py:152` · `app/ponto/tests/test_feriado_um_juiz.py:259` · `app/ponto/tests/test_feriado_um_juiz.py:619` · `app/ponto/services/fechamento.py:1520` · `x_aval.txt:1` | Fazer a falha da sombra voltar a propagar, remover seu savepoint ou retirar o rollback do motor. Execução [nao verificado]. |
| **D4 · E9** | A foto esperava zero e um campo de aviso. Agora cobra `dias=None` e `datas=None` na foto e o colaborador sem dia julgado em `par_nao_medido`, ao lado de outro apto. `app/ponto/tests/test_par_pelo_turno_he_c28.py:182` · `app/folha/retrato_folha.py:1245` · `app/folha/porta_export.py:590` · `app/docs/LEIS.md:61` | Converter ausência em zero ou descartar o aviso sem data. Execução [nao verificado]. |
| **D5 · calendário** | O dublê devolvia nenhuma candidata. A fixture liga a produtora real e cobra 15 minutos riscados, zero sem risco e uma apuração. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:67` · `app/colaboradores/services/calendario.py:518` · `app/docs/LEIS.md:117` | Riscar sem recorte publicado ou informar 14 minutos derrubou a prova em memória. `app/colaboradores/services/calendario.py:760` |
| **D6 · col129** | A fixture antiga esperava `BATIDA` para E07/S17. Agora cobra o par fechado de 600 minutos, teto de 480 e C9. O caso da porta inclui E22 órfã e cobra somente a regularização. A geometria foi verificada com o juiz em memória. `app/ponto/tests/test_col129_teto_vira_lista.py:209` · `app/ponto/tests/test_col129_teto_vira_lista.py:223` · `app/ponto/turnos.py:1613` · `app/ponto/management/commands/e6_oraculo.py:198` | Suprimir C9 no par fechado ou devolver o wizard ao dono `BATIDA`. Execução pela lista [nao verificado]. `app/escala/services/cadastro_realidade.py:813` |
| **D7 · B27** | B27c rotulava por `pk` e falhava antes da conta. Agora usa `id` e mantém as 24 ordens, 540 minutos e pausa de 60. B-B27 volta a registrar o caso por `self.confere`, com as asserções de geometria e perguntas preservadas. `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:378` · `app/ponto/tests/test_o280_bateria_da_lei.py:4957` · `app/docs/LEIS.md:159` | Apagar o registro acusou `['B-B27']` na matriz extraída. Restaurar `b.pk` reproduz o erro descrito na he_c35. `app/ponto/tests/test_o280_bateria_da_lei.py:1084` · `x_vermelhos_c35.txt:1` |
| **D8 · Ruff** | As oito referências de laço agora são vinculadas nas funções e o import sem uso saiu. `app/ponto/tests/test_par_pelo_turno_he_c28.py:115` · `app/ponto/tests/test_par_pelo_turno_he_c29.py:83` · `app/ponto/tests/test_par_pelo_turno_p17.py:66` · `app/ponto/tests/test_par_pelo_turno_he_c35.py:15` | Restaurar as capturas livres e o import reintroduz os diagnósticos esperados `B023` e `F401`. Ruff [nao verificado]. `x_vermelhos_c35.txt:1` |
| **D9 · Partido** | Comparei com o corpo de hash `1ab73f3c…`. O Partido continua agrupando pelo dia julgado, consultando a pausa julgada por identidade, entregando o vão sem gozo à partição e lendo a cauda autorizada para HE. O único acréscimo publica a partição vazia no retorno aberto. Registrei `9014b54a…` após essa revisão. `app/ponto/motor_calculo_v2.py:3367` · `app/ponto/motor_calculo_v2.py:3409` · `app/ponto/motor_calculo_v2.py:3437` · `app/ponto/motor_calculo_v2.py:3596` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:76` | Retirar `_publicar_particao(periodo, ())` restaurou exatamente o hash anterior e derrubou o selo extraído. `app/ponto/motor_calculo_v2.py:3372` |

A certificação da suíte e dos REDs segue com o Code e o opus verificador. `app/docs/LEIS.md:149`

## 13/12 17:10 · sessao 6d29eddf42ab · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: capturar o SQL do selo do calendário e rodar o mypy no ambiente do Code | onde: app/core/tests/test_selo_performance.py:409, app/core/tests/test_contract_mypy.py:19

- **Envelope C30/E2.** O adaptador vinculava ao envelope apenas os blocos exatos da pausa. Agora vincula também o fragmento contido, pelo instante e pela identidade da marca quando a ponta coincide. O RED cobra um único crédito de **480 min com 60 min de pausa**, mais **120 min** do par distinto no mesmo dia. O mensal consome esse vínculo no veto que já existe. `app/ponto/adaptador_motor.py:67,179` · `app/ponto/motor_calculo_v2.py:2708` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:16`
- **Lâmpada B1.** Os dois montadores entregam ao construtor da coluna a ocorrência já casada. O cartório recebe `['pk', 4]` na lâmpada das **07:14**, sem novo pareamento. `app/escala/utils.py:315,663,709,830,1861` · `app/ponto/services/cartorio.py:751,764` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:40`
- **Retrato de HE.** Retirei `avisos_he_do_par` do retrato. O RED de P5 cobra **43 min** em `pontas`, que é o campo lido pela Gestão. O RED c34 cobra identidade e instante no motor e no espelho, e confere os **240 min** na Gestão. `app/ponto/services/he_pendente_lavrado.py:94` · `app/ponto/services/gestao_he.py:147,223` · `app/ponto/janela_he.py:204` · `app/ponto/services/espelho.py:419` · `app/ponto/tests/test_par_pelo_turno_he_c34.py:17` · `app/ponto/tests/test_par_pelo_turno_he_c37.py:76`

**Bloqueios restantes**

- **Calendário.** O anexo registra **56 consultas para um teto de 55**. Na sonda em memória com a entrada órfã da fixture, o mensal solicitou uma leitura de `DecisaoHE` no início e fez zero leituras por dia. Essa solicitação nasce no motor, fora dos ARQUIVOS. A atribuição da 56ª consulta a essa leitura fica [nao verificado], pois a rota não pôde rodar com Django nesta cópia. `x_vermelhos_c35.txt:2` · `app/core/tests/test_selo_performance.py:257,314,409` · `app/colaboradores/services/calendario.py:697` · `app/ponto/services/espelho.py:382` · `app/ponto/motor_calculo_v2.py:1630,1645,2629`
- **Mypy.** A tentativa com `mypy.ini` retornou `No module named mypy`. O erro de tipagem e seu arquivo de origem ficam [nao verificado]. `app/mypy.ini:4` · `app/core/tests/test_contract_mypy.py:19`

**RED-CERTO.** Em memória, com as fronteiras de Django e ORM substituídas, passaram 19 testes selecionados. Cada RED novo falhou na base e com seu mutante pelo motivo esperado: crédito extra de 120 min, identidade ausente nos dois montadores e chave adicional no retrato, respectivamente. A suíte integral e o efeito em produção ficam [nao verificado]. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_par_pelo_turno_he_c37.py:16,40,76` · `app/ponto/tests/test_par_pelo_turno_he_c30.py:242` · `app/ponto/tests/test_par_pelo_turno_he_c28.py:34` · `app/ponto/tests/test_par_pelo_turno_p5.py:10`

**Mutantes**, conferidos com `git apply --check` a partir da raiz da cópia. Cada bloco pode ser aplicado separadamente. `app/ponto/adaptador_motor.py:176` · `app/escala/utils.py:327` · `app/ponto/services/he_pendente_lavrado.py:103`

```diff
--- a/app/ponto/adaptador_motor.py
+++ b/app/ponto/adaptador_motor.py
@@ -176,11 +176,6 @@
                 continue
             if partido:
                 for par in _blocos_julgados(t, 'segunda_receita'):
-                    if par.identidade not in envelopes_registrados:
-                        for envelope in envelopes_com_blocos:
-                            if _fragmento_contido(par, envelope):
-                                periodos.envelopes_por_fragmento.setdefault(par.identidade, set()).add(
-                                    envelope.identidade)
                     if (periodos.envelopes_por_fragmento.get(par.identidade, set()) & vistos
                             or (par.identidade[1] is None and par.identidade[0] in marcas_julgadas)):
                         continue
```

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -327,10 +327,6 @@
     delta = int(round((instante - dt_prev).total_seconds() / 60.0))
     celula = {'tipo': tipo_m, 'papel': tipo_m, 'hora': instante.strftime('%H:%M'),
               'delta': delta, 'status': status_do_delta(delta), 'tipo_real': tipo_real}
-    if len(loc) > 3 and loc[3] is not None:
-        from ponto.turnos import identidade_da_batida
-
-        celula['identidade_batida'] = identidade_da_batida(loc[3])
     if publicar_instante:
         celula['instante_batida'] = instante.isoformat()
     return celula
```

```diff
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -103,6 +103,7 @@
                 'minutos': minutos_fora_do_dia(dia),
                 'pontas': [{campo: ponta.get(campo) for campo in ('hora', 'marco', 'minutos', 'sentido')}
                            for ponta in pontas],
+                'avisos_he_do_par': [dict(ponta) for ponta in pontas],
             })
     if dias:
         # O denominador da Gestão inclui todos os dias com batida na competência.
```

## 13/12 17:08 · sessao ad55b40a8fda · LOST-UPDATE-AUSENCIA · construtor · origem=Code

Implementei a c9 e registrei D1–D5 em [app/r.md](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:1). C4 e C7 usam o mesmo auxiliar, que configura `lock_timeout` de 1 s e `statement_timeout` de 6 s na conexão da thread, fecha a conexão e relança o erro ao teste. As esperas de C5 e do teste de trava já tinham limites, detalhados no relato. [Auxiliar](/home/ronald/wt-codex-lost-update-ausencia-125715/app/ponto/tests/test_lost_update_ausencia.py:46) · [Censo](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:9) [nao verificado]

O teste com conexão simulada passou com a c9 e falhou com o auxiliar antigo de C7. Os dois mutantes removem, separadamente, o `SET lock_timeout` e o `SET statement_timeout`. Ambos falharam na asserção que exige os dois comandos antes do ato. [Teste](/home/ronald/wt-codex-lost-update-ausencia-125715/app/ponto/tests/test_lost_update_ausencia.py:62) · [Resultado local](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:18) [nao verificado]

O Ruff retornou 127 porque o executável não estava disponível. O `55P03` do mutante 07 no PostgreSQL e a certificação RED-CERTO seguem [nao verificado]. [Pendências](/home/ronald/wt-codex-lost-update-ausencia-125715/app/r.md:19)

## 13/12 17:04 · sessao 648042968655 · LOST-UPDATE-AUSENCIA · leitura · origem=Code

RESUMO: achado | proximo: registrar complemento em MEDIR | onde: app/docs/BACKLOG.md:2658

**1. Dono.** `PISTA-CERTIFICA-POUSO` já prevê “fila com teto de tempo e cancelamento”. A classe entra como complemento dessa linha. `app/docs/BACKLOG.md:2658`

> | PISTA-CERTIFICA-POUSO | 11/12 16:49 ENTRADA-DE-OBRA: MEDIR; instrumento REGISTRADO + CENSO em curso (aval PISTA-CERTIFICA-POUSO 16/11 15:4x); contrato PISTA-2 nao muda; construcao so com aval novo citando o censo; padrao=n/a (instrumento); rota da pre-opus da espinha + leitura da trava entram aqui (C1 PISTA-VOLTOU 17/11 08:4x) | 3 pecas: imagem por DIGEST da VM a cada job; fila com teto de tempo e cancelamento; paridade digest+hash da arvore no inicio (falha fechada). Selo: MEDIDA-SUITE com hash e digest; contador pista 24 h. | censo FEITO 16/11: paridade parcial; faltam as 3 pecas; scripts da pista nao lidos (comando para Ronald no censo:17); construcao so com aval novo | ../logs/AVAIS-1515/pista_certifica_pouso_1611.txt | 16/11 |

**2. Já faz?** `suite.sh` deixa a duração pós-aceite sem teto no cliente. Os 30 min limitam a estimativa de fila, os 60 s limitam a chamada `pede`, e após o aceite `espera` só tem keepalive de SSH. `pista_certifica.sh` recebe o log e o recibo ao final e valida as provas. O teto no lançador remoto fica **[nao verificado]**. `bin/suite.sh:429`, `bin/suite.sh:547`, `bin/suite.sh:589`, `bin/suite.sh:670`, `bin/suite.sh:690`, `bin/suite.sh:716`, `bin/suite.sh:792`, `bin/pista_certifica.sh:29–36`, `bin/pista_certifica.sh:48–79`

**3. Quanto afeta.** Filtrei os recibos pelo campo `inicio`, de 06/12/2026 17:00 a 13/12/2026 17:00, e contei por host. Para cada recibo, comparei `fim − inicio` com `3.600 s`, usando `>` estrito. Nenhum passou de 1 h, então a lista de `(id, duração, rc)` fica vazia. `x_recibos.txt:110–2417` [nao verificado]

| Host | Com recibo | Mais de 1 h | Pedidos sem recibo |
|---|---:|---:|---:|
| `pista` | 403 | 0 | 16 |
| `pista3` | 1.904 | 0 | 23 |
| `?` | 1 | 0 | — |
| **Total** | **2.308** | **0** | **39** |

Para os pedidos sem recibo, usei o horário do ID para filtrar o aceite. Dos 39, **38 têm duração e desfecho [nao verificado]**. O outro é `1213153711_afa94a85`, da `pista3`, informado à parte como cancelado. A conta pelos horários informados é **16:58 − 15:37 = 81 min**. São **0 casos acima de 1 h com recibo + 1 cancelamento informado à parte**. O `rc`, o tempo efetivo de ocupação da vaga e a causa ficam **[nao verificado]**. `x_pedidos.txt:2–40`, `x_pedidos.txt:29`, `x_recibos.txt:110–2417`

**4. Cabe na origem?** Se a causa for espera por lock SQL, cabe `SET LOCAL lock_timeout` no próprio teste, como já se faz na cópia. Para avisar, dá para usar o `rodando desde` do `estado` que a rota já consulta. Para garantir a liberação da vaga, o teto precisa atuar no lançador remoto, com cancelamento e recibo. A causa deste caso e o suporte do lançador a esse teto ficam **[nao verificado]**. `app/chamados/tests/test_e4c_f5_plantio_concorrente.py:42–45`, `bin/suite.sh:501–509`, `bin/suite.sh:540–542`, `app/docs/BACKLOG.md:2658`

| PISTA-CERTIFICA-POUSO | MEDIR, complemento. 0/2.308 recibos >1 h, 1 cancelado à parte (81 min). Usar `estado` para aviso por idade, confirmar a causa e medir o teto no lançador. Pronto quando a expiração liberar a vaga e gerar recibo. `app/docs/BACKLOG.md:2658`, `x_recibos.txt:110–2417`, `x_pedidos.txt:29` |

## 13/12 17:02 · sessao 1861542efefb · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: verde | proximo: construir c9 e refazer o recorte_c8 | onde: x_brief_c9.md:21 [nao verificado]

1. **Aval.** A PARADA 6(a) só preaprova cancelar job de volta superada. Este job exigia a ordem específica de `x_aval.txt:2`. Nos trechos lidos, não encontrei conflito com lei ou outro aval. Há precedente de ordem específica para cancelar job pendurado e refazer o teste com limite. `.claude/skills/paradas-e-avais/SKILL.md:52`, `app/docs/PROMPTS.md:3481`, `CLAUDE.md:24`.

2. **Teste.** A leitura aponta `test_cron_escalona_duas_vencidas_quando_a_primeira_muda_de_empresa` pela causa do brief. O mutante trava o Colaborador antes de chegar ao gancho da Empresa. O `UPDATE` da outra conexão espera essa linha, e `result(timeout=12)` expira sem encerrar a thread que o executor aguarda. A identidade do teste na execução cancelada fica [nao verificado]. `x_brief_c9.md:8`, `x_c7.py.txt:51`, `x_c7.py.txt:195`, `app/chamados/models.py:3202`, `x_fatos.txt:61`.

   Nos outros casos dos quatro anexos, não encontrei espera de trava sem limite com o mutante 07. C4 já tem limites de 1 s para trava e 6 s por comando. C5 tem 8 s por comando e esperas de `Event` de até 12 s. `trava` tem 6 s por comando e esperas de `Event` de até 8 s. Os outros usos do auxiliar em C7 chamam `pg_terminate_backend` com 5 s de espera. `x_c4.py.txt:24`, `x_c5.py.txt:60`, `x_c5.py.txt:79`, `x_c5.py.txt:159`, `x_trava.py.txt:47`, `x_trava.py.txt:62`, `x_c7.py.txt:67`.

3. **Brief.** A cura fica nos testes da própria obra. O auxiliar leva o limite à conexão que disputa a trava e reaproveita os prazos já usados em C4. O recorte continua sendo a etapa seguinte exigida pelo aval. `x_brief_c9.md:6`, `x_brief_c9.md:21`, `x_c4.py.txt:28`, `x_aval.txt:3`. [nao verificado]

**À parte**

- Dono e contagem de jobs acima de 1 h nos últimos sete dias [nao verificado]. `x_aval.txt:4`.

## 13/12 17:01 · sessao 2aac61c27179 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | bloqueia 11 | proximo: curar a seleção do envelope e fechar os selos, depois medir a suíte integral | onde: app/ponto/adaptador_motor.py:127

O recorte registrou **36 vermelhos em 981 testes**, com 27 falhas e 9 erros. Os 11 bloqueios contam causas agrupadas, conforme a coluna **Bloqueia**. A suíte integral verde segue exigida para o pouso. Efeito em produção, dinheiro gravado e alteração de competência exportada ficam [nao verificado]. O filtro de avisos sem data está fora desta triagem. [x_vermelhos_c35.txt:1–2, x_emenda_v3.txt:1, CLAUDE.md:164, app/relatorios/pdf_espelho.py:300]

`p/` abrevia `app/ponto/` e `f/` abrevia `app/folha/`. A origem temporal compara os blocos com a triagem da he_c32. [x_triagem_he_c32.md:1, x_vermelhos_c35.txt:2]

| Blocos | Causa e classe | O que a regra manda esperar → menor cura | Origem / bloqueia |
|---|---|---|---|
| **2 · C30 envelope, E2** | **REGRESSÃO de produção.** O adaptador vincula ao envelope só os blocos exatos derivados da pausa. O fragmento 08–10 de C30 e o 07–09 de E2 escapam do veto mensal. Produtor real da sobreposição [nao verificado]. [p/adaptador_motor.py:59,127,169, p/motor_calculo_v2.py:2708] | D4, C06b/C07 e P7 exigem um envelope de **480 min**, pausa julgada de **60** e crédito único, preservando pares distintos no dia. Corrigir o vínculo na seleção do adaptador e conferir o veto mensal. [p/tests/test_par_pelo_turno_he_c30.py:247–267, p/tests/test_par_pelo_turno_he_c28.py:38–52, app/docs/LEIS.md:159] | Dois blocos novos da causa C06b/C07 da c32. **Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · ata B1, singular e por turno** | **REGRESSÃO de produção.** Os dois montadores passam pelo alinhador que deixa a identidade fora da coluna. O cartório já copia a identidade quando ela chega. [app/escala/utils.py:315,658,705,826,1857, p/services/cartorio.py:751,764] | LEI-AKITA 2 manda transportar `['pk', 4]` na ocorrência acesa de 07:14. Levar a identidade da batida já casada ao construtor da coluna em `app/escala/utils.py`. Gravação da fixture [nao verificado]. [CLAUDE.md:14, p/tests/test_atela_pergunta_sem_par.py:269–286, p/services/cartorio.py:1378,1615,2191] | **c32**, com a perda remanescente na grade após a cura do serializador. **Sim, dúvida na ata.** [x_triagem_he_c32.md:1, x_relatorio_he_c34.md:12, x_emenda_v3.txt:1] |
| **7 · seis C5/C6 do retrato e P5** | **TESTE com formato antigo.** A igualdade integral acusa a chave adicional `avisos_he_do_par`. A Gestão lê `pontas`, e o único leitor literal encontrado da chave nova do retrato é o RED c34. Leitor dinâmico [nao verificado]. [p/services/he_pendente_lavrado.py:94–106, p/services/gestao_he.py:147,223, p/tests/test_par_pelo_turno_he_c34.py:29–34] | L-097 e os cortes da recusa exigem **240 pendentes sem pagar** nos C5/C6 e **43 pendentes** no P5. Retirar a projeção órfã em `he_pendente_lavrado.py:106` e cobrar identidade e instante no motor e no espelho no RED c34. [app/docs/LEIS.md:117,139, app/docs/PROMPTS.md:3302–3303, x_contrato_v5_2.md:33, p/tests/test_feriado_um_juiz_porta.py:1517, p/tests/test_par_pelo_turno_p5.py:40] | A chave nasceu na **c34**. Os seis já falhavam por zero dias na c32. P5 entrou agora. **Sim, órfão da volta sai no mesmo commit.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **3 · col476, folga 5a e 6/K6** | **TESTE com preparação antiga.** `registrar` é chamado sem conferência de hoje e recusa antes do `create`. [f/tests/test_raiz_disputa_col476.py:284, app/escala/tests/test_folga_alcanca_o_dia.py:158, f/models.py:179, f/porta_export.py:392–395] | Desde 11/2026, esperar recusa sem medição. Para preparar o TXT entregue, criar nas duas fixtures pedido concluído e carimbo da mesma tentativa, com versão reconhecida e `par_nao_medido=[]`. Preservar as provas de prévia e guarda da exportada. [f/porta_export.py:1493–1507, f/tests/test_porta_do_export.py:33–48, p/tests/test_par_pelo_turno_he_c30.py:70–80] | **c32. Sim, PRONTO das provas de emissão e guarda.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · ordem da view e carimbo em ambos os sentidos** | **TESTE com chamada antiga.** Um procura o `filter` no corpo antigo da view. O outro procura `with` no primeiro nível da AST. [f/tests/test_porta_do_export.py:610–617, p/tests/test_razao_sobra_c6_txt_sem_banco.py:45–62] | Cobrar a porta antes da montagem e o carimbo pelos abertos gravados nos dois sentidos. Corrigir as duas provas para seguir a delegação a `_gerar_txt_conferido` e o savepoint atual. [f/views.py:136–166,191–228, app/docs/LEIS.md:115] | **c32. Fila do instrumento.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · C13, alimentação e escrita da sombra** | **TESTE com expectativa antiga.** Ambos exigem exceção propagada da sombra após a mudança D4. [p/tests/test_feriado_um_juiz.py:152–158,247,630–635, p/services/fechamento.py:1530,1563–1585] | O aval manda registrar a falha e desfazer o savepoint da sombra, preservando mensal e lavra `motor`. Falha do motor ainda desfaz ambos. Corrigir os dois subcasos em `test_feriado_um_juiz.py`. O RED transacional de 240 min fica [nao verificado]. [x_aval.txt:1, p/services/fechamento.py:1520, p/tests/test_par_pelo_turno_he_c35.py:146] | Vermelhos **novos na c35**. **Fila do ajuste de teste.** [x_relatorio_he_c35.md:9, x_emenda_v3.txt:1] |
| **2 · C9 antecipação e pausa na cauda** | **FORA DO CONTRATO, sombra.** A alimentação usa o trabalhado ou corta na base, e a regra legada refaz a HE pelo previsto. A sombra retorna **3 h de HE100** e **0 h de HE50**, respectivamente. Insumos exatos da execução [nao verificado]. [p/calculador/alimentacao.py:165–171,612–613,641–650, p/calculador/regras.py:917–958, p/tests/test_feriado_um_juiz_porta.py:161] | L-095/L-097 e P3 cobram do motor **2 h HE50 e 2 h HE100** nos dois casos. Na raia da sombra, transportar as parcelas autorizadas em `alimentacao.py` e `regras.py`. O TXT prova transporte e bloqueio. [app/docs/LEIS.md:115,117, p/tests/test_feriado_um_juiz_porta.py:970–976,1026–1038, x_aval.txt:1] | Antecipação **c32**. Cauda já falhava na Gestão e agora chega à sombra. **Fila da sombra.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · F3b** | **FORA DO CONTRATO, releitura.** O dia só de FT pula a redistribuição e conserva `480/480/True` no período. As somas da rubrica já passaram com zero HE. [p/calculador/periodo.py:784–788,826–833, p/tests/test_o280_bateria_da_lei.py:4370–4376] | Corte de 19/09 e Súmula 146, conforme F3b, cobram **FT 480 e HE `0/0/False`** na releitura. Curar em `periodo.py`, distinguindo esse FT da dobra C9 autorizada de 540. [p/tests/test_o280_bateria_da_lei.py:4355–4365, p/tests/test_par_pelo_turno_he_c35.py:109–129] | Bloco **novo**. **Fila da releitura.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · B22** | **FORA DO CONTRATO na releitura. Causa desconhecida.** O contador só vê `periodos`. Se o aberto caiu em `periodos_ft` na rodada [nao verificado]. [p/tests/test_o280_bateria_da_lei.py:165–177, p/motor_calculo_v2.py:2913–2939] | L-088/L-115 cobram **um aberto, zero trabalhado e zero FT** no dia seguinte, com ID da marca. Rastrear juiz, resultado e releitura antes de definir o arquivo da cura. [p/tests/test_o287_leg2_absurdos_do_esmeril.py:209–214,251–257, app/docs/LEIS.md:122,158] | **c32. Fila da releitura.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · E9, cadastro zero** | **TESTE com expectativa antiga.** A foto devolve `dias=None` por falta de contagem e a montagem sequer publica a chave da asserção seguinte. [f/retrato_folha.py:1245–1275, p/tests/test_par_pelo_turno_he_c28.py:182–197] | L-003 exige **`None`** na foto. A fatia 1 cobra aviso sem data e **NÃO MEDIDO** na testemunha. Ajustar E9 em `test_par_pelo_turno_he_c28.py` e usar o RED c34 para o transporte. [app/docs/LEIS.md:61, x_contrato_v5_2.md:33, p/tests/test_par_pelo_turno_he_c34.py:57–81] | **c32. Fila da foto.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · calendário riscado** | **TESTE com fixture incompleta.** O mock de `marcar_pontas_fora` devolve `[]`, então o calendário fica sem candidata para consultar o recorte publicado. [app/chamados/tests/e3_lu3_apoio.py:116,133, app/colaboradores/services/calendario.py:518–527] | L-097 cobra **15 min riscados**, zero sem risco e uma só apuração. Ligar a produtora real ou fornecer sua candidata na fixture de `test_razao_sobra_c11_sem_banco.py`. Projeção de produção [nao verificado]. [app/docs/LEIS.md:117, p/tests/test_razao_sobra_c11_sem_banco.py:74–99, x_contrato_v5_2.md:32] | **c32. Fila da fatia 3.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · col129, dono BATIDA** | **TESTE com premissa antiga.** A fixture tem E07/S17. PAR-V6 fecha os 600 min abaixo de 26 h, sinaliza C9 acima de 480 e deixa a prova sem a órfã que sustentaria `BATIDA`. [p/tests/test_col129_teto_vira_lista.py:174,197–220, p/turnos.py:1613–1620, p/management/commands/e6_oraculo.py:98–110,198–212] | Cobrar o par fechado nessa fixture. Para provar a porta `BATIDA`, montar órfã real em `test_col129_teto_vira_lista.py` e cobrar apenas regularização. [app/docs/PROMPTS.md:1480,2852, app/docs/LEIS.md:124, app/escala/services/cadastro_realidade.py:813–825] | **c32**, causa localizada nesta leitura. **Fila do teste.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · B27c, permutações** | **TESTE com fixture incompatível.** `_B` fornece `id` e o rótulo do subteste acessa `pk` antes da conta. [p/tests/test_o280_bateria_da_lei.py:105, p/tests/test_o287_leg2_absurdos_do_esmeril.py:378–387] | P10 cobra **24 ordens, 540 trabalhados e pausa 60**. Usar `b.id` para rotular no teste. [p/tests/test_o287_leg2_absurdos_do_esmeril.py:378–387] | **c32. Fila da fixture.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · matriz B-B27** | **GERADO, catraca de cobertura.** As 24 permutações existem, mas os testes deixaram de registrar o caso declarado `B-B27` no corpo que a matriz inspeciona. [p/tests/test_o280_bateria_da_lei.py:868,1073–1085,4957–4972] | L-114 exige exercício reconhecido. Usar `self.confere('B-B27', …)` na prova existente em `test_o280_bateria_da_lei.py`, preservando as asserções de geometria e perguntas. [app/docs/LEIS.md:159, p/tests/test_o280_bateria_da_lei.py:4957–4972] | **c32. Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · desempenho do calendário** | **REGRESSÃO de desempenho. Causa desconhecida.** A rota fez **56 consultas**, teto **55**. A consulta excedente [nao verificado]. [app/core/tests/test_selo_performance.py:349–355,409–413] | C8 manda conservar o teto sem justificativa escrita. Capturar a consulta excedente na rota e corrigir sua origem, ainda [nao verificado]. [PLANO_PISCADA.md:10–14, app/colaboradores/views.py:2045] | **c32. Sim, dúvida e selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · Ruff** | **GERADO, estilo.** Oito `B023` herdados e um `F401` novo, `SEGUINTE`. [x_vermelhos_c35.txt:2, p/tests/test_par_pelo_turno_he_c35.py:15] | Esperar `rc=0`. Vincular variáveis em `test_par_pelo_turno_he_c28.py:115`, `test_par_pelo_turno_he_c29.py:84–88` e `test_par_pelo_turno_p17.py:66`. Remover o import em `test_par_pelo_turno_he_c35.py:15`. [app/core/tests/test_contract_esmeril.py:22–24] | **c32 + c35. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · mypy** | **GERADO, tipo. Causa desconhecida.** O recorte traz `rc=1` e notas, com diagnóstico cortado pelo selo. [app/core/tests/test_contract_mypy.py:19–26] | Esperar `rc=0` com a configuração vigente. Colher o erro integral e corrigir no arquivo de origem [nao verificado]. [app/core/tests/test_contract_mypy.py:19–26] | **c32. Sim, selo e dúvida.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · hash do Partido** | **GERADO, corpo congelado.** O hash de `MotorTurnoPartido` diverge do corpo registrado. [p/tests/test_ramo2b_c2u_escopo.py:76–85, p/motor_calculo_v2.py:3349] | O controle exige hash do corpo revisado, com dia julgado, pausa, vão e cauda conforme C17/L-097. Registrar o hash em `test_ramo2b_c2u_escopo.py` depois de revisar a seleção. [p/tests/test_ramo2b_c2u_escopo.py:76–85, app/docs/LEIS.md:117] | **Novo. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · composição e CLASSIFICAR** | **GERADO, catracas.** A composição medida mudou com as funções de identidade. `CLASSIFICAR` acrescenta `segmentos_do_motor` e `reler` a A2−A1. [app/core/medida_turno_do_par.py:391–400,442–453, app/core/tests/test_medida_turno_do_par.py:140,330] | Conferir o censo e registrar ambos no mesmo commit em `test_medida_turno_do_par.py`, preservando os limites oficiais. [app/core/tests/test_medida_turno_do_par.py:510–514,638–644] | **c32. Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · diagrama e mutante** | **GERADO, mapa.** As duas checagens acusam `MAPA.md`, inclusive após restaurar o mutante. Mudança exata que alterou o mapa [nao verificado]. [app/core/tests/test_selo_diagrama_do_codigo.py:44–47,85–98] | Esperar igualdade com a árvore final. Regenerar `app/docs/MAPA.md` pelo gerador oficial e conferir o selo. [app/core/management/commands/gerar_diagrama.py:858–865,920–934] | **c32. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |

**Paralelo.** Seleção, identidade da ata, retirada da chave do retrato, fixtures de emissão, provas estruturais do TXT, C13, col129, calendário riscado e matriz têm arquivos de cura distintos. Dividem arquivo os dois registros da catraca, E9 e Ruff em `test_par_pelo_turno_he_c28.py`, e B27c e a eventual adequação da fixture de B22 em `test_o287_leg2_absurdos_do_esmeril.py`. Hash, censo e mapa devem ser conferidos sobre a árvore curada. Sobreposição com mypy, a consulta extra e a origem de B22 [nao verificado]. [p/adaptador_motor.py:127, app/escala/utils.py:315, p/services/he_pendente_lavrado.py:106, f/tests/test_raiz_disputa_col476.py:284, app/escala/tests/test_folga_alcanca_o_dia.py:158, f/tests/test_porta_do_export.py:616, p/tests/test_razao_sobra_c6_txt_sem_banco.py:48, p/tests/test_feriado_um_juiz.py:633, p/tests/test_col129_teto_vira_lista.py:213, p/tests/test_razao_sobra_c11_sem_banco.py:74, p/tests/test_o280_bateria_da_lei.py:4957, app/core/tests/test_medida_turno_do_par.py:510,638, p/tests/test_par_pelo_turno_he_c28.py:115,196, p/tests/test_o287_leg2_absurdos_do_esmeril.py:256,383, p/tests/test_ramo2b_c2u_escopo.py:85, app/core/management/commands/gerar_diagrama.py:861]

## 13/12 16:59 · sessao 709ee6c264c8 · - · - · origem=Ronald (tmux)

- **2 Col129 — TESTE, herdado.** A fixture tem E07/S17, 600 min diante do teto de 480. O PAR-V6 fecha o par dentro de 26 h e carimba C9. O teste pressupõe que o teto separou a saída. `ESTRUTURA` é o resultado observado para o par fechado com duas marcas. A prova da porta `BATIDA` precisa de uma fixture com órfã real. A cura fica no teste. Fila pelo achado. [app/ponto/tests/test_col129_teto_vira_lista.py:174] [app/ponto/tests/test_col129_teto_vira_lista.py:197] [app/docs/PROMPTS.md:1480] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1462] [app/ponto/turnos.py:1617] [app/ponto/management/commands/e6_oraculo.py:104] [app/escala/services/cadastro_realidade.py:821] [nao verificado]
- **1 desempenho — selo, herdado, bloqueia.** Calendário fez 56 consultas e o teto é 55. Causa da consulta extra [nao verificado]. Capturar SQL no segundo acesso e curar na origem. [app/core/tests/test_selo_performance.py:257] [app/core/tests/test_selo_performance.py:340] [app/core/tests/test_selo_performance.py:413] [PLANO_PISCADA.md:10] [x_emenda_v3.txt:1]
- **1 Ruff — GERADO, bloqueia.** Vincular as variáveis dos oito `B023` herdados e remover o import `SEGUINTE` novo. O selo exige retorno zero. [app/ponto/tests/test_par_pelo_turno_he_c28.py:115] [app/ponto/tests/test_par_pelo_turno_he_c29.py:84] [app/ponto/tests/test_par_pelo_turno_p17.py:66] [app/ponto/tests/test_par_pelo_turno_he_c35.py:15] [app/core/tests/test_contract_esmeril.py:24]
- **1 mypy — GERADO, herdado, bloqueia.** Retorno 1, causa [nao verificado]. Obter diagnóstico completo e curar na origem, preservando o contrato de retorno zero. [app/core/tests/test_contract_mypy.py:19] [x_emenda_v3.txt:1]
- **2 composição e CLASSIFICAR — GERADO, herdado, bloqueia.** O censo lido em memória confirma que a composição perde `folgas_do_periodo` e `_geometria_do_plantao`, ganha `copiar_batida_para_parear` e `identidade_da_batida`. A2−A1 ganha `segmentos_do_motor` e `reler`. Os totais 8/52 e A1/B1 5/49 conferem. Revisar e registrar ambos no mesmo arquivo e commit. [app/core/medida_turno_do_par.py:391] [app/core/medida_turno_do_par.py:442] [app/core/tests/test_medida_turno_do_par.py:39] [app/core/tests/test_medida_turno_do_par.py:138] [app/core/tests/test_medida_turno_do_par.py:330] [app/core/tests/test_medida_turno_do_par.py:638] [nao verificado]
- **2 diagrama — GERADO, herdado, bloqueia.** Um `MAPA.md` desatualizado derruba a comparação normal e a checagem após restaurar o mutante. Regenerar pelo gerador oficial. A diferença exata [nao verificado]. [app/core/tests/test_selo_diagrama_do_codigo.py:44] [app/core/tests/test_selo_diagrama_do_codigo.py:85] [app/core/management/commands/gerar_diagrama.py:920] [bin/gerar_diagrama.py:15]

Ruff divide `test_par_pelo_turno_he_c28.py` com qualquer ajuste de prova de E2 ou E9. Composição e CLASSIFICAR dividem `test_medida_turno_do_par.py`. Diagrama tem saída própria, mas sua conferência e a do censo dependem da árvore final. [app/ponto/tests/test_par_pelo_turno_he_c28.py:52] [app/ponto/tests/test_par_pelo_turno_he_c28.py:115] [app/ponto/tests/test_par_pelo_turno_he_c28.py:196] [app/core/tests/test_medida_turno_do_par.py:140] [app/core/tests/test_medida_turno_do_par.py:330] [app/core/management/commands/gerar_diagrama.py:861] [app/core/medida_turno_do_par.py:458]

## 13/12 16:59 · sessao 09528b00e462 · - · - · origem=Ronald (tmux)

| Blocos | Causa, regra e cura |
|---:|---|
| 7 | **TESTE com formato antigo.** C5/C6 param ao comparar o retrato inteiro, e P5 para na mesma comparação. `pontas` conserva 240 ou 43 minutos e aparece a chave aditiva `avisos_he_do_par`. C5/C6 já falhavam na c32 ao receber zero dias. A divergência de formato e o vermelho de P5 aparecem nesta volta. L-097 e os cortes da recusa mandam preservar a pendência e a decisão. P9 cobra IDs na publicação do par. A projeção extra no retrato só tem leitura literal no RED novo da c34. A menor cura conforme a lista fechada é retirar essa projeção e manter a prova dos IDs no motor e no espelho. [app/ponto/services/he_pendente_lavrado.py:94–106, app/ponto/tests/test_feriado_um_juiz_porta.py:1517, app/ponto/tests/test_par_pelo_turno_p5.py:33–41, app/ponto/tests/test_par_pelo_turno_he_c34.py:29–34, app/docs/LEIS.md:117, app/docs/PROMPTS.md:3302–3303, x_contrato_v5_2.md:1] |
| 2 | **TESTE com regra antiga, novo na c35.** C13 exige propagar duas falhas da sombra. O aval manda registrar a falha, desfazer só o savepoint da sombra e conservar mensal e lavra do motor, também com `propagar_falha=True`. Ajustar `test_feriado_um_juiz.py`, preservando a asserção de rollback integral quando é o motor que falha. A execução do RED transacional de 240 minutos segue [nao verificado]. [app/ponto/tests/test_feriado_um_juiz.py:152–158,247,630–635, app/ponto/services/fechamento.py:1520,1530,1563–1585, app/ponto/tests/test_par_pelo_turno_he_c35.py:146, x_aval.txt:1] |
| 2 | **FORA DO CONTRATO, fila da sombra.** A leitura usa o trabalhado integral na antecipação e recorta à base quando a cauda vem na saída. O cálculo legado aplica o previsto sobre esse insumo, enquanto os totais de HE publicados só alimentam o split noturno. Isso explica 3 h de HE100 em vez de 2 h na antecipação e 0 h de HE50 em vez de 2 h na cauda. Os insumos efetivos da rodada ficam [nao verificado]. A menor cura na sombra seria transportar as parcelas autorizadas e publicadas em `alimentacao.py` e `regras.py`. A bateria pela regra cobra 2 h de HE50 e 2 h de HE100 do motor nos dois casos. O primeiro é herdado. O segundo já era vermelho na Gestão e agora chega à divergência da sombra. [app/ponto/calculador/alimentacao.py:165–171,612–613,641–650, app/ponto/calculador/regras.py:721,884–886,917–958, app/ponto/tests/test_feriado_um_juiz_porta.py:161,970–976,1026–1038, app/docs/LEIS.md:115,117, x_aval.txt:1] |
| 1 | **TESTE com expectativa antiga, herdado.** E9 deve esperar `dias=None` no `cadastro_zero` pela L-003 e pela definição da fonte. A foto sequer publica a chave da asserção seguinte. Cobrar o aviso sem data e `NÃO MEDIDO` na testemunha da c34. Cura em `test_par_pelo_turno_he_c28.py`, também tocado pelo Ruff. [app/ponto/tests/test_par_pelo_turno_he_c28.py:182–197, app/folha/retrato_folha.py:1209–1211,1245–1275, app/ponto/tests/test_par_pelo_turno_he_c34.py:57–81, app/docs/LEIS.md:61] |
| 1 | **TESTE com fixture incompleta, herdado.** O calendário recebe o mapa de recortes só quando há candidata da grade. A fixture substitui `marcar_pontas_fora` por mock vazio e o teste só prepara a grade e o resultado do motor. Ajustar `test_razao_sobra_c11_sem_banco.py` para fornecer a candidata na forma real e cobrar riscado aos 15 minutos, zero sem riscado e uma apuração. A projeção real pertence à fatia 3 e ocorrência em produção fica [nao verificado]. [app/chamados/tests/e3_lu3_apoio.py:116,133, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:74–99, app/colaboradores/services/calendario.py:518–527,693–704,759, app/ponto/janela_he.py:315–321, app/docs/LEIS.md:117] |

As curas no retrato, C13 e fixture do calendário podem correr em paralelo. Se a cura de C5/C6 for feita na asserção, ela divide `test_feriado_um_juiz_porta.py` com a adequação da prova das duas divergências da sombra. [app/ponto/services/he_pendente_lavrado.py:106, app/ponto/tests/test_feriado_um_juiz.py:633, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:74, app/ponto/tests/test_feriado_um_juiz_porta.py:161,1517]

## 13/12 16:59 · sessao 26c9e6eabf88 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir os remetimentos do índice | onde: app/docs/LEIS.md:434

**BLOQUEIA**

1. **Remetimentos do índice.** `LU-15` decide a identidade do chamado pela chave do catálogo e pelo dia do fato, mas remete a um filtro de **perguntas** por motivo, data e marco. `LEI-RESOLVER-COM-PERGUNTA-ABERTA` remete só à execução do ato. A oferta do botão, que o corte também decide, está no calendário. As duas entradas podem remeter ao próprio corte. `app/docs/LEIS.md:434`, `app/docs/CORTES.json:1638`, `app/chamados/models.py:3283`, `app/docs/LEIS.md:492`, `app/docs/CORTES.json:2326`, `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`

**FILA**

1. Uma entrada inteira dentro de comentário ainda satisfaz o selo. A limitação é herdada. A checagem do destino das setas saiu por decisão do laço. `bin/tests/test_leis_indice.sh:37`, `x_laco.md:12`
2. `nascente` rejeita duplicatas no formato usado pelas tabelas. Em memória, aceitou uma segunda declaração HTML sem aspas, forma sem produtor encontrado. O leitor herdado do campo `lei` também aceitou pergunta duplicada na FILA. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`, `app/docs/FILA.md:65`

**Conferido.** Os três bloqueios anteriores foram tratados. FOL‑07 confere a rubrica e a data de `montar_bloco_falta`, FOL‑14 confere a vigência por `competencia_entregue` e Dono do Dia remete ao próprio corte. Os patches ficam fora do commit por decisão da sessão. O diff acrescenta 138 entradas ao índice e preserva o texto e a numeração das leis. O filtro genérico saiu. Sobrou o `PYTHONDONTWRITEBYTECODE` no selo. `app/folha/tests/test_inventario_folha.py:231`, `app/folha/tests/test_inventario_folha.py:437`, `app/docs/LEIS.md:487`, `x_brief_m4.md:24`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:574`, `bin/tests/test_leis_indice.sh:16`

As 65 nascentes resolvem. As quatro baterias escrevem `nascente`, gerador e censo leem pelo resolvedor comum, e o `relato` publica a emissão e os docs. O selo lê os IDs do índice. O gerador do mapa lê o motivo de `SEM_JUIZ`, e os leitores de produção encontrados usam as chaves. O mapa regenerado bate byte a byte. `app/ponto/tests/test_inventario_escala.py:254`, `app/ponto/tests/test_inventario_ausencia.py:148`, `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_competencia.py:430`, `bin/gerar_inventario.py:265`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/relato.sh:175`, `bin/relato.sh:232`, `bin/tests/test_leis_indice.sh:52`, `app/core/juizes.py:1239`, `app/core/management/commands/gerar_diagrama.py:753`, `bin/gerar_mapa_juizes.py:48`

Os três selos passaram na cópia. Em memória, o mutante 01 deu `OK` indevido, o 02 aceitou a duplicata, o 03 caiu por âncora ausente e os mutantes 04–06 acusaram os IDs retirados do índice. Main, banco, produção, logs dos patches e ato das 81 cópias [nao verificado]. `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:993`, `bin/gerar_inventario.py:265`, `bin/tests/test_leis_indice.sh:52`

## 13/12 16:58 · sessao e691076e7058 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 2 | proximo: corrigir a cadeia e repetir o aceite real | onde: bin/acorda.py:267

**BLOQUEIA**

1. **RED-CERTO.** RED e mutantes recebem o SHA limpo da cura e rodam recortes comuns da suite. A falha esperada sai `1` e interrompe a cadeia antes dos mutantes. O selo da fase A entrega `0` pelo dublê. `bin/acorda.py:67` · `bin/acorda.py:267` · `bin/acorda.py:472` · `bin/suite.sh:799` · `bin/tests/test_acorda.sh:864`
2. **Transição sem devolução.** Em memória, uma fase A ainda sem gatilho deixou publicar C com recibo de outra volta e outro SHA. O token confere o texto anterior, mas a guarda só barra `pendente` e `aguarda_recibo`. `bin/colher_rc.py:87` · `bin/colher_rc.py:121` · `bin/colher_rc.py:139`
3. **I1/I3, juiz aprova plano que a ACORDA recusa.** `--confere` aceita quebra de linha entre elos. A porta grava a cadeia literalmente e pode anunciar `sim`. O leitor pega só a primeira linha de `- cadeia:`. Confirmei a divergência em memória. `bin/acorda.py:142` · `bin/acorda.py:170` · `bin/codex_pergunta.sh:601` · `bin/codex_pergunta.sh:1192`
4. **I6 e diagnóstico incompletos.** Uma chamada encadeada com pergunta ilegível sai antes do trap e fica sem `CODEX_ARMADO`. A recusa inicial da gramática cita a etapa e a causa. Se o lançador mudar depois dessa checagem, a porta ainda pode armar e `_plano` descarta o motivo. `bin/codex_pergunta.sh:127` · `bin/codex_pergunta.sh:557` · `bin/codex_pergunta.sh:587` · `bin/codex_pergunta.sh:1066` · `bin/acorda.py:184`
5. **Trilha pode adotar recibo antigo ou rejeitar recibo novo.** O leitor usa o par de caminhos e trunca a publicação ao segundo, sem conferir o SHA gravado. Em memória, aceitou par anterior à publicação no mesmo segundo. Também rejeitou recibo já pronto quando o `LANCADO`, gravado depois do GO, caiu no segundo seguinte. `bin/acorda.py:283` · `bin/acorda.py:300` · `bin/acorda.py:490` · `bin/rc_sem_colher.py:304`
6. **O teto pode vencer em silêncio.** Sem gatilho, sai `DEVOLVIDO motivo=prazo_publicacao` na trilha, mas `OBRA PARADA` exige o arquivo e a Espera Única volta a consultar por `.rc`. O cron ainda mede o teto antes de reler e revalidar o plano, deixando trabalho entre a checagem e o GO. `bin/acorda.py:272` · `bin/acorda.py:455` · `bin/acorda.py:476` · `bin/rc_sem_colher.py:687` · `bin/disjuntor.py:3929`
7. **A volta troca infra 71 por vermelho 1.** A suite sem pista recusa com `71`, sem VM. A volta converte esse código em `1`. A ACORDA pode recuperar a causa pelo log, mas publica `rc=1`. `bin/suite.sh:829` · `bin/volta_intermediaria.sh:44` · `bin/volta_intermediaria.sh:62` · `bin/acorda.py:230` · `bin/acorda.py:406`

**FILA**

- Trilha sem quebra final trava os disparos seguintes, embora o leitor a ignore. Com dono vivo segurando `lanca.lock`, ACORDA e colheita esperam sem teto. São comportamentos herdados. `bin/acorda.py:439` · `bin/acorda.py:451` · `bin/colher_rc.py:176` · `bin/rc_sem_colher.py:300`
- Meta ocupada faz a sondagem da lease retornar falso e pode listar obra viva como ociosa se faltarem os outros sinais. `bin/rc_sem_colher.py:785` · `bin/rc_sem_colher.py:850`

**Fronteiras e selos.** A porta escreve `estado`, `quem`, `travada por`, `lanca`, `sha` e `cadeia`. A colheita preserva o armado e publica o candidato na transição. `_plano` lê os seis campos. A sessão fornece o gatilho, a ACORDA publica os recibos de etapa e o wrapper escreve o sidecar da resposta. `_recibo`, `_zero` e `_rc_de` interpretam o rc separadamente. A trilha usa caminhos relativos à raiz e hora local em segundos. V6 usa caminho relativo à obra e minuto local do mtime. `_trilha` usa hora, evento e caminhos, e a ACORDA lê o detalhe de `DEVOLVIDO` para deduplicar. PID, geração e SHA da trilha ficam fora da prova de consumo. `bin/codex_pergunta.sh:599` · `bin/codex_pergunta.sh:828` · `bin/colher_rc.py:87` · `bin/colher_rc.py:112` · `bin/acorda.py:164` · `bin/acorda.py:195` · `bin/acorda.py:309` · `bin/acorda.py:451` · `bin/rc_sem_colher.py:219` · `bin/rc_sem_colher.py:293` · `bin/rc_sem_colher.py:319`

O lock serializa passagens, e os caminhos completos distinguem obras com nomes parecidos. Morte entre reserva e lançamento deixa reserva sem prova. Após `LANCADO`, sem recibo, espera até o prazo. O recibo da ACORDA é publicado inteiro por link. Arquivo de plano e marca têm renames separados. Arquivamento da mensagem antes de armar, JUIZ-FECHADA, PROIBIDOS e B3 no merge conferem pelo diff e código. `bin/acorda.py:297` · `bin/acorda.py:404` · `bin/acorda.py:439` · `bin/acorda.py:490` · `bin/colher_rc.py:180` · `bin/codex_pergunta.sh:277` · `bin/codex_pergunta.sh:646` · `bin/disjuntor.py:2400`

Passaram os nove casos de cadeia e a colheita em memória. O positivo da porta perdeu a leitura do plano completo por `_plano`; a junção real confere só a cadeia. O selo novo entra na bateria de host. Selos integrais, mordida dos mutantes, formas atuais em `logs/`, órfãos restantes, cron/F2 em uso e aceite real em 2 h com `armadas > 0`, `LANCADO > 0` e devolução: [nao verificado]. `bin/tests/test_acorda_cadeia_v2.sh:245` · `bin/tests/test_colher_rc.sh:721` · `bin/tests/test_codex_pergunta.sh:1219` · `bin/tests/test_codex_pergunta.sh:1330` · `bin/suite_impacto_host.sh:7` · `app/docs/BACKLOG.md:2539`

_3062 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
