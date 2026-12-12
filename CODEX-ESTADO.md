# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 05:40** · publicado em **12/12/2026 05:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 05:40 · sessao 4517217d56b6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta da ORACULO | onde: x_avais.txt:2

## Divergências

1. **DIVERGENCIA 1 — Regra (d), universo e bloqueio do TXT.** O aval diz “dia sem julgamento nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista”. Na cópia, `classificar_export` marca como `fora` o colaborador retido por `furo_espelho`, e `montar_linhas_export` só emite para `entra`. A view recolhe os retidos e ainda chama a montagem para os demais. O aval deixa em aberto se o bloqueio é da emissão inteira por empresa ou do colaborador, e se “TXT” designa o universo candidato ou o arquivo emitido. Isso também muda o universo de `e6_oraculo --so-txt`, que filtra por `entra`. A exceção expressa **CONFERE**: entrada e saída batidas com furo só de intervalo são pagáveis e a pergunta segue aberta pela L-033. `x_avais.txt:2` · `x_avais.txt:3` · `app/folha/export.py:819` · `app/folha/export.py:831` · `app/folha/export.py:1084` · `app/folha/views.py:226` · `app/folha/views.py:237` · `app/ponto/management/commands/e6_oraculo.py:307` · `x_leis_vivo.md:83`

2. **DIVERGENCIA 2 — Leitor do intervalo com override.** O aval diz “devido = o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada e julgada sozinha”. O leitor nomeado pela L-032, `intervalo_cadastrado`, só aproveita a lista de pausas do dia quando há mais de uma, e nesse ramo devolve a soma. Para uma única pausa de override, volta aos campos-base do template. Já `EscalaColaborador.pausas_do_dia` devolve as janelas do DNA da célula quando ele existe. A fórmula do aval **CONFERE** com a L-031 complemento. A referência ao leitor é ambígua justamente no caso de pausa que a ORACULO precisa medir, pois as interfaces da cópia devolvem resultados diferentes. `x_avais.txt:2` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `x_leis_vivo.md:82` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:162` · `app/ponto/juiz_batida.py:169` · `app/escala/models.py:298` · `app/escala/models.py:1177` · `app/escala/models.py:1200`

3. **DIVERGENCIA 3 — Remissão ao corte 529 no DIFF.** O item 07 de TOLERÂNCIA diz “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. O corte citado diz literalmente “diferenca > 0 = PAREI com numero”, no recorte de `aplicar_tolerancia`. Existe uma divergência de remissão mesmo com o aval mais novo. O corte 529 trata de TOLERÂNCIA e sua extensão ao DIFF da ORACULO fica [nao verificado]. `x_avais.txt:4` · `x_avais.txt:7` · `app/docs/CORTES.md:529`

4. **DIVERGENCIA 4 — “Pronto em cada uma”, objeto do DIFF da ORACULO.** O aval fixa “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. O contrato do instrumento exige “donos x total x CSV, diferenca 0; 4 RED pela lei” e tabela, CSV e `rc_sombra` da mesma rodada. O corte da série histórica admite comparação apenas dentro da mesma versão, com recálculo da série e preservação do número antigo carimbado. O aval deixa em aberto quais referências entram no DIFF da ORACULO e se a entrega mede a série R1, o impacto no produto ou ambos. A ferramenta de DIFF de frota e o E6 respondem a perguntas diferentes no código da cópia. A ordem das etapas **CONFERE** como rito, com a bateria como certificado pela L-114 e o opus final exigido em mão única. `x_avais.txt:7` · `app/docs/RELATO.md:707` · `app/docs/PROMPTS.md:3609` · `app/ponto/services/diff_frota.py:3` · `app/ponto/management/commands/e6_oraculo.py:425` · `x_leis_vivo.md:156` · `CLAUDE.md:153` · `CLAUDE.md:159`

## Itens que conferem

| Item | Conferência |
|---|---|
| **Hierarquia e leis de intervalo** | **CONFERE.** A precedência declarada resolve o conflito com o dossiê sobre a pausa batida a menor. A L-031 complemento manda usar o devido cadastrado e indenizar o suprimido sem tolerância. A L-031 SDF dá zero indenizado e exige cadastro para o motor. A lista por nome está limitada à homologação. A linha 195 registra a dívida da flag. O adiamento literal consta no estado da L-031 à linha 79. L-032 sustenta o desconto cadastrado no não batido, e L-033 e o corte do miolo sustentam a pergunta. O pagamento do não batido segue a disposição expressa do aval mais novo. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` · `x_leis_vivo.md:195` · `app/docs/CORTES.md:424` · `app/docs/PISTA.md:12` |
| **Piso de par curto** | **CONFERE** a referência de 60 **segundos** para o piso do pareador da casa. O316 trata 0 ou 1 minuto como sobra, e o teste de 120 s exige que o par forme. A c24 ainda viola esse piso nos casos de `09:30` do laudo. `x_avais.txt:2` · `app/docs/PROMPTS.md:1259` · `app/ponto/turnos.py:137` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/tests/test_o316_par_de_um_minuto_nao_e_par.py:121` · `x_verif_c24_r.md:5` |
| **Invariantes do 2130 e fronteira do instrumento** | **CONFERE** a preservação declarada no aval, com a exceção expressa da flag. O texto integral dos quatro invariantes [nao verificado]. Nas checagens registradas, a célula soberana e o escritor canônico têm base nas L-020 e L-007. O registro mantém `turnos_do_colab` e `realizado_do_dia` como autoridades de produto. O laudo confirma as duas guardas `len(mi)>2`, a janela compartilhada e a propagação dos erros de TXT e espelho na c24. O mesmo laudo aponta decisões locais de dia e piso, envelope próprio de 26 h e uma captura na autópsia que converte erro em `0.0`. Essas ressalvas impedem atestar cumprimento integral na candidata. `x_avais.txt:1` · `x_avais.txt:4` · `x_leis_vivo.md:65` · `x_leis_vivo.md:71` · `app/core/juizes.py:202` · `app/core/juizes.py:216` · `app/ponto/motor_calculo_v2.py:519` · `app/ponto/motor_calculo_v2.py:980` · `x_verif_c24_r.md:15` · `x_verif_c24_r.md:16` · `x_verif_c24_r.md:17` · `app/ponto/management/commands/e6_piso_autopsia.py:112` |
| **Guarda e ESPELHO-ONLINE** | **CONFERE** a remissão à lei viva. A `GUARDA_COMPETENCIA` da cópia contém só 09/2026 e sua proteção de escrita consulta as empresas exportadas. O caminho genérico aceita `--motivo-exportada` e repassa o motivo à trilha. Fora da guarda, o corte mais novo sustenta lista ao DP no ato, sem TXT de reposição e sem DIFF antecipado como portão do apply. A entrega efetiva da lista e a vez da c27 [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:747` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` |
| **ORACULO e andamento** | **CONFERE.** A GRADE classifica a obra como `INSTRUMENTO`. A L-105 dá ao produto precedência e ao instrumento pouso próprio. A 7b sustenta parar só a obra afetada e seguir com as independentes. O B3 tem condição própria de liberação da árvore. A liberação efetiva [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `app/docs/GRADE-MESTRA.md:303` · `x_leis_vivo.md:133` · `app/docs/PISTA.md:38` · `CLAUDE.md:168` · `CLAUDE.md:174` · `bin/disjuntor.py:20` |

## Achados da conferência anterior

1. **RESOLVIDO pelo aval — etapa de retomada.** “Colhe verif_c24” substitui o passo da c22m. O BACKLOG fornecido e o laudo registram **quatro bloqueios na c24**: par curto, atribuição do dia, leitura do piso e abstenção indevida. O achado anterior era sobre qual rodada colher. Os quatro bloqueios continuam registrados no laudo. `x_confere_noite_r.md:7` · `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_verif_c24_r.md:1` · `x_verif_c24_r.md:5` · `x_verif_c24_r.md:7` · `x_verif_c24_r.md:9` · `x_verif_c24_r.md:11`
2. **RESOLVIDO pelo aval — pacote de pouso.** “Pouso proprio, fora do pacote do comboio e depois dele (L-105)” resolve o “pouso so no comboio” histórico do BACKLOG. `x_confere_noite_r.md:9` · `x_backlog_linha.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:133` · `app/docs/CORTES.md:389`

A cópia aberta contém o E6 legado, que ainda chama `minutos_do_oraculo(ts)`. As conclusões sobre o R1 da c24 vêm do laudo fornecido. O vínculo Git independente com `effbd15e44a89011d33a5620407b7ad195525e00`, a suíte integral da candidata, o DIFF da comp. 11 e o efeito em produção ficam [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:149` · `app/ponto/management/commands/e6_oraculo.py:328` · `x_backlog_linha.txt:1` · `x_verif_c24_r.md:32`

## 12/12 05:36 · sessao 387836dd7212 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: aguardar conclusao do pouso_f4 e reconferir o digest do merge das regras | onde: bin/disjuntor.py:2471-2483

## 1. Conferência do aval

**Nenhuma divergência factual encontrada.** (`x_aval.txt:1`, `x_laudo_1.md:1-10`, `x_relato_trechos.md:30-39`).

| Item | Conferência | Evidência |
|---|---|---|
| a. Commits | APROVADO exatamente `f5cc82e9b` + `5e828039e`, sobre `7f73a7391`, com guardado `fb1a5dc9…`. | `x_laudo_1.md:1-4`, `x_relato_trechos.md:33-34` (RELATO 2101 e 2103) |
| b. Escopo | Somente `CLAUDE.md`, `bin/tests/claude_md_linhas.ref` e `bin/tests/claude_md_regras.ref`. Nenhum código de produto ou alteração da HOOK-STOP-9G. | `x_diff_wt.patch:1-30,31-129,130-149`, `x_laudo_1.md:10` |
| c. Fila | O corte 1705 substitui 1235 e 1700, coloca a HOOK atrás do comboio e registra AVAL-CONFERIDO f2 com `pouso_f4` em voo. | `x_relato_trechos.md:37-39` (RELATO 2129-2132) |

As duas regras estão na cópia em `CLAUDE.md:162-167,220-225`. São duas disposições, com doze linhas físicas acrescentadas (`x_diff_wt.patch:5-30`).

A ordem anterior mandava esperar a HOOK (`x_relato_trechos.md:30-34`, RELATO 2097-2103). A nova ordem decorre do reposicionamento pelo corte 1705 e do aval agora conferido (`x_relato_trechos.md:39`, RELATO 2132, `x_aval.txt:1`).

Conclusão posterior do `pouso_f4` **[nao verificado]**.

## 2. Validade do APROVA-DIFF

**O merge anterior da f2 não invalida automaticamente o recibo.** O digest cobre o diff inteiro entre `HEAD` e a árvore candidata, excluindo `app/docs/`. A implementação calcula os registros de `git diff-tree`, incluindo os identificadores dos blobs anteriores e posteriores (`bin/disjuntor.py:2447-2456,2471-2483,2542`).

Recalculei em memória o digest original pelos três arquivos da cópia e pelas inclusões do patch. Coincide integralmente com o laudo (`x_diff_wt.patch:1-149`, `bin/disjuntor.py:2475-2483`, `x_laudo_1.md:3`).

`fb1a5dc99893b209f08af19f91070cffe8406ab5e2c41c593b9802419d89e463`

| Avanço da main | Consequência |
|---|---|
| Apenas `app/docs/` | Recibo preservado (`bin/disjuntor.py:2461,2478`, `bin/tests/test_wrapper2_lista_fechada.sh:146-156`). |
| f2 altera outros arquivos de `bin/`, sem modificar o diff das regras | Recibo preservado (`bin/disjuntor.py:2471-2483`). |
| f2 altera `CLAUDE.md` ou algum dos dois `.ref`, mudando os blobs do diff | Recibo invalidado, mesmo com merge limpo. Exige novo opus final (`bin/disjuntor.py:2475-2483,2556-2572`, `CLAUDE.md:280-287`). |

Os arquivos efetivamente alterados pela f2 `95746e717` e o digest resultante do futuro merge das regras estão **[nao verificado]**. O digest `82ffb732` registrado pertence à própria f2 (`x_relato_trechos.md:37`, RELATO 2129).

**Atenção adicional:** o laudo contém recibo somente para `MENOS-E-MAIS-1112-1615` (`x_laudo_1.md:3`). Se o merge declarar as duas identidades `OBRA:`, será necessário recibo próprio também para ENTRADA-DE-OBRA (`bin/disjuntor.py:2532-2535,2548-2572`, `bin/tests/test_wrapper2_lista_fechada.sh:135-143`). Existência desse segundo recibo **[nao verificado]**.

## 3. Lei viva contrária ao aval

**Nenhuma encontrada.** A L-105 exige pouso próprio de instrumento, separado de produto, coerente com o aval (`app/docs/LEIS.md:131`, `x_aval.txt:1`). A PARADA 3(b) exige conferir a ordem proposta pelo chat contra a lei e as dependências, respeitando o corte registrado (`CLAUDE.md:191-198`, `x_relato_trechos.md:39`).

Permanecem exigíveis a suíte verde e o recibo correspondente ao diff efetivo do pouso (`CLAUDE.md:158-161`, `bin/disjuntor.py:2556-2572`).

**Verde para a conferência do aval.** Liberação do merge futuro **[nao verificado]**. [nao verificado]

## 12/12 05:34 · sessao b8713c651b7e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado | proximo: conferir o diff do merge f2 e renovar o opus final se mudar o digest | onde: x_laudo_1.md:3

1. **O aval não diverge nos pontos citados.** O laudo aprova o pouso de `f5cc82e9b` + `5e828039e` e registra recibo guardado iniciado por `fb1a5dc9` (x_laudo_1.md:1-3); o RELATO confirma os dois commits na cópia e a aprovação às 16:20 (app/docs/RELATO.md:2101, 2103). O patch fornecido altera `CLAUDE.md` e dois arquivos `.ref` de `bin/tests`; não mostra alterações em código de produto nem na HOOK-STOP-9G (x_diff_wt.patch: cabeçalhos dos três diffs; x_laudo_1.md:5). O RELATO põe a HOOK atrás do comboio e registra o pouso_f4 do AVAL-CONFERIDO em voo (app/docs/RELATO.md:2132). O aval também põe o pouso depois do pouso_f4 e deixa a HOOK para depois do comboio (x_aval.txt:1). **Não há divergência entre essas afirmações.**

2. **O recibo só permanece válido se o digest coberto não mudar.** O laudo identifica a árvore lida e o recibo guardado (x_laudo_1.md:3); segundo o dado fornecido, o digest cobre a árvore inteira, exceto `app/docs` [nao verificado]. Avanços da main apenas em `app/docs/` não alteram essa parte coberta [nao verificado]. Se o merge de f2 mudar `bin/` ou `CLAUDE.md`, o digest muda e é necessário novo opus final [nao verificado]. Não há no dado o diff de f2 para confirmar se ele altera esses caminhos [nao verificado].

3. **Lei viva que contrarie o aval:** nenhuma [nao verificado].

## 12/12 05:34 · sessao 1f7d9bce5186 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado bloqueia 0 | proximo: conferir digest do merge apos pouso_f4 | onde: bin/disjuntor.py:2471

1. **O aval confere com os anexos nos pontos perguntados.**

   - O laudo aprova o pouso de **f5cc82e9b + 5e828039e**, registra HEAD `5e828039e` e recibo iniciado por `fb1a5dc9`; o RELATO associa esses commits às duas obras e registra a aprovação. O aval cita a mesma aprovação e o mesmo prefixo do recibo. `x_laudo_1.md:1`, `x_laudo_1.md:3`, `x_laudo_1.md:4`, `x_relato_trechos.md:2101`, `x_relato_trechos.md:2103`, `x_aval.txt:1`.
   - O laudo diz que o diff toca somente `CLAUDE.md` e os dois `.ref` de `bin/tests`; o patch fornecido mostra esses três arquivos, sem código de produto nem mudança da HOOK-STOP-9G. Isso confere com a proibição do aval de misturá-los. `x_laudo_1.md:10`, `x_diff_wt.patch:1`, `x_aval.txt:1`.
   - O RELATO primeiro registra a espera pela HOOK, mas o corte posterior **HOOK-VOLTA-A-FILA-1112-1705** a coloca atrás do comboio e informa que o `pouso_f4` da AVAL-CONFERIDO f2 estava em voo. O aval posterior manda pousar depois desse `pouso_f4`, sem esperar a HOOK: não há divergência entre essas pontas. A conclusão efetiva do `pouso_f4` é **[não verificado]**. `x_relato_trechos.md:2103`, `x_relato_trechos.md:2132`, `x_aval.txt:1`.

2. **O recibo pode continuar válido, mas a validade após a f2 precisa ser conferida no diff real do merge.** O digest é do **diff entre a base e a árvore do merge**, excluindo `app/docs/`, e não de todos os arquivos presentes na árvore. Portanto, commits anteriores apenas em `app/docs/` não alteram esse digest; e a f2 tocar `bin/` ou `CLAUDE.md` na main **não invalida automaticamente** o recibo se o diff final desta obra, relativo à nova main, conservar os mesmos registros cobertos. `bin/disjuntor.py:2448`, `bin/disjuntor.py:2471`.

   Se a f2 ou a resolução do merge alterar esse diff coberto, o digest muda: `fb1a5dc9…` deixa de casar e será necessário **novo opus final com recibo para o digest que pousa**. O conteúdo e o resultado efetivo da f2, assim como o digest futuro, são **[não verificado]**. `bin/disjuntor.py:2542`, `bin/disjuntor.py:2556`, `bin/disjuntor.py:2566`.

3. **Lei viva que contrarie o aval: nenhuma encontrada.** A lei exige suite verde antes de cada pouso e recibo correspondente ao diff guardado; são condições para executar o pouso, compatíveis com a ordem dada pelo aval. A suite da árvore que vier a pousar está **[não verificado]**. `CLAUDE.md:159`, `bin/disjuntor.py:2532`, `x_aval.txt:1`.

A conferência ficou em leitura; não foi criado `r.md` nem alterado arquivo. [não verificado]

## 12/12 05:33 · sessao a6421ed3044b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado bloqueia 0 | proximo: confirmar fim do pouso_f4 e conferir digest e recibos na nova base | onde: bin/disjuntor.py:2471

**1. O aval confere com o laudo e com o trecho mais recente do RELATO.** A ordem de pouso mudou no corte posterior. `x_aval.txt:1`, `x_laudo_1.md:1`, `x_relato_trechos.md:2132`. [nao verificado]

- **(a) Aprovação.** O laudo aprova exatamente `f5cc82e9b` e `5e828039e`. O `guardado` começa por `fb1a5dc9`, e o RELATO registra a aprovação às 16:20. `x_laudo_1.md:1`, `x_laudo_1.md:3`, `x_relato_trechos.md:2101`, `x_relato_trechos.md:2103`.
- **(b) Escopo.** O diff fornecido toca somente `CLAUDE.md` e os dois `.ref` em `bin/tests/`, `claude_md_linhas.ref` e `claude_md_regras.ref`. Zero código de produto e zero alteração da HOOK-STOP-9G nesse diff. Os dois blocos de regra estão na cópia em `CLAUDE.md:162` e `CLAUDE.md:220`. A identidade Git da cópia e a reprodução do diff pelos SHAs ficam `[nao verificado]`. `x_laudo_1.md:10`, `CLAUDE.md:162`, `CLAUDE.md:220`.
- **(c) Fila.** A diferença de ordem tem as duas pontas no RELATO. Às 16:20, o pouso ainda estava anotado para depois da HOOK-STOP-9G. Às 17:01, `HOOK-VOLTA-A-FILA-1112-1705` substituiu os cortes 1235 e 1700, botou a HOOK atrás do comboio e registrou `pouso_f4` da AVAL-CONFERIDO f2 em voo. O aval manda usar a próxima vaga depois desse pouso. O desfecho do `pouso_f4` está `[nao verificado]`. `x_relato_trechos.md:2103`, `x_relato_trechos.md:2129`, `x_relato_trechos.md:2132`, `x_aval.txt:1`. [nao verificado]

**2. O `APROVA-DIFF` vale enquanto o diff guardado for idêntico.** O código calcula o SHA-256 dos registros do **diff entre o `HEAD` atual da main e a árvore que o commit do merge gravará**, excluindo `app/docs/`. Um avanço só em `app/docs/` preserva o recibo se os demais registros do diff ficarem iguais. `bin/disjuntor.py:2460`, `bin/disjuntor.py:2471`, `bin/commit_msg.sh:36`.

- **Se a f2 pousar antes**, uma mudança dela em `bin/` ou `CLAUDE.md` que esteja igual na nova base e na árvore resultante fica fora do diff deste pouso. Portanto, tocar esses caminhos na f2, por si só, **não invalida** o recibo. Se a f2 mudar algum registro coberto do diff deste pouso, inclusive o blob de base do próprio `CLAUDE.md` ou de um `.ref` alterado, o `fb1a5dc9` deixa de valer. Com os `.ref` acionando a guarda, o novo digest exige novo opus final e recibo correspondente. `bin/disjuntor.py:2471`, `bin/disjuntor.py:2542`, `bin/disjuntor.py:2556`, `bin/disjuntor.py:2565`.
- **Neste caso**, o RELATO registra `95746e717` e o digest `82ffb732` da própria f2. Os caminhos exatos desse commit e o digest de MENOS-E-MAIS sobre a main após a f2 estão `[nao verificado]`. A porta exige recibo por identidade `OBRA:` declarada no merge. O anexo mostra o de MENOS-E-MAIS. Se ENTRADA-DE-OBRA também constar como identidade no merge, o recibo próprio dela está `[nao verificado]`. `x_relato_trechos.md:2129`, `x_laudo_1.md:3`, `bin/disjuntor.py:2373`, `bin/disjuntor.py:2545`.

**3. Lei viva que contrarie o aval de fila:** nenhuma encontrada. O pouso segue sujeito à suite verde, à separação de instrumento e produto e ao recibo do diff efetivo. `CLAUDE.md:159`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `.claude/skills/codex-e-agentes/SKILL.md:28`, `x_aval.txt:1`.

## 12/12 05:32 · sessao 7cb10fef8116 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado | proximo: confirmar o fim do pouso_f4 e conferir o digest do merge sobre a main atual | onde: bin/disjuntor.py:2471

**1. Conferência do aval**

- **Aprovação confere.** O `laudo_1` aprova exatamente `f5cc82e9b` e `5e828039e`. O RELATO registra os dois commits e a aprovação às 16:20. Recalculei o digest com o patch e os arquivos da cópia. O valor bate integralmente com o laudo e começa por `fb1a5dc9`, como diz o aval. A identidade do HEAD e a ancestralidade dos commits via Git ficam [nao verificado]. (`x_aval.txt:1`, `x_laudo_1.md:1–4`, `x_relato_trechos.md:33–34`, `bin/disjuntor.py:2471–2483`)
- **Escopo confere.** O patch toca apenas `CLAUDE.md`, `bin/tests/claude_md_linhas.ref` e `bin/tests/claude_md_regras.ref`. As mudanças são os dois trechos de conduta e suas referências de teste, sem código de produto nem alteração da HOOK-STOP-9G. (`x_aval.txt:1`, `x_laudo_1.md:10`, `x_diff_wt.patch:1`, `x_diff_wt.patch:31`, `x_diff_wt.patch:130`, `CLAUDE.md:162–167`, `CLAUDE.md:220–225`)
- **A ordem mudou no RELATO.** Os registros da aprovação ainda diziam «depois da HOOK-STOP-9G». O registro posterior, `HOOK-VOLTA-A-FILA-1112-1705`, põe a HOOK atrás do comboio e registra o `pouso_f4` da AVAL-CONFERIDO f2 em voo. O aval 1735 segue essa ordem ao indicar a próxima vaga depois do `pouso_f4`. O desfecho do `pouso_f4` fica [nao verificado]. (`x_relato_trechos.md:30–34` e `:37–39`, correspondentes ao RELATO vivo `:2097–2103` e `:2129–2132`, `x_aval.txt:1`)

**2. Validade do APROVA-DIFF**

- **Avanço só em `app/docs/` preserva o recibo.** O código calcula o SHA-256 dos registros do **diff inteiro de `HEAD` até a árvore do merge**, excluindo `app/docs/`. O digest permanece igual se os registros dos demais caminhos forem os mesmos. (`bin/commit_msg.sh:20`, `bin/commit_msg.sh:33–41`, `bin/disjuntor.py:2460–2483`)
- **A f2 invalida o recibo se mudar esse diff.** Uma mudança da f2 em outro arquivo de `bin/`, já incorporada ao novo `HEAD` e preservada no merge seguinte, fica fora do diff desse merge e por si só mantém o digest. Se a f2 mudar o blob de base de `CLAUDE.md` ou de um dos `.ref` do patch, ou se a resolução alterar qualquer registro coberto, o digest muda. Nesse caso, com os `.ref` no diff, a porta recusa `fb1a5dc9…` e exige novo opus final para o diff que vai pousar. O patch da f2, o digest após seu pouso e os `OBRA:` do futuro merge ficam [nao verificado]. A porta exige um recibo por `OBRA:` declarado. (`x_relato_trechos.md:37–39`, `bin/disjuntor.py:2471–2483`, `bin/disjuntor.py:2532–2572`)

**3. Lei viva contrária ao aval**

Nenhuma identificada. A L-105 exige pouso próprio para instrumento e suite verde. A exigência de recibo para o diff que pousa segue aplicável aos `.ref` em `bin/`. (`app/docs/LEIS.md:131`, `CLAUDE.md:158–161`, `.claude/skills/codex-e-agentes/SKILL.md:28–32`)

## 12/12 05:30 · sessao 6c3caa5f08f4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao chat a divergencia da L-093 antes do c40 | onde: app/docs/LEIS.md:111

# Conferência do aval — INTERVALO-PRE-ASSINALADO-CONTRATO c39

**Veredito: DIVERGE no item 2.** O aval atribui à L-093 uma regra de tolerância que ela não contém. `x_aval.txt:1`, `app/docs/LEIS.md:111`.

A conferência considera a cópia fornecida pelo c39. Correspondência independente com o hash `2f3ae5bd2` e com o main `0cf69a849` [nao verificado].

## 1. Sítios do motor — CONFERE

**B — Guarda de pontualidade.** `app/ponto/motor_calculo_v2.py:1247`

```python
_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)
```

A guarda consulta exclusivamente os períodos agrupados naquele dia. Quando identifica turno aberto ou par nulo, zera atraso e saída antecipada. `app/ponto/motor_calculo_v2.py:1194–1202,1272–1275`.

**C — Tolerância.** `app/ponto/motor_calculo_v2.py:2395–2399`

```python
if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:
    atraso = _de
if _ds is not None and _ds > TOLERANCIA_CONFORMIDADE_MIN:
    antecipada = _ds
return atraso, antecipada
```

A constante vale 10 minutos. Cada ponta é filtrada individualmente antes do teto diário. `app/ponto/motor_calculo_v2.py:60,1332–1338,2395–2399`.

Os dois endereços correspondem ao diagnóstico do construtor. `x_r_c39.md:5–6`.

## 2. L-093 — DIVERGÊNCIA

O texto literal é:

> **TETO ARITMETICO DA PONTUALIDADE**: `atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`. O desconto de pontualidade nunca cobra mais do que o tempo que de fato faltou.

`app/docs/LEIS.md:111`.

A L-093 disciplina o teto da soma e o rateio proporcional. **Não estabelece 5 minutos por marcação nem 10 minutos no dia.** `app/docs/LEIS.md:111`.

O motor implementa esse teto com `teto = max(0.0, float(prev) - trab)` e `fator = teto / soma`. `app/ponto/motor_calculo_v2.py:1350–1358`.

O próprio calculador distingue a tolerância do art. 58 e o teto da L-093 como etapas separadas. `app/ponto/calculador/regras.py:99–100`.

## 3. Fonte existente para 5/10 — CONFERE

Existe uma fonte comum com os dois valores. `app/core/regua_cct.py:39–46`.

```python
REGUA_LEGAL = {
    ...
    'tolerancia_marcacao_min': 5,
    'tolerancia_dia_min': 10,
```

| Fonte existente | Valor | Referência |
|---|---:|---|
| `REGUA_LEGAL['tolerancia_marcacao_min']` | 5 | `app/core/regua_cct.py:45` |
| `REGUA_LEGAL['tolerancia_dia_min']` | 10 | `app/core/regua_cct.py:46` |
| `TOLERANCIA_MINUTOS` | 5 | `app/ponto/motor_calculo_v2.py:47–50` |
| `TOLERANCIA_HE_MIN_DIA` | 10 | `app/ponto/motor_calculo_v2.py:48–51` |
| `TOLERANCIA_CONFORMIDADE_MIN` | 10 | `app/ponto/motor_calculo_v2.py:60` |
| `TOLERANCIA_CONFORMIDADE_DIA` | 20 | `app/ponto/motor_calculo_v2.py:61` |

**C pode consumir `REGUA_LEGAL` sem criar constante.** A própria documentação do motor identifica o art. 58, §1º, como origem do 5/10. `app/core/regua_cct.py:39–46`, `app/ponto/motor_calculo_v2.py:52–54`.

Há três ressalvas:

- Os parâmetros de tolerância da CCT ainda figuram em `SEM_EFEITO_NO_CALCULO`. `app/core/regua_cct.py:72–89`.
- O aval anterior da TOLERANCIA-SEM-LEITOR registra expressamente o 5/10 legal e reserva a ligação com o cadastro para depois do comboio. `app/docs/PROMPTS.md:3635`.
- Existe teste que proíbe o motor de usar `TOLERANCIA_MINUTOS` para julgar pontualidade e outro que fixa o comportamento atual de 10 minutos. `app/ponto/tests/test_f0_conformidade.py:29–36`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:89–96`.

A existência da fonte resolve a restrição de constante nova. A aplicação completa do limite diário somente no sítio `:2395` permanece [nao verificado].

## 4. B — Saída órfã sem juiz novo — CONFERE

O juiz existente já fornece a resposta por dia do turno. `app/ponto/turnos.py:241–252`.

```python
def datas_saida_orfa(turnos, ini=None, fim=None):
```

```python
return sorted({t.data_turno for t in (turnos or ())
               if t.entrada is None and t.saida is not None and t.data_turno is not None
               and (ini is None or ini <= t.data_turno) and (fim is None or t.data_turno <= fim)})
```

O caminho está disponível no motor:

| Etapa | Evidência |
|---|---|
| O motor obtém os turnos do juiz | `app/ponto/motor_calculo_v2.py:2726–2729` |
| Conserva os turnos em `self._turnos_juiz_calc` | `app/ponto/motor_calculo_v2.py:2778–2784` |
| O adaptador registra a saída órfã como anomalia e segue sem criar período | `app/ponto/adaptador_motor.py:61–70` |
| O espelho já publica `datas_saida_orfa` | `app/ponto/services/espelho.py:358–371` |
| O derivador já incorpora essas datas aos dias em aberto | `app/ponto/services/dia_decidido.py:351–354` |

A guarda pode consultar `datas_saida_orfa` sobre os turnos já carregados, usando o dia do juiz, sem criar outro julgador. `app/ponto/turnos.py:241–252`, `app/ponto/motor_calculo_v2.py:2783,1247`.

**Ressalva:** o calculador também empresta essa guarda, mas seu contexto não recebe os turnos do juiz na inicialização atual. A cobertura desse caminho precisa ser conferida antes da construção. `app/ponto/calculador/regras.py:114–123,274–282`.

## 5. Casos B/C do contrato V3 e competência exportada — [nao verificado]

| Evidência disponível | Resultado |
|---|---|
| `x_r_c39.md:1` | B curados 0/2 e C curados 0/3. |
| `x_r_c39.md:5` | Um exemplo B de 98,22 minutos, com referência a `x_classifica_c38.md`. |
| `x_r_c39.md:6` | Um exemplo C de 11,6188 + 5,1282 = 16,7470 minutos, com referência ao mesmo arquivo. |
| `x_classifica_c39.md:1,7–11` | Cinco casos A, nenhum B ou C. |
| `app/docs/PROMPTS.md:3667` | Aval DOIS-BANG-V3 existente, sem individualização dos cinco casos pedidos. |

Existem testes relacionados à saída órfã que preservam o parcial trabalhado. `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:91–104`.

Não localizei a relação individualizada dos dois B e três C do contrato V3 na cópia ou nos anexos. O `x_classifica_c38.md` citado pelo construtor não foi fornecido. [nao verificado]

**Competência protegida:** a única entrada ativa de `GUARDA_COMPETENCIA` é `(9, 2026)`. A competência 10 foi retirada expressamente. `app/ponto/services/fechamento.py:39–53`.

A proteção efetiva considera também a exportação vigente da empresa. `app/ponto/services/fechamento.py:1866–1878`.

Se algum dos cinco casos B/C alcança competência exportada ou guardada [nao verificado].

## 6. Sombra — CONFERE

A opção existe, inclusive com despacho explícito. `bin/sombra.sh:9,596`.

```bash
bin/sombra.sh --cobre INI FIM
```

A função lê o carimbo da sombra, verifica a cobertura do intervalo e retorna `0` para cobertura suficiente ou `1` para insuficiente. `bin/sombra.sh:219–234`.

O `--cobre` verifica a cobertura necessária para o DIFF. A cobertura atual e o resultado do DIFF permanecem [nao verificado].

## Veredito final — DIVERGE

**Bloqueio 1 — item 2.** O aval atribui o 5/10 à L-093, cujo texto trata exclusivamente do teto aritmético da pontualidade. `x_aval.txt:1`, `app/docs/LEIS.md:111`.

**Redação sugerida para reconfirmação do aval:**

> C — tolerância de 5 minutos por marcação e 10 minutos no dia, conforme art. 58, §1º, pela fonte existente REGUA_LEGAL, sem constante nova, preservado o teto da L-093.

Fundamento na cópia em `app/core/regua_cct.py:39–46`, `app/docs/PROMPTS.md:3635`, `app/docs/LEIS.md:111`.

Permanece pendente a identificação dos cinco casos B/C e o cruzamento com a competência protegida. `x_r_c39.md:1,5–6` [nao verificado].

**PAREI antes do c40**, conforme a condição expressa do aval. `x_aval.txt:1`. Nenhum arquivo criado, editado ou apagado. Nenhum teste, DIFF ou recálculo executado. [nao verificado] [nao verificado]

## 12/12 05:28 · sessao ef044afccdc7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o aval contra o vivo | onde: app/ponto/motor_calculo_v2.py:1247

1. **Os dois sítios existem, mas o B descrito no aval diverge.** Em `:1247`, a guarda lê apenas `turno_aberto` [motor_calculo_v2.py:1245–1247](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:1245). A lista de saídas órfãs existe em `turnos.py:241–252`, e o teste a usa para marcar o dia em aberto [turnos.py:241–252](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/turnos.py:241), [test_saida_orfa_dia_em_aberto.py:37–53](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/tests/test_saida_orfa_dia_em_aberto.py:37). Não encontrei evidência de que a guarda de `:1247` consuma essa lista. Já `:2395` existe e descarta desvios até a constante de 10 minutos [motor_calculo_v2.py:2395–2399](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:2395).

2. **DIVERGÊNCIA:** L-093 não diz “5 min por marcação e 10 no dia”. Ela limita a soma da pontualidade pelo previsto menos trabalhado e mantém a proporção entre atraso e saída antecipada [LEIS.md:111](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/docs/LEIS.md:111).

3. **DIVERGÊNCIA:** há uma fonte de tolerância no código, mas os valores visíveis não correspondem ao aval. `regua_cct.py` define `tolerancia_marcacao_min: 5` e `tolerancia_dia_min: 10` como parte da régua legal [regua_cct.py:39–49](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/core/regua_cct.py:39). Porém, o motor usa `TOLERANCIA_CONFORMIDADE_MIN = 10` e `TOLERANCIA_CONFORMIDADE_DIA = 20`, explicitamente descritos como decisão de negócio [motor_calculo_v2.py:52–61](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:52). A régua CCT informa que seu leitor é `folha/export.py` [regua_cct.py:16–31](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/core/regua_cct.py:16); não há prova aqui de que o ponto possa consumi-la como fonte. **Se o C depender de constante nova, contraria a proibição do aval** [anexo x_aval.txt, dado fornecido].

4. **DIVERGÊNCIA no B:** a saída órfã já é identificada como estado de turno com `entrada=None` e `saida` presente [turnos.py:241–252](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/turnos.py:241), e o juiz já publica essa lista para o estado “em aberto” [test_saida_orfa_dia_em_aberto.py:5–13](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/tests/test_saida_orfa_dia_em_aberto.py:5). Mas o trecho da guarda mostrado só consulta `turno_aberto` [motor_calculo_v2.py:1245–1247](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:1245). O uso dessa lista pela guarda é [não verificado].

5. Os 2 casos B e 3 casos C do contrato V3 são [não verificado]: não localizei o contrato V3 correspondente na árvore listada. Se algum caso toca competência exportada, também é [não verificado]. A guarda de competência existente está descrita em `fechamento.py:37–45` e cobre a competência 09/2026 [fechamento.py:37–45](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/services/fechamento.py:37).

6. O script de sombra existe e documenta `--cobre` [sombra.sh:9–10](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/bin/sombra.sh:9).

**Veredito: DIVERGE — itens 1, 2, 3 e 4.** A correspondência desta cópia com o hash informado é [não verificado].

## 12/12 05:27 · sessao 46365646a021 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para esclarecer a L-093 e obter os casos V3 | onde: app/docs/LEIS.md:111

**Veredito: DIVERGE no item 2.** O aval atribui à L-093 a tolerância de 5 minutos por marcação e 10 no dia; o texto da lei na cópia trata do teto aritmético da pontualidade. A autoria dessa tolerância pela L-093 não confere. [app/docs/LEIS.md:111; dado fornecido, x_aval.txt, item 1]

1. **Os dois sítios existem e correspondem aos descritos por c39.** Em [motor_calculo_v2.py:1247](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:1247), a guarda lê `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`; quando `_aberto` ou `_nulo`, zera as duas rubricas de pontualidade. Em [motor_calculo_v2.py:2395](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:2395), o julgador só conserva cada desvio se ele for maior que `TOLERANCIA_CONFORMIDADE_MIN`, que vale 10. [app/ponto/motor_calculo_v2.py:60; app/ponto/motor_calculo_v2.py:1272; dado fornecido, x_r_c39.md, itens B e C]

2. **L-093: divergência.** O texto diz: “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. Não diz 5 minutos por marcação e 10 no dia. [app/docs/LEIS.md:111]

3. **Há fonte existente para 5/10, sem exigir uma constante nova.** `REGUA_LEGAL` contém `tolerancia_marcacao_min: 5` e `tolerancia_dia_min: 10`; porém ambos estão declarados como sem efeito no cálculo atual. O motor também tem `TOLERANCIA_MINUTOS = 5` e `TOLERANCIA_HE_MIN_DIA = 10`, com usos descritos próprios. Assim, a existência dos valores confere, mas a escolha e ligação da fonte para C ainda precisam ser verificadas no desenho e no DIFF; não é demonstrado que a régua já alimente esse cálculo. [app/core/regua_cct.py:39; app/core/regua_cct.py:64; app/core/regua_cct.py:72; app/ponto/motor_calculo_v2.py:47; app/ponto/motor_calculo_v2.py:52; ligação para C: não verificado]

4. **B dispõe de juiz existente para a saída órfã.** `datas_saida_orfa` retorna os dias de turnos com `entrada is None` e saída presente; o espelho já consome essa função. A guarda de :1247, contudo, consulta apenas os períodos de `ps`, e o método retorna cedo se não houver períodos. Portanto, há sinal existente a integrar, sem demonstrar necessidade de juiz novo; o caminho concreto de entrega desse sinal à guarda ainda não está verificado. [app/ponto/turnos.py:241; app/ponto/services/espelho.py:371; app/ponto/motor_calculo_v2.py:1194; app/ponto/motor_calculo_v2.py:1247]

5. **Os cinco casos V3 e seu alcance sobre competência exportada: [não verificado].** O anexo c39 aponta `x_classifica_c38.md` para B e C, mas esse conteúdo não foi fornecido; o `x_classifica_c39.md` fornecido lista cinco casos de classe A, não os dois B e três C. O aval proíbe tocar competência exportada, mas os dados apresentados não permitem afirmar se algum dos cinco casos a alcança. [dado fornecido, x_r_c39.md, itens B e C; dado fornecido, x_classifica_c39.md, tabela; dado fornecido, x_aval.txt]

6. **`--cobre` existe.** O script documenta `bin/sombra.sh --cobre INI FIM` para verificar cobertura do período e despacha a opção para `cobre "$2" "$3"`. A cobertura real da sombra e a realização do DIFF estão [não verificados]. [bin/sombra.sh:9; bin/sombra.sh:596]

A cópia disponível não possui metadados Git acessíveis para confirmar o HEAD; sua correspondência com `2f3ae5bd2` e o estado do main vivo estão **[não verificados]**. Nenhum arquivo foi criado, editado ou apagado.

## 12/12 05:27 · sessao f7b1d163c4a6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para corrigir a referência do 5/10 e trazer os cinco casos do V3 | onde: app/docs/LEIS.md:111

**Veredito: DIVERGE no item (1) do aval, na atribuição do 5/10 à L-093.** Os dois sítios conferem na cópia lida. A identidade Git da cópia como `2f3ae5bd2` e o estado do main `0cf69a849` ficam [nao verificado]. `app/docs/LEIS.md:111` · `app/ponto/motor_calculo_v2.py:1247,2395`

1. **Sítios B e C conferem.** Em B, `:1247` diz `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. O ramo zera atraso e saída antecipada. A saída órfã vira anomalia e o adaptador segue sem gerar período para ela. Em C, `:2395` diz `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` e `:2397` repete o teste para `_ds`. A constante vale **10 min por ponta**. `app/ponto/motor_calculo_v2.py:60,1247,1272–1275,2395–2399` · `app/ponto/adaptador_motor.py:61–72`

2. **L-093 — DIVERGÊNCIA.** O texto diz que “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. É o teto aritmético do desconto, com rateio proporcional. O código calcula `teto = max(0.0, float(prev) - trab)`. A linha da L-093 não prescreve 5 min por marcação nem 10 min no dia. `app/docs/LEIS.md:111` · `app/ponto/motor_calculo_v2.py:1332–1353`

3. **C tem fonte existente para 5/10.** `REGUA_LEGAL` já contém `'tolerancia_marcacao_min': 5` e `'tolerancia_dia_min': 10`. O motor atribui esse par ao art. 58, § 1º, da CLT. C pode ler `REGUA_LEGAL` sem criar constante e deixar a ligação ao cadastro para a `TOLERANCIA-SEM-LEITOR`. Para aplicar o limite diário, é preciso conservar os desvios até o agrupamento por dia. `:2395` recebe um par por chamada. `app/core/regua_cct.py:39–51,72–89` · `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:48–61,1194–1202,2340,2359–2365,2395–2399`

4. **B pode consumir o juiz existente.** O motor já guarda os turnos do juiz em `self._turnos_juiz_calc` antes de chamar o teto. `datas_saida_orfa` devolve o `data_turno` de cada turno com `entrada is None` e `saida is not None`. `datas_em_aberto_de` já inclui essas datas. A guarda pode usar o mesmo resultado por dia, sem novo pareamento ou juiz. O calculador também chama o teto compartilhado por um contexto que passa períodos com `turno_aberto`. O repasse da saída órfã por essa via fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2726–2729,2778–2784,3137–3139` · `app/ponto/turnos.py:241–252` · `app/ponto/services/dia_decidido.py:351–360` · `app/ponto/calculador/regras.py:274–282`

5. **Casos V3 e competência exportada.** O relato c39 traz um exemplo B de **98,22 min** e um C de **16,75 min**, remetendo a `x_classifica_c38.md`. O placar c39 fornecido traz cinco casos **A**, com **B=0 e C=0**. A cópia registra o aval `DOIS-BANG-V3` e contém os dois testes `RED7` que ele nomeia para HE e indenização. A localização dos **2 B e 3 C** pedidos e se algum deles toca competência exportada ficam [nao verificado]. O cadastro da `GUARDA_COMPETENCIA` tem apenas **09/2026** e a proteção exige exportação vigente da empresa. A competência do fato segue o corte da empresa. `x_r_c39.md:5–6` · `x_classifica_c39.md:1` · `app/docs/PROMPTS.md:3667` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:275–278,310–322` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `app/ponto/janelas.py:48–75`

6. **`bin/sombra.sh --cobre INI FIM` existe.** A opção chama `cobre`, que lê o carimbo e retorna `0` se a sombra cobre o período e `1` caso contrário. Cobertura atual e DIFF desta árvore [nao verificado]. `bin/sombra.sh:219–234,596`

A conferência ficou só na leitura da cópia e dos trechos fornecidos. Nenhum arquivo foi criado ou alterado, e nenhum teste ou DIFF foi rodado. [nao verificado] [nao verificado]

## 12/12 05:25 · sessao dea8aa9d30d0 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para corrigir a referencia do 5/10 e obter os cinco casos do V3 | onde: app/docs/LEIS.md:111

1. **Os dois sítios conferem.** Em B, a guarda testa `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. O ramo `if _aberto or _nulo` zera atraso e saída antecipada. A saída órfã fica fora desse teste porque o adaptador deixa a batida sem entrada fora da lista de períodos. `app/ponto/motor_calculo_v2.py:1247,1272–1275` · `app/ponto/turnos.py:241–249`

   Em C, `aplicar_tolerancia` testa `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` e repete a comparação para `_ds`. A constante vale **10**, então o filtro opera em cada ponta. `app/ponto/motor_calculo_v2.py:60,2340,2395–2399`

2. **DIVERGÊNCIA.** A L-093 diz que “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. Ela define o teto aritmético do desconto. A referência a **5 min por marcação e 10 min no dia** aparece no código como **Art. 58, § 1º**, em `app/ponto/calculador/periodo.py:149–153`. `app/docs/LEIS.md:111`

3. **C tem fonte existente, sem constante nova.** `REGUA_LEGAL` já declara `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. C pode ler essas duas chaves do piso legal. Os campos cadastráveis de CCT ainda estão em `SEM_EFEITO_NO_CALCULO`. `app/core/regua_cct.py:39–51,72–89`

4. **B tem dado existente, sem juiz novo.** O motor já retém os turnos julgados em `self._turnos_juiz_calc`. `datas_saida_orfa` extrai deles o `data_turno` quando existe saída sem entrada, e `datas_em_aberto_de` já incorpora essa lista. A guarda pode consumir esse resultado. O calculador também reutiliza a guarda, por um contexto que hoje recebe previsto e ausências. `app/ponto/motor_calculo_v2.py:2726–2729,2783–2784` · `app/ponto/turnos.py:241–252` · `app/ponto/services/dia_decidido.py:351–360` · `app/ponto/calculador/regras.py:114–123,274–282`

5. **Os dois B e os três C do V3 [nao verificado].** O relato c39 dá um exemplo por classe e remete a `x_classifica_c38.md`. O placar c39 lista cinco casos A. `x_r_c39.md:5–6` · `x_classifica_c39.md:1,7–11`  
   **Se algum dos cinco toca competência exportada [nao verificado].** Na cópia, `GUARDA_COMPETENCIA` lista apenas **09/2026** e atua nas empresas que exportaram a competência. `app/ponto/services/fechamento.py:29–53,747–749`

6. **`bin/sombra.sh --cobre INI FIM` existe.** O comando verifica se o carimbo da sombra cobre o período. Cobertura efetiva e DIFF desta árvore antes do opus final [nao verificado]. `bin/sombra.sh:9,219–234,596`

**Veredito final: DIVERGE no item 2.** O aval atribui o 5/10 à L-093, que define o teto do desconto. O item 5 segue [nao verificado]. A conferência foi estática na cópia local. A identidade Git dos SHAs `2f3ae5bd2` e `0cf69a849` ficou [nao verificado]. `app/docs/LEIS.md:111` · `app/ponto/calculador/periodo.py:149–153`

## 12/12 05:23 · sessao 9deb0bc6493e · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: confirmar cortes e exportações dos vínculos e ampliar o ! para a apuração diária e o transporte do sinal B | onde: app/ponto/motor_calculo_v2.py:1247,2395

**VEREDITO: DIVERGE no item (2) do 2120 quanto ao alcance da execução.** Os cinco casos estão identificados, a GUARDA está fora do alcance deles e os dois juízes existem. A autorização restrita aos dois pontos do motor é insuficiente para a correção completa. `x_aval.txt:2,5`, `app/ponto/motor_calculo_v2.py:1247,1332–1350,2395–2399`, `app/ponto/calculador/regras.py:112–123,274–282`.

## 1. Os cinco V3 e suas competências

**CONFERE a identidade dos cinco casos contratuais.** O 2120 identifica os casos medidos pela c39 como os cinco V3. A c39 remete às classes B e C da classificação c38, com os mesmos exemplos de 98,22 e 16,75 min. `x_aval.txt:2`, `x_x_confere_c40_x_r_c39.md:1,5–6`, `x_x_classifica_c38.md:18–19`.

A função real `competencia_do_fato` delega a `competencias_do_intervalo`, que utiliza o mês e o ano do fim de `janela_atual`. O corte vem de `Empresa.dia_inicio_competencia`, limitado a 2–28, com padrão 21. `app/ponto/services/fechamento.py:1917–1927`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:36–45,48–75`, `app/colaboradores/models.py:46`.

Conferi em memória os 27 cortes possíveis pelas funções da cópia, considerando 2026 como hipótese para as datas dos anexos. O ano individual dos registros está [nao verificado].

| Caso | Pontualidade depois → esperada (min) | Competência com corte 21 | Competência por corte efetivo | GUARDA | Exportada |
|---|---:|---|---|---|---|
| B col218 × 21/11 | 321,78 → 0 | 12/2026 | 2–21 → 12, 22–28 → 11 | Não | [nao verificado] |
| B col218 × 30/11 | 328,99 → 0 | 12/2026 | 2–28 → 12 | Não | [nao verificado] |
| C col1031 × 27/11 | 11,62 → 16,75 | 12/2026 | 2–27 → 12, 28 → 11 | Não | [nao verificado] |
| C col416 × 22/11 | 28,92 → 36,43 | 12/2026 | 2–22 → 12, 23–28 → 11 | Não | [nao verificado] |
| C col788 × 24/11 | 16,82 → 20,81 | 12/2026 | 2–24 → 12, 25–28 → 11 | Não | [nao verificado] |

Fontes da tabela — `x_x_classifica_c38.md:18–19`, `app/ponto/janelas.py:36–45,62–75`, `app/ponto/services/fechamento.py:39–53,1925–1927`.

- **GUARDA — conferida para os cinco.** A única linha ativa é `(9, 2026)`. Nenhum corte possível coloca esses dias em setembro. A proteção efetiva exige também exportação vigente. `app/ponto/services/fechamento.py:39–53,1866–1878`.
- **Competência efetiva — parcialmente conferida.** Existe registro histórico de corte 21 nas sete empresas da sombra para a competência 10. A manutenção desse corte nos vínculos da c39 está [nao verificado]. Apenas 30/11 determina dezembro independentemente do corte. `app/docs/RELATO-ARQUIVO.md:52356`, `app/ponto/janelas.py:36–45,62–63`.
- **Exportação — [nao verificado] nos cinco.** O juiz `competencia_entregue` exige a exportação vigente, sem invalidação, da respectiva empresa e competência. Os anexos não fornecem essas triplas nem os registros de exportação. `app/folha/export.py:661–675,685–699`, `x_x_classifica_c38.md:18–19`.

## 2. B — saída órfã e encanamento mínimo

**CONFERE a fonte. DIVERGE a suficiência de `:1247` isolada.**

O pareador já forma o turno com saída e sem entrada. `datas_saida_orfa` apenas seleciona os `data_turno` desses turnos. Inclusive a saída órfã noturna recebe o dia decidido pelo juiz. `app/ponto/turnos.py:241–252,292–305,1527–1528`.

O motor já obtém os turnos e os conserva em `self._turnos_juiz_calc`. A lista de datas é publicada pelo espelho, enquanto a guarda do motor consulta somente `turno_aberto`. `app/ponto/motor_calculo_v2.py:2726–2729,2783–2784,1247`, `app/ponto/services/espelho.py:356–371`.

### Encanamento mínimo proposto

1. **Motor:** obter uma única vez as datas mediante `datas_saida_orfa(self._turnos_juiz_calc)` e conservar o sinal do dia nos períodos correspondentes. Ampliar `_aberto` em `:1247` para consultar esse sinal. Reutilizar integralmente o ramo que zera atraso e antecipação e preserva o trabalho comprovado. `app/ponto/motor_calculo_v2.py:202–208,241,1194–1202,1247,1272–1285,2783`.
2. **Alimentação:** transportar o sinal junto às pontas já agrupadas pelo dia da jornada. O período fechado continua fechado, preservando os 98,22 e 91,01 min dos dois B. `app/ponto/calculador/alimentacao.py:248–269,311–326,608–612`, `x_x_classifica_c38.md:18`.
3. **V3:** conservar o sinal ao reconstruir as tuplas e entregá-lo a `pontualidade_do_dia`. `app/ponto/calculador/periodo.py:458–470,605–606,812–817`.
4. **Regra compartilhada:** fazer `_PeriodoPontualidade` transportar o sinal até a mesma guarda do motor. Assim `_ContextoPontualidade` continua dispensando os turnos completos e qualquer novo pareamento. `app/ponto/calculador/regras.py:112–123,160–174,222,274–282`, `app/ponto/tests/test_fronteira_pontualidade_completa.py:68–78,92–98`.

**Sim, toca arquivos fora do motor.** Essa proposta alcança `calculador/alimentacao.py`, `calculador/periodo.py` e `calculador/regras.py`. Os períodos já atravessam a composição de fatias do fechamento. `app/ponto/services/fechamento.py:118–124,419–439`.

Uma alternativa com campo novo em `ResultadoMes` exigiria também declarar sua composição em `fechamento.py`. O transporte pelo período evita essa alteração e mantém `GUARDA_COMPETENCIA` intocada. `app/ponto/motor_calculo_v2.py:285–310`, `app/ponto/services/fechamento.py:118–124,423–439`.

## 3. C — régua 5/10

**CONFERE a fonte, sem constante nova.** `REGUA_LEGAL` já fornece `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. `app/core/regua_cct.py:39–46`.

**DIVERGE a suficiência de `:2395` isolada.** Hoje as duas pontas passam individualmente pelo filtro fixo de 10 min. O teto diário recebe os números já filtrados. `app/ponto/motor_calculo_v2.py:60–61,2359–2365,2395–2399,1332–1350`.

O caso decisivo é **col788 × 24/11**. Trocar somente 10 por 5 ainda descartaria a saída de 3,9967 min. Com os desvios brutos de 16,8166 e 3,9967, a soma diária ultrapassa 10 e alcança os 20,81 min classificados. `x_x_classifica_c38.md:19`.

A correção precisa conservar os desvios brutos, aplicar a régua por marcação e pelo conjunto do dia antes do teto L-093 e preservar a idempotência das chamadas. Há arredondamento antecipado no caminho compartilhado e reaplicação do teto nos motores Partido e Comercial. `app/ponto/motor_calculo_v2.py:1194–1202,1286–1298,1332–1358,1364–1368,2597–2606,3139,3503–3506,3615,3956`.

## 4. Contradições adicionais do vivo

- **Testes antigos ainda exigem a regra anterior.** F9 e V3-F9 esperam zero para sete minutos de atraso. O teste F0 exige que o motor continue lendo `TOLERANCIA_CONFORMIDADE_MIN`. Esses contratos de teste precisam acompanhar a mudança aprovada. `app/ponto/tests/test_o280_bateria_da_lei.py:3444–3447,4102–4103`, `app/ponto/tests/test_f0_conformidade.py:147–161`.
- **O aval anterior da tolerância já substituiu a decisão F0.** A fatia posterior prevê leitura pelo cadastro sindical e piso legal 5/10. O item (2) atual especifica expressamente `REGUA_LEGAL` para a c40. `app/docs/PROMPTS.md:3635`, `x_aval.txt:2,5`.

**Conclusão — DIVERGE para liberar a execução no alcance literal do item (2).** Os dois bloqueios são a confirmação das competências efetivas e exportações ausentes do raspado e a insuficiência do `!` limitado a `:1247` e `:2395` para transportar B e julgar C diariamente. A identidade dos cinco casos e a ausência de interseção com a GUARDA estão conferidas. `x_aval.txt:2,5`, `app/ponto/services/fechamento.py:39–53`, `app/ponto/motor_calculo_v2.py:1247,1332–1350,2395–2399`.

Nenhum arquivo criado, editado ou apagado. Execução da correção e bateria de testes [nao verificado]. [nao verificado]

## 12/12 05:20 · sessao a7f2ef93d38e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: obter vínculo/empresa e verificar as cinco competências | onde: app/ponto/services/fechamento.py:1925

**DIVERGE no item (2), subitem 1:** a cópia contém as datas e os códigos `colNN`, mas não os vínculos ou a empresa necessários para calcular as competências dos cinco fatos. A função real `competencia_do_fato` delega a `competencias_do_intervalo` usando a empresa do colaborador; por isso, as competências de cada caso e se coincidem com a guarda ou com competência exportada ficam **[nao verificado]**. A guarda tem entrada para 09/2026 e só protege empresas que exportaram aquela competência; não há dado para saber se algum dos cinco casos cai nela. `app/ponto/services/fechamento.py:39–49, 1872–1878, 1896–1929`

Casos fornecidos: B `col218 × 21/11` e `30/11`; C `col1031 × 27/11`, `col416 × 22/11` e `col788 × 24/11`. Para cada um, competência pela função real: **[nao verificado]**; linha na guarda ou exportada: **[nao verificado]**. `x_x_classifica_c38.md` (anexo fornecido, sem caminho/linha verificável na cópia)

**B — encanamento mínimo:** `calcular_mes` já guarda os turnos calculados em `self._turnos_juiz_calc`. `datas_saida_orfa` recebe esses turnos e retorna os dias julgados como saída órfã. Para a guarda em `:1247` usar o resultado sem novo pareamento, é preciso passar os dias da instância do motor ao `_ContextoPontualidade` e incorporar esse sinal ao teste de dia aberto; hoje o contexto recebe `previsto_min`, ausências e parciais, mas não turnos nem datas de saída órfã. Isso toca `app/ponto/calculador/regras.py`, fora do motor, além do caminho no motor que alimenta o contexto. `app/ponto/motor_calculo_v2.py:1247, 2783`; `app/ponto/turnos.py:241–252`; `app/ponto/calculador/regras.py:90–123, 274–282`

**C — tolerância:** os valores já existem em `REGUA_LEGAL`: `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. Há, portanto, fonte no código para ler 5/10 sem criar constante nova. O filtro atual em `:2395` usa tolerância fixa de 10 minutos por ponta; o dado não mostra uma implementação revisada nem que ela leia `REGUA_LEGAL`. `app/core/regua_cct.py:45–46`; `app/ponto/motor_calculo_v2.py:2395–2399`

**Algo no aval contradito pelo vivo?** O caminho B descrito no item (2) não está completo: `_ContextoPontualidade` não recebe os turnos do juiz nem suas datas de saída órfã, então apenas alterar a guarda do motor não basta para esse caminho. `app/ponto/calculador/regras.py:90–123, 274–282`; `x_aval.txt` (anexo fornecido, sem caminho/linha verificável na cópia)

## 12/12 05:19 · sessao 1efe18b51fc2 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter corte das empresas e estado de exportacao dos cinco casos | onde: app/ponto/services/fechamento.py:1925

**DIVERGE para liberar a execução do item (2):** os cinco pares foram identificados no dado fornecido, mas a competência efetiva e a exportação de cada empresa continuam [nao verificado]. O código resolve a competência pelo ciclo da empresa, e a guarda só protege empresas com exportação vigente em competência listada; não há dados suficientes para completar essa conferência. [app/ponto/services/fechamento.py:1925](app/ponto/services/fechamento.py#L1925), [app/ponto/services/fechamento.py:1866](app/ponto/services/fechamento.py#L1866).

1. **Cinco casos e competência.** O anexo fornecido identifica exatamente dois pares B e três C como os medidos pela c39; o vínculo independente desses pares com os logs da c39 é [nao verificado]. A referência ao anexo é `x_x_classifica_c38.md`, classe B e classe C [nao verificado: o anexo foi fornecido no texto, sem numeração de linhas].

| Caso fornecido | Competência possível em 2026, conforme o corte | Linha na guarda | Exportação efetiva |
|---|---|---|---|
| B: col218 × 21/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| B: col218 × 30/11 | 12/2026 | Não [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| C: col1031 × 27/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| C: col416 × 22/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| C: col788 × 24/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |

`competencia_do_fato` delega à janela da empresa e usa o mês e ano do fim dessa janela; o corte é limitado a 2–28, com 21 como padrão. Assim, nenhum desses dias pode cair em 09/2026, que é a única linha da guarda na cópia. Usar 21 como corte efetivo de qualquer um deles sem o cadastro seria [nao verificado]. [app/ponto/services/fechamento.py:1896](app/ponto/services/fechamento.py#L1896), [app/ponto/services/dia_pago.py:748](app/ponto/services/dia_pago.py#L748), [app/ponto/janelas.py:48](app/ponto/janelas.py#L48), [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39).

2. **B — encanamento.** No motor, os turnos já calculados são guardados em `self._turnos_juiz_calc`; `datas_saida_orfa` extrai deles as datas do juiz. A guarda de `:1247` pode combinar a condição existente com a presença de `dia` nessa lista, preservando o tratamento que zera apenas a pontualidade. [app/ponto/motor_calculo_v2.py:2726](app/ponto/motor_calculo_v2.py#L2726), [app/ponto/motor_calculo_v2.py:2783](app/ponto/motor_calculo_v2.py#L2783), [app/ponto/turnos.py:241](app/ponto/turnos.py#L241), [app/ponto/motor_calculo_v2.py:1247](app/ponto/motor_calculo_v2.py#L1247).

No caminho V3 isso **exige arquivo fora do motor**: levar os turnos já disponíveis, ou as datas extraídas deles, pelo chamador de `pontualidade_do_dia` até `_ContextoPontualidade`, para que o método emprestado encontre o mesmo sinal. Hoje esse contexto não o recebe, e o chamador V3 passa apenas os pares e demais parâmetros mostrados. A origem exata desses turnos no chamador V3 e a lista completa de arquivos necessários ao encanamento ainda são [nao verificado]. [app/ponto/calculador/periodo.py:458](app/ponto/calculador/periodo.py#L458), [app/ponto/calculador/regras.py:117](app/ponto/calculador/regras.py#L117), [app/ponto/calculador/regras.py:177](app/ponto/calculador/regras.py#L177), [app/ponto/calculador/regras.py:274](app/ponto/calculador/regras.py#L274).

3. **C — régua 5/10.** `REGUA_LEGAL` já fornece 5 por marcação e 10 no dia; nenhuma constante nova é necessária. O código atual filtra cada ponta com a constante 10 antes de o teto receber a soma. Para aplicar também o limite diário, é necessário preservar os desvios até a avaliação do dia; alterar somente o número em `:2395` não realiza a regra diária. [app/core/regua_cct.py:39](app/core/regua_cct.py#L39), [app/ponto/motor_calculo_v2.py:60](app/ponto/motor_calculo_v2.py#L60), [app/ponto/motor_calculo_v2.py:2359](app/ponto/motor_calculo_v2.py#L2359), [app/ponto/motor_calculo_v2.py:2395](app/ponto/motor_calculo_v2.py#L2395), [app/ponto/motor_calculo_v2.py:1332](app/ponto/motor_calculo_v2.py#L1332).

4. **Contradição com o aval.** A necessidade de alimentar o contexto V3 não contradiz a instrução de ler o juiz já calculado, mas impede uma cura restrita à expressão de `:1247`. A identificação dos pares é compatível com o anexo fornecido; a condição sobre competências e exportações permanece pendente, não demonstrada como contraditória. [app/ponto/calculador/regras.py:117](app/ponto/calculador/regras.py#L117), [app/ponto/services/fechamento.py:1866](app/ponto/services/fechamento.py#L1866).

Nenhum arquivo foi criado ou alterado; o `r.md` solicitado foi apresentado nesta resposta.

## 12/12 05:18 · sessao 4b87d3f1ee21 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: confirmar os cortes e as exportações dos cinco pares e resolver o conflito com o contrato F0 | onde: app/ponto/services/fechamento.py:1922, app/ponto/tests/test_f0_conformidade.py:147

**DIVERGE no item (2) para liberar a execução.** Os anexos identificam os cinco V3 do aval, dois B e três C. A cópia permite excluir os cinco da `GUARDA_COMPETENCIA`. A exportação dos cinco e o corte efetivo de quatro deles ficam [nao verificado]. O 5/10 também conflita com dois testes que ainda exigem o comportamento F0. `x_aval.txt:2`, `x_x_classifica_c38.md:18–19`, `x_x_confere_c40_x_r_c39.md:5–6`, `app/ponto/services/fechamento.py:39–53,1874–1878`, `app/ponto/janelas.py:36–75`, `app/ponto/tests/test_f0_conformidade.py:147–161`, `app/ponto/tests/test_o280_bateria_da_lei.py:4098–4105`.

### Cinco casos e competência

`competencia_do_fato` passa `colaborador.empresa` a `competencias_do_intervalo`, que usa o mês e o ano do **fim** da janela da empresa. Avaliei a função da cópia com todos os cortes efetivos de 2 a 28, tomando as datas dos anexos como dias da jornada em novembro de 2026. O ano foi assumido, pois as linhas dos cinco casos trazem dia e mês [nao verificado]. `app/ponto/services/fechamento.py:1917–1927`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:22–45,48–75`, `x_x_classifica_c38.md:18–19`.

| V3 | Competência pela função real | Linha na guarda | Exportada |
|---|---|---|---|
| B · `col218 × 21/11` | **12/2026** com corte até 21; **11/2026** com corte de 22 a 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:18`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| B · `col218 × 30/11` | **12/2026** para qualquer corte efetivo. `x_x_classifica_c38.md:18`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| C · `col1031 × 27/11` | **12/2026** com corte até 27; **11/2026** com corte 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:19`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| C · `col416 × 22/11` | **12/2026** com corte até 22; **11/2026** com corte de 23 a 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:19`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| C · `col788 × 24/11` | **12/2026** com corte até 24; **11/2026** com corte de 25 a 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:19`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |

Com o corte padrão 21, os cinco caem em **12/2026**. Em todas as combinações da tabela, a guarda devolve lista vazia. Já `competencia_entregue` consulta o TXT vigente por empresa, mês e ano. Os anexos fornecidos não trazem esse resultado para os cinco pares. `app/ponto/janelas.py:36–45,48–75`, `app/ponto/services/fechamento.py:39–53,1837–1845,1866–1878`, `app/folha/export.py:685–699`, `x_x_classifica_c38.md:18–19`.

### B · Encanamento mínimo

1. **`app/ponto/motor_calculo_v2.py`**. Logo após `:2783`, chamar uma vez o leitor existente `datas_saida_orfa(self._turnos_juiz_calc)` e carregar o conjunto também em `ResultadoMes`, disponível antes do teto de `:3139`. O leitor extrai `data_turno` dos turnos que o pareador já marcou como saída sem entrada. Em `:1247`, somar à condição existente a pertinência de `dia` ao conjunto. O ramo de `:1272–1285` já zera atraso e antecipação, preservando os minutos trabalhados. `app/ponto/motor_calculo_v2.py:285–310,1247,1272–1285,2726–2729,2783,3137–3142`, `app/ponto/turnos.py:241–252,1527–1528`.
2. **Fora do motor, tocar `app/ponto/calculador/alimentacao.py` e `app/ponto/calculador/regras.py`**. `rubricas_por_dia` já recebe o `ResultadoMes`. Passar o conjunto a `do_dia`, depois a `pontualidade_do_dia` e a `_ContextoPontualidade`, expondo ali o mesmo atributo que a guarda emprestada lê. Hoje o contexto recebe previsto e ausências, e o período sintético só sinaliza abertura quando `saida is None`. A lavratura do oráculo já entrega o resultado à alimentação. `app/ponto/calculador/alimentacao.py:423,612–641`, `app/ponto/calculador/regras.py:112–123,177,204–205,274–282,682–692,959–962`, `app/ponto/services/fechamento.py:1476–1487`.
3. **`app/ponto/calculador/periodo.py`** também precisa repassar o mesmo conjunto para cobrir a entrada V3 por `reler`. O resultado já está disponível nesse caminho. O repasse vai de `reler` a `pontualidade_no_dia` e daí ao mesmo `pontualidade_do_dia`. `app/ponto/calculador/periodo.py:428–470,537,594–606,812–817`.

### C · Régua legal e contratos vigentes

**CONFERE a fonte 5/10.** `REGUA_LEGAL` já oferece `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. Hoje `:2395–2399` filtra cada ponta em 10 min e a soma de `:1335` recebe valores já filtrados. A mudança precisa preservar as variações brutas calculadas em `:2359–2365` até a decisão diária, antes do abatimento parcial e do teto L-093. O caso `col788` mostra por quê: **16,8166 + 3,9967 = 20,81 min**. `app/core/regua_cct.py:39–46`, `app/docs/CORTES.md:529`, `app/ponto/motor_calculo_v2.py:1286–1358,2359–2365,2395–2399`, `x_x_classifica_c38.md:19`.

**DIVERGE do contrato F0 vigente na cópia.** O teste F0 exige que o motor ainda consuma `TOLERANCIA_CONFORMIDADE_MIN`, e o F9 da V3 exige zero para 7 min de atraso. A troca direta para 5/10 exige revisar esses testes. Há impacto fora do motor também nos leitores que tratam o 10 como a tolerância da folha, entre eles o rótulo de consequência e o envelope do lote seguro. Assim, `:1247` e `:2395` identificam os pontos do defeito, mas o repasse do dado de B e a decisão diária de C exigem os demais pontos citados. `app/ponto/tests/test_f0_conformidade.py:147–161`, `app/ponto/tests/test_o280_bateria_da_lei.py:4098–4105`, `app/chamados/rotulos.py:125–139`, `app/chamados/services/validacao.py:1250–1253`, `app/ponto/motor_calculo_v2.py:1247,1286–1358,2395–2399`.

O hash foi tomado do enunciado. A identificação da cópia por `git rev-parse HEAD` ficou [nao verificado].

## 12/12 05:16 · sessao c35ac4de56dc · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar corte efetivo e exportacao vigente por empresa | onde: app/ponto/services/fechamento.py:1925

**DIVERGE para liberar o item (2).** Os anexos identificam os cinco V3 do contrato e o código exclui os cinco da `GUARDA_COMPETENCIA`. A competência exata de quatro pares e a exportação vigente dos cinco seguem [nao verificado]. `x_aval.txt:2`, `x_x_classifica_c38.md:18–19`, `app/ponto/janelas.py:36–63`, `app/ponto/services/fechamento.py:39–53,1840–1845,1917–1927`.

### 1. Casos e competências

**CONFERE a identidade pelo dado fornecido.** São os dois B e os três C da classificação. O relato c39 remete às duas classes e confirma os exemplos de **98,22 min** em B e **16,75 min** em C. A conferência independente com os logs originais da c39 fica [nao verificado]. `x_aval.txt:2`, `x_x_classifica_c38.md:18–19`, `x_x_confere_c40_x_r_c39.md:1,5–6`.

`competencia_do_fato` usa a empresa do vínculo e devolve mês e ano do fim da `janela_atual`. O corte efetivo fica entre 2 e 28, com padrão 21. A tabela usa as datas dos pares do anexo como dias da jornada. Com corte 21, todos caem em **12/2026**, na janela de 21/11 a 20/12. `app/ponto/services/fechamento.py:1917–1927`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:22–75`, `x_x_classifica_c38.md:18–19`.

| Caso V3 | Competência pelo corte efetivo | Linha na guarda | Exportação vigente |
|---|---|---|---|
| B · col218 × 21/11 | 11/2026 se corte 22–28. 12/2026 se corte 2–21. Efetiva [nao verificado]. | Fora | [nao verificado] |
| B · col218 × 30/11 | **12/2026** para todo corte válido. | Fora | [nao verificado] |
| C · col1031 × 27/11 | 11/2026 se corte 28. 12/2026 se corte 2–27. Efetiva [nao verificado]. | Fora | [nao verificado] |
| C · col416 × 22/11 | 11/2026 se corte 23–28. 12/2026 se corte 2–22. Efetiva [nao verificado]. | Fora | [nao verificado] |
| C · col788 × 24/11 | 11/2026 se corte 25–28. 12/2026 se corte 2–24. Efetiva [nao verificado]. | Fora | [nao verificado] |

A única linha da guarda é **09/2026**. A proteção exige também exportação vigente da empresa na competência; essa consulta passa por `competencia_entregue`. `app/ponto/services/fechamento.py:39–53,1840–1845,1866–1878`, `app/folha/export.py:661–672,685–696`.

### 2. B — CONFERE o desenho, com encanamento fora do motor

Em `calcular_mes`, logo após preencher `self._turnos_juiz_calc`, publicar em `ResultadoMes` o conjunto retornado por `datas_saida_orfa(self._turnos_juiz_calc)`. O leitor existente só coleta `data_turno` dos turnos que o juiz já marcou como saída sem entrada. Em **`:1247`**, acrescentar à condição `_aberto` a pertinência do dia a esse conjunto. O ramo existente em **`:1272–1285`** zera atraso e antecipada e preserva os minutos trabalhados. `app/ponto/motor_calculo_v2.py:286–310,1247,1272–1285,2726–2729,2783`, `app/ponto/turnos.py:241–252,1527–1528`.

O encanamento mínimo pode usar o próprio argumento `resultado` do teto. Em `calculador/periodo.py`, `reler` passa o sinal pela chamada de `pontualidade_no_dia`. Em `calculador/regras.py`, `pontualidade_do_dia` coloca o sinal no `_Resultado` que entrega ao teto emprestado. Isso resolve a lacuna de `_ContextoPontualidade` mantendo a mesma decisão em `:1247`. O outro leitor do teto, `regras.do_dia`, recebe o mesmo sinal de `calculador/alimentacao.py`, onde `rubricas_por_dia` já tem o `ResultadoMes`. Os arquivos de produção desse desenho são `motor_calculo_v2.py`, `calculador/periodo.py`, `calculador/regras.py` e `calculador/alimentacao.py`. `app/ponto/calculador/periodo.py:428–470,812–817`, `app/ponto/calculador/regras.py:112–123,177–205,274–294,957–962`, `app/ponto/calculador/alimentacao.py:423,612–641`.

### 3. C — CONFERE a fonte 5/10

`REGUA_LEGAL` já declara `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. Em **`:2395–2399`**, o motor hoje descarta pontas de até 10 min, antes de reunir o dia. A mudança precisa conservar os desvios brutos de **`:2359–2365`** até avaliar os dois limites no agrupamento diário, antes do abatimento de parciais e do teto L-093. O `col788` demonstra a necessidade: a saída de **3,9967 min** entra na conta quando a variação diária passa de 10 min. `app/core/regua_cct.py:39–46`, `app/ponto/motor_calculo_v2.py:1194–1202,1286–1358,2359–2365,2395–2399`, `x_x_classifica_c38.md:19`.

### 4. Divergência no vivo

O F9 da bateria V3 ainda exige **zero para 7 min de atraso**, pela régua de 10 min hoje usada pelo motor. Essa expectativa diverge do 5/10 prescrito pelo aval e precisa acompanhar C. Em B, uma edição literal só em **`:1247`** deixa a V3 sem o sinal. Os dois pontos são compatíveis com o desenho do aval quando o construtor inclui o encanamento e a expectativa do teste. `x_aval.txt:2,5`, `app/ponto/tests/test_o280_bateria_da_lei.py:4086–4108`, `app/ponto/motor_calculo_v2.py:1247,2395–2399`, `app/ponto/calculador/regras.py:274–294`.

SHA da cópia e resultados de RED, verde e mutantes [nao verificado]. [nao verificado]

## 12/12 05:13 · sessao 4544bd143bb4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: recuperar a classificacao c38 dos cinco casos V3 e comparar com a main 0cf69a849 | onde: x_confere_c40_x_r_c39.md:5–6

## 1. B — CONFERE

A guarda atual é `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. Quando `_aberto or _nulo`, zera atraso e saída antecipada. `app/ponto/motor_calculo_v2.py:1247,1272–1275`.

O juiz existente é `parear_turnos`, chamado por `turnos_de_batidas`. Ele representa a saída órfã com `entrada=None`. A função `datas_saida_orfa` extrai o `data_turno` desses turnos. `app/ponto/turnos.py:241–252,1203,1527–1528,1552–1570`.

O motor já calcula e conserva esses turnos em `self._turnos_juiz_calc` antes de aplicar o teto. **Pode consumir `datas_saida_orfa` sem novo pareamento ou juiz.** A lista de datas ainda precisa ser obtida pelo leitor existente. `app/ponto/motor_calculo_v2.py:976–991,2726–2729,2783–2784,3137–3139`.

Ressalva de implementação: `_ContextoPontualidade` também utiliza essa guarda e não inicializa `_turnos_juiz_calc`. `app/ponto/calculador/regras.py:112–123,274–282`.

## 2. C — CONFERE

| Chave de `REGUA_LEGAL` | Valor | Fonte |
|---|---:|---|
| `tolerancia_marcacao_min` | 5 min | `app/core/regua_cct.py:45` |
| `tolerancia_dia_min` | 10 min | `app/core/regua_cct.py:46` |

A referência interna é **CLT art. 58, § 1º**, expressamente registrada em `app/docs/CORTES.md:529` e `app/ponto/motor_calculo_v2.py:53`.

A leitura direta de `REGUA_LEGAL` dispensa constante nova. Atualmente, o motor descarta individualmente desvios de até 10 minutos nas duas pontas. `app/core/regua_cct.py:39–52`, `app/ponto/motor_calculo_v2.py:60–61,2395–2399`.

**Ressalva de escopo.** Alterar exclusivamente a linha 2395 não implementa o julgamento diário completo. A saída também é filtrada na 2397, e o teto recebe valores previamente filtrados. `app/ponto/motor_calculo_v2.py:1332–1350,2359–2365,2395–2399,2595–2606,3503–3506`.

A divergência anterior sobre L-093 está superada pelo aval novo. L-093 rege o teto aritmético do desconto. `x_aval.txt:1`, `app/docs/LEIS.md:111`.

## 3. Cinco casos V3 — BLOQUEIA

O relatório c39 informa dois B e três C, exemplifica 98,22 e 16,75 minutos e remete a `x_classifica_c38.md`. A identificação individual dos cinco casos e suas competências permanece [nao verificado]. `x_confere_c40_x_r_c39.md:1,5–6`.

Localizei os seguintes testes relacionados, **sem comprovação de que sejam os cinco do contrato** [nao verificado]. [nao verificado]

| Classe relacionada | Caso | Competência da fixture | Arquivo:linha |
|---|---|---|---|
| B | `test_RED_o_dia_da_saida_orfa_esta_em_datas_em_aberto` | 10/2026 | `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:29–30,91–99` |
| B | `test_RED_a_palavra_do_dia_e_em_aberto_e_o_parcial_continua` | 10/2026 | `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:29–30,101–104` |
| C | `test_v3_F9_a_tolerancia_e_o_teto_pelo_juiz_IMPORTADO` | 09/2026 | `app/ponto/tests/test_o280_bateria_da_lei.py:4086–4108` |
| C | `test_i26_A2_as_duas_pontas_DENTRO_da_tolerancia` | 09/2026 | `app/ponto/tests/test_o280_bateria_da_lei.py:5670–5676` |
| C | `test_i26_B3_a_fronteira_da_tolerancia_nos_DOIS_lados` | 09/2026 | `app/ponto/tests/test_o280_bateria_da_lei.py:5753–5766` |

Os três testes C relacionados preservam expectativas da tolerância antiga. A bateria utiliza corte 21 e datas entre 01 e 20/09/2026. `app/ponto/tests/test_o280_bateria_da_lei.py:1139–1140,1280–1286,4102–4103,5673–5676,5761–5766`.

A `GUARDA_COMPETENCIA` contém somente `(9, 2026)`, com proteção condicionada à exportação vigente da empresa. `app/ponto/services/fechamento.py:39–53,747–749,1866–1878`.

Incidência dos cinco casos reais sobre a guardada ou outra competência exportada [nao verificado].

## 4. Comparação com a main — BLOQUEIA

| Linha | Texto na cópia | Igual à main `0cf69a849` |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:1247` | `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)` | [nao verificado] |
| `app/ponto/motor_calculo_v2.py:2395` | `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` | [nao verificado] |

A cópia não apresenta histórico Git utilizável para comparar os commits [nao verificado]. [nao verificado]

## Veredito final — DIVERGE, item (2)

**B e C conferem quanto às fontes existentes e aos Proibidos.** O aval corrigiu a atribuição do 5/10. `x_aval.txt:1`, `app/ponto/turnos.py:241–252`, `app/core/regua_cct.py:39–52`, `app/docs/CORTES.md:529`.

A liberação integral permanece bloqueada pelos cinco casos sem identificação comprovada e pela comparação pendente com a main. `x_confere_c40_x_r_c39.md:5–6`, [nao verificado].

**Volta ao chat sem executar**, conforme `x_aval.txt:1`. Nenhum arquivo criado, editado ou apagado.

## 12/12 05:11 · sessao 20623608bb83 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: retomar a conferência do item 2 e localizar os cinco casos V3 | onde: app/ponto/motor_calculo_v2.py:1247

**Veredito: DIVERGE — itens 1 e 2.**

1. **B:** a guarda lê `turno_aberto` dos períodos em `motor_calculo_v2.py:1247`; essa linha não lê `datas_saida_orfa`. A função que obtém essas datas dos turnos julgados existe em `turnos.py:241–252`. Portanto, o vivo não confirma que a guarda possa ler ali o resultado do juiz sem derivá-lo de novo. `app/ponto/motor_calculo_v2.py:1247`; `app/ponto/turnos.py:241–252`.

2. **C:** `REGUA_LEGAL` contém tolerâncias de 5 minutos por marcação e 10 por dia em `regua_cct.py:39–46`, mas o filtro vivo compara com `TOLERANCIA_CONFORMIDADE_MIN` em `motor_calculo_v2.py:2395–2398`. A linha não lê essas chaves. A citação de CLT art. 58, § 1º para essas tolerâncias é [nao verificado] no código consultado; o anexo anterior aponta outra referência legal para L-093, mas isso não confirma a fonte das tolerâncias. `app/core/regua_cct.py:39–46`; `app/ponto/motor_calculo_v2.py:2395–2398`; `app/docs/LEIS.md:111`.

3. Os cinco casos V3, seus nomes e competências são [nao verificado]. A informação do anexo anterior de que há exemplos B e C não localiza os cinco casos; os caminhos pesquisados não forneceram essa lista. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:9`; `app/docs/PROMPTS.md:2900–2901`.

4. A identidade desta cópia como commit `2f3ae5bd2` e a comparação textual com `main` são [nao verificado]: o diretório consultado não tem metadados Git. O vivo contradiz o aval nos itens 1 e 2: a guarda mostrada não lê `datas_saida_orfa`, e o filtro mostrado usa a constante de conformidade, não `REGUA_LEGAL`. `app/ponto/motor_calculo_v2.py:1247,2395–2398`.

Arquivos e linhas que o construtor tocará, caso prossiga: [nao verificado].

## 12/12 05:10 · sessao eadba945a866 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: obter os cinco casos V3 e a base main para concluir a conferencia | onde: app/ponto/motor_calculo_v2.py:1247

**Veredito: [nao verificado].** B e C são compatíveis com o aval nos pontos conferidos, e a divergência por L-093 apontada no parecer anterior não procede. Porém, não foi possível localizar os cinco casos V3 nem comparar os trechos com a main; portanto, não há base para declarar **CONFERE** ou afirmar uma divergência do aval nesses pontos. [app/ponto/motor_calculo_v2.py:1247, app/ponto/motor_calculo_v2.py:2395; anexo `x_aval.txt`, dado fornecido; não localização e comparação: nao verificado]

1. **B — juiz existente.** A guarda lê `turno_aberto` dos períodos e zera a pontualidade se o dia estiver aberto ou nulo. O cálculo obtém turnos de `_turnos_do_juiz`, guarda-os em `self._turnos_juiz_calc` e depois chama o teto. `datas_saida_orfa(turnos)` extrai as datas dos turnos já julgados que têm saída sem entrada. Assim, a guarda pode usar essa função sobre os turnos já disponíveis, sem novo pareamento; a lista de datas não está previamente materializada nesse ponto do motor. [app/ponto/motor_calculo_v2.py:1247, app/ponto/motor_calculo_v2.py:1272, app/ponto/motor_calculo_v2.py:2726, app/ponto/motor_calculo_v2.py:2783, app/ponto/motor_calculo_v2.py:3139; app/ponto/turnos.py:241]

2. **C — régua existente.** `REGUA_LEGAL` contém `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`; a referência interna cita CLT art. 58, § 1º, para 5 por marcação e 10 no dia. As chaves podem ser lidas sem criar constante, mas hoje estão declaradas como sem efeito no cálculo. O filtro atual usa 10 por ponta; aplicar também o limite diário exige conservar os desvios até a avaliação do dia, e não apenas trocar o limiar da linha 2395. [app/core/regua_cct.py:39, app/core/regua_cct.py:72; app/docs/CORTES.md:529; app/ponto/motor_calculo_v2.py:60, app/ponto/motor_calculo_v2.py:2359, app/ponto/motor_calculo_v2.py:2395, app/ponto/motor_calculo_v2.py:1332]

3. **Cinco casos V3.** Arquivo de contrato, nomes e competência de cada um: **[nao verificado]**. Também fica **[nao verificado]** se algum é de 09/2026 ou de outra competência exportada. A cópia coloca 09/2026 em `GUARDA_COMPETENCIA`; isso não identifica a competência dos casos nem comprova seu estado de exportação. [app/ponto/services/fechamento.py:39]

4. **Main e parecer anterior.** Os textos vivos são `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)` e `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:`. Sua igualdade com a main `0cf69a849` e a identidade Git da cópia ficam **[nao verificado]**: a consulta Git informou que a cópia não é um repositório. [app/ponto/motor_calculo_v2.py:1247, app/ponto/motor_calculo_v2.py:2395; identidade e comparação: nao verificado]

   O aval literal fornecido atribui o 5/10 à CLT, não à L-093. A L-093 trata do teto aritmético da pontualidade; logo, a divergência atribuída ao aval no parecer anterior não se sustenta. [anexo `x_aval.txt` e anexo `x_confere_c40_r.md`, dados fornecidos; app/docs/LEIS.md:111; app/docs/CORTES.md:529]

Nenhum arquivo foi criado, editado ou apagado. **[nao verificado]**

## 12/12 05:10 · sessao aaedaff78289 · - · - · origem=Ronald (tmux)

Não localizei os cinco casos V3 de B e C nem suas competências; nomes, associação a 09/2026 e exportação ficam [nao verificado].

O teste relacionado de saída órfã descreve um caso de 15/10, mas sua inclusão entre os cinco está [nao verificado]. `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:2-8`.

_12518 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
