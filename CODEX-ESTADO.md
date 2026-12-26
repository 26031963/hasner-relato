# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 19:09** · publicado em **26/12/2026 19:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 19:09 · sessao c107e27a98a6 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: seguir os quatro itens na vez definida | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem dispensa expressa. O texto tem autoridade de corte Ronald (CLAUDE.md:211-215).

**OBSERVACAO**

1. **(1) CAMPO:** a espera pela LISTA cai expressamente. A ordem anterior registrada em app/docs/CORTES.md:2213 e app/docs/BACKLOG.md:3063 fica emendada. Escopo, teto e portões de pouso permanecem exigíveis (CLAUDE.md:175-178).

2. **(1) LISTA:** continua esperando a GAVETA no ar ou encerrada. A sequência sigilo, Gaveta, EC141 está confirmada em app/docs/CORTES.md:2330. As três correções do QUATRO-RESPOSTAS continuam valendo (app/docs/CORTES.md:2165-2169).

3. **(1) PILHA:** continua depois da LISTA e da PAGINA-UNICA, antes da parte A da Folha. O BATIDA-RESPONDE-ANTES e o TARDE-TRES-ITENS são compatíveis com o novo corte. Nenhum outro aval conflitante identificado na cópia (app/docs/CORTES.md:2212-2214; app/docs/BACKLOG.md:826).

4. **(1) Arquivos comuns:** identificados `painel_campo.html` e `estrutura.py`. A LISTA consome `donos_dos_postos`, enquanto o CAMPO altera o escritor `por_postos_supervisor`. A junção da última obra sobre a primeira respeita a L-107 (app/colaboradores/services/estrutura.py:146-164; app/docs/CORTES.md:2133,2213; app/docs/LEIS.md:135). A PILHA também compartilha `estrutura.py` com o CAMPO (RELATO:24225, anexo).

5. **(2) ENTRADA-DE-OBRA:** a dispensa expressa do bloqueio pela pergunta (2) é escolha de produto do Ronald, com precedente na própria GESTAO-DE-CAMPO. As perguntas (1), (3), (4) e (5) continuam obrigatórias (app/docs/LEIS.md:631,669; CLAUDE.md:258-289). A ACORDA fatia 2 consta como pousada em 4f68724a8 (app/docs/BACKLOG.md:2434).

6. **(2) Contrato:** o código distingue supervisão por empresa de supervisor por posto. `get_colaboradores_visiveis` já utiliza o recorte de postos para `supervisor_posto`. O contrato precisa considerar essa diferença ao avaliar a necessidade do cadastro BASE e as permissões de escala (app/colaboradores/mixins.py:213-226,251-260,322-347; app/docs/BACKLOG.md:2946).

7. **(3) Fila e moratórias:** corrigir trava comprovadamente vencida e devolver a obra à sua posição respeita DEPENDENCIA-PUXA, a ordem do BACKLOG e TUDO-ANDA. Nenhuma ferramenta nova é autorizada. Eventual defeito deve ser registrado com referência à fatia TRAVA-VENCIDA-FONTE já existente (.claude/skills/fila-e-dossie/SKILL.md:25-36; app/docs/PROMPTS.md:3677; app/docs/BACKLOG.md:1543,3365; app/docs/LEIS.md:140).

8. **(3) `rc_sem_colher.py`:** há três causas possíveis para a omissão da ESCOPO-POR-BASE:
   - Pastas de obra sem atualização nas últimas 24 horas ficam fora do universo (bin/rc_sem_colher.py:155,238-243).
   - O leitor exige a chave literal `- travada por:`, e o reconhecimento de pouso exige o ID da obra (bin/rc_sem_colher.py:174,613-618,639-645).
   - A confirmação da dependência ainda consulta o BACKLOG, enquanto o fim da própria obra também consulta commits. É a duplicidade de fonte já registrada (bin/rc_sem_colher.py:431-456,663; app/docs/BACKLOG.md:1543).

9. **(4) e Proibido:** compatíveis. A leitura cabe ao Codex após os construtores indicados, respeitando a exclusividade da bateria de host, a janela do registro, o TXT da 12, as permissões e as paradas por lei ou `!` (app/docs/LEIS.md:673; app/docs/CORTES.md:2289-2292,2330; CLAUDE.md:193-207).

10. **Pronto:** os quatro PROXIMO fornecidos já refletem a nova ordem, inclusive a espera da ESCOPO-POR-BASE somente para leitura e contrato. A tabela operacional das travas e o contrato são entregas compatíveis, observando o teto de 25 linhas por seção de marco do RELATO (x_3_estado_de_hoje.txt:2,8,14,21-23; app/docs/LEIS.md:157).

**NAO VERIFICADO**

- Existência de terceiro arquivo compartilhado entre CAMPO e LISTA. Os diffs completos e os contratos dos lotes não foram fornecidos [nao verificado].
- Qual das condições do `rc_sem_colher.py` efetivamente impediu o alerta antes das 19:06. Falta o PROXIMO anterior e seus metadados [nao verificado].
- A contagem de 317/354 travas, os mapas completos, o término dos construtores das 18:05 e o estado atual da bateria de host [nao verificado].
- Registro do próprio aval SOLTA-O-QUE-SO-A-ORDEM-SEGURA-2612-1910 no commit da cópia [nao verificado]. [nao verificado]

## 26/12 19:09 · sessao 5de617f6d1c1 · HAIKU-OPERADOR-PERGUNTA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere diff, RED e mutantes | onde: app/core/views_ia.py:28

**Os doze sítios corrigidos**

- `core/views_ia.py:92` → `core/views_ia.py:96`
- `core/views_ia.py:532` → `core/views_ia.py:532`
- `core/views_ia.py:909` → `core/views_ia.py:915`
- `core/views_ia.py:949` → `core/views_ia.py:996`
- `core/views_ia.py:1016` → `core/views_ia.py:1013`
- `relatorios/views.py:1549` → `relatorios/views.py:1554`
- `relatorios/views.py:1550` → `relatorios/views.py:1550`
- `ferias/test_a3_situacao_de_ferias.py:426` → `ferias/test_a3_situacao_de_ferias.py:424`
- `ferias/test_a3_situacao_de_ferias.py:496` → `ferias/test_a3_situacao_de_ferias.py:489`
- `ferias/test_a3_situacao_de_ferias.py:596` → `ferias/test_a3_situacao_de_ferias.py:593`
- `ferias/test_a3_situacao_de_ferias.py:972` → `ferias/test_a3_situacao_de_ferias.py:966`
- `ferias/test_a3_situacao_de_ferias.py:1003` → `ferias/test_a3_situacao_de_ferias.py:998`

**Ciclo de imports.** A inspeção estática transitiva alcançou 37 módulos locais, sem caminho de importação de topo até `relatorios.views`. A referência de retorno permanece dentro de `_ler_cadastro` (`app/core/ia_catalogo.py:448-449`). Inicialização efetiva do Django [nao verificado].

**Conferência.** Sintaxe aprovada em memória nos três arquivos. A comparação por AST confirmou os doze imports removidos, os demais preservados e os corpos equivalentes após a qualificação dos nomes. Nenhuma asserção mudou.

**RED e mutante.** O RED existente consta no anexo x_1. Para cada sítio, o mutante consiste em restaurar individualmente o import tardio original e suas referências. O motivo esperado da reprovação é o símbolo ou módulo ausente no commit em produção (`bin/tests/test_import_tardio_contra_o_ar.sh:1-22`). Execução do mutante e suite [nao verificado].

LEI-AKITA: origem=app/core/ia_catalogo.py:15-32, testemunha=app/docs/LEIS.md:60, RED=bin/tests/test_import_tardio_contra_o_ar.sh:1-22, quem-mais-le=app/core/urls.py:15-16 e app/core/context_processors_ia.py:10, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:08 · sessao ff7521adfa0b · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir diff, RED, mutantes e suite | onde: app/chamados/tests/test_e4b_c6_memoria.py:159

- `test_RED_fio_entra_no_runtime_pela_acao_real` — dublê do universo do titular corrigido, asserções anteriores preservadas e envio único pelos dois canais exigido. `app/chamados/tests/test_e4b_c6_memoria.py:159-177`

Mutantes a conferir:

- Remover o dublê deve reproduzir o erro informado no anexo x_4.
- Suprimir qualquer um dos avisos deve reprovar a respectiva asserção. `app/chamados/tests/test_e4b_c6_memoria.py:176-177`

Somente o arquivo autorizado mudou. Sintaxe e `git diff --check` conferidos. Execução do teste, mutantes e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/tests/test_e4b_c6_memoria.py:165, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_e4b_c6_memoria.py:159, quem-mais-le=app/chamados/services/fio.py:1096, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:07 · sessao 8326653aef55 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/core/regua_cct.py:299

Construção do lote 1 concluída, com 26 novos testes escritos. Conferência estática dos 11 arquivos Python realizada por AST. Execução dos testes e certificação [nao verificado]. [nao verificado]

## Decisões e alterações em relação ao x_3

- Três vigências gerais semeadas reversivelmente, com 44h/1, 42h/2 e 40h/2. `app/core/migrations/0018_carga_semanal.py:13`
- Repousos obrigatórios na linha geral e nulos na particular, protegidos pela porta e pelo banco. `app/core/models.py:225`, `app/core/services/carga_semanal.py:78`
- Autoridade única de consulta singular e em lote, com minutos e fonte pelo posto e folgas pela vigência geral. `app/core/regua_cct.py:299`, `app/core/regua_cct.py:339`
- Posto resolvido pelo vínculo do dia solicitado. Lacunas devolvem valores vazios. `app/core/regua_cct.py:329`, `app/core/regua_cct.py:375`
- Porta do x_3 preservada, com autorização, serialização, idempotência e trilha estrita na mesma transação. `app/core/services/carga_semanal.py:24`, `app/core/services/carga_semanal.py:53`, `app/core/services/carga_semanal.py:64`
- Formulário condiciona o campo de folgas à regra geral. Lista e correção apresentam a carga em horas, com o aviso explícito sobre a folha. `app/templates/core/config/carga_semanal_form.html:46`, `app/templates/core/config/carga_semanal.html:25`, `app/core/configuracao_efeito.py:262`
- Rotas e acesso pelo hub reancorados sobre a configuração atual. `app/core/urls.py:73`, `app/templates/core/config/hub.html:46`
- Fábrica do motor preservada. A comparação estática com a base encontrou somente a inclusão de `incluir_carga=False` na chamada à régua. `app/core/regua_cct.py:510`

## Defeitos a plantar

Os números abaixo referenciam `app/core/tests/test_carga_semanal.py`. A morte dos mutantes permanece [nao verificado].

| Defeito a plantar | Teste que deve pegar | [nao verificado]
|---|---|
| Tornar o fim exclusivo | `test_fim_inclusivo_nas_duas_fases_fechadas`, linha 80 |
| Tornar o início exclusivo | `test_inicio_inclusivo_nas_duas_viradas`, linha 84 |
| Consultar a lotação atual | `test_posto_do_dia_vence_lotacao_atual_e_ausencia_de_vinculo`, linha 88 |
| Usar os repousos particulares | `test_posto_altera_so_minutos_e_fonte_em_todas_as_fases`, linha 97 |
| Usar a fonte geral quando o posto fornece os minutos | Mesmo teste, linha 97 | [nao verificado]
| Preencher a lacuna com carga padrão | `test_lacuna_explicita_e_posto_sem_geral`, linha 105 |
| Consultar individualmente cada par do lote | `test_lote_uma_consulta_e_mesma_resposta_singular_sem_cache`, linha 113 |
| Conservar resultado após gravação | Mesmo teste, linha 113 | [nao verificado]
| Acrescentar uma segunda consulta à régua | `test_regua_consulta_carga_uma_vez`, linha 132 |
| Omitir carga em algum regime | `test_geral_independe_do_regime_inclusive_cct_aplicada`, linha 143 |
| Alterar parâmetros convencionais | `test_controle_da_regua_anterior_e_da_impressao_do_motor`, linha 163 |
| Consultar ou injetar carga na fábrica | `test_parametros_do_motor_iguais_sem_cadastro_com_geral_e_com_posto`, linha 179 |
| Retirar a recusa de sobreposição da porta | `test_porta_recusa_sobreposicao_inclusive_no_fim_geral_e_posto`, linha 211 |
| Retirar cada restrição de sobreposição do banco | `test_postgres_recusa_sobreposicao_fora_da_porta`, linha 221 |
| Permitir repousos no posto ou omiti-los no geral, na porta ou no banco | `test_porta_e_banco_exigem_repousos_so_na_linha_geral`, linha 234 |
| Recusar períodos consecutivos | `test_aceita_periodos_em_dias_consecutivos`, linha 246 |
| Permitir período invertido na porta ou no banco | `test_recusa_periodo_invertido_na_porta_e_no_banco`, linha 251 |
| Dispensar motivo, fonte ou autor | `test_recusa_motivo_fonte_ou_usuario_ausentes`, linha 261 |
| Retirar a idempotência da criação | `test_repetir_criacao_grava_uma_linha_e_uma_trilha`, linha 277 |
| Estender vigência ou retirar a trilha do encerramento | `test_encerrar_preserva_historia_e_a_correcao_tem_antes_e_depois`, linha 288 |
| Omitir a trilha da desativação | `test_desativar_com_antes_depois_autor_motivo_e_reenvio`, linha 306 |
| Retirar `estrito=True` ou a transação | `test_falha_de_auditoria_desfaz_criacao_e_correcoes`, linha 318 |
| Dispensar `gerir_usuarios` na tela ou na porta | `test_supervisao_sem_permissao_nao_grava_pelo_post_nem_pela_porta`, linha 339 |
| Exigir folgas particulares ou omitir o aviso da folha | `test_dp_grava_posto_pela_tela_e_reexibe_recusas`, linha 354 |
| Impedir o cadastro geral pelo DP | `test_dp_pode_preencher_lacuna_geral_com_as_folgas_pela_tela`, linha 378 |
| Permitir alteração da carga pela tela de encerramento | `test_tela_de_correcao_so_altera_a_vigencia`, linha 387 |
| Retirar a idempotência ou a reversão da semente | `test_semente_reexecutavel_e_reversao_restrita_as_fases`, linha 397 |
| Omitir a semeadura na migration | `test_migration_de_esquema_vai_volta_e_vai_de_novo`, linha 416 |

## Consultas adicionais

Contagem estática pelo caminho do código.

| Caminho | Consultas adicionais |
|---|---:|
| `regua_para` com carga, `app/core/regua_cct.py:389` | +1 por chamada |
| `cargas_nas_datas`, `app/core/regua_cct.py:315` | 1 por lote não vazio |
| `get_motor_cct`, `app/core/regua_cct.py:510` | 0 |
| Fechamento, espelho, alimentação, esmeril e juízes pela fábrica | 0 |
| Leitor direto de `app/folha/export.py:380` | +1 por chamada |

Optei pelo seletor `incluir_carga=False` na fábrica para preservar o orçamento dos caminhos de apuração. Tetos efetivos de desempenho [nao verificado].

## Censo do contrato

Contagem por AST da declaração real: **39 → 45 CONSUMIDO; 64 → 72 declarações**.

- Consumidos: `inicio`, `fim`, `posto`, `minutos_semana`, `repousos_semana`, `ativo`.
- Cadastro: `fonte`, `motivo`.

`app/core/configuracao_efeito.py:238`, `app/core/tests/test_contract_configuracao_nao_mente.py:253`

## Testes anteriores alterados [nao verificado]

- `test_sem_sindicato_devolve_legal` — `app/core/tests/test_regua_para.py:32`
- `test_date_continua_passando` — `app/core/tests/test_regua_valida_tipo.py:63`
- `test_o_numero_do_E0_esta_de_pe` — `app/core/tests/test_contract_configuracao_nao_mente.py:230`

Os dois primeiros incorporam os três campos publicados pela régua. O terceiro incorpora o censo efetivo. [nao verificado]

**Pendente da sessão:** regeneração do MAPA, execução do RED, mutantes, migration, suíte, prova de sombra 12/01 e APROVA-DIFF. Resultados [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/services/carga_semanal.py:64, testemunha=app/core/regua_cct.py:299, RED=app/core/tests/test_carga_semanal.py:80, quem-mais-le=app/core/regua_cct.py:510 e app/folha/export.py:380, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:05 · sessao 1ac633a918af · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suite e opus final | onde: app/templates/core/_drawer_generico.html:12

### Quatro curas

- **(i) HE:** lote transporta `data:minutos`, confere a fotografia sob a trava e nomeia as recusas. `app/chamados/services/resolver_he.py:82,120`
- **(ii) Fim da página:** conta as linhas presentes, considera ambos os marcadores e recalcula após a atualização coletiva. `app/templates/chamados/partials/_js_resolver.html:170`
- **(iv) Resposta atrasada:** abertura aposentada descarta conteúdo, erro, callbacks, eventos e mantém a promessa pendente. `app/templates/core/_drawer_generico.html:12,88`
- **(v) Resposta perdida:** memória por chamado e ato, com confirmação de reenvio pelo `hxConfirm`. `app/templates/chamados/partials/_js_resolver.html:373,398`

### Defeitos a plantar

| Mutante | RED correspondente |
|---|---|
| Enviar somente datas no lote de HE | `app/core/tests/test_smoke_resolver_portas.py:195` |
| Suprimir a conferência dos minutos | `app/chamados/tests/test_resolver_atos.py:498,510` |
| Aceitar minutos ausentes ou ilegíveis | `app/chamados/tests/test_resolver_atos.py:522` |
| Ignorar linhas, marcadores ou retorno ao começo | `app/core/tests/test_smoke_resolver_portas.py:453` |
| Suprimir o recálculo após a folga coletiva | `app/core/tests/test_smoke_resolver_portas.py:500` |
| Suprimir a aposentadoria ao fechar ou trocar de gaveta | `app/core/tests/test_smoke_drawer_resposta_atrasada.py:145,156,163` |
| Entregar erro ou resolver a promessa aposentada | `app/core/tests/test_smoke_resolver_portas.py:812` |
| Suprimir memória, confirmação, cancelamento ou liberação após resposta verdadeira | `app/core/tests/test_smoke_resolver_portas.py:746,752,758` |
| Compartilhar a incerteza entre casos ou atos | `app/core/tests/test_smoke_resolver_portas.py:764` |

### Testes existentes ajustados [nao verificado]

- `app/chamados/tests/test_resolver_atos.py:436` — `test_lote_antigo_preserva_autorizacao_de_outro_admin`.
- `app/chamados/tests/test_resolver_atos.py:574` — `test_lote_nomeia_entrada_invalida_e_dia_fora_do_periodo`.
- `app/chamados/tests/test_resolver_decide.py:640` — `test_ciencia_nos_dias_mostrados_diz_qual_nao_entrou`.
- `app/chamados/tests/test_resolver_decide.py:1236` — `test_o_ato_diz_se_fica_no_mesmo_caso`.
- `app/core/tests/test_smoke_resolver.py:346,400,420` — expectativas do fim da página.

### Censo da gaveta

- Reaberturas intencionais pelo Raio-X, seleção de dia, casos da Resolver e avanço automático. `app/templates/chamados/partials/_raiox_lente.html:5`, `app/templates/core/partials/_painel_campo_dia.html:6`, `app/templates/chamados/partials/_resolver_pessoa.html:27`, `app/templates/chamados/partials/_js_resolver.html:118`.
- Central fecha a gaveta para abrir o painel do fio. `app/templates/chamados/painel_gestao.html:658,526`.
- `abrirPainelColab` consome a promessa para reabrir o calendário. `app/templates/core/_drawer_generico.html:129`.

Escritores externos ao componente, preservados:

- `app/templates/chamados/partials/_busca_arquivados.html:70`
- `app/templates/chamados/partials/_meus_arquivados.html:50`
- `app/static/js/geo-colab-map.js:38`
- `app/templates/chamados/fio_colaborador.html:318`
- `app/templates/chamados/painel_gestao.html:619`
- `app/templates/colaboradores/partials/_gaveta_posto_script.html:143,180,231`
- `app/templates/holerite/_lote_drawer.html:19`
- `app/templates/ponto/partials/_troca_de_plantao.html:46`

### Verificação pendente

AST dos oito arquivos Python editados conferido. Node indisponível no ambiente. Chromium, RED-CERTO, mutantes e suíte **[nao verificado]**. [nao verificado]

A Central e a lista de colaboradores declaram `base.html` literalmente. O teste troca exclusivamente o template-pai durante a prova da casca app. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:118`.

O registro posterior da trava de Cobrar permanece para a sessão, em `app/docs/BACKLOG.md:3050`, fora dos arquivos autorizados nesta volta.

LEI-AKITA: origem=app/templates/core/_drawer_generico.html:12 e app/chamados/services/resolver_he.py:82, testemunha=app/ponto/portas/he.py:254 e app/templates/chamados/resolver.html:37, RED=app/core/tests/test_smoke_drawer_resposta_atrasada.py:145 e app/core/tests/test_smoke_resolver_portas.py:195, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 26/12 18:53 · sessao b9a1a49c17df · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 10 | proximo: corrigir item (3); demais itens seguem | onde: app/core/tests/test_contract_direcao_a16.py:112
ITENS: 1 verde | 2 verde | 3 vermelho | 4 verde | 5 verde [nao verificado]

## DIVERGENCIA

**D1 — Item (3).** O aval manda subir o import ao topo e ressalva somente ciclo de import (`x_1_aval.txt:7`). O contrato HX-DIRECAO-A16 estabelece: `chamados -> ponto no TOPO: PROIBIDO` e `ponto -> chamados no TOPO: so de modulos da lista INERTE` (`app/core/tests/test_contract_direcao_a16.py:22-29,112-135`). A restrição vale mesmo sem ciclo.
Correção necessária: ressalvar também os contratos estruturais vigentes e encaminhar seu encaixe pela PARADA 5 (`.claude/skills/paradas-e-avais/SKILL.md:40-46`).

## OBSERVACAO

1. **Item (1) — Lancador.** A chamada reutiliza o checador existente, preservando a fonte única e a volta do meio. O precedente de alteração de lançadores em `logs/` como conduta consta em `app/docs/CORTES.md:1462`. Nenhuma proibição aplicável foi encontrada (`CLAUDE.md:29-30,150-154`).

2. **Item (1) — Contrato e VM.** A nova regra de pista deve ter o contrato de cinco linhas no RELATO antes da implantação (`.claude/skills/fila-e-dossie/SKILL.md:36`). Preservar a exclusividade da bateria e a coordenação existente em `x_4_conduta_da_vm_nos_lancadores.txt:24-43`.

3. **Item (2) — Retornos reais do checador:**
   - Commit inexistente ou cópia sem repositório Git: cada `git show` falha e retorna `None`. Saem `IMPORT_TARDIO no_ar=... acusados=N`, `IMPORT_TARDIO FALHOU -- 500 agendado...` e acusações `o MODULO ... nao existe no que esta no ar`. **rc 1**, potencialmente com muitos acusados (`bin/import_tardio_contra_o_ar.py:141-147,176-184,204-216`).
   - Executável `git` ausente: `FileNotFoundError` não tratado, traceback, rc 1 sem veredito (`bin/import_tardio_contra_o_ar.py:144,222`).
   - `COMMIT_NO_AR` ausente ou vazio: tenta o stamp. Sem ambos, imprime `IMPORT_TARDIO FALHOU: nao sei qual commit esta no ar ...` e retorna **rc 2** (`bin/import_tardio_contra_o_ar.py:45-55,150-156`).

4. **Item (2) — Distinção sem alterar o checador.** Validar previamente a existência de Git, a raiz da cópia com `git rev-parse --show-toplevel` e o commit com `git rev-parse --verify --end-of-options "$COMMIT_NO_AR^{commit}"`. Há precedente dessas validações em `bin/suite_impacto.py:188-204`. O rc isolado é insuficiente.

5. **Item (2) — Interseção.** Sim, perde antecipadamente o caso em que o ar atual contém X, a obra de baixo remove X e a empilhada ainda importa X tardiamente. Somente a segunda rodada acusa. A bateria após o pouso da primeira continua sendo o portão que captura esse caso (`bin/import_tardio_contra_o_ar.py:196-202`, `x_1_aval.txt:6`).

6. **Item (2) — Mudança do ar.** O checador fixa o commit no início. A prova pode envelhecer antes da bateria. Passar `COMMIT_NO_AR` somente à chamada individual, pois o selo posterior lê o stamp vivo montado na candidata e a jaula não elimina essa variável do ambiente (`bin/import_tardio_contra_o_ar.py:45-55,150`, `bin/suite_impacto_host.sh:235-237,358`).

7. **Item (3) — Teto.** O vermelho de construção anterior à primeira verificação pode ser corrigido fora da contagem de voltas (`CLAUDE.md:150-154,277-282`, `x_3_relato_de_26_12.txt:1`). Limites específicos de correções continuam exigíveis. Há exemplo de até duas correções em `app/docs/CORTES.md:2148` e de vermelho de regra da casa sem gastar volta em `app/docs/CORTES.md:2193`. A resposta de 25/12 confere com `app/docs/PROMPTS.md:4404`.

8. **Item (4).** Compatível com a conduta de medir pela ferramenta real e registrar a prova, sem interromper a bateria em curso (`CLAUDE.md:29-30`, `x_1_aval.txt:8,10`).

9. **Item (5) — Outra regra e selos.** A skill também fixa o conteúdo da volta (`.claude/skills/suite-e-pistas/SKILL.md:20-24`) e deve ser alinhada no futuro pouso, conforme `CLAUDE.md:363-366`. O escopo da bateria é cobrado por `bin/tests/test_suite_impacto.py:791-825,920-924`. O teste de selo avulso trata chamadas a `bin/tests/`, permitindo a distinção do Python direto (`bin/tests/test_suite_impacto.py:685-688`). Preservar também o contrato de rc (`bin/tests/test_volta_intermediaria_rc.sh:117-132,164-171`).

10. **Proibido e Pronto — Verdes.** Mantêm L-005, L-107, bateria integral e caso de origem (`app/docs/LEIS.md:63,135`, `bin/suite_impacto_host.sh:20-76`, `CLAUDE.md:46-49`). O futuro encaixe deve acompanhar pouso de instrumento, conforme L-105 (`app/docs/LEIS.md:133`).

## NAO VERIFICADO

- Execução efetiva nos commits 454c6073a e 40d837635, medição de um minuto e número atual de commits pendentes [nao verificado].
- Estado atual da VM, do deploy.stamp e dos lançadores externos além do anexo fornecido [nao verificado]. [nao verificado]
- Caminho exato do teste de férias entre os 12 acusados. O checador exclui diretórios `tests/`, mas pode alcançar testes fora deles (`bin/import_tardio_contra_o_ar.py:160-167`).
- Registro deste novo aval no CORTES, BACKLOG e RELATO [nao verificado].

## 26/12 18:53 · sessao 3f4de16f50fa · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code conferir o duble antigo e certificar RED, mutantes e suite | onde: app/chamados/tests/test_e4b_c6_memoria.py:159

**Cura entregue**

- Uma consulta a `chamados_do_colab` protege os dois canais. `app/chamados/services/fio.py:1096`
- Gravação, transição de status, título, corpo, URL, tratamento de exceção e retorno preservados. `app/chamados/services/fio.py:1085-1110`
- Teste pelo POST administrativo, cobrindo os seis módulos internos e os comuns antigo e arquivado, com e sem encerramento. `app/chamados/tests/test_chamado_interno_fatia2.py:328`
- Os dois envios da resposta rápida são os únicos que transportam diretamente o texto do chamado. O aviso delegado de regularização usa dados da disputa. `app/chamados/services/fio.py:1059,1098,1106` e `app/chamados/services/acoes_disputa.py:131-155`

**Contratos existentes**

- E4B-C12, sítio E08, exige a chamada exata a `transicionar_com_pauta`. Preservada. `app/chamados/tests/e4b_c12_sitios.json:436`
- **Bloqueio identificado:** o teste em memória do fechamento pelo fio usa um dublê sem suporte à consulta de visibilidade agora exigida. Execução [nao verificado]. O teste permanece intacto, conforme o brief. `app/chamados/tests/test_e4b_c6_memoria.py:159` e `app/chamados/tests/test_e4b_classe_e_memoria.py:167,301,351`

**Defeitos a plantar**

| Mutante | Asserção que deve pegar |
|---|---|
| Retirar a guarda dos dois canais ou somente do Web Push | `test_chamado_interno_fatia2.py:345` | [nao verificado]
| Retirar a guarda somente do FCM | `test_chamado_interno_fatia2.py:346` |
| Subordinar a gravação ou o status à visibilidade | `test_chamado_interno_fatia2.py:340-343` |
| Impedir o envio aos comuns antigos, arquivados ou encerrados | `test_chamado_interno_fatia2.py:348-351` |

Sintaxe e `git diff --check` conferidos nos dois arquivos. RED, mutantes, suite e caso de produção 4389 [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/fio.py:1096, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_chamado_interno_fatia2.py:328, quem-mais-le=app/chamados/views.py:765,1056 e app/chamados/services/acoes_chamado.py:311, juizes novos=0, padrao=Single Source of Truth.

## 26/12 18:05 · sessao 37698b08c96e · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 40d8376357048f091f49a96034ce730d0978d70b | proximo: repetir selo host, certificar recorte, defeitos plantados e suite inteira; leitura final opus | onde: app/chamados/views_arquivar.py:20

**1. Conserto de forma.** Confirmado. Os hashes dos dois arquivos coincidem com os do x_9. Invertendo exclusivamente o deslocamento dos imports, reproduzi os dois hashes anteriores declarados no anexo. Mesmos nomes, mesmas funções, nenhuma outra linha nesses arquivos. `app/chamados/views_arquivar.py:20,203-208`, `app/relatorios/views.py:17,1083-1099`

Nenhuma mudança no resultado das portas pela leitura estática. Execução nesta árvore [nao verificado].

**2. Ciclo.** O caminho de carregamento termina em `janela_colab.py`, cujo único import de topo é `django.utils.timezone`. As dependências de modelos, fio e ponto permanecem dentro das funções. Nenhum ciclo introduzido pelas duas novas arestas. `app/config/urls.py:28-30`, `app/chamados/urls.py:2-4`, `app/relatorios/urls.py:3`, `app/chamados/services/janela_colab.py:15,40-71`

**3. Import tardio.** O outro import acrescentado pela fatia, `_is_gestor`, aponta para função preexistente. O import de `ChamadoColaborador` aponta para modelo preexistente. O x_10 registra somente as duas ocorrências agora deslocadas. O checador examina imports dentro de funções. `app/relatorios/views.py:1084-1085`, `app/chamados/views.py:42`, `app/chamados/models.py:41`, `bin/import_tardio_contra_o_ar.py:64-81`

Nenhuma terceira ocorrência identificada. Conferência independente contra o commit no ar [nao verificado]. [nao verificado]

**4. Contratos da casa.** Nenhuma quebra identificada nos contratos examinados.

- A16 conserva as fronteiras entre ponto e chamados. `app/core/tests/test_contract_direcao_a16.py:112-136`
- Resolução dos imports examina tanto o topo quanto o interior das funções. `app/core/tests/test_contract_import_local_resolve.py:26-59`
- Censo de buscas conserva uma ocorrência na gaveta e quatro em relatórios. `app/core/tests/test_contract_busca.py:39-43`, `app/chamados/views_arquivar.py:184`, `app/relatorios/views.py:785,853,901,960`
- Censo de escrita do silêncio conserva o mesmo conjunto de operações. `app/chamados/tests/test_porta_arquivo_silencio.py:417-430`
- Diagrama identifica consumidores pelo símbolo importado ou utilizado. `app/core/management/commands/gerar_diagrama.py:63-103`

**5. Laudo x_8.** O julgamento permanece. O GET da mensagem conserva o redirecionamento inicial, o POST mantém a guarda e a gaveta e o anexo continuam usando o universo autorizado. `app/chamados/views.py:301-313`, `app/chamados/views_arquivar.py:207-219`, `app/relatorios/views.py:1093-1102`

**Fila mantida, quatro itens**

1. **Fatia 1:** comparação integral das respostas de interno e inexistente. `app/chamados/tests/test_chamado_interno_colab.py:139-168,229-265`
2. **Fatia 2:** resolver a divergência de `chamados_badge`. `app/chamados/services/pergunta_no_app.py:145-161`
3. **CHAMADOS-NAO-LIDO-FORA-DA-TELA:** destino da gaveta para comuns com ticket. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB:** investigar tickets compartilhados. `app/chamados/models.py:53,121`, `app/chamados/views.py:260-272`. Existência em produção [nao verificado].

Certificação dos três verdes e repetição do selo host [nao verificado].

## 26/12 18:03 · sessao e754f2f8ee51 · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: construir a ultima volta depois da fatia 2 do sigilo | onde: CLAUDE.md:214 [nao verificado]
ITENS: i verde | ii verde | iii verde | iv verde | v verde | vi verde | ORDEM verde [nao verificado]

## DIVERGENCIA

Nenhuma regra viva não dispensada foi contrariada pelo aval. CLAUDE.md:31,214.

## OBSERVACAO

**1. (i) HE.** `recusar_he_em_lote` aceita cada item como `colab:data:minutos` e repassa os três valores à porta. Entretanto, os botões coletivos atuais da Gestão de HE usam `todos_sem_decisao=1`, que relê o retrato no POST. A afirmação do aval é correta quanto ao contrato da porta. app/ponto/views.py:567,581,623; app/templates/ponto/gestao_he.html:78,146.
A cura cabe inteiramente na gaveta. Transportar os minutos apresentados por dia, conferir contra o retrato vigente e recusar individualmente as diferenças, preservando `recusar_em_lote` e seu escritor único. app/chamados/services/resolver_he.py:88,126 (x_6); app/ponto/portas/he.py:183,254,282.

**2. (ii) Paginação.** Sim. As linhas `data-pessoa` permitem contar as pessoas restantes e os links `data-anterior` e `data-proxima` informam as páginas vizinhas da fotografia apresentada. app/templates/chamados/resolver.html:47,63,65.
O item (9) conserva releitura individual, próximo caso, retirada da linha resolvida, pilulas pelo delta do servidor, próxima pessoa e oferta da página seguinte quando existir. Acrescentar a volta ao começo conforme a emenda. app/docs/CORTES.md:2049; x_1_aval.txt:6.
A contagem das pessoas desta página respeita a unidade anunciada pela tela. app/docs/LEIS-UI.md:12-14.

**3. (iii) Repetição.** A aceitação expressa da pessoa ainda com caso aberto resolve a exigência do B10. A pessoa efetivamente resolvida continua fora do universo vivo. x_1_aval.txt:7; app/chamados/services/resolver.py:37,55.

**4. (iv) Componente.** Ambas as cascas incluem `_drawer_generico.html`. A dispensa do smoke manual antes do pouso nomeia expressamente a L-072. Permanecem os testes de navegador nas duas cascas e o selo de front. app/templates/base.html:416; app/templates/base_app.html:154; app/docs/LEIS.md:101; .claude/skills/front-ui/SKILL.md:15-16; x_1_aval.txt:8.

**5. (iv) Censo dos chamadores produtivos na árvore disponível e nos anexos.**

- Lista e casos da Resolver, abertura simples: app/templates/chamados/resolver.html:48; app/templates/chamados/partials/_resolver_pessoa.html:7,23 (árvore disponível).
- Resolver da obra: `abrirPessoa` usa onload para atualizar lista, avisar e eventualmente abrir outra pessoa imediatamente. O clique do caso no espelho reabre diretamente. x_5_js_resolver_da_copia.html:117,133,436.
- Ficha: `abrirPainelColab` consome a promessa para abrir a aba Espelho no retorno ao calendário. app/templates/core/_drawer_generico.html:114-120.
- Raio-X da Central: ambos passam `__raiox_onload`, que instala cliques para fechar a gaveta e abrir o fio. app/templates/chamados/painel_gestao.html:654-667; app/templates/chamados/partials/_raiox_lente.html:5.
- Editor da Folha: onload executa o script do editor contido no HTML recebido. app/templates/folha/_retrato_o_que_fazer.html:79-85.
- Central e Arquivados, abertura simples: app/templates/chamados/painel_gestao.html:17,118,442; app/templates/chamados/meu_atendimento.html:45.
- Holerite, abertura simples: app/templates/holerite/historico_lotes.html:7; app/templates/holerite/lista_dp.html:12; app/templates/holerite/_quadrinho_celula.html:17.
- Supervisão, abertura e troca de dia sem callback: app/templates/core/partials/_supervisores_script.html:279; app/templates/core/partials/_painel_campo_abrir.html:1; app/templates/core/partials/_painel_campo_dia.html:6.
- Férias, ausências, benefícios e troca, abertura simples: app/templates/ferias/lista.html:81; app/templates/ponto/ausencias.html:235; app/templates/colaboradores/beneficios_lista.html:86; app/templates/ponto/partials/_troca_de_plantao_botao.html:3.
- Posto, abertura simples, inclusive troca direta para ficha da pessoa: app/templates/colaboradores/partials/_gaveta_posto_script.html:28; app/templates/colaboradores/partials/painel_posto.html:61.
- Diagnósticos, abertura simples: app/templates/colaboradores/partials/_ps_linha.html:4; app/templates/colaboradores/partials/pendencias_disputa.html:10.
- Folha, abertura simples: app/templates/folha/index.html:16,37; app/templates/folha/_retrato_barra.html:74; app/templates/folha/_retrato_lista.html:61; app/templates/folha/_retrato_raiox.html:70; app/templates/folha/_gestao_lista.html:10; app/folha/views_gestao.py:42.
- Fechamento produtivo: backdrop, X, Escape e Raio-X antes do fio. Preservar o evento `drawer:fechou`, consumido pelo posto e pelo popover. app/templates/core/_drawer_generico.html:3,7,78,86; app/templates/chamados/painel_gestao.html:658; app/templates/colaboradores/partials/_gaveta_posto_script.html:266; app/static/js/popover-acao.js:174.

Chamadores de teste: [nao verificado]
- Abertura com espera: app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:252; app/ponto/tests/test_o10d_troca_no_navegador.py:76; app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:359; app/colaboradores/tests/test_volta_calendario_drawer.py:60.
- Fechamentos e reaberturas: app/core/tests/test_smoke_supervisao_campo.py:156,172,295; app/core/tests/test_smoke_gaveta_do_posto.py:98,112,136,149,165,171; app/core/tests/test_smoke_resolver.py:58; app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:253,493; app/folha/tests/test_smoke_gestao_folha.py:82,85,110,114.

**6. (iv) Cuidado na cura.** Nenhum chamador produtivo identificado precisa que uma abertura invalidada termine. A Resolver, entretanto, escreve aviso no corpo global pelo `.then`; precisa distinguir descarte de falha real. x_5_js_resolver_da_copia.html:117-134.
Existem aberturas por fora do componente: os mapas escrevem título e corpo diretamente. A guarda deve reconhecer também a substituição do conteúdo de espera. app/static/js/geo-colab-map.js:35-42; app/templates/chamados/fio_colaborador.html:313-318; app/templates/chamados/painel_gestao.html:614-619.
Outras escritas externas são Arquivados, posto e swaps HTMX. app/templates/chamados/partials/_busca_arquivados.html:70; app/templates/chamados/partials/_meus_arquivados.html:50; app/templates/colaboradores/partials/_gaveta_posto_script.html:143,180,231; app/templates/holerite/_lote_drawer.html:19; app/templates/ponto/partials/_troca_de_plantao.html:46.
É necessário testar descarte tanto de sucesso quanto de erro atrasado e preservar o efeito do fechamento. app/templates/core/_drawer_generico.html:27-39,74-78.

**7. (v) Resposta perdida.** Responder e Responder e encerrar passam por `processar_post_fio`; Cobrar passa por `cobrar_chamado`. app/docs/CORTES.md:2045,2047; app/chamados/services/fio.py:1080-1106; app/chamados/views_cobrar.py:24-64.
Hoje timeout de 60 s, falha de conexão ou 5xx produzem resultado incerto; a releitura pode substituir o formulário por outro utilizável antes de o POST original terminar. x_5_js_resolver_da_copia.html:259,289,334.
Cabe guardar a incerteza no navegador por pessoa, caso e ato, inclusive nas reaberturas, exigindo confirmação pelo diálogo da casa. app/templates/core/_dialogo.html:172; app/docs/LEIS-UI.md:90-91.
A cobrança consulta a nota anterior, envia o push e depois grava a nota, sem trava que cubra o conjunto. O encaminhamento dessa porta para a obra posterior está expressamente autorizado. app/chamados/views_cobrar.py:43-64; x_1_aval.txt:9.

**8. (vi) Registro confirmado.** A obrigação da batida sem localização já consta na CENTRAL-DE-ACAO-DEPOIS. app/docs/BACKLOG.md:3051; app/docs/CORTES.md:2192.

**9. O QUE BLOQUEIA.** Compatível com os bloqueios de corrupção silenciosa, regressão, bug provado e entrega obrigatória. A dúvida material continua bloqueando. CLAUDE.md:166-175.

**10. QUEM E COMO.** Codex construtor e verificador, RED, mutantes, inteira, bateria e opus final são compatíveis com o rito. A volta intermediária continua exigível. CLAUDE.md:150-154,175-178; app/docs/CORTES.md:2063; .claude/skills/cura-e-selos/SKILL.md:50-54.

**11. ORDEM.** A regra permite juntar sequencialmente a gaveta sobre a main que recebeu o sigilo. Evitar construção simultânea no mesmo arquivo e certificar a árvore resultante. .claude/skills/raias-e-pouso/SKILL.md:34-45.
Registro e Haiku deixam de esperar a gaveta por corte literal. Respeitar a janela do registro, seus pousos próprios e a exclusividade da bateria. CLAUDE.md:212-215; app/docs/LEIS.md:133,135; app/docs/CORTES.md:1462,1469; x_1_aval.txt:13.

**12. Proibido e Pronto.** Compatíveis com origem, escritor único, escopo literal e preservação das permissões. Permanecem os casos de origem anteriores, os testes das portas e as recusas por permissão. CLAUDE.md:11-31,46-49; app/docs/CORTES.md:2054-2055.

## NAO VERIFICADO

- A árvore disponível contém a Resolver anterior. A identidade integral de f90b9637c, o censo de seus arquivos fora dos três anexos e o HTML exato da sua paginação anterior são [nao verificado].
- O registro local dos três avais da tarde de 26/12, além do conteúdo fornecido em x_2, é [nao verificado].
- Estado da fila, conclusão dos pousos precedentes, abertura da janela, conflitos efetivos da junção, execução dos testes e validação em produção são [nao verificado]. [nao verificado]

## 26/12 18:02 · sessao 27bb8dc05daf · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir diff e repetir selo | onde: app/chamados/views_arquivar.py:20

- Import de `meus_arquivados` movido para o topo. app/chamados/views_arquivar.py:20.
- Import de `baixar_espelho_followup` movido para o topo. app/relatorios/views.py:17.
- Ciclo de import descartado por leitura estática. Os carregadores estão em app/chamados/urls.py:4 e app/relatorios/urls.py:3. A dependência importa somente `django.utils.timezone` no topo, em app/chamados/services/janela_colab.py:15.
- Diff conferido byte a byte, exclusivamente duas linhas removidas e duas inseridas. Sintaxe válida nos dois arquivos. app/chamados/views_arquivar.py:20, app/relatorios/views.py:17.
- RED fornecido em x_2. Mutantes: devolver cada import à respectiva função. Selo e suíte aguardam certificação pelo Code [nao verificado]. bin/tests/test_import_tardio_contra_o_ar.sh:2.

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=app/docs/LEIS.md:60, RED=bin/tests/test_import_tardio_contra_o_ar.sh, quem-mais-le=app/chamados/views.py:26, juizes novos=0, padrao=Single Source of Truth

## 26/12 17:35 · sessao 82109cbab222 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e volta intermediaria | onde: app/colaboradores/services/estrutura.py:188

## Lote 1 de 5 — A porta

- Atribuição e Desfazer conferem a conta dos destinatários dentro da transação, sob trava. `app/colaboradores/services/estrutura.py:188`
- Uma função fornece os cinco motivos de inelegibilidade, reutilizando `contas_de_gestao`. `app/colaboradores/services/estrutura.py:340`
- O proprietário legado conserva seu posto e pode receber novos postos depois de ligar uma conta válida. `app/colaboradores/tests/test_porta_posto_supervisor.py:80`
- Tirar posto continua permitido sem conta. Desfazer conserva a regra anterior de restauração do afastado que permanece na empresa, exigindo conta válida. `app/colaboradores/services/estrutura.py:248`
- Desligamento com postos recusa e orienta a trocar a conta ou Excluir. A substituição ocorre atomicamente pela própria porta. `app/colaboradores/services/estrutura.py:431`
- Postos e ligações são travados em ordem crescente de PK. Uma ligação substituída durante a espera é relida e protegida antes da atribuição. `app/colaboradores/services/estrutura.py:207`, `:369`
- Excluir protege as ligações do excluído e do destinatário antes da movimentação. `app/core/views_supervisao_campo.py:181`
- A leitura dos supervisores fornece `motivo` em lote. A lista da gaveta fornece os destinos elegíveis e os motivos dos indisponíveis. `app/core/views_supervisao_campo.py:38`, `:93`

## RED-CERTO — defeitos a plantar

Resultados esperados dos testes abaixo. Execução do RED, dos mutantes e da suíte **[nao verificado]**. [nao verificado]

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| Permitir nova atribuição sem conta | `app/colaboradores/tests/test_porta_posto_supervisor.py:80` |
| Permitir conta desativada | `app/colaboradores/tests/test_porta_posto_supervisor.py:94` |
| Permitir conta sem perfil de gestão | `app/colaboradores/tests/test_porta_posto_supervisor.py:94` |
| Permitir conta usada como login de colaborador | `app/colaboradores/tests/test_porta_posto_supervisor.py:94` |
| Ignorar a situação do colaborador na atribuição | `app/core/tests/test_supervisao_campo.py:169` |
| Excluir o dono legado da leitura de postos | `app/colaboradores/tests/test_porta_posto_supervisor.py:80` |
| Exigir conta para retirar posto | `app/colaboradores/tests/test_porta_posto_supervisor.py:120` |
| Dispensar a elegibilidade no Desfazer | `app/colaboradores/tests/test_porta_posto_supervisor.py:94`, `:120` |
| Permitir desligamento definitivo com posto | `app/colaboradores/tests/test_ligacao_conta.py:115` |
| Dispensar a ligação da substituta ou retirar a atomicidade da troca | `app/colaboradores/tests/test_ligacao_conta.py:115`, `:614` |
| Retirar `no_key` ou inverter a ordem das travas | `app/colaboradores/tests/test_porta_posto_supervisor.py:150` |
| Retirar a trava compartilhada na atribuição ou no desligamento | `app/colaboradores/tests/test_ligacao_conta.py:335`, `:343` |
| Consultar os postos remanescentes antes de travar a ligação | `app/colaboradores/tests/test_ligacao_conta.py:115` |
| Aceitar ligação encerrada durante a espera | `app/colaboradores/tests/test_ligacao_conta.py:343` |
| Dispensar a trava da nova ligação após uma troca | `app/colaboradores/tests/test_ligacao_conta.py:351` |
| Retirar a proteção contra aquisição fora da ordem de PK | `app/colaboradores/tests/test_ligacao_conta.py:470` |
| Impedir troca válida de quem recebeu posto | `app/colaboradores/tests/test_ligacao_conta.py:369` |
| Perder a conta antiga quando a troca falha | `app/colaboradores/tests/test_ligacao_conta.py:376`, `:384` |
| Dispensar a elegibilidade do destino de Excluir | `app/core/tests/test_supervisao_campo.py:357` |
| Retirar a trava do excluído antes de transferir | `app/colaboradores/tests/test_ligacao_conta.py:444`, `:457` |
| Retirar a trava no Excluir sem postos apresentados | `app/colaboradores/tests/test_ligacao_conta.py:394` |
| Dispensar a conferência de postos remanescentes | `app/colaboradores/tests/test_ligacao_conta.py:402` |
| Aceitar a conta anterior depois de uma troca ou exclusão concorrente | `app/colaboradores/tests/test_ligacao_conta.py:487`, `:506` |
| Dispensar a trava da ligação no Desfazer | `app/colaboradores/tests/test_ligacao_conta.py:522`, `:529` |
| Divergir o motivo da lista, da linha e do escritor | `app/core/tests/test_supervisao_campo.py:169` |

A sincronização dos testes concorrentes usa duas conexões, eventos e `pg_blocking_pids`. As verificações incluem donos, ligações vivas, quantidade de registros históricos e trilha. `app/colaboradores/tests/test_ligacao_conta.py:237`, `:328`

## Testes existentes adaptados [nao verificado]

**`app/colaboradores/tests/test_porta_posto_supervisor.py`**

Preparo compartilhado com contas válidas nas linhas 28 e 43.

- 129 — `test_por_devolve_ato_e_repetir_nao_grava_nem_audita`
- 141 — `test_varios_postos_num_ato_so_com_id_comum`
- 150 — `test_atribuir_trava_postos_antes_das_ligacoes_em_ordem_e_entao_le_situacao`
- 178 — `test_um_posto_que_mudou_de_dono_recusa_todos`
- 193 — `test_num_ato_so_os_postos_vem_de_varios_donos_e_pracas_e_cada_um_volta_ao_seu`
- 212 — `test_lote_com_posto_inexistente_recusa_todos`
- 219 — `test_posto_e_colaborador_inativos_recusam_sem_gravar`
- 230 — `test_tirar_desativa_a_mesma_linha_e_repetir_recusa_sem_gravar`
- 242 — `test_transferir_expulsa_o_dono_anterior_e_reativa_a_linha_na_volta`
- 252 — `test_desfazer_por_restaura_posto_solto`
- 260 — `test_desfazer_lote_restaura_todos`
- 267 — `test_desfazer_tirar_reativa_a_linha`
- 274 — `test_desfazer_transferencia_restaura_supervisor_anterior`
- 280 — `test_desfazer_restaura_o_dono_que_a_tela_mostrava_se_ainda_na_empresa`
- 305 — `test_desfazer_recusa_lote_inteiro_ate_se_dono_voltou`
- 315 — `test_falha_na_segunda_linha_da_trilha_desfaz_escritas_e_primeira_linha`
- 330 — `test_perfis_grupos_e_permissoes_sao_os_mesmos_apos_cada_gesto`
- 361 — `test_consultas_do_ato_independem_do_numero_de_postos_fora_a_trilha`
- 387 — `test_ranking_supervisor_agrega_os_furos_apenas_para_o_dono_visivel`
- 399 — `test_ranking_poe_posto_inativo_em_sem_supervisor`
- 422 — `test_atribuicao_espera_posto_sem_travar_colaborador_do_feriado`
- 461 — `test_dois_toques_esperam_o_posto_e_o_segundo_recusa_porque_a_tela_dele_venceu`
- 575 — `test_por_volta_inteiro`
- 579 — `test_lote_volta_inteiro_mesmo_com_os_vinculos_ja_gravados`
- 583 — `test_transferir_deixa_o_posto_com_quem_estava`
- 588 — `test_posto_que_o_ato_nao_muda_tambem_e_relido`
- 592 — `test_desfazer_transferencia_volta_inteiro`
- 599 — `test_desfazer_retirada_volta_inteiro`
- 606 — `test_desfazer_para_posto_sem_supervisor_vale`
- 613 — `test_tirar_e_perder_o_posto_valem`
- 624 — `test_desligamento_depois_da_releitura_e_posterior_ao_ato`
- 631 — `test_tela_avisa_e_o_quadro_fica_como_antes`

**`app/core/tests/test_supervisao_campo.py`**

Preparo compartilhado nas linhas 64–77.

- 111 — `test_todo_posto_ativo_esta_num_dos_tres_lados_tambem_o_vazio`
- 130 — `test_quem_foi_desligado_solta_o_posto_e_quem_se_afastou_fica_com_o_aviso`
- 144 — `test_colaboradores_so_ativo_que_nao_e_supervisor_trinta_por_vez`
- 159 — `test_a_busca_acha_sem_acento_fora_de_ordem_e_por_cpf_e_nunca_um_supervisor`
- 214 — `test_o_posto_do_link_enche_a_busca_sem_filtrar_nada`
- 249 — `test_as_consultas_da_tela_nao_crescem_por_posto_nem_por_supervisor`
- 269 — `test_por_tirar_e_desfazer_de_varias_pracas_e_donos_num_ato`
- 285 — `test_o_aviso_conta_so_o_posto_que_mudou_de_mao`
- 292 — `test_um_posto_que_mudou_de_dono_com_a_tela_aberta_recusa_tudo`
- 301 — `test_pedido_ausente_ou_torto_recusa_sem_gravar`
- 329 — `test_quem_nao_esta_ativo_nao_recebe_mas_perde_e_se_exclui`
- 340 — `test_excluir_passa_os_postos_a_outro_e_o_desfazer_recusa_sem_conta`
- 369 — `test_excluir_quem_so_tem_posto_ou_so_tem_conta`
- 379 — `test_excluir_com_a_tela_vencida_nao_muda_posto_nem_conta`
- 395 — `test_erro_no_meio_do_excluir_nao_muda_posto_nem_conta`
- 404 — `test_ao_gravar_so_a_trilha_cresce_uma_linha_por_posto`
- 417 — `test_sem_gerir_usuarios_nem_a_tela_nem_a_gravacao`
- 434 — `test_so_post_com_csrf`

**`app/core/tests/test_smoke_supervisao_campo.py`**

- 386 — `test_o_caso_de_origem_arrastando`
- 397 — `test_o_mesmo_caminho_so_com_os_botoes`
- 404 — `test_passar_tirar_trocar_a_conta_e_excluir`
- 424 — `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`
- 450 — `test_o_botao_e_a_praca_so_alcancam_o_que_a_busca_mostra`
- 464 — `test_quando_a_releitura_ou_a_gravacao_falha_a_tela_diz_qual`
- 488 — `test_quem_nao_esta_ativo_fica_com_o_aviso_e_nao_recebe`
- 510 — `test_buscar_pessoa_devolver_e_abrir_o_dia_a_dia`
- 520 — `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo`

**Demais adaptações**

- `app/core/tests/test_painel_campo.py:330` — `test_a_ultima_atividade_so_conta_o_periodo_ligado`, preparo como posto legado.
- `app/colaboradores/tests/test_gaveta_do_posto.py:112` — `test_a_lista_de_supervisores_so_vem_no_clique_e_so_com_quem_esta_ativo`, conta válida e contrato da resposta.
- `app/colaboradores/tests/test_ligacao_conta.py:290` — `test_dois_cliques_na_mesma_conta`, `test_dois_cliques_na_mesma_pessoa`, `test_o_mesmo_clique_duas_vezes` e `test_dois_cliques_em_desligar_guardam_o_primeiro_fim`, pelo auxiliar concorrente compartilhado.

## Entrega ao Code

Análise sintática por AST concluída nos oito arquivos Python editados. RED, mutantes, ausência de impasse em execução, suíte e quantidade atual de contas livres por perfil **[nao verificado]**. [nao verificado]

O verde deste resumo indica a conclusão da construção. A certificação fica com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:188, testemunha=app/colaboradores/services/estrutura.py:325, RED=app/colaboradores/tests/test_porta_posto_supervisor.py:80 e app/colaboradores/tests/test_ligacao_conta.py:335, quem-mais-le=app/core/views_supervisao_campo.py:38 e :93, juizes novos=0, padrao=Single Source of Truth.

## 26/12 17:25 · sessao d7fca67e62f5 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: medida do item (5) e abertura do lote 1 na vez do aval | onde: app/docs/CORTES.md:1032

# DOSSIE — EC141-JORNADA-42H-1012-1110

## 1. Mapa do cadastro de 17/12

O aval autoriza a obra pelo cadastro, com validação na origem e aviso simples. Está de acordo com a MENOS-E-MAIS e com a LEI-AKITA. Os casos de cálculo ficam destinados à bateria da v3. `x_1_aval.txt:1-3` · `CLAUDE.md:11-20,179-183`

| Sítio | Decisão para a main de hoje |
|---|---|
| `app/core/models.py:187` | Incorporar `CargaSemanal` do x_3, com vigências inclusivas e restrições de sobreposição. |
| `app/core/migrations/0017_aplicacaoconvencao.py:10` | A numeração 0018 continua disponível. |
| `app/colaboradores/migrations/0059_ligacao_conta.py:8` | Colaboradores avançou até 0059. A dependência 0057 usada pelo patch continua existente. |
| `app/core/regua_cct.py:321-380` | Incorporar os três campos publicados pela régua em todos os seus retornos. Corrigir a resolução dos repousos. |
| `app/core/services/carga_semanal.py:1` (proposto no x_3) | Reaproveitar a porta de cadastro, encerramento, desativação, autoria, trilha estrita e exclusão de sobreposição. |
| `app/core/configuracao_efeito.py:234-251` | Incorporar as oito declarações do x_3 e a tela de cadastro. |
| `app/core/urls.py:44-73` | Acrescentar as quatro URLs junto das aplicações de convenção, preservando as rotas da Gestão de Campo. |
| `app/core/views_config.py:373-437` | Reancorar os formulários e views do x_3 após `form_aplicacao`. |
| `app/templates/core/config/hub.html:15,45` | Incorporar o link Carga semanal junto das convenções e preservar o acesso à Gestão de Campo. |
| `app/docs/MAPA.md:237-240` | O censo atual tem 206 portas e 181 sem trilha identificada estaticamente. O carimbo antigo do x_3 perdeu validade. |
| `app/core/tests/test_selo_diagrama_do_codigo.py:43-60` | Regenerar o MAPA pelo gerador existente. A expectativa é 209/184, sujeita à medição. [nao verificado] |

Os dois templates novos do x_3 podem conservar a estrutura, com adaptação do formulário de repousos e da apresentação de linhas particulares. `app/templates/core/config/carga_semanal.html:1` · `app/templates/core/config/carga_semanal_form.html:1` (propostos no x_3).

### O que falta no x_3

A consulta proposta seleciona uma linha inteira, preferindo o posto ao geral. Isso permite que o repouso particular substitua o repouso geral, contrariando a PA2. `app/core/regua_cct.py:296` (proposta x_3) · `x_4_dossie_v3.md:19-25` · `x_1_aval.txt:5`

**Decisão técnica proposta:** resolver separadamente a carga aplicável e os repousos gerais dentro da mesma autoridade de consulta. A linha particular fornece minutos e fonte documental. A linha geral fornece os repousos. Na modelagem nova, permitir `repousos_semana` nulo exclusivamente nas linhas particulares, com validação correspondente na porta e no formulário. `x_1_aval.txt:5` · `CLAUDE.md:14-15,24-25`

As três vigências nascem pela migration de dados, com os valores do x_3.

| Início | Fim inclusivo | Minutos/semana | Repousos |
|---|---|---:|---:|
| `date.min` | 15/12/2026 | 2640 | 1 |
| 16/12/2026 | 15/12/2027 | 2520 | 2 |
| 16/12/2027 | Sem fim | 2400 | 2 |

Fonte da tabela: `app/core/migrations/0018_carga_semanal.py:14-18` (proposta x_3) · `x_1_aval.txt:5`.

A resolução deve respeitar a data solicitada, o posto do vínculo daquele dia e a ausência explícita de cadastro. A mesma consulta deve servir à futura verificação por posto e data, singular ou em lote. `app/core/regua_cct.py:321-339` · `app/escala/alimentacao.py:240-298`

## 2. Censo de leitores e escritores

### Régua — leitores diretos atuais de produção

| Leitor | Consumo |
|---|---|
| `app/core/regua_cct.py:458-490` — `get_motor_cct` | Injeta parâmetros convencionais específicos e conserva a fonte convencional. |
| `app/folha/export.py:363-380` — `feriado_12x36_em_dobra` | Consulta exclusivamente a condição de dobra convencional. |

### Leitores indiretos pela fábrica do motor

- `app/ponto/services/fechamento.py:988-1006` — motor por fatia de vínculo.
- `app/ponto/services/fechamento.py:1072-1081` — motor para batidas órfãs.
- `app/ponto/services/espelho.py:1172-1176` — autoridade de apuração do período.
- `app/ponto/calculador/alimentacao.py:479-497` — família do motor e parâmetros convencionais para rubricas.
- `app/ponto/services/esmeril_espelho.py:193-220` — assinaturas e diagnóstico.
- `app/chamados/juizes.py:2233-2239` — julgamento da pontualidade para apresentação.

Outros consumidores de dinheiro e suas fronteiras:

- `app/ponto/calculador/nucleo.py:303-334` — interpretação das flags convencionais existentes.
- `app/folha/export.py:388-397,845,1174,1192-1197` — classificação mensal, eventos e montagem do TXT.
- `app/relatorios/cartao_pela_celula.py:84` — leitura dos eventos do fechamento.
- `app/folha/porta_export.py:77` — autoridade do período para a porta de exportação.
- `app/ponto/services/autorizacao_he_periodo.py:96` — leitura da apuração na autorização de HE.

Leitores adicionais em comandos de diagnóstico:

- `app/ponto/management/commands/aplicar_09_corte_b.py:135`
- `app/ponto/management/commands/diff_calculador.py:382`
- `app/ponto/management/commands/diff_espelho_alimentacao.py:49`
- `app/ponto/management/commands/plano_b_no_dinheiro.py:75,106,116`
- `app/ponto/management/commands/folga_que_sumiu.py:53,66,75`
- `app/ponto/management/commands/desvio_o68b.py:76,90,101`
- `app/ponto/management/commands/diff_reclassificar_partido.py:137,157,217,229,314`
- `app/relatorios/management/commands/diff_extrato_parcial.py:61`

**Conclusão estática para 12 e 01:** os novos campos `carga_semanal_min`, `repousos_semana` e `carga_fonte` ficam fora dos parâmetros injetados no motor. A classificação das rubricas continua usando os parâmetros convencionais existentes. O banco de horas conserva 2640 minutos de referência. `app/core/regua_cct.py:458-490` · `app/ponto/motor_calculo_v2.py:3631,3895` · `app/ponto/calculador/nucleo.py:303-334`

A neutralidade financeira efetiva na frota continua [nao verificado].

### TipoEscala — escritores

| Origem | Porta atual |
|---|---|
| Wizard de criação e edição | `app/escala/views_wizard.py:98-111` → `app/escala/services/cadastro_tipo.py:143` |
| Aceite de folga pelo chamado | `app/chamados/services/limbo_folgas.py:67-91` → `salvar_tipo` |
| Copiar escala | `app/escala/views.py:382-383` → `app/escala/services/cadastro_tipo.py:391` |
| Django admin | `app/escala/admin.py:25-28` → `app/escala/services/cadastro_tipo.py:376` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:63-84` → `app/escala/services/cadastro_tipo.py:425` |

Os dois chamadores produtivos diretos de `salvar_tipo` são o wizard e `limbo_folgas`. As demais operações têm portas próprias. Existe ainda a reclassificação da base e a exclusão, em `app/escala/services/cadastro_tipo.py:116-139,414`.

### Vínculo pessoa–tipo

A porta é `julgar_vinculo` seguida de `executar` em `app/colaboradores/services/vinculo.py:90-179,199-205,288-331`.

Chamadores:

- `app/colaboradores/views.py:485-565` — tela Vincular escala.
- `app/escala/regua_defesa.py:283-324` — realocação.
- `app/escala/views.py:706,737` — operações de escala.
- `app/chamados/views.py:469-492` — aceite e realocação pelo chamado.
- `app/colaboradores/services/troca_pelo_chat.py:49-75` — preview e confirmação.
- `app/core/views_ia.py:972-994,1033-1051` — Haiku.
- `app/ponto/management/commands/censo_fase_12x36.py:427-428` — comando de diagnóstico.

## 3. A soma no TipoEscala

A soma responde pela carga **nominal do cadastro**, em minutos de relógio e quantidade de repousos. `x_1_aval.txt:6` · `app/docs/LEIS.md:75,82,126`

Reutilizar quatro autoridades existentes:

- `app/escala/models.py:952-1004` — `eh_dia_trabalho`, para os dias da grade semanal.
- `app/escala/models.py:335-356` — `marcos_do_dia`, incluindo horário próprio por dia da semana.
- `app/escala/models.py:290-319` — `pausas_do_dia`, incluindo segunda pausa e prevalência do horário próprio.
- `app/ponto/juiz_batida.py:136-163` — `intervalo_cadastrado(cadastro=True, pausas=...)`. O argumento `None` seleciona duração declarada e `()` representa ausência de pausa fixa.

A jornada bruta utiliza `_jornada_bruta_cadastro`, que já resolve a geometria de meia-noite e as 24 horas quando aplicáveis. `app/escala/models.py:713-720` · `app/escala/servico_jornada.py:104`

**Tratamento por ciclo**

- **5x2, semanal e personalizado com semana determinável:** somar os dias trabalhados, descontar a pausa cadastrada e contar os demais dias como folga. `app/escala/models.py:966-1004`
- **6x1 com dia marcado:** contar os dias de folga distintos efetivamente declarados. `app/escala/models.py:971-987`
- **6x1 sem dia marcado:** contar uma folga nominal. Com jornada uniforme, somar seis jornadas. Com horários desiguais, apresentar a faixa possível ou minutos indeterminados quando faltar a definição do dia. Conservar a exigência existente de calendário ou folga. `x_1_aval.txt:6` · `app/escala/services/cadastro_tipo.py:161-166`
- **12x36 e 24x48:** projetar as fases possíveis do ciclo em mês de 31 dias, respectivamente até 16 e 11 plantões, comparando com `31 × carga_semanal / 7`. Horários próprios participam dessa projeção. `app/escala/models.py:960-965` · `x_1_aval.txt:7`
- **Intermitente ou cadastro sem horários suficientes:** mostrar “não dá para medir”. `app/escala/models.py:956-959,998-1004` · `x_1_aval.txt:7`

O previsto efetivo por pessoa e dia continua na autoridade existente de `minutos_previstos_do_dia`, com vínculo, célula e sua geometria. A soma nominal atende somente cadastro, filtro e aviso. `app/escala/utils.py:2427` · `CLAUDE.md:14-15`

## 4. Trava na origem

- Acrescentar argumento explícito de origem a `salvar_tipo`. `wizard_salvar` fornece origem do cadastro de tipo, usuário autenticado e data da operação. O serviço recebe essa origem por argumento Python controlado pela view. `app/escala/views_wizard.py:98-111` · `app/escala/services/cadastro_tipo.py:143`
- Comparar os valores efetivamente normalizados de entrada, saída, duas pausas, duração, modo de intervalo, horários por dia, dias trabalhados, folgas, calendário e ciclo. Uma troca de horário com a mesma soma semanal também constitui mudança. `app/escala/services/cadastro_tipo.py:182-302` · `app/escala/models.py:899-935`
- Alterações exclusivamente de nome, descrição ou atributos alheios à grade nominal passam pelo cadastro antigo. `x_1_aval.txt:6`
- O ciclo continua imutável na edição do wizard. `app/escala/views_wizard.py:49` · `app/templates/escala/wizard_tipo_escala.html:62`
- Fora do teto **ou** abaixo do número de repousos, exigir motivo escrito, removendo espaços antes de validar. Para ciclos especiais, apresentar o aviso mensal. `x_1_aval.txt:6-7`
- Aproveitar a transação existente de `salvar_tipo`. Após normalização e antes da propagação aos vínculos, gravar `evento(..., estrito=True)` com ator, instante, tipo, antes, depois, métricas e motivo. Qualquer falha na trilha desfaz a operação. `app/escala/services/cadastro_tipo.py:142,309-331` · `app/core/observ.py:94-153`
- A tela deve conservar os campos preenchidos ao recusar e mostrar os números aplicáveis. O preview atual precisa receber todos os dados relevantes para usar a mesma soma do salvamento. `app/escala/views_wizard.py:110-112,226-266` · `app/core/respostas.py:169-179`

## 5. Filtro e aviso ao vincular

**Universo:** tipos do catálogo, inclusive sem pessoas vinculadas, com contagem deduplicada de colaboradores em situação `ativo` e vínculo efetivo na data da consulta. O carregador atual de pessoas por tipo precisa receber esse recorte explícito. `app/escala/views.py:126,166-245` · `app/colaboradores/models.py:295-323`

- Resolver vínculos em lote, incluindo a geradora da célula quando aplicável. `app/escala/alimentacao.py:240-298,332-369`
- Carregar as vigências gerais e particulares por data e posto em lote. Aplicar a mesma soma nominal a cada contexto de uso do tipo. `app/core/regua_cct.py:321-339` · `x_1_aval.txt:8`
- Exibir total de ativos por tipo, indicação geral e quantidade afetada considerando os postos efetivos. Uma exceção contratual pode permitir a carga daquele posto, preservando os repousos gerais. `x_1_aval.txt:5,8` · `x_4_dossie_v3.md:19-25`
- Aplicar o filtro à árvore, preservando as raízes necessárias para apresentar os filhos encontrados e os recortes HTMX/JSON. `app/escala/views.py:246-358` · `app/templates/escala/_tipos_resultado.html:19-81`
- Indeterminado recebe indicação explícita. O contador do filtro e a sonda do DP devem ler a mesma autoridade. `CLAUDE.md:14-15,26-27`

**Aviso ao vincular:** avaliar o tipo candidato pelo posto de destino e pela data efetiva de início, pois o vínculo ainda pode estar por nascer. Apresentar o aviso no preview existente e novamente no retorno da porta, deixando prosseguir. `app/colaboradores/views_fase.py:36-54,95-130` · `app/colaboradores/services/vinculo.py:90-179,305-331`

A confirmação por chat recebe o texto retornado do executor. O preview precisa receber explicitamente o mesmo aviso. `app/colaboradores/services/troca_pelo_chat.py:49-75` · `app/core/views_ia.py:987-994,1042-1051`

## 6. Arquivos por lote e cruzamentos

**Dois lotes**, por dependência técnica entre o cadastro da régua e seus novos consumidores. Uma passada de construção por lote. O rito permanece mão única pela migration. `CLAUDE.md:161-178`

### Lote 1 — cadastro e vigências

1. `app/core/models.py`
2. `app/core/migrations/0018_carga_semanal.py`
3. `app/core/services/carga_semanal.py`
4. `app/core/regua_cct.py`
5. `app/core/configuracao_efeito.py`
6. `app/core/urls.py`
7. `app/core/views_config.py`
8. `app/templates/core/config/carga_semanal.html`
9. `app/templates/core/config/carga_semanal_form.html`
10. `app/templates/core/config/hub.html`
11. `app/core/tests/test_carga_semanal.py`
12. `app/core/tests/test_contract_configuracao_nao_mente.py`
13. `app/core/tests/test_regua_para.py`
14. `app/core/tests/test_regua_valida_tipo.py`
15. `app/docs/MAPA.md`

Escopo sustentado pelo x_3 e pelas âncoras atuais do item 1 deste dossiê.

### Lote 2 — soma, trava, filtro e vínculo

- `app/escala/models.py:290,335,713,952`
- `app/escala/services/cadastro_tipo.py:143`
- `app/escala/views_wizard.py:98,226`
- `app/templates/escala/wizard_tipo_escala.html:62,199`
- `app/escala/views.py:166,269`
- `app/templates/escala/tipos_lista.html:64`
- `app/templates/escala/_tipos_resultado.html:19,51`
- `app/colaboradores/services/vinculo.py:90,199`
- `app/colaboradores/views.py:485`
- `app/colaboradores/views_fase.py:36,95`
- `app/templates/colaboradores/partials/_fase_12x36.html:3,54`
- `app/templates/colaboradores/partials/painel_vinculo.html:151,172`
- `app/colaboradores/services/troca_pelo_chat.py:49`
- `app/core/views_ia.py:972,1033`
- Acrescentar testes do cadastro e do aviso, aproveitando `app/escala/tests/test_wizard_views.py:29`, `app/escala/tests/test_cadastro_tipo_service.py:13`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:783` e `app/core/tests/test_haiku_cirurgico.py:203`.

### Cruzamentos com obras em andamento

| Obra | Cruzamento |
|---|---|
| GESTAO-DE-CAMPO-PAGINA-UNICA | Reancoragem em URLs, hub e MAPA. `app/colaboradores/services/estrutura.py:45-93` e `app/core/views_supervisao_campo.py:140-208` possuem suas próprias escritas de estrutura e supervisão. |
| CENTRAL-DE-ACAO-GAVETA / CHAMADO-INTERNO | Cruzamento funcional pelo aceite de folga e realocação. Preservar os chamadores de `salvar_tipo` e `executar`. `app/chamados/services/limbo_folgas.py:84` · `app/chamados/views.py:469-492`. |
| HAIKU | Cruzamento concreto em `app/core/views_ia.py:972-1051`. Coordenar a cópia com a obra em andamento. As cascas de mensageria já encaminham a operação, conforme `mensageria/nucleo/ferramentas.py:830-849` e `mensageria/nucleo/core_client.py:368-371,414-416`. |

Os diffs ainda em construção e a posição efetiva de cada obra na fila estão [nao verificado]. A ordem aplicável é a do novo corte Ronald. `x_1_aval.txt:12`

## 7. RED pela regra — resposta antes do código

| Caso | Resposta escrita antes | Defeito a plantar |
|---|---|---|
| 6x1, seg–sáb, 7h20 líquidas | 2640 min, 1 folga, recusa sem motivo | Desligar a trava do cadastro |
| 5x2, 8h24 líquidas | 2520 min, 2 folgas, salva | Usar `>=` para excedente |
| 5x2, 8h48 líquidas | 2640 min, 2 folgas, recusa sem motivo | Ignorar excesso de minutos |
| 6x1, 42h e 1 folga | Recusa sem motivo | Ignorar repousos |
| Tipo antigo irregular, muda só nome | Salva | Aplicar a trava a toda edição |
| Motivo vazio ou espaços | Recusa | Aceitar texto sem `strip()` |
| Motivo preenchido | Salva com trilha completa | Omitir motivo ou antes/depois |
| Falha ao gravar trilha | Rollback integral | Retirar `estrito=True` |
| 12x36, 11h líquidas | 176h no mês máximo. Cabe nas fases de 42h e 40h | Julgar pela semana máxima de quatro plantões |
| 12x36, 12h líquidas | 192h. Aviso de excesso de 6h na fase de 42h e 14h51min26s na de 40h. Salva | Suprimir aviso mensal |
| 24x48, 24h líquidas | 264h em 31 dias. Aviso, salva | Contar só dez plantões |
| 15/12/2026 | 2640 min, 1 repouso | Tornar fim exclusivo |
| 16/12/2026 | 2520 min, 2 repousos | Deslocar início um dia |
| 15/12/2027 | 2520 min, 2 repousos | Antecipar fase de 40h |
| 16/12/2027 | 2400 min, 2 repousos | Omitir terceira fase |
| Posto documentado a 44h em dezembro | 2640 min, 2 repousos | Selecionar repouso da exceção |
| Mesmo posto e pessoa sem vínculo vigente naquele dia | Regra geral | Consultar lotação atual |
| Duração declarada sem marcos | Pausa sai uma vez da carga nominal | Ignorar duração |
| Dois intervalos e HPD | Descontar todas as pausas do cadastro aplicável | Descontar somente a primeira |
| Mudança de horário mantendo total | Exigir motivo se irregular | Comparar somente a soma |
| Copiar, aceitar folga, admin e derivar | Operações continuam | Ativar trava em todos os chamadores |
| Vínculo de tipo irregular | Aviso antes de salvar, operação permitida | Transformar aviso em recusa |
| Colaborador desligado com vínculo legado | Fora da contagem de ativos | Omitir o filtro de situação |

Fundamento dos casos: `x_1_aval.txt:4-8` · `app/escala/models.py:290,335,952-1004` · `app/core/observ.py:94-153` · `app/core/regua_cct.py:321-339` · `app/colaboradores/models.py:295-323`.

Os RED e mutantes ainda não foram executados. [nao verificado]

## 8. Prova própria — competências 12 e 01

Na sombra, usar a mesma fotografia dos dados, o mesmo instante congelado e a competência explicitamente informada. Comparar a main anterior à obra com a candidata contendo o cadastro e suas vigências. `CLAUDE.md:157-159` · `app/ponto/services/fechamento.py:654-678`

1. Carregar o universo pela função real `universo_da_competencia`, para 12/2026 e 01/2027, por empresa. `app/ponto/services/fechamento.py:511`
2. Chamar `recalcular_fechamento_mes` com `somente_leitura=True`, `retornar_objeto=True`, `calcular_devido=True`, `propagar_falha=True` e `agora` congelado. Isso alcança inclusive a conta devida em competências guardadas, em memória. `app/ponto/services/fechamento.py:654-683`
3. Comparar todos os campos financeiros por pessoa e competência. Para minutos diários, capturar os resultados da lavra real antes da persistência, incluindo todas as rubricas e ajustes. `app/ponto/services/dia_pago.py:33-43,147-194,327-384`
4. Comparar classificação, entradas, retidos e linhas do TXT pelas funções reais `classificar_export` e `montar_linhas_export`, passando os fechamentos obtidos em memória. `app/folha/export.py:804,881`
5. O comparador existente da folha pode complementar a prova de TXT e retidos. A fotografia mensal arredondada sozinha é insuficiente para provar igualdade de cada minuto. `app/folha/management/commands/simular_folha.py:58-94,160-231`

**Gabarito da prova:** zero pessoas com alteração de minutos, zero dias com alteração, zero rubricas diferentes, zero mudanças de classificação e zero linhas diferentes no TXT, separ

[truncado em 20000 de 26426 caracteres]

## 26/12 17:24 · sessao 52adeb7176e3 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 454c6073a1676de9f46f04f202705f804d0bbb1e | proximo: certificar inteira e leitura final opus | onde: app/chamados/views.py:301

## 0. Bloqueio do x_8 curado

- O GET da mensagem redireciona incondicionalmente ao detalhe, antes da guarda do POST. A autorização ocorre no destino. `app/chamados/views.py:301-313`
- Comum sem ticket: 302 → 302 → 200. Comum com ticket: 302 → detalhe autorizado.
- Interno com ou sem ticket e número inexistente: 302 → 404, antes de consultar o GLPI. `app/chamados/views.py:248-274`
- O POST conserva a recusa dos internos. `app/chamados/views.py:310-332`
- O novo teste percorre os dois redirecionamentos até conferir o título do comum sem ticket. `app/chamados/tests/test_chamado_interno_colab.py:255-265`

Nenhum novo bloqueio identificado nesse percurso.

## 1. Caso de origem 4389

- `desligamento_revisao` pertence à lista de exclusão. `app/chamados/services/janela_colab.py:30-53`
- A gaveta exclui o chamado antes dos filtros de datas, da contagem e do limite de 50. `app/chamados/views_arquivar.py:208-218`
- O endereço local usa a mesma consulta para interno e inexistente, produzindo 404 em ambos. `app/chamados/views.py:389-391`
- O endereço por ticket também recusa antes do GLPI. `app/chamados/views.py:251-262`

O x_7 registra o desaparecimento do 4389 da gaveta e zero colaboradores abrindo internos na sombra anterior à volta. Execução independente e repetição na árvore atual [nao verificado].

A configuração de produção estabelece `DEBUG=False`. Comparação integral do texto, cabeçalhos e tempo de resposta [nao verificado]. `app/config/settings/prod.py:4`

## 2. Portas de leitura

| Porta | Resultado pelo código |
|---|---|
| Gaveta | Exclusão antes do total. `app/chamados/views_arquivar.py:208-218` |
| Detalhe local GET e POST | Recusa antes de carregar mensagens ou executar ações. `app/chamados/views.py:389-395` |
| Detalhe por ticket | Consulta autorizada antes do redirecionamento, GLPI e recuperação local. `app/chamados/views.py:251-285` |
| Mensagem por ticket | GET encaminha ao detalhe protegido. POST exige ticket autorizado. `app/chamados/views.py:301-313` |
| Lista parcial | Somente consulta tickets do universo permitido. `app/chamados/views.py:344-357` |
| Anexo | Recusa 403 antes de ler o PDF. `app/relatorios/views.py:1093-1102` |

A lista principal e o GET do app também selecionam chamados pelo juiz da janela. `app/chamados/services/fio.py:586-589`, `app/api/views.py:1006`

O acesso direto ao arquivo permanece protegido. `app/core/media_protegida.py:33-42`

A verificação pública de PDF apresenta metadados de auditoria. Exposição de conteúdo de chamado interno por essa porta [nao verificado]. `app/chamados/views.py:1290-1325`, `app/templates/chamados/verificar_pdf.html:37-50`

Outra porta de leitura da conversa interna pelo titular comum [nao verificado].

## 3. Gestores

- Detalhe, mensagem e lista parcial conservam `is_staff` ou os grupos `dp_rh`, `gestor` e `admin_ti`. `app/chamados/views.py:31-45,251,305-311,339-351,389-391`
- O anexo conserva `ver_relatorios` e a autorização por titularidade do gestor. `app/relatorios/views.py:21-24,1093-1102`
- A gaveta pessoal exclui internos inclusive para gestor. `app/chamados/views_arquivar.py:204-218`

## 4. Preservação

- Comuns antigos, arquivados e silenciados continuam pertencendo ao universo acessível. `app/chamados/services/janela_colab.py:49-53`
- A lista de trabalho conserva janela, silêncio, critérios de exceção e ordem. A extração do queryset não introduz consulta adicional. `app/chamados/services/janela_colab.py:73-134`
- Avisos mantém sua consulta independente. O teste responde à pergunta vinculada a cada módulo interno. `app/chamados/views.py:624-658`, `app/chamados/tests/test_chamado_interno_colab.py:355-379`
- O fio administrativo conserva a seleção integral dos chamados. `app/chamados/services/fio.py:591-598`

## 5. Regra única

A lista original contém os seis módulos. As portas consomem o mesmo `chamados_do_colab`. O campo `modulo_origem` admite vazio, que permanece acessível, e é não anulável. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/models.py:60`

## 6. Testes [nao verificado]

Os testes usam as rotas reais, os seis módulos extraídos da lista, controles comuns antigos e arquivados, gestor titular, gestor não titular e usuário sem vínculo. A lista de trabalho tem controle de ordem e duas consultas. `app/chamados/tests/test_chamado_interno_colab.py:69-106,185-353,381-391`

O controle novo da regressão do x_8 exige conteúdo efetivo após os redirecionamentos. `app/chamados/tests/test_chamado_interno_colab.py:255-265`

O x_6 informa 624 testes verdes, RED na base e oito mutantes rejeitados, inclusive o retorno da guarda indevida no GET. Execução independente [nao verificado]. [nao verificado]

## 7. Escopo

O diff fornecido apresenta os cinco arquivos autorizados. A alteração da volta corresponde ao GET de `adicionar_followup` e seus testes. `app/chamados/views.py:301-313`, `app/chamados/tests/test_chamado_interno_colab.py:229-265`

As portas de resposta separada, marcação de lido e API continuam com as guardas anteriores. `app/chamados/views.py:1146-1152,1233-1252`, `app/api/views.py:980-1031`

Conferência independente do diff integral contra a base [nao verificado], pois a cópia não contém `.git`.

## Fila

1. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 1.** Comparar respostas completas de interno e inexistente, incluindo cabeçalhos e tempos. Os testes atuais conferem principalmente status e redirecionamento. `app/chamados/tests/test_chamado_interno_colab.py:139-168,229-265`
2. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 2.** Resolver a divergência de `chamados_badge` identificada no x_3. `app/chamados/services/pergunta_no_app.py:145-161`
3. **CHAMADOS-NAO-LIDO-FORA-DA-TELA.** A gaveta ainda encaminha comuns com ticket ao detalhe exclusivo de chamados sem ticket. Defeito anterior à cura. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB.** Investigar tickets compartilhados. O vínculo admite duplicidade e a autorização existencial sobre um comum permite consultar o conteúdo daquele ticket no GLPI. Existência de vínculo compartilhado com interno [nao verificado]. `app/chamados/models.py:53,120-121`, `app/chamados/views.py:260-272`

**Inteira:** resultado pendente [nao verificado]. Segue para certificação e leitura final do opus conforme o aval fornecido.

## 26/12 17:23 · sessao d5c5b4406ead · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: achado | proximo: conferir e executar as duas sondas pelo leitor | onde: app/ponto/motor_calculo_v2.py:3309

## Conferência

**Sonda A**

- Teto de pagamento de 2.554 minutos e segunda medida informativa de 2.520 minutos. O x_2 empregava a fração `17880/7`. Adotei o inteiro solicitado neste roteiro. `app/docs/CORTES.md:1032`
- A apuração utiliza `autoridade_do_periodo`, que chama `apurar_por_fatia`. `app/ponto/services/espelho.py:1031`, `app/ponto/services/fechamento.py:167`
- As deduções utilizam `linhas_do_periodo`, `folga_paga_do_dia` e `rubricas_do_dia`. Os totais de HE50 e HE100 já incorporam suas parcelas noturnas e de feriado. A folga trabalhada própria é acrescentada uma única vez à dedução. `app/ponto/services/dia_pago.py:240-273,917,951,994`
- Minutos a pagar representam o residual perante as rubricas lavradas. Pagamento bancário, emissão do TXT e equivalência entre minutos remuneratórios noturnos e minutos físicos de relógio permanecem [nao verificado].

**Sonda B**

- O limite diário do comercial recebe a pausa cadastrada dentro da jornada. A sonda entrega o limite líquido ao mesmo motor e compara suas duas respostas. `app/ponto/motor_calculo_v2.py:3817-3856`
- O previsto noturno semanal também é medido, inclusive quando a fábrica escolhe a classe pela geometria da jornada. `app/ponto/motor_calculo_v2.py:3284,3551,4009,4095-4144`
- **Achado:** o `MotorTurnoPartidoNoturno` não preenche `intra_descontada`. Nesse ramo, a comprovação vem dos pares efetivamente trabalhados e do intervalo reconhecido pelo juiz. Exigir a marca isoladamente eliminaria esses casos da medida. `app/ponto/motor_calculo_v2.py:3309-3347,3391-3422`, `app/ponto/turnos.py:485-527`
- A duração cadastrada vem de `intervalo_cadastrado`. O histórico dessa duração, caso o tipo tenha sido editado posteriormente, permanece [nao verificado]. `app/ponto/juiz_batida.py:136-159,407-420`
- A diferença é contrafactual de HE. Os 1.470 minutos do aval anterior pertencem à pontualidade, rubrica 8069. `app/docs/CORTES.md:1072-1077`

**Execução**

- Recorte original das empresas 2, 3 e 4, no tenant `juliani`. A troca de schema é feita via `django_tenants`. Outros tenants são identificados como fora do recorte. O envelope concede acesso aos schemas `public` e `juliani`. `app/docs/CORTES.md:1032`, `app/tenants/cron.py:25`, `bin/sonda_leitura.sh:45`
- Comp 01 recebe `SEM_DIAS_ENCERRADOS` caso a autoridade ainda não reconheça nenhum dia encerrado. A competência começa em 21/12 e fecha em 20/01. Sua quantidade efetiva de dias apuráveis permanece [nao verificado]. `app/docs/CORTES.md:1034`, `app/ponto/turnos.py:2099`
- Estimativa (a) de 2–5 minutos. Estimativa (b) de 5–15 minutos, em execução serial. A corrida anterior da lista DP levou aproximadamente três minutos. Os tempos das novas sondas são [nao verificado]. `app/docs/RELATO.md:3814`

Ambos os roteiros foram preparados por leitura estática. Execução e resultados [nao verificado].

## `sonda_a.py`

```python
import logging
from collections import Counter
from datetime import date, timedelta
from math import fsum, isclose
from time import perf_counter

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from core.constants import isento_ponto
from core.identifiers import normalizar_cpf
from escala.alimentacao import vinculo_do_dia, folgas_do_periodo
from escala.utils import minutos_previstos_do_dia
from ponto.calculador.regras import intermitente_do_tipo
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago
from ponto.motor_calculo_v2 import (
    ResultadoMes,
    _trabalhado_da_base_da_he,
)
from ponto.services.dia_pago import (
    linhas_do_periodo,
    folga_paga_do_dia,
    rubricas_do_dia,
)
from ponto.services.espelho import (
    autoridade_do_periodo,
    datas_anomalia_janela,
    somar_periodos,
    _realizado_do_dia_tela,
)
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import turnos_do_colab, dias_encerrados
from tenants.models import Cliente


COMP = (2026, 12)
SEG = date(2026, 12, 14)
DOM = date(2026, 12, 20)
SEMANA = tuple(SEG + timedelta(days=i) for i in range(7))

# app/docs/CORTES.md:1032
TETO = 2554
TETO_INFORMATIVO = 2520
RECORTE = {"juliani": (2, 3, 4)}

FIXAS = {"5x2", "6x1", "semanal", "personalizado"}
OUTROS = {"12x36", "24x48", "intermitente"}


def emitir(*campos):
    print(
        "\t".join(
            str(c).replace("\t", " ").replace("\n", " ").replace("\r", " ")
            for c in campos
        ),
        flush=True,
    )


def numero(v):
    return f"{v:.6f}".rstrip("0").rstrip(".")


def medir_a(pessoa, ini, fim, agora):
    if not (ini <= SEG and DOM <= fim):
        return "INCOMPLETA", None, None, "semana_fora_competencia"

    # app/ponto/services/espelho.py:1031
    aut = autoridade_do_periodo(
        pessoa, ini, fim, competencia=COMP,
    )

    r = aut.resultado
    celulas = aut.celulas
    escalas = list(pessoa.escalas.select_related("tipo_escala"))

    folgas = folgas_do_periodo(
        [v.pk for v in escalas], SEG, DOM,
    )

    turnos = turnos_do_colab(
        pessoa, SEG, DOM, ate=agora,
    )

    encerrados = dias_encerrados(
        pessoa, SEG, DOM,
        agora=agora,
        celulas=celulas,
        turnos=turnos,
        motivos=True,
    )

    cobertos = set().union(
        aut.efeitos["justificadas"],
        aut.efeitos["suprimidas"],
        aut.efeitos["dia_inteiro"],
    )

    anomalias = datas_anomalia_janela(
        r.anomalias, SEG, DOM,
    )

    normal = {
        d: [p for p in r.periodos if r.dia_da_jornada[id(p)] == d]
        for d in SEMANA
    }
    ft = {
        d: [p for p in r.periodos_ft if r.dia_da_jornada[id(p)] == d]
        for d in SEMANA
    }

    dias_teto = []
    fora = []
    motivos = []
    isento = isento_ponto(pessoa)

    # Critério de completude da x_2, com as portas reais.
    for d in SEMANA:
        v = vinculo_do_dia(pessoa.pk, d, escalas, celulas)
        ciclo = None
        trabalho = None

        if v is not None and v.tipo_escala is not None:
            tipo = v.tipo_escala
            ciclo = (
                "intermitente"
                if intermitente_do_tipo(tipo)
                else tipo.tipo_ciclo
            )

            if ciclo != "intermitente":
                trabalho = v.eh_dia_trabalho(
                    d, celulas=celulas, folgas=folgas,
                )

        if ciclo in FIXAS:
            dias_teto.append(d)

            if not isento and (
                trabalho is None
                or (
                    trabalho is True
                    and not minutos_previstos_do_dia(
                        pessoa, d,
                        celulas=celulas,
                        folgas=folgas,
                        escalas=escalas,
                    )
                )
            ):
                motivos.append((d, "grade_sem_resposta"))

        elif ciclo in OUTROS:
            fora.append(d)

        elif not isento:
            motivos.append((d, "regime_sem_resposta"))

        # app/ponto/services/espelho.py:262
        real = _realizado_do_dia_tela(
            pessoa, d, turnos, escalas, celulas,
        )

        ps = normal[d] + ft[d]

        tem_trabalho = (
            any(
                p.minutos_trabalhados > 0
                or p.minutos_fora_janela > 0
                for p in ps
            )
            or (real.minutos is not None and real.minutos > 0)
        )

        previsto = (
            trabalho is True
            or (trabalho is None and d in aut.previstas)
        )

        if real.aberto or any(p.turno_aberto for p in ps):
            motivos.append((d, "turno_aberto"))

        if d in anomalias:
            motivos.append((d, "anomalia_motor"))

        if encerrados[d] is not None and (
            previsto or not real.sem_turno
        ):
            motivos.append((d, encerrados[d]))

        if (
            previsto and not tem_trabalho
            and d not in cobertos and not isento
        ):
            motivos.append((d, "previsto_sem_trabalho_apuravel"))

        if not tem_trabalho and not real.sem_turno and not real.aberto:
            motivos.append((d, "turno_sem_minutos_positivos"))

        if real.minutos and real.minutos > 0 and not ps:
            motivos.append((d, "trabalho_sem_periodo_motor"))

    if motivos:
        return (
            "INCOMPLETA", None, None,
            ",".join(f"{d}:{m}" for d, m in motivos),
        )

    if isento or not dias_teto:
        return "FORA_TETO", None, None, "outro_regime_ou_isento"

    if fora:
        return "INCOMPLETA", None, None, "regime_misto"

    # Evita resolver arbitrariamente duas lavraturas do mesmo dia.
    # app/ponto/models.py:391
    datas_lavradas = Counter(
        DiaPago.objects.filter(
            colaborador=pessoa,
            versao="motor",
            tipo=DiaPago.TIPO_DIA,
            data__range=(SEG, DOM),
        ).values_list("data", flat=True)
    )

    if any(n > 1 for n in datas_lavradas.values()):
        return "LAVRATURA_DIVERGENTE", None, None, "dia_duplicado"

    linhas = linhas_do_periodo(pessoa, SEG, DOM)
    bases = []
    deducoes = []

    for d in dias_teto:
        # Base real da HE utilizada pela x_2.
        # app/ponto/motor_calculo_v2.py:289-294,324-328
        bases.append(
            fsum(_trabalhado_da_base_da_he(p) for p in normal[d])
            + 60 * ResultadoMes(periodos=ft[d]).horas_trabalhadas
        )

        trabalhado = 60 * somar_periodos(
            r, dentro=(d, d),
        )["total_trabalhadas"]

        linha = linhas.get(d)
        rub = rubricas_do_dia(linha)

        if not rub["lavrada"]:
            if trabalhado > 0:
                return "SEM_LAVRATURA", None, None, str(d)
            continue

        if (linha.ano, linha.mes) != COMP:
            return "LAVRATURA_DIVERGENTE", None, None, str(d)

        # Confere a correspondência da lavratura com a apuração.
        trabalhado_lavrado = 60 * folga_paga_do_dia(
            linha, horas_normais=rub["trabalhadas"],
        )

        tolerancia = 0.005 * max(1, len(ft[d])) + 1e-6

        if not isclose(
            trabalhado, trabalhado_lavrado,
            rel_tol=0, abs_tol=tolerancia,
        ):
            return "LAVRATURA_DIVERGENTE", None, None, str(d)

        # HE50 + HE100 já contêm os respectivos subconjuntos.
        # A FT própria tem rubrica separada.
        # app/ponto/services/dia_pago.py:240-273,994
        folga_propria = 60 * float(
            linha.horas_folga_trabalhada or 0
        )

        deducoes.append(rub["minutos_extra"] + folga_propria)

    liquido = fsum(bases) - fsum(deducoes)

    return (
        "COMPLETA",
        max(0.0, liquido - TETO),
        max(0.0, liquido - TETO_INFORMATIVO),
        "",
    )


def trava_leitor():
    banco = connection.settings_dict

    if (
        getattr(settings, "HASNER_SOMBRA", False)
        or banco.get("HOST") != "saas_db"
        or banco.get("NAME") != "saas_hasner"
        or banco.get("USER") != "leitor"
        or connection.vendor != "postgresql"
        or connection.in_atomic_block
    ):
        raise RuntimeError("trava_leitor")


def executar():
    inicio = perf_counter()
    agora = timezone.localtime()
    contagem = Counter()
    erros = 0
    soma_teto = []
    soma_info = []

    emitir(
        "LISTA_A", "CPF", "NOME", "EMPRESA",
        "MIN_2554", "MIN_2520", "SITUACAO", "MOTIVO", "TENANT",
    )

    try:
        trava_leitor()

        if agora.date() <= DOM:
            raise RuntimeError("semana_ainda_aberta")

        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cursor.execute(
                    "SELECT current_database(), current_user, "
                    "session_user, current_setting('transaction_read_only')"
                )

                if cursor.fetchone() != (
                    "saas_hasner", "leitor", "leitor", "on",
                ):
                    raise RuntimeError("trava_sql")

            with schema_context("public"):
                clientes = list(
                    Cliente.objects.exclude(
                        schema_name="public",
                    ).order_by("schema_name")
                )

            if not RECORTE.keys() <= {c.schema_name for c in clientes}:
                raise RuntimeError("tenant_ausente")

            for cliente in clientes:
                schema = cliente.schema_name

                if schema not in RECORTE:
                    emitir("CONTAGEM", schema, "FORA_RECORTE")
                    continue

                with schema_context(schema), transaction.atomic():
                    empresas = {
                        e.pk: e for e in Empresa.objects.filter(
                            pk__in=RECORTE[schema],
                        )
                    }

                    if set(empresas) != set(RECORTE[schema]):
                        raise RuntimeError("empresa_ausente")

                    janelas = {
                        pk: janela_fechamento(
                            COMP[1], COMP[0], empresa,
                        )
                        for pk, empresa in empresas.items()
                    }

                    pessoas = list(
                        universo_da_competencia(COMP[1], COMP[0])
                        .filter(empresa_id__in=empresas)
                        .select_related("empresa")
                        .order_by("pk")
                    )

                    vistos = set()

                    for pessoa in pessoas:
                        contagem["universo"] += 1

                        try:
                            with transaction.atomic():
                                cpf = normalizar_cpf(pessoa.cpf)

                                if cpf in vistos:
                                    raise ValueError("cpf_duplicado")

                                vistos.add(cpf)
                                ini, fim = janelas[pessoa.empresa_id]

                                estado, a, b, motivo = medir_a(
                                    pessoa, ini, fim, agora,
                                )

                        except Exception as exc:
                            erros += 1
                            emitir("ERRO", pessoa.pk, type(exc).__name__)
                            continue

                        contagem[estado] += 1

                        if estado == "COMPLETA":
                            soma_teto.append(a)
                            soma_info.append(b)
                            contagem["acima_2554"] += int(a > 0)
                            contagem["acima_2520"] += int(b > 0)

                        emitir(
                            "LISTA_A", cpf, pessoa.nome,
                            pessoa.empresa.nome,
                            numero(a) if a is not None else estado,
                            numero(b) if b is not None else estado,
                            estado, motivo, schema,
                        )

    except Exception as exc:
        erros += 1
        emitir("ERRO", "-", type(exc).__name__)

    finally:
        for chave in (
            "universo", "COMPLETA", "INCOMPLETA", "FORA_TETO",
            "SEM_LAVRATURA", "LAVRATURA_DIVERGENTE",
            "acima_2554", "acima_2520",
        ):
            emitir("CONTAGEM", chave, contagem[chave])

        emitir("CONTAGEM", "minutos_2554", numero(fsum(soma_teto)))
        emitir("CONTAGEM", "minutos_2520", numero(fsum(soma_info)))
        emitir("CONTAGEM", "segundos", numero(perf_counter() - inicio))
        emitir("CONTAGEM", "erros", erros)
        emitir("FIM")


logging.disable(logging.CRITICAL)
executar()
```

## `sonda_b.py`

O contrafactual intercepta temporariamente a entrada da função real apenas nos chamadores relevantes. Confere que os pares, o dia atribuído, o trabalhado, os intervalos, o noturno, a pontualidade e as folgas permanecem equivalentes entre as duas apurações. Caso contrário, emite `DIA_SEM_MEDIDA`. `app/ponto/motor_calculo_v2.py:208-263,3284,3551,3851`

```python
import logging
from collections import Counter, defaultdict
from datetime import datetime, timedelta
from math import fsum, isclose
from sys import _getframe
from time import perf_counter
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from core import regua_cct
from core.constants import isento_ponto
from core.identifiers import normalizar_cpf
from escala.alimentacao import vinculo_do_dia
from escala.servico_jornada import turno_cruza_meia_noite
from ponto.janelas import janela_fechamento
from ponto.juiz_batida import intervalo_cadastrado
from ponto.motor_calculo_v2 import (
    MotorComercial,
    Motor12x36,
    MotorTurnoPartido,
)
from ponto.services.espelho import (
    autoridade_do_periodo,
    datas_anomalia_janela,
)
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import (
    dias_encerrados,
    turnos_do_colab,
    intervalos_do_turno,
)
from tenants.models import Cliente


COMPS = ((2026, 11), (2026, 12), (2027, 1))
RECORTE = {"juliani": (2, 3, 4)}

COMERCIAL = "COMERCIAL"
NOTURNO = "NOTURNO_SEMANAL"
INDETERMINADO = "INDETERMINADO"


def emitir(*campos):
    print(
        "\t".join(
            str(c).replace("\t", " ").replace("\n", " ").replace("\r", " ")
            for c in campos
        ),
        flush=True,
    )


def numero(v):
    return f"{v:.6f}".rstrip("0").rstrip(".")


def rotulo(comp):
    ano, mes = comp
    return f"{mes:02d}/{ano}"


def dias(ini, fim):
    return (
        ini + timedelta(days=i)
        for i in range((fim - ini).days + 1)
    )


def dia_local(quando):
    if isinstance(quando, datetime):
        return timezone.localtime(quando).date()
    return quando


def iguais(a, b):
    return isclose(a, b, rel_tol=0, abs_tol=1e-8)


def roda(pessoa, ini, fim, comp, corrigir):
    # Preserva a fábrica e a apuração reais por fatia.
    # app/core/regua_cct.py:428-459
    # app/ponto/services/espelho.py:1161-1248
    fabrica_real = regua_cct.get_motor_cct

    chamadas = defaultdict(list)
    motores_dia = defaultdict(list)
    motor_periodo = {}

    def fabrica(*args, **kwargs):
        motor = fabrica_real(*args, **kwargs)

        limite_real = motor._limite_com_suprimido
        jornada_real = motor._jornada_do_dia
        mes_real = motor.calcular_mes

        def registrar(quando, valor, ps=()):
            chave = (type(motor), dia_local(quando))

            chamadas[chave].append(
                (valor, tuple(id(p) for p in ps))
            )

            if chave in corrigir:
                anterior, duracao = corrigir[chave]

                if not iguais(valor, anterior):
                    raise ValueError("entrada_divergente")

                return valor - duracao

            return valor

        def limite(valor, ps, quando):
            chamador = _getframe(1).f_code

            # app/ponto/motor_calculo_v2.py:3851
            if (
                isinstance(motor, MotorComercial)
                and chamador is MotorComercial.calcular_mes.__code__
                and all(
                    p.pausa_pre_assinalada_min is None
                    for p in ps
                )
            ):
                valor = registrar(quando, valor, ps)

            # app/ponto/motor_calculo_v2.py:3284-3289
            elif (
                isinstance(motor, Motor12x36)
                and chamador is Mo

[truncado em 20000 de 38408 caracteres]

## 26/12 17:23 · sessao 21ee3c037f2a · - · - · origem=Ronald (tmux)

**Filtro e aviso conferidos.** O catálogo e a resolução em lote existentes são reaproveitáveis. A lista atual inclui todas as situações de colaborador, portanto o censo novo precisa recortar explicitamente `situacao='ativo'`. `app/escala/views.py:126,166-245` · `app/colaboradores/models.py:295-323`.

A mesma verificação deve alimentar o filtro, o preview de vínculo e o veredito da porta. A carga aplicável ao novo vínculo é a do posto candidato e da data de início escolhida. `app/colaboradores/views_fase.py:36-54,95-130` · `app/colaboradores/services/vinculo.py:90-179,305-331`.

O aviso do executor chega à realocação por chamado e à confirmação pelo Haiku pelo texto de retorno existente. O preview do Haiku precisa receber o aviso explicitamente. `app/escala/regua_defesa.py:314-317` · `app/colaboradores/services/troca_pelo_chat.py:49-75` · `app/core/views_ia.py:972-994,1033-1051`.

Os arquivos da Gestão de Campo gravam estrutura, supervisores e ligações de contas. A nova carga pode permanecer no cadastro próprio de core. `app/colaboradores/services/estrutura.py:1-9,45-93` · `app/core/views_supervisao_campo.py:25-55,140-208`.

A posição real das obras concorrentes e os respectivos diffs ainda em construção estão [nao verificado].

## 26/12 17:22 · sessao d1948244dd68 · - · - · origem=Ronald (tmux)

- `app/core/regua_cct.py:297-380` — a régua consulta o vínculo do dia, resolve os quatro retornos convencionais e deve acrescentar os três campos em todos eles. A linha particular determina carga e fonte, enquanto o repouso vem da regra geral.
- `app/core/regua_cct.py:458-490` e `app/folha/export.py:363-380` — dois leitores diretos existentes. Nenhum consome os campos novos para cálculo financeiro.
- `app/ponto/services/fechamento.py:988,1072`, `app/ponto/services/espelho.py:1172`, `app/ponto/calculador/alimentacao.py:479`, `app/ponto/services/esmeril_espelho.py:193`, `app/chamados/juizes.py:2233` — seis usos da fábrica em produção. Rubricas continuam pelas flags antigas, conforme `app/ponto/calculador/nucleo.py:303-334`. O banco continua com 2640 minutos (`app/ponto/motor_calculo_v2.py:3631,3895`).
- `app/folha/export.py:388-397,1192-1197` — competências abertas 12 e 01 usam classificação mensal do feriado. A guardada usa o ramo histórico, que consulta somente a dobra convencional. Ambas preservam a regra financeira.
- `app/core/migrations/0017_aplicacaoconvencao.py:10`, `app/colaboradores/migrations/0057_empresa_limite_decisao_he_min.py:8`, `app/colaboradores/migrations/0059_ligacao_conta.py:8` — 0018 disponível e dependência 0057 existente.
- `app/core/urls.py:48-73`, `app/templates/core/config/hub.html:45`, `app/core/views_config.py:373-437` — reancorar telas e quatro URLs preservando supervisão de campo. `app/docs/MAPA.md:240` dita 206/181, com projeção 209/184 após patch, sujeita ao regenerador (`app/core/tests/test_selo_diagrama_do_codigo.py:43-60`).
- `app/core/configuracao_efeito.py:234-251`, `app/core/tests/test_contract_configuracao_nao_mente.py:253-254` — incorporar campos, adaptar a origem dos repousos, revisar contadores 39/64 para 45/72. Os testes integrais da régua a modificar estão em `app/core/tests/test_regua_para.py:38` e `app/core/tests/test_regua_valida_tipo.py:74`.
- `app/ponto/services/fechamento.py:654-678,2277-2285` — prova de sombra pela função real, com competência explícita, mesmos dados, instante congelado, objetos destacados e `calcular_devido=True` para guardadas. Comparar todos os campos por pessoa e competência. A prova diária deve usar a lavra real em cópia descartável ou capturar suas linhas antes da persistência (`app/ponto/services/dia_pago.py:147-194,327-384`), incluindo ajuste de DSR/banco e todas as rubricas (:33-43). Comparar TXT pela porta real, sem compensar deltas entre pessoas. DIFF efetivo [nao verificado].

## 26/12 17:22 · sessao b0951d4417da · - · - · origem=Ronald (tmux)

- **Soma nominal** — `TipoEscala.eh_dia_trabalho`, `marcos_do_dia`, `pausas_do_dia`, `_jornada_bruta_cadastro`; desconto via `intervalo_cadastrado(cadastro=True, pausas=...)`, passando `None` para duração, `()` para ausência de pausa fixa. Esse ramo preserva HPD e dois intervalos. `app/escala/models.py:290,335,713,952-1004`; `app/ponto/juiz_batida.py:136-163`.
- Usar a geometria com virada de meia-noite, inclusive saída igual à entrada representando 24h. O previsto efetivo continua exclusivo de `minutos_previstos_do_dia`. `app/escala/servico_jornada.py:104`; `app/escala/utils.py:2427`; `app/docs/LEIS.md:75,82,126`.
- **6x1** — contar as folgas marcadas, ou uma nominal sem marca. A criação continua exigindo folga fixa ou calendário. Com HPD desigual e folga móvel, a soma exata depende do dia usufruído, podendo apresentar faixa ou indeterminação sem inventar dia. `app/escala/models.py:971-987`; `app/escala/services/cadastro_tipo.py:161-166`; x1 item 2.
- **Cíclicas** — ausência de fase no tipo é deliberada. Projetar fases possíveis no mês, máximo de 16 plantões na 12x36 e 11 na 24x48 em 31 dias. Intermitente ou cadastro indeterminado recebe indicação de impossibilidade de medir. `app/escala/models.py:952-965,998-1004`; x1 item 3.
- **Censo** — `salvar_tipo` tem dois chamadores produtivos, wizard e LIMBO. Cópia, admin e derivação usam portas próprias. `app/escala/views_wizard.py:98-111`; `app/chamados/services/limbo_folgas.py:67-91`; `app/escala/views.py:382-383`; `app/escala/admin.py:25-28`; `app/escala/services/escala_auto_executor.py:63-84`; `app/escala/services/cadastro_tipo.py:376,391,425`.
- **Trava** — origem explícita pela view, com ator e data. Comparar estado normalizado anterior e posterior de marcos, pausas, duração, modo, HPD, dias, folgas, calendário e ciclo. Nome, apelido e autorização de HE fora dos marcos não alteram o previsto nominal. Ciclo permanece imutável no wizard. `app/escala/services/cadastro_tipo.py:14,182-270`; `app/escala/views_wizard.py:19-59`; `app/escala/models.py:67-81`; `app/templates/escala/wizard_tipo_escala.html:62`.
- Serviço já é atômico. Validar e gravar trilha estrita após persistência normalizada, antes da propagação, garantindo rollback de tipo e trilha. Não inserir auditoria dentro do tratamento best-effort da regeneração. `app/escala/services/cadastro_tipo.py:142,309-331`; `app/escala/models.py:899-935`; `app/core/observ.py:94-153`.
- Tela deve mostrar números e conservar formulário/motivo na recusa. Preview atual não aplica todos os campos ao objeto em memória, devendo alinhar a leitura antes de expor números. `app/escala/views_wizard.py:110-112,226-266`; `app/core/respostas.py:169-179`; `app/templates/escala/wizard_tipo_escala.html:15,199-204`.
- RED pelo POST real e serviço, com controles de nome-only, motivo vazio, motivo válido, reversão por falha de auditoria, pausa por duração, duas pausas, HPD, alteração de desenho com total igual e chamadas automáticas. Mutantes correspondentes devem ser mortos pelas asserções. `app/escala/tests/test_wizard_views.py:29-104`; `app/escala/tests/test_gate_6x1_folga.py:22-33`; `app/escala/tests/test_jm_derivado.py:39-43`; x1 itens 2–3 e 7.
- Perguntas de lei bloqueantes do lote 1: **0**. x1 itens 1–4, `app/docs/CORTES.md:1032-1034`. Nenhuma execução ou escrita realizada.

## 26/12 17:19 · sessao 4fef81a726aa · - · - · origem=Ronald (tmux)

Núcleo da sonda B entregue ao agente principal, com a apuração contrafactual pela autoridade real e a validação dos resultados por dia da jornada.

O `MotorTurnoPartidoNoturno` exige comprovar a pausa pelos pares e pelo intervalo reconhecido pelo juiz, pois esse ramo não atribui `intra_descontada`. `app/ponto/motor_calculo_v2.py:3309-3347,3391-3422`

A régua `semanal_44` não consulta o previsto diário para calcular HE. `app/ponto/motor_calculo_v2.py:3547,3584-3617`

Nenhuma sonda executada ou arquivo alterado. Resultado em produção [nao verificado].

## 26/12 17:17 · sessao e89118df7ecd · - · - · origem=Ronald (tmux)

Sonda A entregue ao agente principal. A base vem do motor real e o desconto usa as rubricas lavradas HE50, HE100 e folga trabalhada própria, computadas uma única vez. Folga-feriado e adicionais noturnos já integram seus respectivos totais de HE. `app/ponto/services/dia_pago.py:240,253,260,951,994`

Ausência de lavratura, divergência entre trabalho apurado e lavrado e semana incompleta produzem estados explícitos, sem residual numérico. A remuneração efetivamente liquidada e os resultados em produção permanecem [nao verificado].

## 26/12 17:17 · sessao e1392e4d25ec · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar conferencia verde e executar item (5) | onde: app/docs/CORTES.md:1032
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | ORDEM verde [nao verificado]

### DIVERGENCIA

Nenhuma restante. **D1 da primeira conferencia resolvida.** O x_7 aplica literalmente o corte vigente: “minutos acima do teto da semana mista (42h34 [...] ) que a conta diaria nao pegou”. (app/docs/CORTES.md:1032)

### OBSERVACAO

1. **Item (5)(a).** O teto devido é 2554 minutos. A coluna de 2520 minutos é informativa. Permanecem os descontos das parcelas já pagas e a marcação das batidas incompletas, conforme o aval e app/docs/CORTES.md:1032.

2. **Item (5), funções reais.**
   - (a) `fechamento_lido` chama `recalcular_fechamento_mes` em modo somente leitura. Para discriminar os dias, usar `apurar_por_fatia` e `rubricas_por_dia`. (app/ponto/services/fechamento.py:2277, :167; app/ponto/calculador/alimentacao.py:436)
   - (b) Reutilizar a apuração efetiva e o juiz `intervalo_cadastrado`, preservando a fronteira da pausa batida. (app/ponto/juiz_batida.py:136; app/ponto/motor_calculo_v2.py:1155)
   - A frase sobre o MotorComercial confere no ramo dos marcos. O turno partido noturno herda o cálculo que consulta o previsto diário, cujo contrato exclui `intervalo_duracao_min`. (app/ponto/motor_calculo_v2.py:3845, :3551, :4009; app/escala/utils.py:2427)

3. **IMPACTO.** O anexo confirma 14 pessoas e 3434 minutos em `listas_comp12`, além de 15 parciais com 1193 minutos. A contagem posterior de `lista_dp` apresenta 15 completos e 3562,462797 minutos. Preservar a identificação de cada medição. (x_6_numeros_das_sondas.txt:1, :6)

4. **Itens (1) a (4).** O x_7 não altera seus contratos. A carga permanece no cadastro, e a trava específica da tela pode distinguir o wizard do chamado, que também utiliza `salvar_tipo`. As demais portas têm funções próprias. (CLAUDE.md:179; app/escala/views_wizard.py:108; app/chamados/services/limbo_folgas.py:84; app/escala/services/cadastro_tipo.py:376, :391, :425)

5. **Item (7).** Continua compatível com o portão de zero alteração monetária. `get_motor_cct` injeta parâmetros específicos e a carga semanal acrescentada pelo x_5 não integra esses argumentos. O banco de horas continua utilizando sua constante de 44 h. (app/core/regua_cct.py:458-484; app/ponto/motor_calculo_v2.py:3631, :3895)

**Demais verdes preservados**, inclusive item (6), ORDEM, Proibido e Pronto. O corte mantém a medida de 05/01, a validação na origem e a autorização literal de ordem. (app/docs/CORTES.md:1034, :2168; CLAUDE.md:179-183, :212-215)

### NAO VERIFICADO

- Os 102 sem medida não aparecem integralmente na saída truncada do x_6. [nao verificado]
- Estado atual da fila, migrations efetivamente aplicadas, entrega das listas e prova de sombra das competências 12 e 01. [nao verificado] [nao verificado]

_7207 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
