# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 01:01** · publicado em **20/12/2026 01:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 01:01 · sessao 5c6f87cd8672 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | seguem vermelhos 19 grupos | producao 2 | proximo: curar contratos de preparo, fixtures e selos numa volta | onde: app/ponto/services/cadastro_futuro.py:26-38,49-87

## 1. Resultado da leitura da c9

A contagem reúne 19 grupos com falha ainda demonstrável pela leitura, incluindo um grupo com parte dos testes cuja causa foi removida na c9. Outros três grupos têm resultado indeterminado. Os dois grupos de produção correspondem a infrações estruturais dos contratos existentes de relógio e de folga lançada. Incidência efetiva em produção [nao verificado]. [nao verificado]

A execução integral na c9 e a execução na base `90bcd7bdb` estão [nao verificado]. A cópia disponibilizada não contém o histórico Git.

### Grupo 1 — Entrega exigida depois de um ato anterior

**Segue vermelho em parte. Causa predominante nas fixtures.**

O preparo exige Empresa antes de Colaborador. A cada aquisição, o registro permanece na fila de `on_commit` até terminar a transação. O `TestCase` mantém aberta uma transação que atravessa atos que, em produção, teriam commits independentes. O próprio repositório documenta essa diferença e fornece um mecanismo de encerramento de ato de fixture. (`app/ponto/services/cadastro_futuro.py:49-67`, `app/folha/export.py:650-665`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/chamados/tests/_ato_da_fixture.py:1-29`.)

**Testes que conservam a causa:** [nao verificado]

| Arquivo em `app/` | Testes do x1 | Evidência na c9 | [nao verificado]
|---|---|---|
| `chamados/tests/test_a27_recusa_com_dono.py` | `test_lote_classe_a_reverte_so_o_item_cuja_consulta_do_lote_falha` | Atendimento preparado anteriormente, linhas 220-239, 278-288 e 441-465. |
| `chamados/tests/test_bug_par_projetado.py` | `test_RED_6_lote_trava_colaborador_disputa_e_chamados_antes_da_batida`, `test_9_lote_trava_as_quatro_antes_da_batida` | Validação antecede o lote, linhas 426-434 e 776-785. |
| `chamados/tests/test_o330_plantio_nao_abre_turno.py` | Os seis testes vermelhos de `ReparoNaoAbreTurnoTest` | Criação de dois colaboradores e preparação anterior ao lote, linhas 56-88 e 125-128. |
| `colaboradores/tests/test_feriado_por_posto.py` | `test_A3_ajustar_marca_muda_PELA_PORTA_e_desfazer_nasce_pela_nova` | Atos sucessivos na mesma transação de teste, linhas 803-813. |
| `colaboradores/tests/test_vincular_folga_view.py` | `test_post_grava_calendario_e_materializa`, `test_vazio_volta_ao_padrao_do_template` | A troca de calendário precede materialização, `app/colaboradores/views.py:248-253`, `app/colaboradores/services/vinculo.py:492`. |
| `escala/tests/test_termometro_camada3.py` | `test_realocar_para_destino_pela_porta_unica` | Segundo colaborador criado antes da realocação, linhas 89-100. |
| `escala/tests/test_vigencia_um_escritor.py` | `test_a_porta_humana_RECUSA_com_mensagem` | Dois donos no ato da fixture, linhas 102-117. |
| `ponto/tests/test_declarar_dia.py` | `test_MORDE_a_folga_declarada_fecha_o_chamado_do_dia` | Preparação anterior ao declarar, linhas 161-175. A folga continua entrando por `app/ponto/services/declarar_dia.py:179-212`. |

Os onze `setUpClass` de `P1MatrizTrocaNaMeiaNoite`, `Adversariais`, `Bordas`, `EditarDiaContrato`, `FixtureDoCadastro`, `Golden`, `AtomicidadeETravas`, `FixtureDaPermuta`, `NadaSaiAntesDoCommit`, `PermutaEfetiva` e `RegrasDaLei` têm a mesma causa. A fixture compartilhada cria quatro colaboradores e depois regenera o passado, mantendo registros anteriores de C. (`app/ponto/tests/test_o10b_editar_dia_troca.py:87-93`, `app/ponto/tests/test_o10d_permuta_reciproca.py:54`, `app/colaboradores/models.py:427-438`.)

**Causa removida pela mudança da c9, resultado integral ainda [nao verificado]:**

A c9 passou a preparar E antes de C na geração inicial de período passado quando ainda não existe C registrado. (`app/ponto/portas/celula.py:1524-1526`.)

- `HistoricoVinculoTest`: os dois vermelhos.
- `PosVinculoTest`: os dois vermelhos.
- `PortaAncoraTest`: os dois vermelhos.
- `TemplateRegeneraCelulasTest`: os dois vermelhos.
- `VinculoRegeneraCelulasTest`: `test_trocar_template_pela_porta_regenera_passado`.

Essas classes utilizam a preparação compartilhada de `app/colaboradores/tests/test_vinculo_regenera_celulas.py:20-26`.

Também têm a causa original removida pela geração antecipada:

- `test_MORDE_com_data_fim_declarada_regenera` — `app/escala/tests/test_e4_regenerar_recusa_sem_vigencia.py:36-41`.
- `test_stale_gritado_e_zerado_pos_regen` — `app/escala/tests/test_celula_dia.py:323-333`.
- Os quatro erros de `CausasParciaisComAtaTest` que passam pelo signal de vigência — `app/folha/tests/test_causas.py:474-479,601-605,799-813`.
- `test_MORDE_corrigido_o_cadastro_pela_porta_o_par_sai_da_lista` — `app/ponto/tests/test_col129_teto_vira_lista.py:184-198`.
- `test_RED_R5_competencias_10_e_11_entregues_sob_trava` — `app/ponto/tests/test_abandono_nucleo.py:55-78,128-153`. O comando já adquire E antes das consultas de entrega em `app/ponto/management/commands/marcar_abandono_provisorio.py:73-99`.

**Indeterminados dentro deste grupo:**

- Os quatro testes de `FaseMarcadaNoCalendario`. [nao verificado]
- `test_MORDE_caso_2_sem_batida_no_trecho_a_data_declarada_vale_igual`.
- Os dois testes de `FuroSemPremissaTest`. [nao verificado]
- `test_falha_apos_reescrita_desfaz_segmento_e_a_mesma_lista_pode_ser_retomada`.
- `test_ela_repassa_a_abertura_da_lavra_porque_o_uso_e_competencia_exportada`.

A existência de C anterior, o caminho da fixture e o dia utilizado na regeneração determinam se a nova preparação do gerador resolve o erro. (`app/colaboradores/tests/test_fase_12x36_tela.py:46-70`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:83-90`, `app/escala/tests/test_bug135_furo_sem_premissa.py:45-65`, `app/escala/tests/test_cura_de_fase_virada_data.py:59-73,169-198`, `app/ponto/tests/test_porta_celula_dia.py:160-178`.)

**Cura:** reproduzir as fronteiras dos atos mediante `TransactionTestCase` ou preparação de fixture com encerramento dos registros pertencentes ao próprio ato. Conservar as asserções de ordem E/C, rollback, plantio e aplicação. (`app/chamados/tests/_ato_da_fixture.py:15-29`.)

A existência de uma falha equivalente nas portas humanas de produção deste grupo está [nao verificado].

### Grupo 2 — Universo ampliado depois da trava do colaborador

**Segue vermelho. Teste/fixture.** [nao verificado]

São os 14 blocos:

- `CelulaDiaTest`: paridade, idempotência e editada/passado imutáveis.
- `ChokepointFase2Test`: os três herdados e `test_juiz_le_celula_editada`.
- `DnaContratoTest`: os três herdados, backfill, DNA congelado e vocabulário/conteúdo.
- `TripwireCelulasTest.test_feriado_relampago`.

A fixture cria dois colaboradores sem matrícula explícita. O segundo `save` registra a trava do primeiro para calcular a matrícula. A geração posterior alcança ambos e encontra universo parcialmente travado. A c9 mantém essa recusa. (`app/escala/tests/test_celula_dia.py:34-49,400-407`, `app/colaboradores/models.py:427-438`, `app/ponto/services/cadastro_futuro.py:63-67`.)

**Cura:** preparar a fixture com atos concluídos e conservar os contratos de paridade, imutabilidade, idempotência e DNA. Arquivo `app/escala/tests/test_celula_dia.py`.

### Grupo 3 — Concorrência instrumentada na fronteira antiga

**Segue vermelho. Teste que descreve a forma antiga.** [nao verificado]

Os sete testes são: [nao verificado]

- `GuardaPlantioS144ConcorrenteTest.test_RED_passivo_foto_velha_recusa_escopo_e_mesa_valida_mesmo_pk`.
- `PassivoReleituraTest.test_RED_batida_fora_do_slot_muda_a_classe_com_TS_igual`.
- `test_RED_conferencia_da_avulsa_recusa_o_grupo_sem_DATA_EM_DISPUTA`.
- `test_RED_corte_da_empresa_muda_a_competencia_com_dia_e_TS_iguais`.
- `test_RED_data_evento_muda_o_dia_com_TS_e_competencia_iguais`.
- `test_RED_marco_fixo_muda_o_TS_com_dia_e_competencia_iguais`.
- `test_RED_slot_do_contexto_muda_o_dia_e_a_competencia_sem_data_evento`.

O lote prepara E/C/D/Ch/P antes de `travar_o_ato_do_plantio`. Os testes interceptam essa segunda operação e esperam outra conexão concluir a alteração. A outra conexão encontra as linhas já travadas. Essa configuração explica os timeouts fornecidos no x1. (`app/chamados/services/passivo_validado.py:430-442`, `app/ponto/services/cadastro_futuro.py:44-87`, `app/chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:99-112,317-338`.)

**Cura:** posicionar o concorrente depois da fotografia inicial e antes da aquisição real, mantendo a segunda conexão, as mutações, a recusa por escopo alterado e os controles de ausência de gravação e validação posterior do mesmo PK. Os testes continuam exercitando as travas reais. (`app/chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:317-338`.)

A atribuição desses timeouts simplesmente à carga está [nao verificado].

## 2. Testes sem banco e fixtures quebradas [nao verificado]

| Grupo | Testes | Causa na c9 e cura | [nao verificado]
|---|---|---|
| **4 — Passivo sem banco** | Os cinco vermelhos de `DiaDoPassivoValidadoTest` | Seguem vermelhos. Dublês omitem `entregas_travadas`, `PerguntaDisputa` e a classe de exceção usada pelo `except`. Reconstituir o preparo e a exceção no ambiente AST. `app/chamados/tests/test_dia_batida_c1.py:16-30,44-90`, `app/chamados/tests/e4_apoio.py:52-77`, `app/chamados/services/passivo_validado.py:441,460,522`. |
| **5 — Plano de folgas sem banco** | L1, L2 e L3 de `EscalaNaoDescreveC5Test` | Seguem vermelhos. O teste substitui módulos de travas e `_travar_correcao`. A c9 prepara o universo coletivo na view. Reconstituir a transação simulada e os dublês de E/C. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,78-81,100`, `app/escala/views_plano_folgas.py:117-126`, `app/escala/folgas.py:440,469`. |
| **6 — Município sem banco** | `test_atomic_definir_municipio_desfaz_update`, `test_atomic_municipio_desfaz_save` | Seguem vermelhos. O dublê substitui `colaboradores.models` por módulo que contém somente `Posto`. Acrescentar Posto ao módulo preparado, preservando Colaborador. `app/ponto/tests/test_cadastro_futuro_c3.py:182-218`, `app/ponto/services/cadastro_futuro.py:20`, `app/colaboradores/services/estrutura.py:86,125`. |
| **7 — Mensal sem banco** | `test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` | Segue vermelho. Dublê de `cadastro_futuro` omite `preparar_regeneracao`. Completar o dublê. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:372-389`, `app/escala/services/cadastro_tipo.py:312-318`. |
| **8 — Resolver hora sem banco** | Os doze vermelhos de `ResolverHoraTest` | Seguem vermelhos. Falta `colaboradores_travados` no dublê da trava. Completar preparo e registro coerentes. `app/ponto/tests/test_resolver_f1a.py:115-116`, `app/chamados/services/validacao.py:759-764`, `app/chamados/services/trava_do_colaborador.py:55`. |
| **9 — Importação de patch** | `FormaDaPortaTest.test_reparar_none_recusa_sem_escrever` | Segue vermelho. `patch` é chamado e não importado. `app/ponto/tests/test_cadastro_futuro_c5e.py:18,250`. |
| **10 — Fixture O317** | Os 17 blocos de `O317B2LavraUnicaTest`, R1 a R13 | Seguem vermelhos. Chamada de `setUpTestData` sobre fixture que fornece `setUp` de `TransactionTestCase`. Extrair preparação reutilizável entre as duas classes. `app/chamados/tests/test_o317_b1_lavra_unica.py:43-58`, `app/chamados/tests/test_o317_passivo_pela_porta.py:41-64`. |
| **11 — CPF da fixture O199** | `test_MORDE_C5_aceite_desfaz_carimbo_e_folga_se_fecho_falha` | Segue vermelho. Sufixo alfanumérico deixa dez dígitos após normalização. Usar identificador sintético numérico único. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:82,305`, `app/colaboradores/models.py:418`, `app/core/identifiers.py:39-43`. |

### Mordidas que devem permanecer

- **Grupo 4:** corte de competência, overnight, dia forte, primeira entrada exportada e distinção dry/apply. (`app/chamados/tests/test_dia_batida_c1.py:161-252,296-310,426-460`.)
- **Grupo 5:** recálculo e pauta DP, conservação do TXT e confirmação do calendário sem foto. (`app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:149-191`.)
- **Grupo 6:** falha após a escrita desfaz a alteração do município. (`app/ponto/tests/test_cadastro_futuro_c3.py:75-107,182-218`.)
- **Grupo 7:** invalidação das duas competências tocadas, preservação da vizinha e ausência de recálculo no commit. (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:383-389`.)
- **Grupo 8:** irmã correta, horários declarados, implausibilidade, rollback de resposta/nota/log, identidade dos pares, competência overnight, idempotência e batida retratada. (`app/ponto/tests/test_resolver_f1a.py:261-507`.)
- **Grupo 9:** recusa de `hoje=None` antes de classificar/escrever, com controle positivo. (`app/ponto/tests/test_cadastro_futuro_c5e.py:241-252`.)
- **Grupo 10:** lavra única, retrato, pauta, hash, vizinha, rollback, recuperação do oráculo e alterações de corte, feriado e CCT. (`app/chamados/tests/test_o317_b1_lavra_unica.py:139-646`.)
- **Grupo 11:** reversão do carimbo de aceite e da folga quando o fechamento falha. (`app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:307-317`.)

## 3. Demais vermelhos determinísticos

### Grupo 12 — Contagem de callbacks do E2

**Segue vermelho. Teste da forma anterior.** [nao verificado]

`CustoDoE2SemFalta.test_custo_do_E2_sem_falta_aberta_e_medido` espera um callback. A preparação acrescentou dois sentinelas de trava na fila usada pelo teste. (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329-335`, `app/folha/export.py:616-618`, `app/chamados/services/trava_do_colaborador.py:74-84`.)

**Contrato:** distinguir os sentinelas pelo tipo, exigir um callback funcional do E2 e conservar seu teto de quatro consultas. O custo efetivo na c9 está [nao verificado]. O agendamento mensal também precisa permanecer observável. (`app/ponto/portas/celula.py:680-697,1471-1482`.)

### Grupo 13 — Primeira consulta do gerador de fotos

**Segue vermelho. Testes da forma anterior.** [nao verificado]

- `test_materializa_e_carrega_provenance`.
- `test_sincronizar_foto_futura_trava_o_vinculo_e_grava_a_foto`.

O preparo agora consulta e trava o dono antes de travar o vínculo. A asserção da primeira consulta ficou incompatível com a ordem introduzida. (`app/escala/tests/test_gerador_folgas.py:42-68,94-102`, `app/escala/folgas.py:175-180,710-715`, `app/ponto/services/cadastro_futuro.py:39-70`.)

**Cura:** exigir E quando aplicável, C antes de EC, e EC antes da escrita da foto. Conservar as verificações de procedência, materialização e trava das células.

### Grupo 14 — Catraca do ativo

**Segue vermelho. Detector da forma anterior.**

`test_guarda_estrutural_da_arvore_sem_sitio_novo_nem_lista_velha`.

A leitura `ativa=True` permanece em `_propagar_regeneracao_template`, agora através de `qs`. O scanner reconhece a raiz do modelo e seus aliases, mas perde a raiz do queryset. (`app/escala/services/cadastro_tipo.py:340-346`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:127,278-291,350-355`.)

**Cura:** recuperar a detecção do sítio explicitando a consulta equivalente no código ou fazendo o detector acompanhar o queryset. A retirada da exceção permanece condicionada à cura real do sítio.

### Grupo 15 — Leituras de relógio acima do teto

**Segue vermelho. Produção da obra, infração estrutural.**

Abrange `CatracaDoRelogioNoInteriorTest.test_catraca_so_encolhe` e os mutantes:

- `test_a_catraca_MORDE_anotacao_sem_valor_nao_apaga`
- `test_a_catraca_MORDE_apelido_por_desempacotamento`
- `test_a_catraca_MORDE_escopo_de_comprehension_e_lambda`
- `test_a_catraca_MORDE_leitura_dentro_do_alvo`
- `test_a_catraca_MORDE_leitura_nova_com_apelido`
- `test_a_catraca_MORDE_nome_atribuido_ao_relogio`
- `test_a_catraca_MORDE_none_por_variavel`
- `test_a_catraca_MORDE_none_posicional`
- `test_a_catraca_MORDE_valor_resolvido_antes_do_alvo`
- `test_a_catraca_MORDE_value_none`
- `test_a_catraca_MORDE_walrus_none_no_argumento`
- `test_def_class_import_redefinem_o_nome`

Os mutantes exigem que o censo encontre exclusivamente o furo que cada teste introduz. Os nove excedentes reais contaminam essas comparações. (`app/ponto/tests/test_cadastro_futuro_c5e.py:601-611,629-651,695-704`.)

#### Inventário sítio a sítio

| Sítio na c9 | Classificação |
|---|---|
| `app/colaboradores/services/estrutura.py:85` — `atualizar_posto` | Leitura deslocada de `_evento_do_municipio`. |
| `app/colaboradores/services/estrutura.py:124` — `definir_municipio_posto` | Outra materialização da leitura deslocada. |
| `app/colaboradores/services/vinculo.py:887` — `encerrar_vinculo` | Leitura para preparar E/reparentamento. |
| `app/colaboradores/services/vinculo.py:1039` — `criar_trecho_retroativo` | Leitura para o novo preparo. |
| `app/colaboradores/services/vinculo.py:1053` — `corrigir_vinculo_retroativo` | Leitura para o novo preparo. |
| `app/escala/folgas.py:176` — `gerar_foto_folgas` | Leitura ligada ao preparo. |
| `app/escala/folgas.py:356` — `lancar_folga` | Fallback de relógio interior. |
| `app/escala/folgas.py:438` — `alterar_folga` | Fallback de relógio interior. |
| `app/escala/folgas.py:615` — `reparentar_folgas_do_colaborador` | Fallback de relógio interior. |
| `app/colaboradores/services/pos_vinculo.py:62` — `reconciliar_apos_vinculo` | Leitura já admitida, teto 1. O excedente é injetado pelo mutante. |
| `app/colaboradores/services/vinculo.py:614` — `fechar_vigencia` | Leitura introduzida pelo próprio teste mutante. |

O teto antigo de `_evento_do_municipio` permanece em `app/ponto/tests/test_cadastro_futuro_c5e.py:353`. As injeções em `fechar_vigencia` e `reconciliar_apos_vinculo` estão nas linhas 629-651 e 695-704 do mesmo arquivo. A origem histórica exata contra a base está [nao verificado].

**Portas humanas e consequências possíveis:**

- A vinculação de folgas escolhe os meses por um dia e o materializador lê novamente o relógio para preparar e relavrar. Na virada do mês, os dois recortes podem divergir. (`app/colaboradores/views.py:248-253`, `app/escala/folgas.py:176-180,299-318`.)
- O encerramento de vínculo calcula o dia do fim na tela e o serviço lê outro dia para determinar o preparo. (`app/escala/views.py:504`, `app/colaboradores/services/vinculo.py:887-889`.)
- A correção retroativa fixa o dia na borda, mas os escritores e signals podem reler durante o ato. (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:196-219,232-238`, `app/colaboradores/services/vinculo.py:1039-1055`, `app/escala/signals.py:66,112`.)

Uma manifestação concreta em produção está [nao verificado].

**Cura:** descer o mesmo `hoje` desde a borda até os escritores e leitores. Retirar os sítios desaparecidos do teto e reduzir o total na mesma volta, conforme `app/ponto/tests/test_cadastro_futuro_c5e.py:608-611`.

### Grupo 16 — Segunda seleção da folga lançada

**Segue vermelho. Produção da obra, infração estrutural.**

`CatracaFolgaLancadaUmJuizTest.test_so_encolhe` acusa dois sítios dentro de `preparar_regeneracao`, a leitura da origem e o filtro de FolgaDia manual. Ambos permanecem na c9. (`app/ponto/services/cadastro_futuro.py:26-38`, `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:86-108,139-181`.)

A consulta dimensiona a necessidade de travar E antes de C devido ao possível reparentamento. Os escritores de vínculo a alcançam em `app/colaboradores/services/vinculo.py:888-889,1040-1041,1054-1055,1189,1209`. O signal e a porta que migram a folga estão em `app/escala/signals.py:176-193` e `app/escala/folgas.py:592-626`.

**Cura:** reaproveitar a autoridade de carregamento e julgamento da folga lançada, preservando todas as candidatas, inclusive as presas em vínculos anteriores. O carregador e o predicado existentes estão em `app/ponto/precedencia.py:226-271`. Preservar a consulta coletiva, o recorte e a necessidade de E.

O x1 demonstra a violação do selo. Folga migrada incorretamente ou entrega alcançada

[truncado em 20000 de 29220 caracteres]

## 20/12 01:00 · sessao 4ae63f4e064e · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED, M4, M5 e suite | onde: app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:88

## Entrega

- **D1.** Comentário com o retorno esperado pela regra e asserção dos quatro campos do diagnóstico. `app/ponto/tests/test_completude_marcos_do_dia.py:56`.
- **D2.** Abertura `E09:00` e motivo `incompleto 0<1` exigidos. `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:137`.
- **D3.** Corrigidos os três textos sobre a autoridade da decisão e removido o atributo `cls.ec`. `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:13`, `:66`, `:118`, `:134`.
- **D4.** Dublê removido após confirmar a ausência de leitor no `handle`. `app/ponto/tests/test_dia_batida_c1.py:123`, `app/ponto/management/commands/reconciliar_fantasmas.py:157`.
- **D5.** Novo teste encerra a vigência no domingo, comprova a ausência de dono na segunda e exige que o diagnóstico de sábado termine em S16:00. `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:88`.
- **D6.** Help atribui a decisão ao núcleo e à premissa. `app/ponto/management/commands/reconciliar_fantasmas.py:144`.
- **D7.** Todas as asserções anteriores preservadas. A comparação por AST confirma que a única alteração de produção é o help. `app/ponto/management/commands/reconciliar_fantasmas.py:144`.

## Prova

`python3 -m py_compile` retornou rc 0 nos cinco arquivos alterados, com cache temporário removido. `git diff --check` retornou rc 0. Os dois mutantes passaram em `git apply --check --recount --unidiff-zero`.

Resultado comportamental dos testes, morte dos mutantes e suite [nao verificado]. [nao verificado]

### M4

Retorno incondicional de ausência de escala. As novas asserções de `test_dia_normal_intervalo_ainda_exigido` e `test_RED_sitio2_S_retratada_nao_COMPLETA_o_turno` devem falhar pela ausência de `E09:00` e do motivo esperado.

`app/ponto/tests/test_completude_marcos_do_dia.py:64`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:137`.

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -75,0 +76,1 @@
+    return (False, 'sem escala no dia', 0, 0, 'sem diagnostico')
```

### M5

A próxima entrada sem dono deixa de encerrar a janela. `test_RED_proxima_abertura_em_dia_sem_dono_encerra_janela` deve falhar pela incorporação de S22:00 ao diagnóstico de sábado, com duas saídas e distância de 360 minutos do fim previsto.

`app/ponto/management/commands/reconciliar_fantasmas.py:108`, `:120`, `:136`, `app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py:98`.

```diff
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -109,1 +109,1 @@
-            return True
+            return False
```

LEI-AKITA: origem=app/ponto/management/commands/reconciliar_fantasmas.py::_completude, testemunha=escala/alimentacao.py::vinculos_dos_dias, RED=app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py, quem-mais-le=censo do brief, juizes novos=0, padrao=juiz unico

Desvio de leitura registrado. Duas janelas iniciais excederam 120 linhas, em `app/ponto/management/commands/reconciliar_fantasmas.py:1` e `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:1`.

## Diff entregue

Cinco arquivos, 29 inserções e 12 remoções na cópia.

```patch
diff --git a/app/ponto/management/commands/reconciliar_fantasmas.py b/app/ponto/management/commands/reconciliar_fantasmas.py
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -144,4 +144,4 @@
     help = (
-        "Varre e reconcilia chamados turno_aberto/entrada_bloqueada fantasmas (turno "
-        "completo, morfologia OK). Dry-run por padrao; --apply escreve (auditado, idempotente)."
+        "Varre e reconcilia chamados turno_aberto/entrada_bloqueada fantasmas (nucleo indica turno "
+        "fechado e premissa do catalogo morta). Dry-run por padrao; --apply escreve (auditado, idempotente)."
     )
diff --git a/app/ponto/tests/test_completude_marcos_do_dia.py b/app/ponto/tests/test_completude_marcos_do_dia.py
--- a/app/ponto/tests/test_completude_marcos_do_dia.py
+++ b/app/ponto/tests/test_completude_marcos_do_dia.py
@@ -56,6 +56,9 @@
     def test_dia_normal_intervalo_ainda_exigido(self):
+        # Regra: segunda E09:00 e S12:00 so de almoco, sem saida final.
+        # Diagnostico: (False, 'E09:00', 1, 0, 'incompleto 0<1').
         seg = datetime.date(2026, 7, 13)
         self._b(seg, 9, 0, 'E')
         self._b(seg, 12, 0, 'S')  # so almoco: falta a saida final
         completo, marcos, esp, n, motivo = _completude(self.colab.pk, seg)
         self.assertFalse(completo)
+        self.assertEqual((marcos, esp, n, motivo), ('E09:00', 1, 0, 'incompleto 0<1'))
diff --git a/app/ponto/tests/test_dia_batida_c1.py b/app/ponto/tests/test_dia_batida_c1.py
--- a/app/ponto/tests/test_dia_batida_c1.py
+++ b/app/ponto/tests/test_dia_batida_c1.py
@@ -123,4 +123,3 @@
         ns = dict(datetime=dt, ChamadoColaborador=SimpleNamespace(objects=Query([chamado])),
                   MODULOS_ALVO=['entrada_bloqueada_turno_aberto'], VIVOS=['aberto'],
-                  EscalaColaborador=SimpleNamespace(objects=Query()),
                   PerguntaDisputa=SimpleNamespace(objects=Query()),
diff --git a/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py b/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py
--- a/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py
+++ b/app/ponto/tests/test_o247_retratada_fora_do_pareamento.py
@@ -10,5 +10,5 @@
-Os tres sitios e o que cada um decidia com uma batida que a apuracao nao ve:
+Os tres sitios e o efeito de uma batida que a apuracao nao ve:
   1. `ponto/utils_turno_orfao.py::detectar_bloqueio_turno_orfao` -- o gate de turno orfao >=14h, lido
      por `chamados/detector_anomalias.py:31` (motivo `orfao_14h`);
-  2. `ponto/management/commands/reconciliar_fantasmas.py::_completude` -- quem decide se um chamado de
-     turno aberto e FANTASMA (e com `--apply` morre) ou LEGITIMO (e fica);
+  2. `ponto/management/commands/reconciliar_fantasmas.py::_completude` -- diagnostico dos marcos e da
+     completude do turno, exibido na reconciliacao cuja decisao cabe ao nucleo e a premissa;
@@ -66,3 +66,3 @@
-        cls.ec = EscalaColaborador.objects.create(
+        EscalaColaborador.objects.create(
             colaborador=cls.colab, posto=cls.posto, tipo_escala=cls.te, ativa=True,
             data_inicio=datetime.date(2026, 1, 1))
@@ -117,6 +117,6 @@
     def test_RED_sitio2_S_retratada_nao_COMPLETA_o_turno(self):
-        """`_completude` decide fantasma x legitimo. Com a unica S retratada, o turno esta ABERTO.
+        """`_completude` diagnostica turno ABERTO com a unica S final retratada.
 
-        O custo de errar aqui nao e um relatorio: `reconciliar_fantasmas --apply` FECHA o chamado que
-        ele chama de fantasma. Um turno fechado por batida retratada mata um chamado legitimo.
+        O comando usa o diagnostico no detalhe da reconciliacao, inclusive na ocorrencia e na trilha
+        com `--apply`. A decisao sobre o chamado cabe ao nucleo e a premissa do catalogo.
         """
@@ -133,4 +133,5 @@
         self.assertFalse(completo,
-                         'o turno foi dado por COMPLETO pela S RETRATADA (marcos=%s motivo=%s): com '
-                         '--apply o chamado legitimo morreria como fantasma' % (marcos, motivo))
+                         'o diagnostico deu o turno por COMPLETO pela S RETRATADA '
+                         '(marcos=%s motivo=%s)' % (marcos, motivo))
         self.assertEqual(n, 0, 'a S retratada entrou na contagem de saidas do turno: %s' % marcos)
+        self.assertEqual((marcos, esp, motivo), ('E09:00', 1, 'incompleto 0<1'))
diff --git a/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py b/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py
--- a/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py
+++ b/app/ponto/tests/test_reconciliar_fantasmas_vinculo_do_dia.py
@@ -12,4 +12,5 @@
 from chamados.models import ChamadoColaborador
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.alimentacao import vinculos_dos_dias
 from escala.models import CelulaDia, EscalaColaborador, TipoEscala
 from ponto.management.commands.reconciliar_fantasmas import _completude
@@ -84,4 +85,17 @@
         self.assertEqual(_completude(self.colab.pk, self.dia),
                          (True, 'E07:00 S16:00', 1, 1, 'ok'))
 
+    def test_RED_proxima_abertura_em_dia_sem_dono_encerra_janela(self):
+        # A vigencia termina no domingo. E13:00 de segunda abre outra
+        # janela mesmo sem dono; S22:00 pertence a esse outro turno.
+        sem_dono = self.troca + datetime.timedelta(days=1)
+        EscalaColaborador.objects.filter(colaborador=self.colab, data_inicio=self.troca).update(
+            ativa=False, data_fim=self.troca)
+        self._par(self.dia, 7, 16)
+        self._par(sem_dono, 13, 22)
+        chave = (self.colab.pk, sem_dono)
+        self.assertIsNone(vinculos_dos_dias([chave])[chave])
+        self.assertEqual(_completude(self.colab.pk, self.dia),
+                         (True, 'E07:00 S16:00', 1, 1, 'ok'))
+
     def test_RED_dia_sem_dono_com_vinculo_ativo_hoje(self):
```

## 20/12 00:58 · sessao 55fd25c84d25 · - · - · origem=Ronald (tmux)

**Três causas comprovadas nas falhas de trava.**

1. **Registro de atos anteriores retido pelo TestCase.** `ponto/services/cadastro_futuro.py:49-67` exige que Empresa esteja registrada antes do primeiro Colaborador. A fila mantém os registros até o fim da transação (`chamados/services/trava_do_colaborador.py:35-85`, `folha/export.py:599-665`). O próprio repositório documenta a diferença entre TestCase e produção sem `ATOMIC_REQUESTS` em `chamados/tests/_ato_da_fixture.py:1-29`.

   A c9 remove a causa quando a fixture gera inicialmente células passadas de um único colaborador, pois agora o gerador prepara E antes de C (`ponto/portas/celula.py:1524-1526`). Exemplos são a base compartilhada `colaboradores/tests/test_vinculo_regenera_celulas.py:21-26`, `escala/tests/test_e4_regenerar_recusa_sem_vigencia.py:36-41`, `folha/tests/test_causas.py:601-605,799-813`, `ponto/tests/test_col129_teto_vira_lista.py:184-198`, `ponto/tests/test_abandono_nucleo.py:55-73`, `escala/tests/test_celula_dia.py:323-333`. Resultado integral dos testes [nao verificado].

   Nos demais atos que já chegam com C, a trava continua recusando. Preservar o contrato de rollback, aplicação e ordem de cada teste, usando atos reais com commit ou o padrão de encerramento do ato da fixture já documentado, sem alterar os verificadores de produção. [nao verificado]

2. **Universo crescente depois de C.** Os 14 blocos de `CelulaDiaTest`, `ChokepointFase2Test`, `DnaContratoTest` e `TripwireCelulasTest.test_feriado_relampago` seguem vermelhos por leitura. As fixtures criam múltiplos colaboradores sem matrícula explícita (`escala/tests/test_celula_dia.py:34-47,400-407`). A atribuição da matrícula registra C do maior colaborador (`colaboradores/models.py:426-438`). A preparação do gerador ainda recusa universo que mistura dono anteriormente travado com novo dono (`ponto/services/cadastro_futuro.py:64-67`). A cura acompanha a fronteira real do ato em `escala/tests/test_celula_dia.py`, preservando idempotência, DNA, paridade e o papel do vigia.

3. **Gancho concorrente na fronteira antiga.** Os sete timeouts de `PassivoReleituraTest` e `GuardaPlantioS144ConcorrenteTest` seguem vermelhos. O passivo prepara E/C/D/Ch/P antes do gancho `travar_o_ato_do_plantio` (`chamados/services/passivo_validado.py:430-442`). Os testes interceptam esse gancho e esperam o commit na segunda conexão (`chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `chamados/tests/test_e4c_f5_guarda_plantio_s144.py:99-112,317-338`). O timeout de quatro segundos decorre dessa espera circular. Os dois arquivos de teste devem interpor a alteração depois da foto e antes da primeira aquisição real, conservando mutantes de comparação, segundo PID, recusa do escopo, ausência de batida e validação posterior do mesmo PK.

Nos rastros atribuídos a esses três grupos, uma falha remanescente da mesma ordem em produção não ficou comprovada [nao verificado]. `marcar_abandono_provisorio.py:75-99` já adquire E antes de K6. `colaboradores/views.py:220-253` realiza a mudança do calendário e as fotos em atos próprios. `colaboradores/services/feriado_do_posto.py:325-374` separa atos de marca, retratação e propagação. As recusas de c5 nesses testes são compatíveis com a retenção do registro pelo TestCase.

## 20/12 00:57 · sessao 83436fd2b6ce · - · - · origem=Ronald (tmux)

### Grupos examinados

| Grupo | Situação estática na c9 | Causa |
|---|---|---|
| Catraca de relógio, incluindo todos os mutantes de `CatracaDoRelogioNoInteriorTest` | Vermelho | Nove leituras excedentes persistem. As mutações esperam exclusivamente a infração introduzida pelo teste. `ponto/tests/test_cadastro_futuro_c5e.py:601-611,629-651,695-704`. |
| Catraca da folga lançada | Vermelho | Consulta direta de `FolgaDia` para dimensionar o preparo das travas. `ponto/services/cadastro_futuro.py:26-38`. |
| Catraca do vínculo ativo | Vermelho | A leitura permanece, mas passou pelo queryset `qs`, que o censo não reconhece como alias do modelo. `escala/services/cadastro_tipo.py:340-346`, `escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:278-291,350-355`. |
| Custo E2 | Vermelho | O teste conta três callbacks como se todos fossem eventos. Dois registram travas. `chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329-335`, `folha/export.py:618`, `chamados/services/trava_do_colaborador.py:84`, `ponto/portas/celula.py:697`. |
| Guarda estrutural da lavra | Vermelho | Busca textual por `if apesar_da_lavra:`. A condição agora é ternária. `ponto/tests/test_contract_competencia_lavrada.py:123-133`, `ponto/portas/celula.py:329,337-338,520-528`. |
| Gerador de fotos, os dois testes | Vermelho | A primeira consulta agora prepara os colaboradores e antecede a trava do vínculo. `escala/tests/test_gerador_folgas.py:42-68,94-102`, `ponto/services/cadastro_futuro.py:39-70`, `escala/folgas.py:175-180,710-715`. |

### Sítios do relógio

- `colaboradores/services/estrutura.py:85,124` deslocaram e duplicaram a leitura de `_evento_do_municipio`, cujo teto antigo permanece em `ponto/tests/test_cadastro_futuro_c5e.py:353`.
- `colaboradores/services/vinculo.py:887,1039,1053` leem para o preparo de regeneração.
- `escala/folgas.py:176,356,438,615` leem para o preparo das fotos, alterações e reparentamento.
- `colaboradores/services/pos_vinculo.py:62` conserva sua leitura autorizada. A segunda leitura pertence ao mutante do selo em `ponto/tests/test_cadastro_futuro_c5e.py:695-704`.
- A leitura de `fechar_vigencia` denunciada nos mutantes também é inserida pelo próprio selo, em `ponto/tests/test_cadastro_futuro_c5e.py:629-651`.

A correção consiste em descer o dia da borda e diminuir o teto correspondente aos sítios efetivamente removidos. A atribuição histórica exata de cada leitura à base é [nao verificado].

### Contratos a conservar

- Folga lançada: recorrer ao carregador `ponto/precedencia.py:226-241` e ao predicado de folga manual `:254-271`, preservando todas as candidatas do alcance. A consulta detectada dimensiona travas, portanto um efeito funcional incorreto por essa duplicação é [nao verificado].
- Vínculo ativo: conservar a detecção da leitura ainda existente, explicitando sua raiz no modelo ou fortalecendo o reconhecimento do queryset, sem ampliar a lista de exceções.
- E2: distinguir os sentinelas e exigir exatamente um callback funcional, conservando o teto de quatro consultas do E2. Custo efetivo na c9 [nao verificado].
- Lavra: verificar o default fechado, abertura motivada e trilha, preservando a proibição adicional pós-desligamento.
- Fotos: verificar Empresa, quando aplicável, Colaborador e vínculo na ordem, além da gravação da foto, sua procedência e a trava das células antes da relavra.

As referências dos chamadores de produção, testes afetados por eventuais mudanças de assinatura e propostas de cura foram enviadas ao agente principal. Nenhum arquivo foi alterado. [nao verificado]

## 20/12 00:56 · sessao e8dfac708753 · - · - · origem=Ronald (tmux)

Dos grupos examinados, há **8 grupos com falha ainda demonstrável pela leitura da c9**, todos em testes ou fixtures. O grupo FakeDate permanece indeterminado quanto à repetição efetiva. A execução na base é [nao verificado]. [nao verificado]

| Grupo | Causa e prova | Cura |
|---|---|---|
| 5 testes `DiaDoPassivoValidadoTest` | Dublês incompletos e exceção ausente do ambiente AST (`test_dia_batida_c1.py:44-90`, `e4_apoio.py:52-77`, `passivo_validado.py:441,460,522`). | Completar preparo e classe de exceção, preservar contratos de corte, overnight, dia forte e dry/apply (`test_dia_batida_c1.py:161-252,296-310,426-460`). | [nao verificado]
| 3 testes `EscalaNaoDescreveC5Test` | Substituição dos módulos contendo as travas e `_travar_correcao` simulada na forma anterior (`test_escala_nao_descreve_c5_sem_banco.py:50,78-81,100`, `views_plano_folgas.py:117-126`, `folgas.py:440,469`). | Preservar dublês de E/C do teste-base, simular atomic da view e acompanhar preparo coletivo, mantendo asserções de pauta, TXT e edição (`test_escala_nao_descreve_c5_sem_banco.py:149-191`). | [nao verificado]
| 2 testes `C3Test` de rollback de município | Dublê redefine `colaboradores.models` somente com Posto (`test_cadastro_futuro_c3.py:187,205`, `cadastro_futuro.py:20`). | Acrescentar Posto ao módulo já preparado, mantendo rollback (`test_cadastro_futuro_c3.py:75-107,182-218`). | [nao verificado]
| `EventoDoMensalTest.test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` | Dublê contém só regeneração futura (`test_razao_sobra_c15n_sem_banco.py:372-382`, `cadastro_tipo.py:312-318`). | Acrescentar preparo, conservar invalidação das duas competências sem reapurar no commit (`test_razao_sobra_c15n_sem_banco.py:383-389`). | [nao verificado]
| 12 testes `ResolverHoraTest` | Dublê de trava carece de `colaboradores_travados` (`test_resolver_f1a.py:115-116`, `validacao.py:759-764`). | Completar dublês de preparo/trava mantendo corpos e asserções reais de horários, carimbo, recusa, pares, rollback, competência e idempotência (`test_resolver_f1a.py:261-505`). | [nao verificado]
| `FormaDaPortaTest.test_reparar_none_recusa_sem_escrever` | `patch` ausente nos imports (`test_cadastro_futuro_c5e.py:18,250`). | Importar `patch`; manter a recusa antes de escrever e o controle positivo (`test_cadastro_futuro_c5e.py:241-252`). |
| 17 testes `O317B2LavraUnicaTest` | Fixture mudou para `TransactionTestCase.setUp`, chamada continua procurando `setUpTestData` (`test_o317_passivo_pela_porta.py:41-64`, `test_o317_b1_lavra_unica.py:43-58`). | Compartilhar preparação em função sem decorador, usada pelas duas classes. Preservar testes de lavra única, retrato, pauta, hash, vizinha, rollback, grade, consumidor, corte, feriado e CCT (`test_o317_b1_lavra_unica.py:139-646`). | [nao verificado]
| `O199AceiteDeFolgaDecideODiaTest.test_MORDE_C5_aceite_desfaz_carimbo_e_folga_se_fecho_falha` | Sufixo alfanumérico aplicado ao CPF sintético (`test_o199_aceite_de_folga_decide_o_dia.py:82,305`), recusado por normalizador (`colaboradores/models.py:418`, `core/identifiers.py:39-43`). | Usar sufixo numérico único, preservar asserções do rollback (`test_o199_aceite_de_folga_decide_o_dia.py:307-317`). |

`C5bTest.test_feriado_salvo_entrega_date_ao_servico` usa identidade estrita de tipo (`test_cadastro_futuro_c5b.py:225-229`) e o dado c5 mostra mistura de `FakeDate` com `date`. A conversão existe na fronteira (`core/signals.py:22-37`). Se reproduzido, corrigir teste para aceitar subclasses de `date`, rejeitando `datetime` e texto, preservando comparação do conjunto e spy da conversão. Origem exata do relógio congelado e recorrência na c9 [nao verificado].

Todos os arquivos e referências completos foram enviados ao coordenador. Nenhum arquivo alterado.

## 20/12 00:55 · sessao d20d0b3b3a07 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: conferir RED comportamental e registrar pendencias | onde: app/ponto/management/commands/reconciliar_fantasmas.py:98

## 1. Leitores de `_completude`

O único leitor operacional consome `r[1]` e `r[4]` para montar `detalhe`. O booleano de completude e os contadores de saídas são consumidos pelos testes (`app/ponto/management/commands/reconciliar_fantasmas.py:190`, `app/ponto/tests/test_completude_marcos_do_dia.py:53`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132`).

O diagnóstico tem três destinos:

- Texto de legítimo ou fantasma (`app/ponto/management/commands/reconciliar_fantasmas.py:232`, `:246`).
- Conteúdo da ocorrência, gravado depois da decisão de retratar (`app/chamados/reconciliador.py:647–669`).
- Descrição e campo `detalhe` da trilha de auditoria (`app/ponto/management/commands/reconciliar_fantasmas.py:282–295`).

A decisão de escrita continua subordinada ao núcleo, à premissa do catálogo e às portas de retratação (`app/ponto/management/commands/reconciliar_fantasmas.py:226–278`).

## 2. Dono de cada dia

| Caso | Comportamento verificado |
|---|---|
| `d0` | Consulta a autoridade pelo dia solicitado (`reconciliar_fantasmas.py:77`). |
| Dia posterior a `d0` | Consulta em lote e recuperação do dono por `t.data_turno` (`reconciliar_fantasmas.py:99–113`). |
| Dia anterior a `d0` | Excluído da carga. Se encontrado posteriormente pelo laço com entrada, a ausência da chave significa abertura (`reconciliar_fantasmas.py:101–122`). |
| Turno sem data | Excluído da carga. O pareador atribui `None` quando faltam entrada e saída (`app/ponto/turnos.py:319–331`). |
| `d0` sem dono | Retorna a tupla de ausência de diagnóstico (`reconciliar_fantasmas.py:79–80`). |
| Turno posterior sem dono | Com entrada, encerra a janela como próxima abertura. Sem entrada, permite continuar somando saídas (`reconciliar_fantasmas.py:103–125`). |

A autoridade consulta a geradora da célula e aplica as regras de vigência existentes. O carregador delega cada par a `vinculo_do_dia` (`app/escala/alimentacao.py:285–298`, `:362–370`).

Alcance de turno anterior **com entrada** depois de `idx0` [nao verificado].

## 3. Decisões e efeitos

Concluído o diagnóstico normalmente, a comparação com x_7 preserva:

| Comportamento | Autoridade preservada |
|---|---|
| Legítimos | Núcleo (`reconciliar_fantasmas.py:226–234`) |
| Skip | Âncora estruturada e catálogo (`reconciliar_fantasmas.py:175–184`, `:235–241`) |
| Fantasmas | Núcleo fechado e premissa morta (`reconciliar_fantasmas.py:235–249`) |
| Recusas | Cerca da retratação e do resolver (`reconciliar_fantasmas.py:265–278`) |
| Alarme e código de saída | `fant` e `--alarme`, com `SystemExit(2)` (`reconciliar_fantasmas.py:309–313`) |

O cron está configurado com `--alarme` a cada quinze minutos (`app/config/crons.py:427`). A ausência de regressões comportamentais em dados reais e o eventual efeito de exceções nas novas consultas [nao verificado].

## 4. Testes existentes [nao verificado]

**C4 preserva sua prova.** O dublê anterior devolvia uma consulta vazia, cujo `first()` retornava `None`. O diagnóstico real já ficava fora daquele ensaio. O novo dublê mantém as asserções de classificação pelo núcleo e de ausência de retratação (`app/ponto/tests/dia_batida_c1_apoio.py:85`, `app/ponto/tests/test_dia_batida_reconciliacao_c4.py:64–69`, `:97–116`, x_7).

Os testes de sábado reduzido e madrugada preservam as asserções positivas. Os dois testes negativos apresentam a lacuna descrita na fila 2 (`app/ponto/tests/test_completude_marcos_do_dia.py:50–93`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132–136`).

## 5. RED e mutantes

| Ensaio | Veredito por inspeção |
|---|---|
| M1 | Quatro falhas coerentes. O fim de hoje, 22h, fica a 360 minutos da saída histórica às 16h. Também dá dono ao dia originalmente sem vínculo (`test_reconciliar_fantasmas_vinculo_do_dia.py:72–114`, x_4_placar.txt:3). |
| M2 | Falha específica esperada. E13:00 é interpretada pelos marcos antigos como volta do intervalo, incorporando S22:00 ao diagnóstico (`test_reconciliar_fantasmas_vinculo_do_dia.py:78–85`, x_4_placar.txt:4). |
| M3 | Falha específica esperada. O dia sem dono passa a apresentar E13:00 S22:00 com motivo `ok` (`test_reconciliar_fantasmas_vinculo_do_dia.py:87–94`, x_4_placar.txt:5). |
| RED | A falha do dry-run e as três falhas estruturais são coerentes com a base antiga. Os 15 errors comprometem a leitura do RED comportamental completo (x_4_placar.txt:2). |

O placar confirma os nomes dos testes mortos. As mensagens efetivas das asserções e os tracebacks [nao verificado]. [nao verificado]

## 6. Achados

### FILA 1 — Derivação histórica residual

O pareamento continua usando os marcos fixos de `d0` em todo o histórico, antes de consultar os donos posteriores (`reconciliar_fantasmas.py:95–101`).

**Contraexemplo dedutível:** vínculo antigo 19h–07h, intervalo 03h–04h. Batidas E19:00 S01:00. No dia seguinte, vínculo novo 05h–09h e batidas E05:00 S09:00. O pareador pode ancorar o segundo par em `d0`, fazendo `_abre` interpretar E05:00 pelos marcos antigos e incorporar S09:00 ao diagnóstico (`app/ponto/turnos.py:298–317`, `:1279–1288`, `reconciliar_fantasmas.py:98–125`).

A limitação atinge o diagnóstico. Sua execução com essa fixture e ocorrência em produção [nao verificado].

### FILA 2 — Asserções negativas perderam não-vacuidade

O teste de dia normal aceita qualquer retorno falso. O teste O247 aceita `False` e zero saídas. Ambos agora aceitam também a tupla de ausência de escala (`app/ponto/tests/test_completude_marcos_do_dia.py:56–61`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:132–136`).

**Contraexemplo:** devolver indevidamente `(False, 'sem escala no dia', 0, 0, 'sem diagnostico')` para 13/07/2026 satisfaz as duas asserções sem exercitar o pareamento (`reconciliar_fantasmas.py:80`).

### FILA 3 — Ausência de dono posterior sem selo específico

Os quatro casos novos exercitam troca de vínculo, ausência de dono em `d0` e dry-run. A abertura posterior sem dono permanece sem caso específico nessa bateria (`test_reconciliar_fantasmas_vinculo_do_dia.py:72–117`).

**Contraexemplo:** E07:00 S16:00 em `d0`, seguidas de E13:00 S22:00 num dia sem dono. Alterar o retorno de `_abre` para `False` diante da ausência de vínculo incorporaria S22:00 indevidamente (`reconciliar_fantasmas.py:108–125`). Morte desse mutante na suíte completa [nao verificado]. [nao verificado]

### FILA 4 — RED contaminado pela assinatura

A base recebe cinco argumentos. Os testes novos passam dois. O dublê C4 também deixou de fornecer `EscalaColaborador` (`x_7_delta.patch`, hunks de `_completude` e C4). [nao verificado]

**Contraexemplo:** restaurar somente a assinatura antiga já provoca incompatibilidade nas chamadas diretas, independentemente da correção do dono do dia (`test_reconciliar_fantasmas_vinculo_do_dia.py:75`). A causa efetiva dos 15 errors [nao verificado].

### FILA 5 — Órfãos

- O dublê `EscalaColaborador` ficou obsoleto no teste de saída antecipada (`app/ponto/tests/test_dia_batida_c1.py:125`).
- O247 ainda declara que `_completude` decide fantasma versus legítimo, inclusive na mensagem da asserção (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:13`, `:118–135`).
- O atributo `cls.ec` perdeu seu leitor no O247. A criação do vínculo continua necessária à fixture (`app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:66`, `:132`).
- O help ainda associa reconciliação a morfologia OK. Um par fechado a 360 minutos do fim pode ser retratado legitimamente pelo núcleo (`reconciliar_fantasmas.py:145–146`, `app/ponto/tests/test_reconciliar_fantasmas.py:111–119`).

## 7. Classes de reprovação

- **Segundo juiz:** autoridade de vínculo preservada (`app/core/juizes.py:1339`, `app/escala/alimentacao.py:370`).
- **Relógio fora da borda:** fixture nova congelada e consultas parametrizadas pelas datas dos turnos (`test_reconciliar_fantasmas_vinculo_do_dia.py:20`, `reconciliar_fantasmas.py:77–113`).
- **Derivação paralela:** fila 1.
- **Selo sem mordida:** filas 2–4.
- **Órfão:** fila 5.

A volta informa 20.948 testes, zero vermelhos, zero fora da catraca e Ruff zero para o hash indicado (x_5_volta.txt:1). Certificação independente do hash e da execução [nao verificado]. [nao verificado]

**Conclusão:** nenhum bloqueio demonstrado pelos insumos disponíveis. Alteração de dinheiro, competência exportada ou corrupção silenciosa de dados em produção [nao verificado].

A verificação foi somente em leitura. Duas janelas iniciais excederam o limite solicitado de aproximadamente 120 linhas (`reconciliar_fantasmas.py:1–143`, `test_dia_batida_reconciliacao_c4.py:1–133`).

## 20/12 00:55 · sessao e5b8a25cfe1c · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: fechar lacunas do selo e atualizar significado do contador | onde: app/ponto/tests/test_vinculo_de_referencia_em_lote.py:65

## 1. Paridade entre lote e singular

**Confere para janelas válidas, sobre o mesmo estado do banco.** Ambos procuram o último dia que recebe resposta de `vinculo_do_dia`. (`app/escala/alimentacao.py:382-393`, `app/ponto/services/fechamento.py:144-151`)

Os conjuntos carregados podem diferir. O singular recebe candidatos da janela individual, enquanto o lote carrega o envelope das datas pedidas. Entretanto, ambos incluem as geradoras das células consultadas e delegam a decisão diária à mesma autoridade. (`app/ponto/services/fechamento.py:891-895`, `app/escala/alimentacao.py:365-370`)

| Caso | Resposta |
|---|---|
| Janela futura | A vigência declarada pode fornecer referência, mesmo sem célula. `app/escala/alimentacao.py:222-224` |
| Vínculo iniciado depois da janela | Não responde. `app/escala/alimentacao.py:294-298` |
| Célula sem geradora | Aplica a precedência da vigência. `app/escala/alimentacao.py:283-299` |
| Geradora fora da vigência | Dia órfão, prossegue para o anterior. `app/escala/alimentacao.py:294-296` |
| Colaborador sem empresa | O modelo exige empresa. A função de janela aceita `None` e usa corte 21. `app/colaboradores/models.py:321`, `app/ponto/janelas.py:48-69` |

Existência de colaboradores sem empresa em produção [nao verificado].

## 2. Leitores e significado

- Página inicial e lotes compartilham `montar_resumos`. (`app/ponto/views.py:1106`, `:1174`)
- A coluna lê o vínculo inteiro, seu tipo e a data de início. O contador lê a ausência da chave no mesmo mapa. (`app/templates/ponto/_fech_linha.html:38-43`, `app/ponto/views.py:1201`)
- O ranking usa o ciclo da referência para selecionar fechamentos mensais, incluindo todas as HE de cada fechamento selecionado. (`app/folha/services/ranking_he.py:129-161`, `app/api/views_mensageria.py:1657`)

**FILA 1 — Significado do contador desatualizado.** O comentário ainda descreve escala ativa. Exemplo: hoje é 05/10, competência de 21/09 a 20/10, único vínculo começa em 15/10. O contador deixa de contar essa pessoa como sem escala, pois existe referência na janela. A decisão D2 autoriza esse comportamento, mas o texto da interface permanece ambíguo sobre a data considerada. (`app/ponto/views.py:1199-1201`, `app/templates/ponto/fechamento.html:79`, `app/escala/alimentacao.py:382`)

## 3. Efeitos colaterais

| Área | Verificação |
|---|---|
| Prontidão e ordenação | Preservadas as escalas históricas, a chamada à prontidão e a chave de ordenação. `app/ponto/services/fechamento_lista.py:66-69`, `:98-99`, `:140-143` |
| Tique e TXT | Preservada a chamada a `classificar_export`. `app/ponto/services/fechamento_lista.py:87-92` |
| Travas | Continuam provenientes do veredito. `app/ponto/services/fechamento_lista.py:111-117` |
| Rescisão | Mesmo fim da janela por empresa e mesmo predicado. `app/ponto/services/fechamento_lista.py:77-79`, `:122`, `app/folha/export.py:54-60` |
| Gravado | Os novos consumidores leem os registros e constroem resultados em memória. `app/ponto/services/fechamento_lista.py:118-144`, `app/folha/services/ranking_he.py:145-171` |
| Carimbo do ranking | Pode mudar como consequência do recorte. Continua consultando as empresas das linhas selecionadas. `app/folha/services/ranking_he.py:77-91`, `:142`, `:164` |

Alterações efetivas em dados de competências exportadas [nao verificado].

## 4. Custo do lote

Para 600 colaboradores e janelas de 31 dias, no pior caso:

| Operação | Pares | Consultas |
|---|---:|---:|
| Último dia | 600 | Até 3 |
| Janela inteira dos pendentes | 18.600 | Até 3 |
| Total | **19.200** | **Até 6** |

Os 600 últimos dias podem ser julgados duas vezes. (`app/escala/alimentacao.py:362-393`, `:150-161`, `:75-79`)

- Lista em Todas, até **8 consultas**, incluindo a carga inicial dos colaboradores e escalas históricas. (`app/ponto/services/fechamento_lista.py:66-83`)
- Ranking com ciclo, até **7 consultas** antes do carimbo e dos filtros opcionais. (`app/folha/services/ranking_he.py:111-142`)
- Cortes diferentes podem ampliar a janela de carga para 57 dias, potencialmente materializando 34.200 células na segunda etapa. (`app/ponto/janelas.py:23-32`, `:63`, `app/escala/alimentacao.py:366-369`)
- `tipo_escala` é carregado nas duas consultas de candidatos. (`app/escala/alimentacao.py:154`, `:160`)

Tempo e memória efetivos na frota [nao verificado].

## 5. RED e mutantes

As mortes registradas em `x_4_placar.txt:2-6` são coerentes com as seguintes asserções:

| Mutante | Mordida esperada |
|---|---|
| M1 | Mapa recebe vínculo posterior e inclui quem deveria estar ausente. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:136`, `:148` |
| M2 | IDs dos integrantes do ranking ficam invertidos. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:171` |
| M3 | Vínculo encerrado antes do fim desaparece da referência. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:85-94` |
| M4 | Escolhe o 5x2 anterior ao 12x36 esperado. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:81-94` |

O RED apresenta as falhas comportamentais previstas e um erro no teste do carregador. A causa exata do erro e as asserções efetivamente atingidas em cada execução [nao verificado]. [nao verificado]

A guarda estrutural foi fortalecida pela transferência dos dois leitores para `CURADOS`, mantendo a exigência de chamada à autoridade e a proibição da leitura por `ativa=True`. (`app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44-45`, `:348-372`)

**FILA 2 — Lacuna no selo da alimentação.** Os vínculos dos novos testes têm vigências sucessivas e geradoras concordantes com essas vigências. Contraexemplo para ampliar o selo: dois vínculos sobrepostos, A ativo e B encerrado com vigência cobrindo o último dia. A célula nomeia B. A resposta precisa ser B, embora a precedência sem geradora escolha A. A bateria nova não discrimina essas respostas. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:51-104`, `app/escala/alimentacao.py:283-299`)

A volta fornecida registra 20.948 testes, zero vermelhos e zero fora da catraca. (`x_5_volta.txt:1`) [nao verificado]

## 6. Classes de reprovação

- **Segundo juiz:** a decisão diária permanece centralizada. (`app/escala/alimentacao.py:370`)
- **Derivação paralela:** existem duas implementações da busca pelo último dia respondido, conforme D1. (`app/ponto/services/fechamento.py:145-151`, `app/escala/alimentacao.py:382-393`)
- **Campo com dois significados:** a documentação desatualizada do contador está na FILA 1. (`app/ponto/views.py:1199-1201`)
- **Selo sem mordida:** os quatro mutantes têm asserções discriminantes. A lacuna adicional está na FILA 2. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:94`, `:136`, `:148`, `:171`)
- **Órfão:** ausência de referência exclui a chave do mapa e o colaborador do ranking filtrado por ciclo. (`app/ponto/services/fechamento_lista.py:83`, `app/folha/services/ranking_he.py:140-142`)

**FILA 3 — Divergência em janela invertida.** Se `ini=21/10`, `fim=20/10` e houver vínculo cobrindo 20/10, o lote devolve esse vínculo e o singular devolve `None`. Os dois consumidores constroem janelas válidas pelo calendário oficial, portanto o contraexemplo fica fora de seus caminhos normais. (`app/escala/alimentacao.py:382-383`, `app/ponto/services/fechamento.py:145-151`, `app/ponto/janelas.py:23-32`)

Nenhum bloqueio demonstrado pelos contraexemplos acima. Incidência em produção e identidade Git da cópia [nao verificado].



## 20/12 00:54 · sessao 901797dc6538 · O38 · construtor · origem=Code

RESUMO: achado 4 | proximo: Code executar RED-CERTO e inteira | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:163

**Entrega:** [r.md](/tmp/tmp.GqZ7s7tPvN/r.md) · [Diff completo da cura](/tmp/tmp.GqZ7s7tPvN/cura.patch)

- **D1:** completado o dublê de batida conforme o contrato do escritor, que sempre devolve `tipo` e `timestamp` quando retorna uma batida. (`app/ponto/registro_batida.py:185-230`, `app/chamados/tests/test_bug_par_sem_banco.py:227`)
- **D2:** a reprodução isolada revelou um `ImportError` no ambiente simulado e, após suprir essa dependência, o `AttributeError` de `tipo`. Ambos corrigidos na fixture. A guarda continuou barrando setembro antes da batida. (`app/chamados/tests/test_e4_backfill_porta_c3.py:459`, `:555`, `:742`)
- **D3:** a guarda identificada foi a disputa fechada. A regra C7 já existia antes da dz1. A âncora agora nasce em disputa própria. (`app/chamados/services/disputa_emissao.py:1930`, `app/chamados/models.py:2137`, `app/chamados/tests/test_validar_diz_o_desfecho.py:174`)
- **D4:** o modal agora apresenta a proposta mesmo sem disputa, conservando a permissão e o formulário existentes. (`app/templates/chamados/partials/modal_fio.html:125`)
- **D5–D6:** censo registrado no relatório. Asserções originais preservadas e duas verificações acrescentadas. (`app/chamados/tests/test_validar_diz_o_desfecho.py:175`, `:262`)

**Mutante M7**, que restaura a dependência indevida da disputa. O RED correspondente é `test_RED_modal_aplica_declaracao_pela_porta_do_detalhe`, em `app/chamados/tests/test_validar_diz_o_desfecho.py:260`.

```diff
diff --git a/app/templates/chamados/partials/modal_fio.html b/app/templates/chamados/partials/modal_fio.html
--- a/app/templates/chamados/partials/modal_fio.html
+++ b/app/templates/chamados/partials/modal_fio.html
@@ -125 +125 @@
-  {% if chamado.propostas_texto and pode_agir_map|get_dict:chamado.pk %}
+  {% if chamado.disputa_obj and chamado.propostas_texto and pode_agir_map|get_dict:chamado.pk %}
```

`py_compile` e `git diff --check` retornaram rc 0. M1–M6 aplicam na base e na árvore da cura. M7 também aplica na árvore da cura. Os respectivos sítios estão no [relatório](/tmp/tmp.GqZ7s7tPvN/r.md).

Suíte, REDs completos e morte dos mutantes **[nao verificado]**. [nao verificado]

## 20/12 00:54 · sessao 4c6a2ad31674 · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: verde | proximo: Code medir os callbacks no recorte e certificar os REDs | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:310

## D1 — Contagem de callbacks

Todos os seis cenários têm **+1 registro previsto por leitura**. A sessão fará a medição no recorte.

| Cenário | Antes | Depois | Justificativa |
|---|---:|---:|---|
| Sem pergunta | 1 | 2 | Uma entrada, mesmo sem pergunta. |
| 3 perguntas | 1 | 2 | Uma chamada para as três perguntas. |
| 1 furo fecha | 4 | 5 | A saída preparatória precede `_oc0`. |
| 3 furos fecham | 4 | 5 | Uma entrada, três fechamentos. |
| 1 furo fica | 3 | 4 | Uma entrada, chamado permanece vivo. |
| 3 furos ficam | 4 | 5 | Uma entrada, uma varredura dos três chamados. |

Justificativas registradas ao lado dos números em `app/ponto/tests/test_selo_chokepoint_escrita.py:310`.

- Cada inserção passa pelo receiver em `app/ponto/signals.py:254`.
- O segundo chamador de produção executa dentro de outro callback, que permanece na fila do `TestCase`. `app/chamados/signals.py:398`.
- O registro novo é incondicional. Seu custo após commit inclui atomic próprio, trava do colaborador, consulta das órfãs e eventual retratação. `app/chamados/reconciliador.py:1960`, `:1973`.
- A trava antecipada podia barrar o mensal por `ordem_travas`. `app/ponto/services/fechamento.py:1120`.

O cenário da órfã de intervalo também recebe o registro adicional, mas possui somente o teto SQL de 32 consultas. `app/ponto/tests/test_selo_chokepoint_escrita.py:296`, `:410`.

A comparação de callbacks continua exata, por `assertEqual`. `app/ponto/tests/test_selo_chokepoint_escrita.py:351`.

## D2 — Tetos SQL

`TETOS` integralmente preservado. `app/ponto/tests/test_selo_chokepoint_escrita.py:73`.

## D3 — Transação simulada do OS6

Escolhida a semântica de registro sem execução, equivalente ao recorte do `TestCase`. A fila descarta registros feitos dentro de um atomic simulado que sofre rollback. `app/ponto/tests/test_os6_turno_aberto_saida.py:139`, `:145`, `:157`, `:168`.

O selo continua executando o reconciliador real extraído da produção e verificando religação, carimbo, fechamento e baixa do outbox. A execução pós-commit e a corrida pertencem aos testes da or6. `app/ponto/tests/test_os6_turno_aberto_saida.py:360`, `:379`, `:688`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470`, `:518`, `:607`.

As duas asserções de zero exceções permanecem intactas. `app/ponto/tests/test_os6_turno_aberto_saida.py:673`, `:674`.

## D4 — Censo dos demais testes [nao verificado]

| Arquivo e linha | Resultado da leitura |
|---|---|
| `app/chamados/tests/test_e4b_c4_orm.py:99`, `:115` | Conta callbacks da batida, comparando lote e avulso. Ambos recebem +1. |
| `app/ponto/tests/test_juiz_unico_eventos.py:835`, `:846` | Conta callbacks do mensal. O simulador chama somente os receivers do núcleo e do cartório. |
| `app/chamados/tests/test_e4b_c4v7_memoria.py:132` | Reconciliador substituído por `Mock`. |
| `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:47`, `:318` | Inserção simulada sem receivers. Contagem específica da regeneração. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:263` | Extrai somente o consumidor do outbox. |
| `app/chamados/tests/test_os6_relogio_memoria.py:587` | Extrai funções de retratação diferentes da função alterada na or6. |

Nenhuma alteração adicional indicada por essa leitura. Execução **[nao verificado]**.

## D5 — Produção

O diff contém exclusivamente os dois arquivos autorizados. Nenhum defeito adicional demonstrado nos caminhos examinados. Comportamento em execução **[nao verificado]**.

## RED-CERTO — Mutante

Duplicar o registro deve derrubar os seis cenários com contagem exata. Por exemplo, o cenário sem pergunta passa a registrar três callbacks, diante dos dois esperados. `app/ponto/tests/test_selo_chokepoint_escrita.py:311`, `:351`, `:386`.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1973 +1973,2 @@
     transaction.on_commit(_retratar_apos_commit)
+    transaction.on_commit(_retratar_apos_commit)
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`. A morte do mutante e o RED por ausência do registro ficam para certificação pelo Code. **[nao verificado]**.

## Validação

- `py_compile` executado pelo entry point `__main__`, interceptando a escrita de bytecode em memória. Dois arquivos compilados com sucesso.
- `git diff --check` passou. [nao verificado]
- Suite, REDs e opus final **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/ponto/tests/test_selo_chokepoint_escrita.py:310, testemunha=connection.run_on_commit, RED=app/ponto/tests/test_selo_chokepoint_escrita.py:351, quem-mais-le=app/ponto/signals.py:254 e app/chamados/signals.py:402, juizes novos=0, padrao=juiz unico.

## 20/12 00:48 · sessao 520cda117b7a · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code conferir os REDs e decidir os dois selos incompatíveis com o novo callback | onde: app/ponto/tests/test_os6_turno_aberto_saida.py:161 e app/ponto/tests/test_selo_chokepoint_escrita.py:304

A cura está aplicada na cópia. Os quatro arquivos modificados passaram pelo `py_compile`, com a saída retida em memória para cumprir a proibição de bytecode. `git diff --check` passou. A suite e os REDs permanecem **[nao verificado]**. [nao verificado]

## Decisões D1 a D10

| Decisão | Resultado |
|---|---|
| D1 | Retratação transferida para `on_commit`, com atomic próprio, trava anterior à leitura, `_transacao_viva` e tratamento de exceção. `app/chamados/reconciliador.py:1954` |
| D2 | E2 e selo F5 restaurados byte a byte da main indicada. Nenhuma alteração da or2–or5 foi necessária nesses trechos. `app/chamados/reconciliador.py:680`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:72` |
| D3 | A ordem das travas está detalhada abaixo. `app/chamados/reconciliador.py:1963` |
| D4 | O backfill pode recusar e descartar o callback. `app/chamados/services/foto_e4b.py:85`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:576` |
| D5 | Retorno `int` preservado. Em autocommit inclui a retratação executada imediatamente. Sob atomic conta os atos síncronos. Os dois leitores de produção descartam o retorno. `app/chamados/reconciliador.py:1931`, `app/ponto/signals.py:254`, `app/chamados/signals.py:402` |
| D6 | Seletor usa `q_vivas()` e a decisão usa `pergunta_viva()`. Ambas as autoridades servem ao caso. `app/chamados/reconciliador.py:1869`, `app/chamados/reconciliador.py:1912`, `app/chamados/models.py:4232` |
| D7 | Deduplicação mantém a ordem recebida para `motivos_da_emissao`, filtrada pelos motivos sobreviventes. A persistência continua ordenada alfabeticamente. `app/chamados/services/disputa_emissao.py:749`, `app/chamados/services/disputa_emissao.py:823` |
| D8 | Incompatibilidade residual do dublê os6, detalhada abaixo. `app/ponto/tests/test_os6_turno_aberto_saida.py:161` |
| D9 | Quatro REDs novos de transação, um de ordem dos motivos e as duas ordens da corrida. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:306`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:572` |
| D10 | Delta esperado de SQL e callbacks detalhado abaixo. `app/ponto/tests/test_selo_chokepoint_escrita.py:304` |

### D3 — Ordem das travas

- O callback adquire Colaborador antes de consultar perguntas. `app/chamados/reconciliador.py:1963`
- `remover_motivo(pergunta=...)` confere a trava existente e passa pelo carimbo de identidade e pela sequência de decisões. `app/chamados/models.py:2490`, `app/chamados/models.py:2556`, `app/chamados/models.py:3982`
- `fechar()` utiliza a porta Colaborador → Disputa → Chamado. O fechamento do pai pode chegar ao cartório pelo signal. `app/chamados/models.py:2310`, `app/chamados/signals.py:47`, `app/chamados/signals.py:241`
- O cartório detecta a ordem inversa e adia a lavra que exige Empresa. A guarda precede a chamada de `travar_entrega`. `app/ponto/services/cartorio.py:2435`, `app/ponto/services/cartorio.py:1055`, `app/ponto/services/cartorio.py:2515`
- O efeito financeiro agendado adquire Empresa e Colaborador em transação posterior. `app/ponto/services/fechamento.py:2289`, `app/ponto/services/fechamento.py:2323`

Assim, nos caminhos examinados, a aquisição de Empresa após Colaborador é evitada pela porta existente do cartório. A execução concorrente permanece **[nao verificado]**.

### D4 — Backfill

`medir_callbacks` identifica funções autorizadas pelo objeto de código. O novo callback cai em `efeito_pos_commit`, pois está fora desse conjunto. `app/chamados/services/foto_e4b.py:55`, `app/chamados/services/foto_e4b.py:85`

Se registrado no curso de uma tentativa fotografada, provoca recusa, rollback do dia e descarte da cauda da fila. O modo DRY também descarta os callbacks remanescentes. `app/chamados/management/commands/backfill_fio_morto_e4b.py:560`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:576`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:609`

O efeito é a retratação adiada não acontecer naquela tentativa recusada. O medidor não executa o novo callback dentro do atomic.

### D8 — Oito vermelhos os6

A causa identificável na leitura da or5 é o `ImportError` de `prefetch_related_objects` quando a retratação entra no ORM simulado. O dublê de `django.db.models` fornece somente `F` e `Q`. `app/ponto/tests/test_os6_turno_aberto_saida.py:467`, `app/chamados/reconciliador.py:1857`

D1 remove esse acesso síncrono. D2 restaura o caminho original do E2. Entretanto, surge uma incompatibilidade residual, pois `transacao = N(atomic=atomic)` não oferece `on_commit`. O novo ponto de falha é `AttributeError` ao agendar o callback. O receiver registra a exceção e o selo exige zero exceções. `app/ponto/tests/test_os6_turno_aberto_saida.py:161`, `app/chamados/reconciliador.py:1973`, `app/ponto/signals.py:255`, `app/ponto/tests/test_os6_turno_aberto_saida.py:666`

O traceback efetivamente ocorrido na or5 permanece **[nao verificado]**. O selo os6 foi preservado conforme D8.

### D10 — Tetos

Em relação à main, o delta esperado de SQL síncrono nos cenários dos tetos é **zero**, devido à restauração do E2 e ao adiamento das consultas da retratação. Em relação à or5, no caminho sem pergunta e sem trava anterior, saem o SELECT de trava e o SELECT das órfãs da transação da batida. `app/chamados/reconciliador.py:726`, `app/chamados/reconciliador.py:1973`

| Cenário do selo | Teto SQL | Callbacks fixados | Esperado |
|---|---:|---:|---:|
| Sem pergunta | 26 | 1 | 2 |
| 3 perguntas | 62 | 1 | 2 |
| Órfã de intervalo vetada | 32 | — | +1 callback |
| Furo vivo, 1 fecha | 254 | 4 | 5 |
| Furo vivo, 3 fecham | 318 | 4 | 5 |
| Furo vivo, 1 fica | 148 | 3 | 4 |
| Furo vivo, 3 ficam | 224 | 4 | 5 |

Fonte dos números fixados: `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `:218`, `:254`, `:277`, `:291`, `:296`, `:304`.

A incompatibilidade conhecida é a asserção exata de callbacks, em `app/ponto/tests/test_selo_chokepoint_escrita.py:344`. Os números medidos depois da cura permanecem **[nao verificado]**.

## Os 23 vermelhos de x_1

Cura esperada pela leitura do código, execução **[nao verificado]**.

| Teste | Decisão | Onde | [nao verificado]
|---|---|---|
| PDF `test_MORDE_a_coluna_do_papel_traz_o_PAGO_e_se_chama_Trabalhado` | D1/D2 | `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:69` |
| O85 `test_MORDE_a_hora_do_dia_sem_vinculo_entra_na_folha` | D1/D2 | `app/ponto/tests/test_o85_buraco_de_vinculo.py:78` |
| O85 `test_MORDE_o_dia_orfao_COLADO_na_vigencia_tambem_entra` | D1/D2 | `app/ponto/tests/test_o85_buraco_de_vinculo.py:103` |
| O85 `test_a_hora_orfa_NAO_vira_adicional` | D1/D2 | `app/ponto/tests/test_o85_buraco_de_vinculo.py:155` |
| F2 CoreJanelaDesligada | D7 | `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:258` |
| F2 CoreJanelaLigada | D7 | `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:258` |
| F2 UiJanelaDesligada | D7 | `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:258` |
| F2 UiJanelaLigada | D7 | `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:258` |
| O140 `test_MORDE_a_linha_do_dia_em_voo_nao_nasce_dizendo_furo` | D1/D2 | `app/ponto/tests/test_o140_furo_lavrado.py:363` |
| O140 `test_MORDE_o_mesmo_dia_vira_furo_quando_o_turno_fecha` | D1/D2 | `app/ponto/tests/test_o140_furo_lavrado.py:378` |
| O140 `test_MORDE_o_turno_que_cruza_a_meia_noite_nao_e_furo_enquanto_corre` | D1/D2 | `app/ponto/tests/test_o140_furo_lavrado.py:367` |
| OS6 `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:103` |
| PDF `test_RED_a_linha_carrega_o_PAGO_e_ele_difere_do_CRU` | D1/D2 | `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:83` |
| OS6 `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:109` |
| OS6 `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:115` |
| OS6 `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:112` |
| OS6 `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:118` |
| OS6 `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:124` |
| OS6 `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:121` |
| OS6 `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | D8 residual | `app/ponto/tests/test_os6_turno_aberto_saida.py:106` |
| PDF `test_a_celula_do_pdf_MORDE_mostra_o_PAGO` | D1/D2 | `app/relatorios/tests/test_pdf_realizado_do_dia.py:104` |
| `test_ninguem_julga_vitalidade_por_carimbo_cru` | D6 | `app/chamados/reconciliador.py:1869` |
| PDF `test_o_drill_do_espelho_vivo_le_o_mesmo_numero` | D1/D2 | `app/relatorios/tests/test_pdf_realizado_do_dia.py:133` |

A causa comum dos dez casos financeiros é o registro prematuro da trava de Colaborador e o veto subsequente `ordem_travas`. `app/chamados/services/trava_do_colaborador.py:62`, `app/ponto/services/fechamento.py:1120`

## RED-CERTO e mutantes

Os cinco patches abaixo passaram individualmente pelo `git apply --recount --unidiff-zero --check` sobre o resultado da obra. A morte pelos testes permanece para certificação pelo Code. [nao verificado]

**M18 — Voltar a retratação para a transação da batida.** Devem cair os REDs de gravação do mensal, ausência de trava no atomic e retratação após commit. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:572`, `:593`, `:607`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1973 +1973 @@
-    transaction.on_commit(_retratar_apos_commit)
+    _retratar_apos_commit()
```

**M19 — Retirar a trava inicial do callback.** Devem cair as duas ordens da corrida, pela ausência da espera ou da trava registrada. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470`, `:518`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1963 +1962,0 @@
-                PerguntaDisputa.trava_do_colaborador(colab)
```

**M20 — Obter a trava depois de consumir o queryset.** A primeira ordem da corrida lê antes do commit da emissão e perde a pergunta nascente. A segunda encontra a leitura iniciada sem trava. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:470`, `:518`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1887,0 +1888 @@
+    PerguntaDisputa.trava_do_colaborador(colab)
@@ -1963 +1963,0 @@
-                PerguntaDisputa.trava_do_colaborador(colab)
```

**M21 — Devolver motivos em ordem alfabética.** Deve cair o RED que exige `gps_mock` antes de `foto_ausente`, com duplicata e órfã removidas. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:306`

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -823 +823 @@
-    disputa.motivos_da_emissao = [m for m in motivos if m in motivos_lista]
+    disputa.motivos_da_emissao = motivos_lista
```

**M22 — Propagar a exceção do callback.** Deve cair o RED que exige saída normal do atomic, log e batida persistida. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:627`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1969 +1969 @@
-            _log.exception('entrada fechada: retratar órfãs colab=%s falhou', colab.pk)
+            raise
```

**M7 a M17 anteriores:** os textos desses mutantes não constam do brief recebido. A correspondência numérica e sua aplicabilidade individual estão **[nao verificado]**. Os que incidiam sobre o envelope síncrono do E2 precisam de rebase, pois esse envelope foi substituído. `app/chamados/reconciliador.py:1952`

## Diff entregue

Alterações disponíveis na cópia:

- [app/chamados/reconciliador.py](chamados/reconciliador.py:1848)
- [app/chamados/services/disputa_emissao.py](chamados/services/disputa_emissao.py:749)
- [app/chamados/tests/test_e4c_f5_guarda_reconciliador.py](chamados/tests/test_e4c_f5_guarda_reconciliador.py:72)
- [app/ponto/tests/test_orfao_com_par_nao_pergunta.py](ponto/tests/test_orfao_com_par_nao_pergunta.py:572)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -679,3 +679,3 @@
 
-def retratar_perguntas_absolvidas_por_celula(colab, *, agora=None, estrito=False, savepoint=True):
+def retratar_perguntas_absolvidas_por_celula(colab, *, agora=None, estrito=False):
     """E1 item 4 (03/09, corte Ronald): a pergunta que a CELULA SOBERANA absolveu
@@ -708,3 +708,3 @@
     from chamados.models import PerguntaDisputa
-    from chamados.services.trava_do_colaborador import colaboradores_travados, exigir_colaboradores_travados
+    from chamados.services.trava_do_colaborador import exigir_colaboradores_travados
     from core.utils import get_user_sistema
@@ -725,7 +725,5 @@
     # segue nao barrada pelo receiver dela, que ja engole (ponto/signals.py). Devolver 0 marcava o evento processado.
-    # A batida ja abre o savepoint que isola E2 e a retratacao das orfas.
-    # Chamadas avulsas conservam o savepoint proprio.
-    with transaction.atomic(savepoint=savepoint):
-        # Recusa barata antes da trava propria (F5 v1 item (1)), dentro da
-        # fronteira que protege a transacao do chamador de um erro de SQL.
+    with transaction.atomic():
+        # Recusa barata ANTES da trava (contrato F5 v1 item (1): recusa antes da trava pode), DENTRO do savepoint do E2:
+        # erro de SQL aqui nao aborta a transacao de quem chamou (a batida sob atomic).
         if not qs_perguntas_absolviveis(colab, **corte).exists():
@@ -733,4 +731,3 @@
         _user = get_user_sistema()
-        if savepoint or _cid not in colaboradores_travados():
-            PerguntaDisputa.trava_do_colaborador(_cid)
+        PerguntaDisputa.trava_do_colaborador(_cid)
         exigir_colaboradores_travados((_cid,), 'retratar_perguntas_absolvidas_por_celula')
@@ -1861,3 +1858,3 @@
     from django.utils import timezone
-    from chamados.juizes import dia_da_pergunta_trancado, pergunta_respondida
+    from chamados.juizes import pergunta_respondida, pergunta_viva
     from chamados.models import DecisaoPergunta, PerguntaDisputa
@@ -1871,5 +1868,5 @@
     perguntas = PerguntaDisputa.objects.filter(
+        PerguntaDisputa.q_vivas(),
         disputa__colaborador=colab, disputa__fechada_em__isnull=True,
         motivo='orfao_14h', conversa=False, data_evento__isnull=False,
-        materializada_em__isnull=True, validada_em__isnull=True,
     ).select_related('disputa', 'celula').order_by('pk')
@@ -1914,3 +1911,3 @@
         if (pergunta_em_voo(p.pk) or pergunta_respondida(DecisaoPergunta.composta(p))
-                or dia_da_pergunta_trancado(p)):
+                or not pergunta_viva(p, agora=agora)):
             continue
@@ -1935,3 +1932,4 @@
     """Varre chamados abertos do colab; retrata os de premissa morta E reata
-    perguntas orfas cuja ambiguidade morreu. -> int (retratados + reatados)"""
+    perguntas orfas cuja ambiguidade morreu. -> int (retratados + reatados
+    no ato; a retratacao pos-commit so entra na conta se executada na hora).""" [nao verificado]
     # A TESTEMUNHA MAIS FORTE LAVRA PRIMEIRO (O261 FASE 2, 13/10). Esta ordem
@@ -1953,18 +1951,24 @@
     # mesma funcao entrou no consumidor do EventoCelula. Sem cron novo por corte.
-    from chamados.models import PerguntaDisputa
-    from chamados.services.trava_do_colaborador import colaboradores_travados
+    n = retratar_perguntas_absolvidas_por_celula(colab)
 
-    # O INSERT da batida já ocorreu. A emissão pode ter lido a entrada ainda
-    # aberta e estar criando perguntas invisíveis até o commit dela. Mesmo [nao verificado]
-    # quando o cartório não tem célula para julgar, espere o dono antes da
-    # primeira leitura de perguntas e chamados.
-    with transaction.atomic():
-        if colab.pk not in colaboradores_travados():
-            PerguntaDisputa.trava_do_colaborador(colab)
-        n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
-        n += _retratar_orfas_de_entradas_fechadas(colab)
-        # A última leitura protege também os carimbos do E2 caso um juiz
-        # das órfãs engula um erro SQL e deixe a transação abortada.
-        if n:
-            _transacao_viva()
+    def _retratar_apos_commit():
+        nonlocal n
+
+        try:
+            from chamados.models import PerguntaDisputa
+
+            with transaction.atomic():
+                # A emissão pode ter lido a entrada aberta e ainda estar
+                # criando a pergunta. Espere o dono antes da primeira leitura.
+                PerguntaDisputa.trava_do_colaborador(colab)
+                retiradas = _retratar_orfas_de_entradas_fechadas(colab)
+                if retiradas:
+                    _transacao_viva()
+            n += retiradas
+        except Exception:
+            _log.exception('entrada fechada: retratar órfãs colab=%s falhou', colab.pk)
+
+    # A trava da retratação pertence a outro ato, depois do commit da batida. [nao verificado]
+    # Em autocommit o Django executa imediatamente e o retorno inclui o total.
+    transaction.on_commit(_retratar_apos_commit)
     n += reconciliar_perguntas_orfas_colab(colab)
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -748,3 +748,4 @@
 
-    motivos_lista = sorted(set(motivos))
+    motivos = list(dict.fromkeys(motivos))
+    motivos_lista = sorted(motivos)
     # O detector pode ter lido antes da batida que fechou o turno. Sob a
@@ -821,3 +822,3 @@
         _enviar_push_disputa_colab(disputa, list(novos), nova=False)
-    disputa.motivos_da_emissao = motivos_lista
+    disputa.motivos_da_emissao = [m for m in motivos if m in motivos_lista]
     return disputa
diff --git a/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py b/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py
--- a/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py
+++ b/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py
@@ -73,3 +73,3 @@
     atomic = next(no for no in ast.walk(funcao) if isinstance(no, ast.With)
-                  and ast.unparse(no.items[0].context_expr) == 'transaction.atomic(savepoint=savepoint)')
+                  and ast.unparse(no.items[0].context_expr) == 'transaction.atomic()')
     _i_trava(atomic)
@@ -80,4 +80,3 @@
     # Ancora pelo CONTEUDO, nunca pela posicao (a volta 1 do Codex achou o tag quebrado por um \`_user\` inserido antes).
-    i, = [k for k, no in enumerate(atomic.body) if isinstance(no, ast.If) and len(no.body) == 1
-          and ast.unparse(no.body[0]) == 'PerguntaDisputa.trava_do_colaborador(_cid)']
+    i, = [k for k, no in enumerate(atomic.body) if ast.unparse(no) == 'PerguntaDisputa.trava_do_colaborador(_cid)']
     assert ast.unparse(atomic.body[i + 2].targets[0]) == 'frescas'
diff --git a/app/ponto/tests/test_orfao_com_par_nao_pergunta.py b/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
--- a/app/po

[truncado em 20000 de 30480 caracteres]

## 20/12 00:44 · sessao aa5b5fb3e2ee · O38 · verificador · origem=Code

RESUMO: verde | proximo: colher construtor_dz2 e seguir o rito de prova | onde: app/docs/RELATO.md:813

## DIVERGENCIA

Nenhuma divergência comprovada pelos quatro anexos. A escolha da O38 é compatível com a regra de preenchimento das vagas. O cumprimento integral dos requisitos de entrada e precedência permanece parcialmente [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:16-35`

## NOTA

**1. Literal e alcance do aval**

O registro das 21:45 contém:

> zero construtor Codex ha 15 min; despachar toda obra da ORDEM VIVA com passo andavel.

A O38 aparece somente na linha de Estado, como escolha da sessão. `x_1 — app/docs/PROMPTS.md:4073`

O literal equivalente das 14:11 determina ainda a leitura do topo do RELATO, comboio primeiro e estacionamento individual por `!` ou lei. O literal integral das 21:45 está [nao verificado]. `x_1 — logs/AVAIS-1912/retoma_vaga_1912_1411.txt`

**2. Alcance fora das raias**

Sim, para o preenchimento da vaga. A ORDEM VIVA designa o topo prioritário, seguindo-se o bloco OBRAS inteiro, na ordem dele. `.claude/skills/fila-e-dossie/SKILL.md:25-29`

A VAGA-NUNCA-OCIOSA proíbe puxar obra fora do BACKLOG e exige os requisitos de entrada. `.claude/skills/fila-e-dossie/SKILL.md:16-21`

O corte vivo confirma expressamente: “Depois das raias, a vaga segue o bloco OBRAS na ordem dele”. A O38 está nesse bloco, fora das raias nominadas. `x_2 — marcador RAIAS e app/docs/BACKLOG.md:1499,2024`

**3. Precedência às 21:45**

- ESMERIL, PISTA-PESO e INTERVALO tinham cadeias de prova registradas em curso. SELOS-LENTOS esperava a trava atrás da volta_c9. `x_3 — RELATO, PAREI ! CLEAR das 21:08 e 21:37`
- Às 21:45, a O38 foi despachada. Às 21:48, BO-ROTULO recebeu a segunda vaga. Às 21:49, P14 esperava vaga após a volta vermelha. `x_3 — app/docs/RELATO.md:676,679 e PAREI ! CLEAR das 21:49`
- A afirmação de que a O38 era a única obra do bloco OBRAS com passo livre consta expressamente do registro da sessão. `x_1 — app/docs/PROMPTS.md:4073`

A conferência individual de **todas** as obras das raias e das anteriores à O38, no instante do despacho, está [nao verificado]. Também estão [nao verificado] os 15 minutos exatos de ociosidade e a linha formal `PUXADA` da O38 exigida pela regra. `.claude/skills/fila-e-dossie/SKILL.md:19,35`

**4. Entrada da O38**

| Requisito | Constatação |
|---|---|
| JÁ FAZ? | Parcialmente. O aviso afirma gravação mesmo quando a escolha resolve sem Batida. `x_4 — leitura_vm1/r.md, seção 1` |
| QUANTO AFETA? | 64 escolhas de 13 pessoas em 30 dias, acima do limiar de dez colaboradores. Dias distintos afetados [nao verificado]. `x_2 — BACKLOG.md:1499`; `CLAUDE.md:233-237` |
| CABE NA ORIGEM? | Sim. Desfecho devolvido pelo serviço central, com zero juiz novo previsto. `x_4 — leitura_vm1/r.md, seção 3` |
| Mão única | O brief inclui `app/ponto/services/veredito_celula.py`, enquadrando o escopo declarado em mão única. `x_4 — cabeçalho do brief`; `CLAUDE.md:159-160` |
| Dossiê completo | [nao verificado]. O mapa foi apresentado, mas o conteúdo integral de `logs/O38/DOSSIE/` não foi anexado. `.claude/skills/fila-e-dossie/SKILL.md:32-34` |
| Censo e perguntas de lei | O `rc=0` da dz1 é evidência indireta favorável. O wrapper exige censo antes da vaga e recusa perguntas de lei sem corte. Brief integral e recibo do censo [nao verificado]. `x_4 — construtor_dz1/r.rc`; `bin/codex_pergunta.sh:729`; `bin/disjuntor.py:3203-3229` |
| Parada própria | Nenhuma linha de estacionamento da O38 aparece no topo anexado. A fotografia integral do topo às 21:45 está [nao verificado]. `x_3 — topo do RELATO` |

**5. Compatibilidade com a lei e o corte vivo**

O aval respeita a ordem das vagas e preserva as paradas individuais. `x_1 — literal das 14:11`; `x_2 — BACKLOG.md:2024`; `CLAUDE.md:187-192`

A PARADA item 2 continua exigindo `!` específico para seus atos reservados. O RETOMA-VAGA autoriza despacho de obra andável, dentro dos portões existentes. `CLAUDE.md:189-192`

Há uma ressalva de dependência. A regra exige pré-requisito pousado, enquanto a sessão construiu sobre a junção P14 + ROTULO, reservando o pouso para depois das duas. O PROXIMO das 19:40 apontava especificamente o `r.rc` da mi1 como trava. A existência de pré-requisito funcional que exigisse pouso anterior à própria construção está [nao verificado]. `.claude/skills/fila-e-dossie/SKILL.md:17`; `x_2 — PROXIMO.md, 19:40 e 21:45`; `x_3 — RELATO.md:676`

**6. Autorização da dz2**

A dz2 tem fundamento autônomo na **VOLTA DO MEIO**, que determina o retorno ao construtor quando a volta fica vermelha. Curar também é ato PRE-APROVADO. `CLAUDE.md:146-149`; `.claude/skills/paradas-e-avais/SKILL.md:47-51`

A volta_dz1 registrou oito vermelhos, quatro herdados da REABRIR e quatro próprios da O38. A dz2 foi despachada sobre a junção com rq3. O cancelamento da prova superada tem autorização expressa no PRE-APROVADO-AMPLIA (a). `x_3 — app/docs/RELATO.md:812-814`; `.claude/skills/paradas-e-avais/SKILL.md:52-53`

Portanto, a abertura da dz2 dispensa novo RETOMA-VAGA, observados os portões normais de construção e prova. `CLAUDE.md:146-149`

## 20/12 00:37 · sessao ac77d7da60f9 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a volta intermediaria | onde: bin/suite.sh:875

**Cura aplicada.** A linha 876 voltou a ser idêntica à da main, incluindo o comentário. A decisão do registro é marcada na linha anterior somente quando `_RP_VM` está vazio. [nao verificado]

```diff
-  [ -n "$_RP_VM" ] || { _JOB_DECISAO=(--decidido); exit "$_rp"; }   # o rc da rota encerra a suite; so ROTA VM segue para a trava [nao verificado]
+  [ -n "$_RP_VM" ] || _JOB_DECISAO=(--decidido)
+  [ -n "$_RP_VM" ] || exit "$_rp"   # o rc da rota encerra a suite; so ROTA VM segue para a trava [nao verificado]
```

## D3 — Censo das âncoras

| Selo (em `bin/tests/`) | Arquivo alvo | Âncoras conferidas | Âncoras perdidas após cura |
|---|---|---|---|
| `test_suite_pouso_na_pista.sh:1034–1215` | `suite.sh` | 55 chamadas, todas com ocorrência única | 0 | [nao verificado]
| `test_suite_rota_pista.sh:750–860` | `suite.sh` | 47 chamadas, todas com ocorrência única | 0 | [nao verificado]
| `test_suite_pista_c16.sh:340–423` | `suite.sh` | 14 chamadas, todas com ocorrência única | 0 | [nao verificado]
| `test_suite_motivo.sh:296–382` | `suite.sh` | 33 chamadas e 3 âncoras fixas | 0 | [nao verificado]
| `test_rm_com_guarda.sh:200–429` | `suite.sh` | 14 verificações de contagem | 0 | [nao verificado]
| `test_volta_intermediaria_rc.sh:112–167` | `volta_intermediaria.sh` | 3 linhas exatas | 0 |
| `test_registro_job.sh:246,367` | `sombra.sh` | 2 substituições de caminho | 0 |
| `test_registro_job.sh:365` | `suite_impacto_host.sh` | 1 substituição de caminho | 0 |
| `test_suite_impacto_host_mundo.sh:112` | `suite_impacto_host.sh` | 1 linha exata | 0 |

O censo dos demais arquivos do diff encontrou chamadas funcionais, sem mutantes textuais sobre esses alvos:

- `acorda.py` (`test_acorda.sh:119`, `test_colher_rc.sh:118`).
- `registro_job.py` (`test_registro_job.sh:50,503`).
- `test_registro_job.sh` (`test_suite_impacto_host_mundo.sh:640`).
- `test_suite_impacto.py` (`test_suite_impacto.sh:4`).
- `test_suite_impacto_host_mundo.sh` (`test_registro_job.sh:613`).
- `test_volta_intermediaria_rc.sh` (nenhum leitor textual localizado no censo).

## D4 — Leitores literais

| Selo | Conferência | Âncoras perdidas |
|---|---|---|
| `test_suite_sh.sh:71–96` | 11 verificações literais e regex satisfeitas | 0 |
| `test_suite_motivo.sh:263` | `SUITE_ARVORE_MEDIDA` presente | 0 |
| `test_rm_com_guarda.sh:229,399` | Definição única da limpeza e presença de `_espera_rc` | 0 |
| `test_suite_impacto.py:1179` | Mensagem de recusa presente | 0 |
| `test_pista_certifica.sh:66` | Leitura indireta de `_FLAG_SO` por `bin/pista_certifica.sh:87` | 0 |
| `test_recursos_sourced.sh:31–42` | Guardas textuais de execução satisfeitas em `suite.sh` | 0 | [nao verificado]
| `test_cpuset_de_teste.sh:26–30` | Nenhum cpuset literal irregular em `suite.sh` | 0 | [nao verificado]

Observação fora do escopo D4. O delimitador `exit $?` usado por `test_ensaio_de_dinheiro_sincroniza_lavra.sh:17` desapareceu de `sombra.sh:615`. A ordem entre `lavra_de_prod` e `"$@"` continua satisfeita em `sombra.sh:614–615`.

## Prova

- `bash -n bin/suite.sh` retornou **0**.
- As três referências à âncora perdida voltaram de zero para uma ocorrência (`test_suite_pouso_na_pista.sh:1139`, `test_suite_rota_pista.sh:753,755`).
- Mutante correspondente à regressão: substituir novamente a linha 876 pela saída agrupada com `_JOB_DECISAO`.
- Diff da construção restrito a `bin/suite.sh:875–876`.
- Selos, RED executado e suite inteira: [nao verificado], conforme instrução de execução pela sessão. [nao verificado]

LEI-AKITA: origem=bin/suite.sh:875, testemunha=bin/suite.sh:876, RED=bin/tests/test_suite_pouso_na_pista.sh:1139, quem-mais-le=bin/tests/test_suite_rota_pista.sh:753,755, juizes novos=0, padrao=n/a (instrumento) [nao verificado]

## 20/12 00:27 · sessao b89c5ebc9c45 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir RED, M7, M8 e suite | onde: app/chamados/services/disputa_emissao.py:1700

## Decisões

- **D1.** Aplicada a leitura composta em `app/chamados/services/acoes_disputa.py:119`. O prefetch continua atendendo à leitura dos atos (`app/chamados/services/fio.py:294`, `app/chamados/models.py:5038`). Teto preservado no código, medição [nao verificado].
- **D2.** Os ramos podem divergir quando existe texto não vazio e somente um dos instantes de resposta, ato vigente ou coluna, está preenchido. A lista diverge se a pergunta também passar pelo juiz da vida (`app/chamados/models.py:5156-5163`, `app/chamados/juizes.py:1754`, `app/chamados/juizes.py:1799`).
  - **Há uma porta capaz de produzir essa divergência.** Uma reabertura com instante T2 seguida de resposta humana com relógio recuado para T1 grava a coluna em T1, embora a reabertura continue posterior na sequência dos atos. A resposta conserva seu instante original (`app/chamados/services/disputa_emissao.py:1700-1740`, `app/chamados/models.py:5074`, `app/chamados/models.py:5238-5251`). Ocorrência efetiva em produção [nao verificado].
  - O caso inverso, texto preenchido com coluna de instante vazia, é recusado pela guarda de escrita (`app/chamados/services/fio.py:2086-2089`). Conforme D2, o ramo SQL foi preservado.
- **D3.** A consulta complementar de disputas agora depende de `_disputas_faltantes` não vazio (`app/chamados/services/fio.py:489-492`).
- **D4.** Corrigido o quinto elemento do dublê para entregar o universo carregado (`app/folha/tests/test_os6_botao_do_dia_c2.py:70-71`). Preservadas as asserções do teste original. A carga real inicializa as chaves das abertas eleitas pelo container e complementa as eleitas restantes (`app/chamados/services/fio.py:322`, `app/chamados/services/fio.py:486-505`).
- **D5.** C5 usa `com_explicacao=False` (`app/folha/tests/test_os6_botao_do_dia_c5.py:130`). O outro teste verifica as chamadas por AST (`app/chamados/tests/test_validar_pergunta_listada.py:83-98`). Ambos foram preservados. Execução [nao verificado].
- **D6.** O diff de produção se limita à leitura composta e à condição da carga complementar (`app/chamados/services/acoes_disputa.py:112-120`, `app/chamados/services/fio.py:488-496`).
- **D7.** O Django elimina o SQL de `pk__in` vazio por `EmptyResultSet` [nao verificado nesta instalação]. Preservado o teste HTTP congelado existente (`app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:20`, `:329`). Acrescentei na OS6 um caso específico de disputa preterida com universo faltante, pois a correção do dublê original retira daquele teste a passagem pela carga complementar (`app/folha/tests/test_os6_botao_do_dia_c2.py:329-350`).

## Mutantes

**M7 — restaurar a pergunta crua.** Deve falhar `test_e4c_f5_selo_chamada.py::SeloChamadaTest::test_producao_respeita_catraca`, pela chamada sem leitura composta (`app/chamados/tests/test_e4c_f5_selo_chamada.py:189-193`).

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -119 +119 @@
-                    and not pergunta_respondida(DecisaoPergunta.composta(p)))
+                    and not pergunta_respondida(p))
```

**M8 — restaurar a consulta incondicional.** Deve falhar `test_os6_botao_do_dia_c2.py::CentralTest::test_RED_modal_carrega_perguntas_da_preterida_sem_reler_disputa`, pelo acesso indevido ao manager (`app/folha/tests/test_os6_botao_do_dia_c2.py:175`, `:329-350`).

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -489,4 +489,3 @@
-        if _disputas_faltantes:
-            for d in DisputaSupervisao.objects.filter(pk__in=_disputas_faltantes).select_related(
-                    'chamado', 'colaborador__empresa'):
-                _disputa_por_pk[d.pk] = d
+        for d in DisputaSupervisao.objects.filter(pk__in=_disputas_faltantes).select_related(
+                'chamado', 'colaborador__empresa'):
+            _disputa_por_pk[d.pk] = d
```

## Entrega

Diff gravado na cópia, com 32 inserções e 6 exclusões em três arquivos.

- `python3 -m py_compile` passou nos quatro arquivos solicitados. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Ambos os mutantes passaram em `git apply --check --recount --unidiff-zero`.
- Suite e execução dos mutantes [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

## 20/12 00:22 · sessao a56f0789a1fd · DESLIGADO-PORTA-DO-CHAMADO · sonda · origem=Code

RESUMO: verde | fila 0 | proximo: repetir a sonda de leitura | onde: app/chamados/services/trilha_reabertura.py:54

1. **Medida válida.** `vivos_nascidos_depois = 0`, com controle de 409 chamados. Dado raspado fornecido, execução independente [nao verificado].

2. Zero nascimento vivo posterior ao deploy no recorte medido. As portas `abrir` e `criar` recusam desligados sob trava (`app/chamados/models.py:1003`, `app/chamados/models.py:1165`). Para eventual ocorrência, cruzar `criado_em` com `efetivado_em` e consultar o evento `nascimento_chamado`, que registra a porta (`app/colaboradores/services/desligamento.py:265`, `app/chamados/models.py:1319`).

3. Se qualquer status fosse maior que zero com vivos igual a zero, os chamados encontrados estariam em estados terminais. `registrado` também integra `VIVOS`. Nesta medição, ambos os contadores são zero (`app/chamados/catalogo/motor.py:24-32`).

4. **Zero colaboradores com demissão vencida sem desligamento.** Quem estiver nessa condição escapa do juiz `esta_desligado`, que consulta exclusivamente a situação gravada (`app/colaboradores/services/desligamento.py:39-46`). O predicado literal da sonda está [nao verificado].

## 20/12 00:13 · sessao e0b660be459c · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/tests/test_o50_celula_apos_desligamento.py:377

**Construção entregue.** Sintaxe dos dez arquivos conferida com `python3 -m py_compile`, rc 0. Execução da suite e mordida dos mutantes [nao verificado]. [nao verificado]

### Decisões

- **D1:** preservado `preparar_regeneracao(..., entrega=True)` (`app/ponto/services/veredito_celula.py:371`).
- **D2:** atualizados os dublês e a asserção da preparação. Reforçada a ordem Empresa → Colaborador no teste da entrega (`app/ponto/tests/test_resolver_passa_na_frente.py:180`, `app/chamados/tests/test_porta_confere_trava_entrega.py:201`).
- **D3:** `declarar_dia.py` dispensou alteração. A porta do chat chama o escritor sem trava prévia (`app/core/views_ia.py:787`, `app/ponto/services/declarar_dia.py:167`). O caminho da validação de pergunta declara exclusivamente folga (`app/chamados/services/validacao.py:598`).
- **D4:** dependência encontrada. O pós-vínculo reutiliza a instância original (`app/ponto/views.py:3576`) e a grade consulta sua situação (`app/escala/services/leitor_celula.py:50`). Preservada a atualização de Empresa e situação a partir do dono relido (`app/ponto/services/veredito_celula.py:379`).
- **D5:** acrescentado teste de dois dias de falta pelo escritor real, exigindo ambos gravados, zero recusas e entrega registrada antes do dono (`app/ponto/tests/test_o50_celula_apos_desligamento.py:377`).

`LEI-AKITA: origem=app/ponto/services/veredito_celula.py::veredito_celula, testemunha=preparar_regeneracao, RED=app/ponto/tests/test_o50_celula_apos_desligamento.py, quem-mais-le=views.py e declarar_dia.py, juizes novos=0, padrao=Single Source of Truth`

### Mutantes

Todos conferidos individualmente com `git apply --check --recount --unidiff-zero`. Os resultados abaixo são as mordidas esperadas [nao verificado].

**c8_01** — suprime a geração da célula necessária. Deve cair na asserção de sucesso (`app/ponto/tests/test_o50_celula_apos_desligamento.py:246`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -529,2 +528,0 @@
-            from ponto.portas.celula import gerar_celulas_periodo
-            gerar_celulas_periodo(data, data, hoje=timezone.localdate(_agora_do_ato), colaborador_id=colaborador.pk)
```

**c8_02** — suprime a recusa e o rollback quando a célula continua ausente (`app/ponto/tests/test_o50_celula_apos_desligamento.py:269`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -532,4 +531,0 @@
-            if cel is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'veredito': veredito, 'acoes': [],
-                        'erros': ['Dia sem célula para registrar a decisão. Confira o vínculo de escala.']}
```

**c8_03** — remove o veto à geração pós-desligamento em competência exportada (`app/ponto/tests/test_o50_celula_apos_desligamento.py:280`).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1597,2 +1596,0 @@
-            if any(a <= d <= z for a, z, _m, _a in exp):
-                continue
```

**c8_04** — omite a trava da entrega na preparação do ato. Deve cair na conferência da ordem (`app/ponto/tests/test_o50_celula_apos_desligamento.py:301`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -371 +371 @@
-            dono = preparar_regeneracao([colaborador.pk], entrega=True)[colaborador.pk]
+            dono = preparar_regeneracao([colaborador.pk], entrega=False)[colaborador.pk]
```

**c8_05** — suprime a conferência da Empresa original contra a relida. Deve cair no subcaso da troca anterior ao `in_bulk` (`app/ponto/tests/test_o50_celula_apos_desligamento.py:341`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -375,3 +374,0 @@
-        if dono.empresa_id != empresa_id:
-            transaction.set_rollback(True)
-            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['O colaborador mudou de empresa.']}
```

**D5 — c8_06** — retira a preparação da entrega especificamente da declaração interna de falta, que omite `motivo`. Deve cair na comprovação dos dois atos com a entrega na ordem correta (`app/ponto/tests/test_o50_celula_apos_desligamento.py:377`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -371 +371 @@
-            dono = preparar_regeneracao([colaborador.pk], entrega=True)[colaborador.pk]
+            dono = preparar_regeneracao([colaborador.pk], entrega=motivo is not None)[colaborador.pk]
```

**Mutante adicional D4** — suprime a atualização da instância entregue pelo chamador. Deve cair na conferência do corte atualizado (`app/chamados/tests/test_porta_confere_trava_entrega.py:204`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -379,2 +378,0 @@
-        colaborador.empresa = dono.empresa
-        colaborador.situacao = dono.situacao
```

Certificação comportamental pendente do Code e do opus verificador [nao verificado].

## 20/12 00:09 · sessao 414fcdf5fbd2 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/janelas.py:87

**Construído.**

- D1. `dias_da_competencia` devolve a tupla original, consumida por `competencia_fechada` (`app/ponto/janelas.py:87–105`).
- D2. A guarda da folga consome essa função (`app/ponto/services/veredito_celula.py:373`).
- D3. Os dois registros acompanham a extração. Pela leitura do detector, permanece 47 (`app/core/tests/test_medida_turno_do_par.py:131,213,271`; `app/ponto/tests/test_contract_no_batida_date.py:258`).
- D4. Testes de competência civil preservados integralmente (`app/ponto/tests/test_folga_trabalhada_resolve.py:262,272`).

**Prova:** cinco arquivos passaram pelo `py_compile`, executado via `runpy` com gravação de bytecode interceptada. Suite e RED em execução [nao verificado]. [nao verificado]

**Mutante M1**, conferido com `git apply --check --recount --unidiff-zero`:

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -373 +373 @@
-    dias_envolvidos = sorted({dia for b in batidas for dia in dias_da_competencia(b.timestamp, data)})
+    dias_envolvidos = [data]
```

RED esperado nos dois testes de competência civil, pois M1 omite o dia da saída (`app/ponto/tests/test_folga_trabalhada_resolve.py:262,272`).

M2–M5 conservam as âncoras de vínculo, mapa de dias, ordem das travas e oferta da tela (`app/ponto/services/veredito_celula.py:384,398,424,430`; `app/colaboradores/services/calendario.py:797`). Aplicabilidade dos patches literais da volta 3 [nao verificado].

LEI-AKITA: origem=app/ponto/janelas.py::competencia_fechada, testemunha=dias_da_competencia, RED=core.tests.test_medida_turno_do_par e ponto.tests.test_contract_no_batida_date, quem-mais-le=app/chamados/services/materializacao.py:928, app/ponto/registro_batida.py:208, app/ponto/services/flip_batida.py:48, app/ponto/services/veredito_celula.py:381, juizes novos=0, padrao=Single Source of Truth.

## 20/12 00:05 · sessao daca64bc9271 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rever criterio B1 para data_local | onde: app/core/medida_turno_do_par.py:220

**D3 impede a construção.** `data_local(b.timestamp)` continua entrando na contagem.

- O detector reconhece explicitamente chamadas a `data_local` em `app/core/medida_turno_do_par.py:220`.
- O atributo `timestamp` recebe a marca `T` em `app/core/medida_turno_do_par.py:30` e `:154`.
- Essa marca inclui a chamada no critério B1 em `app/core/medida_turno_do_par.py:225`, contabilizado em `derivacoes_de_dia` na linha 438.

Pela leitura estática, a substituição proposta manteria a contagem em 48. A medição após a troca está [nao verificado].

Preservados os 47 registrados em `app/core/tests/test_medida_turno_do_par.py:131`.

Parei conforme D3, sem alterações. Diff, compilação e mutante M1 pendentes. M2–M5 [nao verificado].

## 20/12 00:05 · sessao 69df5e11a736 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED-CERTO e ajustar dublê fora do escopo | onde: app/ponto/tests/test_resolver_passa_na_frente.py:171

## Cura construída

O Resolver agora chama `preparar_regeneracao(entrega=True)` na abertura do ato. A autoridade existente trava Empresa, colaborador, disputa, chamado e pergunta nessa ordem. `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/cadastro_futuro.py:51–87`.

A troca concorrente de Empresa resulta em recusa com rollback, usando a instância relida sob a trava. `app/ponto/services/veredito_celula.py:369–379`.

### Alcance do ato inteiro

| Escritor | Efeito da cura | Referência |
|---|---|---|
| `criar_ausencia` | Recebe Empresa e colaborador previamente travados. | `app/ponto/services/ausencia.py:84–94` |
| `registrar_batida` | Executa a materialização sob as travas preparadas. | `app/ponto/services/veredito_celula.py:500` |
| `recompute_turnos` | Executa dentro do mesmo ato. | `app/ponto/services/veredito_celula.py:508` |
| `gerar_celulas_periodo` | Recebe a entrega exigida pela c7. | `app/ponto/services/veredito_celula.py:527`, `app/ponto/portas/celula.py:1525` |

## Censo dos chamadores

As conclusões abaixo decorrem da leitura estática.

| Chamador | Empresa antes do colaborador |
|---|---|
| `veredito_celula.py:527` | **Curado**, preparação na linha 371. |
| `ponto/management/commands/gerar_celulas.py:374` | Sim, preparação na linha 371. |
| `ponto/management/commands/gerar_celulas.py:328` | Sim, mesma preparação do lote na linha 371. |
| `colaboradores/services/vinculo.py:362` | Sim, linha 213. |
| `colaboradores/services/vinculo.py:969` | Sim, linha 950, quando alcança até hoje. |
| `colaboradores/services/vinculo.py:1025` | Sim, linha 1016, quando algum vínculo cobre hoje. |
| `colaboradores/management/commands/corrigir_escala_retroativa.py:235` | Sim, linha 199, conforme alcance ou autorização de lavra. |
| `escala/services/cadastro_tipo.py:358` | Sim, linhas 318 e 342, conforme alcance passado. |
| `escala/signals.py:70` e `:117` | Preparação nos escritores de vigência e âncora em `colaboradores/services/vinculo.py:213`, `:888` e `:1054`. |
| `escala/folgas.py:312` | Sim, para alcance passado ou mês corrente, linhas 177, 358, 440, 469 e 580. |
| `escala/folgas.py:416` e `:422` | Sim, preparação do Plano em `escala/views_plano_folgas.py:121`. |
| `escala/services/escala_auto_executor.py:107` e `:147` | Alcance futuro. Entrega preparada quando o reparentamento alcança o passado, em `colaboradores/services/vinculo.py:1189` e `:1208`. |
| `ponto/services/cadastro_futuro.py:153` | Alcance futuro. Entrega preparada na linha 140 quando há `apesar_da_lavra`. |
| `ponto/portas/regen_exportada.py:283` | Sim, linha 220, e preparação do plantio em `chamados/services/passivo_validado.py:414` e `:441`. |
| `ponto/portas/celula.py:1368` | Delegação da porta de dia. O ensaio de DIFF prepara entrega em `ponto/services/diff_frota.py:78`. |

Chamadas independentes examinadas em `ponto/management/commands/curar_residuo_bug115.py:138` e `ponto/management/commands/aplicar_col900.py:236`.

Nenhuma outra correção de chamador de produção foi identificada nesse censo estático. A certificação do alcance fica pendente do verificador. [não verificado em execução]

## RED-CERTO

Os cinco testes novos usam o POST real do Resolver e a classe `TransactionTestCase` com relógio congelado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:35`, `:223`.

| Teste | Mutante a aplicar | Resultado esperado do RED | [nao verificado]
|---|---|---|
| `test_c8_01` — linha 246 | Trocar `entrega=True` por `entrega=False` | `EntregaNaoTravada` ao gerar a célula. |
| `test_c8_02` — linha 269 | Apagar o rollback da recusa por célula ausente | O retrato persistido diverge. |
| `test_c8_03` — linha 280 | Remover o veto da competência exportada em `ponto/portas/celula.py:1597` | A célula nasce indevidamente e o retrato diverge. |
| `test_c8_04` — linha 301 | Restaurar a aquisição inicial somente do colaborador | O registro real da ordem acusa Empresa ausente ou tardia. |
| `test_c8_05` — linha 341 | Apagar a comparação da Empresa original ou a tradução de `UniversoMudouSobATrava` | Uma das duas janelas concorrentes deixa de produzir a recusa exigida. |

Os resultados dos REDs e mutantes estão **[não verificado]**, conforme a proibição de executar a suíte. [nao verificado]

## Bloqueio fora dos ARQUIVOS

O teste preexistente `app/ponto/tests/test_resolver_passa_na_frente.py:171` substitui `chamados.services.fio` por um módulo artificial que não oferece `UniversoMudouSobATrava`. O mesmo ambiente precisará representar a autoridade `preparar_regeneracao`.

O ajuste desse dublê cai fora dos quatro arquivos autorizados. A incompatibilidade foi encontrada por leitura estática. [não verificado em execução]

## Prova e diff

- Sintaxe dos dois arquivos alterados conferida pelo módulo `py_compile`, executado com a gravação de bytecode interceptada para respeitar a restrição.
- `git diff --check` sem apontamentos.
- Suíte e mutantes pendentes de execução pelo Code. [nao verificado]

Diff integral entregue na cópia de trabalho, com **185 inserções e 4 remoções** em dois arquivos.

- [veredito_celula.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-235543/app/ponto/services/veredito_celula.py:365)
- [test_o50_celula_apos_desligamento.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-235543/app/ponto/tests/test_o50_celula_apos_desligamento.py:206)

Diff da cura de produção:

```diff
@@
-    from chamados.services.trava_do_colaborador import empresa_relida_na_instancia
+    from chamados.services.fio import UniversoMudouSobATrava
+    from ponto.services.cadastro_futuro import preparar_regeneracao
@@
     with transaction.atomic():
-        from chamados.models import PerguntaDisputa as _PD_ordem
-        _PD_ordem.trava_do_colaborador(colaborador.pk)
+        # A ausência, as batidas e a geração de célula podem alcançar a lavra.
+        # Prepara Empresa -> Colaborador -> Disputa -> Chamado -> Pergunta no ato inteiro.
+        empresa_id = colaborador.empresa_id
+        try:
+            dono = preparar_regeneracao([colaborador.pk], entrega=True)[colaborador.pk]
+        except UniversoMudouSobATrava as exc:
+            transaction.set_rollback(True)
+            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(exc)]}
+        if dono.empresa_id != empresa_id:
+            transaction.set_rollback(True)
+            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['O colaborador mudou de empresa.']}
+        colaborador = dono
@@
-        empresa_relida_na_instancia(colaborador, 'veredito_celula')
```

Certificação funcional pendente do Code e do opus verificador.

## 19/12 23:57 · sessao 4aaa4cf828a7 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/colaboradores/services/situacional.py:16

## Entrega

- Recorte único por empresa, praça, nome, CPF e matrícula, consumido pela tela e pelo lote. `app/colaboradores/services/situacional.py:16`, `app/colaboradores/views.py:2759`, `app/colaboradores/views.py:2936`.
- Ordem conferida nas duas portas: `nome`, `pk`. Paginação de 30 na tela e 100 no lote. `app/colaboradores/views.py:2814`, `app/colaboradores/views.py:2914`, `app/colaboradores/views.py:2937`.
- Gate de rollout, cortados, preferência de praça e guarda de ação preservados. `app/colaboradores/views.py:2735`, `app/colaboradores/views.py:2743`, `app/colaboradores/views.py:2765`, `app/colaboradores/views.py:2910`.

## RED-CERTO

Os três testes usam a porta HTTP real, com relógio congelado na classe inteira. `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:17`.

| Caso | Mutante proposto | Falha esperada [nao verificado] |
|---|---|---|
| Matrícula | No lote, passar `f_q=''` ao recorte comum e restaurar a busca antiga por nome e CPF. | O primeiro lote perde as 100 linhas esperadas. Teste em `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:96`. |
| Empresa e praça | No lote, passar `f_praca=''` ao recorte comum. | O colaborador da outra praça aparece no último lote. Teste em `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:100`. |
| Guarda | Mover a guarda do lote de `views.py:2910` para depois de `views.py:2956`. | O HTTP ainda devolve 403, mas a captura detecta consulta a Colaborador. Teste em `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:105`. |

O terceiro caso sela a guarda já existente na base (`app/colaboradores/views.py:2918` da base). A mordida depende do mutante descrito e permanece [nao verificado].

## Prova

`py_compile` compilou os três arquivos do diff com sucesso. Executei a rotina CLI do módulo via `runpy`, com `PYTHONDONTWRITEBYTECODE=1` e a escrita do bytecode interceptada em memória, respeitando a proibição de gerar arquivos `.pyc`. [nao verificado]

Suite, RED executado e mutantes ficam para certificação pelo Code e pelo opus. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/situacional.py:16, testemunha=o recorte único, RED=app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:96, quem-mais-le=views.py:2759 e :2936, situacional.py:49 e :80, painel_cell.py:75, juizes novos=0, padrao=Single Source of Truth

## Diff

```diff
diff --git a/app/colaboradores/services/situacional.py b/app/colaboradores/services/situacional.py
index 399613485..d7e2d7d0c 100644
--- a/app/colaboradores/services/situacional.py
+++ b/app/colaboradores/services/situacional.py
@@ -13,6 +13,21 @@ dois nomes, e o template exibia os dois como se fossem medidas diferentes.
 """
 
 
+def filtrar_recorte(colabs_qs, *, f_empresa, f_praca, f_q):
+    """Aplica os filtros SQL de empresa, praça e busca da tela e dos lotes."""
+    from django.db.models import Q
+
+    if f_empresa.isdigit():
+        colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
+    if f_praca.isdigit():
+        colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
+    if f_q:
+        colabs_qs = colabs_qs.filter(
+            Q(nome__icontains=f_q) | Q(cpf__icontains=f_q) | Q(matricula_hasner__icontains=f_q)
+        )
+    return colabs_qs
+
+
 def _devices_map(ids):
     """{colaborador_id: DeviceColaborador} -- o device ATIVO mais recente de cada um. 1 query."""
     from colaboradores.models import DeviceColaborador
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
index e690272fe..f1639ca0f 100644
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2754,9 +2754,9 @@ def painel_situacional(request):
         corte = agora - timedelta(days=7)

     from colaboradores.queries import colaboradores_em_operacao, pracas_visiveis
+    from colaboradores.services.situacional import filtrar_recorte, montar_situacional
     colabs_qs = colaboradores_em_operacao().select_related('empresa', 'posto', 'usuario')
-    if f_empresa.isdigit():
-        colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
+    colabs_qs = filtrar_recorte(colabs_qs, f_empresa=f_empresa, f_praca=f_praca, f_q=f_q)
     # CORTADOS-PAINEL-0708 (BO Ronald 04/08 "colabs somem do filtro"): o gate
     # em_operacao exige ESCALA VIGENTE hoje — legitimo ("novos entram ao
     # ganhar escala"), mas a tela precisa DIZER quem cortou e por que, nunca
@@ -2779,13 +2779,6 @@ def painel_situacional(request):
                 'pk': _c.pk, 'nome': _c.nome,
                 'motivo': 'vigencia encerrada' if _teve else 'nunca teve escala',
             })
-    if f_praca.isdigit():
-        colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
-    if f_q:
-        from django.db.models import Q
-        colabs_qs = colabs_qs.filter(
-            Q(nome__icontains=f_q) | Q(cpf__icontains=f_q) | Q(matricula_hasner__icontains=f_q)
-        )

     # S3 fatia 1 parte 2 (02/09, corte Ronald) — A BIFURCACAO.
     #
@@ -2806,7 +2799,6 @@ def painel_situacional(request):
     # Coberto -> SELECT no placar, e a tela diz a hora ("atualizado HH:MM").
     # Nao coberto -> soma viva de sempre, sem carimbo de hora, batendo com a
     # lista. O topo SEMPRE fala do mesmo universo que a lista embaixo dele.
-    from colaboradores.services.situacional import montar_situacional
     _recorte_coberto = not (f_praca or f_plataforma or f_q
                             or request.GET.get('periodo', ''))
     placar = None
@@ -2913,7 +2905,7 @@ def painel_situacional_linhas(request):
     from django.utils import timezone as _tz_l
     from colaboradores.models import PreferenciaUI
     from colaboradores.queries import colaboradores_em_operacao
-    from colaboradores.services.situacional import ids_do_recorte, montar_situacional
+    from colaboradores.services.situacional import filtrar_recorte, ids_do_recorte, montar_situacional

     if not tem_acao(request.user, 'ver_painel_situacional'):
         from django.http import HttpResponseForbidden
@@ -2941,13 +2933,7 @@ def painel_situacional_linhas(request):
         corte = agora - _dt_l.timedelta(days=7)

     qs = colaboradores_em_operacao().select_related('empresa', 'posto', 'usuario')
-    if f_empresa.isdigit():
-        qs = qs.filter(empresa_id=int(f_empresa))
-    if f_praca.isdigit():
-        qs = qs.filter(posto__praca_id=int(f_praca))
-    if f_q:
-        from django.db.models import Q as _Ql
-        qs = qs.filter(_Ql(nome__icontains=f_q) | _Ql(cpf__icontains=f_q))
+    qs = filtrar_recorte(qs, f_empresa=f_empresa, f_praca=f_praca, f_q=f_q)
     qs = qs.order_by('nome', 'pk')

     if f_plataforma:
diff --git a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
new file mode 100644
index 000000000..6dad10c05
--- /dev/null
+++ b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
@@ -0,0 +1,111 @@
+"""A primeira página e os lotes do situacional entregam o mesmo recorte."""
+import datetime
+import re
+
+from django.contrib.auth.models import Permission, User
+from django.db import connection
+from django.test import TestCase
+from django.test.utils import CaptureQueriesContext
+from django.urls import reverse
+from django.utils import timezone
+from freezegun import freeze_time
+
+from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import EscalaColaborador, TipoEscala
+
+
+@freeze_time('2026-12-19 15:00:00')  # 12:00 local
+class LoteSituacionalMesmoRecorteTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        hoje = timezone.localdate()
+        cls.empresa = Empresa.objects.create(
+            razao_social='EMPRESA RECORTE', cnpj='45723174000114',
+            ativa=True, em_rollout=True)
+        outra_empresa = Empresa.objects.create(
+            razao_social='OUTRA EMPRESA RECORTE', cnpj='12345678000195',
+            ativa=True, em_rollout=True)
+        cls.praca = Praca.objects.create(nome='PRACA RECORTE', cidade='Londrina', estado='PR')
+        outra_praca = Praca.objects.create(nome='OUTRA PRACA RECORTE', cidade='Maringá', estado='PR')
+        posto = Posto.objects.create(nome='POSTO RECORTE', empresa=cls.empresa, praca=cls.praca)
+        posto_outra_praca = Posto.objects.create(
+            nome='POSTO OUTRA PRACA', empresa=cls.empresa, praca=outra_praca)
+        posto_outra_empresa = Posto.objects.create(
+            nome='POSTO OUTRA EMPRESA', empresa=outra_empresa, praca=cls.praca)
+        escala = TipoEscala.objects.create(
+            codigo='RECORTE_12X36', descricao='RECORTE', tipo_ciclo='12x36',
+            hora_inicio=datetime.time(7), hora_fim=datetime.time(19),
+            minutos_jornada=720)
+
+        def criar(numero, posto, nome, matricula, cpf=None):
+            cpf = cpf or str([cpf] + numero)
+            usuario = User.objects.create_user(username=cpf)
+            colab = Colaborador.objects.create(
+                cpf=cpf, nome=nome, matricula_hasner=matricula, empresa=posto.empresa,
+                posto=posto, usuario=usuario, onboarding_completo=True, situacao='ativo')
+            EscalaColaborador.objects.create(
+                colaborador=colab, posto=posto, tipo_escala=escala,
+                data_inicio=hoje - datetime.timedelta(days=30),
+                data_ancora_colaborador=hoje, ativa=True)
+            return colab
+
+        # Matrículas com o termo 87321, nomes em ordem inversa à de criação.
+        cls.alvos = [
+            criar(i, posto, f'ALVO {i:03d}', 87321000 + i)
+            for i in reversed(range(131))
+        ]
+        cls.fora_praca = criar(131, posto_outra_praca, 'ZZ OUTRA PRACA', 87321131)
+        cls.fora_empresa = criar(132, posto_outra_empresa, 'ZZ OUTRA EMPRESA', 87321132)
+        # O termo 7321 também casa por nome ou CPF; o último não casa por nada.
+        cls.por_nome = criar(133, posto, 'ALVO 7321', 900133)
+        cls.por_cpf = criar(134, posto, 'ALVO CPF', 900134, cpf='[cpf]')
+        criar(135, posto, 'FORA DA BUSCA', 900135)
+
+        cls.leitor = User.objects.create_user(username='leitor-recorte')
+        cls.leitor.user_permissions.add(Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_painel_situacional'))
+        cls.staff = User.objects.create_user(username='staff-recorte', is_staff=True)
+        cls.staff.user_permissions.add(Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_dashboard_gestao'))
+        cls.url_tela = reverse('colaboradores:painel_situacional')
+        cls.url_lote = reverse('colaboradores:painel_situacional_linhas')
+
+    def _ids(self, resposta):
+        self.assertEqual(resposta.status_code, 200)
+        return [int(pk) for pk in re.findall(r'id="ps-row-(\d+)"', resposta.content.decode())]
+
+    def _assert_recorte(self, filtros, colabs):
+        esperados = [c.pk for c in sorted(colabs, key=lambda c: (c.nome, c.pk))]
+        self.client.force_login(self.leitor)
+        tela = self.client.get(self.url_tela, filtros)
+        ids = self._ids(tela)
+        self.assertEqual(ids, esperados[:30])
+        self.assertEqual(tela.context['total_ativos'], len(esperados))
+        self.assertContains(tela, f'__psTotalServidor={len(esperados)};')
+
+        resposta = tela
+        for offset in range(30, len(esperados), 100):
+            self.assertEqual(resposta.context['proximo_offset'], offset)
+            resposta = self.client.get(self.url_lote, {**filtros, 'offset': offset})
+            lote = self._ids(resposta)
+            self.assertEqual(lote, esperados[offset:offset + 100])
+            ids.extend(lote)
+        self.assertIsNone(resposta.context['proximo_offset'])
+        self.assertEqual(ids, esperados)
+
+    def test_busca_so_por_matricula_entrega_todas_as_linhas_uma_vez(self):
+        self._assert_recorte(
+            {'q': '87321'}, [*self.alvos, self.fora_praca, self.fora_empresa])
+
+    def test_empresa_praca_e_busca_compoem_o_mesmo_recorte(self):
+        self._assert_recorte(
+            {'empresa_id': self.empresa.pk, 'praca_id': self.praca.pk, 'q': '7321'},
+            [*self.alvos, self.por_nome, self.por_cpf])
+
+    def test_lote_recusa_sem_acao_antes_de_consultar_colaborador(self):
+        self.client.force_login(self.staff)
+        with CaptureQueriesContext(connection) as consultas:
+            resposta = self.client.get(self.url_lote, {'offset': 'invalido'})
+        self.assertNotContains(resposta, 'class="ps-row"', status_code=403)
+        tabela = connection.ops.quote_name(Colaborador._meta.db_table)
+        self.assertEqual([q['sql'] for q in consultas if tabela in q['sql']], [])
```


## 19/12 23:48 · sessao b24b273e5d03 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para corrigir a precedencia, os portoes de entrada e o contrato | onde: app/docs/CORTES.md:829-831, app/docs/PROMPTS.md:3906, app/docs/PISTA.md:174-179

## DIVERGÊNCIA

**1. A classe 1 pode furar a PRECEDÊNCIA vigente.** A cadeia SELOS-LENTOS → B3-SOLTA → ESMERIL e PISTA-42 recebe a universal primeira vaga andável antes de qualquer outra obra. Uma inteira de outra obra na classe 1 passaria na frente dessa cadeia na classe 2. Dentro da classe 2, a precedência também precisa prevalecer sobre a chegada. O aval declara que mantém a precedência, mas sua ordenação permite violá-la. `app/docs/CORTES.md:830`, x_2, x_1.

**2. A classe 2 ignora duas restrições das raias.** LIMPEZA-3 e REGISTRO-LIMPO só constroem e verificam com vaga ociosa. Ambas ganhariam prioridade sobre obras da classe 3. A leitura literal também inclui ESMERIL-V2 e O243, do bloco PAREI. `app/docs/CORTES.md:829-831`, `app/docs/BACKLOG.md:9,1674,1943`.

**3. A promoção após duas horas não garante atendimento.** Uma sequência contínua de jobs da classe 1 pode impedir indefinidamente a execução dos promovidos à classe 2. A garantia declarada em x_1 permanece sem mecanismo suficiente. A ocorrência desse cenário em produção [nao verificado]. (x_1, OBJETIVO.)

**4. A primeira condição da PECA-E-PISTA foi ampliada.** O corte exige recorte e verificador verdes para liberar a inteira de pre-opus **com pista cheia**. O aval V2 escreve essa exigência incondicionalmente. Isso impediria lançar a inteira em paralelo ao verificador quando existe vaga, contrariando o próprio PROIBIDO de alterar a PECA-E-PISTA. `app/docs/PROMPTS.md:3906`, x_1.

**5. O contrato permanece incompleto.** COMO SE MEDE contém os indicadores e as janelas, mas omite o resultado esperado, expressamente exigido pela regra. QUEM DESLIGA menciona `git revert`, sem estabelecer a condição de desligamento nem como a reversão chega aos dois servidores remotos. `app/docs/PISTA.md:174-179`, `app/docs/BACKLOG.md:2919`, x_3.

## NOTA

### 1. Conferência dos fatos e precedentes

| Afirmação do aval | Conferência |
|---|---|
| Pista 21, pista3 10, VM 29 às 23:27 | [nao verificado] naquele horário. Às 23:40 eram respectivamente 14, 21 e 24 esperando. (x_2.) |
| Pista3 estimava mais de 5 h às 23:09 | Confere. (x_2, RELATO 23:09.) |
| Último pouso às 21:06 | Confere com o último pouso apresentado, `pouso_j2`, rc 0. Ausência de pouso posterior fora do recorte [nao verificado]. (x_2.) | [nao verificado]
| Inteiras de obras quase prontas atrás de mutantes | [nao verificado]. O retrato não associa cada job enfileirado à obra e ao tipo. (x_2, x_3.) |
| ESMERIL-ANDA | Confere. Construção e voltas seguem, preservada a ordem de pouso. `app/docs/CORTES.md:738`. |
| TUDO-ANDA | Confere. Construção paralela e despacho das obras andáveis. `app/docs/PROMPTS.md:3677`. |
| CORTES.md:822 | A referência corresponde à região do corte anterior. A cláusula vigente está na linha 830 da cópia e é reafirmada em x_2. |
| MOTOR-VIRA-FATIA-V4, item 5 | Confere. Alteração da raia com marcador no mesmo commit. `app/docs/CORTES.md:847`. |
| PISTA-PRIMEIRO-JA-V2 | Confere como precedente de prioridade para ABONO e RAMO2-B, comp. 11. `app/docs/PROMPTS.md:3060`. |
| PISTA.md:174 | Confere. CONTRATO-DE-INSTRUMENTO. |
| OMITI ESMERIL-VOLTA-SOZINHA-V2 | Correto. Trata da exclusividade durante a bateria de host na VM. (x_5, item 1 do corte.) |

**Sobre a jm1:** lançada às 20:48, pedida à pista às 22:50:33 e rodando desde 23:04:10. Esperou aproximadamente 13 min e 37 s na fila da pista. Às 23:27 já rodava. O V2 deixou de nomear a jm1, portanto esse fato não demonstra falsidade da afirmação genérica sobre outras inteiras. (x_1, x_2.)

A versão 11.1 do script citado no ATALHO, seu aval e as palavras que dispararam o alarme [nao verificado].

### 2. Compatibilidade com leis e cortes

- Acrescentar as quatro obras está expressamente autorizado pelo V2. PRODUTO passa de cinco para nove obras inscritas. O limite vigente de duas vagas Codex e o teto instrumental de quatro dizem respeito a construtores simultâneos. Teto de quantidade de obras inscritas [nao verificado]. `bin/codex_vagas.conf:1`, `bin/codex_admissao.py:54`, `app/docs/PROMPTS.md:4021`, x_2.
- As quatro obras já existem no BACKLOG. `app/docs/BACKLOG.md:1953,2326,2731,3331`.
- A seleção por prioridade pode preservar L-074, L-105, a certificação do pouso e os mutantes obrigatórios. `app/docs/LEIS.md:103,133`, `bin/suite.sh:790-809`, `app/docs/CORTES.md:747`.
- SEM-TRANSBORDO-V4 é compatível com prioridade no servidor. Com pista viva, a fila cheia ou sem medida deve permanecer na pista. A fatia ainda estava em prova. (x_4, PROXIMO 22:01, x_5, SEM-TRANSBORDO-V4.)
- A ordenação por chegada também modifica a ordem residual do bloco OBRAS. Convém explicitar que essa mudança vale para a seleção de suites, pois a ORDEM-VIVA prevê a ordem do próprio bloco. `app/docs/CORTES.md:829`, x_1.

### 3. Onde a fila é escolhida

**Servidor atual:** ambos os scripts recebem `pede`, criam o diretório do job e disparam `roda.sh` imediatamente. `estado` apenas enumera os diretórios. O mecanismo que escolhe quem começa, a garantia de FIFO e a admissão efetivamente instalada [nao verificado], porque `roda.sh` não foi fornecido. (x_3.)

**Cliente atual:** consulta pista3 e pista 2, prefere vaga imediata e, na falta desta, a menor estimativa elegível. O desempate favorece pista3. Depois do aceite acompanha o id no host correspondente. `bin/suite.sh:496-606,665-679,690-722`.

| Alternativa | Consequência |
|---|---|
| Seleção no servidor | Pode reordenar jobs já enfileirados e recalcular a promoção, escolhendo entre os elegíveis por peso. Exige incorporar o mecanismo real de seleção ao repositório. (x_3, x_4.) |
| Ordem de pedido no cliente | Pode ordenar pedidos futuros. Para controlar a promoção dos jobs já aceitos, precisaria controlar também a fila remota. Criar uma fila anterior ao `pede` alteraria QUEM ESPERA e a regra da SEM-TRANSBORDO. `bin/suite.sh:665-679`, x_3, x_5. |

**A seleção no servidor é a alternativa compatível com o contrato.** Depende da parte 3 da PISTA-PESO, que traz o servidor ao repositório. A precedência global entre vagas de duas pistas independentes também precisa ser definida. `app/docs/BACKLOG.md:2919`, x_3.

### 4. Identificação dos jobs

| Tipo | Informação disponível no cliente |
|---|---|
| Inteira pre-opus | `--motivo "pre-opus <OBRA>"` e guarda de inteira. `bin/suite.sh:255,313-341`. |
| Inteira de pouso | Motivo, obra e guarda de certificação. `bin/suite.sh:813-824`. |
| Recorte | `--only`, com labels. `bin/suite.sh:191-214`. |
| Volta | `--volta <base>`; pode virar `volta-inteira`. `bin/suite.sh:257-285,331-336`. |
| Mutante | Argumento específico ausente na interface atual. `bin/suite.sh:191-214`. |

O caminho da cópia permite reconhecer algumas obras pelo identificador canônico, com recusa de ambiguidades. Esse reconhecedor existe em `bin/disjuntor.py:3325-3353`.

O servidor recebe apenas SHA, paralelismo e labels. Uma inteira de pouso e uma de pre-opus podem chegar com o mesmo formato de pedido. `bin/suite.sh:665-669`, x_3.

Jobs antigos sem identidade comprovada caem na classe 3 pelo contrato do V2 e são promovidos após duas horas contadas do ingresso original. (x_1, OBJETIVO e CONTRATO.)

### 5. Fonte da classe

A linha RAIAS pode ser a fonte única de pertencimento às raias. Já existem leitor e validação de frescor contra o HEAD e o marcador. `bin/rc_sem_colher.py:679-689,828-871`, `bin/hook_stop_fila1.py:247-270`.

O cliente pode fornecer a identidade da obra e o tipo. O servidor, responsável pela seleção, precisa conhecer a ordem vigente, inclusive quando esta mudar durante a espera. Hoje esses metadados estão ausentes do protocolo. `bin/suite.sh:665-669`, x_3.

- **PAREI:** pela literalidade do V2, seria classe 2. A correção precisa restringir essa classe inicial às raias ativas, respeitando o estacionamento. `app/docs/BACKLOG.md:9`, `bin/hook_stop_fila1.py:1732-1753`.
- **Cauda de fatia:** uma fatia da PISTA-PESO herda sua identidade canônica e classe. Identidades qualificadas que distinguem obras, como `O9 (C)`, precisam manter a cauda. Identidade ambígua cai na classe 3. `CLAUDE.md:169-170`, `bin/disjuntor.py:753-774,3325-3366`, x_1.

### 6. Estimativa e medida

A estimativa atual é:

`(restante em voo + quantidade na fila × D) / 2`

D é a maior duração válida entre até cinco recibos recentes. O limite de 1.800 s é de elegibilidade da rota e pode ser reduzido por `--espera`. `bin/suite.sh:496-547,589-606`.

Com reordenação, a conta pode superestimar a espera da classe 1 e subestimar a da classe 3. A admissão por peso também exige considerar o paralelismo efetivo. `bin/suite.sh:514-547`, `app/docs/BACKLOG.md:2919`.

A espera real continua mensurável pela diferença entre ingresso e início. Para medi-la por classe, é necessário registrar classe original, promoção, classe de partida e tratamento dos jobs ainda esperando. O `estado` atual apresenta somente os últimos oito terminados e seu formato é lido por expressões estritas do cliente. (x_3, `estado`, `bin/suite.sh:507-513`.)

### 7. PECA-E-PISTA e precedência

A segunda condição do aval confirma a retenção de obra nova da fila livre com pista cheia. O texto vigente retém expressamente **construtor e suite**. A expressão adicional «ainda sem construtor» precisa preservar esse alcance. `app/docs/PROMPTS.md:3906`, x_1.

Uma inteira passiva em paralelo ao verificador pode entrar quando há vaga, respeitada a volta do meio. Com pista cheia, espera recorte e verificador verdes. `CLAUDE.md:146-150`, `app/docs/PROMPTS.md:3906`.

A precedência da cadeia convive com chegada dentro da classe 2 mediante exceção expressa à ordem cronológica. Para preservar integralmente a PRECEDÊNCIA, essa exceção deve alcançar também a classe 1. `app/docs/CORTES.md:830`.

### 8. CONTRATO e PRONTO

Os cinco campos nominais estão presentes. O registro em cinco linhas no RELATO [nao verificado]. `app/docs/PISTA.md:174-179`, x_1.

O PRONTO é alcançável mediante correção das divergências e implementação no servidor. Os obstáculos atuais demonstrados são:

- Protocolo sem identidade ou tipo. `bin/suite.sh:665-669`, x_3.
- Seleção efetiva remota ausente dos anexos. (x_3.)
- Rota ainda baseada no limite de 1.800 s. `bin/suite.sh:589-606`.
- Ausência de classe nas informações de estado necessárias à medição. (x_3.)

A base completa de duas horas anteriores, classificada pelos mesmos critérios da medição posterior, [nao verificado]. Pode ser medida antes da ativação da prioridade, preservando uma definição comum de espera. `CLAUDE.md:29-30`, x_1, CONTRATO.

A conferência x_6 trata do reencaminhamento rejeitado. Seus números pertencem a outro retrato. A x_7 trata do V1 e serve como antecedente da presente conferência. (x_5, x_6, x_7.)

Identidade Git da cópia [nao verificado], por ausência de metadados `.git`. Conferência realizada somente em leitura.

_5333 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
