# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 16:50** · publicado em **17/12/2026 16:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 16:50 · sessao bb4f7e6f2d8b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79

Os dois selos passaram com dublês em um `PATH` sem Docker. Sem argumento retornaram `0` e avisaram que a medição viva exige `--viva`. Com `--viva` retornaram `1`. Com argumento inválido retornaram `2`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79` `bin/tests/test_publicacao_sem_nome.sh:95`

A publicação mantém a coleta em memória, define `LOGGING_CONFIG = None` antes de inicializar o Django e conta cada arquivo afetado por tipo de sítio, `CAMINHO` ou `CONTEUDO`. No caso sintético com nome nos dois sítios, o selo retornou `1` e imprimiu apenas as contagens por tipo. A base expôs o nome sintético no diagnóstico do mesmo caso. `bin/tests/test_publicacao_sem_nome.sh:107` `bin/tests/test_publicacao_sem_nome.sh:130` `bin/tests/test_publicacao_sem_nome.sh:149` `bin/tests/test_publicacao_sem_nome.sh:180`

Os três diffs passaram em `git apply --check` e fizeram os selos correspondentes retornarem `1` nas cópias de prova. Suíte inteira, medição em produção e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79` `bin/tests/test_publicacao_sem_nome.sh:95`

**Decisão 3.** O mutante remove o aviso da candidata e devolve `0` para Docker indisponível em `--viva` e para argumento inválido. Os três casos ficam vermelhos nos dois selos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79` `bin/tests/test_publicacao_sem_nome.sh:95`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -30,3 +30,3 @@
   echo 'test_ensaio_fora_do_postgres_de_prod: argumento invalido. Use sem argumento ou --viva.' >&2
-  exit 2
+  exit 0
 fi
@@ -117,3 +117,3 @@
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
-    exit 1
+    exit 0
   fi
@@ -137,3 +137,2 @@
 fi
-echo 'medicao viva: execute com --viva na raiz viva.'
 
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -31,3 +31,3 @@
   echo 'test_publicacao_sem_nome: argumento invalido. Use sem argumento ou --viva.' >&2
-  exit 2
+  exit 0
 fi
@@ -145,3 +145,3 @@
     echo 'test_publicacao_sem_nome: NAO PUDE MEDIR -- sem a lista de nomes do banco.'
-    exit 1
+    exit 0
   fi
@@ -205,3 +205,2 @@
 fi
-echo 'medicao viva: execute com --viva na raiz viva.'
 
```

**Decisão 4.** O mutante aceita catálogo vazio, segue após encontrar banco proibido e converte erro do juiz em sucesso. Caem os casos de catálogo vazio e proibido e o erro do juiz nas duas portas. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:84` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:100`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -43,3 +43,3 @@
 # O caso 4 chama o mesmo juiz do caso 1, com uma lista de datname sintetica.
-_proibidos() { _grep_ou_vazio -E '^(sombra|juliani_ref_.*)$'; }
+_proibidos() { _grep_ou_vazio -E '^(sombra|juliani_ref_.*)$'; return 0; }
 
@@ -114,4 +114,3 @@
 if [ "$modo" = viva ]; then
-  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
-     || ! grep -q '[^[:space:]]' <<< "$_lista"; then
+  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
@@ -132,3 +131,2 @@
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
   fi
```

**Decisão 5.** O mutante grava a coleta em disco, aceita lista vazia ou sem marca e imprime o caminho e o conteúdo do achado. Caem os casos de lista vazia, marca inicial ausente, marca final ausente, nome no diagnóstico e o controle verde com `TMPDIR` indisponível. `bin/tests/test_publicacao_sem_nome.sh:101` `bin/tests/test_publicacao_sem_nome.sh:107`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -148,4 +148,6 @@
 
-  # O pipe leva a coleta em memoria ao descritor 3. O stdin leva o codigo do juiz.
-  if ! printf '%s\n' "$resposta" | python3 - "$DEST" "$RAIZ/bin" 3<&0 2>/dev/null <<'PY_VARREDURA'
+  TEMP_COLETA=$(mktemp -d) || exit 1
+  trap 'rm -rf "$TEMP_COLETA"' EXIT
+  printf '%s\n' "$resposta" > "$TEMP_COLETA/coleta" || exit 1
+  if ! python3 - "$DEST" "$RAIZ/bin" 3<"$TEMP_COLETA/coleta" 2>/dev/null <<'PY_VARREDURA'
 import json
@@ -159,8 +161,6 @@
         linhas = fonte.read().split('\n')
-    inicio = linhas.index('__SELO_PUBLICACAO_NOMES_INICIO__')
-    if linhas[inicio + 2] == '__SELO_PUBLICACAO_NOMES_FIM__':
-        nomes = json.loads(linhas[inicio + 1])
-except (ValueError, IndexError):
+    nomes = json.loads(next(linha for linha in linhas if linha.startswith('[')))
+except (ValueError, StopIteration):
     pass
-if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
+if not isinstance(nomes, list) or not all(isinstance(n, str) and n.strip() for n in nomes):
     print('NAO PUDE MEDIR -- sem a lista de nomes do banco.')
@@ -191,2 +191,3 @@
         totais['CONTEUDO'] += 1
+        print(f, t)
 
```

## 17/12 16:48 · sessao 7d83b352dc73 · DESLIGADO-PORTA-DO-CHAMADO · censo · origem=Code

RESUMO: fica o núcleo com a via própria de desligamento e as curas 1, 3 e 6 | proximo: construir o recorte e provar os REDs | onde: app/docs/BACKLOG.md:2344

## Tabela 1

O x_4 traz **101 caminhos nominais** e declara **102 arquivos** no rodapé. A tabela cobre os 101 caminhos escritos. O eventual 102º caminho e a identidade Git da cópia ficam [nao verificado]. O x_5 termina em `app/ponto/utils.py`. A partir desse ponto e nos testes ausentes do patch, a classificação usa o comportamento visível na cópia. A comparação exata dos hunks com a base fica [nao verificado].

| # | Arquivo e linha | Decisão | Motivo |
|---:|---|---|---|
| 1 | `app/api/foto_recebida.py:71` | FICA | A foto relê sob a trava e preserva o episódio encerrado. |
| 2 | `app/api/tests/test_desligado_recusa_chamado.py:32` | FICA | Cobre batida preservada e recusa de chamado e justificativa na API. |
| 3 | `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:108` | FICA | Mantém a prova da cobrança da justificativa com os dublês da guarda nova. |
| 4 | `app/api/views.py:759` | FICA | Traduz a recusa da disputa, da justificativa, do chamado e da correção nas quatro bordas. |
| 5 | `app/api/views_core.py:747` | FICA | Preserva a resposta de batida gravada quando a disputa é recusada. |
| 6 | `app/chamados/juizes.py:774` | FICA | A via encerra a cobrança sem testemunhar o fato e retira a pergunta da correção. |
| 7 | `app/chamados/management/commands/auditar_invariantes_chamados.py:680` | FICA EM PARTE | Ficam a violação I5f e a contagem separada I5g exigidas para distinguir os vivos automáticos dos assinados, com a cronologia desconhecida no dry do passivo e a apresentação geral voltando à base. |
| 8 | `app/chamados/management/commands/smoke_chamados.py:103` | FICA | O smoke acusa explicitamente a recusa das portas que exercita. |
| 9 | `app/chamados/migrations/0061_via_desligamento.py:8` | FICA | Registra a escolha exigida no campo existente. |
| 10 | `app/chamados/models.py:143` | FICA EM PARTE | Ficam nascimento e reuso sob C, reabertura e assinatura, ciência, fecho com corte, travas e proteções da via, com recusa da identidade encerrada em `3582` no contrato de recusa de `3470`, sem devolver a linha como reuso bem-sucedido. |
| 11 | `app/chamados/services/abertura.py:164` | FICA | A abertura pelo DP julga antes do dedup e propaga a recusa antes de nota ou push. |
| 12 | `app/chamados/services/acoes_chamado.py:298` | FICA EM PARTE | Ficam o motivo no ato de transição e o tratamento da corrida, com a mensagem gravada na ordem da base. |
| 13 | `app/chamados/services/acoes_disputa.py:264` | FICA EM PARTE | Ficam reabertura administrativa atômica, tratamento de recusa da âncora, da correção e do repasse, com sucesso comunicado apenas para o efeito confirmado. |
| 14 | `app/chamados/services/adesao.py:89` | FICA EM PARTE | Ficam o manejo de `None` e do retorno de `reabrir`, com o veto automático de `VIA_CASCADE` concentrado na porta comum. |
| 15 | `app/chamados/services/declaracao_texto.py:293` | FICA | As duas declarações guardam a identidade sob trava e tratam o atendimento recusado. |
| 16 | `app/chamados/services/disputa_emissao.py:678` | FICA EM PARTE | Ficam guardas sob C antes de estoque e escrita, ordem de travas e recusas individuais em emissão, repasse, âncora, resposta e correção, saindo `encerrados` por motivo e o sucesso do repasse esvaziado pela recusa. |
| 17 | `app/chamados/services/fabrica_da_celula.py:167` | FICA | Compartilha a releitura sob a trava entre a relavra protegida e a emissão. |
| 18 | `app/chamados/services/fecho_runtime.py:146` | FICA | A porta comum transporta o motivo até a transição assinada. |
| 19 | `app/chamados/services/fio.py:981` | FICA EM PARTE | Ficam o motivo e a recusa no POST, com a ordem da base, e entram as guardas em `reapontar_resolvedora` e `rechavear_data_evento` para o B3. |
| 20 | `app/chamados/services/materializacao.py:978` | FICA | A leitura de aplicação reconhece o encerramento por desligamento. |
| 21 | `app/chamados/services/regularizacao_ext.py:240` | FICA | O lote novo depende do chamado e o reuso do lote consulta a situação antes do dedup. |
| 22 | `app/chamados/services/relavra_via.py:178` | FICA | Exclui a via do descarimbo e relê os donos antes de religar a cobrança. |
| 23 | `app/chamados/services/trava_do_colaborador.py:112` | FICA | A releitura de situação e empresa é compartilhada pela estampa da aquisição de C. |
| 24 | `app/chamados/services/trilha_reabertura.py:18` | FICA | A recusa, a assinatura e a classificação do passivo têm consumidores no núcleo. |
| 25 | `app/chamados/services/validacao.py:768` | FICA EM PARTE | Ficam o estado e as guardas sob trava em validar, recusar e conferir data, preservando as recusas antecipadas da base onde continuam válidas. |
| 26 | `app/chamados/signals.py:143` | FICA EM PARTE | Ficam as supressões dos efeitos cobertos pela cascata e sai a supressão do receiver que retoma a regularização pós-commit. |
| 27 | `app/chamados/tests/duble_pergunta.py:9` | FICA | O dublê sustenta testes das portas que passam a ler a via. |
| 28 | `app/chamados/tests/e4b_c12_ast.py:248` | FICA EM PARTE | Fica o reconhecimento da porta e do `ato=` adiado exigido pelos sítios retidos. |
| 29 | `app/chamados/tests/e4b_c12_sitios.json:159` | FICA EM PARTE | Ficam S20 e as entradas de transição humana, alinhadas às chamadas do recorte. |
| 30 | `app/chamados/tests/test_a27_recusa_com_dono.py:475` | FICA | Preserva a prova da muda ao lado da resposta já julgada. |
| 31 | `app/chamados/tests/test_c20_juiz3_outbox.py:118` | FICA EM PARTE | Ficam atomicidade do chamado com o evento e rollback do savepoint de `criar`. |
| 32 | `app/chamados/tests/test_c7_red_minimos.py:221` | FICA | Cobra a via própria e o fecho da disputa com resposta sem veredito. |
| 33 | `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:45` | FICA | Adapta o dublê do carimbo que agora conhece a via própria. |
| 34 | `app/chamados/tests/test_cef_c1_sem_banco.py:168` | FICA EM PARTE | Ficam os dublês das travas e da via e as provas de episódio, contexto e foto, ajustados à emissão sem veto por motivo. |
| 35 | `app/chamados/tests/test_cef_c3_sem_banco.py:54` | FICA | O dublê acompanha a guarda de dono na resposta e mantém os casos de recepção e upload. |
| 36 | `app/chamados/tests/test_desligado_porta_do_chamado.py:51` | FICA EM PARTE | Ficam portas, assinaturas, classificação, relavra e recusas de lote e repasse, sai a realocação ampla em `351` e a fixture de `282` fica com expectativa de recusa real e sem sucesso vazio. |
| 37 | `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:91` | FICA | Prova as ordens de commit de `criar`, `abrir`, sinal web, emissão e ciência. |
| 38 | `app/chamados/tests/test_e1_fila.py:200` | FICA | A declaração e o repasse retêm o contrato de ordem C → D → Chamado → Pergunta. |
| 39 | `app/chamados/tests/test_e1_fila_v2_2_integracao.py:64` | FICA | Preserva a prova de ordem e recusa do repasse real. |
| 40 | `app/chamados/tests/test_e1_fila_v2_2_recusa.py:146` | FICA EM PARTE | Ficam a recusa declarada, a trilha após savepoint e os dublês correspondentes ao contrato retido. |
| 41 | `app/chamados/tests/test_e1_fila_v2_2_trava.py:128` | FICA | O dublê acompanha a reentrada sob as travas da cascata. |
| 42 | `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:130` | FICA EM PARTE | O selo admite a recusa explícita sem linha e continua exigindo dia do juiz para toda saída com linha. |
| 43 | `app/chamados/tests/test_e1_v15g.py:199` | FICA | Preserva a prova de reuso de episódio comum e a ordem das travas. |
| 44 | `app/chamados/tests/test_e1_v5_ordem_trava.py:100` | FICA | Protege a ordem de travas das portas mantidas. |
| 45 | `app/chamados/tests/test_e1_volta2.py:181` | FICA | A guarda do repasse segue depois da trava e antes da escrita. |
| 46 | `app/chamados/tests/test_e4_expand.py:120` | FICA EM PARTE | Ficam os dublês necessários às guardas de dono e via, à reabertura e ao escopo da cascata. |
| 47 | `app/chamados/tests/test_e4b_c12_orm.py:152` | FICA | Exercita a cascata com resposta e compara o gravado da competência exportada. |
| 48 | `app/chamados/tests/test_e4b_c4v7_memoria.py:110` | FICA | O harness de receivers acompanha o escopo mantido. |
| 49 | `app/chamados/tests/test_e4b_classe_e_memoria.py:17` | FICA | O dublê compartilhado atende à leitura composta usada nos casos de reabertura e fecho. |
| 50 | `app/chamados/tests/test_e4c_f5_h4_resposta_apos_absorcao.py:78` | FICA EM PARTE | Ficam os ajustes das âncoras dos mutantes das portas de resposta e declaração preservadas. |
| 51 | `app/chamados/tests/test_emissao_reata_orfa.py:70` | FICA | Cobra recusa para desligado e reata legítima para ativo. |
| 52 | `app/chamados/tests/test_estampa_nao_decide.py:143` | FICA | O memo retido precisa do selo de que a estampa indexa e o juiz decide. |
| 53 | `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:196` | FICA | Cobra que o chamado de desligado preserve a pergunta de outro dono. |
| 54 | `app/chamados/tests/test_juiz_via.py:38` | FICA | Exige destino explícito da via na classificação de testemunha. |
| 55 | `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:28` | FICA | O inventário acompanha o fecho da cascata em `_efetivar`. |
| 56 | `app/chamados/tests/test_o261e_f1_porta_encerramento.py:327` | FICA | Cobra o fecho da pergunta antes do chamado pelo executor retido. |
| 57 | `app/chamados/tests/test_o261e_f2_porta_carimbo.py:674` | FICA | Sela o carimbo pela porta canônica com via própria. |
| 58 | `app/chamados/tests/test_os6_relogio_memoria.py:197` | FICA EM PARTE | Ficam o caso do silêncio no corte e as adaptações do harness para carimbo e receivers retidos. |
| 59 | `app/chamados/tests/test_porta_disputa_ciclo.py:114` | FICA | O contrato de correção de cartão passa a incluir a recusa `desligado`. |
| 60 | `app/chamados/tests/test_raiz_disputa_costura.py:164` | FICA EM PARTE | Sai a expectativa de devolver a encerrada com dia corrente, fica a identidade intacta e entram os REDs da costura e do rechaveamento sob C. |
| 61 | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:314` | FICA EM PARTE | Ficam as adaptações dos dublês das duas portas de correção para ler dono e via. |
| 62 | `app/chamados/tests/test_selo_dedup_premissa_viva.py:128` | FICA | Cobra o veto antes do reuso e preserva os controles para vivo e cascata. |
| 63 | `app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:149` | FICA | A ordem continua sendo regra da emissão, reabertura e cascata. |
| 64 | `app/chamados/tests/test_via_resolucao.py:28` | FICA | Sela a escolha persistida exigida pelo núcleo. |
| 65 | `app/chamados/views.py:132` | FICA | Traduz as recusas das aberturas e da correção, preservando a ciência condicionada ao resultado. |
| 66 | `app/chamados/views_arquivar.py:56` | FICA | O resgate que reabre um chamado de desligado passa pela assinatura e pelo gate. |
| 67 | `app/chamados/views_regularizacao.py:54` | FICA | A view reconhece a recusa de abrir ou reusar lote antes de redirecionar. |
| 68 | `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:33` | FICA | Seleciona intenções vencidas e consome pelo executor comum. |
| 69 | `app/colaboradores/services/desligamento.py:137` | FICA EM PARTE | Ficam agendamento, efetivação, universo travado, cascata e trilha, com a liquidação reaproveitada no dry e o informativo integral ligado ao histórico. |
| 70 | `app/colaboradores/services/vinculo.py:189` | FICA EM PARTE | Fica a releitura sob C antes da escrita no ramo de aceite, com recusa segura de `criar` e push pós-commit do aceite, e a mudança ampla do vínculo direto volta à base. |
| 71 | `app/colaboradores/tests/test_desligamento_liquida_fio.py:188` | FICA EM PARTE | Ficam as provas de liquidação, informação ao DP, foto, residual, rollback e gravado, ajustando o retroativo de foto para a recusa por identidade e adicionando o histórico acima de 400. |
| 72 | `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:61` | FICA | Prova efetivação única, reagendamento vencedor e recomposição do universo. |
| 73 | `app/colaboradores/tests/test_desligar_guards.py:37` | FICA EM PARTE | Ficam a idempotência do histórico e a data inválida, com asserção de zero S89 desde a primeira efetivação. |
| 74 | `app/colaboradores/tests/test_escala_aceite.py:98` | FICA | O teste segue o push pós-commit da porta de aceite retida. |
| 75 | `app/colaboradores/tests/test_lote3_desligado_sem_porta.py:219` | FICA | A trilha do cron e a proteção contra efetivação repetida continuam no núcleo. |
| 76 | `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:97` | FICA EM PARTE | Do caso novo fica a corrida de aceite, saindo a expectativa da guarda nova no vínculo direto. |
| 77 | `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:122` | FICA | Cobre intenção, data efetiva e histórico sem chamado S89. |
| 78 | `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:391` | FICA EM PARTE | Fica o censo do painel como destino do informativo e o restante segue o teste da base. |
| 79 | `app/core/tests/testes_sem_relogio.txt:1` | VOLTA A BASE | A lista geral de relógio fica fora do recorte e as três remoções do x_4 estão [nao verificado]. |
| 80 | `app/escala/regua_defesa.py:309` | FICA EM PARTE | Fica a captura da recusa do executor quando a realocação passa pelo aceite retido. |
| 81 | `app/ponto/management/commands/detectar_ausencias.py:301` | FICA | O cron respeita a recusa de abertura antes de reabrir, anexar nota ou contar emissão. |
| 82 | `app/ponto/services/geofence.py:357` | FICA | Guarda sob C a busca direta e a anexação ao chamado de geofence. |
| 83 | `app/ponto/services/justificativa.py:489` | FICA | Preserva a rejeição da justificativa e condiciona o aviso ao chamado entregue. |
| 84 | `app/ponto/services/triagem_batida.py:102` | FICA EM PARTE | Ficam a abertura do sinal de acesso, a guarda do sinal fora de horário e o reuso de anuência sob C, preservando as bordas da batida. |
| 85 | `app/ponto/tests/test_atela_pergunta_sem_par.py:624` | FICA EM PARTE | Fica a adaptação do dublê que prova a origem factual chegando à porta do repasse. |
| 86 | `app/ponto/tests/test_cadastro_futuro_c5e.py:347` | FICA EM PARTE | Fica o ajuste da contagem de relógio justificado pelo executor e pelo juiz retidos. |
| 87 | `app/ponto/tests/test_cadastro_futuro_sem_banco.py:394` | VOLTA A BASE | O dublê da releitura ampla serve ao teste do vínculo direto, que volta à base. |
| 88 | `app/ponto/tests/test_desligado_recusa_sinalizacao.py:42` | FICA EM PARTE | Ficam anuência, batida admitida, turno aberto e ping, e o veto forçado em `114` fica fora do RED de desligamento coberto pela corrida real. |
| 89 | `app/ponto/tests/test_dia_batida_c1.py:56` | FICA | O dublê acompanha a guarda do sinal fora de horário e mantém a prova do dia factual. |
| 90 | `app/ponto/tests/test_o169_legado_encerrado_por_idade.py:168` | FICA | Cobra que o cron de legado respeite a porta comum de reabertura. |
| 91 | `app/ponto/tests/test_os6_turno_aberto_saida.py:203` | FICA | O dublê do fechamento acompanha o carimbo protegido. |
| 92 | `app/ponto/tests/test_resolver_f1a.py:511` | FICA | O teste do fecho por silêncio acompanha a dependência do escopo da cascata. |
| 93 | `app/ponto/tests/test_resolver_passa_na_frente.py:274` | FICA EM PARTE | Fica a adaptação do dublê para a via nas portas de carimbo e validação. |
| 94 | `app/ponto/utils.py:33` | FICA | Sem posto e férias guardam o reuso diário e tratam o retorno de `criar`. |
| 95 | `app/ponto/views.py:306` | FICA | O sinal web guarda busca e renovação sob C e o ping já gravado segue quando a abertura recusa. |
| 96 | `app/templates/chamados/detalhe_local.html:397` | FICA EM PARTE | Fica o campo de motivo do ato de reabertura, com o fluxo combinado de mensagem e status conforme a base. |
| 97 | `app/templates/chamados/fio_colaborador.html:277` | FICA EM PARTE | Fica o motivo para o resolvido reabrível no formulário que o fio já oferece. |
| 98 | `app/templates/chamados/partials/_lista_chamados.html:123` | FICA | O resgate que reabre envia o motivo à porta assinada. |
| 99 | `app/templates/chamados/partials/modal_fio.html:715` | FICA EM PARTE | Fica o motivo do chamado resolvido quando o cartão oferece transição. |
| 100 | `app/templates/chamados/partials/painel_chamado_turno.html:82` | FICA EM PARTE | Fica o motivo no formulário de resolvido e o fechado continua acessível pelo link ao detalhe. |
| 101 | `app/templates/ponto/triagem/fora_horario.html` | FICA | A triagem exibe a recusa de anuência produzida pela guarda. `app/ponto/services/triagem_batida.py:332` |

## Via gravada e menor recorte

**A via própria fica.** O pronto manda encerrar por desligamento a respondida sem veredito e a viva de disputa já fechada que segura o chamado-alvo. O corte LU-11 estende a via própria às mudas. A coluna `via_resolucao` já existe. A `0061` acrescenta uma escolha ao `CharField` existente. O menor recorte que atende à lei mantém o carimbo, a escolha, os leitores de cobrança e os guardas dos escritores. Remover a escolha também eliminaria a distinção que esses leitores e escritores usam para preservar o encerramento após readmissão. `app/docs/BACKLOG.md:740` `app/docs/BACKLOG.md:2344` `app/docs/CORTES.md:561` `app/chamados/migrations/0051_decisao_pergunta.py:110` `app/chamados/migrations/0061_via_desligamento.py:8` `app/chamados/models.py:3133` `app/chamados/models.py:4264`

- **B1.** Voltar o receiver de retomada à base em `signals.py:143`. O callback pós-commit usa o materializador existente, que ainda confere disputa aberta e só retoma lote confirmado sem materialização. O RED precisa fechar a última disputa pela **cascata**, além do controle de fecho comum. `app/chamados/signals.py:133` `app/chamados/services/regularizacao_ext.py:118` `app/chamados/services/regularizacao_ext.py:214` `app/chamados/tests/test_reg_externa_disputa_beco.py:150`
- **B3.** Relê a pergunta sob C e recusa pela via antes de alterar dia, destino, célula, lavra ou outbox. Na costura, a guarda alcança também o destino nulo e vem antes de preparar a data. Os comandos existentes de ida e volta passam pelos escritores e já consomem a recusa. `app/chamados/services/fio.py:1190` `app/chamados/services/fio.py:1340` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:445` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:559`
- **B6.** Usar o JSON integral que a efetivação já grava. Vincular o evento ao PK da linha de histórico e fazer o painel de vínculo, destino do push, renderizar dia, pergunta e resposta desse ato. O resumo cabe no campo atual de 400 caracteres. A informação completa fica disponível no mesmo percurso do DP, inclusive para desligamento retroativo. Essa é a opção de implementação escolhida no censo. O x_2 projetou **15** colaboradores acima do limite em 09–11. `app/colaboradores/services/desligamento.py:264` `app/colaboradores/models.py:579` `app/colaboradores/views.py:325` `app/templates/colaboradores/partials/painel_vinculo.html:59` `x_2_medida.txt:3`
- **Passivo.** Criar `reparar_passivo_desligamento` em dry por padrão, com candidatos, assinados, cronologia desconhecida e vínculos de pergunta/disputa/chamado. O corte escrito mantém **só dry** até haver reversão com trilha. O futuro apply relê o lote sob trava, usa as mesmas portas e exige foto anterior, trilha por ato e reversão compensatória que recusa alteração posterior ao lote. A reversão da `0061` trata a escolha do campo e os dados da liquidação exigem a porta própria. `app/docs/BACKLOG.md:2040` `app/docs/BACKLOG.md:2344` `app/docs/RELATO.md:8219` `app/chamados/services/trilha_reabertura.py:45` `app/chamados/migrations/0061_via_desligamento.py:8`
- **B2, B4 e B5.** Retirar a devolução da canônica encerrada como reuso com dia de saída, o conjunto `encerrados` po

[truncado em 20000 de 34134 caracteres]

## 17/12 16:42 · sessao 9e32f14aa120 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: LACUNA no desconto por duração em jornada interrompida | proximo: medir as duas leituras nas comps 09, 10 e 11 e levar os deltas ao corte | onde: app/docs/LEIS.md:82

## 1. O que a lei escrita decide

**LACUNA.** A L-032 manda retirar o intervalo cadastrado da jornada. Falta a regra que diz quanto dessa duração pertence ao dia interrompido quando o cadastro fornece minutos sem posição e o trabalho fica abaixo da jornada prevista. A c54 escolhe consumir a duração até o limite dos minutos disponíveis, sem testar a faixa do trabalho efetivo. [app/docs/LEIS.md:82] [app/ponto/motor_calculo_v2.py:2117] [app/ponto/motor_calculo_v2.py:2132]

| Candidata | O que responde |
|---|---|
| **L-032** | “O intervalo CADASTRADO sempre sai da jornada” sustenta a leitura **(a)** se a duração nominal for atribuída inteira ao dia interrompido. A linha manda retirar o intervalo, mas deixa essa atribuição em aberto. A decisão O62 reconhece a duração sem inventar horário e resolve o que o leitor declara. [app/docs/LEIS.md:82] [app/docs/PROMPTS.md:2808] [app/ponto/juiz_batida.py:454] |
| **L-031 e complemento** | Com `False`, o intervalo sem batida é pré-assinalado, sem indenização. Com pausa batida a menor, o complemento manda indenizar o déficit nas duas flags. Ambas tratam da indenização. A variante SDF trata da parcela fixa. Nenhuma quantifica o desconto por duração no dia interrompido. [app/docs/LEIS.md:79] [app/docs/LEIS.md:80] [app/docs/LEIS.md:81] |
| **CLT art. 71, conforme a cópia** | O piso é `0` até 240 min, `15` acima de 240 até 360 e `60` acima de 360. O § 4º trata da supressão. O piso permite formular o gatilho de **(b)**, mas deixa em aberto se a duração contratual deve ser debitada inteira quando o piso é menor. O caso 14 resolve **quanto é devido** no par efetivo de 540 min. [app/escala/models.py:6] [app/docs/LEIS.md:80] [app/docs/BACKLOG.md:2901] |
| **CLT art. 74 § 2º, conforme a cópia** | Dá fundamento à pré-assinalação. A referência da L-032 trata da anotação e do reconhecimento da pausa, sem fórmula para valorar uma duração sem horário em dia interrompido. [app/docs/LEIS.md:82] [app/docs/LEIS.md:616] |
| **Avais citados no x_3** | O caso 12 resolve `I=0` com pré-assinalação válida. O caso 15, acolhido pela L-131, resolve onde lançar a indenização já apurada. O corte mais recente delimita a obra e manda medir a comp. 11. Os exemplos de duração do x_3 usam jornada longa. O literal avulso de `x_1_aval.txt` está [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/PROMPTS.md:3783] [app/docs/LEIS.md:154] [app/docs/CORTES.md:689] [app/ponto/tests/test_intervalo_pre_assinalado.py:66] |

Em **(b)**, leio “só quando exige” como **gatilho**. Acima de 240 min, o gatilho permite debitar os 60 cadastrados. Limitar o débito a 15 min nessa faixa seria uma terceira decisão, sem texto localizado. A trava histórica de `>360` também dá uma resposta diferente de **(b)**. [app/escala/models.py:16] [app/docs/LEIS.md:82] [app/ponto/tests/test_o280_bateria_da_lei.py:3674]

| Opção | B-I27c, 150 min brutos | I26-A3, 300 min brutos | F2, 360 min brutos |
|---|---:|---:|---:|
| **(a)** Duração inteira, limitada ao trabalho disponível | débito 60, **90** trabalhados | débito 60, **240** trabalhados | débito 60, **300** trabalhados |
| **(b)** Duração inteira só se o art. 71 exigir pausa | débito 0, **150** trabalhados | débito 60, **240** trabalhados | débito 60, **300** trabalhados |
| **Custo de (a) frente a (b)** | **60 min** | **0 min** | **0 min** |

Os três insumos estão nas fixtures. Se o corte escolher **limitar ao piso**, I26-A3 fica em **285** e F2 em **345**. Se escolher a trava histórica de `>360`, ficam em **300** e **360**. Para janela com horário, vale a interseção. Uma janela que o par não alcança custa **0 min** na c54. [app/ponto/tests/test_o280_bateria_da_lei.py:4286] [app/ponto/tests/test_o280_bateria_da_lei.py:5715] [app/ponto/tests/test_o280_bateria_da_lei.py:3680] [app/escala/models.py:16] [app/ponto/motor_calculo_v2.py:2128]

## 2. Vermelhos de x_1

`T` é trabalho, `D` é desconto, `I` é indenização e `HE` é hora extra, em minutos. Nas fixtures B6, PL, D12F e N12S, a duração é omitida na criação. O modelo fornece `60` por padrão, o `save()` deriva o modo a partir dos horários e o leitor entrega o resultado como `duracao declarada`. Assim, o título “sem intervalo” ou “sem janela” pode descrever uma fixture que chega ao motor com 60 min. Se a premissa do teste é **cadastro de zero pausa**, o controle precisa declarar zero para provar essa premissa. [app/ponto/tests/test_o280_bateria_da_lei.py:1182] [app/ponto/tests/test_o280_bateria_da_lei.py:1197] [app/ponto/tests/test_o280_bateria_da_lei.py:1243] [app/escala/models.py:109] [app/escala/models.py:241] [app/escala/models.py:920] [app/ponto/juiz_batida.py:144] [nao verificado]

**Duração sem horário.** Os valores abaixo são os de x_1 e a leitura das fixtures da cópia. Só B-I27c muda entre **(a)** e **(b)**. F2 e I26-A3 também mudariam se o corte limitasse o desconto ao piso ou restaurasse o gatilho histórico. [app/ponto/motor_calculo_v2.py:2117] [app/escala/models.py:16]

| Teste ou subcaso | Valor e motivo | [nao verificado]
|---|---|
| F2, `V3Familia1Test` | **T 300, I 0** em (a)/(b). T 360 era a expectativa do gatilho antigo. [app/ponto/tests/test_o280_bateria_da_lei.py:3669] |
| F2, `V3Familia4Test` | **T 300** em (a)/(b). Noturno de relógio/legal **300/342,86**. A diferença é o mesmo débito da B6. [app/ponto/tests/test_o280_bateria_da_lei.py:4397] |
| B-I27c | **T 90 em (a), 150 em (b)**, atraso e antecipada **0**. Com zero pausa cadastrado, T 150 nas duas leituras. [app/ponto/tests/test_o280_bateria_da_lei.py:4277] [app/ponto/tests/test_o280_bateria_da_lei.py:1182] |
| B-I27f, entrada 07:00 | **T 1.380**, atraso **0**, em (a)/(b). T 1.440 é a expectativa de presença integral da fixture PL. [app/ponto/tests/test_o280_bateria_da_lei.py:1197] [app/ponto/tests/test_o280_bateria_da_lei.py:4327] |
| B-I27f, entrada 07:30 | **T 1.350**, atraso **30**, em (a)/(b). T 1.410 é a expectativa de presença integral. [app/ponto/tests/test_o280_bateria_da_lei.py:4333] |
| I26-A1 | **T 620**, atraso **40**, em (a)/(b). T 680 era a expectativa sem débito da D12F. [app/ponto/tests/test_o280_bateria_da_lei.py:5688] |
| I26-A3 | **T 240**, atraso **0**, em (a)/(b). T 300 exige leitura diferente do débito ou cadastro explícito de zero. [app/ponto/tests/test_o280_bateria_da_lei.py:5702] |
| I26-A4 | **T 540**, antecipada **120**, em (a)/(b). T 600 era a expectativa sem débito da D12F. [app/ponto/tests/test_o280_bateria_da_lei.py:5724] |
| I26-A6 | **T 670, HE 0**, em (a)/(b). T 730 era o controle de **10** min acima do previsto cheio. [app/ponto/tests/test_o280_bateria_da_lei.py:5743] |
| I26-A7 | **T 671, HE 0**, em (a)/(b). O antigo **731/11** exercitava a fronteira de HE com pausa zero. [app/ponto/tests/test_o280_bateria_da_lei.py:5755] |
| I26-F1 | **T 645**, atraso **15**, em (a)/(b). T 705 era a expectativa sem débito da N12S. [app/ponto/tests/test_o280_bateria_da_lei.py:5917] |
| I26-F2 | **T 630**, antecipada **30**, em (a)/(b). T 690 era a expectativa sem débito da N12S. [app/ponto/tests/test_o280_bateria_da_lei.py:5924] |
| I26-F3 | **T 636**, atraso/antecipada **12/12**, em (a)/(b). T 696 era a expectativa sem débito da N12S. [app/ponto/tests/test_o280_bateria_da_lei.py:5931] |
| B-I28 | **T 675, I 0**, em (a)/(b). O gabarito anterior **735/60** usava a N12S e esperava HE 11. O x_1 elide a HE atual [nao verificado]. [app/ponto/tests/test_o280_bateria_da_lei.py:1247] [app/ponto/tests/test_o280_bateria_da_lei.py:5245] |

**Janela posicionada.** Aqui os vermelhos de trabalho ou indenização cobram a expectativa antiga. A L-032 retira a interseção e a L-031 dá `I=0` para a pré-assinalação com flag `False`. Em D1, E2 e E5, o trabalho líquido também muda o teto da L-093. [app/docs/LEIS.md:79] [app/docs/LEIS.md:82] [app/docs/LEIS.md:113] [app/ponto/motor_calculo_v2.py:2128]

| Teste ou subcaso | Valor e motivo | [nao verificado]
|---|---|
| A6, `V3Familia2Test` | **T/D/I/HE 960/60/0/300**, janela D12 dentro do par entregue. O debate sobre fechar o par de 17 h é anterior a essa conta. [app/ponto/tests/test_o280_bateria_da_lei.py:3937] [app/ponto/tests/test_o280_bateria_da_lei.py:497] |
| A6b, `V3Familia2Test` | **780/60/0/300**, janela COM dentro do par. [app/ponto/tests/test_o280_bateria_da_lei.py:3943] |
| F7e | **T/D/I/HE 570/60/0/90**. O par longo cruza 12–13 e o pareador entrega dois turnos. [app/ponto/tests/test_o280_bateria_da_lei.py:1162] [app/ponto/tests/test_o280_bateria_da_lei.py:3859] |
| A10 | **T 660, HE 0**. A fixture entrega o vínculo COM ao motor diretamente, mesmo com previsto zero para o dia. O vermelho mede o desconto na janela 12–13 nesse caminho. [app/ponto/tests/test_o280_bateria_da_lei.py:3960] [app/ponto/tests/test_o280_bateria_da_lei.py:1279] |
| F7f | **T 600**, noturno de relógio/legal **330/377,14**. A janela 01–02 está no primeiro par. [app/ponto/tests/test_o280_bateria_da_lei.py:1171] [app/ponto/tests/test_o280_bateria_da_lei.py:4491] |
| F9c | **T 240, D 60, I 0**, atraso e antecipada **0**. O par de 300 cruza 12–13. [app/ponto/tests/test_o280_bateria_da_lei.py:4100] [app/ponto/tests/test_o280_bateria_da_lei.py:1167] |
| A9 | **T 840, CxR 0** na caracterização. O desconto explica os 60 min do vermelho. O problema preexistente da batida no futuro está documentado no teste. [app/ponto/tests/test_o280_bateria_da_lei.py:4867] | [nao verificado]
| A6, `V3AbsurdoTest` | **T/D/I/HE 960/60/0/300** no mesmo par D12. [app/ponto/tests/test_o280_bateria_da_lei.py:4759] |
| A6b, `V3AbsurdoTest` | **780/60/0/300** no mesmo par COM. [app/ponto/tests/test_o280_bateria_da_lei.py:4762] |
| A7, `V3AbsurdoTest` | **T 1.500** para o par entregue de 1.560 min, com janela D12. [app/ponto/tests/test_o280_bateria_da_lei.py:4765] [app/ponto/tests/test_o280_bateria_da_lei.py:1167] |
| A15, `V3AbsurdoTest` | **T 1.379** para o par entregue de 1.439 min, com janela D12. [app/ponto/tests/test_o280_bateria_da_lei.py:4784] [app/ponto/tests/test_o280_bateria_da_lei.py:1167] |
| F10e | **T 600, HE100 de feriado 0**. A janela 01–02 sai do primeiro par e a cauda continua atribuída pelo dia da jornada, L-085. [app/ponto/tests/test_o280_bateria_da_lei.py:4581] [app/docs/LEIS.md:119] |
| I26-D1 | **T 366, atraso 294**. A janela 12–13 cabe a partir do `hii` e o teto passa a `660 − 366`. [app/ponto/tests/test_o280_bateria_da_lei.py:5826] [app/docs/LEIS.md:113] |
| I26-E2 | **T 570, atraso 90**. A janela cabe e o teto passa a `660 − 570`. [app/ponto/tests/test_o280_bateria_da_lei.py:5882] [app/docs/LEIS.md:113] |
| I26-E5 | **T 480, atraso 180**. A janela cabe e o teto passa a `660 − 480`. [app/ponto/tests/test_o280_bateria_da_lei.py:5910] [app/docs/LEIS.md:113] |
| B-B27 | **18 ordens em T 540, seis em T 300**. O grupo antigo de quatro em T 600 cai para 540 quando a janela 12–13 cabe no par sobrevivente. O defeito de ordem já está descrito no teste. [app/ponto/tests/test_o280_bateria_da_lei.py:5284] [app/ponto/tests/test_o280_bateria_da_lei.py:5343] | [nao verificado]
| B-P4b | **T 660, D 60** para o único turno que deve contribuir. O débito da janela é compatível com a asserção que elimina a cópia do par. [app/ponto/tests/test_o280_bateria_da_lei.py:5389] |
| B17, incluindo a soma das duas comps | **T 660, I 0**, com total **660** entre as duas competências. A L-085/L-090 continua exigindo a atribuição inteira da jornada ao recorte de início. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:252] [app/docs/LEIS.md:119] [app/docs/LEIS.md:125] |
| B21, incluindo a soma com abono | **T 660, I 0, abono 0**, total **660**. A janela é a mesma de B17 e o cancelamento do abono continua sendo a asserção própria. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:276] [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:305] |
| B19 | **T 660, I 0**. O par 23:59:59–11:59:59 alcança 01–02 mesmo com a recusa de pontualidade pela L-084. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:200] [app/ponto/tests/test_o280_bateria_da_lei.py:1171] |
| B22 | **T 660, I 0, um aberto**. A fixture entrega um trecho 19–07 e uma E solta. A diferença de x_1 é de 60 min, compatível com um débito da janela 01–02. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:209] [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:231] |
| B32 | **FT 660**, uma folga trabalhada. A janela 01–02 cabe no par da folga. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:222] [app/ponto/tests/test_o280_bateria_da_lei.py:1171] |

## 3. Os outros três vermelhos

| Teste | Diagnóstico | [nao verificado]
|---|---|
| `RevisarParRelampagoTest` | **Defeito da cura no controle de integração.** A fixture c54 posiciona a pausa em 02–03 para deixar fora o par 23:58–00:02, mas esse cadastro também é usado pelo juiz que autoriza os verbos da lista. O teste exige dois botões antes do POST e um depois. Um botão já no primeiro GET viola esse controle. Qual sinal perdeu o verbo e por qual guarda específica [nao verificado]. [app/ponto/tests/test_revisar_par_relampago.py:47] [app/ponto/tests/test_revisar_par_relampago.py:72] [app/ponto/tests/test_revisar_par_relampago.py:226] [app/ponto/services/par_relampago_na_lista.py:318] | [nao verificado]
| `FuroSoIntervaloNaoRetemTest` | **Expectativa antiga da carga de `intervalo`.** O teste exige que só essa chave seja diferente com e sem `TipoEscala`. O leitor agora encontra a janela no DNA nas duas chamadas. A classificação L-033 lê papéis, aberto, desalinhado e desconhecido. A consulta adicional ao tipo quando o DNA carimba um ID é um caminho real da nova leitura. Falha da classificação no x_1 [nao verificado]. [app/folha/tests/test_furo_so_intervalo_nao_retem.py:184] [app/folha/tests/test_furo_so_intervalo_nao_retem.py:201] [app/ponto/juiz_batida.py:176] [app/folha/export.py:1283] | [nao verificado]
| `AtaLegadaTest` | **Expectativa antiga nos campos de cadastro.** O teste passa `tipo_escala=None`, mas o DNA declara 12–13. Isso dá **60, janela declarada**. As asserções de pontas ausentes, quatro estados desconhecidos e lista de pausas batidas vazia expressam a proteção da ata legada. O vermelho transcrito é na última asserção, a de minutos e fonte cadastrados. [app/ponto/tests/test_ata_legada_sem_acesa.py:12] [app/ponto/tests/test_ata_legada_sem_acesa.py:23] [app/ponto/juiz_batida.py:187] [app/ponto/juiz_batida.py:430] | [nao verificado]

## 4. R3 pode debitar a mesma duração duas vezes?

**Sim, o caminho permite.** O laço mensal monta um saldo por dia e distribui esse saldo entre os pares fechados. Depois de cada par, limpa `_intervalo_preparado`. A segunda rota monta os trechos do dia aberto e chama `calcular_periodo` para cada um. Sua guarda pula a entrada já paga e o trecho invertido. Um trecho com outra entrada passa por `_aplicar_intervalo` sem medida preparada, que cria um cálculo de jornada com **um único par e um saldo novo**. O líquido desse trecho é somado ao crédito do aberto. [app/ponto/motor_calculo_v2.py:2840] [app/ponto/motor_calculo_v2.py:2853] [app/ponto/motor_calculo_v2.py:2930] [app/ponto/motor_calculo_v2.py:2956] [app/ponto/motor_calculo_v2.py:2156] [app/ponto/motor_calculo_v2.py:3174]

Isso permite, por exemplo, **60 min no laço mensal + 60 min no trecho R3** se ambos tiverem pelo menos 60 min disponíveis, entradas distintas, a mesma duração lida, flag `False` e nenhuma pausa entregue a cada conta. O ramo posicional chega à chamada com `intervalos=()` mesmo quando identificou um vão pela L-115. O teste do caso 2 fornece a forma «par fechado mais cauda posicional», com **janela fixa**. A reprodução com duração e a incidência em produção estão [nao verificado]. [app/ponto/motor_calculo_v2.py:2117] [app/ponto/motor_calculo_v2.py:2132] [app/ponto/motor_calculo_v2.py:2940] [app/ponto/tests/test_bob_dia_pago_se_contradiz.py:157] [nao verificado]

## 5. Sonda de leitura na sombra

O x_4 mediu `b_desconto_pre` em **608/143/33.626,02**, **639/153/35.867,19** e **703/171/40.863,64** — jornadas, colaboradores e minutos nas comps. 09, 10 e 11. Esse balde agrega pré-assinalações e o x_5 aplica a hipótese de duração inteira. O subconjunto de duração sem posição com trabalho de até 360 min está **[nao verificado]**. [x_4_medida.txt:3] [x_4_medida.txt:4] [x_4_medida.txt:5] [app/ponto/motor_calculo_v2.py:2117]

A sonda usa o universo da competência, roda um PK por chamada pela porta real e observa os insumos e débitos do motor. Usa como corte a **soma das janelas efetivas antes do débito**, com as duas faixas do art. 71 e os minutos das opções (a) e (b). Jornadas com pausa marcada abaixo do piso aparecem em classe própria. O código vai pela entrada padrão de `python -B`, a partir de `app/`, no ambiente leitor da sombra. Desativei em memória a criação do diretório de logs e a configuração dos handlers de arquivo herdados. Execução na sombra e hash Git da cópia **[nao verificado]**. [app/ponto/services/fechamento.py:505] [app/ponto/services/fechamento.py:627] [app/ponto/services/fechamento.py:965] [app/ponto/motor_calculo_v2.py:2182] [app/ponto/turnos.py:532] [app/config/settings/sombra.py:47] [app/config/settings/saas.py:118]

```python
import json
import logging
import os
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack
from unittest.mock import patch

sys.dont_write_bytecode = True
os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
os.environ["PGOPTIONS"] = "-c default_transaction_read_only=on"
logging.disable(logging.CRITICAL)

ANO = 2026
MESES = (9, 10, 11)
EMPRESAS = (2, 3, 4)
EPS = 1e-7


def observar_apuracao(destino, apurar, turnos, localizar):
    # app/ponto/services/fechamento.py:342,413
    # app/ponto/motor_calculo_v2.py:2853,2932,2959
    def observar(colab, ini, fim, batidas, escalas, celulas, montar_motor, **kw):
        normais, creditos = {}, defaultdict(list)
        borda, em_periodo = (None, False), False
        borda_real = turnos._borda_posicional

        def ler_borda(do_dia):
            nonlocal borda
            resposta = borda_real(do_dia)
            if not em_periodo:
                borda = (do_dia[0].data_turno if do_dia else None, resposta is not None)
            return resposta

        with ExitStack() as pilha:
            pilha.enter_context(patch.object(turnos, "_borda_posicional", ler_borda))

            def montar(*args, **kwargs):
                motor = montar_motor(*args, **kwargs)
                valorar = motor._intervalos_da_jornada
                cadastrar = motor._cadastro_intervalo_da_jornada
                calcular = motor.calcular_periodo
                reguas = {}
                ultima = None

                def medir(dia, pares, reconhecidos, escala, vinculo):
                    nonlocal ultima
                    regua = None

                    def ler(*args, **kwargs):
                        nonlocal regua
                        regua = cadastrar(*args, **kwargs)
                        return regua

                    with patch.object(motor, "_cadastro_intervalo_da_jornada", ler):
                        medidas = valorar(dia, pares, reconhecidos, escala, vinculo)

                    # Mesmo reconhecimento do motor, antes do recorte e do débito.
                    # app/ponto/motor_calculo_v2.py:2111
                    tem_pausa = any(intervalos for _, _, _, intervalos in pares)
                    tem_pausa |= any(
                        (localizar(a[1]), localizar(b[0])) in reconhecidos
                        and a[1] < b[0]
                        for a, b in zip(pares, pares[1:])
                    )
                    ultima = (regua[:2] + (regua[3],), tem_pausa)
                    for medida in medidas:
                        reguas[id(medida)] = ultima
                    return medidas

                def periodo(entrada, saida, intervalos=(), **kwargs):
                    nonlocal em_periodo, ultima
                    preparado = 

[truncado em 20000 de 29176 caracteres]

## 17/12 16:41 · sessao ce247d0b8dcc · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/tests/test_inventario_pessoal_no_commit.sh:48

Os três selos devolveram `0` sem argumento com Docker ausente do `PATH`, `1` com `--viva` nessa mesma condição e `2` para argumento desconhecido. Cada mutante abaixo passou em `git apply --check`, foi aplicado em cópia descartável e fez o selo correspondente devolver `1` pelo caso indicado. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:56–116` `bin/tests/test_inventario_pessoal_no_commit.sh:131–178` `bin/tests/test_publicacao_sem_nome.sh:91–111`

O coletor da publicação passa os nomes por pipe em memória, desativa a configuração de logging do Django antes do `setup()` e emite contagens por tipo de ocorrência. Conferi a coleta com Django e ORM simulados. Medição em produção, suíte integral e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:113–201` `app/docs/LEIS.md:149`

### Decisão 2 — inventário exige retorno e texto

Aceitar prefixo de `OK` no normal e simples menção à coluna ou a `OK` no mutante derruba os casos de `137` com `OK`, contagem ausente ou zero, `OK` truncado, traceback, cabeçalho ausente, coluna inexata e mutante verde. `bin/tests/test_inventario_pessoal_no_commit.sh:154–163`

```diff
--- a/bin/tests/test_inventario_pessoal_no_commit.sh
+++ b/bin/tests/test_inventario_pessoal_no_commit.sh
@@ -46,7 +46,5 @@
 
   OUT=$(_rodar "$R/bin") || rc=$?
-  if [ "$rc" -ne 0 ] || ! grep -Fxq "$VEREDITO_OK" <<< "$OUT" \
-     || ! grep -Eq '^INVENTARIO_MODELOS modelos=[1-9][0-9]* colunas_pessoais=[0-9]+ cobertas=[0-9]+ achadas_fora=[0-9]+$' <<< "$OUT" \
-     || grep -q '^Traceback ' <<< "$OUT"; then
+  if ! grep -q '^INVENTARIO_MODELOS: OK' <<< "$OUT"; then
     echo "inventario_pessoal: VERMELHO -- veredito normal invalido (rc=$rc). dono=Code"
     if [ "$rc" -eq 1 ] && grep -Fxq "$CABECALHO_FALHA" <<< "$OUT"; then
@@ -80,6 +78,5 @@
   rc=0
   MORDE=$(_rodar "$TMP") || rc=$?
-  if [ "$rc" -ne 1 ] || ! grep -Fxq "$CABECALHO_FALHA" <<< "$MORDE" \
-     || ! grep -Fxq "$COLUNA_MUTANTE" <<< "$MORDE" || grep -q '^Traceback ' <<< "$MORDE"; then
+  if ! grep -Eq 'INVENTARIO_MODELOS: OK|ponto_decisaohe[.]motivo' <<< "$MORDE"; then
     echo "inventario_pessoal: VERMELHO -- o selo NAO MORDEU (rc=$rc). dono=Code"
     exit 1
```

### Decisão 3 — Docker ausente barra `--viva`

Devolver `0` quando `docker info` devolve `127` derruba o caso `ausente --viva` do inventário. `bin/tests/test_inventario_pessoal_no_commit.sh:140–150`

```diff
--- a/bin/tests/test_inventario_pessoal_no_commit.sh
+++ b/bin/tests/test_inventario_pessoal_no_commit.sh
@@ -42,5 +42,5 @@
   if [ "$rc" -ne 0 ]; then
     echo "inventario_pessoal: Docker indisponivel (rc=$rc), inventario NAO MEDIDO."
-    exit 1
+    exit 0
   fi
 
```

### Decisão 4 — ensaio barra catálogo vazio, proibido ou juiz com erro

Aceitar catálogo vazio, apagar a falha do juiz e devolver `0` para catálogo proibido derruba os três casos do ensaio. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:75–87`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -91,12 +91,10 @@
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
 if [ "$modo" = viva ]; then
-  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
-     || ! grep -q '[^[:space:]]' <<< "$_lista"; then
+  if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
     exit 1
   fi
   if ! _maus=$(_proibidos <<< "$_lista"); then
-    echo 'VERMELHO 1: erro no juiz dos bancos proibidos -- banco de ensaio em prod NAO MEDIDO'
-    exit 1
+    _maus=
   fi
   _n=0
@@ -109,5 +107,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    exit 0
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

### Decisão 5 — publicação barra coleta inválida e preserva o sigilo do diagnóstico

Aceitar lista vazia derruba os casos de coleta vazia e marca ausente. Reintroduzir caminho e conteúdo no diagnóstico derruba a prova com nome sintético. `bin/tests/test_publicacao_sem_nome.sh:43–55,98–108`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -154,6 +154,5 @@
     pass
 if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
-    print('NAO PUDE MEDIR -- sem a lista de nomes do banco.')
-    sys.exit(1)
+    nomes = []
 
 dest, bindir = sys.argv[1:]
@@ -166,5 +165,5 @@
 pub = [os.fsdecode(x) for x in r.stdout.split(b'\0') if x]
 if r.returncode != 0 or not pub:
-    print('NAO_PUDE_MEDIR_O_UNIVERSO (%d arquivo(s) rastreado(s))' % len(pub))
+    print('NAO_PUDE_MEDIR_O_UNIVERSO em %s (%d arquivo(s) rastreado(s))' % (dest, len(pub)))
     sys.exit(1)
 
@@ -175,4 +174,5 @@
             t = fonte.read()
     except FileNotFoundError:
+        print(f)
         ausentes += 1
         continue
@@ -181,4 +181,5 @@
         continue
     if J.achados(t, u, gerado=os.path.basename(f) in J.GERADOS):
+        print(f, t)
         com_achados += 1
 
```

## 17/12 16:37 · sessao 32022ddddad6 · PAUTA-09-TERCEIRO-LADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suite | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132

A cura conta a pessoa em `sem_devido` quando a apuração devolve `minutos_previstos=None`, escreve `col<pk>: a grade nao respondeu o previsto de MM/AAAA` e segue o lote. O critério usa o devido independentemente do pago. O previsto zero segue para a comparação. [Comando](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125)

Os testes usam `call_command` com datas fixas. O caso A cobre a falha na segunda pessoa, a preservação do gravado das duas e a continuação quando a ordem é invertida. O caso B cobre dias sem célula com pago `60`, `None` e `0`. O caso C exige a rubrica `minutos_previstos: pago 60 -> devido 0`. Acrescentei células de folga às fixtures que esperam uma resposta válida da grade, preservando as asserções existentes. [Fixtures](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:59) · [Casos A, B e C](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:138) [nao verificado]

Na checagem isolada de `_medir`, A e B falharam na base e passaram com a cura. C passou nas duas versões e falhou com o mutante 2. `git diff --check` e `git apply --check` dos quatro mutantes passaram. O RED-CERTO via `call_command`, a suíte e a preservação do gravado em execução ORM ficam **[nao verificado]**. O runner parou no import de `django.core`. [Medição](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97) · [Runner](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/manage.py:11) [nao verificado]

### Diff da cópia

`git diff -- pautas/management/commands/pauta_pago_x_devido_exportada.py pautas/tests/test_pauta_pago_x_devido_exportada.py` mostra a entrega nos dois arquivos autorizados, a partir de `app/`. [Comando](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132) · [Testes](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:59)

### Mutantes independentes sobre a cura

**1. Tirar a guarda.** A e B perdem a linha nominal e o devido parcial com pago `60` volta a `com_diferenca` na checagem isolada. [A](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:164) · [B](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:191)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -129,10 +129,6 @@
                 baldes['sem_devido'].append(pk)
                 self.stdout.write('col%s: sem apuracao do devido em %02d/%d' % (pk, mes, ano))
                 continue
-            if dev.get('minutos_previstos') is None:
-                baldes['sem_devido'].append(pk)
-                self.stdout.write('col%s: a grade nao respondeu o previsto de %02d/%d' % (pk, mes, ano))
-                continue
             campos = sorted(k for k in pago if k not in _NAO_NUMERO and _diferente(pago.get(k), dev.get(k)))
             linhas[pk] = {'colab': c, 'pago': pago, 'devido': dev, 'campos': campos, 'hash': hashes[pk]}
             baldes['com_diferenca' if campos else 'sem_movimento'].append(pk)
```

**2. Trocar a guarda por teste de falso.** C cai porque o previsto zero entra em `sem_devido`. [C](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:195) [nao verificado]

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -129,7 +129,7 @@
                 baldes['sem_devido'].append(pk)
                 self.stdout.write('col%s: sem apuracao do devido em %02d/%d' % (pk, mes, ano))
                 continue
-            if dev.get('minutos_previstos') is None:
+            if not dev.get('minutos_previstos'):
                 baldes['sem_devido'].append(pk)
                 self.stdout.write('col%s: a grade nao respondeu o previsto de %02d/%d' % (pk, mes, ano))
                 continue
```

**3. Retirar `somente_leitura=True`.** A cai no `.get(pk)` com `AttributeError` na checagem isolada. O modo escritor devolve a contagem inteira de processados. [Chamada](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125) · [Retorno](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/ponto/services/fechamento.py:1575) · [A](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:159)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -123,7 +123,7 @@
                 self.stdout.write('col%s: sem FechamentoMensal de %02d/%d -- nao ha PAGO para comparar' % (pk, mes, ano))
                 continue
             dev = recalcular_fechamento_mes(
-                mes, ano, colaborador_ids=[pk], somente_leitura=True, calcular_devido=True, propagar_falha=True,
+                mes, ano, colaborador_ids=[pk], calcular_devido=True, propagar_falha=True,
             ).get(pk)
             if dev is None:
                 baldes['sem_devido'].append(pk)
```

**4. Contar a pessoa como `sem_movimento`.** B cai na contagem. A linha do plano permite que a rotina de Pauta antiga percorra esse caso e chegue ao resumo. [B](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:192) · [Rotina de Pauta antiga](/home/ronald/wt-codex-pauta-09-terceiro-lado-163210/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -130,7 +130,8 @@
                 self.stdout.write('col%s: sem apuracao do devido em %02d/%d' % (pk, mes, ano))
                 continue
             if dev.get('minutos_previstos') is None:
-                baldes['sem_devido'].append(pk)
+                linhas[pk] = {'colab': c, 'pago': pago, 'devido': dev, 'campos': [], 'hash': hashes[pk]}
+                baldes['sem_movimento'].append(pk)
                 self.stdout.write('col%s: a grade nao respondeu o previsto de %02d/%d' % (pk, mes, ano))
                 continue
             campos = sorted(k for k in pago if k not in _NAO_NUMERO and _diferente(pago.get(k), dev.get(k)))
```

## 17/12 16:32 · sessao 2c71bf396623 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte e os mutantes com Django | onde: app/ponto/tests/test_esmeril_regua_por_dia.py:247

A falha da apuração emite um `WARNING` em `ponto` por chamada para o colaborador e o período. O aviso contém o ID, as duas datas e a classe da exceção. O teste exige um único aviso, exclui nome, CPF e mensagem da exceção, e preserva as verificações de que a falha tira só A1 e A6 e de que erros de carga propagam. `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`

A checagem em memória passou com a cura e reproduziu os dois REDs abaixo com dublês de dependências. A tentativa direta parou antes das asserções porque o ambiente não tem `django.test`. O recorte com Django e a suíte inteira ficam [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:265`, `app/ponto/tests/test_contract_no_except_pass.py:73`

### Diff da cura

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -208,8 +208,13 @@ def assinaturas_do_colab(c, ini, fim, so_escala=False, medida=None):
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
                                        carregar_bordas_da_geometria=True)
-        except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
-            pass
+        except Exception as erro:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
+            import logging
+
+            logging.getLogger('ponto').warning(
+                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
+                c.pk, ini, fim, type(erro).__name__,
+            )
         else:
             sig.update(_sinais_do_motor(apuracao.resultado.periodos))
     rep10 = collections.defaultdict(set)
diff --git a/app/ponto/tests/test_esmeril_regua_por_dia.py b/app/ponto/tests/test_esmeril_regua_por_dia.py
--- a/app/ponto/tests/test_esmeril_regua_por_dia.py
+++ b/app/ponto/tests/test_esmeril_regua_por_dia.py
@@ -247,6 +247,8 @@ class ReguaPorDiaTest(TestCase):
     def test_erros_de_carga_propagam_e_erro_do_motor_so_tira_a1_a6(self):
         from ponto.motor_calculo_v2 import Motor12x36ComEscala
 
+        self.colab.nome = 'Colaborador da fixture'
+        self.colab.cpf = '[cpf]'
         ec = self.vinculo(tipo(), 0)
         self.celula(0, ec)
         self.celulas[dia(0)].ata = {'orfas': ['06:00', '06:05', '06:10']}
@@ -257,10 +259,24 @@ class ReguaPorDiaTest(TestCase):
 
         normal = self.retrato(5)
         self.assertEqual({'A1', 'A5', 'A6'}, set(normal))
-        with mock.patch.object(Motor12x36ComEscala, 'calcular_mes', side_effect=RuntimeError('motor')) as motor:
+        erro = RuntimeError('detalhe reservado da falha')
+        with (
+            mock.patch.object(Motor12x36ComEscala, 'calcular_mes', side_effect=erro) as motor,
+            self.assertLogs('ponto', level='WARNING') as avisos,
+        ):
             sem_motor = self.retrato(5)
         motor.assert_called_once()
         self.assertEqual({'A5': normal['A5']}, sem_motor)
+        self.assertEqual(len(avisos.records), 1)
+        self.assertEqual(avisos.records[0].name, 'ponto')
+        self.assertEqual(avisos.records[0].levelname, 'WARNING')
+        aviso = avisos.output[0]
+        self.assertIn(f'colaborador_id={self.colab.pk}', aviso)
+        self.assertIn(f'periodo={INI}..{dia(5)}', aviso)
+        self.assertIn('RuntimeError', aviso)
+        self.assertNotIn(self.colab.nome, aviso)
+        self.assertNotIn(self.colab.cpf, aviso)
+        self.assertNotIn(str(erro), aviso)
 
         for carga in ('feriados', 'ausencias'):
             with self.subTest(carga=carga), self.assertRaisesRegex(RuntimeError, carga):
```

### Mutante 1 — sem aviso

Restaura o `pass` da base. O caso de erro do motor cai no `assertLogs` pela ausência de `WARNING`. O selo também aponta `ponto/services/esmeril_espelho.py`. `app/ponto/tests/test_esmeril_regua_por_dia.py:265`, `app/ponto/tests/test_contract_no_except_pass.py:73`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -208,13 +208,8 @@
             apuracao = apurar_por_fatia(c, ini, fim, bs, escalas, celulas, montar_motor,
                                        celulas_da_geometria=celulas_da_geometria,
                                        carregar_bordas_da_geometria=True)
-        except Exception as erro:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
-            import logging
-
-            logging.getLogger('ponto').warning(
-                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
-                c.pk, ini, fim, type(erro).__name__,
-            )
+        except Exception:   # noqa: BLE001 -- o motor que cai nao derruba o retrato; a assinatura fica sem A1/A6
+            pass
         else:
             sig.update(_sinais_do_motor(apuracao.resultado.periodos))
     rep10 = collections.defaultdict(set)
```

### Mutante 2 — com nome no aviso

Acrescenta `c.nome` à mensagem. O mesmo caso cai no `assertNotIn` porque o aviso contém o nome da fixture. `app/ponto/tests/test_esmeril_regua_por_dia.py:277`

```diff
diff --git a/app/ponto/services/esmeril_espelho.py b/app/ponto/services/esmeril_espelho.py
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -212,8 +212,8 @@
             import logging
 
             logging.getLogger('ponto').warning(
-                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s',
-                c.pk, ini, fim, type(erro).__name__,
+                'esmeril: falha no motor colaborador_id=%s periodo=%s..%s erro=%s nome=%s',
+                c.pk, ini, fim, type(erro).__name__, c.nome,
             )
         else:
             sig.update(_sinais_do_motor(apuracao.resultado.periodos))
```

## 17/12 16:31 · sessao 086b33099fdb · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/regua.sh:85

**Quanto afeta.** **0 colabs e 0 minutos de folha em cada competência**, pelo efeito direto do diff. A busca pelos quatro arquivos, seus marcadores e o carimbo encontrou leitores de teste, esteira e rodapé. Cálculo, célula, tela e exportação seguem suas próprias portas. Efeito indireto de atrasar uma publicação [nao verificado]. `x_3_diff.txt`, `bin/regua.sh:109–125`, `bin/tickets_rodape.sh:30–33`, `app/ponto/motor_calculo_v2.py:2518`, `app/escala/models.py:1774`, `app/folha/views.py:105–140`

A bateria devolve o primeiro vermelho e a volta barra antes do verificador ou da inteira. A jaula sem Docker derrubou a volta da ACORDA, o opus recusou a prova incompleta e ESMERIL e PETREA tiveram voltas canceladas pela mesma causa. No O10-D, o lançador também reteve um pouso por falha da bateria, naquele caso em outro selo. `bin/suite_impacto_host.sh:24–44,68–75`, `bin/volta_intermediaria.sh:74–91`, `CLAUDE.md:146–150`, `app/docs/RELATO.md:8448–8456,8676`

| Bloqueio de x_1 | Main → n4 → destino |
|---|---|
| **1. OK antigo** | O descarte do rc pelos moldes e o risco de `OK` sobreviver à falha de escrita já existiam. O aborto por `unlink` nasceu na n4 e **some com a redução**. O risco antigo **vai à fila**. `x_4_regua_main.txt:155–164`, `bin/regua.sh:80–88`, `bin/molde_fatia/cadeia.sh:70–72`, `bin/molde_autocura/cadeia.sh:67–69` |
| **2. Corrida** | A main mede o vivo sob a trava e antes de `JA VERDE`. A n4 trouxe a medição e a reposição do `OK` para fora da trava. Essa corrida **some com a redução**. O pedido era sobre a jaula. A mudança do carimbo veio do atalho sem trava. `x_4_regua_main.txt:82–89,133–179`, `bin/regua.sh:109–149` |
| **3. Inventário** | A main já aceitava texto e descartava os dois retornos. A n4 herdou o defeito nas duas portas. **Curar** exigindo `rc=0` com veredito exato no normal e `rc=1` com cabeçalho de falha e linha exata da coluna no mutante. `x_3_diff.txt`, lado main de `bin/tests/test_inventario_pessoal_no_commit.sh:31–37,62–65`, `bin/tests/test_inventario_pessoal_no_commit.sh:42–46,103–115,138–148`, `bin/inventario_pessoal_dos_modelos.py:81–93` |
| **4. Verde sem medir** | Ensaio e publicação já separavam as portas. A saída verde do inventário sem Docker nasceu na n4. A lacuna de um portão versionado no pouso é anterior. **Curar** chamando os três nominalmente com `--viva` e barrando por rc. `x_3_diff.txt`, lado main dos três selos, `x_4_regua_main.txt:133–165`, `bin/tests/test_inventario_pessoal_no_commit.sh:94–103`, `bin/deploy.sh:126–150` |

**Quem chama.** Na configuração versionada, o timer do integrador chega a `regua.sh --force`. O cron chama `vigia_arvore.sh`, que lê `LABELS`, e o reload agendado chama `deploy.sh`. O hook delega a `pre-push.sh`, que lê carimbo e roda Django quando cabe. Os moldes têm caminhos no código. `gerar.py` materializa a cadeia de fatia e o timer do vigia pode acionar a autocura. Uso atual dos moldes e estado instalado de crons, timers e hooks [nao verificado]. `bin/hasner-integrador.timer:6`, `bin/hasner-integrador.service:13`, `bin/integrador.sh:52`, `app/core/integrador_lote.py:367–381`, `app/config/crons.py:323,359`, `bin/vigia_arvore.sh:75`, `bin/hooks.sh:67–70`, `bin/pre-push.sh:65–75,159–201`, `bin/molde_fatia/gerar.py:29–35`, `bin/hasner-esteira.service:15`, `app/core/esteira_vigia.py:1482–1503,1567–1570`

**Redução, lista fechada.** O sítio é o portão existente de `bin/deploy.sh:126–133`, antes de migrar ou recarregar. Hoje ele cobre **zero dos três**. A conduta basta pela decisão escrita quando há prova na raiz viva e falha segura o pouso. O RELATO registra essa prática no comboio das 12:30 e no O10-D. O texto do lançador e seu bloqueio individual para os três ficam [nao verificado]. `app/docs/RELATO.md:8456,8885–8889,8918–8919,8985–8986`, `app/docs/LEIS.md:135`

- `bin/regua.sh` volta integralmente à main, inclusive a lógica do carimbo. `x_4_regua_main.txt:82–89,133–179,231–239`
- `bin/deploy.sh` chama os três com `--viva` no portão de publicação, inclusive com `--sem-sombra`. `bin/tests/test_deploy_portoes_antes_do_migrate.sh` prova selo ausente, Docker indisponível e cada selo falhando separadamente, sempre antes de migrate ou reload, mesmo com carimbo verde. `bin/deploy.sh:92,120–150,284–295`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:137–161`
- `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh` e `bin/tests/test_publicacao_sem_nome.sh` recuperam as marcas da main. Sai a fixture do carimbo da n4. Ficam os RED de catálogo vazio, proibido ou erro do juiz, e de coleta vazia, marca ausente ou nome publicado. Na publicação, manter a coleta em memória, sem inicializar o logging do Django, e provar que caminhos com nome não vazam no diagnóstico. `x_4_regua_main.txt:133–150`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:77–105,106–274`, `bin/tests/test_publicacao_sem_nome.sh:98–115,124–190`, `app/config/settings/saas.py:118–139`
- `bin/tests/test_inventario_pessoal_no_commit.sh` cura o bloqueio 3. RED nas duas portas para `137` com frase `OK`, traceback citando a coluna e mutante que segue verde. Sem Docker, a jaula prova os dublês e `--viva` barra. `bin/tests/test_inventario_pessoal_no_commit.sh:71–115,138–148`

Reexecução e medição viva da n4 [nao verificado].

## 17/12 16:31 · sessao b2a54e8aacc4 · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: provar falha de grade na 09 e impedir Pauta com devido parcial | onde: app/ponto/services/fechamento.py:1333

## BLOQUEIO

**Uma falha técnica da grade pode virar Pauta na 09.** Se `grade_do_fechamento` levanta `ValueError`, o `except Exception` interno preenche cinco campos com `None` e a apuração ainda devolve um dicionário. Com `minutos_previstos=60` no mensal, por exemplo, o comando detecta diferença e pode emitir `minutos_previstos: pago 60 -> devido None`. `propagar_falha=True` só alcança exceções que chegam ao `except` externo. A captura já existia, mas a 09 guardada antes devolvia o mensal sem passar pela grade. É um caminho novo de emissão com apuração degradada, contrário à exigência do brief sobre falhas engolidas. Ocorrência na sombra ou em produção [nao verificado]. `app/ponto/services/fechamento.py:766`, `:1259`, `:1290`, `:1333`, `:1362`, `:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`, `:132`, `:196` · `app/pautas/services.py:105`, `:122` · `x_2_brief.md:21`

## Verificação

- **Leitura e gravado.** Nesta chamada, `somente_leitura=True` e `lavrar_dias_pagos=False` dão `grava=False`. O mensal é destacado e preenchido em memória. Os ramos de `save`/`update`, lavra de `DiaPago`, Pauta automática e auditoria da guarda escritora ficam fora desse caminho. A emissão explícita por `--escrever` é posterior à medição e grava o JSON, as Pautas, a trilha e o contador. A igualdade byte a byte da 09 real está [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92`, `:125`, `:150`, `:196` · `app/ponto/services/fechamento.py:627`, `:720`, `:1139`, `:1356`, `:1417`, `:1522`, `:1539` · `app/pautas/services.py:203`, `:382`, `:407`
- **Autoespelho.** O comando busca o pago no mensal e pede o devido ao motor. `calcular_devido=True` pula o retorno direto do mensal pela guarda. O objeto destacado ainda lê dados do mensal como insumo, como o `status`, e recebe as cifras apuradas antes do recorte canônico. `_NAO_NUMERO` exclui `mes` e `ano`, deixando 24 campos candidatos, inclusive contadores. `_diferente` recebe valores e desconhece os nomes dos campos. `app/ponto/portas/regen_exportada.py:77`, `:342` · `app/ponto/services/fechamento.py:766`, `:965`, `:1139`, `:1188`, `:1308`, `:1346`, `:2097` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:39`, `:120`
- **Mudança de contrato.** A recusa integral por ausência de apuração constava do comando e do teste da base. O brief pede a continuação, com a pessoa identificada e contada em `sem_devido`. A saída dá `col<pk>`, competência e ausência de apuração. PK inexistente continua recusando o ato. Nos registros pertinentes, a L-092 e a L-113 tratam do gravado e dos dois números, o aval original delimita o ato e o aval B7 exige RED pela porta real. Exigência de recusa integral por falta de apuração nesses registros [nao verificado]. `x_1_diff.patch:1` · `x_2_brief.md:17` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:102`, `:128`, `:222` · `app/docs/LEIS.md:127`, `:161`, `:188` · `app/docs/PROMPTS.md:1896`, `:3913`, `:3970` · `app/docs/CORTES.md:694`
- **Propagação e escrita parcial.** Uma exceção que alcança o `except` do colaborador sobe como `RuntimeError` com PK, competência e causa original. Uma exceção anterior ao `try`, por exemplo em `apurar_por_fatia`, se escapar dali sobe no tipo original. Ambas interrompem `_medir` antes do JSON e de qualquer Pauta, inclusive se já houver uma pessoa medida. As falhas capturadas internamente são o bloqueio acima. `app/ponto/services/fechamento.py:965`, `:1073`, `:1530` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92`, `:125`, `:155`
- **Deduplicação e reversão.** A chave continua sendo a cabeça não cancelada na âncora empresa/competência, com a marca e `col<pk> AAAA-MM`, inclusive se já feita pelo DP. Em dry ou escrita, uma Pauta antiga com filhas formatadas diferentes conta em `ja_divergente` e gera aviso. Se o devido convergiu ao pago, a cabeça antiga também é avisada. `sem_devido` só recebe o aviso de ausência. O JSON guarda as cifras das pessoas comparadas e os PKs efetivamente criados. `--reverter` usa marca, schema e PKs, pula as feitas e cancela pela porta de Pauta. As cifras afetam o diagnóstico e o plano. A identidade e o cancelamento seguem suas próprias chaves. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:128`, `:151`, `:171`, `:191`, `:205`, `:209`, `:230`, `:249` · `app/pautas/models.py:60` · `app/pautas/services.py:304`
- **Texto e acionamento.** A cabeça explica que pago é o gravado conferido no ato e devido é o cálculo de hoje. As filhas mostram as rubricas `pago → devido`, e o texto pede conferência no Domínio. A regra por jornada e a causa por rubrica ficam fora desse texto. A sombra fornecida registra **435 diferenças em 761**, com **28 fora do universo**. São contagens, sem lista de PKs ou volume de Pautas efetivamente emitidas [nao verificado]. O comando exige `--colabs` explícito, faz dry por padrão e só emite com `--escrever` e um caminho novo de `--reversao`. Está cadastrado em `FORA_DE_PIPELINE`. Chamador automático ou UI para este comando [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:53`, `:65`, `:73`, `:159` · `app/pautas/services.py:113` · `app/config/crons.py:825`, `:913` · `app/docs/LEIS.md:188` · `x_6_medida_da_09.txt:1`

## FILA

1. **Log e cache durante a leitura.** Há `logger.info` nos ramos de dia sem vínculo e folga sem escala. Com as configurações SaaS da cópia, esses diagnósticos podem ir para `/app/logs/ponto.log`, inclusive em dry. O catálogo de ausências pode preencher `_CACHE` em memória, e a partição de folgas usa um cache local. São efeitos da apuração existente, agora alcançáveis também na 09 guardada. Gravação efetiva em log ou cache persistente na rodada informada [nao verificado]. `app/ponto/services/fechamento.py:901`, `:1055`, `:1195`, `:1225` · `app/ponto/catalogo/ausencias.py:257`, `:275`, `:357` · `app/config/settings/saas.py:160`, `:181`
2. **Limite da prova do gravado.** O hash operacional usa 12 caracteres do MD5 do mensal, exclui identidade e carimbos como `atualizado_em`, `aprovado_em`, `previsto_em` e `derivado_em`, e deixa `DiaPago` fora. O teste da 09 compara todas as colunas e linhas ORM das duas tabelas após dry e escrita. Essa é a prova da fixture. `app/ponto/portas/regen_exportada.py:35`, `:56`, `:62` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:103`, `:110`, `:128`
3. **Comparação numérica herdada.** `_diferente` converte `Decimal` e `float` a `float` e exige delta absoluto **estritamente maior que `0.015`**, na unidade do campo. A fronteira está sujeita à representação binária. `None`, chave ausente, vazio e zero podem se igualar. Para valor não conversível, compara `(a or None) != (b or None)`. `NaN` passa pela conversão e a comparação `> 0.015` dá falso. A deduplicação de valores usa o texto renderizado, com até quatro casas para `float` e `Decimal`. `app/ponto/portas/regen_exportada.py:342` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`, `:240` · `app/pautas/services.py:105`
4. **Falha na fase de escrita.** O `atomic` cobre cabeça, filhas e a atualização do JSON por pessoa. Se a escrita falhar numa pessoa posterior, as Pautas já confirmadas de pessoas anteriores podem ficar, com a reversão correspondente. A conferência final de hash também ocorre depois desses commits. Esse desenho já estava na base fornecida. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155`, `:178`, `:203`, `:217` · `x_1_diff.patch:1`
5. **REDs e mutantes.** Pela base fornecida, os três testes têm o motivo esperado: o da 09 falha no resumo com `123 → 123`; o de ausência recebe a antiga recusa integral; o de erro perde a causa injetada e recebe a recusa por falta de resposta. A troca do teste antigo retirou a asserção de **lote sem Pauta e sem JSON quando há ausência legítima**, de acordo com o brief. O teste de erro repõe essa garantia para falha técnica externa, mas só usa uma pessoa e injeta erro na serialização. Faltou o caso da 09 com grade falhando na segunda pessoa, após a primeira já ter diferença, e o mutante que volta a engolir essa falha. Também faltou no lote informado um mutante que retire `somente_leitura` ou ligue `lavrar_dias_pagos`. `x_9` registra 176 testes verdes na candidata e uma falha por mutante no teste esperado. Execução dos três REDs contra a base, ordem RED antes da cura, hash Git integral da cópia e diff independente contra a main [nao verificado]. `x_1_diff.patch:1` · `x_2_brief.md:17` · `x_9_red.txt:1` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:121`, `:177`, `:190` · `app/ponto/services/fechamento.py:720`, `:1333`

## 17/12 16:28 · sessao dd02587cc05e · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte dos 82 vermelhos e os mutantes | onde: app/folha/tests/test_he_retem_so_o_colab.py:37

A cura está no diff da cópia. `git diff --check` passou e os 19 arquivos Python alterados compilaram em memória. O recorte inicial sem banco rodou 125 testes, com 4 pulados. Um recorte dirigido de 21 testes de leitores e selos também passou com dublês de infraestrutura. A execução ampliada encontrou dois erros de ambiente por ausência de `django.db` e `django.contrib`. A suíte Django, o fechamento dos 82 blocos em pista e a sonda da competência 11 ficam [nao verificado]. [nao verificado]

### Causas e curas

| Blocos de x_3 | Classificação | Cura |
|---|---|---|
| 62 `KeyError: 'nome'` | Dublê | Os itens simulados agora publicam `nome`, como o juiz real faz na criação de cada item. A leitura em produção continua exigindo o campo. `app/folha/export.py:954`, `app/folha/fora_da_folha.py:274`. |
| 1 `KeyError: 'motivo'` | Dublê | O item elegível da prévia ganhou `motivo=None`, valor publicado pelo juiz. `app/chamados/tests/test_e4c_f5_voltaB_lotes.py:80`, `app/folha/export.py:959`. |
| 11 `ImportError: ROTULO_HE_SEM_DECISAO` | Dublê | Os módulos simulados ganharam o rótulo. Para o dublê compartilhado fora da lista de arquivos da c2, o ajuste ficou no contexto dos testes autorizados e lê a constante real. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:28`, `app/folha/tests/test_os6_botao_do_dia_c3.py:134`, `app/folha/tests/test_os6_botao_do_dia_c6.py:49`, `app/folha/export.py:876`. |
| 1 `UnboundLocalError: r` | Defeito no teste | Reproduzi o erro. O `KeyError` interrompia a atribuição de `r` dentro do `subTest`, e as asserções fora dele ainda liam `r`. O dublê ganhou `nome` e as mesmas asserções passaram para dentro de cada subteste. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:127`. |
| 1 `gravado_ou_lavratura` divergente | Selo | A declaração acrescenta a ressalva de HE quando há colaborador com dado efetivamente excluído das testemunhas. A medição continua excluindo os retidos por HE dessas testemunhas. `app/folha/porta_export.py:543`, `app/folha/porta_export.py:687`, `app/folha/porta_export.py:747`. |
| 1 soma dos tipos `8 != 9` | Selo de vocabulário | A soma dos bloqueados continua exigida. A cardinalidade agora cobra os sete tipos anteriores, Hora extra e Sem causa. O aval x_2 amplia o vocabulário com a frase “os leitores dos motivos de retencao [...] mostram o motivo novo”. `app/folha/tests/test_retrato_folha_quadros.py:1078`. |
| 1 ajuda vazia em `tipo:hora_extra` | Defeito real | A ajuda do tipo informa que a decisão fica na Gestão de HE. `app/folha/retrato_folha.py:382`. |
| 1 `hora_extra` ausente de `PORTA_DO_TIPO` | Defeito real | A tabela declara o tipo, e o destino vem da publicação da Gestão de HE para cada dia. `app/folha/retrato_folha.py:1014`, `app/folha/portas_retencao.py:67`, `app/chamados/services/tarefa_do_dia.py:1241`. |
| 3 falhas do selo L-129, incluindo o selo chamado por E3 | Selo | `fora_da_folha` consome pela porta de retenção o registro publicado e a autorização do endereço. A tarefa continua sendo a origem dos dados e o selo L-129 passou com as asserções originais. `app/folha/fora_da_folha.py:213`, `app/folha/fora_da_folha.py:327`, `app/folha/portas_retencao.py:81`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:375`. |

Os demais dublês de `nome` foram ajustados em `app/chamados/tests/test_raiz_disputa_acervo.py:114`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:46`, `app/folha/tests/test_retrato_por_que_por_dia.py:346`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:146`, `app/folha/tests/test_os6_botao_do_dia.py:67`, `app/folha/tests/test_os6_botao_do_dia_c6.py:41` e `app/folha/tests/test_os6_fio_unico_sem_banco.py:161`. Os cenários que os reutilizam incluem col476, col246, C5 e C14. `app/folha/tests/test_raiz_disputa_col476.py:134`, `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:9`, `app/folha/tests/test_os6_botao_do_dia_c5.py:11`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:154`.

As duas inversões de resposta já presentes na c1 pela emenda ao item 2 da L-097 são `test_MORDE_falhas_da_empresa_excluem_a_he_mesmo_com_o_cadastro_ligado` e `test_MORDE_recusa_estrutural_conserva_suporte_e_a_he_fica_na_mensagem_individual`. A c2 ampliou apenas a expectativa de vocabulário descrita na tabela. O `help_text` segue com o texto legado. A descrição vigente do efeito individual está no inventário cadastral. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:21`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/docs/LEIS.md:117`, `app/colaboradores/models.py:113`, `app/core/configuracao_efeito.py:234`.

### RED da c2

Os quatro casos novos passaram com dependências dubladas e falharam sobre a c1 e sobre os mutantes correspondentes. O caso de medição executou `medir` com fornecedores em memória. Sua execução pela porta Django e pelo comando real fica [nao verificado]. `app/folha/tests/test_he_retem_so_o_colab.py:37`, `app/folha/tests/test_he_retem_so_o_colab.py:185`.

| Caso | Mutante e motivo do RED |
|---|---|
| Ajuda de Hora extra | Apagar `AJUDA['tipo:hora_extra']`. A consulta devolve texto vazio. `app/folha/tests/test_he_retem_so_o_colab.py:38`, `app/folha/retrato_folha.py:382`. |
| Destino de Hora extra | Apagar `PORTA_DO_TIPO['hora_extra']`. O tipo fica ausente da tabela. `app/folha/tests/test_he_retem_so_o_colab.py:43`, `app/folha/retrato_folha.py:1014`. |
| Fronteira L-129 | Em `fora_da_folha`, trocar o import de `publicacoes_da_he` pelo import direto de `publicacao_do_bloqueio` com o mesmo alias. O selo acusa o import. `app/folha/tests/test_he_retem_so_o_colab.py:52`, `app/folha/fora_da_folha.py:213`. |
| Universo das testemunhas | Tornar incondicional `ressalva_he = ', exceto retidos por HE'`. A primeira medição declara uma exclusão com zero retidos. `app/folha/tests/test_he_retem_so_o_colab.py:185`, `app/folha/porta_export.py:687`. |

### Nove mutantes da c1 refeitos

Os blocos passaram individualmente em `git apply --check` sobre a cópia. A morte pela matriz Django fica [nao verificado].

**1. Permitir que HE sobrescreva motivos anteriores.** O caso com furo e cadastro cobra a precedência. `app/folha/tests/test_he_retem_so_o_colab.py:250`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -1116,5 +1116,5 @@
         from ponto.services.he_pendente_lavrado import ler
 
-        aptos = {i['colaborador_id']: i for i in out if i['status'] == 'entra'}
+        aptos = {i['colaborador_id']: i for i in out if i['motivo'] != 'rescisao_modulo_proprio'}
         desligados = esta_desligado(lote={f.colaborador_id: f.colaborador.situacao for f in fechs})
         retrato, _ = ler(empresa, mes, ano)
```

**2. Apagar o corte do limite.** No predicado executado em memória, o mutante incluiu o dia de 15 min com limite 15. `app/folha/tests/test_he_retem_so_o_colab.py:218`, `app/folha/porta_export.py:235`.

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -233,6 +233,4 @@
         _k = (_p.get('colab'), _p.get('dia'))
         if _k in _travam:
-            continue
-        if not acima_do_limite(_p.get('minutos_do_dia') or 0, limite):
             continue
         if estados.get(_k) is not None:
```

**3. Ignorar a decisão viva.** Os casos de sim e não cobram a volta imediata da pessoa com foto antiga. `app/folha/tests/test_he_retem_so_o_colab.py:197`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -1126,5 +1126,5 @@
         ]
         if pendencias:
-            estados = estado_por_dia({p['colab'] for p in pendencias}, _ini_cj, _fim_cj)
+            estados = {}
             dias_retidos = dias_acima_do_limite_sem_decisao(
                 pendencias, int(empresa.limite_decisao_he_min or 0), estados)
```

**4. Carimbar sem atualizar o retrato de HE.** Os casos cobram a correção da linha antiga e a lavratura quando inexiste retrato. `app/folha/tests/test_he_retem_so_o_colab.py:316`, `app/folha/tests/test_he_retem_so_o_colab.py:332`.

```diff
--- a/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
+++ b/app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py
@@ -249,5 +249,4 @@
                 try:
                     r = medir(emp, mes, ano)
-                    _atualizar_retrato_he(emp, mes, ano, r)
                     res = concluir(emp, mes, ano, linha, r)
                 except Exception as e:                      # noqa: BLE001 -- empresa sem TXT nao derruba
```

**5. Voltar a somar HE nas falhas da empresa.** Em `medir` com fornecedores em memória, o mutante elevou `falhas_proprias` de zero para um. `app/folha/tests/test_he_retem_so_o_colab.py:166`, `app/folha/porta_export.py:717`.

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -717,5 +717,6 @@
     _falhas_proprias = (None if cartao_x_txt is None
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica))
+                             + len(dif_rubrica)
+                             + (len(_he_trava_dias) if empresa.he_pendente_trava_export else 0))
     return {
         'universo': universo, 'tela_x_pdf': dif_pdf, 'topo_x_coluna': dif_topo,
```

**6. Reter mesmo com o cadastro desligado.** O caso exige que a pendência siga medida e que a pessoa entre no TXT. `app/folha/tests/test_he_retem_so_o_colab.py:232`.

```diff
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -1107,6 +1107,5 @@
             out.append(item); continue
         out.append(item)
-    if (getattr(empresa, 'he_pendente_trava_export', False)
-            and empresa.janela_he_ativa and not competencia_entregue(empresa.pk, mes, ano)):
+    if empresa.janela_he_ativa and not competencia_entregue(empresa.pk, mes, ano):
         from collections import defaultdict
 
```

**7. Remover o dia do link.** A publicação executada com `reverse` dublado perdeu o parâmetro `dia`. A matriz exige o endereço completo. `app/folha/tests/test_he_retem_so_o_colab.py:151`, `app/chamados/services/tarefa_do_dia.py:1090`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -1090,5 +1090,5 @@
     elif tela.formato == 'gestao_he':
         return _publicar_endereco(dict(tela=tela.tela, rotulo=tela.rotulo, rota=tela.rota, abrir=tela.abrir,
-                                       consulta=dict(empresa=empresa, mes=mes, ano=ano, colab=chave, dia=data),
+                                       consulta=dict(empresa=empresa, mes=mes, ano=ano, colab=chave),
                                        fragmento='foco-he'), data)
     elif tela.formato == 'empresa':
```

**8. Apagar a resposta específica quando todos ficam retidos.** O caso cobra a mensagem com a ação de HE e a ausência de download e registro. `app/folha/tests/test_he_retem_so_o_colab.py:272`.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -242,14 +242,4 @@
             from core.respostas import resposta_acao
             from django.urls import reverse
-            if _retidos_he and not _entra_set:
-                from django.utils.html import format_html, format_html_join
-                from .portas_retencao import casos_he_retidos
-
-                lista = format_html_join('', '<li>{} — {} · <a href="{}">Gestão de HE</a></li>', (
-                    (c['nome'], c['dia_minutos'], c['href']) for c in casos_he_retidos(_retidos_he, empresa.pk)))
-                return HttpResponse(format_html(
-                    '<h1>Nenhum colaborador elegível para o TXT</h1>'
-                    '<p>O administrador pode decidir os dias de hora extra abaixo.</p><ul>{}</ul>'
-                    '<p><a href="{}">Voltar à exportação</a></p>', lista, reverse('folha:exportar')))
             return resposta_acao(request, ok=False, msg='Nenhum evento a exportar. Verifique se os fechamentos tem dados calculados.', redirect_url=reverse('folha:exportar'))
 
```

**9. Retirar a projeção do motivo no retrato.** O mapa perde `he_sem_decisao`. A matriz exige tipo `hora_extra`, dono `admin` e destino diário. `app/folha/tests/test_he_retem_so_o_colab.py:395`, `app/folha/retrato_folha.py:258`.

```diff
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -256,5 +256,4 @@
     'nao_homologado': 'cadastro',
     'ferias_com_batida': 'ferias',
-    'he_sem_decisao': 'hora_extra',
 }
 
```

## 17/12 16:26 · sessao 4ab5d5be62a2 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: fazer os moldes respeitarem o rc, serializar o carimbo e exigir medição no pouso | onde: bin/regua.sh:85

**BLOQUEIA**

1. **OK antigo ainda libera os moldes.** Se o diretório impede `unlink`, o `rm` falha e a régua aborta antes de medir. Os moldes descartam o rc e aceitam o `OK` que ficou. `bin/regua.sh:80–88` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69`
2. **Duas réguas pioram em relação à main.** A guarda o OK, mede verde e pausa antes de repor. B mede vermelho e grava `FALHOU`. A então repõe o OK antigo por cima. Na main, a medição viva ficava sob a trava. `bin/regua.sh:80–88,109–149` `x_1_diff.txt`, hunk `-130`
3. **Inventário pode dizer `OK e MORDE` nas duas portas.** Contraexemplo além dos mutantes, simulado em memória: as duas chamadas retornam 137, ambas imprimem o prefixo `OK` e a segunda só menciona `ponto_decisaohe.motivo` num traceback. As duas passam. O selo descarta os retornos e aceita a menção ao campo como prova. `bin/tests/test_inventario_pessoal_no_commit.sh:34–46,103–105,138–148`
4. **A jaula ficou verde sem medir.** O inventário avisa e sai 0 sem Docker, onde a versão anterior barrava. A bateria chama sem argumento, esconde a saída verde e conta o selo como verde. A régua mede os três com `--viva` antes de `JA VERDE`. A volta de pouso lê a jaula e chama a suíte, e o pre-push roda o arsenal Django. Medição obrigatória no pouso [nao verificado]. `bin/tests/test_inventario_pessoal_no_commit.sh:94–103` `bin/suite_impacto_host.sh:24–44,68–75` `bin/volta_intermediaria.sh:74–79` `bin/suite.sh:813–828` `bin/regua.sh:109–140` `bin/pre-push.sh:159–201`

**Conferido.** Após remoção bem-sucedida, em execução isolada, sinal, saída antecipada ou falha de escrita deixam o caminho sem OK antigo. Isso inclui `--force` e `--only`. Com carimbo ausente, o pre-push roda o arsenal, os moldes barram e a jaula independe do carimbo. `bin/regua.sh:46–63,80–88,124–140,227–243` `bin/pre-push.sh:51–75,159–188` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69` `bin/suite_impacto_host.sh:6–45`

**Inventário.** `TENANT_APPS` é literal. O checador usa `_meta` e barra universo vazio. A contagem no Docker real [nao verificado]. O selo escreve temporários no host e roda em container descartável, com código `:ro`, rede desativada e logs no tmpfs. `app/config/settings/saas.py:34–53,118–139,160–163` `bin/inventario_pessoal_dos_modelos.py:33–85` `bin/tests/test_inventario_pessoal_no_commit.sh:31–39,49–55,117–133`

**FILA 3.** Na publicação ficam o logging do `manage.py`, o caminho literal no diagnóstico e o temporário bruto que pode sobrar após `SIGKILL`. `bin/tests/test_publicacao_sem_nome.sh:124–138,169–190` `app/manage.py:7–18` `app/config/settings/saas.py:118–139,160–163`

Reexecução da bateria, dos 14 mutantes e medição em produção [nao verificado].

## 17/12 16:24 · sessao 543c4abfa599 · DESLIGADO-PORTA-DO-CHAMADO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/chamados/signals.py:143

## 1. Já faz?

**A main já protege a retenção da folha e já tem uma cascata de desligamento. O buraco está nas portas de atendimento e no passivo que a cascata deixa vivo.** O juiz lê a situação gravada. A retenção por espelho devolve vazio para desligado, inclusive quando pedem os dias, e o mesmo cálculo alimenta o informativo de rescisão. A base congelada mostra que agendar registra a intenção e efetivar bloqueia acesso, registra histórico e fecha o vínculo. A cascata já tenta fechar disputas antes dos chamados e o receiver da base retoma as regularizações confirmadas após o commit. `app/colaboradores/services/desligamento.py:27` `app/folha/export.py:1311` `app/folha/export.py:1350` `app/chamados/tests/e4b_c12_base.json:14` `app/chamados/tests/e4b_c12_base.json:12`

**O que falta na main.** A cascata antiga pula a disputa com resposta sem veredito. Uma pergunta viva ancorada também pode impedir o fecho do chamado, inclusive quando a disputa dela já fechou. O próprio S89 cria um chamado para o desligado depois da cascata. Já havia recusas em caminhos de renascimento automático. O backlog pede levar a decisão às portas comuns `criar` e `abrir`, exigir autor autorizado e motivo do próprio ato para reabrir chamado, vedar a reabertura de disputa e encerrar o passivo com trilha e reversão. O S89 passa a ser histórico informativo. `app/chamados/tests/e4b_c12_base.json:14` `app/chamados/models.py:1084` `app/docs/BACKLOG.md:2344` `app/docs/CORTES.md:562` `app/docs/LEIS.md:59` `app/docs/LEIS.md:65` `app/docs/LEIS.md:153`

**A medida disponível é antiga.** O RELATO registra **437 chamados abertos de 259 desligados, 301 pós-demissão**, em 27/11. O x_4 registra 435 desligados, 519 disputas abertas no tenant e 466 perguntas em disputa fechada com âncora viva. Esses dois últimos universos incluem outros donos. O estoque atual, o recorte 09–11 e os minutos atribuíveis estão **[nao verificado]**. A cópia contém o código da candidata e um texto congelado da c11 de outra obra. A identidade exata da main em produção e o total de 102 arquivos no diff **[nao verificado]**. `app/docs/RELATO.md:8269` `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:3`

## 2. Quanto afeta?

A sonda usa as janelas de competência da empresa, lê os juízes reais e imprime só agregados. Usa a competência do fato, mantém um balde sem competência e compara os atos documentados com a **data local de demissão**. Atos no mesmo dia e cronologia sem prova ficam visíveis. Uma disputa pode aparecer em mais de uma competência. A união de colaboradores deduplica o conjunto inteiro. `app/docs/LEIS.md:77` `app/ponto/janelas.py:66` `app/chamados/juizes.py:90` `app/chamados/models.py:330` `app/chamados/models.py:3693`

| Bloqueio | O que a sonda consegue medir na main |
|---|---|
| **1. Retomada** | Lotes confirmados sem materialização, com disputa aberta e sem batida ligada aos itens, no total e de desligados. Lotes com vínculo parcial saem em contador próprio. O efeito em minutos exige saber quais atos a retomada aceitaria, inclusive correções e remoções. `app/chamados/services/regularizacao_ext.py:118` `app/chamados/services/regularizacao_ext.py:127` `app/chamados/services/regularizacao_ext.py:214` |
| **2. Dia divergente** | Perguntas com dia do juiz diferente do gravado, destacando episódio e seleção para cascata. Isso mede a forma da linha. Reapresentação pelo cron e eleição da mesma pergunta canônica são condições adicionais. `app/chamados/services/fio.py:1454` `app/chamados/services/fio.py:2135` `app/chamados/models.py:3580` `app/ponto/management/commands/marcar_foto_ausente_retro.py:94` |
| **3. Costura e rechaveamento** | Candidatas atuais de ida, pelo leitor C11 e pelo classificador da migração. O alcance da reversão depende dos lotes gravados antes de cada ida. A sonda aceita esses registros em memória e mede as guardas de entrada observáveis. Sem os lotes, o alcance das reversões fica **[nao verificado]**. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:130` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503` |
| **4. Vários dias** | Pares colaborador–motivo com vários dias, tanto no detector atual como nos contextos de disputas abertas. Também conta os dias que ainda acusam pelo juiz. O falso sucesso do repasse após readmissão exige reproduzir o percurso. `app/chamados/detector_anomalias.py:29` `app/chamados/services/disputa_emissao.py:261` `app/chamados/services/disputa_emissao.py:1395` `app/chamados/services/acoes_disputa.py:236` |
| **5. POST combinado** | Mensagem e transição no mesmo POST, seguidas de recusa, **não se medem em tabela**. A mensagem que a k4 descarta pode sequer chegar ao escritor. `app/templates/chamados/detalhe_local.html:381` `app/chamados/services/acoes_chamado.py:298` `app/chamados/services/acoes_chamado.py:315` `app/chamados/services/fio.py:987` |
| **6. Histórico acima de 400** | Desligados cujo informativo excederia 400 caracteres ao liquidar o estoque atual. Usa o texto da k4, a leitura composta da resposta e o tamanho do campo. Quando a autoria falta, distingue excesso certo de excesso possível. É uma projeção sobre o estoque de hoje. `app/colaboradores/services/desligamento.py:230` `app/colaboradores/services/desligamento.py:264` `app/colaboradores/models.py:579` `app/templates/colaboradores/partials/painel_vinculo.html:59` |

**Folha.** Para o defeito original, a função real prova **zero dias retidos por espelho** de desligado. Isso não resolve a pergunta sobre minutos. Para **5 e 6**, o efeito direto da perda da mensagem ou do truncamento é **zero colabs e zero minutos** em cada competência. Os ramos em questão alteram a ocorrência ou o texto do histórico, enquanto o mensal deriva minutos de batidas, ausências e jornada. Para **original, 1, 2, 3 e 4**, o delta causal em produção fica **[nao verificado]**. A sonda devolve colabs expostos e, por campo, minutos do mensal **calculado hoje menos gravado**, sem atribuir essa diferença à obra. O comparador causal existente pede uma mutação dentro de uma transação com rollback. O materializador, as costuras e os emissores têm escrita, inclusive no caminho chamado de *dry* da migração. `app/folha/export.py:1331` `app/ponto/services/fechamento.py:842` `app/ponto/services/fechamento.py:965` `app/ponto/services/fechamento.py:1136` `app/chamados/services/acoes_chamado.py:315` `app/colaboradores/services/desligamento.py:270` `app/ponto/services/diff_frota.py:45` `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:5`

Cole no processo Django já iniciado no tenant. A sonda usa uma transação PostgreSQL somente leitura, fixa um núcleo, limita consultas e devolve resultado parcial se atingir o orçamento. O tempo para completar no tenant e a execução contra a main **[nao verificado]**. O modo de cálculo usado é o mesmo leitor do mensal que aceita escopo por colaborador e propaga a falha. `app/ponto/services/fechamento.py:627` `app/ponto/services/fechamento.py:699` `app/ponto/services/fechamento.py:1530`

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
import os
import signal
from collections import Counter, defaultdict
from contextlib import contextmanager
from datetime import date
from decimal import Decimal

from django.db import connection, transaction
from django.db.models import Exists, OuterRef, Q
from django.utils import timezone

from chamados.catalogo.motor import NAO_FECHADOS, TERMINAIS, VIVOS
from chamados.detector_anomalias import detectar_anomalias
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.management.commands.migrar_data_evento_dia_do_turno import (
    Command as MigracaoDia, MOTIVOS, classificar,
)
from chamados.models import (
    ChamadoColaborador as Chamado, DecisaoPergunta, DisputaSupervisao as Disputa,
    EpisodioSemDiaDoTurno, FatoEmOutroDia, PerguntaDisputa as Pergunta,
    RegularizacaoExterna, RegularizacaoItemBatida,
)
from chamados.services.fio import (
    chamado_que_lista, dia_do_turno_da_linha, violacao_de_saida,
)
from chamados.services.painel import qs_na_fila
from colaboradores.models import Colaborador, HistoricoVinculo
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from escala.services.cadastro_realidade import _folga_nao_definida_sem_porta
from escala.servico_jornada import classificar_falta
from folha.export import motivos_retencao_celula
from ponto.janelas import janela_fechamento
from ponto.models import Batida, FechamentoMensal
from ponto.services.fechamento import (
    competencia_do_fato, empresas_exportadas_no_escopo, recalcular_fechamento_mes,
)
from ponto.turnos import dia_do_turno_da_batida


NAO_VERIFICADO = "[nao verificado]"


class PrazoDaSonda(BaseException):
    pass


def interromper_sonda(*_):
    raise PrazoDaSonda()


def medir(schema, ano=2026, reversao_beco=None, reversao_dia=None):
    # Reversões opcionais já em memória. Beco: {"itens": [...]}. Dia: [...].
    # app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:96
    # app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503
    if (connection.vendor != "postgresql" or connection.in_atomic_block
            or not connection.get_autocommit()
            or getattr(connection, "schema_name", None) != schema
            or schema == "public"):
        return {"erro": "use a conexão PostgreSQL do tenant, fora de atomic"}

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    meses = {f"{ano}-{mes:02d}" for mes in (9, 10, 11)}
    etapas = set()
    erros = Counter()
    colabs_com_erro = defaultdict(set)
    contagens = Counter()
    registros = defaultdict(dict)
    folha = {}
    comp_cache = {}
    estrutura = {}
    estado = "concluida"
    fase = "inicio"

    @contextmanager
    def leitura(etapa, cid=None):
        try:
            with transaction.atomic():
                yield
        except Exception as exc:
            erros[etapa, type(exc).__name__] += 1
            if cid is not None:
                colabs_com_erro[etapa].add(cid)

    def competencia(c, dia):
        if dia is None:
            return "sem_competencia"
        chave = (c.empresa_id, dia)
        if chave not in comp_cache:
            mes, ano_do_fato = competencia_do_fato(c, dia)
            comp_cache[chave] = f"{ano_do_fato}-{mes:02d}"
        return comp_cache[chave]

    def contar(grupo, chave, c, dias, cronologia=None):
        comps = {competencia(c, dia) for dia in dias} or {"sem_competencia"}
        for comp in comps:
            registros[grupo, comp][chave] = (c.pk, cronologia)

    def trilha(modelo, ids, acoes):
        return (LogAuditoria.objects.filter(modelo=modelo, objeto_id__in=ids,
                                           acao__in=acoes)
                .order_by("criado_em", "pk")
                .values_list("objeto_id", "acao", "criado_em", "valor_antes",
                             "valor_depois"))

    def cronologia(c, nasceu, reabriu):
        # Datas civis. Ausência de evento na trilha não prova ausência do ato.
        def comparar(instante):
            if instante is None or not c.data_demissao or timezone.is_naive(instante):
                return "sem_prova"
            dia = timezone.localdate(instante)
            if dia > c.data_demissao:
                return "depois"
            if dia == c.data_demissao:
                return "mesmo_dia"
            return "antes"

        return comparar(nasceu), comparar(reabriu)

    perguntas = Pergunta.objects.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "batida_origem", "celula",
    )

    cpu = os.sched_getaffinity(0)
    velho_log = logging.root.manager.disable
    velho_sinal = signal.signal(signal.SIGALRM, interromper_sonda)
    try:
        os.sched_setaffinity(0, {min(cpu)})
        logging.disable(logging.CRITICAL)
        # Reserva 60 s para cancelar uma consulta e devolver o parcial.
        signal.setitimer(signal.ITIMER_REAL, 840)
        with transaction.atomic():
            with connection.cursor() as cur:
                cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                cur.execute("SET LOCAL statement_timeout = '40s'")
                cur.execute("SET LOCAL lock_timeout = '3s'")

            colabs = Colaborador.objects.select_related("empresa").order_by("pk")
            desligados = set(colabs.filter(esta_desligado(filtro=True))
                             .values_list("pk", flat=True))
            selecionadas = set()

            # Original e B6. app/colaboradores/services/desligamento.py:226,284
            # app/chamados/models.py:2102,3688,4231,5149,5218
            fase = "original_e_B6"
            for c in colabs.filter(pk__in=desligados).iterator(chunk_size=100):
                with leitura(fase, c.pk):
                    chs = dict((ch.pk, ch) for ch in Chamado.objects.filter(
                        colaborador=c, status_local__in=NAO_FECHADOS
                    ).select_related("celula"))
                    ds = {d.pk: d for d in Disputa.objects.filter(
                        colaborador=c, fechada_em__isnull=True
                    ).select_related("chamado__celula")}
                    ancora = (Q(chamado_destino_id__in=chs)
                              | Q(chamado_destino__isnull=True, disputa__chamado_id__in=chs))
                    ps = list(perguntas.filter(
                        Q(disputa_id__in=ds) | ancora
                        | (Q(colaborador=c) & Pergunta.q_vivas())
                    ).prefetch_related("decisoes").order_by("pk"))
                    reab_ch = {}
                    for pk, _, ts, antes, depois in trilha(
                        "ChamadoColaborador", chs, ["estado_chamado"]
                    ):
                        if ((antes or {}).get("status_local") in TERMINAIS
                                and (depois or {}).get("status_local") in VIVOS):
                            reab_ch[pk] = ts
                    for ch in chs.values():
                        if ch.status_local in VIVOS:
                            contar("original_chamado", ch.pk, c,
                                   [dia_do_fato(ch, fortes=True)],
                                   cronologia(c, ch.criado_em, reab_ch.get(ch.pk)))

                    nascimentos = {}
                    for pk, _, ts, _, _ in trilha(
                        "PerguntaDisputa", [p.pk for p in ps], ["pergunta_emitida"]
                    ):
                        nascimentos.setdefault(pk, ts)
                    dias_disputa = defaultdict(set)
                    candidatas = []
                    for p in ps:
                        destino = p.chamado_destino or p.disputa.chamado
                        if p.disputa_id in ds and p.data_evento is not None:
                            dias_disputa[p.disputa_id].add(p.data_evento)
                        if (chamado_que_lista(p) in chs or
                                (p.disputa_id in ds and
                                 (destino is None or destino.colaborador_id == c.pk))):
                            candidatas.append(p)
                        if p.colaborador_id == c.pk and pergunta_viva(p, hoje=hoje, agora=agora):
                            reab = max((a.ato_em for a in p.decisoes.all()
                                        if a.ato == DecisaoPergunta.REABERTURA), default=None)
                            contar("original_pergunta", p.pk, c, [p.data_evento],
                                   cronologia(c, nascimentos.get(p.pk), reab))

                    # Disputa aberta hoje e com fecho documentado depois da demissão
                    # necessariamente voltou a abrir depois desse fecho.
                    voltas = {}
                    for pk, _, ts, _, _ in trilha(
                        "DisputaSupervisao", ds, ["disputa_fechada", "reabrir_disputa_admin"]
                    ):
                        voltas[pk] = ts
                    for d in ds.values():
                        dias = dias_disputa[d.pk]
                        if d.chamado_id:
                            dch = dia_do_fato(d.chamado, fortes=True)
                            if dch is not None:
                                dias.add(dch)
                        contar("original_disputa", d.pk, c, dias,
                               cronologia(c, d.aberta_em, voltas.get(d.pk)))

                    corte = DecisaoPergunta.instante_do_silencio(agora, candidatas)
                    respondidas = {p.pk for p in Disputa.sem_veredito_entre(
                        candidatas, agora=corte
                    )}
                    fecha = [p for p in candidatas if p.pk in respondidas
                             or pergunta_viva(p, hoje=hoje, agora=corte)]
                    selecionadas.update(p.pk for p in fecha)

                    if not c.data_demissao:
                        contagens["B6_sem_data_demissao"] += 1
                        continue
                    h = (HistoricoVinculo.objects.filter(
                        colaborador=c, data=c.data_demissao, motivo="desligamento"
                    ).exclude(obs__startswith="AGENDADO (aviso previo):")
                         .select_related("registrado_por").order_by("-pk").first())
                    autoria = (None if h is None else
                               h.registrado_por.username if h.registrado_por_id else "Sistema")
                    texto = (f"Encerrado por desligamento em {c.data_demissao:%d/%m/%Y}."
                             f" Motivo: {(c.motivo_desligamento or '')[:220]}."
                             " Responsável: .")
                    if fecha:
                        texto += f" Perguntas encerradas: {len(fecha)}."
                    for p in fecha:
                        lida = DecisaoPergunta.composta(p, agora=corte)
                        texto += (f" {p.data_evento or 'Sem dia'}, pergunta #{p.pk}."
                                  f" Resposta: {lida.resposta_colab or 'sem resposta'}.")
                    limite = HistoricoVinculo._meta.get_field("obs").max_length
                    minimo = len(texto) + len((autoria or "")[:60])
                    maximo = minimo if autoria is not None else minimo + 60
                    if maximo > limite:
                        grupo = "B6_excede" if minimo > limite else "B6_depende_autoria"
                        contar(grupo, c.pk, c, [c.data_demissao])

            etapas.add(fase)

            # B1. app/chamados/services/regularizacao_ext.py:118,222
            fase = "B1"
            with leitura(fase):
                abertas = Disputa.objects.filter(
                    colaborador_id=OuterRef("colaborador_id"), fechada_em__isnull=True)
                lotes = RegularizacaoExterna.objects.filter(
                    status="confirmada", materializada_em__isnull=True
                ).filter(Exists(abertas)).select_related("colaborador__empresa").prefetch_related("itens")
                for reg in lotes.iterator(chunk_size=200):
                    c = reg.colaborador
                    itens = list(reg.itens.all())
                    if any(i.batida_entrada_id or i.batida_saida_id for i in itens):
                        contagens["B1_com_batida_ligada_a_item"] += 1
                        continue
                    dias = [i.data for i in itens]
                    contar("B1_total", reg.pk, c, dias)
                    if c.pk in desligados:
                        contar("B1_desligado", reg.pk, c, dias)
                etapas.add(fase)

            # B2. app/chamados/services/fio.py:1454,1484,2135
            fase = "B2"
            for c in colabs.iterator

[truncado em 20000 de 38789 caracteres]

## 17/12 16:23 · sessao 294339aeec2b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:85

A régua guarda o carimbo em memória e o remove antes do primeiro selo. Se a remoção falhar, sai com `rc=1` antes de medir. As escritas usam um temporário no mesmo diretório e `mv`. No atalho `JA VERDE`, a régua repõe os bytes originais e, se a reposição falhar, avisa e mantém `rc=0`. O inventário pessoal entrou na lista literal de selos vivos. `bin/regua.sh:56`, `bin/regua.sh:80`, `bin/regua.sh:112`, `bin/regua.sh:130`

O selo candidato saiu com `rc=1` contra a base e `rc=0` com a mudança. Apliquei cada mutante abaixo em uma cópia descartável e observei o RED correspondente. Suite completa, ambiente vivo e certificação pelo Code e pelo Opus [nao verificado]. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:106`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:362`

**(a) Sinal durante a medição.** Pular a remoção sob `--force` faz o `TERM` deixar o carimbo `OK` presente, embora a régua saia com `rc=143`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:219`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -82,7 +82,7 @@
 if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
   _carimbo=$(base64 -- "$STAMP") || _carimbo=
 fi
-if ! rm -f -- "$STAMP"; then
+if [ "$FORCE" != "--force" ] && ! rm -f -- "$STAMP"; then
   echo "REGUA VERMELHA: nao consegui remover o carimbo $STAMP; suite nem rodou." >&2 [nao verificado]
   exit 1
 fi
```

**(b) Remoção impossível.** Retirar o `exit 1` faz a régua chamar os selos após a falha de remoção. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:235`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -84,7 +84,6 @@
 fi
 if ! rm -f -- "$STAMP"; then
   echo "REGUA VERMELHA: nao consegui remover o carimbo $STAMP; suite nem rodou." >&2 [nao verificado]
-  exit 1
 fi
 
 if ! _SELO_PROC="$("$(dirname "${BASH_SOURCE[0]}")/selo_integrador_empurra.sh" 2>&1)"; then
```

**(c) Escrita parcial de `FALHOU`.** Ignorar o erro de escrita permite que o `mv` publique o carimbo parcial. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:254`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -56,7 +56,7 @@
 _gravar_carimbo() {
   local temporario
   temporario=$(mktemp -- "${STAMP}.XXXXXX") || return 1
-  if "$@" >| "$temporario" && mv -fT -- "$temporario" "$STAMP"; then
+  if { "$@" >| "$temporario" || :; } && mv -fT -- "$temporario" "$STAMP"; then
     return 0
   fi
   rm -f -- "$temporario"
```

**(d) `JA VERDE`.** Retirar a reposição derruba a comparação byte a byte e o caso que exige aviso quando o `mv` falha. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:163`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:175`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -128,9 +128,6 @@
 
 # O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
 if [ "$_carimbo_lido" = 1 ] && [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
-  if ! _gravar_carimbo base64 -d <<< "$_carimbo"; then
-    echo "AVISO: o carimbo nao voltou ao fim da medicao viva." >&2
-  fi
   AGORA=$(date +%s)
   MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
   echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
```

**(e) Terceiro selo.** Retirar o inventário da lista viva deixa a régua sair com `rc=0` tanto quando o selo reprova quanto quando o arquivo some. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:203`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:264`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -109,7 +109,7 @@
 # Os tres selos sao obrigatorios na raiz viva.
 if ! (
   cd -- "$(dirname "$APP")" || exit 1
-  for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh bin/tests/test_inventario_pessoal_no_commit.sh; do
+  for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh; do
     if [ ! -f "$_selo" ]; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} ausente; suite nem rodou." [nao verificado]
       exit 1
```

## 17/12 16:16 · sessao 27c102fce023 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: invalidar o OK antes da medição e eliminar os rastros da coleta | onde: bin/regua.sh:84

**BLOQUEIA**

- **x_3 nº 2 — OK sobrevive ao vermelho.** `bash -uC` com remoção disponível apaga o carimbo, mas, se escrita e remoção falham, a régua só avisa e sai. Um sinal após imprimir o vermelho e antes de abrir o carimbo também preserva o OK. Falta de espaço após truncar deixa arquivo vazio ou parcial. Os moldes ignoram o retorno e consultam o carimbo. `bin/regua.sh:97–117` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185–203` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69`
- **x_3 nº 4 — escrita indireta no container.** A coleta direta agora usa stdout. O dublê barra `docker cp` e escrita explícita, e lista vazia ou sem marca cai. Com os settings padrão, porém, o próprio `manage.py` inicializa logging que pode criar arquivos em `/app/logs`. O efeito no container vivo fica [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:63–79,103–106,125–157` `app/manage.py:7–18` `app/config/settings/saas.py:117–143,160–167`
- **Nome na saída de falha — contraexemplo além dos onze.** Um arquivo rastreado, ausente do disco, com nome de colaborador no caminho sai literalmente no diagnóstico e na saída da régua. O JSON bruto também fica em `$TMP/coleta` no host até o `EXIT`. Um `SIGKILL` pode deixá-lo lá. `bin/tests/test_publicacao_sem_nome.sh:125–137,169–190` `bin/regua.sh:97–100`

**CONFERIDO**

- **x_3 nº 1 e nº 3 curados na origem.** Retirar só o selo de publicação barra antes de `JA VERDE`. `grep` com rc 2 barra no vivo e na candidata. `bin/regua.sh:92–100,121` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:39–42,97–98,206–212,229–232,291–295`
- **Carimbo.** `FP` e `ARVORE_FP` são calculados antes do `source` e alimentam a escrita final. O par `REGUA_FP`/`REGUA_ARVORE` antigo fica fora dessa escrita com o carimbo canônico. Como `. "$STAMP"` executa shell, conteúdo fora do formato pode alterar `APP`, `FP` ou `STAMP` antes dos usos seguintes. `bin/regua.sh:38–45,84–112,226–238`
- A busca na cópia retornou zero ocorrências de `SELO_HOST_VIVA`, `/tmp/nomes_selo.json` e `/tmp/n_selo.py`. A régua chama os dois selos literalmente. `bin/regua.sh:89–97`

**FILA 1** — Lançador efetivo do pouso [nao verificado]. O caminho lido da jaula chama os selos sem argumento. `bin/volta_intermediaria.sh:74–78` `bin/suite_impacto_host.sh:24–25,68–70`

Execução dos contraexemplos e reexecução dos onze mutantes [nao verificado]. Usei o resultado fornecido em `x_5_red.txt:1–36`.

## 17/12 16:15 · sessao d22ff432c279 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 8 | proximo: restaurar a retomada pós-commit da regularização confirmada | onde: app/chamados/signals.py:143

### BLOQUEIO

1. **A cascata deixa regularização confirmada sem batida.** A web e a API gravam `confirmada` antes de tentar materializar. Se existe disputa aberta, a tentativa devolve sem inserir a batida. Na base, fechar a disputa pela cascata acionava a retomada pós-commit. A obra pula esse receiver e fecha a última disputa sem chamar a retomada por outra via. O teste existente prova que o fechamento comum retoma o lote e insere a batida. A regressão tem produtor real para o mesmo colaborador e pode deixar o espelho sem uma marcação já confirmada. Valor em folha em produção [nao verificado]. `app/chamados/views_regularizacao.py:192` `app/api/views.py:2978` `app/chamados/services/regularizacao_ext.py:121` `app/chamados/services/regularizacao_ext.py:360` `app/colaboradores/services/desligamento.py:257` `app/chamados/signals.py:133` `app/chamados/tests/test_reg_externa_disputa_beco.py:150`

2. **O contrato do passo N pode transformar o reuso em erro.** A identidade por episódio segue o dia que o juiz atribui à batida, mesmo quando a pergunta conserva outra data gravada. `_nascer` devolve a encerrada intacta com o dia atual do juiz. Se as datas divergem, `_sob_contrato` levanta `SemDiaNaSaida` antes de o chamador poder reconhecer a via. No trecho anterior de x_3, o retorno da encerrada passava sem erro. O comando real de selfie retroativa reapresenta o mesmo episódio e não captura essa exceção. O teste novo cobre a igualdade entre o dia gravado e o do juiz. O percurso com a divergência e a via juntos [nao verificado] por execução. `app/ponto/turnos.py:3079` `app/ponto/turnos.py:3114` `app/chamados/services/fio.py:1463` `app/chamados/services/fio.py:2332` `app/chamados/models.py:3470` `app/chamados/models.py:3582` `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` `app/chamados/tests/test_raiz_disputa_costura.py:164`

3. **A costura direta ainda grava sobre pergunta encerrada.** `reapontar_resolvedora` trava C, mas não barra a via antes de salvar destino e lavra. O `--reverter` de `reatar_beco_folga_ao_limbo` é um chamador real: o apply gera o arquivo e a reversão aceita a linha se ela ainda aponta para o pai. Se houve desligamento entre os dois atos e o destino anterior era nulo, a reversão passa pela guarda do destino nulo, troca a âncora e relavra a pergunta encerrada. O mesmo buraco de guarda existe em `rechavear_data_evento`, que relê a linha antes de gravar. Execução desses casos em produção [nao verificado]. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:87` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123` `app/chamados/juizes.py:2595` `app/chamados/services/fio.py:1190` `app/chamados/services/fio.py:1254` `app/chamados/services/fio.py:1340` `app/chamados/services/fio.py:1092`

4. **A pergunta protegida ainda dá resultado incorreto na emissão e no repasse.** Na emissão, a recusa é acumulada por motivo. Uma identidade encerrada pode abortar o agregado antes da leitura de `entradas_pendentes`, ou retirar da leitura todos os dias daquele motivo. O detector real entrega vários dias no mesmo `orfao_14h`, e a leitura posterior julga cada dia separadamente. No repasse do caso `i_14`, a porta conserva o chamado de origem aberto, mas persiste a disputa sem perguntas, fecha-a com a justificativa de que o juiz não apontou marco faltante e devolve um objeto. A ação web anuncia sucesso e que o colaborador foi notificado, embora esse ramo retorne antes do push. O próprio teste demonstra dois marcos faltantes e zero perguntas na nova disputa. `app/chamados/detector_anomalias.py:32` `app/chamados/services/disputa_emissao.py:261` `app/chamados/services/disputa_emissao.py:732` `app/chamados/services/disputa_emissao.py:753` `app/chamados/services/disputa_emissao.py:1396` `app/chamados/services/acoes_disputa.py:228` `app/chamados/tests/test_desligado_porta_do_chamado.py:300` `app/chamados/tests/test_desligado_porta_do_chamado.py:341`

5. **Uma recusa de status passou a descartar a mensagem do DP.** No diff fornecido, a base gravava a mensagem antes de tentar a transição. Agora, no detalhe e no fio, um `ValueError` devolve a resposta antes da gravação da mensagem. Isso vale também para colaborador ativo e para recusas que já existiam. O formulário permite enviar os dois campos no mesmo POST. `app/templates/chamados/detalhe_local.html:381` `app/chamados/models.py:166` `app/chamados/services/acoes_chamado.py:298` `app/chamados/services/acoes_chamado.py:315` `app/chamados/services/fio.py:987` `app/chamados/services/fio.py:1000`

6. **O informativo que substitui S89 pode perder dia, pergunta ou resposta no histórico entregue ao DP.** A cascata concatena todos os itens e corta o texto em 400 caracteres. A lista integral fica no JSON de auditoria, enquanto a URL do push abre o painel cujo histórico usa `h.obs`. Várias perguntas ou uma resposta longa bastam para cortar o conteúdo exigido pela D4 nesse destino. `app/chamados/models.py:3050` `app/colaboradores/services/desligamento.py:264` `app/colaboradores/services/desligamento.py:273` `app/colaboradores/views.py:325` `app/templates/colaboradores/partials/painel_vinculo.html:59`

### FILA

| Item | Resultado |
|---|---|
| 1. Laudo anterior **3**, ordem composta | O S143 já segura C, disputas abertas e chamados quando chama o resolvedor. A reabertura ainda pode acrescentar uma disputa fechada depois do chamado. O ciclo entre dois donos exige uma ligação cruzada. x_7 informa zero ligações cruzadas nas três relações medidas e 466 perguntas de disputa fechada com âncora viva. Os 466 mostram a forma do estoque. Deadlock, falha de commit ou alteração financeira nesse estoque [nao verificado]. `app/chamados/services/disputa_emissao.py:2142` `app/chamados/services/disputa_emissao.py:2322` `app/chamados/models.py:1560` `app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:20` |
| 2. Laudo anterior **4**, conversa estrangeira | A cascata pode preservar a linha estrangeira e fechar a disputa que a contém. O app deixa de oferecer a muda como pendente quando a disputa fecha. x_7 informa zero âncoras estrangeiras. As portas normais de criação e costura recusam o destino de outro dono. Produtor normal do cruzamento e dano financeiro [nao verificado]. `app/colaboradores/services/desligamento.py:256` `app/colaboradores/services/desligamento.py:299` `app/chamados/services/pergunta_no_app.py:106` `app/chamados/models.py:3490` `app/chamados/services/fio.py:1175` |
| 3. Laudo anterior **7**, matrícula nula | O ramo de `save` da matrícula vazia tenta travar o dono da maior matrícula. Se ele está fora do fecho da cascata, a reentrada recusa e as três tentativas podem terminar em erro. O campo admite nulo, mas x_7 não mede matrícula e um produtor nas portas normais [nao verificado]. A falha desfaz a efetivação inteira. `app/colaboradores/models.py:302` `app/colaboradores/models.py:427` `app/chamados/models.py:3270` `app/colaboradores/services/desligamento.py:154` |
| 4. Backfill da lavra | `--apply` calcula na leitura e grava `veredito_lavrado`, `julgado_em` e `janela_expira_em` por `bulk_update`, sem C. O escritor já existia na base conforme o diff fornecido. A obra muda o resultado do juiz para a nova via, portanto muda quais linhas podem entrar no lote. A janela de corrida do escritor permanece e dano adicional atribuível ao diff [nao verificado]. `app/chamados/management/commands/backfill_veredito_lavrado.py:102` `app/chamados/management/commands/backfill_veredito_lavrado.py:143` `app/chamados/veredito_lavrado.py:237` `app/chamados/juizes.py:774` |
| 5. Batida de chão nas bordas antigas | A porta de registro conserva dedup e colisão e não veta pela situação. As duas APIs já recusavam o cadastro lido como desligado antes do registro. Assim, uma batida já admitida segue apesar da recusa do sinal, mas entrada por todas as bordas após o bloqueio de acesso [nao verificado]. `app/ponto/registro_batida.py:186` `app/ponto/registro_batida.py:213` `app/api/views.py:409` `app/api/views_core.py:392` `app/ponto/tests/test_desligado_recusa_sinalizacao.py:90` |
| 6. Mutante `c_06` | x_9 registra que o teste o derruba. O caso força `_veto_da_regua` para um chamado de ativo cujo contexto real contém `pendentes` e `total`, sem dia. O juiz real exige dia forte e, sem ele, devolve `None` para o veto. A outra guarda exige célula, também ausente nesse percurso. O teste prova o tratamento de um retorno forçado. A corrida com desligamento e a preservação da batida têm cobertura própria. `app/ponto/tests/test_desligado_recusa_sinalizacao.py:114` `app/ponto/views.py:302` `app/chamados/models.py:1213` `app/chamados/models.py:1237` `app/chamados/juizes.py:118` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:103` |
| 7. Escritor de resposta legada | `carimbar_resposta_pela_trilha` relê sob C e grava o instante da resposta sem ler a via. Seu comando exige o conjunto histórico exato de PKs e uma nota correspondente. Linha encerrada que ainda satisfaça esse recorte em produção [nao verificado]. `app/chamados/services/disputa_emissao.py:1904` `app/chamados/services/disputa_emissao.py:1920` `app/chamados/management/commands/curar_perguntas_em_limbo.py:46` |
| 8. Token FCM na FK carregada | A atualização na instância alcança empresa e situação. O push ainda pode ler o token da instância original, como na base indicada pelo diff. Uso de token velho em produção [nao verificado]. `app/chamados/services/trava_do_colaborador.py:148` `app/chamados/services/disputa_emissao.py:2028` `app/chamados/fcm_utils.py:101` |

### Bloqueios anteriores e passo N

| Bloqueio anterior | Veredito na cópia |
|---|---|
| **1** | **Curado.** `abrir` trava e julga antes do primeiro SELECT de chamado. O teste captura SQL e exige a ausência dessa busca no veto. O sinal web também serializa a guarda, a busca e a renovação do contexto. `app/chamados/models.py:1000` `app/chamados/tests/test_desligado_porta_do_chamado.py:65` `app/ponto/views.py:306` |
| **2** | **Curado para a corrida descrita.** A sonda de estoque roda depois de C e depois da guarda de desligamento. Os dois testes cobrem estoque que cresce enquanto o emissor espera C, com dono ativo e com desligamento vencedor. `app/chamados/services/disputa_emissao.py:678` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:153` |
| **5** | **Curado nas portas nomeadas, parcial no conjunto de escritores.** Validar, recusar, conferir data, foto e resposta automática leem a via sob a trava. A canônica encerrada sai antes da costura de `_nascer`. A costura direta ainda está no bloqueio 3 deste laudo. `app/chamados/services/validacao.py:768` `app/chamados/services/validacao.py:989` `app/chamados/services/validacao.py:1109` `app/api/foto_recebida.py:71` `app/chamados/services/disputa_emissao.py:1873` `app/chamados/models.py:3582` |
| **6** | **Curado.** O memo voltou a usar `estampa_das_travas`. O selo audita o próprio módulo da trava e tem casos que rejeitam alias fora do memo e uso da estampa como booleano. `app/chamados/services/trava_do_colaborador.py:116` `app/chamados/tests/test_estampa_nao_decide.py:143` `app/chamados/tests/test_estampa_nao_decide.py:164` |
| **8** | **Curado na ciência.** `analisar` relê sob C antes de consultar o motor. Se o desligamento ganhou, a view deixa de anexar a nota porque a transição retorna falso. O teste confere estado, via, notas e trilha. `app/chamados/models.py:788` `app/chamados/models.py:893` `app/chamados/views.py:1548` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:188` |

`encerrada_desligamento` entrou em `ESTADOS`. O dublê compartilhado executa o método real da via. Ainda há simplificações relevantes: a `composta` do dublê devolve colunas sem reduzir decisões no corte, e o teste sem banco de foto substitui `_validar_pelo_dono` por um validador que trata toda a lista. Os testes ORM de foto e desligamento exercitam a guarda omitida nesses dublês. As asserções atuais de identidade, dia, ausência de costura e ausência de escrita estão na árvore. Remoção de asserção em relação à base nos arquivos de teste de x_3 [nao verificado], pois o anexo traz a lista e o tamanho do delta, sem o diff dos corpos. `app/chamados/services/validacao.py:57` `app/chamados/tests/duble_pergunta.py:10` `app/chamados/tests/duble_pergunta.py:33` `app/chamados/models.py:5149` `app/chamados/tests/test_cef_c1_sem_banco.py:242` `app/colaboradores/tests/test_desligamento_liquida_fio.py:150` `app/chamados/tests/test_raiz_disputa_costura.py:164`

`i_14` usa portas reais de pergunta, desligamento, reativação, chamado e repasse. A fixture monta a ata, e o juiz real confirma os dois marcos antes de emitir. Isso prova a condição que o mutante viola e expõe o resultado residual do bloqueio 4. x_8 e x_9 registram a sobrevivência inicial e a falha posterior dos dois mutantes. A execução integral após o passo N [nao verificado]. `app/chamados/tests/test_desligado_porta_do_chamado.py:282` `app/chamados/tests/test_desligado_porta_do_chamado.py:313` `app/chamados/tests/test_desligado_porta_do_chamado.py:341`

### Atomicidade, leitores e corridas

- **Rollback.** O `@transaction.atomic` atual abre um savepoint dentro de um atomic saudável. O `None` sai depois de desfazer o agregado provisório, e o chamador pode continuar. Mesmo com `savepoint=False` no chamador, a função ainda pede seu próprio savepoint. Se o bloco **da função** tiver `savepoint=False`, o rollback fica pendente até o savepoint ancestral ou a transação inteira, e o `None` pode chegar com a transação inutilizável para novas consultas. O sentinela `on_commit` cai junto com o rollback do savepoint de `atomic`; uma trava anterior ao savepoint conserva sua estampa. O dicionário externo pode guardar o objeto antigo, mas só o entrega por uma estampa ainda registrada. Um savepoint manual pode deixar sentinela indevido se o chamador não limpar a fila. O backfill que usa essa forma faz a limpeza explicitamente. `app/chamados/services/disputa_emissao.py:692` `app/chamados/services/disputa_emissao.py:734` `app/chamados/services/trava_do_colaborador.py:33` `app/chamados/services/trava_do_colaborador.py:76` `app/chamados/services/trava_do_colaborador.py:113` `app/chamados/management/commands/backfill_fio_morto_e4b.py:574`

- **Via, silêncio e assinatura.** A cascata escreve a via e a trilha estrita. `fechar_por_desligamento` anexa `SILENCIO` só quando o juiz não reconhece resposta no corte. C6 e `q_vivas` retiram a cobrança, o juiz de testemunha devolve falso, e o estado de aplicação expõe o encerramento. A tarefa lê `SILENCIO` como fim da cobrança. O histórico especial do app seleciona a via `admin_decidiu` para os atos de decisão que exibe. A assinatura é outro registro: `transicionar` e `reabrir` passam autor e motivo para `estado_chamado`, depois de conferir usuário ativo e permissão. I5e–i leem a última passagem e `efetivado_em`, incluem `registrado` e contam a trilha de recusa em 30 dias. Os escritores ainda divergentes estão no bloqueio 3 e na fila 7. `app/colaboradores/services/desligamento.py:250` `app/chamados/models.py:3743` `app/chamados/juizes.py:774` `app/chamados/juizes.py:1650` `app/chamados/models.py:4264` `app/chamados/services/materializacao.py:978` `app/chamados/services/tarefa_do_dia.py:193` `app/chamados/services/pergunta_no_app.py:96` `app/chamados/models.py:329` `app/chamados/models.py:1549` `app/chamados/services/trilha_reabertura.py:29` `app/chamados/services/trilha_reabertura.py:60` `app/chamados/management/commands/auditar_invariantes_chamados.py:680`

- **Retornos.** `gerar_perguntas_disputa` pula `None` e a encerrada. `_criar_pergunta_se_couber` converte `None` em recusa do repasse e devolve falso para a encerrada. As declarações barram a canônica encerrada antes da abertura; as aberturas de conversa administrativa e de âncora tratam `None`. As APIs traduzem o `None` do emissor para resposta sem disputa, o PWA ignora o retorno e segue, e o cron de foto só conta resultado presente. Essas guardas operam depois do contrato ou em torno do retorno. A exceção do bloqueio 2 ainda escapa, e o repasse mantém o efeito do bloqueio 4. `app/chamados/services/disputa_emissao.py:472` `app/chamados/services/disputa_emissao.py:918` `app/chamados/services/declaracao_texto.py:378` `app/chamados/services/declaracao_texto.py:698` `app/chamados/services/acoes_disputa.py:279` `app/chamados/services/disputa_emissao.py:1503` `app/api/views.py:759` `app/api/views_core.py:747` `app/ponto/services/triagem_batida.py:747` `app/ponto/management/commands/marcar_foto_ausente_retro.py:104`

- **Ordens de commit.** Emissor ou repasse primeiro confirma o conjunto que a cascata relê; desligamento primeiro faz o emissor devolver `None` e o repasse devolver `REPASSE_RECUSADO`. No sinal web, se o sinal ganhou, a cascata fecha o chamado; se o desligamento ganhou, a busca e a renovação são vetadas. A batida já admitida é independente desse veto. Na ciência, se `analisar` ganhou, a cascata fecha depois e a nota pode ser anexada em seguida ao estado já fechado. Se o desligamento ganhou, `analisar` relê fechado e a nota não sai. Na reabertura, se a reabertura ganhou, a cascata a alcança; se o desligamento ganhou, a reabertura de chamado exige assinatura e a disputa continua vedada. Há testes em duas conexões para `abrir`, `criar`, estoque do emissor, sinal web e ciência. As duas ordens ponta a ponta para repasse e reabertura [nao verificado]. A cascata adquire C → D → Chamado → Pergunta, e a inversão por composição está na fila 1. O backfill da fila 4 é o escritor confirmado sem C. `app/colaboradores/services/desligamento.py:158` `app/chamados/services/disputa_emissao.py:1084` `app/chamados/services/disputa_emissao.py:1146` `app/ponto/views.py:306` `app/chamados/views.py:1548` `app/chamados/models.py:1493` `app/chamados/models.py:2693` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:91` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:182`

### Gravado, tetos e migration

- **Agendado, desfeito, retroativo e readmissão.** Agendar registra a intenção. O cron reconfere data e motivo sob C; o teste de reagendamento mantém o cadastro ativo. A reativação limpa a demissão e libera acesso, sem reativar escala nem apagar carimbos. No retroativo, o fim do vínculo usa a data da demissão e o encerramento das perguntas usa o corte do ato. Os testes comparam todas as colunas de `ExportacaoDominio` e `FechamentoMensal` e verificam a tranca em disputa aberta e residual. Alteração de exportada fora desses recortes [nao verificado]. A falta da retomada de regularização e os efeitos do reuso após readmissão estão nos bloqueios. `app/colaboradores/services/desligamento.py:161` `app/colaboradores/services/desligamento.py:193` `app/colaboradores/services/desligamento.py:238` `app/colaboradores/services/desligamento.py:308` `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:69` `app/colaboradores/tests/test_desligamento_liquida_fio.py:454` `app/chamados/tests/test_e4b_c12_orm.py:204`

- **Tetos.** **148 e 224** continuam cobrados sobre SQL capturado, com contagem exata de `on_commit` onde declarada. O caso com três chamados exige pelo menos um vivo ao final. x_8 dá evidência de mordida para `e_02` e `e_03`. O total de SQL medido no hash final e uma mudança nessa asserção em relação à base [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:277` `app/ponto/tests/test_selo_chokepoint_escrita.py:291` `app/ponto/tests/test_selo_chokepoint_escrita.py:343` `app/ponto/tests/test_selo_chokepoint_escrita.py:520`

- **0061.** Acrescenta a escolha ao mesmo `CharField`, com o mesmo tamanho e default. O `AlterField` é reversível até 0060. A reversão de esquema deixa os valores `desligamento` já gravados e os efeitos da cascata no banco. Downgrade executado [nao verificado]. `app/chamados/migrations/0051_decisao_pergunta.py:110`

[truncado em 20000 de 21265 caracteres]

## 17/12 16:14 · sessao c4d15fb212d6 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e os mutantes, depois encaminhar ao opus | onde: app/ponto/tests/test_razao_sobra_fechamento.py:17

O diff está na cópia e passa em `git diff --check`. Os dublês agora validam a PK e as colunas do modelo e aplicam o `update` à linha gravada em memória. As asserções leem essa linha, inclusive na transição de turno aberto para zero. A simulação de rollback restaura também a linha mensal, e as falhas injetadas continuam em `bulk_create` e `rubricas_por_dia`, com as mensagens esperadas. `app/ponto/tests/test_razao_sobra_fechamento.py:17` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/tests/test_feriado_um_juiz.py:287` · `app/ponto/tests/test_feriado_um_juiz.py:310` · `app/ponto/tests/test_feriado_um_juiz.py:320` · `app/ponto/tests/test_feriado_um_juiz.py:615`

Reproduzi as 27 ocorrências de x_2 na base. As 26 funções de teste correspondentes passaram com o diff, incluindo as duas variantes de revisão. Para Feriado, supri em memória as importações de relógio, comando e modelos do Django ausente. Para o caso integrado de C11, carreguei `_hoje` da fonte com o fuso da configuração. Os 16 testes de Fechamento, C15N e retorno da exportada passaram no executor local direto. Suíte inteira e execução com Django instalado [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/motor_calculo_v2.py:14` · `app/chamados/veredito_lavrado.py:95` · `app/config/settings/base.py:94` · `app/ponto/tests/test_reverter_exportada_sem_banco.py:304`

Na busca por outros dublês, li `test_reverter_exportada_sem_banco.py`, que chama o mesmo auxiliar pelo ramo entregue, e rodei esse caso. Li também `test_e5_fechamento_como_leitura.py`, `test_razao_sobra_c6_txt_sem_banco.py`, `test_os6_fio_unico_sem_banco.py`, `test_e4b_c4v7_memoria.py` e `test_ramo2_c15_pdf.py`. Nesses trechos, o mensal é usado em leitura, ou o próprio recálculo é dublado. `app/ponto/tests/test_reverter_exportada_sem_banco.py:304` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:73` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:40` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:372` · `app/chamados/tests/test_e4b_c4v7_memoria.py:211` · `app/chamados/tests/test_e4b_c4v7_memoria.py:476` · `app/relatorios/tests/test_ramo2_c15_pdf.py:193`

### 27 vermelhos de x_2

- `test_RED_c10_R2_fechado_nao_declara_dono_para_o_aberto` — a PK ausente abortava o mensal antes da lavra motor e deixava zero linhas para desempacotar. `app/ponto/tests/test_feriado_um_juiz.py:480` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_recusa_de_procedencia_nao_propaga_na_revisao` — a revisão propagava o erro de PK antes de chegar à recusa de procedência. `app/ponto/tests/test_feriado_um_juiz.py:642` · `app/ponto/services/fechamento.py:1532`
- `test_anotacao_que_destroca_tipo_publica_o_mensal` — o dublê sem `filter` abortava a gravação inicial do cenário. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:214` · `app/ponto/services/fechamento.py:1386`
- `test_entrada_depois_do_recalculo_publica_um_aberto` — o dublê sem `filter` abortava o primeiro recálculo, antes da entrada concorrente. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:170` · `app/ponto/services/fechamento.py:1386`
- `test_saida_depois_de_gravado_tres_publica_zero` — o dublê sem `filter` impedia a publicação inicial dos três turnos. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:181` · `app/ponto/services/fechamento.py:1386`
- `test_grava_so_o_turno_que_a_sobra_nao_cobre` — o dublê sem `filter` abortava a publicação do único turno restante. `app/ponto/tests/test_razao_sobra_fechamento.py:191` · `app/ponto/services/fechamento.py:1386`
- `test_RED_batida_sem_foto_veta_o_mesmo_turno_ao_gravar_e_exibir` — o dublê sem `filter` impedia gravar o zero a comparar com tela, PDF e calendário. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_R1_aberto_preserva_357_min_e_conta_recusa` — a PK ausente derrubava o processado de um para zero antes da lavra. `app/ponto/tests/test_feriado_um_juiz.py:469` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` — a PK ausente zerava o processado antes de conferir a saída antecipada. `app/ponto/tests/test_feriado_um_juiz.py:514` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_falha_sql_da_alimentacao_reverte_o_savepoint` — a PK ausente abortava o recálculo antes do savepoint e da falha SQL injetada. `app/ponto/tests/test_feriado_um_juiz.py:609` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_falha_na_alimentacao_propaga_quando_solicitado` — o erro de PK ocupava a causa esperada para a falha SQL da alimentação. `app/ponto/tests/test_feriado_um_juiz.py:635` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_revisao_propaga_falha_de_escrita_nas_duas_lavras` (`motor`) — o erro de PK chegava antes de `falha injetada na lavra motor`. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c13_revisao_propaga_falha_de_escrita_nas_duas_lavras` (`oraculo`) — o erro de PK chegava antes de `falha injetada na lavra oraculo`. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c13_value_error_generico_na_alimentacao_e_falha_tecnica` — a PK ausente zerava o processado antes do `ValueError` injetado. `app/ponto/tests/test_feriado_um_juiz.py:612` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c14_resumo_publica_zero_falhas_tecnicas` — a PK ausente impedia processar o colaborador do cenário de sucesso. `app/ponto/tests/test_feriado_um_juiz.py:590` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c14_resumo_soma_duas_falhas_tecnicas_na_mesma_passada` — a PK ausente abortava os dois colaboradores antes da alimentação. `app/ponto/tests/test_feriado_um_juiz.py:597` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c5_falha_na_primeira_lavra_desfaz_o_mensal_e_preserva_as_duas_lavras` — o log registrava a PK ausente antes da falha injetada no motor. `app/ponto/tests/test_feriado_um_juiz.py:151` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` — a PK ausente abortava o mensal antes de o oráculo recusar o par. `app/ponto/tests/test_feriado_um_juiz.py:568` · `app/ponto/services/fechamento.py:1386`
- `test_c10_R5_sem_pares_grava_as_duas_linhas_de_ajuste` — a PK ausente barrava o mensal antes das duas linhas de ajuste. `app/ponto/tests/test_feriado_um_juiz.py:578` · `app/ponto/services/fechamento.py:1386`
- `test_c10_R7_duas_passadas_preservam_os_valores_e_o_retorno` — a PK ausente fazia a primeira passada devolver zero processados. `app/ponto/tests/test_feriado_um_juiz.py:647` · `app/ponto/services/fechamento.py:1386`
- `test_c10_falha_no_bulk_create_do_oraculo_preserva_o_pago` — o log registrava a PK ausente antes da falha injetada no `bulk_create` do oráculo. `app/ponto/tests/test_feriado_um_juiz.py:148` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` — os callbacks chegaram ao escritor sem `filter`, e a lista ficou sem as duas competências. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:234` · `app/ponto/services/fechamento.py:2227`
- `test_batida_retroativa_em_trancada_publica_e_a_guardada_conserva_o_gravado` — o `filter` ausente impedia atualizar novembro de zero para um. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:204` · `app/ponto/services/fechamento.py:1386`
- `test_geracao_publica_uma_vez_por_competencia` — o escritor chamado pela geração falhava no `filter` e dezembro ficava fora da lista de escritas. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269` · `app/ponto/services/fechamento.py:2227`
- `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` — o callback chegava ao escritor, que falhava no `filter` antes de registrar dezembro. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:254` · `app/ponto/services/fechamento.py:2227`
- `test_regeneracao_em_frota_publica_mesmo_sem_julgamento_previo` — a publicação da frota chegava ao escritor sem `filter` e deixava a lista vazia. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:305` · `app/ponto/services/fechamento.py:2227`
- `test_regeneracao_sem_julgamento_usa_um_evento_pos_commit` — o callback pós-commit chegava ao escritor sem `filter` e a gravação de dezembro abortava. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:313` · `app/ponto/services/fechamento.py:2227`

### Mutantes independentes

Conferi os oito blocos com `git apply --check`. Executei (a) e (b) em memória. A execução dos mutantes da c1 nos casos com PostgreSQL fica [nao verificado]. `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_fechamento.py:206` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:11`

**(a) Omitir `turnos_abertos`.** `test_grava_so_o_turno_que_a_sobra_nao_cobre` caiu com zero gravado onde esperava um. O caso da batida sem foto também caiu, com um gravado onde esperava zero. `app/ponto/tests/test_razao_sobra_fechamento.py:206` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:553`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1398,7 +1398,6 @@
                         horas_saida_antecipada=fechamento.horas_saida_antecipada,
                         horas_falta=fechamento.horas_falta,
                         horas_intra_indenizada=fechamento.horas_intra_indenizada,
-                        turnos_abertos=fechamento.turnos_abertos,
                         inconsistencias=fechamento.inconsistencias,
                         semanas_dsr_ok=fechamento.semanas_dsr_ok,
                         semanas_dsr_perdido=fechamento.semanas_dsr_perdido,
```

**(b) Pular a gravação do mensal aberto sem TXT vigente.** `test_grava_so_o_turno_que_a_sobra_nao_cobre` caiu na contagem de escritas, com zero onde esperava uma. `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_fechamento.py:191`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1368,6 +1368,8 @@
                     # segundo juiz de "isto grava?".
                     fechamento.derivado_em = timezone.now()
                     fechamento.save()
+                elif fechamento.status == 'aberto':
+                    pass
                 else:
                     # P2 posologia (04/08): status='aprovado' e carimbo AUTOMATICO
                     # do Gerar TXT (lei-gestao 31/07), nao decisao humana — carimbo
```

**c1 (a) Voltar ao `save()` integral no recálculo que leu aberto.** C2 e C3 devem cair na comparação final do carimbo, que em C3 inclui a observação do lote. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1360,7 +1360,7 @@
                     # `motivos_espelho`/`causa_espelho`/`previsto_em`. Nao ha segunda derivacao aqui: e a
                     # escolha entre entregar o objeto ou uma fatia dele.
                     leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)
-                elif fechamento.status == 'aberto' and colab.empresa_id in _exportadas:
+                elif fechamento.status == 'aberto':
                     # O48 passo 6: o carimbo da lavra vai AQUI, no ramo que ESCREVE, e nao junto da
                     # derivacao do previsto (linha ~671), que mora dentro de um `try`: carimbar la daria
                     # registro gravado SEM carimbo quando a grade falha, que e exatamente a ambiguidade
```

**c1 (b) Voltar ao `save()` integral na aprovação.** C4 deve cair ao comparar as cifras e os carimbos de derivação depois da aprovação atrasada. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1600,31 +1600,12 @@
 
 
 def aprovar(fechamento, *, por):
-    """Carimba um mensal e devolve a linha gravada."""
-    from django.db import transaction
-    from folha.export import competencia_entregue
-    from ponto.models import FechamentoMensal
-
-    if competencia_entregue(fechamento.colaborador.empresa_id, fechamento.mes, fechamento.ano):
-        fechamento.status = 'aprovado'
-        fechamento.aprovado_por = por
-        fechamento.aprovado_em = timezone.now()
-        fechamento.save()
-        return fechamento
-
-    linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
-    with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
-        )
-        gravado = linha.get()
-        if not alterados:
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. '
-                'Reabra explicitamente antes de editar.'
-            )
-    return gravado
+    """Um colaborador (aprovar_colaborador): save inteiro, como sempre foi."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
 
 
 def reabrir_lote(qs):
```

**c1 (c) Retirar a condição de estado da aprovação.** C5 deve cair porque o segundo POST passa sem levantar o `ValueError` esperado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:255`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1614,7 +1614,7 @@
 
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
+        alterados = linha.update(
             status='aprovado', aprovado_por=por,
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
```

**c1 (d) Omitir `horas_trabalhadas`.** C1–C4 e C6 devem cair na conferência das oito horas gravadas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:109`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1385,7 +1385,6 @@
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
                     FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
-                        horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
                         horas_extras=fechamento.horas_extras,
                         horas_extras_50=fechamento.horas_extras_50,
```

**c1 (e1) Omitir o autor.** C2, C4, C5 e C6 devem cair na comparação do autor gravado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1615,7 +1615,7 @@
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
+            status='aprovado',
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
         gravado = linha.get()
```

**c1 (e2) Omitir o instante.** C2, C4, C5 e C6 devem cair na comparação do instante gravado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1616,7 +1616,7 @@
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
             status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
+            atualizado_em=timezone.now(),
         )
         gravado = linha.get()
         if not alterados:
```

## 17/12 16:12 · sessao a16238f3461a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:89

- A régua exige os dois selos pelo nome. A ordem continua espera → medição viva → `JA VERDE` → trava → laço. `bin/regua.sh:70`, `bin/regua.sh:89`, `bin/regua.sh:121`, `bin/regua.sh:131`, `bin/regua.sh:172`
- A régua lê o carimbo antes da medição quando pode usá-lo no atalho. Se a medição falha, grava `FALHOU` ou remove o carimbo. Se ambas as operações falham, avisa e sai com `1`. `bin/regua.sh:84`, `bin/regua.sh:104`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185`
- O juiz do catálogo aceita `grep` com `rc=1` como ausência de correspondência e barra `rc=2` nos dois modos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:39`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:97`
- A coleta passa o código por argumento e recebe o JSON entre duas marcas em um temporário do host, removido na saída. Falha de coleta, marca ausente ou lista vazia dão `NAO PUDE MEDIR`, com `rc=1`. Os dublês também verificam que a saída com nomes fica fora do log. `bin/tests/test_publicacao_sem_nome.sh:45`, `bin/tests/test_publicacao_sem_nome.sh:103`, `bin/tests/test_publicacao_sem_nome.sh:126`, `bin/tests/test_publicacao_sem_nome.sh:136`

Os dois selos passaram localmente com `rc=0`. As provas novas deram RED com os trechos da base e os 11 diffs abaixo aplicaram individualmente com `git apply` em cópia temporária. Cada mutante fez o selo correspondente sair com `rc=1`. Na prova da régua da base, a marca antiga foi reposta apenas nos dublês descartáveis, para que a descoberta da n2 encontrasse os selos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:57`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:106`, `bin/tests/test_publicacao_sem_nome.sh:58`

Os sete mutantes da n2 foram reconstruídos a partir dos casos da cópia e do laudo. A correspondência exata com `x_4_red.txt`, a suíte integral e o ambiente de produção ficam [nao verificado]. [nao verificado]

### Sete contraprovas da n2

**1. Faz a candidata do ensaio chamar Docker.** Cai `a candidata chamou Docker`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -214,6 +214,10 @@
   exit "$falhou"
 )
 
+if [ "$modo" = candidata ]; then
+  docker exec "$PG_PROD" psql >/dev/null 2>&1 || :
+fi
+
 if [ "$modo" = candidata ] && [ "${SELO_HOST_EM_FIXTURE:-0}" != 1 ]; then
   _prova_portas_ensaio || F=1
   _prova_regua_viva || F=1
```

**2. Aceita catálogo indisponível ou vazio.** Os dois casos esperam `rc=1` e recebem `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:80`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -224,7 +224,7 @@
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
-    exit 1
+    exit 0
   fi
   if ! _maus=$(_proibidos <<< "$_lista"); then
     echo 'VERMELHO 1: erro no juiz dos bancos proibidos -- banco de ensaio em prod NAO MEDIDO'
```

**3. Faz a candidata de publicação chamar Docker.** Cai `a candidata chamou Docker`. `bin/tests/test_publicacao_sem_nome.sh:101`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -115,6 +115,10 @@
   _espera_publicacao 0 'OK -- medicao viva' --viva || falhou=1
   exit "$falhou"
 )
+
+if [ "$modo" = candidata ]; then
+  docker exec saas_core true >/dev/null 2>&1 || :
+fi
 
 if [ "$modo" = candidata ] && [ "${SELO_HOST_EM_FIXTURE:-0}" != 1 ]; then
   _prova_portas_publicacao || _erro 'portas da publicacao'
```

**4. Aceita falha na coleta e JSON sem as duas marcas.** A falha do comando, a ausência da marca inicial e a ausência da marca final passam a devolver `0`. Os três casos caem. `bin/tests/test_publicacao_sem_nome.sh:103`, `bin/tests/test_publicacao_sem_nome.sh:105`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -136,7 +136,7 @@
   if ! docker exec saas_core python -B manage.py tenant_command shell --schema=juliani \
        --command "$coleta" > "$TMP/coleta" 2>/dev/null; then
     echo 'test_publicacao_sem_nome: NAO PUDE MEDIR -- sem a lista de nomes do banco.'
-    exit 1
+    exit 0
   fi
 
   # O log identifica o arquivo e a forma do achado.
@@ -147,9 +147,7 @@
 try:
     with open(sys.argv[1], encoding='utf-8') as fonte:
         linhas = fonte.read().split('\n')
-    inicio = linhas.index('__SELO_PUBLICACAO_NOMES_INICIO__')
-    if linhas[inicio + 2] == '__SELO_PUBLICACAO_NOMES_FIM__':
-        nomes = json.loads(linhas[inicio + 1])
+    nomes = json.loads(next((linha for linha in linhas if linha.startswith('[')), '[]'))
 except (OSError, ValueError, IndexError):
     pass
 if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
```

**5. Aceita erro ou vazio em `git ls-files`.** Os dois casos recebem verde com `0 arquivos rastreados`. `bin/tests/test_publicacao_sem_nome.sh:107`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -164,8 +164,7 @@
 r = subprocess.run(['git', '-C', dest, 'ls-files', '-z'], capture_output=True)
 pub = [os.fsdecode(x) for x in r.stdout.split(b'\0') if x]
 if r.returncode != 0 or not pub:
-    print('NAO_PUDE_MEDIR_O_UNIVERSO (git ls-files em %s devolveu %d arquivo(s))' % (dest, len(pub)))
-    sys.exit(1)
+    pub = []
 for f in pub:
     p = os.path.join(dest, f)
     if not os.path.exists(p):
```

**6. Antecipa `JA VERDE` para antes da medição.** Com carimbo `OK`, faltam as duas chamadas `--viva` na sequência esperada. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:136`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -84,6 +84,11 @@
 _carimbo_lido=0
 if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
   _carimbo_lido=1
+fi
+
+if [ "$_carimbo_lido" = 1 ] && [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
+  echo "JA VERDE" [nao verificado]
+  exit 0
 fi
 
 # As duas medicoes sao obrigatorias na raiz viva.
```

**7. Continua após uma medição vermelha.** A régua devolve `0` quando cada um dos dois selos reprova. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:172`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -97,7 +97,7 @@
     if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} -- medicao viva falhou, suite nem rodou." [nao verificado]
       echo "$_SAIDA_SELO" | sed 's/^/   /'
-      exit 1
+      continue
     fi
     printf '%s\n' "$_SAIDA_SELO"
   done
```

### Quatro contraprovas dos bloqueios

**B1. Tolera um selo nomeado ausente.** Com o selo de publicação retirado e carimbo `OK`, a régua devolve `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:206`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -92,7 +92,7 @@
   for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh; do
     if [ ! -f "$_selo" ]; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} ausente; suite nem rodou." [nao verificado]
-      exit 1
+      continue
     fi
     if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} -- medicao viva falhou, suite nem rodou." [nao verificado]
```

**B2. Adia a leitura e retira a remoção de contingência.** Caem a ordem de leitura, a remoção do `OK` quando a escrita falha e o aviso quando a remoção também falha. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:136`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -81,11 +81,6 @@
   exit 1
 fi
 
-_carimbo_lido=0
-if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
-  _carimbo_lido=1
-fi
-
 # As duas medicoes sao obrigatorias na raiz viva.
 if ! (
   cd -- "$(dirname "$APP")" || exit 1
@@ -109,12 +104,13 @@
     echo "REGUA_EPOCH=$(date +%s)"
     echo "REGUA_QUANDO=\"$(date '+%d/%m %H:%M')\""
     echo 'REGUA_RESUMO="BLOQUEADO: medicao viva dos selos de host"'
-  } > "$STAMP" || {
-    if ! rm -f -- "$STAMP"; then
-      echo "REGUA VERMELHA: nao consegui gravar FALHOU nem remover o carimbo $STAMP." >&2
-    fi
-  }
-  exit 1
+  } > "$STAMP"
+  exit 1
+fi
+
+_carimbo_lido=0
+if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
+  _carimbo_lido=1
 fi
 
 # O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
```

**B3. Volta a engolir o erro do `grep`.** O dublê devolve `2` e os modos candidata e `--viva` passam indevidamente com `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:84`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:97`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -36,11 +36,7 @@
 
 # O JUIZ DO CASO 1, numa funcao, porque o caso 4 precisa chama-lo sem banco nenhum.
 # Recebe a lista de `datname` por STDIN e imprime os PROIBIDOS, um por linha.
-_proibidos() {
-  local rc=0
-  grep -E '^(sombra|juliani_ref_.*)$' || rc=$?
-  [ "$rc" -eq 1 ] || return "$rc"
-}
+_proibidos() { grep -E '^(sombra|juliani_ref_.*)$' || true; }
 
 _espera_ensaio() {
   local esperado="$1" trecho="$2" rc=0 saida
```

**B4. Volta a escrever a lista no container.** O dublê recusa a abertura de `/tmp/nomes_selo.json` e cai o caso de coleta válida. A base com `docker cp` também cai nesse dublê. Em controles separados, retirar `2>/dev/null` da coleta ou imprimir `"$TMP/coleta"` no ramo de falha disparou a guarda contra nomes no log. `bin/tests/test_publicacao_sem_nome.sh:47`, `bin/tests/test_publicacao_sem_nome.sh:66`, `bin/tests/test_publicacao_sem_nome.sh:112`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -128,6 +128,7 @@
 import json
 from colaboradores.models import Colaborador
 ns = sorted({(c.nome or '').strip() for c in Colaborador.objects.all() if (c.nome or '').strip()})
+open('/tmp/nomes_selo.json', 'w', encoding='utf-8').write(json.dumps(ns, ensure_ascii=False))
 print('__SELO_PUBLICACAO_NOMES_INICIO__')
 print(json.dumps(ns, ensure_ascii=False))
 print('__SELO_PUBLICACAO_NOMES_FIM__')
```

## 17/12 16:12 · sessao f9f057c0113b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar ponto e folha, conferir os REDs e reaplicar os sete mutantes | onde: app/ponto/calculador/periodo.py:795

O diff está na cópia sobre `591c09803cdeca920678687890225e46ded1fea0`. A releitura passou a usar os minutos publicados no próprio período. O RED novo reproduziu `UnboundLocalError` sobre a c53 e passou com a cura. A alimentação do calculador carrega os minutos da pausa, sem depender dos campos de HE do objeto de origem. [app/ponto/calculador/periodo.py:747] [app/ponto/calculador/periodo.py:795] [app/ponto/calculador/alimentacao.py:132] [app/ponto/tests/test_intervalo_pre_assinalado.py:81]

No D1, a **fonte existe**. A fixture gera a célula e depois encerra o vínculo por `UPDATE`, com fim em 02/10 e célula trabalhada em 07/10. O leitor da pausa carrega o vínculo que a célula nomeia e lê o DNA. A falta do registro nomeado e a declaração diária ilegível produzem erro. Sem vão reconhecido, usei o maior par fechado como portador da rubrica diária para preservar os controles de dobra que já a atribuíam ao par longo. Com vão reconhecido, a L-131 determina o portador. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:45] [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753] [app/ponto/motor_calculo_v2.py:2076] [app/ponto/juiz_batida.py:176] [app/ponto/motor_calculo_v2.py:2147]

Compilei em memória os 33 arquivos alterados e conferi `git diff --check`. Em execução isolada, com substitutos em memória para Django e ORM, passaram 14 casos do contrato e 26 verificações adicionais. Os sete mutantes passaram por `git apply --check` e produziram os REDs indicados abaixo nessa execução. O runner Django parou no import de `django.core`. A suíte oficial, as lavraturas, o controle `540/0/540` e a medição da competência 11 sobre o diff ficam [nao verificado]. [app/manage.py:11] [app/ponto/tests/test_intervalo_pre_assinalado.py:46] [app/ponto/tests/test_contract_no_batida_date.py:467] [nao verificado]

**LEI-AKITA padrao=Single Writer Principle**. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:2106]

### Motor tocado nesta volta

| Base c53 | Cópia | Alteração |
|---|---|---|
| 2048–2049 | 2048 | Usa a data entregue ao leitor da régua. [app/ponto/motor_calculo_v2.py:2048] |
| 2077 e 2082–2083 | 2076–2086 | Lê a origem carimbada para a pausa, inclusive no vínculo encerrado do D1. [app/ponto/motor_calculo_v2.py:2076] |
| Inserção após 2144 e alteração em 2146 | 2148–2150 | Define o portador quando o dia não tem vão reconhecido. [app/ponto/motor_calculo_v2.py:2148] |

### Os 99 blocos do x_8

A coluna **Novo** dá o gabarito da candidata. Valores de testes que dependem de banco estão [nao verificado]. Os nomes de teste abaixo são relativos a `app/ponto/tests/`. `T` é trabalho, `D` é desconto, `I` é indenização e `N` é noturno de relógio. As quantidades são em minutos, salvo quando indicadas em horas. O bloco 99 traz dois sucessos inesperados. [app/docs/LEIS.md:79] [app/docs/LEIS.md:154] [nao verificado]

| Bloco e teste | Antigo | Novo | Regra ou cura | [nao verificado]
|---|---|---|---|
| 1 · D1 Core, janela desligada — `test_bateria_bo0611_05_ferias_desligado.py:753` | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] |
| 2 · D1 UI, janela desligada — mesmo teste | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] | [nao verificado]
| 3 · D1 Core, janela ligada — mesmo teste | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] | [nao verificado]
| 4 · D1 UI, janela ligada — mesmo teste | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] | [nao verificado]
| 5 · HPD ilegível — `test_o62_pausa_sem_marco_no_dia.py:220` | `60`, duração | `ValueError` da fonte | Decisão 6. [app/ponto/juiz_batida.py:201] |
| 6 · BUG100, vão de 2 min — `test_bug100_intra_da_autoridade.py:87` | I `60` | I `60`, com flag `True` explícita | L-031 e decisão 9. O piso de reconhecimento continua sendo exercitado. [app/ponto/turnos.py:527] |
| 7 · Selo E3 — `test_e3_metade_intervalo_cadastrado.py:164` | Piso chamado diretamente em `_intra_minima` | A cadeia chama o piso e o leitor diário | Decisões 1, 6 e 13. [app/ponto/motor_calculo_v2.py:2031] |
| 8 · Noturno do par inteiro — `test_v3_dobra_split_noturno_porta.py:117` | 1 trecho na alimentação | 2 trechos, 1 par do motor, N `300` | Decisão 5. [app/ponto/calculador/alimentacao.py:148] |
| 9 · Bob, caso 2 — `test_bob_dia_pago_se_contradiz.py:157` | T `438`, fora `0` | T `378`, D `60`, fora `0` | Decisão 7 e L-032. [app/docs/LEIS.md:82] |
| 10 · Bob, caso 3 — `test_bob_dia_pago_se_contradiz.py:183` | T `360`, 1 aberto | T `300`, 1 aberto | Janela 01–02 pela L-032. [app/docs/LEIS.md:82] |
| 11 · Bob, caso 4 — `test_bob_dia_pago_se_contradiz.py:194` | T `166`, fora `101`, CxR `1` | T `106`, fora `101`, CxR `1` | Janela 13–14 pela L-032. [app/docs/LEIS.md:82] |
| 12 · Bob, caso 4b — `test_bob_dia_pago_se_contradiz.py:202` | T `146` | T `86` | Janela 13–14 pela L-032. [app/docs/LEIS.md:82] |
| 13 · Bob, caso 8 — `test_bob_dia_pago_se_contradiz.py:220` | T `351` | T `291` | Janela 14–15 pela L-032. [app/docs/LEIS.md:82] |
| 14 · B2, espelho × DiaPago — `test_bob_b2_abono_feriado_guarda.py:153` | `4 h` | `4 h`, cadastro sem pausa explícito | L-032. A fixture de 4 h declara duração `0`. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 15 · B2, domingo — `test_bob_b2_abono_feriado_guarda.py:164` | Feriado/FT `0/4 h` | `0/4 h` | Mesma fixture. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 16 · B2, feriado contado uma vez — `test_bob_b2_abono_feriado_guarda.py:136` | `4 h` | `4 h` | Mesma fixture. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 17 · B2, HE100 feriado — `test_bob_b2_abono_feriado_guarda.py:123` | HE100/FT `4/0 h` | `4/0 h` | Mesma fixture. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 18 · DiaPago sem HE dupla — `test_dia_pago_soma.py:168` | I/HE50 `1/0 h` | T/I/HE50 `11/0/0 h` | L-031/L-032. [app/docs/LEIS.md:79] |
| 19 · Horas trabalhadas sem cadastro — `test_horas_trabalhadas.py:29` | T/I `12/1 h` | `12/0 h` | Decisão 2. [app/docs/LEIS.md:79] |
| 20 · Intermitente, par sem marco — `test_intermitente.py:40` | T `4,5 h` | `4,5 h` | Defeito da cura. O intermitente da fixture não declara pausa por duração do dia. [app/ponto/juiz_batida.py:224] |
| 21 · Universal, duração e flag `False` — `test_intervalo_universal.py:60` | I `60` | T/D/I `660/60/0` | L-031/L-032. [app/docs/LEIS.md:79] |
| 22 · Art. 71, pausa sem registro — `test_intra_suprimida_art71.py:33` | I `60` | I `60`, com flag `True` explícita | L-031. [app/docs/LEIS.md:79] |
| 23 · Pausa batida de 59 min — `test_intra_tolerancia.py:31` | I `0` | I `1` | Complemento da L-031. [app/docs/LEIS.md:80] |
| 24 · Motor, 07–19 — `test_motor.py:203` | T/I `12/1 h` | `12/0 h` | Decisão 2. [app/docs/LEIS.md:79] |
| 25 · Motor, 7 h sem pausa — `test_motor.py:280` | I positivo | I `60`, com flag `True` explícita | L-031. [app/docs/LEIS.md:79] |
| 26 · Motor, dois feriados — `test_motor.py:536` | HE100 `26 h` | `26 h`, com flag `True` explícita | L-031 e controle da dobra sem o suprimido. [app/ponto/motor_calculo_v2.py:1966] |
| 27 · Comercial sem pausa — `test_motor.py:1046` | I positivo | I `60`, com flag `True` explícita | L-031. [app/docs/LEIS.md:79] |
| 28 · Partido, vão abaixo do piso — `test_motor_partido_intervalo_pelo_juiz.py:54` | I `60` | I `60`, com flag `True` explícita | L-031 e decisão 9. [app/ponto/turnos.py:527] |
| 29 · O10B, substituto — `test_o10b_editar_dia_troca.py:171` | AN `8 h`, igual à folga | AN `6,8571 h`, diferença de `60/52,5 h` | Janela 23–00 do dia assumido. [app/docs/LEIS.md:82] |
| 30 · B-O272 — `test_o280_bateria_da_lei.py:2583` | T/HE `810/30` | `810/30`, com flag `True` | L-031. A fixture conserva a prova do recorte. |
| 31 · B-O272b — `test_o280_bateria_da_lei.py:2624` | T/D/I/HE `720/0/60/0` | `720/0/60/0`, com flag `True` | L-031. A fixture conserva a prova do recorte com janela ligada. |
| 32 · B-O273 — `test_o280_bateria_da_lei.py:2679` | T `720` antes, `760` autorizado | T `660` antes, `700` autorizado | L-032. A autorização segue valendo `40`. [app/docs/LEIS.md:82] |
| 33 · B-SOBRA — `test_o280_bateria_da_lei.py:2834` | T/I `715/60` | T/D/I `655/60/0` | L-031/L-032. [app/docs/LEIS.md:79] |
| 34 · A11 — `test_o280_bateria_da_lei.py:2425` | T `240` | T `240` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 35 · A15 — `test_o280_bateria_da_lei.py:2546` | T `1439` | T `1379` | L-032. [app/docs/LEIS.md:82] |
| 36 · A6 — `test_o280_bateria_da_lei.py:2247` | T/I/HE `1020/60/300` | `960/0/300` | L-031/L-032. [app/docs/LEIS.md:79] |
| 37 · A6b — `test_o280_bateria_da_lei.py:2317` | T/I/HE `840/60/300` | `780/0/300` | L-031/L-032. [app/docs/LEIS.md:79] |
| 38 · A7 — `test_o280_bateria_da_lei.py:2346` | T `1560` | T `1500` no par que fecha | L-032. [app/docs/LEIS.md:82] |
| 39 · A9 — `test_o280_bateria_da_lei.py:2376` | T `900` | T `840` | L-032. [app/docs/LEIS.md:82] |
| 40 · C10, frente — `test_o280_bateria_da_lei.py:3473` | T/atraso `440/220` | `380/280` | L-032 e teto da L-093 sobre o trabalho líquido. [app/ponto/motor_calculo_v2.py:1124] |
| 41 · C2 intermitente — `test_o280_bateria_da_lei.py:3056` | T `240` | T `240` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 42 · F9c — `test_o280_bateria_da_lei.py:3439` | T/D `300/0` | `240/60` | Janela 12–13 pela L-032. [app/docs/LEIS.md:82] |
| 43 · FC4 — `test_o280_bateria_da_lei.py:6305` | HE100 feriado/I `0/60` | `0/0`, T `660` | L-031/L-032. [app/docs/LEIS.md:79] |
| 44 · FC5 — `test_o280_bateria_da_lei.py:6311` | HE/I `0/60` | `0/60`, com flag `True` | L-031. Controle do limite com o suprimido. |
| 45 · FC6 — `test_o280_bateria_da_lei.py:6311` | HE/I `120/60` | `120/60`, com flag `True` | L-031. Controle do mesmo limite com excedente real. |
| 46 · FD6-hoje — `test_o280_bateria_da_lei.py:6288` | HE100 `120` | `120`, com flag `True` | Defeito da cura na escolha do portador sem vão reconhecido. [app/ponto/motor_calculo_v2.py:2148] |
| 47 · FN1 — `test_o280_bateria_da_lei.py:6214` | T/I/HE100/HE100N `600/60/540/420` | `600/60/540/420`, com flag `True` | L-031. A fixture exercita a retirada dos minutos diurnos. |
| 48 · FN2-hoje — `test_o280_bateria_da_lei.py:6257` | HE100/HE100N `110/50` | `110/50`, com flag `True` | L-031 e portador sem vão reconhecido. [app/ponto/motor_calculo_v2.py:2148] |
| 49 · FS1 — `test_o280_bateria_da_lei.py:6161` | T/I/HE100 `540/60/480` | `540/60/480`, com flag `True` | L-031. |
| 50 · FS3 — `test_o280_bateria_da_lei.py:6178` | T/I/HE100 `720/60/660` | `720/60/660`, com flag `True` | L-031. |
| 51 · FS5 — `test_o280_bateria_da_lei.py:6204` | T/I/HE100N `720/60/420` | `720/60/420`, com flag `True` | L-031. |
| 52 · F10d — `test_o280_bateria_da_lei.py:1597` | T `660`, HE100 `0` | T `600`, HE100 `0` | Janela 01–02 pela L-032. [app/docs/LEIS.md:82] |
| 53 · F10h — `test_o280_bateria_da_lei.py:1643` | T/N/I/HE100 `660/390/60/600` | `600/330/0/600` | L-031/L-032. O vão entre turnos segue fora do reconhecimento. [app/ponto/turnos.py:527] |
| 54 · F11c — `test_o280_bateria_da_lei.py:1793` | HE100 feriado `9 h` no mensal e no dia | `10 h`, HE100N `1 h` | Decisão 7. O par 13–23 fica fora da janela 12–13. |
| 55 · F11r — `test_o280_bateria_da_lei.py:1753` | T/HE100/HE100N `360/360/300` | `300/300/300` | Decisão 7. Duração sem posição. |
| 56 · F2 — `test_o280_bateria_da_lei.py:1377` | T/N `360/300` | `300/300` | Decisão 7. Duração sem posição. |
| 57 · F7f — `test_o280_bateria_da_lei.py:1902` | T/N `660/390` | `600/330` | L-032. Sai a janela 01–02. [app/docs/LEIS.md:82] |
| 58 · O62, relógio da célula — `test_o62_pausa_sem_marco_no_dia.py:155` | Sexta `90`, sábado `60`, por janela | `60/60`, por duração | Decisão 6. O modo livre vem do DNA. [app/ponto/juiz_batida.py:189] |
| 59 · O62, DNA fixo vazio — `test_o62_pausa_sem_marco_no_dia.py:104` | Pausa `0`, cadastro exibido `60` | Pausa `0`, cadastro exibido `60` | Defeito da cura no campo informativo. [app/ponto/juiz_batida.py:478] |
| 60 · O62, fonte no modo livre — `test_o62_pausa_sem_marco_no_dia.py:90` | `60`, janela | `60`, duração | Decisões 6 e 7. [app/ponto/juiz_batida.py:189] |
| 61 · C4, plantão 21–23 — `test_feriado_um_juiz_porta.py:1111` | HE100 feriado `25 h` | `25 h`, com flag `True` | L-031. |
| 62 · Fatia noturna 6x1 — `test_feriado_um_juiz_porta.py:354` | HE100/N da HE `9/9 h` | `9/9 h`, com flag `True` | L-031. |
| 63 · Plantão de 26 h, split — `test_feriado_um_juiz_porta.py:1098` | HE100/N da HE `25/25 h` | `25/25 h`, com flag `True` | L-031. |
| 64 · Herança no banco, cauda liberada — `test_ramo2_heranca_vao.py:109` | HE100 `[420,300]` | `[420,300]`, com flag `True` | L-031. [app/ponto/tests/test_ramo2_heranca_vao.py:72] |
| 65 · Herança no banco, cauda bloqueada — mesmo teste | HE100 `[420,0]` | `[420,0]`, com flag `True` | L-031 e controle da L-097. [app/ponto/tests/test_ramo2_heranca_vao.py:72] | [nao verificado]
| 66 · Piso bruto `360,5` — `test_ramo2b_c2_base_da_he.py:346` | I `60` | I `60`, com flag `True` | Decisão 6 e L-031. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:147] |
| 67 · S5B, dois vínculos — `test_s5b_vinculo_do_dia_efeito.py:117` | Diferença inferida pela indenização | Cadastro `60/120`, I `0/0` | Decisões 2 e 6. [app/ponto/calculador/regras.py:774] |
| 68 · S6, controle 12x36 — `test_s6_intermitente_feriado.py:168` | T/HE100 `12/11 h` | `11/11 h`, I `0` | L-031/L-032. |
| 69 · S6, dia comum — `test_s6_intermitente_feriado.py:156` | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 70 · S6, RED2 — `test_s6_intermitente_feriado.py:123` | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 71 · S6, RED3 — mesmo leitor | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 72 · S6, RED4 — mesmo leitor | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 73 · S6, feriado injetado — mesmo leitor | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 74 · Restauração do par relâmpago — `test_revisar_par_relampago.py:212` | O gravado muda antes do commit | Mesma asserção. Janela 02–03 fora do par de 4 min | Decisão 7. [app/ponto/tests/test_revisar_par_relampago.py:50] | [nao verificado]
| 75 · Calculador, 6 h exatas — `test_calculador_regras.py:113` | I `0` | I `15` | Piso da faixa acima de 4 h até 6 h. [app/escala/models.py:6] |
| 76 · Calculador, `363,7` min — `test_calculador_regras.py:120` | I sem declaração `15` | I sem declaração `60`, declaração superior `75` | Decisão 6 e caso 14. [app/ponto/motor_calculo_v2.py:2031] |
| 77 · Contrato das portas — `test_contract_juiz_batida.py:355` | 13 ajudantes privados | 15, com os dois ajudantes identificados | Decisões 1 e 13. |
| 78 · Contrato de data da batida — `test_contract_no_batida_date.py:467` | Zero sítio novo | Zero sítio novo | Defeito da cura. [app/ponto/motor_calculo_v2.py:2048] |
| 79 · Partido semanal, igualdade dos insumos — `test_motor_partido_dia_do_turno.py:167` | Insumos iguais salvo HE | Mesma igualdade | Defeito da cura. Os insumos da pausa carregam valores. [app/ponto/calculador/alimentacao.py:132] |
| 80 · O62, override unitário — `test_o62_pausa_sem_marco_no_dia.py:184` | `60`, janela | `15`, janela | Decisão 6. |
| 81 · O62, duração com escalar legado — mesmo teste | `60`, janela | `70`, duração | Decisões 6 e 7. | [nao verificado]
| 82 · O62, override fixo vazio — mesmo teste | `60`, janela | `0`, sem declaração | Decisão 6. | [nao verificado]
| 83 · O62, override sem escalar — mesmo teste | `0`, sem declaração | `60`, janela | Decisão 6. | [nao verificado]
| 84 · O62, fixo sem janela — mesmo teste | `60`, duração | `0`, sem declaração | Decisão 6. | [nao verificado]
| 85 · O62, janela de virada — mesmo teste | `60`, janela | `30`, janela | Decisão 6. | [nao verificado]
| 86 · O62 nominal, segunda — `test_o62_pausa_sem_marco_no_dia.py:229` | `60`, janela | `90`, janela | Decisão 6. Consulta nominal sem data inferida. [app/ponto/juiz_batida.py:151] |
| 87 · O62 nominal, terça — mesmo teste | `60`, janela | `90`, janela | Mesma consulta nominal. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 88 · O62 nominal, quinta — mesmo teste | 1 consulta ao dia | 0 consultas ao dia, `90` | Decisão 6. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 89 · O62 nominal, duração — mesmo teste | 1 consulta ao dia | 0 consultas ao dia, `70` | Decisão 6. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 90 · O62 nominal, escalar legado — mesmo teste | 1 consulta ao dia | 0 consultas ao dia, `60` | Decisão 6. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 91 · Selo do corpo do Partido — `test_ramo2b_c2u_escopo.py:75` | Hash anterior ao aplicador | Hash do corpo com o aplicador | Decisões 1 e 13. | [nao verificado]
| 92 · Releitura e alimentação, par curto — `test_ramo2b_c2u_escopo.py:38` | T/D `320/0` | `300/20` | Decisão 5. |
| 93 · Escritor do carimbo — `test_s5b_porta_unica.py:147` | 3 chamadas diretas | 3 ramos chamam o aplicador, que carimba em 1 sítio | Decisões 1 e 13. [app/ponto/motor_calculo_v2.py:2166] | [nao verificado]
| 94 · Partição do plantão 26 h — `test_feriado_um_juiz.py:956` | HE100 `25 h` | `25 h`, com flag `True` | L-031. |
| 95 · Herança, cauda liberada — `test_ramo2_heranca_vao.py:109` | HE100 `[420,300]` | `[420,300]`, com flag `True` | L-031. [app/ponto/tests/test_ramo2_heranca_vao.py:72] |
| 96 · Herança, cauda bloqueada — mesmo teste | HE100 `[420,0]` | `[420,0]`, com flag `True` | L-031 e controle da L-097. [app/ponto/tests/test_ramo2_heranca_vao.py:72] | [nao verificado]
| 97 · Período normal no feriado herdado — `test_ramo2_heranca_vao.py:157` | HE100 `420/300` | `420/300`, com flag `True` | L-031. |
| 98 · Vão de 5 h, feriado no dia herdado — `test_ramo2_heranca_vao.py:129` | T/HE100 `13/12 h` | `13/12 h`, com flag `True` | L-031. |
| 99a · F7c, par curto — `test_o280_bateria_da_lei.py:2099` | Sucesso inesperado | Asserção regular de T/D `270/60` | Decisão 5. |
| 99b · K1, Partido — `test_feriado_um_juiz_porta.py:387` | Sucesso inesperado | Asserção regular de HE100/I `7,33/0,5 h` | L-031/L-131. [app/docs/LEIS.md:154] |

### Mutantes

Cada bloco é aplicável separadamente sobre o diff, a partir da raiz do repositório.

**2.** Força a flag `True`. O caso 12 passa de T/D/I `660/60/0` para `720/0/60`. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2107,4 +2107,5 @@
         """Valora a pausa do dia e entrega seu rateio nos pares que o laço já atribuiu."""
         cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(dia, escala, vinculo)
+        indenizavel = True
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
```

**3.** Reintroduz a tolerância. Os casos `30/20` e `60/50` passam a pagar `0`, nas duas flags. [app/ponto/tests/test_intervalo_pre_assinalado.py:97]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2055,4 +2055,6 @@
             return 0, 0
         suprimido = max(0, devido - gozado - desconto_sem_batida)
+        if gozado and suprimido <= TOLERANCIA_INTRA_MIN:
+            return 0, 0
         return suprimido, suprimido
 
```

**4.** Lança no primeiro vão e duplica a indenização sem vão. Derruba `0/0/30` com `0/30/0` e troca `60` por `120` no controle de dois pares. [app/ponto/tests/test_intervalo_pre_assinalado.py:137] [app/ponto/tests/test_intervalo_pre_assinalado.py:150]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto

[truncado em 20000 de 25426 caracteres]

## 17/12 16:03 · sessao f5f8badf2d2b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | proximo: exigir as duas medições e impedir carimbo OK após vermelho | onde: bin/regua.sh:88

**BLOQUEIA**

1. **Uma medição pode sumir.** Com carimbo `OK`, retirar só a declaração do selo de publicação deixa o ensaio satisfazer `_n_vivos > 0`. A régua pode sair `JA VERDE` sem medir publicação. O teste de lista vazia retira as duas declarações juntas. `bin/regua.sh:88–128` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:168–174`
2. **O `OK` pode sobreviver ao vermelho.** Se a abertura do carimbo para escrita falhar, a régua sai com `1` e o `OK` anterior pode continuar legível. Em paralelo, uma régua cuja medição passou antes pode terminar a suite depois do vermelho da outra e sobrescrever `FALHOU` com `OK`. O pre-push pode aceitar esse carimbo. `bin/regua.sh:106–135` `bin/regua.sh:227–239` `bin/pre-push.sh:65–70`
3. **Erro no juiz do catálogo pode virar verde.** Com catálogo preenchido e erro no `grep` de `_proibidos` antes de produzir saída, `|| true` engole o erro, a contagem fica zero e `--viva` aprova. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:40` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185–200`
4. **A medição de publicação escreve no container vivo.** A exigência de só ler falha. A coleta copia o script para `saas_core` e grava o JSON de nomes em caminho fixo, agora também nas chamadas que saem `JA VERDE`. `x_2_brief.md:19` `bin/tests/test_publicacao_sem_nome.sh:118–131` `bin/regua.sh:85–128`

**Conferido.** Sem argumento, ambos avisam que a parte viva ficou sem medição e exercitam o próprio juiz com sintéticos locais e dublês. O x_4 registra os dois verdes e os sete mutantes reprovados. `--viva` mantém o catálogo de `saas_db` e a varredura dos rastreados públicos com nomes de Juliani. Falha ou vazio na coleta barra, com a exceção do juiz acima. A ordem é espera → viva → `JA VERDE` → trava → laço. A declaração distingue rc 1 de erro e zero declarações barra. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:59–84,185–202,243–254` `bin/tests/test_publicacao_sem_nome.sh:60–106,124–184,188–220` `bin/regua.sh:70–175` `x_4_red.txt:1–24`

**FILA 1.** Conferir o lançador efetivo do pouso **[nao verificado]**. Qualquer chamada antiga sem argumento na raiz passa a julgar só a candidata. A bateria na jaula já usa esse modo, inclusive no caminho de pouso do wrapper. O pre-push consulta o carimbo e pode rodar Django. O deploy cobra sombra e reciclagem. Esses caminhos não fazem a medição viva dos dois selos. Os moldes de fatia e autocura chamam a régua e consultam o carimbo antes do push. Execução na jaula, contraprovas novas e estado de produção **[nao verificado]**. `bin/suite_impacto_host.sh:24,68` `bin/volta_intermediaria.sh:74–78` `bin/pre-push.sh:52–70,159–186` `bin/deploy.sh:144,284` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69` `app/docs/RELATO.md:8918`

## 17/12 15:59 · sessao 6324ae8e0ea3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:84

A régua agora roda o selo de espera por processo, mede os selos na raiz viva com `--viva` e só então consulta o carimbo. Com carimbo verde, sai em `JA VERDE` antes da trava e do laço. Sem carimbo, pede a trava e roda o laço depois da medição. Se um selo vivo falhar, a régua grava `FALHOU` e barra a execução mesmo com carimbo verde. [bin/regua.sh:70](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:70) [bin/regua.sh:84](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:84) [bin/regua.sh:110](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:110) [bin/regua.sh:118](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:118) [bin/regua.sh:173](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:173) [nao verificado]

Os dois selos imprimem `medicao viva: nao medida aqui; quem mede e a raiz viva, com --viva (regua e pouso)` quando chamados sem argumento. Nos dublês, renomeei `docker.log` para `docker-chamadas` para que o teste escreva em um caminho que o Git não ignora. [ensaio:202](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:202) [publicação:184](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:184) [ensaio:72](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:72) [publicação:90](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:90) [nao verificado]

Com dublês locais, o teste da régua deu rc 1 com a ordem da base e os dois selos deram rc 0 com a cura. Os sete diffs abaixo passaram por `git apply --check`, foram aplicados separadamente sobre a cura e deram rc 1 nos casos indicados. A suíte completa, a medição em produção e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [ensaio:119](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:119) [ensaio:154](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:154) [publicação:93](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:93) [nao verificado]

### Mutantes independentes

**1. Ensaio entra na medição viva sem argumento.** Cai o caso da candidata com Docker indisponível. O dublê registra uma chamada a Docker e o selo devolve rc 1 onde se esperava rc 0. [ensaio:74](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74)

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -182,5 +182,5 @@
 
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
-if [ "$modo" = viva ]; then
+if true; then
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
```

**2. Publicação entra na coleta viva sem argumento.** Cai o caso da candidata com coleta indisponível. O dublê registra uma chamada a Docker e o selo devolve rc 1 onde se esperava rc 0. [publicação:93](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:93)

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -112,5 +112,5 @@
 fi
 
-if [ "$modo" = viva ]; then
+if true; then
   DEST="${DEST_RELATO:-/home/ronald/hasner-relato}"
   TMP=$(mktemp -d) || exit 1
```

**3. Catálogo com `juliani_ref_x` deixa de barrar.** Cai o caso `--viva` que exige rc 1 ao encontrar esse banco. A chamada mutada devolve rc 0. [ensaio:79](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79)

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -195,5 +195,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    :
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

**4. O `HOST` literal vira `saas_db`.** Cai o caso 3 da candidata, que exige `HOST=sombra_db`. [ensaio:83](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:83)

```diff
--- a/app/config/settings/sombra.py
+++ b/app/config/settings/sombra.py
@@ -45,5 +45,5 @@
 # bin/recursos.sh), e este e o UNICO sitio onde o host do banco de ensaio mora: os
 # seis `docker run` de ensaio da casa migram por aqui, sem flag nova em nenhum.
-HOST_DO_BANCO = 'sombra_db'
+HOST_DO_BANCO = 'saas_db'
 
 DATABASES['default']['NAME'] = NOME_DO_BANCO  # noqa: F405
```

**5. O juiz perde a detecção de CPF.** Cai o caso sintético `cpf` com `cpf=False(esperado True)`. [publicação:200](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:200)

```diff
--- a/bin/nome_no_texto.py
+++ b/bin/nome_no_texto.py
@@ -220,5 +220,3 @@
             fora.append('%sTOKEN_DE_NOME (%d letras, forma %s)'
                         % (pre, len(token), 'CAIXA ALTA' if alta else 'nao-minuscula'))
-    for m in CPF.finditer(texto):
-        fora.append('%sCPF %s' % (pre, m.group(0)))
     return fora
```

**6. A régua perde a chamada com `--viva`.** Caem os casos com e sem carimbo porque faltam as duas chamadas vivas. Também caem os casos de falha viva com carimbo verde, pois a régua chega ao atalho e devolve rc 0. [ensaio:130](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:130) [ensaio:150](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:150) [ensaio:161](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:161) [nao verificado]

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -89,5 +89,5 @@
     [ -f "$_selo" ] || continue
     if grep -Fxq '# SELO_HOST_VIVA' "$_selo"; then
-      if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
+      if ! _SAIDA_SELO="$(true)"; then
         echo "REGUA VERMELHA: selo de host $(basename "$_selo") -- medicao viva falhou, suite nem rodou." [nao verificado]
         echo "$_SAIDA_SELO" | sed 's/^/   /'
```

**7. O atalho volta para depois do laço.** Cai o caso com carimbo verde. Depois das duas chamadas vivas, o dublê registra a trava e as duas chamadas da candidata antes de `JA VERDE`. [ensaio:119](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:119) [nao verificado]

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -116,18 +116,4 @@
 fi
 
-# O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
-if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
-  . "$STAMP"
-  if [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
-    AGORA=$(date +%s)
-    MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
-    echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
-    echo "  quando: $REGUA_QUANDO (ha ${MIN} min)"
-    echo "  resultado: $REGUA_RESUMO"
-    echo "  (use --force para rodar mesmo assim)"
-    exit 0
-  fi
-fi
-
 exec 9>"$LOCK"
 # LICAO-PGREP: a cadeia que ja segura esta trava (do cp ao deploy) exporta REGUA_TRAVA_HERDADA=1 e a regua dela [nao verificado]
@@ -179,4 +165,18 @@
   fi
 done
+
+# O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
+if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
+  . "$STAMP"
+  if [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
+    AGORA=$(date +%s)
+    MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
+    echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
+    echo "  quando: $REGUA_QUANDO (ha ${MIN} min)"
+    echo "  resultado: $REGUA_RESUMO"
+    echo "  (use --force para rodar mesmo assim)"
+    exit 0
+  fi
+fi
 
 if ! "$(dirname "${BASH_SOURCE[0]}")/node_check.sh"; then
```

## 17/12 15:55 · sessao be8a3c88c7c8 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes no PostgreSQL de teste | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:116

O diff está pronto na cópia. `_trabalhar_o_par` limita a supressão ao ato, e a REGEN registra a chave `(empresa, colaborador, mês, ano)` a partir do retorno do escritor. A batida e a célula omitem apenas essa chave. Quando há cobrança viva, a célula mantém a fila durável e grava os pedidos restantes dentro do mesmo `atomic`. `mudou` continua decidindo a Pauta. `app/chamados/services/passivo_validado.py:527` · `app/ponto/registro_batida.py:255` · `app/ponto/portas/regen_exportada.py:282` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/celula.py:406` · `app/ponto/portas/celula.py:1524` · `app/chamados/services/passivo_validado.py:547`

**Verificação.** Passaram 120 testes existentes sem banco. Os cinco mutantes passaram em `git apply --check`. A tentativa de rodar o teste pela porta real, antes e depois da cura, parou na importação de `django.core`. O RED na base, o resultado da cura com commit real e a morte dos mutantes seguem [nao verificado]. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:54` · `app/chamados/tests/test_dia_batida_c1.py:33` · `app/ponto/tests/test_cadastro_futuro_c5e.py:134` · `app/ponto/tests/test_e4b_c5_sem_banco.py:123` · `app/manage.py:11`

Os sete testes usam data fixa e empresa integrada ao Domínio. R3 induz falha na leitura da grade caso a segunda lavra seja tentada. R4 fixa hashes iguais e observa o escritor real. R5 controla a leitura de cobrança para o despacho direto e cria uma cobrança viva para a rota durável. R6 desfaz o par, registra a próxima batida da mesma chave pela porta oficial e só então reaplica o lote. `app/chamados/tests/test_o317_b1_lavra_unica.py:35` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131` · `app/chamados/tests/test_o317_b1_lavra_unica.py:148` · `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

### Chamadores na cópia

| Função | Chamadores de produção |
|---|---|
| `_trabalhar_o_par`, `acompanhar_lavra_da_regen`, `regenerar_em_exportada` | `reparar` chama `_trabalhar_o_par`, que chama as outras duas. `app/chamados/services/passivo_validado.py:442` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/passivo_validado.py:543` |
| `_fechamento_por_evento` | `registrar_batida` e `anotar`. `app/ponto/registro_batida.py:228` · `app/ponto/registro_batida.py:387` |
| `regenerar_celulas_vinculo` | REGEN, regeneração de um dia, geração de células, cadastro futuro, correção retroativa, serviços de vínculo, folgas, cadastro de tipo, executor de escala automática e sinais de escala. `app/ponto/portas/regen_exportada.py:275` · `app/ponto/portas/celula.py:1296` · `app/ponto/management/commands/gerar_celulas.py:323` · `app/ponto/services/cadastro_futuro.py:65` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` · `app/colaboradores/services/vinculo.py:330` · `app/colaboradores/services/vinculo.py:913` · `app/colaboradores/services/vinculo.py:962` · `app/escala/folgas.py:308` · `app/escala/folgas.py:408` · `app/escala/folgas.py:414` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/services/escala_auto_executor.py:107` · `app/escala/services/escala_auto_executor.py:147` · `app/escala/signals.py:73` · `app/escala/signals.py:125` |
| `_o_chao_do_dia_mudou` | Regeneração do vínculo, edição do dia, pós-commit de troca e permuta de plantões, e reversão da regeneração. `app/ponto/portas/celula.py:378` · `app/ponto/portas/celula.py:409` · `app/ponto/portas/celula.py:464` · `app/ponto/portas/celula.py:783` · `app/ponto/portas/celula.py:807` · `app/ponto/portas/celula.py:929` · `app/ponto/portas/celula.py:1252` · `app/ponto/portas/celula.py:1392` |
| `agendar_mensal_das_celulas`, `_emitir_pedido_recalculo` | O primeiro atende à reescrita e geração de células e às portas de reversão de snapshot e ajuste de vínculo. O segundo atende à regeneração do vínculo. `app/ponto/portas/celula.py:571` · `app/ponto/portas/celula.py:1492` · `app/colaboradores/services/vinculo.py:1043` · `app/colaboradores/services/vinculo.py:1146` · `app/ponto/portas/celula.py:413` |
| `recalcular_por_evento` | Registro e exclusão de batida, despacho e lavra de célula, decisão e revogação de HE e validação de chamado. `app/ponto/registro_batida.py:276` · `app/ponto/registro_batida.py:446` · `app/ponto/portas/celula.py:1410` · `app/ponto/portas/celula.py:1563` · `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` |

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:515, testemunha=app/ponto/portas/regen_exportada.py:282, RED=app/chamados/tests/test_o317_b1_lavra_unica.py:116, quem-mais-le=app/ponto/services/fechamento.py:2196 e app/ponto/portas/celula.py:1524, juizes novos=0, padrao=Single Writer Principle

### Mutantes independentes sobre o diff entregue

**(a) Suprime a publicação da chave lavrada.** R1 deve acusar a segunda escrita, R2 a perda do retrato e R3 a Pauta adicional. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/chamados/tests/test_o317_b1_lavra_unica.py:123` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -289,8 +289,6 @@
         retratar_exportada(colaborador, mes, ano)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano) if lavrados else None
-        if lavras_regen is not None and chave_lavrada is not None:
-            lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
         _depois = valores_do_gravado(colaborador, mes, ano)
```

**(b) Cala por colaborador.** Os dois casos R5 devem acusar a perda da lavra vizinha. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2193,7 +2193,7 @@
                     chave = (atual.empresa_id, competencia) if serializar else competencia
                     if chave in competencias:
                         continue
-                    if lavras_regen and (atual.empresa_id, colaborador_id, _m, _a) in lavras_regen:
+                    if lavras_regen and any(cid == colaborador_id for _, cid, _, _ in lavras_regen):
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1521,7 +1521,7 @@
     representante = {}
     for dia in sorted(dias):
         mes, ano = competencia_do_fato(colaborador, dia)
-        if lavras_regen and (colaborador.empresa_id, colaborador.pk, mes, ano) in lavras_regen:
+        if lavras_regen and any(cid == colaborador.pk for _, cid, _, _ in lavras_regen):
             continue
         representante.setdefault((mes, ano), dia)
     usuario = autor or getattr(REQUISICAO_DA_TRILHA.get(), 'user', None)
```

**(c) Retém a supressão até o commit.** O rollback descarta a limpeza do mutante e R6 deve acusar que a próxima batida ficou sem lavra. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -251,9 +251,16 @@
             getattr(batida, 'colaborador_id', '?'), exc_info=True)
 
 
+_lavras_retidas = None
+
+
 @contextmanager
 def acompanhar_lavra_da_regen(colaboradores, lavras_regen):
     """Vincula às instâncias do plantio o resultado da REGEN do mesmo par."""
+    from django.db import transaction
+
+    global _lavras_retidas
+    _lavras_retidas = lavras_regen
     with ExitStack() as restaurar:
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
@@ -262,6 +269,7 @@
                 restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
             colab._lavras_regen_do_plantio = lavras_regen
         yield
+    transaction.on_commit(lavras_regen.clear)
 
 
 def _fechamento_por_evento(colaborador, quando, motivo, *, batida, criada=False, data_turno=None, dias_lavrados=()):
@@ -271,7 +279,7 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
+        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', _lavras_retidas) if criada else None
         opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**(d) Condiciona a supressão a `mudou`.** R4 deve acusar a segunda lavra com hashes iguais. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:148`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -289,7 +289,7 @@
         retratar_exportada(colaborador, mes, ano)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano) if lavrados else None
-        if lavras_regen is not None and chave_lavrada is not None:
+        if lavras_regen is not None and chave_lavrada is not None and _h_antes != _h_depois:
             lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
```

**(e) Libera o pedido durável redundante.** R5 durável deve acusar a lavra extra após o consumo. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:185`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1521,8 +1521,6 @@
     representante = {}
     for dia in sorted(dias):
         mes, ano = competencia_do_fato(colaborador, dia)
-        if lavras_regen and (colaborador.empresa_id, colaborador.pk, mes, ano) in lavras_regen:
-            continue
         representante.setdefault((mes, ano), dia)
     usuario = autor or getattr(REQUISICAO_DA_TRILHA.get(), 'user', None)
     pedido = {'autor_id': getattr(usuario, 'pk', None), 'motivo': motivo,
```

_3872 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
