# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 20:15** · publicado em **16/12/2026 20:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 20:15 · sessao c6b79dd72713 · - · - · origem=Ronald (tmux)

- `rito.py` valida e imprime o comando de abertura, delega a colheita ao escritor existente e manda a sessão executar o próximo. Sua espera roda a `ESPERA_UNICA` e devolve a ação à sessão. `bin/rito.py:41-47,50-83,94-101,115-125`
- A sessão confere os achados do verificador, registra classe, motivo e destino. B3 recebe só procedimento confirmado por chamada, com `.id`, SHA e trava compartilhada. O limiar é uma reprovação final ou três voltas Codex procedentes. Fila e improcedência entram como `descartado`. `.claude/skills/cura-e-selos/SKILL.md:35-57`, `bin/disjuntor.py:151-154,1580-1628,1854-1875`
- LACO compara arquivo de `onde:` e contagem em dois verificadores, ou os mesmos testes vermelhos na inteira de duas voltas. Sem prova não dispara. Quando dispara, segura o construtor até a sessão conferir e aplicar a decisão do Codex leitura. `CLAUDE.md:212-225` [nao verificado]
- RED-CERTO exige conferência do motivo e do mutante pela sessão. Toda alteração pétrea exige mão única, opus final completo e `APROVA-DIFF` no diff do pouso. Para obra pós-0950, a guarda da cópia ainda depende de pousar a mudança do wrapper/disjuntor/selo antes de aceitar o diff no Codex. `.claude/skills/codex-e-agentes/SKILL.md:21-36`, `CLAUDE.md:293-307`, `bin/disjuntor.py:2464-2475,2549-2578`
- Um run por banco continua pelas portas existentes. A volta intermediária devolve `1` para vermelho, `75` para sem vez, `3` quando a suíte não rodou, e escreve `.log`, `.porque`, `.fim`. A inteira de pouso roda pela própria cópia e a prova vincula job e SHA. `CLAUDE.md:171-174`, `bin/volta_intermediaria.sh:63-106`, `bin/suite.sh:863-896`, `.claude/skills/suite-e-pistas/SKILL.md:15-25,46`
- `COLHE-AUTO` pede colher, despachar vagas na ordem e rearmar espera. `RETOMA-VAGA` aparece oferecendo vaga e acionando despacho; o despertador externo aparece no registro, a implementação viva fica [nao verificado]. `app/docs/PROMPTS.md:3795,3896,3899,3907`, `app/docs/BACKLOG.md:2169,2465`
- Para o corte, o `rc 4` e a listagem de nomes/tamanhos são proposta mínima fundamentada na tentativa anterior, substituída por só registrar e dividir. O aval enviado reinscreve o achado na ESMERIL. `bin/codex_pergunta.sh:873-884`, `app/docs/PROMPTS.md:3914-3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`
- As cinco linhas `COLHE-AUTO` visíveis antes de 19:48 somam 276 turnos, dos quais 18 sub, e 1.208 pontos de `%COTA`; a janela visível semiaberta soma 333 turnos e 1.659 pontos. O denominador dos 62% do aval fica [nao verificado]. `x_veraval_antes.txt:2-10`, `x_veraval_fonte.txt:38-47`
- Uma janela auxiliar de `disjuntor.py:3991-4120` passou do alvo por dez linhas. Leitura apenas. [nao verificado]

## 16/12 20:15 · sessao 5e241ff054df · - · - · origem=Ronald (tmux)

- A sessão colhe com `rito.py colheita`, que usa `colher_rc.colher`, lê o rc do produtor e devolve `proximo=executar-proximo`. O escritor valida a marca V6 por obra, caminho e mtime, toma `lanca.lock` e publica `PROXIMO.md` antes da marca no RELATO. A abertura do rito só imprime o comando. A espera só grava a prova e devolve `proximo=colher`. (`bin/rito.py:41-83`, `bin/rito.py:94-101`, `bin/colher_rc.py:86-134`, `bin/colher_rc.py:137-168`)
- A espera pergunta ao juiz no começo e volta a perguntar a cada 5 s quando há `.rc` recente. Juiz 3 significa pendência. Juiz 1 é defeito. O teto de 300 s encerra a espera com sucesso de transporte. O rc verde consumido ou com plano fresco elegível fica fora. Falta de `r.rc` pode deixar a trava pendurada, pois o ramo exige arquivo existente. OCIOSA só protege a cabeça da raia elegível após 600 s. (`bin/disjuntor.py:3918-3932`, `bin/rc_sem_colher.py:383-411`, `bin/rc_sem_colher.py:630-675`, `bin/rc_sem_colher.py:799-825`, `bin/rc_sem_colher.py:892-926`, `app/docs/BACKLOG.md:1526`)
- Stop valida prova no RELATO e `ESPERANDO`, aplica B4/orçamento, respeita estacionadas e só avisa por borda da fila. B3 bloqueia o merge. (`bin/hook_stop_fila1.py:1842-1928`, `bin/hook_stop_fila1.py:1931-1971`)
- COLHE-AUTO é recebido como aval de colher tudo, despachar pela ORDEM VIVA e rearmar a espera. RETOMA-VAGA vem documentado como despertador e deu despacho de construtor. O cron histórico do host aponta para `/home/ronald/despertador/acorda_code.sh`, fora da cópia. Código literal de emissão e condições exatas [nao verificado]. (`app/docs/PROMPTS.md:3795`, `app/docs/PROMPTS.md:3896`, `app/docs/PROMPTS.md:3899`, `app/docs/PROMPTS.md:3907`, `app/docs/RELATO.md:2493`, `app/docs/RELATO.md:9129`)
- A sessão continua dona do motivo certo do RED, da confirmação de todo achado, da triagem B3 e da aplicação da decisão de LAÇO. A 3b pode consumir aceite já conferido e vinculado ao resultado. Sem prova, devolve divergência. O LAÇO requer mesmo arquivo `onde:` e contagem sem queda ou os mesmos testes vermelhos na inteira por duas voltas. Sem prova, fica suspenso e nenhum construtor abre durante o LAÇO confirmado. (`app/docs/BACKLOG.md:2539`, `.claude/skills/cura-e-selos/SKILL.md:41-50`, `CLAUDE.md:211-220`)
- As cinco linhas COLHE-AUTO anteriores à linha 19:48 somam 276 TURNOS, 18 SUB e 1,208 %COTA. Frente a 1,659 %COTA da janela semiaberta, são 72,8%. A linha iniciada às 19:48 acrescenta 0,327 e avança 19 minutos, o que dá 60,8% se incluída. Os 62% do aval ficam [nao verificado] com o recorte fornecido. A fonte agrega todo uso de assistente, inclusive SUB, até o próximo aval ou o teto de 60 min. (`x_veraval_antes.txt:1-11`, `x_veraval_fonte.txt:18-43`, `x_aval.txt:1`)

## 16/12 20:12 · sessao d83e454bda46 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o teste com a base, o mutante e o recorte | onde: app/folha/tests/test_causas.py:833

Sim, a condição muda a resposta. O montador do intermitente casa uma entrada sozinha, a cobertura parcial preserva essa célula e o realizado fica em zero sem par fechado. O leitor entrega a hora e o zero juntos. [escala/utils.py:1691](escala/utils.py#L1691), [escala/utils.py:1352](escala/utils.py#L1352), [ponto/turnos.py:716](ponto/turnos.py#L716), [escala/services/leitor_celula.py:549](escala/services/leitor_celula.py#L549)

Acrescentei o teste pela mesma porta da c11, com a folga parcial e outra parcial furada. A regra (iii) dá `adesao_zero`, com 1 dia previsto e 1 furo. A alteração ficou no teste. [folha/tests/test_causas.py:833](folha/tests/test_causas.py#L833), [folha/causas.py:160](folha/causas.py#L160)

Na prova em memória, a asserção passou com a base. O mutante remove `minutos_realizados > 0` da alternativa que aceita célula com hora. Com ele, a mesma asserção falhou com `falta_real`, 2 dias previstos e 2 furos. O `TestCase` completo pelo vigia e o recorte ficam [nao verificado]. [folha/causas.py:51](folha/causas.py#L51), [folha/tests/test_causas.py:845](folha/tests/test_causas.py#L845)

## 16/12 20:10 · sessao f6d9a19def2f · O10D-EFEITO-PERMUTA-1612-2008 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se a carta fica em Ausencia com filtro na origem ou em registro documental próprio | onde: app/ponto/services/fechamento.py:911

**Não existe efeito neutro no cadastro.** O catálogo e `TipoAusencia` oferecem só `abona`, `desconta` e `suprime`. `bloqueia_ponto=False` deixa a carta fora do aviso de batida. As células trocadas gravam o dia cedido como folga e o assumido como trabalho. (`app/ponto/catalogo/ausencias.py:44,326`, `app/ponto/models.py:575,589`, `app/ponto/services/aviso_da_batida.py:79`, `app/ponto/portas/celula.py:865`)

**Carta aprovada com um quarto efeito hipotético `neutro`, `parcial=False` e leitores intactos**

| Leitor | Dia cedido | Dia assumido | Linha que decide |
|---|---|---|---|
| Precedência | **Sim.** `permuta` ganha da folga na faixa `atestado`. | **Sim.** Ganha do trabalho. O campo `era_dia_previsto` continua vindo da célula. | `app/ponto/precedencia.py:46,79,363,381,396–407` |
| Grade | **Sim.** Troca `folga` por `ausencia`. | **Sim.** Troca `trabalho` por `ausencia`. Nos dois dias limpa células e órfãs. | `app/escala/utils.py:1310,1332–1345,1379–1381` |
| Fechamento | **Não** no previsto do motor, que já era folga. | **Sim.** O quarto valor cai no `!= DESCONTA` e retira o dia do previsto do motor. | `app/ponto/services/fechamento.py:904–912,940–943` |
| Abono pela grade | **Não** em minutos de abono numa folga com zero previsto. | **Sim**, se faltar realizado. `tipo_dia='ausencia'` abona a diferença entre previsto e realizado, inclusive com efeito `neutro`. | `app/ponto/services/dia_pago.py:422–436`, `app/ponto/services/fechamento.py:1306–1310` |
| Exportação 8792 e 8932 | **Não** com `neutro`. `desconta` entra na 8792 e `abona` entra na 8932. | **Não** com `neutro`. As duas rubricas usam o mesmo filtro por tipo e aprovação, sem testar o previsto da célula. | `app/folha/export.py:87–92,169–181,193–205` |
| `efeito_ausencia` | **Não** diretamente. | **Não** diretamente. Só `ABONA` justifica e só `SUPRIME` retira o previsto neste serviço. O mapa escolhe uma carta por dia antes desse teste e pode encobrir outra ausência se houver sobreposição. | `app/ponto/services/efeito_ausencia.py:48–65`, `app/ponto/turnos.py:2832–2833,2897–2899,2925–2927` |
| Crédito parcial | **Não.** | **Não.** Exige tipo pago e cobertura parcial. | `app/ponto/services/credito_parcial.py:29–31` |
| Motor, pela alimentação do fechamento | **Não** no ramo de falta, abono e DSR, pois o dia já era folga. | **Sim.** Recebe o previsto filtrado e deixa de apurar falta nesse dia se estiver sem trabalho. | `app/ponto/services/fechamento.py:942–951`, `app/ponto/motor_calculo_v2.py:2888–2904` |
| Espelho/PDF | **Sim.** Muda ícone e palavra do dia. | **Sim.** Mesma regra. O quarto efeito cai em `ABONADO` e a palavra sai com “(abonado)”. | `app/ponto/services/espelho.py:325–331,868–873,895`, `app/ponto/services/dia_decidido.py:278,403–404,479–482,523–528`, `app/relatorios/pdf_espelho.py:625–626` |
| Lâmpadas, aviso e pergunta | **Não** há lâmpada a mudar na folga sem marcos. **Não** há novo aviso nem cobrança normal de furo. | **Sim** nas lâmpadas e na pergunta. A ata dispensa marcos apagados e a cobertura integral pode calar a cobrança. **Não** há novo aviso ao registrar a batida. | `app/ponto/services/cartorio.py:872–884`, `app/chamados/juizes.py:522,544–546`, `app/chamados/services/materializacao.py:83–87`, `app/ponto/services/aviso_da_batida.py:79` |

**Divergência.** Semente, catálogo e faixa não neutralizam a carta. A precedência inclui toda ausência não rejeitada e a cobertura da folha inclui toda aprovada. `FORA_DO_8932` resolve só essa rubrica. Para manter a carta em `Ausencia`, é preciso autorizar a exclusão na origem dos fatos do dia e na cobertura que alimenta a folha, hoje protegida pelo aval. (`x_aval.txt:1`, `app/ponto/precedencia.py:273–279,381`, `app/ponto/turnos.py:2613–2616,2897`, `app/ponto/services/fechamento.py:894`, `app/folha/export.py:198`)

**Pergunta.** A carta deve **(a)** ficar em `Ausencia`, autorizando o filtro documental nos pontos de origem que alimentam jornada, folha e cobrança, ou **(b)** ir para um registro documental próprio, revendo a exigência de `Ausencia.tipo='permuta'`? (`x_aval.txt:1`, `app/ponto/precedencia.py:381`, `app/ponto/turnos.py:2613–2616`)

**Menor encaixe se for (a).** Além do filtro, acrescentar o efeito em `TipoAusencia.EFEITO_CHOICES` e `permuta` em `Ausencia.TIPO_CHOICES`. Incluir `permuta` no catálogo de fallback e no cadastro ativo por nova migration com `AlterField` para os dois campos e semente `RunPython` idempotente após a `0080`. O encaixe da carta é dia único, anexo obrigatório, sem bloqueio e sem parcial. O agrupamento do catálogo também precisa de rótulo próprio, pois hoje todo efeito diferente de `abona` aparece como “desconta ou suprime”. (`app/ponto/models.py:575–592,604,665,753`, `app/ponto/catalogo/ausencias.py:87,278,314–323`, `app/ponto/migrations/0052_seed_tipoausencia.py:30–47`, `app/ponto/migrations/0070_alter_ausencia_tipo.py:19`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:4`)

Mudam as asserções dos três efeitos, da partição e dos grupos em `app/ponto/tests/test_catalogo_ausencias.py:18,39,56`, e a fábrica da O10-D em `app/ponto/tests/test_o10d_permuta_reciproca.py:75`, que hoje herda carta `declaracao` em espera de `app/ponto/tests/test_o10b_editar_dia_troca.py:106`. Os selos de paridade dos choices, da semente e da API já enumeram suas fontes e devem passar com o cadastro novo. (`app/ponto/tests/test_catalogo_ausencias.py:10–16`, `app/ponto/tests/test_cadastro_tipo.py:14–18`, `app/api/tests/test_api_ausencias_tipos.py:46–51`)

Hash Git, execução dos testes e efeito observado em produção [nao verificado]. [nao verificado]

**CENSO FECHADO deste ponto**

leitores:

- app/ponto/catalogo/ausencias.py:267,293 e app/ponto/models.py:854 — efeito vigente
- app/ponto/turnos.py:2608,2651,2832,2897 e app/ponto/precedencia.py:79,381 — cobertura e precedência
- app/escala/utils.py:1310 e app/escala/services/leitor_celula.py:525,541 — grade e ata
- app/ponto/services/ausencia.py:176 e app/ponto/services/fechamento.py:904,1307 — insumo e fechamento
- app/ponto/services/dia_pago.py:430 e app/folha/export.py:140,169,193 — abono de grade e rubricas
- app/ponto/services/efeito_ausencia.py:48,59 e app/ponto/services/credito_parcial.py:30 — efeitos e crédito
- app/ponto/motor_calculo_v2.py:1187,2888 — pontualidade, falta, abono e DSR
- app/ponto/services/espelho.py:597,603,326,1114 e app/ponto/services/dia_decidido.py:403,523 — espelho e palavra
- app/ponto/services/aviso_da_batida.py:79, app/ponto/services/cartorio.py:872, app/chamados/juizes.py:522,544 e app/chamados/services/materializacao.py:83 — aviso, lâmpadas e pergunta

escritores:

- app/ponto/migrations/0052_seed_tipoausencia.py:33 e app/ponto/services/ausencia.py:1957,1959 — semente e cadastro
- app/ponto/services/ausencia.py:666,776,1132 e app/ponto/tests/test_o10b_editar_dia_troca.py:107 — cartas e aprovação
- app/ponto/portas/celula.py:731,740,867,1161 — células trocadas
- app/ponto/services/cartorio.py:773,880,2183,2386 e app/ponto/portas/celula.py:1742,1757 — ata, lâmpadas e precedência
- app/ponto/services/fechamento.py:1386 e app/ponto/services/dia_pago.py:395 — fechamento e lavratura por dia

## 16/12 20:09 · sessao fd8cc7f5538d · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e os mutantes, seguido do opus verificador | onde: app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19

Atualizei sete arquivos de teste do censo para `responder_no_app` por instância. Na revalidação, a oferta é `False` no plano inicial e `True` sob a trava. O dublê de `consulta_do_app` ficou no teste que prova a ausência da segunda leitura. Isolei também o teste do relógio padrão com os mesmos dublês do caso vizinho. A contagem dos asserts do selo conferiu. [backfill](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:143) · [consulta](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_degrau_dono_e_porta.py:283) · [selo](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e4c_f5_duble_conforme.py:89) [nao verificado]

Os casos de formato falharam na base e passaram na candidata. A rodada ampliada passou **218 testes em memória**, com um substituto de `freezegun` para o relógio do backfill e as classes ORM fora da execução. [relógio](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:41) · [esquema](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_c8b_sem_banco.py:107) · [matriz](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_portas_tarefa.py:767) [nao verificado]

- **Ignorar a oferta no backfill** fez o plano devolver `[30, 31]` em vez de `[31]` e reabrir o credor na revalidação. [plano](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251) · [revalidação](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:150)
- **Propagar a oferta para todas as instâncias do dia** fez o plano devolver `[]` em vez de `[31]`. [asserção](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251)
- **Retirar a exceção de `absorcao_rejeitada`** produziu `sem_porta_de_sistema:responder/colaborador` em vez de `reabrir_credor`. [asserção](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:277)
- **Retirar a publicação da chave e preservar o cálculo da rota** fez cair as asserções de formato. [instâncias](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_portas_v6_sem_banco.py:53) · [esquema](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_c8b_sem_banco.py:107)

Suíte completa, ORM e produção [nao verificado]. [nao verificado]

## 16/12 20:03 · sessao 07a97ae8a42c · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e mutantes, depois Opus verificar | onde: app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376

Os cinco testes novos passaram na candidata e falharam por asserção na base `7b1c25fb4cb7303054ece6493a2beb6b329a0f91`. Os quatro mutantes falharam nos testes correspondentes. Também passaram 54 testes das catracas em memória. Suíte Django com banco, concorrência em PostgreSQL e efeito em produção [nao verificado]. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376` · `app/core/tests/test_medida_turno_do_par.py:492` · `app/ponto/tests/test_contract_no_batida_date.py:465`

| Decisão | Causa, cura e leitores | Motivo do RED |
|---|---|---|
| B1 | A classificação já excluía A sem código, mas o selo ainda contava sua HE desconhecida. A medição e a recusa das portas agora leem o mesmo critério. POST e `--aplicar` emitiram somente B com `0150=50` e uma pauta de A. Com código em A, as duas portas emitiram zero TXT. `app/folha/export.py:986` · `app/folha/porta_export.py:576` · `app/folha/porta_export.py:1579` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` | A reaparece em `sem_medida_he` e torna o selo vermelho. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376` |
| B3 | A conferência de emissão barrava o ensaio. O ensaio valida o layout e gera um `NOVO` com `0150=50` por empresa entregue ou paga, com zero registros novos. O comparador continua lendo o vigente e `--aplicar` continua vetando essas competências na fatia elegível. `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/folha/management/commands/regerar_txt_dominio.py:169` · `app/folha/export.py:743` | Saem zero arquivos em vez de dois, um para cada competência da fixture. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:403` |
| B4 | O rollback da emissão levava a pauta junto. POST e comando agora chamam o escritor existente depois de encerrar a transação da emissão. O comando relata o `OSError` por empresa, segue o lote e relança o primeiro erro ao final. Os testes preservaram 8 h no mensal e na diária, uma raiz com motivo, duas batidas e uma escala. A empresa seguinte emitiu. `app/folha/views.py:127` · `app/folha/porta_export.py:1539` · `app/folha/management/commands/regerar_txt_dominio.py:82` · `app/folha/management/commands/regerar_txt_dominio.py:232` | A pauta cai de uma para zero tanto na falha de `makedirs` quanto na falha de registro pelo POST. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:431` · `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:446` |
| B4, repetição | O escritor comparava só o último bloco. Agora compara todos os blocos completos ativos da raiz. O fechamento também usa esse escritor. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92` · `app/ponto/services/fechamento.py:1218` | HE → previsto → mesma HE volta a gerar três blocos em vez de dois. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:473` |

**Mutantes contra a candidata**

B1, medir todos os elegíveis classificados. `app/folha/porta_export.py:575`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -575,6 +575,5 @@
     ids_classificados = {it['colaborador_id'] for it in itens}
-    ids_impedidos = {it['colaborador_id'] for it in itens if it['motivo'] in _IMPEDIMENTOS_INDEPENDENTES_DO_TXT}
     sem_medida_he.extend({'colab': cid, 'motivo': 'sem fechamento para a classificação'}
                          for cid in sorted(elegiveis_he - ids_classificados))
-    ids_a_medir = (elegiveis_he & ids_classificados) - ids_impedidos
+    ids_a_medir = elegiveis_he & ids_classificados
     dias_elegiveis_he = {}
```

B3, voltar a conferir a emissão no ensaio. `app/folha/management/commands/regerar_txt_dominio.py:172`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -172,4 +172,3 @@
                         break
-                if linhas and o['aplicar']:
-                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=True)
+                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                     if recusa:
```

B4, publicar o aviso dentro da transação da emissão. `app/folha/porta_export.py:1543`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1543,7 +1543,7 @@
     avisos = {}
-    try:
-        with transaction.atomic():
+    with transaction.atomic():
+        try:
             yield avisos
-    finally:
-        if avisos:
-            publicar_avisos_consulta_do_txt(empresa_id, mes, ano, avisos, elegiveis)
+        finally:
+            if avisos:
+                publicar_avisos_consulta_do_txt(empresa_id, mes, ano, avisos, elegiveis)
```

B4, comparar só o último bloco. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:100`

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -99,3 +99,3 @@
             cabeca_antiga = f'{chave}. Motivo: {motivo}. {fecho}'
-            for bloco in blocos:
+            for bloco in blocos[-1:]:
                 if any(cancelado_em is not None for _, cancelado_em in bloco):
```

## 16/12 20:03 · sessao 974ffe4dd4a3 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir o RED, os mutantes e os testes de formato | onde: app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19

A tarefa publica `responder_no_app` por instância e usa esse campo para atribuir a porta ao colaborador. O backfill lê a oferta publicada em ambos os planejamentos. A instância com `absorcao_rejeitada` continua candidata a `reabrir_credor`, mesmo quando a tarefa exibe `Responder`. Retirei `LavrarFuroSemCanalRotulosTest` e seu import de `StringIO`. `app/chamados/services/tarefa_do_dia.py:815` `app/chamados/management/commands/backfill_fio_morto_e4b.py:90,447,532` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:183`

**RED observado em memória**

- Na base, a consulta injetada interrompeu o plano. Com a cura, o plano terminou com apenas a irmã do histórico em `reabrir_credor`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:241`
- Na base, a absorção rejeitada com carimbo vigente saiu como `sem_porta_de_sistema`. Com a cura, a mesma pergunta entrou em `reabrir_credor` e conservou `porta_app` com dono `colab`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:236,256`
- Os dois testes novos e os quatro controles de recusa, bang e limbo passaram. Como `freezegun` estava indisponível, usei um substituto em memória para fixar o relógio dos controles antigos. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:86,93,160,172,241,256`

**Testes de formato preservados** [nao verificado]

| Teste ou dublê | Valor esperado com a publicação nova | [nao verificado]
|---|---|
| Dublê em `test_backfill_ato_do_dia_rotulos.py:19`, usado nos testes das linhas 41, 113 e 145 | `True` na oferta simulada. Na revalidação, `False` no plano inicial e `True` sob trava. | [nao verificado]
| Comparações em `test_e3_portas_v6_sem_banco.py:53,83,95` | `responder_no_app=False` nas instâncias comparadas. As asserções anteriores de rota e dono passaram. |
| Esquema em `test_e3_c8b_sem_banco.py:107` | Incluir a chave `responder_no_app`. |
| Comparações em `test_e3_portas_tarefa.py:550,767` | `True` na linha 550 e `False` na linha 767. As duas matrizes passaram com esses valores acrescentados aos esperados apenas em memória. |
| Dublês em `test_e4b_classe_e_memoria.py:618` e `test_e4b_c4_orm_protocolo.py:115` | `False`. Os dois casos passaram com a leitura da chave ausente como falsa. |

O recorte ampliado registrou 14 falhas de formato, contando subtestes, e dois erros de importação por Django indisponível. Suíte completa, ORM e produção [nao verificado]. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19` `app/chamados/tests/test_e3_portas_v6_sem_banco.py:53,83,95` `app/chamados/tests/test_e3_c8b_sem_banco.py:107` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:287` `app/chamados/tests/test_e3_portas_tarefa.py:21`

**Mutantes executados em memória**

1. O backfill ignora a oferta publicada. `test_plano_usa_oferta_da_instancia_sem_segunda_consulta` falhou com `[30, 31]` em vez de `[31]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -91,7 +91,7 @@
     # A oferta da tarefa substitui a reabertura quando o escritor pode receber a resposta.
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if i.get('responder_no_app') and i['razao'] != 'absorcao_rejeitada'
+        if False
     }
     atos, pids, humanos = [], {}, []
     for p in (PerguntaDisputa.objects.filter(disputa__colaborador=colab, data_evento=dia)
```

2. A oferta vale para o dia inteiro. `test_plano_usa_oferta_da_instancia_sem_segunda_consulta` falhou com `[]` em vez de `[31]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -818,6 +818,8 @@
             any(a['acao'] == RESPONDER and a['de'] == COLABORADOR for a in i['acoes'])
         )
     colab_tem_porta = any(i['responder_no_app'] for i in out['instancias'])
+    for i in out['instancias']:
+        i['responder_no_app'] = colab_tem_porta
     terminais = alimentacao.get('ancoras_terminais', ())
     admin_alcancavel = [
         (a, i['pergunta_id']) for i in out['instancias'] for a in i['acoes']
```

3. O backfill ignora `absorcao_rejeitada`. `test_absorcao_rejeitada_com_carimbo_vigente_continua_no_plano` falhou com `sem_porta_de_sistema:responder/colaborador` em vez de `reabrir_credor`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:277`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -91,7 +91,7 @@
     # A oferta da tarefa substitui a reabertura quando o escritor pode receber a resposta.
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if i.get('responder_no_app') and i['razao'] != 'absorcao_rejeitada'
+        if i.get('responder_no_app')
     }
     atos, pids, humanos = [], {}, []
     for p in (PerguntaDisputa.objects.filter(disputa__colaborador=colab, data_evento=dia)
```

## 16/12 20:02 · sessao 70d9e355b093 · O10D-RESPOSTAS-V2-1612-2000 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o efeito da carta permuta na jornada e na folha | onde: x_aval.txt:4

**1. As duas divergências anteriores ficaram respondidas.** As quatro cartas ficam fora da regra (2) e passam por validação própria. A fatia 1 fecha com RED e recusa na fonte, a tela do admin fica na fatia 2 e o app nativo fica fora da obra. Mesmo dia já é recusado. Falta acertar a mensagem, a docstring, o teste e o BACKLOG da cópia. (x_confere_anterior.md:1, x_aval.txt:3–5, app/ponto/portas/celula.py:1068,1096, app/ponto/tests/test_o10d_permuta_reciproca.py:323, app/docs/BACKLOG.md:2780)

**2. Tipo gravado.** A cópia não define `Ausencia.tipo='permuta'`. `troca_turno` é de `Justificativa`, inclusive no contrato da API. Nos testes, `_cartas` chama a fábrica da O10-B, que grava as quatro como `declaracao`, `aguardando_decisao`, em nome do admin de teste. A porta recebe os registros prontos. O par simples exige documento e recusa rejeitadas, sem exigir tipo nem aprovação. O10-C-SOLO prevê dois anexos fornecidos pelo admin. Tipo ativo e cartas em produção [nao verificado]. (app/ponto/models.py:130,665, app/ponto/catalogo/ausencias.py:87, app/api/views.py:1959,2001, app/ponto/tests/test_o10d_permuta_reciproca.py:45,75, app/ponto/tests/test_o10b_editar_dia_troca.py:106, app/ponto/portas/celula.py:838,851,1104, app/docs/PROMPTS.md:1907)

O menor caminho para um `Ausencia.tipo` novo é cadastrar `permuta` ativo, de dia único e com anexo obrigatório. O cadastro vivo dispensa migration de esquema e mudança de `choices`. Para distribuir o tipo de forma versionada, acrescente a semente e uma migration de dados. Se alterar os `choices` estáticos, registre também o `AlterField`. Esse encaixe é técnico. O efeito exige lei: `abona` entra no fechamento e na rubrica 8932, `desconta` entra como falta e `suprime` retira o previsto. Mesmo com `bloqueia_ponto=False`, a precedência padrão classifica o tipo novo na faixa de atestado. (app/ponto/models.py:575,753, app/ponto/views_tipos_ausencia.py:64,94, app/ponto/catalogo/ausencias.py:267, app/ponto/services/ausencia.py:381,610, app/ponto/migrations/0052_seed_tipoausencia.py:30, app/ponto/migrations/0070_alter_ausencia_tipo.py:19, app/ponto/services/fechamento.py:904, app/folha/export.py:169,193, app/ponto/precedencia.py:76,381, CLAUDE.md:193–201)

**Divergência.** A carta `permuta` aprovada deve **(a)** servir só de prova, sem efeito na jornada ou folha, ou **(b)** abonar o dia como ausência aprovada, inclusive na 8932? (x_aval.txt:4, app/docs/PROMPTS.md:2015, app/ponto/models.py:575, app/folha/export.py:193)

**3. Regra (2).** O juiz existente resolve: consultar as quatro células, excluir os quatro IDs e usar `esta_aberta` para as duas esperas, além de `aprovada`. A consulta já descarta rejeitadas e devolve as linhas para avisar colaborador, dia, tipo e status. Na cópia, ela só consulta os dias assumidos e projeta o tipo. Pelo aval, atestado aprovado no dia cedido também barra. A L-089 trata do efeito da ausência no dia previsto e é compatível com essa recusa. (x_aval.txt:4, app/ponto/portas/celula.py:1015, app/ponto/turnos.py:2972, app/ponto/models.py:715, app/ponto/services/ausencia.py:1030, app/docs/LEIS.md:123)

**4. Avisos e testes.** Hoje a recíproca lista **sem documento → rejeitada** e aceita espera com anexo. O par simples verifica **rejeitada → sem documento**. Para a recíproca, o encaixe é acumular **espera** (“carta da permuta ainda nao aprovada pelo DP”) **→ sem documento → rejeitada**, antes da primeira escrita. Usam `declaracao` em espera como sucesso os testes G01–G03, o de ordem das travas e o de pós-commit da O10-D, além dos testes de par simples na O10-B. (x_aval.txt:4, app/ponto/portas/celula.py:851,1130, app/ponto/tests/test_o10d_permuta_reciproca.py:130,150,162,379,477, app/ponto/tests/test_o10b_editar_dia_troca.py:106,146,239)

**5. Lei viva.** Nos trechos lidos, juiz único, escrita pela porta e `!` de escala são compatíveis com a entrega. A L-111 trata de função que perdeu o último chamador. O corte da recusa administrativa trata de criar, editar e aprovar ausência. O literal integral de 09/11 [nao verificado]. (CLAUDE.md:126,189, app/docs/LEIS.md:60,139, .claude/skills/cura-e-selos/SKILL.md:23, app/docs/CORTES.md:497,597)

**CENSO FECHADO da cura**

leitores:

- app/ponto/portas/celula.py:1015,1104,1147 — sobreposição, cartas e repetição do ato
- app/ponto/turnos.py:2931,2950 e app/ponto/models.py:715 — cobertura, interseção e estado
- app/ponto/catalogo/ausencias.py:267, app/api/views.py:1823 e app/ponto/forms.py:61 — tipo vigente
- app/ponto/precedencia.py:381, app/escala/utils.py:1310, app/ponto/services/fechamento.py:904, app/folha/export.py:193 e app/ponto/services/aviso_da_batida.py:79 — efeitos do tipo
- app/ponto/tests/test_o10d_permuta_reciproca.py:83 — chamador da recíproca na cópia

escritores:

- app/ponto/services/ausencia.py:666,1091,1946 — criação, estado e cadastro de tipo
- app/ponto/tests/test_o10b_editar_dia_troca.py:106 — cartas dos testes
- app/ponto/portas/celula.py:1161,867,731 — duas trocas e quatro edições pela porta
- app/ponto/portas/celula.py:743,878,1168,1182 — trilhas e avisos

## 16/12 20:01 · sessao aef00f935758 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs pelas portas e a suíte, depois conferir com o opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:32

- **A1.** O feriado simples era condição para manter o marco após o `sim`. Com janela vigente, base e ponta agora usam as 07h antes e depois da decisão em dia comum. Em memória, T ficou em 1.020 min, a base ficou em 660 min, a pendência caiu de 360 para zero e a HE passou de 0/0 para 120/240. O mutante voltou a pagar 120/180. O controle em feriado simples passou. A publicação alimenta o Espelho e a Gestão, cujo `sim` dispara a relavra. `app/ponto/motor_calculo_v2.py:3399` · `app/ponto/motor_calculo_v2.py:2147` · `app/ponto/services/espelho.py:430` · `app/ponto/services/gestao_he.py:426` · `app/ponto/portas/he.py:255`
- **A2.** O par fechado das 12h–16h escondia o aberto das 05h porque o fechamento consultava só o último turno. A borda agora cruza todos os `Turno.aberto` julgados com o dia financeiro da fatia. Em memória, a apuração manteve 4 h e entregou as três marcas ao ramo que veta a lavra e chama a Pauta. O mutante entregou zero marcas. O teste do POST exige zero processados, 4 h preservadas no mensal e na diária e uma pauta com as três marcas. `app/ponto/services/fechamento.py:602` · `app/ponto/services/fechamento.py:649` · `app/ponto/services/fechamento.py:1200` · `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:64`
- **A3.** A dupla distância apagava o C9 no juiz. O caminho elegível agora sinaliza pelo teto declarado, e a L-084 continua afastando a janela no motor. Em memória, o par 15h–11h fechou com C9 960/1.200, T 1.200 e HE 0/0. O mutante fechou sem C9. Os controles no teto, no ciclo 6x1 e na competência 10 passaram. O motor usa o sinal para reter a HE automática e a lista de teto lê o mesmo C9. `app/ponto/turnos.py:61` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1890` · `app/ponto/motor_calculo_v2.py:2182` · `app/ponto/services/teto_na_lista.py:93` · `app/ponto/tests/test_par_pelo_turno_v6_volta17.py:11`

**Verificação local.** Passaram 25 casos em memória com dublês e 54 testes de análise estática. Os três mutantes abaixo foram aplicados individualmente em memória e cada um fez falhar apenas seu caso. Execução dos testes A1 e A2 pelas portas Django, suíte inteira e certificação pelo Code e pelo opus [nao verificado]. O Python disponível não carrega `django.test`. `app/ponto/tests/test_par_pelo_turno_fronteira.py:63` · `app/ponto/tests/test_contract_no_batida_date.py:466` · `app/core/tests/test_medida_turno_do_par.py:511` · `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:5`

**A1 — restaura a condição de feriado simples**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3398,14 +3398,16 @@ class Motor12x36(MotorBase):
                 periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True)
             marco_da_ponta = _s_he
             if (periodo.c9 is not None and _s_he == periodo.saida
-                    and (periodo.he_retida_c9 or autorizado)
                     and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None)):
                 from ponto.janela_he import marco_de_saida
 
                 c9 = periodo.c9
-                marco_da_ponta = marco_de_saida(
-                    periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if janela:
+                feriado_simples = (janela and self.eh_feriado(dia_decisao)
+                                   and not self._feriado_dobra_no_dia(dia_decisao))
+                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                    marco_da_ponta = marco_de_saida(
+                        periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
+                if feriado_simples:
                     _s_he = marco_da_ponta
             e_base = min(e, periodo.saida)
             s_base = min(max(_s_he, e_base), periodo.saida)
```

**A2 — volta a consultar só o último turno**

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -599,13 +599,12 @@ def apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas, montar_motor, *
                     if elegivel:
                         creditados = (*r_fatia.periodos, *r_fatia.periodos_ft)
                         periodos_he.extend(creditados)
-                        entradas_abertas = {t.entrada.timestamp for t in turnos_da_fatia if t.aberto}
-                        if entradas_abertas:
+                        if turnos_da_fatia and turnos_da_fatia[-1].aberto:
+                            entrada_aberta = turnos_da_fatia[-1].entrada.timestamp
                             dias_pendentes = {
                                 r_fatia.dia_da_jornada[id(p)] for p in creditados
-                                if p.turno_aberto and p.entrada in entradas_abertas
-                                and dias_civis[p.entrada] > fatia_fim
-                                and r_fatia.dia_da_jornada[id(p)] in _dias_da_fatia
+                                if p.turno_aberto and p.entrada == entrada_aberta
+                                and dias_civis[entrada_aberta] > fatia_fim
                                 and motor.eh_feriado(r_fatia.dia_da_jornada[id(p)])
                             }
                             if dias_pendentes:
```

**A3 — repõe a dupla distância no sinalizador**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -63,7 +63,12 @@ def _sinalizar_teto_do_par(entrada, saida, marcos, data_turno):
     vao_s = (saida.timestamp - entrada.timestamp).total_seconds()
     if not declarado or vao_s <= teto_s:
         return
+    from ponto.motor_calculo_v2 import MotorBase
+
     hi, hf = marcos[:2]
+    if (_dist_marco(entrada.timestamp, [hi]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN
+            and _dist_marco(saida.timestamp, [hf]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN):
+        return
     saida._c9_fechado = {
         'data_turno': data_turno, 'entrada': entrada, 'saida': saida, 'hi': hi, 'hf': hf,
         'teto_min': teto_s / 60, 'vao_min': vao_s / 60, 'estado': 'fechado_acima_do_teto',
```

## 16/12 19:58 · sessao 74b4fba17b5d · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code e opus verificarem B2 | onde: app/folha/management/commands/lavrar_retrato_folha.py:80

- **B2, paga sem TXT.** Na base, um único elegível acionava o veto para toda a empresa. Agora, sob a trava da Empresa, o comando consulta o mesmo juiz por colaborador, reaproveita as linhas gravadas dos elegíveis e atualiza as demais. Se essas demais linhas já estiverem iguais, a rodada pula a escrita e conserva `lavrado_em`. `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/ponto/services/fechamento.py:2190`
- **Exportada.** Na fatia da PAR, o veto continua integral, inclusive na empresa mista. Fora da fatia, vale a lavra legada prevista na matriz da base. `app/folha/management/commands/lavrar_retrato_folha.py:83` · `app/ponto/tests/test_par_pelo_turno_acervo.py:373`
- **Leitores e chamada.** `montar_linhas` lê a fonte do retrato, a tela consulta o gravado e o cron chama o mesmo comando com `--apply`. `app/folha/retrato_folha.py:1215` · `app/folha/views_retrato.py:194` · `app/config/crons.py:1769`
- **RED em memória, com relógio fixo.** A base e o mutante falharam na mesma asserção, pois B ficou com motivo vazio. A candidata preservou o JSON de A byte a byte, gravou uma única linha de B com `furo_espelho` e fez zero escritas na segunda rodada e nos dois controles. Passaram 35 testes sem banco. `app/folha/tests/test_par_pelo_turno_v6_volta17_retrato.py:87` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:200` · `app/folha/tests/test_os6_botao_do_dia_c5.py:39`

Suíte Django com banco, concorrência real e efeito em produção [nao verificado]. [nao verificado]

**Mutante B2.** A condição volta a enviar a competência paga ao `continue` da empresa inteira. `app/folha/management/commands/lavrar_retrato_folha.py:85`

```diff
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -82,7 +82,7 @@
                     _elegiveis = {str(cid) for cid in colaboradores_com_fatia_he_por_jornada(_emp, _m, _an)}
                     if _elegiveis:
                         _marcos = marcos_da_competencia(_emp.pk, _m, _an)
-                        if _marcos['exportada']:
+                        if _marcos['exportada'] or _marcos['paga']:
                             self.stdout.write('emp%s %02d/%s: competência entregue ou paga' % (_emp.pk, _m, _an))
                             continue
                         if _marcos['paga']:
```

## 16/12 19:52 · sessao d51834a2a509 · API-RETIDOS-ROTULO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: publicar a oferta por pergunta na tarefa e conferir o veto de resposta | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:94

**BLOQUEIO**

1. **A oferta ainda depende de uma segunda leitura.** A c3 corrigiu o caso estável: na sonda, A pendente ficou fora da reabertura e B, no histórico do mesmo dia, continuou candidata. Mas o backfill repete a seleção que a tarefa já fez. Injetei falha em `consulta_do_app`: no plano, abortou o lote antes da reversão, inclusive para os outros dias. Sob trava, desfez o dia e encerrou com erro. A segunda leitura contraria o pedido e introduz esse caminho de falha. `x_pedido.md:24` `app/chamados/services/tarefa_do_dia.py:682,814` `app/chamados/management/commands/backfill_fio_morto_e4b.py:90,452,537,585`
2. **Uma oferta pode esconder uma reabertura mesmo quando o POST recusa.** Na sonda em memória, uma pergunta viva, sem resposta, em disputa aberta, com ausência rejeitada e carimbo de absorção ainda vigente, saiu como pendente e com `Responder`. A prévia deu `reabriria`, mas a obra a exclui. Nesse estado, o escritor comum ao app e à web veta a resposta pelo H4. A devolução do carimbo roda após o commit e pode falhar. A reabertura da main podia limpar o carimbo pela ressuscitação. Ocorrência em produção [nao verificado]. `tarefa_do_dia.py:195` `pergunta_no_app.py:106` `backfill_fio_morto_e4b.py:114` `disputa_emissao.py:1542,1659` `app/ponto/signals.py:283,299` `app/chamados/models.py:1519,1637,5052`

**CONFERÊNCIA**

- **1. Prontidão e consumidores.** O bloqueio 1 da c2 está curado. Nos três retornos, medi em memória `(fechamentos, entram_no_txt, retidos, modulo_proprio)` de `(2,1,0,1)` com rescisão como único motivo e `(3,1,1,1)` com furo junto. `bloqueios` preserva a rescisão e o copiloto e o oráculo continuam a tratá-la como ressalva. O cliente HTTP da mensageria repassa o JSON, recebe `retidos` menor onde há rescisão identificada e pode receber a frota em outra ordem. Retrato, Raio-X, PDF e `simular_folha` usam fontes próprias. `E0-FOLHA.md` descreve a ressalva. Outros consumidores externos [nao verificado]. `app/api/views_mensageria.py:220,236,273,294` `mensageria/nucleo/ferramentas.py:1247,1264,1289` `mensageria/nucleo/core_client.py:123,137,385` `eval/oraculo.py:23` `app/folha/views_retrato.py:194` `app/folha/views.py:577,845` `app/folha/management/commands/simular_folha.py:152` `app/docs/E0-FOLHA.md:60`
- **2. `pids` e `atos`.** `ato_do_dia` monta os dois e `handle` guarda e substitui no replanejamento. O complemento só inclui o dia. Trava inicial e `_fora_da_trava` leem o inventário, que pula a chave diagnóstica. As sementes leem `materializar` e o executor despacha pelos atos e seus IDs. Só recusa comum imprime `RECUSA-REABRIR` em LISTA e DRY, sem despacho ou reversão do dia. No misto que sondei, A ficou fora, B entrou em `reabrir_credor`, a recusa ficou no diagnóstico e `perguntar` permaneceu. A reversão registra atos previstos. `DIA`, `LIMBO`, `BANG`, `DIFF`, `RESUMO` e `LEI-FALTA` leem o plano ou seu resultado. `backfill_fio_morto_e4b.py:85,143,216,295,302,348,357,452,494,537,638,666`
- **3–4. Porta, segunda rodada e vetos.** A oferta exige `Responder/colaborador` e a própria pergunta pendente em disputa aberta. POST direto pelo dono consulta C6 e as guardas da resposta. Na sonda, o primeiro APPLY reabriu e o segundo ficou com plano vazio. A reabertura de outro candidato ainda pode atingir perguntas do mesmo credor. No plano, a prioridade segue lista sem resposta → limbo → bang do credor → entrega → ato. Sob trava, vêm empresa e entrega, competência efetiva no APPLY, limbo e bang. A obra agora sai por falta de ato antes de conferir o inventário do replanejamento. Veto já visto barra inclusive o dia misto. Dia que deixou de ser executável perde a releitura de veto superveniente. `tarefa_do_dia.py:814` `pergunta_no_app.py:106` `app/api/views.py:2589,2607` `disputa_emissao.py:1948,1987` `test_e4b_classe_e_memoria.py:763` `backfill_fio_morto_e4b.py:458,502,520,529,537,543`
- **5–7. Furo, testes e autoridades.** O rótulo novo descreve células únicas por colaborador-dia, `furo/cobrado` de empresas ativas, inclusive diagnóstico. O total é o subconjunto sem rota. Testes conferem stdout e o cron o registra. Parser operacional [nao verificado]. A c4 ajusta o dublê ao contrato e a c5 confere com os 128 asserts medidos. O teste antigo trocou `segue_sem_porta` por diagnóstico para a recusa de plano, conforme a decisão da c3. A recusa durante o ato conserva a cobrança em teste próprio. O limbo conserva a cobrança e ganha mensagem específica. Sem novo escritor persistente no diff. A derivação paralela é a oferta do app do bloqueio 1. `furo_sem_canal.py:65,82,105` `app/escala/models.py:1975` `lavrar_furo_sem_canal.py:33,50` `app/config/crons.py:570,2027` `test_e3_degrau_dono_e_porta.py:463` `tarefa_do_dia.py:46,814` `test_e4b_c4_orm_protocolo.py:115` `test_e4c_f5_duble_conforme.py:36` `test_e4b_classe_e_memoria.py:775,784,1013`

**FILA**

1. **Foto parcial.** A identidade fecha nas fotos por subtração. Foto antiga sem motivos mantém `retidos=den−num`. Na parcial que sondei, a rescisão ausente ficou em `retidos` e a ressalva da IA zerou. O total da frota só inclui empresas fotografadas. `app/api/views_mensageria.py:209,220,241,269`
2. **Furo com universo vazio.** Sem empresa ativa, o texto imprime `universo None` e a lavra usa zero. O caminho já existia. `furo_sem_canal.py:73` `lavrar_furo_sem_canal.py:35,53`
3. **Prova dos mutantes.** Em memória passaram 52 testes de classe e 13 de protocolo. `entrega_sem_assertion_ato` sobreviveu na cópia. Com o dia do dublê alinhado em memória à competência `09/2026`, morreu por `AssertionError not raised`, e `entrega_cerca_equivalente` caiu na asserção de chamada ao executor. Na cópia sem esse alinhamento, este último cai pela saída da guarda. Os testes novos fixam o relógio e a revalidação depende da sequência simulada das leituras. O anexo dá o recorte verde e cinco FAIL no RED da c2. Resultado por mutante de `x_mutantes.txt`, sobrevivência com banco, desfecho da suíte inteira e identificação Git dos hashes [nao verificado]. `test_e4b_classe_e_memoria.py:1078` `test_e4b_c4_orm_protocolo.py:164,181,362` `test_e4_backfill.py:255,259` `test_backfill_ato_do_dia_rotulos.py:146` `test_prontidao_folha_rotulos.py:64` `x_red.txt:1,2,8` [nao verificado]

## 16/12 19:51 · sessao 247b00f81f11 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueia 7 | fila 4 | proximo: restringir os vetos ao ato e à pessoa e fechar os REDs pelas portas | onde: app/folha/porta_export.py:568

Os sete vetores têm portas reais e foram montados para os laudos. O dado raspado mostra cadastros mistos em 11/12, inclusive nas empresas 2 e 3, e não confirma nenhuma das sete ocorrências exatas em produção [nao verificado]. Suíte, mutantes, impacto 11/12 e integridade dos quatro gravados [nao verificado]. `x_contagens.txt:12–19` · `x_aval.txt:3–4` · `CLAUDE.md:162–174` [nao verificado]

**A1 — BLOQUEIA se a Gestão oferece 360 min e aceita o `sim`.** Pela L-097 e pelo C9, o marco das **07h vale também no dia comum**. A leitura por par da main daria **120/180** se recebesse o par pronto. Pela porta inteira, com o teto declarado de 960, a main separa o par de 1.020 e dá **0/0 desse par**. A PAR passou a fechá-lo e a oferecer 360, mas paga **120/180** depois do `sim`. O A4 de `x_03` escolheu **120/240** para a ponta oferecida e autorizada. A cura só cobriu o feriado simples. Batidas, cadastro da janela, Gestão e POST `gestao-he/decidir/` produzem a entrada. **Cura/RED:** usar o mesmo marco na base e na ponta antes e depois do `sim`. Fixar **T1.020, base 660, pendência 360→0, HE 0/0→120/240**. Mutante restringe o marco ao feriado simples. **Motor, tabela 2, linhas 51, 53 e 56.** Literal integral do contrato v6 [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/PROMPTS.md:3668` · `app/ponto/urls.py:11,17,19` · `app/colaboradores/models.py:101` · `app/ponto/portas/he.py:219–255` · `app/ponto/motor_calculo_v2.py:3393–3415` · `f14150f0b/app/ponto/turnos.py:1438–1460` · `f14150f0b/app/ponto/motor_calculo_v2.py:3151–3166` · `x_03_laco_v6_15.md:13`

**A2 — BLOQUEIA se a entrada das 05h segue aberta e pertence ao feriado da fatia.** Pela L-085 e pela herança estrita, cabe preservar a lavra e avisar o DP. O juiz existente de `turnos.py` já devolve `Turno.aberto` **por turno**. O fechamento consulta só o último e o par 12–16 cala o aviso. A main podia lavrar o parcial sem essa pauta. A PAR melhorou o controle de três marcas e deixou esta variante aberta. A entrada cabe em Batida + feriado cadastrado + botão Recalcular. **Cura/RED:** cruzar todos os abertos julgados com o dia financeiro na borda. Pelo POST, exigir **4 h no mensal, 4 h na diária, zero processados e uma pauta com as três marcas pertinentes**, mesmo com o par posterior. Mutante restaura `[-1]`. **Sem motor, nenhuma linha da tabela 2.** `app/docs/LEIS.md:119` · `app/docs/CORTES.md:666` · `app/core/urls.py:42` · `app/ponto/urls.py:11,31` · `app/ponto/turnos.py:371–375` · `app/ponto/services/fechamento.py:263,603–618,1199–1227` · `f14150f0b/app/ponto/services/fechamento.py:965–968`

**A3 — BLOQUEIA com DNA 19–07 válido e consulta respondida sem decisão.** **1.200 > 960 e ≤ 1.560**. O juiz fecha e sinaliza C9, com **HE 0/0**. A leitura herdada da L-084 afasta o próprio teto declarado quando as pontas estão a mais de 180 min. O aval de 23/11 conserva as 26 h como limite de fecho e manda sinalizar o teto declarado. As duas pontas estão a **240 min** dos marcos. Hoje esse teste afasta a janela no motor e, separadamente, apaga o C9 no juiz. A main fecha pela exceção L-084 e dá **120/360** com previsto 720. A PAR conserva esse resultado indevido sob a obrigação nova. Batida e Recalcular produzem a entrada. **Cura/RED:** corrigir `_sinalizar_teto_do_par` no caminho elegível. Cobrar **um par fechado, C9 960/1.200, T1.200 e HE 0/0**. Mutante repõe a dupla distância no sinalizador. **Sem motor, nenhuma linha da tabela 2.** `app/docs/LEIS.md:118` · `app/docs/PROMPTS.md:2852,3668` · `app/ponto/urls.py:11,31` · `app/ponto/turnos.py:61–82,113–128,1506–1570` · `app/ponto/motor_calculo_v2.py:1876–1899,2173–2191` · `f14150f0b/app/ponto/turnos.py:1438–1460` · `f14150f0b/app/ponto/motor_calculo_v2.py:3151–3166`

**B1 — BLOQUEIA se a exclusão de A independe da HE desconhecida e B está apto.** Sem código Domínio é exclusão comprovada. O selo mede A mesmo assim e veta B nas duas portas. A main exclui A da emissão e da medição por matrícula. Cadastro do colaborador, comando do selo, Gerar TXT e `regerar_txt_dominio --aplicar` alcançam a figura. **Cura/RED:** usar no selo o mesmo critério de impedimento independente já usado pelas portas. Cobrar **B `0150=50`, A ausente e um aviso de A ao DP**. Controle com A apto e sem resposta dá **zero TXT**. Mutante conta todos os classificados no selo. `app/colaboradores/views.py:1334–1341` · `app/folha/export.py:986–989` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` · `app/folha/porta_export.py:568–597,1554–1564,1603–1612` · `app/folha/views.py:146–150,195–207` · `f14150f0b/app/folha/porta_export.py:531`

**B2 — BLOQUEIA no cron de retrato com 11 paga sem TXT e empresa mista.** Pela matriz, A elegível conserva a linha e B Comercial recebe `furo_espelho`. A leitura de veto sobre a empresa inteira explica **zero atualizações** e excede o recorte do aval. A main atualiza o retrato inteiro. O cron e o `lavrar_retrato_folha --apply` têm a mesma escrita. **Cura/RED:** sob a trava da Empresa, preservar as linhas elegíveis existentes por colaborador e atualizar as demais. Cobrar **A idêntica e uma linha B com o motivo novo**. Mutante restaura o `continue` da empresa. `x_decisao_da_lei.md:5–17` · `x_aval_b_2005.txt:1` · `app/config/crons.py:1769` · `app/folha/retrato_folha.py:1215–1244` · `app/folha/management/commands/lavrar_retrato_folha.py:68–88` · `f14150f0b/app/folha/management/commands/lavrar_retrato_folha.py:72–79`

**B3 — BLOQUEIA se o ensaio válido é barrado pelo marco entregue ou pago.** O veto protege o acervo. O comando sem `--aplicar` pode comparar em arquivo, como fazia a main. A PAR chamou a conferência de emissão também no ensaio. **Cura/RED:** manter a validação de layout e chamar a conferência de emissão no `--aplicar`. Em entregue e paga, cobrar **um NOVO com `0150=50` e zero registros novos**, com controle de `--aplicar` vetado. Mutante volta a chamar a conferência no ensaio. `x_aval.txt:3` · `app/folha/management/commands/regerar_txt_dominio.py:159–185` · `app/folha/porta_export.py:1591–1605` · `f14150f0b/app/folha/management/commands/regerar_txt_dominio.py:104–123`

**B4 — BLOQUEIA se falha da emissão desfaz aviso já apurado.** `makedirs` pode reverter a pauta e interromper o lote. Exceção que escapa do `atomic` externo do POST também pode revertê-la. A main já podia abortar por disco e ainda carecia desse aviso. Hoje o escritor mantém uma raiz, mas compara só o último bloco. Repetir a mesma evidência após uma causa intermediária gera um terceiro texto. Evidência nova cabe na mesma discussão. **Cura/RED:** publicar pelo escritor existente em transação que sobreviva ao erro de emissão, conter a falha de disco por empresa e comparar blocos completos da raiz. Cobrar **8 h preservadas, uma raiz com motivo, duas batidas e uma escala**, empresa seguinte processada e **dois blocos** em HE→previsto→mesma HE. Mutantes recolocam o aviso no `atomic` da emissão ou comparam só o último bloco. `x_leis.txt:1` · `app/folha/views.py:103–105,195–209` · `app/folha/management/commands/regerar_txt_dominio.py:109–138` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–117` · `f14150f0b/app/folha/management/commands/regerar_txt_dominio.py:61`

**B1–B4 ficam fora do motor e da tabela 2.** B1/B4 compartilham classificador e escritor de aviso. B2/B3 compartilham a leitura de acervo, mas a decisão depende de quem pode **gravar** e em qual ato. **Reduzir** retira o veto por empresa no retrato misto e o veto de emissão no ensaio. Continuar com o desenho atual mantém esses vetos amplos. Redesenhar exigiria migrar os leitores e atribuir outra vez as responsabilidades de juiz, selo e lavra. O recorte do aval e MENOS-E-MAIS favorecem as curas nas fontes existentes. `app/ponto/services/fechamento.py:2185–2196` · `app/folha/porta_export.py:1528–1564` · `CLAUDE.md:175–179,208–223` · `x_aval_b_2005.txt:1`

**Fila e donos propostos.** **A-F1**, virada 10→11, **PAR / admissão por competência**. A sonda só sustenta o zero na virada das empresas observadas. **A-F2**, reentrada com foto alternante, **ESTRUTURA / Fechamento**, com alternância sob travas reais [nao verificado]. **B-F1**, datas `11` do 8792, **PAR fatia 3/5 / TXT**. O comparador ignora a data e os dois montadores leem a mesma fonte viva de faltas. Produtor da divergência [nao verificado]. **B-F2**, carimbo antes de “Nenhum evento”, **ESMERIL / Folha**, pela ordem legada do POST. `x_medida_da_virada.txt:3–27` · `app/ponto/services/fechamento.py:1379–1396` · `app/folha/export.py:215–254,851–855` · `app/folha/porta_export.py:1572–1587` · `x_casos_e_itens.md:107` · `f14150f0b/app/folha/views.py:218–239` · `CLAUDE.md:165–170`

```text
CENSO FECHADO
leitores:
- app/ponto/services/fechamento.py:263
- app/ponto/services/fechamento.py:603
- app/ponto/services/fechamento.py:2196
- app/ponto/services/espelho.py:430
- app/ponto/services/teto_na_lista.py:93
- app/ponto/portas/he.py:219
- app/folha/export.py:986
- app/folha/porta_export.py:568
- app/folha/porta_export.py:1537
- app/folha/porta_export.py:1591
- app/folha/retrato_folha.py:1215
escritores:
- app/ponto/turnos.py:61
- app/ponto/motor_calculo_v2.py:2147
- app/ponto/motor_calculo_v2.py:2173
- app/ponto/services/fechamento.py:1216
- app/ponto/services/fechamento.py:1671
- app/ponto/services/fechamento.py:1711
- app/folha/porta_export.py:1406
- app/folha/views.py:300
- app/folha/management/commands/regerar_txt_dominio.py:185
- app/folha/management/commands/regerar_txt_dominio.py:203
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61

DECISOES
1. A1–A3. Selar marco do sim, aberto por turno e C9 no juiz.
2. B1/B3/B4. Unificar impedimento do TXT, restaurar ensaio e confirmar o aviso mesmo se a emissão falhar.
3. B2. Preservar a linha elegível e atualizar a linha Comercial sob a trava da Empresa.

ARQUIVOS
- Cópia 1: app/ponto/{motor_calculo_v2.py,turnos.py,services/fechamento.py} e testes de cálculo. [nao verificado]
- Cópia 2: app/folha/{porta_export.py,views.py,management/commands/regerar_txt_dominio.py}, app/pautas/management/commands/pauta_pago_x_devido_exportada.py e testes de emissão.
- Cópia 3: app/folha/management/commands/lavrar_retrato_folha.py e testes de retrato.
- As três podem editar em paralelo com testes em arquivos distintos. A cópia 1 só chama o escritor de Pauta editado pela 2. [nao verificado]
```

## 16/12 19:50 · sessao 49bb9243bfa1 · O10D-RESPOSTAS-1612-1945 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir como a regra (2) trata as quatro cartas da própria permuta | onde: x_aval.txt:4

**1. Mesmo dia.** A porta devolve `recusada` antes de escrever. Se o chamador passar `barrados`, recebe a frase que o DP leria: “permuta no MESMO dia (d1 = d2) nao e escrita por esta porta: a celula de quem assume teria de carregar o turno do OUTRO, e o DNA so carrega o template do proprio vinculo (montar_dna, P13) -- PERGUNTA DE DESENHO (O10-D, entrega.md)”. O aval já fecha essa pergunta. A redação antiga segue na docstring, no comentário do teste que registra a falta de selo e no BACKLOG, PROMPTS e RELATO. (app/ponto/portas/celula.py:1068,1096,1180; app/ponto/tests/test_o10d_permuta_reciproca.py:323; app/docs/BACKLOG.md:2780; app/docs/PROMPTS.md:2015; app/docs/RELATO.md:9707; x_aval.txt:3)

**2. Ausências.** A guarda consulta os dois dias **assumidos** e deixa passar, por essa regra, ausências só nos dias **cedidos**. Nos assumidos, barra aprovada e os dois estados de espera, de qualquer tipo, e ignora rejeitada e os quatro IDs das cartas. A cobertura inclui dia único e intervalo fechado com as pontas. Sem fim, cobre da data em diante só para `TIPOS_EM_ABERTO`. O aviso atual dá colaborador, dia e tipos deduplicados, sem identificar o registro nem seu status. O juiz já fornece as linhas e exclui rejeitadas. `esta_aberta`, via `ABERTAS`, separa as duas esperas das aprovadas entre as linhas retornadas, sem lista nova. A classe `Ausencia` começa na linha 664. (app/ponto/portas/celula.py:1002,1015; app/ponto/turnos.py:2950,2972; app/ponto/models.py:664,693,715; app/ponto/services/ausencia.py:1030)

**3. Cartas.** Hoje as quatro ficam fora da sobreposição. A validação própria exige dia exato, inclusive contra intervalo aberto, documento e status diferente de rejeitada. Uma carta em qualquer espera passa essa validação se tiver documento e cobrir só o dia. O teste de sucesso usa `declaracao` aguardando decisão. O aval anterior registrado exige **tipo permuta aprovado**. Preservá-lo implica excluir ao menos as cartas aprovadas da própria permuta, pois, pela leitura literal de “qualquer”, elas vetariam o próprio ato. O literal anterior fora da cópia fica [nao verificado]. (app/ponto/portas/celula.py:1008,1107,1122,1130; app/ponto/tests/test_o10d_permuta_reciproca.py:75,130; app/ponto/tests/test_o10b_editar_dia_troca.py:106; app/docs/PROMPTS.md:2015; x_aval.txt:4–5)

- **Divergência das cartas.** As quatro cartas ficam fora da regra (2) em qualquer estado, com a regra própria exigindo tipo permuta aprovado **(a)**, ou só as aprovadas ficam fora e as abertas recebem o aviso da regra (2) até decisão **(b)**? Em ambas, uma carta rejeitada continua inválida como prova. (x_aval.txt:4–5; app/docs/PROMPTS.md:2015; app/ponto/portas/celula.py:1015,1130)

**4. Tela e app.** Na cópia, a única chamada externa à função é de teste. Nenhuma view, API, template ou comando pede ou grava a permuta recíproca. `pedido_id` só entra na trilha. `troca_turno` grava uma `Justificativa` de um colaborador e um turno, sem o outro lado. `/api/ausencias/` grava ausência de um colaborador. O código do app nativo fica [nao verificado]. A fatia **O10-C-SOLO**, interrompida, prevê tela administrativa para a troca de duas cartas. A **O10-D-PERMUTA-NA-TELA** foi substituída pela recíproca. (app/ponto/tests/test_o10d_permuta_reciproca.py:83; app/ponto/portas/celula.py:1172; app/api/views.py:1777,1911,1959,2001; app/templates/ponto/justificativa_form.html:44; app/docs/APP-ATESTADO.md:3; app/docs/BACKLOG.md:2780,2827; app/docs/RELATO-ARQUIVO.md:47629)

- **Divergência do pronto.** A cura fecha com o RED e a recusa na fonte, deixando a entrega nas duas interfaces para outra fatia **(a)**, ou só fecha com tela e pedido do app exibindo a mesma recusa **(b)**? O literal pede **(b)**. (x_aval.txt:5; app/ponto/portas/celula.py:1180)

**5. Lei viva.** Nas leis lidas, juiz único, escrita pela porta e `!` de escala são compatíveis com o aval. O requisito anterior de carta aprovada segue aplicável pelo registro. A regra de recusa do admin em CORTES trata de criar, editar e aprovar ausência. (app/docs/LEIS.md:60,71; CLAUDE.md:126,189; app/docs/CORTES.md:497,597; app/docs/PROMPTS.md:2015)

**CENSO FECHADO da cura**

leitores:

- app/ponto/portas/celula.py:1015 — consulta de sobreposição e montagem da recusa
- app/ponto/portas/celula.py:1104 — leitura e validação das cartas
- app/ponto/turnos.py:2931 — cobertura da carta
- app/ponto/turnos.py:2950 — sobreposições
- app/ponto/models.py:715 — estado aberto via app/ponto/services/ausencia.py:1030
- app/ponto/tests/test_o10d_permuta_reciproca.py:83 — único chamador externo encontrado na cópia

escritores:

- app/ponto/portas/celula.py:1182 — texto em `barrados`
- app/ponto/portas/celula.py:1161 — composição das duas trocas
- app/ponto/portas/celula.py:866 — cada troca delega as duas edições
- app/ponto/portas/celula.py:731 — criação e atualização das células
- app/ponto/portas/celula.py:743 — trilha da edição, da troca em app/ponto/portas/celula.py:878 e da permuta em app/ponto/portas/celula.py:1168

## 16/12 19:39 · sessao 586156a13849 · O10-D-PERMUTA-RECIPROCA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code retargetar o mutante P1 e rodar suítes e REDs | onde: app/colaboradores/tests/test_feriado_matriz_p1.py:204

Junção aplicada na cópia sobre `f14150f0b`. A checagem de sintaxe passou nos dois arquivos da entrega. [celula.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-193247/app/ponto/portas/celula.py:644), [test_o10d_permuta_reciproca.py](/home/ronald/wt-codex-o10-d-permuta-reciproca-193247/app/ponto/tests/test_o10d_permuta_reciproca.py:379).

**Seis conflitos resolvidos**

1. Mantive a assinatura da main em `editar_dia` e acrescentei `rabo_adiado` e `permuta_id`. A trava do colaborador continua antes da célula. `app/ponto/portas/celula.py:644`, `:709`, `:718`.
2. Conservei o contrato do Plano de Folgas com `vinculo`, `apos_julgar` e `trabalha=None`, e documentei o adiamento para atos compostos. `app/ponto/portas/celula.py:669`.
3. Mantive a emissão da folga no mesmo `atomic`. Depois dela, a edição composta entrega o par ao chamador, e a edição isolada segue pelo caminho da main. `app/ponto/portas/celula.py:762`.
4. Encaixei `_rabo_no_commit`, uma vez por colaborador, com `hoje` derivado do instante da borda. `trocar_plantao` mantém `agora` obrigatório. A permuta captura um instante para as duas trocas. `app/ponto/portas/celula.py:773`, `:795`, `:1090`, `:1160`.
5. Conservei o contrato de relógio e o adiamento documentados em `trocar_plantao`. A troca e a permuta travam os colaboradores juntos por PK, relêem as cartas sob trava por PK e travam as células existentes por `(colaborador_id, data)`. `app/ponto/portas/celula.py:808`, `:837`, `:1102`.
6. Passei o mesmo `agora` às duas edições, junto com a lista de adiamento e o identificador da permuta. `app/ponto/portas/celula.py:860`.

**REDs e mutantes**

- **Troca isolada.** O teste inverte os papéis em relação aos PKs e exige os dois donos na primeira consulta, seguidos de cartas e células. Mutante para o Code aplicar: mover a trava dos donos para depois da trava das células, reproduzindo a ordem da obra. Dividir a primeira consulta em uma por dono também deve derrubar a asserção dos dois PKs. `app/ponto/tests/test_o10d_permuta_reciproca.py:352`, `:367`, `:423`.
- **Permuta.** O teste cobre quatro células e uma ausente. Verifica o conjunto do ato antes das guardas e da primeira troca, e confere o `INSERT` no cenário ausente. Mutantes para o Code aplicar: limitar a pré-trava às células do primeiro par ou mover a trava dos dois donos para depois das guardas. `app/ponto/tests/test_o10d_permuta_reciproca.py:379`, `:410`, `:419`.

**Achado P1.** Pela leitura, o mutante preexistente `editar_perde_o_dia` altera a chamada direta de `editar_dia`, enquanto seu cenário exercita a troca. Com o adiamento, a troca passa pelo callback de `_rabo_no_commit`, fora do trecho alterado pelo mutante. O teste P1 está fora dos dois arquivos autorizados. `app/colaboradores/tests/test_feriado_matriz_p1.py:69`, `:174`, `:204`, `app/ponto/portas/celula.py:763`, `:888`.

A tentativa de rodar as suítes parou na importação de `django.core.management`. Suítes, SQL executado, REDs e mutantes **[nao verificado]**. `app/manage.py:11`.

## 16/12 19:39 · sessao 4159796f5dc5 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver divergencias ao Ronald, recuperar a matriz de 14/12 e preparar o construtor apos o pouso da PAR | onde: app/docs/RELATO.md:4606

## (a) ABSORVIDO PELA PAR

Comparei as cópias locais de `076f44eb1`, `5d599866a` e `7b1c25fb4` em leitura. Usei `git diff --no-index` nos arquivos relevantes porque as cópias vieram sem `.git`. A ancestralidade dos commits, o pouso da v6_16 e a execução dos testes ficam [nao verificado]. As referências de código abaixo são da **v6_16**, exceto onde indico `5d599866a`.

| Tentativas | O que a PAR absorveu | O que sobra para a TOLERANCIA |
|---|---|---|
| **c1–c4 — dia julgado, marcos, teto e crédito de par fechado** | A v6_16 entrega `dia_jornada` do par ao cálculo e também o passa no crédito de pares fechados com turno aberto. O teto da L-093 já tem autoridade própria. `app/ponto/motor_calculo_v2.py:1273`, `:3007`, `:3022`, `:2876`. | A pontualidade ainda deriva datas pelos instantes em rotas do motor e aplica a constante por ponta. Fazer o juiz da tolerância receber o **dia publicado**, com ausência de dia visível. O dia misto continua com teto de **4 min** para 480 previstos e 476 trabalhados. `app/ponto/motor_calculo_v2.py:2642`, `:2665`, `:2672`, `:2461`; `app/docs/RELATO.md:1470`, `:2292`. |
| **c5–c8 — semanal, Partido, 12x36, tela e lote** | `5d599866a` chegou a ligar a régua de cadastro à pontualidade e ao excesso. O teste p31 cobre chegada e volta da pausa sob CCT e o piso legal quando falta aplicação da convenção. A soma do teste é de **duas pontas do par**. `5d599866a:app/ponto/tests/test_par_pelo_turno_p31.py:37`, `:50`; `5d599866a:app/ponto/motor_calculo_v2.py:2348`, `:3568`. | O p31 fica como evidência histórica e caso a trazer para a bateria. A ligação saiu da PAR deliberadamente. Na v6_16, o Partido ainda multiplica a constante pelo número de dias da semana, e tela e lote ainda têm predicados próprios. Ficam os REDs de soma diária, reconciliação semanal e ocupante da ata. `app/docs/RELATO.md:1632`, `:1654`, `:1664`, `:4606`; `app/ponto/motor_calculo_v2.py:3851`; `app/chamados/rotulos.py:154`; `app/chamados/services/validacao.py:1323`. |
| **c9–c12 — recusa localizada, C9, pausa, Gestão e TXT** | No caminho elegível, a PAR transporta identidade e C9, publica a partição e o estado da consulta, e o espelho lê as pontas publicadas. O export tem recusa explícita por falta de medida. `app/ponto/adaptador_motor.py:37`, `:85`; `app/ponto/motor_calculo_v2.py:2147`, `:3384`; `app/ponto/services/espelho.py:729`; `app/folha/porta_export.py:1608`. | Julgar a tolerância **antes** de publicar as pontas e conservar o estado da decisão. A derivação legada do espelho continua no código. Dedução e indenização da pausa seguem o contrato do INTERVALO. `app/ponto/services/espelho.py:732`; `app/docs/RELATO.md:1715`, `:1788`; `app/docs/LEIS.md:79`, `:80`, `:82`. |
| **c13–c16 — duas atas, regressões de HE e exportada** | Há testes da v6_16 para virada com pares conservados, troca de vínculo, recusa por falta de foto/previsto e emissão depois da relavra. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75`, `:100`; `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:105`, `:129`, `:155`; `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136`. | A projeção ainda gradua a conformidade por constante. Os controles do Comercial, da HE decidida e do previsto ausente precisam entrar na bateria da árvore integrada. A cura do `130→0` do Comercial e dos demais casos nominais fica [nao verificado]. `app/escala/utils.py:300`; `app/docs/RELATO.md:1807`, `:1818`, `:1827`, `:1843`. |
| **c17–c20 — integração, ocupante da grade, limite do Partido, pausa mensal e C9** | A v6_16 lê os pares da ata preservando o veredito no caminho elegível. Tem testes para C9 com saída desativada, pausa curta e borda de competência. A c20 foi encerrada como superada. `app/ponto/motor_calculo_v2.py:638`; `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62`, `:150`, `:220`; `app/docs/RELATO.md:1882`, `:1899`. | Levar **o veredito do ocupante** à grade, à frase e ao lote. Revalidar a bifurcação do Partido e do Comercial na árvore que pousar. A PAR tem fatias separadas para esses motores, TXT, grade e retrato. O **caso 13**, `08:09 E`, com divergência `0 × 9` de atraso, continua na TOLERANCIA. `app/escala/utils.py:650`, `:689`; `app/docs/BACKLOG.md:1843`, `:3327`, `:3328`, `:3329`, `:3330`; `app/docs/RELATO.md:2186`. |

A distinção decisiva é de árvore. `5d599866a` demonstra a ligação ao cadastro. A v6_16 traz a infraestrutura do par e da publicação da HE, mas ainda declara os dois campos do Sindicato sem efeito no cálculo e mantém limiares fixos inclusive no novo `_apurar_he_por_jornada`. `5d599866a:app/ponto/calculador/periodo.py:512`; `app/docs/RELATO.md:4603`, `:4606`; `app/core/regua_cct.py:72`; `app/ponto/motor_calculo_v2.py:2173`, `:2461`.

## (b) CENSO DE TOLERANCIA

| Sítio na v6_16 | Leitura ou escrita | Quem decide hoje |
|---|---|---|
| `app/core/models.py:59`, `:61`, `:81`; `app/templates/core/config/sindicato_form.html:62`, `:67` | **Lê cadastro** na tela. Modelo declara valores iniciais e valida os pisos. | `Sindicato` guarda os dois campos. |
| `app/core/views_config.py:275`, `:283`, `:305`, `:312`, `:323`, `:326`, `:338` | **Escreve cadastro** na criação e edição. POST vazio recebe o valor inicial. O retrato lê antes e depois para a trilha. | `form_sindicato`, com `full_clean` e trilha em `:244`. |
| `app/core/regua_cct.py:39`, `:54`, `:231`, `:297`, `:328`, `:353`, `:366`, `:374`, `:462` | **Lê cadastro** pelo regime, vínculo do dia, aplicação vigente e Sindicato. Lê o piso central no ramo legal. | `regua_para` escolhe a fonte. `SEM_EFEITO_NO_CALCULO` em `:72` e a fábrica em `:462` ainda deixam os dois campos fora da decisão do motor. |
| `app/ponto/motor_calculo_v2.py:47`, `:51`, `:60`, `:61`, `:65`, `:69` | **Declara constantes** de classificação de chamado, HE diária, conformidade por marca, conformidade diária, gravidade e intra. | São perguntas diferentes. `TOLERANCIA_CONFORMIDADE_DIA` aparece como declaração, sem consumo executável localizado. O teste histórico registra a orfandade. `app/ponto/tests/test_o280_bateria_da_lei.py:669`. |
| `app/ponto/motor_calculo_v2.py:2406`, `:2461`, `:2463`, `:2672`, `:3755`; `app/ponto/calculador/regras.py:114`, `:177`, `:274`, `:974`; `app/ponto/calculador/periodo.py:458`, `:468`, `:510` | **Lê constante** na pontualidade. A V3 delega o julgamento ao motor e sua `regua_do_dia` carrega previsto e intervalo. | `MotorBase.aplicar_tolerancia` julga a ponta. `_aplicar_teto_pontualidade` limita o desconto do dia. `app/ponto/motor_calculo_v2.py:1273`. |
| `app/ponto/motor_calculo_v2.py:2177`, `:3543`, `:3823`, `:3851`, `:4093`; `app/ponto/calculador/periodo.py:412`; `app/ponto/calculador/regras.py:882` | **Lê constante** em HE por jornada, no legado 12x36, no Partido diário e semanal, no Comercial e nos calculadores. **Deriva própria** no semanal, que multiplica o teto pelo número de dias. | Cada ramo ainda responde ao próprio corte de HE. |
| `app/escala/utils.py:300`, `:315`, `:617`, `:650`, `:660`, `:689`, `:707`, `:1405`; `app/escala/services/leitor_celula.py:115` | **Lê constante** para cor e gravidade. **Deriva própria** de atribuição com `tol_min` e `_alinhar`, inclusive quando chamado pelo detector ou pelo Partido. | `_match_marcos` casa marca e marco. `status_do_delta` pinta. `app/chamados/detector_anomalias.py:200`; `app/ponto/motor_calculo_v2.py:3740`. |
| `app/escala/regua_defesa.py:485`, `:490`; `app/chamados/rotulos.py:133`, `:154`, `:169`; `app/chamados/services/validacao.py:1251`, `:1266`, `:1277`, `:1323` | **Lê constante** e **deriva própria** para declarar marco cumprido, prometer desconto e admitir no lote seguro. O lote ainda checa vigência, slot e conflito. | Cada consumidor fecha a própria resposta. O slot e o veto já têm autoridade no chamado. `app/chamados/services/validacao.py:1328`, `:1330`, `:1333`. |
| `app/chamados/juizes.py:1602`, `:2155`, `:2167`, `:2295`; `app/chamados/models.py:4615` | **Lê constante** da concordância entre resposta e horário. | `classe_por_delta`. O aval de cadastro preserva essa classificação. `app/docs/PROMPTS.md:3636`. |
| `app/ponto/motor_calculo_v2.py:1974`, `:2028`, `:2078`; `app/ponto/janela_he.py:72`, `:107`, `:150`, `:262`, `:322`; `app/ponto/services/espelho.py:424`, `:729`, `:737`; `app/colaboradores/services/calendario.py:485`, `:524` | **Lê outro cadastro** para o piso de janela, `Empresa.janela_he_piso_min`. **Deriva própria** da projeção nos caminhos que ainda chamam `marcar_pontas_fora`. O comando `aplicar_janela_he_total` prepara alteração desse cadastro. | `janela_he.dentro_da_janela` compara o piso fornecido. No caminho elegível o espelho prefere a partição publicada. `app/colaboradores/models.py:69`, `:76`; `app/ponto/management/commands/aplicar_janela_he_total.py:34`, `:102`; `app/ponto/janela_he.py:203`. |
| `app/colaboradores/services/calendario.py:61`, `:73`, `:793`; `app/colaboradores/legenda_calendario.py:12`; `app/templates/colaboradores/partials/_calendario_grade.html:117` | **Lê constante** e refiltra `minutos_extra` para o selo de HE. Os textos também fixam o número. | `he_contabilizavel` aplica um segundo limiar ao número apurado. |
| `app/folha/porta_export.py:181`, `:190`, `:229`, `:236`, `:629`, `:804`; `app/ponto/services/he_pendente_lavrado.py:71`, `:73`; `app/ponto/portas/he.py:302` | **Lê o publicado** para a pendência e **lê cadastro** da empresa para decidir se a pendência já existente requer decisão. A lavra legada soma pontas quando a medida publicada está ausente. | O motor publica a medida elegível. `acima_do_limite` julga a necessidade de decisão. Na v6_16, `porta_export.py:1456` está no `except` do vigia. |
| `app/folha/porta_export.py:245`, `:281`, `:552`, `:636`; `app/ponto/portas/regen_exportada.py:358`; `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` | **Lê constante ou deriva própria** na comparação numérica de horas entre artefatos. | `linha_x_badge`, `medir` e `_diferente` julgam diferenças de representação do export. |

Outros usos localizados no pente-fino:

- **Cadastro legado e rótulos.** `Praca.tolerancia_minutos` e `PerfilApuracao.tolerancia_minutos` são campos legados. A Praça está em leitura no admin. A configuração e o contrato ainda descrevem a árvore de constantes. `app/colaboradores/models.py:184`; `app/colaboradores/admin.py:28`; `app/ponto/models.py:959`, `:972`; `app/core/views_config.py:467`; `app/core/configuracao_efeito.py:77`; `app/core/contratos_estruturais.py:299`.
- **Intra.** **Lê constante** em `app/ponto/motor_calculo_v2.py:3457`, `:3676`, `:3928`, `app/ponto/calculador/periodo.py:331` e `app/ponto/calculador/regras.py:834`, `:873`. A valoração da pausa pertence ao INTERVALO. `app/docs/PROMPTS.md:3636`; `app/docs/LEIS.md:79`, `:80`, `:81`, `:82`.
- **Envelopes operacionais.** **Deriva própria** na triagem de batida, na proximidade de batida e conflito do lote, no lastro, no desvio de escala, no termômetro e na proposta de template. São juízos de triagem, atribuição ou diagnóstico. `app/ponto/services/triagem_batida.py:418`, `:426`; `app/chamados/juizes.py:246`; `app/chamados/services/validacao.py:1256`, `:1333`; `app/ponto/services/lastro.py:61`, `:238`, `:286`; `app/ponto/management/commands/fechar_cobranca_com_lastro.py:47`; `app/chamados/services/desvio_escala.py:13`; `app/escala/regua_defesa.py:99`, `:206`, `:221`; `app/escala/services/cadastro_realidade.py:266`, `:313`; `app/escala/detector_proposta.py:135`.
- **Relógios operacionais.** **Lê constante ou deriva própria** na trilha do aparelho, lembretes, horários de cron e monitoramento do pipeline. `app/api/hora_do_aparelho.py:67`, `:144`, `:150`, `:174`; `app/ponto/turnos.py:3644`, `:3653`; `app/config/crons.py:191`, `:269`, `:292`, `:2446`, `:2485`; `app/core/management/commands/pipeline_placar.py:16`.

## (c) CONTRATO UNICO v2

**Um julgamento pela jornada publicada.** Concentrar a decisão de tolerância na origem de `MotorBase.aplicar_tolerancia`, reaproveitando `core.regua_cct.regua_para` para resolver os dois limites do Sindicato vigente no dia julgado. O piso legal central cobre a ausência de convenção aplicável, com fonte identificada. Ausência de **dia julgado** fica visível como ausência de resposta. A ata fornece marcas e papéis. O juiz avalia o conjunto de variações reais em valor absoluto no dia, incluindo déficit e sobra. Dentro dos limites cadastrados, perdoa. Se uma marca ou a soma do dia exceder o limite, considera a variação integral por natureza. A L-093 limita o desconto, a L-097 governa a sobra e o semanal reconcilia dias já julgados. `app/ponto/motor_calculo_v2.py:2406`; `app/core/regua_cct.py:297`, `:328`, `:366`; `app/docs/LEIS.md:113`, `:117`, `:119`, `:121`; `app/docs/RELATO.md:1334`, `:1335`, `:2292`; `app/docs/PROMPTS.md:3636`.

**Quem migra.** Motor por jornada e legado, V3 e semanal consomem o mesmo veredito. Grade, leitor da célula, defesa de régua, calendário, frase da folha e lote seguro leem a conformidade julgada, com a identidade da marca quando aplicável. `classe_por_delta` continua respondendo sobre concordância da resposta. A janela usa o veredito para a variação normal e continua usando vigência, extra declarada e decisão para tratar o que sobra. A UI do Sindicato continua sendo a entrada do cadastro. O contrato de efeito e os rótulos acompanham a ligação efetiva. Tudo cabe nas vias existentes de cálculo e publicação. `app/ponto/motor_calculo_v2.py:2173`, `:2406`, `:3851`; `app/ponto/calculador/regras.py:274`, `:882`; `app/escala/utils.py:300`; `app/escala/services/leitor_celula.py:115`; `app/escala/regua_defesa.py:485`; `app/colaboradores/services/calendario.py:793`; `app/chamados/rotulos.py:154`; `app/chamados/services/validacao.py:1323`; `app/chamados/juizes.py:2155`; `app/core/views_config.py:261`; `app/core/regua_cct.py:72`; `CLAUDE.md:175`.

**Porta do export.** A origem publica o resultado nas estruturas que já alimentam `pendencias_publicadas_por_dia`, o espelho e `minutos_fora_do_dia`. O TXT lê a mesma medida via `medir` e `pendencias_he_da_janela`. O limite da empresa continua decidindo se uma pendência **já medida** exige decisão. A falta de medida conserva a recusa existente. O ponto de cura é a produção da medida, antes de tela, PDF, retrato, Gestão e TXT. `app/ponto/motor_calculo_v2.py:2147`, `:2161`; `app/ponto/janela_he.py:203`; `app/ponto/services/espelho.py:729`, `:801`; `app/relatorios/pdf_espelho.py:628`; `app/ponto/services/he_pendente_lavrado.py:71`; `app/folha/porta_export.py:190`, `:236`, `:629`, `:1608`.

### REDs descritos pela regra

Os números da coluna de cadastro são **dados de teste**. O segundo cadastro em cada controle serve para fazer o mutante de limite fixo falhar. `CLAUDE.md:37`, `:39`; `app/docs/LEIS.md:138`, `:159`, `:617`.

| Caso | Cadastro e batidas da fixture | Resultado pela regra |
|---|---|---|
| **Marca, duas pontas e caso 13** | Marco `08:00–17:00`, pausa integral. Batidas externas `08:09 E / 16:51 S`. Testar Sindicato cadastrado com `5/10` e com `10/20`. | `5/10` → **9 min atraso + 9 min antecipada**, HE 0. `10/20` → **0 + 0**, HE 0. A entrada isolada `08:09 E`, com as outras marcas exatas, dá **9 min** no primeiro cadastro. As demais batidas e o cadastro efetivo do caso 13 estão [nao verificado]. `app/docs/BACKLOG.md:1843`; `app/docs/LEIS.md:113`, `:617`; `app/docs/PROMPTS.md:3636`. |
| **Teto do dia no Partido e teto do desconto** | Sindicato `5/10`. Marcos `08:00–12:00 / 13:00–17:00`. Batidas `08:04 / 12:04 / 13:04 / 17:00`. Janela desativada. | Quatro marcas somam **12 min** de variação absoluta. O intervalo permanece de 60 min e o dia tem 476 de 480 min. Desconto total **4 min**, HE **0**. A grade lê a decisão do conjunto, inclusive nas marcas que individualmente cabiam no limite. `app/docs/RELATO.md:1335`, `:1470`; `app/docs/LEIS.md:82`, `:113`. |
| **Semanal e integralidade** | Cinco dias de 528 min líquidos, `08:00–16:48`, janela desativada, Sindicato `5/10`. Seg–qui conforme cadastro e sexta com saída `17:03`. Controles de sexta `16:51` e `16:55`. | Respectivamente **15**, **0** e **7 min de HE50 na semana**. A sexta é julgada antes da reconciliação semanal. O teste de 15 pega o mutante do teto multiplicado por cinco. `app/docs/RELATO.md:1333`, `:1334`, `:1342`, `:1664`; `app/ponto/motor_calculo_v2.py:3851`. |
| **Pendência pequena na virada e porta real** | Turno ordinário `D 19:00–D+1 07:00`, pausa integral, saída da janela ativa, sem decisão ou extra declarada. E no marco e S `D+1 07:08`. Cadastro de D `10/20`, cadastro distinto em D+1 `5/10`. Controle muda somente o aplicável a D para `5/10`. | Primeiro caso: **0 min de HE pela variação e 0 de pendência**. Controle: **8 min de pendência**, HE automática **0**, tudo no dia D. Espelho, Gestão, retrato e `medir` concordam. O estado de consulta ausente continua distinguível de uma consulta respondida. `app/docs/LEIS.md:117`, `:119`; `app/ponto/janela_he.py:203`; `app/folha/porta_export.py:190`, `:629`, `:1608`. |
| **Tela e lote com ocupante da ata** | Sindicato `5/10`, marco E `08:00`, resposta e batida `08:09`. Ata em variante que corrige papel da marca e variante em que falta veredito. | Dia julgado: **9 min de atraso**, sem classificação de lote seguro por essa tolerância. Sem veredito: ausência de resposta ao julgamento do dia. Os vetos de vigência, slot e conflito continuam valendo. `app/docs/LEIS.md:119`, `:121`; `app/docs/RELATO.md:1654`, `:1664`, `:2292`; `app/chamados/services/validacao.py:1320`. |
| **Controle de escopo da pausa** | Escala `07:00–19:00`, pausa cadastrada 60 min, `intervalo_indenizavel=False`, só E `07:00` e S `19:00`. Controle com pausa batida `12:00–12:50`, fora de SDF. | Primeiro caso: **660 min líquidos, 0 HE e 0 intra indenizada**. Controle: **0 HE pela pausa e 10 min de intra indenizada**, pela regra do INTERVALO. A decisão de tolerância das marcas não substitui a valoração. `app/docs/LEIS.md:79`, `:80`, `:81`, `:82`; `app/docs/RELATO.md:1664`, `:1672`. |

### Matriz da conferência de 14/12, competência 11

O caminho do log em `logs/` está **[nao verificado]**. O anexo fornece os totais de referência `4/6/8` e a faixa `2–8 min`, sem linhas nominais. O RELATO registra outras medições da PAR, inclusive quatro pessoas da **comp. 09** e uma comparação com a árvore `5d599866a`. Essas referências não identificam as linhas desta conferência. `app/docs/RELATO.md:4604`, `:4607`, `:5531`.

| Recorte referido | Colab e dia | Cadastro e batidas | Valor pela regra por colab e dia |
|---|---|---|---|
| 4 colabs | [nao verificado] | [nao verificado] | [nao verificado] |
| 6 colabs | [nao verificado] | [nao verificado] | [nao verificado] |
| 8 colabs | [nao verificado] | [nao verificado] | [nao verificado] |

A faixa de minutos por si só não determina o resultado. A matriz precisa do dia do par, das marcas e seus papéis, do cadastro vigente e do estado da decisão. Cada linha deve declarar pontualidade, HE e pendência pela regra antes de comparar com o número medido. `app/docs/LEIS.md:117`, `:119`, `:121`, `:138`; `app/core/regua_cct.py:328`, `:366`; `app/ponto/janela_he.py:208`.

## (d) PROXIMO.md

> # TOLERANCIA-SEM-LEITOR
>
> **Estado.** Preparação v2 entregue para conferência de Ronald. A obra herda o caso do p31 e o dia e as pontas publicados pela PAR. A ligação da tolerância do Sindicato ao cálculo pertence a esta obra. `app/docs/BACKLOG.md:1843`, `app/docs/RELATO.md:4606`, `app/ponto/janela_he.py:203`.
>
> **Próximo.** Devolver as divergências do aval ao chat e recuperar o anexo nominal raspado da conferência da comp. 11 de 14/12. Caminho e matriz por dia [nao verificado]. Depois do pouso da PAR, partir da main pousada, reconferir os sítios e a dependência da valoração de pausa com o INTERVALO. As cópias c5–c20 estão superadas. `app/docs/RELATO.md:1899`, `:2292`; `app/docs/BACKLOG.md:1843`; `app/docs/PROMPTS.md:3636`.
>
> **Primeiro marco de construção.**

[truncado em 20000 de 23318 caracteres]

## 16/12 19:34 · sessao 429423cb38cb · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir o C9 e a borda sem fecho, depois rodar os REDs pelas portas | onde: app/ponto/motor_calculo_v2.py:3399

### BLOQUEIA

1. **O `sim` perde 60 min em dia comum.** Pela Gestão de HE, com cadastro `19–07`, previsto 720, batidas `20–13` e janela vigente com saída desativada, a pendência oferece **360 min**. Autorizar deve pagar **120/240** de HE50/100. Pela apuração do fechamento em memória, a pendência zera e saem **120/180**. O marco de 07h só é preservado após o `sim` no feriado simples. `app/ponto/portas/he.py:219,255` · `app/ponto/motor_calculo_v2.py:3399–3411` · `x_contrato_v6.md:141`
2. **Uma jornada posterior cala o aviso da borda.** No recálculo de novembro, feriado em 20/11, `20h–00h`, entrada aberta às `05h` e outro fechado `12h–16h` em 21/11. Deve preservar a lavra e avisar o DP, como no controle de três marcas. Em memória saíram **240 min aptos à escrita e zero aviso**, embora a entrada das 05h continue aberta e atribuída a 20/11. O fechamento só inspeciona o último turno. A borda básica do `v15_a_borda_calada` segue coberta pelo teste de três marcas. A execução do mutante literal fica [nao verificado]. `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:603–618,1199–1227` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91–110`
3. **O teto declarado deixa passar HE automática.** No recálculo 12x36 elegível, cadastro `19–07`, previsto 720, batidas `15–11`, consulta vazia. O par de **1.200 min** cabe nas 26 h e excede o teto declarado de **960**. Pela regra, fecha com C9 e **HE 0/0**. Em memória fechou sem C9 e publicou **120/360**. A distância das duas pontas suprime o sinal do teto, além de afastar a janela pela L-084. `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:61–75,1520,1568` · `app/ponto/motor_calculo_v2.py:2173–2191,1876–1899`

### Motor contra a tabela 2

| Funções | Linhas da main e veredito |
|---|---|
| `__init__`, `get_motor` | **841, 3928, 3997–4007**, liberado. `x_gabarito_e_limites_do_motor.md:47` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, foto e montagem em `calcular_mes` | **557–579, 650, 761–769, 970–985, 1569–1592, 2521–2533, 2562, 2599–2609, 3033–3042**, liberado. `x_gabarito_e_limites_do_motor.md:48–50` |
| `PeriodoCalculo`, `_publicar_particao`, `_saida_efetiva`, `Motor12x36.calcular_periodo` | **208–266, 281–285, 1837, 1860–1899, 1927–1948, 1965–1992, 2742–2745, 3053–3063, 3081–3101, 3121–3124**, liberado. A ponta ainda falha no item 1. `x_gabarito_e_limites_do_motor.md:51,53,56` |
| `calcular_mes`, identidade, troca, herança e admissão | **2630–2636, 2660–2667, 2678–2691, 2707, 3107**, liberado. O único delta do motor na v6_16 é a anotação de `pares_admitidos`. `x_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2892` |
| União e escritores do noturno, turno aberto, dobra e HE por jornada | **82–121, 430–462, 1089–1147, 1994–2016, 2783–2857, inserção antes de 2859, 3101, 3147–3167**, liberado. Nenhum hunk fora da tabela identificado no diff fornecido. `x_gabarito_e_limites_do_motor.md:54–62` |

### Controles e fila

- **Triagem.** A1 deu **5.100/0** na virada e 5.100 na janela conjunta. A2 entregou ao O85 os quatro PKs do herdeiro e só os dois do primeiro par no controle de órfão. A4 passou no feriado do teste e falhou em dia comum. A5 deu **90/480** noturnos de relógio nos dois controles. Sustentam-se A3, **240/0** no feriado simples sem `sim`, A6, **T300/HE50 60** na pausa curta, e A7 como portão de pouso. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62–90,136–224,274–301` · `x_triagem_da_volta_anterior.md:9–15`
- **Dia e faixa.** No vetor de dois pares de 240 min, a 5 h o segundo herda D apenas com feriado em D, inclusive com ambos feriados. Com feriado só em D+1, dia comum, 6 h exatas ou 7 h, fica em D+1. A troca reconhecida precede a herança. Com P120, um par de 360 deu **120/120**. Dois ou três pares disjuntos, de 240 cada e julgados como jornadas distintas, dão **240/0** ou **360/0**. A 26 h fechou; 26 h + 1 s separou. Matriz completa de troca de classe, folga, limbo e DSR [nao verificado]. `app/ponto/services/fechamento.py:173–189` · `app/ponto/motor_calculo_v2.py:2173–2191,2903–2980,3192–3277` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:103–172`
- **Carga.** Avança 32 h por lado até fronteira ou consulta vazia. Sem batidas, não expande. Um aberto isolado fez duas consultas de borda. Uma sequência sintética de 961 marcas fez **90 consultas de borda e 46 juízos**, relendo 23.159 marcas ao todo. Cada faixa com marcas também carrega células e feriados. Ordena por instante e usa a mesma busca na competência corrente, sem limite por `agora`. Custo de banco em lote real [nao verificado]. `app/ponto/janelas.py:22–81` · `app/ponto/services/fechamento.py:230–265` · `app/ponto/turnos.py:434,3100–3109`
- **Foto e leitores.** A reconta relê os insumos de uma pessoa sob as travas, com o mesmo `agora` e as mesmas opções. Devolve contagem ou mapa, reaproveita os coletores de furos e avisos e respeita o veto antes de recontar. Leitura pura fica fora desse ramo. O juiz fornece PKs, instantes, pausa e C9. O motor resolve o dia financeiro e publica minutos. Calculador e lavra convertem para horas, com DSR e banco no ajuste. Espelho e Gestão leem a ponta em segundos, mas consultam o estado vigente à parte. A lista C9 usa o dia geométrico do carimbo. Igualdade ponta a ponta, idempotência das lavras, paridade integral com a main em 08–10 e nos outros motores, corrida real, impacto e quatro gravados [nao verificado]. `app/ponto/services/fechamento.py:1342–1403,1873–1876,2454–2458` · `app/ponto/calculador/alimentacao.py:554–578` · `app/ponto/services/dia_pago.py:221–233,406–407` · `app/ponto/services/espelho.py:729–731,941–950` · `app/ponto/services/he_pendente_lavrado.py:99–112` · `app/ponto/services/teto_na_lista.py:90–115`
- **Fila 1, virada 10→11.** Reproduzi **480/240** com versão antiga seguida da atual, onde crédito único daria **480/0**. Vale a decisão de seguir sem mecanismo. A medida tem zero candidatos na virada observada das empresas 1–4. Conciliação do pago pelos PKs, fechos que o teto legado separou e dezembro completo [nao verificado]. `x_medida_da_virada.txt:3–27` · `x_decisao_da_lei.md:25–34`
- **Fila 2, reentrada.** O caso estável se encerra quando as fotos igualam. O ramo, isolado em memória com foto inicial `{}` e releitura `None` a cada tentativa, chegou a `RecursionError`. Essa alternância sob travas reais [nao verificado]. `app/ponto/services/fechamento.py:1199–1227,1379–1396`

Passaram **6 testes sem banco e 54 testes de análise estática**, estes com `SimpleTestCase` substituído em memória. O relógio do O85, os dublês e o recorte foram conferidos na árvore. A suíte Django e a aprovação reentrante da volta 6 [nao verificado]. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:53–81` · `app/ponto/tests/test_razao_sobra_fechamento.py:135–165` · `app/core/tests/test_medida_turno_do_par.py:511–567` · `app/ponto/tests/test_contract_no_batida_date.py:466` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:118` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:322–367`

## 16/12 19:31 · sessao 395cda88b117 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: alinhar o selo às portas do TXT e corrigir os vetos do retrato e do ensaio | onde: app/folha/porta_export.py:568

**BLOQUEIA**

1. **O selo barra um TXT certo.** Em 11 aberta, A está sem código Domínio e a consulta de HE falha durante `selo_leitores_no_mesmo_numero`. B tem `0150=50` válido. A classificação exclui A, mas o selo conta sua falha e as duas portas entregam **zero TXT**. O devido é emitir B e avisar o DP sobre A. No POST, a recusa do selo vem antes da coleta do aviso. Reproduzi em memória a inclusão indevida no selo. Regressão da PAR. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` · `app/folha/export.py:986` · `app/folha/porta_export.py:568–597,1555–1564,1603–1612` · `app/folha/views.py:146–150,195–207`
2. **O cron congela a linha Comercial junto com a elegível.** Em 11 paga sem TXT, A é 12x36 atual e B é Comercial, com um novo `furo_espelho`. Pela matriz, A conserva o retrato e B recebe o motivo novo. `lavrar_retrato_folha --apply` grava **zero linhas** para ambos. Reproduzi o veto em memória. A main gravava o retrato da empresa. `x_decisao_da_lei.md:5–17` · `app/config/crons.py:1769` · `app/folha/retrato_folha.py:1215–1244` · `app/folha/management/commands/lavrar_retrato_folha.py:68–88`
3. **O ensaio perdeu o TXT de comparação.** Em 11 entregue ou paga, `regerar_txt_dominio` sem `--aplicar`, com `0150=50` válido, deve gerar **um NOVO de ensaio e zero registros**, como na main. A conferência devolve **zero arquivos** antes de chegar à publicação do ensaio. Reproduzi a recusa em memória. `x_entregas.md:8` · `app/folha/management/commands/regerar_txt_dominio.py:159–185` · `app/folha/porta_export.py:1597–1602`
4. **O aviso ainda pode sumir ou se repetir.** Em 11 aberta, A sem código tem falha de HE e B tem `0150=50`. Se o disco falha ao preparar a pasta do `--aplicar`, a exceção desfaz a **única pauta** de A e interrompe as próximas empresas. O devido é preservar a lavra e **um aviso** com motivo, batidas e escala. O POST também pode desfazer avisos por exceção que escape do `atomic` externo. Em memória, HE → previsto → mesma falha de HE publicou **três textos para duas causas**, numa raiz. O aviso é obrigação da PAR. `x_leis.txt:1` · `app/folha/management/commands/regerar_txt_dominio.py:109–138` · `app/folha/views.py:103–105,195–209` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:87–117`

**FILA**

- O comparador aceitou em memória a mesma `8792=1` com duas datas distintas. A linha `11` não carrega matrícula. `app/folha/export.py:215–254` · `app/folha/porta_export.py:1572–1587`
- Com classificação `entra` e zero eventos no lote inteiro, o POST pode aprovar antes de devolver “Nenhum evento”. O comando sai sem registro. O POST já seguia essa ordem na main. `app/folha/views.py:243–277` · `app/folha/management/commands/regerar_txt_dominio.py:169–179` · `x_diff_producao.txt:1`

**Conferência.** Mensal, diária e ajuste seguem **L** em 08–10, com **G** onde coexistem guarda e TXT vigente. Desde 11, **V** preserva o mensal inteiro da pessoa mista, e a ata consulta a elegibilidade por dia e admite fato novo. Aprovação e reabertura gravam o carimbo, e a restauração mantém a guarda histórica. Falha reconhecida de HE ou previsto preserva mensal e DiaPago, e o recálculo segue para a próxima pessoa. Sob as travas, uma foto de HE diferente dispara nova apuração. `app/ponto/services/fechamento.py:1197–1228,1342–1396,1888–2009` · `app/ponto/services/dia_pago.py:414–421,507–520` · `app/ponto/services/cartorio.py:1316–1348`

As duas portas comparam presença e linhas `10` por matrícula elegível. A ausência unilateral e a rubrica fora do catálogo depois de selo verde estão cobertas. O POST e o `--aplicar` seguram Empresa até o registro. A publicação do lote de holerites toma Empresa antes de Colaborador e do lote. A recusa final desfaz a aprovação do POST. No comando, o commit precede o arquivo e o anúncio `NOVO`. Se a escrita falha, o registro fica e o retry busca também os substituídos pela trilha. Corridas em PostgreSQL [nao verificado]. `app/folha/views.py:138–215,248–309` · `app/folha/management/commands/regerar_txt_dominio.py:47–79,109–130,203–219` · `app/holerite/management/commands/processar_lote_holerite.py:137–156` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136–224`

**v6_16.** Em memória, passaram 43 testes da catraca, oito do contrato de data e seis dos recortes da razão. Catraca **55**, dívida **48**. O hunk do motor é só anotação. A borda do mutante antigo segue coberta pelo teste que exige **4 h preservadas e uma pauta com as três batidas**. Os testes novos usam relógio congelado e esperados fixos, como **30 min → `0150=50`**. Suíte Django, mutantes pelas portas e impacto de produção 11/12 [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:135,537` · `app/ponto/tests/test_contract_no_batida_date.py:445,465–559` · `app/ponto/motor_calculo_v2.py:2892` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91–108` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:131–142`

## 16/12 19:28 · sessao 7c2335cec44b · O10-D-PERMUTA-RECIPROCA · leitura · origem=Code

RESUMO: achado 2 | proximo: adaptar a obra na juncao_j2 | onde: app/ponto/portas/celula.py:703

**Decisão (a), para esta junção.** A obra deve adquirir **Colaborador → carta (`Ausencia`) → `CelulaDia`**. Colaborador antes da célula segue `editar_dia` e o Plano de Folgas. Colaborador antes da carta segue a porta de ausência após a LOST-UPDATE-AUSENCIA. Carta antes da célula é a escolha local da junção, que conserva a ordem relativa dessas duas travas na obra. As duas inversões estão na obra em relação a essas portas da main. A ordem geral entre colaborador e célula em todos os escritores segue aberta no `MAPA-TRAVAS`. `app/ponto/portas/celula.py:701`, `app/ponto/portas/celula.py:712`, `app/escala/views_plano_folgas.py:115`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:97`, `bdbff7c4a:app/ponto/portas/celula.py:754`, `bdbff7c4a:app/ponto/portas/celula.py:1016`, `app/docs/BACKLOG.md:2196`.

### O que está escrito

- **Ordem do fio.** O aval DESENHO v5 (6), transcrito em `PerguntaDisputa.trava_na_ordem`, fixa **Colaborador → Disputa → Chamado → Pergunta**, cada grupo por PK crescente. O helper é o ponto único de aquisição explícita dessas quatro travas. Aceita a coleção dos colaboradores no topo do ato e usa `select_for_update(no_key=True)` para eles. Carta e `CelulaDia` ficam fora desse conjunto. `app/chamados/models.py:3150`, `app/chamados/models.py:3183`, `app/chamados/models.py:3202`, `app/chamados/models.py:3211`, `app/chamados/models.py:3224`, `app/chamados/models.py:3228`, `app/ponto/services/cadastro_futuro.py:8`.
- **DP-LOTE-SEM-TRAVA e LOST-UPDATE-AUSENCIA.** A “ordem da casa” citada para a justificativa se materializa como dono e fio antes da Justificativa. Na ausência, a ordem do ato é **Empresa, quando precisa adquiri-la → Colaborador → Ausência**. `decidir` chama `_abrir_ato`, que trava os donos antes de reler a carta com `FOR UPDATE OF self`. O selo da LOST-UPDATE também cobre a entrada com o colaborador já travado. Esses precedentes resolvem a posição da carta em relação ao colaborador, enquanto o corte da permuta define a unidade de quatro células e duas trocas no mesmo `atomic`. `app/docs/RELATO.md:5112`, `app/docs/BACKLOG.md:2488`, `app/ponto/services/justificativa.py:155`, `app/ponto/services/justificativa.py:348`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:281`, `app/docs/BACKLOG.md:2665`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:97`, `app/ponto/services/ausencia.py:1207`, `app/ponto/tests/test_lost_update_ausencia_c3.py:95`, `app/docs/BACKLOG.md:2780`.
- **Precedente para a junção.** Em `RESPOSTAS-B3-2211-1930`, o aval da [nome] mandou seguir a ordem da main e encaminhou o ciclo dos chamadores ao `MAPA-TRAVAS`. O BACKLOG registra esse mapa como leitura, depois contrato, depois cura. O corte da O10-D autoriza compor pela porta existente, sem autoridade nova. Pelo MENOS-E-MAIS, basta mover as aquisições que a obra já faz e reutilizar o helper. Uma mudança geral da main pertence ao `MAPA-TRAVAS`. `app/docs/PROMPTS.md:2801`, `app/docs/BACKLOG.md:2196`, `app/docs/BACKLOG.md:2819`, `app/docs/CORTES.md:597`, `CLAUDE.md:175`, `CLAUDE.md:204`.

### Censo da main

| Sítio | Ordem na mesma transação |
|---|---|
| `editar_dia`, inclusive pela tela de feriado | **Colaborador → célula**, se houver vínculo. A tela chama essa mesma porta. `app/ponto/portas/celula.py:701`, `app/ponto/portas/celula.py:712`, `app/ponto/views.py:3738`. |
| `trocar_plantao` | **Cartas por PK → colaborador do primeiro lado → célula desse lado → colaborador do segundo lado → célula desse lado**, quando os dois passam pelas guardas. A main chama `editar_dia` por `(colaborador_id, data)`. Aqui já existe a inversão **carta → colaborador** frente a `decidir`. `app/ponto/portas/celula.py:789`, `app/ponto/portas/celula.py:794`, `app/ponto/portas/celula.py:807`, `app/ponto/portas/celula.py:703`, `app/ponto/services/ausencia.py:97`. |
| Plano de Folgas confirmado, individual e em lote | **Empresa → colaboradores por PK → vínculos → células**. A célula é travada por `editar_dia` na edição confirmada ou pelo alcance das geradas na regeneração futura. `app/escala/views_plano_folgas.py:115`, `app/escala/views_plano_folgas.py:153`, `app/escala/views_plano_folgas.py:214`, `app/escala/views_plano_folgas.py:245`, `app/escala/folgas.py:399`, `app/escala/folgas.py:418`, `app/ponto/services/cadastro_futuro.py:32`. |
| `regenerar_futuras_do_cadastro`, inclusive propagação de template | **Células por `(colaborador_id, data)` → colaborador**, quando a regeneração chega a um caminho que pede o dono e o chamador ainda não o tem. A regeneração sozinha pode tomar o colaborador **antes** da escrita de célula no ramo de cobrança. Também pode pedi-lo **depois** da escrita pelo marcador de cobrança órfã. No wizard, a passagem histórica antecede a futura e pode já ter travado o mesmo dono. `app/ponto/services/cadastro_futuro.py:52`, `app/ponto/services/cadastro_futuro.py:65`, `app/ponto/portas/celula.py:264`, `app/ponto/portas/celula.py:275`, `app/ponto/portas/celula.py:352`, `app/ponto/portas/celula.py:369`, `app/ponto/management/commands/gerar_celulas.py:263`, `app/chamados/models.py:514`, `app/escala/services/cadastro_tipo.py:324`, `app/escala/services/cadastro_tipo.py:330`, `app/escala/services/cadastro_tipo.py:372`. |
| `sincronizar_foto_futura_do_calendario` | **Vínculo → células → colaborador**, quando a regeneração subsequente chega à trava do dono e ele ainda não está travado. `app/escala/folgas.py:667`, `app/escala/folgas.py:671`, `app/escala/folgas.py:688`, `app/ponto/services/cadastro_futuro.py:65`. |
| Vínculo, em `reverter_para_snapshot` e `desfazer_ajuste_do_sistema` | **Vínculos → células de referência**. Os dois `select_for_update` de célula herdam `Meta.ordering = ['colaborador', 'data']` e usam a consulta sem `of=`. É o JOIN que o helper de cadastro futuro evita para não travar também o colaborador na mesma consulta. A ordem interna dessas duas tabelas no SQL efetivo está [nao verificado]. Na recusa do aceite, há ainda a aquisição explícita do colaborador na transição do chamado depois do snapshot. `app/colaboradores/services/vinculo.py:1023`, `app/colaboradores/services/vinculo.py:1031`, `app/colaboradores/services/vinculo.py:1138`, `app/escala/models.py:1976`, `app/ponto/services/cadastro_futuro.py:14`, `app/chamados/services/acoes_chamado.py:142`, `app/chamados/services/acoes_chamado.py:155`, `app/chamados/models.py:304`. |
| Resolver e cartório, quando escrevem a célula | **Colaborador → escrita da célula** no veredito humano e na lavra com releitura sob o dono. No cartório, a Empresa precede o colaborador quando a trava da entrega é adquirida ali. `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/veredito_celula.py:236`, `app/ponto/services/cartorio.py:1067`, `app/ponto/services/cartorio.py:1091`, `app/ponto/services/cartorio.py:2212`, `app/ponto/portas/celula.py:1121`. |

### DECISÕES para `juncao_j2`

1. **`ours=main` em `editar_dia`.** Conservar a aquisição do colaborador antes da célula e a passagem de `agora` pela borda do ato composto. Encaixar de `theirs=obra` a identificação da permuta e o adiamento dos efeitos para o commit do ato inteiro. `app/ponto/portas/celula.py:643`, `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:712`, `app/ponto/portas/celula.py:775`, `bdbff7c4a:app/ponto/portas/celula.py:754`, `app/docs/BACKLOG.md:2780`.
2. **`theirs=obra` em `trocar_plantao` e `permutar_plantoes`, com as travas reordenadas.** No `atomic` externo, adquirir **os dois colaboradores juntos, por PK**, com `PerguntaDisputa.trava_na_ordem`. A seguir, travar e reler **as duas ou quatro cartas por PK**, conferindo os donos e os papéis sob trava. Depois, travar **todas as células existentes do ato por `(colaborador_id, data)`**, antes das guardas da permuta e da primeira escrita. As chamadas internas às duas trocas e a `editar_dia` reencontram as linhas já travadas pelo ato externo. A trava dos dois donos também precede qualquer criação de célula ausente. `app/chamados/models.py:3150`, `app/chamados/models.py:3183`, `app/ponto/services/ausencia.py:97`, `app/ponto/portas/celula.py:703`, `app/ponto/portas/celula.py:725`, `bdbff7c4a:app/ponto/portas/celula.py:754`, `bdbff7c4a:app/ponto/portas/celula.py:1016`.
3. **Substituir a asserção de `:394` por `['colaborador', 'carta', 'celula']`.** Tanto o coletor de SQL quanto a sonda das guardas precisam reconhecer `FOR NO KEY UPDATE`. Conferir a consulta inicial com os **dois PKs** e seu `ORDER BY`, além da ordenação das cartas e das células. `bdbff7c4a:app/ponto/tests/test_o10d_permuta_reciproca.py:394`, `app/chamados/models.py:3202`, `app/ponto/tests/test_lost_update_ausencia_c3.py:32`.

**RED da ordem, descritos**

- **Troca isolada.** Inverter os papéis em relação aos PKs e exigir os dois donos na primeira aquisição, seguidos de cartas e células, antes da primeira escrita. Deve falhar com carta primeiro, célula primeiro ou aquisição de um dono por vez. `app/ponto/portas/celula.py:794`, `app/ponto/portas/celula.py:807`, `app/chamados/models.py:3183`, `bdbff7c4a:app/ponto/tests/test_o10d_permuta_reciproca.py:394`.
- **Permuta.** Com quatro células existentes, exigir a mesma sequência e conferir que o conjunto completo está travado antes das guardas e da primeira troca. Repetir com uma célula ausente e exigir a trava dos dois donos antes do `INSERT`. Deve falhar se só o primeiro par for pré-travado ou se a trava dos donos descer para depois das guardas. `bdbff7c4a:app/ponto/portas/celula.py:1016`, `bdbff7c4a:app/ponto/tests/test_o10d_permuta_reciproca.py:394`, `app/ponto/portas/celula.py:725`.

Ocorrência de deadlock em produção, SQL executado, RED, mutantes, suítes e confirmação independente do hash da cópia [nao verificado].

## 16/12 19:27 · sessao 5cccfa321620 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado 3 | proximo: comparar entrada e timeout nas duas copias | onde: bin/codex_pergunta.sh:121

1. **O teto de anexos corta o conjunto já raspado em 300.000 bytes, sem aviso nem rc próprio.** A recusa de bytes inválidos em UTF-8 vem do raspador. A cópia não tem um filtro geral de binários. (`bin/codex_pergunta.sh:163-165`, `bin/codex_pergunta.sh:873-884`, `bin/raspar_publico.py:25-40`)
2. **A sonda padrão do wrapper vai a prod.** O wrapper passa só o arquivo. `--sombra` é opção do envelope chamado diretamente. Nesta fatia, “em sombra” é a comparação sobre cópias descrita no item 5 do `x_aval.txt` fornecido. (`bin/codex_pergunta.sh:114-121`, `bin/codex_pergunta.sh:876-878`, `bin/sonda_leitura.sh:55-71`, `bin/sonda_leitura.sh:93-105`)
3. **O protocolo de saída depende da fase.** O `75` identificado como `LIMITE` tem trilha própria. O marcador do construtor só aparece após a instalação do trap, e o `.rc` só é tentado depois de `ini` e com a trava da resposta tomada. (`bin/codex_pergunta.sh:463-476`, `bin/codex_pergunta.sh:547-548`, `bin/codex_pergunta.sh:800-829`, `bin/codex_pergunta.sh:1148-1167`)

## 1. Mapa das guardas

Na coluna de leitores, **painel** é o leitor do rc já gravado em `chamadas.log`, a partir de `ini`/`fim`. Ele lê o número e ignora o décimo campo, `motivo`. **CENSO-RC** é o marcador `CODEX_RESULTADO` em stderr. O selo confere a última linha contra o exit status. Um consumidor automático desse marcador em produção fica [nao verificado]. (`bin/codex_limite_estado.py:49-68`, `bin/codex_limite_estado.py:82-89`, `bin/codex_pergunta.sh:475`, `bin/tests/test_codex_n_vagas.sh:350-353`)

| Guarda | O que protege | rc e mensagem | Quem lê o rc ou seu efeito | Redundância |
|---|---|---|---|---|
| **CLI, origem e obrigatórias** (`bin/codex_pergunta.sh:112-144`) | Forma da chamada, pergunta legível e resolvida, repositório e ref de commit válidos. `CODEX_OBRA` e `CODEX_PAPEL` são obrigatórios e sem default. A obra só ganha a restrição `[A-Z0-9-]+` no construtor. (`.claude/skills/codex-e-agentes/SKILL.md:16-21`, `bin/codex_pergunta.sh:552`) | `2`, com `uso:`, `pergunta ilegivel`, `repo vivo ilegivel`, `hash invalido` ou a variável obrigatória. Saídas dessa fase antecedem `ini` e o trap do construtor. (`bin/codex_pergunta.sh:121-144`, `bin/codex_pergunta.sh:548`, `bin/codex_pergunta.sh:857-858`) | Leitor automático desse `2` inicial [nao verificado]. `rito.py` monta o comando e o hook de Stop lê processo, argv e ambiente para provar censo vivo. (`bin/rito.py:50-83`, `bin/hook_stop_fila1.py:863-907`) | `rito.py` antecipa parte das validações no seu caminho. O wrapper continua sendo a porta da chamada direta. (`bin/rito.py:50-83`, `bin/codex_pergunta.sh:121-144`) |
| **Papéis, flags e executor** (`bin/codex_pergunta.sh:144-146`, `bin/codex_pergunta.sh:549-553`, `bin/codex_pergunta.sh:1073-1090`) | `leitura`, `censo`, `verificador` e `sonda` usam a cópia por hash e sandbox `read-only`. Construtor exige `--construtor <wt>`, veda `--sonda`, recebe escrita em `wt/app` e `wt/bin` e tem rede desabilitada. `--encadeia` exige as duas marcas de construtor. (`.claude/skills/codex-e-agentes/SKILL.md:16-25`, `bin/codex_pergunta.sh:860-870`) | Combinação fora da regra dá `2`, com a flag ou o papel na mensagem. As recusas do ramo após o trap recebem `PRE_CHECK`. Falha no `git archive` dá `3`. (`bin/codex_pergunta.sh:146`, `bin/codex_pergunta.sh:189`, `bin/codex_pergunta.sh:548-553`, `bin/codex_pergunta.sh:861-870`) | Selos de wrapper e painel quando há `ini`. O hook usa papéis para suas próprias regras e a prova de vida do censo. (`bin/tests/test_codex_pergunta.sh:979-983`, `bin/codex_limite_estado.py:82-89`, `bin/hook_stop_fila1.py:863-907`) | A lista de papéis e a tabela de timeout têm o mesmo domínio hoje. O `default` da tabela é defesa para futuras mudanças. Sandbox restringe execução, inventário julga o resultado. (`bin/codex_pergunta.sh:144-161`, `bin/codex_pergunta.sh:1071-1079`, `bin/codex_pergunta.sh:1123-1139`) |
| **WT, registro e base do construtor** (`bin/codex_pergunta.sh:641-662`, `bin/codex_pergunta.sh:736-741`, `bin/codex_pergunta.sh:1039-1046`) | WT absoluta, canônica, irmã do repositório com nome da obra e seis dígitos. Exige `app` e `bin` canônicos, `.git` regular sem link, registro, common-dir e backpointer próprios. Exige `HEAD == hash` e inventário vazio. O incidente do `grep -q` com `pipefail` em lista longa está registrado no código. (`bin/codex_pergunta.sh:641-662`, `.claude/skills/codex-e-agentes/SKILL.md:43-45`) | `2 PRE_CHECK` com a condição recusada, inclusive `base velha` ou `nao esta limpa`. Na revalidação, `2 REVALIDACAO` se a WT mudou. (`bin/codex_pergunta.sh:736-741`, `bin/codex_pergunta.sh:1046`) | Selos de base, revalidação e links. Painel para o `2` pós-`ini`. (`bin/tests/test_codex_pergunta.sh:287-360`, `bin/tests/test_codex_n_vagas.sh:586`, `bin/codex_limite_estado.py:82-89`) | `HEAD == hash` também é julgado pelo inventário. A guarda explícita dá `base velha` antes da varredura. Revalidação após espera e inventário final cobrem momentos distintos. (`bin/codex_pergunta.sh:353-354`, `bin/codex_pergunta.sh:736-741`, `bin/codex_pergunta.sh:1039-1046`, `bin/codex_pergunta.sh:1123-1139`) |
| **Censo antes da vaga** (`bin/codex_pergunta.sh:664-669`) | O disjuntor julga a abertura na raiz do repositório de origem usando obra, PID, hash, pergunta e anexos resolvidos. A via do wrapper concentra a decisão de censo da chamada. (`bin/disjuntor.py:3754-3775`, `bin/disjuntor.py:4743-4787`) | Qualquer rc diferente de `0` do juiz vira `2 PRE_CHECK`, `CENSO da obra … recusado`, antes da vaga e de `ini`. (`bin/codex_pergunta.sh:669`, `bin/codex_pergunta.sh:671-690`, `bin/codex_pergunta.sh:857-858`) | O wrapper lê o rc do juiz. O selo verifica a recusa do wrapper. (`bin/codex_pergunta.sh:669`, `bin/tests/test_codex_pergunta.sh:262-278`) | O PreToolUse deixou de julgar o censo dessa via. O juiz continua compartilhado com a via Agent. (`bin/disjuntor.py:3752-3775`, `bin/disjuntor.py:4743-4749`) |
| **Inventário, `PROIBIDOS` e `JUIZ-FECHADA`** (`bin/codex_pergunta.sh:254-365`, `bin/codex_pergunta.sh:1123-1139`) | Cruza status, ignorados e varredura de FS com modo/blob da base. Cobre `.git` aninhado, arquivos especiais, links, autoload, crons, segmento `models/`, `.claude/`, `CLAUDE.md`, `.git*`, compose, env e fora de `app/`/`bin/`. O juiz fechado cobre 12 caminhos e os selos que os nomeiam no texto da WT **ou** da base. `bin/` comum, migrations, `models.py` e testes podem passar. A cláusula pétrea posterior distingue vigência da regra e pouso do instrumento. (`bin/codex_pergunta.sh:274-365`, `CLAUDE.md:279-305`, `app/docs/CORTES.md:681-682`, `app/docs/LAPIDES.md:959-971`) | Juiz interno `0` para limpo ou só `TOCADO`, `3` para `PROIBIDO` e falha em leitura sobe como erro. Antes do Codex, exige `0` e saída vazia, sob pena de `2`. No fim, inventário proibido ou falho dá `3 INVENTARIO`, `.inventario` e `.recusa`, sem `.id` novo. `3 LEASE_PERDIDA` tem precedência e a recusa manda preservar a WT. (`bin/codex_pergunta.sh:345-365`, `bin/codex_pergunta.sh:739-741`, `bin/codex_pergunta.sh:1039-1046`, `bin/codex_pergunta.sh:1123-1147`, `bin/codex_pergunta.sh:1175-1183`) | Code lê `.recusa` por conduta. O disjuntor lê tags e executa o bloco `JUIZ-FECHADA` para decidir a via Opus. Esse leitor consome a regra. Leitor automático de `.recusa` [nao verificado]. (`.claude/skills/codex-e-agentes/SKILL.md:43-47`, `bin/disjuntor.py:3991-4030`, `bin/disjuntor.py:4100-4116`) | Um juiz para três fases. Status e FS se sobrepõem deliberadamente. `JUIZ-FECHADA` cobre conteúdo de selos e complementa as regex de caminho. (`bin/codex_pergunta.sh:254-261`, `bin/codex_pergunta.sh:293-302`, `bin/codex_pergunta.sh:315-365`) |
| **Anexo, binário e 300 KB** (`bin/codex_pergunta.sh:115`, `bin/codex_pergunta.sh:163-165`, `bin/codex_pergunta.sh:873-884`) | Exige arquivo regular e resolve o caminho. Agrega saída da sonda e anexos em ordem, raspa como `SESSAO.md` e corta o resultado a **300.000 bytes**. UTF-8 inválido falha no raspador. O registro orienta somar e dividir anexos por conduta. (`bin/raspar_publico.py:25-40`, `app/docs/BACKLOG.md:3332`) | `2` para argumento faltante, anexo ilegível pela guarda inicial ou caminho irresolúvel. `4 raspagem recusou` se o raspador sai com erro. Truncamento sem aviso e sem rc próprio. O `cat` tardio e o `head` carecem de teste explícito de status nessa sequência. (`bin/codex_pergunta.sh:115`, `bin/codex_pergunta.sh:163-165`, `bin/codex_pergunta.sh:880-884`) | Painel lê o `4` via `fim`. Selos conferem rc e prompt. `ANEXO-ENXUTO` é uma guarda externa por nome e volta, acionada no PreToolUse. (`bin/codex_limite_estado.py:82-89`, `bin/tests/test_codex_sonda.sh:105-131`, `bin/disjuntor.py:2863-2865`, `bin/disjuntor.py:2992-2999`) | Verificação inicial, UTF-8 e teto tratam condições diferentes. O censo do construtor também lê anexos para julgar abertura e usa `errors='replace'`. (`bin/disjuntor.py:4759-4770`, `bin/raspar_publico.py:28`, `bin/codex_pergunta.sh:883-884`) |
| **Sonda prod × sombra e raspagem** (`bin/codex_pergunta.sh:162`, `bin/codex_pergunta.sh:551`, `bin/codex_pergunta.sh:832-851`, `bin/codex_pergunta.sh:873-884`) | O Code executa o envelope único antes do CLI. O cabeçalho registra o incidente do sandbox read-only. O envelope próprio escolhe prod ou sombra por argv e confere a propriedade do arquivo pelo fd. A pergunta no log tem raspagem separada e pode ser retida. (`bin/codex_pergunta.sh:21-27`, `.claude/skills/codex-e-agentes/SKILL.md:16-20`, `bin/sonda_leitura.sh:66-105`, `bin/codex_pergunta.sh:841-852`) | `2` para arquivo inválido ou sonda de construtor. `4` para lista de nomes inválida, falha do envelope ou falha de raspagem do dado, sem executar o CLI. Na raspagem da pergunta para o log, a falha põe `[pergunta retida: raspagem indisponivel]`. (`bin/codex_pergunta.sh:162`, `bin/codex_pergunta.sh:551`, `bin/codex_pergunta.sh:841-852`, `bin/codex_pergunta.sh:873-884`) | Selos e painel. O wrapper lê o rc do envelope e o converte em `4`. (`bin/tests/test_codex_sonda.sh:105-131`, `bin/codex_limite_estado.py:82-89`, `bin/codex_pergunta.sh:877-878`) | Papel, alvo do envelope e raspagem são decisões distintas. `SONDA_ARVORE` escolhe o código montado, enquanto o modo do envelope seleciona o banco. (`bin/codex_pergunta.sh:551`, `bin/sonda_leitura.sh:93-105`, `bin/sonda_leitura.sh:225-240`) |
| **Vagas, sítio e provisão** (`bin/codex_pergunta.sh:127-138`, `bin/codex_pergunta.sh:553-565`, `bin/codex_pergunta.sh:671-704`) | Vaga por repositório, derivada do common-dir. Reserva caminhos de vaga, pausa e trilha contra colisões de resposta. `N` e prazo da meta vêm do blob em `refs/heads/main`. Meta e vagas precisam estar provisionadas como arquivos regulares com um link. Universo da cópia é 4. (`bin/codex_pergunta.sh:127-138`, `bin/codex_admissao.py:54-70`, `.claude/skills/codex-e-agentes/SKILL.md:47-52`) | `2` para nome reservado, topologia sem sítio no construtor, configuração inválida, provisão ou titular inválido. `75 SEM_VAGA` se o titular não obtém vaga. (`bin/codex_pergunta.sh:137-138`, `bin/codex_pergunta.sh:553-565`, `bin/codex_pergunta.sh:675-704`) | Selos leem status e motivo. ESTADO lê `vagas.log` e o juiz de trabalho vivo usa projeção e `flock`. (`bin/tests/test_codex_n_vagas.sh:350-353`, `bin/codex_vagas_estado.py:22-53`, `bin/rc_sem_colher.py:735-763`) | A reserva de nomes protege inodes partilhados, além da restrição geral a `logs/`. Lock de vaga é autoridade. JSON é projeção. (`bin/codex_pergunta.sh:127-138`, `bin/codex_pergunta.sh:232-250`, `bin/codex_pergunta.sh:691-695`, `bin/codex_pergunta.sh:744-751`) |
| **Lease, `SEM_VAGA`, `MESMA_WT` e fecho** (`bin/codex_pergunta.sh:697-710`, `bin/codex_pergunta.sh:510-546`, `bin/codex_pergunta.sh:1034-1038`) | Titular escolhe menor vaga livre `k ≤ N`, conta ocupadas no universo inteiro e trava o inode do diretório da WT. Os fds da lease seguem para o executor. `CONFERE` revalida inodes e N antes de GO. No fecho, prova de vida e id protegem o registro de um novo titular. (`bin/codex_admissao.py:194-217`, `bin/codex_admissao.py:219-295`, `bin/codex_pergunta.sh:395-402`, `bin/codex_pergunta.sh:527-546`) | `2 MESMA_WT`, `75 SEM_VAGA` também no `N+1`, `2 REVALIDACAO` no `CONFERE` negado, `3 LEASE_PERDIDA` pós-GO nas condições do trap ou do inventário. Falha de trilha na abertura dá `3 FALHA_TRILHA`. Falha da trilha de fecho eleva sucesso a `3`. Sinais tratados saem `128+sinal`, `SINAL`. (`bin/codex_pergunta.sh:490-493`, `bin/codex_pergunta.sh:519-546`, `bin/codex_pergunta.sh:701-710`, `bin/codex_pergunta.sh:747-750`, `bin/codex_pergunta.sh:1034-1038`, `bin/codex_pergunta.sh:1128-1139`) | Selos de admissão e fecho, ESTADO pela trilha, `rc_sem_colher` pela lease viva. A ACORDA também usa o titular e o protocolo. (`bin/tests/test_codex_n_vagas.sh:586-620`, `bin/codex_vagas_estado.py:22-53`, `bin/rc_sem_colher.py:735-763`, `bin/acorda.py:148-208`) | “Sem k livre” e `N+1` cobrem casos distintos na drenagem. Lease da WT e `.lock` serializam recursos diferentes. (`bin/codex_admissao.py:244-269`, `bin/codex_pergunta.sh:710`, `bin/codex_pergunta.sh:973-993`) |
| **Pausa, meta e `PORTAO`** (`bin/codex_pergunta.sh:480-481`, `bin/codex_pergunta.sh:567`, `bin/codex_pergunta.sh:683-690`, `bin/codex_pergunta.sh:711-735`, `bin/codex_pergunta.sh:1029-1033`) | Meta serializa admissão e autorização. Flag e geração de retirada cancelam espera. Havendo outra vaga viva, fecha das 06:00 às 07:30 inclusive, exige `/health/` 200 em 5 s e latência cliente ≤ p95 da série de respostas 200, excluindo a própria sonda. Gêmea legada sem lease de WT também fecha. (`.claude/skills/codex-e-agentes/SKILL.md:49-57`, `bin/codex_pergunta.sh:715-735`) | `75 PAUSADO`, `75 META_OCUPADA` ou `2 PORTAO` com o predicado que recusou. Meta que não abre dá `2`. (`bin/codex_pergunta.sh:476`, `bin/codex_pergunta.sh:684-690`, `bin/codex_pergunta.sh:711-733`, `bin/codex_pergunta.sh:1029-1033`) | Selos conferem bordas, motivo e status. A ACORDA extrai `_recusa_portao`/`_portao` do texto do wrapper e decide por `returncode == 0` dessa chamada. (`bin/tests/test_codex_n_vagas.sh:470-492`, `bin/tests/test_codex_n_vagas.sh:549-561`, `bin/acorda.py:116-131`) | Pausa volta a ser vista nas esperas e na revalidação. `PORTAO` julga saúde na abertura com concorrência. Capacidade disponível, por si, só satisfaz a guarda de vagas. (`bin/codex_pergunta.sh:710-735`, `bin/codex_pergunta.sh:938-963`, `bin/codex_pergunta.sh:985-989`, `bin/codex_pergunta.sh:1029-1038`) |
| **Dois tetos adicionais e CPU** (`bin/codex_pergunta.sh:143-161`, `bin/codex_pergunta.sh:915-970`, `bin/codex_pergunta.sh:1019-1023`) | `CODEX_TETO` governa slots de todos os papéis por `LOGD`, default 6. `CODEX_TIMEOUT` só rebaixa 1929 s, 657 s ou 1179 s conforme o papel. Os orçamentos de espera e execução são sucessivos. Os dois executores usam `TESTE_CPUSET` da fonte versionada. (`bin/codex_pergunta.sh:147-161`, `bin/codex_pergunta.sh:1019-1023`, `bin/codex_pergunta.sh:1070-1090`, `CLAUDE.md:288-289`) | Timeout inválido `2`; acima do teto, aviso de rebaixamento. Construtor na espera do slot `75 ESPERA_SLOT` ou `75 PAUSADO`. Erro de gate/slot ou cpuset ilegível `2` no construtor, `3` nos demais. Timeout do executor `124`. (`bin/codex_pergunta.sh:158-161`, `bin/codex_pergunta.sh:915-963`, `bin/codex_pergunta.sh:1023`, `bin/codex_pergunta.sh:1162-1167`) | Selos de timeout e espera, painel pelo `fim`. (`bin/tests/test_codex_pergunta.sh:1132-1167`, `bin/tests/test_codex_n_vagas.sh:850-913`, `bin/codex_limite_estado.py:82-89`) | Slots, segundos por papel e N de construtores são três limites independentes. (`bin/codex_pergunta.sh:143-161`, `bin/codex_pergunta.sh:556-565`, `bin/codex_pergunta.sh:915-970`) |
| **`LIMITE`** (`bin/codex_pergunta.sh:1143-1167`) | Só classifica rc bruto diferente de `0` e `124` com evidência em stderr ou eventos JSON `error`/`turn.failed`. Grava `limite.log` antes de devolver `75 LIMITE`. A regra de fallback cita sonnet para leitura, censo e sonda. (`bin/codex_pergunta.sh:28-32`, `CLAUDE.md:284-287`) | `75` e `codex: LIMITE ... sem esperar nem repetir`. Falha de gravação dá `3`. No construtor, `2` ou `75` bruto sem evidência vira `1 FALHA_EXECUCAO`. Nos quatro papéis read-only, esse remapeamento não roda. (`bin/codex_pergunta.sh:1148-1167`, `bin/codex_pergunta.sh:1194`) | Code pela conduta. Disjuntor lê menção a `rc 75` ou falha no `RELATO`. ESTADO conta `limite.log`, painel lê `fim`, selo distingue `75` bruto de `75 LIMITE`. (`bin/disjuntor.py:3949`, `bin/disjuntor.py:4051-4084`, `bin/codex_limite_estado.py:21-45`, `bin/codex_limite_estado.py:82-89`, `bin/tests/test_codex_n_vagas.sh:710-715`) | O número se sobrepõe aos `75` de admissão. Evidência, motivo e trilha distinguem os casos. (`bin/codex_pergunta.sh:463-476`, `bin/codex_pergunta.sh:1148-1167`) |
| **Fronteira de saída e `APROVA-DIFF`** (`bin/codex_pergunta.sh:168-187`, `bin/codex_pergunta.sh:202-253`, `bin/codex_pergunta.sh:758-795`) | Resposta, sidecars e `LOGD` ficam sob `logs/` canônico. Confere pasta presa, sufixos reservados, tipo, symlink, inode e colisão com `LOGD`. Reserva `logs/<OBRA>/final/` em todos os papéis. O merge de `bin/` ou `migrations/` exige de cada obra o seu `laudo_*.md` com digest do diff inteiro em bytes, exceto `app/docs/`. (`.claude/skills/codex-e-agentes/SKILL.md:28-38`, `bin/disjuntor.py:2464-2589`) | Wrapper `2` na recusa de destino, inclusive `reservado ao opus final`. Erro de abertura posterior segue o callback da fase. A porta do merge dá `5` por recibo ausente, alheio, divergente ou caminho inválido, e `commit_msg.sh` sai `1`. (`bin/codex_pergunta.sh:187-192`, `bin/codex_pergunta.sh:211-221`, `bin/disjuntor.py:2549-2589`, `bin/commit_msg.sh:39-41`) | Disjuntor executa `FRONTEIRA-FINAL` do texto do wrapper e lê o recibo. `commit_msg.sh` lê o rc do B3. Leitor automático específico do `2` inicial do wrapper [nao verificado]. (`bin/disjuntor.py:2503-2551`, `bin/disjuntor.py:2395`, `bin/commit_msg.sh:39-41`) | A checagem inicial e a checagem no caminho preso cobrem fases distintas. A reserva guarda o destino do laudo, e o B3 confere autoria pelo rito e digest pelo recibo. (`bin/codex_pergunta.sh:168-187`, `bin/codex_pergunta.sh:240-250`, `bin/disjuntor.py:2531-2589`, `bin/disjuntor.py:2628-2688`) |
| **`.lock`, resposta e `.id`** (`bin/codex_pergunta.sh:973-1018`, `bin/codex_pergunta.sh:1092-1107`, `bin/codex_pergunta.sh:1171-1183`) | `.lock` exclusiva em append, com fd validado. Remove `.id` anterior, promove apenas temporário da chamada e, no `0`, vincula obra, papel, hash, PID, fim e SHA ao inode promovido. Uma resposta pode já ter sido promovida quando o rc final é diferente de `0`. A primeira linha `RESUMO` é exigência do pedido. (`bin/codex_pergunta.sh:202-221`, `bin/codex_pergunta.sh:1092-1107`, `bin/codex_pergunta.sh:1143-1183`, `.claude/skills/codex-e-agentes/SKILL.md:61`) | `3` para falha de abertura da trava, espera vencida sem pausa, `.id` velho que não sai, falha de promoção, `0` sem resposta nova ou falha de identidade. No construtor, pausa na espera dá `75 PAUSADO` e erro de `flock` distinguido de contenção pode dar `2`. (`bin/codex_pergunta.sh:917-923`, `bin/codex_pergunta.sh:979-993`, `bin/codex_pergunta.sh:1012-1018`, `bin/codex_pergunta.sh:1147`, `bin/codex_pergunta.sh:1175-1183`) | Triagem toma `LOCK_SH` no mesmo `.lock`, exige `.id`, papel verificador e SHA. O juiz de conferência de aval cruza `r.md`, `.id` e `fim rc=0`. (`bin/disjuntor.py:1562-1611`, `bin/disjuntor.py:3490-3522`, `bin/disjuntor.py:3543-3570`) | O `-L` separado junto à abertura já saiu em favor da prova do fd. A guarda inicial de saídas continua cobrindo a fase anterior. O SHA vincula conteúdo ao leitor posterior. (`bin/codex_pergunta.sh:249-250`, `bin/codex_pergunta.sh:973-980`, `bin/disjuntor.py:1603-1610`) |
| **`.rc`, JSONL e trilhas** (`bin/codex_pergunta.sh:796-829`, `bin/codex_pergunta.sh:995-1010`) | JSONL prova progresso pelo crescimento. 

[truncado em 20000 de 30899 caracteres]

## 16/12 19:25 · sessao 92b7b2c94588 · - · - · origem=Ronald (tmux)

- **Vagas e lease.** Abertura e revalidação usam `vagas_codex` do blob de `main`, com universo de quatro definido pelo titular. Na cópia, a configuração traz N=4 e meta de 30 s. Os flocks da vaga e da worktree são a autoridade. `vaga.k.json` e `vagas.log` registram o que aconteceu. `SEM_VAGA` é rc 75 tanto por falta de vaga elegível quanto por N+1 no universo inteiro. `MESMA_WT` é rc 2 por contenção do inode da worktree, mesmo com outra vaga livre. A meta, o gate e o slot podem devolver rc 75 com motivos distintos, e a M6 volta a conferir pausa, N e lease antes do GO. `bin/codex_vagas.conf:1-2`, `.claude/skills/codex-e-agentes/SKILL.md:47-58`, `bin/codex_admissao.py:54-70`, `bin/codex_admissao.py:194-269`, `bin/codex_pergunta.sh:556-565`, `bin/codex_pergunta.sh:670-751`, `bin/codex_pergunta.sh:915-969`, `bin/codex_pergunta.sh:1025-1058`.
- **Portão.** Com outra vaga viva, o wrapper recusa com rc 2 `PORTAO` por janela fechada 06:00–07:30, `/health/` sem 200 em 5 s, latência acima de p95, medidas ausentes ou inválidas ou lançador legado sem lease de worktree. `bin/acorda.py` extrai e executa as próprias funções do wrapper e lê seu status, e chama a verificação mesmo sem um teste prévio `vivas > 0`. O teste de equivalência deve passar pelos dois chamadores e preservar a âncora enquanto a ACORDA depender dela. `.claude/skills/codex-e-agentes/SKILL.md:53-56`, `bin/codex_pergunta.sh:711-734`, `bin/codex_health.sh:5-13`, `bin/acorda.py:116-131`, `bin/acorda.py:147-184`.
- **LIMITE.** O wrapper procura indícios no stderr ou em linhas de eventos de erro do JSONL somente com rc diferente de 0 e 124. O append bem-sucedido em `limite.log` precede o rc 75. A falha do append rende rc 3. O construtor converte 2 ou 75 brutos sem evidência em 1 `FALHA_EXECUCAO`. O disjuntor lê o texto do RELATO sobre `rc 75` ou falha para a exceção sonnet de leitura/censo/sonda. O ESTADO lê o log, e os selos conferem exit status, marcador, trilha e quantidade de invocações. `bin/codex_pergunta.sh:1143-1168`, `CLAUDE.md:285-287`, `bin/disjuntor.py:3949`, `bin/disjuntor.py:4051-4084`, `bin/codex_limite_estado.py:21-45`, `bin/gerar_estado.py:257-260`, `bin/tests/test_codex_limite.sh:30-64`, `bin/tests/test_codex_n_vagas.sh:710-715`.
- **Sonda e anexos.** `--sonda` encaminha um único caminho ao envelope, cujo modo padrão é prod. `--sombra` pertence ao helper, e `SONDA_ARVORE` muda o código montado, mantendo a seleção de banco. O envelope tem efeitos de infraestrutura mesmo com role leitora, o que justifica mantê-lo fora do runner sobre cópias. Falha de envelope, nomes ou raspagem rende rc 4 antes do Codex. O corte de 300.000 bytes incide sobre a saída agregada após raspar, sem rc próprio. O wrapper verifica arquivo regular e caminho resolvido, enquanto o raspador decodifica UTF-8 estrito. Isso recusa bytes inválidos em UTF-8 e deixa binários compatíveis com UTF-8 fora de uma guarda geral. `bin/codex_pergunta.sh:114-121`, `bin/codex_pergunta.sh:162-165`, `bin/codex_pergunta.sh:551`, `bin/codex_pergunta.sh:832-839`, `bin/codex_pergunta.sh:872-884`, `bin/sonda_leitura.sh:55-71`, `bin/sonda_leitura.sh:93-105`, `bin/sonda_leitura.sh:115-194`, `bin/sonda_leitura.sh:225-249`, `bin/raspar_publico.py:23-40`, `bin/tests/test_codex_sonda.sh:105-122`.
- **Leitores de trilha.** O selo confronta `CODEX_RESULTADO` com exit status. A própria regra do marcador só vale depois da instalação do trap do construtor. O ESTADO lê `vagas.log`; o vigia cruza JSON e flock sob a meta; a ACORDA lê `r.rc`; a triagem toma o lock da resposta e confere `.id` com o hash da resposta. Consumidor operacional do marcador inteiro [nao verificado]. `bin/tests/prova_codex_pergunta_real.sh:85-90`, `bin/codex_pergunta.sh:463-476`, `bin/codex_pergunta.sh:547-548`, `bin/codex_vagas_estado.py:22-53`, `bin/rc_sem_colher.py:735-763`, `bin/acorda.py:81-107`, `bin/disjuntor.py:1580-1609`.

_3369 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
