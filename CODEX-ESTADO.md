# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 18:55** · publicado em **23/12/2026 18:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 18:55 · sessao 58780d24304d · O121 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: verificar paridade da oferta na virada do mês | onde: app/escala/utils.py:1594

**1. Contrato — quatro pontos curados no recorte solicitado.**

- P1. A carga recebe o envelope calculado pelo carregador. Catraca mantida em 45. `app/ponto/turnos.py:3210`, `:3336`, `app/core/tests/test_medida_turno_do_par.py:140`.
- P2. Recorte delegado à juíza, com tratamento das vigências invertidas pelo carregador original. `app/ponto/turnos.py:3428-3446`.
- P3. Asserção corrigida para `historico_ensaio=None`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117`.
- P4. Consulta indevida da foto antiga eliminada da abertura. `app/colaboradores/services/calendario.py:731-753`.

**2. Alargamento.** Preserva o universo solicitado e reaproveita envelopes repetidos. `_vinculos` já contém todos os vínculos. Os mapas entregues permanecem suficientes para seus respectivos recortes. `_geradoras` conserva o conteúdo inicial, consumido somente no construtor. `app/ponto/turnos.py:3217-3240`, `:3345-3409`, `app/ponto/tests/test_resolver_f1a.py:210-237`.

**3. Foto mensal — BLOQUEIO de paridade do ensaio.**

Os três chamadores são `calendario.py:733`, `:752` e `escala/utils.py:1594`. Os dois primeiros usam `data_ini`, o terceiro usa `data_ini−1`. Quando pertencem ao mesmo mês, o carregador arredonda ambos ao primeiro dia, preservando a foto. `app/escala/alimentacao.py:83-104`.

Entretanto, a grade avulsa consulta até o mês do candidato. A carga entrega até o fim da janela inteira e pode incluir meses adicionais. O cálculo da fase procura a folga mais próxima **em toda a foto**. `app/ponto/turnos.py:3454-3461`, `app/escala/models.py:1502-1513`.

Contraexemplo estático admissível: calendário de 01–20/12, candidato 02/12 sem célula, ciclo 12x36, folgas em 30/11 e 09/12. A avulsa encontra distância de sete dias (trabalho). A carga encontra distância de dois dias (folga), podendo vetar Trabalhou. `app/escala/models.py:1237-1243`, `:1502-1513`, `app/escala/utils.py:1593-1594`, `:1791`, `app/ponto/services/veredito_celula.py:413-414`.

Execução pela porta e ocorrência na frota [nao verificado]. A dúvida de paridade bloqueia pelo `CLAUDE.md:166-171`.

**4. Vigências.** Equivalência demonstrada para interseção inclusiva, fim vazio, desativado com ou sem fim, vigência invertida e geradora exterior. A ordenação das nomeadas acompanha a ordenação do modelo. `app/escala/alimentacao.py:151-161`, `:197-225`, `app/escala/models.py:1150`, `app/ponto/turnos.py:3424-3448`.

**5. Escritores e leitores da carga.**

| Campo | Escritor | Leitor |
|---|---|---|
| `_ensaio`, `_limites_ensaio` | construtor, alargamento | `celulas_de`, grade |
| `_colabs`, `ini`, `fim` | construtor | carregadores e fotos |
| `_cels`, `_cand`, `_vinculos_por_id` | construtor, alargamento | respectivos acessores e recorte histórico |
| `_vinculos` | construtor | `vinculos_de`, turnos, foto |
| `_vinculos_historicos_lidos` | `vinculos_historicos` | próprio método |
| `_folgas_foto` | `folgas_foto` | próprio método |

`app/ponto/turnos.py:3327-3461`, `app/escala/utils.py:1450`.

A carga de ensaio nasce no calendário. Materialização, cartório e fechamento continuam chamando o simulador ou a grade sem essa carga. `app/colaboradores/services/calendario.py:442`, `app/ponto/services/veredito_celula.py:548`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/fechamento.py:606`.

**6. Bloqueio anterior fechado.** Falha na consulta necessária continua propagada. O cache dispensa consultas repetidas após leitura bem-sucedida. Falha transitória numa consulta dispensada [nao verificado]. `app/ponto/turnos.py:3458-3461`, `app/colaboradores/services/calendario.py:733-763`.

**7. Mutantes e RED.** MA, MB e MC morrem pelas asserções pretendidas. Os 14 erros do RED correspondem à API ausente na base original. As oito falhas por asserção dão mordida aos selos, mas não cobrem a divergência entre meses. `x_6_placar.txt:2-5`, `app/ponto/tests/test_resolver_f1a.py:202-206`, `:231`, `:250-251`, `app/ponto/tests/test_veredito_view.py:556-602`.

**8. X7.** Troca nominal confirmada. As quatro referências usam `ids_faltantes`. O `faltam` restante pertence ao recorte histórico, em outra função. `app/ponto/turnos.py:3443`, `:3457-3460`.

**Fila 2:** permanecem custo da janela sem candidatos e qualidade de M2/M10. `x_5_verificador_anterior.md:11`.

Frota fornecida: 419 pessoas, zero diferenças, 16 acima de 3s. Tempo específico de col926 e Ruff [nao verificado]. `x_6_placar.txt:89`.

## 23/12 18:50 · sessao 131143c12def · O196 · construtor · origem=Code

RESUMO: achado | proximo: Code roda RED-CERTO, mutantes e suite | onde: app/ponto/management/commands/recalcular_fechamento.py:94

## Entrega O196 — volta 2

Os dois bloqueios receberam correção na cópia.

- **V-1.** Contagem e soma utilizam as listas de linhas gravadas. Chaves repetidas são emparelhadas por valor, com diagnóstico por versão, tipo e instante. `app/ponto/management/commands/recalcular_fechamento.py:94,143-191`
- **V-2.** Falha da leitura posterior ao apply mantém a foto mensal, registra o erro no stderr, grava `dias_depois=null` e imprime o aviso no stdout. `app/ponto/management/commands/recalcular_fechamento.py:224-268`
- **V-3.** A leitura anterior continua precedendo o escritor. `app/ponto/management/commands/recalcular_fechamento.py:201-215`

O diff contém somente os dois arquivos autorizados, com 126 inserções e 26 exclusões.

## RED esperado

| Teste | Motivo esperado do RED na BASE | [nao verificado]
|---|---|
| `test_RED_o196_ajustes_repetidos_contam_e_somam_as_duas_linhas` | A contagem acusa uma linha quando existem duas. Soma exigida de 12 para 14 horas. `app/ponto/tests/test_o208_contador_do_recalculo.py:253` |
| `test_RED_o196_um_dos_ajustes_repetidos_some` | A chave sobrevivente oculta a exclusão. Exigido `apagadas=1` e soma de 12 para 2 horas. `app/ponto/tests/test_o208_contador_do_recalculo.py:276` |
| `test_RED_o196_aplicar_janela_he_total_continua_apos_foto_diaria_falhar` | A exceção interrompe o laço após a primeira empresa. O teste exige as duas escritas controladas e o carimbo posterior da segunda. `app/ponto/tests/test_o208_contador_do_recalculo.py:376` |
| `test_MORDE_o196_foto_diaria_depois_falha_e_preserva_mensal` | A BASE relança a exceção. O teste ajustado exige retorno normal, stdout, stderr e JSON. `app/ponto/tests/test_o208_contador_do_recalculo.py:353` |

Controles de ausência de repetição e impedimento do apply quando falha a leitura anterior em `app/ponto/tests/test_o208_contador_do_recalculo.py:251,323,341`.

## Conferências executadas

- `py_compile` dos dois arquivos — rc 0.
- `git diff --check` — rc 0.
- `git apply --check` — **8/8 mutantes aplicáveis individualmente**.
- RED, GREEN, execução dos mutantes e suite Django [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

## Quem mais lê

- `RUBRICAS` e `foto()` — `app/ponto/tests/test_o208_contador_do_recalculo.py:36,60-107`.
- JSON `processados` — `app/ponto/tests/test_feriado_guarda_c11n.py:213`.
- Rótulos, caminho da foto e DRY — `app/ponto/tests/test_guarda_10_b.py:94-111`.
- Apply encadeado — `app/ponto/management/commands/aplicar_janela_he_total.py:145-148`.
- Conferência humana para reversão — `app/docs/PENDENTES_RONALD.json:3043-3050`.

`LEI-AKITA: origem=recalcular_fechamento.py::foto_dia e _mostrar_dia, testemunha=DiaPago e FechamentoMensal gravados, RED=test_o208_contador_do_recalculo.py:253,276,353,376, quem-mais-le=aplicar_janela_he_total e consumidores do JSON, juizes novos=0, padrao=CQRS com projecoes reconstruiveis`

`app/docs/GLOSSARIO.md:25`

## Mutantes

O laudo x_2 menciona cinco mutantes mortos na volta 1, mas seus patches e sua numeração original estão [nao verificado]. M1–M5 foram reconstruídos a partir dos contratos e testes daquela volta. M6–M8 seguem o brief literal. [nao verificado]

Cada patch abaixo foi conferido separadamente contra a cópia curada.

### M1 — omitir oráculo

Morte esperada em `test_RED_o196_so_oraculo_muda`, `app/ponto/tests/test_o208_contador_do_recalculo.py:160`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -56,7 +56,7 @@
 # `mes` e `ano` saem porque sao a CHAVE da competencia, nao valor que se compara.
 RUBRICAS = tuple(c for c in _CAMPOS_CANONICO if c not in ('mes', 'ano'))
 RUBRICAS_DIA = CAMPOS_DIA + CAMPOS_AJUSTE
-VERSOES = ('motor', 'oraculo')
+VERSOES = ('motor',)
 LIMIAR = 0.005
 
 
```

### M2 — comparar pela PK recriada

Morte esperada em `test_MORDE_o196_relavra_igual_mesmo_com_pk_nova`, `app/ponto/tests/test_o208_contador_do_recalculo.py:188`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -85,7 +85,7 @@
         qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
-            'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
+            'pk', 'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
         linha['data'] = linha['data'].isoformat() if linha['data'] is not None else None
         grupos[linha['versao']][linha['tipo']].append(linha)
     return grupos
@@ -94,7 +94,7 @@
 def _linhas_por_chave(linhas):
     grupos = defaultdict(list)
     for linha in linhas:
-        grupos[linha['colaborador_id'], linha['data']].append(linha)
+        grupos[linha['colaborador_id'], linha['pk']].append(linha)
     # A constraint permite ajustes com a mesma chave e data nula. Emparelhar
     # pelos valores gravados, com desempate pelo furo e detalhe, sem usar PK.
     for grupo in grupos.values():
```

### M3 — omitir recorte por empresa

Morte esperada em `test_MORDE_o196_empresa_recorta_as_duas_fotos`, `app/ponto/tests/test_o208_contador_do_recalculo.py:213`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -81,8 +81,6 @@
     """DiaPago gravado por versao e tipo, inclusive os ajustes sem data."""
     from ponto.models import DiaPago
     qs = DiaPago.objects.filter(mes=mes, ano=ano, versao__in=VERSOES)
-    if empresa_id:
-        qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
             'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
```

### M4 — restringir a comparação diária aos colabs nomeados

Morte esperada em `test_MORDE_o196_colabs_nao_recorta_a_foto`, `app/ponto/tests/test_o208_contador_do_recalculo.py:224`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -148,6 +148,8 @@
                 self.stdout.write(f'{rotulo} (linhas): atuais={sum(map(len, grupos.values()))}')
             totais = [0] * 5
             for tipo, linhas in grupos.items():
+                if colabs:
+                    linhas = [l for l in linhas if l['colaborador_id'] in colabs]
                 a = _linhas_por_chave(linhas)
                 repetidas_a = sum(len(g) > 1 for g in a.values())
                 if depois is None:
@@ -156,6 +158,8 @@
                         self.stdout.write(f'{rotulo} {tipo} (chaves repetidas): atuais={repetidas_a}')
                     continue
                 linhas_depois = depois[versao][tipo]
+                if colabs:
+                    linhas_depois = [l for l in linhas_depois if l['colaborador_id'] in colabs]
                 b = _linhas_por_chave(linhas_depois)
                 repetidas_b = sum(len(g) > 1 for g in b.values())
                 incluidas = apagadas = mudadas = 0
```

### M5 — ignorar mudanças de furo e detalhe

Morte esperada em `test_MORDE_o196_furo_detalhe_e_limiar`, `app/ponto/tests/test_o208_contador_do_recalculo.py:287`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -168,7 +168,7 @@
                             incluidas += 1
                         elif not lb:
                             apagadas += 1
-                        elif rubricas or any(la[c] != lb[c] for c in ('furo_apurado', 'detalhe')):
+                        elif rubricas:
                             mudadas += 1
                         else:
                             continue
```

### M6 — contar chaves do dicionário

Morte esperada nos dois RED de ajustes repetidos, `app/ponto/tests/test_o208_contador_do_recalculo.py:253,276`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -173,7 +173,7 @@
                         else:
                             continue
                         chaves_mexidas.add(chave)
-                numeros = (len(linhas), len(linhas_depois), incluidas, apagadas, mudadas)
+                numeros = (len(a), len(b), incluidas, apagadas, mudadas)
                 totais = [x + y for x, y in zip(totais, numeros)]
                 self.stdout.write(f'{rotulo} {tipo} (linhas): ' + contagem % numeros)
                 if repetidas_a or repetidas_b:
```

### M7 — somar uma linha por chave do dicionário

Morte esperada nos assertos das somas de ajustes repetidos, `app/ponto/tests/test_o208_contador_do_recalculo.py:266,282`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -179,7 +179,7 @@
                 if repetidas_a or repetidas_b:
                     self.stdout.write(f'{rotulo} {tipo} (chaves repetidas): antes={repetidas_a} depois={repetidas_b}')
                 for r in RUBRICAS_DIA:
-                    x, y = (sum(l[r] for l in registros) for registros in (linhas, linhas_depois))
+                    x, y = (sum(g[-1][r] for g in registros.values()) for registros in (a, b))
                     if r in rubricas_mexidas or abs(y - x) >= LIMIAR:
                         unidade = 'minutos' if r.startswith('minutos_') else 'horas'
                         self.stdout.write(f'  {r} ({unidade}): antes={x:.2f} depois={y:.2f} delta={y - x:.2f}')
```

### M8 — relançar o erro da foto posterior

Morte esperada nos testes de recuperação da foto posterior e do apply encadeado, `app/ponto/tests/test_o208_contador_do_recalculo.py:353,376`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -221,12 +221,13 @@
         if (mes, ano) in GUARDA_COMPETENCIA:
             self.stdout.write('GUARDA_COMPETENCIA %02d/%d: recalculo barrado pela guarda (acumulado)=%d -- saida: %s' % (
                 mes, ano, barrados_pela_guarda(mes, ano), GUARDA_COMPETENCIA[(mes, ano)]['saida']))
-        dias_depois = None
+        dias_depois, erro_dia = None, None
         try:
             dias_depois = foto_dia(mes, ano, emp)
         except Exception as e:
             # O apply ja aconteceu. A foto mensal precisa sair e o laco de
             # aplicar_janela_he_total nao pode parar entre empresas (ver _vigia_guarda).
+            erro_dia = e
             self.stderr.write(f'ERRO na foto de DiaPago apos apply: {type(e).__name__}: {e}')
         try:
             os.makedirs(FOTO_DIR, exist_ok=True)
@@ -264,5 +265,6 @@
             self.stdout.write('  ... e mais %d' % (len(mexidos) - 40))
         if dias_depois is None:
             self.stdout.write('DiaPago: depois nao foi lido')
+            raise erro_dia
         else:
             self._mostrar_dia(dias_antes, dias_depois, _ids)
```

**Pronto para o rito RED-CERTO nas pistas.** Diff entregue sem commit. Certificação funcional [nao verificado]. [nao verificado]

## 23/12 18:45 · sessao 87a85db1e57e · O196 · sonda · origem=Code

RESUMO: verde | 0 repetidos | proximo: encerrar sonda | onde: app/ponto/models.py:390-393

**1. Resultado:** 5.613 linhas com data nula, todas de ajuste, em 5.613 grupos. Zero repetidos em qualquer competência ou versão, zero com valores diferentes e zero ajustes com data preenchida. Dado fornecido em `sonda/anexos`, conferência independente [nao verificado].

**2. Leitores diante de duas linhas de ajuste:**

- `soma_da_competencia` soma ambas, inclusive DSR e banco. `app/ponto/services/dia_pago.py:631-640`.
- Contador do fechamento e totais do cartão sem fechamento herdam essa soma. `app/folha/porta_export.py:456`, `app/relatorios/cartao_pela_celula.py:135`.
- `retratar_exportada` pega a primeira. `app/ponto/services/dia_pago.py:575-576`.
- `soma_do_periodo` exclui ambas. `app/ponto/services/dia_pago.py:869-874`.
- O teste que usa `.get()` estouraria `MultipleObjectsReturned`. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:175-176`.
- A foto de idempotência sobrescreve a anterior pela última encontrada. `bin/r5_idempotencia_frota.py:64-69`.

**3. Alcance:** zero repetidos no universo lido. A cobertura integral da tabela, os ajustes ausentes, duplicidades de dias datados, correção dos valores e duplicidades históricas ou transitórias permanecem [nao verificado].

## 23/12 18:43 · sessao e9553f0f6cc5 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | nao abre | proximo: aplicar a saida existente e apurar os rc sem causa | onde: CLAUDE.md:270-283

**1. Já faz?**

| Item de x_1 | Entrega hoje |
|---|---|
| Jaula e insumos MUNDO | **Entrega.** Namespace, montagem somente leitura, conferência e coleta Docker externa. `bin/suite_impacto_host.sh:235-237,393-456` |
| Montagem | **Em parte.** Caches descartáveis, staticfiles externo somente leitura. `bin/arvore_do_push.sh:50-81` |
| Fotografia e cópia | **Em parte.** Archive por SHA e revalidação da candidata. Ruff ainda monta a WT gravável e usa `latest`. `bin/arvore_do_push.sh:94-99`; `bin/suite.sh:144-172`; `bin/volta_intermediaria.sh:61-64` |
| Seleção e precedência | **Entrega.** Escopo de host, seleção conservadora e precedência do vermelho. `bin/suite_impacto.py:199-217,289-324`; `bin/volta_intermediaria.sh:88-103` |
| Trava | **Em parte.** Reserva do banco compartilhado, com descritor herdado pelos filhos. `bin/trava_teste.sh:265-338` |
| Pista por peso | **Entrega.** Admissão por núcleos, cópia e banco próprios por job. `bin/pista.sh:146-186`; `bin/pista_roda.sh:53-116` |
| Identidade e recuperação integral da tentativa | **Não entrega.** Há marcador de fim local. A garantia de recuperação integral permanece [nao verificado]. `bin/volta_intermediaria.sh:105-110` |

**2. Quanto afeta?**

Contagem de `x_4_voltas_7dias.txt:1–fim`:

- **63 recibos rc71** sem causa específica. Outro rc71 declara cancelamento pela ordem viva.
- **4 impedimentos por Docker ausente na jaula**, registrados como rc75. `x_4_voltas_7dias.txt:24-25,71-72`.
- **4 rodadas divididas**, expressamente excluídas da contagem de voltas. Três atingiram o teto do censo (420 s), uma o de vagas Codex (300 s). Todas tiveram recibo verde posterior. [nao verificado]
- **7 rc9** de lançador sem veredito. Causa [nao verificado].

Quantidade de tentativas únicas, minutos de ambiente, interferência e redução frente aos 341 minutos [nao verificado].

**3. Cabe em saída existente?**

Sim. Docker já é tratado pela coleta externa. Os timeouts têm diagnóstico próprio e a execução exclusiva da VM voltou a vigorar. `bin/suite_impacto_host.sh:16-67,393-448`; `app/docs/CORTES.md:433,1411-1420`.

Há um ajuste localizado possível na estimativa de fila de `bin/suite.sh:501-547`, que ainda conta vagas de dois jobs, embora a pista informe peso em `bin/pista.sh:309-315`. Sua relação com os rc71 observados [nao verificado].

**4. Depende de obra viva?**

Cancelamento coordenado, retomada com nova identidade, recuperação após morte do supervisor e medição por tentativa dependiam do registro e do orquestrador. `x_1_contrato.md`, §2.3 e §2.6; `app/docs/CORTES.md:830-851`. O registro apresentou verde falso nas interrupções. `x_2_medida_registro.txt:3,5,7`.

**5. Apetite**

**Zero voltas de construção nova.** O saldo comprovado cabe nas portas existentes. O benefício de outra fatia de isolamento [nao verificado]. `CLAUDE.md:270-283`.

## 23/12 18:43 · sessao c4484e25b0c2 · - · - · origem=Ronald (tmux)

- **Pista entrega:** admissão por peso sob flock, considerando núcleos disponíveis. Área, banco e contêiner por ID, imagem fixada, reserva mantida quando término inconclusivo. (`bin/pista.sh:34–37,146–186,254–273`; `bin/pista_roda.sh:55–62,83–116,119–145`)
- **Fotografia parcial:** a suite fixa commit/ref e a pista materializa worktree detached. Staticfiles e env continuam compartilhados. (`bin/suite.sh:607–636`; `bin/pista_roda.sh:55–62,83–90`)
- **Trava parcial:** flock protege titulares obedientes e mantém FD nos filhos. CPU/memória da VM são tetos compartilhados. (`bin/trava_teste.sh:265–338`; `bin/recursos.sh:58–69`)
- **Ajuste localizado:** `_rp_estima` ainda declara vaga contando menos de dois jobs e estima espera dividindo por dois. Pode aproveitar os pesos já publicados no ping. Afeta a escolha inicial e o transbordo. (`bin/suite.sh:501–516,543–547,594–606,638–647`; `bin/pista.sh:309–315`). Quanto reduziria os rc71 [nao verificado].
- **Timeouts:** os tetos 420/300 e rc71 já existem. A regra vigente voltou a exigir VM exclusiva para bateria de host. (`bin/suite_impacto_host.sh:20–29,49–67`; `app/docs/CORTES.md:1411–1418`). Economia adicional e apetite de obra de isolamento [nao verificado].

## 23/12 18:43 · sessao b8bb8ce95c4f · - · - · origem=Ronald (tmux)

- A falta de Docker na jaula já tem tratamento. O executor coleta os insumos fora do namespace e os monta somente para leitura dentro dele. `bin/suite_impacto_host.sh:235-237,393-448`.
- Os estouros de 420 s e 300 s possuem diagnóstico específico. O censo também já dispõe de reaproveitamento de prova certificada na volta intermediária. `bin/suite_impacto_host.sh:20-29,49-67`; `bin/tests/test_censo_antes_da_vaga.sh:336-347,945-974,3055-3061`.
- A regra de exclusividade da VM voltou a vigorar após três baterias caírem compartilhando recursos. Os quatro recibos `dividida.rc` de 23/12 informam que aquelas rodadas não contam como voltas. `app/docs/CORTES.md:1411,1414,1418`; anexo x_4.
- O rc 9 do lançador permanece sem causa identificada [nao verificado]. A porta da volta tem composição própria de resultados e marcador de fim. `bin/volta_intermediaria.sh:88-110`.
- Não sobra construção justificável pelos dados fornecidos. Apetite de zero voltas para nova obra. Aplicar a saída vigente e colher os diagnósticos faltantes conforme `CLAUDE.md:270-283`.

## 23/12 18:43 · sessao b50746151a43 · O196 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: construtor volta 2 | onde: app/ponto/management/commands/recalcular_fechamento.py:140

**Bloqueios** — `CLAUDE.md:166-171`

1. **Perda silenciosa de linhas.** A constraint permite ajustes duplicados com `data=NULL`. O retrato consulta a existência do ajuste antes da transação, permitindo criação concorrente. A fotografia guarda ambas as linhas no JSON, mas o dicionário usado na tela descarta uma, falseando contagem e soma. Duplicatas em produção [nao verificado]. `app/ponto/models.py:324,390-393`, `app/ponto/services/dia_pago.py:574-616`, `recalcular_fechamento.py:140-156`.
2. **Regressão no apply encadeado.** `aplicar_janela_he_total` salva o cadastro de todas as empresas antes do laço de recálculo. Uma falha da nova leitura na primeira empresa interrompe as demais e impede a conferência final. O contrato anterior desse chamador está explícito no teste da guarda. `aplicar_janela_he_total.py:116-149`, `recalcular_fechamento.py:172,237`, `test_guarda_10_b.py:114-133`. [nao verificado]

**1. Contrato**

| Decisão | Veredito | Prova |
|---|---|---|
| D-1 | Cumprida | Campos importados, recorte, versões e chave lógica. `recalcular_fechamento.py:35,78-90,140-141` |
| D-2 | Descumprida | Cardinalidade e soma podem perder ajustes duplicados. `recalcular_fechamento.py:140-156` |
| D-3 | Cumprida | JSON ampliado, data ISO. `recalcular_fechamento.py:87,207-210` |
| D-4 | Cumprida | Retorno anterior ao escritor e arquivo. `recalcular_fechamento.py:176-181` |
| D-5 | Cumprida | Limiar compartilhado, comparação de furo e detalhe. `recalcular_fechamento.py:58,145-149,220-231` |
| D-6 | Cumprida na porta | Falhas propagadas, mensal preservado quando a leitura diária posterior falha. Bloqueio 2 no chamador. `recalcular_fechamento.py:172,195-215,236-237` |
| D-7 | Cumprida | Interfaces preservadas e diff limitado aos dois arquivos. Anexo `x_1_diff.patch` |

**2. Escritores, leitores e unidades.**

- Data, tipo e versão: `lavrar`, usando o dia publicado pelo motor nas duas versões. Os minutos da grade usam a data da célula. Leitores de intervalo filtram a data gravada. `dia_pago.py:113-119,301-308,364-382,386-423,917-940`, `fechamento.py:1486,1546`. [nao verificado]
- Horas e minutos: motor, calculador e grade alimentam `lavrar`. Retrato atualiza minutos e ajustes. Os rótulos estão corretos para as 17 rubricas, inclusive banco em horas e reflexo DSR. `dia_pago.py:33-43,188-204,301-308,348-375,574-616`, `motor_calculo_v2.py:3899`, `recalcular_fechamento.py:156`.
- Furo e detalhe: lavra e portas de retrato/backfill. Furo tem três estados, detalhe contém fatos auxiliares. Leitores incluem calendário, espelho, cartão, API, exportação e gestão HE. `dia_pago.py:162-169,364-376,748-750,951-1021`, `calendario.py:509,872`, `espelho.py:464-466`, `cartao_pela_celula.py:134`, `app/api/views.py:1430`, `porta_export.py:498,604-629`, `gestao_he.py:256`.

**3. Unicidade.** Data preenchida tem constraint por colaborador, competência e versão. Ajuste nulo depende do escritor. Bloqueio 1. `app/ponto/models.py:390-393`, `dia_pago.py:367-382,574-616`.

**4. Escrita e falhas.** DRY permanece somente leitura. Apply conserva argumentos e transação do serviço. Falha posterior deixa JSON mensal e diário anterior, com posterior nulo, e propaga exceção. O chamador encadeado recebe a exceção e para. Código numérico efetivo do CLI [nao verificado]. `recalcular_fechamento.py:171-215,236-237`, `fechamento.py:1122-1123`, `aplicar_janela_he_total.py:144-149`.

**5. Consumidores.** Testes procuram substrings e a chave JSON `processados`. Uso humano documentado para reversão. Script O263 imprime a instrução da porta. Parser posicional, por igualdade ou externo [nao verificado]. `test_guarda_10_b.py:94-111`, `test_feriado_guarda_c11n.py:213`, `app/docs/PENDENTES_RONALD.json:2726`, `bin/snapshot_o263_comp10.py:184-189`.

**6. Custo.** Duas consultas de fotografia no DRY, quatro no apply integral, ou 16 para quatro applies por empresa, além do serviço e da guarda. Histórico de outubro corresponde a 38.403 linhas diárias nas duas fotos. Na escala da sombra, aproximadamente 44.576 diárias e 1.250 mensais. Até 68 linhas de rubricas diárias, seis de contagem e quatro listas de IDs. Tempo e memória em bytes [nao verificado]. `recalcular_fechamento.py:61-90,128-162,171-197`, `app/docs/BACKLOG.md:1663`, `app/docs/RELATO.md:8996`.

**7. Juízes.** A soma e comparação operam sobre valores gravados, com limiar instrumental compartilhado. Nenhum novo julgamento de jornada ou pagamento identificado. A perda de multiplicidade invalida a testemunha. `recalcular_fechamento.py:140-156`, `dia_pago.py:621-640`.

**8. Mordida.** O anexo `x_3_placar.txt:1-8` registra 49 verdes, 14 vermelhos na base e cinco mutantes mortos. Os casos verificam efeitos no gravado pela porta. Faltam duplicidade de ajuste e falha diária no apply encadeado. `test_o208_contador_do_recalculo.py:137-338`. Patches efetivos dos mutantes [nao verificado].

**9. Fila**

- ESMERIL, auditoria da porta — falha de gravação do JSON ainda pode terminar com sucesso, comportamento herdado. `recalcular_fechamento.py:212-215`.
- ESMERIL, acesso aos artefatos — JSON passa a guardar IDs, datas, faltas, horas e detalhes individualizados. Permissões efetivas, leitores e retenção em `/app/logs` [nao verificado]. `recalcular_fechamento.py:39,85-88,203-210`.

## 23/12 18:38 · sessao 551f9e8eb9e9 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: encerrar pelo teto do desenho avalizado | onde: bin/tests/test_tentativa.sh:254

## Bloqueios

**B1 — Teto excedido.** A cópia tem 200 linhas em `bin/tentativa.py` e 254 em `bin/tests/test_tentativa.sh`. Mesmo contando apenas os dois arquivos novos, ultrapassa o teto. O primeiro aval aceita expressamente o teto e a condição de encerramento. O segundo autoriza a dispensa na bateria, sem alterar expressamente o tamanho permitido. Prevalece a condição de encerramento do desenho. `x_2_desenho.md:231-235`, `x_3_avais.txt:1-2`, `CLAUDE.md:196`.

**B2 — Verde sem prova da identidade do escritor.** O verbo público `fechou` aceita uma tentativa e grava os quatro valores recebidos do ambiente. Nada vincula o `INVOCATION_ID` à unidade daquela tentativa. Uma tentativa que tenha somente `abriu` pode receber um fechamento originado de outra invocação bem-sucedida. `estado` aceitará esse par como verde, inclusive com a unidade inexistente. A sequência decorre das portas expostas pelo próprio código. Execução dessa sequência na VM [nao verificado]. `bin/tentativa.py:72-87,98-106,180-190`.

**B3 — Dúvida de verde após interrupção com descendente vivo.** C2 e C3 interrompem o processo principal enquanto está vivo. C9 deixa o principal sair com zero e espera o teto atingir o descendente. Falta a combinação em que o principal já saiu com zero e alguém interrompe o descendente antes do teto. Se o systemd entregar `success/exited/0`, a tentativa será verde. O comportamento dessa combinação na VM é [nao verificado]. O desenho exige que a interrupção seja distinguida do término bem-sucedido. `bin/tests/test_tentativa.sh:165-178,208-212`, `bin/tentativa.py:72-74,141-142`, `CLAUDE.md:172`.

**B4 — Campo com dois significados.** Para a volta, código 71 significa infraestrutura, 3 significa suíte não executada e 2 significa uso. Para `estado`, os três fechamentos são `vermelho`. O próprio `lanca` preserva esses códigos, enquanto `estado` devolve 1. Há duas interpretações do mesmo encerramento, inclusive para uma chamada da volta com argumentos inválidos. `bin/volta_intermediaria.sh:10-14,35-38,90-104`, `bin/tentativa.py:90-120,147-152`.

**B5 — Pronto pendente.** As provas fornecidas cobrem os ensaios do registro. Falta a semana de utilização de uma porta exigida pelo desenho e pelo primeiro aval. A inteira da árvore também está [nao verificado]. O PRINCÍPIO exige o pronto da fatia e a suíte verde antes do pouso. `x_4_provas.txt:1`, `x_2_desenho.md:235`, `x_3_avais.txt:1`, `CLAUDE.md:165-177`. [nao verificado]

## 1. Escritores, leitores e significados

| Campo | Escritor e significado | Leitor e suposição |
|---|---|---|
| `evento` | `grava`, com tipo escolhido por `lanca` ou `fechou`. | `le` exige esquema correspondente e ordem abertura–fechamento. `bin/tentativa.py:19-21,31-33,50-70`. |
| `tentativa` | `lanca`, passo, hora local e oito caracteres aleatórios. O gancho recebe o mesmo identificador. | `le` agrupa por igualdade e `estado` consulta a unidade derivada dele. `bin/tentativa.py:66-79,99-104,126-136`. |
| `obra`, `passo`, `tipo` | Declarações do chamador, com validação de rótulos e tipo fechado. | `le` verifica campos textuais. `estado` apresenta as declarações. `bin/tentativa.py:55-57,119,129-130,174-176`. |
| `arvore`, `recurso` | Declarações do chamador ou `nao declarado`. | Nenhuma conferência da árvore executada ou do recurso efetivamente utilizado. `bin/tentativa.py:129-130,178-179,188-189`. |
| `evidencia` | Caminho construído pelo supervisor. | `estado` apresenta o caminho. A saída da unidade é direcionada a ele. `bin/tentativa.py:119,127-130,143`. |
| `teto` | Inteiro positivo declarado em segundos. | Aplicado em `RuntimeMaxSec` e validado como inteiro positivo na leitura. `bin/tentativa.py:58-59,142,163-167`. |
| `hora` | Relógio civil do escritor antes da gravação. | Texto não vazio. Nenhuma comparação cronológica ou cálculo de duração. `bin/tentativa.py:31-39,55-57`. |
| `invocacao` | Ambiente `INVOCATION_ID` do fechamento. | Texto não vazio, apresentado ao leitor. Nenhuma vinculação à unidade. `bin/tentativa.py:55-57,82-87,119`. |
| `resultado`, `forma`, `codigo` | Ambiente `SERVICE_RESULT`, `EXIT_CODE`, `EXIT_STATUS`. | `verde` exige simultaneamente sucesso, saída normal e zero inteiro. `codigo_saida` preserva códigos normais de 1 a 255. `bin/tentativa.py:72-95`. |

Os testes são leitores adicionais do par de eventos, da evidência e dos três campos crus. `bin/tests/test_tentativa.sh:44-80,150-164`.

| Estado | Condição adotada por `estado` |
|---|---|
| `verde` | Um fechamento íntegro com `success/exited/0`. | [nao verificado]
| `sem fim` | Registro considerado não íntegro, ou abertura sem fechamento e sem unidade considerada viva. |
| `sem vez` | Fechamento cujo código recuperado é 75. |
| `vermelho` | Outro fechamento existente. |
| `desconhecida` | Ausência de abertura e fechamento. |
| `rodando` | Abertura sem fechamento e unidade carregada em um dos cinco estados ativos admitidos. |

Fonte de todos os estados e de seu retorno, zero exclusivamente para `verde`, em `bin/tentativa.py:98-120`.

## 2. Verde indevido nas sequências adversariais [nao verificado]

| Sequência | Resultado da leitura |
|---|---|
| Supervisor morre antes de gravar | Nenhuma tentativa registrada. |
| Morre após `abriu`, antes do lançamento | Sem fechamento, portanto `sem fim` se a unidade estiver ausente. |
| Supervisor morre durante a porta | A espera acontece em sessão própria. C8 comprova o caso KILL do supervisor seguido de término verde. | [nao verificado]
| Supervisor morre depois do fechamento | A consulta continua baseada no arquivo. |
| TERM ou stop do principal vivo | C2/C3 exigem vermelho mesmo quando o resultado cru é `success`. |
| Dois lançamentos simultâneos | Identificadores distintos e quatro linhas no ensaio C13. Colisão aleatória não está excluída matematicamente. |
| Linha cortada, abertura duplicada ou fechamento órfão | A integridade impede verde. | [nao verificado]
| Fechamento duplicado | Impede verde, mas pode aparecer como `vermelho` mesmo sem fechamento único confiável. | [nao verificado]
| Edição deliberada | Um par sintaticamente válido pode produzir verde. | [nao verificado]
| Disco cheio e reboot | Pode perder o fechamento. Persistência após reinício [nao verificado]. |
| Relógio retrocede | Pode inverter as horas declaradas. O verde depende da ordem das linhas e do fechamento, sem comparação de horários. | [nao verificado]

Fontes dessas sequências em `bin/tentativa.py:31-74,98-152`, `bin/tests/test_tentativa.sh:116-126,165-212,228-243`. As exceções deliberadas de disco, reboot e edição estão em `x_2_desenho.md:214-224`.

Os casos B2 e B3 são os caminhos relevantes de verde indevido que permanecem abertos. [nao verificado]

## 3. Tentativa terminada sem resultado e descendentes

Sim. A abertura antecede a criação da pasta de evidência e o lançamento. Uma falha posterior deixa somente `abriu`. C6 demonstra essa situação com pasta inexistente. Uma falha de escrita do gancho também deixa a tentativa sem fechamento. `bin/tentativa.py:31-40,82-87,128-146`, `bin/tests/test_tentativa.sh:191-195`.

O teto configurado admite ainda uma fase de parada de 60 segundos. C9 comprova o resultado `timeout/exited/0`, mas não inspeciona diretamente a sobrevivência do descendente durante a parada. O dado informa `sobras=0` ao final. `bin/tentativa.py:141-143`, `bin/tests/test_tentativa.sh:208-212`, `x_4_provas.txt:1`.

## 4. Segredos

- **Registro.** Argumentos e valores das variáveis de ambiente não são serializados diretamente. `bin/tentativa.py:19-21,82-87,129-130`.
- **Diário.** A descrição contém obra, passo e tipo. C11 procura o segredo do argumento no diário e no registro, e o ensaio fornecido ficou verde. `bin/tentativa.py:140`, `bin/tests/test_tentativa.sh:213-227`, `x_4_provas.txt:1,16`.
- **Tela.** A chamada de `systemd-run` herda os descritores do supervisor. A saída da porta vai para a evidência. Diagnósticos de erro do systemd e exposição de valores do ambiente nessas condições estão [nao verificado]. `bin/tentativa.py:138-151`.

C11 verifica um argumento numa execução bem-sucedida. A mesma cobertura para um segredo passado pelo ambiente está [nao verificado]. `bin/tests/test_tentativa.sh:150-164,213-227`.

## 5. Dispensa

A dispensa exige simultaneamente falha em `systemctl --user show`, execução sem argumento de seleção e sucesso anterior dos quatro casos C10, C12, C14 e C15. Com barramento acessível, o alvo padrão executa os quinze. `bin/tests/test_tentativa.sh:244-254`.

A bateria pode dispensar os onze na própria VM com systemd funcionando no host, pois seu isolamento monta `/run` vazio e separa a rede. A disponibilidade medida é a do barramento dentro desse isolamento. `bin/suite_impacto_host.sh:241-243,456-462`.

A linha fica retida quando um selo posterior cai. Em uma bateria integralmente verde, o coletor aceita qualquer linha iniciada por `DISPENSADOS ` proveniente de `test_tentativa.sh`. Portanto, a autenticidade da frase depende do selo. O ramo normal que executa os quinze não emite a dispensa. `bin/suite_impacto_host.sh:56-90`, `bin/tests/test_tentativa.sh:245-254`.

**O alvo `vm` exige os quinze.** Tem argumento de seleção, não entra na dispensa e falha quando falta barramento. O controle fornecido confirma esse comportamento. `bin/tests/test_tentativa.sh:244-254`, `x_4_provas.txt:1-2,20`.

## 6. Consumidores da bateria

| Consumidor | Efeito da linha nova |
|---|---|
| Volta, `_roda_host` | Repassa a saída para stderr. Aceita rc 0 diretamente. Para rc 1, usa o prefixo do diagnóstico. `bin/volta_intermediaria.sh:16-28`. |
| Impacto | Encaminha stderr e decide pelo retorno do processo. `bin/suite_impacto.py:300-306`. |
| Suíte | Guarda diagnóstico no `.porque`; a seleção de testes vem por stdout separado. `bin/suite.sh:260-281`. |
| Volta completa | Copia `.porque` para o log e conta labels pelo padrão ` <- `. A linha nova não corresponde a esse padrão. `bin/volta_intermediaria.sh:85-87`. |
| Selo do censo | Filtra prefixos conhecidos e exige as linhas próprias da certificação. A dispensa fica fora desse filtro. `bin/tests/test_censo_antes_da_vaga.sh:238-260`. |
| Selos da integração | Conferem ordem, origem da dispensa e preservação do diagnóstico vermelho. `bin/tests/test_suite_impacto.py:761-789`. |

A saída vermelha continua antecedendo e impedindo a publicação dos resumos acumulados. A alteração preserva essa classificação. `bin/suite_impacto_host.sh:56-90`.

Os lançadores externos à cópia e seus eventuais analisadores de log estão [nao verificado].

## 7. Teto e segundo aval

O primeiro aval aceita o teto e o encerramento quando ultrapassado. O segundo aceita uma mudança específica na bateria. Mesmo interpretando essa integração como adicional autorizada, permanecem as 254 linhas do selo novo perante o limite de 250. B1 independe da contagem das linhas de integração. `x_3_avais.txt:1-2`, `x_2_desenho.md:231-235`, `bin/tests/test_tentativa.sh:254`.

## 8. Pronto

O anexo relata os quinze casos verdes na VM, os quinze no alvo padrão, os controles sem barramento, impacto, mundo, ruff, dezoito mutantes mortos e nenhuma sobra. `x_4_provas.txt:1-20`.

A prova dos quinze deverá acompanhar cada pouso que toque o registro, conforme o segundo aval. A semana de uso real da volta continua pendente. É a utilização efetiva do supervisor com a porta real que permitirá verificar a completude das tentativas nessa semana. O desenho condiciona o orquestrador a esse pronto. `x_3_avais.txt:1-2`, `x_2_desenho.md:235-244`. [nao verificado]

## 9. Leitores antecipados

Não identifiquei consumidor operacional do registro no diff fornecido. Existem os leitores internos de `lanca`, `estado` e o selo. A bateria lê uma frase do selo, não o JSONL. `bin/tentativa.py:104,147`, `bin/tests/test_tentativa.sh:44-80`, `bin/suite_impacto_host.sh:75-79`.

C15 pesquisa ocorrências literais de `registro.jsonl` nos arquivos Python e shell de `bin` e `app`. Essa pesquisa tem mordida demonstrada, embora sua cobertura seja limitada à forma literal procurada. `bin/tests/test_tentativa.sh:127-149`.

## 10. Mordida dos dezoito defeitos

| Grupo | Mordida relatada |
|---|---|
| T1–T3 | VM indevidamente verde, dispensa incompleta, falha de C10 aceita. | [nao verificado]
| I1–I3 | Origem incorreta da linha e ordem incorreta dos diagnósticos. |
| M1–M3 | Verde aceitando resultado, forma ou código incompatível. | [nao verificado]
| M4–M6 | Ausência confundida com sucesso, lançamento sem abertura, TERM verde. | [nao verificado]
| M7–M9 | Perda do significado do 75, perda do fechamento após KILL, segredo no diário. |
| N1–N3 | Fechamento órfão, campo duplicado e abertura duplicada. |

O dado apresenta as dezoito mortes com diagnóstico. `x_4_provas.txt:2-19`. Os diffs individuais dos mutantes e a reprodução independente de cada morte estão [nao verificado].

A lacuna mais grave é a interrupção depois de o principal sair zero, com descendente ainda vivo. C2/C3 e C9 exercitam partes distintas dessa sequência. Nenhum deles exige vermelho na combinação de B3. Também falta exercitar a associação do fechamento à invocação correta, objeto de B2. `bin/tests/test_tentativa.sh:165-178,208-212,116-126`.

## Fila

1. **F1 — Durabilidade, disco e edição do arquivo.** Destino ESMERIL, conforme os buracos expressos do desenho. `bin/tentativa.py:31-40`, `x_2_desenho.md:214-224`.
2. **F2 — Consulta de vida e leitura em instantes distintos.** Pode apresentar estado transitório durante nascimento ou término. Destino etapa dos leitores. `bin/tentativa.py:98-117`.
3. **F3 — Duração da parada e descendentes externos.** Destino isolamento da volta e da inteira. `bin/tentativa.py:141-143`, `x_2_desenho.md:219,243`.
4. **F4 — Segredos em ambiente e diagnósticos de falha.** Destino esmeril da exposição da porta. `bin/tests/test_tentativa.sh:213-227`.
5. **F5 — Executor anterior ao pouso.** Uma volta lançada pela versão antiga da porta utiliza seu próprio coletor, que ainda não repete a dispensa. Destino conferência do pouso. `bin/volta_intermediaria.sh:15-18`, `bin/suite_impacto_host.sh:75-89`.
6. **F6 — Limite do censo literal de leitores.** Destino etapa dos leitores autorizados. `bin/tests/test_tentativa.sh:127-149`.

A conclusão decorre do teto literal, das divergências identificadas e da regra de que dúvida bloqueia. `CLAUDE.md:165-172`, `x_3_avais.txt:1-2`.

## 23/12 18:37 · sessao d96e752dc366 · O196 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED na BASE, suite e mutantes na pista | onde: app/ponto/management/commands/recalcular_fechamento.py:78

## Entrega O196 — volta 1

- Comando **+73/-6**, total de 79 linhas de diff. Fotografa `DiaPago` das duas versões, por competência e empresa, em uma consulta por instante. `app/ponto/management/commands/recalcular_fechamento.py:78-89`.
- Imprime contadores por versão e tipo, rubricas alteradas com unidades, inclusive redistribuições com delta líquido zero, e IDs alterados fora de `--colabs`. `app/ponto/management/commands/recalcular_fechamento.py:128-162`.
- JSON ampliado com `colabs`, `dias_antes` e `dias_depois`. DRY apresenta as contagens atuais. Falha na leitura diária final preserva a foto mensal, informa o tipo da exceção e relança o erro. `app/ponto/management/commands/recalcular_fechamento.py:172-238`.
- **14 testes novos**, pela porta `call_command`, com relógio fixado e escrita controlada no banco de teste. O controle da guarda usa o serviço real. `app/ponto/tests/test_o208_contador_do_recalculo.py:50,112-340`.

## Verificações locais

| Verificação | Resultado |
|---|---|
| `py_compile` dos dois arquivos | OK |
| `git diff --check` | OK |
| `git apply --check` dos cinco mutantes | OK |
| `py_compile` dos cinco mutantes | OK |
| RED na BASE, suite e morte efetiva dos mutantes | [nao verificado] | [nao verificado]

Diff restrito aos dois arquivos autorizados, conferido por `git status --short`. A certificação permanece com Code e opus.

LEI-AKITA: origem=recalcular_fechamento.py::foto_dia, testemunha=FechamentoMensal e DiaPago gravados, RED=apply que move exclusivamente DiaPago, quem-mais-le=O208 e consumidores da saída/JSON, juizes novos=0, padrao=CQRS com projecoes reconstruiveis

`CLAUDE.md:11-30`, `app/docs/GLOSSARIO.md:25`.

## RED esperado por teste [nao verificado]

Resultados dinâmicos [nao verificado]. Todas as linhas abaixo referem-se a `app/ponto/tests/test_o208_contador_do_recalculo.py`.

| Linha | Caso | RED esperado na BASE | Mutação que deve matar |
|---|---|---|---|
| 137 | Dia muda, soma mensal igual | Ausência do contador de dois dias mudados | Ignorar redistribuição com delta líquido zero |
| 160 | Só oráculo muda | Ausência do contador do oráculo | M1 |
| 170 | Linha zerada apagada | Ausência de `apagadas=1` | M3 |
| 177 | Linha zerada incluída | Ausência de `incluidas=1` | Zerar inclusões |
| 188 | Recriação idêntica | Ausência do contador diário zerado | M2 |
| 204 | Só mês muda | Ausência da foto diária intacta | Suprimir foto diária quando só o mensal muda |
| 213 | Outra empresa | Ausência do contador restrito à empresa | M4 |
| 224 | Alteração fora de `--colabs` | Ausência da alteração e do alerta | Recortar a fotografia pela lista solicitada |
| 240 | Ajuste mensal | Ausência dos contadores separados | M5 |
| 252 | Furo, detalhe e limiar | Ausência do contador de três linhas mudadas | Omitir metadados ou alterar o limiar |
| 275 | DRY | Ausência das contagens atuais | Retirar apresentação diária do DRY |
| 291 | Guarda 09 | Ausência da foto diária intacta | Omitir fotografia na competência guardada |
| 305 | Erro antes | Exceção esperada não ocorre | Omitir leitura inicial ou engolir sua falha |
| 317 | Erro depois | Exceção esperada não ocorre | Engolir a falha final ou abandonar a foto mensal |

## Quem mais lê

- O208 importa `RUBRICAS` e `foto`. `app/ponto/tests/test_o208_contador_do_recalculo.py:36`.
- Guarda c11n lê `processados` do JSON. `app/ponto/tests/test_feriado_guarda_c11n.py:207-214`.
- Guarda 10 B verifica rótulos, caminho da foto, DRY e vigia. `app/ponto/tests/test_guarda_10_b.py:69-111`.
- `aplicar_janela_he_total` chama a porta por empresa. `app/ponto/management/commands/aplicar_janela_he_total.py:137-146`.
- Operador confere o escopo e identifica reversões individuais. `app/docs/PENDENTES_RONALD.json:3043-3050`.

## Mutantes

Patches independentes sobre a cópia curada. Aplicabilidade verificada com `git apply --check`. Morte efetiva [nao verificado].

**M1 — ler somente motor.** Caso que deve matar o mutante em `app/ponto/tests/test_o208_contador_do_recalculo.py:160`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -78,7 +78,7 @@
 def foto_dia(mes, ano, empresa_id=None):
     """DiaPago gravado por versao e tipo, inclusive os ajustes sem data."""
     from ponto.models import DiaPago
-    qs = DiaPago.objects.filter(mes=mes, ano=ano, versao__in=VERSOES)
+    qs = DiaPago.objects.filter(mes=mes, ano=ano, versao='motor')
     if empresa_id:
         qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
```

**M2 — comparar por PK.** A recriação idêntica passa a indicar inclusão e exclusão. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:188`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -83,7 +83,7 @@
         qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
-            'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
+            'colaborador_id', 'pk', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
         linha['data'] = linha['data'].isoformat() if linha['data'] is not None else None
         grupos[linha['versao']][linha['tipo']].append(linha)
     return grupos
@@ -136,7 +136,7 @@
                 continue
             totais = [0] * 5
             for tipo, linhas in grupos.items():
-                a, b = ({(l['colaborador_id'], l['data']): l for l in registros}
+                a, b = ({(l['colaborador_id'], l['pk']): l for l in registros}
                         for registros in (linhas, depois[versao][tipo]))
                 incluidas, apagadas = b.keys() - a.keys(), a.keys() - b.keys()
                 mudadas, rubricas_mexidas = set(), set()
```

**M3 — ignorar linha apagada.** A exclusão zerada deixa de ser contada. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:170`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -138,9 +138,9 @@
             for tipo, linhas in grupos.items():
                 a, b = ({(l['colaborador_id'], l['data']): l for l in registros}
                         for registros in (linhas, depois[versao][tipo]))
-                incluidas, apagadas = b.keys() - a.keys(), a.keys() - b.keys()
+                incluidas, apagadas = b.keys() - a.keys(), set()
                 mudadas, rubricas_mexidas = set(), set()
-                for chave in a.keys() | b.keys():
+                for chave in b.keys():
                     la, lb = a.get(chave, {}), b.get(chave, {})
                     rubricas = {r for r in RUBRICAS_DIA if abs(la.get(r, 0) - lb.get(r, 0)) >= LIMIAR}
                     rubricas_mexidas.update(rubricas)
```

**M4 — retirar recorte de empresa.** A linha da outra empresa entra na fotografia. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:213`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -79,8 +79,6 @@
     """DiaPago gravado por versao e tipo, inclusive os ajustes sem data."""
     from ponto.models import DiaPago
     qs = DiaPago.objects.filter(mes=mes, ano=ano, versao__in=VERSOES)
-    if empresa_id:
-        qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
             'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
```

**M5 — misturar ajuste com dia.** Os contadores por tipo deixam de representar o gravado. Caso em `app/ponto/tests/test_o208_contador_do_recalculo.py:240`.

```diff
diff --git a/app/ponto/management/commands/recalcular_fechamento.py b/app/ponto/management/commands/recalcular_fechamento.py
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -85,7 +85,7 @@
     for linha in qs.order_by('colaborador_id', 'data').values(
             'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
         linha['data'] = linha['data'].isoformat() if linha['data'] is not None else None
-        grupos[linha['versao']][linha['tipo']].append(linha)
+        grupos[linha['versao']][DiaPago.TIPO_DIA].append(linha)
     return grupos
 
 
```

**Pronto para a pista.** Construção e verificações estáticas concluídas. Certificação dinâmica [nao verificado].

## 23/12 18:32 · sessao 95f44be7a2c3 · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: seguir rito de pouso | onde: app/templates/core/_copiloto.html:171

1. **Envio.** Clique, Enter e tecla repetida passam por `enviar()`. A segunda pergunta espera. Fechar, reabrir ou alternar IA/Pautas conserva a trava. Outra aba do navegador ou nova página permite outro envio. Restaurar histórico apenas desenha bolhas. (`_copiloto.html:171`, `:153`, `:198`, `:272`, `:337`)

2. **Estado.** Escrevem `env.disabled` as linhas 173 e 190. Leem a trava na 171, o navegador pelo botão desabilitado e a sonda em `test_smoke_clique_ia_perguntar.py:106`. JSON inválido cai no `catch` e destrava. Exceção síncrona após desabilitar ou conexão que nunca conclui pode manter a trava. Ocorrência real [nao verificado]. (`_copiloto.html:173`, `:190`)

3. **Texto, foco e histórico.** A guarda antecede a bolha e a limpeza do campo. O foco retorna na conclusão. O X oculta, o ícone da navbar limpa o histórico, e uma resposta pendente pode repovoá-lo depois. Esses comportamentos já existiam. (`_copiloto.html:142`, `:171`, `:190`, `:201`, `:207`)

4. **Bloqueio do x_4 fechado para o caso de origem.** O corte antigo produziu `HTTPStatusError`. Com o core desistindo primeiro, a medição produziu `ReadTimeout`, contemplado pela frase nova. A configuração declara 75 s e três processos, perante 60 s do core. Corte abrupto com reset e exceção efetiva em produção [nao verificado]. (`x_7_corte_real_medido.txt:2`, `:6`, `docker-compose.mensageria.yml:24`, `app/core/views_ia.py:26`, `:935`)

5. **Teste morde.** Controle com 69 testes verdes, M1 detecta POST duplicado, M2 detecta texto apagado e M3 detecta ausência de destravamento. A sonda dispara ambos os Enter no mesmo turno e força a conclusão. Pode deixar escapar destravamento prematuro assíncrono e falhas de rede real. (`x_3_placar.txt:1`, `:3`, `:4`, `:5`, `app/core/tests/test_smoke_clique_ia_perguntar.py:111`, `:118`, `:144`)

6. **Duas cascas.** O painel entra pela `base.html:418`. O selo percorre transitivamente includes e extends, confirma presença na casca admin e ausência na casca colaborador. (`app/core/tests/test_selo_copiloto_so_na_casca_admin.py:18`, `:35`, `:38`)

7. **Alcance.** O diff acrescenta log de classe da exceção e duração. A frase nova entra no histórico existente. Nenhuma nova escrita de negócio, alteração de permissão, prompt ou modelo. O efeito visual alcança as páginas que incluem o painel admin. (`app/core/views_ia.py:885`, `:935`, `:942`, `_copiloto.html:146`, `app/templates/base.html:418`)

**Fila — destino ESMERIL**

- Ciclo de vida entre páginas, abas e histórico encerrado. (`_copiloto.html:141`, `:201`)
- Conexão pendente indefinidamente e cobertura do destravamento assíncrono. (`_copiloto.html:182`, `test_smoke_clique_ia_perguntar.py:111`)
- Status com JSON válido que não seja objeto. (`app/core/views_ia.py:60`)
- Erro transitório interno do modelo. (`mensageria/nucleo/copiloto.py:664`)

Execuções independentes e comportamento em produção [nao verificado].

## 23/12 18:29 · sessao 84d2675caf67 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: bin/suite_impacto_host.sh:75

## Diff

- `bin/suite_impacto_host.sh:19-90` — seis linhas acrescentadas. Guarda a linha `DISPENSADOS ` de `test_tentativa.sh` e publica-a antes do resumo final da bateria.
- `bin/tests/test_suite_impacto.py:761-789` — 30 linhas acrescentadas, com quatro casos.

## RED-CERTO

| Caso | Base | Cópia | Prova |
|---|---|---|---|
| Dispensa | VERMELHO, linha ausente | Verde | `test_suite_impacto.py:781` | [nao verificado]
| Outro selo | Verde | Verde | `test_suite_impacto.py:768` | [nao verificado]
| Com barramento simulado | Verde | Verde | `test_suite_impacto.py:769` | [nao verificado]
| Vermelho posterior | Verde | Verde | `test_suite_impacto.py:782-789` | [nao verificado]

Execução local de `bin/tests/test_suite_impacto.py` — **90 testes, OK**.

## Mutantes

Os três foram aplicados individualmente com `git apply`, exercitados e revertidos. [nao verificado]

**M1** — captura a dispensa de qualquer selo. Morto pelo controle `outro selo` em `bin/tests/test_suite_impacto.py:781`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -72,7 +72,8 @@
           'censo_antes_da_vaga: origem='*) resumo_censo="$linha" ;;
         esac
       done <<< "$saida"
-    elif [ "${selo##*/}" = test_tentativa.sh ]; then
+    fi
+    if true; then
       while IFS= read -r linha; do
         if [[ "$linha" == 'DISPENSADOS '* ]]; then resumo_tentativa="${selo##*/}: $linha"; fi
       done <<< "$saida"
```

**M2** — imprime imediatamente. Morto pelo vermelho posterior, cujo rc passou de 1 para 71 (`bin/tests/test_suite_impacto.py:787`).

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -74,7 +74,7 @@
       done <<< "$saida"
     elif [ "${selo##*/}" = test_tentativa.sh ]; then
       while IFS= read -r linha; do
-        if [[ "$linha" == 'DISPENSADOS '* ]]; then resumo_tentativa="${selo##*/}: $linha"; fi
+        if [[ "$linha" == 'DISPENSADOS '* ]]; then printf '%s\n' "${selo##*/}: $linha"; fi
       done <<< "$saida"
     fi
     n=$((n + 1))
```

**M3** — imprime depois de `SELOS HOST`. Morto pela comparação da saída em `bin/tests/test_suite_impacto.py:781`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -86,8 +86,8 @@
   # Devolve a prova junto do verde da bateria, preservando o diagnostico inicial [nao verificado]
   # de um selo posterior que cair (a porta de volta classifica por esse inicio).
   if [ -n "$resumo_censo" ]; then printf '%s\n' "$resumo_censo"; fi
+  printf 'SELOS HOST: %d verde(s)\n' "$n" [nao verificado]
   if [ -n "$resumo_tentativa" ]; then printf '%s\n' "$resumo_tentativa"; fi
-  printf 'SELOS HOST: %d verde(s)\n' "$n" [nao verificado]
 }
 
 # Dado do MUNDO: somente comandos fixos do executor, nunca codigo da candidata.
```

## Quem mais lê

- `bin/volta_intermediaria.sh:18-25` — encaminha a saída e classifica o vermelho pelo início.
- `bin/suite_impacto.py:303-306` — propaga a saída e o rc.
- `bin/tests/test_censo_antes_da_vaga.sh:249-256` — seleciona os prefixos do censo e do resumo final.
- `bin/tests/test_suite_impacto_host_mundo.sh:454-498` — verifica os resumos existentes.

LEI-AKITA: origem=bin/suite_impacto_host.sh:75, testemunha=bin/tests/test_tentativa.sh:248, RED=bin/tests/test_suite_impacto.py:761, quem-mais-le=bin/volta_intermediaria.sh:18, juizes novos=0, padrao=n/a (instrumento)

Perguntas de lei: 0 (`CLAUDE.md:31`).

Pendente de certificação pelo Code e opus. Bateria real, selo mundo, prova da VM e produção: [nao verificado].

## 23/12 18:26 · sessao f93ff9555ba0 · IA-RESPONDE-INDISPONIVEL · construtor · origem=Code

RESUMO: verde | proximo: executar RED-CERTO, controles e mutantes nas pistas | onde: app/templates/core/_copiloto.html:171

## Diff

- Uma linha de produto impede novo envio enquanto `env.disabled` estiver ativo, antes de limpar o campo ou desenhar a bolha. `app/templates/core/_copiloto.html:171`
- A liberação continua no encerramento da cadeia de resposta e erro. `app/templates/core/_copiloto.html:188-190`
- Smoke ampliado com dois Enter consecutivos enquanto o primeiro POST permanece pendente. `app/core/tests/test_smoke_clique_ia_perguntar.py:203-223`

## RED esperado

| Caso | Resultado esperado |
|---|---|
| BASE/M1 | Vermelho, dois POSTs durante a espera. Teste:213 | [nao verificado]
| M2 | Vermelho, segunda pergunta apagada. Teste:214 | [nao verificado]
| M3 | Vermelho, botão permanece travado após erro. Teste:221 | [nao verificado]
| Resposta ou erro na cópia | Verde, Enter envia a pergunta preservada. Teste:222 | [nao verificado]
| Clique e campo vazio | Verde, controles existentes. Teste:175,194 | [nao verificado]

Execução desses casos [nao verificado]. A prova da outra casca está indicada no smoke (:18) e reside no grafo de includes de `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-44`.

## Mutantes

Os três patches passaram em `git apply --check` sobre a cópia. A morte pelos testes permanece [nao verificado]. [nao verificado]

**M1 — retirar a trava**

```diff
diff --git a/app/templates/core/_copiloto.html b/app/templates/core/_copiloto.html
--- a/app/templates/core/_copiloto.html
+++ b/app/templates/core/_copiloto.html
@@ -168,7 +168,6 @@
           if(!mudo){guardar(quem,texto,cor);}
         }
         function enviar(){
-          if(env.disabled)return;
           var q=(txt.value||'').trim(); if(!q)return;
           bolha('Voce',q,'#f1f3f4'); txt.value=''; env.disabled=true;
           var fd=new FormData(); fd.append('pergunta',q);
```

**M2 — travar depois de limpar**

```diff
diff --git a/app/templates/core/_copiloto.html b/app/templates/core/_copiloto.html
--- a/app/templates/core/_copiloto.html
+++ b/app/templates/core/_copiloto.html
@@ -168,9 +168,10 @@
           if(!mudo){guardar(quem,texto,cor);}
         }
         function enviar(){
+          var q=(txt.value||'').trim(); if(!q)return;
+          txt.value='';
           if(env.disabled)return;
-          var q=(txt.value||'').trim(); if(!q)return;
-          bolha('Voce',q,'#f1f3f4'); txt.value=''; env.disabled=true;
+          bolha('Voce',q,'#f1f3f4'); env.disabled=true;
           var fd=new FormData(); fd.append('pergunta',q);
           try{
             var hist=JSON.parse(localStorage.getItem(CHAVE)||'[]').slice(-6)
```

**M3 — liberar somente após sucesso**

```diff
diff --git a/app/templates/core/_copiloto.html b/app/templates/core/_copiloto.html
--- a/app/templates/core/_copiloto.html
+++ b/app/templates/core/_copiloto.html
@@ -185,9 +185,9 @@
               if(!r.ok){throw new Error('http '+r.status);}
               return r.json();
             })
-            .then(function(d){bolha('IA-HASNER',d.resposta||'Sem resposta agora.','#e8f0fe');})
+            .then(function(d){bolha('IA-HASNER',d.resposta||'Sem resposta agora.','#e8f0fe');env.disabled=false;})
             .catch(function(e){bolha('IA-HASNER','Nao consegui falar com o assistente agora ('+e.message+').','#fee2e2');})
-            .then(function(){env.disabled=false;txt.focus();});
+            .then(function(){txt.focus();});
         }
         function abrirPainel(){
           p.style.display='flex'; b.classList.add('hx-ia-aberto');
```

## Censo de leitores e escritores

- Clique e Enter chamam `enviar()` em `_copiloto.html:272-273`.
- Escritores de `env.disabled` em `_copiloto.html:173,190`.
- Leitores do template em `app/core/tests/test_ia_perguntar_rbac.py:187`, `test_contract_copiloto_dataset.py:83,163`, `test_selo_volta_ao_contexto.py:370,618`, `app/pautas/tests/test_selo_janela.py:42` e `test_selo_p2b_render.py:23`.

## Conferência

Sintaxe Python validada por AST e sintaxe JavaScript por V8, incluindo o stub e as sondas, sem execução. `git diff --check` passou nos dois arquivos autorizados. [nao verificado]

Django, Chromium, RED, mutantes em execução e suite [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]

LEI-AKITA: origem=app/templates/core/_copiloto.html:170, testemunha=app/docs/LEIS-UI.md:56, RED=app/core/tests/test_smoke_clique_ia_perguntar.py:203, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth / fonte unica (app/docs/GLOSSARIO.md:11, realizado pela leitura de env.disabled em _copiloto.html:171)

## 23/12 18:26 · sessao 2567118bd337 · O196 · verificador · origem=Code

RESUMO: verde | proximo: liberar o pouso A conforme os recibos | onde: app/docs/CORTES.md:1568

### 1. Alcance do aval

Libera o B3 da ORDEM-CADASTRO-CELULA para **ambos os pousos, A e B**. O literal é “opcao (a), pousos A e B”. O PAREI consta como RESPONDIDA. (`x_1_aval.txt:1`, `x_2_pergunta.txt:1`)

A autorização não dispensa os demais selos, a suite verde ou o opus final exigido para B, nem estende a liberação do B3 à O196. (`CLAUDE.md:31-32,175-177`, `x_4_vivo.md:15-16`) [nao verificado]

### 2. Ordem entre K1 e O196

O trecho decisivo é “relanca a bateria de host do pouso A assim que a VM soltar, na frente do O196”. A precedência expressa recai sobre a bateria de A. (`x_1_aval.txt:1`) [nao verificado]

- **Construir O196 em cópia depois da bateria A e antes da bateria B:** não contraria, por si só, o literal do aval. (`app/docs/CORTES.md:1568`, fornecido em `x_4_vivo.md`)
- **Pousar O196 antes de B:** o literal do aval não determina expressamente essa relação. A ordem operacional registrada, porém, põe até o construtor da O196 atrás da bateria B. A L-105 também determina que a raia com suite verde pouse antes de abrir fatia nova na fila 1. (`x_4_vivo.md:4,13-16`, `app/docs/LEIS.md:133`)

Às 18:24, A tinha `rc=0`, 144 selos verdes, mas aguardava liberação do pouso. B ainda dependia de A. (`x_4_vivo.md:33-34`) [nao verificado]

### 3. Arquivos comuns e impedimentos vivos

O pedido da O196 delimita dois arquivos. (`x_3_brief_o196.md:8`)

- `app/ponto/management/commands/recalcular_fechamento.py`
- `app/ponto/tests/test_o208_contador_do_recalculo.py`

O recorte descreve A como cadastro da competência paga e B como pouso que inclui a V3. As listas completas dos arquivos modificados nesses dois pousos estão [nao verificado]. Portanto, a ausência de arquivos comuns está [nao verificado]. [nao verificado]

A regra aplicável à construção paralela diz “Obra que nao cruza ARQUIVO com a que esta na raia anda em AGENTE PROPRIO ao lado”. (`.claude/skills/raias-e-pouso/SKILL.md:36-38`)

Há duas restrições relevantes de ordem e disponibilidade:

- **L-105:** “RAIA COM SUITE VERDE POUSA ANTES DE SE ABRIR FATIA NOVA NA FILA 1”. A ainda aguarda pouso. O enquadramento do relançamento da O196, já aberta às 16:24, como abertura de fatia nova está [nao verificado]. (`app/docs/LEIS.md:133`, `x_4_vivo.md:7,34`)
- **Exclusividade da VM:** o CODEX-COM-BATERIA-V2 foi encerrado às 11:36 e restabeleceu a REGRA DO TETO DE HOST. A bateria B requer VM sem Codex. Isso impede concorrência com a bateria. A disponibilidade efetiva da VM no intervalo anterior a B está [nao verificado]. (`app/docs/CORTES.md:1411,1414,1418`, `x_4_vivo.md:34`)

Quanto ao conteúdo da O196, a foto existente lê `FechamentoMensal`, enquanto o serviço também lavra `DiaPago`. O escopo declarado é compatível com a LEI-AKITA 1, 2, 8 e 10. (`app/ponto/management/commands/recalcular_fechamento.py:57-72`, `app/ponto/services/fechamento.py:1468-1478,1535-1555`, `CLAUDE.md:11-15,29-34`)

### 4. ENTRADA-DE-OBRA

**Teto escrito.** “APETITE: 2 voltas; esta e a 1a, e a 2a so existe para acerto do verificador.” Satisfaz o item (5), “sem teto escrito, nao abre”. (`x_3_brief_o196.md:3`, `CLAUDE.md:277-278`)

### Fila

- Divergência de minuto do rearme, 15:41 no literal e 15:40 no BACKLOG. (`x_1_aval.txt:1`, `app/docs/BACKLOG.md:2234`, fornecido em x_4)
- A reserva da O196 atrás de B é uma decisão operacional registrada, mais restritiva que a precedência expressamente escrita no aval. (`x_4_vivo.md:4`, `x_1_aval.txt:1`)

**Veredito verde.** A sequência registrada permite cumprir integralmente a resposta de Ronald e respeitar as restrições de pouso e bateria. (`x_4_vivo.md:4,13-16,33-34`) [nao verificado]

## 23/12 18:26 · sessao fd527e0269eb · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: seguir pelo PEDIDO 2 | onde: bin/suite_impacto_host.sh:67-84

### 1. Cortes e leis vivas

- **Moratória:** cabe na exceção concedida ao registro. `app/docs/CORTES.md:821`: “excecao a moratoria de ferramenta so para esta fatia”.
- **Duas voltas gastas:** Ronald respondeu sabendo que “as 2 voltas acabaram” (`x_2_pergunta.txt:1`). A opção (a) autoriza a intervenção adicional específica na bateria (`x_1_aval.txt:1`).
- **Dispensa de testes:** `CLAUDE.md:194-196` exige aval para “qualquer atalho (fallback, pular teste, SKIP_TESTS)”. O aval autoriza os 11 casos mediante dispensa escrita e prova na VM (`app/docs/LEIS.md:658`, recorte x_4).
- O corte anterior que proíbe alterações em `suite_impacto_host.sh` e `test_suite_impacto.py` se refere à bateria host_cb1c da obra SELOS-LENTOS-CENSO-300 (`app/docs/CORTES.md:1061-1068`).

### 2. Escopo literal

Os dois pedidos cabem na resposta. A regra decisiva é “ESCOPO DO AVAL E' LITERAL” (`CLAUDE.md:29-30`).

O selo fornecido em x_7 executa C10, C12, C14 e C15 antes da dispensa, nomeia os 11 dispensados e tem o alvo `vm` que exige barramento (`x_7_test_tentativa.sh:244-254`). O PEDIDO 2 completa a obrigação de publicidade da dispensa (`x_3_brief.md:48-56`).

A obrigação recorrente da prova na VM está escrita, com a lacuna operacional descrita no item 4 (`x_3_brief.md:14`).

### 3. JUIZ-FECHADA

**Nenhum dos 12 itens é nomeado** no conteúdo integral do selo fornecido (`x_7_test_tentativa.sh:1-254`).

O critério literal é:

> `return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))`

`bin/codex_pergunta.sh:345-350`. A comparação considera a base e a candidata (`bin/codex_pergunta.sh:406-409`). O diff fornecido altera somente a seleção dos casos (`x_5_reg3.patch`).

**Codex constrói. Opus dá a leitura final com APROVA-DIFF.** O recibo é exigido também para arquivos comuns de `bin/`, conforme `.claude/skills/codex-e-agentes/SKILL.md:24-31` e `bin/disjuntor.py:2576`.

### 4. Garantia dos 11 casos na VM

**Conduta escrita.** O brief diz “E o que o pouso chama” (`x_3_brief.md:14`). [nao verificado]

A porta examinada chama `_roda_host "$WT"` (`bin/volta_intermediaria.sh:76`). A bateria inicializa `args=()` e executa os selos, reservando o argumento especial ao censo (`bin/suite_impacto_host.sh:48-55`).

**Fila:** o brief deixa em aberto quem chama `vm` em cada pouso futuro que tocar o registro, onde guarda a prova e quem confere seu rc. Uma porta que imponha essa obrigação na BASE [nao verificado]. [nao verificado]

### 5. Teto

Está escrito:

- “APETITE: 1 volta. So o arquivo de teste.” (`x_3_brief.md:4`). [nao verificado]
- “esta e a 2a e ultima metade da volta unica do aval; nao ha outra. Ate 6 linhas em bin/suite_impacto_host.sh.” (`x_3_brief.md:40`).

Atende à exigência de teto escrito de `CLAUDE.md:277-280`. O texto integral do aval anterior ESMERIL-REGISTRO-NOVO-2312-1458 [nao verificado].

### 6. Reconferência

**O PEDIDO 2 fecha a divergência anterior no contrato.**

O anexo x_8 confirma que a BASE captura a saída dos selos verdes, preserva apenas `resumo_censo` e imprime o resumo final (`x_8_suite_impacto_host_base.sh:54-84`).

D-1 a D-5 corrigem precisamente essa perda. O RED, os controles e os mutantes cobrem a identificação do selo, a posição da linha e a preservação do diagnóstico vermelho (`x_3_brief.md:48-56`).

Acrescentar `bin/suite_impacto_host.sh` e seu teste cabe no literal “a bateria roda os 4 casos e escreve que dispensou os 11” (`x_1_aval.txt:1`). Trata-se do encaixe técnico previsto em `.claude/skills/paradas-e-avais/SKILL.md:41-46`.

**Fila:** “construindo: so bin/tests/test_tentativa.sh” aparece na coluna **estado** do corte, enquanto a coluna **frase (literal)** contém o aval integral (`app/docs/CORTES.md:450` e `:1565`, recorte x_4). O estado registrado ficou desatualizado diante do PEDIDO 2.

**Fila:** a porta usa `$RAIZ/bin/suite_impacto_host.sh` (`bin/volta_intermediaria.sh:18`). Qual versão dessa porta será executada na prova do primeiro pouso [nao verificado].

A implementação do PEDIDO 2, seu RED/GREEN, os mutantes e a prova efetiva dos 15 casos na VM [nao verificado].

## 23/12 18:23 · sessao f5237722f5a5 · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: verde | proximo: colher construtor_enter e cumprir os portoes do pouso | onde: app/templates/core/_copiloto.html:170

**1. Cortes e leis vivas — sem bloqueio.**

- `app/docs/CORTES.md:1384-1387` — “Proibido: abrir outra volta na tela depois desta”. A restrição pertence à obra TELA-DO-COLAB-NAVEGADOR-V2. Outra moratória geral de tela [nao verificado].
- `app/docs/LEIS.md:116` — “a fila 2 de UI foi descongelada em raia propria, com nucleo intocado”.
- `app/docs/LEIS-UI.md:56-59` — “Toda acao que passa de um segundo trava o proprio botao e diz o que esta fazendo”. A trava do Enter atende à parte que impede a repetição.

**2. Escopo do aval — confere.**

- `app/docs/CORTES.md:1564` (x_4) — “a trava do Enter vai no pouso seguinte, junto da frase de demora”.
- `CLAUDE.md:31` — “ESCOPO DO AVAL E' LITERAL.”
- O brief limita a construção à trava e aos seus testes, sobre a base que contém a frase. Cabe no aval (x_3, D-1 a D-4). [nao verificado]
- Prazo e processos conferidos no código: `docker-compose.mensageria.yml:24` contém `--workers 3 --max-requests 0 --timeout 75`. A entrada em produção consta de `app/docs/BACKLOG.md:2770` (x_4).

**3. Conferência dos sítios — confere.**

| Sítio | Trecho literal |
|---|---|
| `app/templates/core/_copiloto.html:170-172` | `function enviar(){` … `txt.value=''; env.disabled=true;` |
| `app/templates/core/_copiloto.html:189` | `.then(function(){env.disabled=false;txt.focus();});` |
| `app/templates/core/_copiloto.html:271` | `env.addEventListener('click',enviar);` |
| `app/templates/core/_copiloto.html:272` | `if(e.key==='Enter'){e.preventDefault();enviar();}` |

O diff entre os dois hashes confirma que o template, o smoke e os demais leitores citados no brief são idênticos. Em `app/core/views_ia.py`, a BASE contém a frase `DEMOROU` (:31) e a resposta com motivo `demorou` (:939). O HEAD contém apenas o tratamento `servico_fora` (:928-930). A BASE também contém `app/core/tests/test_ia_demora_nao_e_indisponivel.py:40-65`.

Portanto, o pouso conjunto depende de preservar a BASE da frase, conforme x_3, D-4 e `app/docs/CORTES.md:1564` (x_4).

**4. Entrada de obra e rito — mão dupla.**

- Teto desta construção escrito no x_3 — “1 volta, mais 1 de acerto”. `CLAUDE.md:277-281` exige teto escrito e determina reduzir ou encerrar quando estourado. Consumo acumulado das voltas da obra [nao verificado].
- `bin/mao_unica.py:234-250,292` classifica pelos caminhos e autoridades atingidos. Os dois arquivos declarados no brief enquadram-se em mão dupla.
- `.claude/skills/cura-e-selos/SKILL.md:54-57` — “a verificacao FINAL pelo Codex verificador [...] no lugar do opus final; o Code confere o laudo [...] e pousa”. RED-CERTO e inteira verde continuam devidos (`CLAUDE.md:175-178`).

**5. Smoke — obrigatório, do Ronald.**

- `.claude/skills/front-ui/SKILL.md:15` — “template base (base.html/base_app.html e o que eles incluem) so com smoke de clique do Ronald nas DUAS cascas”.
- O include está em `app/templates/base.html:418`. O selo de ambas as cascas existe em `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-45`, conforme a alternativa de prova pelo grafo da skill (:16).
- O smoke automatizado e o clique do Ronald permanecem portões distintos. Execução e resultado [nao verificado].

**Fila**

- O feedback explícito durante a espera previsto pela L5 continua pendente. O botão exibe “Enviar” e apenas muda `disabled` (`app/templates/core/_copiloto.html:124-125,172,189`).
- O comentário sobre o terceiro processo livre (`docker-compose.mensageria.yml:23`) diverge do pico de três perguntas informado em x_2. A correção do comentário consta do PROXIMO fornecido em x_4, fora dos arquivos do brief.

Nenhuma divergência impeditiva identificada nos trechos conferidos.

## 23/12 18:22 · sessao 0eec6e335557 · IA-LEITURAS-LENTAS · verificador · origem=Code

RESUMO: verde | proximo: dossie depois do pouso B da K1 | onde: app/docs/BACKLOG.md:1418

**1. Conferência do aval — VERDE** [nao verificado]

Nenhum conflito identificado com as leis lidas. O aval resolve expressamente a restrição anterior de escopo e mantém os limites de construção.

- `app/docs/PROMPTS.md:4327` (x_4) — “abre a obra com teto de 2 voltas, mesma resposta, atras da K1.”
- `app/docs/LEIS.md:660` (x_4) — “sem lei nova”.
- `.claude/skills/fila-e-dossie/SKILL.md:34-35` — “construtor [...] so abre com `logs/<OBRA>/DOSSIE/`”. O brief respeita essa precedência (`x_3_brief.md:1`).

**2. ENTRADA-DE-OBRA**

| Pergunta | Resposta |
|---|---|
| (1) Já faz ou é produção? | Defeito de desempenho de uma leitura do sistema. `app/docs/BACKLOG.md:1418` (x_4). |
| (2) Quanto afeta? | 6.881 chamados vivos na sombra, leitura de 23,6 s, sendo 15,6 s em 5.967 consultas. `x_2_pergunta.txt:1`. Colaboradores, dias e minutos por competência exigidos por `CLAUDE.md:263-269` — [nao verificado]. |
| (3) Cabe em saída existente? | Lista ao DP, cadastro e aviso não eliminam o custo da leitura executada pelo sistema. `CLAUDE.md:270-272`, `app/chamados/services/juizes_do_dia.py:92-98`. |
| (4) Depende de juiz em obra? | A precedência da K1 está expressa. A dependência de autoridade ainda em unificação deve ser conferida pelo dossiê. `CLAUDE.md:273-276`, `app/docs/BACKLOG.md:1418` (x_4). |
| (5) Apetite? | **Teto escrito de duas voltas**, conforme exigido por `CLAUDE.md:277-282`. Confirmado em `x_1_aval.txt:1` e `app/docs/CORTES.md:1567` (x_4). |

**3. Escopo literal e ordem**

`CLAUDE.md:31` — “Aval condicional que nao fecha na condicao = **PAROU** com o numero.”

“Mesma resposta” proíbe alterar predicados, universos, classificação e números entregues ao assistente. A autoridade permanece a existente, conforme `CLAUDE.md:14-16` — “leem a mesma autoridade”.

“Atras da K1” impõe concluir primeiro seus pousos, conforme `app/docs/BACKLOG.md:1418` (x_4) — “atras dos pousos da K1”. A conclusão efetiva do pouso B está [nao verificado].

**4. Leitura e contador no código**

- **Fila-idade:** `mensageria/nucleo/ferramentas.py:1156` — `idade = core_client.fila_idade(cliente)`. A frase “toda pergunta” tem uma exceção: `mensageria/nucleo/ferramentas.py:384-386` condiciona essa leitura a `if not _estrategia`.
- **Contador:** `app/chamados/services/fila.py:134` — `'sem_dia_do_fato': _sem_dia()`. A função está em `app/chamados/services/juizes_do_dia.py:75`.
- **Origem das consultas:** `app/chamados/services/juizes_do_dia.py:93-94` carrega os chamados com `celula_id` e chama `dias_do_fato(vivos)`. O laço em `app/chamados/juizes.py:190-191` alcança `return chamado.celula.data` na linha 103, sem a célula previamente carregada.
- **Leitores:** o contador integra o JSON da API (`app/api/views_mensageria.py:686`). O assistente não utiliza esse campo (`mensageria/nucleo/ferramentas.py:1161-1192`). Há consumidores diretos nos testes (`app/chamados/tests/test_e0_juizes_contador.py:124-148`). Consumidores externos da API estão [nao verificado].

**5. Sobreposição com obras vivas**

O recorte x_4 registra a dependência da ORDEM-CADASTRO-CELULA, mas não contém o conjunto de arquivos das obras em voo. Sobreposição efetiva de arquivos — [nao verificado].

Vale `app/docs/CORTES.md:920` — “Se sim, nao abre: vira fatia k/N da dona.”

**Fila de conferência:** a exceção à leitura de fila-idade, a medida de impacto da pergunta (2) e o censo de sobreposição permanecem pendentes nos limites acima. Nenhuma divergência impeditiva demonstrada pelos anexos e pelo código lido.

## 23/12 18:22 · sessao ff36f561dda2 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code executar controles na VM e matar mutantes | onde: bin/tests/test_tentativa.sh:247

### Diff

- `bin/tests/test_tentativa.sh:13,244` admite `vm` para executar os 15 casos.
- `bin/tests/test_tentativa.sh:245-250` dispensa explicitamente os 11 casos somente na chamada sem argumento e sem barramento.
- `bin/tests/test_tentativa.sh:251-254` preserva a exigência de barramento nas demais chamadas.
- Diff restrito ao arquivo autorizado. Corpos dos casos, prazo de 53 segundos e limpeza preservados (`bin/tests/test_tentativa.sh:5,18-30,102-243`).

### RED e controles

Executados com `XDG_RUNTIME_DIR` apontando para uma pasta vazia e `DBUS_SESSION_BUS_ADDRESS` removido do ambiente.

| Ensaio | Resultado observado |
|---|---|
| BASE, sem argumento | Quatro verdes, VERMELHO BARRAMENTO, rc 1 (`:246-248` da base) |
| Cópia, sem argumento | Quatro verdes, linha DISPENSADOS, rc 0 (`:246-250`) |
| Cópia, `vm` | VERMELHO BARRAMENTO, rc 1 (`:252`) |
| Cópia, `C1` | VERMELHO BARRAMENTO, rc 1 (`:252`) |
| Cópia, `todos` explícito | VERMELHO BARRAMENTO, rc 1 (`:252`) |
| Com barramento, sem argumento ou `vm` | Esperados 15 verdes (`:244-254`) [nao verificado] |

`bash -n` e `git diff --check` passaram.

### Mutantes

Os três patches passaram em `git apply --check` contra a cura. Execução dos mutantes pendente de certificação pelo Code.

**M1 — dispensa indevida no alvo `vm`.** O controle `vm` sem barramento deve matar o mutante pelo rc.

```diff
--- a/bin/tests/test_tentativa.sh
+++ b/bin/tests/test_tentativa.sh
@@ -244,7 +244,7 @@
 roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then "$1"; echo "VERDE $1"; fi; } [nao verificado]
 if systemctl --user show -p Version --value > "$base/bus" 2>&1; then barramento=1; fi
 for c in C10 C12 C14 C15; do roda "$c"; done
-if (( ! barramento && $# == 1 )); then
+if (( ! barramento )) && { (( $# == 1 )) || [[ $alvo == vm ]]; }; then
     echo 'DISPENSADOS C1 C2 C3 C4 C5 C6 C7 C8 C9 C11 C13 por falta do systemd do usuario (rodam na prova da VM)'
     exit 0
 fi
```

**M2 — dispensa calada.** A exigência da linha completa com os 11 nomes deve matar o mutante.

```diff
--- a/bin/tests/test_tentativa.sh
+++ b/bin/tests/test_tentativa.sh
@@ -244,9 +244,8 @@
 roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then "$1"; echo "VERDE $1"; fi; } [nao verificado]
 if systemctl --user show -p Version --value > "$base/bus" 2>&1; then barramento=1; fi
 for c in C10 C12 C14 C15; do roda "$c"; done
 if (( ! barramento && $# == 1 )); then
-    echo 'DISPENSADOS C1 C2 C3 C4 C5 C6 C7 C8 C9 C11 C13 por falta do systemd do usuario (rodam na prova da VM)'
     exit 0
 fi
 caso=BARRAMENTO
 (( barramento )) || falha "sem barramento de usuario: $(cat "$base/bus")"
```

**M3 — C10 falho produz verde.** Na prova, trocar temporariamente o rc esperado de C10 de 90 para 91 (`:105`). A cura deve falhar e o mutante deve produzir verde indevido. Restaurar a sonda após a prova. [nao verificado]

```diff
--- a/bin/tests/test_tentativa.sh
+++ b/bin/tests/test_tentativa.sh
@@ -241,7 +241,10 @@
 assert len(por_id) == 2 and all(v == ['abriu', 'fechou'] for v in por_id.values()), por_id
 PY
 }
-roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then "$1"; echo "VERDE $1"; fi; } [nao verificado]
+roda() { if [[ $alvo == todos || $alvo == vm || $alvo == "$1" ]]; then
+    if [[ $1 == C10 ]]; then ( "$1" ) || :; else "$1"; fi
+    echo "VERDE $1" [nao verificado]
+fi; }
 if systemctl --user show -p Version --value > "$base/bus" 2>&1; then barramento=1; fi
 for c in C10 C12 C14 C15; do roda "$c"; done
 if (( ! barramento && $# == 1 )); then
```

### Leitores e pendências

- `bin/suite_impacto_host.sh:20,48-55` chama o selo sem argumento.
- `bin/tests/test_tentativa.sh:4-5` repassa os argumentos pela chamada `--limitado`.
- **Achado:** o selo emite a linha DISPENSADOS, mas a bateria captura a saída dos selos verdes e imprime seu resumo agregado (`bin/suite_impacto_host.sh:54-84`). A exibição da dispensa no log agregado permanece pendente.
- Execução com barramento real, chamada pelo pouso e certificação dos mutantes [nao verificado]. [nao verificado]
- Aval identificado no anexo `x_1_x_1_aval.txt`. Registro pelo identificador informado em `app/docs/LEIS.md` [nao verificado].

LEI-AKITA: origem=bin/tests/test_tentativa.sh:245-254, testemunha=systemctl --user:245, RED=sem argumento sem barramento:247, quem-mais-le=bin/suite_impacto_host.sh:55 e bin/tests/test_tentativa.sh:5, juizes novos=0, padrao=n/a (instrumento)

## 23/12 18:21 · sessao d246d4044589 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: conferir a preservacao da dispensa escrita na BASE | onde: bin/suite_impacto_host.sh:54-84

### 1. Cortes e leis vivas

- **Moratória:** a construção está autorizada pela exceção do registro. `app/docs/CORTES.md:821`: “excecao a moratoria de ferramenta so para esta fatia”. O aval novo restringe a intervenção ao teste (`app/docs/CORTES.md:1565`, recorte x_4).
- **Duas voltas gastas:** Ronald respondeu à pergunta que explicitava “as 2 voltas acabaram”. A opção (a) autoriza a intervenção adicional de escopo reduzido (`x_2_pergunta.txt:1`, `x_1_aval.txt:1`).
- **Dispensa de testes:** `CLAUDE.md:194-196` exige aval para “qualquer atalho (fallback, pular teste, SKIP_TESTS)”. O aval recebido autoriza precisamente os 11 casos, condicionado à dispensa escrita e à prova na VM (`app/docs/LEIS.md:658`, recorte x_4).

### 2. Escopo literal do brief

D-1 a D-6 cabem no aval. O alvo `vm`, os controles e os mutantes servem às condições autorizadas (`x_3_brief.md:11-20`).

**Bloqueio:** a bateria da cópia captura a saída dos selos em `saida="$(...)”`. Quando o rc é zero, conserva apenas o resumo específico de `test_censo_antes_da_vaga.sh` e imprime `SELOS HOST: %d verde(s)` (`bin/suite_impacto_host.sh:54-84`).

Assim, a linha de dispensa exigida por D-1 desapareceria do log da bateria pelo caminho normal de execução. Isso impede cumprir a condição literal “a bateria roda os 4 casos e escreve que dispensou os 11” (`x_1_aval.txt:1`). O comportamento desse consumidor na BASE a847cfa5 [nao verificado].

### 3. JUIZ-FECHADA e autores

O juiz considera o conteúdo do selo na base e na candidata. Trecho decisivo:

> `return p.startswith("bin/tests/") and any(_NOME_RE.search(t) for t in ler(p))`

`bin/codex_pergunta.sh:345-356,406-409`.

O conteúdo de `bin/tests/test_tentativa.sh` está ausente da cópia disponível. Se nomeia algum dos 12 itens [nao verificado].

O brief atribui a construção ao Codex. O rito registrado da obra prevê Opus final com APROVA-DIFF (`x_3_brief.md:1-8`, `x_4_vivo.md:9-11`). A classificação definitiva do selo depende da leitura de seu conteúdo (`CLAUDE.md:348-358`).

### 4. Garantia dos 11 casos na VM

É **conduta escrita** no material disponível. D-3 declara “E o que o pouso chama” (`x_3_brief.md:13`). [nao verificado]

A porta de pouso examinada chama `_roda_host "$WT"` e a suite inteira (`bin/volta_intermediaria.sh:75-82`). A bateria chama os selos sem argumento por padrão (`bin/suite_impacto_host.sh:48-55`). Essas portas não exigem o alvo `vm`.

**Fila:** o brief deixa em aberto quem chama `vm` em cada futuro pouso que tocar o registro, onde fica a prova e quem confere seu resultado. A existência dessa garantia mecânica na BASE [nao verificado]. [nao verificado]

### 5. Teto

Escrito expressamente: “APETITE: 1 volta. So o arquivo de teste.” (`x_3_brief.md:3`), atendendo ao requisito de `CLAUDE.md:277-280`. [nao verificado]

**Veredito:** vermelho exclusivamente pela perda da dispensa escrita no caminho da bateria examinada (`bin/suite_impacto_host.sh:54-84`).

## 23/12 18:18 · sessao 875514f6708d · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o selo e o mutante na volta | onde: app/ponto/turnos.py:3457

- **Diff:** quatro ocorrências de `faltam` renomeadas para `ids_faltantes` (`app/ponto/turnos.py:3457-3460`). O conjunto das linhas 3443-3444 e o selo foram preservados.
- **RED esperado:** `test_MORDE_carregador_PLURAL_nao_recebe_um_pk`. Vermelho informado no anexo `x_2_vermelhos.txt:1`. O novo nome atende ao sufixo exigido pelo selo (`app/escala/tests/test_carregadores_contrato.py:56,83`).
- **Mutante:** restaurar `faltam` nas quatro ocorrências. Vermelho esperado pelo mesmo selo.
- **Leitores:** referências locais em `app/ponto/turnos.py:3458-3460` e inspeção por AST em `app/escala/tests/test_carregadores_contrato.py:83`.
- **Validação:** sintaxe Python e `git diff --check` passaram. Selo, mutante e suíte inteira [nao verificado]. Certificação a cargo do Code e do opus verificador. [nao verificado]
- **Padrão:** Identity Map, memo por identidade (`app/docs/GLOSSARIO.md:31`), empregado na carga de folgas (`app/ponto/turnos.py:3456-3461`).

LEI-AKITA: origem=app/ponto/turnos.py:3457, testemunha=app/escala/alimentacao.py:83, RED=app/escala/tests/test_carregadores_contrato.py:83, quem-mais-le=referências locais e selo AST, juizes novos=0, padrao=Identity Map (app/docs/GLOSSARIO.md:31).

Escopo literal do aval cumprido (CLAUDE.md:31).

## 23/12 16:29 · sessao b57388bb7d4b · O196 · leitura · origem=Code

RESUMO: achado | proximo: construtor volta 1 — foto das duas tabelas dentro da porta | onde: app/ponto/management/commands/recalcular_fechamento.py:57

# DOSSIE — O196 — FOTO DA RELAVRATURA

**Entrada:** x_1, linha O196 do BACKLOG, e x_2, ENTRADA-DE-OBRA, fornecidos nos anexos. Teto de duas voltas. Obra de mão única pelo caminho que toca. `app/docs/BACKLOG.md:1663`, `CLAUDE.md:163-165`

**Decisão:** a obra vale duas voltas curtas. Uma relavratura escreve duas tabelas e apresenta como testemunha somente uma delas. Existe também um consumidor do snapshot avulso que precisa ser considerado na migração. `app/ponto/management/commands/recalcular_fechamento.py:57-71`, `app/ponto/services/fechamento.py:1460-1472,1536-1554`, `bin/restore_relavratura_10_2026.py:32`

## 1. Mapa da porta

| Entrada | Caminho |
|---|---|
| Comando manual | `tenant_command recalcular_fechamento --schema=juliani --mes M --ano A [--apply]`. `app/ponto/management/commands/recalcular_fechamento.py:3,77-98` |
| Comando encadeado | `aplicar_janela_he_total` chama a porta com apply por empresa. `app/ponto/management/commands/aplicar_janela_he_total.py:137-146` |
| Tela | Botão de fechamento chama diretamente `recalcular_fechamento_mes`, por POST, e apresenta os colaboradores processados. `app/templates/ponto/fechamento.html:102-111,204-211`, `app/ponto/views.py:1254-1281` |
| Cron | Sem cron próprio do comando. A relavratura mensal também ocorre por evento, inclusive após a geração de células das 05:50. `app/config/crons.py:1239-1248` |
| Script | O snapshot O263 imprime o comando com o escopo congelado para execução pelo operador. `bin/snapshot_o263_comp10.py:173-189` |
| Runbook | A regravação de 22/12 prescreve snapshot prévio, comando com `--colabs --apply` e conferência posterior. `app/docs/CORTES.md:1250` |
| Instrução de outra porta | `aplicar_col900` instrui o operador a executar a relavratura. `app/ponto/management/commands/aplicar_col900.py:252` |

### Prova de uso

| Ocorrência documentada | Evidência |
|---|---|
| 05/10 | Competência 10, 568 processados e 572 fechamentos fotografados. `app/docs/BACKLOG.md:1663` |
| 17/10 | Quatro aplicações registradas com fotos. `app/docs/RELATO-ARQUIVO.md:633-635` |
| 05/12 | Quatro aplicações da competência 11, todas rc=0. `app/docs/RELATO.md:11619-11620` |
| 22/12 | Seis colaboradores processados, seis fechamentos mexidos de 625. `app/docs/RELATO.md:1675` |

Há prova documental de pelo menos cinco aplicações em dezembro nesses dois registros. Frequência total, distribuição por competência e conteúdo atual de `logs/` [nao verificado]. `app/docs/RELATO.md:11619-11620,1675`

O censo histórico da tela registrava zero uso em 18/09. Essa medida era da porta HTTP. `app/docs/CENSO_PORTAS.md:1-5,100`

**Decisão apoiada na saída:** conferir a aplicação contra o escopo e o DIFF autorizado, decidir manter ou reverter e identificar colaboradores para reversão individual. `app/docs/PENDENTES_RONALD.json:2726,3043-3050`

## 2. Censo de escritores e leitores

### 2.1. Dentro da relavratura

| Estado | Escritor | Leitor da fotografia |
|---|---|---|
| `FechamentoMensal` | `recalcular_fechamento_mes`: obtém ou cria a linha e persiste campos calculados. `app/ponto/services/fechamento.py:1198-1218,1395-1458` | `foto()`, com `CAMPOS` canônico. `app/ponto/management/commands/recalcular_fechamento.py:34,54-71` |
| `DiaPago`, motor | A mesma relavratura chama `dia_pago.lavrar`. A lavra apaga as linhas anteriores e recria as da versão correspondente. `app/ponto/services/fechamento.py:1459-1509`, `app/ponto/services/dia_pago.py:354-382` | Ausente da foto. `app/ponto/management/commands/recalcular_fechamento.py:57-71` |
| `DiaPago`, oráculo | Lavra separada por versão desde a competência 10/2026, após sucesso do motor, com savepoint próprio. `app/ponto/services/fechamento.py:1515-1555` | Ausente da foto. `app/ponto/management/commands/recalcular_fechamento.py:57-71` |

A recusa da lavratura diária preserva o estado anterior nos caminhos previstos pelo serviço. Falhas do motor e do oráculo têm tratamento distinto. `app/ponto/services/fechamento.py:1507-1514,1556-1594`

`processados` é o retorno da relavratura em colaboradores processados. Uma contagem positiva não certifica que as duas versões diárias foram lavradas para todos. `app/ponto/services/fechamento.py:1507-1594,1629-1634`

### 2.2. Chamadores diretos do serviço

Censo estático das chamadas nominais fora dos testes em `app/` e `bin/`. Essas chamadas passam pelo serviço, enquanto a foto de O196 pertence ao comando. [nao verificado]

- Tela e folha — `app/ponto/views.py:1280`, `app/folha/views.py:203-204`, `app/folha/management/commands/simular_folha.py:123,130`.
- Reconciliação, folgas e regeneração — `app/chamados/reconciliador.py:1760`, `app/escala/folgas.py:998,1049`, `app/ponto/portas/regen_exportada.py:287`.
- Leituras e provas — `app/ponto/services/diff_frota.py:84,87`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`, `app/scripts/medir_custo_frota_razao.py:58`.
- Comandos — `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/management/commands/lavrar_dias_pagos.py:108`, `app/ponto/management/commands/plano_b_no_dinheiro.py:110`, `app/ponto/management/commands/folga_que_sumiu.py:70`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `app/ponto/management/commands/diff_reclassificar_partido.py:194`, `app/ponto/management/commands/desvio_o68b.py:94`, `app/ponto/management/commands/diff_calculador.py:128,143`.
- Instrumentos — `bin/r5_idempotencia_frota.py:117`, `bin/diff_o118_col221.py:16`, `bin/ensaio_reversao_o263_sombra.sh:196`.
- Chamadas internas, incluindo leitura, eventos e revisão — `app/ponto/services/fechamento.py:579,586,2277,2357,2402,2444,2516`.

A ampliação da fotografia fica no comando, dispensando migração desses chamadores do serviço. `app/ponto/management/commands/recalcular_fechamento.py:117-135`

### 2.3. Leitores do gravado

| Autoridade | Leitores relevantes ao caminho |
|---|---|
| Mensal | Fechamento na tela, cartão e folha. `app/ponto/views.py:1016-1019,1106,1162-1163`, `app/relatorios/cartao_pela_celula.py:49-65`, `app/folha/export.py:825-834,902-905` |
| Diário | Calendário, espelho, cartão/PDF, API. `app/colaboradores/services/calendario.py:509,872`, `app/ponto/services/espelho.py:464-466`, `app/relatorios/cartao_pela_celula.py:133-134,336,422`, `app/relatorios/pdf_espelho.py:540,565,615`, `app/api/views.py:1430` |
| Diário | Causas da folha, exportação, gestão e autorização de HE, foto de chamados. `app/folha/causas.py:31`, `app/folha/export.py:1270`, `app/ponto/services/gestao_he.py:256`, `app/ponto/services/autorizacao_he_periodo.py:172`, `app/chamados/services/foto_e4b.py:300` |
| Ambas | Porta de exportação confronta mensal, soma diária e espelho. `app/folha/porta_export.py:396-398,603-629` |

### 2.4. Saída impressa e arquivo da porta

O escritor é exclusivamente `Command.handle` no caminho examinado. `app/ponto/management/commands/recalcular_fechamento.py:110-171`

| Saída atual | Unidade/conteúdo |
|---|---|
| `competencia ... N fechamento(s)` | Linhas mensais na foto inicial. |
| `processados=N` | Colaboradores processados pelo serviço. |
| Tabela de rubricas | Soma mensal antes, depois e delta. |
| `fechamentos_mexidos`, `fechamentos_novos` | Comparação das rubricas mensais, com limiar de 0,005 para diferenças. |
| Lista impressa | Até 40 colaboradores com diferenças mensais. |
| `foto=...` | `/app/logs/recalculo/recalculo_MM-AAAA_<timestamp>.json`. |

`app/ponto/management/commands/recalcular_fechamento.py:38,117-171`

O JSON contém `mes`, `ano`, `empresa`, `processados`, `antes` e `depois`, indexados por colaborador. A foto inicial é coletada antes da aplicação e o arquivo é gravado depois dela. Se a gravação falhar, a porta emite aviso após o recálculo. `app/ponto/management/commands/recalcular_fechamento.py:117-151`

**Consumidores encontrados:**

- Teste O208 importa `RUBRICAS` e `foto`. `app/ponto/tests/test_o208_contador_do_recalculo.py:25,60-95`
- Teste da guarda lê a chave JSON `processados`. `app/ponto/tests/test_feriado_guarda_c11n.py:207-214`
- Testes da guarda verificam os rótulos impressos, o caminho da foto e o comportamento do DRY. `app/ponto/tests/test_guarda_10_b.py:69-111`
- Há uso humano documentado para reversões individuais. `app/docs/PENDENTES_RONALD.json:2726`, `app/docs/RELATO-ARQUIVO.md:19000`

Nenhum parser de produção do JSON de `FOTO_DIR` foi localizado na busca estática, coerente com o censo histórico. Consumidores externos à cópia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:191`

## 3. Leis herdadas

| Lei | Aplicação à O196 |
|---|---|
| LEI-AKITA 1 / L-001 | Cura dentro da porta de relavratura, onde nasce a fotografia do ato. `CLAUDE.md:11-13`, `app/docs/LEIS.md:59` |
| LEI-AKITA 2 / L-002 | A fotografia lê os gravados e reutiliza os campos canônicos da lavra. `CLAUDE.md:14-16`, `app/docs/LEIS.md:60` |
| LEI-AKITA 8 / L-003 | Explicitar a unidade de cada contador. Medir na fonte. `CLAUDE.md:29-30`, `app/docs/LEIS.md:61` |
| LEI-AKITA 4 e 5 | Lei existente e RED primeiro. `CLAUDE.md:18-23` |
| L-092 e L-113 | Respeitar a fronteira vigente da regravação e a guarda das competências protegidas. `app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:817,1126` |
| L-111 | Sítio que perde o último chamador sai no mesmo ato, com sua lápide. `app/docs/LEIS.md:139`, `app/docs/CORTES.md:519` |
| L-117 e L-123 | Lei nova depende de corte literal. O padrão da cura deve existir no glossário. `app/docs/LEIS.md:140,146` |
| L-110 e L-114 | A fotografia mede o efeito do ato. A certificação do cálculo permanece a bateria pela regra. `app/docs/LEIS.md:138,159` |
| L-105 | Mudança de instrumento tem pouso próprio. `app/docs/LEIS.md:133`, `app/docs/CORTES.md:956` |

A guarda de 09/2026 permanece. A de 10/2026 foi retirada pelo corte aplicável. A fotografia deve representar os vetos efetivos por empresa. `app/ponto/services/fechamento.py:30-54,782-818`, `app/docs/CORTES.md:817,1126`

Tocar o gravado protegido exige o `!` aplicável. `CLAUDE.md:193-196`

## 4. Contrato de entrada

### Fonte e chave

| Tabela | Chave lógica | Campos |
|---|---|---|
| `FechamentoMensal` | Colaborador, mês, ano | `CAMPOS` canônico, excluídas as duas chaves da competência. |
| `DiaPago` | Colaborador, mês, ano, data, tipo, versão | `CAMPOS_DIA` e `CAMPOS_AJUSTE` da própria lavra. |

`app/ponto/models.py:316-328,390-393,490`, `app/ponto/management/commands/aplicar_09_corte_b.py:71-79`, `app/ponto/services/dia_pago.py:33-46`

O ajuste mensal possui `tipo='ajuste'` e data nula. É criado pela lavra mesmo quando seus valores são zero. `app/ponto/services/dia_pago.py:367-382`

### Unidades

| Unidade | Campos |
|---|---|
| Horas | `horas_trabalhadas`, `horas_noturnas`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta`, `horas_intra_indenizada`. |
| Horas, ajuste | `horas_reflexo_dsr`, `saldo_banco_horas`. |
| Minutos | `minutos_previstos`, `minutos_abonados`, `minutos_realizados`. |
| Contagem mensal | `turnos_abertos`, `dias_incertos`, `dias_previstos`, `semanas_dsr_ok`, `semanas_dsr_perdido`, `inconsistencias`. |
| Horas, total mensal adicional | `horas_extras`. |

`app/ponto/services/dia_pago.py:33-46`, `app/ponto/models.py:417-451,470-474`, `app/ponto/management/commands/aplicar_09_corte_b.py:71-79`

As subclasses de HE noturna e de feriado já integram seus totais correspondentes. Cada rubrica deve ter sua própria soma. `app/colaboradores/services/calendario.py:868-875`

### Universo

- **Escrita:** `universo_da_competencia` é a autoridade atual. Inclui não desligados e desligados cuja demissão alcança o início da janela da respectiva empresa. A demissão nula exclui o desligado. `app/ponto/services/fechamento.py:511-572`
- **Versões:** fotografar motor e oráculo individualmente, inclusive quando uma versão não possuir linha. `app/ponto/services/dia_pago.py:354-382`
- **Empresa:** a foto atual filtra pela empresa do colaborador quando informada. Aplicar o mesmo recorte à foto diária. `app/ponto/management/commands/recalcular_fechamento.py:59-62`
- **`--colabs`:** o comando restringe a escrita por IDs, mantendo hoje a foto de toda a competência dentro do recorte de empresa. Proponho conservar esse alcance da foto, declarar sua unidade e registrar os IDs solicitados no JSON. Isso permite conferir alterações indevidas fora da lista. `app/ponto/management/commands/recalcular_fechamento.py:89-98,112-134`
- **Exclusões:** ignorar PK recriada e carimbo temporal da lavratura na comparação lógica. Preservar a distinção entre linha ausente e linha existente zerada. Identificar ajustes separadamente. `app/ponto/services/dia_pago.py:354-382`

### Medida disponível

Dados históricos fornecidos em x_1 e x_2:

| Competência 10, 05/10 | Antes | Depois | Saldo de linhas |
|---|---:|---:|---:|
| Motor | 10.720 | 10.759 | +39 |
| Oráculo | 7.703 | 9.221 | +1.518 |
| Total diário | 18.423 | 19.980 | +1.557 |

`app/docs/BACKLOG.md:1663`

O saldo de linhas permite medir a diferença de cardinalidade. Inclusões, exclusões e alterações individualizadas, bem como os minutos afetados, [nao verificado].

O mesmo dado registra 572 fechamentos, 568 elegíveis, zero elegível sem fechamento e quatro fechamentos de não elegíveis. São dois universos diferentes. `app/docs/BACKLOG.md:1663`

Em 13/12, na sombra, a medida foi de 22.288 linhas diárias, 597 colaboradores com linha diária e 625 colaboradores na foto mensal. `app/docs/RELATO.md:8996`, anexo x_2

**Escala:** os totais históricos de 05/10 correspondem a 38.403 linhas diárias lidas entre as duas fotografias. Com a cardinalidade da sombra constante, seriam aproximadamente 44.576 linhas diárias, além das mensais. Tempo, memória e tamanho do JSON [nao verificado]. `app/docs/BACKLOG.md:1663`, `app/docs/RELATO.md:8996`

Proposta de custo mínimo: uma leitura em lote por tabela e instante, reaproveitando as linhas carregadas para os contadores, somas e arquivo. A foto mensal já segue essa forma. `app/ponto/management/commands/recalcular_fechamento.py:57-71`

## 5. Contrato da foto diária

### Reutilização disponível

| Função ou constante | Decisão |
|---|---|
| `CAMPOS_DIA`, `CAMPOS_AJUSTE` | Reutilizar integralmente. São os campos da lavra. `app/ponto/services/dia_pago.py:33-46,354-382` |
| `rubricas_do_dia` | Existe e lê uma linha gravada. Seu recorte de apresentação deixa de fora campos necessários à fotografia completa. `app/ponto/services/dia_pago.py:994-1021` |
| `soma_da_competencia` | Soma canônica existente das rubricas e ajustes de um colaborador por versão. Referência para conferência. `app/ponto/services/dia_pago.py:621-640` |
| `linhas_do_periodo`, `soma_do_periodo` | Leitores por intervalo civil. O recorte é diferente do universo mensal com ajustes. `app/ponto/services/dia_pago.py:836-874,917-940` |

A leitura mais curta é fotografar o lote da competência pelos campos já definidos na lavra. `app/ponto/services/dia_pago.py:33-46,354-382`

### Saída esperada

Para cada versão, motor e oráculo:

- Quantidade de linhas antes e depois, incluídas, apagadas e mudadas pela chave lógica.
- Soma antes, depois e delta de cada rubrica, nas unidades originais.
- No JSON, duas fotografias completas por colaborador, data e tipo, com identificação da versão e ajustes mensais separados.

Contrato proposto a partir da identidade e campos do gravado. `app/ponto/models.py:316-397`, `app/ponto/services/dia_pago.py:33-46,354-382`

A inclusão e a exclusão são diferenças de presença da chave. A alteração é diferença de conteúdo de uma chave presente nos dois instantes. A comparação das rubricas deve ainda distinguir mudanças em `furo_apurado` e `detalhe` que afetam leitores, sem lhes atribuir uma soma financeira. `app/ponto/models.py:358-384`, `app/ponto/services/dia_pago.py:951-991`

Preservar o contrato mensal existente do JSON, em particular `antes`, `depois` e `processados`, e acrescentar a parte diária. `app/ponto/management/commands/recalcular_fechamento.py:144-146`, `app/ponto/tests/test_feriado_guarda_c11n.py:213`

A saída deve dizer expressamente **colaboradores processados**, **linhas mensais fotografadas** e **linhas de DiaPago por versão**. `CLAUDE.md:29-30`

## 6. Matriz RED

Casos a construir pela porta real, com fixtures controladas. Execução dos RED nesta leitura [nao verificado].

| Caso | Resultado exigido | Base |
|---|---|---|
| Mudou somente o dia | Duas linhas da mesma pessoa podem trocar minutos mantendo a soma mensal. Mensal com zero mexidos, diário indicando as duas alterações e seus deltas. | `app/ponto/management/commands/recalcular_fechamento.py:57-71`, `app/ponto/services/dia_pago.py:354-382` |
| Mudou somente o oráculo | Motor e mensal sem diferenças. Alteração aparece no oráculo. | `app/ponto/services/fechamento.py:1536-1554` |
| Mudou somente o mês | Foto mensal acusa alteração. Diário com zero mudanças. | `app/ponto/tests/test_o208_contador_do_recalculo.py:60-95` |
| Nada mudou | Zero diferenças lógicas, inclusive após apagar e recriar linhas com valores idênticos. | `app/ponto/services/dia_pago.py:354-382` |
| Linha apagada | Uma exclusão apenas na versão correspondente, inclusive se a linha valia zero. Delta da rubrica reproduz a remoção. | `app/ponto/services/dia_pago.py:359-382` |
| Linha nova | Uma inclusão, inclusive se os valores são zero. | `app/ponto/services/dia_pago.py:367-382` |
| Ajuste mensal | Ajuste identificado por tipo, separado das datas de dia. | `app/ponto/models.py:316-328`, `app/ponto/services/dia_pago.py:367-382` |
| `--empresa` | Linhas de outra empresa fora da foto e da escrita. | `app/ponto/management/commands/recalcular_fechamento.py:59-62,130-132` |
| `--colabs` | Alterações aparecem nos IDs autorizados. Colaborador fora da lista permanece igual nas duas fotos. JSON identifica a lista solicitada. | `app/ponto/management/commands/recalcular_fechamento.py:89-98,112-134` |
| Não elegível com fechamento | Conta na fotografia do gravado, com zero alteração pela escrita. Contador de processados conserva sua própria unidade. | `app/ponto/services/fechamento.py:511-572`, `app/ponto/management/commands/recalcular_fechamento.py:59-71` |
| DRY | Mostra estado das duas tabelas, sem chamar escritor, sem arquivo de apply e com o vigia existente. | `app/ponto/management/commands/recalcular_fechamento.py:117-126` |
| Competência guardada | Empresa efetivamente protegida mantém mensal e diário. A saída registra o veto; empresa sem exportação segue o comportamento vigente. | `app/ponto/services/fechamento.py:782-818,1124-1156`, `app/ponto/tests/test_feriado_guarda_c11n.py:207-214` |

**RED de origem:** apply que move exclusivamente `DiaPago` aparece hoje com diferença mensal zero e sem qualquer contador diário. `app/ponto/management/commands/recalcular_fechamento.py:133-171`

Caso individual de produção com pessoa, data e minutos [nao verificado].

## 7. Arquivos e obras vivas

### Arquivos previstos

| Volta | Arquivo | Entrega |
|---|---|---|
| 1 | `app/ponto/management/commands/recalcular_fechamento.py` | Foto diária, contadores identificados e extensão do JSON. |
| 1 | `app/ponto/tests/test_o208_contador_do_recalculo.py` | RED da foto exclusivamente diária e casos da matriz. |
| 2 | `bin/snapshot_relavratura_10_2026.py` | Consumir a leitura da fotografia da porta, preservando seu contrato de reversão prévia. |

Escopo fundamentado em `app/ponto/management/commands/recalcular_fechamento.py:57-171`, `app/ponto/tests/test_o208_contador_do_recalculo.py:25,60-95`, `bin/snapshot_relavratura_10_2026.py:20-64`.

### Convivência

| Obra | Interseção |
|---|---|
| ORDEM-CADASTRO-CELULA | K1 viva. Fechamento/publicador registrado em saldo. O196 pode ficar na fotografia. `app/docs/BACKLOG.md:2232`, `app/docs/RELATO.md:1435` |
| DIA-DA-BATIDA-JUIZ-UNICO | Trabalha nos caminhos de `dia_pago.py` e

[truncado em 20000 de 24606 caracteres]

_6894 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
