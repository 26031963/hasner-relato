# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 17:43** · publicado em **19/12/2026 17:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 17:43 · sessao 7aa7068a3114 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO e conferir os seis mutantes | onde: app/ponto/tests/test_o50_celula_apos_desligamento.py:75

## Construção — O50

Cura aplicada nas duas portas automáticas. O dia da demissão permanece incluído e os dias posteriores ao desligamento efetivado são vetados antes da escrita. (app/ponto/portas/celula.py:140,353,1482)

### Decisões

| Decisão | Entrega e localização |
|---|---|
| D1 | Auxiliar compartilhada que compõe `esta_desligado` com a data civil. Juízes novos = 0. `app/ponto/portas/celula.py:140` |
| D2 | Data ausente libera a avaliação pela vigência. Aviso agendado consulta a autoridade de desligamento. `app/ponto/portas/celula.py:142` |
| D3 | Readmissão pela porta própria e afastamento contemplados nos testes. `app/ponto/tests/test_o50_celula_apos_desligamento.py:118` |
| D4 | Veto anterior à criação, reescrita e enriquecimento de DNA. Comparação integral dos campos da célula existente. `app/ponto/portas/celula.py:353,1482` e `app/ponto/tests/test_o50_celula_apos_desligamento.py:90` |
| D5 | Guarda de exportação anterior ao veto. Ramo fora da vigência e laço `rejulgar` preservados. `app/ponto/portas/celula.py:295,346,353,403` |
| D6 | Colaborador carregado em lote pelo `select_related`. Teste compara as consultas de 2 e 20 colaboradores. `app/ponto/portas/celula.py:1450,1470` e `app/ponto/tests/test_o50_celula_apos_desligamento.py:166` |
| D7 | Alterações restritas aos dois arquivos indicados. `app/ponto/portas/celula.py:140,353,1441,1470,1482` |
| D8 | Casos a–j implementados, incluindo teste adicional da precedência da guarda exportada. `app/ponto/tests/test_o50_celula_apos_desligamento.py:75,90,118,154,166,181` |
| D9 | Censo abaixo. |

D6 inclui uma verificação da presença de data por vínculo antes do laço de dias. Isso também preserva a execução dos selos que extraem isoladamente o gerador com colaboradores simplificados e sem data de demissão. (`app/ponto/portas/celula.py:1471`, `app/ponto/tests/test_cadastro_futuro_c5b.py:253`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269`). Execução desses selos [nao verificado].

### D6 — Ordem das gravações

- **Desligamento:** `_efetivar` grava situação e data de demissão em `app/colaboradores/services/desligamento.py:230`. A gravação atribui os campos ao objeto e salva em `app/colaboradores/services/colaborador.py:134`. Depois ocorre o fechamento dos vínculos em `app/colaboradores/services/desligamento.py:232`.
- O fechamento atualiza a vigência, relê os vínculos e chama o suplemento futuro em `app/colaboradores/services/vinculo.py:669,687,690`. Este chega à regeneração em `app/ponto/services/cadastro_futuro.py:65`. Portanto, nesse percurso, o vínculo relido acessa o cadastro já atualizado.
- **Reativação:** situação ativa e data limpa são atribuídas em `app/colaboradores/services/desligamento.py:322-324` e persistidas pela porta própria em `app/colaboradores/services/colaborador.py:184-200`. A revinculação posterior carrega o colaborador em `app/colaboradores/views.py:441` e cria o vínculo em `app/colaboradores/services/vinculo.py:317`.

### Quem mais lê

- Classificação pós-demissão e grade da célula — `app/escala/services/leitor_celula.py:30,45,487`.
- Entidade que guarda trabalho, geradora e DNA — `app/escala/models.py:1844,1850,1855`.
- Vigência e desligamento — `app/escala/alimentacao.py:213` e `app/colaboradores/services/desligamento.py:27`.
- Cartório e folha — `app/ponto/services/cartorio.py:1616` e `app/folha/export.py:335`.

### D9 — Selos existentes

| Arquivo | Expectativa encontrada |
|---|---|
| `app/escala/tests/test_selo_celula_alem_do_vinculo.py:70` | Reescrita da célula fora da vigência. |
| `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753` | Célula posterior preexistente, gerada antes da demissão. |
| `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:766,773` | Ausência de célula após o encerramento do vínculo. |
| `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66` | Última célula na data da demissão. |
| `app/folha/tests/test_causas.py:441,474` | Geração com colaborador ativo. |
| `app/escala/tests/test_bug135_furo_sem_premissa.py:45,60,67` | Células e furos anteriores ao ato de desligamento. |
| `app/chamados/tests/test_hx_ata_nao_sabe.py:45,71` | Projeção de fora do vínculo após alteração da situação. |
| `app/folha/tests/test_lei_desligado_nao_trava.py:73` | Célula pós-demissão semeada diretamente para testar retenção. |
| `app/chamados/tests/test_o66_classe_c_memoria.py:200` | Passivo pós-demissão em memória para testar julgamento. |

Esses selos permanecem fora do diff. Compatibilidade em execução [nao verificado].

## Prova

- `python3 -m py_compile` com `PYTHONDONTWRITEBYTECODE=1` retornou rc 0 para os dois arquivos entregues.
- O diff da entrega e os seis mutantes passaram em `git apply --check --recount --unidiff-zero`, sobre cópias temporárias.
- Suite, RED executado, morte dos mutantes e número efetivo de consultas [nao verificado], conforme o rito reservado ao Code. [nao verificado]

**Motivo esperado do RED:** a, b e c falham na base porque a cobertura do vínculo permite nascerem células posteriores ao dia 10. A asserção compara o conjunto de datas efetivamente persistidas, em ambas as portas. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75`)

## Mutantes

### M1 — Veto somente no gerador

O regenerador volta a criar dias posteriores à saída. O caso a/b/c deve matar o mutante. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -353,3 +352,0 @@
-            if _dia_apos_desligamento(ec.colaborador, d):
-                d += datetime.timedelta(days=1)
-                continue
```

### M2 — Veto somente na regeneração

O gerador volta a criar dias posteriores à saída. Os casos a/b/c e j devem matar o mutante. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75,166`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1482,2 +1481,0 @@
-            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
-                continue
```

### M3 — Dia da demissão excluído

Os casos a/b e i exigem a célula do dia 10. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75,154`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -143 +143 @@
-    if demissao is None or data <= demissao:
+    if demissao is None or data < demissao:
```

### M4 — Desligado sem data vetado

O caso f exige todos os dias cobertos pela vigência nas duas portas. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:127`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -143 +143 @@
-    if demissao is None or data <= demissao:
+    if demissao is not None and data <= demissao:
@@ -1482 +1482 @@
-            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
+            if _dia_apos_desligamento(colaborador, d):
```

### M5 — Aviso agendado vetado

O caso e inclui o dia 31 com aviso agendado para o dia 30 e situação ativa. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:121`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -147 +147 @@
-    return esta_desligado(colaborador)
+    return True
```

### M6 — Célula existente alterada

O caso d compara integralmente a célula anterior e posterior ao ato, inclusive com DNA nulo. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:90`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -353 +353 @@
-            if _dia_apos_desligamento(ec.colaborador, d):
+            if _dia_apos_desligamento(ec.colaborador, d) and d not in existentes:
@@ -1482 +1482 @@
-            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
+            if tem_data_demissao and _dia_apos_desligamento(colaborador, d) and d not in existentes:
```

## Diff da entrega

[Diff completo](</tmp/tmp.8NRdWla1oh/O50.diff>), contendo os dois arquivos:

- [app/ponto/portas/celula.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-173300/app/ponto/portas/celula.py:140)
- [app/ponto/tests/test_o50_celula_apos_desligamento.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-173300/app/ponto/tests/test_o50_celula_apos_desligamento.py:1)

Diff de produção:

```patch
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -136,6 +136,16 @@
 
 # ---------------------------------------------------------------- gerar ---
 # (corpos movidos byte a byte de ponto/management/commands/gerar_celulas.py)
+
+def _dia_apos_desligamento(colaborador, data):
+    """Composição da autoridade de desligamento com a data do dia, sem juiz novo."""
+    demissao = getattr(colaborador, 'data_demissao', None)
+    if demissao is None or data <= demissao:
+        return False
+    from colaboradores.services.desligamento import esta_desligado
+
+    return esta_desligado(colaborador)
+
 
 def regenerar_celulas_vinculo(ec, desde, ate, autor=None, motivo='', barrados=None, *,
                               hoje, apesar_da_lavra='', estender_horizonte=True,
@@ -338,6 +348,11 @@
                 _barr_ini = d if _barr_ini is None else min(_barr_ini, d)
                 _barr_fim = d if _barr_fim is None else max(_barr_fim, d)
                 d += datetime.timedelta(days=1); continue
+            # O50: dia coberto pelo vínculo, mas posterior ao desligamento efetivado.
+            # Deixa também o passivo existente para o ato próprio de cura.
+            if _dia_apos_desligamento(ec.colaborador, d):
+                d += datetime.timedelta(days=1)
+                continue
             valor = ec.eh_dia_trabalho_calculado(d)
             dna = montar_dna(ec, d, valor)
             cel = existentes.get(d)
@@ -1423,9 +1438,9 @@
     # vigente tem celula, e afastamento e ausencia que COBRE a celula, nunca falta de celula. O filtro
     # `colaborador__situacao='ativo'` que morava aqui deixava 11 afastados com EC ativa sem um dia sequer
     # (330 dias na 10, `sem_celula` RETENDO), enquanto `regenerar_celulas_vinculo` -- o outro escritor do
-    # dna -- nunca filtrou. O universo agora e o MESMO nos dois: EC ativa e a vigencia pela copia UNICA de "o
-    # vinculo cobre a data?", `escala/alimentacao.py::vinculo_cobre_a_data` (ESCALA E2 22/10, E4 25/10) -- nenhum predicado novo. Situacao
-    # nao entra; o desligado sai pelo `data_fim` que a porta de desligamento escreve (BUG 95).
+    # dna -- nunca filtrou. Os dois escritores perguntam à autoridade de vigência
+    # `escala/alimentacao.py::vinculo_cobre_a_data` (ESCALA E2 22/10, E4 25/10).
+    # O50: compõem essa resposta com o desligamento efetivado, inclusive quando o vínculo ainda cobre o dia.
     # D7 (matriz BUG-CADASTRO-NAO-ALCANCA-O-FUTURO): o universo e a VIGENCIA DECLARADA -- a candidatura da juiza
     # (`escala/alimentacao.py::q_sem_vigencia_declarada`, o contrario de `tem_vigencia_declarada`) --, nao
     # `ativa=True`: o vinculo inativo com `data_fim` futuro cobre os dias ate o fim e a celula AUSENTE dele nascia
@@ -1452,6 +1467,8 @@
             _por_colab.setdefault(_cel.colaborador_id, {})[_cel.data] = _cel
     for ec in ecs:
         existentes = _por_colab.setdefault(ec.colaborador_id, {})
+        colaborador = ec.colaborador
+        tem_data_demissao = getattr(colaborador, 'data_demissao', None) is not None
         for d in dias:
             # HX-GERADOR-VIGENCIA: cada dia so pela EC VIGENTE nele. Sem
             # este recorte, 2 ECs ativas fazem a ultima do queryset vencer
@@ -1461,6 +1478,8 @@
                 continue
             if not ec.ativa and (d <= hoje
                                  or vinculo_do_dia(ec.colaborador_id, d, _candidatos[ec.colaborador_id]) is not ec):
+                continue
+            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
                 continue
             valor = ec.eh_dia_trabalho_calculado(d)
             cel = existentes.get(d)
```

**Entregue para certificação pelo Code.** A validação comportamental permanece [nao verificado].

## 19/12 17:36 · sessao 14d3905dc62d · ROTULO-APLICADA-SEM-BATIDA · leitura · origem=Code

RESUMO: achado | proximo: aviso na testemunha de aplicacao, pela prova existente | onde: app/chamados/services/materializacao.py:972

## 1. ENTRADA-DE-OBRA

**(a) O sistema já diz a verdade em outro lugar da mesma tela?** Sim, parcialmente.

- O modal já informa que a pergunta está validada e a batida não está no espelho quando uma proposta de declaração encontra um marco faltante. É o tratamento O318. `app/templates/chamados/partials/modal_fio.html:131-149`
- O explicador já distingue pergunta resolvida de pergunta validada sem gravar ponto. O desenlace apresenta essa distinção no resumo da disputa. `app/chamados/services/explicador.py:121-147`, `app/chamados/services/desenlace.py:63-81`
- Entretanto, quando o juiz de fechamento absolve pela via administrativa, o explicador pode concluir que está resolvida e o desenlace dizer «Tudo validado e gravado». `app/chamados/services/explicador.py:121-132`, `app/chamados/services/desenlace.py:80`

Há ainda uma diferença importante em relação ao relato de novembro. O valor interno `aplicada` existe, mas o modal atual não tem um ramo que desenhe literalmente esse rótulo. Desenha **Validada**, pendência administrativa e determinados estados da testemunha. `app/templates/chamados/partials/modal_fio.html:224-284`

**(b) Medição.**

| Registro | Perguntas | Colaboradores | Fonte |
|---|---:|---:|---|
| 13/12, 08:29 | 361 | 88 | `app/docs/BACKLOG.md:2520` |
| 13/12, 14:09 | 373 | 88 | `app/docs/RELATO.md:5516` |

A primeira medição pertence à rodada `logs/FILA-LIVRE/sondas_1312d`, executada na sombra, em transação READ ONLY. A segunda pertence à `entrada_1312_p5`. `app/docs/RELATO.md:5290`, `:5297`, `:5516`

**Qual função produziu os 361/88?** [nao verificado]. Os scripts e resultados originais não estão disponíveis nesta cópia. O registro do censo de 16/11 confirma o defeito no código daquela data e declara o total da frota não verificado. `app/docs/RELATO-ARQUIVO.md:45538`

**(c) Cabe em aviso simples na origem?** Sim. Essa conclusão já foi registrada em 13/12 à tarde. A testemunha deve informar o efeito comprovado da resolução. As cascas que hoje omitem esse estado precisam exibi-lo. `app/docs/RELATO.md:5516`, `app/chamados/services/materializacao.py:948-975`, `app/templates/chamados/partials/modal_fio.html:237-284`

**(d) A classe já foi curada?**

- ROTULO-APLICADA-SEM-BATIDA seguia viva em 17/12, aguardando DESLIGADO pelo compartilhamento de `materializacao.py`. `app/docs/RELATO.md:9312-9314`
- MATERIALIZACAO-HORA-FALTOU-APLICADA é a mesma mentira diante do veredito `faltou`. Está registrada como obra separada. `app/docs/BACKLOG.md:2185`
- BUG-PAR já corrigiu duas vias de recusa que recebiam indevidamente `aplicada`. `app/chamados/services/materializacao.py:935-966`
- MESA-VALIDA-SEM-BATIDA recebeu em 19/12 a decisão de aviso simples, sem obra. `app/docs/BACKLOG.md:2177`
- FIO-MORTO-E-ESTRUTURAL já estabeleceu a distinção entre carimbo de saída da fila e resolução do fato. `app/docs/CORTES.md:459`

## 2. Juízes existentes

| Autoridade | O que responde | Quando desconhece |
|---|---|---|
| `fato_do_marco_no_espelho` | Se o marco cobrado tem lâmpada acesa na ata da célula. | `None` por falta de motivo, célula, marco ou lâmpada identificável. `juizes.py:1004-1072` |
| `_decisao_materializacao_de_fato` | Se a materialização tem testemunha externa. Entrega veredito, ramo e testemunha. | O retorno é booleano. Há ramos de aprovação que dispensam consulta à batida. `juizes.py:751-892` |
| `_pergunta_materializada_de_fato` | Projeção booleana da decisão anterior. | Não entrega terceiro estado. `juizes.py:738-741` |
| `vigia_carimbo.classificar_pergunta` | `com_registro`, `sem_plantio_nenhum`, `plantio_fora_do_slot`, `slot_nao_derivavel`. É o classificador usado por `passivo_validado`. | `slot_nao_derivavel` informa impossibilidade de derivar o slot. `services/vigia_carimbo.py:65-79`, `services/passivo_validado.py:45,359,499` |
| `_slot_esperado` | Instante e tipo pelo mesmo derivador do plantio. | Sentinelas como `PLANTIO_SEM_TS`, `SEM_RESPOSTA_VIGENTE` e `VETO_TEMPORAL`. `juizes.py:367-435` |
| `_batidas_na_janela_do_plantio` | Batida apurável já existente no slot derivado, inclusive de chão. Identifica também impedimento por retratação. | Depende de slot previamente derivado. `services/materializacao.py:1052-1062` |
| `_resposta_concorda_com_a_luz` | Concordância entre resposta e batida que acendeu o marco, pela tolerância existente. | Lâmpada sem prova, pausa dupla ou hora incomparável devolvem `None`. `juizes.py:1510-1569` |
| `marcos_acesos` | Se os marcos cobrados pelo chamado estão satisfeitos. | Marco ou ata insuficientes. `app/ponto/services/lastro.py:180-213` |
| `batidas_apuraveis` | Universo de batidas que participa da apuração, excluindo retratadas e incluindo pendentes de DP. | É uma seleção de marcas, sem veredito sobre a pergunta. `app/ponto/turnos.py:2992-3025` |
| `procedencia` | Origem, autor, data e vínculo das marcações apresentadas. | Ausência de origem ou autor registrado. Exclui as batidas de chão `app`. `app/ponto/services/procedencia_batida.py:34-89` |
| `veredito_lavrado` | Cache do juiz de materialização. | `indeterminado` por erro, ou lavra inaproveitável por vencimento ou alteração de insumo. `app/chamados/veredito_lavrado.py:213-237,263-290` |

Os caminhos abreviados da tabela estão sob `app/chamados/`.

### Qual é a autoridade exata?

**`_decisao_materializacao_de_fato` é a autoridade da materialização da pergunta.** É necessário ler o ramo e a testemunha que ela já entrega. Os ramos `slot`, `slot_vinculada` e `lampada_espelho` identificam a batida que sustenta a decisão. `app/chamados/juizes.py:812-838,883-887`

O booleano isolado apresenta uma limitação para esta obra. Pode retornar verdadeiro por identidade, competência antiga, ausência de acusação da lei, destino encerrado ou retratação auditada. Nesses casos, a decisão pode ter dispensado a investigação da batida. `app/chamados/juizes.py:744-799,841-869`

Consequentemente, `com_registro` do vigia também abrange encerramentos legítimos por outra testemunha. `app/chamados/services/vigia_carimbo.py:65-79`

Para o aviso sobre o **marco cobrado**, a resposta de três estados já existe em `fato_do_marco_no_espelho`. Para provar a **aplicação da resposta**, a decisão detalhada de materialização é a fonte. Não encontrei uma função existente que responda simultaneamente pelos dois significados com um único triestado. [nao verificado]

Há um cuidado adicional na leitura de intervalos. O juiz agrega as lâmpadas por `bool(estado_da_lampada(...))`, podendo converter uma lâmpada individual indeterminada em falso quando todas as entradas estão presentes na ata. `app/chamados/juizes.py:1061-1072`

## 3. Vias que podem carimbar sem plantar batida

O catálogo distingue vias sem testemunha derivada da resposta e vias sem lastro. `app/chamados/models.py:4692-4729`

Para uma pergunta de hora respondida e carimbada, o retorno atual é `aplicada` em todas as linhas abaixo, salvo as três exceções indicadas. `app/chamados/services/materializacao.py:958-975`

| Via | Rótulo verdadeiro disponível hoje | Origem |
|---|---|---|
| `admin_decidiu` | Admin decidiu o fato do dia | `models.py:3725-3742` |
| `celula_absolveu` | Célula soberana absolveu o dia | `models.py:3093,3146`, `reconciliador.py:753` |
| `cadastro_folga` | Folga não definida no cadastro | `juizes.py:2017-2042` |
| `adesao` | Furo agrupado sob adesão | `juizes.py:2017-2042` |
| `ausencia_dia` | Dia resolvido pela ausência declarada | `services/materializacao.py:1195-1222` |
| `completude_turno` | Turno fechado por saída real | `juizes.py:2043-2059` |
| `fantasma` | Pergunta fantasma | `models.py:4121-4128` |
| `sem_turno_aberto` | Sem turno aberto no dia | `reconciliador.py:410` |
| `juiz_aprovou` | Já aprovada pelo juiz no ato | `services/materializacao.py:2542-2559` |
| `duplicata` | Duplicata de pergunta do mesmo fato | `services/fio.py:1855-1870` |
| `motivo_retratado` | Motivo da pergunta removido | `models.py:2549-2561` |
| `competencia_trancada` | Competência imutável | `models.py:3151,3757-3758` |
| `chamado_encerrado` | Destino encerrado sem testemunha de turno | `juizes.py:2059`, `services/disputa_emissao.py:2420-2423` |
| `legado_sem_lastro` | Legado carimbado sem testemunha | `models.py:3106,3149` |
| `declaracao` | Colaborador declarou hora | `services/materializacao.py:1195-1222,1565-1581` |
| `paridade_recusada` | `recusada_paridade` | `services/materializacao.py:935-947,1670` |
| `fato_ocupado` | `recusada_fato_ocupado` | `services/materializacao.py:935-947,1922-1933` |
| `desligamento` | `encerrada_desligamento` | `models.py:3744-3753`, `services/materializacao.py:958-959` |

Os caminhos abreviados estão sob `app/chamados/`. Os textos de apresentação das vias estão em `app/chamados/models.py:3134-3153`.

Duas particularidades relevantes:

- `declaracao` pode resultar da absorção de uma irmã por ausência, ou do reuso de batida existente. O nome da via não garante criação de uma marca nova. `app/chamados/services/materializacao.py:1195-1222,1565-1581`
- `fato_materializado` troca a via de uma pergunta que já chegou carimbada, após a confirmação da lâmpada pelo chamador. Não é um escritor de batida e não aparece entre os textos de `VIAS` consultados. `app/chamados/models.py:3097-3102,3134-3153,4109-4118`

**O que a tela mostra hoje:** o modal apresenta o estado da validação e determinados detalhes de aplicação. O explicador, quando o juiz absolve, usa o texto de `via_resolucao`, mas só marca `gravou=False` automaticamente para os estados de recusa reconhecidos. Portanto, as demais vias podem contribuir para o resumo «Tudo validado e gravado». `app/templates/chamados/partials/modal_fio.html:224-284`, `app/chamados/services/explicador.py:121-132`, `app/chamados/services/desenlace.py:63-81`

## 4. Censo de consumidores

### Produção

| Local | Consumo e efeito de um estado novo |
|---|---|
| `app/chamados/models.py:5590` | Reexporta a função. |
| `app/chamados/services/fio.py:362-387` | Repassa o dicionário. A guarda de Validar usa uma lista de estados impeditivos. Um estado desconhecido não impede por si. |
| `app/chamados/services/fio.py:405-444` | Consulta a testemunha para decidir disponibilidade do formulário. |
| `app/chamados/services/fio.py:599` | Calcula e anexa o estado a cada pergunta do cartão. |
| `app/chamados/services/tarefa_do_dia.py:1035-1057` | Consome a disponibilidade do formulário para decidir o destino da ação. |
| `app/chamados/templatetags/chamados_tags.py:150-166,292-301` | Encaminha a leitura e a guarda compartilhada. |
| `app/templates/chamados/partials/modal_fio.html:237-284` | Enumera estados explicitamente. Um estado novo fica invisível. |
| `app/templates/chamados/partials/_pergunta_card.html:26-54` | Consulta aplicação no ramo ainda passível de validação. Um novo estado de pergunta já carimbada exige exposição no ramo correspondente. |
| `app/templates/chamados/detalhe_local.html:290`, `app/chamados/views.py:439` | Página e fragmento HTMX usam o cartão anterior. |
| `app/colaboradores/services/calendario.py:106-135` | Resolver oferece validação apenas para `aplicavel` e `ja_satisfeita`. Outro estado vira motivo informativo. |
| `app/templates/colaboradores/partials/_calendario_grade.html:158`, `app/templates/ponto/partials/_veredito_dia.html:9-13` | Exibem o motivo produzido pelo Resolver. |
| `app/chamados/services/explicador.py:121-146` | Reconhece `ESTADOS_DE_RECUSA`. Novo valor exige tratamento explícito para o resumo. |
| `app/chamados/services/desenlace.py:63-81` | Interpreta `gravou=False`. Atualmente atribui a recusa da porta aos itens diferentes de `validada_sem_gravar`. |
| `app/chamados/services/materializacao.py:313-384` | Contador U163 trata carimbadas separadamente. Estado novo em não carimbada entraria em `outras`. |
| `app/chamados/management/commands/bug_par_103.py:81-92` | Consome o contador anterior. |
| `app/chamados/services/materializacao.py:830-838`, `app/chamados/services/validacao.py:790` | Leitura exclusiva do estado `espera_declarado_x_gravado`. |
| `app/chamados/services/materializacao.py:841-853` | A escrita consulta o derivador diretamente, inclusive no reparo de pergunta carimbada. |

Há também a mensagem devolvida pelo POST de validação. Sem erros próprios, reuso ou par, termina afirmando que o ponto foi gravado. É uma saída da mesma classe que precisa consultar a testemunha corrigida. `app/chamados/services/validacao.py:881-913`

### API e app

- `chamados_v2` monta os cartões, mas serializa pergunta, motivo, dia, resposta e instante da resposta. `app/api/views.py:1004-1011,1118-1144`
- `api_disputa_perguntas` serializa `p.estado` e a exigência da tarefa. `app/api/views.py:2442-2498`
- O PWA Meu Atendimento calcula os dados do cartão, mas a apresentação da resposta usa campos próprios. `app/chamados/views.py:601-604`, `app/templates/chamados/partials/_card_atendimento.html:97-108,396-397`
- Consumidores em código nativo Android/iOS [nao verificado].
- O literal `aplicada` também existe para operações independentes da pergunta de disputa. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`

### Testes consumidores [nao verificado]

Arquivos sob `app/chamados/tests/`, salvo indicação:

| Teste | O que consome | [nao verificado]
|---|---|
| `test_estado_aplicacao.py:50-79` | Estados da testemunha, incluindo carimbo sem batida. |
| `test_bug_par_projetado.py:167-1417` | Aplicabilidade, paridade, reuso, recusa, indisponibilidade e resultado do plantio. |
| `test_bug_par_volta.py:60-575` | Estados da porta e da testemunha relativos a par e competência. |
| `test_badge_via_paridade.py:12-32` | Estado de recusa de paridade. |
| `test_bug_par_sem_banco.py:26-32`, `test_bug_par_c2_sem_banco.py:51` | Dublês e adaptadores da testemunha. |
| `test_fio_k6_sem_banco.py:21-46` | Guarda de competência compartilhada. |
| `test_e4c_f5_voltaC_sitios.py:117-123` | Aplicação de pergunta encerrada por identidade. |
| `test_e4c_f5_volta1_leem_o_ato.py:145`, `test_e4c_f5_volta2_juizes.py:179` | Substituições da testemunha para testar leitores do ato. |
| `test_e4c_f5_82c3c_cartao_misto.py:338-357` | Consulta pela disputa da própria pergunta. |
| `test_contract_leitores_vitalidade.py:117` | Registro estrutural do leitor. |
| `test_botao_do_dia_c17.py:29` | Dublê da disponibilidade do formulário. |
| `bug_par_mutantes.py:94-96` | Mutação do encaminhamento da testemunha. |
| `app/folha/tests/test_os6_botao_do_dia_c2.py:100-117,301-315` | Contrato do formulário e da testemunha. |
| `app/ponto/tests/test_resolver_f1a.py:270-507` | Estados oferecidos pelo Resolver. |
| `app/ponto/tests/test_resolver_f1a_grade.py:286` | Dublê do estado de aplicação. |

Censo textual dos chamadores diretos fechado na árvore consultada. O impacto individual de todos os cenários dos testes e de consumidores dinâmicos permanece [nao verificado]. [nao verificado]

## 5. Lei aplicável

**Para a honestidade da testemunha**, há lei suficiente.

| Lei | O que decide | Limite |
|---|---|---|
| L-001 | Cura na origem. | Não dá nome ao estado de aplicação. `app/docs/LEIS.md:59` |
| L-002 | Testemunha lê a mesma autoridade. | Não define o vocabulário de falso e desconhecido. `app/docs/LEIS.md:60` |
| L-025 | Retratadas ficam fora da apuração. | Trata o universo de batidas. `app/docs/LEIS.md:76` |
| L-061 | Autoridade da lâmpada. | Trata a satisfação do marco. `app/docs/LEIS.md:97` |
| L-085 e L-087 | Dia do turno e instante da batida. | Tratam identidade temporal do fato. `app/docs/LEIS.md:119,121` |
| L-088 | Furo em aberto. | Trata o dia e a pergunta viva. `app/docs/LEIS.md:122` |
| L-102 e L-103 | Dia sem turno pareado e seu tratamento no fechamento. | A unidade é o dia, inclusive a regra específica de zero. `app/docs/LEIS.md:130-131` |
| L-120 | Pílula coerente com a célula. | Não define o estado da aplicação de uma resposta. `app/docs/LEIS.md:143` |
| L-130 | Respondida exige instante e texto. | Responder é independente de provar a batida. `app/docs/LEIS.md:153` |
| UI L2, L3 e L7 | Fonte única, fato mais adiantado e texto compartilhado. | Não fixam os nomes específicos desta conclusão. `app/docs/LEIS-UI.md:23-37,77-85` |

Existe precedente direto no código para a distinção entre os dois resultados. A lavra declara `indeterminado` quando o juiz estoura. A tarefa exibe `veredito_sem_lavra_vigente` ou `validada_sem_efeito` conforme o que realmente conhece. `app/chamados/veredito_lavrado.py:263-290`, `app/chamados/services/tarefa_do_dia.py:180-191`

**Resposta à pergunta de lei:**

- **(a) Prova negativa.** A tela deve preservar o fato de que houve uma decisão e informar a ausência comprovada do registro pertinente. É a aplicação de L-002 e do corte que distingue saída da fila de resolução do fato. `app/docs/LEIS.md:60`, `app/docs/CORTES.md:459`
- **(b) Prova indeterminada.** Deve informar que o registro não pôde ser confirmado. O precedente da lavra preserva expressamente essa distinção. `app/chamados/veredito_lavrado.py:263-282`

Não encontrei corte que fixe literalmente os dois novos rótulos dessa testemunha. A lacuna a decidir é o vocabulário e sua apresentação, especialmente quando uma via administrativa encerra legitimamente a pergunta sem exigir batida. [nao verificado]

## 6. Custo

**Sim, a tela chama a testemunha por pergunta.** Inclusive no caminho compartilhado com o atendimento do colaborador. `app/chamados/services/fio.py:559-599`

| Leitura adicionada | Custo observado no código |
|---|---|
| `fato_do_marco_no_espelho` | Zero consultas adicionais quando `celula` já está carregada. `app/chamados/services/fio.py:284-351`, `app/chamados/juizes.py:1004-1072` |
| `_decisao_materializacao_de_fato` avulsa | Até três leituras diretas no caminho do slot, relativas a vínculo, janela e trilha, além do custo variável do derivador. `app/chamados/juizes.py:806-838,883-888` |
| `_batidas_na_janela_do_plantio` | Uma consulta bruta e outra apurável quando existe marca bruta. `app/chamados/services/materializacao.py:1052-1062` |
| `_fatos_das_perguntas` | Uma consulta de batidas apuráveis vinculadas para o lote. `app/chamados/services/tarefa_do_dia.py:489-495` |

A carga apropriada para reaproveitar a prova de materialização é **`carga_da_vida(tarefa, perguntas)`**. Já reúne trilhas, slots, batidas vinculadas, testemunhas de janela, grades e turnos. Inclui os vínculos fora da janela civil do lote. `app/chamados/services/carga_pergunta_viva.py:67-139,164-174`

A carga de efeitos da tarefa também serve para identificar plantio vinculado. Sozinha, não abrange a pergunta satisfeita por batida de chão. `app/chamados/services/tarefa_do_dia.py:489-502`

O número final de consultas da tela depois da cura permanece [nao verificado]. Exige medir o render real.

## 7. Desenho mínimo da cura

**Proposta de aviso, sem construção nesta leitura.**

1. Em `materializacao.py`, retirar a suficiência do carimbo para afirmar `aplicada`. Ler a testemunha da materialização e preservar os estados próprios de recusa e desligamento. `app/chamados/services/materializacao.py:958-975`
2. Aproveitar os ramos probatórios de `_decisao_materializacao_de_fato`, inclusive vínculo no dia do turno ou na cauda D+1. Quando a via dispensa a prova física, expor essa condição e a resposta do juiz do marco. Qualquer complemento da prova estrita pertence à autoridade existente. `app/chamados/juizes.py:256-282,751-888,1004-1072`
3. Alimentar as cascas com a mesma resposta em `fio.py`, `explicador.py`, `desenlace.py`, `modal_fio.html` e `_pergunta_card.html`. A mensagem de validação em `validacao.py` deve refletir o mesmo resultado. `app/chamados/services/fio.py:599`, `app/chamados/services/explicador.py:121-147`, `app/chamados/services/desenlace.py:63-81`, `app/templates/chamados/partials/modal_fio.html:237-284`, `app/templates/chamados/partials/_pergunta_card.html:26-54`, `app/chamados/services/validacao

[truncado em 20000 de 27334 caracteres]

## 19/12 17:32 · sessao 1e9e243cf29b · - · - · origem=Ronald (tmux)

**Consumidores, telas e custo — achado.**

- A função hoje devolve `aplicada` sem detalhe, mas o modal não possui ramo que renderize esse estado. Mostra **Validada** pelo ato, ou pendência administrativa e motivo de recusa. Um estado novo ficaria invisível. `app/chamados/services/materializacao.py:974`, `app/templates/chamados/partials/modal_fio.html:224-284`.
- A mesma tela já diz que a batida falta, quando uma proposta de declaração por texto encontra o marco faltante e sua porta recusa pelo carimbo. A verdade aparece também no PWA mediante a projeção O318. Esses caminhos têm alcance próprio. `app/templates/chamados/partials/modal_fio.html:131-149`, `app/templates/chamados/partials/_card_atendimento.html:219-227,300-302`, `app/chamados/services/declaracao_texto.py:280-287,456-508,626-632`.
- O desenlace tem uma mentira adicional possível, **Tudo validado e gravado**. O explicador só marca `gravou=False` para estados de recusa conhecidos ou quando reprova a materialização. O desenlace interpreta todo `gravou=False` cujo estado difere de `validada_sem_gravar` como recusa da porta. A gaveta do modal omite itens cujo estado é `resolvida`. `app/chamados/services/explicador.py:121-146`, `app/chamados/services/desenlace.py:63-83`, `app/templates/chamados/partials/modal_fio.html:118-121,477-489`.

**Censo de consumidores**

| Local | Consumo / efeito de estado novo |
|---|---|
| `app/chamados/models.py:5590` | Reexportação. |
| `app/chamados/services/fio.py:362-387` | Repassa dicionário. Guarda de Validar usa lista de estados impeditivos. Estado desconhecido não impede por si. |
| `app/chamados/services/fio.py:405-444` | Testemunha por pergunta selecionada, para saber se há formulário no fio. |
| `app/chamados/services/tarefa_do_dia.py:1035-1057` | Consumidor indireto da disponibilidade do formulário. Determina destino `com_botao` ou `acao_indisponivel`. |
| `app/chamados/services/fio.py:599` | Calcula por pergunta listada, inclusive no caminho quente do colaborador. |
| `app/chamados/templatetags/chamados_tags.py:150-166,292-301` | Filtros encaminham para testemunha/guarda. |
| `app/templates/chamados/partials/_pergunta_card.html:26-54` | Mostra Validada e evidência física. Consulta aplicação apenas para não validada com ação permitida. Estado novo não ganha texto automaticamente. |
| `app/templates/chamados/detalhe_local.html:290`, `app/chamados/views.py:439` | Página e resposta HTMX usam o cartão anterior. |
| `app/colaboradores/services/calendario.py:106-135,165` | Resolver F1a permite validar apenas `aplicavel`/`ja_satisfeita`. Estado novo gera motivo pelo detalhe, sem oferecer validação. |
| `app/templates/colaboradores/partials/_calendario_grade.html:158`, `app/templates/ponto/partials/_veredito_dia.html:9-13` | Exibem motivo produzido pelo Resolver. |
| `app/chamados/services/explicador.py:121-141` | Reconhece somente `ESTADOS_DE_RECUSA` dentro do ramo materializada de fato. Novo estado não muda diagnóstico automaticamente. |
| `app/chamados/services/materializacao.py:313-384` | Contador U163 pula carimbadas, salvo tratamento paridade/K6. Novo estado em não carimbada cairia em `outras`. |
| `app/chamados/management/commands/bug_par_103.py:81-92` | Lê contador U163. |
| `app/chamados/services/materializacao.py:830-838`, `app/chamados/services/validacao.py:790` | Espera declarado × gravado lê somente estado exato de espera. |
| `app/chamados/services/materializacao.py:841-853` | Escrita consulta derivador sem confiar no carimbo. Preservar esse caminho. |

A API `chamados_v2` não serializa estado de aplicação. A API de perguntas serializa `p.estado`, que é outro contrato, e a exigência de tarefa. O PWA mostra resposta enviada por campo independente. `app/api/views.py:1004-1011,1118-1144,2442-2498`, `app/templates/chamados/partials/_card_atendimento.html:97-108,396-397`. Código dos aplicativos nativos [nao verificado].

**Custo**

A montagem chama por pergunta. A carga seleciona disputa, colaborador, célula, destino e decisões em lote. O explicador compartilha objetos e carrega batidas numa consulta por disputa, mas consulta o juiz de materialização sem fornecer-lhe essas batidas. `app/chamados/services/fio.py:284-351,559-599`, `app/chamados/services/explicador.py:151-177`.

- `fato_do_marco_no_espelho` aproveita a célula carregada e normalmente não acrescenta consulta. `app/chamados/juizes.py:1004-1067`.
- `_decisao_materializacao_de_fato` pode acrescentar até três leituras diretas no caminho de slot, além da derivação variável de tipo, grade e vínculo. Consulta vinculadas, janela e trilha. `app/chamados/juizes.py:806-833,884-900`.
- A carga existente `carga_da_vida(tarefa, perguntas)` lê testemunhas, trilhas, grades, vínculos e turnos em lote. Já serve C6 e calendário. `app/chamados/services/carga_pergunta_viva.py:67-169`, `app/chamados/services/tarefa_do_dia.py:677`, `app/colaboradores/services/calendario.py:210`.
- `_batidas_na_janela_do_plantio` faz uma consulta bruta e, se encontra marca, outra pela autoridade apurável. `app/chamados/services/materializacao.py:1052-1061`.
- `_fatos_das_perguntas` carrega efeitos das batidas apuráveis vinculadas numa consulta. Isso identifica origem vinculada e não garante satisfação pela batida de chão. `app/chamados/services/tarefa_do_dia.py:489-495`.

**Testes existentes** [nao verificado]

Mudariam as expectativas de `aplicada` sem batida em `app/chamados/tests/test_estado_aplicacao.py:72-77`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:117-123` e `app/chamados/tests/test_bug_par_projetado.py:1192-1219`.

Preservar os positivos de par gravado em `app/chamados/tests/test_bug_par_projetado.py:1153-1173`, satisfação prévia por chão em `:1124-1138`, falha da testemunha em `:1176-1190` e recusa por paridade em `app/chamados/tests/test_badge_via_paridade.py:12-32`.

Demais consumidores de teste encontrados pela busca textual: [nao verificado]

- `app/chamados/tests/test_contract_leitores_vitalidade.py:117`
- `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:338-357`
- `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:145`
- `app/chamados/tests/test_e4c_f5_volta2_juizes.py:179`
- `app/chamados/tests/test_bug_par_volta.py:60-575`
- `app/chamados/tests/test_bug_par_sem_banco.py:26-32`
- `app/chamados/tests/test_bug_par_c2_sem_banco.py:51`
- `app/chamados/tests/test_fio_k6_sem_banco.py:21-46`
- `app/chamados/tests/test_botao_do_dia_c17.py:29`
- `app/chamados/tests/bug_par_mutantes.py:94-96`
- `app/folha/tests/test_os6_botao_do_dia_c2.py:100-117,301-315`
- `app/ponto/tests/test_resolver_f1a.py:270-507`
- `app/ponto/tests/test_resolver_f1a_grade.py:286`

Impacto individual de todos os cenários restantes [nao verificado]. Fixtures históricas `rota_b_legacy` também contêm a seleção explícita de estados, mas não constituem produção corrente. `app/chamados/tests/fixtures/rota_b_legacy/_pergunta_card.html:43-49`, `modal_fio.html:230-276`.

Nenhum arquivo alterado.

## 19/12 17:32 · sessao aae5f5a21357 · - · - · origem=Ronald (tmux)

- **Entrada de obra:** a decisão da tarde de 13/12 já responde à questão (3), aviso na testemunha, 373 perguntas/88 colaboradores, aguardando `materializacao.py` e `validacao.py` (`app/docs/RELATO.md:5516`). Os 361/88 são o registro anterior das 08:29 (`app/docs/BACKLOG.md:2520`). Ainda constava viva em 17/12, aguardando DESLIGADO pelo arquivo compartilhado (`app/docs/RELATO.md:9312-9314`).
- **Medição:** `RELATO.md:5290,5297` identifica a sonda em `logs/FILA-LIVRE/sondas_1312d`, executada na sombra, em transação de leitura e com contagens. A função específica usada para os 361/88 permanece [nao verificado]. O censo antigo confirma o defeito, com total da frota explicitamente não verificado (`app/docs/RELATO-ARQUIVO.md:45538`).
- **Obras próximas:** `MATERIALIZACAO-HORA-FALTOU-APLICADA` registrada separadamente (`BACKLOG.md:2185`, `PROMPTS.md:2868`). `MESA-VALIDA-SEM-BATIDA` recebeu decisão de aviso sem obra em 19/12 (`BACKLOG.md:2177`). `REG-EXTERNA-CARIMBO-SEM-PLANTIO` foi encerrada pela régua dos três colaboradores/oito dias (`BACKLOG.md:2150`). O BUG-117-COMPLEMENTO foi absorvido pela vitalidade da pergunta cujo marco está aceso (`BACKLOG.md:1734,1880`). `CORTES.md:459` já distingue saída da fila de resolução do fato. [nao verificado]
- **Leis:** L-001, L-002, L-025, L-061, L-085 e L-087 asseguram origem, autoridade única, universo apurável, dia do turno e papel da batida (`LEIS.md:59-60,76,97,119,121`). L-120 veda pílula dissonante da célula (`LEIS.md:143`). As leis de UI L2/L3/L7 determinam fonte única e vocabulário coerente (`LEIS-UI.md:23-37,77-85`). Nenhuma das candidatas lidas define a palavra específica para conclusão carimbada com prova falsa ou indeterminada. L-088 rege furos, L-102/103 regem dia sem turno e fechamento, L-130 rege resposta humana (`LEIS.md:122,130-131,153`). `CORTES.md:540,654` respeitam a incerteza em outros domínios; `:694` define o rótulo do ato específico do supervisor. Falta decidir o vocabulário de aplicação para os dois resultados pela L-110 (`LEIS.md:138`).
- **Precedente no código:** `app/chamados/services/desenlace.py:63-81` já mostra conclusão sem gravar ponto conforme `gravou=False` do explicador. `explicador.py:125-132` só marca esse valor quando o estado integra `ESTADOS_DE_RECUSA`. `validacao.py:881-913` ainda pode culminar na frase de sucesso por carimbo e ausência de erro. 
- **Teste explicitamente afetado:** `app/chamados/tests/test_bug_par_projetado.py:1195-1221` cria carimbo legado sem lastro, e a linha 1213 exige `aplicada`. A cura deve alterar essa expectativa de leitura e preservar a recusa de plantar hora diferente da declarada. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:255-292` já protege a tela contra promessa de plantio em uma recusa sem vínculo. `app/chamados/tests/test_validar_diz_o_seu.py:51-103` protege a distinção entre erro da própria pergunta e erro da irmã.
- **Autoria e satisfação:** `RELATO-ARQUIVO.md:52563` registra a autoridade S128 de plantio pela batida vinculada à pergunta. O `BACKLOG.md:3334` veda fazer da FK um segundo juiz dentro do classificador de passivo. `CORTES.md:475` determina o dia correto da absolvição, e `BACKLOG.md:2624` registra a obra do marco noturno sob `fato_do_marco_no_espelho`.

Entreguei essas referências ao agente principal. Nenhum arquivo foi modificado.

## 19/12 17:31 · sessao d7d4cf562641 · - · - · origem=Ronald (tmux)

### Juízes e âmbito da prova

- **`fato_do_marco_no_espelho`** responde se a lâmpada do marco cobrado está acesa. Retorna `None` por falta de motivo, célula, ata ou marco identificável. Para intervalos, exige todas as pausas correspondentes. (`app/chamados/juizes.py:1004-1072`)
- **`_decisao_materializacao_de_fato`** é a autoridade do fechamento. Retorna `(veredito, ramo, testemunha)`. O booleano isolado pode aprovar por identidade, ausência, destino encerrado ou retratação auditada. Os ramos `slot`, `slot_vinculada` e `lampada_espelho` trazem testemunha de batida. (`app/chamados/juizes.py:738-892`)
- **`vigia_carimbo.classificar_pergunta`**, utilizado pelo passivo validado, lê esse juiz e o slot. Classifica `com_registro`, `sem_plantio_nenhum`, `plantio_fora_do_slot` e `slot_nao_derivavel`. A primeira classe inclui resoluções aprovadas sem batida. (`app/chamados/services/vigia_carimbo.py:65-79`, `app/chamados/services/passivo_validado.py:11-14,45,359,499`)
- **`_batidas_na_janela_do_plantio`** é a leitura existente que prova a batida apurável no slot. Reutiliza `_batida_existente_na_janela` e `batidas_apuraveis`. (`app/chamados/services/materializacao.py:1052-1062`)
- **`procedencia`** descreve origem, autor e carimbo das batidas já fornecidas. Exclui a origem `app`, portanto seu resultado vazio tampouco prova ausência de batida. (`app/ponto/services/procedencia_batida.py:34-89`)

A decisão detalhada de materialização identifica o ramo probatório. Para uma via que absolve sem consultar batida, a presença de marca continua indeterminada. A cura pode reaproveitar os termos da prova desse próprio juiz, juntamente com o universo apurável, preservando a decisão de fechamento. (`app/chamados/juizes.py:763-888`; `app/ponto/turnos.py:2992-3025`)

### Vias e rótulos

As vias sem testemunha derivada da resposta estão enumeradas em `app/chamados/models.py:4692-4729`. Seus nomes de apresentação estão em `app/chamados/models.py:3134-3153`.

- Identidade ou encerramento administrativo: `admin_decidiu`, `duplicata`, `motivo_retratado`, `competencia_trancada`, `desligamento`.
- Resolução por testemunha distinta da declaração: `completude_turno`, `fantasma`, `sem_turno_aberto`, `juiz_aprovou`, `adesao`, `cadastro_folga`, `celula_absolveu`, `ausencia_dia`.
- Sem lastro reconhecido: `chamado_encerrado`, `legado_sem_lastro`.
- Recusas: `paridade_recusada`, `fato_ocupado`. A testemunha já devolve estados próprios para ambas e para desligamento. (`app/chamados/services/materializacao.py:935-974`)

`declaracao` também pode carimbar sem plantio, quando a irmã respondida é absorvida por ausência ou quando há reuso de uma batida já apurável. (`app/chamados/services/materializacao.py:1195-1222,1565-1581`)

### Desenho e testes [nao verificado]

O juiz atual contempla a marca vinculada no dia declarado **e na cauda D+1**, pela tolerância de vinte minutos. A prova por janela simples perderia uma dessas marcas. (`app/chamados/juizes.py:256-282`)

- Carimbo sem nenhuma prova — `test_aplicada_e_fora_de_escopo` atualmente prepara precisamente esse cenário e espera `aplicada`. (`app/chamados/tests/test_estado_aplicacao.py:72-79`)
- Batida de chão reaproveitada — preservar `ja_satisfeita`, com batida sem vínculo direto. (`app/chamados/tests/test_estado_aplicacao.py:50-55`)
- Batida retratada — já existe cura para impedir que a retratada prove materialização. (`app/chamados/juizes.py:874-887`)
- Overnight — R8 e R9 comprovam D/D+1, excluem D+2 e retratadas. (`app/chamados/tests/test_dia_do_fato_f7.py:190-235`)

A carga existente em lote é `carga_da_vida`, que consulta testemunhas de todas as perguntas juntas e inclui as vinculadas fora do período. (`app/chamados/services/carga_pergunta_viva.py:67-139,164-174`)

### Registros anteriores

O segundo censo de 13/12 registrou 373 perguntas de 88 colaboradores e concluiu que cabia aviso na testemunha. (`app/docs/RELATO.md:5516`) Em 17/12 a obra aguardava DESLIGADO por compartilhamento de `materializacao.py`. (`app/docs/RELATO.md:9314`)

A função utilizada para obter os 361/88 permanece [nao verificado]. Os logs citados não estão disponíveis no diretório deste checkout.

## 19/12 17:30 · sessao cc63da246822 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:129

Construção concluída. Sintaxe conferida com `python3 -m py_compile` nos nove arquivos Python alterados. Suite e resultados dos REDs [nao verificado]. [nao verificado]

[Diff completo — 11 arquivos](</tmp/tmp.nL2rwT4net/reabrir-questionario-destrutivo.diff:1>). O `git diff --check` e a conferência de aplicabilidade dos quatro mutantes passaram.

## Entrega D1–D10

| Decisão | Implementação |
|---|---|
| D1 | Composição das duas autoridades em `app/chamados/services/acoes_disputa.py:105`. |
| D2 | Retirada zero com pendente viva, relida sob a trava em `app/chamados/services/acoes_disputa.py:114` e `:135`. |
| D3 | Anúncio pela mesma composição, com cache por disputa em `app/chamados/templatetags/chamados_tags.py:251`. |
| D4 | Conferência do anúncio, retirada, cobrança e aviso quando o escritor retorna zero em `app/chamados/views.py:1474`. |
| D5 | Autor e motivo enviados ao escritor da foto em `app/chamados/views.py:1478`. |
| D6 | Contagem da recobrança em `app/chamados/services/disputa_emissao.py:2009`. |
| D7 | Texto de cobrança e confirmação condicionada à retirada em `app/templates/chamados/detalhe_local.html:324` e `app/templates/chamados/partials/modal_fio.html:405`. |
| D8 | Reutilização das portas existentes em `app/chamados/views.py:1478` e `:1486`, com a trava existente em `app/chamados/services/acoes_disputa.py:135`. |
| D9 | Oito casos HTTP, com relógio congelado e push dublado, em `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:129`. |
| D10 | Ajustes dos testes e censo abaixo. | [nao verificado]

O anúncio reutiliza a lista de pendentes durante o render, permitindo uma consulta da composição por disputa. `app/chamados/templatetags/chamados_tags.py:267`.

## D10 — Censo dos testes existentes [nao verificado]

| Teste | Expectativa e tratamento | [nao verificado]
|---|---|
| `test_ui_resposta_diz_o_que_e.py:412` | Contradição corrigida. Disputa somente respondida anuncia 1. Disputa mista anuncia 0. Preservadas as verificações de confirmação. |
| `test_recobrar_questionario.py:123` | Disputa mista pelo serviço já esperava preservação da resposta e uma pendente. Docstring corrigida. |
| `test_saida_noturna_c45_sem_banco.py:450` | A primeira reabertura deixava uma pendente na fixture usada pela segunda porta. Separadas as duas execuções para preservar o teste de resposta corrigível em competência entregue. Adaptados também os módulos dublados em `:344`. | [nao verificado]
| `test_e4c_f5_voltaC3_reabrir.py:104` | Após reabrir, o novo render deve exibir cobrança. Atualizado o texto esperado e conferida uma chamada da composição por disputa. Âncora do mutante de contagem atualizada em `:28`. |
| `test_reabrir_pendente_pelo_juiz.py:71` | Uma pendente viva e uma morta devem anunciar cobrança de uma. Compatível. |
| `test_e4d_contrato_rota_b_reabrir.py:205` | Queda da contagem de 1 para 0 entre GET e POST exige recusa. Compatível. |
| `test_saida_noturna_c56_ancora.py:149` | Respostas da âncora e da irmã, com retirada somente da irmã corrigível. Compatível. |

Compatibilidade avaliada por leitura. Execução [nao verificado].

## RED-CERTO

Todos os testes abaixo pertencem a `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py`. Estas são falhas esperadas pela leitura do código, cuja certificação fica com o Code.

| Linha | Falha esperada na base | Mutante |
|---|---|---|
| 129 | Anúncio zero recusado em disputa mista. | M1 |
| 143 | Anúncio antigo permite retirada. | M1 |
| 157 | Foto sem autor e motivo. | Remover os argumentos `por` e `motivo` da chamada em `views.py:1478`. |
| 161 | Foto sem autoria. | M2 impede a retirada ao contar a morta. |
| 167 | Trilha e log contam duas pendentes. | M3 |
| 179 | Sucesso falso após escritor retornar zero. | M4 |
| 191 | Formulários anunciam uma retirada. | M1 |
| 210 | Primeira cobrança recusada. | M1 |

## Mutantes

Os quatro patches foram conferidos individualmente com `git apply --check --recount --unidiff-zero`. Resultados dos testes contra os mutantes [nao verificado]. [nao verificado]

**M1 — A retirada ignora a pendente viva.** Deve falhar `test_RED_mista_anuncio_zero_preserva_resposta_validacao_e_decisoes`, linha 129.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -124,2 +123,0 @@
-    if pendentes:
-        return PerguntaDisputa.objects.none()
```

**M2 — A pendente é contada sem consultar sua vitalidade.** Deve falhar `test_RED_pendente_morta_nao_impede_retirar_resposta`, linha 161.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -111 +111 @@
-    return [p for p in sem_resp if pergunta_viva(p)]
+    return list(sem_resp)
```

**M3 — A recobrança volta a contar toda pergunta sem resposta.** Deve falhar `test_RED_viva_e_morta_mensagem_trilha_e_log_contam_uma`, linha 167.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -2007 +2007 @@
-    from chamados.services.acoes_disputa import pendentes_a_cobrar
+    from chamados.models import PerguntaDisputa
@@ -2009 +2009,2 @@
-    pendentes = len(pendentes_a_cobrar(disputa))
+    from chamados.juizes import q_nao_respondida
+    pendentes = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()
```

**M4 — A porta registra reabertura mesmo quando o escritor retorna zero.** Deve falhar `test_RED_dono_desligado_escritor_zero_recusa_sem_reabertura_falsa`, linha 179.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1479,3 +1478,0 @@
-            if not quantas:
-                return _responder('aviso', 'Nenhuma resposta voltou para correcao. '
-                                  'Confira a situacao do colaborador e recarregue a pagina.')
```

LEI-AKITA: origem=app/chamados/services/acoes_disputa.py::corrigiveis_sob_a_trava, testemunha=chamados/juizes.py::pergunta_viva e perguntas_corrigiveis, RED=app/chamados/tests/test_reabrir_cobra_so_a_pendente.py, quem-mais-le=censo D10 e consumidores D1–D7, juizes novos=0, padrao=juiz unico

## 19/12 17:28 · sessao a614f9e976f1 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir a cura de origem da O50 e a validacao da P14 | onde: app/docs/BACKLOG.md:1513

## Sete candidatas a obra

### 1. L1513 — O50-CELULA-APOS-DESLIGAMENTO

- **Defeito atual.** O desligamento deixa ativos os vínculos com início posterior à demissão. O gerador continua podendo criar células de trabalho por esses vínculos. `app/colaboradores/services/vinculo.py:883`, `app/ponto/portas/celula.py:1455`.
- **Impacto.** 108 colaboradores e 2.546 células medidos em produção em 11/11. Remedição de 17/12 na sombra encontrou 2.580 dias. Número atualizado de pessoas [nao verificado]. `app/docs/BACKLOG.md:1513`, `app/docs/RELATO.md:9863`.
- **Cura na origem.** Corrigir a porta de desligamento e a regeneração futura.
- **Precedente e lei.** A DESLIGADO já pousou sua primeira fatia. A lei da origem está respondida. O passivo exige `!` próprio. `app/docs/RELATO.md:11155`, `:9863`, `app/docs/BACKLOG.md:1513`.
- **Arquivos.** `app/colaboradores/services/desligamento.py`, `vinculo.py`, `app/ponto/portas/celula.py`, `app/ponto/services/cadastro_futuro.py`.

### 2. L1142 — P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO

- **Defeito atual.** A validação aceita uma resposta implausível mediante confirmação booleana, sem exigir motivo escrito. `app/chamados/services/validacao.py:795`, `:809`.
- **Impacto.** [nao verificado]. Contar colaboradores distintos com perguntas respondidas, pendentes de validação e consideradas implausíveis pelo juiz existente. A trilha atual impede reconstruir as confirmações históricas. `app/docs/RELATO.md:11707`.
- **Cura na origem.** Sim. Exigir motivo quando o admin confirma a resposta implausível e gravá-lo na trilha.
- **Precedente e lei.** L-007, aval de 30/10 e decisão de 18/12 respondem. A O317, que impedia a abertura, encerrou. `app/docs/LEIS.md:65`, `app/docs/PROMPTS.md:1692`, `app/docs/RELATO.md:11572`, `:11683`.
- **Arquivos.** `app/chamados/services/validacao.py`, `acoes_disputa.py`, `declaracao_texto.py`, `app/ponto/services/veredito_celula.py` e os formulários de confirmação.

### 3. L1204 — O121-A1-VINCULO-CORRIGE-O-PASSADO

- **Defeito atual.** A porta ainda recusa início anterior ao piso de apuração. A regeneração mantém a guarda por competência exportada. `app/colaboradores/services/vinculo.py:83`, `:99`, `app/ponto/portas/celula.py:248`.
- **Impacto.** Um colaborador, 31 dias barrados no caso histórico já corrigido. Total atual [nao verificado]. Contar colaboradores pela trilha `NAO regenerados: competencia LAVRADA` e conferir células ainda divergentes. `app/docs/BACKLOG.md:1408`, `app/docs/PROMPTS.md:1674`.
- **Cura na origem.** Corrigir as guardas da porta de vínculo e regeneração.
- **Precedente e lei.** As cláusulas 1 e 3 da L-113 foram curadas. Falta a cláusula 2. O VETO A pousou e a O65 fechou. A guarda financeira da competência 09 continua aplicável. `app/docs/LEIS.md:160`, `:161`, `:209`, `app/docs/BACKLOG.md:1184`, `:1547`.
- **Arquivos.** `app/colaboradores/services/vinculo.py`, `app/colaboradores/views_fase.py`, `app/ponto/portas/celula.py`, `app/folha/export.py`.

### 4. L1159 — FOLGA-TRABALHADA-RESOLVE

- **Defeito atual.** O juiz de oferta do botão exclui `folga_trabalhada` e o serviço recusa o veredito de trabalho em dia de folga. `app/colaboradores/services/calendario.py:93`, `:104`, `app/ponto/services/veredito_celula.py:400`.
- **Impacto.** Um caso nominal, col502, 10/10. Total [nao verificado]. Contar colaboradores com folga trabalhada, batidas vivas em quantidade par e tipos divergentes da ordem E/S. `app/docs/BACKLOG.md:1159`.
- **Cura na origem.** Ação humana na porta existente, usando `flip_tipo`, com recusa explicada para quantidade ímpar.
- **Precedente e lei.** RESOLVER-PASSA-NA-FRENTE já pousou. O aval de 30/10 define expressamente o tratamento da folga. `app/docs/BACKLOG.md:2183`, `app/docs/PROMPTS.md:1666`.
- **Arquivos.** `app/colaboradores/services/calendario.py`, `app/ponto/services/veredito_celula.py`, `app/ponto/services/flip_batida.py` e template do veredito.

### 5. L1128 — GRADE-FOLGA-GERADOR

- **Defeito atual.** O gerador consulta folgas do próprio vínculo. Uma folga manual ligada ao vínculo anterior pode desaparecer da célula gerada pelo novo. `app/escala/models.py:1431`, `:1436`, `app/ponto/portas/celula.py:1465`.
- **Impacto.** [nao verificado]. Cruzar folgas manuais de vínculos anteriores com células de outra geradora marcadas como trabalho, contando colaboradores distintos.
- **Cura na origem.** Fazer o gerador perguntar ao juiz existente da folga lançada.
- **Precedente e lei.** GRADE-FOLGA-JUIZ já curou a classe no leitor. A regra da folga pessoal está respondida. A origem futura pode ser corrigida, o passivo exige `!`. `app/docs/BACKLOG.md:986`, `:1128`, `app/docs/CORTES.md:567`.
- **Arquivos.** `app/escala/models.py`, `app/ponto/precedencia.py` e a alimentação do gerador.

### 6. L1174 — VETO-ATO-HUMANO-MOSTRA-E-TRILHA

- **Defeito atual.** A reabertura humana pula a consulta ao veto. A porta registra a recusa automática, mas não registra o veto ultrapassado pelo administrador. `app/chamados/models.py:1442`, `:1492`.
- **Impacto.** [nao verificado]. Contar colaboradores distintos nos achados do vigia de chamados vivos em dias vetados, cruzados com os atos humanos da auditoria. `app/ponto/services/furos_vetados.py:88`.
- **Cura na origem.** Sim. Aviso e trilha com motivo na reabertura.
- **Precedente e lei.** VETO A já pousou. A lei exige expressamente mostrar o veto e registrar o motivo do ato humano. `app/docs/BACKLOG.md:1184`, `app/docs/PROMPTS.md:1659`.
- **Arquivos.** `app/chamados/models.py`, `services/trilha_reabertura.py`, `views_arquivar.py`, `views.py` e formulários de reabertura.

### 7. L746 — HJ-091-REJEITADA-SOBREVIVE-A-JANELA

- **Defeito atual.** A troca da janela apaga inclusive ausências rejeitadas. Se o dia voltar à janela, pode nascer novamente aprovado. `app/ferias/services.py:733`, `app/ponto/services/ausencia.py:1681`, `:1610`.
- **Impacto.** 18 colaboradores candidatos, zero sequências efetivamente provadas. `app/docs/BACKLOG.md:746`.
- **Cura na origem.** Avisar o DP antes da edição que elimina uma rejeição.
- **Precedente e lei.** HJ-091-LISTA já pousou. O aviso foi decidido em 13/12. Preservar automaticamente a rejeição ainda exige resposta de lei. `app/docs/BACKLOG.md:764`, `:746`.
- **Arquivos.** `app/ferias/services.py`, `app/ferias/views.py`.

## Contagem do anexo

Classificação exclusiva das linhas fornecidas de `app/docs/BACKLOG.md:742` a `:1513`.

| Grupo | Linhas |
|---|---:|
| Instrumento, selo, pista, cron, hook e registro técnico | 133 |
| Pousada, absorvida, fechada ou destinada a lista | 51 |
| Espera de lei, corte ou `!` | 28 |
| Dependência de obra aberta ou já em execução | 56 |
| Medida restante ou dano ainda indeterminado | 19 |
| Espera do app | 1 |
| Residual sem defeito de produto independente suficientemente confirmado | 24 |
| **Candidatas acima** | **7** |
| **Total** | **319** |

**Limite da leitura.** Os descartes foram classificados pelos registros do BACKLOG. A verificação integral dos fluxos de produção das 24 linhas residuais permanece [nao verificado]. As medidas de produção são as registradas no material fornecido e na documentação da cópia. Nenhum arquivo foi alterado.

## 19/12 17:28 · sessao bf20beaaf59a · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: RED do ROTULO-APICADA-SEM-BATIDA | onde: app/docs/BACKLOG.md:2520

Das **321 linhas do anexo**, selecionei oito candidatas, priorizando alcance medido, consequência para o usuário e possibilidade de cura na origem.

## Candidatas a obra

### 1. Linha 2520 — ROTULO-APLICADA-SEM-BATIDA [nao verificado]

- **Defeito:** `materializada_em` basta para o leitor declarar a pergunta aplicada, mesmo sem prova apurável da batida (`app/chamados/services/materializacao.py:958-974`).
- **Alcance:** **88 colaboradores, 361 perguntas** (`app/docs/BACKLOG.md:2520`).
- **Saída simples:** sim. Aviso na origem do rótulo, consultando o juiz da prova.
- **Mesma classe:** a linha 2185 descreve essa classe. A fatia da DESLIGADO que bloqueava o arquivo pousou em 18/12 (`app/docs/RELATO.md:11155`).
- **Lei:** o juiz existente distingue prova positiva, negativa e indeterminada (`app/chamados/juizes.py:1004-1029`).
- **Arquivos da cura:** `app/chamados/services/materializacao.py`, `app/chamados/services/fio.py` e `app/chamados/services/explicador.py`.

### 2. Linha 2527 — PORTA-EXPORT-FOTO-NAO-INVALIDA

- **Defeito:** o carimbo verde da manhã continua liberando a exportação após mudanças nos dados durante o mesmo dia (`app/folha/porta_export.py:1381-1406,1448-1462`).
- **Alcance:** **8 de 609 colaboradores**, 185 dias tocados depois da foto na competência 12. Divergência financeira [nao verificado] (`app/docs/BACKLOG.md:2527`).
- **Saída simples:** exige invalidação da prova quando seus insumos mudam.
- **Mesma classe:** PORTA-DO-EXPORT-SEM-BECO pousou em 18/12 (`app/docs/BACKLOG.md:2528`).
- **Lei:** a O1, item 4, exige recusa do TXT quando os leitores discordam (`app/folha/views.py:146-158`). Resta definir como invalidar a prova atomicamente.
- **Arquivos da cura:** `app/folha/porta_export.py` e os escritores dos insumos da conferência, cujo censo completo está [nao verificado].

### 3. Linha 2405 — UI-RESCISAO-UNIVERSO-FM

- **Defeito:** a aprovação selecionada grava fechamentos sem consultar o universo da competência, e a rescisão lê o último fechamento aprovado pelo mesmo caminho incompleto (`app/ponto/views.py:1293-1299,1385`; `app/ponto/services/fechamento.py:1633-1642`; `app/folha/services/rescisao.py:71-85`).
- **Alcance:** **8 de 475 fechamentos**. Pessoas distintas [nao verificado]. Contar `colaborador_id` distinto dos fechamentos aprovados fora do universo (`app/docs/BACKLOG.md:2405`).
- **Saída simples:** validação no escritor e filtro no leitor pelo juiz existente.
- **Mesma classe:** a autoridade do universo já existe (`app/ponto/services/fechamento.py:505-557`).
- **Lei:** resta confirmar o tratamento do estoque histórico já aprovado fora do universo [nao verificado].
- **Arquivos da cura:** `app/ponto/views.py`, `app/ponto/services/fechamento.py`, `app/folha/services/rescisao.py`.

### 4. Linha 2209 — [nome]-VIEW-EMPRESAS-VISIVEIS

- **Defeito:** a porta busca o colaborador por PK sem conferir seu escopo e permite editar a célula (`app/ponto/views.py:3625-3632,3645-3652`).
- **Alcance:** [nao verificado]. Cruzar os atos registrados da porta com os colaboradores visíveis ao autor.
- **Saída simples:** sim. Consultar o juiz de escopo antes da edição (`app/colaboradores/mixins.py:238-259`).
- **Mesma classe:** a gaveta irmã recebeu essa proteção (`app/colaboradores/views.py:3106-3112`). A porta do feriado consta como saldo remanescente da obra da linha 1953, podendo entrar como fatia dela (`app/docs/BACKLOG.md:1953`).
- **Lei:** existem autoridade de visibilidade e escopo (`app/colaboradores/queries.py:78-86`; `app/colaboradores/mixins.py:238-259`).
- **Arquivos da cura:** `app/ponto/views.py` e os leitores de escopo existentes.

### 5. Linha 1705 — [nome]-HE-NAO-POR-MINUTO

- **Defeito:** a Gestão de HE lê a decisão por colaborador e dia, descartando os minutos abrangidos pela decisão anterior (`app/ponto/services/gestao_he.py:92-108,302-310`; `app/ponto/models.py:1356-1358`).
- **Alcance:** um colaborador documentado. Frota [nao verificado]. Cruzar decisões vigentes do admin com minutos novos acima do limite (`app/docs/BACKLOG.md:1705`).
- **Saída simples:** sim, reavaliar a necessidade de decisão na origem da Gestão de HE.
- **Mesma classe:** a recusa do sistema já recebeu tratamento equivalente (`app/docs/RELATO.md:5672`).
- **Lei:** respondida. Minutos novos acima do limite voltam ao DP, com dinheiro igual (`app/docs/CORTES.md:480`).
- **Arquivos da cura:** `app/ponto/services/gestao_he.py` e seus leitores de tela.

### 6. Linha 2176 — MESA-BOTOES-CEGOS-SEM-TRATADOR

- **Defeito:** dois botões enviam ações que o tratador do POST desconhece, resultando em “Nada a fazer” (`app/templates/chamados/partials/modal_fio.html:188-204`; `app/chamados/services/fio.py:818,1019`).
- **Alcance:** um chamado documentado. Frota [nao verificado]. Contar colaboradores com perguntas não respondidas pelo predicado `pergunta_cega` (`app/docs/BACKLOG.md:2176`; `app/chamados/templatetags/chamados_extras.py:6-11`).
- **Saída simples:** sim, retirar os botões sem ação.
- **Mesma classe:** formulário oferecido sem porta efetiva também aparece na linha 2230 (`app/docs/BACKLOG.md:2230`).
- **Lei:** sem ação, sem botão (`app/docs/LEIS-UI.md:40-41`). Para restaurar a ação de apagar, falta conferir sua compatibilidade com a preservação dos fatos (`app/docs/BACKLOG.md:1256`).
- **Arquivos da cura:** `app/templates/chamados/partials/modal_fio.html`, `app/chamados/services/fio.py`.

### 7. Linha 2521 — LOGIN-PUBLICO-HERDA-SESSAO

- **Defeito:** os dois endpoints públicos de login herdam `SessionAuthentication`, possibilitando recusa CSRF quando há cookie de sessão (`app/api/views.py:208-210`; `app/api/views_core.py:192-194`; `app/config/settings/base.py:34-40`).
- **Alcance:** [nao verificado]. Contar usuários distintos com tentativas de login recusadas por CSRF, caso essas recusas estejam persistidas em auditoria. Registro dessas recusas no banco [nao verificado].
- **Saída simples:** sim, definir a autenticação dos endpoints públicos de acordo com sua finalidade.
- **Mesma classe:** correção equivalente [nao verificado]. O bug está registrado e permanece nas duas portas (`app/docs/BACKLOG.md:2521`).
- **Lei:** registro do defeito em `app/docs/PROMPTS.md:2399`. Corte específico de autenticação [nao verificado].
- **Arquivos da cura:** `app/api/views.py`, `app/api/views_core.py`.

### 8. Linha 1699 — RETRATO-PDF-HORA-DA-GERACAO

- **Defeito:** o leitor conhece a hora da lavra, mas o PDF omite esse instante e imprime a hora da geração do documento (`app/folha/views_retrato.py:194-205,243,431-439,477-483`; `app/relatorios/pdf_base.py:70-74,145-151`).
- **Alcance:** um colaborador documentado. Frota [nao verificado]. Comparar retratos com fechamentos alterados posteriormente à lavra (`app/docs/BACKLOG.md:1699`).
- **Saída simples:** sim, imprimir a hora da foto no PDF.
- **Mesma classe:** o frescor já é tratado na tela (`app/folha/views_retrato.py:205-212`).
- **Lei:** a testemunha lê a autoridade e informa o instante dela (`app/docs/BACKLOG.md:1698-1699`).
- **Arquivo da cura:** `app/folha/views_retrato.py`.

## Contagem dos demais

Os números abaixo são referências às linhas de `app/docs/BACKLOG.md`, sem repetição.

| Grupo descartado | Linhas |
|---|---:|
| Instrumento, selo, pista, cron, hook, medida, limpeza técnica, conduta ou registro de aval | 141 |
| Pousados, absorvidos ou mesma classe de candidata selecionada (`1712, 1730, 1735, 1872, 2093, 2120, 2127, 2185, 2231, 2250, 2563, 2585, 2623, 2664, 2682`) | 15 |
| Dependência, espera de corte, `!`, app nativo ou condição prévia obrigatória | 84 |
| Cadastro, evolução, lista do admin, aviso ou alcance zero (`app/docs/RELATO.md:1153-1155`, entre outros) | 26 |
| Código ou nexo do defeito ainda [nao verificado] | 42 |
| Candidatas confirmadas fora do limite de oito (`1854, 1966, 2198, 2293, 2488`) | 5 |
| **Selecionadas** | **8** |
| **Total do anexo** | **321** |

**Limite da leitura:** a classificação do BACKLOG abrangeu as 321 linhas. O trecho intermediário da linha 2624 ficou truncado. O código dos descartados não recebeu verificação individual exaustiva. O hash fornecido pelo usuário ficou [nao verificado] por ausência de metadados Git na cópia.

## 19/12 17:27 · sessao dd3d07ecf2b1 · - · - · origem=Ronald (tmux)

**3 candidatos confirmados em 136 linhas.**

- **1142 — P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO.** Confirmação sem justificativa humana permanece possível (`app/chamados/services/validacao.py:705`, `:795`, `:809`, `:872`). Correção simples na origem, amparada pela L-007 e pelo aval de 30/10 (`app/docs/LEIS.md:65`, `app/docs/PROMPTS.md:1692`). Número afetado [não verificado]. A trilha impede reconstruir as confirmações históricas (`app/docs/RELATO.md:11707`). O317, antiga dependência, encerrou sua segunda fatia (`app/docs/RELATO.md:11683`).
- **1128 — GRADE-FOLGA-GERADOR.** O gerador consulta folgas exclusivamente do vínculo (`app/escala/models.py:1431`, `:1436`, `:1460`), gravando o resultado (`app/ponto/portas/celula.py:341`, `:1465`). O juiz existente estabelece que folga manual pertence à pessoa (`app/ponto/precedencia.py:226`, `:244`, `:255`; `app/docs/CORTES.md:567`). Cura na origem para futuras, passado exige `!` (`app/docs/BACKLOG.md:1128`). Impacto [não verificado].
- **1159 — FOLGA-TRABALHADA-RESOLVE.** O botão exclui `folga_trabalhada` e o serviço recusa o veredito em dia que não seja trabalho (`app/colaboradores/services/calendario.py:93`, `:96`; `app/ponto/services/veredito_celula.py:400`). O aval já determina a correção humana por `flip_tipo` (`app/docs/PROMPTS.md:1666`). Caso nominal col502 em `app/docs/BACKLOG.md:1159`, total [não verificado].

**Contagem consolidada do trecho 954–1160 do anexo**

- Instrumento, selo, cron, pista, registro técnico: 53.
- Medida, caso sem dano demonstrado ou ato futuro: 16.
- Pousado, absorvido ou já feito: 21.
- Espera de lei, aval ou `!`: 7.
- Dependência de obra aberta: 20.
- App: 1.
- Candidatos selecionados: 3.
- Residual sem confirmação individual: 15.

**Total: 136.** Os residuais são `BACKLOG.md:1001,1002,1004,1008,1039,1077,1080,1082,1085,1086,1096,1102,1132,1140,1144`. Não concluí a verificação integral de seus fluxos de produção.

## 19/12 17:26 · sessao ea42827f4179 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: exigir motivo na porta de encerramento administrativo | onde: app/chamados/models.py:505

## Oito candidatas, por prioridade

**1. BACKLOG:2738 — ADMIN-FECHA-SEM-MOTIVO**

- **Defeito:** `ChamadoColaborador.fechar` aceita resolução vazia. A transição grava o encerramento sem exigir motivo. A trilha registra estado e ator, mas omite o motivo. `app/chamados/models.py:327`, `:505`; `app/chamados/services/fecho_runtime.py:181`.
- **Impacto:** 18 dias encerrados sem motivo. Pessoas distintas [nao verificado]. Contar colaboradores dos chamados encerrados via admin sem resolução ou motivo na trilha. `app/docs/BACKLOG.md:2738`.
- **Cura:** validação obrigatória na origem, com campo de motivo na tela. A mesma classe já foi curada no encerramento administrativo de disputas. Lei respondida pela L-007. `app/chamados/models.py:2410`; `app/docs/LEIS.md:65`.
- **Arquivos da cura:** `app/chamados/models.py:505`, `app/chamados/services/fecho_runtime.py:181`, `app/chamados/services/acoes_chamado.py:294`.

**2. BACKLOG:3485 — A4-PUSH-E-BOTAO-DA-ESPERA** [nao verificado]

- **Defeito:** push comunica espera de validação do DP mesmo quando falta documento. O botão PDF do histórico no painel de ausência aponta para uma página HTML. `app/ponto/services/ausencia.py:986`; `app/templates/ponto/partials/painel_ausencia.html:258`; `app/ponto/views.py:2035`, `:3055`.
- **Impacto:** 12 pessoas, 25 chamados em 90 dias, um chamado em 30 dias. Uso do botão PDF [nao verificado]. `app/docs/BACKLOG.md:3485`.
- **Cura:** saída simples, usando a espera correspondente ao estado e identificando corretamente o formato oferecido. A obra-mãe pousou em 17/12. Lei de UI respondida em L4 e L9. `app/docs/BACKLOG.md:2159`; `app/docs/LEIS-UI.md:39`, `:95`.
- **Arquivos da cura:** `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035`.

**3. BACKLOG:3460 — LASTRO-GUARDA-NO-CADASTRO**

- **Defeito:** o cadastro permite ativar tipo de ausência sem faixa de precedência. A prévia do chat também pode aprová-lo. O juiz posteriormente recusa o mesmo tipo. `app/ponto/services/ausencia.py:1987`; `app/ponto/services/checar_ausencia.py:23`; `app/ponto/precedencia.py:104`.
- **Impacto:** [nao verificado]. Cruzar tipos ativos ausentes do mapa de precedência com colaboradores que possuem ausências desses tipos. A população da LASTRO foi de 124 pessoas em novembro e 93 em dezembro, conforme `app/docs/BACKLOG.md:2846`.
- **Cura:** guarda simples no cadastro, reutilizando a validação existente. Lei respondida pela LASTRO-FAIXA-SEM-DEFAULT, pousada em 19/12. `app/docs/BACKLOG.md:2269`; `app/ponto/services/ausencia.py:75`.
- **Arquivos da cura:** `app/ponto/services/ausencia.py:1987`, `app/ponto/views_tipos_ausencia.py:79`, `app/ponto/services/checar_ausencia.py:23`.

**4. BACKLOG:3351 — DP-LOTE-ACHADOS-FILA**

- **Defeito:** regularizar retorno pode devolver ao estado pendente uma justificativa já decidida, quando esta permanece sem saída informada. A consulta ao turno aberto ocorre antes da transação. `app/ponto/services/regularizacao.py:51`, `:87`.
- **Impacto:** [nao verificado]. Contar colaboradores com justificativa decidida, entrada ainda órfã e saída informada nula. Conferir mudanças posteriores na trilha de regularização.
- **Cura:** validação sob trava na origem. A classe já foi curada na porta de justificativa do aplicativo. LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA pousaram. `app/ponto/services/justificativa.py:126`; `app/docs/BACKLOG.md:2510`, `:2688`.
- **Lei:** L-007 exige trilha. A regra específica para eventual reabertura da justificativa nessa operação permanece [nao verificado]. `app/docs/LEIS.md:65`.
- **Arquivos da cura:** `app/ponto/services/regularizacao.py:87`, `app/ponto/services/justificativa.py:126`.

**5. BACKLOG:2736 — BO-0611-05-TEM-GPS-LEITORES**

- **Defeito:** o juiz considera coordenada zero como ausência de GPS. A contagem de vínculo e a reavaliação de ocorrências continuam aceitando pares apenas por serem não nulos. `app/ponto/services/geofence.py:51`, `:145`, `:436`.
- **Impacto:** o censo registrou 35 leitores divergentes entre 41 sítios. Pessoas afetadas [nao verificado]. Contar colaboradores com batidas de coordenada zero e comparar as decisões desses leitores com o juiz. `app/docs/BACKLOG.md:2736`.
- **Cura:** corrigir os leitores para consultar o juiz antes de limitar as batidas examinadas. A obra-mãe já pousou. A autoridade está decidida. `app/docs/BACKLOG.md:2613`; `app/docs/CORTES.md:572`.
- **Arquivos da cura:** `app/ponto/services/geofence.py:51`, `app/chamados/views.py:727` e demais leitores divergentes do censo.

**6. BACKLOG:2734 — TRIAGEM-OFFLINE-FILA**

- **Defeito:** a PWA guarda a precisão do GPS no IndexedDB e omite o campo durante a sincronização. A API aceita esse campo e o juiz usa sua ausência para classificar posição exterior como GPS incerto. `app/static/pwa.js:107`, `:143`; `app/api/views.py:426`; `app/ponto/services/geofence.py:111`.
- **Impacto:** [nao verificado]. Contar colaboradores com batidas sincronizadas, coordenadas válidas e `gps_accuracy` nula. A existência da precisão no dispositivo antes do envio exigiria evidência adicional.
- **Cura:** saída simples, transmitir o campo de precisão já coletado. A triagem de câmera offline permanece em obra parada. Esta fatia é de transporte do GPS. O contrato do campo já existe na API. `app/docs/BACKLOG.md:2707`; `app/api/views.py:659`.
- **Arquivos da cura:** `app/static/pwa.js:143`, com validação do recebimento em `app/api/views.py:426`.

**7. BACKLOG:2731 — BO-ROTULO-FILA-DO-VERIF-C6**

- **Defeito:** o PDF do histórico imprime diretamente `status_local`, embora a tela disponha do catálogo de rótulos. O filtro também aceita estados ausentes do seletor. `app/relatorios/pdf_chamados.py:116`; `app/chamados/templatetags/chamados_tags.py:84`; `app/relatorios/views.py:800`.
- **Impacto:** [nao verificado]. Cruzar registros de emissão de PDF do histórico com os chamados e estados apresentados.
- **Cura:** reutilizar o catálogo e validar o filtro na origem. O terceiro vocabulário já pousou. Lei de UI respondida por L1 e L6. `app/docs/BACKLOG.md:2730`; `app/docs/LEIS-UI.md:23`, `:77`.
- **Arquivos da cura:** `app/relatorios/pdf_chamados.py:116`, `app/relatorios/views.py:800`, `app/chamados/services/verbos.py:170`.

**8. BACKLOG:2827 — F-346-FILA-OPUS**

- **Defeito:** a remarcação de férias conserva a confirmação anterior após alterar as datas, oculta o reenvio na tela e carece de trilha própria da remarcação. `app/ferias/services.py:729`; `app/templates/ferias/_secao_colab.html:118`; `app/ferias/views.py:741`.
- **Impacto:** [nao verificado]. Cruzar agendamentos confirmados com alterações posteriores de datas e mensagens de confirmação. 
- **Cura:** cabe aviso na origem e trilha da remarcação pela L-007. Invalidar a confirmação exige resposta específica de lei, pois o teste atual exige sua conservação. A F-346 já pousou. `app/docs/LEIS.md:65`; `app/ferias/test_remarcar_limpa_janela_f346.py:107`; `app/docs/BACKLOG.md:2118`.
- **Arquivos da cura:** `app/ferias/services.py:729`, `app/ferias/views.py:741`, `app/templates/ferias/_secao_colab.html:118`.

## Descartes

As referências numéricas abaixo correspondem às linhas de `app/docs/BACKLOG.md` presentes no anexo.

- **Inventário de leitores, portas e juízes, sem defeito individual demonstrado — 278.** `app/docs/BACKLOG.md:2990` a `:3316`.
- **Instrumentos, selos, crons, hooks, medidas, registros de aval e resíduos técnicos — 111.** Linhas 2726, 2733, 2747–2749, 2754, 2760–2765, 2768, 2770–2771, 2773–2774, 2779, 2785, 2787, 2790, 2792, 2821, 2824, 2831, 2836, 2843, 2863, 2866, 2869–2870, 2900, 2910, 2913, 2918–2919, 2945–2946, 2951, 2957, 2959–2960, 2963–2967, 2974, 2977–2979, 2982–2984, 2987, 3317–3320, 3322, 3324–3325, 3329, 3333, 3336, 3339, 3342, 3346, 3348, 3356, 3368, 3373, 3375, 3384, 3386–3390, 3395–3396, 3402–3403, 3405–3410, 3416, 3418, 3420, 3424–3425, 3428, 3436, 3441–3445, 3464, 3468, 3476–3482, 3484.
- **Pousados, absorvidos ou superados — 17.** Linhas 2739, 2793, 2850, 2855, 2896, 2898, 2909, 2962, 2975–2976, 3347, 3380–3381, 3398, 3432, 3471–3472.
- **Espera de corte, `!`, decisão, medida ou lista ao DP — 49.** Linhas 2724, 2728–2729, 2753, 2777, 2815, 2834, 2837, 2845–2846, 2849, 2853, 2856–2858, 2860–2861, 2864, 2867, 2897, 2899, 2916–2917, 2944, 2948–2950, 3332, 3337, 3341, 3353–3355, 3399, 3401, 3421, 3426–3427, 3430, 3434, 3438–3440, 3454, 3461–3463, 3469–3470.
- **Dependência ou fatia com obra proprietária — 31.** Linhas 2723, 2737, 2781, 2796, 2804, 2806–2807, 2829, 2905, 2912, 2915, 2921, 2923, 2925–2926, 2928, 2947, 2969–2970, 3327–3328, 3350, 3367, 3393, 3431, 3446–3447, 3449, 3455, 3487, 3489.
- **Espera do aplicativo nativo — 3.** Linhas 3453, 3456, 3458.
- **Menor prioridade, ocorrência não demonstrada ou complemento de fatia — 4.** Linhas 2732, 3374, 3451, 3486.

**Total do anexo — 501 linhas = 493 descartadas + 8 selecionadas.**

**Limite da leitura:** conferi os pontos de código citados nas candidatas e alguns descartes. A classificação das demais linhas utiliza o texto do anexo. Não conferi individualmente o código dos 278 sítios do inventário nem todos os resíduos agrupados. Seus efeitos atuais ficam [nao verificado]. Nenhum arquivo foi alterado.

## 19/12 17:26 · sessao 3d5bab8dfe96 · - · - · origem=Ronald (tmux)

**Candidatas do trecho (76 linhas)**

1. **1513 — O50-CELULA-APOS-DESLIGAMENTO.** A porta de desligamento chama `fechar_vinculos_ativos`, que deixa vigências futuras abertas. O gerador respeita a vigência declarada e continua podendo gerar trabalho após demissão. `app/colaboradores/services/desligamento.py:230-232`, `app/colaboradores/services/vinculo.py:650-669`, `:883-892`, `app/ponto/portas/celula.py:1423-1465`. Medidos 108 colaboradores, 2.546 células na produção em 11/11 (`BACKLOG.md:1513`), 2.580 dias na sombra em 17/12 (`RELATO.md:9863`). Cura na porta, com regeneração futura. Lei decidida na origem (`RELATO.md:9851,9863`); passivo espera `!`. DESLIGADO fatia 1/2 já pousou (`RELATO.md:11155`). Arquivos de cura citados acima e `app/ponto/services/cadastro_futuro.py`.

2. **1204 — O121-A1-VINCULO-CORRIGE-O-PASSADO.** O piso e a guarda de regeneração persistem em `app/colaboradores/services/vinculo.py:64-102` e `app/ponto/portas/celula.py:248-251`. Medida histórica de 31 dias barrados em um colaborador, corrigido posteriormente (`BACKLOG.md:1408`). Atual [nao verificado]; contar colaboradores distintos nos registros de auditoria «NAO regenerados: competencia LAVRADA», conforme `PROMPTS.md:1674`. A L-113, cláusula 2, permanece pela metade (`LEIS.md:209`). Cláusulas 1 e 3 já curadas. O65 fechou (`BACKLOG.md:1547`). O aval libera a A1 após VETO A (`PROMPTS.md:1674`); guarda 09 permanece segundo `PROMPTS.md:3714`. Cura nas guardas da porta, com trilha e tratamento da competência guardada.

3. **1174 — VETO-ATO-HUMANO-MOSTRA-E-TRILHA.** `app/chamados/models.py:1442-1445` pula a consulta de veto quando humano, e `:1492-1499` só registra a recusa. O vigia explicita a falta de trilha humana em `app/ponto/services/furos_vetados.py:88-116`. Pessoas afetadas [nao verificado]; contar colaboradores distintos nos achados do vigia e cruzar com ações humanas da auditoria. Cabe em aviso e trilha na origem. Lei explícita `PROMPTS.md:1659`; pouso A já baixado em `BACKLOG.md:1184`, B/C residuais. Cura em `chamados/models.py`, `chamados/services/trilha_reabertura.py`, `chamados/views_arquivar.py`, `chamados/views.py` e `chamados/services/competencia_trancada.py`.

**Contagem exclusiva**

- Instrumento, selo, cron, placar ou registro — 17.
- Já pousado, absorvido ou lista — 7.
- Espera corte, `!` ou congelamento — 14.
- Dependência, complemento ou motor — 28.
- Medida anterior à cura — 3.
- Menor prioridade ou defeito de produto não comprovado — 4.
- Candidatas — 3.

Total 76. Classificação por linhas encaminhada ao agente principal. Código dos descartados sem leitura integral [nao verificado].

## 19/12 17:26 · sessao 3b3eb9f57720 · - · - · origem=Ronald (tmux)

Recorte de 1972 a 2289, total de **95 linhas do anexo**.

**Candidatos confirmados**

- **2176 MESA-BOTOES-CEGOS-SEM-TRATADOR.** O template envia duas ações sem tratadores, e o POST devolve “Nada a fazer” (app/templates/chamados/partials/modal_fio.html:190-204, app/chamados/services/fio.py:818,1019). Um chamado medido, número de pessoas [não verificado]. Contar colaboradores distintos com perguntas cegas não respondidas pelo predicado de app/chamados/templatetags/chamados_extras.py:6-11. Saída simples autorizada pela LEIS-UI.md:40-41, retirar botões sem ação. Implementar exclusão requer conferir a lei de preservação dos fatos (BACKLOG.md:1256). Cura em modal_fio.html e fio.py.
- **2198 CDV-D3-SAVE-INTEGRAL.** Instâncias carregadas antes da trava são salvas integralmente na vinculação e transferência de posto (app/colaboradores/views.py:350,377,1496,1517). A guarda confere situação e depois salva todos os campos (app/colaboradores/services/colaborador.py:84-92,152-160). Pode perder edição concorrente do código Domínio (views.py:1331). Pessoas afetadas [não verificado], correlacionar trilhas de cadastro e transferência, além de reproduzir concorrência. Cura na origem por `gravar` com os campos declarados da operação (colaborador.py:45,126-136). Desligamento já relê sob trava e grava campos determinados (desligamento.py:153-156,230). Precedente LOTE3 pousado (BACKLOG.md:2519).
- **2209 [nome]-VIEW-EMPRESAS-VISIVEIS.** POST busca colaborador por PK sem conferir escopo e pode editar sua célula (app/ponto/views.py:3625-3632,3645-3652). Pessoas [não verificado], contar colaboradores fora do escopo e atos registrados da porta. Cabe validação pelo juiz de escopo existente (app/colaboradores/mixins.py:238-259) e pelo filtro de empresas visíveis (app/colaboradores/queries.py:78-86). A gaveta irmã já recebeu a guarda (colaboradores/views.py:3106-3112). A classe remanescente está registrada em BACKLOG.md:1953, item 5.

**Classificação exclusiva**

- Instrumento/medida, 29 — 1972,1974,2026,2028,2029,2046,2048,2049,2060,2064,2069,2073,2088,2089,2092,2095,2101,2152,2154,2187,2203,2215,2216,2222,2224,2235,2240,2266,2268.
- Aval/ordem, 11 — 2018,2019,2020,2024,2037,2039,2040,2041,2042,2045,2243.
- Pousado/absorvido/mesma classe, 6 — 2093,2120,2127,2185,2231,2250.
- Dependência/lei/sem vez, 22 — 2025,2047,2143,2146,2148,2151,2153,2155,2180,2184,2202,2211,2212,2214,2230,2232,2264,2271,2284,2286,2289,2282.
- Lista do admin/zero/aviso, 8 — 2105,2149,2165,2169,2177,2207,2249,2253. Confirmado em RELATO.md:1153-1155.
- Mecanismo atual e alcance ainda [não verificado], 16 — 1987,2116,2124,2140,2142,2158,2160,2182,2208,2210,2254,2255,2262,2274,2275,2281.
- Candidatos, 3 — 2176,2198,2209.

Total 95. Se a linha 2209 for tratada como saldo da obra já registrada em BACKLOG.md:1953, são 2 candidatos e 7 no grupo da mesma classe.

## 19/12 17:25 · sessao feb5181a9680 · - · - · origem=Ronald (tmux)

Recorte 2291–2718 do anexo, 161 linhas.

**Candidatos confirmados:** 2293, 2405, 2488, 2520, 2521, 2527. Evidências de código, medidas e dependências enviadas ao agente principal. A dependência da 2520 foi resolvida pelo pouso de DESLIGADO em 18/12 (`app/docs/RELATO.md:11155`).

**Contagem dos grupos:**

- Instrumento, selo, cron, medida, aval ou conduta — 78.
- Pousado ou absorvido — 5.
- Dependência de obra aberta, corte ou `!` — 38.
- Alcance zero medido, lista administrativa, aviso ou código órfão — 15.
- Demais riscos de produto sem confirmação suficiente — 19.
- Candidatos confirmados — 6.

Total: **161**. Os números exclusivos das linhas foram enviados ao agente principal. A linha 2624 teve o trecho intermediário truncado, mas seu estado de andamento foi identificado. O código dos demais descartados não recebeu verificação individual.

## 19/12 17:24 · sessao 66d5b631a295 · - · - · origem=Ronald (tmux)

Recorte 1525–1969, 65 linhas do anexo. Candidatas confirmadas no código desta cópia:

- **1705 — [nome]-HE-NAO-POR-MINUTO.** A gestão usa decisão por dia, ignorando os minutos já recusados (`app/ponto/services/gestao_he.py:92-108,302-310`). Caso histórico de um colaborador (`app/docs/BACKLOG.md:1705`); frota [nao verificado], cruzar recusas vigentes do admin e minutos novos da lavra. Cura de tela em `gestao_he.py`. A regra está respondida (`app/docs/CORTES.md:480`), e a recusa do sistema já recebeu tratamento equivalente (`app/docs/RELATO.md:5672`).
- **1699 — RETRATO-PDF-HORA-DA-GERACAO.** A tela conhece o instante da lavra, mas o PDF só mostra instante da geração (`app/folha/views_retrato.py:205,243,431-439,477-483`; `app/relatorios/pdf_base.py:74,145`). Um colaborador documentado (`app/docs/BACKLOG.md:1699`); total [nao verificado], comparar retratos com fechamento posterior. Aviso simples no PDF, em `views_retrato.py`. A autoridade e seu frescor já são tratados na tela (`app/docs/BACKLOG.md:1698`; `app/folha/views_retrato.py:205-212`).
- **1854 — FURO-APURADO-FALSE-EM-VEZ-DE-NONE.** O encerramento filtra a lista de furos (`app/ponto/services/fechamento.py:1141-1145`), mas as duas lavras passam essa lista integral (`:1487,1541`) e todos os dias ausentes recebem `False` (`app/ponto/services/dia_pago.py:378`). Alcance [nao verificado], contar colaboradores com dia não encerrado na hora da lavra e `furo_apurado=False`. Exige alteração da semântica diária da lavra, em `fechamento.py`, `dia_pago.py` e leitores. L-073 (`app/docs/LEIS.md:102`), triestado (`app/ponto/services/dia_pago.py:178`). O teto já curou a afirmação prematura de `True` (`app/ponto/services/fechamento.py:451-486`).
- **1966 — FICHA-LE-O-CARIMBO.** A ficha passa vínculos sem a célula (`app/colaboradores/services/ficha.py:120-128`), embora a autoridade seja a geradora (`app/escala/alimentacao.py:240-259,281-289`). Alcance [nao verificado], comparar a seleção atual com a seleção alimentada pela célula de hoje. Cura em `ficha.py` e caminho que carrega a célula. Lei O69 (`app/docs/BACKLOG.md:1556`); mesma classe curada em outros leitores (`app/docs/CORTES.md:490`; `app/docs/BACKLOG.md:1967`). Custo da consulta excederia teto em uma query (`app/docs/BACKLOG.md:1966`).

Grupos exclusivos, números referentes a `app/docs/BACKLOG.md`:

- Instrumento/conduta/limpeza técnica/medida/registro (23) — 1528, 1529, 1532, 1533, 1534, 1535, 1539, 1551, 1736, 1739, 1807, 1811, 1829, 1834, 1839, 1840, 1842, 1859, 1921, 1935, 1938, 1950, 1952.
- Curadas/absorvidas (4) — 1712, 1730, 1735, 1872. Esta última pousou segundo `app/docs/RELATO.md:6322`; choice presente em `app/ponto/models.py:24`.
- Espera corte, ordem, censo obrigatório ou dependência (24) — 1525, 1537, 1541, 1704, 1728, 1729, 1733, 1805, 1808, 1831, 1846, 1848, 1850, 1853, 1868, 1930, 1931, 1932, 1933, 1934, 1936, 1937, 1941, 1969.
- Sem confirmação suficiente de classe, código ou nexo (7) — 1597, 1710, 1722, 1818, 1845, 1877, 1911.
- Evolução/cadastro/zero sem obra (3) — 1527, 1838, 1844. A classe de truncamento de 1838 teve zero de alcance (`app/docs/BACKLOG.md:1837`).

Total de 65, incluindo quatro candidatas.

## 19/12 17:24 · sessao 72d6ddbc0a3f · - · - · origem=Ronald (tmux)

**Candidatos confirmados**

- **829 — RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER.** As recusas de sobreposição ainda omitem fatos e ações necessárias ao DP. A mensagem de criação pede que o próprio DP procure o DP, e a edição informa apenas número, tipo e início. `app/ponto/services/ausencia.py:571-575`, `:608-614`, `:793-800`. Caso nominal de uma pessoa, col298. Total [nao verificado]. As duas dependências pousaram (`BACKLOG.md:2510`, `:2688`). Cabe aviso na origem usando o juiz existente (`app/ponto/turnos.py:2941`). Lei respondida em `CORTES.md:544`. Cura em `ponto/services/ausencia.py`, `ponto/views.py` e respectivos templates.
- **746 — HJ-091-REJEITADA-SOBREVIVE-A-JANELA.** A troca de datas apaga ausências rejeitadas fora da janela e uma troca posterior pode recriá-las aprovadas (`app/ferias/services.py:733-746`, `app/ponto/services/ausencia.py:1681-1687`, `:1610-1620`). Há 18 candidatos e zero sequências provadas (`BACKLOG.md:746`). Cabe aviso ao DP decidido em 13/12. Preservar a rejeição exige resposta de lei. Cura em `ferias/services.py`, `ferias/views.py` e `ponto/services/ausencia.py`.

**Contagem exclusiva, 107 linhas**

- Instrumento, selo, pista, cron, medida ou registro — 63.
- Baixa, absorção ou decisão de lista sem obra — 23.
- Espera de lei, corte ou `!` — 7.
- Dependência de obra ou investigação existente — 7.
- Resíduo estrutural sem defeito de produto demonstrado — 5.
- Candidatos confirmados — 2.

Os mecanismos dos demais itens foram classificados pelos respectivos registros do `BACKLOG.md:742-949`. Não conferi individualmente toda a implementação dos descartados.

## 19/12 17:24 · sessao 44e302b929ed · - · - · origem=Ronald (tmux)

**Candidatos confirmados**

- **3460 LASTRO-GUARDA-NO-CADASTRO.** A origem permite ativar tipo sem faixa. A validação já existe para lançar ausências, mas falta no cadastro e na prévia do chat. `app/ponto/services/ausencia.py:75,1987`, `app/ponto/views_tipos_ausencia.py:79`, `app/ponto/services/checar_ausencia.py:23`. Cabe guarda simples pela regra registrada em `app/docs/BACKLOG.md:2269`. Impacto específico [nao verificado].
- **3351 DP-LOTE-ACHADOS-FILA.** A regularização de retorno pode recolocar uma justificativa decidida sem saída no estado pendente. `app/ponto/services/regularizacao.py:87-104`. A classe já foi curada na porta de justificativa do app, `app/ponto/services/justificativa.py:126-138`. Cabe guarda sob trava. Impacto [nao verificado].
- **2827 F-346-FILA-OPUS.** Confirmar férias antigas deixa confirmação válida após remarcação, e a tela esconde o reenvio. A remarcação também carece de trilha própria. `app/ferias/services.py:729-749`, `app/templates/ferias/_secao_colab.html:118-135`, `app/ferias/views.py:741-758`. Cabe aviso e trilha pela L-007. Invalidar confirmação exige decisão específica, pois a preservação é testada em `app/ferias/test_remarcar_limpa_janela_f346.py:107-120`.
- **3374 AVISO-12X36-CLAUSULA-LIGADA.** Aviso cadastral possível independentemente de mudança no motor. Zero pessoas nas datas medidas em `app/docs/BACKLOG.md:3374`. Cabe somente o aviso de que falta resposta de lei, `app/core/views_config.py:282-346`, `app/ponto/motor_calculo_v2.py:1643-1664`.

**Descartes recomendados**

- Medida pendente ou lista ao DP — 2834, 2864, 2944, 3353–3355, 3461–3463 (`app/docs/BACKLOG.md` nas respectivas linhas).
- Dependência, corte ou lei pendente — 2804, 2806, 2837, 2867, 3332, 3341 (`app/docs/BACKLOG.md` nas respectivas linhas).

## 19/12 17:23 · sessao 266f6a7a554e · - · - · origem=Ronald (tmux)

Candidatos confirmados, em ordem de prioridade:

- **2738 — ADMIN-FECHA-SEM-MOTIVO.** Encerramento de chamado permite resolução vazia, com trilha sem motivo. A regra L-007 exige motivo, já obrigatório no encerramento administrativo de disputas. Medidos 18 dias, segundo `app/docs/BACKLOG.md:2738`. Evidências `app/chamados/models.py:505-511`, `:327-333`, `:2410-2420`, `app/chamados/services/fecho_runtime.py:181-188`, `app/docs/LEIS.md:65`.
- **3485 — A4-PUSH-E-BOTAO-DA-ESPERA.** Push fixo comunica decisão do DP mesmo quando falta documento. O histórico do drawer oferece PDF e abre HTML. Medidas de 25 chamados em 90 dias, 12 pessoas, segundo `app/docs/BACKLOG.md:3485`. Cura anterior pousada em `app/docs/BACKLOG.md:2159`. Evidências `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035`, `:3055`.
- **2731 — BO-ROTULO-FILA-DO-VERIF-C6.** PDF imprime código cru de status, enquanto a tela dispõe do catálogo de rótulos. Filtro pode aceitar estado que não aparece no seletor. Medida específica [nao verificado]. Evidências `app/relatorios/pdf_chamados.py:116-123`, `app/chamados/services/verbos.py:170-176`, `app/chamados/templatetags/chamados_tags.py:89-94`, `app/relatorios/views.py:800`. Obra-mãe no ar conforme `app/docs/BACKLOG.md:2730`.
- **3486 — A4-HISTORICO-FILA-DO-OPUS.** Mensagem ao reverter rejeição afirma existência de anexo inclusive para tipos que dispensam documento. Medida específica [nao verificado]. Evidências `app/ponto/views.py:2739-2742`, `app/ponto/services/ausencia.py:1086-1103`.

Todos admitem correção localizada. Demais decisões e evidências já encaminhadas ao agente principal.

## 19/12 17:23 · sessao 35b683c9acb7 · - · - · origem=Ronald (tmux)

**2736 — BO-0611-05-TEM-GPS-LEITORES** é o candidato mais forte deste recorte. O juiz considera zero como ausência de GPS, mas a contagem de vínculo e a reavaliação de ocorrências ainda consideram coordenadas não nulas, inclusive zero. A obra anterior pousou e a regra está decidida. Impacto humano [nao verificado]. `app/docs/BACKLOG.md:2613`, `app/docs/BACKLOG.md:2736`, `app/ponto/services/geofence.py:51`, `:145`, `:436`, `app/docs/CORTES.md:572`.

**2734 — TRIAGEM-OFFLINE-FILA** contém defeito de transporte isolável. O sincronizador salva a precisão do GPS no IndexedDB, porém omite o campo ao enviar a batida. A API aceita esse campo e o juiz classifica posição exterior sem precisão como incerta. Cabe correção simples no sincronizador. Impacto humano [nao verificado]. `app/static/pwa.js:117`, `:143`, `app/api/views.py:429`, `app/ponto/services/geofence.py:117`.

**2897 — RETRATO-HE-DIZ-A-IDADE** está parcialmente resolvida. A tela informa os horários de lavra, mas ainda carece do aviso de alteração posterior. Há precedente de aviso de frescor no retrato da folha. Impacto humano [nao verificado]. `app/templates/ponto/gestao_he.html:53`, `app/ponto/views.py:973`, `app/templates/folha/_retrato_barra.html:23`, `app/docs/BACKLOG.md:2897`.

## 19/12 17:18 · sessao a686c9b71d7b · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado | proximo: medir a retirada do piso nas competencias 11 e 12 | onde: app/ponto/services/espelho.py:1300

## 1. Censo dos chamadores

O piso é `max(DATA_INICIO_OPERACAO, início do vínculo ativo mais recente)`, limitado ao `hoje` recebido. A escolha do vínculo ativo independe desse `hoje`. (`app/ponto/services/espelho.py:42-51`)

Chamando de P o piso, I o início da apuração e F seu fim:

- Caminho comum: `[min(P,I), hoje]`.
- Caminho `periodo_exato=True`: `[I, min(F, hoje-1)]`.
- No caminho comum, **o piso somente altera o começo quando P < I**. Ele acrescenta passado à janela solicitada. (`app/ponto/services/espelho.py:1295-1302`)

| Chamador | Janela efetivamente solicitada | Piso interfere? |
|---|---|---|
| Tela administrativa | Competência navegada até hoje | Sim, se P < I. `app/ponto/views.py:158-164` |
| App `/api/espelho/v2/` | Competência corrente ou navegada até hoje | Sim, se P < I. `app/api/views.py:1295-1304` |
| App, justificativas GET | Espelhos mensais necessários aos últimos 30 dias | Sim, se P < I em cada chamada. `app/api/views.py:1946-1965` |
| Ficha/copiloto | Competência corrente até hoje | Sim, se P < I. `app/colaboradores/services/ficha.py:117-119,198-211` |
| Extrato parcial | Mês civil até `min(último dia, hoje)` | Sim, se P < I. `app/relatorios/views.py:532-569` |
| Cartão de ponto | Competência da empresa até ontem | **Não.** `app/relatorios/pdf_espelho.py:239-243,314-323` |
| PDF livre e rescisão | Período solicitado até ontem | **Não.** Inclusive `lavratura_parcial=True`. `app/relatorios/pdf_espelho.py:239-243` |
| `e6_oraculo` | Competência até hoje, ou referência informada | Sim, se P < I. `app/ponto/management/commands/e6_oraculo.py:296-316` |
| `e6_piso_autopsia` | Competência até F+1 | Sim, se P < I. `app/ponto/management/commands/e6_piso_autopsia.py:65-67` |
| `vinculo_do_dia_divergentes --topo-x-coluna` | Competência até F+1 | Sim, se P < I. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75` |
| `pdf_x_espelho_divergentes` | Competência até F+1 | Sim no lado espelho. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92-108` |
| `diff_pdf_x_espelho` | Competência até ontem | Sim no lado espelho. `app/relatorios/management/commands/diff_pdf_x_espelho.py:74-76` |
| Lavrador de HE | Competência até F | Sim, se P < I. `app/ponto/services/he_pendente_lavrado.py:76-87` |
| Lavrador de Cadastro x Realidade | Competências corrente e anteriores até hoje | Sim, se P < I. `app/ponto/services/cxr_na_lista.py:34-40,78` |
| Juiz do dono, chamado por teto e pautas | Competência do dia julgado até hoje de referência | Sim, quando precisa consultar o motor. `app/ponto/management/commands/e6_oraculo.py:162-195` |
| Portão do TXT | Competência até hoje | Sim, se P < I. `app/folha/porta_export.py:399-400,540` |

Os crons efetivamente ligados a esses caminhos são HE, teto, CxR e medição do portão. Pautas discordantes e os comandos de confronto são atos sob ordem. (`app/config/crons.py:561-562,1143-1154,1577-1593,1696-1711,1923-1935`)

Quantidade de pessoas nas quais P < I nas competências 11 e 12 [nao verificado].

## 2. O que muda até o consumidor final

### Tela, cartão e app

| Leitor | Consequência de começar em I |
|---|---|
| Tela administrativa | Retira dias da faixa semanal e respectivos cards anteriores a I. A montagem percorre todos os dias recebidos e o template os desenha. `app/ponto/services/espelho.py:173-201`; `app/templates/ponto/espelho.html:149-185` |
| Cartão/PDF | O piso é inerte. O coletor já usa o período exato, e o desenho lê seus dias e resumo. `app/relatorios/pdf_espelho.py:239-259,440,572` |
| App | Mantém as datas do mês civil, pois completa os dias sem card. Podem mudar as batidas, palavras e horas dos dias sem lavratura que ficaram fora do espelho. `app/api/views.py:1427-1458,1488-1515,1543-1601` |
| Justificativas do app | Pode perder uma opção de turno sem saída quando sua data pertence à janela móvel, mas foi retirada do espelho mensal consultado. `app/api/views.py:1946-1965` |
| Extrato parcial | O único valor recebido do espelho é `turnos_abertos`. As horas vêm de DiaPago. A saída chega à tela e ao CSV. `app/relatorios/views.py:557-588,615-639` |
| Ficha/copiloto | Recebe trabalhadas, extras, turnos, abertos e fonte do resumo. O cabeçalho usa `com_horas=False`. `app/colaboradores/services/ficha.py:198-211,267-283`; `app/api/views_mensageria.py:1149-1150` |

**Onde a competência neutraliza o passado adicional.** A soma das rubricas e dos turnos, as inconsistências, as datas de furos e os minutos de relógio são recortados pela competência. (`app/ponto/services/espelho.py:473-480,371-387,694-695,949-951`)

Além disso, `folha_manda` recebe I e F independentemente do piso, lê o fechamento ou a lavratura da competência e aplica os valores disponíveis. (`app/ponto/services/espelho.py:1369-1372`; `app/relatorios/cartao_pela_celula.py:318-325,349-384`)

Há exceções no resumo bruto. `dias_abono` e `dias_acima_do_teto_da_janela` nascem do resultado da janela integral. Também é possível que a mudança dos insumos do motor altere um resultado dentro da competência. Portanto, a igualdade de todo o resumo ainda depende de medida. (`app/ponto/services/espelho.py:1313-1324`; efeito efetivo [nao verificado]).

### Comandos

| Comando | O que chega à saída |
|---|---|
| `e6_oraculo` | Comparação de minutos e dono da divergência, somente nos dias I..F. `app/ponto/management/commands/e6_oraculo.py:320-381,401-452` |
| `e6_piso_autopsia` | Soma, excesso sobre previsto e detalhe diário, limitados a I..F. `app/ponto/management/commands/e6_piso_autopsia.py:118-155` |
| `vinculo_do_dia_divergentes --topo-x-coluna` | Topo, soma da coluna recortada e gravado. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75` |
| `pdf_x_espelho_divergentes` | Divergências apenas nos dias presentes no PDF. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:78-108` |
| `diff_pdf_x_espelho` | Divergências de chaves comuns do resumo, inclusive tamanho das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:89-113` |

Os dias anteriores a I ficam fora dos confrontos diários. Mudanças indiretas nos valores dos dias dentro da competência [nao verificado].

### HE lavrada e escritor monetário

O caminho é:

1. `dias_na_janela` recorta o espelho em I..F antes de devolver os dias. (`app/ponto/services/he_pendente_lavrado.py:76-87`)
2. A foto de HE soma pontas, minutos, decisões e dias trabalhados desses dias. (`app/ponto/services/he_pendente_lavrado.py:98-117`)
3. O lavrador pode revogar recusas do sistema e medir novamente. Grava a foto em `MetricaSnapshot`. (`app/ponto/services/he_pendente_lavrado.py:186-258`)
4. A foto chega à Gestão de HE, ao PDF de HE e à central. (`app/ponto/views.py:809-812,942-970`; `app/ponto/services/gestao_he.py:459-483`)

Se a retirada do passado alterar minutos **dentro da competência**, uma recusa do sistema poderá passar pelo juiz de revogação e provocar recálculo de `FechamentoMensal` e `DiaPago`. (`app/ponto/portas/he.py:536-550`; `app/ponto/services/fechamento.py:1417-1478,2238-2247`)

O escritor mensal tem sua própria janela e seu próprio laço de apuração. O piso chega indiretamente, pela decisão de HE que disparou a escrita. (`app/ponto/services/fechamento.py:648-676`; `app/ponto/portas/he.py:549-550`)

A ponta pequena também utiliza essa apuração, inclusive no consumidor dos eventos, e consulta a competência inteira do dia. (`app/ponto/services/ponta_pequena.py:65-118`)

Movimento de HE, revogação ou dinheiro nas competências 11 e 12 [nao verificado].

### Portão do TXT

Há dois efeitos distintos no código atual.

- **Recusa estrutural do TXT:** mede tela versus PDF, topo versus coluna, builder e rubricas. A soma da coluna e os minutos por rubrica são recortados pela competência. O resultado chega ao carimbo e a `conferir`, que é consultado pela view de exportação. (`app/folha/porta_export.py:540-591,713-780,795-870`; `app/folha/views.py:155-162`)
- **Retenção individual por HE:** a medição preserva as pendências como informação. A elegibilidade individual usa a foto lavrada e o estado vigente da decisão. Pode devolver `status='fora'`, motivo `he_sem_decisao`. (`app/folha/porta_export.py:765-780`; `app/folha/export.py:1109-1150`)

O próprio job do portão pode atualizar a foto HE antes de concluir o carimbo, quando a competência permite. Portanto, há caminho da medição para a retenção individual. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29-60,254-257`)

A mudança efetiva da recusa do TXT ou da retenção individual [nao verificado].

### Cadastro x Realidade, teto e pautas

- **CxR:** descarta publicações do motor fora da competência antes de formar a lista. Conserva a contagem `fora_da_competencia`. Esse diagnóstico pode diminuir mesmo que os itens lavrados sejam iguais. (`app/ponto/services/cxr_na_lista.py:78-137`)
- **C9/C12:** a foto lavrada chega aos leitores de cadastro e realidade, com dia, causa e dono. (`app/ponto/services/cxr_na_lista.py:142-185`; `app/escala/services/cadastro_realidade.py:431-466,1087-1111`)
- **Teto:** os pares candidatos vêm da autoridade de turnos. A lista do motor pode alterar o dono do dia julgado. (`app/ponto/services/teto_na_lista.py:67-87,110-117`)
- **Pautas:** os candidatos vêm das células discordantes da competência. O dono pode mudar de ESTRUTURA para CADASTRO. Isso altera o alvo de abertura e fechamento de pauta. (`app/ponto/management/commands/e6_oraculo.py:104-110,182-195`; `app/ponto/management/commands/pautas_discordantes.py:86-134`; `app/ponto/services/pautas_dos_discordantes.py:147-220`)

Existe ainda um caminho indireto da lista CxR lavrada para a classificação das sobras da grade e para a ata gravada pelo cartório. (`app/escala/utils.py:1034-1058`; `app/escala/orfa_classe.py:105-108`; `app/ponto/services/cartorio.py:1614-1618,2192-2224`)

Movimento efetivo de dono, pauta e ata [nao verificado].

## 3. Quem precisa do passado anterior à apuração?

| Leitor | Necessidade |
|---|---|
| Tela administrativa | Histórico visual, faixa semanal e cards. `app/ponto/services/espelho.py:173-201` |
| App | Dias do mês civil anteriores à competência corrente, quando já passou o corte da empresa. `app/ponto/janelas.py:36-45`; `app/api/views.py:1299-1304,1543-1601` |
| Justificativas | Dias da janela móvel de 30 dias em que há turno aberto. `app/api/views.py:1946-1965` |
| Gaveta | As duas competências que sua pergunta representa. Usa diretamente o piso e pode perder o vínculo anterior. `app/colaboradores/services/drawer.py:103-135` |

O motor precisa também da **borda da jornada**. Essa necessidade já tem porta própria, que busca um dia antes e um dia depois, incluindo a geometria das células. (`app/ponto/janelas.py:9-19`; `app/ponto/services/espelho.py:1080-1089,1107-1109,1222-1229`)

Uma dependência adicional do motor em meses anteriores a essa borda [nao verificado].

## 4. A regra escrita e as três alternativas

- **L-037:** o período pedido manda, qualquer que seja o vínculo. A lei cita expressamente o `min(piso, apur_ini)`. (`app/docs/LEIS.md:87`)
- **L-038:** o PDF lê a mesma autoridade do espelho. (`app/docs/LEIS.md:88`)
- **PISO-NAO-SOBE-POR-BATIDA:** o corte ainda declara DIO e início da escala vigente como piso e impede a primeira batida de elevá-lo. (`app/docs/CORTES.md:406`)
- **JUIZ-VINCULO-DO-DIA-NASCE:** a pergunta sobre vínculo deve ser respondida para o dia. (`app/docs/CORTES.md:490`)
- **RESUMO-UMA-FONTE:** os totais da competência têm autoridade única. (`app/docs/CORTES.md:394`)

| Alternativa | Consequência |
|---|---|
| Manter | Preserva o histórico adicional atual. Seu começo continua dependendo da data de início do vínculo ativo, podendo deslocar-se após uma troca. `app/ponto/services/espelho.py:43-51,1300` |
| Perguntar ao dono dos dias | Permite reconhecer os vínculos históricos e suas geradoras. Exige definir previamente o horizonte da pergunta e o tratamento de dias sem vínculo. A autoridade em lote já existe. `app/escala/alimentacao.py:240-298,346-370` |
| Usar somente a janela pedida | Garante sua cobertura, elimina a expansão pelo piso e aproxima os leitores de competência do caminho exato já usado pelo cartão. Retira histórico hoje consumido pela tela e potencialmente pelo app. `app/docs/LEIS.md:87`; `app/ponto/services/espelho.py:1295-1302,173-201`; `app/api/views.py:1543-1601` |

**O piso precisa continuar existindo?** Para garantir a cobertura da competência, a necessidade já desapareceu com L-037. Para decidir o histórico visual, permanece uma escolha de produto documentada no corte O25 e materializada nos leitores. A eliminação integral do helper exige resolver também a gaveta. (`app/docs/LEIS.md:87`; `app/docs/CORTES.md:406`; `app/colaboradores/services/drawer.py:110-124`)

Meu parecer é medir primeiro a troca exclusivamente do começo para I, preservando o fim de cada chamador. A escolha posterior do horizonte visual poderá reutilizar o juiz do vínculo do dia. (`app/ponto/services/espelho.py:1295-1302`; `app/escala/alimentacao.py:346-370`)

## 5. Sonda de leitura

```python
# Executar em processo Django já inicializado, no tenant da cópia de ensaio,
# com filesystem somente leitura e Python -B.
# A sonda compara o começo atual com apur_ini, mantendo o teto de cada leitor.
# Nenhum --apply, CSV, PDF auditável, lavrar, relavrar ou exportar.
# Execução e compatibilidade operacional: [nao verificado].

import sys
import logging
from collections import defaultdict
from contextlib import nullcontext
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import Model
from django.utils import timezone
from django.test import RequestFactory
from django.core.management import call_command
from rest_framework.test import APIRequestFactory, force_authenticate

from colaboradores.models import Colaborador, Empresa
from colaboradores.services import ficha, drawer
from ponto.services import espelho as E
from ponto.services import he_pendente_lavrado as HE
from ponto.services import cxr_na_lista, teto_na_lista, ponta_pequena
from ponto.services import pautas_dos_discordantes as pautas
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.janelas import janela_fechamento, janela_atual, janela_anterior
from ponto.models import projetar_revogacoes_he
from ponto.portas import he as porta_he
from folha import porta_export, export
from relatorios.pdf_espelho import _coletar_dados_espelho_mes
from relatorios import views as rv
from ponto import views as pv
from api.views import api_espelho_v2, api_justificativas

from ponto.management.commands import e6_oraculo, e6_piso_autopsia
from ponto.management.commands.pautas_discordantes import Command as Pautas
from relatorios.management.commands import (
    diff_pdf_x_espelho, pdf_x_espelho_divergentes,
    vinculo_do_dia_divergentes,
)

ANO = 2026
MESES = (11, 12)
AGORA = timezone.localtime(timezone.now())
HOJE = AGORA.date()
UM = timedelta(days=1)
GESTOR = SimpleNamespace(
    is_authenticated=True, is_superuser=True, is_staff=True,
)
stats = defaultdict(lambda: {
    'escopos_ok': 0, 'erros': 0, 'pessoas': set(),
    'pessoa_dias': set(), 'agregados': 0, 'tem_dias': False,
})


def canon(x):
    if isinstance(x, Model):
        return (x._meta.label, x.pk, getattr(x, 'orfa', None))
    if isinstance(x, (date, datetime, time, Decimal)):
        return str(x)
    if isinstance(x, dict):
        return sorted((str(k), canon(v)) for k, v in x.items())
    if isinstance(x, (list, tuple)):
        return [canon(v) for v in x]
    if isinstance(x, (set, frozenset)):
        return sorted((canon(v) for v in x), key=repr)
    if x is None or isinstance(x, (str, int, float, bool)):
        return x
    raise TypeError(type(x).__name__)


# Linhas comparáveis: (colab, data ou None, campo, valor).
# None na data significa resumo ou decisão sem localização diária.
def mapa(linhas):
    out = defaultdict(list)
    for cid, dia, campo, valor in linhas:
        chave = (cid, str(dia)[:10] if dia else None, campo)
        out[chave].append(repr(canon(valor)))
    return {k: sorted(v) for k, v in out.items()}


def par(leitor, mes, escopo, ler, piso_novo=date.max):
    s = stats[leitor, mes]
    try:
        with transaction.atomic():
            a = mapa(ler())
        # espelho.py:1300: min(date.max, apur_ini) == apur_ini.
        with transaction.atomic(), patch.object(
            E, 'piso_visual', return_value=piso_novo,
        ):
            b = mapa(ler())
    except Exception as exc:
        s['erros'] += 1
        print(leitor, mes, escopo, type(exc).__name__, '[nao verificado]')
        return

    s['escopos_ok'] += 1
    chaves = a.keys() | b.keys()
    s['tem_dias'] |= any(d is not None for _, d, _ in chaves)
    dif = {k for k in chaves if a.get(k) != b.get(k)}

    s['pessoas'].update(c for c, _, _ in dif if c is not None)
    s['pessoa_dias'].update(
        (c, d) for c, d, _ in dif if c is not None and d is not None
    )
    s['agregados'] += sum(c is None for c, _, _ in dif)


CAMPOS_DIA = (
    'status', 'status_rotulo', 'tem_card', 'batidas', 'retratadas',
    'veredito_dia', 'palavra_dia', 'cor_dia', 'minutos_realizados',
    'realizado_aberto', 'n_turnos_abertos', 'entradas_turno_aberto',
    'realizado_grade', 'pago_h', 'rubricas', 'falta_frase',
    'he_fora_da_janela', 'he_estado', 'ausencia', 'isencao',
    'folga', 'feriado', 'inconsistente',
)


def dias(c, linhas):
    return [
        (c.pk, d['data'], 'dia', {k: d.get(k) for k in CAMPOS_DIA})
        for d in linhas
    ]


def tela(c, mes):
    # ponto/views.py:158-222: captura o contexto realmente publicado.
    req = RequestFactory().get('/ponto/espelho/', {
        'mes': mes, 'ano': ANO, 'colab': c.pk,
    })
    req.user = GESTOR
    with patch.object(pv, 'render', lambda req, tpl, ctx: ctx):
        r = pv.espelho_ponto(req)
    linhas = dias(c, r['dias'])
    linhas.append((c.pk, None, 'resumo', r['resumo_mes']))
    linhas.append((c.pk, None, 'inicio',
                   min((d['data'] for d in r['dias']), default=None)))
    return linhas


def pdf(c, mes):
    # relatorios/pdf_espelho.py:239-243,314-323.
    r = _coletar_dados_espelho_mes(c, mes, ANO, agora=AGORA)
    return dias(c, r['dias']) + [(c.pk, None, 'resumo', r['resumo'])]


def app(c, mes, justificativas=False):
    # api/tests/test_espelho_app_fonte_e_geometria.py:72-75.
    view = api_justificativas if justificativas else api_espelho_v2
    req = APIRequestFactory().get('/api/', {'mes': mes, 'ano': ANO})
    force_authenticate(req, user=c.usuario)
    resposta = view(req)
    assert resposta.status_code == 200
    r = resposta.data
    if justificativas:
        return [
            (c.pk, d['data'], 'turno_aberto', d)
            for d in r['turnos_abertos']
            if janela_atual(date.fromisoformat(d['data']), c.empresa)[1].month == mes
        ]
    return [(c.pk, d['data'], 'dia', d) for d in r['dias']] + [
        (c.pk, None, 'resumo', r['resumo'])
    ]


def extrato(mes):
    # relatorios/views.py:505-639.
    req = RequestFactory().get('/relatorios/extrato/', {
        'mes': mes, 'ano': ANO,
    })
    req.user = GESTOR
    with patch.object(rv, 'render', lambda req, tpl, ctx: ctx):
        r = rv.extrato_parcial(req)
    return [
        (l['colaborador'].pk, None, 'turnos_abertos', l['turnos_abertos'])
        for l in r['linhas']
    ]


def ler_ficha(c, mes):
    # ficha.py:117-119,198-211.
    # Competência histórica: referência hipotética em seu último dia.
    _, fim = janela_fechamento(mes, ANO, c.empresa)
    r = ficha.ficha_do_colab(
        c, hoje=min(fim, HOJE), com_proposta=False, com_pendencias=False,
    )
    return [(c.pk, No

[truncado em 20000 de 35969 caracteres]

## 19/12 17:17 · sessao be8ec91e0077 · REABRIR-QUESTIONARIO-DESTRUTIVO · leitura · origem=Code

RESUMO: achado | proximo: decidir recobrar ou reabrir sob a trava da disputa, com RED do POST misto | onde: app/chamados/views.py:1468

## 1. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| O sistema já faz certo? | Parcialmente. Preserva a resposta anterior no histórico, mas retira a resposta vigente se existir qualquer resposta corrigível, mesmo havendo pendências vivas. `app/chamados/views.py:1476–1495`, `app/chamados/services/disputa_emissao.py:1871–1892` |
| Quantas pessoas afeta? | A triagem de 17/12 registra **198 pessoas**. A contagem atual e o número de pessoas que efetivamente sofreram o problema estão [nao verificado]. `app/docs/BACKLOG.md:3331` |
| Cabe na origem com validação ou aviso simples? | Sim. Os dois serviços necessários existem. O aviso também existe, mas o POST continua dando prioridade à reabertura. A decisão deve ocorrer sob a trava. `app/chamados/services/acoes_disputa.py:105–117`, `app/templates/chamados/partials/modal_fio.html:375–415`, `app/chamados/views.py:1468–1495` |
| A classe já foi curada ou está em outra obra? | A preservação do histórico foi entregue por REABRIR-NAO-DESTROI. O206 entregou o botão Cobrar resposta. A prioridade da cobrança na disputa mista permanece como complemento da porta da família chamado, com aval de 20/10. `app/docs/BACKLOG.md:1256`, `:1661`, `:3331` |

### O que acontece hoje, concretamente

Numa disputa aberta com uma pergunta respondida corrigível e uma pergunta pendente viva, o gestor confirma a retirada de uma resposta, o POST arquiva essa resposta e limpa seu estado vigente. A pergunta que já estava pendente continua pendente. O colaborador recebe a solicitação de corrigir o questionário. `app/chamados/views.py:1473–1477`, `:1496–1519`, `app/chamados/services/disputa_emissao.py:1834–1892`

**O RED da obra é inverter essa prioridade.** Havendo pendência viva, cobrar preservando a resposta vigente, seu instante, sua validação e sua trilha. Essa é a regra expressa no aval de 20/10. `app/docs/BACKLOG.md:3331`

### Sonda pela função real — descrição, sem execução

1. Percorrer as disputas abertas, considerando a eleição real do cartão por `disputas_do_chamado_em_lote`. Deduplicar por disputa e colaborador. `app/chamados/services/fio.py:121–182`
2. Obter as corrigíveis mediante `perguntas_corrigiveis(d)`. Obter as pendências vivas mediante o mesmo pré-filtro `q_nao_respondida()` e `pergunta_viva()` usados pelo POST atual. `app/chamados/juizes.py:1962–1968`, `app/chamados/views.py:1480–1485`
3. Contar disputas mistas, colaboradores distintos e respostas corrigíveis expostas à retirada. Estratificar os donos desligados pelo juiz `esta_desligado`, porque a execução atual os exclui. `app/colaboradores/services/desligamento.py:27–51`, `app/chamados/services/disputa_emissao.py:1846–1854`
4. Conferir a diferença entre o pré-filtro SQL do POST e a leitura composta usada por `espera_o_texto_do_colaborador`, chamada pelo cartão. `app/chamados/services/fio.py:226–252`
5. Medir o histórico de `DecisaoPergunta` com ato `REABERTURA`, por dia de `ato_em`, contando perguntas, disputas e colaboradores. Distinguir fotos com resposta anterior das que testemunham somente retirada de carimbo ou validação. `app/chamados/models.py:4816–4873`, `app/chamados/services/disputa_emissao.py:1871–1888`

A linha histórica testemunha o que foi retirado. A intenção do clique, a coexistência de outra pendência naquele momento e a atribuição de todos os atos ao gestor permanecem [nao verificado]. O escritor também é chamado por outras portas. `app/chamados/views.py:1477`, `app/chamados/models.py:2811`, `app/chamados/services/validacao.py:1032`, `app/chamados/services/materializacao.py:1365`

### Conferência do x_1 de 17/12

| Afirmação de x_1 | Situação nesta cópia |
|---|---|
| Histórico preservado | Confirmada. A foto integra a sequência de `DecisaoPergunta` e aparece no modal. `app/chamados/services/disputa_emissao.py:1871–1892`, `app/templates/chamados/partials/modal_fio.html:208–218` |
| Disputa mista ainda perde respostas vigentes | Confirmada. O ramo `if n` antecede a consulta às pendências vivas. `app/chamados/views.py:1476–1485` |
| Existe Cobrar resposta | Confirmada. Tem limite diário por colaborador e registra o envio. `app/templates/chamados/partials/modal_fio.html:388–390`, `app/chamados/views_cobrar.py:24–57` |
| POST sem corrigíveis recobra | Confirmada, desde que haja pergunta sem resposta viva. `app/chamados/views.py:1479–1495` |
| Confirmação avisa sobre a retirada | Confirmada nos dois formulários. `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`, `app/templates/chamados/detalhe_local.html:324–335`, `app/templates/chamados/partials/modal_fio.html:405–414` |
| Decisão sob trava | A leitura das corrigíveis já ocorre sob trava. Falta aplicar a prioridade da pendência. `app/chamados/services/acoes_disputa.py:105–117` |
| Fila e lei existentes | Confirmadas. A linha atual registra também a triagem de 198 pessoas e a abertura depois do pouso da DESLIGADO. `app/docs/BACKLOG.md:3331` |

**Mudança relevante após DESLIGADO-PORTA-DO-CHAMADO.** O juiz e o escritor passaram a excluir a via `desligamento`, o escritor consulta o desligamento do dono sob trava, e a porta física do lote preserva a via terminal. A prioridade entre corrigíveis e pendências permanece igual. `app/chamados/juizes.py:1962–1968`, `app/chamados/services/disputa_emissao.py:1846–1854`, `app/chamados/models.py:4098–4107`, `app/chamados/views.py:1476–1485`

O pouso da fatia consta em `app/docs/BACKLOG.md:2366`. O diff histórico exato em relação à árvore de 17/12 está [nao verificado].

## 2. TRECHOS DAS PORTAS

### Mapa dos caminhos

| Porta | Trecho integral para recorte | Chegada |
|---|---|---|
| Detalhe do gestor | `app/templates/chamados/detalhe_local.html:320–337` | POST nativo |
| Modal do fio | `app/templates/chamados/partials/modal_fio.html:402–415` | POST HTMX na mesma rota |
| Rota comum | `app/chamados/urls.py:21` | `views.reabrir_disputa_supervisao` |
| Supervisão | `app/chamados/views.py:1415–1519` | Escritor ou recobrança |
| Correção pelo colaborador web | `app/templates/chamados/partials/_card_atendimento.html:201–211`, `app/chamados/urls.py:20`, `app/chamados/views.py:1354–1412` | `DisputaSupervisao.reabrir_por_colab` |
| Correção pelo colaborador API | `app/api/urls.py:94`, `app/api/views.py:2626–2664` | Mesma porta do modelo |
| Recusa explícita | `app/chamados/views.py:537–552`, `app/chamados/services/fio.py:898–915`, `app/ponto/services/veredito_celula.py:295–309` | `validacao.recusar_pergunta` |
| Lote de ausência rejeitada | `app/ponto/signals.py:300–301`, `app/chamados/services/materializacao.py:1307–1377` | Escritor de reabertura |
| Comando de cura do limbo | `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72` | Escritor mediante `--apply` |

Os cinco pontos de chamada de produção do escritor encontrados são `app/chamados/views.py:1477`, `app/chamados/models.py:2811`, `app/chamados/services/validacao.py:1032`, `app/chamados/services/materializacao.py:1365` e `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`. O reexport está em `app/chamados/models.py:5595`.

### Tela e fio

Os dois formulários enviam `disputa_anunciada` e `corrigiveis_anunciadas`. O detalhe usa POST nativo e o modal usa `hx-post`. Ambos consultam `perguntas_corrigiveis` pela tag/filtro. `app/templates/chamados/detalhe_local.html:324–335`, `app/templates/chamados/partials/modal_fio.html:405–414`, `app/chamados/templatetags/chamados_tags.py:251–269`

A confirmação compartilhada, completa, em `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`.

```django
{% if n %}data-confirmar="Isto devolve as perguntas ao colaborador: as {{ n }} resposta(s) de agora saem da pergunta e ficam guardadas em Respostas anteriores." data-confirmar-verbo="Reabrir (guarda as respostas)"{% endif %}
```

### POST comum do gestor

Função completa em `app/chamados/views.py:1415–1519`. Imports de módulo relevantes em `:12–13`, `:22`. O trecho decisório completo está em `:1464–1495`, reproduzido abaixo.

```python
    from django.db import transaction
    from chamados.models import reabrir_para_correcao as _reabrir2
    from chamados.services.acoes_disputa import corrigiveis_sob_a_trava

    with transaction.atomic():
        qs, recusa = corrigiveis_sob_a_trava(chamado, d, disputa_anunciada=disputa_anunciada)
        if recusa:
            return _responder(*recusa)
        n = qs.count()
        if str(n) != corrigiveis_anunciadas:
            return _responder('aviso', 'A quantidade de respostas corrigiveis mudou desde que a tela foi exibida. '
                              'Recarregue a pagina.')
        if n:
            quantas = _reabrir2(qs)
        else:
            # REABRIR-PENDENTE-PELO-JUIZ: so recobra pergunta sem resposta E viva.
            from chamados.models import pergunta_viva as _viva_pend
            from chamados.juizes import q_nao_respondida
            sem_resp = list(PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=d).prefetch_related('decisoes'))
            total_pend = sum(1 for p in sem_resp if _viva_pend(p))
            if total_pend:
                from chamados.services.disputa_emissao import recobrar_questionario
                recobrar_questionario(chamado, d, request.user, request=request)
                return _responder('sucesso',
                                  'Cobrado de novo: %d pergunta(s) em aberto, aviso '
                                  'reenviado ao colaborador e prazo renovado. Se a '
                                  'resposta dele e que esta errada, use Rejeitar ou '
                                  'Corrigir.' % total_pend)
            if sem_resp:
                return _responder('aviso', '%d pergunta(s) sem resposta, nenhuma viva na fila: '
                                  'nada a cobrar do colaborador.' % len(sem_resp))
            return _responder('aviso', 'Nenhuma pergunta cadastrada nesta disputa.')
```

Na saída de reabertura, a view anexa ocorrência, tenta enviar push, registra `reabrir_disputa` e informa a quantidade reaberta. `app/chamados/views.py:1496–1519`

### Trava e releitura

Corpo completo de `app/chamados/services/acoes_disputa.py:105–117`, com imports.

```python
def corrigiveis_sob_a_trava(ch, d, *, disputa_anunciada):
    """F5 v5 achado 1 (CONTRATO-V2 (1)): o que AUTORIZA a supervisao a reabrir o questionario -- a disputa ABERTA do
    chamado (`fio._disputa_do_chamado`, a mesma que a porta resolveu) e as perguntas que o juiz da por corrigiveis --
    relido sob a trava do dono, na ordem C->D->Ch. Retorna (queryset, recusa). Chamar dentro de `atomic`."""
    from chamados.models import PerguntaDisputa, perguntas_corrigiveis as _corrig
    from chamados.services.fio import _disputa_do_chamado
    PerguntaDisputa.trava_na_ordem(d.colaborador_id, disputas=[d.pk], chamados=[ch.pk, d.chamado_id])
    fresca = _disputa_do_chamado(ch)
    if fresca is not None and fresca.colaborador_id != ch.colaborador_id:
        return None, ('erro', 'Nenhuma disputa aberta neste chamado.')
    if fresca is None or fresca.pk != d.pk or str(fresca.pk) != disputa_anunciada:
        return None, ('aviso', 'A disputa aberta mudou desde que a tela foi exibida. Recarregue a pagina.')
    return _corrig(fresca), None
```

### Escritor da reabertura

Fonte integral em `app/chamados/services/disputa_emissao.py:1801–1892`. Abaixo, corpo executável completo, com os imports. Docstring e comentários extensos foram omitidos do recorte.

```python
def reabrir_para_correcao(qs, *, por=None, motivo='', ato='reabertura'):
    campos = dict(respondida_em=None, validada_em=None, validada_por=None, resposta_colab='')
    from django.db import transaction
    from django.utils import timezone
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.services.trava_do_colaborador import exigir_colaboradores_travados
    if ato not in DecisaoPergunta.ATOS_COM_FOTO:
        raise ValueError('reabrir_para_correcao: ato %r nao leva foto (%s)' % (ato, DecisaoPergunta.ATOS_COM_FOTO))
    qs = qs.exclude(via_resolucao=PerguntaDisputa.VIA_DESLIGAMENTO)
    with transaction.atomic():
        _donos = set(qs.values_list('disputa__colaborador_id', flat=True))
        PerguntaDisputa.trava_na_ordem(_donos)
        exigir_colaboradores_travados(_donos, 'reabrir_para_correcao')
        from colaboradores.services.desligamento import esta_desligado
        qs = qs.exclude(esta_desligado(filtro=True, relacao='disputa__colaborador'))
        _agora = timezone.now()
        _linhas = PerguntaDisputa.linhas_do_evento(qs)
        _vazias = [
            _pk for _pk, _txt, _resp, _val, _mat, _via in qs.values_list(
                'pk', 'resposta_colab', 'respondida_em', 'validada_em', 'materializada_em', 'via_resolucao')
            if _via not in PerguntaDisputa.VIAS_FORA_DO_FATO
            and not ((_txt or '').strip() or _resp is not None or _val is not None or _mat is not None)]
        _so_no_ato = {
            _q.pk: DecisaoPergunta.composta(_q).validada_em
            for _q in (PerguntaDisputa.objects.filter(pk__in=_vazias).prefetch_related('decisoes')
                       if _vazias else ())}
        DecisaoPergunta.registrar([
            dict(pergunta_id=_pk, ato=ato, ato_texto=_txt or '', respondida_original_em=_resp,
                 validada_original_em=_val if _val is not None else _so_no_ato.get(_pk),
                 validada_original_por_id=_vpor, ato_em=_agora,
                 ato_por=por, ato_motivo=(motivo or '')[:240])
            for _pk, _txt, _resp, _val, _vpor, _mat, _via in qs.values_list('pk', 'resposta_colab', 'respondida_em',
                                                                            'validada_em', 'validada_por_id',
                                                                            'materializada_em', 'via_resolucao')
            if _via not in PerguntaDisputa.VIAS_FORA_DO_FATO
            and ((_txt or '').strip() or _resp is not None or _val is not None or _mat is not None
                 or _so_no_ato.get(_pk) is not None)])
        n = PerguntaDisputa.descarimbar_em_lote(qs, **campos)
        PerguntaDisputa.acordar_celulas(_linhas)
        return n
```

A escrita física está em `app/chamados/models.py:4066–4107`, incluindo a guarda de integridade do par, a exigência de trava e a exclusão das vias preservadas. O trecho final é `:4098–4107`.

### Serviço que recobra

Fonte integral em `app/chamados/services/disputa_emissao.py:1987–2035`. Import de módulo em `:1`. Corpo executável completo, com os imports.

```python
from chamados.catalogo.motor import prazo_de_cobranca

def recobrar_questionario(chamado, disputa, autor, request=None):
    from django.utils import timezone as _tz
    from chamados.models import PerguntaDisputa
    from core.observ import engolir
    from chamados.juizes import q_nao_respondida
    pendentes = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()
    nome = getattr(autor, 'get_full_name', lambda: '')() or getattr(
        autor, 'username', 'sistema')
    if chamado is not None:
        chamado.definir_prazo_sla(prazo_de_cobranca(_tz.now()))
        with engolir('chamados', 'followup_trilha_recobranca', chamado_id=chamado.pk):
            from chamados.services import nota as _nota
            _nota.anexar_ocorrencia(chamado, '[Re-cobranca do questionario - %s]\n'
                          'Supervisao cobrou de novo as %d pergunta(s) que o '
                          'colaborador ainda nao respondeu. Push reenviado e ' [nao verificado]
                          'prazo renovado.' % (nome, pendentes), tipo='recobranca_questionario', autor_tipo='dp_rh', autor_user=autor if getattr(autor, 'pk', None) else None)
    enviou = False
    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
        push_fcm_colaborador( [nao verificado]
            disputa.colaborador, 'Voce tem pergunta em aberto',
            'A supervisao esta esperando sua resposta sobre o seu ponto.',
            tipo='disputa')
        enviou = True
    from core.auditoria import registrar_log
    registrar_log(request, 'recobrar_questionario', 'DisputaSupervisao',
                  disputa.pk,
                  'Re-cobranca por %s: %d pergunta(s) pendente(s), push ' [nao verificado]
                  'reenviado, prazo renovado' % (nome, pendentes))
    return {'pendentes': pendentes, 'push': enviou} [nao verificado]
```

Há uma divergência de universo dentro dessa porta. O POST conta pendências **vivas**, enquanto `recobrar_questionario` conta todas as perguntas selecionadas por `q_nao_respondida`. A quantidade na trilha pode divergir da quantidade apresentada ao gestor. `app/chamados/views.py:1482–1491`, `app/chamados/services/disputa_emissao.py:2010`, `:2017–2021`

### Demais chegadas ao escritor

- **Colaborador web e API.** A função compartilhada `DisputaSupervisao.reabrir_por_colab` limita as solicitações a duas, verifica disponibilidade da correção, trava o dono e relê a disputa. A chamada ao escritor passa autor e motivo. Recorte integral com imports em `app/chamados/models.py:2731–2823`, especialmente `:2769–2815`. A API traduz os estados em respostas HTTP em `app/api/views.py:2626–2664`.

- **Recusa explícita do gestor.** As cascas usam `acao_recusar_pergunta`; a regra mora em `recusar_pergunta`. O escritor recebe `ato=recusa`, preservando uma foto por ato. Recortes integrais em `app/chamados/services/acoes_disputa.py:77–102`, `app/chamados/services/validacao.py:934–1061`. Import e chamada em `app/chamados/services/validacao.py:964`, `:1032–1033`.

- **Lote de ausência rejeitada.** Revalida a rejeição e a ausência de outra cobertura sob trava. Devolve as perguntas que a ausência absorveu e reabre as disputas mediante a porta do sistema. Recorte integral com imports em `app/chamados/services/materializacao.py:1307–1377`, import `:1328`, chamada `:1365–1371`.

- **Comando de cura.** Confere o conjunto medido, apresenta diagnóstico e chama o escritor somente com `--apply`. Recorte integral com imports em `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72`, import `:45`, guarda `:49–54`, chamada `:71`.

- **Ressurreição e reabertura administrativa de disputa fechada.** São outras operações. A primeira alcança diretamente a porta de descarimbar em lote. A segunda pode abrir nova conversa/pergunta. `app/chamados/models.py:1655–1791`, `app/chamados/services/acoes_disputa.py:241–318`

## 3. ESCRITORES E LEITORES DO ESTADO

### Campos atingidos

| Estado | Efeito da reabertura |
|---|---|
| `resposta_colab` | Esvaziado |
| `respondida_em` | Anulado |
| `validada_em`, `validada_por` | Anulados |
| `materializada_em`, `materializada_por` | Anulados |
| `via_resolucao` | Esvaziada, respeitando vias preservadas |

`app/chamados/services/disputa_emissao.py:1834`, `app/chamados/models.py:4098–4107`

O estado apresentado da pergunta é propriedade derivada. A reabertura muda os insumos do cálculo. `app/chamados/models.py:3703–3722`

```python
    @property
    def estado(self):
        """Estado da pergunta. LEITURA de `pergunta_viva` (HX-ESTADO-LE-A-ORDEM, 26/08).

        Antes este corpo tinha lista propria de excecoes por via e discordava
        do juiz, do queryset e da celula sobre a MESMA pergunta. Agora a ordem
        de precedencia mora num lugar so; aqui e' so a traducao dela em rotulo.
        """
        from chamados.juizes import pergunta_respondida
        _lido = DecisaoPergunta.composta(self)
        if _lido.validada_em is not None:
            return self.RESOLVIDA if self.materializada_em is not None else self.VALIDADA
        if pergunta_viva(self):
            return self.RESPONDIDA if pergunta_respondida(_lido) else self.PENDENTE
        if self.materializada_em is not None:
            return se

[truncado em 20000 de 40847 caracteres]

_5132 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
