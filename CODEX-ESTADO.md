# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 14:34** · publicado em **06/12/2026 14:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 14:34 · sessao 1b76e90670c5 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o DIFF por dono da comp 10 e registrar o aviso DP cabível | onde: app/docs/BACKLOG.md:2298, app/docs/RELATO.md:430, app/docs/RELATO.md:435
leis lidas: HERANCA-PELO-CINCO, CINCO item 1, RAMO2-LEI-A e GUARDA-10-B (app/docs/PROMPTS.md:3579,3462,3401,2967), L-085, L-092, L-097, L-099 e L-113 (app/docs/LEIS.md:117,125,115,122,155–156), DINHEIRO 1–2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:15–39).

**1. Os dois xfail históricos.** O RELATO identifica os dois pelo nome. Na árvore fornecida, ambos têm cobertura por testes normais. (app/docs/RELATO.md:2953, app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257,1280–1283)

- `test_regra_c2_dois_turnos_feriado_em_D1_paga_o_feriado_6x1` foi substituído por `test_RED_c2_feriado_em_D1_herda_a_folga_comum_de_D_com_vao_de_5h`. Exige **zero HE100-feriado** e duas pendências de 240 min, ambas em D. (app/docs/RELATO.md:15,2953, app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257)
- `test_regra_c2_troca_12x36_para_6x1_feriado_em_D1_paga_o_feriado_6x1` perdeu o `expectedFailure` e exige **4 h de HE100-feriado** na troca em que o par de D+1 fica na fatia do vínculo 6x1. (app/docs/RELATO.md:2953, app/ponto/tests/test_feriado_um_juiz_porta.py:1226–1237,1280–1283)

O `certifica_c1` está registrado como **verde em `db1a660ae`**, e os dois módulos são idênticos aos da árvore fornecida, `280ba174`. Execução no próprio `280ba174` e confirmação de que ele é o HEAD vivo do `main` [nao verificado]. (app/docs/RELATO.md:448,459, app/ponto/tests/test_feriado_um_juiz_porta.py:1253,1281, app/ponto/tests/test_ramo2_heranca_vao.py:123)

**2. Comp 11/2026 J.A.** A lista publicada tem **uma linha**. Os PKs 297 e 922 são reflexo DSR de RAMO2, e 82 e 215 também são RAMO2-ESTRUTURA. A conferência direta dos logs brutos ficou [nao verificado]. (app/docs/RELATO.md:430,435)

| Empresa | PK | Rubrica | Delta | Jornada |
|---|---:|---|---:|---|
| 2 | 174 | HE100-feriado | **−62,675 min** | D 14/11, D+1 15/11, `d_folga=0`. (app/docs/RELATO.md:430) |

**3. Comp 10/2026.** A atribuição colhida identifica o PK **297 / reflexo DSR** como **RAMO2-ESTRUTURA**. Os 15 PKs de HE100-feriado vieram de **gravado × motor atual**. Zero de linhas próprias no `delta_c4` completo [nao verificado]. (app/docs/RELATO.md:435–436,448,1006)

A guarda contém só **09/2026**. A comp 10 saiu pela GUARDA-10-B e foi classificada como **paga à mão, sem TXT**. Havendo impacto desta obra, o rito pede **DIFF publicado antes do ato de frota** e aviso ao DP com **pago à mão e devido recalculado**. Há registros de DIFF/lista da GUARDA-10-B e de aviso do RAMO2. DIFF e aviso próprios desta obra [nao verificado]. (app/ponto/services/fechamento.py:38–52, app/docs/PROMPTS.md:2967, app/docs/LEIS.md:155–156, app/docs/RELATO.md:430,3328,20425)

**4. Para marcar FECHADA.**

1. Vincular o verde de `db1a660ae` aos dois testes normais e à lista J.A. já publicada no RELATO. O pré-requisito FERIADO-L097-MOTOR consta como **NO AR**, e a herança já pousou pelo RAMO2 em `54f9b267e`. (app/docs/RELATO.md:430,448, app/docs/BACKLOG.md:2297–2298,2315)
2. Conferir a atribuição da comp 10 nos artefatos já gerados e publicar o DIFF próprio. Se der zero, registrar o zero. Se houver impacto, registrar os dois valores para o DP. Com os comprovantes, marcar a linha **FECHADA**. (app/docs/BACKLOG.md:2298, app/docs/RELATO.md:435–436, app/docs/LEIS.md:155–156)
3. **`!`** O fechamento documental dispensa novo aval de dinheiro. Qualquer ato que toque exportada está vedado pelo aval desta obra e teria de voltar ao Ronald. A ausência da comp 10 na guarda, por si só, não autoriza mexer no gravado pago. (app/docs/PROMPTS.md:3579, app/ponto/services/fechamento.py:38–52, .claude/skills/dinheiro-e-exportacao/SKILL.md:18–39)

## 06/12 14:32 · sessao 636a570f710a · CADEIA-DO-CONTRATO-20 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: passo 1, TIPO-NA-FONTE item 3, depois do pouso da E4B | onde: app/docs/BACKLOG.md:2082  
leis lidas: LEI-AKITA 1, 2, 5, 7, 8 e 13 (`CLAUDE.md:11`, `:14`, `:22`, `:26`, `:29`, `:39`), INSTANTE-NA-FONTE e CORTE-TIPO-SOMA (`app/docs/PROMPTS.md:2184`, `:2929`), DEPENDENCIA-PUXA e DOSSIE-ANTES-DO-CONSTRUTOR (`.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`), arquivo em comum = série (`app/docs/PROMPTS.md:3582`).

**1. No ar e próximo passo.** No `main` `bb2883088`, **0 dos 4 passos estão NO AR**. O item 1 da obra `TIPO-NA-FONTE`, que é a ferramenta, pousou. O item 3, que é o **passo 1 da cadeia**, segue sem o acessor tipado. `RAZAO-DA-SOBRA` pousou em `c45e9d33a` e grava ocorrências com instante, mas a ata ainda grava `orfas` e `n_orfas` pela forma antiga. O passo 2 exige o passo 1 no ar, o LASTRO ainda está aberto e a célula segue vermelha. `app/docs/BACKLOG.md:2081`, `:2082`, `:2219`; `app/docs/RELATO.md:5711`, `:590`; `app/escala/orfa_classe.py:105`; `app/ponto/services/cartorio.py:769`, `:799`; `app/core/contratos_estruturais.py:265`.

A trava do **passo 1** é de sequência por arquivo em comum com **`E4B-SCA-25-COBRANCA-INDEVIDA`**. O aval coloca E4B primeiro e a CADEIA em segundo, com execução em série quando há arquivo comum. O `APROVA` da c46 caducou com a mudança da árvore de merge. A antiga dependência `A-TELA-DO-DIA-LE-UM-JUIZ` já pousou. O corte `TIPO-SOMA` e a medição do legado resolveram as questões de lei registradas para o item 3. A trava identificada é o pouso da E4B, sem lei pendente ou `!` identificado para o passo. `app/docs/BACKLOG.md:9`, `:1983`, `:2094`; `app/docs/PROMPTS.md:3582`, `:2929`; `app/docs/RELATO.md:427`, `:439`, `:3442`, `:3449`.

**2. As duas vermelhas do 18/20.** O gerador do HANDOFF lê R6, que traz 18/20. A conferência pela fonte usa `MATRIZ`, `verdes()` e `total()`. O `HANDOFF-SESSAO.md` versionado no snapshot é de 03/12 e ainda mostra 19/20. `bin/handoff_sessao.sh:221`, `:224`; `app/core/placar_estrutural.py:443`; `app/core/contratos_estruturais.py:1041`, `:1056`; `app/docs/HANDOFF-SESSAO.md:3`, `:34`.

| Célula vermelha | Fonte e dona no BACKLOG |
|---|---|
| `turno/marcos × um juiz por pergunta` | `verde=False` e `DIVIDA_DIA_DA_BATIDA` mantêm a célula vermelha. Dona: **`DIA-DA-BATIDA-JUIZ-UNICO`**. `app/core/contratos_estruturais.py:225`; `app/ponto/tests/test_contract_no_batida_date.py:506`, `:632`; `app/docs/BACKLOG.md:1909`. |
| `chamado × um juiz por pergunta` | A entrada usa o `verde=False` padrão de `C`. Dona: **`CADEIA-DO-CONTRATO-20`**, com o verde condicionado ao pouso de **`LASTRO-FAIXA-SEM-DEFAULT`**. `app/core/contratos_estruturais.py:62`, `:265`; `app/docs/BACKLOG.md:2082`, `:2219`; `app/docs/PROMPTS.md:2872`. |

**3. DEPENDENCIA-PUXA.** Para liberar a construção, a obra à frente é **`E4B-SCA-25-COBRANCA-INDEVIDA`**, já em voo e **com dossiê** em `logs/E4B-SCA-25-COBRANCA-INDEVIDA/DOSSIE/r.md:1`. Dentro da CADEIA, a entrega a puxar é **`TIPO-NA-FONTE` item 3**. A conferência local encontrou as pastas de retomada citadas no RELATO e constatou que `logs/TIPO-NA-FONTE/DOSSIE/` está ausente. `.claude/skills/fila-e-dossie/SKILL.md:32`, `:35`; `app/docs/BACKLOG.md:9`, `:2081`, `:2082`; `app/docs/RELATO.md:3446`, `:439`.

**4. Arquivos em comum.** Cruzei os 23 arquivos da última cópia registrada do TIPO, `12e424d5f`, com os deltas das voltas em voo. O perímetro do passo 1 refeito sobre o `main` atual fica **[nao verificado]**. `app/docs/RELATO.md:5711`.

| Obra em voo | Interseção com o passo 1 |
|---|---|
| `E4B-SCA-25-COBRANCA-INDEVIDA` | **4** — `app/chamados/juizes.py`, `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/portas/celula.py`, `app/ponto/services/cartorio.py`. `app/docs/RELATO.md:439`, `:451`, `:5711`. |
| `CURA-DE-FASE-NO-OP-APOS-FALHA` | **0** na fatia 1. `app/docs/RELATO.md:438`; `logs/CURA-DE-FASE-NO-OP-APOS-FALHA/construtor_c1/r.md:4`. |
| `HOLERITE-ZIP-MATRICULA` | **0** no delta próprio do comboio. `app/docs/RELATO.md:428`; `logs/HOLERITE-ZIP-MATRICULA/final/laudo_c3.md:12`. |
| `E4C-F8-FILA-POS-POUSO` | **0** no delta próprio do comboio. `app/docs/RELATO.md:428`; `logs/E4C-F8-FILA-POS-POUSO/final/laudo_c25.md:6`. |
| `FERIADO-L097-HERANCA-D1` | **0** no recorte em voo de prova e frota. A herança já está no `main` pela RAMO2. `app/docs/RELATO.md:435`, `:453`, `:466`. |

Na **base histórica do passo 3** (`f3ebd821b`), o cruzamento com a E4B também dá **4** — `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/services/ausencia.py`, `app/ponto/services/cartorio.py`, `app/ponto/services/fechamento.py`. A interseção da base refeita fica **[nao verificado]**. `app/docs/RELATO.md:439`, `:5643`; `app/docs/BACKLOG.md:2082`.

## 06/12 14:32 · sessao edc6ec32c27f · - · - · origem=Ronald (tmux)

**Interseções do passo 1.** Comparei o diff da última cópia registrada de TIPO-NA-FONTE item 3, `12e424d5f`, com os diffs das voltas em voo. A interseção da implementação refeita fica [nao verificado]. [RELATO.md:5711](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:5711)

- **E4B-SCA-25-COBRANCA-INDEVIDA c46**, `03a32a4b2`: `app/chamados/juizes.py`, `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/portas/celula.py` e `app/ponto/services/cartorio.py`. [RELATO.md:427](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:427)
- **CURA-DE-FASE-NO-OP-APOS-FALHA**, fatia 1 `b13b9d188`: zero em comum de três arquivos tocados. [r.md:4](/home/ronald/saas-hasner/logs/CURA-DE-FASE-NO-OP-APOS-FALHA/construtor_c1/r.md:4)
- **HOLERITE-ZIP-MATRICULA** e **E4C-F8-FILA-POS-POUSO**: zero em comum nos diffs de pouso `7383d9244..9441853e1` e `9441853e1..8d0c53435`. [laudo_c3.md:12](/home/ronald/saas-hasner/logs/HOLERITE-ZIP-MATRICULA/final/laudo_c3.md:12), [laudo_c25.md:6](/home/ronald/saas-hasner/logs/E4C-F8-FILA-POS-POUSO/final/laudo_c25.md:6)
- **FERIADO-L097-HERANCA-D1**: zero em comum no recorte de prova e frota em voo. A implementação já está no main pelo RAMO2, `54f9b267e`. [RELATO.md:453](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:453), [r.md:14](/home/ronald/saas-hasner/logs/FERIADO-L097-HERANCA-D1/resto_c1/r.md:14)

O pré-requisito da ordem atual é E4B, que tem [DOSSIE/r.md:1](/home/ronald/saas-hasner/logs/E4B-SCA-25-COBRANCA-INDEVIDA/DOSSIE/r.md:1). A cópia histórica do passo 3 LASTRO, `f3ebd821b`, cruza a E4B em `app/core/tests/test_medida_turno_do_par.py`, `app/ponto/services/ausencia.py`, `app/ponto/services/cartorio.py` e `app/ponto/services/fechamento.py`. A base refeita fica [nao verificado]. [PROMPTS.md:3582](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/PROMPTS.md:3582), [RELATO.md:5643](/home/ronald/codex_ws/bb2883088f2dcb20d4b4804b8c28a720aa720964/app/docs/RELATO.md:5643)

## 06/12 14:24 · sessao ae77fc1468f2 · FILA-QUE-ANDA-0612-1420 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: acertar RAIAS e conferir os diffs das arvores de pouso | onde: app/docs/BACKLOG.md:9, app/docs/RELATO.md:1, app/docs/RELATO.md:430

leis lidas: L-001, L-007, L-105, L-110, L-111, L-113, L-120 e L-123 (app/docs/LEIS.md:59, :65, :131, :136, :137, :155, :141, :144), escopo literal e zona `!` (CLAUDE.md:31, :119, :170), PACOTE e aval literal (app/docs/PROMPTS.md:3574, :3582).

item 1: nao executa -- O DESENHO transcreve literalmente a opção (b), inclusive “a falha nunca fica muda”. A fatia 1 fica na porta de vínculo e exige opus final NOVO após o aval. O RELATO registra `b13b9d188`, árvore de merge-teste `8ffed6bc` e escopo OK. Se o diff tocar `app/escala/signals.py`, excede a fatia 1. O diff da última volta e o APROVA posterior ao aval estão [nao verificado] (app/docs/PROMPTS.md:3582, app/docs/RELATO.md:10, :429, :430).

item 2: nao executa -- O RELATO registra APROVA com ERRO-BOBO para HOLERITE c2 `6d59b6481` e E4C-F8 c24 `a65339cab2ba`. Registra HOLERITE sem `bin/` nem migrations e E4C-F8 sem `bin/`. Migrations na c24, arquivo em comum, toque em `app/folha/export.py` e efeito em competência exportada estão [nao verificado]. O BECO veda mexer em export nesta volta. O comboio prevê uma inteira e pousos em sequência, com opus final NOVO por obra nas árvores recompostas. O HOLERITE já aparece recomposto em `2e8a9921` (app/docs/RELATO.md:1, :431, :628, :639, bin/disjuntor.py:2235, :2240, app/docs/PROMPTS.md:3574).

item 3: nao executa -- Item vazio segundo o RELATO, que registra o pouso do INVENTARIO-GERADOR c20 às 14:03, merge `9a7f3eb14`, com o LIBERA das 13:05. O laudo original e a confirmação por `git log` no hash estão [nao verificado] (app/docs/PROMPTS.md:3577, app/docs/RELATO.md:2, :14, :424).

item 4: nao executa -- O RELATO atribui ao c8 APROVA com `ERRO-BOBO` para `1c33ed9c` e registra recusa B3 com a pergunta ainda aberta. Laudo original [nao verificado]. O aval diz “REGEN depois do opus” e omite “libera B3”. No código, a via manual lê `DESENHO <obra>` no topo, com lei válida, pergunta, `arquivo:linha` existente e registro posterior ao disparo. A via automática exige opus final independente e posterior, `ERRO-BOBO` com motivo e árvore comprovada. Se houver reprovação tratada como DESENHO, exige também `RESPONDIDA por <aval>` posterior, sem pergunta aberta, e opus aberto e aprovado depois do aval. `_aprovacao_que_solta` aparece em comentário. A lógica está em `_selo_do_handback` e `_candidata_solta` (app/docs/PROMPTS.md:3582, app/docs/RELATO.md:9, :41, :466, bin/disjuntor.py:681, :804, :964, :1671, :1731, :1780, :2183).

item 5: nao executa -- O marcador aponta para 1420 e a tabela dá a 1210 como substituída. Das oito obras, faltam dois IDs literais no bloco OBRAS. A etapa 20/20 consta como `CADEIA-DO-CONTRATO-20` no BACKLOG e na GRADE. `ORACULO-E6-43-DEFEITOS` tem linha na GRADE. As outras seis têm linha em OBRAS. A linha do MOTOR define a fatia 1 PAR e diz “aval motor so ESTE escopo”, aplicável à zona `!` de `ponto/motor_calculo_v2.py`. A leitura da linha 9 pelo código produz uma única raia `PRODUTO`: `INSTRUMENTO=` e `PAREI=` ficam colados ao ID de CURA, e `O243` cai em `PRODUTO` (app/docs/BACKLOG.md:8, :9, :718, :1654, :1912, :1983, :1984, :2082, :2467, :2473, :2532, :2552, :2847, app/docs/GRADE-MESTRA.md:125, :303, CLAUDE.md:119, :170, bin/rc_sem_colher.py:501).

item 6: nao executa -- O aval traz 14:20, mas o RELATO anota recebimento às 14:15 e o BACKLOG registra a troca do marcador às 14:15. O BACKLOG também marca a adoção da 1210 às 12:06, ante 12:10 no literal. A CURA ainda remete ao aval substituído de 14:15 no BACKLOG e nas marcas `RESPONDIDA`. Se a espera do HOLERITE conta do APROVA, o `02:3x` do topo diverge do c2 registrado às 04:28. No recorte R1 citado, o ORÁCULO tem 18 de 54, enquanto o MOTOR tem 11, mais 2 da fatia DIA, de modo que “maior dona” para o MOTOR diverge desse recorte. O histórico do hash, a mudança no mesmo commit e a validação direta dos laudos e árvores estão [nao verificado] (app/docs/PROMPTS.md:3575, :3581, :3582, app/docs/BACKLOG.md:1983, :1984, :2842, app/docs/RELATO.md:1, :11, :12, :428, :440, :441, :639).

## 06/12 14:14 · sessao fe0fff5f9c52 · CURA-DE-FASE-NO-OP-APOS-FALHA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: levar a fatia 1 ao opus final NOVO e exigir APROVA posterior ao aval antes do pouso | onde: app/docs/PROMPTS.md:3581, app/docs/RELATO.md:9  
leis lidas: L-001 (`app/docs/LEIS.md:59`), L-004 (`:62`), L-007 (`:65`), L-092 (`:125`), L-120 (`:141`), L-123 (`:144`), L-113 (`:155`).

**1. Escopo do diff.** Sim. O anexo tem três arquivos, com esta numeração no lado novo do patch:

- `app/colaboradores/services/vinculo.py:172–179, 321–335` — documenta o `atomic` e remove o `except` que engolia a falha da regeneração. O `@transaction.atomic` já existe na cópia em `app/colaboradores/services/vinculo.py:170`.
- `app/escala/tests/test_cura_de_fase_virada_data.py:155–217` e `app/ponto/tests/test_cadastro_futuro_c3.py:129–169` — cobrem falha antes e depois da reescrita, rollback, retomada e `NO_OP` após a cura.
- `app/escala/signals.py` fica fora do patch. Os dois tratamentos de exceção da fatia 2 estão em `app/escala/signals.py:69–77, 123–129`.

**2. Algo fora do aval?** Não no diff fornecido. A chamada da regeneração mantém o alvo, o intervalo, os argumentos e `_barrados`. A guarda da exportada segue na porta de célula. O recálculo e o juiz existentes continuam no caminho já chamado. O efeito novo é sair do `atomic` com a exceção e desfazer o segmento. O diff não altera regra de negócio, exportada, cálculo de dinheiro ou `motor_calculo_v2.py`, nem cria juiz. `app/colaboradores/services/vinculo.py:321–335` (anexo), `app/colaboradores/services/vinculo.py:338–351` (cópia), `app/ponto/portas/celula.py:309–313, 417–426, 480–524`.

**3. RELATO contra o aval.** A decisão coincide: escritor único, pouso só da porta de vínculo com opus final novo que aprove depois do aval, e signal na fatia 2 depois do pouso da E4B. **Há omissão literal:** a linha do RELATO deixa de fora `falha nunca muda` e `outbox da E4B ou recusa com motivo, o Code decide lendo o vivo`. As referências ao signal aparecem na descrição anterior, na linha 11. `app/docs/RELATO.md:9–11`, `app/docs/PROMPTS.md:3581`.

**4. Chamadores.** O censo encontrou quatro chamadas diretas no código de aplicação. A mudança vale quando a chamada de regeneração lança uma exceção que antes era capturada e o restante do ato podia devolver sucesso. O ramo inclui `data_inicio == hoje`. `app/colaboradores/services/vinculo.py:323–335, 390` (cópia), `app/colaboradores/services/vinculo.py:324–332` (anexo).

| Chamador direto | O que acontece com a exceção |
|---|---|
| `vincular_escala` | Trata as classes reconhecidas como recusa de negócio e apresenta a mensagem. Relança falha técnica como o `RuntimeError` do anexo, que chega a HTTP 500. `app/colaboradores/views.py:449, 457–472`, `app/core/erros.py:40–55, 71–75`. |
| `trocar_escala_porta` | Propaga para o chat. `_aplicar_troca` trata `ValueError` como `intake_recusado`. `RuntimeError` sobe até HTTP 500 no “sim” do chat. `app/colaboradores/services/troca_pelo_chat.py:64–75`, `app/core/views_ia.py:167–168, 883–893, 1019–1027`. |
| `realocar_vinculo_para_destino` | O `try` cobre só o juiz. A exceção do executor sobe até HTTP 500 nas três entradas: realocação da lista, aplicação de proposta e ação `realocar_regua` no chamado antigo. `app/escala/regua_defesa.py:317–332`, `app/escala/views.py:443–455, 466–475, 505–511`, `app/chamados/views.py:451–454`. |
| `Command._curar`, no `censo_fase_12x36 --curar` | Trata `Exception`, imprime `RECUSADO` com o motivo e segue o laço. É saída de comando. `app/ponto/management/commands/censo_fase_12x36.py:268, 400–402, 425–433`. |

A cópia conserva o `except` antigo. O RELATO registra `b13b9d188` e prevê o opus final novo depois da inteira. A correspondência do anexo com o intervalo Git informado, o `APROVA` pós-aval, a execução dos testes e os efeitos em produção ficam como `[nao verificado]`. `app/colaboradores/services/vinculo.py:323–335`, `app/docs/RELATO.md:427`.

## 06/12 14:05 · sessao e4378fbcffb3 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher os CASOS e comparar as rubricas com apenas a regra isolada na mesma sombra | onde: app/docs/PROMPTS.md:3579  
leis lidas: L-008 `app/docs/LEIS.md:66`, L-085 `app/docs/LEIS.md:117`, L-092 `app/docs/LEIS.md:125`, L-097 `app/docs/LEIS.md:115`, L-099 `app/docs/LEIS.md:122`, L-113 `app/docs/LEIS.md:155`, RAMO2-LEI-A `app/docs/CORTES.md:657`, CINCO `app/docs/PROMPTS.md:3462`, HERANCA-PELO-CINCO `app/docs/PROMPTS.md:3579` e DINHEIRO `.claude/skills/dinheiro-e-exportacao/SKILL.md:15`.

A cópia já contém a decisão da D1. O `RELATO` registra delta de código de produção zero para a D1 e situa o pouso da herança na RAMO2. A lista de PKs e rubricas que mudam **por esta regra** continua `[nao verificado]`. O delta fornecido compara duas árvores inteiras e seu script só imprime totais mensais. A correspondência entre a cópia sem `.git` e o hash informado também fica `[nao verificado]`. `app/docs/RELATO.md:424`, `app/docs/RELATO.md:437`, `app/docs/RELATO.md:21646`, `delta_c4/script.py:40`, `delta_c4/script.py:57`

## Funções reais na cópia

- **Dia da jornada.** `MotorBase.calcular_mes` começa pelo dia do juiz do turno, mede o vão desde a saída do par anterior e decide entre virada de vínculo, cobertura e herança. A atribuição por herança é `data_jornada = _prev_dj`. O dia resolvido segue para `calcular_periodo`, para a guarda L-097 e para o mapa `ResultadoMes.dia_da_jornada`. `_dia_do_turno_do_par` consulta a geometria do turno e fornece o caminho do cálculo avulso. A comparação do motor é `<= 6`, incluindo 360 minutos exatos. O aval pede `< 6` e a borda exata tem ticket próprio. `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2660`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2741`, `app/ponto/motor_calculo_v2.py:3011`, `app/docs/TICKETS.md:1206`
- **Folga comum e zero HE100-feriado.** O mesmo laço julga a folga em `data_jornada`, via `EscalaColaborador.eh_dia_trabalho` ou pelo fallback `_folga_pelo_dia_previsto`, e registra a resposta em `_folga_do_par`. `_dia_sem_previsto_fora_da_janela` usa **D** para a dispensa de autorização por feriado. Quando incide o bloqueio da folga comum, zera o par e publica a pendência em D. A classificação em dinheiro de `periodos_ft` passa por `particionar_ft` e `rubrica_da_folga`, que leem a jornada publicada e o calendário aplicável. Assim, D comum tem zero HE100-feriado mesmo quando uma autorização permite pagar a folga. O teste integrado exige zero HE100-feriado e duas pendências de 240 min em D no caso sem autorização. `app/ponto/motor_calculo_v2.py:2729`, `app/escala/models.py:1080`, `app/ponto/motor_calculo_v2.py:1620`, `app/ponto/motor_calculo_v2.py:1651`, `app/ponto/motor_calculo_v2.py:1674`, `app/ponto/calculador/regras.py:370`, `app/ponto/calculador/regras.py:398`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253`

## SCRIPT

A sonda chama o fechamento real em memória, com as janelas de cada empresa e todas as empresas do tenant `juliani`. Observa a atribuição no laço da fatia mensal e conta pares fechados cuja data **muda** pelo ramo do vão `< 6 h`. Uma entrada que já veio atribuída a D pela geometria fica fora desse recorte. A apuração auxiliar de órfãos usa a data civil na soma mensal e fica fora do censo de jornadas publicadas pela fatia. `app/ponto/services/fechamento.py:412`, `app/ponto/services/fechamento.py:829`, `app/ponto/services/fechamento.py:961`, `app/ponto/services/fechamento.py:1035`, `app/ponto/motor_calculo_v2.py:2663`, `app/ponto/motor_calculo_v2.py:2691`

`minutos` soma o `minutos_trabalhados` dos pares herdados imediatamente antes da guarda de dia sem previsto. Assim, uma cauda bloqueada pode aparecer no censo com seus minutos apurados no par. `d_folga=1` exige a folga que o motor registrou em D e D fora do calendário de feriados do próprio motor. `app/ponto/motor_calculo_v2.py:1076`, `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2741`

Validei em memória a sintaxe e os três pontos observados. A execução na sombra e a saída `CASO` ficam `[nao verificado]`. O Python abaixo é compatível com a entrada do wrapper. O wrapper em si regrava o env do leitor, cria e apaga um temporário e acrescenta trilha, operações incompatíveis com a restrição de arquivos desta leitura. `bin/sonda_leitura.sh:132`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:239`, `bin/sonda_leitura.sh:248`

```python
import logging
import sys
from datetime import timedelta
from inspect import getsourcelines
from math import fsum

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido
from ponto.services import fechamento

motor_base = MotorBase.calcular_mes
overrides = (
    MotorComercial.calcular_mes.__code__,
    MotorTurnoPartido.calcular_mes.__code__,
)
fatia = fechamento.apurar_por_fatia.__code__
mensal = fechamento.recalcular_fechamento_mes.__code__
inicio_par, atribui_heranca, antes_guarda = 2661, 2691, 2745
um_dia = timedelta(days=1)


def observar_passada(casos):
    def selecionar(frame, evento, _retorno):
        if evento != "call" or frame.f_code is not motor_base.__code__:
            return None
        chamador = frame.f_back
        while chamador is not None and chamador.f_code in overrides:
            chamador = chamador.f_back
        if (chamador is None or chamador.f_code is not fatia
                or chamador.f_back is None or chamador.f_back.f_code is not mensal):
            return None

        herdou = False

        def observar(frame, evento, _retorno):
            nonlocal herdou
            if evento != "line":
                return observar
            if frame.f_lineno == inicio_par:
                herdou = False
            elif frame.f_lineno == atribui_heranca:
                dados = frame.f_locals
                herdou = (dados["data_jornada"] != dados["_prev_dj"]
                          and dados["_gap_h"] < 6 and dados["saida"] is not None)
            elif frame.f_lineno == antes_guarda and herdou:
                dados = frame.f_locals
                motor = dados["self"]
                periodo = dados["periodo"]
                d = dados["_dia_jornada_por_periodo"][id(periodo)]
                entrada = dados["entrada_local"]
                d1 = entrada.date()
                if d1 == d + um_dia and motor.eh_feriado(d1):
                    folga = int(motor._folga_do_par[entrada] and not motor.eh_feriado(d))
                    chave = (dados["colaborador_id"], d, d1)
                    pares = casos.setdefault(chave, {})
                    medida = (folga, periodo.minutos_trabalhados)
                    if pares.setdefault(dados["_par"], medida) != medida:
                        raise RuntimeError("medidas_conflitantes_do_mesmo_par")
            return observar

        return observar

    return selecionar


if (not getattr(settings, "HASNER_SOMBRA", False)
        or connection.schema_name != "juliani"
        or connection.settings_dict["NAME"] != "sombra"
        or connection.settings_dict["HOST"] != "sombra_db"
        or connection.settings_dict["USER"] != "leitor"):
    raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

fonte, primeira = getsourcelines(motor_base)
ancoras = (
    (inicio_par, "entrada_local = localizar(entrada)"),
    (atribui_heranca, "data_jornada = _prev_dj"),
    (antes_guarda, "self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)"),
)
linhas = dict(enumerate(fonte, primeira))
if any(linhas.get(numero, "").strip() != texto for numero, texto in ancoras):
    raise SystemExit("FIM_SONDA status=erro motivo=ancoras_do_motor_divergentes")

ano = 2026
saida = []
pares_medidos = 0
escopo = "abertura"
nivel_log = logging.root.manager.disable
trace_anterior = sys.gettrace()

try:
    logging.disable(logging.CRITICAL)
    with transaction.atomic(durable=True):
        try:
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            agora = timezone.now()
            empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
            for mes in (10, 11):
                for empresa_id in empresas:
                    escopo = f"comp={mes:02d}/{ano} empresa_id={empresa_id}"
                    casos = {}
                    sys.settrace(observar_passada(casos))
                    try:
                        fechamento.recalcular_fechamento_mes(
                            mes, ano, empresa_id, somente_leitura=True,
                            calcular_devido=True, propagar_falha=True, agora=agora,
                        )
                    finally:
                        sys.settrace(trace_anterior)
                    pares_medidos += 1
                    for (pk, d, d1), pares in sorted(casos.items()):
                        folgas = {folga for folga, _minutos in pares.values()}
                        if len(folgas) != 1:
                            raise RuntimeError("folga_divergente_no_mesmo_dia")
                        minutos = fsum(valor for _folga, valor in pares.values())
                        saida.append(
                            f"CASO {escopo} colaborador_pk={pk} D={d} D1={d1} "
                            f"d_folga={folgas.pop()} minutos={minutos:.3f}"
                        )
        finally:
            transaction.set_rollback(True)
except Exception as erro:
    raise SystemExit(f"FIM_SONDA status=erro {escopo} classe={type(erro).__name__}") from None
finally:
    logging.disable(nivel_log)

for linha in saida:
    print(linha)
print(f"FIM_SONDA status=ok pares_medidos={pares_medidos} casos={len(saida)}")
```

## Rubricas e dono do delta

| Alcance | Rubricas e motivo |
|---|---|
| Pode mover diretamente | `horas_extras_100_feriado`, `horas_extras_100`, `horas_extras`, `horas_extras_100_noturna` e `horas_folga_trabalhada`. A dobra e a folga usam o dia atribuído, com o ramo histórico da FT em outubro. O campo mensal para feriado é `horas_extras_100_feriado`, lido no export como `hora_extra_feriado_diurna`. `app/ponto/calculador/regras.py:398`, `app/ponto/services/fechamento.py:1183`, `app/ponto/services/fechamento.py:1199`, `app/folha/export.py:385`, `app/folha/export.py:437`, `app/folha/export.py:457` |
| Pode mover conforme o par e a semana | `horas_trabalhadas`, `horas_noturnas` e `horas_intra_indenizada` quando a janela bloqueia ou libera minutos. `horas_atraso` e `horas_saida_antecipada` dependem da classificação e dos marcos. HE50, HE50 noturna, banco e DSR podem mudar pela composição diária e semanal. O reflexo exclui a dobra de feriado da base e usa os dias trabalhados da semana. `app/ponto/motor_calculo_v2.py:1655`, `app/ponto/motor_calculo_v2.py:2865`, `app/ponto/motor_calculo_v2.py:2922`, `app/ponto/motor_calculo_v2.py:3624`, `app/ponto/motor_calculo_v2.py:3729`, `app/ponto/motor_calculo_v2.py:3751`, `app/ponto/services/fechamento.py:1211`, `app/ponto/services/fechamento.py:1233` |
| Fora do efeito direto sobre o par fechado | `inconsistencias` vêm das anomalias produzidas antes da herança e do indicador de mês sem movimento. `turnos_abertos` conta períodos abertos descontadas as sobras vinculadas. Uma mudança nesse contador exige investigar quais abertos entraram na apuração ou passaram pelo filtro. `horas_falta` vem do mapa de ausências, e `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados` e `minutos_realizados` vêm da grade da célula. `app/ponto/motor_calculo_v2.py:2607`, `app/ponto/adaptador_motor.py:60`, `app/ponto/services/fechamento.py:847`, `app/ponto/services/fechamento.py:1132`, `app/ponto/services/fechamento.py:1240`, `app/ponto/services/fechamento.py:1287`, `app/ponto/services/fechamento.py:1302`, `app/ponto/services/fechamento.py:1341` |

No anexo, `hoje` é o valor calculado por cada árvore contra o mesmo `gravado` informado. Para uma chave que desaparece do diff, o `hoje` do lado omitido é igual a `gravado` **se o gravado era o mesmo nas duas passadas**. Com essa leitura, seguem as atribuições que o dado permite. `delta_c4/script.py:57`, `delta_c4/script.py:67`

| Comp. | Empresa | PK | Linhas do delta e atribuição |
|---|---:|---:|---|
| 10/2026 | 2 | 297 | `horas_reflexo_dsr` **0,8367 → 0,6529**. O `RELATO` registra os valores exatos no laudo da RAMO2 e a etapa que mediu o efeito da semanal. Dono provável **ESTRUTURA**, RAMO2 semanal. A coincidência de PK e rubrica não atribui as outras linhas desse PK. Hunk `17a55,71` do anexo. `app/docs/RELATO.md:874`, `app/docs/RELATO.md:2812` |
| 11/2026 | 2 | 922 | `horas_reflexo_dsr` **0 → 5,4463**. O mesmo efeito está documentado na medição da RAMO2 semanal. Dono provável **ESTRUTURA**, RAMO2 semanal. A linha de `turnos_abertos` desse PK exige outra evidência. Hunk `1193,1238c1315,1316` do anexo. `app/docs/RELATO.md:2720`, `app/docs/RELATO.md:2812`, `app/ponto/services/fechamento.py:1241` |
| 11/2026 | 3 | 82 | `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras` sobem **7,11 h** cada. O histórico identifica a dobra de 20/11 com esse valor na remoção do filtro de borda do feriado. Dono provável **ESTRUTURA**, item (c) da RAMO2, fora da D1 de folga comum. Hunk `1357,1437c1420,1428` do anexo. `app/docs/RELATO.md:21247`, `app/docs/RELATO.md:21257`, `app/docs/RELATO.md:2281`, `app/docs/PROMPTS.md:3401` |
| 11/2026 | 2 | 215 | `horas_saida_antecipada` **0 → 1,05 h** e `turnos_abertos` **3 → 2**. O histórico liga a saída antecipada de 20/11 e o fechamento do turno à remoção do filtro de borda. Dono provável **ESTRUTURA**, item (c) da RAMO2. Hunk `930,1118c1247,1263` do anexo. `app/docs/RELATO.md:21247`, `app/docs/RELATO.md:21257`, `app/docs/RELATO.md:2281` |
| 11/2026 | 2 | 174 | `horas_extras_100_feriado`, `horas_extras_100` e `horas_extras` caem **7,72 → 6,67 h**. São compatíveis com perda de dobra. O dia, o vão e o nexo com a D1 ficam `[nao verificado]`. Hunk `930,1118c1247,1263` do anexo. `app/ponto/services/fechamento.py:1199`, `delta_c4/script.py:57` |

**Demais linhas de `inconsistencias` e `turnos_abertos`.** As linhas de `inconsistencias` pertencem à apuração de anomalias ou movimento, fora da guarda D1. Para `turnos_abertos`, a **RAZAO-DA-SOBRA** é candidata **ESTRUTURA** quando muda o filtro que publica o aberto. Uma mudança no pareamento ou na atribuição da batida também tem caminho próprio, com **DIA-DA-BATIDA-JUIZ-UNICO** como candidata estrutural. O dono L-099 por PK permanece `[nao verificado]`: o juiz precisa do dia, da batida fora do turno ou ímpar, do vínculo, da folga definida e de Cadastro × Realidade. Esses insumos também podem levar a **BATIDA** ou **CADASTRO**. `delta_c4/delta.txt:3`, `delta_c4/delta.txt:16`, `app/docs/CORTES.md:659`, `app/docs/RELATO.md:143`, `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/ponto/management/commands/e6_oraculo.py:182`

A saída `CASO` dá a população atingida pelo ramo. O PRONTO ainda exige a diferença de rubricas por PK sob os mesmos insumos e relógio, com a mudança isolada. Os números mensais do anexo e as medições históricas identificam as pistas acima. O delta isolado da D1 permanece `[nao verificado]`. `app/docs/PROMPTS.md:3579`, `app/docs/RELATO.md:424`, `delta_c4/script.py:31`, `delta_c4/script.py:57`

## 06/12 13:59 · sessao 5ccf40ef6cb0 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os REDs ORM e os mutantes, depois opus verificar | onde: app/ponto/tests/test_atela_pergunta_sem_par_orm.py:143  
leis lidas: L-061, L-088 e L-126 (`app/docs/LEIS.md:95`, `:120`, `:147`) · RESPOSTA-LEI-A-TELA-2411-0050 item 1 (`app/docs/CORTES.md:649`) · RED-CERTO e avais (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`).

Apliquei primeiro os dez arquivos da c1, conferidos pelos hashes do anexo. A edição da c2 ficou no teste ORM. O RED 6 agora registra um atestado aprovado com `data`, `data_fim` e `registrado_por`. O teste exige que a célula grave essa ausência e que o dia tenha zero perguntas e zero marco `batida_sem_par`. (`app/ponto/models.py:666`, `:706`, `:753`, `:814` · `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:180`)

| Mutante | Asserção que detecta a remoção |
|---|---|
| `M_sem_append` — trocar `out.append(FURO_PARCIAL_SEM_PAR[ponta_sem_par])` por `pass`. (`app/ponto/supra_juiz.py:485`) | `test_red3_entrada_sem_saida_e_saida_orfa_lavram_furo_parcial` esperava `batida sem par: falta saída` e recebeu `None`. Falha observada com o mutante em memória e com o classificador da base. Os cinco testes sem ORM passaram com a cura. (`app/ponto/tests/test_atela_pergunta_sem_par.py:30`) |
| `M_sem_repasse` — trocar `self._repassar_sem_par(colab, chamado)` por `pass`. (`app/ponto/management/commands/detectar_ausencias.py:783`) | `test_red5_o_detector_repassa_ao_chamado_do_dia_que_renasce` exige `[(chamado.pk, 'orfao_14h')]` na saída do detector real. A expectativa é receber `[]` com o mutante, antes que a releitura do cartório possa repassar. O controle anterior segue exigindo uma única pergunta e que o chamado regularizado permaneça resolvido. ORM [nao verificado]. (`app/ponto/tests/test_atela_pergunta_sem_par_orm.py:119`, `:143`, `:152` · `app/ponto/services/cartorio.py:1132`, `:2044`) |

A execução ORM ficou pendente pela restrição de acesso ao banco. O Python disponível também falhou ao importar `django.test`. (`app/config/settings/ci.py:6` · `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:5`)

**Arquivos tocados**

- Cura c1 · `app/chamados/juizes.py:567`, `app/chamados/services/disputa_emissao.py:1108`, `app/escala/orfa_classe.py:48`, `app/escala/services/leitor_celula.py:506`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/services/cartorio.py:1590`, `app/ponto/services/lastro.py:62`, `app/ponto/supra_juiz.py:485`.
- Testes · `app/ponto/tests/test_atela_pergunta_sem_par.py:30` da c1 e `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:119` com os ajustes da c2.

**Quem lê e quem escreve.** A grade e os juízes de lastro leem a ata. Calendário e gaveta da A-TELA, App, fio do painel e prévia da folha consomem a pergunta gravada. A prévia da folha exige lâmpada apagada com hora para gerar a linha. (`app/escala/services/leitor_celula.py:506` · `app/ponto/services/lastro.py:179` · `app/colaboradores/services/calendario.py:596` · `app/colaboradores/services/drawer.py:110` · `app/chamados/services/pergunta_no_app.py:45` · `app/chamados/services/fio.py:322` · `app/folha/previa.py:64`, `:84`)

**Single Writer Principle.** A lavra grava `batida_sem_par`, o emissor espelha o marco no chamado e o repasse usa `PerguntaDisputa.abrir` para nascer a pergunta datada. (`app/docs/GLOSSARIO.md:12` · `app/ponto/services/cartorio.py:1590`, `:2044` · `app/chamados/services/disputa_emissao.py:1204` · `app/chamados/models.py:3273`)

## 06/12 13:46 · sessao 06e1a8d7ce43 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado 54 | proximo: registrar a remedição e o achado do placar no RELATO | onde: app/docs/RELATO.md:1244  
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16,29–32`), L-002, L-032, L-084, L-085, L-099 e L-114 (`app/docs/LEIS.md:60,80,116–117,122,154`).

## A. 24/11 × 04/12 × 06/12 por dono

A ordem das parcelas é **ESTRUTURA + CADASTRO + BATIDA = TOTAL**, em dias-colab. O método do aval usa a tabela e o CSV do mesmo julgamento por competência. `aval_remede_r1_0612_1320.txt:1`, `app/docs/PROMPTS.md:2874`, `app/core/placar_estrutural.py:133`.

| Comp. | 24/11 | 04/12 | 06/12 |
|---|---|---|---|
| 10/2026 | **26 + 75 + 217 = 318** · `app/docs/BACKLOG.md:835` | **28 + 71 + 209 = 308** · `r1_dono_20261204.txt:4–9` | [nao verificado] |
| 11/2026 | **37 + 79 + 275 = 391** · `app/docs/BACKLOG.md:835` | **37 + 73 + 245 = 355** · `r1_dono_20261204.txt:40–45` | **37 + 73 + 245 = 355** · `c11_s.r:14–19` |
| 12/2026 parcial | [nao verificado] | [nao verificado] | **17 + 36 + 97 = 150** · `c12_s.r:16–21` |

**Falta zero nas cinco contas disponíveis.** Em 06/12, `AUTORIDADE SOMA` e `CSV_POR_DONO` batem com a soma das classes de `AUTORIDADE`: comp. 11, `21 + 270 + 41 + 23 = 355`, também `7.795 − 7.440 = 355`; comp. 12, `20 + 106 + 12 + 12 = 150`, também `3.691 − 3.541 = 150`. `app/docs/BACKLOG.md:835`, `r1_dono_20261204.txt:4–9,40–45`, `c11_s.r:9–19`, `c12_s.r:11–21`, `app/ponto/management/commands/e6_oraculo.py:425–439`.

A comp. 12 é parcial. No corte 21, a janela nominal é de 21/11 a 20/12 e a comparação em 06/12 vai até 06/12 inclusive. As 14 datas futuras dessa janela ficam fora das divergências. O corte efetivo por empresa e o carimbo da sombra fora dos anexos ficam [nao verificado]. `confere_r.md:12`, `app/ponto/janelas.py:22–33,48–69`, `app/ponto/management/commands/e6_oraculo.py:315–338`, `app/ponto/services/espelho.py:1272–1279,1300–1305`.

## B. Dias ESTRUTURA por obra dona

O E6 calcula `dif = piso − espelho`, aplica a tolerância de 10 min e classifica pelos zeros ou pelo limite de 60 min antes do arredondamento. O juiz do R1 preenche `dono_da_divergencia` separadamente. `CORTE_do_oraculo` vem do corte marcado pelo núcleo, e `/faixa` e `/FORA` vêm da posição do espelho no intervalo piso–teto, com tolerância de 10 min. A obra dona é atribuída pelo escopo registrado no bloco OBRAS. `app/ponto/management/commands/e6_oraculo.py:98–110,182–195,359–404,445–451`, `app/ponto/calculador/nucleo.py:219–228`, `app/docs/BACKLOG.md:717,2843`, `app/docs/LEIS.md:122`.

### ORACULO-E6-43-DEFEITOS, via EV-NA-BRECHA-1611 — comp. 11: 9 · comp. 12: 9

Os três `CORTE_do_oraculo` entram pelo carimbo do núcleo. Para col252, usei o escopo de pausa curta pelo padrão recorrente das linhas, com quatro batidas, `diverge_10_60` e diferença de +45 a +48 min. A causa de cada dia novo de col252 fica [nao verificado]. `app/docs/BACKLOG.md:827`, `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO.md:1244,6323`, `app/ponto/management/commands/e6_oraculo.py:395–403`, `c11_s.r:34–40,51,54`, `c12_s.r:27–35`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:34` | `ESTRUTURA 2\|252\|2026-11-09\|ESTRUTURA\|551\|597\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:35` | `ESTRUTURA 2\|252\|2026-11-10\|ESTRUTURA\|551\|598\|611\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:36` | `ESTRUTURA 2\|252\|2026-11-11\|ESTRUTURA\|550\|598\|611\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:37` | `ESTRUTURA 2\|252\|2026-11-13\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:38` | `ESTRUTURA 2\|252\|2026-11-17\|ESTRUTURA\|553\|598\|612\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:39` | `ESTRUTURA 2\|252\|2026-11-18\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:40` | `ESTRUTURA 2\|252\|2026-11-19\|ESTRUTURA\|554\|599\|613\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:51` | `ESTRUTURA 3\|909\|2026-11-11\|ESTRUTURA\|831\|245\|374\|-586\|diverge_acima_60/FORA\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:54` | `ESTRUTURA 2\|922\|2026-11-02\|ESTRUTURA\|419\|282\|479\|-137\|diverge_acima_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:27` | `ESTRUTURA 2\|218\|2026-12-01\|ESTRUTURA\|421\|381\|632\|-40\|diverge_10_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=6` |
| 12 | `c12_s.r:28` | `ESTRUTURA 2\|252\|2026-11-23\|ESTRUTURA\|552\|599\|612\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:29` | `ESTRUTURA 2\|252\|2026-11-24\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:30` | `ESTRUTURA 2\|252\|2026-11-25\|ESTRUTURA\|549\|594\|609\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:31` | `ESTRUTURA 2\|252\|2026-11-26\|ESTRUTURA\|551\|598\|612\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:32` | `ESTRUTURA 2\|252\|2026-11-27\|ESTRUTURA\|550\|595\|610\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:33` | `ESTRUTURA 2\|252\|2026-12-01\|ESTRUTURA\|553\|601\|614\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:34` | `ESTRUTURA 2\|252\|2026-12-03\|ESTRUTURA\|554\|599\|614\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:35` | `ESTRUTURA 2\|252\|2026-12-04\|ESTRUTURA\|552\|598\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |

### EV-NA-BRECHA-1611 — comp. 11: 2 · comp. 12: 0

O complemento da obra registra col114 de 08/11 e col884 de 08/11 pelos papéis das batidas internas e pela origem dos descontos de pausa. `app/docs/BACKLOG.md:827`, `r1_dono_20261204.txt:51,74`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:27` | `ESTRUTURA 3\|114\|2026-11-08\|ESTRUTURA\|439\|429\|499\|-10\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:50` | `ESTRUTURA 2\|884\|2026-11-08\|ESTRUTURA\|679\|699\|739\|20\|diverge_10_60\|par\|4\|rejeitado \|n_batidas=4` |

### MOTOR-LE-O-TURNO — comp. 11: 11 · comp. 12: 0

São as dez chaves da primeira atribuição de 04/12 mais col302 de 20/11, registrada como R66 no complemento. As onze têm classe `e6_zero_esp_trabalho`. `app/docs/BACKLOG.md:2470`, `app/docs/RELATO.md:1244,1279`, `r1_dono_20261204.txt:66`, `app/ponto/management/commands/e6_oraculo.py:370–372`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:22` | `ESTRUTURA 4\|37\|2026-11-14\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:25` | `ESTRUTURA 3\|113\|2026-10-30\|ESTRUTURA\|242\|0\|0\|-242\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:26` | `ESTRUTURA 3\|113\|2026-11-01\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:30` | `ESTRUTURA 2\|200\|2026-10-29\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:31` | `ESTRUTURA 2\|200\|2026-11-02\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:41` | `ESTRUTURA 2\|296\|2026-11-02\|ESTRUTURA\|345\|0\|0\|-345\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 11 | `c11_s.r:42` | `ESTRUTURA 2\|302\|2026-11-20\|ESTRUTURA\|296\|0\|0\|-296\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:44` | `ESTRUTURA 2\|382\|2026-11-10\|ESTRUTURA\|418\|0\|0\|-418\|e6_zero_esp_trabalho\|par\|3\|trabalhou \|n_batidas=0` |
| 11 | `c11_s.r:46` | `ESTRUTURA 2\|516\|2026-10-23\|ESTRUTURA\|361\|0\|0\|-361\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |
| 11 | `c11_s.r:47` | `ESTRUTURA 2\|727\|2026-11-10\|ESTRUTURA\|307\|0\|0\|-307\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | `c11_s.r:48` | `ESTRUTURA 2\|841\|2026-11-16\|ESTRUTURA\|178\|0\|0\|-178\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |

### MOTOR-LE-O-TURNO-DIA-DO-PAR — comp. 11: 2 · comp. 12: 0

O complemento registra R56 e R69, as duas chaves de oito batidas, pelo pertencimento dos pares de madrugada. `app/docs/BACKLOG.md:2097`, `r1_dono_20261204.txt:56,69`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:32` | `ESTRUTURA 2\|200\|2026-11-03\|ESTRUTURA\|420\|598\|720\|178\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | `c11_s.r:45` | `ESTRUTURA 2\|382\|2026-11-11\|ESTRUTURA\|437\|854\|949\|417\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |

### O54 · ESPELHO-VERDADE — comp. 11: 4 · comp. 12: 0

O complemento registra R67, R77 e R79 em **E3-geometria**, e R80 em **E1-sem-previsão**. `app/docs/BACKLOG.md:1505`, `r1_dono_20261204.txt:67,77,79–80`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:43` | `ESTRUTURA 2\|334\|2026-11-17\|ESTRUTURA\|300\|682\|805\|382\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |
| 11 | `c11_s.r:53` | `ESTRUTURA 2\|922\|2026-11-01\|ESTRUTURA\|1382\|68\|68\|-1314\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:55` | `ESTRUTURA 2\|935\|2026-11-18\|ESTRUTURA\|720\|160\|160\|-560\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:56` | `ESTRUTURA 3\|996\|2026-10-28\|ESTRUTURA\|0\|580\|580\|580\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |

### R1-NOTURNO-DOIS-CASOS — comp. 11: 2 · comp. 12: 0

O BACKLOG registra os dois casos. As duas linhas de 06/12 trazem `ESTRUTURA` no campo do R1. `app/docs/BACKLOG.md:2278`, `app/docs/RELATO.md:1244`, `c11_s.r:52,58`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:52` | `ESTRUTURA 2\|922\|2026-10-29\|ESTRUTURA\|577\|402\|478\|-175\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:58` | `ESTRUTURA 2\|1010\|2026-11-05\|ESTRUTURA\|982\|687\|747\|-295\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |

### SEM DONO — comp. 11: 7 · comp. 12: 8

Obra dona por chave [nao verificado]. Na comp. 11, col112 tem candidatura registrada para pareamento posicional. Para os outros cinco dias deste grupo na comp. 11, o RELATO aponta mecanismo no oráculo e deixa a equivalência com `ORACULO-E6-43-DEFEITOS` a conferir. O RELATO posterior registra 65/65 atribuídos em 04/12, mas as atribuições nominais desses sete dias ficam [nao verificado] no material fornecido. `app/docs/BACKLOG.md:827,839`, `app/docs/RELATO.md:1279,3170`, `c12_s.r:24–26,36–40`.

| Comp. | Fonte | Linha ESTRUTURA |
|---|---|---|
| 11 | `c11_s.r:23` | `ESTRUTURA 3\|112\|2026-10-21\|ESTRUTURA\|546\|838\|838\|292\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:24` | `ESTRUTURA 3\|112\|2026-10-22\|ESTRUTURA\|541\|835\|835\|294\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:28` | `ESTRUTURA 3\|114\|2026-11-15\|ESTRUTURA\|499\|440\|499\|-59\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 11 | `c11_s.r:29` | `ESTRUTURA 3\|130\|2026-10-29\|ESTRUTURA\|335\|672\|730\|337\|diverge_acima_60\|par\|1\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:33` | `ESTRUTURA 2\|220\|2026-11-10\|ESTRUTURA\|337\|430\|486\|93\|diverge_acima_60\|par\|1\|trabalhou \|n_batidas=4` |
| 11 | `c11_s.r:49` | `ESTRUTURA 2\|874\|2026-10-22\|ESTRUTURA\|667\|383\|383\|-284\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=2` |
| 11 | `c11_s.r:57` | `ESTRUTURA 3\|996\|2026-11-10\|ESTRUTURA\|443\|1026\|1116\|583\|diverge_acima_60\|par\|5\|em_aberto \|n_batidas=6` |
| 12 | `c12_s.r:24` | `ESTRUTURA 2\|202\|2026-11-26\|ESTRUTURA\|481\|529\|541\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 12 | `c12_s.r:25` | `ESTRUTURA 2\|218\|2026-11-21\|ESTRUTURA\|98\|0\|0\|-98\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:26` | `ESTRUTURA 2\|218\|2026-11-30\|ESTRUTURA\|91\|0\|0\|-91\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:36` | `ESTRUTURA 2\|272\|2026-12-03\|ESTRUTURA\|252\|0\|0\|-252\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 12 | `c12_s.r:37` | `ESTRUTURA 2\|348\|2026-11-21\|ESTRUTURA\|750\|694\|694\|-56\|diverge_10_60\|par\|2\|folga \|n_batidas=2` |
| 12 | `c12_s.r:38` | `ESTRUTURA 2\|516\|2026-11-29\|ESTRUTURA\|667\|245\|245\|-422\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 12 | `c12_s.r:39` | `ESTRUTURA 2\|601\|2026-11-22\|ESTRUTURA\|576\|0\|0\|-576\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 12 | `c12_s.r:40` | `ESTRUTURA 4\|857\|2026-11-28\|ESTRUTURA\|303\|0\|0\|-303\|e6_zero_esp_trabalho\|par\|1\|trabalhou \|n_batidas=0` |

**Conferência dos grupos, na ordem das tabelas.** Comp. 11: `9 + 2 + 11 + 2 + 4 + 2 + 7 = 37`. Comp. 12: `9 + 0 + 0 + 0 + 0 + 0 + 8 = 17`. **Total: `37 + 17 = 54`**, uma vez por linha `ESTRUTURA` dos anexos. `c11_s.r:14,22–58`, `c12_s.r:16,24–40`.

**Entradas e saídas desde 04/12.** Na comp. 11, pela chave empresa + colab + dia, **37 ficaram, 0 saíram e 0 entraram**. As **17** linhas da comp. 12 são entradas na lista fornecida de 06/12. Entradas e saídas da própria comp. 12 desde 04/12 ficam [nao verificado], pois a rodada anterior cobre as comps. 10 e 11. Os 28 dias da comp. 10 ficam fora da comparação de chaves. `r1_dono_20261204.txt:2,10–38,46–82`, `c11_s.r:22–58`, `c12_s.r:24–40`, `aval_remede_r1_0612_1320.txt:1`.

## C. Achado do placar

**06/12 — ACHADO REMEDE-R1-0612.** O campo `numero de hoje` do R1 ainda cita a remedição de 24/11 e a prova correspondente, de 12 dias antes. Para `medido em`, o gerador extrai a maior data dos nomes que casam com `logs/r1remede/r1_dono_*.txt`. O RELATO registra `r1_dono_20261204.txt` nessa fonte. Com essa data, o veredito em 06/12 dá `VERDE (termometro em dia)` porque passaram dois dias e o limite é de sete. A saída efetivamente publicada em 06/12 fica [nao verificado]. `app/core/placar_estrutural.py:64,126,133–135,653–655,660–671,682–697`, `bin/gerar_estado.py:32–58,79–85,106–121,419–422`, `app/docs/RELATO.md:1244`.

## 06/12 13:42 · sessao 7195935bfb2e · REMEDE-R1-0612 · sonda · origem=Code

RESUMO: achado | proximo: registrar os 17 dia-colab ESTRUTURA da fila 1 | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 8 (CLAUDE.md:29), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154)

O único `rc_sombra` no dado fornecido é `0`. O código do envelope devolve o status da execução. [bin/sonda_leitura.sh:241] [bin/sonda_leitura.sh:251]

A transcrição abaixo é do dado raspado fornecido para a competência 12/2026 e a sombra de 06/12 às 06:04. O envelope mostra como o cabeçalho é emitido e o oráculo mostra como os totais por dono são calculados. A confirmação independente do carimbo, do hash da cópia, do hash de `script.py` e de eventuais linhas fora do recorte fica [nao verificado]. [bin/sonda_leitura.sh:219] [bin/sonda_leitura.sh:221] [app/ponto/management/commands/e6_oraculo.py:427]

```text
sonda_leitura: script.py [4cd42fa5b9168435] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 3892, 'dias_comparados': 3691, 'bate_ate_10min': 3541, 'esp_desconta_janela_declarada': 140, 'dia_batida_impar': 243, 'diverge_acima_60': 106, 'dono_BATIDA': 97, 'impar_que_DIVERGE': 111, 'impar_no_conjunto_do_dia': 110, 'impar_dentro_da_faixa': 100, 'dia_sem_linha_no_espelho': 7182, 'dia_isento_ou_ausencia': 355, 'impar_que_BATE': 132, 'dia_sem_trabalho_ambos': 130, 'diverge_10_60': 20, 'dono_ESTRUTURA': 17, 'e6_zero_esp_trabalho': 12, 'impar_SO_POR_CORTE_do_oraculo': 1, 'dono_CADASTRO': 36, 'impar_FORA_da_faixa': 11, 'esp_zero_e6_trabalho': 12}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.9% de 3691 dias comparados
AUTORIDADE dos que divergem: 100 dentro da faixa piso..teto (indecidivel sem DNA), 11 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 110 com contagem impar no conjunto do dia (falta OU sobra batida), 1 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    17 dia-colab      37.6 h    8 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     36 dia-colab     151.5 h   26 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA       97 dia-colab     523.7 h   65 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        150   <- tem de ser igual a soma das classes (150)
AUTORIDADE colabs com divergencia: 92
CSV_POR_DONO {'BATIDA': 97, 'ESTRUTURA': 17, 'CADASTRO': 36} TOTAL 150
CSV_PARIDADE {('IMPAR', 'BATIDA'): 83, ('par', 'ESTRUTURA'): 16, ('IMPAR', 'ESTRUTURA'): 1, ('IMPAR', 'CADASTRO'): 27, ('par', 'CADASTRO'): 9, ('par', 'BATIDA'): 14}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 2|202|2026-11-26|ESTRUTURA|481|529|541|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|218|2026-11-21|ESTRUTURA|98|0|0|-98|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|218|2026-11-30|ESTRUTURA|91|0|0|-91|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|218|2026-12-01|ESTRUTURA|421|381|632|-40|diverge_10_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=6
ESTRUTURA 2|252|2026-11-23|ESTRUTURA|552|599|612|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-24|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-25|ESTRUTURA|549|594|609|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-26|ESTRUTURA|551|598|612|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-27|ESTRUTURA|550|595|610|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-01|ESTRUTURA|553|601|614|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-03|ESTRUTURA|554|599|614|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-12-04|ESTRUTURA|552|598|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|272|2026-12-03|ESTRUTURA|252|0|0|-252|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|348|2026-11-21|ESTRUTURA|750|694|694|-56|diverge_10_60|par|2|folga |n_batidas=2
ESTRUTURA 2|516|2026-11-29|ESTRUTURA|667|245|245|-422|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 2|601|2026-11-22|ESTRUTURA|576|0|0|-576|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 4|857|2026-11-28|ESTRUTURA|303|0|0|-303|e6_zero_esp_trabalho|par|1|trabalhou |n_batidas=0
FIM_LISTA
E6_COLABS_DIVERGENTES 92
FIM_SONDA
rc_sombra=0
```

## 06/12 13:39 · sessao ecec569ad46a · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**Bloqueia 1 — falta rodar P1 na pista.** Corrigi a âncora de `regenerar_perde_o_dia` no teste. O mutante continua trocando `hoje=hoje` por `hoje=timezone.localdate()` na chamada final da regeneração. A quebra de linha fixa a indentação e evita que o padrão também case com a chamada interna do outbox. [Âncora corrigida](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/colaboradores/tests/test_feriado_matriz_p1.py:61) · [Chamada do outbox](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/ponto/portas/celula.py:402) · [Chamada final](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/ponto/portas/celula.py:448) [nao verificado]

- **Antes**, reproduzi em memória o `RuntimeError` do anexo. A âncora casava duas vezes e o executor exigia uma. **Depois**, os dois testes R6 passaram em memória, com dublês de CLI, relógio e persistência. Na regeneração real, o mutante fez D+1 entrar em `despachados` e acionou a asserção `MORDE:`. [Evidência no relatório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:12) [nao verificado]
- **Execução normal.** O isolado e o módulo inteiro pararam no mesmo erro de importação, `_FailedTest.test_feriado_matriz_p1`, por falta de `django.core`. A busca textual e por AST encontrou zero módulos vizinhos que importam `_mutante`. [Resultados](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:14)
- **Histórico.** O literal do anexo corresponde à chamada final da regeneração na cópia. A linha exata em `8274f718e^` segue [nao verificado]. [Registro](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-133441/app/r.md:6)

## 06/12 13:39 · sessao 195161b68a94 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: comprovar a lista de PKs e rubricas com o delta do motor na mesma sombra | onde: app/docs/PROMPTS.md:3579  
leis lidas: L-085 (`app/docs/LEIS.md:117`), L-092 (`app/docs/LEIS.md:125`), L-097 (`app/docs/LEIS.md:115`), L-099 (`app/docs/LEIS.md:122`), L-113 (`app/docs/LEIS.md:155`), RAMO2-LEI-A (`app/docs/CORTES.md:657`), CINCO (`app/docs/PROMPTS.md:3462`), HERANCA-PELO-CINCO (`app/docs/PROMPTS.md:3579`), DINHEIRO (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15`).

### 1. Onde mora a cura

**A herança já está no código da cópia.** O `RELATO` registra o pouso da `RAMO2-HERANCA-VAO` na `main` pelo merge `54f9b267e`, em 04/12 às 20:25. A cópia de pouso registrada é `/home/ronald/wt-pouso-ramo2-193120`, commit `a2df72fdf`. Para a `FERIADO-L097-HERANCA-D1`, o resumo do `resto_c1` registra **delta de produção zero, com prova e frota pendentes naquela etapa**. A cópia não contém `.git` nem os arquivos de `dossie_c1` e `resto_c1`. A ancestralidade do hash informado e uma wt ou commit separado da D1 ficam [nao verificado]. `app/docs/RELATO.md:9` `app/docs/RELATO.md:415` `app/docs/RELATO.md:417` `app/docs/RELATO.md:21494` `app/docs/RELATO.md:21535`

No motor, `calcular_mes` resolve `data_jornada` pela herança e pelas exceções de cobertura e virada de vínculo. Usa esse dia para julgar a folga do par, calcular o período e aplicar a guarda da L-097. A partição da folga também lê o dia publicado antes de classificar a rubrica. O teste da D1 fixa o caso de vão de 5 h, D de folga comum, D+1 feriado e zero HE100-feriado sem autorização. `app/ponto/motor_calculo_v2.py:2660` `app/ponto/motor_calculo_v2.py:2729` `app/ponto/motor_calculo_v2.py:1643` `app/ponto/calculador/regras.py:398` `app/ponto/tests/test_feriado_um_juiz_porta.py:1253`

As **1.552 linhas** são `FechamentoMensal` gravado × motor carregado na rodada. O cabeçalho identifica o hash do **script**, e o wrapper usa a árvore padrão ou o override `SONDA_ARVORE`. O hash do motor executado fica [nao verificado]. Se a rodada usou a `main` documentada no `RELATO`, ela já incluía a herança. Em qualquer caso, o anexo contém uma única execução e o delta antes × depois da cura fica [nao verificado]. `s.out:1` `s.out:1747` `script.py:40` `script.py:51` `bin/sonda_leitura.sh:216` `bin/sonda_leitura.sh:232` `app/docs/RELATO.md:21535`

### 2. Linhas por causa e dono

**HERANCA — nenhum PK confirmado pelo anexo.** A sonda imprime totais mensais. Para casar qualquer um dos dois predicados, faltam o dia D, sua classe, o feriado de D ou D+1, o par e seu dia atribuído e, para a cauda, o vão desde a saída anterior. O dono L-099 também depende de insumos do dia, como vínculo, folga definida, batidas e Cadastro × Realidade. A classificação nominal fica [nao verificado]. `script.py:57` `script.py:70` `app/docs/PROMPTS.md:3579` `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/management/commands/e6_oraculo.py:113`

**Outra causa ou causa em aberto — triagem das diferenças numéricas de HE100-feriado.** São 15 PKs em outubro. Cada célula abaixo mostra `gravado → hoje`. O código pode mover as três rubricas juntas ao somar a dobra de uma folga em feriado. Há registro no código do PK **784** como folga em feriado trabalhado com 5,03 h. A causa de cada diferença mensal desta rodada fica [nao verificado]. `app/ponto/services/fechamento.py:1184` `app/ponto/services/fechamento.py:1195` `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:13` `s.out:578`

| Comp. | Empresa | PK | `horas_extras_100_feriado` | `horas_extras` | `horas_extras_100` | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 10/2026 | 2 | 191 | 8.00 → 7.0 | 8.00 → 7.0 | 8.00 → 7.0 | `s.out:30–32` |
| 10/2026 | 2 | 203 | 0.00 → 7.08 | 0.00 → 7.08 | 0.00 → 7.08 | `s.out:43–45` |
| 10/2026 | 2 | 242 | 0.00 → 6.85 | 0.00 → 6.85 | 0.00 → 6.85 | `s.out:65–67` |
| 10/2026 | 2 | 263 | 7.00 → 6.0 | 11.37 → 10.37 | 7.37 → 6.37 | `s.out:76–78` |
| 10/2026 | 2 | 309 | 0.00 → 7.16 | 0.00 → 7.16 | 0.00 → 7.16 | `s.out:101–103` |
| 10/2026 | 2 | 382 | 7.18 → 6.99 | 7.53 → 7.34 | 7.18 → 6.99 | `s.out:141–144` |
| 10/2026 | 2 | 476 | 0.00 → 7.4 | 0.00 → 7.4 | 0.00 → 7.4 | `s.out:326–328` |
| 10/2026 | 2 | 617 | 0.00 → 7.01 | 0.00 → 7.01 | 0.00 → 7.01 | `s.out:455–457` |
| 10/2026 | 2 | 784 | 0.00 → 5.03 | 0.00 → 5.03 | 0.00 → 5.03 | `s.out:578–580` |
| 10/2026 | 2 | 864 | 0.00 → 7.48 | 0.00 → 7.48 | 0.00 → 7.48 | `s.out:680–683` |
| 10/2026 | 2 | 941 | 7.64 → 6.64 | 7.64 → 6.64 | 7.64 → 6.64 | `s.out:909–911` |
| 10/2026 | 2 | 944 | 0.00 → 7.04 | 0.00 → 7.04 | 0.00 → 7.04 | `s.out:912–914` |
| 10/2026 | 2 | 951 | 0.00 → 7.35 | 0.00 → 7.35 | 0.00 → 7.35 | `s.out:921–923` |
| 10/2026 | 3 | 82 | 7.88 → 6.71 | 9.38 → 8.21 | 7.88 → 6.71 | `s.out:1121–1123` |
| 10/2026 | 3 | 87 | 6.24 → 6.04 | 6.24 → 6.04 | 6.24 → 6.04 | `s.out:1128–1130` |

**ESTRUTURA — diferença observável de universo.** São 47 combinações de empresa, PK e competência com um lado `AUSENTE`, gerando 24 linhas cada, **1.128 ao todo**. A sonda emite todas as rubricas quando falta o registro de um lado, inclusive HE100-feriado `0.00 → AUSENTE` e `AUSENTE → 0.0`. O motivo da entrada ou saída de cada PK e seu dono formal L-099 ficam [nao verificado]. Em novembro, as 40 diferenças entre dois valores presentes são de `turnos_abertos`. `script.py:57–73` `s.out:104–127` `s.out:942–965` `s.out:1371–1543` `s.out:1568–1650` `s.out:1675–1722` `app/ponto/management/commands/e6_oraculo.py:98–110`

### 3. `exportada=0` em 10/2026

**É o resultado esperado, sem evidência de furo da sonda.** A flag imprime `competencia_entregue(empresa_id, mes, ano)`. O juiz procura o `ExportacaoDominio` vigente e não invalidado dessa tripla. O corte GUARDA-10-B registra outubro como pago à mão, sem TXT, e retirou `(10, 2026)` da `GUARDA_COMPETENCIA`. A guarda de recálculo exige **entrada na guarda e exportação vigente**. A flag por si só é informativa e a sonda continua em leitura. O estado atual de produção fica [nao verificado]. `s.out:3–1322` `script.py:34–53` `app/folha/export.py:661–699` `app/folha/models.py:192–225` `app/ponto/services/fechamento.py:38–52` `app/ponto/services/fechamento.py:1826–1838` `app/docs/PROMPTS.md:2967`

### 4. Comando para medir na sombra existente

A interface da casa é `SONDA_ARVORE="$CURA_APP" bin/sonda_leitura.sh --sombra "$SONDA"`. O wrapper regrava o env do leitor, cria uma cópia temporária, reafirma grants e acrescenta uma linha à trilha. Com a restrição de escrita, a invocação abaixo usa a credencial e a rede **já provisionadas**, monta o código somente para leitura e passa o mesmo `script.py` por stdin. A execução e a disponibilidade dessas precondições ficam [nao verificado]. `bin/sonda_leitura.sh:93–104` `bin/sonda_leitura.sh:115–164` `bin/sonda_leitura.sh:216–250` `app/config/settings/sombra.py:29–60` `app/config/settings/saas.py:119–166` `script.py:22–29`

```bash
SONDA="$PWD/logs/FERIADO-L097-HERANCA-D1/sonda_frota_c1/script.py"

medir() {
  docker run --rm -i --pull=never --read-only --log-driver=none \
    --cpuset-cpus 4-7 --network sonda_leitura \
    --env-file "$PWD/logs/.env_leitor" \
    -e POSTGRES_USER=leitor -e POSTGRES_DB=sombra -e TZ=America/Sao_Paulo \
    -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
    --mount "type=bind,source=$1,target=/app,readonly" \
    -w /app saas-hasner-core:latest python -B -c '
from django.conf import settings
from django.core.management import execute_from_command_line

settings.LOGGING_CONFIG = None
execute_from_command_line([
    "manage.py", "tenant_command", "shell", "--schema=juliani",
    "--command", "exec(__import__(\"sys\").stdin.read())",
])
' < "$SONDA"
}

antes=$(medir "$BASE_APP") && depois=$(medir "$CURA_APP")
```

Para medir a **RAMO2 histórica**, `BASE_APP` é o `app/` de uma árvore existente no primeiro pai documentado do pouso, `175155eb8`, e `CURA_APP` é o `app/` da cópia certificada em `a2df72fdf`. Para medir um delta **adicional da D1**, é preciso uma árvore candidata sobre a mesma base. O `resto_c1` reporta delta de produção zero e essa candidata fica [nao verificado]. Compare `hoje` pela chave `(comp, empresa_id, colaborador_pk, rubrica)`, na união das duas saídas e com o mesmo gravado. Quando a chave aparece em só uma saída, o lado omitido vale `gravado`, pois a sonda omite igualdades. Cada execução captura seu próprio `agora`, então o anexo não comprova que duas rodadas têm o mesmo relógio de referência. `app/docs/RELATO.md:417` `app/docs/RELATO.md:21494` `app/docs/RELATO.md:21535` `app/docs/RELATO.md:21622` `script.py:31` `script.py:57–73`

## 06/12 13:36 · sessao 90bb488e7f58 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code roda Rescisao e Contrato na pista e encaminha ao opus | onde: folha/tests/test_rescisao.py:7  
leis lidas: L-126 (`docs/LEIS.md:147`), L-073 (`docs/LEIS.md:100`), CODEX-FAZ-TUDO-2811-1735 (`docs/PROMPTS.md:3258`), WRAPPER-JA-2811-1840 (`docs/PROMPTS.md:3265`)

**M8 corrigido e passando.** A c10 passou a enviar `para_apuracao=True`. No M8, só `turno_aberto=True` preenche `datas_turno_aberto` e leva `folha_manda` a chamar o dublê de `turno_aberto_de`. O dublê rejeitava a palavra-chave com `TypeError`. O calendário convertia a falha em oferta `None` e a tarefa publicava `('nao_sei', None, None)`. Retirar só a palavra-chave em memória fez a c10 original passar. O diff completo com `5f90d9407` está [nao verificado]. [Caminho completo e referências em r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:5)

O dublê agora exige `para_apuracao=True` e continua verificando o instante e o dia civil. A asserção original segue intacta. No caminho real, `turno_aberto_de` chega a `turno_aberto_vivo`, que consulta `expiracao_da_aberta`. O M8 intercepta essa chamada no dublê. [Dublê:88](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/chamados/tests/e3_lu3_apoio.py:88) · [M8:788](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/chamados/tests/test_e3_degrau_dono_e_porta.py:788) · [Cadeia do juiz](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:8)

- **RED e verde.** Com `timezone.now` congelado em 10/11 e 06/12, houve zero leituras do relógio. Antes, o M8 falhou nos dois instantes com `('nao_sei', None, None) != ('admin', 'porta_acao', 'resolver_dia')`. Depois, passou nos dois instantes e nos 12 casos da classe. [Resultados:12](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:12) [nao verificado]
- **Mutantes.** Omitir `para_apuracao=True` ou trocar `True` por `False` na chamada de produção fez cada mutante falhar na asserção original do M8. [Chamada:450](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/relatorios/cartao_pela_celula.py:450)
- **Rescisão e contrato.** `test_rescisao.py` parou na importação de `django.conf` e `test_contract_juiz_expiracao.py` na de `django.test`. As falhas individuais no executor Django estão [nao verificado]. Os dois casos AST do contrato passaram na execução auxiliar com `unittest` e varredura restrita aos arquivos autorizados. O módulo inteiro de chamados teve um erro por falta de `django.utils`, em `test_consulta_default_preserva_em_lote_e_agora_atual`. [Resultados:14](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-133209/app/r.md:14)

## 06/12 13:31 · sessao 2edea011adbc · REMEDE-R1-0612 · sonda · origem=Code

RESUMO: achado | proximo: repassar a saida integral | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 2 e 8 (CLAUDE.md:14 e CLAUDE.md:29), L-002 (app/docs/LEIS.md:60), L-084 (app/docs/LEIS.md:116), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154), papel sonda (.claude/skills/codex-e-agentes/SKILL.md:16)

O único `rc_sombra` no anexo é `0`. O achado registrado é de 37 dias-colab `ESTRUTURA`. A transcrição abaixo reproduz o anexo da REMEDE-R1-0612, competência 11/2026, com carimbo informado de 06/12 06:04. A execução, o carimbo e os valores têm como fonte o anexo fornecido [nao verificado] de forma independente.

```text
sonda_leitura: script.py [610485ed8a793071] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 9397, 'dias_comparados': 7795, 'bate_ate_10min': 7440, 'dia_batida_impar': 398, 'diverge_acima_60': 270, 'dono_BATIDA': 245, 'impar_que_DIVERGE': 254, 'impar_no_conjunto_do_dia': 249, 'impar_dentro_da_faixa': 216, 'dia_isento_ou_ausencia': 1758, 'e6_zero_esp_trabalho': 23, 'dono_CADASTRO': 73, 'esp_zero_e6_trabalho': 41, 'impar_FORA_da_faixa': 38, 'dia_sem_trabalho_ambos': 146, 'impar_que_BATE': 144, 'dono_ESTRUTURA': 37, 'esp_desconta_janela_declarada': 279, 'diverge_10_60': 21, 'impar_SO_POR_CORTE_do_oraculo': 5}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.4% de 7795 dias comparados
AUTORIDADE dos que divergem: 216 dentro da faixa piso..teto (indecidivel sem DNA), 38 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 249 com contagem impar no conjunto do dia (falta OU sobra batida), 5 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    37 dia-colab     165.1 h   22 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     73 dia-colab     284.3 h   33 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA      245 dia-colab    1339.7 h  124 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        355   <- tem de ser igual a soma das classes (355)
AUTORIDADE colabs com divergencia: 157
CSV_POR_DONO {'BATIDA': 245, 'CADASTRO': 73, 'ESTRUTURA': 37} TOTAL 355
CSV_PARIDADE {('IMPAR', 'BATIDA'): 200, ('par', 'CADASTRO'): 21, ('IMPAR', 'CADASTRO'): 52, ('par', 'ESTRUTURA'): 35, ('par', 'BATIDA'): 45, ('IMPAR', 'ESTRUTURA'): 2}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 4|37|2026-11-14|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|112|2026-10-21|ESTRUTURA|546|838|838|292|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|112|2026-10-22|ESTRUTURA|541|835|835|294|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|113|2026-10-30|ESTRUTURA|242|0|0|-242|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|113|2026-11-01|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|114|2026-11-08|ESTRUTURA|439|429|499|-10|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 3|114|2026-11-15|ESTRUTURA|499|440|499|-59|diverge_10_60|par|4|feriado |n_batidas=4
ESTRUTURA 3|130|2026-10-29|ESTRUTURA|335|672|730|337|diverge_acima_60|par|1|trabalhou |n_batidas=4
ESTRUTURA 2|200|2026-10-29|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-02|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-03|ESTRUTURA|420|598|720|178|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|220|2026-11-10|ESTRUTURA|337|430|486|93|diverge_acima_60|par|1|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-09|ESTRUTURA|551|597|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-10|ESTRUTURA|551|598|611|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-11|ESTRUTURA|550|598|611|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-13|ESTRUTURA|551|597|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-17|ESTRUTURA|553|598|612|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-18|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-19|ESTRUTURA|554|599|613|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|296|2026-11-02|ESTRUTURA|345|0|0|-345|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 2|302|2026-11-20|ESTRUTURA|296|0|0|-296|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|334|2026-11-17|ESTRUTURA|300|682|805|382|diverge_acima_60|par|4|em_aberto |n_batidas=4
ESTRUTURA 2|382|2026-11-10|ESTRUTURA|418|0|0|-418|e6_zero_esp_trabalho|par|3|trabalhou |n_batidas=0
ESTRUTURA 2|382|2026-11-11|ESTRUTURA|437|854|949|417|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|516|2026-10-23|ESTRUTURA|361|0|0|-361|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|727|2026-11-10|ESTRUTURA|307|0|0|-307|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|841|2026-11-16|ESTRUTURA|178|0|0|-178|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|874|2026-10-22|ESTRUTURA|667|383|383|-284|diverge_acima_60|par|3|trabalhou |n_batidas=2
ESTRUTURA 2|884|2026-11-08|ESTRUTURA|679|699|739|20|diverge_10_60|par|4|rejeitado |n_batidas=4
ESTRUTURA 3|909|2026-11-11|ESTRUTURA|831|245|374|-586|diverge_acima_60/FORA|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-10-29|ESTRUTURA|577|402|478|-175|diverge_acima_60|par|3|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-11-01|ESTRUTURA|1382|68|68|-1314|diverge_acima_60|par|4|trabalhou |n_batidas=2
ESTRUTURA 2|922|2026-11-02|ESTRUTURA|419|282|479|-137|diverge_acima_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|935|2026-11-18|ESTRUTURA|720|160|160|-560|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|996|2026-10-28|ESTRUTURA|0|580|580|580|esp_zero_e6_trabalho|par|1|folga |n_batidas=2
ESTRUTURA 3|996|2026-11-10|ESTRUTURA|443|1026|1116|583|diverge_acima_60|par|5|em_aberto |n_batidas=6
ESTRUTURA 2|1010|2026-11-05|ESTRUTURA|982|687|747|-295|diverge_acima_60|par|3|trabalhou |n_batidas=4
FIM_LISTA
E6_COLABS_DIVERGENTES 157
FIM_SONDA
rc_sombra=0
```

## 06/12 13:29 · sessao faf0c4f5e5ed · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar o RED-CERTO com Django e encaminhar ao opus | onde: app/manage.py:11  
leis lidas: L-061, L-085, L-088, L-092, L-099, L-124, L-126, L-129 e L-130 (`app/docs/LEIS.md:95,117,120,125,122,145,147,149,151`) | corte A-TELA (`app/docs/CORTES.md:649`) | RED-CERTO (`app/docs/PROMPTS.md:3258,3265,3578`)

Implementei a cura na cópia. O juiz existente acusa `FURO_PARCIAL` quando o turno encerrou, há batida sem par, as lâmpadas estão acesas e o realizado fica abaixo do previsto. O cartório grava `batida_sem_par` na ata, passa o marco ao escritor de `batida_ausente` e repassa após o carimbo. A pergunta usa os motivos existentes `orfao_14h` para pedir saída e `saida_sem_entrada` para pedir entrada. A identidade continua na porta `PerguntaDisputa.abrir`, por colaborador, motivo e dia do turno. **Single Writer Principle.** `app/ponto/supra_juiz.py:482`, `app/ponto/services/cartorio.py:1587,2034`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/chamados/services/disputa_emissao.py:1203`, `app/chamados/models.py:3273`.

**RED-CERTO.** Na base, o teste sem banco falhou porque o classificador devolveu `None` para `FURO_PARCIAL`. Na cópia, passaram **39 testes sem banco**, incluindo cinco da obra e os vizinhos de turno, sobras, repasse e app. A suíte ORM parou ao importar Django. O RED de ponta a ponta pelo motivo exato «nenhuma pergunta nasceu» e a confirmação do gravado exportado ficam **[nao verificado]**. `app/ponto/tests/test_atela_pergunta_sem_par.py:30`, `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:87,161`, `app/ponto/tests/test_os6_turno_aberto_saida.py:92`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:38`, `app/chamados/tests/test_e1_fila_v2_2_trava.py:206`, `app/chamados/tests/test_e3_pendentes_app.py:118`, `app/manage.py:11`.

| RED | Mutante |
|---|---|
| 3 | Apagar o `out.append` em `app/ponto/supra_juiz.py:485` fez voltar o `None`. Suprimir o repasse do marco em `app/ponto/management/commands/detectar_ausencias.py:783` deve devolver zero perguntas no ORM [nao verificado]. |
| 4 | Desativar o ramo de marco apagado em `app/ponto/supra_juiz.py:434` fez sumir o protesto tipado. |
| 5 | Ignorar o marco no lastro em `app/ponto/services/lastro.py:179` devolveu `None` para o marco ainda aberto. Retirar o dedup do repasse ou a recusa `premissa_regularizada` são os mutantes ORM [nao verificado]. `app/chamados/services/disputa_emissao.py:848`, `app/chamados/models.py:1416`. |
| 6 | Retirar as guardas de turno encerrado, dia cheio ou ausência aprovada produziu `FURO_PARCIAL` indevido. Aceitar sobra repetida como saída órfã também falhou. O controle de encaminhamento às espúrias está no ORM [nao verificado]. `app/ponto/supra_juiz.py:482`, `app/escala/orfa_classe.py:48`, `app/ponto/services/cartorio.py:1101`. |
| 7 | Contornar a guarda de competência entregue em `app/ponto/services/cartorio.py:1587` deve fazer aparecer o marco na ata exportada [nao verificado]. `app/ponto/tests/test_atela_pergunta_sem_par_orm.py:161`. |

**Arquivos tocados.** Além dos arquivos da cura e dos dois testes citados acima, a leitura do marco na ata e no lastro passa por `app/escala/orfa_classe.py:48`, `app/escala/services/leitor_celula.py:506`, `app/ponto/services/lastro.py:62` e `app/chamados/juizes.py:567,1053`.

**Quem lê.** A-TELA e gaveta consultam a pergunta datada. App e API publicam o questionário. Painel e fio leem o chamado e a pergunta vinculada. Folha lê protestos para retenção e perguntas para a prévia. Efeito nessas superfícies em produção [nao verificado]. `app/colaboradores/services/calendario.py:602`, `app/colaboradores/services/drawer.py:110`, `app/chamados/services/pergunta_no_app.py:70`, `app/api/views.py:1139`, `app/chamados/services/painel.py:96`, `app/chamados/services/fio.py:323`, `app/folha/export.py:1298`, `app/folha/previa.py:65`.

## 06/12 13:24 · sessao 6373ae987ebf · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: medir 10 e 11/2026 na sombra antes do pouso | onde: app/docs/PROMPTS.md:3579
leis lidas: LEI-AKITA 2, 8 e 9 (`CLAUDE.md:14–16`, `:29–32`), DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval HERANCA-PELO-CINCO-0612-1315 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

```python
import logging
from decimal import Decimal

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from ponto.management.commands.recalcular_fechamento import RUBRICAS
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

ano = 2026
rubrica_feriado = "horas_extras_100_feriado"
rubricas = (rubrica_feriado, *(r for r in RUBRICAS if r != rubrica_feriado))
ausente = "AUSENTE"
pares_medidos = total_linhas = 0
exportadas_ignoradas = []
nivel_log = logging.root.manager.disable

with transaction.atomic():
    try:
        if not getattr(settings, "HASNER_SOMBRA", False) or connection.schema_name != "juliani":
            raise SystemExit("FIM_SONDA status=erro motivo=ambiente_fora_da_sombra_juliani")

        logging.disable(logging.CRITICAL)
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        agora = timezone.now()
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))

        for mes in (10, 11):
            competencia = f"{mes:02d}/{ano}"
            for empresa_id in empresas:
                if competencia_entregue(empresa_id, mes, ano):
                    exportadas_ignoradas.append(f"{competencia}@{empresa_id}")
                    continue

                mensais = FechamentoMensal.objects.filter(
                    mes=mes, ano=ano, colaborador__empresa_id=empresa_id,
                ).order_by()
                gravados = {
                    pk: dict(zip(rubricas, valores))
                    for pk, *valores in mensais.values_list("colaborador_id", *rubricas)
                }
                if not gravados and not universo_da_competencia(mes, ano, empresa_id).exists():
                    continue

                motor = recalcular_fechamento_mes(
                    mes, ano, empresa_id,
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                pares_medidos += 1
                contagem = dict.fromkeys(rubricas, 0)
                for pk in sorted(gravados.keys() | motor.keys()):
                    linha_gravada = gravados.get(pk)
                    linha_motor = motor.get(pk)
                    for rubrica in rubricas:
                        gravado = ausente if linha_gravada is None else linha_gravada[rubrica]
                        hoje = ausente if linha_motor is None else linha_motor[rubrica]
                        if isinstance(gravado, Decimal) and isinstance(hoje, float):
                            hoje = Decimal(str(hoje))
                        if gravado == hoje:
                            continue

                        contagem[rubrica] += 1
                        total_linhas += 1
                        print(
                            f"LINHA comp={competencia} empresa_id={empresa_id} "
                            f"colaborador_pk={pk} rubrica={rubrica} "
                            f"gravado={gravado if gravado is not None else 'NULL'} "
                            f"hoje={hoje if hoje is not None else 'NULL'}"
                        )

                for rubrica, quantidade in contagem.items():
                    print(
                        f"CONTA comp={competencia} empresa_id={empresa_id} "
                        f"rubrica={rubrica} linhas={quantidade}"
                    )
    finally:
        transaction.set_rollback(True)
        logging.disable(nivel_log)

print(
    f"FIM_SONDA status=ok pares_medidos={pares_medidos} linhas={total_linhas} "
    f"exportadas_ignoradas={','.join(exportadas_ignoradas) or '-'}"
)
```

- **Retorno real.** `recalcular_fechamento_mes` preenche `leitura[colab.pk]` e, com `somente_leitura=True`, retorna esse mapa. Na chamada acima, cada valor é um dicionário `{campo: valor}` montado a partir de `CAMPOS`. `RUBRICAS` reutiliza essa lista e retira `mes` e `ano`. `app/ponto/services/fechamento.py:1351–1357`, `:1554–1557`, `:2056–2060`; `app/ponto/management/commands/recalcular_fechamento.py:32–54`.
- **Escopo e contagem.** A sonda consulta `competencia_entregue` antes de carregar o gravado ou chamar o motor. Para cada empresa e competência elegível, compara a união dos PKs do gravado e do retorno do motor, que usa `universo_da_competencia` e a janela da empresa. `AUSENTE` indica falta da linha no respectivo lado. `NULL` indica campo nulo numa linha existente. Cada `CONTA` soma as `LINHA` da mesma empresa, competência e rubrica, inclusive quando a contagem é zero. A 09 fica fora do laço. `app/folha/export.py:661–699`; `app/ponto/services/fechamento.py:38–51`, `:550–565`, `:716–723`, `:824–831`, `:1328–1339`; `app/ponto/models.py:484–488`.
- **Atribuição à regra.** Com o gravado e o motor de hoje, a sonda entrega o diff total. O motor publica o dia herdado por par no resultado intermediário, e o retorno do recálculo contém os valores mensais. Mesmo quando o motor encontra o caso D/D+1, a ocorrência por si só não demonstra a causa do delta mensal. Isolar esse efeito exigiria duas apurações dos mesmos insumos, com a regra como única diferença. A atribuição dos deltas desta frota fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2738–2745`, `:3011–3015`; `app/ponto/services/fechamento.py:2056–2060`; `app/ponto/services/diff_frota.py:7–12`.
- **Envelope.** A chamada prevista é `bin/sonda_leitura.sh --sombra <arquivo.py>`, com `SONDA_ARVORE=<cópia>/app` para selecionar esta árvore. O envelope usa o schema `juliani`, monta a árvore em leitura e tem escritas próprias de credencial, temporário e trilha. As leituras e comparações do Python ficam na transação, e `FIM_SONDA status=ok` sai depois do rollback. Execução na sombra, PKs, valores e contagens reais [nao verificado]. `bin/sonda_leitura.sh:84–95`, `:115–143`, `:216–240`, `:245–250`; `app/chamados/management/commands/medir_ramo_slot_celula.py:264–268`.

## 06/12 13:19 · sessao 754deb9d6991 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado | proximo: medir 11 e 12 na sombra já carimbada e registrar a diferença entre a data citada no R1 e a data usada pelo placar | onde: app/docs/RELATO.md:1244  
leis lidas: LEI-AKITA 2, 8 e 9 (CLAUDE.md:14–16,29–32), L-099, L-114 e L-123 (app/docs/LEIS.md:122,154,144).

### 1. Método do aval

O aval de 06/12 repete o método de 24/11 **uma execução real do `e6_oraculo` por competência**, com tabela e CSV do mesmo julgamento. ESTRUTURA + CADASTRO + BATIDA somam o total de divergências. O aval original pediu as comps 10 e 11. O novo pede 11 e 12 parcial. `aval_remede_r1_0612_1320.txt:1`, `app/docs/PROMPTS.md:2874`, `app/core/placar_estrutural.py:133`.

Os dois anexos cumprem o método. Cada um chama `call_command('e6_oraculo', ...)` uma vez e agrupa o CSV pela coluna `dono_da_divergencia` já preenchida pelo comando. A sonda lê o julgamento sem criar leitor próprio de dia, hora ou dono. A lista de ESTRUTURA traz os dias, e a atribuição de cada dia à obra dona fica para a leitura posterior, como no precedente de 04/12. `script_c11.py:8–26`, `script_c12.py:8–26`, `app/ponto/management/commands/e6_oraculo.py:378–404,425–451`, `app/docs/RELATO.md:1235,1244`.

### 2. Competência parcial

O comando aceita `mes=12, ano=2026` em curso. Para empresas com corte 21, a janela nominal é **21/11 a 20/12**. Em 06/12 o E6 pode comparar **de 21/11 até 06/12 inclusive**, pois chama o espelho no modo cujo teto é `hoje`. O laço percorre até o fim nominal, mas as **14 datas futuras**, de 07/12 a 20/12 nesse corte, só entram em `dia_sem_linha_no_espelho`. **Zero divergências por dia futuro.** O corte efetivo por empresa e a presença de fechamentos da comp 12 na sombra estão [nao verificado]. `app/ponto/janelas.py:22–33,48–69`, `app/ponto/management/commands/e6_oraculo.py:276–280,296–338`, `app/ponto/services/espelho.py:1237–1238,1272–1279,1300–1305`.

A janela parcial permite o PRONTO. Os totais de 06/12 e a lista de dias ESTRUTURA com obra dona estão [nao verificado]. `aval_remede_r1_0612_1320.txt:1`, `app/ponto/management/commands/e6_oraculo.py:425–451`.

### 3. Envelope e portão

O envelope chama `sonda_leitura.sh --sombra`. A rota usa `sombra_db/sombra` com a role `leitor`, e os anexos marcam rollback no `finally`. A preparação sobe ou ajusta o Postgres de ensaio, sem restaurar o dump ou acessar o banco de prod. Credencial, grants, trilha e CSV temporário ficam fora do rollback. `envelope.sh:3–4`, `script_c11.py:6–12`, `script_c12.py:6–12`, `bin/sonda_leitura.sh:38–45,93–108,115–164,235–251`, `bin/sombra_db.sh:86–109`.

A sonda não toma a trava da sombra. O portão do deploy chama `sombra.sh --conferir`, que lê **`.sombra_stamp`**, exige dia atual e status `OK` e consulta `juliani.django_migrations` na sombra. `logs/fim/sombra.sh.-.<dia>` segue o formato do carimbo do cron. O estado do carimbo de hoje e da fila de pousos está [nao verificado]. O envelope imprime o retorno da sonda em `rc_sombra`, mas seu próprio retorno é o do `echo`. `bin/deploy.sh:132–149`, `bin/sombra.sh:81–83,542–565,568–595`, `bin/cron_run.sh:15–25`, `envelope.sh:4`.

### 4. Referência de 24/11

| Competência | Total | ESTRUTURA | CADASTRO | BATIDA | Fonte |
|---|---:|---:|---:|---:|---|
| 10/2026 | 318 | 26 | 75 | 217 | `app/docs/BACKLOG.md:835` |
| 11/2026 | 391 | 37 | 79 | 275 | `app/docs/BACKLOG.md:835` |

A comparação direta com a rodada do aval é a da comp 11. Para 12/2026 em 24/11, a referência está [nao verificado]. `app/docs/BACKLOG.md:835`, `aval_remede_r1_0612_1320.txt:1`.

### 5. Placar e registro do achado

A frase **“termometro em dia”** sai de `veredito()` e é publicada no `ESTADO.md` por `bin/gerar_estado.py`. As ocorrências históricas no RELATO arquivado citam 09/10. O texto e a prova do R1 na cópia citam **24/11/2026**, 12 dias antes do aval. Já o campo `medido em` usa a maior data encontrada no nome dos arquivos da fonte declarada. O RELATO registra uma medição de **04/12/2026** nessa fonte, dois dias antes do aval. `app/core/placar_estrutural.py:126–135,682–697`, `bin/gerar_estado.py:32–58,79–85,106–121,419–422`, `app/docs/RELATO-ARQUIVO.md:41090–41092`, `app/docs/RELATO.md:1244`.

Com `medido em 24/11`, o código daria **AMARELO**, pois vence a partir de sete dias. O achado comprovado é que o texto do R1 ainda cita 24/11 enquanto o RELATO registra 04/12 na fonte usada para a data. A saída publicada em 06/12 está [nao verificado]. O registro cabe no **RELATO de 06/12**, junto ao resultado do REMEDE-R1-0612, seguindo o precedente de `app/docs/RELATO.md:1244`. `app/core/placar_estrutural.py:64,133–135,660–697`, `app/docs/RELATO.md:401–402,1244`.

## 06/12 13:10 · sessao 8d8f739b6e94 · CURA-DE-FASE-NO-OP-APOS-FALHA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO com Django e PostgreSQL de teste, depois opus verificar | onde: app/escala/tests/test_cura_de_fase_virada_data.py:155  
leis lidas: L-001, L-002, L-007, L-020, L-021, L-092, L-099, L-112, L-113, L-117, L-123, L-126 e L-128 (`app/docs/LEIS.md:59,60,65,71,72,122,125,138,144,147,150,155,157`), LEI-AKITA 7 e P13 (`CLAUDE.md:26,126,131`), RED-CERTO (`app/docs/PROMPTS.md:3224,3225,3258,3265`).

**Arquivos tocados**

- [app/colaboradores/services/vinculo.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/colaboradores/services/vinculo.py:330) — a falha da regeneração retroativa sai pelo `atomic` externo e desfaz o segmento. O censo usa a saída `RECUSADO` existente. `app/colaboradores/services/vinculo.py:170`, `app/ponto/management/commands/censo_fase_12x36.py:425`.
- [app/ponto/tests/test_cadastro_futuro_c3.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/ponto/tests/test_cadastro_futuro_c3.py:128) — RED antes da reescrita. Na base e no mutante, caiu na asserção com `Escala vinculada`, juíza `None` e uma chamada ao histórico. O recorte local sem banco passou com **108 testes**. `app/ponto/tests/test_cadastro_futuro_c3.py:159`, `app/ponto/tests/test_cadastro_futuro_c5e.py:1`.
- [app/escala/tests/test_cura_de_fase_virada_data.py](/home/ronald/wt-codex-cura-de-fase-no-op-apos-falha-130422/app/escala/tests/test_cura_de_fase_virada_data.py:155) — injeta a falha após a reescrita real e exige rollback de vínculos, células, carimbos, eventos e trilhas. A mesma lista deve aplicar na retomada e dar `NO_OP` sem chamar o executor na repetição seguinte. O ambiente falhou no import de `django.contrib`. Execução ORM na base, na cura e no mutante [nao verificado]. `app/escala/tests/test_cura_de_fase_virada_data.py:26,175,184,198,203,212`.

**Mutante.** Recolocar o `try/except Exception` em `app/colaboradores/services/vinculo.py:324–332`, com o handler da base `:334–335` que só registra o erro e segue. O RED sem banco caiu novamente em `app/ponto/tests/test_cadastro_futuro_c3.py:159`. No ORM, a asserção que deve cair exige `RECUSADO` em `app/escala/tests/test_cura_de_fase_virada_data.py:198` [nao verificado].

**Quem mais lê.** Os chamadores diretos do executor são o censo, a tela de vínculo, a troca pelo chat e a régua de defesa. A juíza consultada no `NO_OP` também alimenta o supra-juiz e o espelho. O vizinho citado em `alimentacao.py:269` é documentação da juíza. `app/ponto/management/commands/censo_fase_12x36.py:417,427`, `app/colaboradores/views.py:449`, `app/colaboradores/services/troca_pelo_chat.py:75`, `app/escala/regua_defesa.py:324`, `app/escala/servico_jornada.py:63`, `app/ponto/supra_juiz.py:174`, `app/ponto/services/espelho.py:272`, `app/escala/alimentacao.py:240,269`.

## 06/12 13:08 · sessao f11ebcf086c5 · FERIADO-L097-HERANCA-D1 · leitura · origem=Code

RESUMO: achado | proximo: certificar o RED vigente e medir a frota 10/11 na sombra | onde: app/ponto/tests/test_feriado_um_juiz_porta.py:1253
leis lidas: DINHEIRO 1–3 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–44`), L-085, L-086, L-092, L-097, L-110 e L-113 (`app/docs/LEIS.md:115–118`, `:125`, `:136`, `:155–156`), GUARDA_COMPETENCIA (`app/ponto/services/fechamento.py:38–51`), CINCO item 1 e aval de 06/12 (`app/docs/PROMPTS.md:3462`, `:3579`), RAMO2-LEI-A (`app/docs/CORTES.md:657`).

### 1. Confere do aval

**Nenhuma contradição com as leis vigentes consultadas.** CINCO item 1, L-085 e RAMO2-LEI-A atribuem o segundo par à jornada iniciada em D. A L-097 mantém a folga comum pendente sem autorização. A dobra de feriado segue o ciclo e o dia de início, conforme a emenda da L-086. A instrução anterior de pagar 4 h em D+1 está expressamente revogada pelo aval de 06/12. `app/docs/PROMPTS.md:3187`, `:3462`, `:3579`, `app/docs/LEIS.md:115–118`, `app/docs/CORTES.md:657`.

A L-113 permite o recálculo genérico fora da guarda e preserva a trilha e o TXT anterior. A L-092 segue protegendo a 09 na guarda. O aval desta obra exclui qualquer exportada e exige a lista por colaborador e rubrica antes do pouso. Esse prazo é condição expressa do aval, embora o rito geral do ESPELHO-ONLINE dispense a medição antecipada como portão. `app/docs/LEIS.md:125`, `:155–156`, `app/ponto/services/fechamento.py:38–51`, `app/docs/PROMPTS.md:3437`, `:3579`.

### 2. Motor e testes [nao verificado]

**Sim, pela leitura da cópia.** No cenário do RED, com vínculo único, escala certa, previsto zero, janela vigente e sem autorização, o vão de 5 h faz o segundo par herdar D. O laço usa D para consultar a folga e passa D à guarda. Como D é comum, a guarda zera as rubricas e registra **0 h HE100-feriado e duas pendências em D**, uma de **240 min às 18:00** e outra de **240 min às 03:00**. A partição também lê o dia publicado da jornada. `app/ponto/motor_calculo_v2.py:2660–2691`, `:2729–2745`, `:1620–1675`, `:3011–3014`, `app/ponto/calculador/regras.py:398–431`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1213–1257`.

- O **RED alvo** é teste comum, sem `expectedFailure` ou `skip`. Confere zero no `FechamentoMensal` e a lista exata das duas pendências do motor. O controle parcial confere a pendência das 18:00. O inverso, com D feriado, exige 8 h, zero pendência e ambos os pares em D. Os três são testes comuns. `app/ponto/tests/test_feriado_um_juiz_porta.py:1182–1211`, `:1240–1257`.
- A virada confirmada `12x36 → 6x1` tem teste comum que exige 4 h no feriado de D+1. O RAMO2 também tem teste comum de herança e rubrica para o vão de 5 h. A fronteira de **6 h exatas** tem teste próprio e ficou em outra fatia. `app/ponto/tests/test_feriado_um_juiz_porta.py:1280–1283`, `app/ponto/tests/test_ramo2_heranca_vao.py:123–149`, `:377–395`, `app/docs/PROMPTS.md:3481`.

**obra = so prova e frota.** O diff de produção necessário para este caso é zero. O `!` v2 tinha escopo literal para implementar as 4 h revogadas. Qualquer outra intervenção no motor exige `!` específico. O registro antigo de dois `xfail` ficou desatualizado. Faltam a certificação dos testes vigentes e o DIFF nominal antes do pouso. Execução dos testes e identidade Git do HEAD da cópia [nao verificado]. `CLAUDE.md:170–173`, `app/docs/PROMPTS.md:3187`, `:3579`, `app/docs/BACKLOG.md:2296`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1253–1257`, `:1280–1283`.

### 3. DINHEIRO

- **10/2026** saiu da guarda. O registro descreve pagamento manual sem TXT. Medir o DIFF pela L-113 e levar ao DP **pago × devido** por colaborador e rubrica. **11/2026 J.A.** é a competência corrente do recorte. A sonda registrada a encontrou aberta nas quatro empresas. A lista nominal da 11 faz parte do pronto. Estado atual de entrega por empresa e impacto desta obra [nao verificado]. `app/ponto/services/fechamento.py:38–51`, `app/docs/RELATO.md:1652`, `app/docs/BACKLOG.md:2123`, `:2296`.
- **Medida na sombra.** Usar o mesmo retrato e a janela de cada empresa, com a frota de `universo_da_competencia`. O comando real é `recalcular_fechamento --mes <mes> --ano 2026 --empresa <id> --apply`. Para medir, chamar na sombra a mesma função do comando e do botão, `recalcular_fechamento_mes(mes, 2026, empresa_id, somente_leitura=True, propagar_falha=True)`. O CLI sem `--apply` só fotografa o gravado. `app/ponto/management/commands/recalcular_fechamento.py:77–81`, `:110–132`, `app/ponto/views.py:1284`, `app/ponto/services/fechamento.py:626–650`, `:716–723`, `app/ponto/janelas.py:66–69`.
- **Entrega antes do pouso.** Publicar no RELATO a tabela completa por competência, empresa, `colNN` e rubrica, com **gravado, base reapurada, árvore candidata e deltas**. Incluir as rubricas canônicas, começando por `horas_extras_100_feriado`, e registrar linhas novas ou ausentes. Guardar o snapshot anterior por colaborador em `logs/FERIADO-L097-HERANCA-D1/reversao_antes.json` como caminho proposto. Para eventual aplicação autorizada, provar por hash a integridade das exportadas, inclusive a 09, e publicar a prova de frota depois. Lista, deltas, snapshot e hashes desta obra [nao verificado]. `app/ponto/services/diff_frota.py:7–12`, `:101–126`, `app/ponto/management/commands/recalcular_fechamento.py:32–71`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24`, `app/docs/PROMPTS.md:3579`.

## 06/12 13:08 · sessao ee45d8512ddb · INVENTARIO-GERADOR · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 06/12 13:06 · sessao 486cf826d69e · INVENTARIO-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: transcrever DESENHO, conferir sombra verde na sessao e pousar na vez | onde: app/docs/PROMPTS.md:3577  
leis lidas: app/docs/PROMPTS.md:3568,3569,3574,3575,3577 · .claude/skills/paradas-e-avais/SKILL.md:20 · .claude/skills/dinheiro-e-exportacao/SKILL.md:15 · app/docs/LEIS.md:155 · .claude/skills/codex-e-agentes/SKILL.md:28

### 1. Árvore e recibo da INV

**A árvore bate.** `git rev-parse 'cbd6437f9^{tree}'` na worktree indicada devolveu `991877187acce0ddec1036b0b188877d9460f543`, idêntica à do aval e à do APROVA c20. O aval estava na última linha na primeira leitura e segue na linha 3577 do PROMPTS vivo. `app/docs/PROMPTS.md:3577` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:1` · `/home/ronald/saas-hasner/.git/worktrees/wt-fila-inv-121050/HEAD:1`

A base comum é `30ed57d31`. Conferi o histórico até `55093e3de` e até `659cd8703`, o `main` vivo na última leitura. As mudanças desde a base ficaram em `app/docs/BACKLOG.md`, `app/docs/PROMPTS.md` e `app/docs/RELATO.md`. A INV muda `app/docs/FILA.md` e dez caminhos fora de `app/docs/`. A composição em memória do merge sobre `55093e3de` deu `85dea93e1d335263c061fb7e3a2882a311831c64`, com **zero diferenças fora de `app/docs/`** contra a árvore aprovada. O digest medido com o `main` como base bate com o recibo c20, `0ca0ee6ded14b96dfb2c1eefa961d17e8db5c4ce94cb9a45fbb38b412c4860ae`. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:2` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:4` · `bin/disjuntor.py:1203` · `bin/disjuntor.py:2243`

### 2. Linha que o B3 lê

Transcrição literal proposta da palavra do Ronald, testada no reconhecedor. Deve ficar em uma das **duas primeiras linhas úteis** do RELATO, abaixo de eventual faixa de censo. A frase `libera B3 ...` do aval precisa dessa forma para casar com o parser. `app/docs/PROMPTS.md:3577` · `bin/disjuntor.py:804` · `bin/disjuntor.py:2346` · `bin/hook_stop_fila1.py:473` · `bin/hook_stop_fila1.py:500`

```text
DESENHO INVENTARIO-GERADOR: lei=juiz unico pergunta=A arvore aprovada no laudo c20 pode pousar? Sim, somente arvore=991877187acce0ddec1036b0b188877d9460f543, aval LIBERA-INVENTARIO-0612-1305 app/docs/PROMPTS.md:3577 logs/INVENTARIO-GERADOR/final/laudo_c20.md:1
```

A sessão marca o `PAREI` da INV como `RESPONDIDA por LIBERA-INVENTARIO-0612-1305 (06/12 13:05): antes: PAREI: ! b3-INVENTARIO-GERADOR | espera Ronald`. A linha `DESENHO` fica disponível para o B3 consumir. O reconhecimento de `DESENHO` não reescreve o `PAREI` nem grava `arvore_solta`, então a sessão confere a restrição literal de árvore antes do commit. O marcador atual `b3-INVENTARIO-GERADOR` também fica fora do padrão que o rearme automático marca. `app/docs/RELATO.md:5` · `.claude/skills/paradas-e-avais/SKILL.md:47` · `bin/disjuntor.py:1671` · `bin/disjuntor.py:1882`

O commit de etiqueta prova o OID, mas `_tree_da_obra` devolveu `False` para a INV. O pai alcançável `b1578ee5d` tem a mesma árvore e não declara `OBRA:`. Isso afeta a prova de soltura automática, não a via `DESENHO` do aval. A função citada como `_aprovacao_que_solta` aparece no código vivo como `_candidata_solta`, e o c20 declara que `ERRO-BOBO` não cabe. `bin/disjuntor.py:1298` · `bin/disjuntor.py:1682` · `bin/disjuntor.py:1731` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:3` · `logs/INVENTARIO-GERADOR/final/laudo_c20.md:9`

### 3. O que medir logo após o pouso [nao verificado]

- **REGEN-09 c8** ganhou APROVADO, `APROVA-DIFF` e `ERRO-BOBO` durante a conferência. A árvore `1c33ed9c57354c6887a823eb7239d74425ec6063` já contém a INV. A recomposição em memória depois da INV manteve essa árvore fora de `app/docs/`. Com a INV como base, o delta próprio da REGEN tem sete arquivos e `--digest-guardado` devolve `guardado=nenhum`. O recibo `1533aeb4…` cobre o diff combinado que ainda incluía o `bin/` da INV. **O pouso isolado da INV preserva a equivalência da árvore aprovada da REGEN.** `logs/REGEN-09-PREVISTO-612-935/final/laudo_c8.md:3` · `logs/REGEN-09-PREVISTO-612-935/final/laudo_c8.md:8` · `app/docs/RELATO.md:407` · `bin/disjuntor.py:2243`
- **E4B** estava na c45, com REPROVA no último laudo final encontrado. **EXPIRAÇÃO c9** teve inteira vermelha. A soltura da c8 para `d55026ffb088` já havia envelhecido na recomposição sobre `30ed57d31`, antes da INV. Nessas duas voltas, nenhuma soltura aprovada foi encontrada para o pouso da INV fazer caducar. `logs/E4B-SCA-25-COBRANCA-INDEVIDA/final/laudo_c41.md:1` · `app/docs/RELATO.md:414` · `app/docs/RELATO.md:415` · `app/docs/RELATO.md:443`

Depois do pouso, releia os laudos e o topo do RELATO, liste o delta efetivo da INV e compare cada árvore aprovada com a árvore que a respectiva obra gravaria sobre a nova base. Diff vazio fora de docs preserva a equivalência da árvore. Se o novo delta tocar `bin/` ou `migrations/`, o digest precisa casar com o `APROVA-DIFF` daquela obra. `app/docs/PROMPTS.md:3577` · `bin/disjuntor.py:1203` · `bin/disjuntor.py:2223`

```bash
git diff-tree -r --no-renames --name-status "$pouso_inv^1" "$pouso_inv" -- . ':(exclude)app/docs/**'
git diff-tree -r --no-renames --name-status "$arvore_aprovada" "$arvore_recomposta" -- . ':(exclude)app/docs/**'
python3 -I -B bin/disjuntor.py --digest-guardado "$arvore_recomposta" "$pouso_inv"
```

### 4. Leis candidatas

- **DINHEIRO e exportada.** Nenhuma contradição encontrada. O c20 classifica a INV como mão única pelo caminho e registra que ela não move dinheiro. O aval libera o pouso da INV. As condições de apply e da competência guardada seguem aplicáveis à REGEN. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:8` · `app/docs/PROMPTS.md:3577` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `app/docs/LEIS.md:156`
- **Sombra.** Nenhuma contradição encontrada. `SOMBRA-DIVERGE-1-0612-0200` veda `--sem-sombra` sem palavra do Ronald, e `SOLTA-POS-JANELA-0612-0900` exige `--conferir` verde em cada pouso. O carimbo tem `OK`, `diverge=0`, `erros=0`. Nesta sessão, `--conferir` retornou 1 porque o acesso ao socket do Docker foi negado. **Verde do portão na hora do pouso: [nao verificado].** `app/docs/PROMPTS.md:3568` · `app/docs/PROMPTS.md:3569` · `.sombra_stamp:9` · `.sombra_stamp:14` · `.sombra_stamp:17` · `bin/sombra.sh:542` · `bin/sombra.sh:561`
- **APROVA-DIFF para `bin/`.** Nenhuma contradição encontrada. Os quatro caminhos de `bin/` da INV acionam o portão e o recibo c20 bate com o digest medido. `logs/INVENTARIO-GERADOR/final/laudo_c20.md:2` · `.claude/skills/codex-e-agentes/SKILL.md:28` · `bin/disjuntor.py:2313`

_10940 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
