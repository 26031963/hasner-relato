# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 07:48** · publicado em **19/12/2026 07:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 07:48 · sessao fa167b688b7f · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir REDs, mutantes e fixture externa ao brief | onde: app/ponto/tests/test_col129_teto_vira_lista.py:82

## 1. Construção

**Seis arquivos alterados. 340 linhas inseridas, 102 removidas.** Diff conferido.

| Arquivo | Diff | Alteração |
|---|---:|---|
| `app/ponto/turnos.py:1553` | +55 / −78 | Guarda de continuidade e retirada da composição. |
| `app/escala/utils.py:85` | +75 / −2 | Alimentação dos donos pela juíza existente, sob demanda. |
| `app/core/tests/test_medida_turno_do_par.py:141` | +1 / −4 | Atualização da composição registrada. |
| `app/ponto/tests/test_contract_no_batida_date.py:367` | +1 / −0 | Registro da projeção civil usada pela guarda. |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389` | +155 / −11 | REDs e gabaritos da virada. |
| `app/ponto/tests/test_teto_vira_aviso.py:500` | +53 / −7 | Fixture contínua de col129 e RED da troca artificial. |

`motor_calculo_v2.py` permanece fora do diff.

### Continuidade

A guarda exige um dono presente e idêntico em cada dia entre o menor e o maior dos dias das peças, do fecho proposto e das marcas, inclusive entrada e saída. O segmento histórico também delimita a autorização. `app/ponto/turnos.py:1553-1572`.

A composição, os adiamentos e o `Counter` correspondente foram retirados. `_pks_do_turno` permanece disponível aos demais consumidores. `app/ponto/turnos.py:38,46,1575,1967-2044,2242`.

### Alimentação

O DNA e os papéis transportam uma consulta aos proprietários dos dias. A alimentação usa exclusivamente `vinculo_do_dia` e seus carregadores. `app/escala/utils.py:85-169`, `app/escala/alimentacao.py:240-298,346-371`.

O mapa de papéis vazio conserva valor lógico verdadeiro enquanto carrega essa alimentação, permitindo sobreviver ao `or None` do motor partido. Suas chaves e valores continuam representando os papéis da ata. `app/ponto/turnos.py:1620-1627,1823`, `app/ponto/motor_calculo_v2.py:523-551`.

O turno vivo passou a receber também o DNA da janela, usando a carga de células compartilhada com a ata. Essa alteração permite alcançar o julgamento do teto civil pela mesma geometria. O impacto sobre os demais casos de presença está [nao verificado]. `app/ponto/turnos.py:2340-2399`.

### Portas

| Porta | Alimentação |
|---|---|
| Histórico | `app/ponto/turnos.py:2040` |
| Financeira por fatia | `app/ponto/services/fechamento.py:404-417` |
| Espelho | `app/ponto/services/espelho.py:1191,1225` |
| Dia do motor | `app/ponto/motor_calculo_v2.py:983-985` |
| Turno vivo | `app/ponto/turnos.py:2398-2399` |
| Tentativa da API | `app/api/views.py:591`, `app/api/views_core.py:574`, `app/ponto/turnos.py:3159` |

Chamadas geométricas avulsas conservam o gabarito puro quando todas as marcas carecem do atributo `colaborador_id` e a alimentação de vínculo está ausente. As fixtures puras de C9 usam essa representação. `app/ponto/turnos.py:1558-1559`, `app/ponto/tests/test_teto_vira_aviso.py:47-74`.

**Limite da alimentação:** o partido chamado sem células alimentadas ainda pode perder o dono ao projetar o DNA. Nesse caso, a guarda conserva a separação das marcas reais, conforme D5. `app/ponto/motor_calculo_v2.py:523-551`, `app/ponto/turnos.py:1556-1566`. Execução [nao verificado].

## 2. Asserções antigas alteradas

| Caso | Gabarito anterior → atual | Motivo |
|---|---|---|
| R4 | Um fechado → aberto e órfã. C9 fechado → separado. | Troca de dono. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:515-522` |
| Templates diferentes | Um fechado → duas peças e C9 separado. | Continuidade depende do vínculo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:524-531` |
| Duas órfãs | Duas peças → três peças. E–S1 fechado → E aberta e S1 órfã. C9 fechado → separado. | Preservação das três marcas e do carimbo de E–S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:570-582` |
| Três vínculos sem reivindicação concorrente | Um fechado → duas peças. C9 fechado → separado. | A concordância geométrica perdeu a autorização de compor vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:601-608` |

A fixture de col129 passou a ter vínculo contínuo. No misto, permanece a troca diurno–noturno em D. As asserções dos onze mais três pares foram preservadas. `app/ponto/tests/test_teto_vira_aviso.py:500-523,540-582`.

## 3. REDs pelas portas reais

Todos escritos com relógio fixo. Execução e motivo efetivo de falha [nao verificado].

| RED | Teste | [nao verificado]
|---|---|
| B1 — 1.050/732 min | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619` |
| B1 — dissenso de 870 min | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:533` |
| B2 — tentativa R4 | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389` |
| B2 — vínculo contínuo | Controle chamado pelo RED R4. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:408-423` |
| R5 — 780/732 min dentro de A | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631` |
| Motor partido, papéis vazios | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425` |
| A→B→A | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457` |
| Dia sem dono | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:470,546` |

O RED próprio da troca artificial de col129 inclui histórico, tentativa, marca gravada, motor, dia do motor, turno vivo, espelho e C9. `app/ponto/tests/test_teto_vira_aviso.py:604`.

## 4. Sete mutantes para o rito RED-CERTO

Cada bloco representa uma mutação independente. A morte indicada é a esperada por leitura estática [nao verificado].

**M1 — Autorizar incondicionalmente quando faltar segmento.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566 +1566 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
+                if segmento is None or (continuo and segmento[0] <= inicio <= fim <= segmento[1]):
```

RED esperado: dissenso financeiro de 1.050 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619`.

**M2 — Retirar a guarda do histórico.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566 +1566 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
+                if segmento is not None or continuo:
```

RED esperado: R4, duas peças após a gravação. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389,515`.

**M3 — Conferir exclusivamente o dia do fecho.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1555 +1555 @@
-                inicio, fim = min(dias), max(dias)
+                inicio = fim = dia
```

RED esperado: adversarial de 1.050 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619`.

**M4 — Usar marcos como identidade do vínculo.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1561 +1561 @@
-                    donos = carregar_donos(inicio, fim)
+                    donos = marcos_por_dia
```

RED esperado: R4 com templates idênticos pela porta do motor. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389`.

**M5 — Comparar somente os extremos.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563,3 +1563 @@
-                    continuo = dono is not None and all(
-                        donos.get(inicio + datetime.timedelta(days=k)) == dono
-                        for k in range((fim - inicio).days + 1))
+                    continuo = dono is not None and donos.get(fim) == dono
```

RED esperado: A→B→A. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457`.

**M6 — Desligar o aviso para qualquer colaborador com vários donos na janela.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563 +1563,2 @@
-                    continuo = dono is not None and all(
+                    continuo = dono is not None and len({
+                        v for v in donos.values() if v is not None}) == 1 and all(
```

RED esperado: R5, fecho legítimo dentro de A, com B presente na janela financeira. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631`.

**M7 — Deixar o mapa de papéis vazio desaparecer no motor partido.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1627 +1627 @@
-        return bool(len(self)) or hasattr(self, 'donos_da_janela')
+        return bool(len(self))
```

RED esperado: controle interno do partido, que deve fechar mesmo com zero papéis publicados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.

## 5. Consultas

A alimentação reaproveita candidatos fornecidos e geradoras carregadas. Dias que exigem uma carga adicional são resolvidos em lote, com resultado armazenado para o julgamento. `app/escala/utils.py:85-144`.

Selos de custo identificados para a certificação:

- Partido alimentado e carga direta de vínculos: `app/ponto/tests/test_o142_turno_invariante_na_janela.py:447-448,649`.
- Turno vivo singular e em lote: `app/ponto/tests/test_colabs_em_turno_stored.py:46,164`.
- Página situacional: `app/colaboradores/tests/test_situacional_pergunta_em_lote.py:94`.
- Painel operacional: `app/core/tests/test_e4_7iii_lote_d4.py:47`.
- Presença operacional: `app/core/tests/test_e4_7iii_painel_e_presenca.py:305`.
- Grade alimentada: `app/escala/tests/test_grade_alimentada.py:45`.
- Chokepoint da batida: `app/ponto/tests/test_selo_chokepoint_escrita.py:380,394,404`.
- Teto de consultas da API: `app/api/tests/test_f2_teto_consultas_app.py:54`.

Contagens executadas [nao verificado].

## 6. Achado fora do brief

A fixture de `app/ponto/tests/test_col129_teto_vira_lista.py:44-61` cria colaboradores e batidas sem vínculo, fornece DNA por mock e exige a legenda de jornada fechada com aviso em `:82`.

Essa expectativa conflita com D1. O resultado esperado pela nova guarda é **par separado**. A fixture externa aos seis arquivos permanece pendente de adequação. Falha efetiva [nao verificado].

## 7. Conferência estática

- Sintaxe AST dos seis arquivos conferida.
- Censo estático com 9 pareadores e 47 derivações, mantendo os contadores registrados em `app/core/tests/test_medida_turno_do_par.py:131`.
- A composição registrada perdeu também a referência a `_pks_do_turno`, cuja função continua existente. Sua única ligação ao fechamento estático anterior vinha da composição retirada. `app/core/tests/test_medida_turno_do_par.py:133`, `app/ponto/turnos.py:2242`.
- Registro civil conferido nos dois arquivos de produção. `app/ponto/tests/test_contract_no_batida_date.py:367`.
- `git diff --check` verde. HEAD conferido em `656459b2053292e7965a841fcfe538a5c170da07`.

**Suíte Django, REDs, mutantes e selos de consultas [nao verificado].** A certificação cabe ao Code e ao opus verificador. [nao verificado]

**LEI-AKITA** — origem `app/ponto/turnos.py:1566`, testemunha `app/escala/alimentacao.py:240-298`, REDs B1/B2/R5 acima, leitores motor, fatia, espelho, API, turno vivo e histórico, juízes novos 0, padrão juiz único.

## 19/12 07:38 · sessao 3b930890ae4d · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 2 | proximo: Code certificar os seis casos, mutantes e inteira | onde: app/ponto/services/cartorio.py:1495.

**Entrega:** quatro arquivos alterados. Os dois REDs executáveis isoladamente por AST foram reproduzidos na base e passaram na cópia. Os cinco mutantes provocaram falhas nas fatias das asserções existentes. A certificação integral permanece [nao verificado].

## D1 a D5

| Decisão | Alteração | Referência |
|---|---|---|
| D1 | Os dois ramos voltam a chamar diretamente `_regra_do_dia` em `regra=`. `incluir_efeito` é calculado junto de `incluir_razoes` no ramo com batida. | `app/ponto/services/cartorio.py:1485`, `:1495`, `:1626`, `:1657` |
| D2 | Ambiente do OS6 recebe `incluir_efeito=True`. | `app/ponto/tests/test_os6_lastro_sem_banco.py:48` |
| D3 | C2b afirma que o efeito existe e incorpora o valor da própria grade aos insumos esperados. | `app/ponto/tests/test_x1_folga_sem_adesao.py:135`, `:148` |
| D4 | Cadastro pela tela preservado. `desconto_especial` recebe explicitamente a faixa `atestado` mediante `patch.dict`, com limpeza registrada por `enterContext`. | `app/ponto/tests/test_abono_le_catalogo.py:59–63` |
| D5 | Censo dos demais consumidores concluído sem identificar outra alteração necessária. | Referências abaixo. |

### Censo D5

- `app/ponto/tests/test_e3_nb_impressao_memoria.py:22`, `:98`, `:402–412` recompõe a impressão de ausência em novembro com versão 4 explicitamente fixada.
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:143–150` usa grade sintética e versão `None`.
- `app/ponto/tests/test_x1_folga_sem_adesao.py:173–196` recompõe a impressão de ausência aguardando decisão. A própria grade exclui essa cobertura.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1455–1463` intercepta a impressão real, repassando seus argumentos.
- `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177` já contempla a retirada do efeito no seu mutante.

## Os seis REDs da base

Evidência da inteira de 20.858 testes fornecida no anexo x_3. [nao verificado]

| Teste | Motivo do RED na base | [nao verificado]
|---|---|
| `test_relavra_e_idempotencia_com_batida` | Recusa de `desconto_especial` sem faixa. `app/ponto/tests/test_abono_le_catalogo.py:84` (base). |
| `test_relavra_e_idempotencia_sem_batida` | Mesma recusa. `app/ponto/precedencia.py:109`. |
| `test_so_ausencia_aprovada_transporta_o_efeito` | Mesma recusa ao julgar. `app/ponto/tests/test_abono_le_catalogo.py:166` (base). |
| `test_cartorio_lavra_ids_dos_chamados_que_protestaram` | `NameError` de `regra` na fatia executada. `app/ponto/services/cartorio.py:1631` (base). Reproduzido localmente. |
| `test_c2b_folga_com_ausencia_parcial_aprovada_guarda_o_marcador` | Impressão esperada sem o efeito da ausência. `app/ponto/tests/test_x1_folga_sem_adesao.py:148` (base). |
| `test_a_regra_vem_do_helper_unico_e_nao_de_conta_propria` | `ast.Name` onde o selo exige `ast.Call`. `app/ponto/tests/test_o219_versao_da_regra.py:241`. Reproduzido localmente. |

## Mutantes

Todos foram exercitados em memória, mediante extração das funções e asserções reais. Nenhum teste novo foi necessário para os cinco mutantes nas fatias exercitadas. A execução integral dos respectivos testes permanece [nao verificado]. [nao verificado]

### M2 — Ata sem o efeito

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -814,3 +814,1 @@
-    if incluir_efeito and 'ausencia_efeito' in dia:
-        _ata['ausencia_efeito'] = dia['ausencia_efeito']
     if incluir_razoes and _ata['n_orfas']:
```

**RED observado na fatia:** `None != 'desconta'`.

Testes que mordem `test_relavra_e_idempotencia_sem_batida` e `test_relavra_e_idempotencia_com_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:109`.

### M12 — Retirada da versão 6

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -164,1 +163,0 @@
-    (6, '2026-11'),
```

**RED observado na fatia:** `5 != 6`.

Teste que morde `test_horizonte_e_ata_09_sem_efeito`, em `app/ponto/tests/test_abono_le_catalogo.py:146`.

### M13 — Impressão sem o efeito

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -592,3 +592,1 @@
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
     return hashlib.sha256('|'.join(partes).encode()).hexdigest()[:64]
```

**RED observado na fatia:** impressões de `desconta` e `suprime` iguais.

Teste que morde `test_horizonte_e_ata_09_sem_efeito`, em `app/ponto/tests/test_abono_le_catalogo.py:157–159`.

### N1 — Efeito incondicional com batida

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1627,1 +1627,1 @@
-        incluir_efeito = (_regra_do_dia(data) or 0) >= 6
+        incluir_efeito = True
```

**RED observado na fatia:** presença indevida de `ausencia_efeito` na ata v5.

Teste que morde `test_relavra_e_idempotencia_com_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:90`.

### N2 — Efeito incondicional sem batida

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1485,1 +1485,1 @@
-                ata_do_dia(_dia_nb, marcos, dna=cel.dna, incluir_efeito=(_regra_do_dia(cel.data) or 0) >= 6)
+                ata_do_dia(_dia_nb, marcos, dna=cel.dna, incluir_efeito=True)
```

**RED observado na fatia:** presença indevida de `ausencia_efeito` na ata v5.

Teste que morde `test_relavra_e_idempotencia_sem_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:90`.

## Linhas não provadas integralmente

- Lavra e persistência pelos dois ramos de `_julgar_colab_corpo` — `app/ponto/services/cartorio.py:1484–1498`, `:1626–1660` [nao verificado].
- Cadastro pela tela, relavra, aprovação e limpeza da faixa durante o ciclo completo do teste — `app/ponto/tests/test_abono_le_catalogo.py:59–63`, `:75–174` [nao verificado].
- As duas igualdades de impressão de C2b com ORM — `app/ponto/tests/test_x1_folga_sem_adesao.py:150`, `:166` [nao verificado].
- Inteira após a cura e execução integral dos mutantes [nao verificado].

Os quatro arquivos compilam em memória e `git diff --check` passou. Django não foi executado. Nenhum bytecode foi gerado. [nao verificado]

**LEI-AKITA:** juiz único preservado em `app/ponto/services/cartorio.py:1411–1414`. Juízes novos: zero.

## 19/12 07:32 · sessao b628c24ccd31 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar ruff | onde: app/ponto/tests/test_intervalo_he_parcela_f13.py:186

**Cura D1 e D2 aplicada. Diff integral:** [nao verificado]

```diff
diff --git a/app/ponto/tests/test_intervalo_he_parcela_f13.py b/app/ponto/tests/test_intervalo_he_parcela_f13.py
index 191020ca9..23f3fa685 100644
--- a/app/ponto/tests/test_intervalo_he_parcela_f13.py
+++ b/app/ponto/tests/test_intervalo_he_parcela_f13.py
@@ -183,16 +183,16 @@ class IntervaloHEParcelaF13Test(SimpleTestCase):
                 motor._previsto_min = {DIA: 480}
                 motor._intervalo_desc_min = {DIA: 60}
 
-                def parcela(a, z, base):
+                def parcela(motor, a, z, base):
                     p = PeriodoCalculo(entrada=instante(a), saida=instante(z),
                                        efetivo_entrada=instante(a), efetivo_saida=instante(z),
                                        minutos_trabalhados=base)
                     motor._escrever_he_por_par(p, base, p.efetivo_entrada, DIA)
                     return p
 
-                primeira = parcela('00:00', '09:00', 540)
-                segunda = parcela('09:15', '18:15', 540)
-                credito = parcela('18:30', '18:40', 10)
+                primeira = parcela(motor, '00:00', '09:00', 540)
+                segunda = parcela(motor, '09:15', '18:15', 540)
+                credito = parcela(motor, '18:30', '18:40', 10)
                 credito.minutos_intrajornada_indenizada = 30  # destino único do juiz
                 motor._reapurar_he_das_parcelas([segunda, primeira], [credito], DIA)
                 self.assertEqual([p.minutos_intrajornada_indenizada for p in (primeira, segunda, credito)],
```

**Verificações**

- Sintaxe válida. A tabela de símbolos confirma que `motor` passou de variável livre a parâmetro local. [nao verificado]
- Nenhuma asserção, valor, caso ou nome de teste mudou. Confirmado por comparação da AST integral. [nao verificado]
- `git diff --check` passou. Único arquivo alterado: `app/ponto/tests/test_intervalo_he_parcela_f13.py:186`.
- Juízes novos: zero.

**RED e mutante**

O mutante consiste em reverter as quatro linhas alteradas, restaurando a captura de `motor` em `parcela`, na linha 190.

- Ruff B023 na base e no mutante: [nao verificado].
- Ruff na cura: [nao verificado]. Executável indisponível no ambiente.
- Django e suíte: [nao verificado], conforme instrução. [nao verificado]

Certificação reservada ao Code e ao opus verificador.

## 19/12 07:28 · sessao c0fd6e276fab · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar ruff, suite e mutantes | onde: app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90

## 1. Entrega

Os quatro arquivos de teste foram editados. As **114 asserções originais permanecem intactas**, conferidas por comparação AST com as cópias anteriores à edição. [nao verificado]

A emissão lateral do cartório foi isolada conforme o precedente de `app/ponto/tests/test_cobparc7_instante_do_ato.py:148`. Os cenários positivos exigem chamado vivo com origem `reconciliador_c2`.

## 2. Censo dos nove vermelhos e da parcial

| Teste | Premissa antiga | Premissa nova | Fundamento em produção | [nao verificado]
|---|---|---|---|
| `test_MORDE_furo_sem_cobranca_emite` | Nunca bateu | Par aprovado na véspera e emissão pelo C2 | `app/ponto/supra_juiz.py:419` |
| `test_MORDE_falha_da_trilha_do_nascimento_preserva_emissao_e_reate` | Nunca bateu | Adesão anterior e isolamento da emissão lateral | `app/chamados/models.py:3693` |
| `test_MORDE_falha_da_trilha_do_reate_preserva_emissao_e_reate` | Nunca bateu | Adesão anterior e reate real | `app/chamados/services/disputa_emissao.py:490` |
| `test_MORDE_repetir_o_fato_nao_acrescenta_trilha_de_nascimento_ou_reate` | Nunca bateu | Emissão inicial válida, seguida da repetição | `app/chamados/services/disputa_emissao.py:435` |
| `test_MORDE_trilha_de_falha_do_reate_apos_rollback` | Nunca bateu | Reate real com origem registrada antes do rollback | `app/chamados/services/disputa_emissao.py:496` |
| `test_orfao_nasce_com_o_chamado_do_dia` | Nunca bateu | Adesão anterior ao furo cobrável | `app/chamados/services/disputa_emissao.py:490` |
| `test_saida_sem_entrada_tambem` | Nunca bateu, inclusive sem saída | Adesão anterior e saída aprovada no dia cobrado | `app/ponto/services/triagem_batida.py:715` |
| `test_premissa_morta_SEM_o_juiz_de_acordo_nao_carimba_reemite` | Nunca bateu | Adesão anterior, núcleo sem turno aberto e pergunta viva | `app/chamados/reconciliador.py:343` |
| `test_premissa_viva_reemite_e_reata` | Entrada posterior ao dia cobrado | Entrada, turno materializado e pergunta no mesmo dia, conferidos pelo leitor real | `app/chamados/reconciliador.py:84` |
| `test_RED_parcial_com_periodo_o_resto_e_reemitido` | Sem adesão e foto sobrescrita | Adesão anterior, ata real da parcial e ampliação da declaração como fato novo | `app/ponto/services/cartorio.py:383`, `app/ponto/supra_juiz.py:419` |

**Localização da entrega**

- [test_c2_le_o_protesto_que_cobra.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90)
- [test_emissao_reata_orfa.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_emissao_reata_orfa.py:58)
- [test_orfa_sem_candidato.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_orfa_sem_candidato.py:31)
- [test_cobparc_v4_procedentes.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/ponto/tests/test_cobparc_v4_procedentes.py:212)

Resultado dos dez cenários após a edição [nao verificado].

### Decisão sobre a parcial — D5

A primeira declaração cobre 08h–11h e aciona a lavra real. A fixture exige `furo`, `FURO_SEM_COBRANCA`, cobertura parcial e somente S17 apagada. Depois, amplia a declaração até 12h, mediante atualização do fato, preservando integralmente a ata anterior. O leitor real `houve_fato_novo` deve reconhecer a alteração antes da emissão pelo C2. `app/ponto/tests/test_cobparc_v4_procedentes.py:230-280`.

A produção efetiva dessa ata e o cumprimento de D5 dependem da execução pelo Code [nao verificado].

## 3. Asserções originais preservadas

| Arquivo | Originais | Acrescentadas | Retiradas |
|---|---:|---:|---:|
| `test_c2_le_o_protesto_que_cobra.py` | 6 | 19 | 0 |
| `test_emissao_reata_orfa.py` | 62 | 11 | 0 |
| `test_orfa_sem_candidato.py` | 14 | 11 | 0 |
| `test_cobparc_v4_procedentes.py` | 32 | 15 | 0 |
| **Total** | **114** | **56** | **0** |

Contagem conferida estaticamente por função nos quatro arquivos entregues.

### Emissão e trilha

- Pré-adoção, indefinida e concorde continuam com zero chamados. Furo cobrável continua exigindo um chamado e destino preenchido. `test_c2_le_o_protesto_que_cobra.py:74-99`.
- Trilha de nascimento com destino original, cardinalidade de um ou dois eventos, ordem dos eventos, descrição, conteúdo e reconstrução do destino e carimbo. `test_emissao_reata_orfa.py:89-109`.
- Órfã com destino, módulo `batida_ausente`, data correta e ausência de materialização. Saída sem entrada com destino. Cron com zero reates posteriores. `test_emissao_reata_orfa.py:111-143`.
- Controles de desligado, pré-adoção, materialização pelo C1 e retenção na competência entregue. `test_emissao_reata_orfa.py:145-274`.
- Chamado preexistente com mesmo identificador e contagem unitária. `test_emissao_reata_orfa.py:165-181`.
- Rollback com uma tentativa, retorno verdadeiro, destino intermediário existente, destino final nulo, ausência de materialização e chamado intermediário desfeito. `test_emissao_reata_orfa.py:276-307`.
- Repetição com destino preenchido, uma pergunta e trilha idêntica. `test_emissao_reata_orfa.py:309-323`.
- Falhas de auditoria com uma tentativa referente à pergunta testada, destino preservado, ausência de materialização, chamado existente e conteúdo original do evento sobrevivente. `test_emissao_reata_orfa.py:325-364`.
- Reate histórico com célula, data, destino, materialização, pergunta morta, histórico resolvido e contagem unitária. `test_emissao_reata_orfa.py:366`.

### Premissas e parcial

- Premissa morta com pergunta viva, um reate, nenhum carimbo, nenhuma resposta ou validação, disputa aberta, destino preenchido e origem C2. `test_orfa_sem_candidato.py:89-105`.
- Premissa viva com um reate, ausência de materialização, destino preenchido, origem C2 e data correta. `test_orfa_sem_candidato.py:130-136`.
- Cobertura parcial conforme parâmetro, declaração parcial com uma emissão, atestado integral com zero e parcial sem fato novo com zero. `test_cobparc_v4_procedentes.py:247-290`.
- Asserções dos cenários de grade noturna, leitura da célula, âncora, desempate, calendário e auditoria dos espelhos preservadas. `test_cobparc_v4_procedentes.py:81`, `:109`, `:136`, `:163`, `:296`, `:326`.

## 4. Mutantes de produto — RED-CERTO

Os três diffs abaixo tiveram correspondência textual e sintaxe conferidas em memória. A morte dos mutantes permanece [nao verificado].

### M1 — C2 deixa de emitir em dia cobrável

Deve morrer em `test_MORDE_furo_sem_cobranca_emite`, que exige `n == 1`. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:96`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1206,6 +1206,8 @@
                         return False
                     if _outra_cobranca_responde():
                         return False
+        if not _costura_no_vivo:
+            return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M2 — C2 ignora os protestos depois da lavra

Acrescentei `test_RED_pre_adocao_descoberta_na_lavra_veta_a_emissao`. A foto inicial admite cobrança, mas a primeira batida posterior ao dia deve levar a lavra real a `FURO_PRE_ADOCAO`. A testemunha de `abrir` exige que o C2 sequer tente a emissão. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:106`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1080,7 +1080,7 @@
         # celula, `batida_ausente` nao nasce: corte 10/09, ver `ponto/marcos.py::celula_veta_cobranca`).
         from escala.models import CelulaDia as _Cel_c2
         from ponto.services.furos_sem_cobranca import PROTESTOS_QUE_COBRAM as _PQC_c2
-        if not costura_no_vivo:
+        if not costura_no_vivo and instante_lavra is None:
             _prot_c2 = _Cel_c2.objects.filter(colaborador_id=colab.pk, data=data_ctx).values_list(
                 'protestos', flat=True).first()
             if not (set(_prot_c2 or []) & set(_PQC_c2)):
```

### M3 — C2 abre o chamado e deixa a pergunta órfã

Deve morrer em `test_orfao_nasce_com_o_chamado_do_dia`, que exige o destino persistido e confere a trilha do reate. `app/chamados/tests/test_emissao_reata_orfa.py:111-125`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1250,6 +1250,8 @@
         _d_c2 = dia_do_turno_da_celula(_dt.date.fromisoformat(str(data_ctx)[:10]))  # dia do chamado do dia (P13)
     except ValueError:
         _d_c2 = None          # contexto sem dia parseavel: a porta nao data
+    if ch_novo.status_local in VIVOS:
+        return True
     _ok, _mot = reapontar_resolvedora(p, ch_novo, data_evento=_d_c2, religar_celula=True)
     if not _ok:
         _log.info('E4-c: costura recusada pergunta=%s -- %s', p.pk, _mot)
```

## 5. Verificação pendente

- Sintaxe Python dos quatro arquivos conferida em memória.
- Ruff indisponível no ambiente local (`No module named ruff`). Resultado [nao verificado].
- Suíte Django, RED e morte dos mutantes [nao verificado]. [nao verificado]
- Tetos 224 e 32 preservados na fonte. Medição [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `:296`.
- Certificação pelo Code e opus pendente [nao verificado].

**LEI-AKITA:** origem=fixtures dos quatro arquivos de teste, testemunha=lavra real do cartorio, RED=9 vermelhos da volta c12, quem-mais-le=ninguem, juizes novos=0, padrao=n/a (instrumento). [nao verificado]

## 19/12 07:15 · sessao b8d7feadd288 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e volta intermediaria | onde: app/ponto/services/dia_pago.py:399

Construção entregue na cópia da base `c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8`. Checagem estática de sintaxe dos 13 arquivos Python e `git diff --check` concluídos. Suite e RED-CERTO **[nao verificado]**.

## 1. Mudanças por decisão

| Decisão | Implementação | Onde |
|---|---|---|
| D1 | A ausência vencedora da cobertura fornece `ausencia_efeito` pelo catálogo vigente. | `app/escala/utils.py:1312,1335` |
| D1 | O cartório lavra a chave e o leitor da célula a transporta. | `app/ponto/services/cartorio.py:814-815`, `app/escala/services/leitor_celula.py:566-567` |
| D2 | SUPRIME retira o dia do previsto exigível. O cap diário resulta em realizado zero. DESCONTA conserva o previsto e elimina o abono. ABONA cobre o descoberto. | `app/ponto/services/dia_pago.py:429-440` |
| D3 | O mensal materializa os três totais e a quantidade de dias pelos mapas do derivador. Os dias incertos são contados dentro do previsto exigível. | `app/ponto/services/fechamento.py:1324-1349` |
| D4 | O predicado de afastamento integral alimenta o classificador legado e a regra (i) das parciais. Órfã conserva precedência. | `app/folha/causas.py:28-37,80-89,162-164` |
| D4 | A foto lê a causa gravada. O caminho ao vivo usa o derivador e o classificador existentes. | `app/folha/export.py:1243-1247,1269-1283` |
| D4 | Mapeamento de `afastado` para `TIPO_SEM_CAUSA` e rótulo na tela. | `app/folha/retrato_folha.py:295`, `app/templates/ponto/_fech_linha.html:6-8,37` |
| D5 | Versão 6 com horizonte `2026-11`. O efeito participa da impressão nos dois ramos do cartório. | `app/ponto/services/cartorio.py:164,592-593,1486-1497,1627-1658` |
| D5 | Ata legada conserva a derivação histórica. A guarda da exportada antecede o derivador do retrato. | `app/ponto/services/dia_pago.py:433,485-501` |
| D6 | Cobertura parcial conserva seus carimbos. Falta literal permanece fora do universo do derivador. | `app/escala/utils.py:1336-1356`, `app/ponto/services/dia_pago.py:425-426` |

As horas trabalhadas continuam materializadas pelo cálculo existente em `app/ponto/services/fechamento.py:1247-1251`.

### Prova de D3 sem SUPRIME

Na base, o previsto mensal era a soma dos minutos dos dias `trabalho` e `ausencia`, e a quantidade correspondia ao tamanho dessa lista. `app/ponto/services/fechamento.py:1319-1323` **(base)**.

A grade da célula entrega uma linha datada por dia da janela. Para dias sem SUPRIME, o derivador mantém esse universo, inclusive linhas de zero minutos. Portanto, `sum(prev.values())` equivale à soma anterior e `len(prev)` equivale à quantidade anterior. O teste materializa ABONA, DESCONTA e SUPRIME pelo fechamento real. `app/escala/services/leitor_celula.py:515-576`, `app/ponto/services/dia_pago.py:425-436`, `app/ponto/tests/test_abono_le_catalogo.py:175`.

## 2. Bateria RED-CERTO

Valores sintéticos em minutos, deduzidos por inspeção da base `dia_pago.py:422-437` e `export.py:1271-1290`. A resposta esperada está em `app/folha/tests/test_abono_le_catalogo.py:56`.

| Caso | Base P/R/A | Regra P/R/A | Prontidão base → regra |
|---|---:|---:|---:|
| ABONA sem batida | 660/0/660 | 660/0/660 | 100% → 100% |
| ABONA com 300 min | 660/300/360 | 660/300/360 | 100% → 100% |
| ABONA cumprido | 660/660/0 | 660/660/0 | 100% → 100% |
| DESCONTA cadastrado | 660/0/660 | 660/0/0 | 100% → 0% |
| Falta literal, D6 | 0/0/0 | 0/0/0 | Sem escala |
| INSS integral | 660/0/660 | 0/0/0 | 100% → afastado |
| INSS com 300 min batidos | 660/300/360 | 0/0/0 | 100% → afastado |
| INSS + trabalho cumprido | 1320/660/660 | 660/660/0 | 100% → 100% |
| INSS batido + trabalho vazio | 1320/300/360 | 660/0/0 | 50% → 0% |
| Pendente ou rejeitada | 660/0/0 | 660/0/0 | 0% → 0% |
| Folga coberta por ABONA | 0/0/0 | 0/0/0 | Sem escala |
| Ata legada com 300 min | 660/300/360 | 660/300/360 | 100% → 100% |
| Excedente de um dia + outro vazio | 1320/660/0 | 1320/660/0 | 50% → 50% |

P = previsto exigível, R = realizado limitado, A = abono.

### Testes novos e motivo esperado do RED [nao verificado]

| Teste | Resposta da base que deve produzir o RED | [nao verificado]
|---|---|
| `test_relavra_e_idempotencia_sem_batida` | Grade sem efeito declarado. |
| `test_relavra_e_idempotencia_com_batida` | Grade sem efeito declarado. |
| `test_horizonte_e_ata_09_sem_efeito` | Competências 11 e 12 respondem versão 5, esperada 6. |
| `test_so_ausencia_aprovada_transporta_o_efeito` | DESCONTA aprovado recebe 660 minutos de abono. |
| `test_mensal_materializa_os_mapas_inclusive_dias_previstos` | INSS mais trabalho vazio conserva 1320 minutos previstos e dois dias, esperados 660 minutos e um dia. |
| `test_matriz_D7_e_igualdade_foto_ao_vivo` | Divergências da tabela acima. |
| `test_foto_le_afastado_gravado_e_rescisao_tem_precedencia` | Motivo `sem_escala` diante da causa gravada `afastado`. |
| `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa` | Classificação `sem_escala` no afastamento integral. |
| `test_tela_rotula_afastado` | Zero rótulos `afastado`, esperados dois. |

Testes em `app/ponto/tests/test_abono_le_catalogo.py:136-175` e `app/folha/tests/test_abono_le_catalogo.py:56-128`. Execução dos REDs e confirmação do motivo **[nao verificado]**.

Três testes existentes foram adequados à versão 6 e ao novo insumo da impressão, preservando seus contratos anteriores. `app/ponto/tests/test_o219_versao_da_regra.py:81`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:163-164`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177`.

## 3. Mutantes para a sessão

Aplicar cada mutante isoladamente sobre a cura. Os resultados abaixo são os REDs esperados por inspeção **[nao verificado]**.

### D1 — grade cega ao efeito

`app/escala/utils.py:1335`

```diff
-            dia['ausencia_efeito'] = _efeito
```

Mata os dois testes de relavra, na asserção que exige `desconta` na grade. `app/ponto/tests/test_abono_le_catalogo.py:96`.

### D1 — efeito perdido na ata

`app/ponto/services/cartorio.py:814`

```diff
-    if incluir_efeito and 'ausencia_efeito' in dia:
-        _ata['ausencia_efeito'] = dia['ausencia_efeito']
```

Mata os dois testes de relavra quando a ata v6 deveria trazer `desconta`. `app/ponto/tests/test_abono_le_catalogo.py:108-109`.

### D1 — efeito perdido pelo leitor

`app/escala/services/leitor_celula.py:566`

```diff
-            if 'ausencia_efeito' in ata:
-                _dia['ausencia_efeito'] = ata['ausencia_efeito']
```

Mata `test_so_ausencia_aprovada_transporta_o_efeito` e os dois testes de relavra. `app/ponto/tests/test_abono_le_catalogo.py:111,160`.

### D2 — SUPRIME conserva previsto

`app/ponto/services/dia_pago.py:420,430`

```diff
-    from ponto.catalogo.ausencias import ABONA, SUPRIME
+    from ponto.catalogo.ausencias import ABONA

-        _suprimido = _d.get('tipo_dia') == 'ausencia' and _efeito == SUPRIME
+        _suprimido = False
```

Mata `test_matriz_D7_e_igualdade_foto_ao_vivo`. INSS batido volta a conservar 660 minutos previstos e 300 realizados. `app/folha/tests/test_abono_le_catalogo.py:56`.

### D2 — DESCONTA volta a abonar

`app/ponto/services/dia_pago.py:420,433`

```diff
-    from ponto.catalogo.ausencias import ABONA, SUPRIME
+    from ponto.catalogo.ausencias import SUPRIME

-        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia':
```

Mata a matriz D7 e o teste do DESCONTA cadastrado pela tela. Abono observado pelo mutante: 660 minutos. `app/folha/tests/test_abono_le_catalogo.py:56`, `app/ponto/tests/test_abono_le_catalogo.py:160`.

### D3 — restauração da soma paralela do mensal

`app/ponto/services/fechamento.py:1346-1347`

```diff
-                    fechamento.minutos_previstos = sum(_prev_dia_m.values())
-                    fechamento.dias_previstos = len(_prev_dia_m)
+                    _dt_trab = [d for d in _dias_g
+                                if d.get('tipo_dia') in ('trabalho', 'ausencia')]
+                    fechamento.minutos_previstos = sum(d.get('minutos_previstos') or 0 for d in _dt_trab)
+                    fechamento.dias_previstos = len(_dt_trab)
```

Mata `test_mensal_materializa_os_mapas_inclusive_dias_previstos`. O caso SUPRIME mais trabalho recupera 1320 minutos e dois dias no mensal. `app/ponto/tests/test_abono_le_catalogo.py:175`.

### D4 — classificador perde afastamento

`app/folha/causas.py:28-37`

```diff
 def _afastado(uteis):
     """Janela sem previsto exigivel e com efeito SUPRIME lavrado."""
-    from ponto.catalogo.ausencias import SUPRIME
-    from ponto.services.dia_pago import por_dia_da_grade
-
-    if not any(d.get('tipo_dia') == 'ausencia' and d.get('ausencia_efeito') == SUPRIME
-               for d in uteis):
-        return False
-    _, previsto, _ = por_dia_da_grade({'dias': uteis})
-    return not any(previsto.values())
+    return False
```

Mata `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa`. `app/folha/tests/test_abono_le_catalogo.py:104`.

### D4 — foto ignora a causa gravada

`app/folha/export.py:1243-1245`

```diff
             _mot = ('rescisao' if (colab.data_demissao and colab.data_demissao < _ini_j)
-                    else 'afastado' if (fech.causa_espelho or {}).get('causa') == 'afastado'
                     else 'sem_escala')
```

Mata `test_foto_le_afastado_gravado_e_rescisao_tem_precedencia`. `app/folha/tests/test_abono_le_catalogo.py:91`.

### D4 — ao vivo ignora o classificador

`app/folha/export.py:1274-1279`

```diff
     if previsto <= 0:
-        from folha.causas import classificar_causa
-
-        causa = classificar_causa(_g)['causa']
         return {'pct': None, 'trab': trab, 'previsto': 0.0,
-                'cego': True, 'motivo': 'afastado' if causa == 'afastado' else 'sem_escala'}
+                'cego': True, 'motivo': 'sem_escala'}
```

Mata a matriz D7 e o teste de igualdade foto/ao vivo com afastamento integral. `app/folha/tests/test_abono_le_catalogo.py:56,104`.

### D4 — prontidão volta a somar abono próprio

`app/folha/export.py:1280`

```diff
-    _abon = sum(abono.values()) / 60.0
+    _abon = sum((d.get('minutos_previstos') or 0) for d in _g.get('dias', [])
+                if d.get('tipo_dia') == 'ausencia') / 60.0
```

Mata a matriz D7 pelo DESCONTA, cuja prontidão volta a 100%. `app/folha/tests/test_abono_le_catalogo.py:56`.

### D4 — rótulo removido

`app/templates/ponto/_fech_linha.html:6-8`

```diff
-            {% if r.pront and r.pront.cego and r.pront.motivo == 'afastado' %}
-              <span title="Afastamento suprimiu a jornada prevista na competência." style="font-size:10px;color:#7c3aed;background:#faf5ff;border:1px solid #e9d5ff;border-radius:999px;padding:1px 7px;">afastado</span>
-            {% elif r.pront and r.pront.cego %}
+            {% if r.pront and r.pront.cego %}
```

Mata `test_tela_rotula_afastado`. `app/folha/tests/test_abono_le_catalogo.py:128`.

### D5 — versão retirada

`app/ponto/services/cartorio.py:164`

```diff
-    (6, '2026-11'),
```

Mata `test_horizonte_e_ata_09_sem_efeito` e o selo da declaração de versões. `app/ponto/tests/test_abono_le_catalogo.py:142`, `app/ponto/tests/test_o219_versao_da_regra.py:79-82`.

### D5 — impressão cega à edição do efeito

`app/ponto/services/cartorio.py:592-593`

```diff
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
```

Mata a comparação de impressões DESCONTA/SUPRIME da versão 6. `app/ponto/tests/test_abono_le_catalogo.py:156-158`.

### D5 — ata histórica perde a regra legada

`app/ponto/services/dia_pago.py:433`

```diff
-        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia' and _efeito == ABONA:
```

Mata a matriz D7 no caso de ata legada, que perde 360 minutos de abono, e a relavra a partir da foto v5. `app/folha/tests/test_abono_le_catalogo.py:56`, `app/ponto/tests/test_abono_le_catalogo.py:100-104`.

## 4. Censo dos leitores e saldo

- `porta_export` e o retrato da exportada continuam chamando o mesmo derivador. `app/folha/porta_export.py:145`, `app/ponto/services/dia_pago.py:501`.
- O cartão lê as horas previstas e abonadas materializadas. Seu saldo é a diferença entre horas trabalhadas e previstas. A redução do previsto por SUPRIME alcança esse saldo. `app/relatorios/cartao_pela_celula.py:110-114,158-176`.
- O PDF consome os campos de abono, conforme o censo fornecido. `app/relatorios/pdf_espelho.py:474-485`.
- A falta literal conserva sua exclusão do previsto e, consequentemente, a resposta histórica do saldo. `app/ponto/services/dia_pago.py:425-426`, `app/relatorios/cartao_pela_celula.py:113-114`.

## 5. Comandos para o Code

Executar o recorte primeiro com os testes novos sobre a base, depois sobre a cura e sobre cada mutante isolado. A porta de recorte está em `bin/suite.sh:198-199,226-231`.

```bash
WT=/home/ronald/wt-codex-abono-le-o-catalogo-065001

PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/suite.sh" \ [nao verificado]
  --dir "$WT" \
  --only "ponto.tests.test_abono_le_catalogo folha.tests.test_abono_le_catalogo"
```

Recorte complementar dos contratos existentes.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/suite.sh" \ [nao verificado]
  --dir "$WT" \
  --only "ponto.tests.test_o219_versao_da_regra ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_selo_b5u_nunca_bateu_ve_ausencia ponto.tests.test_retrato_exportada ponto.tests.test_dia_pago_soma ponto.tests.test_bob_b2_abono_feriado_guarda ponto.tests.test_grade_v5_cartorio_rejulga_a_exportada folha.tests.test_causas folha.tests.test_retrato_folha_quadros.CausaExaustivaTest"
```

Volta intermediária conforme `bin/volta_intermediaria.sh:8-12`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/volta_intermediaria.sh" \
  "$WT" c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8 \
  /tmp/abono-le-o-catalogo
```

## 6. Linhas não provadas

- Suite, Ruff, REDs e mutantes executados **[nao verificado]**. [nao verificado]
- Idempotência efetiva das duas relavras e materialização ORM mensal/diária **[nao verificado]**. Testes escritos em `app/ponto/tests/test_abono_le_catalogo.py:136-139,175`.
- Identidade efetiva do TXT da 09 exportada **[nao verificado]**. Contrato existente em `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:118`.
- DIFF quantitativo por colaborador, competência, saldo e rubrica nas abertas **[nao verificado]**.
- Impacto indireto sobre elegibilidade e prontidão em produção **[nao verificado]**.

Nenhum apply, comando Django, migration, commit ou operação em produção foi executado nesta sessão. [nao verificado]

**LEI-AKITA:** origem=app/ponto/services/dia_pago.py::por_dia_da_grade, testemunha=efeito lavrado na ata, RED=tabela D7, quem-mais-le=fechamento, export, porta_export, cartao, pdf, juizes novos=0, padrao=juiz unico.

## 19/12 07:13 · sessao aaf4734b018d · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | decisao C | proximo: corrigir as fixtures por cenario e isolar a emissao interna do cartorio nos testes do C2 | onde: app/chamados/reconciliador.py:1203-1209

## 1. Os nove testes vermelhos [nao verificado]

O veto efetivamente aplicável aos nove casos é o da **interseção dos protestos cobráveis**, em `app/chamados/reconciliador.py:1083-1087`.

O conjunto aceito contém `FURO_PARCIAL`, `FURO_SEM_COBRANCA` e `FURO_COM_COBRANCA_MORTA`. `app/ponto/services/furos_sem_cobranca.py:35`.

A tabela individualiza as conclusões por leitura das fixtures. A sonda x_5 confirma os vereditos, embora suas impressões não identifiquem nominalmente cada teste. [nao verificado]

| Teste | Veto após a lavra e diagnóstico | Com adesão | [nao verificado]
|---|---|---|
| `test_MORDE_furo_sem_cobranca_emite` | `nunca_bateu`, protestos vazios. Colaborador criado sem batidas e célula artificialmente cobrável. Fixture incoerente. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:24-52,70-74` | Verde |
| `test_MORDE_falha_da_trilha_do_nascimento_preserva_emissao_e_reate` | `nunca_bateu`. A fixture comum não sustenta a cobrança necessária para testar a falha do log de nascimento. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,271-301` | Vermelho |
| `test_MORDE_falha_da_trilha_do_reate_preserva_emissao_e_reate` | `nunca_bateu`. A emissão esperada pelo teste de falha do segundo evento fica vetada. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,271-291,303-308` | Verde |
| `test_MORDE_repetir_o_fato_nao_acrescenta_trilha_de_nascimento_ou_reate` | `nunca_bateu`. A primeira emissão, necessária para testar idempotência, parte de fixture incoerente. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,257-269` | Vermelho |
| `test_MORDE_trilha_de_falha_do_reate_apos_rollback` | `nunca_bateu`. O reate real retorna falso antes de existir o destino que o teste pretende desfazer. `app/chamados/tests/test_emissao_reata_orfa.py:230-255` | Verde |
| `test_orfao_nasce_com_o_chamado_do_dia` | `nunca_bateu`. A pergunta criada artificialmente encontra uma célula que a lavra transforma em dívida de adesão. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,79-91` | Verde |
| `test_saida_sem_entrada_tambem` | `nunca_bateu`. A fixture também carece da própria saída que dá sentido ao motivo. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,93-95` | Verde |
| `test_premissa_morta_SEM_o_juiz_de_acordo_nao_carimba_reemite` | `nunca_bateu`. O juiz inicialmente considera viva a pergunta sobre a foto artificial, mas a lavra corrige o dia sem adesão. `app/chamados/tests/test_orfa_sem_candidato.py:24-55,57-85` | Vermelho |
| `test_premissa_viva_reemite_e_reata` | **`FURO_PRE_ADOCAO`.** Existe uma entrada, porém seu timestamp é `now()-20h`, posterior ao dia cobrado, definido como `now()-5d`. O `TurnoMaterializado` declara artificialmente outro dia. Fixture temporalmente incoerente. `app/chamados/tests/test_orfa_sem_candidato.py:37,87-109` | Vermelho |

Resultados dos dois braços conforme `x_5_medida.txt:13-23,36-42`, anexo fornecido.

Nos oito primeiros testes, o cartório encontra zero batidas não retratadas e lavra `nunca_bateu` com `codigos=[]`. O CVC também vetaria esse veredito, mas a interseção vazia retorna primeiro. `app/ponto/services/cartorio.py:1417-1425,1513-1522`, `app/ponto/marcos.py:166,208-209`, `app/chamados/reconciliador.py:1083-1115`.

No nono, a primeira batida posterior ao dia determina pré-adoção. Esse protesto está expressamente fora da cobrança do colaborador. `app/ponto/supra_juiz.py:31-51,314,385-388`.

**Nenhum dos nove demonstra, como está montado, supressão de cobrança diária devida pela lei vigente.** `app/ponto/services/cartorio.py:1420-1425`, `app/ponto/supra_juiz.py:385-388`.

## 2. O braço com adesão

**Não.** Dos nove vermelhos, cinco ficam verdes, quatro permanecem vermelhos e surge um erro em `test_MORDE_chamado_do_dia_ja_existe_nao_duplica`. `x_5_medida.txt:36-42`.

Há uma mudança relevante no caminho exercitado:

1. Com adesão, o cartório pode emitir seu próprio chamado durante a lavra. `app/ponto/services/cartorio.py:2080-2112`.
2. Pode produzir perguntas adicionais e reler a célula como `cobrado`. `app/ponto/services/cartorio.py:1174-1208`.
3. O C2 encontra o chamado já vivo e segue pela costura. `app/chamados/reconciliador.py:1203-1209`.

Isso explica a importância das fotografias `('cobrado', [])` do braço com adesão (`x_5_medida.txt:25-35`). A origem individual dos chamados dessa sonda permanece [nao verificado].

### O que precisa ser preservado

| Cenário | Condição que a cura precisa conservar |
|---|---|
| Premissa morta | Núcleo sem turno aberto, pergunta viva pelo juiz, nenhum carimbo e chamado originado pelo C2. `app/chamados/tests/test_orfa_sem_candidato.py:69-85` |
| Premissa viva | Entrada e turno aberto correspondentes ao dia da pergunta, destino do C2 e mesma data. `app/chamados/tests/test_orfa_sem_candidato.py:91-109` |
| Falha de trilha | Exatamente a tentativa de auditoria referente à pergunta testada. `app/chamados/tests/test_emissao_reata_orfa.py:275-308` |
| Idempotência | Uma única pergunta na disputa e trilha idêntica após repetição. `app/chamados/tests/test_emissao_reata_orfa.py:257-269` |
| Chamado preexistente | Reutilização do chamado original, contagem unitária e trilha correspondente. `app/chamados/tests/test_emissao_reata_orfa.py:123-135` |

Os dois testes de premissa exigem `contexto_json.origem == 'reconciliador_c2'`. O emissor interno do cartório cria contexto sem essa origem. `app/chamados/tests/test_orfa_sem_candidato.py:84-85,108`, `app/ponto/management/commands/detectar_ausencias.py:705-723`.

A emissão interna também pode gerar perguntas adicionais, afetando a cardinalidade exigida nos testes de trilha. `app/ponto/management/commands/detectar_ausencias.py:808-822`, `app/chamados/tests/test_emissao_reata_orfa.py:264,291`.

O erro novo no teste do chamado preexistente pode decorrer da lavra disparada pela abertura de `ch0`. A exceção específica está [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:123-129`, `app/chamados/signals.py:203-241`.

Os quatro asserts que falharam após a adesão também estão [nao verificado], pois x_5 não traz seus tracebacks.

## 3. Produção e lei viva

**A existência de colaborador real nas condições perguntadas, com diferença de emissão entre main e c12, está [nao verificado].**

Os escritores esclarecem a possibilidade estrutural:

| Caminho escritor | Condição |
|---|---|
| Anomalia `orfao_14h` | O detector procura uma entrada pendente no universo de batidas. `app/ponto/utils_turno_orfao.py:20-47`, `app/chamados/detector_anomalias.py:29-53` |
| Anomalia `saida_sem_entrada` | A batida é registrada antes da geração da disputa. A primeira saída válida já constitui adesão. `app/ponto/services/triagem_batida.py:713-757`, `app/api/views.py:657-673,734-759` |
| Fábrica da célula | Pode gerar perguntas a partir de marcos previstos sem batidas, mas possui guarda expressa para `nunca_bateu`. `app/chamados/services/fabrica_da_celula.py:52-74,87-106,160-186` |
| Declaração e repasse de chamados | Criam perguntas fornecendo um chamado de destino. `app/chamados/services/declaracao_texto.py:400-404,705-710`, `app/chamados/services/disputa_emissao.py:1323-1340,1374-1413` |

Há uma ressalva. Os motivos `orfao_14h` e `saida_sem_entrada` pertencem à família MARCO, cuja porta admite pergunta sem `batida_origem`. Isso permite estruturalmente pergunta legada ou derivada de uma célula desatualizada. Sua incidência real está [nao verificado]. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:3521-3537,4405-4420`.

### Lei aplicável

- **Corte c3-adesao, 11/09:** quem nunca bateu ou cessou não recebe cobrança diária. Há chamado agregado e pauta da supervisão. `app/docs/TICKETS.md:357`.
- **Dívida de adesão:** o cartório registra o dia trabalhável de quem nunca bateu e encerra o ramo sem emitir. `app/ponto/services/cartorio.py:1420-1425,1513-1522,1541-1546`.
- **Pré-adoção:** `FURO_PRE_ADOCAO` pertence ao conjunto de protestos declaradamente não cobráveis do colaborador. `app/ponto/supra_juiz.py:31-51`.
- **L-061 e L-099:** o consumidor lê a lâmpada vigente e conserva coerência entre consumidores. `app/docs/LEIS.md:97,124`.

Uma primeira batida órfã pertencente ao próprio turno pode gerar `FURO_PARCIAL` quando existe marco faltante exigível. `app/ponto/supra_juiz.py:482-501`.

Portanto, a manutenção do veto pós-lavra é coerente com a lei. `app/chamados/reconciliador.py:1083-1087,1194-1208`.

## 4. Outro teste com fixture incoerente [nao verificado]

**Sim.** `C2ReemiteORestoTest.test_RED_parcial_com_periodo_o_resto_e_reemitido`, em `app/ponto/tests/test_cobparc_v4_procedentes.py:234-241`.

A sequência explica como ele pode passar:

1. Cria colaborador com vínculo e sem batidas. `app/ponto/tests/test_cobparc_v4_procedentes.py:198-209`.
2. A ausência provoca lavra real pelo signal. `app/ponto/signals.py:179-183`.
3. A fixture sobrescreve veredito, protestos e carimbo, preservando a ata. `app/ponto/tests/test_cobparc_v4_procedentes.py:216-226`.
4. Com lâmpadas presentes, `_ctx_c2` dispensa nova lavra e, consequentemente, a revalidação posterior à tentativa. `app/chamados/reconciliador.py:884-902,1194-1208`.

O teste espera uma emissão sobre essa foto artificial. `app/ponto/tests/test_cobparc_v4_procedentes.py:234-241`.

A confirmação por execução isolada e a exaustividade dos caminhos indiretos da suíte estão [nao verificado]. [nao verificado]

Outro controle merece atenção. `test_o_cron_nao_tem_mais_o_que_fazer` verifica zero reates posteriores mesmo quando a emissão inicial falha. `app/chamados/tests/test_emissao_reata_orfa.py:97-101`.

## 5. Decisão para a c13 — C

A c13 precisa corrigir os cenários de teste e demonstrar que o escritor exercitado continua sendo o pretendido. A adesão global de x_2 mostrou-se insuficiente. `x_5_medida.txt:36-42`. [nao verificado]

Existe um precedente na própria c12 para conservar a lavra real, controlando as emissões laterais do cartório. `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.

### Arquivos propostos

| Arquivo | Alteração |
|---|---|
| `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:70-74` | Adesão anterior no cenário positivo e testemunha de nascimento pelo C2. |
| `app/chamados/tests/test_emissao_reata_orfa.py:24-49,79-101,123-149,230-308` | Adesão nos cenários positivos, controle dos escritores laterais e preservação das cardinalidades da trilha. |
| `app/chamados/tests/test_orfa_sem_candidato.py:37,57-109` | Adesão anterior e alinhamento temporal da entrada aberta no teste de premissa viva. |
| `app/ponto/tests/test_cobparc_v4_procedentes.py:198-241` | Adesão anterior, lavra coerente da parcial e testemunha de emissão pelo reconciliador. |

### Fixture proposta para os cenários positivos

O par de batidas de x_2 serve como base, aplicado ao colaborador e dia de cada cenário (`cls.colab/cls.DIA` ou `self.colab/self.data`). A execução dessa proposta está [nao verificado].

```python
Batida.objects.bulk_create([
    Batida(
        colaborador=colab,
        tipo=tipo,
        aprovada=True,
        timestamp=timezone.make_aware(
            datetime.datetime.combine(
                dia - datetime.timedelta(days=1),
                datetime.time(hora),
            )
        ),
    )
    for tipo, hora in (('E', 8), ('S', 17))
])
```

Nos testes específicos do C2, controlar os escritores laterais conforme o padrão existente em `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.

```python
mock.patch.object(
    Command, '_abrir_chamado', return_value='VETO_TESTE'
)
mock.patch.object(
    fabrica_da_celula, 'perguntar', return_value=0
)
```

O retorno textual é contado pelo cartório como veto de emissão. `app/ponto/services/cartorio.py:2359-2368`.

No teste de premissa viva, alinhar o timestamp da entrada à data do `TurnoMaterializado`. `app/chamados/tests/test_orfa_sem_candidato.py:91-97`. Exigir testemunha de turno aberto pelo leitor real. `app/chamados/reconciliador.py:84-116,160-170`.

Preservar especificamente os controles de pré-adoção, cuja premissa temporal seria alterada pela adesão global. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:54-58`, `app/chamados/tests/test_emissao_reata_orfa.py:137-149`.

### Prova exigida na volta

- Diff conservando integralmente as asserções originais de emissão, origem, idempotência, trilha e rollback citadas acima.
- Testemunhas adicionais de adesão, premissa do núcleo, zero chamado anterior quando devido e destino vivo originado pelo C2.
- Tracebacks completos para qualquer falha residual.
- Suíte integral verde e tetos de **224 e 32** preservados. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.

A proposta altera exclusivamente testes, portanto seu delta estático nas consultas do produto é zero. A medição efetiva dos tetos e o resultado da c13 estão [nao verificado]. [nao verificado]

O hash da cópia também não pôde ser conferido por Git, pois o diretório fornecido não contém metadados de repositório. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. [nao verificado]

## 19/12 07:11 · sessao 30c697b2e9f8 · - · - · origem=Ronald (tmux)

**Q3 — existência em produção [nao verificado].** Os anexos medem testes. A lei determina que o dia de trabalho de quem nunca bateu seja tratado como dívida de adesão, com destino ao cadastro e sem cobrança diária. `app/docs/TICKETS.md:357`, `app/docs/CORTES.md:509`, `app/ponto/services/cartorio.py:1417-1425,1513-1522,1541-1546`.

- **API e PWA:** registram a batida antes de gerar a disputa da saída sem entrada. Uma primeira saída viva já constitui adesão. `app/api/views.py:657-673,734-759`, `app/api/views_core.py:646-662,723-748`, `app/ponto/services/triagem_batida.py:713-757`, `app/ponto/services/adesao.py:31-45`.
- **Turno órfão:** o detector exige entrada pendente no universo apurável. `app/ponto/utils_turno_orfao.py:20-47`, `app/chamados/detector_anomalias.py:29-53`.
- **Fábrica da célula:** escreve perguntas por marco da ata, inclusive diante de dia sem batidas, mas exclui expressamente `nunca_bateu`. `app/chamados/services/fabrica_da_celula.py:52-74,87-106,160-186`.
- **Declarações e repasse:** também escrevem perguntas por marco, mas passam o chamado de destino existente. `app/chamados/services/declaracao_texto.py:400-404,705-710`, `app/chamados/services/disputa_emissao.py:1323-1340,1374-1381,1393-1413`.

Não existe exigência universal de batida-origem para esses motivos, que pertencem à família MARCO. Uma pergunta legada ou uma célula com veredito desatualizado é estruturalmente possível. Sua incidência em produção está [nao verificado]. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:3521-3537,3673-3685,4405-4420`.

O dia anterior à primeira batida viva, sem fato pertencente ao turno, recebe `FURO_PRE_ADOCAO`, expressamente não cobrável. Uma primeira batida órfã pertencente ao turno pode fundamentar `FURO_PARCIAL` após o encerramento. `app/ponto/supra_juiz.py:31-51,364-388,489-501`.

A revalidação da c12 conserva a lei da célula vigente. `app/docs/LEIS.md:97,124`, `app/chamados/reconciliador.py:1083-1087,1194-1208`.

## 19/12 07:11 · sessao e46e9a9483cf · - · - · origem=Ronald (tmux)

**Decisão C.** A adesão anterior corrige a causa do veto, mas a sonda com adesão ainda falha em quatro testes e gera um erro. A cura precisa preservar o caminho específico exercitado pelas asserções [nao verificado]. `app/chamados/reconciliador.py:1083-1087,1203-1207`.

- Os oito primeiros cenários sem batida anterior recebem `nunca_bateu`, sem protestos cobráveis. O cenário de premissa viva tem uma entrada posterior ao dia cobrado e recebe `FURO_PRE_ADOCAO`. `app/ponto/services/cartorio.py:1417-1425,1513-1522`, `app/ponto/supra_juiz.py:387`, `app/chamados/tests/test_orfa_sem_candidato.py:37,91-97`.
- Com adesão, o cartório pode emitir antes do C2, deixando `cobrado` e permitindo costura. O chamado emitido pelo cartório carece da origem exigida pelos dois testes de premissa. `app/ponto/services/cartorio.py:2080-2112,1198-1208`, `app/ponto/management/commands/detectar_ausencias.py:705-723`, `app/chamados/tests/test_orfa_sem_candidato.py:84-85,108`.
- As falhas de trilha podem decorrer das perguntas adicionais produzidas pela emissão interna. Os asserts específicos que falham no braço com adesão estão [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:257-269,275-301`, `app/ponto/management/commands/detectar_ausencias.py:808-822`.
- O erro do chamado preexistente pode decorrer da lavra disparada na abertura de sua fixture. Traceback [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:123-135`, `app/chamados/signals.py:203-241`.
- A c13 pode controlar somente a emissão interna e as perguntas laterais, mantendo a lavra real, conforme precedente da c12. `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.
- O teste de premissa viva precisa alinhar a E ao dia do `TurnoMaterializado`, preservar o turno aberto e testemunhar a premissa antes da chamada. `app/chamados/tests/test_orfa_sem_candidato.py:91-109`, `app/chamados/reconciliador.py:84-116`.
- `test_o_cron_nao_tem_mais_o_que_fazer` pode passar sem a emissão inicial, pois só verifica zero reates posteriores. `app/chamados/tests/test_emissao_reata_orfa.py:97-101`.

A aprovação da proposta em execução permanece [nao verificado].

## 19/12 07:11 · sessao e88c8fcc8d50 · - · - · origem=Ronald (tmux)

**Q4 — Sim.** O teste `C2ReemiteORestoTest.test_RED_parcial_com_periodo_o_resto_e_reemitido` possui a mesma incoerência. [nao verificado]

- Cria colaborador com vínculo, sem batidas. `app/ponto/tests/test_cobparc_v4_procedentes.py:198-209`
- O signal da ausência provoca lavra real, mas a fixture sobrescreve posteriormente veredito, protestos e instante do julgamento, preservando a ata. `app/ponto/signals.py:179-183`, `app/ponto/tests/test_cobparc_v4_procedentes.py:216-226`
- Espera uma cobrança pelo reconciliador. `app/ponto/tests/test_cobparc_v4_procedentes.py:227-235`
- A ata existente contém lâmpadas produzidas pelo cartório, inclusive no ramo `nunca_bateu`. Assim, `_ctx_c2` pode dispensar nova lavra e conservar o protesto artificial. `app/ponto/services/cartorio.py:1466,1516-1522,763-806`, `app/chamados/reconciliador.py:884-902,1194-1208`

Proposta para c13, após `app/ponto/tests/test_cobparc_v4_procedentes.py:209`, usando `_aware` já definido em `:38-39`:

```python
from ponto.models import Batida
Batida.objects.bulk_create([
    Batida(
        colaborador=cls.colab,
        tipo=tipo,
        aprovada=True,
        timestamp=_aware(
            cls.DIA - datetime.timedelta(days=1), hora),
    )
    for tipo, hora in (('E', 8), ('S', 17))
])
```

A ausência pode provocar emissão interna antecipada após a adesão. Controlar exclusivamente essa emissão durante a criação da ausência, usando o padrão de `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-156`, e exigir zero cobrança antes da chamada do reconciliador. Manter as três asserções existentes de `app/ponto/tests/test_cobparc_v4_procedentes.py:235,238,241`. Resultado efetivo [nao verificado].

Outros candidatos conferidos:

- `app/chamados/tests/test_reemissao_c2.py:75-80` possui entrada real no dia investigado.
- `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:86-100` possui entrada real e documenta expressamente o problema da fixture sem adesão.
- `app/chamados/tests/test_raiz_disputa_acervo.py:270-282` e `app/chamados/tests/test_porta_reapontamento_pergunta.py:238-245,285-303` exercitam costura em chamado existente.

A exaustividade dos caminhos indiretos de todos os testes permanece [nao verificado]. [nao verificado]

## 19/12 06:59 · sessao 15385f2e567e · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar RED-CERTO e opus conferir DIFF | onde: app/ponto/motor_calculo_v2.py:2153

**Cura f13 entregue na cópia da base `0724b5168ed281c89987cd05b0f0924925be89a4`.**

### 1. O que mudou

| Alteração | Local |
|---|---|
| Previsto resolvido na primeira valoração guardado no período e reutilizado na reapuração, preservando os contadores. | `app/ponto/motor_calculo_v2.py:264,2153-2157` |
| Déficit da parcela creditada incorporado ao limite da HE pela função existente, uma única vez. | `app/ponto/motor_calculo_v2.py:2160-2165,2193-2199` |
| Dobra calculada sobre todas as parcelas do dia, com o resultado individual de cada parcela paga. | `app/ponto/motor_calculo_v2.py:2131,2188-2191` |
| Reapuração transferida para depois do consumo de todas as decisões de intervalo da composição. | `app/ponto/motor_calculo_v2.py:3096-3106` |
| Nove testes acrescentados. | `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-211` |

A decisão de implementação para múltiplas parcelas pagas foi aplicar o déficit creditado à primeira parcela, em ordem cronológica, com HE a pagar cujo limite aumenta. O déficit próprio continua atribuído à sua parcela. `app/ponto/motor_calculo_v2.py:2183-2199`.

### 2. Contas dos testes [nao verificado]

Todos os valores abaixo estão em minutos.

| Caso | Conta pela regra | Teste em f13 | [nao verificado]
|---|---|---|
| **a — Dia comum** | Déficit `60 − 15 = 45`. Limite `480 + 45 = 525`. HE50 paga `540 − 525 = 15`. Excedente máximo diário `550 − 525 = 25`. | Linha 79 |
| **b — Feriado** | `550 − 45 = 505`. Retiram-se 10 do crédito e 35 do pago. HE100 paga = 505. | Linha 87 |
| **c — Déficit próprio** | Base `615 − 15 = 600`. HE50 `600 − 525 = 75`. Na dobra, `600 − 45 = 555`. | Linha 94 |
| **d — Pausa integral** | Déficit zero. HE50 `600 − 480 = 120`. Na dobra, parcela paga = 600. Crédito de 10 permanece fora da HE do portador. | Linha 108 |
| **e — Previsto zero** | `360 − 60 = 300` trabalhados, HE zero e `_dias_sem_previsto = 1`. | Linha 122 |
| **f — Juiz sem resposta** | `600 − 60 − 480 = 60` HE50. `_dias_sem_juiz = 1`, correspondente à primeira valoração. | Linha 134 |
| **g — Ordem invertida** | Repetição de a e b com as parcelas da decisão invertidas. HE50 = 15 e HE100 = 505. | Linha 147 |
| **h — Plantão 24h** | `1.440 − 480 = 960` excedentes, sendo 120 HE50 e 840 HE100. | Linha 167 |

**Duas pagas e uma creditada.** Testemunha financeira adicional com bases 540, 540 e 10, dois vãos de 15 e déficit de 30 atribuído ao crédito.

- Dia comum: primeira HE50 `540 − (480 + 30) = 30`, segunda `540 − 480 = 60`. Total de 90.
- Dobra: `1.090 − 30 = 1.060`. Crédito absorve 10, primeira paga absorve 20 e recebe 520, segunda recebe 540.

`app/ponto/tests/test_intervalo_he_parcela_f13.py:176`.

Esse teste exercita a fronteira financeira com parcelas já julgadas. A borda posicional exige um único turno fechado. `app/ponto/turnos.py:621-658`.

### 3. Verificação realizada

Sondagem isolada das funções financeiras extraídas do código, sem Django:

| Predicado | F12 | Entrega |
|---|---:|---:|
| HE50 de a | 60 | 15 |
| HE100 de b | 540 | 505 |
| HE50 com déficit próprio | 75 | 75 |
| Contador de previsto zero | 2 | 1 |
| Contador de juiz sem resposta | 2 | 1 |
| HE50 total das duas pagas | 120 | 90 |
| Dobra total das duas pagas | 1.080 | 1.060 |

Referências das funções sondadas: `app/ponto/motor_calculo_v2.py:781-818,1454-1469,2031-2199`.

A sondagem da borda posicional confirmou os 15 minutos de pausa e os 10 de crédito das quatro batidas originais. `app/ponto/turnos.py:658-686`. A chegada à composição aberta pela execução mensal completa dos testes a e b está **[nao verificado]**.

Sintaxe Python conferida nos dois arquivos e `git diff --check` sem apontamentos. Suíte Django, RED-CERTO integral, execução dos mutantes, incidência em produção e certificação pelo Code e opus **[nao verificado]**. [nao verificado]

### 4. Censo de consumidores

| Consumidor | Efeito |
|---|---|
| Alimentação | Continua lendo os cinco campos de HE da composição. `app/ponto/calculador/alimentacao.py:728-741` |
| DiaPago | Continua lavrando os valores dos períodos. `app/ponto/services/dia_pago.py:202-211` |
| 12x36 | Primeira valoração pelo escritor existente. `app/ponto/motor_calculo_v2.py:3343` |
| Plantão | Reutiliza o cálculo por par. `app/ponto/motor_calculo_v2.py:3974-3977` |
| Partido | Conserva o limite por dia. `app/ponto/motor_calculo_v2.py:3605` |
| Comercial | Conserva a apuração por par e por dia. `app/ponto/motor_calculo_v2.py:3721,3844` |
| Juiz do intervalo | Conserva a atribuição do déficit ao destinatário. `app/ponto/juiz_batida.py:1061-1085` |

A tolerância, os splits e a separação HE50/HE100 continuam no escritor único. `app/ponto/motor_calculo_v2.py:2165-2179`.

### 5. Mutantes para RED-CERTO

Os diffs abaixo aplicam-se individualmente sobre a entrega. Sintaxe dos mutantes conferida. Morte dos selos na execução Django **[nao verificado]**.

**M1 — Ignorar o déficit creditado no limite.** O teste a (linha 79) deve morrer com HE50 de 60 em vez de 15. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2160,5 +2160,5 @@
             limite = self._limite_com_suprimido(_prev_dia, [periodo], e) if _prev_dia else duracao
             if creditos and duracao - limite > (TOLERANCIA_HE_MIN_DIA if isinstance(self, Motor12x36) else 0):
-                limite_com_creditos = self._limite_com_suprimido(_prev_dia, [periodo, *creditos], e)
+                limite_com_creditos = self._limite_com_suprimido(_prev_dia, [periodo], e)
                 credito_aplicado = limite_com_creditos > limite
                 limite = limite_com_creditos
```

**M2 — Ignorar o déficit creditado na dobra.** O teste b (linha 87) deve morrer com HE100 de 540 em vez de 505. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2188,5 +2188,5 @@
         dobra = self._feriado_dobra_no_dia(dia)
         if dobra:
-            partes = sorted(pagos + creditos, key=lambda p: p.entrada)
+            partes = pagos
             self._escrever_dobra_do_dia(partes, reapuracao=True)
         # Na régua por par, o déficit creditado entra uma vez, no primeiro par
```

**M3 — Contar novamente na segunda valoração.** Os testes e e f (linhas 122 e 134) devem morrer com contador 2 em vez de 1. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2151,8 +2151,7 @@
             # (limite 0) transformaria o dia inteiro em HE por falta de cadastro, que e o erro mais
             # caro possivel para quem recebe.
-            if not reapuracao:
-                periodo._previsto_he = self._jornada_do_dia(e)
-                if not periodo._previsto_he:
-                    self._dias_sem_previsto += 1
+            periodo._previsto_he = self._jornada_do_dia(e)
+            if not periodo._previsto_he:
+                self._dias_sem_previsto += 1
             _prev_dia = periodo._previsto_he
             # BUG-HE-INTRA-DOBRADA: o previsto do juiz e LIQUIDO; o suprimido indenizado entra no
```

**M4a — Descontar o déficit creditado em duas parcelas pagas.** O teste da linha 176 deve morrer com 30 + 30 = 60 HE50, em vez de 90. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2197,5 +2197,5 @@
             if self._escrever_he_por_par(p, base, p.efetivo_entrada, dia, reapuracao=True,
                                         creditos=creditos_limite, dobra_reapurada=dobra and base > 0):
-                creditos_limite = ()
+                pass
 
     def _intra_minima(self, quando, bruto_min=None):
```

**M4b — Descontar duas vezes o déficit próprio.** O teste c (linha 94) deve morrer com HE50 de 60, pois o limite incorporaria 60 de suprimido em vez de 45. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2158,5 +2158,5 @@
             # BUG-HE-INTRA-DOBRADA: o previsto do juiz e LIQUIDO; o suprimido indenizado entra no
             # limite, senao a mesma hora sai como HE e como intra.
-            limite = self._limite_com_suprimido(_prev_dia, [periodo], e) if _prev_dia else duracao
+            limite = self._limite_com_suprimido(_prev_dia, [periodo, periodo] if reapuracao else [periodo], e) if _prev_dia else duracao
             if creditos and duracao - limite > (TOLERANCIA_HE_MIN_DIA if isinstance(self, Motor12x36) else 0):
                 limite_com_creditos = self._limite_com_suprimido(_prev_dia, [periodo, *creditos], e)
```

**LEI-AKITA:** origem=app/ponto/motor_calculo_v2.py::_escrever_he_por_par, testemunha=decisão do intervalo do dia, RED=app/ponto/tests/test_intervalo_he_parcela_f13.py:79,87,122, quem-mais-le=alimentacao e dia_pago, juizes novos=0, padrao=escritor unico.

## 19/12 06:55 · sessao 10b9a859a42d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueios reais: 2 | perguntas de lei: 0 | proximo: rodar sonda das comps 10–12 e selar a reducao na origem | onde: app/ponto/turnos.py:1557

## 1. Veredito dos bloqueios

**Os dois bloqueios são reais por leitura estática e têm leitores de produção.** Sua incidência efetiva na frota permanece [nao verificado]. `app/ponto/turnos.py:1557-1562,1962-1981,3182-3206`, `app/ponto/services/fechamento.py:395-417`, `app/api/views.py:591-607`.

A escolha de reduzir é contestável até a medida exigida pelo LACO. `CLAUDE.md:212-220,233-238`, `app/docs/CORTES.md:717`.

### Bloqueio 1 — Fecho financeiro recusado pelo histórico

Refeito o contraexemplo de x_1, com A terminando em D, B começando em D+1 e ambos com jornada 21:30–05:42. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:487-495`.

| Fato | Resultado |
|---|---|
| E em D+1 00:30 | Aberto atribuído a D pela geometria da véspera. |
| S em D+1 18:00 | Órfã atribuída a D+1. |
| Vão | 1.050 min contra teto de 732 min. |
| Dia do fecho proposto | D+1, pois a saída ultrapassa o envelope da véspera. |

`app/ponto/turnos.py:293-332,1453-1493`.

A divergência nasce depois de O68b e O95.

- No histórico, a composição recusa o fecho porque `dia != aberto.data_turno`. `app/ponto/turnos.py:1537-1540,1962-1964`.
- Na porta financeira, `segmento is None` autoriza a materialização. O mesmo escritor transforma as duas peças em um turno fechado de D+1. `app/ponto/turnos.py:1178-1182,1557-1561`.
- O motor pergunta tanto pelos períodos quanto pelo dia do turno usando essa alimentação sem segmento. `app/ponto/motor_calculo_v2.py:551-554,970-985`.
- A apuração por fatia recebe as batidas das bordas. O tratamento especial de virada exige pelo menos quatro marcas, portanto as duas marcas deste contraexemplo seguem pelo caminho ordinário. `app/ponto/services/fechamento.py:310-335,349-359,395-417`.

**Segundo contraexemplo independente.** E em D às 17:30 e S em D+1 às 08:00. A admite o fecho de 870 minutos. Em B, a proximidade da saída aos marcos da pausa, depois do envelope de absorção, encerra o aberto antes do julgamento da saída. Falta a concordância de B, embora a porta financeira de A possa fechar. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413`, `app/ponto/turnos.py:1378-1384,1557-1562`.

Pelo lado removido do diff x_3, a MAIN conservava o aberto e a órfã nesses casos de excesso do teto.

**Produtores e leitores alcançáveis**

| Porta | Leitura ou escrita |
|---|---|
| Períodos financeiros | `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:2599-2606,3045-3096` |
| Espelho | `app/ponto/services/espelho.py:1222-1229` |
| Diária | `app/ponto/services/dia_pago.py:197-210`, `app/ponto/services/fechamento.py:1462-1475` |
| Mensal | `app/ponto/services/fechamento.py:1417-1435` |
| Exportação | `app/folha/export.py:1109-1147`, `app/folha/porta_export.py:205-229` |

A existência de período financeiro indevido está demonstrada pelo código. Valor efetivamente lavrado, exportado ou pago [nao verificado].

### Bloqueio 2 — A tentativa recebe outro dia

Refeito o R4 literal. A termina em D, B começa em D+1, ambos com marcos 21:30–05:42. E gravada em D às 17:30 e tentativa S em D+1 às 06:30. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393`.

| Versão das marcas | Dia atribuído à S |
|---|---|
| E gravada + S tentativa com `pk=None` | D+1 |
| E gravada + mesma S gravada com PK | D |

A tentativa entra no histórico por `dia_do_turno_da_batida`. A composição recusa qualquer PK `None`. Depois da gravação, os certificados do R4 permitem a união, e o mapa de dias passa a atribuir D à saída. `app/ponto/turnos.py:3182-3206,1968-1989,3217-3225`.

Há consumo dessa resposta antes da persistência.

| Leitor | Consequência possível |
|---|---|
| API retroativa | Consulta os marcos de outro vínculo para determinar E/S. `app/api/views.py:591-607`, `app/api/views_core.py:574-590` |
| Registro | Seleciona o envelope de colisão a partir do dia da tentativa. `app/ponto/registro_batida.py:54-62` |
| API após tipagem | Encaminha a marca ao registro. `app/api/views.py:660`, `app/api/views_core.py:648` |

O R4 prova a mudança de dia com templates iguais. A mudança efetiva de tipo, com templates diferentes, exige RED próprio pela API. Ocorrência real [nao verificado].

## 2. Cura menor na origem

### B1 — Selar a materialização existente

A origem é uma única operação, `_materializar_fecho_com_aviso`, autorizada em `parear_turnos` depois de O68b e O95. `app/ponto/turnos.py:1178-1182,1537-1565`.

A guarda deve exigir que as peças e o fecho proposto pertençam ao mesmo segmento contínuo. Para a redução integral da virada, incluo também os dias civis das marcas que compõem as peças. Assim, uma jornada que atravessa fisicamente a virada conserva o comportamento anterior ao novo fecho com aviso. Essa extensão da guarda é uma decisão proposta, cuja incidência precisa ser medida. `app/ponto/turnos.py:293-332,1537-1565`, `CLAUDE.md:175-179`.

**Há uma insuficiência de alimentação que precisa ser resolvida.** A porta financeira recebe horários, porém o mapa de DNA contém somente datas e quatro marcos. Dois vínculos consecutivos com o mesmo template são indistinguíveis de um vínculo contínuo nesse mapa. `app/escala/utils.py:85-109`, `app/ponto/motor_calculo_v2.py:518-526,981-985`.

A alimentação deve carregar os limites dos segmentos decididos por `vinculo_do_dia`, incluindo dias sem célula, folgas e retorno A→B→A. Essa autoridade já existe. `app/escala/alimentacao.py:240-298`, `app/ponto/turnos.py:2031-2041`.

Forma proposta para o construtor:

1. Concentrar a guarda em `parear_turnos`, usando o `segmento` existente no histórico.
2. Transportar a informação de vínculo pela alimentação existente de `marcos_dna_periodo`, preservando os quatro horários e seu contrato de leitura.
3. Cobrir também o motor partido pelo mapa já recebido de `papel_por_minuto_da_ata`. O motor partido reconstrói o mapa de DNA, eliminando atributos externos do dicionário. Essa cobertura precisa de RED específico. `app/ponto/motor_calculo_v2.py:523-550,3171-3186`, `app/ponto/turnos.py:1613-1616`.
4. Para chamadas diretas com DNA gravado e sem células fornecidas, a carga dos donos pode usar o carregador existente `vinculos_dos_dias`, numa única operação por julgamento. Isso altera o contrato de pureza da porta pública e precisa ser avaliado pelos testes de consultas. O corpo geométrico deve permanecer puro. `app/escala/alimentacao.py:346-371`, `app/ponto/turnos.py:1214-1217`.

A guarda fica em `turnos.py`. O transporte pela alimentação exige alterar também `app/escala/utils.py`. Uma solução estritamente confinada a `turnos.py`, mantendo a pureza e usando somente os argumentos atuais, não consegue distinguir os dois vínculos do contraexemplo. `app/escala/utils.py:85-109`.

**Custo e risco:** carga adicional de vínculos, cobertura do motor partido, preservação do contrato de células fornecidas e testes de consultas. Desempenho e compatibilidade da implementação [nao verificado]. [nao verificado]

### B2 — Duas alternativas

| Alternativa | Custo |
|---|---|
| Reduzir a virada à separação anterior | Retirar a composição. A tentativa e a marca gravada deixam de depender de dois certificados com PKs. |
| Conservar a composição | Dar identidade efêmera à tentativa uma única vez, antes das cópias por segmento, e utilizá-la nas assinaturas, multiplicidades e substituição das peças. |

`app/ponto/turnos.py:184-186,1942-1990,2058,3182-3206`.

Na segunda alternativa, a identidade precisa sobreviver às cópias da mesma tentativa e distinguir duas marcas diferentes com o mesmo instante e tipo. A substituição atual por igualdade de PK também teria de mudar, pois todas as marcas sem PK teriam `None` como chave. `app/ponto/turnos.py:1965-1970,1983-1988`.

A redução permite conservar a identidade local atual, inclusive o comportamento das fixtures puras sem PK. `app/ponto/turnos.py:184-186`, `app/ponto/tests/test_teto_vira_aviso.py:332-351`.

## 3. Redução versus manutenção da composição

**Sim. Conservar o comportamento da MAIN em todo par afetado pela virada fecha os dois contraexemplos e permite retirar código**, desde que a guarda seja aplicada também à porta financeira sem segmento. `app/ponto/turnos.py:1557-1562,1942-1990,2072-2073`.

| Aspecto | Reduzir | Manter composição |
|---|---|---|
| Dissenso financeiro | Conserva as peças anteriores ao fecho | Exige certificado histórico integral disponível à apuração |
| Tentativa sem PK | Recupera a igualdade nos casos introduzidos pela composição | Exige identidade compartilhada entre cópias |
| Alimentação | Exige conhecimento do segmento | Exige conhecimento do segmento e transporte dos certificados |
| R4 concordante | Volta a separado | Continua fechado |
| Fechos longe da virada | Permanecem curados | Permanecem curados |

`app/ponto/turnos.py:1537-1565,1942-1990`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-402,497-527`.

Manter a composição exige ainda selar a concordância entre os parâmetros do histórico e os parâmetros financeiros. Caso o histórico feche e a porta financeira apenas recuse o fecho sem certificado, aparece a divergência no sentido inverso. `app/ponto/motor_calculo_v2.py:551-554,970-985`, `app/ponto/turnos.py:2064-2073`.

A redução retira:

- `_compor_fechos_adiados`, inclusive `assinatura`.
- `fechos_adiados` de `_TurnosComAta`.
- Acumulação e consumo de `adiados`.
- Importação de `Counter`, usada pela composição.
- Os dois registros correspondentes da catraca.

`app/ponto/turnos.py:38,46-51,1541,1562,1942-1990,2046,2072-2073`, `app/core/tests/test_medida_turno_do_par.py:157-159`.

Permanecem `_pks_do_turno`, o materializador único, os pendentes locais e o carimbo C9. Todos têm consumidores independentes da composição. `app/ponto/turnos.py:177-221,1178-1182,1537-1565,2272-2286,2308,3374`.

## 4. Decisão e brief do construtor

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestável, pendente da medida real.**

A cura das regressões introduzidas pela obra é obrigatória. A necessidade de manter a ampliação da cura na virada depende da medida exigida pelo LACO. `CLAUDE.md:162-179,212-220,233-238`.

O dado fornecido registra:

| Medida anterior | Resultado |
|---|---:|
| Colaboradores com batida | 727 |
| Colaboradores com virada | 498 |
| Viradas | 839 |
| Colaboradores com aberto encontrado pela sonda anterior | 6 |
| Abertos encontrados | 11 |

`x_2_laco_n1m.md`, seção 1, referência a `x_5_medida_da_virada.txt:3-73` no anexo.

Esses números medem outra ampliação da obra, a segunda passada. A incidência dos dois bloqueios atuais permanece [nao verificado].

### Arquivos e funções

| Arquivo | Alteração proposta |
|---|---|
| `app/ponto/turnos.py:1537-1565` | Guarda única antes do materializador. |
| `app/ponto/turnos.py:1942-1990,2044-2075` | Retirada da composição. |
| `app/ponto/turnos.py:1613-1647` | Alimentação da informação de segmento na porta existente da ata. |
| `app/escala/utils.py:85-109` | Completar a alimentação do DNA com a informação necessária do vínculo. |
| `app/core/tests/test_medida_turno_do_par.py:157-159` | Retirar os símbolos eliminados. |
| `app/ponto/tests/test_contract_no_batida_date.py:364-367` | Registrar eventual nova leitura civil usada exclusivamente para a guarda da geometria. |

O motor permanece fora do diff por MOTOR-879-AO-DP-1812-2320. `app/docs/CORTES.md:789`, conforme x_5.

### REDs pela porta real

| RED | Asserção |
|---|---|
| B1, 1.050/732 min | Histórico conserva os dois dias. Apuração por fatias e espelho deixam de produzir o período fechado indevido. |
| B1, dissenso de 870 min | A autorização unilateral de A deixa de produzir o fecho financeiro. |
| B2, R4 | Consultar S tentativa, gravar a mesma S e consultar novamente. Ambas respondem D+1. |
| B2, vínculo contínuo | A mesma geometria responde D antes e depois da gravação e fecha com aviso. |
| R5 | Fecho de 780/732 min dentro de A preservado nas portas histórica, financeira e C9. |
| Motor partido | Virada separada e controle interno fechado, inclusive com mapa de papéis vazio. |
| A→B→A | A igualdade dos donos nos extremos não autoriza atravessar B. |
| Dia sem dono | Ausência de célula ou vínculo não se confunde com continuidade de segmento. |

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-421,487-527`, `app/ponto/tests/test_teto_vira_aviso.py:766-792`, `app/ponto/motor_calculo_v2.py:523-550`, `app/escala/alimentacao.py:281-298`.

### Asserções atuais que mudam

- R4, templates diferentes e três vínculos sem reivindicação concorrente passam a exigir E aberta e S órfã, com C9 separado de 780/732 minutos e multiplicidade unitária. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-402,469-476`.
- O caso de duas órfãs passa a exigir três peças, preservando E, S1 e S2 e atribuindo o carimbo ao par que o recebeu. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:438-450`.
- R1, R2, R3, D2, dissensos, reivindicação concorrente e os limites dentro do segmento conservam seus gabaritos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:352-384,404-436,452-467,478-556`.
- O selo C9 separado deve ser conferido na consulta que contém ambas as peças. O recorte estreito conserva a igualdade dos turnos e das PKs. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`, `app/ponto/turnos.py:208-211`.

**Cuidado obrigatório com o caso de origem.** A fixture de COL129 cria uma troca de vínculo artificial em D+1, enquanto exige o fecho de todos os onze mais três pares pelas portas. A sonda precisa provar que a redução conserva os casos reais de origem antes de alterar essa fixture. `app/ponto/tests/test_teto_vira_aviso.py:500-520,544-586`, `app/docs/CORTES.md:730-733`.

O dado de produção fornecido não informa os proprietários de todos esses pares. [nao verificado]

### Mutantes

| Mutante | RED que deve morrer |
|---|---|
| Restabelecer `segmento is None` como autorização incondicional | B1 |
| Retirar a guarda histórica ou recolocar a composição | R4/B2 |
| Conferir somente o dia do fecho | Adversarial de 1.050 min |
| Comparar template ou marcos em vez do vínculo | R4 com template idêntico |
| Comparar somente os donos dos extremos | A→B→A |
| Desligar o aviso em todo colaborador que teve virada | R5 |
| Perder a informação do segmento na projeção do motor partido | RED do partido |

`app/ponto/turnos.py:1557-1562,1962-1981`, `app/ponto/motor_calculo_v2.py:523-526`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393,487-505`.

Execução dos REDs, mutantes, suíte e selos de consultas [nao verificado]. [nao verificado]

**LEI-AKITA:** `origem=app/ponto/turnos.py:1557; testemunha=segmentos decididos por escala/alimentacao.py:240-298; RED=B1+B2+R5; juizes novos=0; escritor do fecho=app/ponto/turnos.py:1178`.

`CLAUDE.md:11-15,58-66`.

## 5. Sonda de impacto

### Universo e critério

- B1 financeiro mensal, todos os colaboradores de `universo_da_competencia` nas competências 10, 11 e 12 de 2026. `app/ponto/services/fechamento.py:505-566`.
- B1 espelho e B2, colaboradores com marcas apuráveis cujo julgamento alcança a competência. Inclui desligados com histórico. `app/ponto/turnos.py:3104-3136,3252-3298`.
- Cada competência usa o corte da própria empresa. `app/ponto/janelas.py:66-69`.
- A medida da redução inclui todos os fechos com aviso que seriam retirados pela guarda da virada, mesmo quando hoje existe concordância. `app/ponto/turnos.py:1557-1562,1942-1990`.

A sonda deve rodar **com o código da candidata sobre a base de produção**, em processo isolado, sem deploy. A MAIN sozinha não contém o escritor e a composição que precisam ser observados. A disponibilidade dessa candidata no ambiente executor [nao verificado]. [nao verificado]

O script abaixo observa as funções existentes mediante substituições temporárias em memória. Usa a porta financeira em modo de leitura e a transação PostgreSQL read-only. `app/ponto/services/fechamento.py:648-672`, `app/ponto/services/espelho.py:1222-1229`.

A diferença entre tentativa e marca gravada é medida retirando primeiro a PK original da carga em memória. Assim, a tentativa ocupa o lugar da marca, sem duplicá-la artificialmente. `app/ponto/turnos.py:3268-3295`.

```python
import copy
import logging
import datetime as dt
from collections import Counter, defaultdict
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador
from ponto import turnos as T
from ponto.services import fechamento as F
from ponto.services.espelho import autoridade_do_periodo
from ponto.janelas import janela_fechamento
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from folha.models import ExportacaoDominio
from folha.export import agregar_export_dominio, competencia_entregue

logging.disable(logging.CRITICAL)

MESES = (10, 11, 12)
ANO = 2026
UM = dt.timedelta(days=1)

P = T.parear_turnos
W = T._materializar_fecho_com_aviso
C = T._compor_fechos_adiados
L = T._carregar_dias_das_batidas
A = F.apurar_por_fatia

pares = defaultdict(dict)
colabs = defaultdict(set)
erros = defaultdict(set)
numeros = defaultdict(Counter)
exportacoes = defaultdict(set)
matriculas_encontradas = defaultdict(set)

CAMPOS = (
    'minutos_trabalhados',
    'minutos_extra_50',
    'minutos_extra_100',
    'minutos_noturnos_legais',
    'minutos_intrajornada_indenizada',
)

def observar(destino):
    def escritor(aberto, orfa, dia, marcos, teto, vao):
        chave = (
            aberto.data_turno,
            orfa.data_turno,
            dia,
            tuple(b.pk for b in aberto.batidas),
            tuple(b.pk for b in orfa.batidas),
            tuple(marcos[:2]),
            teto,
            vao,
        )
        destino[chave] = (aberto.entrada.pk, orfa.saida.pk)
        return W(aberto, orfa, dia, marcos, teto, vao)
    return escritor

def contar(mes, classe, cid, e, s, vao):
    pares[mes, classe][cid, e, s] = vao
    colabs[mes, classe].add(cid)

def fim_certificado(chave, pontas):
    return chave[2], *pontas, chave[3] + chave[4]

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()

    universo = {
        m: set(F.universo_da_competencia(m, ANO)
               .values_list('pk', flat=True))
        for m in MESES
    }

    for colab in Colaborador.objects.select_related('empresa').order_by(
        'pk'
    ).iterator(chunk_size=200):

        cid = colab.pk
        historico = {}
        compostos = {}

        try:
            with transaction.atomic():
                bs = list(T.batidas_apuraveis(colab)
                          .order_by('timestamp', 'pk'))
                if not bs:
                    continue

                por_pk = {b.pk: b for b in bs}
                repeticoes = Counter(b.timestamp for b in bs)
                civis = [T.data_local(b.timestamp) for b in bs]

                inicio = min(civis) - UM
                ultimo = max(civis)
                ci, cf = T.janela_com_pad(inicio, ultimo)

                cel = celulas_do_periodo([cid], ci, cf)
                esc = escalas_do_periodo_por_colab(
                    [cid], ci, ultimo,
                    mais=[c.escala_geradora_id for c in cel.values()],
                ).get(cid, ())
                esc = sorted(esc, key=lambda e: e.data_inicio)
                donos = {}

                def dono(d):
                    if d not in donos:
                        donos[d] = getattr(
                            vinculo_do_dia(cid, d, esc, celulas=cel),
                            'pk', None,
                        )
                    return donos[d]

                def atravessa(k):
                    ds = list(k[:3])
                    ds.extend(
                        T.data_local(

[truncado em 20000 de 33593 caracteres]

## 19/12 06:51 · sessao 4592ff615124 · - · - · origem=Ronald (tmux)

A sonda deve executar a candidata sobre uma conexão de produção somente leitura, utilizando:

- `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, retornar_objeto=True)` para a apuração financeira real. `app/ponto/services/fechamento.py:648-672,991-994,1383-1389`.
- Observação do escritor `_materializar_fecho_com_aviso` e da composição histórica, comparando certificados pelas PKs ordenadas, dias, marcos, teto e vão. `app/ponto/turnos.py:1178-1182,1942-1990`.
- Reapresentação da tentativa após retirar sua PK original da carga em memória. `app/ponto/turnos.py:3182-3208,3268-3295`.
- Competências delimitadas pelo corte de cada empresa e universo financeiro definido pelo escritor. `app/ponto/janelas.py:66-69`, `app/ponto/services/fechamento.py:505-566`.
- Conferência dos registros históricos e vigentes de exportação. `app/folha/models.py:75-102`, `app/folha/export.py:310-321,668-706`.

O script completo foi encaminhado ao agente principal. Execução, incidência em produção e diferenças efetivamente exportadas [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 19/12 06:50 · sessao 8b98effaab3e · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | fatia livre ja: nenhuma | perguntas de lei: 0 | proximo: preparar PROPOSITOR e liberar os dois selos compartilhados | onde: app/core/tests/test_medida_turno_do_par.py:229,287,543-550

## 1. Resultado do censo

Os 16 sítios fora do motor estão distribuídos em dez arquivos. O corte de 18/12 às 14:10 continua vigente e exige a baixa efetiva da dívida. (`app/ponto/tests/test_contract_no_batida_date.py:172-345`, `app/docs/CORTES.md:751-757`)

**Achado de concorrência:** além da catraca J, existe uma segunda catraca que registra as ocorrências de derivação do dia e exige a atualização do registro no mesmo commit da cura. Os dois arquivos de teste estão em voo na MOTOR-LE-O-TURNO. O segundo também está na INTERVALO. Isso impede uma fatia integralmente independente neste momento. (`app/core/tests/test_medida_turno_do_par.py:200-237,258-295,518-550`, anexo x_3)

O hash foi recebido como premissa. A cópia está sem metadados Git acessíveis. HEAD, execução dos testes e impacto atual em produção [nao verificado]. [nao verificado]

### Autoridades disponíveis

| Pergunta | Autoridade existente |
|---|---|
| A que dia pertence cada PK? | `dia_das_batidas` (`app/ponto/turnos.py:3027-3054`). |
| A que dia pertence esta batida ou tentativa? | `dia_do_turno_da_batida` (`app/ponto/turnos.py:3070-3096`). |
| A que dias pertencem estas PKs de vários colaboradores? | `dias_das_batidas_identificadas` (`app/ponto/turnos.py:3057-3062`). |
| Quais batidas compõem os turnos deste dia? | `batidas_do_dia_turno` (`app/ponto/turnos.py:3416-3444`). |
| Qual o dia, estado e composição de cada turno? | `turnos_do_colab` e `Turno.data_turno` (`app/ponto/turnos.py:43,1864`). |
| Quais dias um salvamento afetou? | `julgamento_do_salvamento`, `dias_do_salvamento` (`app/ponto/turnos.py:3246-3292`). |
| Qual dia o motor atribuiu ao período já apurado? | `ResultadoMes.dia_da_jornada[id(periodo)]` (`app/ponto/motor_calculo_v2.py:313,3011`). |

A carga de `dia_das_batidas` considera o histórico apurável, células, vínculos e DNA. Chamar uma vez por batida repetiria esse trabalho. Existe carga em lote com compartilhamento do julgamento. (`app/ponto/turnos.py:3140-3235,3295-3385`)

## 2. Os 16 sítios

Os REDs abaixo são especificações de casos sintéticos pela regra. Quando há teste já escrito, indico sua localização. A ocorrência desses casos na frota atual permanece [nao verificado]. [nao verificado]

### Fatia A — `disputa_emissao.py` (2)

**1. `app/chamados/services/disputa_emissao.py:810` — dia da entrada**

- **Pergunta.** A entrada pertence ao par que resolve o chamado? Lê o dia civil mediante `localtime(...).date()`. O núcleo já entregou o turno, seu `data_turno` e seu `cross_meianoite`. (`app/chamados/services/disputa_emissao.py:786-813`, `app/ponto/turnos.py:319-331`)
- **Destino.** Cobrança. Alimenta `motivo_fora_da_fabrica` e os emissores de regularização. (`app/chamados/services/disputa_emissao.py:881-894,1192,1219`)
- **RED.** Escala noturna D 23:50–D+1 07:50, E D+1 00:02, S D+1 07:50. O turno pertence a D, embora ambas as batidas tenham data civil D+1. O teste atual da função deixa de reconhecer a virada. (`app/ponto/turnos.py:255-331`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`)
- **Custo e ciclo.** Zero consultas adicionais para ler o turno existente. A função já importa localmente `turnos_do_colab`. (`app/chamados/services/disputa_emissao.py:802-813`)

**2. `app/chamados/services/disputa_emissao.py:811` — dia da saída**

- **Pergunta.** A saída fecha o turno denunciado na data de referência? Lê o dia civil localizado da saída. A autoridade sobre o dia da jornada é `t.data_turno`. (`app/chamados/services/disputa_emissao.py:811-813`, `app/ponto/turnos.py:319-331`)
- **Destino.** A mesma decisão de cobrança do sítio 1, inclusive a causa `turno_fechado_na_virada` apresentada pelo leitor do painel. (`app/chamados/services/disputa_emissao.py:881-894`, `app/chamados/services/pergunta_no_app.py:176`)
- **RED.** Noturno D 19:00–D+1 07:00, par completo nessas horas. O predicado civil também absolve a referência D+1. O par pertence a D. O chamado de D+1 precisa ser julgado pelo seu próprio fato. Controle de par completo e de intervalo que cruza meia-noite já existe. (`app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`, `app/ponto/turnos.py:319-331`)
- **Custo e ciclo.** Os dois sítios devem aproveitar a mesma leitura do turno. O predicado envolve também a duração máxima de 26 horas. (`app/chamados/services/disputa_emissao.py:803-813`)

**Cuidado da fatia.** `cross_meianoite` no juiz compara o dia da saída com o `data_turno`. Por isso, sua semântica abrange inclusive o RED da entrada atrasada depois de meia-noite. (`app/ponto/turnos.py:329-331`)

### Fatia B — `escala/utils.py` (1)

**3. `app/escala/utils.py:1965` — destino da sobra**

- **Pergunta.** Em qual linha da grade deve cair uma marca ainda não consumida? `locs[_k][0]` já foi localizado, e `.date()` obtém a data civil. (`app/escala/utils.py:1452,1960-1983`)
- **Autoridade.** `dia_das_batidas` responde quem reclama a PK, inclusive quando nenhum turno a reclama. A grade já dispõe de turnos julgados na pré-passagem e posteriormente com sua própria ata. (`app/ponto/turnos.py:3027-3054`, `app/escala/utils.py:1584-1604,2029-2049`)
- **Destino.** Tela, cobrança e indiretamente dinheiro. A sobra ocupa `I` ou entra em `orfas`, participa dos overlays, da ata e do veredito consumido pelo cartório. (`app/escala/utils.py:1970-2001,2033-2049,2061-2067`)
- **RED.** Cadastro D 23:50–D+1 07:50, marcas 00:02 e 07:50 de D+1 ainda sobrando na montagem. Se reclamadas pelo turno D, seu destino é D. Uma marca realmente sem reclamante segue no dia em que ocorreu. Cobrir também a segunda madrugada, D+2, do exemplo já selado. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/ponto/turnos.py:3030-3034`)
- **Custo e ciclo.** Aproveitar o julgamento da pré-passagem e compatibilizá-lo com a ata desta montagem. A carga histórica importa `escala.utils.marcos_dna_periodo`. Há risco de dependência circular e de ler a ata anterior se simplesmente for feita nova consulta. (`app/ponto/turnos.py:3148-3149,3220-3225`, `app/escala/utils.py:2013-2049`)

### Fatia C — `folha/export.py` (1)

**4. `app/folha/export.py:518` — férias com batida**

- **Pergunta.** Qual dia entra no cruzamento férias × batida que retém o colaborador? Usa data civil localizada. (`app/folha/export.py:478-530`)
- **Autoridade.** A função já consulta `dia_das_batidas` para publicar separadamente o dia do turno das marcas retidas. O juiz do dia responde a esse segundo campo. O cruzamento físico entre instante trabalhado e período de férias possui semântica própria descrita na função. (`app/folha/export.py:478-494,517-530`)
- **Destino.** Retenção do TXT, tela administrativa e retrato da folha. (`app/folha/export.py:910-911,999-1009`, `app/folha/retrato_folha.py:1286,1314-1315`)
- **Caso discriminante.** Férias começam D+1. Plantão D 19:00–D+1 07:00, E19:00/S07:00. A saída ocorreu fisicamente nas férias, mas pertence ao turno D. A L-085 atribui a jornada a D. O comportamento da retenção diante dessa distinção precisa ser preservado ou demonstrado pelo teste da regra específica de férias. Os testes existentes cobrem presença, ausência, cancelamento e competência, mas a prova de equivalência na virada está [nao verificado]. (`app/docs/LEIS.md:119`, `app/folha/tests/test_ferias_com_batida.py:74-102`)
- **Custo e ciclo.** Hoje há carga de batidas por colaborador e consulta do juiz quando existem marcas retidas. A carga em lote por PK está disponível. O import do juiz já está dentro da função. (`app/folha/export.py:501,516-528`, `app/ponto/turnos.py:3057-3062`)

### Fatia D — `ponto/calculador/nucleo.py` (2)

**5. `app/ponto/calculador/nucleo.py:141` — `_e.date()`**

- **Pergunta.** Qual a chave diária do segmento de trabalho quando o terceiro elemento do par está ausente? Lê `.date()` diretamente do instante recebido. (`app/ponto/calculador/nucleo.py:110-159`)
- **Autoridade.** O terceiro elemento já transporta o dia da jornada, proveniente do mapa do resultado. Com apenas dois datetimes, o núcleo puro não possui identidade da batida nem cadastro suficiente para consultar o juiz. (`app/ponto/calculador/nucleo.py:135-141`, `app/ponto/calculador/alimentacao.py:87-102,129-168`)
- **Destino.** Rubricas por dia do calculador, releitura do período e DIFF. (`app/ponto/calculador/alimentacao.py:518-524`, `app/ponto/calculador/periodo.py:350`, `app/ponto/management/commands/diff_calculador.py:448`)
- **RED existente.** Plantão 22/09 18:53–23/09 07:00, intervalo 01:00–02:00. Os 667 minutos trabalhados e 60 de pausa pertencem a 22/09. Sem o dia fornecido, o núcleo divide a jornada em 367 e 300 minutos, em dias diferentes. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:151-185`)
- **Custo e ciclo.** Zero consultas se o leitor receber o dia já julgado. Introduzir ORM dentro do núcleo puro criaria dependência nova da alimentação. (`app/ponto/calculador/nucleo.py:22-25,42`, `app/ponto/calculador/alimentacao.py:518-524`)

**6. `app/ponto/calculador/nucleo.py:241` — `tu[0].date()`**

- **Pergunta.** Qual dia recebe o grupo que o oráculo reconstruiu a partir de timestamps? Lê o atributo `.date()` do primeiro instante. (`app/ponto/calculador/nucleo.py:224-258`)
- **Autoridade.** Nenhuma resposta exata para a entrada dessa função quando ela recebe somente timestamps. `dia_das_batidas` responde mediante identidade, colaborador e cadastro, dados que precisam chegar pela alimentação. (`app/ponto/calculador/nucleo.py:42,109-110,241`, `app/ponto/turnos.py:3027-3054`)
- **Destino.** Diagnóstico E6 e caminho alternativo do DIFF. O E6 completo já tem retirada autorizada depois do comboio INTERVALO/TOLERANCIA. (`app/ponto/management/commands/e6_oraculo.py:153`, `app/ponto/management/commands/diff_calculador.py:361,448`, `app/docs/BACKLOG.md:2904-2905`)
- **RED.** Dois dias de cadastro noturno 23:50–07:50. E/S na madrugada D+1 00:02–07:50 e D+2 00:10–07:50. A resposta do juiz é D=468, D+1=460, D+2=0. O agrupamento pela primeira marca civil desloca as duas jornadas. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`)
- **Custo e ciclo.** O caminho puro pode receber a resposta sem consulta própria. A migração ou retirada dos chamadores que usam entrada sem dia merece censo conjunto com APOSENTA-ORACULO. (`app/ponto/calculador/nucleo.py:109-159,224-258`, `app/docs/PROMPTS.md:3766`)

O teste de compatibilidade ainda exige que pares de dois elementos funcionem. A eliminação do fallback precisa considerar esse contrato. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:185-192`)

### Fatia E — `ponto/janelas.py` (1)

**7. `app/ponto/janelas.py:96` — competência fechada**

- **Pergunta.** Quais competências precisam estar abertas para permitir a escrita? Lê `localtime(timestamp).date()` e consulta também `data_turno` quando diferente. (`app/ponto/janelas.py:87-104`)
- **Autoridade.** `dia_do_turno_da_batida` já chega pelo flip e o dia declarado da pergunta chega pela materialização. Nenhuma função de dia responde sozinha à guarda das duas competências. (`app/ponto/services/flip_batida.py:38-45`, `app/chamados/services/materializacao.py:925-931`)
- **Destino.** Bloqueio de escrita, materialização de resposta, flip e tela de recusa. Também é chamada pela lavra da foto de folgas. (`app/ponto/registro_batida.py:205-210`, `app/chamados/services/materializacao.py:928-930`, `app/escala/management/commands/lavrar_foto_folgas.py:95`)
- **Caso discriminante já selado.** Corte 21, turno do dia 20, saída às 02:00 do dia 21. O escritor deve recusar quando qualquer uma das duas competências estiver fechada. Existe teste explícito para os dois meses. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`)
- **Custo e ciclo.** Atualmente, até duas consultas de fechamento, mais eventual leitura do corte da empresa. O módulo declara finalidade de baixo acoplamento. Inserir nele a carga histórica do juiz sem necessidade seria uma regressão de custo e dependência. (`app/ponto/janelas.py:1-7,48-64,94-104`)

**Decisão da fatia:** substituir a consulta dupla por somente `data_turno` viola um teste existente. Não há prova de que o sítio inteiro seja apenas baixa de registro. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`)

### Fatia F — `ponto/propositor.py` (1)

**8. `app/ponto/propositor.py:364` — completude posicional**

- **Pergunta.** Quais marcas alimentam o teste da completude deste dia? Carrega D−1/D/D+1 e conserva pela data civil localizada. (`app/ponto/propositor.py:341-368`)
- **Autoridade.** `dia_das_batidas`, para recortar as marcas pela jornada atribuída. `primeiro_furo_posicional` continua responsável pela completude. (`app/ponto/turnos.py:3027-3054`, `app/ponto/propositor.py:277-338`)
- **Destino.** Cobrança. O reconciliador usa o booleano para vetar uma representação de turno aberto quando todos os dias correspondentes estão completos. (`app/chamados/reconciliador.py:84-117`)
- **RED proposto.** Cadastro D−1 18:00–D 02:00, cadastro D 09:00–13:00. Batidas nas quatro pontas. A saída 02:00 pertence a D−1. Para D, a posição recebe 09:00 e 13:00 e declara completo. O filtro civil recebe três marcas e o teste posicional de jornada curta recusa a completude. A execução do caso integral com o juiz real está [nao verificado]. (`app/ponto/propositor.py:307-309,357-368`, `app/ponto/turnos.py:3105-3114`)
- **Custo e ciclo.** A consulta atual de marcas é uma seleção ORM da vizinhança. O juiz exige carga histórica, que deve ocorrer uma vez por julgamento. Import local de `ponto.turnos` mantém a dependência no coletor. Ciclo efetivo [nao verificado]. (`app/ponto/propositor.py:346-364`, `app/ponto/turnos.py:3140-3235`)

### Fatia G — `ponto/services/cartorio.py` (1)

**9. `app/ponto/services/cartorio.py:1428` — início de adesão**

- **Pergunta.** Desde qual dia o colaborador está em operação? Lê a data civil da primeira batida viva da vida. (`app/ponto/services/cartorio.py:1419-1434`)
- **Autoridade.** `dia_do_turno_da_batida(c, _p)` responde o dia atribuído àquela mesma primeira marca. (`app/ponto/turnos.py:3070-3096`)
- **Destino.** Cobrança e lavratura da célula. O valor entra como `em_operacao_desde` no supra-juiz, que decide `pre_adocao`. (`app/ponto/services/cartorio.py:1735`, `app/ponto/supra_juiz.py:314,385,505`)
- **RED.** Primeiro plantão cadastrado em D 23:50–D+1 07:50, primeiras marcas da vida E00:02/S07:50 em D+1. O juiz atribui D. A adesão civil deixa D anterior à adoção e pode impedir a cobrança de seus marcos faltantes. (`app/ponto/turnos.py:255-331`, `app/ponto/supra_juiz.py:314,385`)
- **Custo e ciclo.** Hoje uma consulta `.first()`. O juiz acrescenta a carga histórica. A rodada deve compartilhar essa resposta quando já tiver a geometria disponível. O cartório já depende das autoridades de `turnos` em import local. (`app/ponto/services/cartorio.py:1426-1428,1458-1459`, `app/ponto/turnos.py:3140-3235`)

### Fatia H — `ponto/services/credito_parcial.py` (1)

**10. `app/ponto/services/credito_parcial.py:77` — dia do período para crédito**

- **Pergunta.** A qual dia pertence o atraso deste período? Usa `localtime(p.entrada).date()`. (`app/ponto/services/credito_parcial.py:73-88`)
- **Autoridade.** `resultado.dia_da_jornada[id(p)]`, já disponível no único chamador produtivo encontrado de `atraso_por_dia`. O período isolado recebido pela função não transporta o mapa. (`app/ponto/services/fechamento.py:1261-1268,1478`)
- **Destino.** Dinheiro direto. O crédito usado reduz `FechamentoMensal.horas_atraso` e os mapas chegam à lavratura do DiaPago. (`app/ponto/services/fechamento.py:1265-1268,1465-1466`, `app/ponto/services/dia_pago.py:293-298`)
- **RED.** Cadastro D noturno, segmento que retorna do intervalo em D+1 pertencente a D, 30 minutos de atraso apurados nesse período e crédito sem ponta de 30 minutos em D. Pela regra do próprio dia, sobram zero minutos de atraso. A chave civil D+1 impede o abatimento. (`app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:86-89`, `app/ponto/services/credito_parcial.py:35-51,80-102`)
- **Custo e ciclo.** Zero consultas adicionais mediante passagem do mapa já apurado. Evitar dependência de `credito_parcial` para `fechamento`, que já o importa. (`app/ponto/services/fechamento.py:1261-1265`)

### Fatia I — `ponto/services/dia_pago.py` (1)

**11. `app/ponto/services/dia_pago.py:132` — fallback do dia do período**

- **Pergunta.** A qual dia vai o período quando o mapa inexiste ou não contém sua identidade? Lê data civil localizada da entrada. (`app/ponto/services/dia_pago.py:109-132`)
- **Autoridade.** Mapa `dia_da_jornada`, quando disponível. Para o período isolado sem mapa, nenhuma função existente recebe informação suficiente para determinar sua jornada com segurança. (`app/ponto/services/dia_pago.py:127-132`, `app/ponto/turnos.py:3070-3096`)
- **Destino.** Dinheiro por dia, dobra de feriado, calendário e testemunha da exportação. Também é lido pela alimentação do calculador. (`app/ponto/services/dia_pago.py:139-155,198,250,262,276`, `app/folha/porta_export.py:108,346`, `app/ponto/calculador/alimentacao.py:379-404`)
- **Caso discriminante escrito.** O teste de `_dia_de` fornece entrada 29/09 19:13 e mapa indicando 28/09. Com mapa exige 28/09, sem mapa exige 29/09. O fallback também é exigido quando a identidade do período falta no mapa. (`app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:53-76`)
- **Achado.** A docstring atribui a ausência de mapa ao `retratar_exportada`. O corpo atual dessa porta lê grade e linhas existentes sem chamar `_dia_de` no caminho examinado. O alcance produtivo atual do fallback continua [nao verificado]. (`app/ponto/services/dia_pago.py:123-125,440-511`)
- **Custo e ciclo.** Zero consultas pelo mapa. A recuperação mediante histórico exigiria identidade e colaborador no chamador. DiaPago já importa localmente fechamento e motor em outros caminhos, portanto não convém criar dependência de módulo adicional. (`app/ponto/services/dia_pago.py:147,127-132,478-484`)

### Fatia J — `ponto/services/fechamento.py` (5)

**12. `app/ponto/services/fechamento.py:253` — seleção da fatia**

- **Pergunta.** Quais batidas entram na fatia de vigência e em sua borda? Usa `_data_local(b.timestamp)`. (`app/ponto/services/fechamento.py:253,384-396`)
- **Autoridade.** `dia_das_batidas` determina o dia da jornada. A geometria física de carga já utiliza `data_local`. O sítio mistura a chave da fatia com a carga necessária para o pareamento. (`app/ponto/services/fechamento.py:253-264,384-415`)
- **Destino.** Dinheiro do mensal e testemunha do espelho. (`app/ponto/services/fechamento.py:991,410-438`, `app/ponto/services/espelho.py:1224`)
- **RED.** Vínculo A em D, vínculo B em D+1; plantão de A com duas marcas em D+1 00:02–07:50 reclamadas por D. Os minutos são da jornada de A. A chave civil aponta para B. Os testes existentes exigem simultaneamente conservar os limites físicos do pad e a localização UTC−3. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`)
- **Custo e ciclo.** Aproveitar a geometria existente e julgar uma vez por lote. A chamada já usa autoridades de `turnos`, `juiz_batida` e motor. (`app/ponto/services/fechamento.py:225-227,398-415`)

**13. `app/ponto/services/fechamento.py:1031` — descoberta de dia órfão**

- **Pergunta.** Em quais dias há batida que nenhuma fatia visitou? Lê `localtime(...).date()`. (`app/ponto/services/fechamento.py:1030-1034`)
- **Autoridade.** Mapa diário por PK comparado com `_dias_cobertos`. (`app/ponto/turnos.py:3027-3054`, `app/ponto/services/fechamento.py:998,1034`)
- **Destino.** Dinheiro. Determina se haverá a passada adicional para trabalho em dia sem cobertura de vínculo. (`app/ponto/services/fechamento.py:1035-1081`)
- **RED.** Último dia do vínculo D, E19:00/S07:00 em D+1. Jornada D já coberta, D+1 sem vínculo. A saída civil pode introduzir uma falsa candidatura a dia ór

[truncado em 20000 de 31477 caracteres]

## 19/12 06:49 · sessao eac493d68975 · - · - · origem=Ronald (tmux)

**Bloqueio financeiro real, por leitura estática.** As fatias recebem batidas de D±1, e a consulta conjunta na virada exige quatro marcações. O contraexemplo de duas passa diretamente ao pareador sem segmento. O fechamento materializado alimenta o mapa financeiro e os períodos calculados. `app/ponto/services/fechamento.py:310-335,349-359,395-413`, `app/ponto/motor_calculo_v2.py:515-554,970-985,2599-2606,2713-2744`.

**A guarda exige informação do vínculo.** Dois vínculos consecutivos com template e DNA idênticos são indistinguíveis, pelo insumo atual, de um vínculo contínuo. `app/escala/utils.py:85-106`. O juiz existente `vinculo_do_dia` resolve também dias sem célula pela vigência e precedência. `app/escala/alimentacao.py:240-298`.

Para reduzir preservando o pareamento puro, é necessário enriquecer a alimentação com os donos dos dias, conservando a geometria original. O custo inclui a cobertura das bordas e do motor partido, que recompõe o dicionário de DNA e descartaria seus metadados. Seu mapa de papéis só é fornecido quando há células e pode estar vazio. `app/ponto/motor_calculo_v2.py:518-550`, `app/ponto/turnos.py:1613-1616,1642-1647,1902`.

Uma carga centralizada dos donos na porta de `parear_turnos`, delegando uma única vez ao corpo puro, evita a dependência de cada chamador, porém aumenta queries e altera o contrato público de pureza. `app/ponto/turnos.py:1214-1217`, `app/escala/alimentacao.py:107-163,240-298`. Viabilidade de desempenho e REDs [nao verificado].

A sonda deve usar `autoridade_do_periodo`, observar os fechos declarados pela função real `turnos_via_autoridade`, cruzá-los com os períodos efetivamente calculados e com o histórico correspondente. `app/ponto/services/espelho.py:1029,1222-1229`, `app/ponto/motor_calculo_v2.py:578-579,3011,3045-3051`. A ocorrência em TXT exige conferir o registro vigente e sua matrícula internamente, publicando apenas IDs e contagens. `app/folha/export.py:668-704,1120-1125`. Impacto real [nao verificado].

## 19/12 06:49 · sessao b8a538b70a55 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI — REDUZIR ESCOPO | contestável**, sujeito à medida real e à preservação dos casos de origem. A regressão criada pela obra bloqueia independentemente da incidência. A ampliação da cura na virada depende do critério de impacto. `CLAUDE.md:162-179,212-220,233-238`, `app/docs/CORTES.md:717,728,730-733`.

**Brief de testes para a redução** [nao verificado]

- R4, templates diferentes e três vínculos sem reivindicação concorrente passam a exigir aberto em D, órfã em D+1, C9 separado 780/732 e cada PK uma vez. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-402,469-476`.
- Duas órfãs passam a exigir três turnos, preservando ambas as saídas e o C9 da primeira. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:438-450`.
- R5, limites 1.560/1.561, fechos anteriores, dissenso e reivindicação concorrente conservam seus gabaritos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-436,452-467,478-556`.
- RED financeiro reproduz os casos de 1.050 e 870 minutos pela porta real do espelho/apuração por fatia, exigindo ausência do período indevidamente fechado. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413,487-495`, `app/ponto/services/espelho.py:1222-1229`.
- RED da tentativa consulta S sem PK antes de gravar e consulta a mesma S gravada depois, ambas em D+1. Controle dentro do segmento exige D em ambas as consultas, preservando também virada comum dentro do teto. `app/ponto/turnos.py:3182-3225`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:74-80`.
- As duas APIs consomem o dia antes de tipar e escrever. `app/api/views.py:591-607,660`, `app/api/views_core.py:574-590,648`. Preservar os controles de retipagem existentes. `app/api/tests/test_dia_batida_c1.py:42-48,103-109`.

**Atenção aos casos de origem.** A fixture cria artificialmente uma troca em D+1 para col129 e misto. O controle dos onze mais três pares exige fecho em todas as jornadas. Só se pode retirar essa virada artificial do col129 se a sonda comprovar que a origem real permanece curada. A fixture mista pode conservar a troca diurno/noturno anterior a D para continuar verificando C9 misto, com teste separado da virada recusada. `app/ponto/tests/test_teto_vira_aviso.py:500-520,544-586,794-852`, `app/docs/CORTES.md:731-733`. Incidência real [nao verificado].

Mutantes específicos devem retirar separadamente a guarda da porta sem segmento, retirar a guarda histórica, conferir apenas o dia do fecho, equiparar templates em vez de vínculos e desligar todos os fechos de um colaborador que teve virada. Os respectivos controles são B1, R4/B2, adversarial de 1.050 minutos, R4 de template idêntico e R5. Execução [nao verificado]. `app/ponto/turnos.py:1557-1562`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393,487-505`.

Retirar `_compor_fechos_adiados`, `fechos_adiados`, `Counter` e os dois registros da composição. `_pks_do_turno` tem outros consumidores e permanece. `app/ponto/turnos.py:38,47-51,1942-1990,2072-2073,2286,2308,3374`, `app/core/tests/test_medida_turno_do_par.py:157-159`.

A alimentação financeira precisa carregar identidade dos segmentos. O mapa de marcos sozinho não distingue vínculos de horário idêntico. O fornecedor atual devolve quatro horários por dia apenas quando há DNA com marcos. `app/escala/utils.py:85-109`. A autoridade do vínculo é `app/escala/alimentacao.py:240-298`. Qualquer enriquecimento precisa contemplar folga, dias sem célula e sequência A→B→A. Consultar diretamente o banco em `turnos_de_batidas` violaria seu contrato de pureza. `app/ponto/turnos.py:1583-1601`.

Perguntas de lei: **0**. A lacuna é de impacto e certificação. `CLAUDE.md:193-203`. Nenhum arquivo foi alterado.

## 19/12 06:46 · sessao 6ddf1183bc01 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: decidir como a foto mensal registra o afastamento integral | onde: app/folha/export.py:1221-1247

## Bloqueio D4

**A foto mensal perde a informação necessária para distinguir afastamento integral de ausência de escala.**

O contrato D4 determina a interrupção da construção nessa condição.

### Prova por inspeção do código

Aplicando D2 e D3, dois casos sintéticos produzem os seguintes valores:

| Campo | INSS integral sem batidas | Sem escala |
|---|---:|---:|
| Minutos previstos | 0 | 0 |
| Minutos realizados | 0 | 0 |
| Minutos abonados | 0 | 0 |
| Dias previstos | 0 | 0 |
| Horas trabalhadas | 0 | 0 |
| Motivo exigido por D4 | `afastado` | `sem_escala` |

Fundamento dos valores projetados: `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/dia_pago.py:399-437`, `app/ponto/models.py:437-451`.

Conferi também os outros campos disponíveis:

- `causa_espelho` pode devolver exatamente `sem_escala` nos dois casos. Seu classificador considera como previstos apenas os dias `trabalho`, na ausência de cobertura parcial. `app/folha/causas.py:39-74`.
- `motivos_espelho` pode ser uma lista vazia nos dois casos, pois registra motivos de retenção. `app/folha/export.py:1473-1490`.
- `previsto_em` registra o frescor da foto. `app/ponto/models.py:458-459`.
- `afastado_hoje` consulta afastamentos por colaborador e data. `app/ponto/turnos.py:2857-2864`.
- A simulação chama `prontidao(f)` diretamente, sem alimentação adicional. `app/folha/management/commands/simular_folha.py:87`.

Portanto, a foto precisa carregar uma informação adicional sobre a causa do previsto zero. A representação dessa informação fica pendente de decisão.

## Entrega interrompida

| Decisão | Situação |
|---|---|
| D1 | Transporte do efeito pendente. `app/escala/utils.py:1304-1345` |
| D2 | Derivação pendente. `app/ponto/services/dia_pago.py:399-437` |
| D3 | Unificação do previsto pendente. `app/ponto/services/fechamento.py:1319-1359` |
| D4 | **Bloqueia a obra.** `app/folha/export.py:1221-1247` |
| D5 | Versionamento pendente. `app/ponto/services/cartorio.py:284-303` |
| D6 | A falta literal já fica fora do universo do derivador. O saldo do cartão depende do previsto gravado. `app/ponto/services/dia_pago.py:422-423`, `app/relatorios/cartao_pela_celula.py:110-114` |

Nenhum arquivo editado nesta sessão. Nenhum juiz criado. Nenhum comando Django ou de aplicação executado.

**REDs, mutantes, idempotência, identidade do TXT exportado e impacto nas competências abertas:** [nao verificado]. A construção foi interrompida conforme D4, antes da implementação da bateria.

## 19/12 06:46 · sessao fcb735e8dc3d · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a mesma sonda nas duas arvores da sombra | onde: app/ponto/services/fechamento.py:648

## 1. Critérios da medida

- **Folha:** os 26 campos numéricos do fechamento real, inclusive os campos de grade que podem responder `None`. A apuração observa o resultado do processador chamado pelo próprio fechamento. `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:991-998,1360-1379,2171-2175`.
- **Universo:** colaboradores com batidas apuráveis na competência ou na vizinhança oficial do pareador. O universo da folha pode excluir parte deles, mesmo quando são fornecidos IDs explícitos. Essa exclusão será contabilizada. `app/ponto/turnos.py:1905-1920,3104-3137`, `app/ponto/services/fechamento.py:551-568,749-753`.
- **Multiplicidade:** a conferência usa o histórico integral. Isso permite detectar perdas de PK sem produzir falsos positivos nas bordas das competências. `app/ponto/turnos.py:1921-1937,3295-3344`.
- **Protegidas:** serão medidos tanto o devido virtual quanto o mensal gravado e a leitura oficial da guardada. `calcular_devido=True` permite calcular virtualmente uma competência guardada. `app/ponto/services/fechamento.py:671-672,792-810`.
- **Dissenso:** a candidata possui certificados dos dois donos das peças. O instrumento observa os votos efetivamente produzidos pela composição, inclusive os unilaterais. A existência desse mecanismo na base é [nao verificado]. `app/ponto/turnos.py:1942-1990`.
- **Relógio:** adotei o instante `2026-12-19T02:00:00-03:00`, conforme o molde fornecido. As duas execuções devem usar a mesma sombra congelada. [nao verificado]

## 2. Sonda única

Os imports e assinaturas internos estão referenciados nos comentários. A conferência foi feita na cópia disponibilizada. A identidade Git da cópia e a compatibilidade executável na MAIN estão [nao verificado], pois a cópia não contém os metadados Git.

```python
# sonda.py
import datetime as dt
import hashlib
import json
import logging
import sys
import traceback
from collections import Counter, defaultdict
from decimal import Decimal
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

# app/colaboradores/models.py:40,283,321
from colaboradores.models import Colaborador, Empresa

# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
from ponto.management.commands.aplicar_09_corte_b import CAMPOS

# app/ponto/models.py:403-475
from ponto.models import FechamentoMensal

# app/ponto/turnos.py:189,691,1905,1921,3104
from ponto import turnos as juiz

# app/ponto/janelas.py:12,66
from ponto.janelas import (
    janela_fechamento,
    limites_das_batidas_da_apuracao,
)

# app/ponto/services/fechamento.py:167,505,648,1867,1932
from ponto.services import fechamento

# app/ponto/calculador/nucleo.py:367
from ponto.calculador.nucleo import periodos_do_resultado

# app/ponto/services/espelho.py:1029,1250-1255
from ponto.services.espelho import autoridade_do_periodo

# app/escala/utils.py:2484-2504
from escala.utils import grade_espelho_janela

# app/escala/services/leitor_celula.py:487
from escala.services.leitor_celula import grade_da_celula

# app/ponto/services/dia_pago.py:399-435
from ponto.services.dia_pago import por_dia_da_grade

# app/escala/alimentacao.py:54,107,240
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)

# app/ponto/supra_juiz.py:162-187
from ponto.supra_juiz import cadastro_do_dia

# app/ponto/management/commands/e6_oraculo.py:113-195
from ponto.management.commands.e6_oraculo import InsumosDoDono

# app/ponto/janela_he.py:72,107,150
from ponto import janela_he


ALVO = (9, 10, 11, 12)
ANO = 2026
AGORA = dt.datetime.fromisoformat("2026-12-19T02:00:00-03:00")
HOJE = AGORA.date()
UM = dt.timedelta(days=1)

# Rodada integral: (0, 1).
# Fatiamento: (0, N), (1, N), ..., (N-1, N).
FATIA = (0, 1)

SAIDA = sys.stdout
CONTAGEM = Counter()

# app/ponto/motor_calculo_v2.py:208-267
MINUTOS = (
    "minutos_trabalhados",
    "minutos_noturnos_relogio",
    "minutos_noturnos_legais",
    "minutos_extra",
    "minutos_extra_50",
    "minutos_extra_100",
    "minutos_extra_50_noturna",
    "minutos_extra_100_noturna",
    "minutos_extra_100_feriado",
    "minutos_atraso",
    "minutos_saida_antecipada",
    "minutos_fora_janela",
    "minutos_base_da_he",
    "minutos_intrajornada_indenizada",
    "intra_descontada",
)

GRADE = (
    "tipo_dia",
    "minutos_previstos",
    "minutos_realizados",
    "realizado_sem_turno",
    "realizado_turno_aberto",
    "realizado_turno_longo",
    "sem_ancora",
    "futuro",
)


def numero(v):
    if v is None:
        return None
    if isinstance(v, bool) or not isinstance(v, (int, float, Decimal)):
        raise TypeError("campo numerico inesperado")
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError("numero nao finito")
    return str(n.normalize()) if n else "0"


def emitir(tipo, **dados):
    CONTAGEM[tipo] += 1
    print(json.dumps(
        {"tipo": tipo, **dados},
        sort_keys=True,
        allow_nan=False,
        ensure_ascii=True,
    ), file=SAIDA, flush=True)


def erro(chave, etapa, exc=None, **dados):
    quadro = None
    if exc is not None:
        pilha = traceback.extract_tb(exc.__traceback__)
        if pilha:
            q = pilha[-1]
            quadro = [q.filename, q.lineno]

    emitir(
        "erro",
        **chave,
        etapa=etapa,
        classe=type(exc).__name__ if exc else None,
        onde=quadro,
        **dados,
    )


def executar(chave, etapa, fn):
    """Savepoint de leitura; erros de um colab nao encerram a frota."""
    logs = []

    def observar_log(logger, registro):
        if registro.levelno >= logging.ERROR:
            logs.append([registro.pathname, registro.lineno])

    try:
        with transaction.atomic():
            with patch.object(logging.Logger, "handle", observar_log):
                resultado = fn()
    except Exception as exc:
        erro(chave, etapa, exc)
        resultado = None

    for arquivo, linha in logs:
        erro(
            chave, etapa,
            motivo="erro_interno_logado",
            local=[arquivo, linha],
        )
    return resultado


def dias(ini, fim):
    return [ini + i * UM for i in range((fim - ini).days + 1)]


def meia_noite(dia):
    return timezone.make_aware(dt.datetime.combine(dia, dt.time.min))


def pk(batida):
    return batida.pk if batida is not None else None


def ordenar(itens):
    return sorted(itens, key=lambda x: json.dumps(x, sort_keys=True))


def foto_turno(t):
    return {
        "dia": t.data_turno.isoformat(),
        "entrada": pk(t.entrada),
        "saida": pk(t.saida),
        "pks": [b.pk for b in t.batidas],
        "aberto": t.aberto,
        "cross_meianoite": t.cross_meianoite,
        "vao_min": (
            numero((t.saida.timestamp - t.entrada.timestamp)
                   .total_seconds() / 60)
            if t.entrada is not None and t.saida is not None
            else None
        ),
    }


def foto_c9(ts):
    # A base pode omitir situacao. x_1_diff.patch.
    return ordenar([
        {
            "dia": p["data_turno"].isoformat(),
            "entrada": pk(p["entrada"]),
            "saida": pk(p["saida"]),
            "vao_min": numero(p["vao_min"]),
            "teto_min": numero(p["teto_min"]),
            "situacao": p.get("situacao", "separado"),
        }
        for p in juiz.pares_separados_pelo_teto(ts)
    ])


def foto(ts):
    return {
        "turnos": ordenar([foto_turno(t) for t in ts]),
        "c9": foto_c9(ts),
    }


def historico_com_votos(colab):
    """
    Observa os votos locais do compositor real.
    app/ponto/turnos.py:1942-1990.
    Instrumentacao CPython em execucao: [nao verificado].
    """
    real = getattr(juiz, "_compor_fechos_adiados", None)

    if real is None:
        return juiz.turnos_do_colab(colab, None, None), None

    observados = []

    def observar(ts, adiados):
        pecas = [foto_turno(t) for t in ts]
        propostas = [
            {
                "dia": d.isoformat(),
                "entrada": pk(a.entrada),
                "saida": pk(o.saida),
                "minutos": numero(vao / 60),
            }
            for a, o, d, marcos, teto, vao in adiados
        ]
        votos = []

        def perfil(frame, evento, arg):
            if evento == "return" and frame.f_code is real.__code__:
                for chave, lados in frame.f_locals.get("votos", {}).items():
                    i, j, dia, bordas, teto, vao = chave
                    votos.append({
                        "dia": dia.isoformat(),
                        "aberto": pecas[i],
                        "orfa": pecas[j],
                        "teto_min": numero(teto / 60),
                        "vao_min": numero(vao / 60),
                        "bordas": [h.isoformat() for h in bordas],
                        "donos": sorted(lados),
                    })

        anterior = sys.getprofile()
        sys.setprofile(perfil)
        try:
            resposta = real(ts, adiados)
        finally:
            sys.setprofile(anterior)

        observados.append({
            "propostas": ordenar(propostas),
            "votos": ordenar(votos),
        })
        return resposta

    with patch.object(juiz, "_compor_fechos_adiados", observar):
        ts = juiz.turnos_do_colab(colab, None, None)

    return ts, observados


def conferir_historico(colab):
    # app/ponto/turnos.py:3104-3137,3295-3344
    marcas = dict(juiz.batidas_apuraveis(colab)
                  .values_list("pk", "timestamp"))

    ampla, votos = historico_com_votos(colab)
    segunda = juiz.turnos_do_colab(colab, None, None)

    esperado = Counter(marcas.keys())
    obtido = Counter(b.pk for t in ampla for b in t.batidas)

    faltantes = esperado - obtido
    excedentes = obtido - esperado

    problemas = [
        {
            "pk": k,
            "civil": timezone.localdate(marcas[k]).isoformat()
                     if k in marcas else None,
            "esperado": esperado[k],
            "obtido": obtido[k],
        }
        for k in sorted(faltantes.keys() | excedentes.keys())
    ]

    assinatura = sorted(
        (k, ts.isoformat()) for k, ts in marcas.items()
    )
    resumo = {
        "apuraveis": sum(esperado.values()),
        "ocorrencias": sum(obtido.values()),
        "faltantes": sum(faltantes.values()),
        "excedentes": sum(excedentes.values()),
        "pks_repetidas": sum(n > 1 for n in obtido.values()),
        "problemas": problemas,
        "idempotente": foto(ampla) == foto(segunda),
        "universo_sha256": hashlib.sha256(
            json.dumps(assinatura).encode()
        ).hexdigest(),
        "composicao": votos,
    }
    return marcas, ampla, resumo


def valores_mensais(linha):
    if linha is None:
        return None
    if isinstance(linha, dict):
        if set(linha) != set(CAMPOS):
            raise ValueError("campos do mensal divergentes")
        return {k: numero(linha[k]) for k in CAMPOS}
    return {k: numero(getattr(linha, k)) for k in CAMPOS}


def ler_motor(resultado):
    por_dia = defaultdict(list)

    # app/ponto/calculador/nucleo.py:367-405
    # app/ponto/motor_calculo_v2.py:289-313
    for p in periodos_do_resultado(resultado):
        dia = resultado.dia_da_jornada[id(p)]
        por_dia[dia].append({
            k: numero(getattr(p, k))
            for k in MINUTOS
        })

    cxr = set()
    l084 = set()

    # app/ponto/motor_calculo_v2.py:1798-1812,2239-2257
    for item in resultado.dias_cadastro_x_realidade:
        d = dt.date.fromisoformat(str(item["dia"])[:10])
        cxr.add(d)
        if (
            item.get("causa") == "l084_do_dia"
            or (
                "causa" not in item
                and "delta_entrada_min" in item
                and "delta_saida_min" in item
            )
        ):
            l084.add(d)

    return por_dia, cxr, l084


def apurar(colab, mes, ini, fim, oficial):
    resultados = []
    pisos = set()
    contexto_piso = []

    apurar_real = fechamento.apurar_por_fatia
    entrada_real = janela_he.entrada_efetiva
    saida_real = janela_he.saida_efetiva
    piso_real = janela_he.dentro_da_janela

    def observar(c, *args, **kwargs):
        resposta = apurar_real(c, *args, **kwargs)
        if c.pk != colab.pk:
            raise ValueError("apuracao fora do escopo")
        resultados.append(resposta.resultado)
        return resposta

    def observar_piso(minutos_antes, piso_min=10):
        resposta = piso_real(minutos_antes, piso_min)
        if resposta and minutos_antes > 0 and contexto_piso:
            d = contexto_piso[-1]
            if d is not None:
                pisos.add(d)
        return resposta

    def observar_entrada(
        entrada, hi, piso_min=10, teto_min=60,
        extra_min=0, dia=None,
    ):
        contexto_piso.append(dia)
        try:
            return entrada_real(
                entrada, hi, piso_min, teto_min, extra_min, dia
            )
        finally:
            contexto_piso.pop()

    def observar_saida(
        saida, marco_saida, piso_min=0, teto_min=60,
        extra_min=0, dia=None,
    ):
        contexto_piso.append(dia)
        try:
            return saida_real(
                saida, marco_saida, piso_min, teto_min, extra_min, dia
            )
        finally:
            contexto_piso.pop()

    kwargs = dict(
        empresa_id=colab.empresa_id,
        colaborador_ids=[colab.pk],
        somente_leitura=True,
        lavrar_dias_pagos=False,
        propagar_falha=True,
        agora=AGORA,
    )

    with (
        patch.object(fechamento, "apurar_por_fatia", observar),
        patch.object(janela_he, "dentro_da_janela", observar_piso),
        patch.object(janela_he, "entrada_efetiva", observar_entrada),
        patch.object(janela_he, "saida_efetiva", observar_saida),
    ):
        if oficial:
            linhas = fechamento.recalcular_fechamento_mes(
                mes, ANO, calcular_devido=True, **kwargs
            )
            if set(linhas) != {colab.pk}:
                raise ValueError("mensal ausente ou fora do universo")
            mensal = valores_mensais(linhas[colab.pk])
        else:
            mensal = None

        # Inclusive quem a folha exclui recebe leitura do motor.
        # app/ponto/services/espelho.py:1222-1255
        if not resultados:
            autoridade = autoridade_do_periodo(colab, ini, fim)
            resultados = [autoridade.resultado]

    por_dia = defaultdict(list)
    cxr = set()
    l084 = set()

    for resultado in resultados:
        md, c, l = ler_motor(resultado)
        for d, periodos in md.items():
            por_dia[d].extend(periodos)
        cxr.update(c)
        l084.update(l)

    return mensal, por_dia, cxr, l084, pisos


def proteger(colab, mes, guardada):
    # Leitura do que existe no gravado; ausencia permanece None.
    gravado = FechamentoMensal.objects.filter(
        colaborador_id=colab.pk, mes=mes, ano=ANO
    ).first()

    leitura = None
    if guardada:
        linhas = fechamento.recalcular_fechamento_mes(
            mes, ANO,
            empresa_id=colab.empresa_id,
            colaborador_ids=[colab.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            calcular_devido=False,
            propagar_falha=True,
            agora=AGORA,
        )
        leitura = valores_mensais(linhas.get(colab.pk))

    return {
        "gravado": valores_mensais(gravado),
        "leitura_guardada": leitura,
    }


def ler_grades(colab, ini, fim):
    # app/ponto/janelas.py:12
    lo, hi = limites_das_batidas_da_apuracao(ini, fim)
    batidas = list(juiz.batidas_apuraveis(colab, lo, hi))

    viva = grade_espelho_janela(
        colab, batidas, ini, fim, hoje=HOJE, agora=AGORA
    )
    lavrada = grade_da_celula(colab, ini, fim)

    # A grade viva usa a ordem ref_fim - i.
    # app/escala/utils.py:1007-1025,2202-2232
    gv = {
        fim - i * UM: {k: linha.get(k) for k in GRADE}
        for i, linha in enumerate(viva["dias"])
    }
    gl = {
        dt.date.fromisoformat(str(linha["data"])[:10]):
            {k: linha.get(k) for k in GRADE}
        for linha in lavrada["dias"]
    }

    abono, previsto, realizado = por_dia_da_grade(lavrada)

    mapas = [
        {str(k)[:10]: numero(v) for k, v in mapa.items()}
        for mapa in (abono, previsto, realizado)
    ]
    return gv, gl, mapas


def normalizar_grade(linha):
    if linha is None:
        return None
    return {
        k: numero(v) if k.startswith("minutos_") else v
        for k, v in linha.items()
    }


def d2(t):
    return (
        t.entrada is not None
        and t.saida is not None
        and timezone.localdate(t.saida.timestamp)
            >= timezone.localdate(t.entrada.timestamp) + 2 * UM
    )


def diario(colab, ini, fim, hist, ap, grades):
    marcas, ampla, propriedades = hist
    mensal, motor, cxr, l084, pisos = ap
    gv, gl, mapas = grades

    # app/escala/alimentacao.py:54,107,240
    cel = celulas_do_periodo([colab.pk], ini, fim)
    esc = escalas_do_periodo_por_colab(
        [colab.pk], ini, fim,
        mais=[c.escala_geradora_id for c in cel.values()],
    ).get(colab.pk, ())

    cadastro = cadastro_do_dia(colab, esc, cel)
    donos = InsumosDoDono(
        colab, ini, fim, HOJE,
        agora=AGORA, cadastro=cadastro, cxr=cxr,
    )

    turnos_dia = defaultdict(list)
    for t in ampla:
        turnos_dia[t.data_turno].append(t)

    c9_dia = defaultdict(list)
    for p in juiz.pares_separados_pelo_teto(ampla):
        c9_dia[p["data_turno"]].append(p)

    civis = defaultdict(list)
    for k, ts in marcas.items():
        civis[timezone.localdate(ts)].append(k)

    emp = colab.empresa
    saida = {}

    for d in dias(ini, fim):
        ts = turnos_dia[d]
        k = d.isoformat()
        estreita = juiz.turnos_do_colab(colab, d, d)

        eq = foto(estreita) == foto(ts)

        realizado = juiz.realizado_dos_turnos(ts, d, livre=True)

        vinculo = vinculo_do_dia(
            colab.pk, d, esc, celulas=cel
        )
        # app/escala/models.py:1357-1386
        extra = (
            vinculo.extra_declarada_do_dia(d, celulas=cel)
            if vinculo is not None else None
        )

        avisos = c9_dia[d]
        tem_d2_c9 = any(
            timezone.localdate(p["saida"].timestamp)
            >= timezone.localdate(p["entrada"].timestamp) + 2 * UM
            for p in avisos
        )

        tem_fato = bool(ts or civis[d] or avisos)

        recortes = {
            "janela_desligada": not emp.janela_he_ativa,
            "janela_sem_vigencia": (
                emp.janela_he_desde is None
                or d < emp.janela_he_desde
            ),
            "sem_vinculo": vinculo is None,
            "saida_desligada": not emp.janela_he_saida_ativa,
            "piso_configurado": bool(emp.janela_he_piso_min),
            "piso_aplicado": d in pisos,
            "extra_declarada": bool(extra and any(extra)),
            "l084": d in l084,
            "saida_d2": any(d2(t) for t in ts) or tem_d2_c9,
            "col879_16_10": (
                colab.pk == 879
                and d == dt.date(2026, 10, 16)
            ),
            "col879_contexto": (
                colab.pk == 879
                and dt.date(2026, 10, 16)
                <= d <= dt.date(2026, 10, 18)
            ),
        }

        saida[k] = {
            "dia_turno": k,
            "pks_civis": sorted(civis[d]),
            "tem_fato": tem_fato,
            "turnos": foto(ts)["turnos"],
            "minutos_pareador_livre": numero(realizado.minutos),
            "motor_periodos": ordenar(motor.get(d, [])),
            "grade_viva": normalizar_grade(gv.get(d)),
            "grade_lavrada": normalizar_grade(gl.get(d)),

[truncado em 20000 de 49695 caracteres]

## 19/12 06:46 · sessao dea77e30807a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: corrigir a HE quando o deficit migra para parcela creditada e tornar a reapuracao idempotente | onde: app/ponto/motor_calculo_v2.py:3074-3075

## BLOQUEIOS

### 1. A cura da HE falha quando o déficit migra entre parcelas

**MUDOU.** O contraexemplo original de x_4 está curado. Entretanto, a f12 pode produzir excesso de HE quando o déficit da jornada é atribuído à parcela creditada. `app/ponto/motor_calculo_v2.py:3074-3075`, `app/ponto/juiz_batida.py:1061-1085`.

Contraexemplo sintético, pela mesma testemunha de pareamento admitida no teste da f12. [nao verificado]

- Cadastro 07h–16h, pausa fixa 12h–13h, previsto líquido 480 minutos.
- Batidas 07h E, 16h S, 16h15 E, 16h25 E.
- Janela desligada, jornada aberta, primeiro par pago e segundo creditado.

A borda posicional reconhece 15 minutos de pausa e 10 minutos de crédito. O déficit de 45 minutos pousa na segunda parcela, conforme L-131. `app/ponto/turnos.py:621-686`, `app/ponto/juiz_batida.py:1061-1085`, `app/docs/LEIS.md:154`.

| Minutos | Main | F12 |
|---|---:|---:|
| Base do par pago | 540 | 540 |
| Déficit do par pago | 60 | 0 |
| Déficit no portador | 0 | 45 |
| HE50 paga | 0 | **60** |

Pela conta do dia, mesmo incluindo os dez minutos creditados, o excedente máximo seria `550 − (480 + 45) = 25`. A f12 paga **35 minutos acima desse máximo** porque `_limite_com_suprimido` recebe somente `[periodo]`. `app/ponto/motor_calculo_v2.py:2054-2092,2151-2167,3064-3078`.

Em feriado com dobra, geometria 12x36 e ciclo 6x1 que trabalha no feriado, a mesma composição produz:

- Main = 540 − 60 = 480 minutos de HE100.
- F12 = 540 minutos de HE100.
- Teto pela regra da dobra do dia = 550 − 45 = 505 minutos.

Novamente, **35 minutos pagos a maior**. A regra da dobra exige retirar o suprimido do dia inteiro. `app/ponto/motor_calculo_v2.py:781-817,2122-2125,4107-4108`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-11`.

O oráculo reproduz a HE do motor e a lavra soma seus campos. Assim, a divergência pode passar silenciosamente pelos dois leitores. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/services/dia_pago.py:202-211`.

Execução dos contraexemplos e incidência na produção [nao verificado].

### 2. A segunda chamada duplica contadores

A reapuração executa novamente `_jornada_do_dia` e incrementa `_dias_sem_previsto` quando o previsto é zero. Quando a autoridade responde `None`, também repete o incremento de `_dias_sem_juiz`. `app/ponto/motor_calculo_v2.py:1453-1468,2147-2149,3075`.

Exemplo de entrada admitida pelo contrato: jornada D, cadastro 19h–07h, parcela paga 00h–06h de D+1, entrada aberta às 08h, com previsto zero em D+1. O juiz pode atribuir os períodos a D, enquanto a HE consulta a data civil da entrada efetiva. A primeira valoração conta uma ocorrência e a recomposição conta outra. `app/ponto/motor_calculo_v2.py:995-1007,1420-1426,2822-2884,3075`.

É regressão diagnóstica da f12. Existe selo antigo exigindo contagem exata de dia sem previsto. `app/ponto/tests/test_e3_completa_o_marco_manda.py:144-154`.

Efeito monetário desse contador e incidência na frota [nao verificado].

## 0. O bloqueio original de x_4

**CURADO no caso original.** A f12 reapura a HE depois de escrever o novo trabalhado, a base e o noturno. `app/ponto/motor_calculo_v2.py:3068-3075`.

| Caso | Gabarito da f12 | Teste | [nao verificado]
|---|---|---|
| Excedente da parcela | 600 − 60 − 480 = 60 | `test_intervalo_he_parcela_f12.py:64` |
| Tolerância | 545 − 60 − 480 = 5 → 0 | `test_intervalo_he_parcela_f12.py:68` |
| Limite HE100 | 660 − 60 − 480 = 120 HE50 | `test_intervalo_he_parcela_f12.py:72` |
| Split HE50 antigo | 540 − 60 − 480 = 0 | `test_intervalo_he_parcela_f12.py:76` |
| Split HE100 antigo | HE100 passa de 60 a zero | `test_intervalo_he_parcela_f12.py:82` |

O anexo x_10 informa 57 testes verdes no controle, cinco falhas no RED e mutantes M1/M2/M3/M4 mortos por 5/3/2/2 falhas, respectivamente. Reprodução independente dos placares [nao verificado]. [nao verificado]

## 1. Equivalência da fórmula nos quatro motores

| Motor | Conferência contra o delta x_3 |
|---|---|
| 12x36 | Mesma fórmula, mesma duração líquida, entrada efetiva e dia resolvido. `app/ponto/motor_calculo_v2.py:2094-2168,3296-3312` |
| Plantão | Reutiliza o 12x36, preservando a ausência de tolerância específica dessa classe. `app/ponto/motor_calculo_v2.py:2157,3943-3948` |
| Comercial | Conserva sua fórmula por par e sua reapuração mensal por dia. `app/ponto/motor_calculo_v2.py:3669-3700,3733-3827` |
| Partido | Conserva o cálculo diário e a régua semanal, quando aplicável. `app/ponto/motor_calculo_v2.py:3551-3609` |

A chamada nova recebe `base, e, _d_a`, provenientes da parcela recomposta e do mesmo agrupamento mensal. É a mudança financeira pretendida pela f12. `app/ponto/motor_calculo_v2.py:3000-3002,3064-3075`.

## 2. Efeitos da segunda chamada

| Campo | Resultado |
|---|---|
| HE50, HE100 e HE100 feriado | Zerados antes da reapuração. `app/ponto/motor_calculo_v2.py:2096-2100` |
| Splits noturnos e flag HE100 | Zerados, inclusive quando o novo excedente desaparece. `app/ponto/motor_calculo_v2.py:2100-2102` |
| Dobra | Recalculada sobre a base atual. Persiste o bloqueio 1 quando o déficit migra. `app/ponto/motor_calculo_v2.py:2030-2052` |
| Base da HE | Atualizada antes da reapuração, pela porta existente. `app/ponto/motor_calculo_v2.py:3071-3075` |
| Alertas de feriado | Prefixo da data removido da lista do próprio período. Os escritores localizados desse prefixo são financeiros. Nenhuma colisão demonstrada. `app/ponto/motor_calculo_v2.py:2104-2139,3535-3547,3679-3686,3766-3785` |
| Contadores | Duplicação demonstrada no bloqueio 2. `app/ponto/motor_calculo_v2.py:2147-2149` |

## 3. Casos de fronteira

| Caso | Resultado da leitura |
|---|---|
| Feriado | Reapuração correta para parcela isolada. Contraexemplo de composição no bloqueio 1. `app/ponto/motor_calculo_v2.py:2122-2129` |
| Folga trabalhada | Períodos encaminhados a `periodos_ft`, fora da reapuração R1 examinada. `app/ponto/motor_calculo_v2.py:2942-2990` |
| L-084 | Conservação da referência. A segunda chamada fica inacessível nessa classe. `app/ponto/juiz_batida.py:900-914`, `app/ponto/motor_calculo_v2.py:3063` |
| Dois pares pagos | A composição exige correspondência integral das testemunhas e dos vãos reconhecidos. `app/ponto/juiz_batida.py:1001-1033` |
| Cauda de madrugada | O escritor recebe a base recortada ao marco, com a cauda no trabalhado e no noturno. `app/ponto/motor_calculo_v2.py:1981-2008,3070-3075` |
| Crédito novo e portador aberto | A segunda chamada exclui a parcela creditada. Os controles exigem HE zero nesse portador. `app/ponto/tests/test_intervalo_he_parcela_f12.py:97-127` |
| Plantão | Controle exige 1.440 trabalhados, 120 HE50 e 840 HE100. `app/ponto/tests/test_intervalo_he_parcela_f12.py:129-137` |

## 4. Tolerância e limite com duas parcelas

No 12x36, ambos continuam aplicados **por par**. Comercial e Partido aplicam a tolerância e o limite consolidado na apuração diária. `app/ponto/motor_calculo_v2.py:2151-2167,3574-3589,3813-3827`.

Exemplo histórico: dois pares de 245 minutos, previsto diário 480. O 12x36 entrega zero HE nos dois pares. Pela soma, seriam dez minutos de excesso, ainda tolerados. Com 246 minutos em cada par, seriam 12 minutos de HE diária, porém a main e a f12 entregam zero. Essa diferença já está registrada como `HE-12X36-DOIS-PARES`. `app/docs/BACKLOG.md:2439`, `app/ponto/motor_calculo_v2.py:2151-2167`.

Na composição aberta, a f12 pode aumentar a HE contra a main pela transferência do déficit, conforme bloqueio 1. `app/ponto/juiz_batida.py:1083`, `app/ponto/motor_calculo_v2.py:3075`.

## 5. HE ou noturno adicional sem decisão

**Existe aumento de HE contra a main**, inclusive com a janela desligada, pelo contraexemplo do bloqueio 1. A perda do déficit no limite do par pago explica os 60 minutos novos. `app/ponto/motor_calculo_v2.py:2151-2167,3075`.

A f12 também reapura o subconjunto noturno dessa HE. O adicional noturno integral já era recomposto na f11. `app/ponto/motor_calculo_v2.py:1147-1165,3073-3075`.

A liberação de minutos efetivamente excluídos pela janela L-097 em decorrência exclusiva da f12 está [nao verificado].

## 6. Qualidade dos testes [nao verificado]

Os cinco gabaritos RED derivam de contas independentes com previsto de 480 minutos, pausa de 60, tolerância de dez e divisão após 120 minutos. As asserções incluem os seis campos de HE e a flag HE100. `app/ponto/tests/test_intervalo_he_parcela_f12.py:31-86`.

A deficiência da bateria está nos insumos comuns: feriados vazios, janela desligada e nominal descontado do previsto igual a zero. O controle misto usa pausa integral, com déficit zero. Portanto, deixa escapar os dois bloqueios acima. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:63`, `app/ponto/tests/test_intervalo_he_parcela_f12.py:35,111-127`.

O delta x_3 acrescenta o arquivo de testes da f12. As mudanças de asserções antigas pertencem ao delta acumulado x_2, incluindo: [nao verificado]

- Espelho, 11 h; adicional noturno, 9,14 h; fatias, 17,14 h. As contas incorporam a pausa declarada. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`, `app/chamados/tests/test_o317_b1_lavra_unica.py:673`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-98`.
- Pausa de 59 minutos passa a indenizar um minuto, conforme complemento da L-031. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/docs/LEIS.md:80`.

## 7. Quatro invariantes

A íntegra de x_7 e x_8 está [nao verificado]. Conferência pelas invariantes registradas em `app/docs/PROMPTS.md:3700-3703`.

| Invariante | Veredito sobre a f12 |
|---|---|
| Juiz único | Cumpre. O novo método é escritor financeiro e consome a decisão existente. `app/ponto/motor_calculo_v2.py:3064-3075` |
| Sem default ou data civil substituindo o juiz | Repete a consulta histórica pela entrada efetiva e agrava os contadores. Bloqueio 2. `app/ponto/motor_calculo_v2.py:1420,2147-2149` |
| L-031, L-032 e tolerância da HE | Cura o exemplo original, mas falha no limite quando o déficit muda de destinatário. Bloqueio 1. `app/ponto/motor_calculo_v2.py:2151,3075` |
| DIFF e opus final | [nao verificado] |

**Banco e exportadas.** A f12 muda valores que chegam à lavra existente, cujo caminho de escrita executa `delete` e `bulk_create` de DiaPago. A guarda da competência 09 permanece, incluindo sua reconferência sob trava. Competências entregues fora dessa guarda podem passar pelo recálculo histórico da L-113. `app/ponto/services/dia_pago.py:394-395`, `app/ponto/services/fechamento.py:39-55,755-774,1106-1130`.

O delta x_3 limitado ao escritor examinado opera sobre `PeriodoCalculo`. Alteração de batidas, escrita direta nova em banco e alteração efetiva de exportadas em produção [nao verificado].

## FILA — 6 itens

1. Migração parcial dos leitores históricos do intervalo, incluindo o Partido. `app/ponto/motor_calculo_v2.py:3415-3450`, `app/ponto/calculador/regras.py:866-876`.
2. Consulta histórica do previsto pela data civil. `app/ponto/motor_calculo_v2.py:1420,1504`.
3. Unicidade incompleta das acusações L-084 de pontualidade. `app/ponto/motor_calculo_v2.py:1865-1873,2405`.
4. HE e tolerância por par no 12x36, dívida registrada da main. `app/docs/BACKLOG.md:2439`.
5. **Precedência base noturna × cauda diurna.** Continuam possíveis 360 minutos de base líquida noturna, 60 de cauda diurna e 420 de adicional noturno no exemplo de x_4. A fórmula do juiz permanece a mesma. `app/ponto/juiz_batida.py:262-272,337-356`.
6. **Flag `intervalo_indenizavel`.** B1 com flag verdadeira continua aceitando desconto de 60 e déficit zero. Uma ponta conserva a valoração histórica. A f12 não altera essas decisões. `app/ponto/juiz_batida.py:255-272,313-318`, `app/ponto/tests/test_intervalo_nucleo_f2.py:168-172`.

Os itens 5 e 6 seguem ao Ronald com medida, conforme escopo solicitado. Agravamento independente dessas duas perguntas pela f12 [nao verificado].

## 8. Predicados obrigatórios do DIFF de 10, 11 e 12

Comparar **main × f11 × f12**, por empresa, colaborador, competência, dia do juiz e par. O comando existente oferece `--periodos-do-fechamento`, `--pares-da-autoridade` e `--intervalos-f5`. Sua projeção atual exige complementação para mostrar a HE antes e depois por parcela. `app/ponto/management/commands/diff_calculador.py:50-61,539-570`.

| Predicado | Medida exigida |
|---|---|
| R1 determinada, parcela paga | HE antes/depois, base, déficit e todos os splits. `app/ponto/motor_calculo_v2.py:3064-3075` |
| R1 com crédito e déficit deslocado | HE paga contra o limite e o déficit do dia inteiro. `app/ponto/juiz_batida.py:1061-1097` |
| Previsto zero ou ausente | Diferença dos contadores por jornada recomposta. `app/ponto/motor_calculo_v2.py:1453-1468,2147-2149` |
| Feriado, folga, L-084, famílias reservadas | Conferência da conservação nos caminhos excluídos. `app/ponto/motor_calculo_v2.py:2942-2967,3034-3063` |
| Dia D × D+1, cauda e decisão de HE | HE paga adicional sem autorização, base efetiva e minutos fora da janela. `app/ponto/motor_calculo_v2.py:1835-1843,1978-1984` |
| R2 e flag | Distribuição do desconto entre base/noturno/cauda e valores por estado da pausa e flag. `app/ponto/juiz_batida.py:255-272,337-356` |
| Lavra e guardadas | Equivalência das rubricas, DSR, banco, recusa do oráculo e integridade do gravado exportado. `app/ponto/services/dia_pago.py:202-211,356-365`, `app/ponto/services/fechamento.py:1106-1130` |

**Veredito:** a cura original morde, mas a f12 introduz uma reapuração incompleta do limite financeiro e duplica contadores. Os dois bloqueios precisam de RED específico. `app/ponto/motor_calculo_v2.py:2147-2152,3074-3075`.

Identidade Git da cópia, íntegra de x_5–x_8, execução independente da bateria e resultados da sombra [nao verificado].

## 19/12 06:44 · sessao 95149fde5803 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: selar a concordância na apuração financeira e na tentativa de batida | onde: app/ponto/motor_calculo_v2.py:551

## 1. Bloqueios da n1m

| Achado de x_5 | Veredito na árvore atual |
|---|---|
| Herança financeira de seis horas | Fora do escopo desta fatia, conforme x_6 e x_8. O mecanismo permanece em `app/ponto/motor_calculo_v2.py:2665-2707`. |
| Perda do par entre segmentos | Resolvida para o R4 literal, mediante concordância dos proprietários. `app/ponto/turnos.py:1962-1989`. |
| HE nova sem decisão | Remetida à medida financeira das competências 10–12, conforme x_7. `app/ponto/motor_calculo_v2.py:3147-3162`. |
| Duplicação da saída em D+2 | Resolvida. Retirada a segunda carga, falta o certificado de A e a composição recusa o fecho. `app/ponto/turnos.py:2050-2058,1973-1981`. |
| Captura da saída errada pela segunda carga | Resolvida. Cada segmento executa um único pareamento, e a composição exige identidade integral das peças certificadas. `app/ponto/turnos.py:1947-1949,1965-1976,2067-2073`. |

A identidade Git da árvore e da MAIN está [nao verificado]. A cópia não contém metadados Git acessíveis. As comparações com a MAIN usam o código anterior apresentado em x_1.

## 2. Composição entre segmentos

**A composição conserva o multiconjunto de PKs recebido.** Para materializar, exige cumulativamente:

- Dia do fecho igual ao do aberto e dia da órfã imediatamente seguinte. `app/ponto/turnos.py:1962-1964`.
- Identidade das peças completas, incluindo PKs internas ordenadas, bordas, teto e vão. `app/ponto/turnos.py:1947-1949,1965-1972`.
- Multiplicidade unitária de todas as PKs participantes no agregado. `app/ponto/turnos.py:1951-1958,1968-1970`.
- Certificado emitido por cada segmento proprietário, identificado pela própria instância sobrevivente ao filtro. `app/ponto/turnos.py:1973-1981,2070-2072`.
- Substituição das duas peças pela concatenação das respectivas batidas, retirando a órfã original. `app/ponto/turnos.py:1178-1182,1983-1990`.

A exclusividade dos acordos decorre do consumo da entrada corrente quando nasce o pendente. Uma mesma entrada gravada não produz dois pendentes no julgamento do segmento proprietário. `app/ponto/turnos.py:1483-1493`.

Portanto, **a composição histórica cumpre as quatro condições de x_6**. Ela consome a decisão certificada pelo pareador após O68b e O95, sem recalcular a geometria. O escritor do fecho é compartilhado entre a materialização local e a histórica. `app/ponto/turnos.py:1537-1562,1178-1182,1988`.

A conservação é relativa ao agregado anterior à composição. Permanecem perdas e reivindicações múltiplas herdadas do filtro da MAIN, detalhadas na fila 7. `app/ponto/turnos.py:2070-2073`.

## 3. BLOQUEIA 1 — O dinheiro materializa fecho recusado pelos segmentos

O motor continua chamando `parear_turnos` sem `segmento`, tanto para obter períodos financeiros quanto para obter o mapa do dia do turno. Essa omissão passou a alterar a resposta justamente na virada de vínculo. `app/ponto/motor_calculo_v2.py:551-554,970-985` e `app/ponto/turnos.py:1601,1557-1562`.

### Contraexemplo

O próprio controle da árvore fornece a geometria:

- A termina em D, B começa em D+1.
- Ambos têm jornada 21:30–05:42.
- E em D+1 às 00:30, S em D+1 às 18:00.
- Vão de 1.050 minutos, teto de 732 minutos, sem ata interveniente.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:253-306,487-495`.

| Porta | Resultado deduzido |
|---|---|
| Histórico | E aberta em D e S órfã em D+1. Ambos os pendentes propõem fecho em D+1, recusado pela condição de igualdade do dia do aberto. `app/ponto/turnos.py:1962-1964`. |
| Motor da fatia B | Recebe as duas batidas e materializa o fecho em D+1, pois `segmento is None`. `app/ponto/services/fechamento.py:317-318,395-397`, `app/ponto/turnos.py:1557-1561`. |
| Apuração | O mapa financeiro recebe D+1 e o período fechado passa pelo recorte da fatia. `app/ponto/motor_calculo_v2.py:2599-2606,2663,2713-2744`. |

O adaptador converte o turno fechado em período trabalhado. Com janela de HE desligada, há duração positiva onde o histórico conserva a entrada aberta. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:1562-1567,3045-3096`.

O mesmo problema aparece no dissenso do controle com A de 21:30–05:42, E às 17:30 e S às 08:00 do dia seguinte. A fatia A pode materializar os 870 minutos embora B tenha recusado certificar o fecho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413`, `app/ponto/turnos.py:1378-1384,1557-1562`.

**MAIN:** o ramo anterior separava esses pares pelo teto. O período fechado unilateral constitui comportamento novo. `x_1`, lado removido de `app/ponto/turnos.py:1427-1466`.

**Produtor:** `apurar_por_fatia`, utilizado pelo espelho e pelo fechamento mensal. Seus períodos alimentam também a lavratura diária. `app/ponto/services/espelho.py:1222-1229`, `app/ponto/services/fechamento.py:1216-1223,1462-1475`.

**Classificação:** BLOQUEIA por descumprimento de x_6 numa porta financeira de produção. A ocorrência efetiva na frota e o valor gravado estão [nao verificado]. Este achado é independente da medida agregada das competências 10–12.

## 4. BLOQUEIA 2 — A tentativa sem PK recebe dia diferente da batida gravada

`dia_do_turno_da_batida` admite uma tentativa representada por `SimpleNamespace(pk=None, ...)` e a encaminha ao mesmo histórico. Entretanto, a composição rejeita qualquer pendente que contenha PK `None`. `app/ponto/turnos.py:3182-3206,1968-1970`.

### Contraexemplo

R4 literal, com dois vínculos consecutivos de 21:30–05:42, entrada gravada em D às 17:30 e tentativa de saída em D+1 às 06:30.

- Antes da gravação, a saída sem PK permanece órfã em D+1.
- Depois da gravação da mesma saída, os certificados concordam e o fecho passa a D.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393`, `app/ponto/turnos.py:1968-1989,3217-3225`.

A diferença é observável antes da persistência. A porta retroativa consulta o vínculo pelo dia da tentativa e pode corrigir o tipo da batida usando seus marcos. Com B de 06:30–15:30, por exemplo, a S das 06:30 recebe interpretação de entrada pelo cadastro B. `app/api/views.py:591-607`, `app/ponto/turnos.py:2624-2647`.

**MAIN:** conservava a separação tanto na tentativa quanto na marca gravada. A diferença de dia entre as duas respostas nasce com a composição. `x_1`, lado removido de `app/ponto/turnos.py:1427-1466,1955-1964`.

**Classificação:** BLOQUEIA por regressão do contrato da tentativa, com consumidor na porta de registro. Reprodução ORM e ocorrência real [nao verificado].

## 5. Limite do segmento e invariância

O fim do histórico é `max(dias_civis.values())` de cada versão das batidas, inclusive quando a carga utiliza `ate` ou compara um evento. `app/ponto/turnos.py:3268-3298`.

O limite novo não corta por si só uma peça existente. `_data_do_turno` atribui à peça seu dia civil ou a véspera, enquanto o histórico começa um dia antes da primeira marca e termina no dia civil da última. `app/ponto/turnos.py:293-332,3295-3298`.

Assim:

- Se `ate` excluir a S das 06:30, o turno permanece aberto. Se incluí-la, pode fechar. Essa diferença decorre da batida admitida pelo corte. `app/ponto/turnos.py:3270-3275,1557-1562`.
- Com o mesmo histórico, células, vínculos e instante de corte, `[d,d]`, competência e mês civil recebem o mesmo turno de D. A composição antecede o recorte de apresentação. `app/ponto/turnos.py:3336-3344`.
- Células fornecidas diferentes podem modificar os insumos, pois substituem a alimentação gravada na respectiva janela. Invariância entre essas alimentações [nao verificado]. `app/ponto/turnos.py:3310-3315`.

Os controles da virada conferem multiplicidades, horários e dias esvaziados. A cobertura do C9 separado tem a ressalva registrada na fila 8. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`.

## 6. Chamadores sem segmento

| Chamador | Resultado |
|---|---|
| `turnos_de_batidas`, usado por `_turnos_do_juiz` | Pode materializar qualquer pendente autorizado localmente. Incide no BLOQUEIA 1. `app/ponto/turnos.py:1583-1601`. |
| `turnos_via_autoridade` | Mesma ausência de limite, com parâmetros próprios do motor. Incide no BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:501-554`. |
| Turno vivo | Continua usando template e papel da ata, sem mapa diário para habilitar o aviso novo. `app/ponto/turnos.py:2400-2424`. |
| `utils_turno_orfao`, `fila_por_causa`, `regua_defesa`, `semana_do_posto`, `meio_periodo`, `diagnostico_escala`, `lastro` | Chamadas sem DNA diário. A geometria nova do aviso fica inalcançável. `app/ponto/utils_turno_orfao.py:31`, `app/chamados/services/fila_por_causa.py:197`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/lastro.py:317`. |
| Reconciliação de fantasmas e piso de intervalo | Passam marcos do template, sem mapa diário. Conservam a geometria anterior. `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/ponto/services/piso_intervalo.py:48`. |

## 7. Dinheiro, espelho, diária, mensal e TXT

Para o fecho **dentro de um segmento**, a fixture de E17:30–S06:30, cadastro 21:30–05:42, janela ativa e nenhuma decisão, cobra:

| Parcela | Minutos |
|---|---:|
| Vão bruto | 780 |
| Antecipação | 240 |
| Prorrogação | 48 |
| Base da HE | 492 |
| Intrajornada indenizada | 60 |
| HE comum | 0 |
| Pendência de decisão | 288 |
| HE100 de feriado, quando a dobra é devida pelo ciclo | 432 |

`app/ponto/tests/test_teto_vira_aviso.py:766-792`.

Caminho conferido:

- **Motor:** períodos derivados da geometria, recorte pela janela de entrada e saída e cálculo das rubricas. `app/ponto/adaptador_motor.py:35-86`, `app/ponto/motor_calculo_v2.py:1950-1972,3053-3162`.
- **Espelho:** realizado pelo turno histórico e resultado financeiro pela apuração por fatias. Aqui a divergência do BLOQUEIA 1 fica visível. `app/ponto/services/espelho.py:632-635,696-697,1222-1229`.
- **Diária:** soma as rubricas dos períodos e utiliza o mapa financeiro fornecido pelo motor. `app/ponto/services/dia_pago.py:197-210,394-395`, `app/ponto/services/fechamento.py:1462-1475`.
- **Mensal:** grava os campos calculados de `FechamentoMensal`. `app/ponto/services/fechamento.py:1417-1435`.
- **TXT:** a pendência do espelho é lavrada e, quando ativa a trava, retém o colaborador apto cuja pendência supera o limite sem decisão vigente. Uma recusa registrada libera essa condição. Matrículas já presentes na entrega vigente são preservadas. `app/ponto/services/he_pendente_lavrado.py:98-119`, `app/folha/export.py:1109-1147`, `app/folha/porta_export.py:205-229`.

**Exportada pode ter o gravado tocado.** A L-113 permite o recálculo com trilha e encaminhamento da diferença ao DP. A guarda específica da competência 09 permanece. `app/ponto/services/fechamento.py:39-54,754-765,1107-1131,1417-1435,1560`, `app/docs/CORTES.md:725,731-733`.

Movimento efetivo do gravado, diferença em rubricas e conteúdo entregue ao DP [nao verificado]. A medida financeira das competências 10–12 fica fora da contagem deste laudo.

## 8. Os 19 pares fornecidos

| Grupo | Pares | Elegibilidade pela geometria raspada |
|---|---:|---|
| Col129 e col155 | 14 | Elegíveis ao aviso, entradas fora do envelope anterior. |
| Col174 | 1 | Elegível ao aviso. |
| Col450 e col451 | 3 | Elegíveis ao aviso, vésperas sem marcos. |
| Col879 | 1 | A guarda da cauda conserva a separação se o predecessor estiver fechado durante o laço. |

`x_9_medida_19_pares.txt:5-107` (anexo), `app/ponto/turnos.py:1458-1478`.

Os 18 primeiros são candidatos geométricos. A concordância efetiva dos segmentos, os papéis completos das atas e a unicidade das PKs nesses registros estão [nao verificado].

No col879, a fixture pelas portas exige preservar os 480 minutos trabalhados no dia 16, zero no dia 17 e HE zero nos dois dias. O aval x_8 encaminha o caso real ao DP. `app/ponto/tests/test_teto_vira_aviso.py:647-714`. Pagamento efetivo em produção [nao verificado].

## 9. Fila consolidada

| FILA | Contraexemplo e comparação com a MAIN |
|---|---|
| 1. Limpeza do carimbo | Reparear as mesmas instâncias com cadastro corrigido remove o aviso do resultado anteriormente retido. A obra introduz essa mutação. Produtor que retenha simultaneamente os dois resultados [nao verificado]. `app/ponto/turnos.py:177-181,1313-1314`. |
| 2. Lavra incompleta | Havendo falha de um colaborador, seus itens são descartados, o snapshot parcial é gravado e depois o command termina com erro. Herdado da MAIN. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`. |
| 3. Teto civil apresentado no dia da véspera | Véspera 23:00–01:30, civil 04:00–06:00, E00:00/S08:00. O aberto pertence à véspera e C9 apresenta os 360 minutos de teto civil. Herdado da MAIN. `app/ponto/turnos.py:208-221,310-322,1453-1491`. |
| 4. Precisão | E17:30:00/S05:42:01 produz excesso, apresentado como 732/732 minutos. Arredondamento herdado. As fixtures representam minutos, enquanto o anexo também apresenta diferenças de um minuto em alguns pares. `app/ponto/turnos.py:221,1455-1458`, `app/ponto/tests/test_teto_vira_aviso.py:20-38`, `x_9_medida_19_pares.txt:36-41,63-72`. |
| 5. Contadores por escopo | Duas empresas com um item cada produzem snapshot de dois itens e lista filtrada de um item. Comportamento herdado, correspondente aos diferentes universos. `app/ponto/services/teto_na_lista.py:55-92`, `app/escala/services/cadastro_realidade.py:1078,1138`. |
| 6. Envelope do plantão | Véspera 08:00–08:00 e entrada seguinte às 09:00. O juiz utiliza envelope de 14 h e o MotorPlantao de 26 h. A diferença de parâmetros é herdada e agora alcança a guarda do aviso. Incidência [nao verificado]. `app/ponto/turnos.py:85-89,1470-1478`, `app/ponto/motor_calculo_v2.py:827,3810`. |
| 7. Conservação anterior à composição | R3 perde S1; R6 perde S2; o controle de três vínculos conserva E duas vezes. O filtro da MAIN já permitia esses resultados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:377-384,452-467,540-556`, `app/ponto/turnos.py:459-477,2070`. |
| 8. Alcance do selo C9 | Um aberto em D e órfã em D+1 produzem C9 na consulta ampla. O recorte `[D,D]` perde a órfã exigida pelo leitor. A comparação do teste usa o mesmo recorte dos dois lados. Herdado da MAIN. `app/ponto/turnos.py:208-211,3340`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`. |

### D4, dissenso sem peça sobrevivente

A livre 21:30–05:42, B com pausa 06:00–07:00, E17:30/S06:30 e D+1 sem marcos. A separa E/S. B absorve S como interna no aberto atribuído a D. O filtro descarta tanto a órfã de A quanto o aberto de B que contém S. O lado anterior de x_1 já contém esse mecanismo. A perda fica fora do escopo por D4, incorporada à fila 7. `app/ponto/turnos.py:1232-1247,1385-1408,1160-1175,2070`.

## 10. Retirada e classes de reprovação

- **Segunda passada:** retirada. Há uma chamada ao pareador por segmento. `app/ponto/turnos.py:2045-2073`.
- **Segundo juiz:** a composição histórica está conforme x_6. A divergência operacional permanece nas chamadas financeiras sem segmento, BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:551-554,985`.
- **Segundo escritor:** a materialização utiliza um único escritor; C9 grava exclusivamente o snapshot pelo escritor histórico. `app/ponto/turnos.py:1178-1182,1559,1988`, `app/ponto/services/teto_na_lista.py:101-108`.
- **Relógio fora da borda:** a composição não consulta relógio. O carregador respeita `ate` quando fornecido. `app/ponto/turnos.py:1942-1990,3268-3275`.
- **Derivação paralela do dia:** `_materializar_fecho_com_aviso` recebe o dia certificado; a data civil da saída determina apenas `cross_meianoite`. O registro atual corresponde ao sítio. `app/ponto/turnos.py:1178-1182`, `app/ponto/tests/test_contract_no_batida_date.py:367`.
- **Retirada de símbolos:** o escritor antigo do carimbo foi substituído, e as quatro funções da composição constam da catraca. `app/ponto/turnos.py:177-181,1942-1990`, `app/core/tests/test_medida_turno_do_par.py:158-178`.

Sobrou a afirmação de equivalência entre a receita financeira e a de `turnos_do_colab`, atualmente falsa na virada, parte do BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1583-1601`.

**Asserções anteriores à obra mudaram**, deliberadamente, nos casos COL129, lista C9 mista e col879 com véspera aberta. O novo gabarito deriva da mudança autorizada para o fecho com aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`, `app/ponto/tests/test_col129_teto_vira_lista.py:73-86`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

O placar fornecido registra 80 testes verdes no controle e falhas no RED e nos mutantes da n1p. `x_10_placares.txt:2-23` (anexo). A execução na árvore atual, a certificação integral da suíte e a medida financeira na sombra estão [nao verificado]. [nao verificado]

**Decisão:** retornar os dois bloqueios à construção localizada, selando o dissenso pela porta financeira e a igualdade do julgamento antes e depois da gravação da tentativa. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/turnos.py:1968-1970,3182-3206`.

Conferência realizada somente por leitura. Nenhum arquivo criado, editado ou apagado.

## 19/12 06:44 · sessao 745d37c92075 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suite | onde: app/chamados/reconciliador.py:1105

**Cura entregue nos três arquivos autorizados.** Sintaxe Python validada e asserções existentes preservadas por comparação de AST. Execução Django [nao verificado].

## 1. Decisões implementadas

- D1 — Revalidação pós-lavra integral, incluindo protestos e CVC. `app/chamados/reconciliador.py:1083-1115,1197-1208`.
- D2 — `_ctx_c2` transporta o par `(julgada_antes, agora)` obtido antes da tentativa. A releitura usa a ata atual, distingue primeiro julgamento de ausência de tentativa e conserva a precedência do contexto temporal do cartório. `app/chamados/reconciliador.py:894-902,1099-1111,1188-1206`.
- D4 — O MORDE recebeu duas batidas aprovadas em 21/10. A asserção original permanece, acrescida da testemunha de destino vivo. `app/chamados/tests/test_emissao_reemite_c2.py:63-85`.

O predicado continua sendo `parcial_so_lista`. Juízes novos = 0. `app/chamados/reconciliador.py:1093-1111`.

## 2. REDs e controles

| Teste | Resultado exigido | [nao verificado]
|---|---|
| `test_RED_foto_cobravel_lavra_concorde_veta_c2` | Lavra real concorde, CVC ausente, zero nascimento. `app/chamados/tests/test_emissao_reemite_c2.py:87` |
| `test_RED_c2_lavra_primeiro_julgamento_da_parcial_e_emite` | Destino vivo. `app/ponto/tests/test_cobparc7_instante_do_ato.py:191` |
| `test_RED_c2_lavra_parcial_com_fato_novo_e_emite` | Destino vivo. `app/ponto/tests/test_cobparc7_instante_do_ato.py:194` |
| `test_RED_c2_falha_apos_lavrar_parcial_com_fato_novo_e_emite` | Destino vivo após exceção na tentativa. `app/ponto/tests/test_cobparc7_instante_do_ato.py:197` |
| `test_controle_c2_lavra_parcial_sem_fato_novo_e_recusa` | Recusa pós-lavra. `app/ponto/tests/test_cobparc7_instante_do_ato.py:200` |
| `test_controle_c2_parcial_sem_periodo_recusa` | Recusa barata. `app/ponto/tests/test_cobparc7_instante_do_ato.py:203` |

Todos os resultados de execução [nao verificado].

### Motivo esperado do RED na base

A fixture da parcial exige lavra real, carimbo gravado, E13:00 apagada e protesto cobrável. Controla a emissão interna do cartório e verifica diretamente o destino produzido pelo C2. `app/ponto/tests/test_cobparc7_instante_do_ato.py:149-189`.

Na base, o carimbo recém-gravado passa a ser lido como julgamento anterior. O predicado manda a parcial para a lista, fazendo falhar `self.assertIs(retorno, cobrar)` nos três REDs positivos. `app/ponto/services/cartorio.py:90-108,450-455,1263-1266` e `app/ponto/tests/test_cobparc7_instante_do_ato.py:178`. RED efetivo [nao verificado].

## 3. Conta de consultas

| Teto | Delta SELECT | Delta SAVEPOINT/RELEASE | Conta estática |
|---|---:|---:|---:|
| Costura estável — 224 | 0 | 0 | 224 + 0 = 224 |
| Recusa barata — 32 | 0 | 0 | 32 + 0 = 32 |

O transporte temporal aproveita a leitura existente de `CelulaDia`. O ramo de recusa barata antecede `_ctx_c2`. `app/chamados/reconciliador.py:884-902,1149,1176-1208`.

Tetos declarados em `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`. Totais efetivos [nao verificado].

## 4. Mutantes sobre a entrega

Os quatro mutantes abaixo passaram pela validação sintática em memória. A morte de cada mutante em execução permanece [nao verificado].

**M1 — Dispensar exclusivamente o protesto pós-lavra.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1084,5 +1084,5 @@
             _prot_c2 = _Cel_c2.objects.filter(colaborador_id=colab.pk, data=data_ctx).values_list(
                 'protestos', flat=True).first()
-            if not (set(_prot_c2 or []) & set(_PQC_c2)):
+            if instante_lavra is None and not (set(_prot_c2 or []) & set(_PQC_c2)):
                 return True
         # LISTA-SEM-PUSH VALE AQUI (COBPARC v4; corte JUIZ-PERIODO-DA-PARCIAL (i)). Com a ausencia parcial deixando de calar [nao verificado]
```

Deve morrer em `test_RED_foto_cobravel_lavra_concorde_veta_c2`, na testemunha `abrir.assert_not_called()`. A porta comum também protege o nascimento contra célula absolvida. `app/chamados/tests/test_emissao_reemite_c2.py:116` e `app/chamados/models.py:1204-1216`.

**M2 — Ler o carimbo recém-gravado como anterior.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1104,5 +1104,6 @@
                 if _cel_psl:
                     if instante_lavra is not None and agora_do_ato is None:
-                        julgada_antes, agora_do_ato = instante_lavra
+                        _, agora_do_ato = instante_lavra
+                        julgada_antes = _cel_psl['julgada_em']
                     else:
                         julgada_antes = _ja_c2(colab.pk, _d_hz, _cel_psl['julgada_em'])
```

Deve morrer nos três REDs positivos da parcial, pela cobrança calada. `app/ponto/tests/test_cobparc7_instante_do_ato.py:178,191-198`.

**M3 — Suprimir a revalidação pós-lavra.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1195,5 +1195,5 @@
         # A lavra pode emitir ou reconciliar chamados no proprio ato, mesmo sob C.
         # Revalida apos a tentativa, inclusive se a nomeacao do marco falhou.
-        if instante_lavra is not None:
+        if False:
             # No ramo pretravado da costura, o reate pode capturar um erro SQL
             # aqui. Desfaz o savepoint antes de devolver o erro a transacao da
```

Deve morrer no RED da foto concorde, no controle sem fato novo e nos REDs existentes de alteração do veto durante a lavra. `app/chamados/tests/test_emissao_reemite_c2.py:87,730,733` e `app/ponto/tests/test_cobparc7_instante_do_ato.py:200`.

**M4 — Suprimir a recusa pela ausência.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1069,6 +1069,4 @@
         # que vence o dia o explica (a composicao unica `_coberto_por_ausencia`); era `ausencia_cobre(...) is not None`, e a
         # parcial COM periodo calava a re-emissao do RESTO que a grade deixou cobrado.
-        if dia and _aus_c2(colab, dia):
-            return True
         # O c2 SO COBRA O QUE A EMISSAO COBRA (23/10, VARREDURA 1b-iii-b). Ele e um SEGUNDO emissor do chamado do
         # dia e julgava so pelos vetos de `celula_veta_cobranca` -- predicado mais fraco que o do cartorio. Medido
```

Deve morrer no controle sem período, pela tentativa indevida de lavra. `app/ponto/tests/test_cobparc7_instante_do_ato.py:160,203`.

## 5. Entrega e verificação

- Origem e escritor único — `app/chamados/reconciliador.py:960,1209`.
- Consumidores — batida em `app/ponto/signals.py:254`, emissão em `app/chamados/services/disputa_emissao.py:498` e encerramento de filho em `app/chamados/signals.py:402`.
- `git diff --check` e compilação sintática em memória concluídos. Diff restrito aos três arquivos autorizados.
- REDs na base, GREEN, mutantes executados, tetos medidos e suíte integral [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador.

_4868 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
