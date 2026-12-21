# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 01:30** · publicado em **21/12/2026 01:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 01:30 · sessao 875370b2686d · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: encerrar sem pouso pelo teto da dz16 | onde: app/chamados/services/acoes_disputa.py:35

## 1. Desfecho factual — aprovado

O delta dz15 → dz16 preserva integralmente o bloco que decide autoria, contagem, reaproveitamento, folga e prova de batida. `validacao.py:1326-1360`.

As provas permanecem:

- Autoria, espelho e contagem após intervenção de outro administrador. `test_validar_diz_o_desfecho.py:625-629`.
- Preservação do registro nos 16 cenários de K6 e espera_163. `test_validar_diz_o_desfecho.py:647-721`.
- Reaproveitamento, folga e retratação. `test_validar_diz_o_desfecho.py:775-874`.

Nenhum enfraquecimento dessas asserções identificado no delta fornecido.

## 2. Aviso das irmãs

| Superfície | Parecer | Evidência |
|---|---|---|
| Inline | Recibo factual | `views_cobrar.py:230-253` |
| Lote | Recibo factual | `validacao.py:1436-1467` |
| Copiloto | Repassa o recibo | `_copiloto.html:256-261` |
| Chat | Repassa o recibo | `views_ia.py:206-208` |
| Detalhe | Frase antiga | `views.py:534` |
| Fio | Frase antiga | `services/fio.py:891` |

**BLOQUEIA 1 — contrato do recibo incompleto nos consumidores expressamente exigidos pelo item 2.**

Detalhe e fio chamam `aviso_das_irmas` sem `releitura=True`. Recebem a formulação no presente, acompanhada da causa e da ação sugerida. `acoes_disputa.py:35-36`, `validacao.py:1027-1033`.

Contraexemplo concreto: uma irmã recusada por competência aprovada produz nesses consumidores a frase `seguem sem gravar:`, seguida do diagnóstico do catálogo. O próprio teste exige essa forma antiga para detalhe e fio, reservando a identificação temporal da tentativa aos agregadores. `test_validar_diz_o_desfecho.py:966-977`, `catalogo/recusa.py:54-58`.

Classifico pelo descumprimento textual do recibo exigido no item 2. A atualidade da causa entre tentativas concorrentes permanece matéria do B1 remetido ao ESMERIL.

## 3. Limpeza — aprovado

A busca na cópia encontrou zero referências restantes a `motivos_no_ato` e aos dois mutantes retirados. O acumulador conserva apenas o erro nominal. `validacao.py:1268-1284`.

Os dublês c45 e resolver_f1a perderam as adaptações específicas da fotografia. A c48 reutiliza o segundo. `test_saida_noturna_c45_sem_banco.py:88-89`, `test_resolver_f1a.py:48-52`, `test_saida_noturna_c48_sem_banco.py:12-20`.

Nenhum leitor remanescente da chave removida foi encontrado.

## 4. RED e mutantes

| Prova | Parecer |
|---|---|
| RED | A frase da dz15 falha no novo requisito textual da linha 696. |
| M1 | A remoção do PK compromete as asserções das linhas 695-696. |
| M2 | A remoção da pendência relida compromete a linha 696. |

As mutações correspondem aos requisitos do recibo. `e4c_f5_voltaD_mutantes.py:48-61`, `test_validar_diz_o_desfecho.py:695-705`.

O placar registra 16 falhas do teste dos vetos em cada execução RED, M1 e M2. Os tracebacks individuais que confirmariam as linhas efetivamente atingidas estão [nao verificado]. `x_5_placar.txt:2-4`. [nao verificado]

A volta fornecida registra 21.020 testes verdes e Ruff zero. `x_6_volta.txt:1`. [nao verificado]

## 5. Classes de regressão

| Classe | Parecer sobre o delta |
|---|---|
| Segundo juiz | Ausente. Mantém os juízes existentes. `validacao.py:1318-1323` |
| Consulta extra | Retirada a consulta da fotografia. `validacao.py:889-896` |
| Campo com dois significados | Ausente na redução. `validacao.py:1261-1284` |
| Relógio fora da borda | Nenhuma leitura de relógio acrescentada pelo delta. `validacao.py:995-1034` |
| Selo sem mordida | M1 e M2 apresentam falhas no placar. `x_5_placar.txt:3-4` |
| Competência exportada | Veto K6 preservado antes da materialização. `materializacao.py:2150-2154` |

Custo global de consultas, dados de produção e hash Git independente [nao verificado].

**Saldo do laço:** B1 residual e pendências anteriores seguem ao ESMERIL, conforme `x_8_laco_dz15.md`, seção 4.

Somente leitura. Houve uma solicitação de janela de 157 linhas, com saída truncada, acima do limite solicitado. Nenhum arquivo alterado.

## 21/12 01:27 · sessao fa1ff7d4e6d1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/services/fechamento.py:419

## Entrega — cl1

- A seleção da fatia passou a consumir o dia julgado por PK, calculado uma vez para a carga pela autoridade existente. (`app/ponto/services/fechamento.py:268-291`, `app/ponto/turnos.py:1885-1965,3105-3114`)
- A projeção civil continua delimitando o envelope físico e alimentando a geometria da virada. (`app/ponto/services/fechamento.py:259-265,408-434`)
- Os caminhos em memória preservam os objetos originais entregues ao motor, inclusive quando a geometria é fornecida separadamente. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:346-369`)
- Juízes novos: **0**. (`app/ponto/services/fechamento.py:227-230,288-291`)

## RED deduzido da BASE

`test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera`

Na BASE, as PKs 201 e 202 têm dia civil D+1, pertencente a B. O filtro as excluiria da fatia A, apesar de serem marcas da jornada de D. A asserção das PKs falharia. (`app/ponto/services/fechamento.py:253,394-396` da BASE, `app/ponto/tests/test_composicao_de_fatias_e_total.py:312-367`)

O teste exige também exatamente um período de 468 minutos atribuído a D, com a identidade correspondente no mapa diário. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

Execução do RED e confirmação do resultado financeiro [nao verificado].

## Catracas medidas

| Medida | BASE | Curada |
|---|---:|---:|
| Dívida J total | 30 | **29** |
| J fora do motor | 16 | 15 |
| J no motor | 14 | 14 |
| B1 de `apurar_por_fatia` | 2 | **1** |
| Catraca secundária | 47 | 47 |

Medição pelo instrumento AST existente. Registro P renumerado para ordinal 1 e contagem B1 atualizada. (`app/ponto/tests/test_contract_no_batida_date.py:338,409`, `app/core/medida_turno_do_par.py:197-229,425-438`, `app/core/tests/test_medida_turno_do_par.py:131,236,294`)

A célula turno/marcos permanece vermelha, com 29 sítios J. (`app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:599-605`)

## Mutantes

Os três diffs passaram pelo `git apply --check --recount` sobre a cópia curada. Sua morte comportamental permanece [nao verificado].

### M1 — restaurar a seleção civil

A asserção das PKs da fatia A deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -418,8 +418,7 @@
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

### M2 — usar dia julgado no recorte físico

As PKs 101 e 102, fisicamente no pad D−1 e julgadas em D−2, devem desaparecer indevidamente da carga A. A asserção das PKs deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:339-367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -417,7 +417,7 @@
             # Na sobreposição, a fatia recebe as jornadas do vínculo e o contexto
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
-                             if fatia_ini_busca <= dia <= fatia_fim_busca
+                             if fatia_ini_busca <= dias_julgados[chaves[id(b)]] <= fatia_fim_busca
                              and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
                                   or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
             ata_do_ato = nullcontext()
```

### M3 — apropriar o par também na fatia vizinha

Amplia a janela de apropriação do motor ao pad esquerdo. A fatia B passa a poder contabilizar novamente o par de D. A asserção do período único deve falhar. (`app/ponto/motor_calculo_v2.py:2713-2716`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -437,7 +437,7 @@
                 _leitura_do_corte_da_virada(motor, turnos_na_virada) if turnos_na_virada else nullcontext(),
             ):
                 r_fatia = motor.calcular_mes(
-                    batidas_fatia, fatia_ini, fatia_fim,
+                    batidas_fatia, fatia_ini_busca, fatia_fim,
                     tipo_escala=tipo_escala,
                     escala_colaborador=esc,
                     colaborador_id=colab.id,
```

## Prova da construção

`python3 -m py_compile` concluído com sucesso nos quatro arquivos autorizados. Os quatro bytecodes temporários foram removidos. `git diff --check` passou. [nao verificado]

Controles de fuso, pad e virada preservados no código dos testes. Seus resultados permanecem [nao verificado]. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:298,376,386`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-437`)

A equivalência com o julgamento histórico além da carga recebida e o impacto financeiro na frota permanecem [nao verificado].

LEI-AKITA: origem=app/ponto/services/fechamento.py:419, testemunha=app/ponto/turnos.py:3105-3114, RED=test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera, quem-mais-le=app/ponto/services/fechamento.py:449-463,1017-1020,1478-1492,1541-1549,2233 e app/ponto/services/espelho.py:1224-1227, juizes novos=0, padrao=juiz unico

Suite, certificação RED-CERTO e commit ficam com a sessão. [nao verificado]

## 21/12 01:25 · sessao d0793f7e3e77 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED-CERTO, suite e mutantes; opus verificar diff | onde: app/folha/management/commands/carregar_competencias_pagas.py:66

## Entrega m11

Construção sobre a BASE indicada. Foram alterados ou criados 53 arquivos, todos da lista autorizada.

- `python3 -m py_compile` passou nos 51 arquivos Python, com cache temporário removido. [nao verificado]
- Os cinco patches mutantes passaram individualmente em `git apply --check --recount`.
- Suite, REDs executados e morte dos mutantes [nao verificado]. A certificação cabe ao Code e ao opus. [nao verificado]
- A migration 0014 da m9 entra integralmente. A última migration da BASE é a 0013, sua dependência declarada em `app/folha/migrations/0014_competenciapagaforadosistema.py:51`. Migration e makemigrations não executados.

[Relatório r.md](/tmp/tmp.9lyuRMcYNW/r.md)

## D5 — carga por Empresa

Cada Empresa tem seu atomic, aquisição da trava, releitura do plano, marcação pela porta e commit. [nao verificado]

O manifesto prévio abrange as triplas autorizadas. Após confirmação ou falha, as triplas efetivamente marcadas são apuradas pelo `carga_id` persistido. O rerun preserva as marcas e identificadores anteriores. A reversão consulta, sob a trava de cada Empresa, a interseção do identificador da carga, das triplas do manifesto original e das marcas ativas.

Evidência em `app/folha/management/commands/carregar_competencias_pagas.py:23-53,89-119,121-159`.

## Recomposição

A coluna de origem refere-se à m9, `f309e69d1`.

| Arquivo:linha | O que ficou | Origem m9 |
|---|---|---|
| app/chamados/services/cobranca_folha.py:47 | K10 e contador por fonte | 20-70 |
| app/chamados/services/tarefa_do_dia.py:619 | Eleição no acervo carregado | 619 |
| app/chamados/tests/test_atalho_he_na_central.py:136 | Dublê K10 e teto de consultas | 136,286-305 |
| app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157 | Selo K10 | 157 |
| app/chamados/tests/test_e3_c8b_sem_banco.py:479 | Dublê e RED da leitura única | 479-571 |
| app/chamados/tests/test_e3_degrau_dono_e_porta.py:507 | Dublê da identidade | 507 |
| app/chamados/tests/test_e3_r3_c5_sem_banco.py:159 | Dublê da identidade | 159 |
| app/chamados/tests/test_e3_r3_c6_sem_banco.py:295 | Dublê da identidade | 295 |
| app/chamados/tests/test_e3_volta7_sem_banco.py:36 | Empresa e situação | 36-37 |
| app/chamados/tests/test_e4_backfill_porta_c3.py:199 | Dublê K10 | 199-200 |
| app/chamados/tests/test_e4c_f5_duble_conforme.py:20 | Quatro asserts do RED TXT | 20-21 |
| app/chamados/tests/test_o261e_f5_alcance.py:540 | Dublê do universo de competências | 540-542 |
| app/colaboradores/management/commands/corrigir_escala_retroativa.py:62 | Motivo de lavra normalizado | 62-64 |
| app/core/censo_escritas.py:43 | Censo de escrita pelo admin | 43-692 |
| app/core/portas.py:78 | Família e porta K1 | 78,512 |
| app/core/tests/testes_sem_relogio.txt:340 | Contrato agora com relógio congelado | 341 |
| app/escala/services/cadastro_realidade.py:536 | C11, identidade relida e janelas por pagamento | 122-124,495-612,626-658,1120 |
| app/folha/admin.py:12 | Gestão pela porta | 1-56 |
| app/folha/export.py:699 | K6 com acervo completo; K9 compõe K10 e holerite | 699-733 |
| app/folha/haiku_export.py:69 | Acervo completo | 69 |
| app/folha/management/commands/carregar_competencias_pagas.py:66 | Carga e reversão recompostas por Empresa | 1-128, D5 |
| app/folha/management/commands/regerar_txt_dominio.py:75 | Leitura única | 75-76 |
| app/folha/migrations/0014_competenciapagaforadosistema.py:1 | Migration integral | 1-97 |
| app/folha/models.py:77 | Modelo K1 e acervo completo opcional | 77-105,234-264 |
| app/folha/services/competencia_paga.py:37 | K10, contrato reduzido e K1 | 1-144 |
| app/folha/services/vigia_txt.py:215 | Acervo completo | 215,300 |
| app/folha/tests/test_chokepoint_folha_gate.py:77 | Selos do escritor único e admin | 77,90-162 |
| app/folha/tests/test_competencia_ja_paga.py:70 | K6/K10, K1, commits reais e migration | 70-424,496-579, D5 |
| app/folha/tests/test_competencia_paga_lote2.py:81 | L1, L3, L5 e L6 de esquema | 33-92,146-188,222-259 |
| app/folha/tests/test_consumidores_competencia_paga.py:92 | T1/T2/T3/T5/T6/T7/T8/T6h, B4 e F1 | 84-183,224-276,495-585,946-997, B4/F1 |
| app/folha/tests/test_os6_fio_unico_sem_banco.py:21 | Dublê empresa/situação | 21 |
| app/folha/views.py:158 | Empresa relida após trava existente | 158 |
| app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101 | K10, fonte, col<ID>, encerramento da BASE | 6-7,30-47,105-143,176-190, D7 |
| app/ponto/management/commands/aplicar_col900.py:144 | Motivo normalizado na reversão | 144,150 |
| app/ponto/management/commands/gerar_celulas.py:157 | Enumeração de marcas ativas e fonte | 157,160,172-173,213-215 |
| app/ponto/management/commands/marcar_abandono_provisorio.py:100 | K10 sob travas existentes | 24-25,95,100 |
| app/ponto/management/commands/materializar_turnos.py:40 | F1, K10 e marcos existentes | Novo D2, BASE 37-48 |
| app/ponto/portas/celula.py:140 | Motivo e trilha de reversão | 140-144,175,714,924,1363,1425-1426 |
| app/ponto/portas/he.py:385 | K10 na guarda original | 320-324,394,410-411 |
| app/ponto/portas/regen_exportada.py:95 | Motivo normalizado | 95,102 |
| app/ponto/services/gestao_he.py:478 | Corrente paga sai do resumo | 465,476-477,519 |
| app/ponto/services/he_pendente_lavrado.py:344 | Anterior aberta por K10 | 335-353 |
| app/ponto/services/ponta_pequena.py:58 | K10 por tripla com memo | 21,35,42-44,58-64 |
| app/ponto/tests/test_abandono_nucleo.py:131 | Testemunha K10 sob guarda original | 130-149 |
| app/ponto/tests/test_cadastro_futuro_c5.py:71 | Dependência normalizador | 71 |
| app/ponto/tests/test_contract_competencia_lavrada.py:113 | Selos funcionais s1/s2 | 21-363 |
| app/ponto/tests/test_os6_ordem_trava_he_memoria.py:95 | Dublê K10 e ordem da BASE | 94-99 |
| app/ponto/tests/test_ponta_pequena_na_borda.py:104 | Motivo e retorno paga | 107,110 |
| app/ponto/tests/test_ponta_pequena_prazo_evento.py:306 | K10 e selo LOCK TABLE | 309,321,350-384 |
| app/ponto/tests/test_reverter_exportada_sem_banco.py:31 | Normalizador real no dublê | 31-42,166-167,511,544 |
| app/ponto/tests/test_tela_gestao_he_filtros.py:396 | Texto de pagamento | 392,397 |
| app/relatorios/tests/test_index_enxuto.py:116 | Contrato todas_pagas | 114,117-118 |
| app/templates/relatorios/index.html:127 | Texto pago com condição da main | 112,129-130 |

A assinatura de `_carga_do_cadastro` com `agora` da main está preservada em `app/escala/services/cadastro_realidade.py:186-203,581`.

## D3 — exclusões da m9

| Trecho retirado | Sítio da BASE preservado |
|---|---|
| Regeneração com E adicional e deslocamento da guarda | app/ponto/portas/celula.py:254-285 |
| Edição com E antes/depois de C | app/ponto/portas/celula.py:716-735 |
| Reversão com E/C adicional | app/ponto/portas/celula.py:1350-1363 |
| HE com aquisição ampliada e exigência de E anterior | app/ponto/portas/he.py:151-167,369-397 |
| Atomic extra da recusa no outbox | app/chamados/reconciliador.py:1703-1718 |
| Antecipação de E no fechamento em lote | app/ponto/services/fechamento.py:774-791,1109-1138 |
| Reata com E/C e releitura adicional | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-119 |
| Pauta com E/C e complemento incremental | app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:99-144 |
| Publicador com E/C adicional | app/holerite/management/commands/processar_lote_holerite.py:124-136 |
| Segundo callback E2 | app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-335 |
| Alteração do mutante regen_trava_sem_cobranca | app/chamados/tests/e4b_c7_mutantes.py:155 |

O sentinela E2 exige um callback e teto de quatro consultas.

Ficaram excluídos T4, T9/T9a-c, T10, T6b-g, T8a/b/d, L2 e L4/L4b, por dependerem das fronteiras retiradas (`m9 app/folha/tests/test_consumidores_competencia_paga.py:185-222,278-493,696-945,1000-1236`; `m9 app/folha/tests/test_competencia_paga_lote2.py:93-140,189-221`).

T8c incremental e reconhecimento pelo nome foram substituídos pelos selos D7 em `app/folha/tests/test_consumidores_competencia_paga.py:325-400`. T6h permanece em `:471-522`.

## Prova textual das travas

Na busca das adições de produção por `select_for_update|travar_entrega|Empresa.objects.*for_update|LOCK TABLE`, incluindo os arquivos novos, as chamadas acrescentadas são:

```text
app/folha/services/competencia_paga.py:109:    travar_entrega(empresa_id)
app/folha/services/competencia_paga.py:131:    travar_entrega(empresa_id)
app/folha/management/commands/carregar_competencias_pagas.py:102:                    travar_entrega(empresa_id)
app/folha/management/commands/carregar_competencias_pagas.py:153:                travar_entrega(empresa_id)
```

Os demais resultados são o import dividido de `app/ponto/management/commands/marcar_abandono_provisorio.py:24` e docstrings de `app/ponto/portas/he.py:323` e `app/ponto/services/ponta_pequena.py:25`.

A aquisição utiliza o `select_for_update` existente em `app/folha/export.py:608-609`. Depois da aquisição, K1 executa leitura da tripla, escrita, trilha e commit em `app/folha/services/competencia_paga.py:110-144` e `app/folha/management/commands/carregar_competencias_pagas.py:103-118,154-157`.

As travas presentes nas fixtures de `app/folha/tests/test_consumidores_competencia_paga.py:86,240,273` pertencem ao preparo de TestCase. A prova de fronteiras reais está em TransactionTestCase, `app/folha/tests/test_competencia_ja_paga.py:435-570`.

A entrada de cron permanece reservada à sessão em `app/config/crons.py:825`.

## RED-CERTO deduzido da BASE

Os motivos abaixo são deduções. A execução permanece [nao verificado].

### K1, K6, K10 e esquema

Arquivo `app/folha/tests/test_competencia_ja_paga.py`.

| Teste:linha | RED deduzido e mutação | [nao verificado]
|---|---|
| K6 TXT entre leituras:70 | A eleição relia o acervo. Retirar acervo_completo. |
| K10 individual/lote:74,78 | Retirar acervo_completo na eleição K10. |
| Vigência empate/revogação:85 | Mutar desempate ou consultar novamente no modo completo. |
| Admin:111 | Escrita direta, motivo dispensado ou exclusão histórica. |
| TXT revogado e marca desfeita:155 | Retirar a marca ativa da resposta K10. |
| Lote e custo:179 | Retirar composição K6 ou consultar por tripla. |
| Tripla:214 | Fixar corte em vez da janela da empresa. |
| Holerite:221 | Trocar K9 por K6 ou usar holerite de qualquer pessoa. |
| Duplicata:234 | Retirar retorno idempotente da ativa ou apagar no desfazer. |
| Ator/motivo:252 | Retirar validação de cada ato. |
| Trava e fotografia:269 | M2, retirada da trava de desfazer ou da trilha estrita. |
| Falha de trilha:301 | Retirar atomicidade ou estrito. |
| Carga e reversão:314 | Dispensar manifesto prévio, repetir ativa ou alterar interseção. |
| Manifesto de outro banco:400 | Retirar existência do carga_id ou considerar marcas inativas. |
| Commit parcial da carga:476 | M1. E1 perde seu commit quando a segunda trilha de E2 falha. | [nao verificado]
| Commit parcial da reversão:511 | M1. E1 perde sua confirmação quando E2 falha. | [nao verificado]
| Trava somente da Empresa da marca:541 | M2. A trilha é chamada sem a aquisição esperada. |
| Recusa setembro:558 | Retirar o limite histórico. |
| Migration sem índice:575 | Retirar conferência da restrição parcial. |
| Migration sem coluna:597 | Retirar conferência das colunas. |
| Ida/volta da migration:619 | Excluir fisicamente o histórico na reversão. |

K1 estava ausente na BASE, conforme `BASE app/folha/models.py:75`. Os testes sobre a marca também encontrariam essa ausência.

### Consumidores

Arquivo `app/folha/tests/test_consumidores_competencia_paga.py`.

| Teste:linha | RED deduzido e mutação | [nao verificado]
|---|---|
| T1:92 | Voltar a K6 na cobrança, perder memo ou fonte. |
| T2 anterior:113 | M3. Anterior marcada volta ao universo elegível. |
| T2 central:123 | Voltar a K6 na corrente ou M3 na anterior. |
| T3:143 | Retirar K10 da leitura ou da porta de recusa. |
| T7:166 | Voltar a K6 na recusa automática. Decisão humana é controle. |
| T8:207 | Voltar a K6 no consumidor do outbox. |
| T5:246 | Voltar a K6 no alcance adicional do abandono. |
| T6:278 | Voltar a K6 ou reconhecer somente uma marca de cabeça. |
| T6 corrente paga:325 | Retirar K10 da seleção de abertas ou inclusão da corrente paga na lista. |
| B4 nomes:339 | M4. A legada passa a imputar data ao candidato com nome reutilizado. |
| B4 cabeça:379 | Controle da BASE. Restaurar incremental faz nascer filha adicional. |
| T6h transferência:471 | Retirar conferência da empresa depois da carga de colaboradores. |
| T6h multiempresa:489 | Retirar conferência da empresa da célula por janela. |
| T6h inativação:507 | Retirar conferência da situação depois da segunda carga. |
| F1:527 | M5. Marca externa sem TXT/holerite permite backfill. |

### Demais selos

- L1, regeneração, edição e reversão, em `app/folha/tests/test_competencia_paga_lote2.py:81,84,87`. Retirar a marca da enumeração ou K9 voltando a K6 elimina a proteção.
- L3 em `app/folha/tests/test_competencia_paga_lote2.py:115`. Retirar releitura da Empresa mantém o corte anterior.
- L5 em `app/folha/tests/test_competencia_paga_lote2.py:137`. Controle. Trocar indevidamente K6 por K10 no fechamento barra recálculo autorizado.
- L6 de esquema em `app/folha/tests/test_competencia_paga_lote2.py:150`. Retirar a conferência das FKs na migration.
- Gate em `app/folha/tests/test_chokepoint_folha_gate.py:91,101,109,120,144`. Retirar K1 do gate, retirar censo do admin, permitir gerente reverso ou incluir escrita direta na porta do admin.
- Leitura única do TXT em `app/chamados/tests/test_e3_c8b_sem_banco.py:559`. Retirar acervo_completo permite que a segunda leitura desclassifique a foto já carregada.
- Selos de lavra em `app/ponto/tests/test_contract_competencia_lavrada.py:192,195,198,201,216,228,263`. Retirar normalização permite motivo composto apenas por espaços.
- Selos de trilha em `app/ponto/tests/test_contract_competencia_lavrada.py:282,296,337`. Retirar strip ou o motivo da trilha de reversão. O teste de guarda fechada em `:313` é controle contra abertura indevida.

## Mutantes aplicáveis

### M1 — atomic global de volta

RED esperado em `app/folha/tests/test_competencia_ja_paga.py:476,511`.

```diff
diff --git a/app/folha/management/commands/carregar_competencias_pagas.py b/app/folha/management/commands/carregar_competencias_pagas.py
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -63,6 +63,7 @@
         parser.add_argument('--ator-id', type=int, help='ID do responsável pela aplicação ou reversão.')
         parser.add_argument('--reverter', metavar='JSON', help='Arquivo da carga em logs/ para planejar a reversão.')
 
+    @transaction.atomic
     def handle(self, *args, desde, apply, ator_id, reverter, **options):
         if bool(desde) == bool(reverter):
             raise CommandError('Informe --desde AAAA-MM ou --reverter JSON.')
```

### M2 — marcar sem travar a Empresa

RED esperado em `app/folha/tests/test_competencia_ja_paga.py:269,541`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -106,7 +106,6 @@
     motivo = _motivo_obrigatorio(motivo)
     if getattr(ator, 'pk', None) is None:
         raise ValueError('Informe o responsável pela marcação.')
-    travar_entrega(empresa_id)
     chave = {'empresa_id': empresa_id, 'mes': mes, 'ano': ano}
     registro = CompetenciaPagaForaDoSistema.objects.filter(**chave, ativo=True).first()
     if registro is not None:
```

### M3 — consumidor volta a K6

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:113`.

```diff
diff --git a/app/ponto/services/he_pendente_lavrado.py b/app/ponto/services/he_pendente_lavrado.py
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -336,12 +336,12 @@
     (`folha/services/competencia_paga.py::competencia_ja_paga`) disser que ainda nao foi paga.
     A competencia sai do JUIZ de janela (`ponto/janelas.py`).
     """
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
     from ponto import janelas
     _ini, _fim = janelas.janela_atual(hoje, empresa)
     out = [(_fim.month, _fim.year)]
     _ini_a, _fim_a = janelas.janela_anterior(hoje, empresa)
-    if not competencia_ja_paga(empresa.pk, _fim_a.month, _fim_a.year):
+    if not competencia_entregue(empresa.pk, _fim_a.month, _fim_a.year):
         out.append((_fim_a.month, _fim_a.year))
     return out
 
```

### M4 — imputa legada pelo nome atual

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:339`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -123,6 +123,16 @@
             total_colabs += len(por)
             ancora = '%s:%04d-%02d' % (emp.pk, ano, mes)
             cab = _cabeca(mes, ano, emp, len(dias), len(por), fonte)
+            legada = Pauta.objects.nao_canceladas().filter(
+                Q(texto__startswith=MARCA) | Q(texto__startswith=MARCA_PAGA_FORA),
+                ancora_tipo='competencia', ancora_id=ancora, pai__isnull=True,
+            ).first()
+            if legada:
+                for cid, ds in por.items():
+                    if Colaborador.objects.filter(nome=nomes[cid]).count() == 1:
+                        por[cid] = [d for d in ds if not legada.respostas.nao_canceladas().filter(
+                            texto__contains='%s: %s/%s' % (nomes[cid], d[8:10], d[5:7])).exists()]
+                por = {cid: ds for cid, ds in por.items() if ds}
             itens = ['col%s - %s: %s' % (cid, nomes[cid], ', '.join('%s/%s' % (d[8:10], d[5:7]) for d in sorted(ds)))
                      for cid, ds in sorted(por.items(), key=lambda kv: (-len(kv[1]), str(nomes.get(kv[0], ''))))]
             filhas = partir_em_pautas(itens)
```

### M5 — F1 sem guarda K10

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:527`.

```diff
diff --git a/app/ponto/management/commands/materializar_turnos.py b/app/ponto/management/commands/materializar_turnos.py
--- a/app/ponto/management/commands/materializar_turnos.py
+++ b/app/ponto/management/commands/materializar_turnos.py
@@ -22,7 +22,6 @@
     def handle(self, *args, **options):
         from colaboradores.models import Empresa
         from colaboradores.queries import colaboradores_em_uso
-        from folha.services.competencia_paga import competencia_ja_paga
         from ponto.nucleo import recompute_turnos
         from ponto.services.dia_pago import competencias_do_intervalo
         from ponto.services.fechamento import marcos_da_competencia
@@ -37,11 +36,6 @@
             for mes, ano in dict.fromkeys(competencias):
                 marcos = marcos_da_competencia(empresa.pk, mes, ano)
                 motivos = [marco for marco in ("exportada", "paga") if marcos[marco]]
-                fonte = competencia_ja_paga(empresa.pk, mes, ano, fonte=True)
-                if fonte == "exportacao" and not marcos["exportada"]:
-                    motivos.append("exportada")
-                if fonte == "paga_fora_do_sistema":
-                    motivos.append("paga fora do sistema")
                 if motivos:
                     bloqueadas.append(
                         f"empresa {empresa.pk} ({empresa.razao_social}), {mes:02d}/{ano} — {' e '.join(motivos)}"
```

**Construção e compilação concluídas.** Certificação funcional, RED-CERTO e verificação final [nao verifica

[truncado em 20000 de 20048 caracteres]

## 21/12 01:24 · sessao 9abdd20be432 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: decisao (a) | proximo: i9 restrita, REDs nas fronteiras e unificacao com a janela | onde: app/chamados/services/fio.py:320-380

**DECIDIDO PELA LEI CLAUDE.md, 7b PRINCIPIO: CONTINUAR | contestavel.** A i8 resolveu a duplicação principal, mas permanece uma entrega obrigatória incompleta e duas dúvidas sobre coerência. `app/chamados/services/fio.py:342-381`, `CLAUDE.md:162-167`.

### 1. B1 e B2 bloqueiam?

| Achado | Comparação com a main pelo diff fornecido | Decisão |
|---|---|---|
| B1 — eleição anterior ao nascimento da pergunta | A main carregava primeiro as perguntas. Admitia a incoerência inversa. A i8 introduziu outra ordem, capaz de apresentar uma pergunta nova sem disputa eleita. `app/api/views.py:996-1018`, `app/chamados/services/fio.py:320-380` | Bloqueia por dúvida de regressão. |
| B2 — coluna antiga e ato novo | A consulta anterior já separava a leitura ORM do prefetch. A mistura entre `resposta_colab`, `respondida_em` e `resposta_display` era possível na main. `app/chamados/services/pergunta_no_app.py:51-61`, `app/chamados/models.py:4477-4482`, `app/api/views.py:1146-1148` | Bloqueia por dúvida quanto à coerência do novo rótulo. |

A reprodução das duas corridas está **[nao verificado]**. Os produtores existem, respectivamente na reabertura administrativa e na correção pelo colaborador. `app/chamados/services/acoes_disputa.py:271-285`, `app/chamados/models.py:2788-2815`.

O PRINCIPIO exige reprodução por porta de produção ou dado real para caracterizar bug provado. Também estabelece regressão, mistura silenciosa de dados e dúvida como fundamentos autônomos de bloqueio. `CLAUDE.md:162-167`.

O caráter transitório da inconsistência reduz sua gravidade. A porta de correção revalida a disponibilidade sob trava. `app/chamados/models.py:2788-2815`. Dano financeiro, exportada atingida e ocorrência das corridas em produção **[nao verificado]**.

### 2. B3 — separar os dois casos

- **Janela: bloqueia por T2.** A mesma pergunta pode ser julgada pelo C6 na seleção dos chamados antigos encerrados e novamente na consulta unificada. Existe inclusive teste da primeira passagem pelo juiz. `app/chamados/services/janela_colab.py:84-103`, `app/chamados/tests/test_c1_janela_colab.py:139-149`, `app/chamados/services/pergunta_no_app.py:64-67`.
- **O318: domínio legítimo distinto.** Julga a canônica do fato e a possibilidade de declarar o marco mediante as guardas existentes. A releitura das perguntas existe, mas esse caminho não executa outro C6. Portanto, cabe FILA nomeada para compartilhamento dos insumos. `app/chamados/services/declaracao_texto.py:259-287,497-507,612-620`, `app/chamados/services/fio.py:1592-1603`.

O texto integral de D1 e T2 está **[nao verificado]**. A decisão sobre T2 utiliza seu requisito expresso no enunciado e a confirmação pelo código.

### 3. Decisão e custo

| Opção | Julgamento |
|---|---|
| **(a) CONTINUAR** | Menor intervenção admissível. Reproduzir B1/B2 pelas portas existentes e compartilhar as instâncias com a janela, conservando seus critérios. `CLAUDE.md:24-25,162-167` |
| **(b) REDUZIR ESCOPO e pousar i8** | Menor custo imediato, porém deixaria T2 incompleto e as dúvidas de coerência abertas. `CLAUDE.md:164-167` |
| **(c) REDESENHAR** | Maior custo estrutural. Ampliaria novamente a carga que a i8 acabou de unificar. `app/chamados/services/fio.py:320-381`, `CLAUDE.md:175-179` |

Inverter a ordem das consultas desloca a fronteira da corrida. Uma consulta única precisaria abranger disputas, perguntas e atos. Sua viabilidade sem complexidade adicional está **[nao verificado]**. `app/chamados/services/fio.py:292-360`.

`REPEATABLE READ` seria uma alteração do mecanismo de concorrência da rota, sujeita ao rito proporcional. O GET também carimba notas como lidas, circunstância relevante para o desenho transacional. `CLAUDE.md:171-179`, `app/api/views.py:1019-1021`.

**Impacto e teto.** O BACKLOG registra 380 colaboradores e 3.687 chamados para o problema original do rótulo. `app/docs/BACKLOG.md:2738`. O alcance específico de B1–B3 e o custo executado das opções estão **[nao verificado]**. O corte exige medir o impacto e respeitar o teto contratado. `app/docs/CORTES.md:752,922`. Teto disponível para i9 **[nao verificado]**. A abertura do construtor depende dessa conferência.

### 4. Brief i9 em seis linhas

1. **DECISOES:** preservar a união da i8, o C6 e os universos existentes, com O318 em FILA. `fio.py:342-381`, `app/chamados/services/declaracao_texto.py:612-620`.
2. **RED B1:** executar reabertura administrativa entre eleição e carga, exigindo coerência entre pergunta, disputa e espera. `app/chamados/services/acoes_disputa.py:271-285`.
3. **RED B2:** executar resposta e correção entre consulta principal e prefetch, comparando main e i8 pelos campos serializados. `app/chamados/services/fio.py:292-303`, `app/api/views.py:1146-1157`.
4. **RED B3:** GET de chamado antigo encerrado com pergunta viva, exigindo uma carga e um julgamento frio por PK. `app/chamados/tests/test_c1_janela_colab.py:139-149`.
5. Compartilhar as instâncias desde a seleção das candidatas da janela, com o mesmo horizonte do C6 e aproveitamento do memo existente. `app/chamados/services/janela_colab.py:74-103`, `app/chamados/juizes.py:936-978`.
6. **ARQUIVOS:** `app/api/views.py:996-1018`, `app/chamados/services/fio.py:292-381`, `app/chamados/services/janela_colab.py:50-105`, `app/chamados/services/pergunta_no_app.py:45-83`, `app/api/tests/test_rotulo_da_espera_no_app.py:265-394`.

Procedimento somente leitura. A busca inicial foi ampla e houve releitura pontual de `app/api/views.py:1019-1025`. Suite, mutantes e hash **[nao verificado]**.

## 21/12 01:19 · sessao e41ef28f10f6 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir as fronteiras da fotografia compartilhada | onde: app/chamados/services/fio.py:320-380

# Laudo da i8 — BO-ROTULO-FILA-DO-VERIF-RF2

A i8 elimina a duplicação das duas cargas principais da i6. Ainda existem leituras independentes capazes de produzir uma resposta incoerente no mesmo GET. `app/api/views.py:996-1018`, `app/chamados/services/fio.py:320-380`.

O anexo x_5 registra 21.155 testes verdes e Ruff zero. A cópia disponível não contém metadados Git. Certificação independente do hash e comparação direta com a main [nao verificado]. A comparação abaixo utiliza x_7 e o código disponível. `x_5_volta.txt:1`. [nao verificado]

## 1. Paridade do rótulo com o detalhe web

Com dados estáveis, para o titular comum, os dois caminhos utilizam o mesmo predicado de espera. `app/api/views.py:1122`, `app/chamados/views.py:223-236`.

| Situação | Resultado |
|---|---|
| Disputa própria eleita | Mesma espera. `app/chamados/services/fio.py:268-284` |
| Disputa própria não eleita | A pergunta viva pode aparecer no payload sem determinar o rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:179-188` |
| Disputa externa eleita | Perguntas externas excluídas do corpo. `app/chamados/services/fio.py:273-283` |
| Disputa fechada | Excluída do universo da espera do colaborador. `app/chamados/services/fio.py:339-342` |
| Destino distinto | Prevalece o destino. Na ausência dele, o container. `app/chamados/services/fio.py:98-118` |
| Chamado silenciado | Ausente do GET e com rótulo de estado no detalhe. `app/chamados/services/janela_colab.py:66-69`, `app/chamados/views.py:223-236` |
| GLPI correspondente ao registro local | Mesmo predicado de espera. `app/chamados/views.py:279-291` |

**Exceção autorizada:** o titular que também é gestor recebe «Falta a sua resposta» no GET e «Com o DP» no detalhe de um chamado aberto com pergunta pendente. O teste exigido pelo brief preserva essa divergência. `app/chamados/views.py:38-41,223-226`, `app/api/tests/test_rotulo_da_espera_no_app.py:419-426`, `x_3_brief.md:25`.

### FILA 1 — Colisão de identificadores GLPI

Chamado interno #42 e chamado #7 com `ticket_id_glpi=42`. O detalhe GLPI redireciona para #42, enquanto o GET serializa #7. Defeito anterior à obra. `app/chamados/views.py:244-250`, `app/api/views.py:1116-1122`.

Ocorrência em produção [nao verificado].

## 2. Instâncias, correção e coerência

A substituição por PK saiu do GET. As perguntas presentes nos dois universos são as mesmas instâncias, julgadas antecipadamente pelo C6. A correção é calculada antes do rótulo. `app/chamados/services/fio.py:347-381`, `app/chamados/services/pergunta_no_app.py:64-83`, `app/api/views.py:1094-1122`.

### BLOQUEIA 1 — A disputa pode mudar entre a eleição e a carga das perguntas

**Contraexemplo com a porta administrativa existente.**

1. O GET encontra chamado aberto, visível, com uma única disputa fechada. Carrega as disputas e determina os IDs das abertas. `app/api/views.py:996-1008`, `app/chamados/services/fio.py:137-158,320-321`.
2. O administrador reabre essa disputa e cria uma conversa sem destino explícito. A porta grava ambos os atos dentro da transação. `app/chamados/services/acoes_disputa.py:271-285`, `app/chamados/models.py:2655-2669,3443-3452`.
3. A consulta unificada carrega a pergunta nova, pelo universo do app. Entretanto, a disputa continua ausente de `disputas_abertas_ids`, calculado anteriormente. `app/chamados/services/fio.py:342-360`.
4. A pergunta entra na lista, mas fica fora de `perguntas_do_fio`. Sem destino explícito, também não elege a disputa pelo caminho alternativo. `app/chamados/services/fio.py:176-190,365-380`, `app/api/views.py:1010-1018`.

Resultado deduzido para esse GET:

| Campo | Resultado |
|---|---|
| `perguntas_disputa` | Contém a pergunta pendente |
| `status_display` | Com o DP |
| `disputa_id` | `null` |
| `pode_solicitar_correcao` | `False` |

`app/api/views.py:1091-1122,1131-1157`.

O RED de nascimento intervém **depois** da carga completa das perguntas. A fronteira entre disputas e perguntas permanece descoberta. `app/api/tests/test_rotulo_da_espera_no_app.py:265-283,311-335`.

Classificação por regressão da coerência exigida pela volta, com produtor identificado. Reprodução executada e frequência em produção [nao verificado].

### BLOQUEIA 2 — Uma instância pode carregar a coluna antiga e o ato novo

A carga faz a consulta principal das perguntas e o prefetch de decisões em operações separadas. `app/chamados/services/fio.py:292-303`.

**Contraexemplo:** única conversa respondida com «Confirmo.», ainda viva e corrigível.

1. A consulta principal lê `resposta_colab='Confirmo.'` e `respondida_em` preenchido. `app/chamados/services/fio.py:296-298`.
2. Antes do prefetch, o titular solicita correção. A porta grava a reabertura na sequência, limpa a resposta e incrementa o contador da disputa. `app/api/views.py:2654-2670`, `app/chamados/models.py:2788-2815`, `app/chamados/services/disputa_emissao.py:1834-1839,1871-1892`.
3. O prefetch recebe a reabertura nova. `DecisaoPergunta.leitura` reduz a sequência e encontra resposta retirada. `app/chamados/models.py:5038-5055,5067-5077`.
4. A espera usa a leitura composta, enquanto o payload continua expondo as colunas antigas. `app/chamados/services/fio.py:248-260`, `app/chamados/models.py:5150-5163`, `app/api/views.py:1146-1148`.

| Campo | Resultado deduzido |
|---|---|
| `status_display` | Falta a sua resposta |
| `resposta_colab` | Confirmo. |
| `respondida_em` | Instante antigo |
| `resposta_display` | Vazio |
| `pode_solicitar_correcao` | `False` |

`app/chamados/models.py:2700-2706,4477-4482`, `app/api/views.py:1122,1146-1157`.

O POST de resposta entre essas operações também produz a variante inversa, com texto novo em `resposta_display` e colunas antigas vazias. `app/chamados/services/disputa_emissao.py:1700-1703,1735-1740`, `app/chamados/models.py:4477-4482`.

T1 intervém após o prefetch. T4 intervém antes do carregador inteiro. Nenhum dos dois sela essa fronteira. `app/api/tests/test_rotulo_da_espera_no_app.py:265-309,396-417`.

Classificação por mistura de fotografias na entrega obrigatória do rótulo. Execução da corrida [nao verificado].

## 3. Consumidores de `status_display`

O código do web utiliza o filtro `espera`, que delega ao mesmo `rotulo_para_pessoa`. As cores dependem de `status_local`. `app/chamados/templatetags/chamados_tags.py:72-79`, `app/templates/chamados/detalhe_local.html:45-54`, `app/templates/chamados/detalhe.html:38-47`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.

O GET continua fornecendo o código em `status` e o texto em `status_display`. `app/api/views.py:1120-1122`.

A busca na cópia não encontrou consumidor JS ou nativo desse campo. Compatibilidade das comparações, filtros e cores do aplicativo instalado [nao verificado].

## 4. Custo

A duplicação da consulta da tranca por pergunta morta, identificada na i6, foi eliminada no cenário de T3. As perguntas compartilham o lote de tranca e os resultados do C6. `app/chamados/services/pergunta_no_app.py:64-67`, `app/chamados/juizes.py:963-978,1308-1332`.

Permanecem os seguintes caminhos dependentes do tamanho do universo.

| Caminho | Número de consultas |
|---|---|
| Followups ordenados novamente no laço | Uma por chamado, além do prefetch inicial. `app/api/views.py:996,1103` |
| Autor de followup com FK fria | Uma por followup com autor. `app/api/views.py:1111` |
| Resposta `posto_dropdown` ou `escala_dropdown` | Uma por pergunta respondida desse tipo. `app/chamados/models.py:4483-4495` |
| Fallback do C6 para a classificação da falta | Pelo menos uma consulta de ausências por pergunta que alcance esse degrau. `app/chamados/juizes.py:1666-1673`, `app/escala/servico_jornada.py:347-351` |
| O318 | Uma execução de `_marcos_faltantes` por dia distinto e duas consultas adicionais quando há fatos com perguntas, incluindo decisões. `app/chamados/services/declaracao_texto.py:599-620` |

As contagens são derivadas do código. Medição integral em produção [nao verificado].

### FILA 2 — O lote novo paga tranca inclusive pelas previamente excluídas pelo SQL

Contraexemplo construível pelas portas existentes: disputa aberta com uma conversa pendente e cinco perguntas datadas, já validadas, de competências distintas. A emissão agrega perguntas de novos dias à mesma disputa. A validação pode conservar a disputa aberta enquanto houver pendências. `app/chamados/services/disputa_emissao.py:720-775`, `app/chamados/services/validacao.py:165-180`, `app/chamados/services/materializacao.py:2285-2306`.

Na main, as validadas ficavam fora da consulta do app. No C6, a validação também retorna antes da tranca. Na i8, o lote recebe todas elas e prepara a tranca antes de executar esse primeiro degrau. `app/chamados/models.py:4277-4280`, `app/chamados/juizes.py:1328-1330,1599-1606`, `app/chamados/services/fio.py:342-360`.

Nesse cenário, são cinco consultas de competência, uma por competência distinta, contra zero nesse caminho anterior. Pode haver mais uma consulta de Empresa e as consultas em lote do toque humano. `app/chamados/juizes.py:1163-1208,1212-1218`, `app/ponto/services/fechamento.py:1823-1829`.

T3 utiliza cinco dias consecutivos com a mesma tranca. Seu teto não cobre essa ampliação do universo. `app/api/tests/test_rotulo_da_espera_no_app.py:247-263`.

O número dessas disputas em produção [nao verificado].

## 5. POST e demais rotas

| Rota | Retorno |
|---|---|
| POST chamados v2 | Status da operação e aviso. `app/api/views.py:966-985` |
| POST abrir chamado | ID, aviso e classificação. `app/api/views.py:2138-2146` |
| POST responder pergunta | Status, ID e instante da resposta. `app/api/views.py:2598-2602` |
| POST solicitar correção | Status e contador de reaberturas. `app/api/views.py:2666-2670` |
| GET disputa/perguntas | Perguntas, respondidas e histórico. `app/api/views.py:2531-2541` |
| Chamados v1 | HTTP 410. `app/api/views.py:867-872` |

O único produtor de `status_display` de chamado encontrado na API é o GET v2. Os demais produtores localizados pertencem a ausências, justificativas, férias e benefícios. `app/api/views.py:1122,1852,2025,2177,2210`.

## 6. Teste OS6 [nao verificado]

**Preservado.** Continua executando o laço real do serializador para disputa própria e externa. As três asserções originais permanecem sobre ID, disponibilidade de correção e rótulo. `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`.

O teste utiliza cartão sem perguntas e simula a disponibilidade de correção. Sua cobertura permanece nesse recorte. `app/folha/tests/test_os6_botao_do_dia_c6.py:312-321`.

### FILA 3 — Resíduo da estratégia da i6

O ambiente artificial do teste ainda injeta `perguntas_julgadas={}`. A chave ficou ociosa após a retirada do mapa por PK. `app/folha/tests/test_os6_botao_do_dia_c6.py:319`, `app/api/views.py:1094-1096`.

## 7. RED, mutantes e classes de reprovação

O placar registra controle verde, RED com 21 falhas e os quatro mutantes mortos. `x_4_placar.txt:1-6`. [nao verificado]

| Prova | Falhas | Motivo compatível com o código |
|---|---:|---|
| RED | 21 | Ausência da nova espera, duplicação das cargas e ordem anterior da correção. `app/api/tests/test_rotulo_da_espera_no_app.py:88-188,204-263,285-378,396-426` |
| M1 | 6 | Volta das cargas independentes, com incoerência e julgamento adicional. `app/api/tests/test_rotulo_da_espera_no_app.py:222-239,285-378,396-417` |
| M2 | 2 | Descarte do memo da morta, permitindo novo julgamento frio. `app/api/tests/test_rotulo_da_espera_no_app.py:222-224,252-263,348-378` |
| M3 | 1 | Perda da pergunta viva da disputa não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:185-188` |
| M4 | 1 | Perda da morta excluída por `q_vivas`, cuja passagem pelo C6 é exigida. `app/api/tests/test_rotulo_da_espera_no_app.py:148-157` |

Os nomes das falhas são compatíveis com os mecanismos dos mutantes. A asserção exata que falhou em cada execução [nao verificado].

R10 e T3 podem falhar pelo requisito de calcular a correção antes do rótulo ou pela contagem de julgamentos, antes de alcançar a asserção de quantidade de consultas. Portanto, o RED registrado não prova isoladamente a regressão do número de consultas. `app/api/tests/test_rotulo_da_espera_no_app.py:208-224,239,263`.

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum novo localizado. C6, C21 e o predicado de espera permanecem as autoridades. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/services/fio.py:234-260` |
| Segundo escritor | Nenhum novo escritor de pergunta, disputa ou folha identificado. A escrita de leitura das notas e o `get_or_create` do sistema são preexistentes. `app/api/views.py:1020-1021`, `app/chamados/juizes.py:1403-1409`, `app/core/utils.py:6-18` |
| Relógio fora da borda | Permanece. FILA 4. |
| Derivação paralela | A espera reutiliza o predicado existente. A fotografia continua fragmentada nos BLOQUEIAS 1–3. `app/api/views.py:1122`, `app/chamados/services/fio.py:234-245` |
| Selo sem mordida | Os mutantes fornecidos possuem asserções pertinentes. As fronteiras dos BLOQUEIAS 1–3 ficaram descobertas. `app/api/tests/test_rotulo_da_espera_no_app.py:204-283,396-417` |
| Campo com dois significados | `status_display` representa o estado ou a espera, conforme o predicado aprovado. Compatibilidade nativa [nao verificado]. `app/chamados/services/verbos.py:162-167` |

### FILA 4 — Relógio ainda lido dentro dos julgamentos

O GET não fixa um `agora` compartilhado. O C6 pode ler `localdate()` e o classificador da falta pode ler `now()` durante a avaliação de cada pergunta. `app/api/views.py:1010`, `app/chamados/juizes.py:649-661,1666-1673`, `app/escala/servico_jornada.py:385-389`.

Contraexemplo: GET atravessando o instante de fim do turno de perguntas que alcançam o fallback. Uma pode ser julgada antes do teto e outra depois. Trata-se de uma limitação preexistente do caminho avulso. Ocorrência efetiva [nao verificado].

## 8. Resolução de x_9 e independência da REABRIR

| Achado da i6 | Situação na i8 |
|---|---|
| Resposta concorrente entre as duas antigas cargas | Curado naquela fronteira. Permanece BLOQUEIA 2. `app/api/tests/test_rotulo_da_espera_no_app.py:285-309` |
| Pergunta nascida entre as cargas | Curado quando nasce após a carga completa. Permanece BLOQUEIA 1. `app/api/tests/test_rotulo_da_espera_no_app.py:311-335` |
| Memo aquecido pelo rótulo antes da correção | Curado. A união recebe C6 previamente e a correção vem primeiro. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1096,1122` |
| Colisão GLPI | FILA 1 |
| Tranca repetida por morta datada | Curada no recorte de T3. Permanece FILA 2. `app/api/tests/test_rotulo_da_espera_no_app.py:252-263` |

**REABRIR:** nenhum dos sete símbolos enumerados em x_8 aparece no caminho acrescentado pelo delta. A i8 utiliza as autoridades existentes e os parâmetros introduzidos pela própria obra. `app/api/views.py:954-957,1006-1010`, `app/chamados/services/fio.py:161-190,306-381`.

Três dos nomes pesquisados continuam existindo em código da cópia, com consumidores próprios:

- `corrigiveis_sob_a_trava`. `app/chamados/services/acoes_disputa.py:105`, `app/chamados/views.py:1473-1476`.
- `recobrar_questionario`. `app/chamados/services/disputa_emissao.py:1987`, `app/chamados/views.py:1492-1493`.
- `respostas_que_o_reabrir_apaga`. `app/chamados/templatetags/chamados_tags.py:251-268`.

A independência funcional do delta está sustentada pela leitura. Certificação da ausência integral de resíduos específicos de rq1–rq5 na árvore, mediante comparação independente com a main [nao verificado].

`pode_solicitar_correcao` conserva o predicado anterior. Seus resultados concorrentes podem divergir da main, inclusive deliberadamente em T2, que preserva o julgamento anterior à reabertura da competência. `app/chamados/models.py:2700-2706`, `app/api/tests/test_rotulo_da_espera_no_app.py:348-378`.

## 9. Cumprimento de x_10 e do brief

| Decisão | Julgamento |
|---|---|
| D1 | Parcial. União principal implementada, unicidade global descumprida. BLOQUEIAS 1–3. |
| D2 | Preservada nos caminhos sem os parâmetros novos. `app/chamados/services/fio.py:178-190,361-381` |
| D3 | Cumprida no GET. `app/api/views.py:1006-1018,1094-1096` |
| D4 | Cumprida para o universo principal. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1096,1122` |
| D5 | Paridade estável condicionada à continência de `q_vivas`. Ver FILA 5. |
| D6 | O delta fornecido não altera juízes, models, views do detalhe, templates ou bin/. Conferência Git independente [nao verificado]. |

### BLOQUEIA 3 — O GET ainda pode carregar e julgar a mesma pergunta duas vezes

Há uma leitura adicional anterior à união, na própria janela de visibilidade. Para chamado encerrado fora da competência corrente com candidata de destino explícito, a janela carrega as perguntas, seus atos, a tranca e executa C6. `app/api/views.py:996`, `app/chamados/services/janela_colab.py:74-103`.

**Contraexemplo já coberto em outro teste:** chamado encerrado antigo mantido visível por uma pergunta viva. O teste existente demonstra expressamente a passagem dessa pergunta pelo C6 durante a seleção da janela. `app/chamados/tests/test_c1_janela_colab.py:139-149`.

Depois, o GET carrega novamente a pergunta pelo universo da consulta compartilhada e executa outro julgamento frio. `app/api/views.py:1006-1010`, `app/chamados/services/fio.py:348-360`, `app/chamados/services/pergunta_no_app.py:64-67`.

São duas cargas de instâncias e pelo menos dois julgamentos frios daquela pergunta. A exigência expressa de T2 de um único julgamento por pergunta no GET não foi cumprida nesse caminho. `x_3_brief.md:21`.

**O318 também conserva sua leitura independente.** Quando há marco faltante, a projeção consulta o domínio do fato e obtém outras instâncias, incluindo outro prefetch de decisões. A escolha da canônica e a guarda da validação podem, portanto, observar um ato posterior ao da união. `app/api/views.py:1064-1081`, `app/chamados/services/declaracao_texto.py:259-287,497-507,612-620`, `app/chamados/services/fio.py:1592-1603`.

A lista, o rótulo e a correção principais compartilham as instâncias fornecidas pela união. A seleção dos cartões e os marcos O318 continuam sujeitos a outras fotografias. Classificação por entrega obrigatória D1/T2 incompleta. `CLAUDE.md:162-169`, `x_3_brief.md:12,21`.

## 10. Eleição pelo destino

Com dados estáveis, os dois caminhos elegem a mesma disputa. `app/chamados/services/fio.py:161-190,349-357`.

| Caso | Resultado |
|---|---|
| Pergunta morta | Continua candidata ao cabeçalho |
| Disputa externa | Continua candidata ao cabeçalho |
| Várias perguntas candidatas | Vence a de maior PK |
| Disputa própria aberta do container | Tem precedência sobre o destino |
| Desempate entre disputas do container | `-aberta_em`, `-pk` |

`app/chamados/services/fio.py:153-190,353-357`.

A anotação `no_universo` restringe as perguntas que serão julgadas, enquanto a eleição recebe a lista completa de candidatas. A propriedade `aberta` equivale a `fechada_em is None`. `app/chamados/services/fio.py:354-360,380`, `app/chamados/models.py:2078-2080`.

A presença de destinos externos válidos no estoque atual [nao verificado]. As portas atuais recusam costura para outro colaborador. `app/chamados/services/fio.py:2134-2150`.

A equivalência sob alteração concorrente da disputa permanece comprometida pelo BLOQUEIA 1.

## 11. Mortas, conteúdo e ordem

A ordem continua determinada por dia, ausência de dia e PK. A partição continua delegando ao C21 e ao estado da disputa. `app/chamados/services/ordem_perguntas.py:1-3`, `app/chamados/services/pergunta_no_app.py:110-122`.

Julgar todas as mortas pode encarecer o GET, conforme FILA 2.

### FILA 5 — O resultado depende de `q_vivas` conter efetivamente todas as vivas

Existe um contraexemplo lógico para uma fotografia de acervo com divergência entre ato e projeção:

- Pergunta datada, sem validação, com resposta vigente na se

[truncado em 20000 de 22492 caracteres]

## 21/12 01:13 · sessao 71b825b4cc8a · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suite, seguido do opus verificador | onde: app/chamados/services/acoes_disputa.py:30

## D1 — Os 13 hunks B

Aplicados integralmente, conforme x_1 e a partição de x_2. [nao verificado]

| Arquivo | Hunk original | Local na cópia curada |
|---|---|---|
| acoes_disputa.py | -21,6 | app/chamados/services/acoes_disputa.py:30 |
| acoes_disputa.py | -37,7 | app/chamados/services/acoes_disputa.py:47 |
| acoes_disputa.py | -150,20 | app/chamados/services/acoes_disputa.py:189 |
| declaracao_texto.py | -744,6 | app/chamados/services/declaracao_texto.py:747 |
| fio.py | -816,7 | app/chamados/services/fio.py:819 |
| fio.py | -825,6 | app/chamados/services/fio.py:828 |
| fio.py | -947,22 | app/chamados/services/fio.py:953 |
| validacao.py | -113,7 | app/chamados/services/validacao.py:116 |
| views.py | -509,9 | app/chamados/views.py:512 |
| veredito_celula.py | -310,6 | app/ponto/services/veredito_celula.py:313 |
| _pergunta_card.html | -83,6 | app/templates/chamados/partials/_pergunta_card.html:86 |
| modal_fio.html | -303,6 | app/templates/chamados/partials/modal_fio.html:306 |
| _veredito_dia.html | -24,6 | app/templates/ponto/partials/_veredito_dia.html:27 |

As adaptações de contexto ocorreram exclusivamente nos três hunks de `acoes_disputa.py`, cujas coordenadas na BASE são -27,6, -43,7 e -185,20, em decorrência dos fornecedores já introduzidos em `acoes_disputa.py:13-16,131-157`. O corpo dos 13 hunks corresponde ao de x_1.

## D2 — L-111

As duas cópias antigas foram retiradas. O grep de produção devolveu as seguintes ocorrências:

```text
$ rg -n --glob '*.py' --glob '!**/tests/**' 'def avisar_regularizacao|avisar_regularizacao\(ch, d, resultado\)|Supervisao regularizou:|Supervisao resolveu sua disputa|Situacao parcialmente regularizada|Sua situacao foi regularizada' .

./chamados/services/fio.py:954:            avisar_regularizacao(ch, d, resultado)
./chamados/services/acoes_disputa.py:131:def avisar_regularizacao(ch, d, resultado):
./chamados/services/acoes_disputa.py:136:        titulo_web = 'Sua situacao foi regularizada'
./chamados/services/acoes_disputa.py:138:        corpo_fcm = 'Supervisao resolveu sua disputa #%s.' % d.pk
./chamados/services/acoes_disputa.py:140:        titulo_web = titulo_fcm = 'Situacao parcialmente regularizada'
./chamados/services/acoes_disputa.py:147:            corpo_web = 'Supervisao regularizou: %s' % motivos_txt
./chamados/services/acoes_disputa.py:189:    avisar_regularizacao(ch, d, resultado)
```

As emissões web e FCM estão concentradas em `app/chamados/services/acoes_disputa.py:150,155`.

## D3 e D4 — REDs deduzidos da BASE

Todos os resultados abaixo são deduções estáticas. A execução e a morte dos mutantes permanecem [nao verificado].

Os caminhos abreviados da tabela referem-se a `app/chamados/tests/`.

| Teste | RED esperado na BASE | Mutante | [nao verificado]
|---|---|---|
| test_validacao_implausivel.py:93 `test_implausivel_com_confirmar_valida_e_materializa` | O POST fundamentado recebe aviso, pois a casca descarta o motivo. | M1 |
| test_implausivel_exige_motivo.py:169 `test_RED_detalhe_recusa_post_legado_e_exige_motivo` | Campo ausente e aceite fundamentado recusado. | M1 |
| test_implausivel_exige_motivo.py:172 `test_RED_fio_exige_motivo` | Campo ausente e aceite fundamentado recusado. | M1 |
| test_implausivel_exige_motivo.py:175 `test_RED_modal_fio_exige_motivo` | Campo ausente e aceite fundamentado recusado. | M1 |
| test_implausivel_exige_motivo.py:320 `test_RED_mistura_inline_B_e_escritor_A` | A tentativa com motivo devolve zero validadas. | M1 |
| test_implausivel_exige_motivo.py:359 `test_RED_mistura_resolver_B_e_escritor_A` | O Resolver descarta o motivo e devolve erro. | M2 |
| test_implausivel_exige_motivo.py:419 `test_RED_declaracao_texto_implausivel_fica_respondida_no_cartao` | A declaração solicita confirmação automática e produz o aviso de motivo ausente. A casca também deixa de chamar a ação comum. | M3 |
| test_implausivel_exige_motivo.py:437 `test_RED_declaracao_texto_implausivel_pelo_modal` | A ação fica fora do despachante do fio. | M3, M5 |
| test_implausivel_exige_motivo.py:451 `test_RED_declaracao_texto_modal_respeita_permissao_do_chamado` | A ação cai em `Nada a fazer.` em vez da recusa de permissão. | M5 |
| test_implausivel_exige_motivo.py:553 `test_RED_regularizar_detalhe_avisa_so_quando_grava` | Push indevido sem materialização e helper sem chamada. | M4 | [nao verificado]
| test_implausivel_exige_motivo.py:557 `test_RED_regularizar_modal_avisa_so_quando_grava` | Push indevido sem materialização e helper sem chamada. | M4 | [nao verificado]
| test_implausivel_exige_motivo.py:590 `test_RED_regularizar_detalhe_avisa_parcial_e_total` | O aviso parcial recebe texto de conclusão total. | M4 |
| test_implausivel_exige_motivo.py:593 `test_RED_regularizar_modal_avisa_parcial_e_total` | O aviso parcial recebe texto de conclusão total. | M4 |
| test_implausivel_exige_motivo.py:596 `test_RED_modal_motivo_irregistravel_desfaz_ato` | O motivo irregistrável é descartado pela casca e produz a mensagem de motivo ausente. | M1 |
| test_saida_noturna_c45_sem_banco.py:211 `test_RED_irma_pronta_chega_ao_regularizar_apos_colisao_unitaria` | O helper existente recebe zero chamadas. | M4 |

O positivo de D3 foi restaurado, incluindo a recusa sem carimbo antes da tentativa fundamentada. O comentário intermediário da mi7a foi retirado. `app/chamados/tests/test_validacao_implausivel.py:93-112`.

Os testes preservam a verificação de repetição do POST, com contagem da auditoria, comparação da persistência e chamadas únicas dos pushes. `app/chamados/tests/test_implausivel_exige_motivo.py:515-545`.

O teste sem banco executa o helper real da fonte com um `Mock(wraps=...)`, permitindo distinguir a chamada centralizada dos pushes legados. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:254-264`.

## D5 — Mistura B + A

- Inline — GET de conferência seguido dos POSTs reais de validação plausível, implausível sem motivo e implausível com motivo. `app/chamados/tests/test_implausivel_exige_motivo.py:112-117,320-346`.
- Resolver — mesmo GET, controle plausível e POSTs de recusa e aceite fundamentado. `app/chamados/tests/test_implausivel_exige_motivo.py:119-167,359-373`.
- Declaração e regularização — os testes carregam previamente `acoes_disputa` e observam as funções fornecidas em A com `wraps`, pela execução das portas reais. `app/chamados/tests/test_implausivel_exige_motivo.py:419-449,485-545`.

A comprovação executada dessas misturas permanece [nao verificado].

## LEI-AKITA

LEI-AKITA: origem=app/chamados/services/validacao.py:705-837, testemunha=validar_pergunta, RED=app/chamados/tests/test_implausivel_exige_motivo.py:169-175,320,359,419,437,451,553,557,590,593,596, quem-mais-le=app/chamados/services/acoes_disputa.py:27-31 app/chamados/services/declaracao_texto.py:747 app/chamados/services/fio.py:819,828,954 app/chamados/views.py:512 app/ponto/services/veredito_celula.py:310-316 e os tres templates do motivo, juizes novos=0, padrao=escritor unico

## Mutantes

Os cinco blocos abaixo passaram individualmente em `git apply --check --recount` sobre a cópia curada. A execução dos testes mutantes cabe ao Code [nao verificado]. [nao verificado]

### M1 — Suprimir o transporte do motivo na casca comum

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -27,7 +27,6 @@
         r = validar_pergunta(
             request.POST.get('pergunta_id', ''), request.user,
             confirmar_implausivel=(request.POST.get('confirmar_implausivel') == '1'),
-            motivo_implausivel=request.POST.get('motivo_implausivel', ''),
             disputa=d, request=request, sem_reabrir=sem_reabrir, cartao_esperado=cartao_esperado)
     except AtoDoPlantioMudou as e:
         # APROVA-INTEGRACAO-F5 (2): traducao na BORDA, nao fallback. A porta recusou sob a trava porque o
```

### M2 — Suprimir o transporte do motivo no Resolver

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -310,7 +310,6 @@
             resultado = validar_pergunta(
                 p.pk, request.user, request=request, disputa=p.disputa, somente_pergunta=True,
                 confirmar_implausivel=request.POST.get('confirmar_implausivel') == '1',
-                motivo_implausivel=request.POST.get('motivo_implausivel', ''),
                 sem_reabrir=p.disputa.fechada_em is not None,
             )
             return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
```

### M3 — Restaurar a confirmação automática da declaração textual

```diff
diff --git a/app/chamados/services/declaracao_texto.py b/app/chamados/services/declaracao_texto.py
--- a/app/chamados/services/declaracao_texto.py
+++ b/app/chamados/services/declaracao_texto.py
@@ -744,6 +744,6 @@
             aceita = perg.resposta_colab or ''
     # F5 v6 item 2 (CONTRATO-V2 (1)): a validacao roda em outro atomic; ela confere, sob a trava dela, que a resposta
     # vigente e a que este ato gravou/aceitou.
-    r = validar_pergunta(perg.pk, autor, disputa=d, request=request,
+    r = validar_pergunta(perg.pk, autor, confirmar_implausivel=True, disputa=d, request=request,
                          resposta_esperada=aceita)
     return {'ok': bool(r.get('ok')), 'estado': r.get('estado'), 'msg': r.get('msg') or '', 'pergunta_id': perg.pk}
```

### M4 — Duplicar o aviso de regularização nas duas portas

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -187,6 +187,7 @@
     registrar_log(request, 'regularizar_disputa_granular', 'DisputaSupervisao', d.pk,
         'Mat=%s Pend=%s Fechada=%s Erros=%s' % (_n_mat, _pend, _fechada, len(_erros)))
     avisar_regularizacao(ch, d, resultado)
+    avisar_regularizacao(ch, d, resultado)
     if _n_mat == 0 and _pend == 0:
         return resp('aviso', 'Nenhuma pergunta validada para materializar.')
     if _fechada:
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -952,6 +952,7 @@
                 f'Mat={_n_mat} Pend={_pend} Fechada={_fechada} Erros={len(_erros)}')
             from chamados.services.acoes_disputa import avisar_regularizacao
             avisar_regularizacao(ch, d, resultado)
+            avisar_regularizacao(ch, d, resultado)
             if _n_mat == 0 and _pend == 0:
                 return _resp_parcial('aviso', 'Nenhuma pergunta validada para materializar.')
             if _fechada:
```

### M5 — Mutante complementar para o teste de permissão [nao verificado]

Retira a declaração textual do portão do fio, tornando inacessíveis a conferência de permissão e a ação fornecida por A.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -816,7 +816,7 @@
     # disputa aberta. Sem estar na lista, a acao caia no "Nada a fazer" do fim,
     # que e a mesma classe 112/109 (recusa muda) que o UI-4 veio curar.
     if acao in ('validar_pergunta', 'regularizar_disputa',
-                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta', 'aplicar_declaracao_texto'):
+                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta'):
         from chamados.utils import pode_agir_chamado
         from core.auditoria import registrar_log
         try:
```

## Prova executada

- `python3 -m py_compile` dos nove arquivos Python alterados, rc=0. Cache temporário removido.
- `git diff --check`, rc=0.
- `git status --short` registrou exclusivamente os 12 arquivos autorizados.

Construção concluída sobre a BASE indicada. Suite, REDs executados, morte dos mutantes e certificação final [nao verificado]. Commit reservado à sessão. [nao verificado]

## 21/12 01:09 · sessao 905cbcb81e9d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: confere | proximo: abrir a classe data_local × JUIZO PARALELO, com 1 sitio | onde: app/ponto/services/fechamento.py:253

## 1. Conferência do corte Ronald

**Confere o item (2) do TRES-RESPOSTAS-2112-0105.**

- A unidade é o sítio da dívida `DIVIDA_DIA_DA_BATIDA`, definido pela combinação de arquivo, função, expressão AST e ordinal. O registro contém 30 sítios J, distribuídos em 16 fora do motor e 14 no motor. (`app/ponto/tests/test_contract_no_batida_date.py:110-137,173-345,391-410`)
- A célula **turno/marcos × um juiz por pergunta** declara essa dívida entre suas exceções e permanece vermelha enquanto houver J. O selo específico é `test_celula_vermelha_enquanto_houver_divida`. (`app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:600-606`)
- A catraca de 47 contabiliza 44 funções B1 e três sítios nomeados. Seu teto continua vigente, com registro obrigatório das identidades e ocorrências medidas no mesmo commit da cura. (`app/core/medida_turno_do_par.py:10-19,425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`)

**Lei viva:** os cortes são compatíveis. O objetivo de zerar J continua de pé, com o formato por classe determinado pelo x_2, a unidade corrigida pelo x_1 e o motor suspenso até o rescaldo. Permanecem as proibições de juiz novo, afrouxamento da catraca e intervenção em exportada, escala ou vínculo sem autorização. (`app/docs/CORTES.md:786-792`, `x_1_aval_tres.txt:3-5`, `x_2_aval_por_classe.txt:2-6`)

## 2. MAPA DAS CLASSES

Adoto o nome terminal da chamada como parte da forma AST. Assim, `data_local` e `localdate` constituem classes distintas. Os 16 sítios têm papel J no registro existente. (`app/ponto/tests/test_contract_no_batida_date.py:15-19,49-65,136-137,173-345`)

| Classe AST × papel | Sítios e funções | n |
|---|---|---:|
| `data_local(...)` × JUIZO PARALELO | `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` | **1** |
| `localdate(...)` × JUIZO PARALELO | `app/folha/export.py:518` — `dias_ferias_com_batida`<br>`app/ponto/propositor.py:364` — `dia_posicional_completo` **(D7, bateria v3, parado)**<br>`app/ponto/services/cartorio.py:1428` — `_julgar_colab_corpo` | 3 |
| `.date()` direto × JUIZO PARALELO | `app/escala/utils.py:1969` — `montar_grade_prevista_periodo_por_turno`<br>`app/ponto/calculador/nucleo.py:141,241` — `minutos_do_oraculo`<br>`app/ponto/services/fechamento.py:1946` — `_so_a_data`, ramo naive | 4 |
| `localtime(...).date()` × JUIZO PARALELO | `app/chamados/services/disputa_emissao.py:810,811` — `_orfao_resolvido_cross_meianoite`<br>`app/ponto/janelas.py:96` — `competencia_fechada`<br>`app/ponto/services/credito_parcial.py:77` — `dia_do_periodo`<br>`app/ponto/services/dia_pago.py:132` — `_dia_de`<br>`app/ponto/services/fechamento.py:1031,1077` — `recalcular_fechamento_mes`<br>`app/ponto/services/fechamento.py:1946` — `_so_a_data`, ramo aware | 8 |
| EXIBICAO | Total no registro J (`app/ponto/tests/test_contract_no_batida_date.py:410`) | 0 |
| ENTRADA DO PAR | Total no registro J (`app/ponto/tests/test_contract_no_batida_date.py:410`) | 0 |
| **TOTAL FORA DO MOTOR** | | **16** |

D7 identificado no RELATO como o coletor do propositor. Sua suspensão alcança a abertura integral da classe `localdate`, enquanto vigorar o corte atual. (`app/docs/RELATO.md:852`, `x_1_aval_tres.txt:3`, `x_2_aval_por_classe.txt:3`)

### Leitores, escritas e dinheiro

| Sítio | Leitores e escritas identificadas | Efeito |
|---|---|---|
| Disputa emissão | Emissores de regularização e criação de `DisputaSupervisao`. (`app/chamados/services/disputa_emissao.py:881-894,1192,1219,1275`) | Cobrança |
| Escala utils | Grade, montagem da ata e cartório. (`app/escala/utils.py:2013-2049,2061-2067`) | Dinheiro indireto |
| Folha export | Retenção do TXT e retrato da folha. (`app/folha/export.py:910-911,999-1009`, `app/folha/retrato_folha.py:1403-1404`) | Exportação |
| Calculador núcleo | Alimentação, rubricas diárias e DIFF. (`app/ponto/calculador/alimentacao.py:518-524`, `app/ponto/management/commands/diff_calculador.py:448`) | Cálculo e diagnóstico |
| Janelas | Registro, flip e materialização. (`app/ponto/registro_batida.py:208`, `app/ponto/services/flip_batida.py:43`, `app/chamados/services/materializacao.py:928`) | Guarda de escrita |
| Propositor | Reconciliador e retratação de chamado. (`app/chamados/reconciliador.py:114,119,562-607`) | Cobrança |
| Cartório | Supra-juiz e lavratura da célula. (`app/ponto/supra_juiz.py:345`, `app/ponto/services/cartorio.py:1629,1749`) | Cobrança |
| Crédito parcial | Fechamento mensal. (`app/ponto/services/fechamento.py:1265-1268`) | Dinheiro direto |
| DiaPago | Lavratura diária e alimentação do calculador. (`app/ponto/services/dia_pago.py:151,198,250,276`, `app/ponto/calculador/alimentacao.py:379-404`) | Dinheiro direto |
| Fechamento | Composição da apuração, mensal, DiaPago e recálculo por evento. (`app/ponto/services/fechamento.py:423-440,1076-1084,1449-1466,2022,2207`) | Dinheiro direto |

Censo completo de outros escritores concorrentes e impacto atual em produção [nao verificado].

### MOTOR-14 — parados até o rescaldo

| Função | Sítios em `app/ponto/motor_calculo_v2.py` | n |
|---|---|---:|
| `_periodos_pelo_marco` | 626, 734, 735 | 3 |
| `_dia_do_turno_do_par` | 1054 | 1 |
| `_previsto_do_dia` | 1399 | 1 |
| `_intervalo_descontado_no_dia` | 1485 | 1 |
| `_julgar_pontualidade` | 2306, 2346, 2371, 2451, 2453, 2463 | 6 |
| `calcular_mes` | 2663, 2691 | 2 |
| **Total** | `app/ponto/tests/test_contract_no_batida_date.py:299-310` | **14** |

**SOMA: fora 16 + motor 14 = 30. Confere com a dívida J.** (`app/docs/BACKLOG.md:1930`, `app/ponto/tests/test_contract_no_batida_date.py:391-410`)

## 3. Primeira fatia — brief do construtor

**Classe escolhida:** `data_local(...) × JUIZO PARALELO`. É a menor classe completa do RESTO, com um único sítio J. (`app/ponto/tests/test_contract_no_batida_date.py:338-339`)

### RED

O caso de origem da obra é o col673 em 22/10, com o par indevido de três minutos registrado no BACKLOG. Sua cura anterior consta no corte de 18/12. (`app/docs/BACKLOG.md:1930`, `app/docs/CORTES.md:775`) Nova conferência em produção [nao verificado].

Para esta classe, o RED discriminante proposto usa:

- Vínculos sobrepostos A/B/A, com os dias D e D+2 atribuídos a A, e D+1 a B.
- Plantão de A em D, das 23:50 às 07:50, com E/S às 00:02 e 07:50 de D+1.
- O juiz atribui ambas as marcas a D. O filtro civil atual exclui as duas da fatia A, pois D+1 é dia interior atribuído a B. (`app/ponto/services/fechamento.py:280-333,352-358,394-396`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-148`)

**Teste a construir:** `test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera`, junto de `FatiaFiltraPeloDiaLocalTest`. Deve exigir ambas as PKs na fatia A e 468 minutos apropriados uma única vez a D. Vermelho previsto no código atual e verde após a cura. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:266-305`)

Execução do RED e dos mutantes [nao verificado].

A célula estrutural continua vermelha ao término desta fatia, pois restarão 29 sítios J. (`app/ponto/tests/test_contract_no_batida_date.py:600-606`)

### Mutantes

| Mutante | O que deve fazê-lo cair |
|---|---|
| Restaurar a seleção pelo dia civil | As duas marcas da madrugada desaparecem da fatia A. (`app/ponto/services/fechamento.py:394-396`) |
| Usar o dia julgado também no recorte físico da carga | Controles de borda do pad e virada de vínculo. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:306-329`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-437`) |
| Apropriar o mesmo par nas duas fatias | Asserção de total único e mapa diário. (`app/ponto/services/fechamento.py:423-440`) |

### DECISÕES

1. Reutilizar a autoridade existente do dia por PK, compartilhando o julgamento da carga. Considerar os caminhos que recebem dados em memória e preservar a identidade das marcas. (`app/ponto/turnos.py:3027-3054,3105-3114,3380-3383`)
2. Distinguir o dia atribuído à jornada da projeção civil necessária à geometria. Preservar pad, ordem cronológica e ata, com e sem `batidas_da_geometria` fornecidas. (`app/ponto/services/fechamento.py:253-264,384-417`)
3. Baixar o sítio J de ordinal 1. Mantida uma única ocorrência `_data_local(b.timestamp)` para carga P, renumerar seu registro de 2 para 1. (`app/ponto/tests/test_contract_no_batida_date.py:120-127,338-339`)
4. Registrar a contagem B1 efetivamente medida. A função `apurar_por_fatia` tem duas ocorrências registradas e pode continuar na catraca de 47 com uma ocorrência legítima. (`app/core/tests/test_medida_turno_do_par.py:236,294`)
5. Preservar os controles de fuso e borda física, provar a ausência de dupla apropriação e medir o impacto em dinheiro antes do pouso. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`, `app/docs/LEIS.md:119`, `x_2_aval_por_classe.txt:6`)

**ARQUIVOS:** `app/ponto/services/fechamento.py:253-417`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:266-329`, `app/ponto/tests/test_contract_no_batida_date.py:338-339`, `app/core/tests/test_medida_turno_do_par.py:236,294`.

**TETO:** uma volta de verificador. Juiz existente, motor vedado. (`x_1_aval_tres.txt:3-5`, `x_2_aval_por_classe.txt:3-6`)

**EFEITO ESPERADO: J 30 → 29.** A catraca secundária pode permanecer em 47, com baixa da ocorrência B1 medida. (`app/ponto/tests/test_contract_no_batida_date.py:338-410`, `app/core/tests/test_medida_turno_do_par.py:236,294`)

Disponibilidade atual dos arquivos compartilhados, execução dos testes, DIFF e hash efetivo da cópia [nao verificado]. Entrega em texto, respeitando o papel de leitura. [nao verificado]

## 21/12 01:08 · sessao 31acb23f2626 · - · - · origem=Ronald (tmux)

Os cinco sítios de `fechamento.py` pertencem ao papel **JUÍZO PARALELO**, conforme `app/ponto/tests/test_contract_no_batida_date.py:337-345`.

| Forma AST | Sítios | n |
|---|---|---:|
| `data_local(...)` | `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` | 1 |
| `localtime(...).date()` | `:1031`, `:1077` — `recalcular_fechamento_mes`; `:1946` — `_so_a_data` | 3 |
| `.date()` direta | `:1946` — `_so_a_data`, ramo naive | 1 |

D7 é `dia_posicional_completo`, em `app/ponto/propositor.py:364`, identificado por `app/docs/RELATO.md:852`. Continua contado, parado na bateria v3 pelo anexo x1.

**Primeira classe proposta** — chamada `data_local` aliased, com um sítio J. A forma está separadamente registrada em `app/ponto/tests/test_contract_no_batida_date.py:338-339`.

O RED deve reproduzir os vínculos sobrepostos A/B/A, com A responsável por D e D+2, B por D+1. Plantão D 23:50–07:50, batidas D+1 00:02–07:50, pertencentes a D. O filtro civil atual elimina ambas da fatia A, que abrange D–D+2, e o ramo especial da virada exige quatro marcas. (`app/ponto/services/fechamento.py:280-310,327-358,394-396`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`).

RED proposto junto de `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-334`. Exigir as duas PKs na fatia A e 468 minutos atribuídos uma única vez a D. Execução [nao verificado].

Decisões:

- Consultar o mapa existente por PK, compartilhando o julgamento da carga. (`app/ponto/turnos.py:3027-3054,3105-3114,3380-3383`).
- Preservar projeção física P, pad, ordem cronológica e ata. (`app/ponto/services/fechamento.py:254-261,384-417`).
- Preservar composição de períodos e mapa, provando ausência de dupla apropriação. (`app/ponto/services/fechamento.py:423-440`, `app/ponto/motor_calculo_v2.py:2709-2716`).
- Baixar o J de `apurar_por_fatia`, renumerar o P restante de ocorrência 2 para 1. (`app/ponto/tests/test_contract_no_batida_date.py:120-127,338-339`).
- B1 permanece com uma ocorrência em `apurar_por_fatia`, permitindo permanecerem 47 funções na catraca secundária. (`app/core/tests/test_medida_turno_do_par.py:236,294`).

Mutantes propostos: retorno ao filtro civil, uso do dia atribuído para o recorte físico da carga e apropriação duplicada do par nas duas fatias. Controles em `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-334`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-452`.

Caso de origem registrado col673: par indevido de três minutos após pergunta da saída, conforme `app/docs/BACKLOG.md:1930` e `app/docs/RELATO.md:14668`. Nova medição de produção [nao verificado].

## 21/12 01:08 · sessao aa50edd77ace · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: confere | proximo: registrar x_1(1) e abrir construtor da fatia unica sobre main | onde: m9/app/folha/management/commands/carregar_competencias_pagas.py:61-97

`m9/` designa `/home/ronald/wt-codex-competencia-paga-um-juiz-195854`, com HEAD `f309e69d1`, conforme `app/docs/RELATO.md:812`.

## 1. Impedimento 3 — fechado pelo desenho

**A resposta (b) elimina o ciclo identificado.**

- A marcação e o desfazimento adquirem a Empresa da marca e prosseguem somente com a escrita da marca e sua trilha. `m9/app/folha/services/competencia_paga.py:101-144`; `m9/app/core/observ.py:94-154`.
- `travar_entrega` adquire uma Empresa por PK e mantém a trava até o commit. `m9/app/folha/export.py:599-628`.
- O cron percorre colaboradores por ID, dentro de um atomic abrangendo a frota. Havendo cobrança viva, a regeneração adquire Empresa e depois Colaborador. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`; `app/ponto/portas/celula.py:268-279`.

O contraexemplo da carga global é:

```text
Carga: adquire E1 → espera E2
Cron:  adquire E2 → espera E1
```

A carga atual permite essa ordem. `m9/app/folha/management/commands/carregar_competencias_pagas.py:85-97`.

Com x_1, a carga termina a marcação de E1 e libera sua trava antes de pedir E2. Mesmo que o cron detenha E2 e espere E1, a carga consegue concluir E1. A mesma prova vale para o desfazimento. A condição indispensável é retirar o atomic global do `handle` e realizar a consulta, escrita e trilha de cada Empresa dentro de seu próprio atomic. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-62,85-128`.

A ausência de ciclo está demonstrada para as aquisições explícitas desse desenho. Censo global de locks implícitos [nao verificado].

## 2. Rerun e manifesto

**A chave existente basta para a idempotência.**

- Já existe unicidade de `(empresa, mes, ano)` condicionada a `ativo=True`. `m9/app/folha/models.py:77-100`.
- `_planejar` exclui marcas ativas e `marcar` relê sob a trava, devolvendo a existente sem repetir trilha. `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36`; `m9/app/folha/services/competencia_paga.py:108-121`.
- Planejando dentro do atomic de cada Empresa, o rerun completa as competências faltantes e preserva o `carga_id` das marcas anteriores. `m9/app/folha/services/competencia_paga.py:109-121`.

**Falta um ajuste mínimo no significado do manifesto.** Hoje ele grava previamente as triplas planejadas. Após falha parcial, pode conter triplas que ficaram sem commit. `m9/app/folha/management/commands/carregar_competencias_pagas.py:39-49,93-97`.

Pela MENOS-E-MAIS, bastam os elementos existentes:

- Um `carga_id` por rodada e manifesto prévio cobrindo as triplas autorizadas.
- Planejamento definitivo de cada Empresa sob sua trava.
- Apuração das triplas efetivamente marcadas pelo `carga_id` persistido, incluindo as posteriormente inativadas. Atualizar o manifesto ao terminar ou diante de falha tratada.
- Reversão pela interseção de `carga_id`, tripla do manifesto e marca ainda ativa, como já existe.

`m9/app/folha/models.py:90-100`; `m9/app/folha/management/commands/carregar_competencias_pagas.py:104-128`; `CLAUDE.md:175-180`.

A recuperação após interrupção abrupta deve conferir o manifesto com as marcas persistidas daquele UUID. Sincronia do arquivo com o banco em todos os pontos de interrupção [nao verificado].

## 3. Os REDs por Empresa

Cabem os dois, com a nova unidade transacional.

| RED existente na m9 | Nova cobrança |
|---|---|
| `app/folha/tests/test_competencia_ja_paga.py:425-457` | Cada Empresa é travada antes da consulta de suas marcas, inclusive quando todas já estão inativas. Libera a trava antes da próxima Empresa. |
| `app/folha/tests/test_competencia_ja_paga.py:459-491` | E1 conclui integralmente. Falha na segunda trilha de E2 desfaz toda E2. Rerun completa E2 e as seguintes, preservando marcas e trilhas de E1. Repetir simetricamente no desfazimento, usando o manifesto original. |

O RED de fronteira deve usar `TransactionTestCase` para demonstrar commits reais e matar o mutante do atomic global. A classe atual usa `TestCase`. `m9/app/folha/tests/test_competencia_ja_paga.py:30,495`; `m9/app/folha/export.py:599-628`.

Também precisam mudar os asserts de ordem global em `:329-353,376-382`, preservando os casos de marca anterior, substituta, marca fora do manifesto, setembro intacto e reversão idempotente em `:384-424` do mesmo arquivo.

Execução dos REDs e mutantes [nao verificado].

## 4. Lei viva e LU2-06

**Confere quanto à lei viva.**

- **Escritor único:** admin e carga continuam delegando a `marcar` e `desfazer`, com motivo, ator e trilha. Preservar o selo de escritor único. `app/docs/LEIS.md:65`; `m9/app/folha/admin.py:48-56`; `m9/app/core/portas.py:78,512`.
- **Juiz único:** K10 já está autorizado. Preservar K6, K9 e a distinção entre marca externa e exportação. `app/docs/BACKLOG.md:2552`; `app/docs/RELATO.md:1692`.
- **PROIBIDO:** as aquisições novas fora das portas da marca seguem para ORDEM-CADASTRO-CELULA, que espera este pouso. As travas existentes do vivo continuam, inclusive no cron, exportação e abandono. `app/docs/BACKLOG.md:2217`; `app/ponto/portas/celula.py:278`; `app/folha/views.py:157`; `app/ponto/management/commands/marcar_abandono_provisorio.py:77`.
- **LU2-06:** a carga histórica permanece limitada a 08/2026. A competência 10 das Empresas 2, 3 e 4 nasce pela tela, com trilha e desfazimento. `m9/app/folha/management/commands/carregar_competencias_pagas.py:19,80-84,110-111`; `app/docs/CORTES.md:652`.

**O portão de pouso permanece em aberto.** A espinha ainda consulta K6 nos pontos examinados, e a prévia omite o contador `paga_fora` já produzido pelo leitor da m9. `app/chamados/models.py:405-416`; `app/chamados/services/fio.py:1056-1058,1652-1655`; `app/chamados/views_cobrar.py:78-115`; `m9/app/chamados/services/cobranca_folha.py:68-70`.

Chegada da espinha à condição exigida, destinos dos chamados vivos, medida contra 1.134/620 e hash da 09 [nao verificado]. São condições do `app/docs/CORTES.md:652`.

## 5. DECISOES adicionais do brief

Sobre o brief de x_4:

1. **Carga e reversão por Empresa:** retirar atomic global, planejar/reler sob a trava local, preservar UUID e manifesto conforme item 2. Tocar `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-128`.
2. **REDs por Empresa:** incluir falha parcial, rerun, manifesto efetivo e liberação real da trava. Tocar `m9/app/folha/tests/test_competencia_ja_paga.py:314-491`.
3. **Contrato K10:** ajustar o docstring que hoje exige serialização de todos os escritores, refletindo a redução autorizada e as fronteiras do vivo. Preservar escritores e selo. `m9/app/folha/services/competencia_paga.py:37-46,101-144`; `m9/app/core/portas.py:512`; `m9/app/folha/tests/test_chokepoint_folha_gate.py:64-77`.
4. **B4:** retirar imputação pelo nome e restaurar encerramento diante de cabeça existente. Descobertos e legadas indeterminadas vão à lista do DP. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-131`; `m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`.
5. **F1 e consumidores:** recompor sobre main conforme x_2, incluindo a guarda K10 antes do backfill e preservando os marcos de exportação e holerite. `app/ponto/management/commands/materializar_turnos.py:37-48`; `app/docs/RELATO.md:1692`.
6. **Portão e saldo:** conferir LU2-06 antes do pouso e registrar integralmente as travas adiadas na ORDEM-CADASTRO-CELULA. `app/docs/CORTES.md:652`; `app/docs/BACKLOG.md:2217`.

**Parecer: registrar x_1(1), manter o teto de uma fatia e uma volta de verificador.** O impedimento 3 tem solução dentro do corte recebido. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-128`; anexo `x_1_aval_tres.txt:2`.

Construção e pouso [nao verificado]. [nao verificado]

Conferência realizada somente em leitura. A janela `m9/app/folha/tests/test_competencia_ja_paga.py:350-491` excedeu a dieta solicitada. Nenhum arquivo foi alterado.

## 21/12 01:07 · sessao 70123affe656 · - · - · origem=Ronald (tmux)

Confere a unidade **dívida J = 30 sítios**, sendo 16 fora do motor e 14 no motor. A chave é arquivo, escopo, expressão AST e ordinal; `_registro` expande ordinais, `DIVIDA_DIA_DA_BATIDA` filtra J (`app/ponto/tests/test_contract_no_batida_date.py:110-137,173-345,391-410`).

A célula `turno/marcos × um juiz por pergunta` declara essa dívida em suas exceções e está vermelha (`app/core/contratos_estruturais.py:225-231`). Os selos garantem que exceção cheia impede o verde (`app/ponto/tests/test_contract_no_batida_date.py:600-606`, `app/core/tests/test_selo_contratos_estruturais.py:80-97`).

A catraca de 47 continua com teto e registro obrigatório das baixas no mesmo commit (`app/core/medida_turno_do_par.py:425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,480-487,518-550`). O objetivo de zerar J, vedação de juiz novo e de afrouxamento estão em `app/docs/CORTES.md:786-792`.

Os 14 do motor, suspensos conforme anexos x_1 e x_2:

- `_periodos_pelo_marco`: `app/ponto/motor_calculo_v2.py:626,734,735` — 3.
- `MotorBase._dia_do_turno_do_par`: `:1054` — 1.
- `_previsto_do_dia`: `:1399` — 1.
- `_intervalo_descontado_no_dia`: `:1485` — 1.
- `_julgar_pontualidade`: `:2306,2346,2371,2451,2453,2463` — 6.
- `calcular_mes`: `:2663,2691` — 2.

A primeira classe, distinguindo o terminal `data_local` de `localdate`, tem um sítio em `app/ponto/services/fechamento.py:253`. A ocorrência vizinha `:255` é P, preserva a carga geométrica (`app/ponto/tests/test_contract_no_batida_date.py:338-339`). A função possui duas ocorrências B1 registradas atualmente (`app/core/tests/test_medida_turno_do_par.py:236,294`); a identidade da função deverá permanecer enquanto houver projeção civil B1 legítima. O delta preciso da catraca de 47 será medido na construção [nao verificado].

O RED proposto usa sobreposição alternada A/B/A, com jornada noturna de D atribuída a A e ambas as marcas na madrugada de D+1, dia interno atribuído a B. Pelo filtro atual, A perde as marcas (`app/ponto/services/fechamento.py:279-333,384-396`). Preservar os controles da borda física e da representação UTC/local (`app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`). Execução do RED [nao verificado].

## 21/12 01:07 · sessao 7c07052c8fe2 · - · - · origem=Ronald (tmux)

**Confere no desenho de x_1.** O cron conserva uma transação para a frota e pede Empresa pela ordem dos colaboradores quando há cobrança viva. A carga por Empresa elimina sua aquisição de uma segunda Empresa enquanto retém a primeira. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`; `app/ponto/portas/celula.py:259-278`.

As portas K1 adquirem a Empresa e depois escrevem exclusivamente a marca e sua trilha estrita. Assim, enquanto o cron espera determinada Empresa, sua unidade de carga pode concluir sem esperar pelas Empresas retidas pelo cron. A prova depende de commits efetivos por Empresa, inclusive no desfazimento. `wt-m9/app/folha/services/competencia_paga.py:100-144`; `wt-m9/app/core/observ.py:94-154`; `wt-m9/app/folha/export.py:599-628`.

O construtor precisa ajustar também o assert de ordem global da reversão no RED anterior aos dois citados em x_3. Os testes de fronteira transacional devem verificar commits reais, pois atualmente pertencem a uma `TestCase`. `wt-m9/app/folha/tests/test_competencia_ja_paga.py:30,376-382,425-491`.

A carga histórica tem autorização específica e limite anterior a setembro de 2026. A marcação de outubro das empresas 2, 3 e 4 continua pelo cadastro na tela. `app/docs/BACKLOG.md:2552`; `app/docs/CORTES.md:652`; `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:18-19,80-84,110-111`.

As travas de Empresa preexistentes no vivo permanecem. As ampliações da m9 fora das portas K1 seguem para ORDEM-CADASTRO-CELULA conforme x_2. `app/ponto/portas/celula.py:259-278`; `wt-m9/app/ponto/portas/celula.py:268-295`; `app/docs/BACKLOG.md:2217`.

Implementação da redução, execução dos REDs, ausência global de ciclos por travas implícitas e cumprimento efetivo do portão LU2-06 [nao verificado].

## 21/12 01:07 · sessao ff7a607438d1 · - · - · origem=Ronald (tmux)

**Confere o desenho de x_1 quanto à lei viva**, com estas condições no brief.

- Preservar `marcar` e `desfazer` como escritores exclusivos, com ator, motivo, antes/depois e trilha atômica. A carga e o admin delegam às portas. Incluir o registro e o selo de escritor único. `LEIS.md:65`; `wt-m9/app/folha/services/competencia_paga.py:101-144`; `wt-m9/app/folha/admin.py:48-56`; `wt-m9/app/core/portas.py:78,512`; `wt-m9/app/folha/tests/test_chokepoint_folha_gate.py:64-77`.
- Ajustar a documentação de K10, que hoje exige Empresa travada para qualquer escrita decidida por sua resposta. O V2 mantém as fronteiras transacionais do vivo e autoriza especificamente as portas da marca. K10 já está autorizado pelo corte registrado. `wt-m9/app/folha/services/competencia_paga.py:37-46`; `app/docs/BACKLOG.md:2552`.
- Preservar as aquisições existentes no vivo. As aquisições acrescentadas pela m9 fora das portas da marca seguem para ORDEM-CADASTRO-CELULA, que espera este pouso. `app/ponto/portas/celula.py:278`; `app/folha/views.py:157`; `app/docs/BACKLOG.md:2217`.
- Conservar a distinção entre pagamento externo e exportação e o limite da carga histórica até 08/2026. A marca de outubro nasce pela tela. `app/docs/RELATO.md:1692`; `app/docs/CORTES.md:652`; `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:19,53,84,111`; `LEIS.md:160-161`.
- Manter a construção autorizada e conferir o pouso LU2-06. A prévia omite o contador `paga_fora` e a espinha ainda consulta K6 nos pontos examinados. Destino efetivo dos chamados, sombra com cadastro real, 1.134/620 e hash da 09 [nao verificado]. `app/chamados/views_cobrar.py:78-115`; `wt-m9/app/chamados/services/cobranca_folha.py:68-70`; `app/chamados/services/vigia_fio.py:839-860`; `app/docs/CORTES.md:652`.

## 21/12 01:06 · sessao 8266b12438f2 · - · - · origem=Ronald (tmux)

**Censo dos primeiros 11 sítios confirmado.** Todos têm classificação J (JUIZO PARALELO) na dívida, segundo `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251,255,258,314,320,324,327`.

| Classe AST × papel | Sítios e funções | n |
|---|---|---:|
| `localtime(...).date()` × JUIZO PARALELO | `app/chamados/services/disputa_emissao.py:810,811` `_orfao_resolvido_cross_meianoite`; `app/ponto/janelas.py:96` `competencia_fechada`; `app/ponto/services/credito_parcial.py:77` `dia_do_periodo`; `app/ponto/services/dia_pago.py:132` `_dia_de` | 5 |
| `.date()` direto × JUIZO PARALELO | `app/escala/utils.py:1969` `montar_grade_prevista_periodo_por_turno`; `app/ponto/calculador/nucleo.py:141,241` `minutos_do_oraculo` | 3 |
| `localdate(...)` × JUIZO PARALELO | `app/folha/export.py:518` `dias_ferias_com_batida`; `app/ponto/propositor.py:364` `dia_posicional_completo` (D7, bateria v3, parado); `app/ponto/services/cartorio.py:1428` `_julgar_colab_corpo` | 3 |

A identificação do D7 está em `app/docs/RELATO.md:852`. Seu estado vem de `x_1_aval_tres.txt:3` e `x_2_aval_por_classe.txt:1`. A seleção `timestamp__date__in=viz` no propositor está registrada separadamente como carga P em `app/ponto/tests/test_contract_no_batida_date.py:313`.

A classe da chamada ao helper `_data_local(b.timestamp)` no fechamento tem forma própria no AST. Sua definição de origem é `app/ponto/turnos.py:52-55`, com importação por alias em `app/ponto/services/fechamento.py:226` e sítio J em `:253`.

Produção e execução de testes [nao verificado]. Nenhum arquivo criado, editado ou apagado. [nao verificado]

## 21/12 01:06 · sessao 28f06e04aed3 · - · - · origem=Ronald (tmux)

**2. A carga por Empresa permite rerun idempotente.** A restrição única condicional `(empresa, mes, ano), ativo=True` já existe, assim como `carga_id`. `_planejar` elimina as ativas e `marcar` relê sob a trava, devolvendo a existente sem nova trilha. Basta planejar cada Empresa dentro do seu atomic. Uma execução posterior recebe novo UUID e completa as ausentes. `m9/app/folha/models.py:77-100`; `m9/app/folha/services/competencia_paga.py:101-121`; `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36,85-97`.

**Manifesto exige ajuste mínimo.** O JSON atual contém UUID e plano, gravado antes das marcas. A falha parcial deixa triplas planejadas que jamais foram gravadas. Reusar UUID, manifesto e consulta ao histórico daquele UUID, inclusive marcas inativas, para identificar efetivas. A reversão já cruza UUID, triplas do manifesto e estado ativo. Preservar o arquivo prévio recuperável e obter as efetivas pela trilha, inclusive em falha parcial. O JSON sozinho não prova commit. `m9/app/folha/management/commands/carregar_competencias_pagas.py:39-49,94-97,104-128`; `m9/app/folha/services/competencia_paga.py:84-98`; `CLAUDE.md:175-180`.

**3. REDs cabem por Empresa.**

- `:425-457` deve exigir exatamente a Empresa corrente travada antes da consulta das suas marcas, com liberação antes da próxima.
- `:459-491` deve falhar na segunda trilha da Empresa 2, com pelo menos duas competências nela. Empresa 1 permanece integralmente aplicada, Empresa 2 tem rollback integral de marca e trilha. O rerun completa apenas o restante. Repetir simetricamente na reversão, usando o manifesto original. [nao verificado]
- Atualizar também as expectativas globais de ordem e manifesto de `:314-393`, preservando setembro, dry-run, marcas anteriores e substitutas.
- Usar `TransactionTestCase` para comprovar os commits e a liberação reais. A classe atual é `TestCase` e os sentinelas de trava vivem na transação externa. [nao verificado]

Referências: `m9/app/folha/tests/test_competencia_ja_paga.py:30,314-393,425-491,495`; `m9/app/folha/export.py:586-627`.

A execução dos REDs e a carga efetiva permanecem [nao verificado].

## 21/12 00:59 · sessao 10c9c1ce2898 · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e volta dz16 | onde: app/chamados/services/validacao.py:1324

### Redução de escopo

- Retiradas a fotografia dos motivos e a comparação textual. O aviso identifica pelo PK a irmã cuja pendência foi confirmada na releitura e apresenta a recusa como fato da tentativa deste clique. `validacao.py:893,1023-1032,1273,1284,1324-1325`.
- O desfecho factual da pergunta validada permanece idêntico ao da base. Os contratos K6 e espera_163 foram preservados. `validacao.py:1326-1360`, `materializacao.py:2150-2154,2195-2202`.
- Dublês c45 e resolver_f1a restaurados à versão anterior à dz13. A c48 reutiliza o dublê do resolver. `test_saida_noturna_c45_sem_banco.py:88-89`, `test_resolver_f1a.py:48-52`, `test_saida_noturna_c48_sem_banco.py:18`.

### RED-CERTO

O teste `test_RED_o38_causa_da_irma_vetada_sem_carimbo` cobre as 16 combinações. Na base, o novo assert da linha 696 deve falhar porque o aviso apresenta a causa diretamente, sem explicitar a tentativa e a pendência relida. `test_validar_diz_o_desfecho.py:639-721`. [nao verificado]

| Mutante | Falha esperada |
|---|---|
| `o38_recibo_sem_pk` — retirar o PK do aviso | Linha 695 |
| `o38_recibo_sem_pendencia` — retirar a confirmação textual da pendência relida | Linha 696 |

Substituídos os mutantes da causa vigente no registro existente. `e4c_f5_voltaD_mutantes.py:48-61`.

### Prova

Sintaxe Python, âncoras dos mutantes e igualdade do desfecho próprio com a base conferidas em memória. `validacao.py:1326-1360`.

RED executado, morte efetiva dos mutantes, suíte e Ruff [nao verificado]. [nao verificado]

### Saldo

B1 residual e atualidade da causa entre tentativas concorrentes seguem ao ESMERIL, com reentrada por impacto medido. Casos individuais de cadastro e batida seguem à lista do administrador. `CORTES.md:736`, `LEIS.md:124`.

### Mensagem para commit da sessão [nao verificado]

Commit reservado à sessão conforme `bin/codex_pergunta.sh:962`.

```text
O38 dz16: reduzir o aviso das irmas ao recibo factual do clique

LEI-AKITA: origem=validacao.py aviso das irmas, testemunha=releitura da pendencia na porta, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo, quem-mais-le=inline/lote e acao_validar_pergunta, juizes novos=0, padrao=Single Source of Truth
```



## 21/12 00:54 · sessao 57a0adbdd944 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: devolver impedimento 3 ao chat | onde: /home/ronald/wt-codex-competencia-paga-um-juiz-195854/app/folha/management/commands/carregar_competencias_pagas.py:85

## 0. Conferência do V2

A cópia m9 foi localizada em `/home/ronald/wt-codex-competencia-paga-um-juiz-195854`, com o HEAD `f309e69d1` indicado em `app/docs/RELATO.md:812`. Uso `m9/` como prefixo dessa árvore.

**Os dois impedimentos anteriores estão respondidos pelo V2, mas a implementação da carga revela um terceiro.**

1. **K1 — Confere para marcar e desfazer.** A exceção autoriza a aquisição de Empresa pelas portas da marca. Ambas adquirem uma única Empresa e prosseguem para a escrita da marca e sua trilha. `m9/app/folha/services/competencia_paga.py:101-144`.

2. **Pauta — Confere.** Restaurar o encerramento da rodada diante de cabeça existente elimina a corrida introduzida pela complementação incremental da m9. Os descobertos passam à lista do DP, conforme x_1. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-131`; `m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

### Impedimento 3 — A carga adquire várias Empresas na mesma transação

A exceção literal do V2 exige adquirir a Empresa da marca e nada depois dela. A carga da m9 funciona assim:

- O `handle` inteiro é atômico. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-62`.
- Adquire **todas as Empresas**, em ordem de PK, antes de calcular quais marcas precisam ser criadas. Uma segunda carga, sem nenhuma marca a criar, também adquire todas elas. `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36,85-97`.
- A reversão adquire todas as Empresas do manifesto antes de selecionar as marcas ainda ativas. Há RED que exige expressamente esse comportamento. `m9/app/folha/management/commands/carregar_competencias_pagas.py:113-128`; `m9/app/folha/tests/test_competencia_ja_paga.py:425-457`.

Fatiar a transação por Empresa altera outro contrato existente. O RED exige reversão integral do estoque quando falha a segunda escrita da trilha, tanto na aplicação quanto no desfazimento. `m9/app/folha/tests/test_competencia_ja_paga.py:459-491`.

Um ciclo novo causado pela carga ordenada está [nao verificado]. A divergência demonstrada é de **escopo literal**, conforme LEI-AKITA 9 e PRINCIPIO. `CLAUDE.md:26-27,162-169`.

O corte precisa decidir se a exceção compreende o conjunto ordenado de Empresas da carga, preservando sua atomicidade integral, ou se a própria atomicidade da carga será revista.

**PAREI no item 0, impedimento 3**, conforme a instrução de conferência do V2.

## 21/12 00:54 · sessao dd8a22b5aa83 · - · - · origem=Ronald (tmux)

**B4 e pauta conferem.** O V2 restaura a interrupção da rodada diante de cabeça existente, inclusive feita pelo DP, eliminando a complementação introduzida na m9. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-145`; `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

- Manter K10, fonte, ambas as marcas de cabeça e a identidade explícita `col<ID> - nome`. Eliminar `Count`, consulta por nome atual e fallback `chave=pessoa`. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:29-43,111-124,144-178`.
- Adaptar T8c para encaminhar 25/10 e 26/10 à lista DP, preservando integralmente a cabeça e filhas legadas. Segunda rodada idêntica. Cobrir nome reutilizado, renomeação, homônimo e texto legado coincidente com `col<ID>`. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:607-691`.
- Manter C11 corrente paga e conferência cadastral em leitura, preservando `agora` da main. `wt-m9/app/escala/services/cadastro_realidade.py:539-559,626-660,1121`; `app/escala/services/cadastro_realidade.py:573`.

A consulta enviada ao agente principal usa `tenant_command shell` com transação `READ ONLY`, K10, o predicado C11 e cobertura exclusivamente por ID explícito. Produz referências das legadas e pares descobertos `col<ID>/data` para âncoras já pautadas. `bin/sombra.sh:138,255-260`; `app/pautas/models.py:60-64,83-104`; `app/escala/services/cadastro_realidade.py:492-498,597-609`.

Terceiro impedimento na pauta [nao verificado]. Lista efetiva, cardinalidade e resultados dos testes [nao verificado]. [nao verificado]

## 21/12 00:53 · sessao c071e61d0a6c · - · - · origem=Ronald (tmux)

RESUMO: sem-sitio | proximo: registrar encerramento sem pouso da jan4 e manter a divida em fila | onde: app/docs/CORTES.md:922

## 1. Catraca viva

**30 sítios J — 14 no motor e 16 fora.** Censo executado em memória sobre 804 arquivos, com zero divergência entre código e inventário. `app/ponto/tests/test_contract_no_batida_date.py:391-410,430-437`

| Instrumento | Número na cópia |
|---|---:|
| `DIVIDA_DIA_DA_BATIDA` | 30 |
| Pareadores | 9 |
| Derivações de dia | 47 |
| Censo B1 | 44 |
| Censo B2 | 165 |

Referências dos dois instrumentos: `app/ponto/tests/test_contract_no_batida_date.py:410`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`.

Selos obrigatórios:

- `ContractNoBatidaDateTest.test_registro_por_sitio` — `app/ponto/tests/test_contract_no_batida_date.py:430-437`.
- `test_celula_vermelha_enquanto_houver_divida` — `app/ponto/tests/test_contract_no_batida_date.py:600-606`.
- `CatracaTurnoDoParTest.test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` — `app/core/tests/test_medida_turno_do_par.py:518-533`.

A célula turno/marcos permanece declarada vermelha, com o PRONTO global em aberto. `app/core/contratos_estruturais.py:225-231`, `app/docs/CORTES.md:790`

### 16 sítios fora do motor

| Nº | Sítio | Situação |
|---:|---|---|
| 1 | `app/chamados/services/disputa_emissao.py:810` | Guarda da entrada do órfão |
| 2 | `app/chamados/services/disputa_emissao.py:811` | Guarda da saída do órfão |
| 3 | `app/escala/utils.py:1969` | Jornada intermitente |
| 4 | `app/folha/export.py:518` | Presença em férias, gate do TXT |
| 5 | `app/ponto/calculador/nucleo.py:141` | Oráculo, fallback do par sem dia |
| 6 | `app/ponto/calculador/nucleo.py:241` | Oráculo, fallback da sequência |
| 7 | `app/ponto/janelas.py:96` | Tentado na jan1–jan3 |
| 8 | `app/ponto/propositor.py:364` | **D7 — jan4–jan6 — V3-BATERIA** |
| 9 | `app/ponto/services/cartorio.py:1437` | Piso da adesão |
| 10 | `app/ponto/services/credito_parcial.py:77` | Consumidor de períodos do motor |
| 11 | `app/ponto/services/dia_pago.py:132` | Consumidor de períodos do motor |
| 12 | `app/ponto/services/fechamento.py:253` | Seleção da fatia |
| 13 | `app/ponto/services/fechamento.py:1031` | Presença em dias órfãos |
| 14 | `app/ponto/services/fechamento.py:1077` | Dia do período órfão |
| 15 | `app/ponto/services/fechamento.py:1946` | `timezone.localtime(quando).date()` |
| 16 | `app/ponto/services/fechamento.py:1946` | `quando.date()` |

Inventário oficial e histórico das tentativas: `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251-258,314,320-345`, `app/docs/RELATO.md:3403-3415,852`, anexo `x_3_proximo.md:1-9`.

### 14 sítios do motor — zona !

Todos em `app/ponto/motor_calculo_v2.py`:

| Função | Sítios |
|---|---|
| `_periodos_pelo_marco` | :626, :734, :735 |
| `_dia_do_turno_do_par` | :1054 |
| `_previsto_do_dia` | :1399 |
| `_intervalo_descontado_no_dia` | :1485 |
| `_julgar_pontualidade` | :2306, :2346, :2371, :2451, :2453, :2463 |
| `calcular_mes` | :2663, :2691 |

O ! existente autoriza exclusivamente a troca dessas derivações pela leitura do juiz, sob as invariantes do corte e DIFF 10/11/12 antes do pouso. `app/ponto/tests/test_contract_no_batida_date.py:299-310`, `app/docs/CORTES.md:789-791,845,850-855`

### Destinos da jan4

- **V3-BATERIA:** D7 permanece como dívida viva na origem `app/ponto/propositor.py:364`. Anexo `x_3_proximo.md:1`.
- **ESMERIL:** custo de cargas e regressão do tripwire, conforme encerramento fornecido. O chokepoint está em `app/chamados/services/disputa_emissao.py:138-167`. Anexo `x_3_proximo.md:1-7`, `app/docs/BACKLOG.md:1935`.
- D1–D6 saíram do contrato anterior. São saldos de verificação, transação e cobertura tratados por seus respectivos destinos. `app/docs/RELATO.md:809,840,852`.

A baixa efetiva da jan4 na main permanece [nao verificado]. O censo da cópia ainda encontra D7.

## 2. ENTRADA-DE-OBRA e MENOS-E-MAIS

**Nenhum sítio demonstrou passar pela entrada com o dado disponível.** Aplicam-se a medida estratificada, a saída existente, a origem e a dependência de outras obras. `CLAUDE.md:175-180,233-238`, `app/docs/CORTES.md:752,759,863-865,922`

| Candidato | Motivo para segurar a construção |
|---|---|
| Disputa | Já consulta `turnos_do_colab`. O delta próprio das duas guardas civis e o custo da troca estão [nao verificado]. `app/chamados/services/disputa_emissao.py:786-812,875-882` |
| Grade | A derivação participa da jornada intermitente e tem leitores vivos. Impacto [nao verificado]. `app/escala/utils.py:1969,2252` |
| Férias | A derivação participa do gate do TXT. Impacto [nao verificado]. `app/folha/export.py:518,523-530,910` |
| Janelas | A guarda hoje verifica tanto o dia civil quanto o dia julgado. A tentativa jan1–jan3 encontrou bloqueio transacional. `app/ponto/janelas.py:87-104`, `app/docs/RELATO.md:1547,3415,852` |
| Cartório | Participa da decisão de adesão. Impacto [nao verificado]. `app/ponto/services/cartorio.py:1437,1749` |
| Crédito parcial | A mesma migração já consta como encerrada pela medida. Novo impacto [nao verificado]. `app/docs/BACKLOG.md:2373`, `app/ponto/services/credito_parcial.py:77` |
| DiaPago e fechamento | Participam da atribuição de períodos, rubricas ou competências. Delta funcional [nao verificado]. `app/ponto/services/dia_pago.py:109-132`, `app/ponto/services/fechamento.py:253,1031,1077,1935-1947` |

### Menor raio para eventual nova leitura

**`app/ponto/calculador/nucleo.py:141`**, fallback civil dos pares sem dia.

- **Já faz?** Os caminhos atuais de alimentação entregam o dia atribuído pelo mapa. A compatibilidade com pares de dois elementos continua expressamente implementada e testada. `app/ponto/calculador/alimentacao.py:91-103`, `app/ponto/calculador/nucleo.py:120-141`, `app/ponto/tests/test_calculador_regras.py:171,187`.
- **Quanto afeta?** Colaboradores, dias, minutos e TXT nas competências 10/11/12 [nao verificado].
- **Cabe na origem?** A troca seria localizada, porém a retirada da compatibilidade depende de comprovar seus consumidores. A função continua viva, inclusive no oráculo independente. `app/ponto/management/commands/e6_oraculo.py:163`, `app/ponto/calculador/alimentacao.py:518,522`.
- **MENOS-E-MAIS:** conservar a implementação até demonstrar o defeito e sua incidência. `CLAUDE.md:175-180`, `app/docs/LEIS.md:139`.

### D7 e o apetite consumido

O dado mais recente registra **6 dias de pertencimento e zero TXT**, seguido de três voltas para um teto de uma. Anexo `x_3_proximo.md:1-9`, `app/docs/RELATO.md:852`.

A última volta registra 230 consultas para teto 224 e um vermelho do tripwire. Anexo `x_3_proximo.md:3`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`.

**DECIDIDO PELA LEI ENTRADA-COM-APETITE-V2 (3)(5): encerrar a fatia sem pouso | contestável.** `app/docs/CORTES.md:922`

## 3. Saída simples e estado proposto

- **DP:** encaminhar os casos individualizados de CADASTRO/BATIDA, incluindo a lista residual de D3 prevista no contrato. Identidades e quantidade atualmente elegível [nao verificado]. `app/docs/RELATO.md:852`, `app/docs/LEIS.md:124`.
- **V3:** conservar os casos pela regra de D7. `app/docs/BACKLOG.md:1768`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-115`.
- **ESMERIL:** conservar os laudos das duas regressões no destino existente. `app/docs/BACKLOG.md:1935`, anexo `x_3_proximo.md:1`.
- **DIA:** **ABERTA POR DÍVIDA — SEM CONSTRUTOR — AGUARDA MEDIDA DE SÍTIO ELEGÍVEL.** Fatia jan4 encerrada. Catraca 30, PRONTO global pendente. `app/docs/CORTES.md:786-791,922`.

O brief de construção fica sem aplicação nesta entrada. Nova fatia depende de caso demonstrado e teto escrito próprio. `app/docs/CORTES.md:922`.

Nenhum arquivo criado, editado ou apagado. Identidade Git do HEAD da main, execução da suíte e reprodução em produção [nao verificado]. [nao verificado]

## 21/12 00:53 · sessao cdeaa7b02583 · - · - · origem=Ronald (tmux)

**2. Portão LU2-06**

- **Espinha: não está comprovada a conclusão exigida.** B2b permanece pendente (`app/docs/BACKLOG.md:842`), com apenas F0 pousado (`app/docs/BACKLOG.md:2498`). A guarda das perguntas vivas e a costura continuam consultando K6 (`app/chamados/models.py:416`, `app/chamados/services/fio.py:1058,1655`, `app/chamados/services/vigia_fio.py:853-861`). A correspondência histórica exata com `fio.py:815` está [nao verificado].
- **Destino dos chamados: não.** K10 recusa pagamentos externos e conta `paga_fora` (`wt-m9/app/chamados/services/cobranca_folha.py:62-72`), mas a prévia exclui esses chamados do envio sem expor o contador ou alterar seu estado (`app/chamados/views_cobrar.py:76-114`).
- **Medida real antes/depois: [nao verificado].** Os 1.134 chamados e 620 colaboradores são resultados de simulação (`app/docs/RELATO-ARQUIVO.md:45711`).

Ambas as pendências condicionam somente o pouso, conforme x_1 e `app/docs/CORTES.md:652`. A construção pode prosseguir.

## 21/12 00:53 · sessao 875927f91f54 · - · - · origem=Ronald (tmux)

**sem-sitio — nenhum sítio restante demonstrou passar pela entrada com o dado disponível.**

- **Propositor:** D7 é o candidato já tentado e encaminhado à bateria V3 pelo anexo x_1. `app/ponto/propositor.py:341-369`.
- **Órfão na virada:** já consulta o pareador canônico e conserva a guarda do cruzamento civil. O delta particular dessa guarda permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:786-812,875-882`.
- **Crédito parcial:** o leitor existe em `app/ponto/services/fechamento.py:1265`. A mesma migração foi encerrada sem obra pela medida histórica registrada no `app/docs/BACKLOG.md:2373`. Novo impacto [nao verificado].
- **Grade, férias, cartório:** funções vivas, com efeito potencial na grade, retenção do TXT e adesão. Seus deltas estão [nao verificado]. `app/escala/utils.py:1969,2252`, `app/folha/export.py:518,523-530,910`, `app/ponto/services/cartorio.py:1437,1749`.
- **Competência e fechamento:** a guarda verifica ambos os dias, civil e atribuído ao turno. As outras derivações entram na seleção de fatias, períodos órfãos e competências de recálculo. Impacto [nao verificado]. `app/ponto/janelas.py:97-104`, `app/ponto/services/fechamento.py:253,1031,1077,1935-1947`.
- **DiaPago:** o fallback documentado atua quando falta o mapa do período. A lavratura consome a função. Impacto [nao verificado]. `app/ponto/services/dia_pago.py:109-131,198,250,262,276`.

**Menor raio aparente para futura conferência:** o fallback de calendário em pares sem dia em `app/ponto/calculador/nucleo.py:141`. Os caminhos atuais fornecem o dia pelo mapa (`app/ponto/calculador/alimentacao.py:91-103`, `app/ponto/calculador/periodo.py:611-615,755`), mas a compatibilidade com tuplas de dois elementos segue expressamente documentada e testada. `app/ponto/calculador/nucleo.py:120-141`, `app/ponto/tests/test_calculador_regras.py:171,187`.

A L-111 permite apagar a função que perdeu o último chamador de produção. `minutos_do_oraculo` permanece viva, inclusive pelo ramo independente de sequência. `app/docs/LEIS.md:139`, `app/ponto/management/commands/e6_oraculo.py:163`, `app/ponto/management/commands/diff_calculador.py:448`, `app/ponto/calculador/alimentacao.py:518,522`. Nenhuma deleção integral foi justificada. Incidência do fallback e autorização para remover a compatibilidade [nao verificado].

A obra deve ficar sem nova fatia construtora, com dívida pendente e retomada condicionada a caso e impacto demonstrados. `app/docs/CORTES.md:788-791,922`.

_6025 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
