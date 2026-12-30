# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 11:49** · publicado em **30/12/2026 11:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 11:49 · sessao a9113e860a0f · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutantes e suíte | onde: app/colaboradores/models.py:453

### S-1 a S-7

- **S-1.** Sinal declarado e emitido dentro da transação existente. Import tardio retirado. `app/colaboradores/models.py:6` e `:453`.
- **S-2.** Receiver registrado, aceitando `sender` e `signal`, com reavaliação após commit. `app/ponto/signals.py:338` e `:352`.
- **S-3.** Trava, comparação e saídas antecipadas preservadas. `app/colaboradores/models.py:440`.
- **S-4.** Import de `PerguntaDisputa` preservado. `app/colaboradores/models.py:446`.
- **S-5.** Teste cobra raio atual de 250 m, distância atual de 149 m, distância histórica de 405 m, mapa oculto sem coordenadas e botão Aceitar. `app/chamados/tests/test_resolver_decide.py:1363`.
- **S-6.** Montagens repetidas reunidas, preservando as conferências. `app/ponto/tests/test_reconciliar_geofence.py:133` e `app/chamados/tests/test_resolver_gaveta.py:76`.
- **S-7.** Diff restrito aos cinco arquivos autorizados. Nenhum defeito adicional identificado na leitura da gaveta. `app/chamados/services/resolver_caso.py:190`.

### Contagem contra `0c62ce892e4a`

Medida pelo `git diff --numstat` solicitado.

| Categoria | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 139 | **140** | 145 |
| Testes | 190 | **190** | 190 | [nao verificado]

A contagem efetiva de produto na base foi 139, ante os 144 informados no brief. O crescimento foi de uma linha.

### Ciclo de imports

- `ponto.signals` é carregado pelo `ready`, após os modelos. `app/ponto/apps.py:8`.
- Seus demais importadores de produção são `app/ponto/services/par_relampago_na_lista.py:318`, `:517` e `app/chamados/management/commands/backfill_fio_morto_e4b.py:197`, todos com imports locais.
- Entre os importadores de `colaboradores.models` estão `app/ponto/models.py:6`, `app/chamados/models.py:9`, `app/escala/models.py:6` e `app/core/signals.py:14`. A leitura desses caminhos indica ausência de ciclo novo.

### Quatro defeitos a plantar

| Arquivo e linha | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| `app/colaboradores/models.py:453` | `posto_da_pessoa_trocado.send(sender=Colaborador, colaborador_id=self.pk)` | Restaurar o import tardio e a chamada direta | `test_import_tardio_contra_o_ar.sh` |
| `app/ponto/signals.py:338` | `@receiver(posto_da_pessoa_trocado)` | Apagar a linha | `test_evento_so_para_posto_gravado_e_commit` |
| `app/templates/chamados/partials/_resolver_pessoa.html:87` | `{{ colab.posto.latitude\|default_if_none:''\|unlocalize }}` | Usar `caso.chamado.contexto_json.posto_lat` | `test_mapa_com_coordenadas_e_texto_sem_os_pontos` |
| `app/chamados/services/resolver_caso.py:204` | `blat=lat, blon=lon, dist=dist,` | Trocar `dist=dist` por `dist=occ.get('distancia_metros')` | Mesmo teste do mapa |

AST dos cinco arquivos e `git diff --check` passaram. Diff entregue na cópia, sem commit. [nao verificado]

RED, mutantes e suíte pela sessão **[nao verificado]**. [nao verificado]

## 30/12 11:14 · sessao 704317ef5b55 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | correcoes 12 | PISTA 51 | FABRICA 81 | MADRUGADA 12 | MAQUINA 4 | proximo: AVISO | onde: bin/tests/test_tentativa.sh:125

## 1. Conferência da soma

**148 de 148. Nenhuma repetição, falta ou sobra.** Comparei os nomes da tabela fornecida com os arquivos da árvore. A contagem coincide com a bateria verde. (x_2_tabela.md:5-152; x_4_bateria_verde.txt:3; bin/suite_impacto_host.sh:21)

A bateria verde dispensou 14 casos do selo `test_tentativa.sh` por falta do systemd de usuário. (x_4_bateria_verde.txt:2) [nao verificado]

O hash informado coincide com o do anexo. A cópia local não contém o repositório Git necessário para confirmar seu HEAD. [nao verificado]

## 2. Os 11 selos originalmente em MAQUINA e MADRUGADA

| Selo | Fato vivo que consulta | Lugar mantido |
|---|---|---|
| cpuset_de_teste | Containers ativos e seus cpusets. `bin/tests/test_cpuset_de_teste.sh:48-76` | MAQUINA |
| ensaio_fora_do_postgres_de_prod | Catálogo de bancos do PostgreSQL de produção. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:34-52` | MAQUINA |
| import_tardio_contra_o_ar | Commit registrado no carimbo do deploy. `bin/import_tardio_contra_o_ar.py:45-55` | MAQUINA |
| publicacao_sem_nome | Nomes atuais do banco e arquivos do repositório público. `bin/tests/test_publicacao_sem_nome.sh:30-79` | MAQUINA |
| baixa_diferida_host | Pacotes existentes na `.esteira`. `bin/tests/test_baixa_diferida_host.sh:47-63` | MADRUGADA |
| cortes_registrados | Cortes, idade dos registros e pausa local. `bin/tests/test_cortes_registrados.sh:11-69` | MADRUGADA |
| deck_tamanho | Arquivo externo do deck e histórico Git. `bin/tests/test_deck_tamanho.sh:15-45` | MADRUGADA |
| fabricante_seco | Crontab efetivamente instalado. `bin/tests/test_fabricante_seco.sh:233-256` | MADRUGADA |
| hook_mensagem_em_toda_copia | Worktrees e hooks instalados. `bin/tests/test_hook_mensagem_em_toda_copia.sh:28-53` | MADRUGADA |
| hook_nao_e_copia | Arquivo efetivo do hook pre-push. `bin/tests/test_hook_nao_e_copia.sh:28-55` | MADRUGADA |
| hook_stop_vivo | Configuração instalada, execução do hook e idade da trilha. `bin/tests/test_hook_stop_vivo.sh:21-74` | MADRUGADA |

O estado atual dessas dependências é [nao verificado].

## 3. Selos com dependência viva esquecida

Cinco correções de lugar.

- `test_handoff_sessao.sh`: de PISTA para MADRUGADA, porque confere o hook instalado na máquina. (bin/tests/test_handoff_sessao.sh:15-19)
- `test_commit_so_o_declarado.sh`: de FABRICA para MADRUGADA, porque confere o pre-commit efetivamente instalado. (bin/tests/test_commit_so_o_declarado.sh:57-61)
- `test_vigia_logins.sh`: de FABRICA para MADRUGADA, porque chama o vigia que consulta os logs recentes do container. (bin/tests/test_vigia_logins.sh:43-47; bin/vigia_logins.sh:45)
- `test_trava_a_vazia_le_a_pausa.sh`: de FABRICA para MADRUGADA, porque consulta a pausa real e o contador que lê o log do fabricante. (bin/tests/test_trava_a_vazia_le_a_pausa.sh:19-34; bin/trava_a_vazia.sh:21-48)
- `test_segredo_fora_do_argv.sh`: de FABRICA para MADRUGADA, porque verifica a permissão do arquivo de ambiente existente em `logs/`. (bin/tests/test_segredo_fora_do_argv.sh:49-55)

O caminho fixo `/home/ronald/saas-hasner` recebe a montagem da candidata durante a bateria. Isso permite manter `test_sem_arquivo_de_mount.sh` na PISTA. (bin/suite_impacto_host.sh:340-369; bin/tests/test_sem_arquivo_de_mount.sh:23-26)

## 4. Conferência da FABRICA

Dos 15 sorteados, dois precisam mudar, `test_tentativa.sh` e `test_trava_a_vazia_le_a_pausa.sh`. (bin/tests/test_tentativa.sh:125-143; bin/tests/test_trava_a_vazia_le_a_pausa.sh:19-34)

Os outros 13 passaram pelo critério.

| Selo sorteado | Evidência |
|---|---|
| rc_sem_colher_trava_vencida | Processo de ensaio. `bin/tests/test_rc_sem_colher_trava_vencida.sh:36-68` |
| disjuntor_agentes_em_fluxo | Ensaio temporário. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:23-35` |
| suite_pouso_na_pista | Aplicativos sintéticos. `bin/tests/test_suite_pouso_na_pista.sh:114-139` |
| codex_pergunta | Executor simulado. `bin/tests/test_codex_pergunta.sh:2-16` |
| parei_estaciona_so_a_obra | Registro sintético. `bin/tests/test_parei_estaciona_so_a_obra.sh:13-26` |
| sondas_rollback | AST do instrumento. `bin/tests/test_sondas_rollback.sh:8-13` |
| selo_proporcao | Repositório sintético. `bin/tests/test_selo_proporcao.sh:12-34` |
| medicao_de_cron_nao_expira | Cron e relógio simulados. `bin/tests/test_medicao_de_cron_nao_expira.sh:43-73` |
| codex_estado_evento | Ensaio temporário. `bin/tests/test_codex_estado_evento.sh:2-8` |
| pista_certifica | Docker simulado. `bin/tests/test_pista_certifica.sh:8-31` |
| deploy_reload_gracioso | Docker simulado. `bin/tests/test_deploy_reload_gracioso.sh:9-15` |
| raia_declarada_no_estado | Git temporário. `bin/tests/test_raia_declarada_no_estado.sh:39-55` |
| crons_sh_nao_passa_o_crontab_do_host | Crontab simulado. `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:45-67` |

A busca por dependências reais de `app/`, fora de `app/docs/`, revelou sete correções adicionais.

- `test_tentativa.sh`: de FABRICA para PISTA, porque varre código real de `bin/` e `app/`. (bin/tests/test_tentativa.sh:125-143)
- `test_mao_unica.sh`: de FABRICA para PISTA, porque copia código real dos juízes e da esteira. (bin/tests/test_mao_unica.sh:285-298)
- `test_wrapper2_lista_fechada.sh`: de FABRICA para PISTA, porque copia código do produto para o ensaio. (bin/tests/test_wrapper2_lista_fechada.sh:245-266)
- `test_recursos_sourced.sh`: de FABRICA para PISTA, porque varre `app/` real. (bin/tests/test_recursos_sourced.sh:26-35)
- `test_montagem_vem_do_arvore_do_push.sh`: de FABRICA para PISTA, porque consulta os arquivos estáticos reais. (bin/tests/test_montagem_vem_do_arvore_do_push.sh:92-98)
- `test_vigia_arvore_delega_no_relato.sh`: de FABRICA para PISTA, porque exige a existência de código em `app/core/`. (bin/tests/test_vigia_arvore_delega_no_relato.sh:25-35)
- `test_rm_com_guarda.sh`: de FABRICA para PISTA, porque consulta diretórios e metadados de `app/`. (bin/tests/test_rm_com_guarda.sh:176-191)

**As duas leituras aplicaram o critério de forma diferente.** A primeira colocou o censo na PISTA pela dependência de `app/core/`. A segunda conservou na FABRICA selos com essa mesma dependência. (bin/tests/test_censo_antes_da_vaga.sh:1368; bin/tests/test_mao_unica.sh:286; bin/tests/test_wrapper2_lista_fechada.sh:245)

## 5. Incidente de origem e data

Dez selos sorteados.

| Selo | Conferência |
|---|---|
| grep_q_sem_sigpipe | SIGPIPE, 08/11. Confirmado no cabeçalho. `bin/tests/test_grep_q_sem_sigpipe.sh:2-8` |
| hook_stop_vivo | Hook mudo, 28/09. Confirmado no cabeçalho. `bin/tests/test_hook_stop_vivo.sh:2-10` |
| crons_sh_nao_passa_o_crontab_do_host | Obra confirmada no cabeçalho. Data [nao verificado]. `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:2-5` |
| disco_estado | VIGIA-DISCO-V2, 26/11. Confirmado no cabeçalho. `bin/tests/test_disco_estado.sh:2-4` |
| atomicidade_da_porta | Dois erros 500, 22/10. Confirmado no cabeçalho. `bin/tests/test_atomicidade_da_porta.sh:2-12` |
| pista_admissao | Registro de criação em 19/12. Data do incidente [nao verificado]. `x_6_registro.md:526` |
| furo_encadeado_ao_cartorio | Finalidade confirmada. Incidente e data de origem [nao verificado]. `bin/tests/test_furo_encadeado_ao_cartorio.sh:2-12` |
| handoff_sessao | HIGIENE-DE-CONTEXTO, 01/10. Confirmado no cabeçalho. `bin/tests/test_handoff_sessao.sh:2-9` |
| hook_mensagem_em_toda_copia | HOOKMSG, 14/11. Confirmado no cabeçalho. `bin/tests/test_hook_mensagem_em_toda_copia.sh:2-10` |
| selo_proporcao | PROPORCAO-POR-RISCO, 11/11. Confirmado no cabeçalho. `bin/tests/test_selo_proporcao.sh:2-8` |

## 6. Contagem corrigida

Reconstituí exatamente a contagem original de x_5 usando a maior medida disponível de cada selo em 22/12. Apliquei as 12 mudanças pelo mesmo critério. (x_5_contagem.txt:2; x_2_tabela.md:5-152) [nao verificado]

| Lugar | Selos | Segundos medidos | Sem medida |
|---|---:|---:|---:|
| PISTA | 51 | 1.394 | 22 |
| FABRICA | 81 | 1.548 | 42 |
| MADRUGADA | 12 | 26 | 6 |
| MAQUINA | 4 | 87 | 0 |
| **Total** | **148** | **3.055** | **70** |

**MAQUINA fica com 1 minuto e 27 segundos medidos.** O tempo efetivo após a mudança permanece [nao verificado].

### AVISO AO RONALD

Quando abrir o passo 1, comece por provar os selos no ambiente de destino, garantindo a execução dos 14 casos hoje dispensados do `test_tentativa.sh`. Assim, o alívio preservará todas as provas obrigatórias. (x_4_bateria_verde.txt:2; bin/tests/test_tentativa.sh:301-309)

## 30/12 11:11 · sessao f938c2d8f049 · - · - · origem=Ronald (tmux)

**Item 4 — 15 sorteados, 2 classificados incorretamente.**

- `test_tentativa.sh: de FABRICA para PISTA, porque varre os leitores do registro em bin/ e app/ reais. (bin/tests/test_tentativa.sh:125-143)` Sem medida.
- `test_trava_a_vazia_le_a_pausa.sh: de FABRICA para MADRUGADA, porque consulta a pausa e o log atual do fabricante. (bin/tests/test_trava_a_vazia_le_a_pausa.sh:19-34; bin/trava_a_vazia.sh:21-48)` Sem medida.

Outros erros encontrados na busca por dependências de `app/`:

- `test_mao_unica.sh: de FABRICA para PISTA, porque copia o registro de juízes e esteira_vigia reais. (bin/tests/test_mao_unica.sh:285-298)` 46/53 s.
- `test_wrapper2_lista_fechada.sh: de FABRICA para PISTA, porque copia o mesmo código do produto para o ensaio. (bin/tests/test_wrapper2_lista_fechada.sh:245-266)` 71 s.
- `test_recursos_sourced.sh: de FABRICA para PISTA, porque varre bin/ e app/ reais. (bin/tests/test_recursos_sourced.sh:26-35)` 2 s.
- `test_montagem_vem_do_arvore_do_push.sh: de FABRICA para PISTA, porque consulta a presença dos arquivos estáticos no ambiente de ensaio. (bin/tests/test_montagem_vem_do_arvore_do_push.sh:92-98)` Sem medida.
- `test_vigia_arvore_delega_no_relato.sh: de FABRICA para PISTA, porque exige a existência de app/core/esteira_vigia.py. (bin/tests/test_vigia_arvore_delega_no_relato.sh:25-35)` Sem medida.

Os outros 13 sorteados podem permanecer na FABRICA:

| Selo | Evidência |
|---|---|
| rc_sem_colher_trava_vencida | Cópia, processo próprio. `bin/tests/test_rc_sem_colher_trava_vencida.sh:36-68` |
| disjuntor_agentes_em_fluxo | Ensaio temporário. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:23-35` |
| suite_pouso_na_pista | Aplicativos sintéticos. `bin/tests/test_suite_pouso_na_pista.sh:114-139` |
| codex_pergunta | Executor falso. `bin/tests/test_codex_pergunta.sh:2-16` |
| parei_estaciona_so_a_obra | RELATO e BACKLOG sintéticos. `bin/tests/test_parei_estaciona_so_a_obra.sh:13-26` |
| sondas_rollback | AST do instrumento. `bin/tests/test_sondas_rollback.sh:8-13` |
| selo_proporcao | Git sintético. `bin/tests/test_selo_proporcao.sh:12-34` |
| medicao_de_cron_nao_expira | Crontab e relógio simulados. `bin/tests/test_medicao_de_cron_nao_expira.sh:43-73` |
| codex_estado_evento | Ensaio sintético, unit transitória facultativa. `bin/tests/test_codex_estado_evento.sh:2-8` |
| pista_certifica | Docker simulado. `bin/tests/test_pista_certifica.sh:8-31` |
| deploy_reload_gracioso | Docker simulado. `bin/tests/test_deploy_reload_gracioso.sh:9-15` |
| raia_declarada_no_estado | Git temporário. `bin/tests/test_raia_declarada_no_estado.sh:39-55` |
| crons_sh_nao_passa_o_crontab_do_host | Crontab simulado. `bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:45-67` |

A aplicação do critério foi inconsistente. A primeira leitura considerou dependência real de `app/core/` como motivo de PISTA (`bin/tests/test_censo_antes_da_vaga.sh:1368`), mas a segunda conservou em FABRICA selos que copiam código desse mesmo diretório (`bin/tests/test_mao_unica.sh:286`, `bin/tests/test_wrapper2_lista_fechada.sh:245`).

## 30/12 11:10 · sessao a4f2c3c20bb0 · - · - · origem=Ronald (tmux)

Achados do item 3:

- `test_handoff_sessao.sh`: de PISTA para MADRUGADA, porque confere os hooks instalados e a raiz efetiva das montagens Git (bin/tests/test_handoff_sessao.sh:15–19,80–82,129–130).
- `test_commit_so_o_declarado.sh`: de FABRICA para MADRUGADA, porque confere o `pre-commit` efetivamente instalado (bin/tests/test_commit_so_o_declarado.sh:57–61).
- `test_vigia_logins.sh`: de FABRICA para MADRUGADA, porque chama o vigia que consulta logs recentes do container de produção (bin/tests/test_vigia_logins.sh:43–47; bin/vigia_logins.sh:45).

Outras correções pelo critério FABRICA:

- `test_rm_com_guarda.sh`: de FABRICA para PISTA, porque consulta metadados e diretórios de `app/` (bin/tests/test_rm_com_guarda.sh:176–191).
- `test_recursos_sourced.sh`: de FABRICA para PISTA, porque varre código em `app/` (bin/tests/test_recursos_sourced.sh:31).
- `test_montagem_vem_do_arvore_do_push.sh`: de FABRICA para PISTA, porque confere `app/staticfiles` (bin/tests/test_montagem_vem_do_arvore_do_push.sh:92–98).

O executor monta a candidata no caminho fixo da produção (bin/suite_impacto_host.sh:340–369). Portanto, esse caminho sozinho não demonstra dependência da produção.

`test_tentativa.sh` e `test_codex_estado_evento.sh` podem permanecer na FABRICA com barramento systemd de usuário disponível, pois exercitam serviços de ensaio (bin/tests/test_tentativa.sh:301–309; bin/tests/test_codex_estado_evento.sh:101–109).

O verde informado não comprova que `test_vigia_logins.sh` conseguiu acessar o log, dada a ocultação de `/run` pelo executor e a tolerância à falha na consulta (bin/suite_impacto_host.sh:241–243; bin/vigia_logins.sh:45).

## 30/12 11:10 · sessao 7b5e1d3e9041 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 3 | fila 2 | proximo: reduzir escopo e provar o alcance gravado do arquivo | onde: app/chamados/services/competencia_trancada.py:270

## 1. Os bloqueios

| Caso | Medida fornecida | Decisão |
|---|---:|---|
| B1 | 7 chamados | Bloqueia. |
| B2 | 310 disputas mistas abertas | Bloqueia. |
| B3 | 35 resgates por resposta | Fila. |
| B4 | 1 incompatibilidade restante no core e no processo avulso | Bloqueia. |

Fontes: `x_2_medida.txt:4-6`, `x_6_dois_elos.txt:7-18`.

**B1 — Real pela porta de produção.**

1. Chamado de outubro recebe pergunta de novembro pela disputa existente.
2. O juiz passa a considerar novembro como sua competência.
3. Arquivar novembro cala a pergunta antes da seleção definitiva.
4. O chamado volta a ser classificado em outubro e escapa do encerramento.

Mistura o alcance dos meses em silêncio. Dinheiro gravado errado [nao verificado]. `app/chamados/services/disputa_emissao.py:581`, `app/chamados/juizes.py:2694`, `app/chamados/services/competencia_trancada.py:265-278`.

**B2 — Real pela porta de produção.**

1. Uma disputa contém perguntas de novembro e dezembro.
2. Arquivar novembro cala a primeira pergunta.
3. Validar dezembro encerra a disputa por `veredito`.
4. Devolver novembro devolve a vitalidade da pergunta antiga, mas a disputa permanece fechada.
5. O aplicativo oferece a pergunta somente no histórico.

Há perda silenciosa da possibilidade de responder pelo aplicativo. Dinheiro errado [nao verificado]. `app/chamados/services/validacao.py:904`, `app/chamados/services/materializacao.py:2377`, `app/chamados/services/competencia_trancada.py:399`, `app/chamados/services/pergunta_no_app.py:127`.

**B3 — Real, mas fila.** O resgate libera a pergunta no C6. A tarefa do calendário ainda cala o dia inteiro. Existe a porta alternativa de validação pelo detalhe do chamado, quando a pergunta e a disputa satisfazem suas guardas. `app/chamados/juizes.py:1258`, `app/chamados/services/tarefa_do_dia.py:239,551`, `app/chamados/views.py:544-561`.

Os 35 resgates medidos são por resposta. Quantos sofreriam especificamente o B3 [nao verificado]. `x_2_medida.txt:6`.

## 2. A cura na origem

**Mesma classe literal, B1 e B2? Não.** B1 recalcula a competência. B2 perde o vínculo entre o arquivamento e uma disputa posteriormente encerrada por outra via. Ambos admitem a mesma cura. B3 pertence à leitura da tarefa do dia. `app/chamados/services/competencia_trancada.py:199,399`, `app/chamados/services/tarefa_do_dia.py:551`.

**DECIDIDO PELA LEI L-099 e ENTRADA-DE-OBRA (5): guardar o alcance do ato | contestavel.** `app/docs/LEIS.md:124`, `CLAUDE.md:277-283`.

Na própria `CompetenciaArquivada`, guardar:

- IDs dos chamados selecionados e seus dias de competência antes do silêncio.
- IDs das disputas e perguntas vivas alcançadas, inclusive as disputas mistas.
- O instante do ato, que já existe e identifica sua geração.

A confirmação grava o alcance junto do estado e da trilha. O encerramento e a devolução leem esse alcance. As portas existentes continuam conferindo vitalidade, motivo, permissões e tranca financeira. `app/chamados/models.py:41,473,1889,2379`, `app/chamados/services/competencia_trancada.py:265`.

Isso permite substituir ou apagar estes trechos acrescentados pelo diff:

| Arquivo | Trecho que perde a função |
|---|---|
| `competencia_trancada.py:194-205` | Seleção de devolução pelo mês recalculado. |
| `competencia_trancada.py:217-224` | Redescoberta das disputas depois do silêncio. |
| `competencia_trancada.py:274-278` | Nova varredura de travas depois da confirmação. A trava coletiva existente pode preceder a seleção. |
| `competencia_trancada.py:381-405` | Redescoberta de chamados e disputas para devolver. |
| `models.py:1887-1892` | Conferência do mês recalculado para autorizar o encerramento do arquivo. |

Referência da trava coletiva existente: `app/chamados/models.py:3339`.

## 3. Teto e redução de escopo

A obra alcança potencialmente 2.997 chamados de 411 pessoas. Os afetados distintos por B2 e os minutos por competência estão [nao verificado]. Os sete casos de B1, isoladamente, justificariam lista ao DP pelo limite da ENTRADA-DE-OBRA. A correção conjunta aproveita a obra mensal já autorizada. `x_2_medida.txt:2-5`, `CLAUDE.md:263-272`.

Com o teto cheio, **não aprovo acrescentar a cura integral ao diff atual**.

Reduzo uma função: o resgate individual específico do arquivo mensal fica para depois. Permanecem Arquivar mês, Devolver mês e o toque administrativo por dia. Os resgates individuais anteriores continuam pelas suas portas existentes. O dono perde temporariamente a possibilidade de devolver apenas um chamado do arquivo mensal. `app/chamados/juizes.py:1258,1270`, `app/chamados/views_arquivar.py:81-115`.

Estimativa de linhas da revisão, descontando somente trechos introduzidos pelo diff. Contagem efetiva [nao verificado].

| Produto | Entram | Saem |
|---|---:|---:|
| `competencia_trancada.py` | 42 | 42 |
| `models.py` | 9 | 15 |
| Migration `0066` | 1 | 0 |
| `juizes.py` | 12 | 25 |
| `fechamento.py` | 4 | 10 |
| Comando de encerramento | 3 | 1 |
| `views_arquivar.py` | 5 | 15 |
| `carga_pergunta_viva.py` | 2 | 4 |
| `raiox.py` | 1 | 1 |
| **Total** | **79** | **113** |

Estimativa de produto final: **366/400**. [nao verificado].

| Testes | Entram | Saem | [nao verificado]
|---|---:|---:|
| `test_arquivo_competencia.py` | 39 | 43 |
| `test_o44_tranca_nao_barra_o_toque.py` | 2 | 2 |
| `test_o169_cluster_encerrado_sem_lastro.py` | 1 | 0 |
| **Total** | **42** | **45** |

Estimativa de testes final: **497/500**. [nao verificado]. [nao verificado]

As economias de teste vêm da retirada da funcionalidade de resgate mensal individual. As provas das funcionalidades mantidas permanecem exigidas. `app/chamados/tests/test_arquivo_competencia.py:150-190`, `CLAUDE.md:277-283`.

## 4. B4 — Os dois elos

**Mover somente `fechamento.py` para B não fecha.** O elo A já chama `periodo_trancado(com_arquivo=True)`. Durante o intervalo entre os elos, a versão anterior de `fechamento.py` recusaria esse argumento. `app/chamados/juizes.py:1229`, `x_5_produto.diff`, hunk de `fechamento.py:1849`.

A menor alteração é conservar `fechamento.py` em A, expondo sua seleção financeira existente para o C20 combinar com o arquivo dentro de `juizes.py`. Assim desaparece a importação de `CompetenciaArquivada` pelo serviço financeiro. `app/ponto/services/fechamento.py:1854-1864`.

Além disso:

- Mover `cluster_espurio.py` e seu selo de rótulos para A, junto do catálogo do motor. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:236`.
- Dividir a atualização da allowlist de O44 conforme os leitores que entram em cada elo. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:467`.
- As telas de B entram após a disponibilidade da rota. `app/templates/chamados/partials/_busca_arquivados.html:9`.
- Conferir a saída dos processos antigos antes de publicar B. O HUP deixa sobreviver comandos avulsos. `bin/deploy.sh:302-307`.

A divisão corrigida precisa repetir a sonda x_6. Resultado de zero quebras [nao verificado].

## 5. As quatro filas do laudo

| Fila | Destino | Motivo |
|---|---|---|
| F1 — Transferência | Junto | A devolução encontra os IDs originalmente arquivados. `competencia_trancada.py:381`. |
| F2 — Corrida entre gerações | Junto | O processo confere o instante do ato que recebeu. `models.py:1889`. |
| F3 — Motivo sob trava | Junto | A devolução confere novamente o fechamento e a vitalidade. `competencia_trancada.py:402`. |
| F4 — Palavras da tela | BACKLOG | A contagem pode aproveitar o alcance efetivamente devolvível. A revisão dos rótulos fica em fila. `views_arquivar.py:283`, `_busca_arquivados.html:58`. |

Segunda linha de BACKLOG: **B3 — Resgate individual do arquivo mensal e oferta de validação no calendário**, com a prova pela tarefa do dia. `app/chamados/services/tarefa_do_dia.py:239`.

## 6. Contrato do construtor

### Vermelhos primeiro

Em `app/chamados/tests/test_arquivo_competencia.py`, reutilizar os cenários existentes e acrescentar as seguintes provas pelas portas reais. Nomes propostos [nao verificado].

| Teste | Defeito plantado que deve pegar | [nao verificado]
|---|---|
| `test_RED_mes_do_chamado_guardado_antes_do_silencio` | Recalcular o mês depois de calar e deixar escapar o chamado. |
| `test_RED_devolver_disputa_mista_fechada_por_veredito` | Devolver somente disputas com motivo `competencia_arquivo`. Validar dezembro e conferir novembro pendente no app após a devolução. |
| `test_RED_devolver_apos_transferencia` | Filtrar os IDs guardados exclusivamente pela empresa atual. |
| `test_RED_processo_de_geracao_anterior_recusa` | Aceitar o processo da primeira arquivação durante a segunda. |
| `test_RED_devolver_reconfere_motivo` | Reabrir disputa encerrada deliberadamente pelo administrador enquanto aguardava a trava. |
| `test_RED_resgate_mensal_individual_recusado` | Permitir resgate parcial do arquivo mensal enquanto essa funcionalidade estiver fora do escopo. |

Reaproveitar os testes de exceções, ciclos, crédito da resposta, processo grande e devolução já presentes em `app/chamados/tests/test_arquivo_competencia.py:114,175,212,280,400`.

### Construção

- **`models.py` e migration `0066`:** guardar o alcance na tabela já criada. Conferir geração e pertinência na porta de encerramento. `app/chamados/models.py:41,1889`.
- **`competencia_trancada.py`:** selecionar sob trava antes do silêncio. Confirmar estado, alcance e trilha juntos. Encerrar pela lista guardada. Devolver os IDs dessa lista, preservando outros motivos de fechamento e a tranca financeira. Manter o caso de devolução posterior à reabertura financeira. `app/chamados/services/competencia_trancada.py:244,265,369`.
- **`juizes.py`:** reconhecer o chamado já alcançado pelo arquivo usando seu dia guardado. Manter o juiz de competência para os nascimentos novos. Retirar a exceção específica do resgate individual mensal. `app/chamados/juizes.py:1250-1262,2704`.
- **`fechamento.py`:** manter a fonte financeira e corrigir a dependência entre os elos. `app/ponto/services/fechamento.py:1849`.
- **Comando:** receber e conferir a geração do arquivamento. Preservar o comando financeiro usado para os 166 autorizados, com lista guardada antes. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:14`, `x_3_aval.txt:1`.
- **`views_arquivar.py`, `carga_pergunta_viva.py`, `raiox.py`:** ajustar os leitores à redução do resgate individual. Preservar a prévia, os meses protegidos, as perguntas de conversa e as permissões. `app/chamados/views_arquivar.py:247`, `app/chamados/services/carga_pergunta_viva.py:89`, `app/chamados/services/raiox.py:168`.
- **Catálogo, contador, portas, rotas e templates:** publicar na ordem dos elos corrigidos. `app/chamados/catalogo/motor.py:93`, `app/ponto/services/cluster_espurio.py:145`, `app/core/portas.py:251`, `app/chamados/urls.py:44`.

**Pronto:** B1 e B2 pelas portas reais, financeiro preservado, segunda passagem sem residual, teto respeitado, selos antigos verdes e sonda dos dois elos sem quebra. `app/chamados/tests/test_arquivo_competencia.py:192,239,280`, `CLAUDE.md:175-178`.

A execução, os mutantes, a contagem final de linhas e a comparação financeira estão [nao verificado]. A decisão foi feita em leitura da cópia e dos anexos fornecidos.

## 30/12 11:09 · sessao 86f744c98d29 · - · - · origem=Ronald (tmux)

**Item 2 — os 11 lugares estão coerentes com as dependências.**

| Selo | Lugar | Fato vivo consultado |
|---|---|---|
| `test_cpuset_de_teste.sh` | MAQUINA | Contêineres ativos e seus cpusets, diretamente ou por fotografia. `:48-76` |
| `test_ensaio_fora_do_postgres_de_prod.sh` | MAQUINA | Catálogo de bancos do PostgreSQL de produção. `:34-52` |
| `test_import_tardio_contra_o_ar.sh` | MAQUINA | Commit registrado no `deploy.stamp`. `bin/import_tardio_contra_o_ar.py:45-55` |
| `test_publicacao_sem_nome.sh` | MAQUINA | Nomes atuais do banco e documentos públicos rastreados. `:30-79` |
| `test_baixa_diferida_host.sh` | MADRUGADA | Pacotes existentes na `.esteira`. `:47-63` |
| `test_cortes_registrados.sh` | MADRUGADA | Cortes registrados, idade e pausa local. `:11-69` |
| `test_deck_tamanho.sh` | MADRUGADA | Deck externo e histórico Git. `:15-45` |
| `test_fabricante_seco.sh` | MADRUGADA | Crontab instalado e agenda renderizada. `:233-256` |
| `test_hook_mensagem_em_toda_copia.sh` | MADRUGADA | Worktrees e hooks efetivamente instalados. `:28-53`, `:95-102` |
| `test_hook_nao_e_copia.sh` | MADRUGADA | Arquivo efetivo do hook pre-push. `:28-55` | [nao verificado]
| `test_hook_stop_vivo.sh` | MADRUGADA | Configuração instalada, decisão do hook e data da trilha. `:21-74` |

O estado atual das dependências permanece [nao verificado]. Os caminhos abreviados na tabela referem-se aos respectivos arquivos em `bin/tests/`.

## 30/12 11:05 · sessao 7d22b55ab65d · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: verde | arquivos 74 | PISTA 22 | FABRICA 51 | MADRUGADA 0 | MAQUINA 1 | sem medida 40 | onde: tabela [nao verificado]

Os arquivos citados na tabela ficam em `bin/tests/`. As referências a `x_2_registro.md` correspondem às linhas do anexo enviado no chat. As curas da coluna g são propostas cuja capacidade de aposentar o selo ainda é [nao verificado].

arquivo | a) defeito e origem | b) o que lê | c) protege | d) tempo | e) vermelhos | f) onde | g) cura na origem
--- | --- | --- | --- | --- | --- | --- | ---
test_interrompidas_estado.sh | Obra interrompida permanece esquecida. O261, L-119. | ARQUIVO — BACKLOG e contador (test_interrompidas_estado.sh:2-14) | FABRICA | 2 s (22/12 09:48) | sem registro (x_2_registro.md:3-7) | FABRICA | Retomada automática vinculada ao encerramento da obra interruptora.
test_inventario_gerador.sh | Divergência na geração e retenção do inventário. GRADE-FONTE-EM-DADOS. | ARQUIVO — JSON, histórico sintético (test_inventario_gerador.sh:2-9) | FABRICA | 25 s (22/12 09:48), 24 s (22/12 11:23) | sem registro (x_2_registro.md:8-12) | FABRICA | Inventário e apresentação gerados integralmente da mesma fonte.
test_inventario_pessoal_no_commit.sh | Colunas pessoais sem inventário cegaram o portão do deploy em 01/10. | DOCKER — modelos Django e regras de máscara (test_inventario_pessoal_no_commit.sh:4-35) | SUBIDA | sem medida | vermelho sem motivo escrito (26/12, x_2_registro.md:13-18) | PISTA | Classificação obrigatória de dado pessoal na própria declaração do campo. [nao verificado]
test_juiz_novo_tem_corte.sh | Autoridade concorrente nasceu sem corte em 24/09, divergindo em 650 batidas. | ARQUIVO — juizes.py, CORTES e base histórica (test_juiz_novo_tem_corte.sh:2-38) | PRODUTO | sem medida | sem registro (x_2_registro.md:19-23) | PISTA | Registro de autoridade nova condicionado ao corte correspondente.
test_labels_fonte_unica.sh | Aplicativo omitido da suite deixou defeito invisível por 58 minutos em 24/09. | ARQUIVO — aplicativos, testes e chamadas da suite (test_labels_fonte_unica.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:24-28) | PISTA | Descoberta automática dos aplicativos testáveis por uma única porta. [nao verificado]
test_lei_akita.sh | Violações das regras estruturais da LEI-AKITA, instituída em 23/09. | ARQUIVO — CLAUDE.md, código do produto e Git (test_lei_akita.sh:2-14) | PRODUTO | 132 s (22/12 09:48), 134 s (22/12 11:23) | sem registro (x_2_registro.md:29-33) | PISTA | nenhuma
test_lei_protege_sitio.sh | Alteração de função protegida sem citar sua lei. Tentativa de apagar minutos realizados em 04/10. | ARQUIVO — LEIS.md, diff e commits (test_lei_protege_sitio.sh:8-14,180) | PRODUTO | 2 s (22/12 11:25) | sem registro (x_2_registro.md:34-38) | PISTA | Autorização da alteração vinculada à declaração do sítio protegido. [nao verificado]
test_leis_indice.sh | Corte sem classificação no índice das leis. LEIS-INDICE de 25/09. | ARQUIVO — CORTES.json e LEIS.md (test_leis_indice.sh:2-14) | FABRICA | sem medida | vermelho sem motivo escrito (21/12 e 22/12, x_2_registro.md:39-46; demais datas [nao verificado]) | FABRICA | Gerar índice e classificação dos cortes da mesma fonte estruturada.
test_leitor_dia_estado.sh | Contador omite leitores com derivação própria do dia. PROGRAMA-CELULA-E-O-DIA. | ARQUIVO — código Python e medidor AST (test_leitor_dia_estado.sh:2-12) | PRODUTO | 2 s (22/12 09:50), 2 s (22/12 11:25) | sem registro (x_2_registro.md:47-51) | PISTA | Todos os leitores consumirem exclusivamente o dia decidido pelo juiz.
test_leitores_de_chave.sh | Inventário incompleto de acessos às chaves de ata e DNA. TIPO-NA-FONTE. | ARQUIVO — AST do código Python (test_leitores_de_chave.sh:2-14) | PRODUTO | 140 s (22/12 09:50), 142 s (22/12 11:25) | sem registro (x_2_registro.md:52-56) | PISTA | Acessores tipados obrigatórios para todas as chaves.
test_mao_unica.sh | Classificação incorreta de concorrência entre obras. CUSTO-DE-COORDENACAO-F1. | ARQUIVO — juiz de caminhos, diff e repositório de ensaio (test_mao_unica.sh:2-14) | FABRICA | 46 s (22/12 09:53), 53 s (22/12 11:28) | sem registro (x_2_registro.md:57-61) | FABRICA | nenhuma
test_mapa_juizes.sh | Juiz declarado sem entrada no mapa. LEIS-INDICE de 25/09. | ARQUIVO — juizes.py e MAPA-JUIZES.md (test_mapa_juizes.sh:2-14) | PRODUTO | sem medida | sem registro (x_2_registro.md:62-66) | PISTA | Mapa gerado diretamente do registro de juízes.
test_medicao_de_cron_nao_expira.sh | Medida da sombra desaparecia e podia ressuscitar colisão O107. O112. | ARQUIVO — medidas, placar e crontab simulados (test_medicao_de_cron_nao_expira.sh:2,42-73) | FABRICA | sem medida | sem registro (x_2_registro.md:67-71) | FABRICA | Conservar medida válida até mudança efetiva do comando medido.
test_montagem_vem_do_arvore_do_push.sh | Montagem incompleta derrubou smokes e deixou 2,1 GB de cópias em 03/10. | ARQUIVO — scripts, montagem declarada e staticfiles (test_montagem_vem_do_arvore_do_push.sh:2-14,92-124) | SUBIDA | sem medida | vermelho sem motivo escrito (21/12 e 24/12, x_2_registro.md:72-78) | FABRICA | Pacote fechado com arquivos estáticos e áreas temporárias próprias.
test_nome_numa_varredura.sh | Raspagem repetida ou incompleta de nomes. PUBLICADOR-NUMA-PASSADA. | ARQUIVO — módulo de raspagem e textos sintéticos (test_nome_numa_varredura.sh:11,29-94) | FABRICA | sem medida | sem registro (x_2_registro.md:79-83) | FABRICA | nenhuma [nao verificado]
test_orcamento_contexto.sh | Gatilhos e contagem incorretos de contexto. ORCAMENTO-DE-CONTEXTO. | ARQUIVO — transcript de ensaio, contadores e hooks (test_orcamento_contexto.sh:2-14) | FABRICA | 39 s (22/12 09:54), 39 s (22/12 11:29) | sem registro (x_2_registro.md:84-88) | FABRICA | nenhuma
test_painel_e_do_code.sh | ESTADO confundiu painel do Code com Codex em 29/10. | ARQUIVO — gerador e tmux simulado (test_painel_e_do_code.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:89-93) | FABRICA | Identificação inequívoca da sessão por identificador próprio.
test_papel_prazo_nao_deriva.sh | Cron renomeado para prazo conservava derivação própria. L-101, O221. | ARQUIVO — crons.py, autoridade e código dos leitores (test_papel_prazo_nao_deriva.sh:2-23) | PRODUTO | sem medida | sem registro (x_2_registro.md:94-98) | PISTA | Cron de prazo receber exclusivamente prazo decidido pela autoridade.
test_parei_estaciona_so_a_obra.sh | Parada individual pode paralisar toda a fábrica. DUAS-PARADAS. | ARQUIVO — hooks e RELATO de ensaio (test_parei_estaciona_so_a_obra.sh:2-14) | FABRICA | 2 s (22/12 09:54), 2 s (22/12 11:29) | sem registro (x_2_registro.md:99-103) | FABRICA | Estado de paralisação individualizado por obra na fonte.
test_pista_admissao.sh | Erros na admissão, exclusão e concorrência das pistas. PISTA-PESO. | MAQUINA — processos de ensaio em `/proc`, infraestrutura simulada (test_pista_admissao.sh:2,247-258) | FABRICA | sem medida | vermelho sem motivo escrito (23/12, x_2_registro.md:104-109) | FABRICA | nenhuma
test_pista_certifica.sh | Aceite de suite com ambiente ou execução incompatíveis. SIMPLIFICA-V3. | ARQUIVO — recibos, logs sintéticos e Docker simulado (test_pista_certifica.sh:2-14) | SUBIDA | 4 s (22/12 09:54), 4 s (22/12 11:29) | sem registro (x_2_registro.md:110-114) | FABRICA | Certificação vinculada ao identificador imutável do pacote ensaiado. [nao verificado]
test_placar_conta_o_retido_do_lastro.sh | Quatro chamados retidos sumiram do total em 05/11. | ARQUIVO — formato do comando, placar e Docker simulado (test_placar_conta_o_retido_do_lastro.sh:2-16) | FABRICA | sem medida | sem registro (x_2_registro.md:115-119) | PISTA | Comando emitir total estruturado diretamente ao placar.
test_placar_grade.sh | Placar diverge da grade e dos recibos. PLACAR-DA-GRADE. | ARQUIVO — GRADE-MESTRA.json e publicador (test_placar_grade.sh:2-14) | FABRICA | 2 s (22/12 09:54), 2 s (22/12 11:29) | sem registro (x_2_registro.md:120-124) | FABRICA | Placar publicado exclusivamente como projeção do JSON. [nao verificado]
test_placar_nao_afirma_fora_do_ar.sh | O130 permaneceu declarada fora do ar cinco dias após pousar. | ARQUIVO — placar e ancestralidade Git (test_placar_nao_afirma_fora_do_ar.sh:2-14,29) | FABRICA | sem medida | sem registro (x_2_registro.md:125-129) | PISTA | Gerar situação de entrega do recibo efetivo de publicação.
test_pos_push_fecha_o_topo.sh | Derivado do topo desatualizado após push. O112. | ARQUIVO — scripts de push, pós-push e TICKETS (test_pos_push_fecha_o_topo.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:130-134) | FABRICA | Atualização do derivado na mesma transação lógica do push. [nao verificado]
test_prepush_testa_o_commit.sh | Suite testava árvore de trabalho diferente do commit e podia liberar código não ensaiado. O56. | DOCKER — commit extraído, montagem e staticfiles (test_prepush_testa_o_commit.sh:2-8,104-125) | SUBIDA | sem medida | sem registro (x_2_registro.md:135-139) | PISTA | Ensaiar e publicar o mesmo pacote imutável. [nao verificado]
test_prepush_veredito_e_o_rc.sh | Filtro de saída confundiu veredito e ocultou causa da recusa em 25/09. | ARQUIVO — script e resultados de processos simulados (test_prepush_veredito_e_o_rc.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:140-144) | FABRICA | Veredito estruturado emitido pelo executor da suite. [nao verificado]
test_prompt_virou_item.sh | Cinco ordens registradas como recebidas não existiam no BACKLOG. ESTEIRA-SECA. | ARQUIVO — PROMPTS.md e BACKLOG (test_prompt_virou_item.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:145-149) | FABRICA | Recebimento criar diretamente item identificado na fila.
test_publicacao_sem_nome.sh | Nomes pessoais chegaram ao repositório público em 26/09 e 16/10. | BANCO — lista atual de nomes e arquivos rastreados no repositório público (test_publicacao_sem_nome.sh:23-44,66-79) | FABRICA | 4 s (22/12 09:54), 4 s (22/12 11:29) | sem registro (x_2_registro.md:150-154) | MAQUINA | Publicação exclusivamente por uma porta de raspagem obrigatória, antes de disponibilizar qualquer documento.
test_raia_declarada_no_estado.sh | ESTADO omitia raias ou confundia declaração com existência de processo. RAIAS-ANDAM-JA. | ARQUIVO — declarações, gerador e worktree de ensaio (test_raia_declarada_no_estado.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:155-159) | FABRICA | Gerar ESTADO diretamente do registro único de raias.
test_raias_viva.sh | Bloco de raias ausente ou desatualizado ao mover ordem viva. ACORDA. | ARQUIVO — BACKLOG atual, ponteiro e HEAD (test_raias_viva.sh:2-17,65-84) | FABRICA | sem medida | vermelho sem motivo escrito (22/12, x_2_registro.md:160-166) | FABRICA | Ponteiro e raias mantidos numa única estrutura atualizada conjuntamente.
test_rc_sem_colher.sh | Resultado órfão não acorda a espera ou desaparece da lista. V6-LISTA-ORFAS. | MAQUINA — processos de ensaio, logs e RELATO sintéticos (test_rc_sem_colher.sh:2-14,810,1616) | FABRICA | 207 s (22/12 09:54), 207 s (22/12 11:30) | sem registro (x_2_registro.md:167-171) | FABRICA | Resultado entregue por fila persistente com confirmação explícita de colheita.
test_rc_sem_colher_trava_vencida.sh | Trava vencida não reconhecida como obra parada. TRAVA-VENCIDA. | MAQUINA — processo de ensaio e arquivos temporários (test_rc_sem_colher_trava_vencida.sh:2-3,140-146) | FABRICA | 2 s (22/12 11:33) | sem registro (x_2_registro.md:172-176) | FABRICA | Trava vinculada ao ciclo de vida do trabalho e sua validade.
test_recursos_sourced.sh | Suite disputava CPU com clientes em produção antes de 22/09. | ARQUIVO — recursos.sh e chamadas de containers (test_recursos_sourced.sh:2-14) | SUBIDA | 2 s (22/12 09:58) | sem registro (x_2_registro.md:177-181) | FABRICA | Separação física entre máquinas de produção e testes. [nao verificado]
test_recusa_estado.sh | Recusas do Resolver dia invisíveis ou mal contadas. BO-RESOLVER-DIA-MUDO. | ARQUIVO — leitor, gerador e log sintético (test_recusa_estado.sh:2-9) | PRODUTO | 18 s (22/12 09:58), 21 s (22/12 11:33) | sem registro (x_2_registro.md:182-186) | PISTA | Evento estruturado de recusa consumido diretamente pelo contador.
test_regua_tickets_padrao_de_fatia.sh | Literais entre colchetes barraram push indevidamente em 25/11. | ARQUIVO — régua e repositório descartável (test_regua_tickets_padrao_de_fatia.sh:2-11) | FABRICA | sem medida | sem registro (x_2_registro.md:187-191) | FABRICA | Identificador de fatia em campo estruturado do commit. [nao verificado]
test_relato_afirma_com_prova.sh | RELATO afirmou aplicação em 17 colaboradores sem executar o recálculo. 26/09. | ARQUIVO — checador e textos de ensaio (test_relato_afirma_com_prova.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:192-196) | FABRICA | Publicar atos executados exclusivamente a partir de recibos de execução.
test_relato_guarda_pedido_de_patch.sh | Arquivamento levou contratos de pedidos ainda abertos em 02/10 e 05/10. | ARQUIVO — RELATO e testes que o consultam (test_relato_guarda_pedido_de_patch.sh:2-17) | FABRICA | 43 s (22/12 09:58), 40 s (22/12 11:33) | sem registro (x_2_registro.md:197-201) | PISTA | Contratos de pedidos abertos armazenados separadamente do relato histórico. [nao verificado]
test_relato_prova_no_stop.sh | Afirmação de publicação sem prova passou pelo Stop em 24/10. | ARQUIVO — hook e RELATO sintético (test_relato_prova_no_stop.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:202-206) | FABRICA | Afirmações de publicação geradas pelos recibos correspondentes. [nao verificado]
test_relato_publica_claude_md.sh | Publicação incompleta da lei da fábrica. CLAUDE-MD-NO-RELATO. | ARQUIVO — relato.sh e raspador (test_relato_publica_claude_md.sh:2-14) | FABRICA | sem medida | sem registro (x_2_registro.md:207-211) | FABRICA | Manifesto único de documentos a publicar e raspar.
test_reversao_o263.sh | Reversão com fotografia, escopo ou restauração incorretos. INTERVALO-PRE-ASSINALADO-CONTRATO. | ARQUIVO — instrumentos e modelos Django simulados (test_reversao_o263.sh:2-3,221-307) | PRODUTO | sem medida | sem registro (x_2_registro.md:212-216) | PISTA | nenhuma
test_rito.sh | Ritos podem perder resultados, executar portas indevidas ou abrir trabalho sem cópia. CUSTO-DE-COORDENACAO-TURNOS. | ARQUIVO — rito.py e ensaios temporários (test_rito.sh:90-129,162-214) | FABRICA | sem medida | sem registro (x_2_registro.md:217-221) | FABRICA | nenhuma
test_rm_com_guarda.sh | Remoção recursiva com variável desprotegida e limpeza incorreta de montagens. RMDIR-COM-GUARDA. | ARQUIVO — scripts e montagens sintéticas (test_rm_com_guarda.sh:2-14) | FABRICA | 90 s (22/12 09:59), 90 s (22/12 11:34) | vermelho sem motivo escrito (22/12 e 26/12, x_2_registro.md:222-229; demais datas [nao verificado]) | FABRICA | Ciclo de vida das cópias administrado por uma única porta de limpeza.
test_segredo_fora_do_argv.sh | Credencial apareceu em transcript de chat em 25/09. | ARQUIVO — comandos de bin/, CLAUDE.md e skills (test_segredo_fora_do_argv.sh:2-14,32-34) | FABRICA | sem medida | sem registro (x_2_registro.md:230-234) | FABRICA | Injeção de credenciais exclusivamente pelo executor responsável.
test_selo_espera_processo_morde.sh | Comentário disparava selo e parava esteira em 25/09. PRONTA-QUE-NAO-POUSA. | ARQUIVO — selo, scripts e censo_codigo.py (test_selo_espera_processo_morde.sh:2-19) | FABRICA | 2 s (22/12 10:00) | sem registro (x_2_registro.md:235-239) | PISTA | Espera por resultados oferecida por uma única porta obrigatória.
test_selo_nao_nasce_vazio.sh | Arquivo de teste rastreado vazio por três meses. O97 e resync de 30/06. | ARQUIVO — testes rastreados pelo Git (test_selo_nao_nasce_vazio.sh:2-19) | FABRICA | 4 s (22/12 10:00) | sem registro (x_2_registro.md:240-244) | PISTA | Aceite de novo módulo de teste condicionado à execução de seus casos. [nao verificado]
test_selo_proporcao.sh | Alteração de risco classificada indevidamente como B. PROPORCAO-POR-RISCO. | ARQUIVO — diffs sintéticos e regras de classificação (test_selo_proporcao.sh:2-8,39-43) | FABRICA | 8 s (22/12 10:01) | sem registro (x_2_registro.md:245-249) | FABRICA | nenhuma
test_sem_arquivo_de_mount.sh | Docker criou arquivo fantasma que entrou no Git em 28/09. | ARQUIVO — tamanho e proprietário dos arquivos na pasta de trabalho (test_sem_arquivo_de_mount.sh:2-16,23-26) | FABRICA | sem medida | sem registro (x_2_registro.md:250-254) | PISTA | Montagens exclusivamente sobre cópias descartáveis fora da árvore versionada.
test_smoke_lancadores.sh | Lançamento ou encerramento incorreto de smoke. SMOKE-CHROMIUM-ENCERRA-0. | ARQUIVO — lançadores e esteira_vigia.py com processos simulados (test_smoke_lancadores.sh:16-62) | FABRICA | sem medida | sem registro (x_2_registro.md:255-259) | PISTA | Lançamento e encerramento pelo mesmo gerenciador de execução.
test_sombra_bloco_falhou_rc.sh | Resultado de bloco da sombra diverge do retorno e carimbo. CRON-NAO-CABE-SOMBRA-87-MIN. | ARQUIVO — sombra.sh, comandos e carimbos de ensaio (test_sombra_bloco_falhou_rc.sh:2,60-85) | SUBIDA | sem medida | sem registro (x_2_registro.md:260-264) | FABRICA | Carimbo produzido pelo resultado efetivo do bloco.
test_sombra_captura_teste.sh | Máscara perde identidade de colaborador de teste antes da captura. INTERVALO-PRE-ASSINALADO-CONTRATO. | ARQUIVO — sombra.sh e sombra_cobertura.py (test_sombra_captura_teste.sh:14-16,67-97) | FABRICA | sem medida | sem registro (x_2_registro.md:265-269) | PISTA | Identificação de registros de teste independente dos campos mascarados. [nao verificado]
test_sombra_guarda_num_sitio.sh | Guarda da sombra duplicada durante abertura da porta de execução em 10/10. | ARQUIVO — código de sombra.sh (test_sombra_guarda_num_sitio.sh:2-19) | SUBIDA | sem medida | sem registro (x_2_registro.md:270-274) | FABRICA | Banco de ensaio inacessível pelas credenciais e conexões de produção.
test_sombra_texto_todo.sh | Texto pessoal livre chega legível à cópia de testes. Obra de 29/12. | ARQUIVO — regras de máscara e textos sintéticos (test_sombra_texto_todo.sh:12-57) | FABRICA | sem medida | sem registro (x_2_registro.md:275-279) | FABRICA | Tratamento obrigatório de texto pessoal pela classificação do campo na fonte. [nao verificado]
test_sondas_rollback.sh | Sonda de leitura pode gravar dados. SONDA-PARA-O-RONALD. | ARQUIVO — envelope transacional e script de sondas (test_sondas_rollback.sh:2-12) | PRODUTO | sem medida | sem registro (x_2_registro.md:280-284) | FABRICA | Sondas executadas com conexão de banco estritamente somente leitura.
test_suite_impacto.sh | Seleção omite testes afetados ou aceita recorte quando exige inteira. SUITE-POR-IMPACTO. | ARQUIVO — mapa e repositórios de ensaio (test_suite_impacto.sh:4; test_suite_impacto.py:797-855) | FABRICA | 16 s (22/12 10:01) | sem registro (x_2_registro.md:285-289) | FABRICA | nenhuma [nao verificado]
test_suite_impacto_host_mundo.sh | Selos de host escapam do isolamento ou ensaiam árvore errada. SELOS-LENTOS-CENSO-300. | ARQUIVO — Git, configuração da sombra, isolamento e Docker simulado (test_suite_impacto_host_mundo.sh:2-8,169-172) | FABRICA | 2 s (22/12 10:01) | sem registro (x_2_registro.md:290-294) | PISTA | Executor isolado receber exclusivamente pacote identificado e seus insumos.
test_suite_motivo.sh | Suite inteira sem motivo válido causa fila e disputa. TRAVA-MENOS-FILA-COM-SELO. | ARQUIVO — suite real, trava e régua simuladas (test_suite_motivo.sh:2-10) | FABRICA | 96 s (22/12 10:01) | FORMA 17/12, fora da lista com zero vermelhos vivos; vermelho sem motivo escrito 19/12 (x_2_registro.md:295-302) | FABRICA | Solicitação de suite criada com finalidade obrigatória e estruturada. [nao verificado]
test_suite_pista_c16.sh | Rota aceita pode devolver retorno errado ou cair indevidamente na VM. PISTA3-NA-ESTEIRA c16. | ARQUIVO — instrumentos copiados, relógio fixo e efeitos simulados (test_suite_pista_c16.sh:2-14) | FABRICA | 22 s (22/12 10:03) | sem registro (x_2_registro.md:303-307) | FABRICA | Roteamento e resultados gove

[truncado em 20000 de 27289 caracteres]

## 30/12 11:05 · sessao db92e6643bb8 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: verde | arquivos 74 | PISTA 23 | FABRICA 41 | MADRUGADA 7 | MAQUINA 3 | sem medida 30 | onde: tabela [nao verificado]

```text
arquivo | a) defeito e origem | b) o que le | c) protege | d) tempo | e) vermelhos | f) onde | g) cura na origem

bin/tests/test_achado_por.sh:2 | Commit de cura sem autoria do achado. QUEM-ACHA-O-BUG, 26/10 | ARQUIVO (git) | FABRICA | sem medida | vermelho sem motivo escrito 18/12 e 19/12 (x_2_registro.md:3) | PISTA | Gerar o trailer na porta unica de registro da cura.
bin/tests/test_acorda.sh:2 | Coordenacao que nao acorda a obra. ACORDA FATIA 2 | ARQUIVO (raiz sintetica) | FABRICA | 59/57 s (22/12) | sem registro (x_2_registro.md:10) | FABRICA | Orquestrador unico com transicoes e retomadas garantidas.
bin/tests/test_agente_no_modelo.sh:3,482 | Agente aberto com papel, modelo ou escopo indevido. AGENTE-NO-MODELO | ARQUIVO | FABRICA | 18/21 s (22/12) | sem registro (x_2_registro.md:15) | PISTA | Admissao por uma unica porta com papel e escopo tipados.
bin/tests/test_apagar_residuo_tudo_ou_nada.sh:2 | Limpeza parcial fez quatro residuos mudarem de classe em 01/10 | ARQUIVO (pacotes e git sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:20) | FABRICA | Retirada atomica do pacote e classificacao independente dos arquivos internos.
bin/tests/test_artefato_de_estado.sh:2,21 | Carimbo obsoleto tomado como prova boa. O3, cinco casos em 22/09 | ARQUIVO (censo e leitores) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:25) | PISTA | Estado tipado, com dono, validade e leitor unico obrigatorio.
bin/tests/test_atomicidade_da_porta.sh:2 | Select_for_update sem transacao. Dois erros 500 na porta HE, 22/10 | ARQUIVO (AST) | PRODUTO | 8/10 s (22/12) | vermelho sem motivo escrito 28/12 (x_2_registro.md:30) | PISTA | Toda escrita passar por porta transacional obrigatoria.
bin/tests/test_avais_na_mesa.sh:2,44 | Aval aberto sem frase pronta ou estado valido. AVAIS NA MESA | ARQUIVO (JSON e Markdown) | FABRICA | sem medida | sem registro (x_2_registro.md:38) | FABRICA | Registro tipado de aval que exija frase e estado na criacao.
bin/tests/test_b3_solta_sozinho.sh:2,2201 | B3 continua travado depois da cura. B3-POR-EFEITO | ARQUIVO (raiz sintetica) | FABRICA | 92/98 s (22/12) | FORMA 17/12 (fora da lista); vermelho sem motivo escrito 17–18/12; PRAZO 19 e 21/12 (x_2_registro.md:43) | PISTA | Maquina de estados unica para reprovacao, cura e rearme.
bin/tests/test_backup_recusa_lista_vazia.sh:2,27 | Copia termina verde sem cliente ou sem arquivo. DOIS-SIMS, 29/12 | ARQUIVO (Docker e banco simulados) | PRODUTO | sem medida | sem registro (x_2_registro.md:54) | PISTA | Manifesto obrigatorio com copia confirmada de cada cliente.
bin/tests/test_baixa_diferida_host.sh:2,47 | Fatias concorrentes editam diretamente o registro quente. BAIXA-DIFERIDA, 23/09 | ARQUIVO (.esteira e pacotes sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:59) | MADRUGADA | Integrador como unico escritor do registro.
bin/tests/test_bloco_repoe_a_lavra.sh:2 | Dois blocos perdidos em 29/09 por lavra trocada e apostrofo quebrado | ARQUIVO (script da sombra) | FABRICA | sem medida | sem registro (x_2_registro.md:64) | FABRICA | Lavra imutavel por ensaio e chamada estruturada dos comandos.
bin/tests/test_catalogo_le_o_vivo.sh:2 | Catalogo congelado produziu rotulo e efeito errados em 24/09 | ARQUIVO (chamadores no app) | PRODUTO | sem medida | sem registro (x_2_registro.md:69) | PISTA | Eliminar as portas concorrentes de consulta ao catalogo.
bin/tests/test_censo_antes_da_vaga.sh:2,1368 | Construtor admitido sem censo, decisoes ou lei conferida. SELOS-CANON-I1 | ARQUIVO (briefs, git e casos sinteticos) | FABRICA | 210/270 s (22/12) | FORMA 24 e 28/12 (entrada diferente/sem recibo em mutante); PRAZO 28/12 (x_2_registro.md:74) | PISTA | Admissao unica vinculada a recibo estruturado do censo e das decisoes.
bin/tests/test_claude_md_regras_preservadas.sh:2 | Regra ou lapide desaparece durante a dieta do CLAUDE.md. CLAUDE-MD-ENXUTO | ARQUIVO | FABRICA | 11/10 s (22/12) | vermelho sem motivo escrito 20/12 (x_2_registro.md:85) | FABRICA | Regras em fonte canonica versionada, com historico gerado.
bin/tests/test_codex_estado.sh:2 | Publicacao de dado privado ou afirmacao sem prova. CODEX-ESTADO-NO-RELATO | ARQUIVO (JSONL sintetico) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:91) | FABRICA | Publicador que aceite exclusivamente campos publicaveis por contrato.
bin/tests/test_codex_estado_evento.sh:2 | Resposta final deixa de ser publicada por evento. PUBLICA-NO-EVENTO | ARQUIVO (repositorio sintetico; unit transitoria opcional) | FABRICA | 10/8 s (22/12) | sem registro (x_2_registro.md:96) | FABRICA | nenhuma
bin/tests/test_codex_limite.sh:2 | Limite do Codex confundido com outro erro. CODE-CHAMA-CODEX-LIMITE | ARQUIVO (Codex simulado) | FABRICA | 2/2 s (22/12) | sem registro (x_2_registro.md:101) | FABRICA | Resultado tipado de chamada compartilhado pelo wrapper e painel.
bin/tests/test_codex_n_vagas.sh:2 | Admissao desrespeita vagas, exclusividade ou portao de saude. WRAPPER-N-VAGAS | ARQUIVO (Codex, curl e repositorio simulados) | FABRICA | 171/156 s (22/12) | vermelho sem motivo escrito 18/12; PRAZO 20, 21 e 23/12 (x_2_registro.md:106) | FABRICA | Gerenciador central de vagas e leases.
bin/tests/test_codex_papel_estado.sh:2 | Painel atribui papel, origem ou consumo incorretos. CODEX-PADRAO-PRO e PROCEDENCIA | ARQUIVO (trilhas sinteticas) | FABRICA | sem medida | sem registro (x_2_registro.md:117) | FABRICA | Papel, origem e consumo registrados na propria chamada.
bin/tests/test_codex_pergunta.sh:2 | Wrapper aceita escrita fora do escopo ou retorno invalido. CODE-CHAMA-CODEX | ARQUIVO (Codex e git simulados) | FABRICA | 149/141 s (22/12) | FORMA 17/12 (fora da lista); vermelho sem motivo escrito 17/12; PRAZO 16/12 (x_2_registro.md:122) | FABRICA | Isolamento por capacidade e retorno tipado na porta unica.
bin/tests/test_codex_pergunta_mutantes.sh:2 | Guarda do wrapper neutralizada sem deteccao. ORFAOS dos censos, 17/12 | ARQUIVO | FABRICA | 86/84 s (22/12) | sem registro (x_2_registro.md:131) | FABRICA | nenhuma
bin/tests/test_codex_sonda.sh:2 | Sonda entrega dado sem raspagem ou permite escrita. CODEX-SONDA-LEITURA | ARQUIVO (sonda e Codex simulados) | FABRICA | 2/4 s (22/12) | sem registro (x_2_registro.md:136) | FABRICA | Envelope de entrada que somente aceite dados ja raspados.
bin/tests/test_colher_rc.sh:25 | Retorno colhido sem publicar o proximo estado. ACORDA-FATIA2 | ARQUIVO (casos sinteticos) | FABRICA | 2/2 s (22/12) | sem registro (x_2_registro.md:141) | FABRICA | Colheita e transicao do estado no mesmo ato transacional.
bin/tests/test_commit_so_o_declarado.sh:2 | Commit carregou delecao alheia do indice. O57, 26/09 | ARQUIVO (indice simulado) | FABRICA | sem medida | sem registro (x_2_registro.md:146) | FABRICA | Indice isolado por construtor e commit de escopo explicito.
bin/tests/test_copias_por_obra.sh:2 | Regra de retencao das copias desaparece da skill. LIMPEZA-3-ORIGEM | ARQUIVO (skill) | FABRICA | sem medida | sem registro (x_2_registro.md:151) | FABRICA | nenhuma
bin/tests/test_cortes_registrados.sh:2,35 | Corte sem fatia, sem registro ou envelhecido. CORTES-DO-RONALD | ARQUIVO (CORTES, RELATO e prazo) | FABRICA | sem medida | vermelho sem motivo escrito 12 e 19/12 (x_2_registro.md:156) | MADRUGADA | Registro unico com encaminhamento obrigatorio e alarme de prazo.
bin/tests/test_cpuset_de_teste.sh:2,61 | Suite pode disputar nucleos do cliente. Container observado em 25/09 | DOCKER (cpuset dos containers de teste vivos) | FABRICA | 2 s (22/12) | vermelho sem motivo escrito 18/12 (x_2_registro.md:164) | MAQUINA | Separacao fisica da capacidade de teste e da producao.
bin/tests/test_crons_na_documentacao.sh:3,18 | Horarios duplicados nos scripts. Obra CRON-NAO-CABE-SOMBRA-87-MIN | ARQUIVO | FABRICA | sem medida | sem registro (x_2_registro.md:170) | FABRICA | Horario declarado exclusivamente no render canonico.
bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:2 | Check e install divergem ou modo seco escreve. CRON-NAO-CABE-SOMBRA-87-MIN | ARQUIVO (Docker e crontab simulados) | SUBIDA | sem medida | sem registro (x_2_registro.md:175) | FABRICA | Render unico consumido pelas duas portas.
bin/tests/test_deck_tamanho.sh:2,15 | Grafico mistura criterios de tamanho. G1 em 29/08 e G2 em 01/10 | ARQUIVO (deck externo e git) | FABRICA | 6/8 s (22/12) | sem registro (x_2_registro.md:180) | MADRUGADA | Gerar a serie automaticamente pela receita versionada.
bin/tests/test_deploy_portoes_antes_do_migrate.sh:2 | Migration aplicada antes de portao recusar. Quatorze erros 500 em 08/11 | ARQUIVO (deploy e comandos simulados) | SUBIDA | 4/2 s (22/12) | sem registro (x_2_registro.md:185) | FABRICA | Preflight indivisivel antes da primeira alteracao irreversivel.
bin/tests/test_deploy_recusa_conflito.sh:2 | Conflito Git chegou ao bind-mount e derrubou workers em 03/10 | ARQUIVO (arvore, indice e scripts) | SUBIDA | 2 s (22/12) | sem registro (x_2_registro.md:190) | PISTA | Pacote fechado produzido exclusivamente de arvore limpa e validada.
bin/tests/test_deploy_reload_gracioso.sh:2 | Restart de deploy matou cron em andamento e sete elos em 02/11 | ARQUIVO (Docker simulado) | SUBIDA | 34/34 s (22/12) | sem registro (x_2_registro.md:195) | FABRICA | Separar workers de execucao dos processos recarregados no deploy.
bin/tests/test_dinheiro_nao_le_jornada_lixo.sh:2 | Dinheiro le jornada contraditoria aos marcos. 127 templates em 26/09 | ARQUIVO (leitores de dinheiro) | PRODUTO | sem medida | sem registro (x_2_registro.md:200) | PISTA | Retirar o campo obsoleto apos migrar todos os leitores ao juiz.
bin/tests/test_disco_estado.sh:2,31 | Retencao perde arquivo protegido ou painel mente sobre disco. VIGIA-DISCO-V2 | ARQUIVO (git, disco e medicoes sinteticos) | FABRICA | 91/94 s (22/12) | sem registro (x_2_registro.md:205) | PISTA | nenhuma
bin/tests/test_disjuntor.sh:2,1991 | Disjuntores disparam ou liberam fora das condicoes. DISJUNTOR-E-CLEAR-RAPIDO | ARQUIVO (raiz e processos simulados) | FABRICA | 115/114 s (22/12) | FORMA 17/12 (fora da lista); vermelho sem motivo escrito 12–13/12; sem prazo (x_2_registro.md:210) | PISTA | Orquestrador unico com transicoes explicitamente definidas.
bin/tests/test_disjuntor_agentes_em_fluxo.sh:2 | Leitura do transcript excede memoria ou perde estado do agente. HOOK-STOP-9G | ARQUIVO (transcripts sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:218) | FABRICA | Estado dos agentes mantido incrementalmente em fonte propria.
bin/tests/test_disjuntor_b3cx.sh:2 | B3 e triagem Codex perdem guardas. ORFAOS dos censos | ARQUIVO (segunda parte do disjuntor) | FABRICA | 50/52 s (22/12) | sem registro (x_2_registro.md:223) | PISTA | Orquestrador unico com transicoes de reprovacao e admissibilidade.
bin/tests/test_ensaio_de_dinheiro_sincroniza_lavra.sh:2 | Ensaio financeiro inicia sem lavra da producao. Ordem de 27/09 | ARQUIVO (script da sombra) | FABRICA | sem medida | sem registro (x_2_registro.md:228) | FABRICA | Lavra de origem obrigatoria e imutavel por ensaio.
bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:2,42 | Banco de ensaio consumia CPU do cliente. Medido em 15/10 | BANCO (pg_database da producao) | FABRICA | 2 s (22/12) | vermelho sem motivo escrito 18/12 (x_2_registro.md:233) | MAQUINA | Isolamento fisico dos bancos e das credenciais de ensaio.
bin/tests/test_esmeril_batida_censo.sh:2 | Escrita fora da porta ou leitura de batida retratada. B5-F1 | ARQUIVO (AST e censo) | PRODUTO | 10/10 s (22/12) | vermelho sem motivo escrito 29/12 (x_2_registro.md:241) | PISTA | Repositorio unico de batidas com leitura e escrita obrigatoriamente mediadas.
bin/tests/test_esmeril_celula_censo.sh:2 | Sitio da familia celula fica sem chamador nem dono. O228 | ARQUIVO (AST e censo) | PRODUTO | 38/39 s (22/12) | FORMA 17/12 (fora da lista) (x_2_registro.md:249) | PISTA | Consumidores e portas declarados como dependencias estruturais.
bin/tests/test_esmeril_chamado_censo.sh:2 | Chamado ou disputa escritos fora das portas. Censo confundiu leitura com escrita em 30/09 | ARQUIVO (AST e censo) | PRODUTO | 49/48 s (22/12) | FORMA 17/12 (fora da lista) (x_2_registro.md:255) | PISTA | Transicoes de chamado e disputa acessiveis exclusivamente por suas portas.
bin/tests/test_esmeril_familias.sh:2 | Contador de familias diverge das fontes declaradas. O137 | ARQUIVO (contratos e censos) | FABRICA | sem medida | sem registro (x_2_registro.md:261) | PISTA | Declaracao unica das familias e do seu estado estrutural.
bin/tests/test_esmeril_turno_censo.sh:2 | Leitores orfaos ou juizes de turno sem uso. O228 | ARQUIVO (AST e censo) | PRODUTO | 37/39 s (22/12) | FORMA 17/12 (fora da lista) (x_2_registro.md:266) | PISTA | Concentrar calculo de turno e marcos em portas com consumidores declarados.
bin/tests/test_esmeril_vinculo_censo.sh:2 | Vinte e quatro leitores escolhiam vinculo pela ordem das vigencias. ESMERIL-MECANICO | ARQUIVO (AST e censo) | PRODUTO | sem medida | sem registro (x_2_registro.md:272) | PISTA | Resolver vinculo exclusivamente pelo juiz do dia.
bin/tests/test_fabricante_backlog.sh:2,17 | Fabricante seco com cortes e obras livres. FABRICANTE-LE-O-BACKLOG, 23/09 | ARQUIVO (BACKLOG e CORTES) | FABRICA | sem medida | sem registro (x_2_registro.md:277) | FABRICA | Fila unica de trabalhos elegiveis com classificacao explicita.
bin/tests/test_fabricante_le_a_ordem.sh:2 | Escalonador sorteia item que espera Ronald. ESTEIRA-SECA, 25/09 | ARQUIVO (BACKLOG e leitor) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:282) | FABRICA | Elegibilidade calculada por uma maquina de estados unica.
bin/tests/test_fabricante_seco.sh:2,240 | Cem pacotes residuais ocupavam alvos livres. BO de 23/09 | MAQUINA (crontab instalado; tambem fila e render) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:287) | MADRUGADA | Fila persistente com liberacao de alvos ao confirmar o commit.
bin/tests/test_fio_estado.sh:2,117 | Painel interpreta errado limiar, idade ou ausencia de carimbo. O261 | ARQUIVO (carimbos sinteticos e comando) | PRODUTO | 2/2 s (22/12) | sem registro (x_2_registro.md:292) | PISTA | Carimbo tipado com veredito emitido pelo proprio vigia.
bin/tests/test_fonte_unica_antes_do_uso.sh:2 | Regua usava funcao antes do source e ficou 36 horas muda. 27/09 | ARQUIVO (scripts) | FABRICA | 4/4 s (22/12) | sem registro (x_2_registro.md:297) | FABRICA | Entrada unica que carregue dependencias antes de executar.
bin/tests/test_furo_encadeado_ao_cartorio.sh:2,15 | Furo perde encadeamento ou ganha minuto proprio; origem nao escrita | ARQUIVO (grade e runner simulados) | PRODUTO | 4/4 s (22/12) | sem registro (x_2_registro.md:302) | PISTA | Agendador que expresse a dependencia diretamente no grafo de tarefas.
bin/tests/test_git_b3_direto.sh:2 | Git do B3 custa processos desnecessarios ou altera retorno. A/B de 13/12 | ARQUIVO (git e codigo) | FABRICA | 20/21 s (22/12) | sem registro (x_2_registro.md:307) | FABRICA | nenhuma
bin/tests/test_grep_q_sem_sigpipe.sh:2 | SIGPIPE inverte veredito de pipeline. Selo de import tardio em 08/11 | ARQUIVO (scripts bin/) | FABRICA | sem medida | sem registro (x_2_registro.md:312) | FABRICA | Busca por conteudo em API unica que preserve o resultado correto.
bin/tests/test_handoff_sessao.sh:2,177 | Handoff truncava texto, contava esperadores ou dependia de Django. HIGIENE-DE-CONTEXTO | ARQUIVO (scripts e raizes sinteticas) | FABRICA | 6/4 s (22/12) | sem registro (x_2_registro.md:317) | PISTA | Handoff gerado diretamente do estado estruturado da sessao.
bin/tests/test_hook_esperando_com_prova.sh:2,110 | Stop libera espera sem produtor ou prende espera comprovada. ESPERA-SEM-TURNO | ARQUIVO (raiz e processos de ensaio) | FABRICA | 14/14 s (22/12) | sem registro (x_2_registro.md:322) | FABRICA | Espera registrada pelo proprio gerenciador do trabalho assincromo.
bin/tests/test_hook_estado_e_a_coluna.sh:2 | Descricao contendo fechado encerrava item aberto. BUG-SOBRA-TIPO-TROCADO, 14/10 | ARQUIVO (BACKLOG e hook) | FABRICA | sem medida | sem registro (x_2_registro.md:327) | FABRICA | Estado tipado em registro independente da descricao.
bin/tests/test_hook_le_o_marcador.sh:2 | Hook recalculava ordem diferente da autoridade. O158 e PLACAR-ESTRUTURAL | ARQUIVO (marcador e hook) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:332) | FABRICA | Consumidores obrigados a consultar o juiz unico da ordem.
bin/tests/test_hook_mensagem_em_toda_copia.sh:2,30 | Commit-msg ausente ou desviado em worktree. HOOKMSG, 14/11 | ARQUIVO (git e hooks instalados) | FABRICA | 6/6 s (22/12) | vermelho sem motivo escrito 17–18/12 (x_2_registro.md:337) | MADRUGADA | Imagem de fabrica com hook unico e configuracao comum obrigatoria.
bin/tests/test_hook_nao_cobra_congelado.sh:2 | Hook cobrava obra congelada pela L-096 em 28/09 | ARQUIVO (hook e fila sintetica) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:344) | FABRICA | Fila com elegibilidade definida pelo mesmo juiz do estado.
bin/tests/test_hook_nao_e_copia.sh:2,27 | Hook copiado usava senha antiga; tres pushes perdidos em 25/09 | ARQUIVO (git e hook instalado) | FABRICA | sem medida | sem registro (x_2_registro.md:349) | MADRUGADA | Instalar delegador unico por configuracao central da fabrica.
bin/tests/test_hook_nao_escreve_parei.sh:2 | Hook escreveu PAREI obsoleto e tomou voz do dono em 28/09 | ARQUIVO (codigo do hook) | FABRICA | sem medida | sem registro (x_2_registro.md:354) | FABRICA | Permissoes distintas para vigia e escritor do registro de decisoes.
bin/tests/test_hook_nao_para_por_processo.sh:2,27 | Esperar processo encerrava turno com fila andavel. Ordem de 02/10 | ARQUIVO (processos simulados) | FABRICA | sem medida | sem registro (x_2_registro.md:359) | FABRICA | Orquestrador decide proximos trabalhos independentemente de tarefas assincronas.
bin/tests/test_hook_parei_casa_id_inteiro.sh:2 | O1 casava O142 por substring. O30, 04/10 | ARQUIVO (hook e casos sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:364) | FABRICA | Identificador de obra armazenado em campo proprio e comparado por igualdade.
bin/tests/test_hook_parei_com_andavel.sh:2 | Stop liberou turno apesar de duas obras livres em 23–24/10 | ARQUIVO (fila sintetica) | FABRICA | sem medida | sem registro (x_2_registro.md:369) | FABRICA | Encerramento condicionado ao estado agregado da fila pelo juiz unico.
bin/tests/test_hook_parei_so_lei.sh:2 | Pergunta de lei parava todo turno. PAREI-SO-LEI, 29–30/09 | ARQUIVO (hook e fila sintetica) | FABRICA | sem medida | sem registro (x_2_registro.md:374) | FABRICA | Bloqueios tipados por motivo e dependencia de obra.
bin/tests/test_hook_parei_trava_o_item_em_curso.sh:2 | PAREI de outro assunto parava O261 em 23/10 | ARQUIVO (hook e casos sinteticos) | FABRICA | sem medida | sem registro (x_2_registro.md:379) | FABRICA | Trava vinculada estruturalmente ao identificador do trabalho bloqueado.
bin/tests/test_hook_stop_borda.sh:2 | Aviso se repete sem mudanca de estado. CUSTO-DE-COORDENACAO-F1 | ARQUIVO (raiz e trilha sinteticas) | FABRICA | 81/79 s (22/12) | PRAZO 20/12 (x_2_registro.md:384) | FABRICA | Emissao de avisos pelo evento de transicao do estado.
bin/tests/test_hook_stop_saida_valida.sh:2 | JSON invalido do Stop despejava schema no tmux em 28/09 | ARQUIVO (hook e arvore sintetica) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:390) | FABRICA | Serializador unico das saidas permitidas pelo schema.
bin/tests/test_hook_stop_vivo.sh:2,66 | Hook instalado durante sessao nunca executou. Achado em 28/09 | MAQUINA (settings instalados, decisao atual e trilha do hook) | FABRICA | 2 s (22/12) | sem registro (x_2_registro.md:395) | MADRUGADA | Inicializacao de sessao com confirmacao efetiva dos hooks carregados.
bin/tests/test_hora_da_secao_nao_e_futura.sh:2 | Horas do RELATO publicadas adiantadas em 24/10 | ARQUIVO (git blame, RELATO e relogio) | FABRICA | 10/13 s (22/

[truncado em 20000 de 22766 caracteres]

## 30/12 11:01 · sessao 4d3dfb48a212 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e provar as portas antes do comboio | onde: app/chamados/services/competencia_trancada.py:270

**1. Regra**

- **B1 — O mês do chamado muda durante o arquivamento.** Um chamado de outubro com pergunta viva de novembro pertence inicialmente a novembro. Ao arquivar novembro, a pergunta cala, o chamado volta a pertencer a outubro e escapa do encerramento. A emissão permite agregar perguntas à disputa existente. `app/chamados/juizes.py:2694`, `:2806`, `app/chamados/services/competencia_trancada.py:199`, `:270`, `app/chamados/services/disputa_emissao.py:581`.
- **B2 — Devolver pode deixar pergunta viva no histórico.** Arquive novembro, mantendo uma pergunta de dezembro na mesma disputa. Valide a de dezembro pela porta normal. A disputa fecha por veredito. Devolver novembro só reabre disputas fechadas por `competencia_arquivo`. A pergunta de novembro volta a viver, mas permanece no histórico do app. `app/chamados/services/validacao.py:904`, `app/chamados/models.py:2352`, `app/chamados/services/competencia_trancada.py:399`, `app/chamados/services/pergunta_no_app.py:127`.
- **B3 — Resgate individual incompleto.** O C6 reconhece o chamado resgatado, mas a tarefa continua considerando o dia inteiro trancado, sem identificar o chamado. O calendário perde a opção de validar sua pergunta respondida. `app/chamados/juizes.py:1258`, `app/chamados/services/tarefa_do_dia.py:551`, `:239`, `app/colaboradores/services/calendario.py:154`.
- Mês atual, anterior e futuro estão protegidos no servidor, pelo corte da empresa. `app/chamados/services/competencia_trancada.py:244`.
- Os dois silêncios coexistem. Devolver o arquivo respeita a tranca financeira. As escritas diretas do arquivo atingem chamados e disputas. `app/chamados/services/competencia_trancada.py:265`, `:298`, `:322`, `:369`. Exportação comparada [nao verificado].
- **Fila 1.** Após transferência de empresa, devolver pela empresa original deixa o chamado arquivado para trás. A seleção usa o vínculo atual. `app/colaboradores/views.py:1596`, `app/chamados/services/competencia_trancada.py:381`.

**2. Corridas**

- Dois administradores serializam a gravação do estado e da trilha pela trava da empresa. O encerramento ocorre depois dessa transação. `app/chamados/services/competencia_trancada.py:244`, `:267`.
- Batida e nascimento têm guarda sob a trava do colaborador. A resposta também relê a vitalidade sob essa trava. `app/chamados/models.py:1180`, `:1200`, `app/chamados/services/disputa_emissao.py:1661`, `:1694`.
- Processo separado após devolução encontra o estado inativo e recusa o fechamento. A guarda também confere a empresa atual. `app/chamados/models.py:1889`, `:2379`.
- **Fila 2.** Uma nova arquivação pode autorizar o processo da arquivação anterior. Falta conferir a geração do ato. A prévia também termina antes da varredura dos nascimentos concorrentes. `app/chamados/services/competencia_trancada.py:255`, `:270`, `:278`, `app/chamados/models.py:1889`.
- **Fila 3.** A devolução confere novamente a via do chamado sob trava, mas falta reconferir o motivo do fechamento da disputa depois de relê-la. `app/chamados/services/competencia_trancada.py:388`, `:402`.

**3. Consultas**

- Sem arquivo, perguntas do fato conservam o predicado da tranca. Conversas passam corretamente a usar dia nulo. `app/chamados/services/carga_pergunta_viva.py:89`, `app/chamados/juizes.py:373`.
- Há releitura da tranca em lote. O período pode ser reaproveitado, mas a resposta negativa de toque é consultada novamente. Isso pode acrescentar consultas mesmo sem arquivo, quando há tranca financeira. `app/chamados/services/tarefa_do_dia.py:613`, `:702`, `app/chamados/juizes.py:1227`, `:1438`.
- O teto de 63 consultas do calendário continua escrito. A contagem efetiva após o diff está [nao verificado]. `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52`, `:237`.

**4. Publicação**

- **B4 — A troca integral quebra processos antigos.** A sonda encontra quatro incompatibilidades na UI e cinco no core e no processo avulso. A reabertura financeira importa incondicionalmente o juiz novo. `x_2_medida.txt:3`, `:11`, `:20`, `app/ponto/services/fechamento.py:1832`, `app/chamados/services/competencia_trancada.py:356`.
- Divisão proposta do produto, para resolver as incompatibilidades medidas:
  - Elo 1 — `app/chamados/catalogo/motor.py:93`, `app/chamados/models.py:41`, `app/chamados/juizes.py:1153`, `app/ponto/services/fechamento.py:1849`, `app/core/portas.py:251`, `app/chamados/migrations/0066_competencia_arquivada.py:7`.
  - Elo 2 — `app/chamados/services/carga_pergunta_viva.py:89`, `competencia_trancada.py:189`, `disputa_emissao.py:2191`, `janela_colab.py:76`, `raiox.py:168`, todos nesse diretório.
  - Elo 2 — `app/chamados/management/commands/encerrar_por_competencia_trancada.py:17`, `app/ponto/services/cluster_espurio.py:104`, `app/chamados/views_arquivar.py:247`, `app/chamados/urls.py:44`.
  - Os templates precisam entrar depois da disponibilidade da rota. O template novo com o resolvedor antigo pode causar `NoReverseMatch`. `app/templates/chamados/partials/_busca_arquivados.html:9`, `_arquivo_meses.html:3`.
- Ainda sobram comandos antigos sobreviventes à recarga graciosa. Portanto, dois elos com duas recargas, sozinhos, são insuficientes para todos os processos. `bin/deploy.sh:302`.
- Selos do primeiro elo: `test_MORDE_a_lista_de_papeis` ficaria vermelho com a allowlist final antecipada. Dividir sua atualização junto dos leitores. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:467`.
- O selo `test_RED_rotulo_fiel_por_via_exata` também precisa acompanhar motor e contador. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:236`. Nenhum novo órfão identificado na leitura do primeiro elo. Execução do censo [nao verificado].
- Saída mais simples sem fallback: drenar os processos antigos, publicar o conjunto completo, migrar e subir novamente pelo rito de deploy. `bin/deploy.sh:24`, `:302`. Viabilidade operacional [nao verificado].

**5. Testes** [nao verificado]

- Nenhuma asserção antiga removida no diff fornecido. Há ampliação de dublês e da allowlist. `app/chamados/tests/test_e2_tarefa_do_dia.py:1222`, `test_e4b_classe_e_memoria.py:580`, `test_o44_tranca_nao_barra_o_toque.py:379`.
- Os novos testes verificam resultados, trilha, proteção, permissão e navegador. O teste do processo separado simula o lançamento, sem executar a corrida. O teste de memória antiga verifica somente a importação. `app/chamados/tests/test_arquivo_competencia.py:77`, `:192`, `:270`, `:281`, `:366`.
- Os casos B1–B3 precisam de provas pelas portas correspondentes. Execução dos testes e dos 21 defeitos plantados nesta verificação [nao verificado]. [nao verificado]

**6. Palavras na tela**

- **Fila 4.** A prévia promete que chamados voltam mesmo quando a tranca financeira impede a devolução. A busca chama o arquivo mensal de “Histórico”. Convém distinguir esses estados. `app/chamados/views_arquivar.py:283`, `app/chamados/services/competencia_trancada.py:369`, `app/templates/chamados/partials/_busca_arquivados.html:58`.

Os bloqueios acima foram identificados pelo caminho das portas de produção. Sua reprodução executada está [nao verificado].

## 30/12 10:59 · sessao 7087f09dfb0d · CONSTRUTOR-FORA-DA-VPS-1012-0352 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: leitura (1) na vaga autorizada | onde: x_2_linha_da_obra.md:1 [nao verificado]

**1. Aval contra a regra viva**

- A leitura, a prioridade e o teto respeitam as regras vigentes. (CLAUDE.md:325-329, .claude/skills/fila-e-dossie/SKILL.md:16-29)
- A exclusividade da bateria e sua execução integral permanecem respeitadas. (app/docs/CORTES.md:941,1554,3158)
- A ordem de construção e o destino foram expressamente emendados. (app/docs/PROMPTS.md:3645, x_1_aval.txt:11)

**2. Registro no BACKLOG**

- Os três passos, suas condições, a ordem e a medida estão corretos. (x_1_aval.txt:7-10, x_2_linha_da_obra.md:1)
- **Omissão anterior corrigida.** A sombra fica na VPS até o passo 3. A medida e o mapa de 10/12 continuam valendo. (x_1_aval.txt:11, x_2_linha_da_obra.md:1)
- Nenhuma outra omissão ou acréscimo indevido encontrado. (x_1_aval.txt:6-11, x_2_linha_da_obra.md:1)

**Observações**

- A remissão recíproca na linha atualizada da ESMERIL está [nao verificado].
- A cópia contém 161 entradas em bin/tests, sendo 148 arquivos `test_*.sh`, padrão selecionado pelo executor. (bin/suite_impacto_host.sh:19-27)
- Os 146 selos, os 47 minutos e o histórico da bateria verde estão [nao verificado]. [nao verificado]

Pode seguir a leitura do item (1), nas condições do aval. (x_1_aval.txt:13-17)

## 30/12 10:57 · sessao b12db9f9ecfb · CONSTRUTOR-FORA-DA-VPS-1012-0352 · verificador · origem=Code

RESUMO: achado | divergencias 1 | observacoes 3 | proximo: devolver omissao ao chat e seguir leitura (1) | onde: x_2_linha_da_obra.md:1

**1. Aval contra a regra viva:** nenhuma divergência encontrada.

- A leitura sem construção respeita o papel do Codex e o escopo literal. (.claude/skills/codex-e-agentes/SKILL.md:16-22, CLAUDE.md:31)
- A vez e o teto respeitam a prioridade das obras em andamento. (.claude/skills/fila-e-dossie/SKILL.md:16-29)
- A bateria do pouso continua obrigatória e inteira. (app/docs/CORTES.md:941,3158)
- A ordem e o destino originais foram expressamente emendados pelo Ronald. (app/docs/PROMPTS.md:3645, x_1_aval.txt:11)

**2. Registro no BACKLOG**

- Os três passos, suas condições, a ordem e a medida estão corretos. (x_1_aval.txt:7-10, x_2_linha_da_obra.md:1)
- **Divergência 1:** falta registrar a ressalva expressa de que a sombra permanece na VPS até o passo 3. (x_1_aval.txt:11, x_2_linha_da_obra.md:1)

**Observações**

- A remissão recíproca na linha da ESMERIL de 30/12 está [nao verificado].
- A cópia contém 161 entradas em bin/tests, das quais 148 seguem o padrão `test_*.sh`. O executor seleciona os selos por esse padrão. (bin/suite_impacto_host.sh:21-27)
- Os 146 selos, os 47 minutos e o histórico da última bateria verde constam do aval, mas estão [nao verificado]. [nao verificado]

O diagnóstico do item (1) pode seguir nas condições já autorizadas. (x_1_aval.txt:13-17)

## 30/12 10:54 · sessao 2d901f0de890 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: seguir com a prova quente no pouso | onde: bin/import_tardio_contra_o_ar.py:15

**1. Mesma classe? Sim.**

- x_1: «o import do topo pede nome que a memória não tem» (x_1_laudo_c56u.md:7).
- x_2: «`_ja_perguntou` antigo não aceita `perguntas=`» (x_2_leitura_c56v.md:7).
- Ambos misturam código novo do disco com módulos antigos na memória.

**2. Conferência dos sete pontos**

As portas de gestão pertencem ao UI. O core recebe batida, autenticação e demais rotas do kernel (Caddyfile:8-10, app/config/urls_core.py:5-6, app/api/urls_core.py:8-18).

1. **Desligamento:** sem quebra alcançável. As rotas carregadas conservam as views antigas (app/colaboradores/urls.py:52, app/folha/urls.py:19). As chamadas novas em app/colaboradores/views.py:1749 e app/folha/views_rescisao.py:215 ficam inacessíveis. O cron efetiva diretamente, sem o argumento novo (app/config/crons.py:507, app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45).
2. **Órfãos:** sem quebra alcançável. A decisão passa por app/chamados/urls.py:37 → app/chamados/views_resolver.py:660 → app/chamados/services/fio.py:1001-1005. A gaveta passa por app/chamados/urls.py:35 → app/chamados/views_resolver.py:544 → app/chamados/services/resolver_caso.py:464,362. Ambos os chamadores permanecem antigos no UI quente (x_3_medida.txt:16-20).
   - No core, a batida pode importar `fio` novo pelo contrato de saída, mas não chama a oferta de órfãos (app/api/views_core.py:760, app/chamados/models.py:3478, app/chamados/services/fio.py:1771).
   - O cron da lista chama o enriquecimento dos casos, sem abrir a gaveta (app/config/crons.py:434, app/chamados/services/lista_resolver_lavrada.py:154, app/chamados/services/resolver_caso.py:493-552).
3. **Conversa:** sem quebra alcançável. Somente a view nova chama `conversa_integral` (app/chamados/urls.py:36, app/chamados/views_resolver.py:608). No UI quente, a view permanece antiga. Core e cron não executam essa porta.
4. **Avisos:** sem quebra alcançável. A validação e a cobrança novas passam por app/chamados/urls.py:33-34 → app/chamados/views_resolver.py:380,405 → app/chamados/signals.py:424 e app/chamados/views_cobrar.py:130. No UI quente, rotas, views e lista de portas pertencem à versão antiga. No core, as rotas são outras. O cron não possui aquela requisição POST (app/chamados/services/lista_resolver_lavrada.py:312-318).
5. **Participante vigente:** sem quebra alcançável. O carregamento de app/folha/urls.py:2 já completou as importações de app/folha/views_gestao.py:26 e app/folha/services/rescisao_veredito.py:17. Na medida core/cron, ambos os serviços ainda vêm do disco (x_3_medida.txt:7,12).
6. **Origem Resolver:** sem quebra alcançável. O UI já carregou ambos os módulos de app/chamados/urls.py:2-5. O import de app/chamados/views_disputa_admin.py:12 fica resolvido. Core e cron não servem essa tela.
7. **Recusa de reabertura:** sem quebra alcançável. Modelos e `ready()` já completaram a carga (app/chamados/apps.py:8, app/chamados/signals.py:16, app/chamados/services/lista_resolver_lavrada.py:23). A chamada nova de app/chamados/services/resolver_caso.py:373 exigiria a gaveta nova.

**3. Elo 6**

As 18 marcações são de chamadas das telas de contas, incluindo repetições. As portas estão exclusivamente em app/core/urls.py:52-57. Os nomes e argumentos novos são usados em app/core/views_contas_setores.py:343-345,394,604,658-666,703. Não encontrei produtor no core nem em cron.

**4. A prova quente serve? Sim, com alcance definido.**

- São cinco workers configurados, sem reciclagem por contagem (app/gunicorn.conf.py:18,36-37).
- O corte de 100 MB separou os estados medidos de 81 e 106 MB. Os cinco workers observados passaram (x_5_aquecimento.txt:17-20).
- A memória é um indicador empírico. Não inspeciona diretamente os módulos carregados nem impede substituição de PID após a conferência (x_5_aquecimento.txt:1-3).
- O teste aceita cinco ou mais processos. O deploy confere a saída dos PIDs antigos antes de declarar sucesso, com drenagem configurada em 30 segundos e verificação por até 90 segundos (bin/deploy.sh:331-351, app/gunicorn.conf.py:22).
- A corrida entre conferência e merge dura menos de um segundo, conforme informado. Sua duração efetiva e eventual morte de worker nesse intervalo [nao verificado]. Um worker substituído nesse instante poderia ficar exposto até a recarga.

**5. Decisão pela lei viva.** Seguir com o trem e a prova quente antes de cada merge. Nenhuma troca de código ou aumento do teto. As quebras restantes em memória não têm produtor demonstrado nas portas examinadas (CLAUDE.md:166-180).

**6. Restante da conferência.** Mantidos os resultados de x_2 sobre corpos, ordem de carga e extratores corrigidos (x_2_leitura_c56v.md:23-26). Comparação independente com a árvore anterior, suíte, selo e execução em produção [nao verificado]. Os portões obrigatórios do pouso continuam exigidos (CLAUDE.md:175-178). [nao verificado]

**Fila 1:** corrigir futuramente a premissa do instrumento de importação tardia (bin/import_tardio_contra_o_ar.py:15-18).

## 30/12 10:52 · sessao 85303a10d515 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar os REDs | onde: app/chamados/services/nota.py:131

- **C-1:** removidos o decorador e o import de topo. Os dois carimbos idempotentes foram preservados. `app/chamados/services/nota.py:131`
- **C-2:** acrescentado o rótulo exato da via arquivo, após a via trancada. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:245`
- Compensada uma linha de teste, preservando a asserção. `app/chamados/tests/test_arquivo_competencia.py:202`

**Numstat**

```text
0  2  app/chamados/services/nota.py
1  2  app/chamados/tests/test_arquivo_competencia.py
1  0  app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py
```

**Consultas economizadas por chamada efetiva**, estimativa pelo código.

| Chamador | Economia |
|---|---:|
| Detalhe — `chamados/views.py:265` | 2 |
| Modal — `chamados/views.py:1035` | 2 |
| Leitura individual — `chamados/views.py:1301` | 2 |
| Leitura em lote — `chamados/views.py:1313` | 2 |
| API — `api/views.py:1188` | 2 |
| Resolver caso — `chamados/services/resolver_caso.py:335` | 2 |

A transação externa do recibo continua protegendo a operação em `app/chamados/views_resolver.py:603`.

**RED e mutantes**

- Restaurar o import e o decorador deve reproduzir as 93 consultas contra o teto de 92. Esperado após a cura: 91. `app/core/tests/test_selo_performance.py:419` [nao verificado]
- Apagar a nova entrada do selo deve reproduzir a divergência no conjunto de vias. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:249` [nao verificado]

Diff entregue. Suíte e mutantes pendentes de certificação pela sessão. [nao verificado]

## 30/12 10:49 · sessao d4b72a4aeb01 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: ajustar selo O169 na sessão e rodar RED | onde: app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:239

Diff gravado na cópia.

### Numstat desde `1696177f2baa79291e566be57b7ac0423b8b6d90`

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto, incluindo a nova migration | 400 | 400 |
| Testes | 500 | 500 | [nao verificado]

O numstat literal registra 379 linhas de produto, acrescidas das 21 da migration nova.

### Decisões

- **B-1:** Rótulo administrativo registrado. `app/ponto/services/cluster_espurio.py:145`.
- **B-2:** Migration renumerada, dependência e restauração do schema corrigidas. `app/chamados/migrations/0066_competencia_arquivada.py:5`, `app/chamados/tests/test_origem_mensagem_dp.py:32`.
- **B-3:** Imports corrigidos por módulo. `app/chamados/views_arquivar.py:24`, `app/chamados/tests/test_arquivo_competencia.py:12`. Import adicional encontrado fora da lista autorizada em `app/chamados/services/raiox.py:8`.
- **B-4:** Detectado conflito no selo existente. O dicionário literal de `test_RED_rotulo_fiel_por_via_exata` precisa incluir a nova via, mas seu arquivo está fora da lista autorizada. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:239`.

### Mutantes

| Arquivo | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| `app/ponto/services/cluster_espurio.py:145` | `VIA_COMPETENCIA_ARQUIVO: 'Arquivo do mes pelo admin: lei propria, dono ADMIN/DP, L-099.',` → remover a entrada | `test_RED_vigia_rotula_arquivo_do_mes` |
| `app/chamados/views_arquivar.py:25` | `from chamados.catalogo.motor import VIVOS, ENCERRADOS, VIA_COMPETENCIA_TRANCADA` → acrescentar `, VIA_COMPETENCIA_ARQUIVO` | `test_RED_rotas_com_motor_anterior_em_memoria` |

Sintaxe e `git diff --check` conferidos. RED, mutantes e suíte [nao verificado]. [nao verificado]

## 30/12 10:46 · sessao 47c1c5bd068d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir compatibilidade entre memorias | onde: app/colaboradores/services/desligamento_tela.py:16

**Bloqueios encontrados por leitura**

1. Elo 1. `executar_desligamento` antigo não aceita `conferir_acesso`, enviado inclusive quando vale `None`. As duas telas podem devolver TypeError. `app/colaboradores/services/desligamento_tela.py:16`, `app/colaboradores/views.py:1749`, `app/folha/views_rescisao.py:215`.

2. Elo 2. `_ja_perguntou` antigo não aceita `perguntas=`. Havendo perguntas anteriores, o POST de iniciar disputa quebra. Caminho em `app/chamados/views_resolver.py:659` → `app/chamados/services/fio.py:1001` → `app/chamados/services/disputa_vista.py:77`.

3. Elo 2. O `ready()` carrega `resolver_caso` antes das rotas. A rota nova de conversa pode encontrar esse módulo velho sem `conversa_integral`. `app/chamados/apps.py:8`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/views_resolver.py:608`.

4. Elo 2. A lista antiga de portas ignora `resolver_validar` e `resolver_cobrar_massa`. A validação e a cobrança podem gravar sem os respectivos avisos. `app/chamados/services/lista_resolver_lavrada.py:301`, `app/chamados/signals.py:424`, `app/chamados/views_cobrar.py:130`.

**Outras ordens de carga que quebram se a troca ocorrer durante o carregamento**

5. Elo 1. `views_gestao` carrega `rescisao` antes de `views_rescisao`. Se a árvore trocar nesse intervalo, falta `participante_vigente_da_saida`. `app/folha/urls.py:2`, `app/folha/views_gestao.py:25`, `app/folha/services/rescisao_veredito.py:17`.

6. Elo 2. `chamados.urls` carrega `views` antes de `views_disputa_admin`. A segunda pode pedir `origem_resolver` à primeira ainda velha. `app/chamados/urls.py:2`, `app/chamados/views_disputa_admin.py:12`.

7. Elo 2. Se a troca ocorrer entre a carga dos modelos e o `ready()`, a gaveta nova pode chamar `recusa_reabertura_admin` sobre a classe velha. `app/chamados/models.py:2640`, `app/chamados/services/resolver_caso.py:373`, `app/chamados/views_resolver.py:544`.

**Conferências**

- Os doze corpos preservam a lógica do delta, com alteração dos imports. `app/chamados/services/disputa_vista.py:14-128`.
- O corpo de desligamento também foi preservado. `app/colaboradores/services/desligamento_tela.py:9-26`.
- O ciclo apontado não aparece na ordem normal de carga. Os juízes já foram importados antes de `disputa_emissao`. `app/chamados/models.py:5613-5623`.
- Os extratores dos testes foram corrigidos. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`, `app/folha/tests/test_os6_botao_do_dia_c2.py:183`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:348-357`.
- A garantia de compatibilidade entre memórias é falsa pelos bloqueios acima. A sonda fornecida mede imports e atributos, conforme `x_5_tres.py:15-22`.

**Fila 1.** Continua incorreta a premissa do instrumento sobre imports de topo. `bin/import_tardio_contra_o_ar.py:15-18`.

Execução dos caminhos, suíte, selo, produção e ocorrência efetiva dessas misturas de memória [nao verificado]. [nao verificado]

## 30/12 10:31 · sessao d4a685b37384 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: mover os 12 nomes e provar as tres memorias | onde: app/chamados/services/fio.py:258

**1. Decisão**

- A proposta elimina todas as linhas `RISCO-x-carregado` do elo 2 por construção. `x_2_medida.txt` (anexo).
- Manteria os 12 nomes juntos. `aberta_do_container`, `_confirmacao_mais` e `identidade_confirmada` são dependências das funções deslocadas. `fio.py:226,931`.
- `perguntas_para_conferir_data` também precisa sair. O core pode carregar validação posteriormente pelo upload de foto. `app/api/foto_recebida.py:62`, `app/chamados/services/validacao.py:52`.
- Sobram três riscos condicionais em `views_disputa_admin.py:11-12`. As rotas do core não passam por essa view. `app/api/urls_core.py:7-20`. Alcance por cron [nao verificado].

**2. Assinaturas durante a publicação**

- A batida chega a `contrato_de_saida`, às guardas, ao dedup e à costura. Nenhuma dessas funções pertence às 12 deslocadas. `app/api/views_core.py:759-762`, `app/chamados/models.py:3487,3510,3514,3548,3584,3632,3646`.
- O upload de foto chama `validar_pergunta` sem os novos argumentos da Resolver. `app/api/foto_recebida.py:96`.
- Não encontrei incompatibilidade demonstrável nesses caminhos. A comparação das assinaturas com o commit no ar permanece [nao verificado]. [nao verificado]

**3. Imports de `disputa_vista.py`**  
Caminhos abaixo relativos a `app/chamados/services/`. `Topo` e `local` indicam onde importar.

- `disputa_do_colaborador` — nenhum import. `fio.py:213`.
- `aberta_do_container` — nenhum import. `fio.py:217`.
- `disputa_da_reabertura_no_chamado` — local: `models.DisputaSupervisao`, `fio._disputa_do_chamado`, `fio.disputa_fechada_da_reabertura_admin`. `fio.py:221-229`.
- `perguntas_mudas_vivas` — local: `models.DecisaoPergunta`, `models.perguntas_vivas_de`, `juizes.pergunta_respondida`. `fio.py:913-917`.
- `_confirmacao_mais` — topo: `json`, `hashlib.sha256`. `fio.py:885-889`.
- `identidade_confirmada` — local: `fio.chamado_que_lista`, `acoes_chamado.resposta_vista`. `fio.py:924-926`.
- `previa_perguntas` — local: `apresentacao_resposta.RespostaParaTela`. `fio.py:929-931`.
- `perguntas_para_conferir_data` — local: `django.db.models.Q`, `juizes.pergunta_viva`, `fio._perguntas_das_disputas_do_fio`, `fio.data_do_fato_de`. `fio.py:934-946`.
- `orfaos_com_marcos_a_perguntar` — topo: `models.PerguntaDisputa`, `juizes.dia_do_fato`. Local: `defaultdict`, `LinhasLidas`, `_MOTIVO_POR_MARCO`, `ponto.marcos.marco_sem_par_do_chamado`, `disputa_emissao.cobra_marcos_da_ata`, `_ja_perguntou`, `_ata_do_dia`. `disputa_emissao.py:1609-1645`.
- `pendentes_do_questionario` — local: `models.PerguntaDisputa`, `models.pergunta_viva`, `juizes.q_nao_respondida`. `disputa_emissao.py:2031-2036`.
- `pode_admin_disputa` — nenhum import. `app/chamados/utils.py:90-91`.
- `pode_reenviar_questionario` — local: `colaboradores.mixins.tem_acao`, `colaboradores.services.desligamento.esta_desligado`, `chamados.utils.pode_agir_chamado`. `app/chamados/utils.py:76-87`.

Atenção à carga de `disputa_emissao` durante os models. `app/chamados/models.py:5613-5625`. Manter `ponto.marcos` local é obrigatório pelo selo de direção. `app/core/tests/test_contract_direcao_a16.py:112-121`.

**4. Trocas de produção e testes** [nao verificado]

Usaria `import chamados.services.disputa_vista as disputa_vista` no topo dos chamadores e `disputa_vista.<nome>` nas chamadas, evitando reexportações dos nomes antigos.

- `fio.py:247,249,258,261` — substituir imports deslocados. Qualificar chamadas em `663,870,903,910,921,961,971`.
- `acoes_disputa.py:15-18` — substituir imports. Qualificar chamadas em `132,289,290,325,335,350`.
- `resolver_caso.py:27,31` — substituir imports deslocados, conservar `recusa_de_area`. Trocar `fio.<nome>` e chamadas diretas em `320-373`.
- `disputa_emissao.py:2060` — `pendentes_do_questionario` → `disputa_vista.pendentes_do_questionario`.
- `validacao.py:52,1186,1187,1253` — substituir import e qualificar as três chamadas.
- `app/chamados/views.py:30,31,35,831,1072,1569,1578,1597,1600,1603` — redirecionar os cinco nomes deslocados, conservar `prepara_formulario_da_pergunta`.
- `app/chamados/views_resolver.py:351,554` — `validacao.identidade_confirmada` → `disputa_vista.identidade_confirmada`.
- `app/chamados/tests/test_resolver_validacao_lote.py:16,36` — acrescentar import e fazer a mesma troca.
- `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:348,349,355,357` — trocar os quatro caminhos de `funcao()` por `chamados/services/disputa_vista.py`. Injetar namespace `disputa_vista` nos ambientes de `353-359,380-382`.
- `app/folha/tests/test_os6_botao_do_dia_c2.py:183-184` — carregar `aberta_do_container` do arquivo novo, no namespace injetado de `disputa_vista`.
- `app/folha/tests/test_os6_botao_do_dia_c5.py:113-130` — injetar o mesmo namespace no `ambiente`. O extrator AST ignora imports de topo. `app/chamados/tests/e4_apoio.py:14-20`.

**Registros**

- Mapa: inscrever `@bolha chamado`, `@entra`, `@sai`, `@invariante`. Declarar `@chama` para as dependências inscritas e para o novo módulo nos consumidores inscritos. `app/core/mapa/contrato.py:15-24`, `bin/gerar_mapa.py:28-45,65-79`.
- Juízes e portas: nenhum dos 12 nomes consta nos registros pesquisados. Novas entradas necessárias [nao verificado].
- `CLASSIFICAR`: nenhuma troca literal dos nomes deslocados encontrada. Recenso [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:312,636`.
- Allowlists: nenhuma entrada necessária identificada. Selos [nao verificado].

**5. Nome**

`disputa_vista.py` serve. Representa leitura, seleção e guardas da apresentação da disputa, coerente com `resolver_caso.py:3-7` e `apresentacao_resposta.py:8-9`. O glossário adota o conceito de projeção de leitura. `app/docs/GLOSSARIO.md:23`.

**Parecer:** aprovar o desenho para construção. A cópia está sem histórico Git, e a suíte, o selo de importação e a reprodução das três memórias permanecem [nao verificado]. [nao verificado]

## 30/12 10:29 · sessao 40ea49509271 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_resolver_gaveta.py:68

Construção entregue na cópia, sem commit. Os itens (3), (4), (5)a e (6) couberam integralmente no teto. [nao verificado]

- Quadro de batidas com julgamento pelo posto atual e frase individual do alerta. `app/chamados/services/resolver_caso.py:191`
- Seleção da batida, atualização do mapa e do formulário Recusar. `app/templates/chamados/partials/_js_resolver.html:848`
- Exibição dos dois postos quando os nomes divergem. `app/templates/chamados/partials/_resolver_pessoa.html:85`
- Correção dos dois textos. `app/templates/chamados/painel_gestao.html:3`, `app/templates/chamados/resolver.html:74`

### Numstat

```text
36  11  app/chamados/services/resolver_caso.py
24   1  app/chamados/tests/test_resolver_gaveta.py
24   8  app/core/tests/test_smoke_resolver_portas.py
 5   3  app/static/js/geo-colab-map.js
 1   2  app/templates/chamados/painel_gestao.html
13   0  app/templates/chamados/partials/_js_resolver.html
12   8  app/templates/chamados/partials/_resolver_pessoa.html
 1   0  app/templates/chamados/resolver.html
```

**Produto 68/68. Testes 48/48.** [nao verificado]

### Defeitos plantados para RED-CERTO

| Decisão | Arquivo e mutação literal | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `resolver_caso.py:199` — `reverse=True` → `reverse=False` | R1, ordem das 33 batidas |
| V-2 | `resolver_caso.py:208` — `== 'dentro'` → `== 'fora'` | R1, 24 marcas de dentro |
| V-3 | `_resolver_pessoa.html:94,96` — `{% if l.batida.retratada_em %}` → `{% if False %}` | R1, retirada vira botão |
| V-4 | `geo-colab-map.js:147` — `!carregou && elemento._desenhoGps === desenho` → `!carregou` | R3, relógio anterior esconde mapa novo |
| V-5 | `_js_resolver.html:856` — `linhaGps.dataset.gpsLinha` → `recusa.elements.batida_id.defaultValue` | R3, formulário conserva o primeiro ID |
| V-6 | `_resolver_pessoa.html:93` — `max-height:25rem` → `max-height:none` | R3, quadro perde rolagem |
| V-7 | `_resolver_pessoa.html:85` — `nascimento != colab.posto.nome` → `nascimento == colab.posto.nome` | R2, divergência dos postos |
| V-8 | `resolver.html:74` — remover a frase `Os números dos botões contam casos; a lista conta pessoas.` | R4, texto ausente |

Mutante adicional de V-8 em `painel_gestao.html:3` — restaurar o include dentro do bloco `title`. R4 exige o título exato.

**Endereços dos REDs**

- R1, R2 e R4 — `app/chamados/tests/test_resolver_gaveta.py:68`.
- R3 — smoke existente adaptado para recusar a vigésima, em 1366 e 375 pixels. `app/core/tests/test_smoke_resolver_portas.py:312`

**Validação:** `ast.parse` dos três arquivos Python e `git diff --check` concluídos. Sintaxe dos templates, navegador, resultados dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

**Perguntas de lei:** 0.

## 30/12 10:19 · sessao 82259075811d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e opus verificar | onde: app/chamados/services/abertura.py:53

Diff entregue na cópia, com **31 linhas de produto e 21 de teste**. Sintaxe Python conferida. Suíte, migration e mutantes [nao verificado]. [nao verificado]

### Numstat

| Arquivo | + | − |
|---|---:|---:|
| app/chamados/models.py:57 | 5 | 0 |
| app/chamados/migrations/0065_abertura_lida_dp.py:1 | 7 | 0 |
| app/chamados/services/abertura.py:53 | 1 | 0 |
| app/chamados/services/nota.py:133 | 7 | 4 |
| app/chamados/services/painel.py:238 | 6 | 9 |
| app/chamados/services/resolver_caso.py:305 | 3 | 1 |
| app/chamados/views.py:1040 | 2 | 1 |
| app/chamados/tests/test_central_rapida.py:154 | 14 | 0 |
| app/chamados/tests/test_resolver_conversa.py:61 | 6 | 0 |
| app/chamados/tests/test_abrir_chamado_caracterizacao.py:85 | 1 | 0 |
| **Total** | **52** | **15** |

A API do celular já cria o followup da abertura por uma porta própria (`app/api/views.py:2133-2149`).

### Mutantes propostos para o RED-CERTO

| Decisão | Arquivo e troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `models.py:57` — acrescentar `default=False` a `models.BooleanField(null=True, blank=True)` | Central, linha 154 |
| V-2 | `services/abertura.py:53` — trocar `abertura_lida_dp=False if descricao.strip() else None` por `abertura_lida_dp=None` | Caracterização, linha 81 |
| V-3 | `services/nota.py:139` — trocar `lado == 'dp' and aberturas is not None` por `aberturas is not None` | Central, linha 154 |
| V-4 | `services/painel.py:242` — após `mensagens = len(pessoas_nao_lidas)`, inserir `ChamadoColaborador.marcar_aberturas_lidas(colaborador_id__in=pessoas_nao_lidas)` | Central, linha 154 |
| V-5 | `services/painel.py:240` — retirar `Q(abertura_lida_dp=False) \|` | Central, linha 154 |
| V-6 | `services/resolver_caso.py:308` — trocar `if recibo is None and chamado.abertura_lida_dp is not None:` por `if False:` | Resolver, linha 61 |

Resultado dos seis mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 10:13 · sessao cb6a6ca9a100 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/core/views_ia.py:147

Cura aplicada na cópia, com os quatro pontos de autorização. [nao verificado]

- Lote consulta `_pode_validar_lote` na prévia e na confirmação. `app/core/views_ia.py:147` e `:192`.
- Cobrança consulta `recusa_de_area` pelos chamados pais que o escritor utiliza. `app/core/views_ia.py:858`, `app/chamados/services/cobranca.py:164` e `app/chamados/views_cobrar.py:80`.
- A asserção antiga de recusa do “sim” foi preservada. `app/core/tests/test_ia_escreve_com_sim.py:236`.

### Numstat contra ee5639f369640ef23f1931de8bfd9356b14dc2bc

```text
160  0  app/core/tests/test_ia_botoes_da_proposta.py
1    1  app/core/tests/test_ia_escala_com_sim.py
9    3  app/core/tests/test_ia_escreve_com_sim.py
1    1  app/core/tests/test_ia_intake.py
59   0  app/core/tests/test_smoke_operador_botoes.py
94  33  app/core/views_ia.py
16   6  app/templates/core/_copiloto.html
```

**Produto 110/110. Testes 230/230.** Máximo de 148 colunas nas linhas acrescentadas nesta intervenção. [nao verificado]

### Quatro defeitos a plantar

Teste comum aos quatro `test_lote_recortado_e_cancelavel`, em `app/core/tests/test_ia_botoes_da_proposta.py:102`.

| Defeito | Trecho literal a retirar integralmente | Asserção que deve cair |
|---|---|---|
| Prévia do lote — `views_ia.py:147` | `if recusa := _pode_validar_lote(request):`<br>`    return dados.update(resposta=recusa, motivo='sem_permissao')` | `:143`, DP/lote |
| Gravação do lote — `views_ia.py:192` | `if recusa := _pode_validar_lote(request):`<br>`    return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` | `:147`, DP/lote |
| Prévia da cobrança — `views_ia.py:876` | `if recusa := _recusa_cobranca(request, colab):`<br>`    return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` | `:143`, DP/cobrança |
| Gravação da cobrança — `views_ia.py:924` | `if recusa := _recusa_cobranca(request, colab):`<br>`    return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` | `:147`, DP/cobrança |

LEI-AKITA: origem=app/core/views_ia.py:147, testemunha=_pode_validar_lote e recusa_de_area, RED=test_ia_botoes_da_proposta:102, quem-mais-le=app/chamados/views_cobrar.py:80 e :458, juizes novos=0, padrao=Single Source of Truth.

Validação estática de sintaxe e `git diff --check` concluídas. RED, mutantes, suíte e equivalência para pendências órfãs [nao verificado]. [nao verificado]

## 30/12 10:13 · sessao 63f87a2f2daa · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: prova da sessão e liberação da A-4 | onde: app/ponto/services/cluster_espurio.py:144

Diff gravado na cópia. Sintaxe Python e `git diff --check` conferidos. Resultado da suíte [nao verificado]. [nao verificado]

### Numstat desde `af5ba51c5332ac08d0a4441f19547f51f2ff2c0b`

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 400 | 400 |
| Testes | 500 | 500 | [nao verificado]

### A-1 a A-7

| Decisão | Resultado |
|---|---|
| A-1 | Tranca e arquivo lidos em um `UNION ALL`, compartilhando o memo existente. `ponto/services/fechamento.py:1849`, `chamados/juizes.py:1229`. Tetos de 56, 148 e 225 [nao verificado]. |
| A-2 | `medir_arquivo` consulta `qs_na_fila`. `chamados/services/competencia_trancada.py:224`. |
| A-3 | Leitura financeira declarada no selo O44. `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:370`. |
| A-4 | **Bloqueada pelo brief.** O rótulo pertence ao produto em `ponto/services/cluster_espurio.py:144`, fora da lista. A via merece exclusão por arquivamento administrativo. |
| A-5 | Dublês corrigidos na matriz Resolver, OS6, juiz de eventos e sinal da âncora. |
| A-6 | O verdadeiro causador restaura a migration 0064. Corrigido para 0065 em `chamados/tests/test_origem_mensagem_dp.py:32`. |
| A-7 | Diff desta volta restrito à leitura, aos contratos e aos testes. | [nao verificado]

A-1 e A-6 exigiram editar dois arquivos além dos enumerados no brief, respectivamente a autoridade existente da tranca e o teste responsável pela restauração do schema. [nao verificado]

### Conferência das falhas de x_2 por leitura

Todas as previsões de aprovação abaixo aguardam a suíte [nao verificado]. [nao verificado]

**Restauração do schema — `chamados/tests/test_origem_mensagem_dp.py:32`**

- `test_frota_repetida_so_avanca_controle`
- `test_mesma_fotografia_mesmas_linhas_e_controle`
- `test_foto_permanece_quando_callback_posterior_ao_commit_falha`

**Selo O44 — `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:370`**

- `test_quem_le_a_tranca_em_producao`
- `test_r6_o44_registra_a_porta_e_rejeita_recorte_do_cartorio`

**Argumento `perguntas` — `escala/tests/test_signal_ancora.py:146-150`**

- `test_MORDE_dia_civil_da_conversa`
- `test_RED_avulso_em_lote_preserva_conversa_da_E1`

**Nomes ausentes — `ponto/tests/test_juiz_unico_eventos.py:140-141`**

- `test_f4n_c6_em_lote_respeita_o_instante_inclusivo`
- `test_rf4_5_c6_e_leitura_singular_concordam_nas_tres_janelas`
- `test_rf4_7_c6_reusa_o_cache_da_entrada_publica_turnos`

**OS6 — `chamados/juizes.py:1229` e `ponto/tests/test_os6_turno_aberto_saida.py:517`**

- `test_RED_e2_retem_setembro_entregue_e_processa_novembro`
- `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa`

**Constante de fechamento — `ponto/tests/test_resolver_f1a.py:1308`**

- `test_r10_silencio_selecionado_pela_c7_sem_lavra_humana`

**Família ResolverHora — `chamados/juizes.py:1229` e `ponto/tests/test_resolver_passa_na_frente.py:218`**

- `test_corrigir_hora_exportada_relavra_o_dia`
- `test_devolver_hora_exportada_relavra_o_dia`
- `test_encerrar_silencio_exportado_relavra_o_dia`
- `test_f6_da_outra_competencia_sem_txt_recusa_o_plantio_overnight`
- `test_r2_saida_declarada`
- `test_r3_correcao_implausivel_desfaz_resposta_nota_e_log`
- `test_r5_volta_declarada_no_marco_oposto_tem_as_duas_horas_na_recusa`
- `test_r6_overnight_respeita_competencia_do_turno`
- `test_r8_reenvio_da_validacao_nao_repete_batida_carimbo_ou_log`

**Família MatrizResolver — mesma correção em `ponto/tests/test_resolver_passa_na_frente.py:218`**

- `test_c1_abertas_encerradas_com_celula_e_tres_trilhas`
- `test_c2_resposta_posterior_preserva_o_silencio_do_resolver`
- `test_c3_viva_com_resposta_segue_sem_oferta`
- `test_c4_branco_recusa_abertas_avulso_e_lote_e_dia_sem_pergunta_passa`
- `test_c6_competencia_corrente_segue_sem_oferta`
- `test_c7_historico_ate_o_fim_da_competencia_com_celula_admin`
- `test_c7_historico_publica_o_estado_da_pergunta`
- `test_r1_tranca_do_acervo_recusada_pelo_c20_antes_da_escrita`
- `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve`
- `test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao`

**Família SaidaNoturnaC48 — herda o dublê corrigido em `ponto/tests/test_resolver_f1a.py:65-68`**

- `test_RED_resolver_desfaz_correcao_plausivel_recusada_pela_data`
- `test_RED_resolver_recusa_hora_implausivel_antes_da_data` (23:15 e 25:99)
- `test_resolver_corrige_com_pedido_completo_e_sem_disputa_de_data`
- `test_resolver_desfaz_correcao_implausivel_e_sua_trilha`
- `test_resolver_recusa_cartao_trocado_sob_a_trava_da_correcao`
- `test_resolver_recusa_hora_fora_do_formato_antes_de_gravar_data`
- `test_resolver_recusa_sem_declaracao_antes_de_gravar_data`
- `test_resolver_recusa_sem_motivo_antes_de_gravar_data`

**Família ResolverGrade — herda o mesmo dublê em `ponto/tests/test_resolver_f1a_grade.py:113-116`**

- `test_RED_resolver_dia_oculta_validar_com_pendencia_admin`
- `test_g1_entrada_oferecida_mostra_a_hora_declarada_e_a_acao_do_juiz`
- `test_g2_pergunta_muda_mostra_a_espera_sem_acao`
- `test_g3_c20_barra_o_dia_mesmo_depois_de_toque_humano`
- `test_g4_post_do_formulario_chega_ao_escritor_da_c1`
- `test_g5_a_grade_segue_a_resposta_de_c19_e_da_testemunha`

**Desempenho — `chamados/juizes.py:1227-1230`**

- `test_calendario`
- `test_registrar_batida_com_1_furo_vivo_que_fica`
- `test_registrar_batida_com_3_furos_vivos_que_ficam`

A consulta separada saiu. A redução efetiva nos três caminhos permanece [nao verificado].

**Contagem — `chamados/services/competencia_trancada.py:224`**

- `test_toda_contagem_por_status_de_pendencia_le_o_juiz_ou_esta_declarada`

**Pendentes da A-4 — `ponto/services/cluster_espurio.py:144`**

- `test_RED_rotulo_fiel_por_via_exata`
- `test_contrato_declara_universo_e_excluidos_com_motivo`

### Mutantes para a sessão

| Arquivo e linha | Trecho literal → troca | RED esperado |
|---|---|---|
| `chamados/juizes.py:1227` | `if chave not in memo:` → `if chave not in memo or so_arquivo:` | `test_RED_tranca_e_arquivo_compartilham_uma_consulta` |
| `chamados/juizes.py:1229` | `com_arquivo=True` → `com_arquivo=False` | `test_RED_03_excecoes_e_silencio_nas_listas` |
| `chamados/services/competencia_trancada.py:224` | `qs_na_fila(_base=ChamadoColaborador.objects.filter(pk__in=ids))` → `ChamadoColaborador.objects.filter(pk__in=ids)` | `test_RED_02_previa_sem_escrita` |
| `chamados/tests/test_origem_mensagem_dp.py:32` | `0065_competencia_arquivada` → `0064_origem_mensagem_dp` | Três erros de schema de x_2 |

Certificação RED e mutantes pela sessão [nao verificado].

_8783 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
