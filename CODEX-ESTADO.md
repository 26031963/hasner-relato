# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:22** · publicado em **20/12/2026 15:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 15:22 · sessao e6d974588f24 · - · - · origem=Ronald (tmux)

RESUMO: achado | próximo: consolidar ordens incompatíveis de Posto, Empresa, Colaborador, vínculo e célula | onde: app/colaboradores/services/feriado_do_posto.py:325-372; app/ponto/portas/celula.py:267-282.

Inventário de férias, Posto e calendário de feriados entregue ao agente principal, incluindo portas HTTP, serviços, comandos, crons, guardas, efeitos transacionais e referências.

Destaques:

- `sincronizar_feriado_admin` decide pela fotografia anterior à trava. O serviço escritor possui atomic, mas não relê cargo, marca ou vínculo antes do UPDATE. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73; app/colaboradores/services/vinculo.py:896-930.
- A marca do Posto trava primeiro o Posto e pode alcançar Colaborador, chamados, vínculo e células. app/colaboradores/services/feriado_do_posto.py:325-373.
- Férias utiliza travas próprias de agendamento e ciclo aquisitivo, adquirindo Empresa e Colaborador posteriormente quando materializa ausências. app/ferias/services.py:646-650; app/ponto/services/ausencia.py:115-125,1625.
- As confirmações de férias têm precondições verificadas antes da trava que o escritor não revalida integralmente. app/ferias/views.py:946,994-995; app/ferias/services.py:903-929.
- O backfill das origens das férias trava agendamentos e períodos por JOIN, depois ausências, com releitura e recusa caso apareçam origens novas. app/ponto/services/ausencia.py:1935-1959.

A ocorrência dessas concorrências em produção permanece [nao verificado]. Nenhum arquivo foi alterado.

## 20/12 15:22 · sessao d05f953d7472 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ampliar ARQUIVOS para adequar os dublês existentes | onde: app/chamados/tests/test_e3_r3_c11_sem_banco.py:231

**Construção interrompida conforme D6.** A cura exige adequação de testes fora da lista autorizada. [nao verificado]

| Arquivo adicional | Motivo |
|---|---|
| `app/chamados/tests/test_e3_r3_c11_sem_banco.py:231–256` | D3 exige releitura sob trava real. O teste simula a transação e a aquisição da trava, sem fornecer a releitura. |
| `app/chamados/tests/test_e3_r3_c6_sem_banco.py:295` | A testemunha do predicado compartilhado fornece um colaborador sem filiação empresarial, necessária à conferência de D1. |

D4 está localizado. A asserção antiga permanece em `app/ponto/tests/test_tela_gestao_he_filtros.py:392`, enquanto o texto atualizado está em `app/templates/relatorios/index.html:130`.

**Nenhum arquivo alterado.** D1–D5, T6d–T6h e mutantes pendentes de construção e certificação [nao verificado].

A leitura de `app/folha/tests/test_consumidores_competencia_paga.py:520–670` excedeu a janela solicitada, sem justificativa prévia.

## 20/12 15:22 · sessao b64900449426 · - · - · origem=Ronald (tmux)

Leitura de ausência, registro de batida, cadastro futuro, justificativas, cobertura, geofence, Pautas e comandos relacionados enviada ao agente principal, com referências por porta.

Principais inversões identificadas:

- Regularização de turno órfão escreve Justificativa antes da aquisição de Colaborador, enquanto a aprovação individual trava Colaborador antes da Justificativa. `app/ponto/services/regularizacao.py:88-116`, `app/ponto/services/justificativa.py:319-333`.
- Cobertura passada pode atualizar Pauta e ContadorPauta antes da catraca de chamados, enquanto o escalonamento de ausência adquire Colaborador antes de escrever Pauta e contador. `app/ponto/services/cobertura.py:292-327`, `app/ponto/services/ausencia.py:1438-1500`, `app/pautas/services.py:382-396`.
- Cadastro futuro trava CelulaDia antes da regeneração. A aquisição posterior de Colaborador depende do ramo executado e permanece [não verificado]. `app/ponto/services/cadastro_futuro.py:31-66`, `app/ponto/portas/celula.py:267-279`.

Ocorrência simultânea em produção e impactos financeiros [não verificado]. Nenhuma alteração realizada.

## 20/12 15:22 · sessao e3a9a30bf239 · - · - · origem=Ronald (tmux)

**Achado prioritário:** a recusa de mudança de escala adquire VinculoEscala → CelulaDia → Colaborador, na mesma transação. A sequência decorre de `app/chamados/services/acoes_chamado.py:143-157` e `app/colaboradores/services/vinculo.py:1053-1073`. A ocorrência simultânea em produção é [nao verificado].

**ContadorPauta:** o fechamento S143 adquire o contador DP antes das âncoras advisory ordenadas e da escrita das pautas, após a transição do chamado (`app/chamados/services/fecho_runtime.py:130-141`, `164-174`, `181-188`). As demais rotas de pauta seguem a escrita normal de Pauta → atualização do contador (`app/pautas/services.py:203`, `392`).

**Guardas ausentes relevantes:** relavra de veredito e via, notas e regularizações possuem escritores sem aquisição própria registrada de Colaborador (`app/chamados/veredito_lavrado.py:240-250`, `263-288`, `app/chamados/services/relavra_via.py:106-127`, `app/chamados/services/nota.py:103-110`, `app/chamados/services/regularizacao_ext.py:265-277`, `334-368`). O erro efetivamente ocorrido em produção é [nao verificado].

O inventário detalhado das portas, respectivas linhas, efeitos, releituras e arquivos examinados foi enviado ao agente principal. A cobertura integral das janelas restantes dos arquivos longos é [nao verificado]. Nenhum arquivo foi alterado.

## 20/12 15:22 · sessao 7cf33efb5d14 · - · - · origem=Ronald (tmux)

**Pautas e ContadorPauta**

O fluxo comum é `Pauta INSERT/UPDATE → trilha → ContadorPauta UPDATE`. O fecho E4B adquire `ContadorPauta → advisory da âncora → Pauta INSERT`, salvo quando a transição anterior já emitiu pauta. Existe inversão de ordem entre entidades. A ocorrência de deadlock entre essas portas está [nao verificado]. `app/pautas/services.py:203–211,238–241,270–274,295–299,317–320,390–395`; `app/chamados/services/fecho_runtime.py:103–139`.

**Referências comuns para a tabela**

- E — `escrever`: atomic `services.py:175`, Pauta INSERT `:203–207`, trilha `:209`, lavrar `:211`.
- L — `marcar_lida`: atomic `:226`, Pauta UPDATE `:238`, lavrar `:241`.
- F — `marcar_feita`: atomic `:255`, Pauta UPDATE `:270`, lavrar `:274`.
- S — `marcar_feita_pelo_sistema`: atomic `:278`, Pauta UPDATE `:295`, lavrar `:299`.
- C — `cancelar`: atomic `:303`, Pauta UPDATE `:317`, lavrar `:320`.
- Em todos, `lavrar`: ContadorPauta `get_or_create :390–391`, UPDATE `:392–395`. Trilha síncrona `:407–411` e `app/core/observ.py:143–152`. Os COUNT da lavra são avaliados antes do UPDATE do contador.
- FK Pauta→Pauta pai `app/pautas/models.py:101–102`, Pauta→User `:78–80,106–108`, Contador→User `:159–160`. A âncora é string `:83–88`, inclusive para Colaborador, chamado, Posto, dia e competência. Momento exato da checagem FK SQL [nao verificado].

Todos os `services.py` acima são `app/pautas/services.py`.

| Porta | Ordem e transação | Cadastro sob trava e guarda | Efeito e agente |
|---|---|---|---|
| POST escrever | E, `app/pautas/views.py:72–88` | Não. Remetente/setor `services.py:42–67`; dia lê C/Celula antes do INSERT `:191–192,449–471`; valida destino e âncora `:180–187` | Trilha interna, pessoa |
| POST lida | L, `views.py:93–96` | Não. Pauta lida antes do atomic, guarda destinatário/lida `services.py:236,245–252` | Trilha interna, pessoa |
| POST feita | F, `views.py:101–104` | Não. Guarda destinatário/feita `services.py:263–269` | Trilha interna, pessoa |
| POST responder | E com FK pai, `views.py:109–115`, `services.py:215–224` | Não. Pai lido antes do atomic | Trilha interna, pessoa |
| POST cancelar | C, `views.py:120–124` | Não. Guarda autor/feita/cancelada `services.py:311–316` | Trilha interna, pessoa |
| Serviço `marcar_feita_pelo_sistema` | S | Não. Testa `pauta.feito_em` antes UPDATE `services.py:292–295` | Trilha interna, sistema |
| Serviço `travar_contador` | Contador GOC `:374`, S4U `:375–376`, atomic sem savepoint `:373` | N/A, exclusivo contador; chamado por fecho E4B `fecho_runtime.py:131` | Sistema |
| Serviço `lavrar` e cron `lavrar_pautas` | Contador GOC `:390`, UPDATE `:392`; cron sem atomic externo `management/commands/lavrar_pautas.py:24–52` | Não. Contagem antes UPDATE `:392–395`; guarda `--apply` | Cron 5min `app/config/crons.py:417` |
| `escrever_semanal` | E ou S por item `app/pautas/semanal.py:227–233,277–280` | Não. contadores recebidos, dedup `:240–243`, Empresa lida `:275` | Trilha interna, cron, chamadas `app/escala/services/fase_12x36.py:257`, `app/ponto/services/vigia_ausencia.py:274` |
| `suporte_hasner --responder` | E com pai, opcional F em atomic separado `management/commands/suporte_hasner.py:127–141` | Não. Pauta lida `:119–125`, autor/destinatário nos serviços | Pessoa por comando |
| `suporte_hasner --feita` | F `:143–150` | Não. Igual anterior | Pessoa por comando |
| `suporte_hasner --instalar` | Setor INSERT e FK Empresa `:69–82`, Group e Setor UPDATE `app/colaboradores/signals.py:9–32`, vínculo User/Group `:89–94`; sem atomic conjunto | Não. Empresa lida `:75–80`. `app/colaboradores/services/estrutura.py:110–113`; FK Empresa `app/colaboradores/models.py:604` | Pessoa. Cron usa apenas `--fila`, `app/config/crons.py:809` |
| `pauta_pago_x_devido_exportada --escrever` | C por `_PD.trava_na_ordem` `:202` (`app/chamados/models.py:3304,3306`) → FechamentoMensal S4U `:205` → E cabeça `:216` → Contador → E filhas `:220`; atomic `:198` | Parcial. Hash gravado conferido `:208`, dedup `:211`, não relê C/Empresa/entrega/devido do plano `:102–143`. `exigir_colaboradores_travados` caberia após `:202`. | Arquivo de reversão antes `:160` e dentro atomic `:226`. Pessoa, ato único `app/config/crons.py:918–921` |
| `pauta_pago_x_devido_exportada --reverter` | C (cancelar) por pauta `:269–296` | Não. Marca/schema/estado antes do atomic `:277–293` | Pessoa |
| `pauta_folga_nao_definida_exportada` | E cabeça `:134` → Contador → E filhas `:139`; atomic `:133` | Não. Empresa/entrega/dias/nomes `:92–119`, dedup `:125` antes atomic | Reversão em arquivo dentro atomic `:137,142`; ato único `app/config/crons.py:912–915` |
| `pauta_folga_nao_definida_exportada --reverter` | C (cancelar), por item `:48–65` | Não. Estado lido antes do atomic | Pessoa |
| `pauta_dia_em_aberto` / `--completar` | E cabeça `:139` e filhas `:142`, ou filhas `:127`; atomics separados | Não. Empresa/passivo `:96–106`, dedup `:107,117` antes | Pessoa, ato deploy `app/config/crons.py:1367–1370` |
| `avisar_quebra/recuperacao` | E ou S por item, `app/core/services/crons_quebrados.py:57–83`; comando `app/core/management/commands/cron_quebrado.py:22–38` | Não. Empresa `:67`, dedup `:63` | Cron/evento `bin/cron_run.sh:29–35` |
| `alarme_arvore` | E `:50` ou S `:32`, `app/core/management/commands/alarme_arvore.py` | Não. Dedup `:29`, Empresa `:45` | Vigia hora em hora `app/config/crons.py:1291–1293`, `bin/vigia_arvore.sh:173,182` |
| `alarme_esteira` | E `:54` ou S `:31`, `app/core/management/commands/alarme_esteira.py` | Não. Dedup `:39`, Empresa `:49` | Vigia 10min `app/config/crons.py:1282–1284`, `app/core/esteira_vigia.py:941` |
| API batida → `cobrar_supervisao` | E `app/ponto/services/afastado_avisa.py:74–78`, API `app/api/views.py:419–422`, `views_core.py:403–406` | Não. Afastamento/situação `afastado_avisa.py:21–44`, dedup `:62–68` | Pessoa, catch/log de exceção `:80–83`. Zona inviolável. |

Os caminhos de comando da tabela abaixo de suporte são `app/pautas/management/commands/<nome>.py`.

**Emissores de chamados**

- `pauta_cadastro_sem_turno`: atomic e C `app/chamados/services/fabrica_da_celula.py:383–384`, dedup sob C `:386`, E `:393–396`. Guarda de C caberia depois de `:384`. Cadastro/condição anterior não relidos `:203–207,390–391`.
- `pauta_dp_do_limbo_exportado`: dedup `:278`, E `:280–286`, sem atomic/C próprio. A condição da célula e empresa entregue é anterior `:216–234`, dedup histórico por motivo `:253–267`.
- `perguntar_por_eventos`: cron `app/config/crons.py:429`, atomic e C `app/chamados/reconciliador.py:1713–1718`, relê C e depois Celula/C/Empresa `app/chamados/services/fabrica_da_celula.py:300–303`; loop por dias. Pode emitir Pauta/Contador em um dia e adquirir D/Ch por outro. Ordem invertida em relação ao fecho E4B, cuja transição adquire Ch antes da Pauta/Contador. Mesmo dono fica serializado pelo C. Ciclo com outros donos [nao verificado]. Outros chamadores da fábrica `app/chamados/management/commands/backfill_fio_morto_e4b.py:232`, `app/ponto/services/cartorio.py:1180`.
- `passivo_validado.reparar`: atomic `app/chamados/services/passivo_validado.py:431`, trava plantio `:436`, reread Pergunta, C/Empresa, Celula `:437–445`, reconfere entrega `:443` e classificação `:445`, planta `:541`, regen `:548`, Pauta `:555/562`. Cabeça E `:256–258`, Contador, filhas E `:259–262`. C/Ch precedem contador no caminho de plantio. `pauta_de_quem_saiu` standalone `:266–295` dedup/E sem C ou atomic próprio. `_pauta_da_competencia` também chamado pelo recálculo de exportada `app/ponto/services/fechamento.py:613–625,1548,1751`.
- `competencia_trancada.encerrar`: atomics por chamado/disputa `app/chamados/services/competencia_trancada.py:207,222`, Pauta posterior `:237,259`, dedup e relatório anterior `:188–192,247`, sem C próprio na emissão final.
- `resposta_tardia.receber`: lê status/Celula antes `app/chamados/services/resposta_tardia.py:34–48`, nota `:51` e E `:65` sem atomic próprio, depende do chamador.

**Inversões e cadastro**

A distinção entre Pauta nova e Pauta existente é relevante. O E4B faz INSERT de Pauta nova após Contador. Cancelar/lida/feita atualizam pauta existente antes do Contador. A ordem invertida é provada em `app/chamados/services/fecho_runtime.py:131–139` e `app/pautas/services.py:238–241,270–274,295–299,317–320`. Um ciclo pelas mesmas linhas SQL e simultaneidade efetiva de produção estão [nao verificado]. Os comandos de cabeça/filhas e passivo ainda realizam Pauta→Contador→Pauta dentro do mesmo atomic.

`lavrar` pode sobrescrever contagem antiga porque COUNT ocorre antes de UPDATE `app/pautas/services.py:392–395`, concorrendo com cada escrita e com o cron. A lavra concorrente já produz dano real [nao verificado].

`feita` e `cancelar` podem decidir pelo mesmo estado anterior e ambas gravarem, associando os dois carimbos à mesma linha. Lida/feita concorrentes podem sobrescrever datas. As releituras são posteriores ao UPDATE `app/pautas/services.py:263–274,311–320,236–241`. Efeitos reais em produção [nao verificado].

O guardião de Colaborador não cabe genericamente nas Pautas comuns porque nenhuma trava de C foi adquirida e a âncora admite objetos sem dono individual (`app/pautas/models.py:32–43,83–88`; `app/pautas/services.py:175–321`). Serve para os caminhos que já possuem C travado, como comando pago x devido `:202` e fábrica cadastro `:384`. A guarda apenas verifica registro e não substitui releitura `app/chamados/services/trava_do_colaborador.py:92–116`.

**Inventário de leitura**

- Todos escritores de `app/pautas/`: `services.py`, `views.py`, `models.py`, `semanal.py`, `urls.py`, `context_processors.py`, `management/commands/{lavrar_pautas,pauta_dia_em_aberto,pauta_folga_nao_definida_exportada,pauta_pago_x_devido_exportada,suporte_hasner}.py`. Varridos `apps.py`, `__init__.py` e `migrations/0001_initial.py` por rg. `migrations/0002,0003` e testes sem leitura de janela.
- Chamadores/janelas: `app/core/services/crons_quebrados.py`, `app/core/management/commands/{alarme_arvore,alarme_esteira,cron_quebrado}.py`, `app/core/observ.py`, `app/core/utils.py`, `app/api/views{,_core}.py`, `app/api/views_mensageria.py`, `app/chamados/services/{fecho_runtime,fabrica_da_celula,passivo_validado,competencia_trancada,resposta_tardia,trava_do_colaborador}.py`, `app/chamados/models.py`, `app/chamados/reconciliador.py`, `app/config/crons.py`, `app/colaboradores/{models,signals}.py`, `app/colaboradores/services/estrutura.py`, `app/ponto/{registro_batida.py,services/afastado_avisa.py,services/cartorio.py,services/fechamento.py}`.
- `api_mensageria_pautas` exclusivamente leitura `app/api/views_mensageria.py:1327–1367`; context processor escreve apenas cache `app/pautas/context_processors.py:24–34`.
- Fronteiras exteriores ao recorte identificadas por rg, sem auditoria integral: `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py`, `app/folha/management/commands/pre_fechamento.py`, `app/ferias/management/commands/pautas_de_ferias.py`, `app/ponto/services/{pautas_do_esmeril,autorizacao_he_periodo,pautas_dos_deslogados,pautas_dos_discordantes,ausencia,vigia_ausencia,cobertura,afastado_avisa,fechamento}.py`, `app/escala/services/fase_12x36.py`. Provas integrais dessas fronteiras [nao verificado].

## 20/12 15:22 · sessao 58f54353cfda · - · - · origem=Ronald (tmux)

Classificação de 77 laudos entre 06 e 12/12:

| Data | Causal | Menção/outra | Insuficiente | Fora do domínio |
|---|---:|---:|---:|---:|
| 12/12 | 5 | 3 | 3 | 5 |
| 11/12 | 18 | 20 | 10 | 1 |
| 10/12 | 1 | 4 | 1 | 1 |
| 06/12 | 1 | 1 | 3 | 0 |
| **Total** | **25** | **28** | **17** | **7** |

Identifiquei 19 defeitos distintos nos trechos, incluindo três casos limítrofes explicitados ao agente principal. Quatro envolvem ordem interentidades. Nenhum dos 19 possui evidência suficiente de prevenção somente por `exigir_colaboradores_travados`. A guarda verifica o registro da trava de C, conforme `app/chamados/services/trava_do_colaborador.py:92–100`.

A ordem Empresa → Colaborador já está expressa em `app/folha/export.py:599–619`, com conferência opcional da precedência em `app/folha/export.py:650–672`. A cobertura permanece divergente no passivo, que toma Colaborador antes de alcançar a regeneração que pode pedir Empresa (`app/chamados/services/passivo_validado.py:426–445`, `app/ponto/portas/celula.py:263–280`).

Encaminhei ao agente principal a classificação individual dos 77 laudos, os 19 defeitos, respectivas portas, referências e verificações da cópia. Impacto em produção [nao verificado].

## 20/12 15:22 · sessao 76dc72d7e33f · - · - · origem=Ronald (tmux)

- Portas humanas e API inventariadas por rota e encaminhamento aos serviços, com referências enviadas ao agente principal. A abertura, cobrança, arquivamento e certas atualizações de contexto usam dados lidos antes da trava.
- `arquivar_lote` e `arquivar_prescritos` adquirem travas por chamado dentro de uma transação abrangente, podendo adquirir o segundo Colaborador depois do primeiro Chamado. Respectivamente, `app/chamados/views_arquivar.py:146-159` e `app/chamados/management/commands/arquivar_prescritos.py:91-101`, via `app/chamados/models.py:529-540`.
- A limpeza de token FCM constitui escritor indireto de Colaborador sem a guarda de travas. `app/chamados/fcm_utils.py:30-43`, `app/colaboradores/fcm.py:49-60`, `app/colaboradores/services/colaborador.py:164-173`.
- A regularização externa possui operações independentes sem trava do Colaborador para editar itens, enviar, recusar e confirmar inicialmente. Sua materialização adquire Colaborador, Disputa, Chamado e Pergunta antes de escrever batidas e concluir o lote. `app/chamados/services/regularizacao_ext.py:104-209,265-278,334-368`.
- Comandos agendados e manuais, respectivos caminhos de escrita, arquivos examinados e limites da leitura foram enviados ao agente principal. Nenhuma escrita foi executada. A concorrência efetivamente ocorrida em produção permanece [nao verificado].

## 20/12 15:21 · sessao 545eb4c4f214 · - · - · origem=Ronald (tmux)

Entreguei ao agente principal as portas de cadastro, vínculo, comandos e serviços públicos com respectivas referências.

As inversões confirmadas incluem:

- **Vínculo → Empresa → Colaborador**, na regeneração quando existe cobrança viva, contra **Colaborador → Vínculo** no desligamento. `vinculo.py:313,358`, `ponto/portas/celula.py:267-280`, `desligamento.py:158,232`.
- **Vínculo → CelulaDia → Colaborador**, na recusa do aceite de escala. `chamados/services/acoes_chamado.py:142-155`, `vinculo.py:1056-1062`.
- **Colaborador → Empresa**, no comando `normalizar_identificadores.py:106-112`, contra **Empresa → Colaborador**, em `ponto/portas/celula.py:277-279`.
- **Posto → Colaborador → Disputa → Chamado → Pergunta**, pela revalidação disparada após salvar posto em transação. `estrutura.py:66-78`, `signals.py:71-82`, `chamados/models.py:2516-2525`.

A coexistência efetiva dessas transações em produção, a distribuição dos bloqueios e os prejuízos financeiros são [nao verificado]. A leitura não alterou arquivos.

## 20/12 15:21 · sessao 6aacef5b482a · - · - · origem=Ronald (tmux)

Escopo de `app/escala/` entregue ao agente principal, incluindo os escritores de folgas, templates, vínculos automáticos, réguas, propostas e feriados, com as referências das travas transitivas.

Inversões estruturais verificadas:

- Plano de Folgas adquire Empresa → Colaborador → Vínculo, enquanto a materialização da foto pode adquirir Vínculo → Empresa → Colaborador quando há cobrança viva. `app/escala/views_plano_folgas.py:119-124`, `app/escala/folgas.py:173-176`, `app/ponto/portas/celula.py:267-279`.
- A regeneração futura adquire CelulaDia antes de eventual trava de Colaborador pela renovação do contexto de chamado órfão. A edição humana adquire Colaborador antes de CelulaDia. `app/ponto/services/cadastro_futuro.py:30-33`, `app/ponto/management/commands/gerar_celulas.py:252-264`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-541`, `app/ponto/portas/celula.py:727-737`. A existência de cobrança futura que satisfaça esse caminho em produção é [nao verificado].

A simultaneidade efetiva, incidência de bloqueios por porta e consequências financeiras em produção são [nao verificado].

Nenhuma escrita realizada. Inventário das janelas lidas e arquivos pendentes enviado ao agente principal.

## 20/12 15:21 · sessao bde2294316ca · - · - · origem=Ronald (tmux)

13/12 — 45 laudos examinados. Classificação pela evidência do anexo x_2, cuja numeração original está [nao verificado].

- 16 laudos com causa transacional ou concorrente demonstrada.
- 15 defeitos distintos, sendo 9 de ordem invertida, 3 de efeito fora da transação e 3 de atomicidade.
- 8 defeitos exigem ordenação entre entidades. O nono exige ordenar colaboradores por PK.
- 4 defeitos potencialmente evitáveis por veto de `exigir_colaboradores_travados`, 10 que a guarda não resolve e 1 insuficientemente documentado.
- 12 laudos de menção ou outro defeito, 14 de infraestrutura e 3 com evidência insuficiente.

O inventário individual, referências, deduplicação e ressalvas sobre as versões foram encaminhados ao agente principal.

## 20/12 15:21 · sessao f249f16122f8 · - · - · origem=Ronald (tmux)

Folha concluída em leitura. As portas com travas de entidades do escopo e suas dependências foram encaminhadas ao agente principal.

- A geração do TXT adquire Empresa e depois escreve FechamentoMensal. A decisão de aprovação e os dados cadastrais são lidos antes do UPDATE do mensal (`app/folha/views.py:145-243`, `app/folha/export.py:612-618`, `app/ponto/services/fechamento.py:1621-1630`).
- O pré-fechamento escreve Pauta antes de ContadorPauta, ordem inversa à do agrupador de recusas dos chamados (`app/folha/management/commands/pre_fechamento.py:85-113`, `app/pautas/services.py:278-299,390-395`, `app/chamados/services/fecho_runtime.py:130-142`). O conflito efetivo sobre uma mesma linha de Pauta e sua ocorrência em produção são [nao verificado].
- O código também contém escritores indiretos com FK para Empresa, incluindo integração, rubricas, exportação e retrato (`app/folha/models.py:50-54,77,233,343-345`).

Dados de bloqueios e dinheiro efetivamente afetado por cada porta em produção permanecem [nao verificado].

## 20/12 15:20 · sessao 34161990c5ca · - · - · origem=Ronald (tmux)

Classificação de 17 a 14/12: **58 laudos**, sendo 18 com causa demonstrável de concorrência ou fronteira transacional, 17 de infraestrutura e 23 com mera menção, defeito de outra natureza ou evidência insuficiente [nao verificado].

Identifiquei 19 defeitos nos 18 laudos, antes da deduplicação com os laudos de 13/12. Distribuição:

- Ordem invertida: 4.
- Cadastro ou estado anterior à trava: 4.
- Efeito fora da transação: 2.
- Trava ausente: 5.
- Outra causa concorrente ou transacional: 4.

A guarda poderia impedir um caso de escrita sem Colaborador travado. Nos outros 18, sua utilização isolada não assegura a cura. A guarda verifica o conjunto registrado na transação, conforme `app/chamados/services/trava_do_colaborador.py:92-100`. Doze defeitos envolvem ordem entre entidades ou proteção compartilhada.

Confirmações relevantes no hash:

- Invalidação do fechamento e previsto continua com corrida entre consulta da guarda e `UPDATE`. `app/ponto/services/fechamento.py:2007-2079`.
- Os ciclos do admin de Justificativa são específicos da candidata. O admin atual é somente leitura. `app/ponto/admin.py:19-23`, `app/core/admin.py:59-66`.
- Passivo validado continua adquirindo Colaborador antes da REGEN, cujo regenerador pode pedir Empresa. `app/chamados/services/passivo_validado.py:430-449`, `:544-551`, `app/ponto/portas/celula.py:272-278`.
- O espelho de férias agora adquire os donos. `app/ponto/services/ausencia.py:1618-1622`.
- Aprovação, reabertura e restauração do fechamento continuam sem adquirir a trava de Empresa nas próprias portas. `app/ponto/services/fechamento.py:1621-1676`, `:1738-1751`.

Inventário individual e referências enviados ao agente principal. Nenhuma escrita ou consulta à produção executada.

## 20/12 15:17 · sessao 3d0b048bb129 · O38 · construtor · origem=Code

RESUMO: achado 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/chamados/services/validacao.py:1262

## Entrega

D1–D8 implementadas nos nove arquivos autorizados. A checagem de sintaxe dos sete arquivos Python passou, assim como `git diff --check`. [nao verificado]

Suíte, execução dos REDs, morte dos mutantes e comportamento em produção [nao verificado]. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| D1 | Retorno por PK em `desfechos`, incluindo o par. A chave adicional `validacoes` transporta a identidade do ato de validação. `app/chamados/services/validacao.py:711,834,905,985` |
| D2 | Agrupamento pelo dono do erro e pela tradução da causa própria. Erros sem dono continuam contabilizados. `app/chamados/services/validacao.py:994` |
| D3 | Mensagem própria e erros das irmãs disponíveis separadamente para os agregadores. Detalhe e fio recebem também o aviso nos retornos recusados. `app/chamados/services/acoes_disputa.py:34` |
| D4 | Seleção original conservada e releitura final sob trava. A composta, C6 e L-130 determinam o recibo, incluindo a exclusão da validação desfeita ou substituída por outro ato. `app/chamados/views_cobrar.py:209,239` |
| D5 | Contagem compartilhada com o inline. Irmã validada pelo par entra na contagem. `avisos` é opcional e tem três leitores. `app/chamados/services/validacao.py:1262,1339,1373`, `app/chamados/views_cobrar.py:306`, `app/templates/chamados/partials/_lote_preview.html:10`, `app/core/views_ia.py:206` |
| D6 | Um toast apresenta contagem, avisos consolidados e motivos próprios. `app/templates/chamados/partials/_lista_chamados.html:170` |
| D7 | A reprovação informa que a materialização foi desfeita, formulação válida para criação e reaproveitamento. `app/chamados/services/materializacao.py:609` |
| D8 | Conferência por porta abaixo. |

Para distinguir outro ato realizado no mesmo instante, utilizei a PK da linha devolvida pelo escritor e a fonte SQL existente da validação vigente. A decisão sobre a permanência da validação continua sendo da composta. `app/chamados/services/validacao.py:184,1248,1262`, `app/chamados/models.py:4182,5150`.

### Compatibilidade D6

- **Página da base com recibo novo:** apresenta a contagem corrigida e os avisos consolidados pelo handler já carregado. `app/templates/chamados/partials/_lista_chamados.html:156,168`.
- **Página nova com recibo antigo:** apresenta contagem e motivos disponíveis. Uma entrada sem `desfecho` recebe aviso amarelo. Há controle específico desse comportamento em `app/chamados/tests/test_validar_diz_o_desfecho.py:538`.
- Coexistência efetiva durante publicação e comportamento de páginas de versões anteriores à base [nao verificado].

### D7 — leitores da frase

O catálogo traduz tanto a frase antiga quanto a nova pelo ramo `OUTRO`, preservando o texto original. A busca textual encontrou as asserções existentes pelo prefixo `o juiz pos-plantio reprovou`, que foi conservado. `app/chamados/catalogo/recusa.py:95`, `app/chamados/tests/test_validar_diz_o_desfecho.py:579`.

O cartão, o modal e o explicador apresentam o motivo persistido. O padrão de `flip_auto` procura a identificação da batida vizinha. `app/templates/chamados/partials/_card_atendimento.html:197`, `app/templates/chamados/partials/modal_fio.html:238`, `app/chamados/services/explicador.py:120`, `app/ponto/services/flip_auto.py:139`.

A existência de registros históricos com essa frase em produção [nao verificado].

### D8 — releitura sob trava

| Porta | Conferência |
|---|---|
| Validação individual, detalhe e fio | A pergunta e a irmã são reconferidas sob a trava do plantio. `app/chamados/services/validacao.py:775`, `app/chamados/services/materializacao.py:2372` |
| Aceite de folga | Executado dentro da trava da validação individual. O caminho de declaração reconfere a admissão na escrita. `app/chamados/services/validacao.py:561,601`, `app/ponto/services/declarar_dia.py:160` |
| Par | Carimbo da irmã e materialização dentro do savepoint, sob o escopo de trava confirmado. `app/chamados/services/validacao.py:690,859` |
| Inline | Reeleição da disputa e reconferência da pergunta antes da ação. A autorização de área continua na entrada da porta. `app/chamados/views_cobrar.py:157,222,226` |
| Lote JSON, prévia e IA | Releitura da pergunta, validação vigente e classe A sob a trava do colaborador. `app/chamados/services/validacao.py:1332`, `app/chamados/views_cobrar.py:299,427`, `app/core/views_ia.py:181` |
| Recusa da materialização | O materializador rele a pergunta sob a trava existente e o escritor reconfere os campos da recusa antes do save. `app/chamados/services/materializacao.py:2506,1926,1932` |

## RED-CERTO

Motivos esperados das falhas sobre a BASE. Resultados efetivos [nao verificado].

| Teste | Falha esperada sobre a BASE | [nao verificado]
|---|---|
| T1 — `test_RED_o38_inline_conta_as_duas_metades_do_par` | Duas batidas e duas validações, porém `validadas=1`. `app/chamados/tests/test_bug_par_projetado.py:164` |
| T2 — `test_RED_o38_lote_conta_as_duas_metades_na_classe_a` | A segunda metade fica fora da contagem. O teste exige classe A real para ambas antes do POST. `app/chamados/tests/test_bug_par_projetado.py:173` |
| T3 — `test_RED_o38_inline_reune_a_mesma_irma_no_recibo_e_toast` | A mesma dona e sua causa aparecem repetidas no recibo e no JavaScript real. `app/chamados/tests/test_validar_diz_o_desfecho.py:387` |
| T4 — `test_RED_o38_inline_rele_a_validacao_desfeita_entre_itens` | Contagem e lista acumuladas conservam a âncora reaberta. O segundo subcaso exige distinguir outro ato no mesmo instante. `app/chamados/tests/test_validar_diz_o_desfecho.py:406` |
| T5 — `test_RED_o38_cada_irma_tem_a_propria_causa_em_todas_as_cascas` | Causa da primeira irmã atribuída à segunda ou avisos ausentes. Exercita inline, lote JSON, prévia, chat, detalhe e fio. `app/chamados/tests/test_validar_diz_o_desfecho.py:473` |
| T5 — agrupamento | A BASE aplica a primeira causa ao conjunto inteiro. `app/chamados/tests/test_validar_diz_o_desfecho.py:524` |
| T6 — `test_RED_o38_controle_sem_irma_preserva_recibos_e_textos` | O controle do serviço encontra `desfechos` ausente. Os demais subcasos exigem os recibos e textos anteriores. `app/chamados/tests/test_validar_diz_o_desfecho.py:538` |
| T7 — `test_RED_o38_reprovacao_descreve_o_ato_criado_ou_reaproveitado` | A frase antiga presume criação. Exercita os dois caminhos com reprovação forçada do juiz. `app/chamados/tests/test_validar_diz_o_desfecho.py:579` |

A fixture do par possui marcos S às 01:00 e E às 02:00, com batidas preexistentes às 18:30 e 06:30. A janela de conflito do lote é de 60 minutos. T2 exige que o classificador real confirme as duas referências. `app/chamados/tests/test_bug_par_projetado.py:69,77,88,177`, `app/chamados/services/validacao.py:1412,1490`. Admissibilidade executada [nao verificado].

As asserções de listas vazias do teste que motivou a parada anterior foram preservadas e acompanhadas de uma asserção do novo aviso. `app/chamados/tests/test_validar_diz_o_desfecho.py:203`.

## Mutantes propostos

Patches independentes, sobre a cura, aplicáveis a partir da raiz da cópia. Execução [nao verificado].

**M1 — T1.** Apaga a atribuição da validação à metade indireta. `app/chamados/services/validacao.py:714`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -713,3 +713,3 @@
     if validacoes is not None and ato_irma is not None:
-        validacoes[q.pk] = ato_irma
+        pass
     return q
```

**M1b — D1, mapa do par.** Retira do mapa o desfecho da outra metade, cobrado em `app/chamados/tests/test_bug_par_projetado.py:149`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -711,3 +711,3 @@
     if desfechos is not None:
-        desfechos.update(resultado.desfechos)
+        desfechos[perg.pk] = resultado.desfechos[perg.pk]
     if validacoes is not None and ato_irma is not None:
```

**M2 — T2.** Faz o lote perder a metade validada pelo par ao encontrar sua validação vigente. `app/chamados/services/validacao.py:1341`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1339,6 +1339,7 @@
                 # A segunda metade do par já pode ter sido validada por este
                 # clique. A leitura final decide de quem é o ato vigente.
                 motivos_recusa[ref] = 'Ja validada.'
+                recibos.pop(ref, None)
                 continue
             if classe_do_lote(perg)[0] != LOTE_A:
                 motivos_recusa[ref] = _motivo_fora_de_a()
```

**M3 — T3.** Elimina a deduplicação pelo dono. `app/chamados/services/validacao.py:1003`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1002,4 +1002,2 @@
         dono = dono_do_erro(erro)
-        if dono is not None and dono in donos:
-            continue
         donos.add(dono)
```

**M4 — T4.** Conserva no recibo o ato cuja validação foi desfeita. `app/chamados/services/validacao.py:1271`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1270,3 +1270,3 @@
         vigente = DecisaoPergunta.composta(perg).validada_em
-        if vigente is not None and (ato is None or ato == (perg.ato_validacao_do_recibo, vigente)):
+        if True:
             ficou[perg.pk] = (desfecho, motivo)
```

**M4b — T4, outro ato.** Apaga a conferência de autoria do ato vigente. `app/chamados/services/validacao.py:1271`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1270,3 +1270,3 @@
         vigente = DecisaoPergunta.composta(perg).validada_em
-        if vigente is not None and (ato is None or ato == (perg.ato_validacao_do_recibo, vigente)):
+        if vigente is not None:
             ficou[perg.pk] = (desfecho, motivo)
```

**M5 — T5.** Volta a traduzir todas as irmãs pela primeira causa. `app/chamados/services/validacao.py:1006`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1005,3 +1005,3 @@
         donos.add(dono)
-        cod, txt, acao = traduzir_recusa(erro)
+        cod, txt, acao = traduzir_recusa(irmas[0])
         chave = (cod, txt, acao)
```

**M5b — T5, principal recusada.** Oculta as irmãs no detalhe e no fio. `app/chamados/services/acoes_disputa.py:35`.

```diff
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -34,3 +34,3 @@
     def responder(tipo, msg):
-        irmas = aviso_das_irmas(r.get('irmas'))
+        irmas = aviso_das_irmas(r.get('irmas')) if r.get('ok') else ''
         resposta = resp('aviso' if irmas and tipo == 'sucesso' else tipo, msg + irmas)
```

**M5c — T5, recibo do lote.** Suprime a chave opcional de avisos. `app/chamados/services/validacao.py:1373`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -1371,4 +1371,2 @@
     aviso = aviso_das_irmas(irmas)
-    if aviso:
-        resultado['avisos'] = [aviso]
     return resultado
```

**M5d — T5, JSON.** Apaga a apresentação dos avisos no JSON. `app/chamados/views_cobrar.py:306`.

```diff
--- a/app/chamados/views_cobrar.py
+++ b/app/chamados/views_cobrar.py
@@ -304,4 +304,2 @@
               'recusados': r['recusados'], 'nao_gravados': r['nao_gravados']}
-    if r.get('avisos'):
-        recibo['avisos'] = r['avisos']
     return JsonResponse(recibo)
```

**M5e — T5, prévia.** Apaga os avisos da tela. `app/templates/chamados/partials/_lote_preview.html:10`.

```diff
--- a/app/templates/chamados/partials/_lote_preview.html
+++ b/app/templates/chamados/partials/_lote_preview.html
@@ -8,4 +8,3 @@
   <ul style="margin:0 0 8px 16px;padding:0;font-size:12px;">{% for x in resultado.recusados %}<li>#{{ x.ref }} — {{ x.motivo }}</li>{% endfor %}</ul>{% endif %}
-  {% if resultado.nao_gravados %}<div style="color:#92400e;font-size:12px;">Validadas sem gravar o ponto ({{ resultado.nao_gravados|length }}): <ul>{% for x in resultado.nao_gravados %}<li>#{{ x.ref }} — {{ x.motivo }}</li>{% endfor %}</ul></div>{% endif %}{% if resultado.avisos %}
-  <ul style="color:#92400e;margin:0 0 8px 16px;padding:0;font-size:12px;">{% for aviso in resultado.avisos %}<li>{{ aviso }}</li>{% endfor %}</ul>{% endif %}
+  {% if resultado.nao_gravados %}<div style="color:#92400e;font-size:12px;">Validadas sem gravar o ponto ({{ resultado.nao_gravados|length }}): <ul>{% for x in resultado.nao_gravados %}<li>#{{ x.ref }} — {{ x.motivo }}</li>{% endfor %}</ul></div>{% endif %}
 </div>
```

**M5f — T5, IA.** Suprime os avisos da resposta ao usuário. `app/core/views_ia.py:206`.

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -205,3 +205,2 @@
         return ' '.join(r['erros'])
-    partes.extend(aviso.strip() for aviso in r.get('avisos', []))
     partes.append('A lista atualizada esta em Chamados > Validar.')
```

**M6 — T6.** Apaga o mapa do retorno individual de sucesso. `app/chamados/services/validacao.py:986`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -985,3 +985,3 @@
                  'msg': msg, 'erros': [], 'irmas': irmas,
-                 'desfechos': desfechos, 'validacoes': validacoes}
+                 'validacoes': validacoes}
     if reusos:
```

**M7 — T7.** Restaura a frase que presume criação. `app/chamados/services/materializacao.py:609`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -608,4 +608,4 @@
     if not juiz_ok:
-        return ('o juiz pos-plantio reprovou a materializacao '
-                '(_pergunta_materializada_de_fato) e o ato foi desfeito no rollback')
+        return ('o juiz pos-plantio reprovou a batida criada '
+                '(_pergunta_materializada_de_fato) e ela foi desfeita no rollback')
     return 'causa nao determinada'
```

## Ressalvas para a certificação

- Os mutantes históricos `lote_entrada` e `lote_releitura` possuem âncoras textuais da implementação anterior. Os novos sítios de conferência estão em `app/chamados/services/validacao.py:1314,1262`. A reaplicação daqueles mutantes históricos depende de conferência pelo Code. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:33,36`.
- Houve sobreposições de leitura durante a inspeção de trechos truncados de `app/chamados/services/validacao.py:795`.
- A reconferência do caso original 25092 e a medida completa de impacto em produção permanecem [nao verificado].

**Construção entregue. Certificação pendente do Code e do opus verificador.**

## 20/12 15:16 · sessao 3955cc6717e0 · MAPA-TRAVAS · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval V2 e despachar a leitura pela ORDEM VIVA | onde: CLAUDE.md:233-238 [nao verificado]

## 1. DIVERGÊNCIAS — zero

As três divergências do x_2 foram integralmente corrigidas.

| Divergência anterior | Correção no V2 | Conferência |
|---|---|---|
| Unidade da medida e percentuais | “As menções textuais a trava/transação subiram de 17/66 (25,8%) [...] para 322/553 (58,2%)” | **CURADA.** Ambos os agregados conferem pela soma dos dados de x_3. A classificação causal fica para a leitura. `CLAUDE.md:28-29`, x_1 e x_3. |
| Impacto insuficiente | “Impacto real em colaboradores e dias, incluindo eventual dinheiro errado exportado, aplicando o critério da ENTRADA-DE-OBRA” | **CURADA.** Incorpora o critério de menos de dez colaboradores e ausência de dinheiro errado exportado. `CLAUDE.md:233-238`, x_1. |
| Inventário restrito | “Inventariar todos os escritores envolvidos na ordem global registrada, incluindo chamados, colaboradores, escala, ponto e folha” | **CURADA.** Abrange o escopo registrado, inclusive o ciclo Colaborador × CelulaDia. `app/docs/BACKLOG.md:2215`, x_4 `BACKLOG.md:2216`. |

## 2. Alcance da guarda

**Continua NOTA**, conforme x_2. A guarda cobre portas de chamados, comprovadamente `DecisaoPergunta.registrar`, `DisputaSupervisao.remover_motivo` e a escrita em lote de perguntas. `app/chamados/models.py:5322-5329,2501,4093-4095`.

Também alcança indiretamente portas de ponto. A frase do V2 permanece verdadeira, sem afirmação de exclusividade. `app/ponto/services/veredito_celula.py:261,371`, `app/chamados/services/trava_do_colaborador.py:112,148`.

## 3. Compatibilidade do V2

Nenhuma nova divergência identificada nos seguintes confrontos.

- **Registro vivo:** preserva a sequência leitura → contrato → cura e a dependência da P4-SYNC-FERIADO. x_4 `BACKLOG.md:2215-2216`.
- **ContadorPauta:** inclusão compatível com a ordem global registrada. x_4 `BACKLOG.md:908`.
- **Lei escrita:** a eventual pergunta de lei depende de lacuna demonstrada e corte de Ronald. O V2 autoriza expressamente sua formulação. `CLAUDE.md:193-203`, `app/docs/LEIS.md:140`, x_1.
- **ENTRADA-DE-OBRA:** a saída exigida incorpora também a quarta pergunta vigente e o critério de estratificação. `app/docs/CORTES.md:751,854-859`.
- **ORDEM VIVA:** o despacho respeita as vagas disponíveis e a precedência reservada. `app/docs/BACKLOG.md:8-9,2024`, `app/docs/CORTES.md:830-831,870`.

## 4. PRONTO e PROIBIDO

**PRONTO cumprível pelo rito de leitura.** O wrapper permite receber sondas e anexos raspados e publicar a resposta em logs, mantendo o Codex em leitura. `.claude/skills/codex-e-agentes/SKILL.md:16-21`, `bin/codex_pergunta.sh:940-956,1158-1172`.

A classificação causal, a distribuição por porta, o impacto real e a suficiência dos dados históricos para essas medidas permanecem [nao verificado]. São resultados exigidos da futura leitura.

**PROIBIDO conforme.** Preserva a batida de chão, a zona inviolável e o motor. `CLAUDE.md:118-121`. Permanece a NOTA do x_2 sobre a implementação parcial da L-030. `app/docs/LEIS.md:78`.

**Veredito: VERDE.** As três correções exigidas foram incorporadas. Nenhuma divergência impeditiva remanescente no aval V2. x_1, x_2, x_3 e x_4. [nao verificado]

## 20/12 15:11 · sessao 8bbfac423da6 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e separar a cj5 pelo rito vigente | onde: .claude/skills/raias-e-pouso/SKILL.md:48

## DIVERGENCIAS

Nenhuma que mude a decisao. A separacao determinada pelo aval cumpre a L-105 (`app/docs/LEIS.md:133`).

## NOTAS

**1. Citacoes e horarios**

- RAIAS itens 4 e 5, PROMPTS:1147 e PISTA:37 conferem literalmente com as regras citadas (`.claude/skills/raias-e-pouso/SKILL.md:44-49`, `app/docs/PROMPTS.md:1147`, `app/docs/PISTA.md:33-38`).
- As duas quedas por teto conferem. Às 11:50, `test_hook_stop_borda`, 300 s. Às 13:15, `test_censo_antes_da_vaga.sh`, 420 s. Ambas rc 71 (x_2, RELATO:1345,1422). Os tetos conferem com `bin/suite_impacto_host.sh:19-27`.
- O inicio às 06:16 está [nao verificado]. O primeiro despacho apresentado da cj1 é às 07:55, a rq5 entra às 10:28 e a a11 às 10:42 (x_2, RELATO:1598,1273,1293).

**2. cj4 versus cj5**

NOTA de atualizacao. A rq5 ja saiu, cumprindo parte do objetivo do aval. A mistura de instrumento e produto persiste na cj5. A decisao de separar continua aplicavel (x_2, RELATO:1471-1473).

**3. Classificacao dos instrumentos**

- nv1 e instrumento porque altera `bin/tests/test_codex_n_vagas.sh`.
- cl2 e instrumento porque altera `CLAUDE.md` e dois `.ref` dentro de `bin/tests/`. Tambem toca a petrea, exigindo opus final completo e APROVA-DIFF.

Fontes: x_2, FATOS VIVOS; `.claude/skills/raias-e-pouso/SKILL.md:48-49`; `CLAUDE.md:294-302`.

Os dois podem compor um pouso de instrumento depois do produto, cumpridos os ritos de ambas as obras, inclusive o recibo por obra do diff que pousa. Aplicam-se as condicoes de comboio de 30 minutos, ausencia de conflito e separacao se vermelho (`.claude/skills/raias-e-pouso/SKILL.md:41-49`, `.claude/skills/codex-e-agentes/SKILL.md:28-35`). O verde completo desse pouso esta [nao verificado].

**4. Aproveitamento da inteira da cj5**

Os 21.078 testes verdes constituem evidencia sobre o `app/` identico da a11. A pista monta esse conteudo (x_2, FATOS VIVOS e RELATO:1530; `bin/suite.sh:607-610`).

**A certificacao formal do pouso da a11 ainda precisa ser obtida.** A regra exige a identidade da arvore certificada, e o certificador exige o SHA que pousa (`app/docs/PISTA.md:39-42`, `bin/pista_certifica.sh:54-56`). Os quatro arquivos externos ao `app/` diferenciam as arvores (x_2, RELATO:1530).

Falta comprovar:

- Inteira certificada e bateria de host da candidata de produto (`.claude/skills/suite-e-pistas/SKILL.md:18-23`).
- Recorte, volta, verificador, mutantes e censo verdes, conforme o rito de mao unica. Resultados completos da a11 [nao verificado] (`CLAUDE.md:146-149,159-174`, `app/docs/CORTES.md:747`).
- Opus final sobre a arvore que efetivamente pousara (`.claude/skills/cura-e-selos/SKILL.md:50-54`).

A inclusao da g4 exige certificar a arvore resultante da juncao (x_2, RELATO:1444-1445; `app/docs/PISTA.md:39-42`).

**5. Bateria de host no pouso de produto** [nao verificado]

**SIM, e obrigatoria.** A frase decisiva do corte SELO-SO-QUANDO-MUDA-1212-0840 e:

> No pouso a bateria completa roda 1x (como o TETO-HOST ja manda). [nao verificado]

`app/docs/CORTES.md:733`.

A dispensa por diff aplica-se à volta intermediaria (`CLAUDE.md:146-150`). A skill confirma que no pre-opus e no pouso a bateria roda inteira (`.claude/skills/suite-e-pistas/SKILL.md:22-23`).

O codigo confirma:

- `bin/volta_intermediaria.sh:69-82` distingue volta intermediaria e rito final, chamando a bateria completa neste ultimo.
- `bin/suite.sh:266-274` aplica a mesma distincao.
- `bin/deploy.sh:284,394-404` executa os portoes proprios da publicacao. A obrigacao da bateria integra o rito anterior ao deploy (`app/docs/CORTES.md:733`).

Portanto, separar a a11 exige a bateria de host da propria candidata de produto. O aval preserva essa exigencia ao proibir pular selos (x_1, PROIBIDO).

**6. Lei nova ou cumprimento da existente**

A frase sobre nenhum comboio futuro misturar instrumento e produto aplica a L-105 aos comboios de pouso. A proibicao ja consta de `app/docs/CORTES.md:452`, `app/docs/LEIS.md:133` e `.claude/skills/raias-e-pouso/SKILL.md:48-49`.

A omissao do COMPLEMENTO-1-POUSOS-CONDICIONAIS-1611 e correta. Aquele corte regula especificamente a ordem de B1, LOTE3 e LOTE7 (`app/docs/CORTES.md:641`).

**Veredito final:** aval verde para registro e separacao. O pouso de produto continua condicionado à certificacao da sua arvore, bateria de host completa e rito final verde (`app/docs/CORTES.md:733`, `.claude/skills/raias-e-pouso/SKILL.md:41-49`).

## 20/12 15:09 · sessao ae2c42022882 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: selar a releitura do Resolver e conferir o universo do encaminhamento ao DP | onde: app/ponto/services/veredito_celula.py:372; app/escala/services/previsto_cego.py:176

## 0. Mutante OD4

O OD4 sobreviveu aos 123 testes. As duas linhas retiradas têm efeito funcional demonstrável. Nenhuma delas é equivalente ou órfã. `x_4_placar.txt:25`. [nao verificado]

### B1 — `colaborador.empresa = dono.empresa` — FALTA DE SELO, BLOQUEIA

A trava recusa a mudança de **empresa_id**. Ela permite que os atributos da mesma empresa tenham mudado. A releitura carrega a empresa pelo `select_related('empresa')`. `app/ponto/portas/celula.py:194`; `app/chamados/services/trava_do_colaborador.py:135`.

O consumidor imediato é `dia_da_pergunta_trancado`. O juiz privilegia a empresa armazenada na instância recebida e usa seu corte para determinar a competência. `app/ponto/services/veredito_celula.py:379`; `app/chamados/juizes.py:1119-1123`; `app/chamados/juizes.py:1172-1196`.

**Contraexemplo pelo caminho de produção:**

- Um Resolver em lote processa dois dias usando a mesma instância do colaborador.
- Entre os dois atos, outro administrador altera o corte da empresa de 21 para 26.
- Para o dia 22/10, o corte antigo responde competência 11 e o novo responde competência 10.
- Com a competência 10 trancada e a competência 11 aberta, o mutante permite alcançar os escritores do Resolver usando a competência errada.

A alteração do corte tem produtor na tela de empresas. O Resolver reutiliza a instância no lote. `app/colaboradores/views.py:551-578`; `app/colaboradores/services/estrutura.py:18`; `app/ponto/views.py:3561-3569`; `app/ponto/janelas.py:36-74`.

O teste de troca de empresa cobre a alteração do FK, deixando descoberto o caso de alteração dos atributos da mesma empresa. `app/ponto/tests/test_o50_celula_apos_desligamento.py:345-385`.

**Veredito:** conservar a linha. Bloqueia a certificação do selo por permitir, sob mutação, decisão com competência trancada. Ocorrência efetiva em produção [nao verificado].

### B2 — `colaborador.situacao = dono.situacao` — FALTA DE SELO, BLOQUEIA

Há dois consumidores demonstráveis.

**Dentro do Resolver:** `trabalhou` monta a grade pela instância recebida. A grade associa essa instância aos vínculos carregados. `eh_dia_trabalho` consulta o estado da pessoa para vetar o previsto posterior ao desligamento. `app/ponto/services/veredito_celula.py:391-407`; `app/ponto/services/simular_dia.py:5`; `app/escala/utils.py:1442-1444`; `app/escala/models.py:1244`; `app/ponto/portas/celula.py:140-147`.

**Depois do retorno:** a view entrega a mesma instância a `reconciliar_apos_vinculo`, que chama o cartório e apura os furos pela grade lavrada. `_fora` distingue desligado de ativo usando a situação dessa instância. `app/ponto/views.py:3573`; `app/colaboradores/services/pos_vinculo.py:56-89`; `app/escala/services/furos_diarios.py:18-36`; `app/escala/services/leitor_celula.py:38-59`.

**Contraexemplo pelo caminho de produção:** o colaborador estava ativo quando o Resolver o carregou. O desligamento retroativo é efetivado enquanto o Resolver espera a trava. Existe vínculo iniciado depois da demissão, classe de vínculo que o executor de desligamento expressamente conserva. Para um dia coberto por esse vínculo e sem célula, o mutante conserva a situação ativa e permite que a grade monte trabalho previsto. Com a situação relida, o previsto cai a zero. `app/colaboradores/services/desligamento.py:156-184`; `app/colaboradores/services/desligamento.py:230-232`; `app/colaboradores/services/vinculo.py:670-706`; `app/colaboradores/services/vinculo.py:893-903`; `app/escala/utils.py:1766-1768`.

A diferença pode alcançar a materialização de batidas manuais pelo Resolver. `app/ponto/services/veredito_celula.py:446-478`; `app/ponto/registro_batida.py:202-231`.

**Veredito:** conservar a linha. Bloqueia a certificação do selo do desligamento efetivado. A reprodução concorrente desse caso específico em produção está [nao verificado].

## 1. Cumprimento do aval

O texto literal dos quatro itens numerados e do PROIBIDO não consta dos anexos fornecidos. A correspondência literal com o aval completo permanece [nao verificado].

Os requisitos recuperáveis do contrato apresentado foram conferidos abaixo.

| Requisito | Resultado da inspeção |
|---|---|
| Preservar o último dia | Cumpre. O veto começa estritamente depois de `data_demissao` e exige desligamento efetivado. `app/ponto/portas/celula.py:140-147`. |
| Nascimento posterior exclusivamente por batida própria | Cumpre nas duas portas automáticas examinadas. Exige o dia atribuído à batida apurável, limite de hoje e competência admissível. `app/ponto/portas/celula.py:150-176`; `app/ponto/portas/celula.py:219-234`. |
| Nova célula com previsto zero | Cumpre no nascimento. Os dois escritores criam com `trabalha=False`, sem geradora e com `montar_dna(None, ...)`. `app/ponto/portas/celula.py:435-441`; `app/ponto/portas/celula.py:1693-1707`. |
| Encaminhamento ao DP | Cumpre parcialmente. A exceção pós-demissão alcança competências antigas e entregues, dentro do universo selecionado. Há uma exclusão descrita em B3. `app/escala/services/previsto_cego.py:144-179`. |

### PROIBIDO — passivo e competência entregue

O gerador e o regenerador pulam as células posteriores existentes. O nascimento novo consulta a guarda da competência entregue, inclusive quando o regenerador recebe autorização para ultrapassar a lavra ordinária. `app/ponto/portas/celula.py:386-397`; `app/ponto/portas/celula.py:429-444`; `app/ponto/portas/celula.py:1662-1665`; `app/ponto/portas/celula.py:1693-1705`.

A guarda é alimentada por TXT vigente e holerite publicado, mediante a autoridade de competência fechada para célula. `app/ponto/management/commands/gerar_celulas.py:161-189`.

O selo do passivo compara a linha inteira e exige ausência de reescrita e de novo julgamento pelo regenerador. `app/ponto/tests/test_o50_celula_apos_desligamento.py:488-521`.

A certificação de todos os efeitos indiretos dos atos sobre o passivo permanece [nao verificado].

### B3 — BLOQUEIA — universo do encaminhamento ao DP

O universo de nascimento e o universo de encaminhamento divergem.

O gerador seleciona desligados com batida candidata sem restringir a empresa à ativa ou exigir `isento_ponto=False`. A medição que alimenta C14 e Pauta DP começa com ambas as restrições. `app/ponto/portas/celula.py:209-216`; `app/escala/services/previsto_cego.py:172-187`.

**Contraexemplo:** pessoa com passe livre, desligamento efetivado em 10/12 e batida própria em 12/12. O gerador pode criar a célula sem previsto. O comando de encaminhamento não inclui essa pessoa e, consequentemente, não produz C14 nem Pauta DP por essa batida. O mesmo ocorre para uma empresa inativada. `app/ponto/portas/celula.py:219-234`; `app/ponto/portas/celula.py:1693-1707`; `app/escala/management/commands/lavrar_previsto_cego.py:49-53`.

Passe livre e inativação de empresa possuem escritores nas telas de cadastro. `app/colaboradores/views.py:181-184`; `app/colaboradores/views.py:540-578`.

A fábrica ordinária também restringe seu encaminhamento por falta de turno à situação ativa. `app/chamados/services/fabrica_da_celula.py:201-207`.

**Classificação:** bloqueia o requisito geral de encaminhamento da batida posterior recuperado dos anexos. Eventual exceção expressa no aval para desligados isentos ou de empresa inativa [nao verificado]. Quantidade afetada em produção [nao verificado].

### Qual dia ainda sai com previsto positivo?

Uma célula preexistente com `trabalha=True`, vinculada a uma escala cuja vigência ainda cobre o dia posterior à demissão.

O próprio teste exige que essa célula permaneça intacta e que `eh_dia_trabalho` continue respondendo `True`, com os marcos congelados. `app/ponto/tests/test_o50_celula_apos_desligamento.py:412-429`.

Os leitores divergem intencionalmente nesse estoque:

- `minutos_previstos_do_dia` conserva os minutos quando a geradora ainda responde pela data e a célula declara trabalho. `app/escala/alimentacao.py:285-298`; `app/escala/models.py:1242-1246`; `app/escala/utils.py:2443-2460`.
- `previstas_do_periodo` inclui esse dia no conjunto de datas previstas. `app/escala/alimentacao.py:402-409`.
- `grade_da_celula` publica zero previsto para a classe pós-demissão. `app/escala/services/leitor_celula.py:517-523`.

O passivo possui tratamento posterior expressamente registrado. `app/docs/BACKLOG.md:1513`.

### F1 — FILA — alcance temporal do gerador

O cron das 05:50 usa a união das competências correntes das empresas ativas. `app/config/crons.py:467`; `app/ponto/management/commands/gerar_celulas.py:290-300`.

**Contraexemplo:** com corte 21 em todas as empresas ativas, uma batida própria admissível de 20/02 fica fora da geração padrão desde 21/02. A célula pode permanecer ausente mesmo depois de novas execuções do cron. `app/ponto/janelas.py:22-46`.

A volta retirou corretamente a promessa de nascimento na próxima geração. O aviso atualmente informa que o dia ficou sem célula nesse ato e que a batida continua com o DP. `app/ponto/portas/celula.py:636-641`.

A geração por intervalo explícito continua disponível. `app/ponto/management/commands/gerar_celulas.py:344-349`.

## 3. Escritores e leitores de POS_DEMISSAO_DP

`POS_DEMISSAO_DP` é uma classificação calculada pela função `_fora`, reutilizada durante a leitura da janela. `app/escala/services/leitor_celula.py:15-31`; `app/escala/services/leitor_celula.py:38-59`.

| Campo | Escritor | Leitores pertinentes |
|---|---|---|
| `data_demissao` | Agendamento, efetivação e reativação. `app/colaboradores/services/desligamento.py:191-232`; `app/colaboradores/services/desligamento.py:322-325`. | `_dia_apos_desligamento`, `_fora`, seleção de candidatos e medição do DP. `app/ponto/portas/celula.py:140-147`; `app/escala/services/leitor_celula.py:40-59`; `app/escala/services/previsto_cego.py:140-150`. |
| `situacao` | Efetivação e reativação. `app/colaboradores/services/desligamento.py:230`; `app/colaboradores/services/desligamento.py:322`. | Autoridade `esta_desligado`, `_fora`, porta de nascimento, fábrica e cartório. `app/colaboradores/services/desligamento.py:27-55`; `app/chamados/services/fabrica_da_celula.py:106-113`; `app/ponto/services/cartorio.py:2075-2076`. |
| `trabalha` | Gerador, regenerador e edição humana. `app/ponto/portas/celula.py:438`; `app/ponto/portas/celula.py:925-934`; `app/ponto/portas/celula.py:1703-1705`. | Autoridade de dia de trabalho, grade e mecanismos de cobrança. `app/escala/models.py:1242`; `app/escala/utils.py:1766`; `app/chamados/services/fabrica_da_celula.py:111-113`. |
| `dna.vinculo_id` | `montar_dna`, com `None` no nascimento pós-demissão sem geradora. `app/ponto/management/commands/gerar_celulas.py:73-112`. | Marcos do vínculo, convocação intermitente e vigia de cadastro futuro. `app/escala/models.py:1284`; `app/escala/utils.py:1700-1703`; `app/ponto/services/vigia_cadastro_futuro.py:69`. |
| `minutos_realizados` | Grade pergunta ao juiz do realizado. Cartório materializa o resultado na ata. `app/escala/utils.py:2220-2228`; `app/ponto/services/cartorio.py:763-775`; `app/ponto/services/cartorio.py:2192`. | Grade lavrada o transporta quando a classe é `POS_DEMISSAO_DP`. O calendário e o espelho consomem essa grade. `app/escala/services/leitor_celula.py:521-522`; `app/colaboradores/services/calendario.py:468-484`; `app/ponto/services/espelho.py:545`. |

### Significado temporal

- **Último dia:** `data_demissao` é inclusiva para a guarda de nascimento. O agendamento conserva o estado ativo até a efetivação. `app/colaboradores/services/desligamento.py:90-102`; `app/ponto/portas/celula.py:140-147`.
- **Dia do ato:** a efetivação registra separadamente a data informada e `efetivado_em`. `app/colaboradores/services/desligamento.py:263-267`.
- **Dia da batida:** os escritores automáticos e a lista C14 consultam o dia atribuído pelo pareamento, preservando a saída do último turno noturno. `app/ponto/portas/celula.py:219-234`; `app/escala/services/previsto_cego.py:154-159`; `app/ponto/turnos.py:3027-3061`.
- **Fuso:** a aplicação declara `America/Sao_Paulo`, com `USE_TZ=True`. O Resolver e o encaminhamento usam dia local, enquanto o command do gerador ainda utiliza `datetime.date.today()`. Coincidência do fuso do processo do cron com o fuso Django [nao verificado]. `app/config/settings/base.py:94-96`; `app/ponto/management/commands/gerar_celulas.py:344`; `app/escala/management/commands/lavrar_previsto_cego.py:36`.

### F2 — FILA — divergência entre a classe POS_DEMISSAO_DP e o fato encaminhado

`_fora` consulta a existência de qualquer batida apurável a partir da meia-noite civil posterior à demissão. Guarda a resposta para todos os dias posteriores do colaborador naquela janela. A consulta também carece de limite superior temporal. `app/escala/services/leitor_celula.py:45-59`.

**Contraexemplo:** último turno começa às 22h do dia 10 e termina às 06h do dia 11. Nenhuma outra batida existe.

- `_fora` classifica todos os dias posteriores como `POS_DEMISSAO_DP`.
- O pareamento atribui a saída ao dia 10.
- O gerador e C14 corretamente deixam de tratar essa saída como fato posterior.

`app/escala/services/leitor_celula.py:53-59`; `app/ponto/tests/test_o50_celula_apos_desligamento.py:139-153`; `app/escala/tests/test_o143_batida_sem_vinculo.py:285-306`.

A divergência alcança também `dispensa_falta_de_batida`, utilizada pelo cartório na classificação. `app/escala/services/leitor_celula.py:26-27`; `app/ponto/services/cartorio.py:1625`; `app/ponto/services/cartorio.py:1736`.

A emissão de cobrança possui ainda o veto de desligado. A divergência do rótulo é provada. Cobrança nova indevida ou alteração monetária causada por esse caso [nao verificado]. `app/ponto/services/cartorio.py:2075-2076`.

## 12. Outros campos da instância do chamador

A premissa precisa de uma correção. A versão entregue copia **três** campos: empresa, situação e data de demissão. `app/ponto/services/veredito_celula.py:372-374`.

### F3 — FILA — atualização parcial da instância

Outros dois campos possuem leitores funcionais demonstráveis após essa releitura.

| Campo | Caminho |
|---|---|
| `isento_ponto` | Grade da simulação, sobreposição das lâmpadas isentas e apuração de furos no pós-vínculo. `app/core/constants.py:13-18`; `app/escala/utils.py:949-967`; `app/escala/utils.py:2014`; `app/escala/services/furos_diarios.py:24-36`. |
| `data_admissao` | Classificação de borda na grade lavrada e no cartório. `app/escala/services/leitor_celula.py:40-65`; `app/ponto/services/cartorio.py:1293`. |

**Contraexemplo:** entre o carregamento da pessoa pelo Resolver e a aquisição de C, outro administrador retira seu passe livre. O Resolver conserva `isento_ponto=True` na instância antiga. A grade pode preencher lâmpadas faltantes como cumpridas pela isenção e a simulação concluir que o dia está completo. `app/colaboradores/views.py:181-184`; `app/escala/utils.py:916`; `app/escala/utils.py:959-967`; `app/ponto/services/simular_dia.py:11-23`.

A releitura parcial já integrava a autoridade usada antes desta obra, como demonstra `empresa_relida_na_instancia`. Classifico em fila por ausência de regressão O50 demonstrada nesse campo. `app/chamados/services/trava_do_colaborador.py:144-151`.

No lote de faltas, a mesma instância passa por `_escrever_falta` em cada dia. O `veredito_celula` atualiza os três campos novamente. Os demais permanecem na instância do chamador. `app/ponto/services/declarar_dia.py:165-175`; `app/ponto/services/declarar_dia.py:214-220`.

Outros atributos com divergência funcional demonstrada nesse caminho [nao verificado].

## 19. Edição do dia e propagação da recusa

### Nascimento pela edição

O caminho direto está fechado para o desligamento efetivado.

1. A porta adquire C e relê o dono. `app/ponto/portas/celula.py:873-876`.
2. `_pode_nascer_celula(..., edicao=True)` devolve `False` no dia posterior. `app/ponto/portas/celula.py:157-161`; `app/ponto/portas/celula.py:897`.
3. A consulta de existência permite preparar o DNA somente quando há célula.
4. Depois de `montar_dna`, a porta relê a célula decisória sob trava. Se desapareceu, devolve `barrada` antes do `create`. `app/ponto/portas/celula.py:901-916`.

Entre essa releitura e o `create` existem apenas as verificações de nascimento, oferta, igualdade e captura do estado anterior. `app/ponto/portas/celula.py:917-926`.

O selo da retirada da célula durante a montagem do DNA cobre precisamente essa janela. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1454-1477`.

### Caminhos autorizados que alcançam o nascimento posterior

- O Resolver, diante de pergunta aberta e célula ausente, chama `gerar_celulas_periodo`. Caso o gerador conserve a ausência de célula, o Resolver marca rollback e devolve erro. `app/ponto/services/veredito_celula.py:496-504`.
- O Plano de Folgas pode alcançar o regenerador nos dias pendentes de edição direta. O nascimento conserva as guardas de batida própria, entrega e releitura do dono. `app/escala/folgas.py:414-425`; `app/ponto/portas/celula.py:435-441`.

### Tratamento dos retornos

| Chamador direto | Tratamento |
|---|---|
| Feriado vira trabalho | `editada` produz sucesso. Os demais retornos produzem recusa com a mensagem da porta. `app/ponto/views.py:3651-3663`. |
| Troca de plantão | Aceita `editada` ou `igual`. Qualquer outro retorno levanta a exceção de recusa dentro do atomic e desfaz o outro lado. `app/ponto/portas/celula.py:1084-1089`; `app/ponto/portas/celula.py:1110-1115`. |
| Permuta | Recusa desligado na barreira própria. Uma troca recusada interrompe a composição. `app/ponto/portas/celula.py:1210`; `app/ponto/portas/celula.py:1415-1416`; `app/ponto/portas/celula.py:1434-1439`. |
| Plano de Folgas | `barrada` prossegue com aviso; `sem_vinculo` e `mudou` levantam erro; `editada` e `igual` seguem. As views devolvem `barrados` e quantidade de células relavradas. `app/escala/folgas.py:404-413`; `app/escala/views_plano_folgas.py:176`; `app/escala/views_plano_folgas.py:245-254`. |

### F4 — FILA — edição de célula posterior existente e previsão apresentada pelo Plano

Uma célula criada pela exceção da batida própria pode posteriormente receber trabalho por edição humana, caso exista vínculo com vigência naquela data.

**Contraexemplo:** desligado com vínculo futuro conservado, feriado posterior à demissão e célula nascida pela batida própria. A célula diz `trabalha=False`. O calendário oferece transformar o feriado em trabalho, e a porta aceita editar a célula existente com a geradora e o DNA do vínculo. `app/colaboradores/services/calendario.py:879-881`; `app/ponto/views.py:3645-3655`; `app/ponto/portas/celula.py:901-934`.

O Plano também pode apresentar previsão positiva para uma célula inexistente, porque monta uma candidata em memória com `trabalha=True` e pede os minutos previstos antes da recusa efetiva da porta. `app/escala/folgas.py:758-782`.

O selo confirma que essa edição, quando posterior e ausente, termina com zero células relavradas, aviso e ausência de célula. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1479-1503`.

Classifico em fila pelo recorte da volta 15, concentrado no nascimento e com tratamento das células existentes reservado. A autorização literal para transformar uma nova célula pós-demissão em trabalho [nao verificado].

## Fecho

| Resultado | Quantidade |
|---|---:|
| Bloqueios de certificação do OD4 | 2 |
| Bloqueio de encaminhamento ao DP | 1 |
| Achados em fila | 4 |

O placar fornecido informa 21.054 testes, zero vermelhos e Ruff verde no hash solicitado. `x_5_volta.txt:1`. O OD4 permanece sobrevivente. `x_4_placar.txt:25`. [nao verificado]

A execução independente dos testes, a ocorrência contemporânea dos contraexemplos em produção e o DIFF monetário permanecem [nao verificado]. [nao verificado]

**Parecer desta parte: devolver para fechar os três bloqueios.**

## 20/12 15:09 · sessao 6d78d98c5665 · MAPA-TRAVAS · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval e reconferir antes de registrar | onde: CLAUDE.md:28

## DIVERGÊNCIAS

**1. A medida que justifica a abertura está rotulada incorretamente e os percentuais diferem.**

O x_3 conta **laudos com bloqueio que mencionam palavras-chave**, enquanto o x_1 afirma medir a parcela dos bloqueios atribuível a travas ou transações.

| Período | Percentual diário observado | Percentual agregado |
|---|---:|---:|
| 06 a 10/12 | 0% a 31,8% | 17/66 = 25,8% |
| 11 a 20/12 | 48,9% a 73,7% | 322/553 = 58,2% |

Em 09/12 houve 0/1. Em 20/12, 28/38. Considerando somente menções na própria linha BLOQUEIA, os agregados são 0/66 e 13/553. Fonte: x_3.

A ressalva sobre inflação reconhece a limitação, mas a LEI-AKITA 8 exige que o rótulo corresponda ao universo medido. Como o número fundamenta a abertura, é **DIVERGÊNCIA**, mesmo permanecendo visível o aumento das menções. A atribuição causal às portas de ponto e folha está [nao verificado]. `CLAUDE.md:28-29`, `app/docs/LEIS.md:61`.

**Frase corretiva:** “Nos laudos com bloqueio, as menções textuais a trava/transação subiram de 17/66 (25,8%) entre 06 e 10/12 para 322/553 (58,2%) desde 11/12, pelo mtime. A classificação dos bloqueios efetivamente causados por concorrência e sua distribuição por porta ainda será medida.”

**2. O QUANTO AFETA do aval não satisfaz integralmente a ENTRADA-DE-OBRA.**

Contar bloqueios por porta e portas sem guarda responde ao custo de engenharia. A entrada vigente também exige impacto em colaboradores e dias, com o critério de menos de dez colaboradores e ausência de dinheiro errado já exportado. O PRONTO promete a saída da ENTRADA-DE-OBRA sem exigir essa medida. `CLAUDE.md:233-238`. O x_3 não fornece esse impacto.

**Frase corretiva:** “QUANTO AFETA? Medir bloqueios por porta, portas sem guarda e impacto real em colaboradores e dias, incluindo eventual dinheiro errado exportado, aplicando o critério da ENTRADA-DE-OBRA.”

**3. O escopo das respostas é menor que o escopo registrado da obra.**

O registro exige ordem global em **todos os escritores**, incluindo Colaborador, vínculo, Posto e o ciclo CelulaDia. O item (1) do aval restringe seu inventário a `ponto/` e `folha/`, deixando escritores de `escala/` e `colaboradores/` fora do PRONTO explícito. `app/docs/BACKLOG.md:2215`, x_2 `BACKLOG.md:2216`, x_1.

**Frase corretiva:** “Inventariar todos os escritores envolvidos na ordem global registrada, incluindo chamados, colaboradores, escala, ponto e folha, com atenção às portas que concentram os bloqueios recentes.”

## NOTAS

### 1. Registro e autorização de leitura

Confirmado. Data de 22/11, aval P4-SAI-SE-INDEPENDENTE-2211-0910, item 4, entidades envolvidas e sequência leitura → contrato → cura conferem. `app/docs/BACKLOG.md:2215`, `app/docs/PROMPTS.md:2774-2775`, x_2 `BACKLOG.md:2216`.

“REGISTRADA (não construir)” permite a etapa de leitura prevista no próprio registro. O molde MAPA-F5 também foi uma leitura com entregáveis em logs. `app/docs/BACKLOG.md:2215`, `app/docs/PROMPTS.md:2774`.

### 2. Guarda existente e alcance

A origem histórica de `exigir_colaboradores_travados` é a **E1-ORDEM-POR-TRANSACAO**, de 07/11. A PORTA-CONFERE-TRAVA ampliou sua aplicação a `DecisaoPergunta.registrar` e introduziu a entrega do dono relido. `app/chamados/services/trava_do_colaborador.py:32-41,92-112`, x_2 `BACKLOG.md:2140`.

A guarda já alcança indiretamente portas de `ponto/`.

- `resolver_horario` e `veredito_celula` chamam `empresa_relida_na_instancia`, que passa por `donos_relidos_sob_a_trava` e por `exigir_colaboradores_travados`. `app/ponto/services/veredito_celula.py:261,371`, `app/chamados/services/trava_do_colaborador.py:112,148`.
- O cartório chama `retratar_perguntas_absolvidas_por_celula`, que exige a trava. `app/ponto/services/cartorio.py:2254-2255`, `app/chamados/reconciliador.py:733`.
- Chamada de `exigir_colaboradores_travados` por escritor de `folha/`, direta ou por cadeia completa, [nao verificado].

O aval também deixou de nomear outras proteções existentes.

| Proteção | Prova |
|---|---|
| Empresa antes de Colaborador, com conferência da ordem | `app/folha/export.py:599-665` |
| Guarda de ordem no fechamento mensal e releitura da empresa | `app/ponto/services/fechamento.py:1115-1138` |
| Trava dos donos e releitura da ausência | `app/ponto/services/ausencia.py:115-144` |
| Tratamento da ordem inversa no cartório | `app/ponto/services/cartorio.py:2444-2469` |
| Empresa → Colaborador → vínculo na correção de folgas | `app/escala/views_plano_folgas.py:115-124` |
| Trava de CelulaDia em ordem determinística | `app/ponto/services/cadastro_futuro.py:8-33` |
| Trava exclusiva da medição do export | `app/folha/porta_export.py:970-1002` |

Classifico como NOTA porque o aval afirma que a guarda cobre chamados, fato confirmado, sem declarar expressamente exclusividade.

### 3. Quarta pergunta da ENTRADA-DE-OBRA

O corte de 19/12 acrescentou **DEPENDE DE JUIZ EM OBRA?**, com encaminhamento à obra dona quando a resposta for positiva. Está vigente pelo corte, mesmo com a atualização do CLAUDE.md ainda em construção. `app/docs/CORTES.md:854-859`, `app/docs/BACKLOG.md:2964`.

A omissão é **NOTA**. O aval exige a saída da ENTRADA-DE-OBRA, incorporando assim a regra vigente. Convém explicitar a quarta resposta no PRONTO.

Obras vivas cuja sobreposição deve ser conferida:

- **COMPETENCIA-PAGA-UM-JUIZ** — guardas de competência e lavra. `app/docs/PROMPTS.md:2328`, x_3, laudo `verif_m4`.
- **DIA-DA-BATIDA-JUIZ-UNICO** — unificação da entrada do juiz, incluindo a MOTOR-LE-O-TURNO absorvida. `app/docs/BACKLOG.md:1929,2553`.
- **VINCULO-DE-HOJE-FORA-DO-CENSO** — fatias de vínculo, disputa e HE em andamento. `app/docs/BACKLOG.md:1953`, x_3, laudo `verif_j3`.
- **AVISO-ABONO-FILA-DO-OPUS** — travas de Empresa e Colaborador durante consulta. `app/docs/BACKLOG.md:2921`.
- **RECONCILIADOR-PORTA-UNICA-DE-TRAVA** e **CICLO-C-CEL-TEMPLATE** — sobreposição estrutural registrada. `app/docs/BACKLOG.md:2692,2845`.

A existência de dependência impeditiva precisa ser respondida pela leitura [nao verificado].

### 4. ContadorPauta e P4

**ORDEM-GLOBAL-CONTADORPAUTA:** confirmado em fila desde 16/11. Há trava explícita do contador, usada antes das âncoras de pauta. `app/docs/BACKLOG.md:908`, `app/pautas/services.py:367-380`, `app/chamados/services/fecho_runtime.py:131-133`.

**P4-SYNC-FERIADO:** confirmado como obra própria esperando MAPA-TRAVAS, proibida sem trava do Colaborador. O mapa deve fornecer a ordem compatível para o contrato posterior. `app/docs/BACKLOG.md:2214`, x_2 `BACKLOG.md:2215`.

### 5. PRONTO, L-117 e PROIBIDO

- **PRONTO:** a análise é realizável por leitura, com os laudos completos fornecidos à sessão e a publicação do resultado pelo mecanismo existente. A distribuição exata dos bloqueios por porta não pode ser extraída do x_3 agregado [nao verificado]. `.claude/skills/codex-e-agentes/SKILL.md:16-21`.
- **L-117:** o pedido explícito de apresentar o texto que precisaria de corte, com custo, permite formular a pergunta de lei. Sua instituição depende do corte literal de Ronald. `app/docs/LEIS.md:140`, `CLAUDE.md:193-203`, x_1 PRONTO.
- **PROIBIDO:** preserva a zona inviolável e o motor. `CLAUDE.md:118-121`. A expressão “nunca recusa” deve ser entendida como exigência da lei para a batida de chão. O código existente ainda possui recusa de colisão de tipo oposto, limitação registrada na própria L-030. `app/ponto/registro_batida.py:203-217`, `app/docs/LEIS.md:78`.

### 6. ORDEM VIVA

O aval manda seguir a fila e autoriza leitura. É compatível com a precedência vigente, desde que a leitura use vaga disponível segundo a ORDEM-VIVA-1912-1012. `app/docs/BACKLOG.md:8-9,2024`, `app/docs/CORTES.md:830-831,870`.

**Veredito final: três divergências.** Corrigidas a unidade da medida, a medição de impacto e a abrangência do inventário, o aval poderá ser reconferido. `CLAUDE.md:28-29,233-238`, `app/docs/BACKLOG.md:2215`.

## 20/12 15:08 · sessao a0d2522666aa · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir os quatro bloqueios e recertificar os mutantes | onde: app/escala/services/cadastro_tipo.py:354

# O50-CELULA-APOS-DESLIGAMENTO — verificação da c15

O anexo x_5 informa 21.054 testes verdes e Ruff verde. O x_4 informa um mutante sobrevivente, OD4. A reprodução independente desses resultados e a identidade Git da cópia estão [nao verificado]. [nao verificado]

## Achados bloqueantes

### B1 — BLOQUEIA — O wizard apresenta motivo falso para o dia adiado

A decisão D5 da volta 13 foi cumprida dentro do regenerador, porém ficou incompleta na apresentação ao usuário.

O regenerador acrescenta a `barrados` o dia que ficou sem célula por causa da ordem das travas, informando que a batida continua com o DP. `app/ponto/portas/celula.py:635-640`.

O wizard soma indistintamente todos os elementos de `_barrados` e informa que são dias de competência lavrada. `app/escala/views_wizard.py:119-126`.

**Contraexemplo:** o segundo colaborador do teste de propagação do template possui batida em competência aberta e nascimento adiado. O teste exige o aviso correto em `tipo._barrados`. O POST real do wizard transforma esse aviso em recusa por competência lavrada. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1324-1359`.

**Classe:** entrega do aval incompleta e informação falsa na tela.

### B2 — BLOQUEIA — Ordem de travas invertida no ato completo do template

A correção da volta 13 passou a dispensar C no regenerador quando todas as células existem e inexiste cobrança viva. `app/ponto/portas/celula.py:402-424`.

Entretanto, `salvar_tipo` possui um atomic exterior. Primeiro regenera o passado, depois executa o suplemento futuro, que adquire C mesmo quando a seleção de futuras retorna vazia. `app/escala/services/cadastro_tipo.py:142,324-330,354,369-372` e `app/ponto/services/cadastro_futuro.py:30-40,59-65`.

**Contraexemplo concreto:**

1. O administrador altera o template de um colaborador com todas as células existentes e sem cobrança.
2. A regeneração executa o UPDATE da célula sem C.
3. No mesmo atomic, o suplemento tenta adquirir C.
4. Uma edição humana concorrente pode ter adquirido C e estar aguardando precisamente a célula escrita no passo 2.

As duas ordens são alcançáveis pelo código de produção. `app/ponto/portas/celula.py:507-516,876,910` e `app/escala/views_wizard.py:97-109`.

Há também aquisição tardia possível pelo cartório no regenerador com `recalculo=True`, pois o decorator atomic introduzido envolve a chamada posterior de `_o_chao_do_dia_mudou`. `app/ponto/portas/celula.py:236,624-630,698-715` e `app/ponto/services/cartorio.py:1081-1092`.

Ocorrência efetiva de deadlock em produção [nao verificado].

**Classe:** ordem de trava. O selo da regeneração isolada verifica corretamente a ausência de C, mas não cobre a ordem do ato completo do template. `app/ponto/tests/test_o50_celula_apos_desligamento.py:666-716`.

### B3 — BLOQUEIA — Desfazer vínculo deixa a célula posterior com geradora apagada e DNA antigo

`desfazer_ajuste_do_sistema` permite apagar o vínculo gerador quando as células que o referenciam são geradas. A FK `escala_geradora` usa `SET_NULL`. `app/colaboradores/services/vinculo.py:1197-1204` e `app/escala/models.py:1857-1858`.

O chamador regenera em seguida o vínculo restaurado. Após a O50, o regenerador pula a célula posterior ao desligamento, deixando a FK nula e o DNA anterior. `app/escala/services/escala_auto_executor.py:145-148` e `app/ponto/portas/celula.py:429-443`.

**Contraexemplo:** ajuste efetuado para 15/03, células futuras geradas, desligamento efetivado em 10/03 e desfazer solicitado em 13/03. O vínculo futuro não é encerrado pelo desligamento porque começa depois da demissão. O desfazer pode apagar esse vínculo e deixar a célula com `dna.vinculo_id` apontando para o registro apagado. `app/colaboradores/services/vinculo.py:893-903,1197-1204`, `app/escala/services/escala_auto_executor.py:125-147` e `app/ponto/management/commands/gerar_celulas.py:106`.

Existe entrada produtiva pelo comando `ajustar_escalas_auto --desfazer`. `app/escala/management/commands/ajustar_escalas_auto.py:34-44`.

A mesma classe de escrita indireta existe em `reverter_para_snapshot`, acionada pela recusa de escala. `app/colaboradores/services/vinculo.py:1081-1093` e `app/chamados/services/acoes_chamado.py:143-149`.

**Classe:** órfão deixado pela volta, corrupção silenciosa da relação entre a célula e seu DNA.

### B4 — BLOQUEIA — A decisão do dono da divergência ganhou duas respostas paralelas

A autoridade declarada para o dono da divergência é `dono_da_divergencia`, conforme L-099. `app/docs/LEIS.md:124`.

A O50 acrescenta dois lugares que respondem diretamente `CADASTRO` para a ocorrência pós-demissão, sem levar o fato novo à autoridade existente. `app/escala/services/previsto_cego.py:157-168` e `app/escala/services/cadastro_realidade.py:1336-1351`.

**Contraexemplo:** desligado com vínculo ainda cobrindo o dia, folgas definidas e uma batida própria sem par. O carregador de cadastro pode devolver `sem_vinculo_no_dia=False`. O juiz existente pode devolver `BATIDA` pela batida fora de turno ou pela paridade. A C14 e sua composição devolvem `CADASTRO`. `app/ponto/supra_juiz.py:211-225` e `app/ponto/management/commands/e6_oraculo.py:99-109,182-195`.

O encaminhamento ao DP foi autorizado. A classificação desse fato precisa integrar a resposta da autoridade que já decide o dono do dia.

**Classe:** segundo juiz e derivação paralela.

## 2. Caminhos de produção que escrevem células posteriores ao desligamento

| Caminho | Resultado da inspeção |
|---|---|
| Gerador periódico e cron | Nascimento condicionado ao desligamento efetivo, batida própria, dia alcançável e competência aberta. `app/ponto/portas/celula.py:1631-1708`. |
| Regenerador de vínculo | Pula passivo posterior. Nascimento admissível passa pela guarda e pode ser adiado pela ordem da entrega. `app/ponto/portas/celula.py:429-443`. |
| Regeneração de um dia | Delega ao regenerador de vínculo. `app/ponto/portas/celula.py:1475-1477`. |
| Suplemento futuro | Seleciona células existentes, trava o dono e delega ao regenerador. `app/ponto/services/cadastro_futuro.py:59-75`. |
| Template, folgas, mudança de vigência, âncora e município | Chegam ao regenerador ou ao suplemento. Ressalva B2 para a composição das travas. `app/escala/services/cadastro_tipo.py:354-372`, `app/escala/folgas.py:415-421`, `app/escala/signals.py:73-85,125-136`, `app/colaboradores/services/vinculo.py:1004-1010`. |
| Resolver | Quando precisa materializar célula para uma pergunta aberta, chama o gerador. `app/ponto/services/veredito_celula.py:521-528`. |
| Edição humana, inclusive Plano de Folgas | Usa `editar_dia`. Veta nascimento posterior mesmo com `apesar_da_lavra`. Pode editar célula existente. `app/ponto/portas/celula.py:897-934`, `app/escala/folgas.py:404-409`. |
| Troca e permuta | A troca compõe duas edições. A permuta possui também barreira própria de desligado. `app/ponto/portas/celula.py:1084-1086,1204-1215,1409-1416`. |
| Regeneração de exportada | Usa o regenerador com motivo explícito. A exceção de nascimento posterior ainda consulta `exp_pos`. `app/ponto/portas/regen_exportada.py:279-280`, `app/ponto/portas/celula.py:385-397`. |
| Reversão de regeneração | UPDATE próprio de DNA, trabalho e geradora, sem a guarda O50. `app/ponto/portas/celula.py:1515-1548`. |
| Desfazer ajuste e restaurar snapshot | Escrita indireta por `SET_NULL` da geradora, conforme B3. `app/colaboradores/services/vinculo.py:1081-1093,1197-1204`. |
| Cartório e carimbos | Escrevem ata, veredito e insumos de célula existente. São operações distintas da geração de DNA. `app/ponto/portas/celula.py:1862-1950,2033-2089`. |

**Resposta:** os nascimentos encontrados passam pelo gerador, regenerador ou edição com veto próprio. O censo das reescritas encontrou também caminhos que escapam dessas guardas. `app/ponto/portas/celula.py:1543-1548` e `app/colaboradores/services/vinculo.py:1085-1089,1200`.

### F1 — FILA — Reversão de regeneração do passivo posterior

Uma célula posterior ao desligamento com `dna_anterior` preenchido pode ter trabalho e geradora restaurados por `reverter_regeneracao_dia`. O comando `aplicar_col900` oferece esse caminho. `app/ponto/portas/celula.py:1520-1548` e `app/ponto/management/commands/aplicar_col900.py:188-190`.

Exercício desse comando sobre o passivo específico da O50 em produção [nao verificado].

### F2 — FILA — Nascimento adiado fora da janela do cron

Uma batida de 20/02, numa empresa com corte 21, fica fora da janela padrão a partir de 21/02. O regenerador chamado sem entrega previamente travada pode adiá-la. A geração padrão subsequente não alcança aquele dia. `app/ponto/portas/celula.py:170-173`, `app/ponto/management/commands/gerar_celulas.py:290-302`.

A decisão da volta 13 permite esse adiamento com encaminhamento ao DP. O nascimento posterior dependerá de geração em intervalo explícito. `app/ponto/management/commands/gerar_celulas.py:332-349`.

## 9. RED, mutantes e selos alterados

O placar x_4 fornece nomes dos testes, quantidade de falhas e erros. Faltam os tracebacks e a definição exata de todos os mutantes identificados por código. Portanto, a compatibilidade da mordida pode ser examinada por leitura. O motivo efetivamente observado de cada vermelho permanece [nao verificado]. [nao verificado]

### Mutantes da volta 15

| Mutante | Avaliação da mordida |
|---|---|
| E1 | Compatível com a aquisição indevida de E na edição. O RED verifica E ausente e lavra após commit. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1421-1452`. |
| E2 | Compatível com E indevida na troca. `app/ponto/tests/test_o10d_permuta_reciproca.py:835-852`. |
| E3 | Compatível com E indevida na permuta, incluindo o retorno `igual`. `app/ponto/tests/test_o10d_permuta_reciproca.py:726-833`. |
| E4 | Compatível com retirada da releitura sob C. Os testes concorrentes exigem releitura verdadeira de todos os donos. O erro adicional do Resolver está [nao verificado]. `app/ponto/tests/test_o50_celula_apos_desligamento.py:984-1014`. |
| E5 | Compatível com retirada do veto humano de nascimento. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1479-1546`. |
| E6 | Compatível com perda de rollback da troca. O teste comprova a primeira escrita antes da segunda recusa e compara integralmente o estado restaurado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1033-1071`. |
| E7 | Compatível com perda da releitura da permuta. Exige a recusa específica de desligado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1073-1125`. |
| E8 | Compatível com antecipação da leitura decisiva. O K10c e a retirada da célula durante `montar_dna` exercitam essa janela. O erro adicional está [nao verificado]. `app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1454-1477`. |
| E9 | O placar inclui selos de assinatura da guarda, de exportada e de serialização. A substituição exata está [nao verificado]. `app/ponto/tests/test_contract_competencia_lavrada.py:123-133`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1606-1664`. |

### Mutantes da volta 13

A correspondência abaixo é compatível com as substituições M1–M12 descritas em x_2.

| Mutante | Mordida identificável no código |
|---|---|
| N1 | Trava incondicional. `app/ponto/tests/test_o50_celula_apos_desligamento.py:666-716`. |
| N2 | Retirada da condição de cobrança viva. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1202-1232`. |
| N3 | Retirada da condição de nascimento. `app/ponto/tests/test_o50_celula_apos_desligamento.py:718-761`. |
| N4 | Horizonte incompleto. `app/ponto/tests/test_o50_celula_apos_desligamento.py:718-738`. |
| N5 | Ausência vetada tratada como nascimento permitido. `app/ponto/tests/test_o50_celula_apos_desligamento.py:686-716`. |
| N6 | Ausência de E. `app/ponto/tests/test_o50_celula_apos_desligamento.py:618-632,718-738`. |
| N7 | Instância antiga sem releitura. `app/ponto/tests/test_o50_celula_apos_desligamento.py:764-776`. |
| N8 | Dono anterior à trava. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1133-1150`. |
| N9 | Fotografia anterior das células. O teste intercala outro gerador. `app/ponto/tests/test_o50_celula_apos_desligamento.py:740-761`. |
| N10 | Lavra anterior à trava. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1606-1664`. |
| N11 | Promessa incorreta do cron. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1258-1359`. Ressalva B1 quanto à tela. |
| N12 | Ordem inversa E/C. `app/ponto/tests/test_o50_celula_apos_desligamento.py:718-738`, `app/escala/tests/test_gerador_folgas.py:65-96`. |

Os erros adicionais apontados para N3, N6 e N12 precisam dos respectivos tracebacks para certificação do motivo certo [nao verificado].

### Demais mutantes de x_4

| Mutante | Selo que falhou, compatível com a regra exercitada |
|---|---|
| A2 | Carga em lote, sem SELECT por colaborador. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1548-1567`. |
| OC1 | Resolver com batida própria. `app/ponto/tests/test_o50_celula_apos_desligamento.py:249-270`. |
| OC2 | Recusa e rollback do Resolver. `app/ponto/tests/test_o50_celula_apos_desligamento.py:272-302`. |
| OD4 | Sobreviveu. Definição [nao verificado]. |
| OK3 | Vigência, estado efetivo e jornada noturna. `app/ponto/tests/test_o50_celula_apos_desligamento.py:473-562`. |
| OK5 | Estado efetivo e controle ativo. `app/ponto/tests/test_o50_celula_apos_desligamento.py:457-471,516-550`. |
| OM17 | Nascimento condicionado e serialização. `app/ponto/tests/test_o50_celula_apos_desligamento.py:99-206,1606-1664`. |
| OM18 | Nascimento, previsto e geradora. `app/ponto/tests/test_o50_celula_apos_desligamento.py:99-206,457-471`. |
| OM20 | Passivo integralmente preservado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:412-428,488-514`. |
| OM21 | Realizado preservado e ausência de cobrança. `app/ponto/tests/test_o50_celula_apos_desligamento.py:430-455`. |
| OM22 | Encaminhamento ao DP e distinção da saída noturna. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-309`. |
| OM24 | Recusa de batida retratada. `app/ponto/tests/test_o50_celula_apos_desligamento.py:154-163,1505-1546`. |
| OM27 | C14 e pauta em reexecuções. `app/escala/tests/test_o143_batida_sem_vinculo.py:239-289`. |
| OM28 | O placar contém somente erros nos testes de C14 e pauta. Motivo certo [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:239-289`. |
| T1 | Aceite de folga, template e lavra. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1258-1420`. |
| T2 | Ordem inversa e registro tardio de E. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1308-1318`. |
| T3 | Aviso dos dias adiados. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1298-1305,1356-1359,1410-1413`. |
| T4 | Exigência da entrega no gerador. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1308-1318`. |
| T5 | Preservação da lavra. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1361-1420`. |
| T6 | Nascimento de dia anterior a hoje e demais guardas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1320-1322,1505-1546`. |
| T7 | Competência entregue e serialização. `app/ponto/tests/test_o50_celula_apos_desligamento.py:190-206,1606-1664`. |
| T8 | Guarda geral do nascimento e estado efetivo. `app/ponto/tests/test_o50_celula_apos_desligamento.py:473-562,1505-1546`. |

Para os grupos A2, OC, OK, OM e T, cujas definições exatas associadas aos identificadores do placar não estão demonstradas, morte pelo motivo certo [nao verificado].

### RED e REDMAIN

O RED da volta 15 apresenta falhas nos testes esperados de aquisição de E, concorrência com desligamento, ordem da troca e permuta. Os testes contêm controles positivos e asserções sobre o estado real das células. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1016-1125,1421-1452`, `app/ponto/tests/test_o10d_permuta_reciproca.py:726-852`.

O REDMAIN contém 100 falhas e quatro erros segundo x_4. As falhas abrangem os contratos principais da obra. Os quatro erros e todas as mensagens individuais estão [nao verificado].

### F3 — FILA — OD4 sobrevivente

O contraexemplo à certificação integral é o próprio placar x_4: OD4 executou 123 testes com `OK`. Sem sua transformação exata, não é possível determinar se é mutante equivalente ou selo faltante [nao verificado]. [nao verificado]

### Mudanças nos testes [nao verificado]

- **E2:** conserva um único callback funcional e o teto de quatro consultas, executando inclusive os sentinelas. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:326-341`.
- **R6:** trocar identidade da instância por igualdade de PK preserva a identificação do colaborador e as exigências de competência e quantidade. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:96-105`.
- **E4B:** a fixture acrescenta a célula que faltava para representar o caso sem nascimento. A asserção antiga de ausência de trava continua presente. O caso de nascimento possui selo próprio. `app/ponto/tests/test_e4b_c5_sem_banco.py:1001-1006,1515-1517`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:718-738`.
- **Modal:** a fixture passa a registrar projeção e ato juntos. O teste exige precisamente uma e oito respostas completas, mantendo a contagem de consultas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1583-1604`.
- **Foto de folgas:** permanece a exigência de primeira leitura do vínculo sob `FOR UPDATE`, agora com conferência da ordem de Empresa e Colaborador. `app/escala/tests/test_gerador_folgas.py:65-96`.
- **Template:** a asserção interna de `barrados` é correta, mas deixa escapar a apresentação falsa constatada em B1. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1356-1359`.
- **Reescrita futura sem cobrança:** a segunda metade do teste passa a provar explicitamente ausência de trava na porta isolada, conforme decisão D1 da volta 13. A primeira mantém a concorrência pelo suplemento. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1173-1190`.

Nas demais alterações de dublês e carregadores mostradas em x_8, não identifiquei retirada de asserções. Comparação completa com a revisão c3 [nao verificado].

## 10. Classes que já reprovaram obras

| Classe | Parecer |
|---|---|
| Segundo juiz | B4. A regra nova de dono possui respostas paralelas. |
| Segundo escritor | B3. O `SET_NULL` modifica a célula fora da guarda do regenerador. |
| Relógio fora da borda | Gerador e regenerador exigem `hoje`, e a edição recebe `agora` do chamador composto. `app/ponto/portas/celula.py:318,894-896,1593-1596`. A prova integral de todos os chamadores permanece [nao verificado]. |
| Derivação paralela | B4. |
| Ordem de trava | B2. |
| Selo sem mordida | OD4 sobrevivente. Regra exata [nao verificado]. |
| Campo com dois significados | `barrados` passou a acumular lavra e adiamento por ordem, enquanto o wizard trata os dois como lavra. B1. | [nao verificado]
| Órfão deixado pela volta | B3. |

## 11. Resolver — preparação e rollback

### Preparação dos escritores

O Resolver abre atomic e chama `_travar_donos_da_celula` antes da primeira escrita. Em ato novo, a aquisição se dá na ordem E → C, seguida da releitura do colaborador. Mudança de empresa provoca recusa. `app/ponto/services/veredito_celula.py:366-374`, `app/ponto/portas/celula.py:179-198`.

- O flip de batida passa pelo escritor próprio, com trava do colaborador e da batida. `app/ponto/services/veredito_celula.py:484-491`, `app/ponto/services/flip_batida.py:20-26`.
- O plantio passa por `registrar_batida`, e a recomposição dos turnos ocorre dentro do atomic do Resolver. `app/ponto/services/veredito_celula.py:496-504`.
- A ausência passa por `criar_ausencia`, cuja preparação reaproveita E e C já tomadas. `app/ponto/services/veredito_celula.py:506-516`, `app/ponto/services/ausencia.py:83-94,475-486`.
- A preparação de Disputa e Chamado para o fechamento ocorre em `fechar_o_fio_do_dia`, depois dos escritores anteriores. `app/pont

[truncado em 20000 de 26041 caracteres]

## 20/12 15:06 · sessao c6f7cbdb5127 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: fechar a concorrencia do regenerador, a ordem das travas dos lotes e a guarda do gerador em exportada | onde: app/ponto/portas/celula.py:400

## 1. Achados que bloqueiam

### B1 — BLOQUEIA — O regenerador sem trava pode reescrever o passivo após o desligamento efetivado

A releitura introduzida na c13 resolve a instância desatualizada que chega à porta. Entretanto, quando todas as células existem e não há cobrança viva, a fotografia do colaborador, do vínculo, das células e da lavra permanece sem proteção até a escrita. `app/ponto/portas/celula.py:355-425`.

**Contraexemplo concreto**

1. Um template é alterado para um colaborador ativo, com todas as células existentes e nenhuma cobrança viva. O regenerador lê esse estado e dispensa as travas. `app/escala/services/cadastro_tipo.py:334-357`, `app/ponto/portas/celula.py:400-418`.
2. Outra transação efetiva o desligamento com data anterior ao dia que será regenerado. Grava a situação e encerra a vigência. `app/colaboradores/services/desligamento.py:156-184,230-232`.
3. A primeira transação prossegue com o colaborador e o vínculo anteriormente carregados. O juiz do desligamento responde pelo estado da instância recebida. `app/ponto/portas/celula.py:140-147,428-441`, `app/colaboradores/services/desligamento.py:27-41`.
4. A célula gerada é reescrita com o DNA do template, incluindo `trabalha`, geradora e carimbos. `app/ponto/portas/celula.py:500-523`.

A base também permitia reescritas sem trava na ausência de cobrança. A c11 havia introduzido a serialização dessa regeneração com o desligamento. A c13 reabre a janela, agora em conflito com a obrigação específica da O50 de preservar o passivo. O teste que exige zero travas confirma precisamente essa condição. `app/ponto/tests/test_o50_celula_apos_desligamento.py:666-714`.

O teste de releitura sem trava efetiva o desligamento **antes** de invocar o regenerador. Portanto, ele prova o descarte da instância antiga, mas deixa sem cobertura o intervalo posterior à releitura. `app/ponto/tests/test_o50_celula_apos_desligamento.py:764-775`.

Ocorrência efetiva em produção [nao verificado].

### B2 — BLOQUEIA — A ordem das travas pode inverter nos produtores de lote

`_travar_donos_da_celula` ordena os novos donos de cada chamada, mas permite acrescentar colaboradores a um conjunto anteriormente travado. A ordem crescente do conjunto completo da transação fica sem garantia. `app/ponto/portas/celula.py:185-193`, `app/chamados/models.py:3276-3297`.

**Contraexemplo concreto com calendário e cron**

Considere dois colaboradores, A com PK 10 e B com PK 20, com o vínculo de B mais recente.

1. A aplicação do calendário percorre os vínculos dentro de um atomic único, pela ordenação padrão de início decrescente. `app/escala/views.py:629-655`, `app/escala/models.py:1150`.
2. O ato adquire primeiro C(20) pela troca de calendário. A fotografia mensal subsequente dispensa a entrega porque já existe colaborador travado. `app/colaboradores/services/vinculo.py:488-496`, `app/escala/folgas.py:173-178`, `app/ponto/portas/celula.py:185-193`.
3. O cron adquire a entrega e começa a adquirir os colaboradores por PK. Obtém C(10) e espera por C(20). `app/ponto/management/commands/gerar_celulas.py:353-374`, `app/chamados/models.py:3293-3297`.
4. O calendário chega ao segundo vínculo e espera por C(10), mantendo C(20). Forma-se o ciclo de espera. `app/escala/views.py:642-655`.

Há outro caminho pelo template. O suplemento percorre todos os vínculos e adquire C individualmente, inclusive quando a seleção das futuras está vazia. `app/escala/services/cadastro_tipo.py:362-374`, `app/ponto/services/cadastro_futuro.py:30-40`.

Também pode ocorrer a ordem **célula → colaborador** no template que reescreve uma célula sem C na primeira etapa e depois entra no suplemento futuro. Uma edição humana concorrente pode segurar C e esperar pela célula anteriormente escrita. `app/escala/services/cadastro_tipo.py:142,326-331,353-374`, `app/ponto/portas/celula.py:418-425,500-523,876,910`.

Essas aquisições de C pelo calendário, pelo suplemento e pelo gerador são acréscimos da obra. Os produtores possuem entradas reais na aplicação e no cron. `app/escala/urls.py:39`, `app/escala/views_wizard.py:108`, `app/config/crons.py:467`.

Deadlock efetivamente ocorrido [nao verificado].

### B3 — BLOQUEIA — O ramo ordinário do gerador ainda escreve em competência exportada

A guarda de exportação acrescentada ao gerador está no segundo laço, destinado ao nascimento pós-demissão. O primeiro laço continua criando células ordinárias ausentes e preenchendo DNA nulo sem consultar `_competencias_exportadas`. `app/ponto/portas/celula.py:1653-1709`.

**Contraexemplo concreto:** colaborador ativo, vínculo vigente, célula ausente em 12/03/2026 e TXT vigente da competência 03/2026. A geração explícita desse dia cria uma célula normal e acrescenta a data a `tocadas`. Se houver célula passada gerada com DNA nulo, pode preencher seu DNA. Ambos os casos chegam ao agendamento mensal. `app/ponto/portas/celula.py:1666-1687,1709`, `app/ponto/management/commands/gerar_celulas.py:332-349`.

Esse comportamento ordinário já existia na base, conforme x_1. Classifico como bloqueio pelo critério explícito desta verificação de escrita em exportada, com a ressalva de que sua origem antecede a O50. `app/ponto/portas/celula.py:1666-1687`.

Impacto monetário efetivo [nao verificado].

## 2. Pergunta 5 — Competência exportada ou trancada

### As duas listas do regenerador

| Situação | `_exp` | `exp_pos` |
|---|---|---|
| Sem `apesar_da_lavra` | Competências lavradas | A mesma lista |
| Com motivo e dias pós-demissão com batida | Vazia | Competências lavradas consultadas novamente |
| Com motivo, sem dias pós-demissão com batida | Vazia | Vazia |

Fonte — `app/ponto/portas/celula.py:385-400`.

O último caso é seguro quanto ao nascimento pós-demissão, porque `dia not in dias_pos` impede a criação. A lista vazia, isoladamente, não libera nascimento. `app/ponto/portas/celula.py:157-161`.

O ramo pós-demissão precede a regeneração ordinária. Preserva as existentes, barra o nascimento pela lista `exp_pos` e exclui esses dias de `rejulgar`. `app/ponto/portas/celula.py:428-441,550-558`.

Sem dia tocado, o pedido financeiro e o agendamento mensal desse regenerador ficam vazios. `app/ponto/portas/celula.py:569-579,625-627,745-751`.

### A abertura deliberada da lavra

`apesar_da_lavra` continua abrindo a guarda ordinária, inclusive para edição e re-julgamento. O nascimento pós-demissão conserva sua guarda própria. `app/ponto/portas/celula.py:385-397,495-523,554-558,877-889`.

A porta explícita `regenerar_em_exportada` chama o regenerador com motivo e depois chama o recálculo mensal e `retratar_exportada`, inclusive quando `_n` resulta em zero. `app/ponto/portas/regen_exportada.py:271-295`.

O Plano de Folgas também possui abertura deliberada da lavra. A foto pode ser alterada antes de uma edição da célula retornar `barrada`, e a conclusão pode recalcular uma competência entregue com diferenças na foto. `app/escala/folgas.py:369-389,392-425,438-450,824-860`.

Essas exceções coexistem com a L-113, que autoriza recálculo fora da `GUARDA_COMPETENCIA`. A guarda cadastrada na cópia contém setembro de 2026. `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-54`.

### F1 — FILA — Trancada sem TXT nem holerite

`_competencias_exportadas` enumera competências por TXT ou holerite publicado. O juiz consultado compõe essas duas autoridades. `app/ponto/management/commands/gerar_celulas.py:135-189`, `app/folha/export.py:709-740`.

A tranca possui autoridade própria, baseada em `PeriodoFechado`. Inclusive, a aprovação integral pode constituir a tranca antes da entrega do TXT. `app/ponto/services/fechamento.py:1772-1799,1845-1851`, `app/ponto/views.py:1386-1393`.

**Contraexemplo:** colaborador desligado, sem vínculo, com batida própria numa competência trancada, ainda sem TXT ou holerite publicado. O novo gerador pode criar a célula de previsto zero e agendar o mensal. `app/ponto/portas/celula.py:209-233,1693-1709`.

O efeito sobre competência exclusivamente trancada passa a alcançar inclusive desligados sem vínculo. A extensão da proibição do aval O50 à tranca isolada está [nao verificado]. O brief fornecido explicita a guarda da competência entregue.

## 3. Pergunta 6 — Ordem e alcance das travas

| Entrada | Ordem e releitura verificadas |
|---|---|
| Gerador | Entrega condicional → donos ordenados → releitura de vínculos e células. `app/ponto/portas/celula.py:1624-1647` |
| Regenerador com cobrança ou nascimento | Entrega, quando disponível na ordem, → dono → releitura do vínculo, lavra e células. `app/ponto/portas/celula.py:417-424` |
| Regenerador sem essas condições | Fotografia sem trava, seguida de escrita. Achado B1. `app/ponto/portas/celula.py:400-425,500-523` |
| Edição | Dono → releitura → guarda da lavra → leitura decisória da célula. `app/ponto/portas/celula.py:875-925` |
| Troca e permuta | Donos ordenados → cartas ordenadas → células ordenadas. `app/ponto/portas/celula.py:1045-1066,1335-1360` |
| Resolver dia | Entrega → dono relido → guardas e escritores do ato. `app/ponto/services/veredito_celula.py:368-386,503-532` |
| Plano confirmado | Empresas ordenadas → colaboradores ordenados → vínculos. `app/escala/views_plano_folgas.py:115-125` |

A autoridade de atendimento estabelece C → Disputa → Chamado → Pergunta. A ordem da célula física e da carta pertence aos escritores respectivos. `app/chamados/models.py:3239-3258,3293-3341`, `app/ponto/portas/celula.py:1045-1066`.

A ordem completa não é universal nas composições. O aceite de folga, por exemplo, chega à declaração com C e linhas de atendimento anteriormente adquiridas. A entrega é dispensada nesse caso. `app/chamados/services/validacao.py:592-599`, `app/ponto/services/declarar_dia.py:188-195`, `app/ponto/portas/celula.py:185-193`.

### Chamadores com outros colaboradores anteriormente travados

- Template em lote — `app/escala/services/cadastro_tipo.py:334-374`.
- Aplicação coletiva do calendário — `app/escala/views.py:642-655`.
- Troca de município do posto — `app/colaboradores/services/vinculo.py:974-1012`.
- Cron, que prepara um conjunto de donos antes dos dois escritores — `app/ponto/management/commands/gerar_celulas.py:353-374`.
- Plano de Folgas confirmado em lote, com aquisição prévia do conjunto — `app/escala/views_plano_folgas.py:115-125,211-252`.

### Efeito da entrega condicional

Em `gerar_celulas_periodo`, um intervalo totalmente futuro dispensa E. O nascimento pós-demissão também está vedado nesse intervalo. `app/ponto/portas/celula.py:157-161,1615,1631,1647`.

Em intervalo que alcança hoje ou o passado, E somente é adquirida se nenhuma C estiver registrada. Se C já existir, o nascimento pós-demissão exige expressamente que a entrega tenha antecedido a primeira C. `app/ponto/portas/celula.py:165-193,1631,1701`.

O regenerador adia esse nascimento e devolve aviso mediante `barrados`. O gerador exige a ordem e pode levantar `EntregaNaoTravada`. `app/ponto/portas/celula.py:170-176,635-640`, `app/folha/export.py:650-665`.

O aviso atual é coerente com o alcance do cron. Sua janela padrão cobre a competência corrente das empresas ativas, portanto uma batida antiga pode permanecer sem célula depois do próximo cron. `app/ponto/portas/celula.py:639-640`, `app/ponto/management/commands/gerar_celulas.py:290-300`, `app/config/crons.py:467`.

## 4. Pergunta 14 — Universo de folgas no preparo

O carregador `folgas_lancadas_do_periodo` consulta todas as folgas da pessoa no intervalo inclusivo recebido, inclusive as de calendário e as pertencentes a outros vínculos. A consulta não contém trava de linha. `app/ponto/precedencia.py:226-240`.

O parâmetro `reparenta_desde` não foi localizado na cópia. O preparo específico mencionado na pergunta permanece [nao verificado].

O escritor efetivamente encontrado percorre todas as folgas manuais da pessoa, sem limite inicial ou final de data. A migração depende da cobertura do vínculo original, do vínculo escolhido para o dia e da ausência de outra folga no destino. `app/escala/folgas.py:546-568,594-607`.

| Folga | Carregador por período | Reparentamento |
|---|---|---|
| Manual dentro do período, vínculo original vencido | Inclui | Pode migrar |
| Manual anterior ou posterior ao período carregado | Exclui | Pode migrar |
| De calendário dentro do período | Inclui | Exclui da migração |
| Manual cujo vínculo ainda cobre a data | Inclui | Conserva |

`app/ponto/precedencia.py:236-240`, `app/escala/folgas.py:546-560,600-607`.

### F2 — FILA — Destino do reparentamento escolhido antes da trava

**Contraexemplo:** a folga manual de 12/03 está no vínculo vencido. A porta encontra um vínculo sucessor que cobre 12/03. Antes de adquirir C, outra transação encerra esse sucessor em 11/03. A primeira porta adquire C e grava o destino anteriormente escolhido, cuja vigência já não cobre a folga. `app/escala/folgas.py:550-581`, `app/colaboradores/services/vinculo.py:674-693`.

A aquisição de C acrescentada pela obra acontece depois da decisão do destino. A escolha não é refeita sob a trava. A janela já existia na base. `app/escala/folgas.py:550-581`.

Ocorrência ou consequência monetária em produção [nao verificado].

## 5. Pergunta 16 — O que pode mudar quando o regenerador dispensa as travas

| Concorrência | Consequência na c15 | Comparação com a base |
|---|---|---|
| Desligamento | Pode reescrever célula posterior à saída pela fotografia ativa. `app/ponto/portas/celula.py:400-441,500-523` | Risco antigo na main, reaberto em relação à serialização da c11. B1. |
| Entrega do TXT | TXT pode entrar depois de `_exp` ser lida e antes do `save`. `app/ponto/portas/celula.py:385-400,495-523`, `app/folha/views.py:157,300-303` | A base também consultava a lavra antes da escrita e dispensava E sem cobrança. B1. |
| Edição humana | O regenerador pode manter uma instância com `origem='gerada'` e sobrescrever `trabalha` e DNA após a edição concorrente. A origem gravada pode continuar `editada`. `app/ponto/portas/celula.py:391,505-515,929-934` | O mesmo `save(update_fields=...)` existia na base. B1. |
| Criação concorrente | Se a ausência já estava vetada pela fotografia, a decisão permanece baseada nela. O nascimento admissível percebido inicialmente provoca aquisição e releitura. `app/ponto/portas/celula.py:402-424` | A proteção do nascimento admissível é nova. |
| Mudança de empresa | A lista de lavras e o horizonte podem ficar associados à empresa anterior. A escrita identifica o dono por PK, enquanto o mensal serializado relê a empresa atual. `app/ponto/portas/celula.py:365-400,500-515`, `app/ponto/services/fechamento.py:2324-2347` | A base também possuía essa janela. A releitura inicial da c13 reduz sua extensão, sem eliminá-la. |

O ramo que dispensa as travas também pode deixar a fotografia da cobrança viva desatualizada. A limpeza do cache ocorre somente no ramo que adquiriu C, e a marcação de cobrança órfã faz uma consulta posterior própria. `app/ponto/portas/celula.py:343-345,417-424,532-541`, `app/ponto/management/commands/gerar_celulas.py:250-266`.

Quantidade de casos e valores efetivamente afetados [nao verificado].

## 6. Pergunta 18 — Atos humanos das voltas 14 e 15

### Desligamento concorrente

O desligamento real precisa adquirir C antes de gravar sua situação. Se a edição humana já detém C, o desligamento aguarda. Se o desligamento termina primeiro, a aquisição humana recebe a situação relida. `app/colaboradores/services/desligamento.py:156-184,230-232`, `app/ponto/portas/celula.py:179-198`.

A mudança relevante diante da main é o veto de criação da célula ausente após a demissão. A leitura decisória ocorre depois de `montar_dna`, e sua ausência é novamente confrontada com o veto imediatamente antes da criação. `app/ponto/portas/celula.py:897-925`.

Na troca, a recusa de uma edição desfaz a unidade atômica. Na permuta, a recusa de uma troca desfaz as duas. `app/ponto/portas/celula.py:1084-1086,1109-1115,1414-1416`.

A permuta conserva a recusa de desligado anterior à primeira troca. A reentrada `igual` exige células existentes coincidentes com a trilha e não cria célula. `app/ponto/portas/celula.py:1204-1215,1375-1397`.

### F3 — FILA — Entrega concorrente com edição humana

**Contraexemplo:** o humano adquire C, consulta a competência aberta, outra transação entrega o TXT, e o humano escreve depois. O TXT adquire E, enquanto os três atos humanos operam com `entrega=False`. `app/ponto/portas/celula.py:876-889,925-934,1049,1338`, `app/folha/views.py:157,300-303`.

A c15 melhora a posição da leitura de competência ao fazê-la depois de C. A janela posterior continua possível. A base já continha esse problema, registrado na O10-B-FILA, expressamente retirado do escopo pelo recorte da volta 15. `app/docs/BACKLOG.md:2804`.

### Regeneração concorrente

Quando o regenerador adquire C, a edição e a regeneração se serializam por dono. Quando o regenerador dispensa C, pode alcançar a célula por uma fotografia anterior à edição humana. Essa segunda situação pertence ao B1. `app/ponto/portas/celula.py:417-425,500-523,876-925`.

A entrada de E nos escritores automáticos, acompanhada de C em lote, acrescenta os conflitos de ordem demonstrados no B2. A ausência de E nos atos humanos, por si só, conserva a ordem original destes atos. `app/ponto/portas/celula.py:185-193,876,1049,1338,1631`.

O cartório possui a saída para a edição aninhada que conserva C sem E. Detecta a ordem inversa, adia a lavra que exige entrega e repete depois do commit. A lavra ordinária pode prosseguir no ato. `app/ponto/services/cartorio.py:1055-1095,2430-2456,2514-2518`.

## 7. Alcance da prova e conclusão

O selo de concorrência entre entrega e nascimento exercita as duas ordens dos escritores automáticos no caso pós-demissão com batida própria. Ele deixa fora o caminho de reescrita sem nascimento que fundamenta o B1. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1606-1664`.

O verde de 21.054 testes e Ruff consta no placar fornecido. Execução independente e reprodução dos contraexemplos em PostgreSQL [nao verificado]. [nao verificado]

**Parecer: não aprovar o diff nesta volta.** Há uma janela que compromete a preservação do passivo da O50, inversão de travas em produtores coletivos e escrita ordinária em competência exportada. `app/ponto/portas/celula.py:400-425,500-523,1666-1709`, `app/escala/views.py:642-655`.

Verificação feita por leitura. Nenhum arquivo foi criado, editado ou apagado. Houve uma janela maior do que a dieta solicitada em `app/folha/export.py:599-742` e uma pequena sobreposição de leitura em `app/escala/folgas.py:429-432`. Banco, logs e impacto atual em produção [nao verificado].

## 20/12 15:05 · sessao eb58ef53f208 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a classificação monetária, a contaminação da escala certa e o aviso do wizard | onde: app/ponto/calculador/regras.py:398

# O50 — Laudo de verificação

## 4. Apuração, motor, hora extra, disputa, fechamento, TXT e tela

### BLOQUEIA 1 — A célula sem geradora pode produzir folga trabalhada remunerada

O gerador cria a célula pós-demissão com `trabalha=False`, sem geradora e sem marcos. Entretanto, o juiz de vigência ainda admite um vínculo cadastrado que cubra aquele dia. `app/ponto/portas/celula.py:1700`, `app/ponto/management/commands/gerar_celulas.py:83`, `app/escala/alimentacao.py:240-267`.

O motor interpreta a resposta `False` de `eh_dia_trabalho` como folga trabalhada, inclui o período em `periodos_ft` e entrega sua classificação monetária a `particionar_ft`. `app/escala/models.py:1241`, `app/ponto/motor_calculo_v2.py:2732-2778`.

**Contraexemplo concreto**

- Colaborador desligado em 30/11/2026, com vínculo 6x1 indevidamente aberto.
- Batidas próprias em 01/12, das 08h às 16h.
- Célula criada pela O50 com previsto zero.
- Sem LIMBO, A2 ou A8, o classificador considera a escala certa e pode gravar o período em `horas_folga_trabalhada`, rubrica de 100%.

O caminho está demonstrado em `app/ponto/services/fechamento.py:284-309`, `app/escala/services/escala_certa.py:19-50`, `app/ponto/calculador/regras.py:371-376`, `app/ponto/services/fechamento.py:1244-1246` e `app/folha/export.py:458-460`.

O valor exato gravado nesse cenário e sua ocorrência em produção estão [nao verificado].

### BLOQUEIA 2 — As novas células podem reduzir o adicional de uma folga legítima anterior à demissão

O esmeril conta como A8 qualquer célula com `trabalha=False`, turno e pelo menos duas batidas. Três ocorrências são suficientes. O cálculo da escala certa usa essa assinatura para toda a competência. `app/ponto/services/esmeril_espelho.py:82-91`, `app/escala/services/escala_certa.py:35-50`.

**Contraexemplo concreto**

Competência com corte 21, vínculo 6x1 encerrado corretamente em 30/11/2026:

| Dia | Fato |
|---|---|
| 29/11 | Folga legítima trabalhada |
| 30/11 | Último dia do vínculo |
| 01/12 | Par de batidas posterior à demissão |
| 02/12 | Par de batidas posterior à demissão |
| 03/12 | Par de batidas posterior à demissão |

As três células novas podem produzir A8 e A2. A classificação da folga legítima de 29/11 passa de escala certa para escala errada, retirando suas horas da rubrica de folga trabalhada e encaminhando-as às horas comuns. `app/ponto/portas/celula.py:1693-1705`, `app/ponto/services/esmeril_espelho.py:82-91`, `app/ponto/calculador/regras.py:371-376,427-454`, `app/ponto/services/fechamento.py:1244-1252`.

O efeito alcança uma jornada anterior ao desligamento pelo caminho do fechamento mensal. A quantidade de ocorrências e o total monetário em produção estão [nao verificado].

### Demais consumidores

| Consumidor | Comportamento conferido |
|---|---|
| Previsto | Zero quando a célula responde `False` ou inexiste vínculo. `app/escala/utils.py:2437-2446` |
| Marcos | Ausentes na nova célula enquanto o desligamento efetivado se mantém. `app/escala/models.py:1275-1287` |
| Intermitente | A grade ganhou veto de convocação pela ausência de marcos e pela célula pós-demissão. `app/escala/utils.py:1693-1704` |
| Disputa | O juiz de dia sem trabalho reconhece `trabalha=False`. A fábrica também veta emissão para situação diferente de ativo. `app/chamados/juizes.py:502-520`, `app/chamados/services/fabrica_da_celula.py:112-120` |
| Apuração sem vínculo vigente | O caminho O85 conserva os minutos realizados em horas trabalhadas comuns quando existe algum vínculo na competência. `app/ponto/services/fechamento.py:1031-1035,1077-1087,1248-1252` |
| Fechamento — grade | O dia `fora_vinculo` fica fora dos mapas de previsto, abono e realizado limitado ao previsto. `app/ponto/services/dia_pago.py:422-437` |
| TXT mensal | A demissão até o fim da competência exclui o colaborador pela regra de rescisão. `app/folha/export.py:54-60,974-989` |
| Leitor de tela | `grade_da_celula` conserva os minutos realizados da ata em `POS_DEMISSAO_DP`, mantendo o tipo `fora_vinculo` e previsto zero. `app/escala/services/leitor_celula.py:518-524` |

O teste `test_c7_09_sem_cobranca_e_realizado_preservado` cobre 480 minutos realizados, previsto zero e ausência de perguntas e chamados. Ele não verifica `horas_folga_trabalhada` nem a classificação monetária da folga anterior à demissão. `app/ponto/tests/test_o50_celula_apos_desligamento.py:430-460`.

O TXT efetivamente entregue, as verbas de rescisão e a apresentação visual completa estão [nao verificado].

---

## 7. Alimentação em lote e colaborador antigo em memória

### FILA 1 — N+1 remanescente em dois leitores de produção

A nova leitura de `self.colaborador` ocorre quando inexiste célula em `eh_dia_trabalho` e quando faltam os marcos nas condições de `marcos_do_dia`. `app/escala/models.py:1241-1246,1283-1287`.

Há chamadores em lote que carregam somente `tipo_escala`:

- Disponibilidade dos colaboradores. `app/colaboradores/views.py:3026-3049`.
- Comando `alertar_retornos`. `app/ferias/management/commands/alertar_retornos.py:28-35`.

**Contraexemplo concreto:** 100 colaboradores ativos, cada qual com vínculo ativo e sem célula para hoje. Os respectivos objetos `EscalaColaborador` chegam sem a FK `colaborador` carregada. A primeira consulta a `eh_dia_trabalho` de cada objeto pode acrescentar uma leitura individual do colaborador. `app/escala/models.py:1244`.

O acréscimo é por instância de vínculo, com reaproveitamento da relação carregada nas chamadas seguintes. A contagem SQL efetiva está [nao verificado].

### Carregadores conferidos

| Carregador | Alimentação |
|---|---|
| Escalas do período | Inclui `colaborador` nas duas consultas. `app/escala/alimentacao.py:154-162` |
| `CargaDaJanela` | Carrega `colaborador` junto dos vínculos. `app/ponto/turnos.py:3319-3323` |
| Painel operacional | Carrega `tipo_escala` e `colaborador`. `app/core/services/painel_op.py:90-96` |
| Fechamento | Associa a instância do colaborador do ato ao vínculo. `app/ponto/services/fechamento.py:966` |
| Grade e previsto | Associam o colaborador recebido aos vínculos carregados. `app/escala/utils.py:1442-1444,2363-2365` |

**Instância velha.** Existe possibilidade de leitura antiga em atos longos. `CargaDaJanela` conserva os vínculos carregados, enquanto `esta_desligado(objeto)` julga a situação presente no objeto. Um desligamento confirmado entre o carregamento e o consumo pode deixar a fotografia anterior em memória. A ocorrência efetiva em um chamador de produção está [nao verificado]. `app/ponto/turnos.py:3319-3339`, `app/colaboradores/services/desligamento.py:27-40`.

O selo de lote testa 1, 50 e 500 vínculos pelo carregador de escalas do período e exige zero consultas adicionais iniciadas na tabela de colaboradores. Seu alcance está delimitado a esse carregador. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1548-1570`.

---

## 8. C14, pauta, estados cadastrais e custo

### Idempotência

A C14 reúne as batidas pelo dia atribuído pelo juiz de turno, produzindo uma ocorrência por colaborador-dia. `app/escala/services/previsto_cego.py:153-169`.

A pauta é deduplicada por colaborador, inclusive entre os textos de batida sem vínculo e batida após desligamento. A consulta de existência acontece sob a trava do colaborador. `app/chamados/services/fabrica_da_celula.py:318-356,388-408`.

Uma pauta fechada também cobre fatos cujo dia é igual ou anterior à data local do fechamento. Um fato de dia posterior pode abrir outra pauta. `app/chamados/services/fabrica_da_celula.py:338-356`.

O teste de duas rodadas exige uma C14 por dia, uma pauta por colaborador e ausência de pauta para a saída noturna atribuída ao último dia e para a marca retratada. `app/escala/tests/test_o143_batida_sem_vinculo.py:239-266`.

### Estados cadastrais

| Situação | Resultado conferido |
|---|---|
| Desligado efetivamente, com batida posterior | C14 de dono `CADASTRO`, inclusive se o vínculo ainda cobre o dia. `app/escala/services/previsto_cego.py:139-161` |
| Readmissão | Limpa `data_demissao` e volta a ativo. A próxima varredura usa o recorte ordinário de três competências abertas. `app/colaboradores/services/desligamento.py:315-326`, `app/escala/services/previsto_cego.py:130-148` |
| Aviso projetado | A pessoa permanece no ramo ordinário enquanto a situação cadastral continuar ativa. `app/colaboradores/services/desligamento.py:27-40,73-89` |
| Afastado | A situação cadastral de afastado e a ausência que cobre hoje para cobrança excluem o ramo ordinário. `app/escala/services/previsto_cego.py:135-139` |
| Demissão futura | O ramo pós-demissão exige dia estritamente posterior à data de demissão e situação desligada. `app/ponto/portas/celula.py:140-147` |
| Competência entregue ou trancada | O desligado continua entrando na C14. A lista de competências abertas limita o ramo ordinário. `app/escala/services/previsto_cego.py:130-166` |
| Último turno noturno | A saída atribuída ao dia da demissão fica fora do ramo pós-demissão. `app/escala/tests/test_o143_batida_sem_vinculo.py:290-309` |

Após readmissão, uma C14 já lavrada é reavaliada pelo cadastro corrente e removida se houver vínculo cobrindo o dia. Uma pauta anteriormente encaminhada conserva seu ciclo de vida próprio. `app/escala/services/cadastro_realidade.py:1338-1362`, `app/chamados/services/fabrica_da_celula.py:338-356`.

### FILA 2 — Varredura histórica sem limite fixo

O início de `CargaDaJanela` para desligados é a menor data de demissão mais um dia entre todos os desligados elegíveis da empresa. `app/escala/services/previsto_cego.py:148-149`.

Além disso, a carga histórica do juiz consulta todas as batidas apuráveis dos colaboradores recebidos, com limite superior em `agora`, e carrega células entre as extremidades do histórico encontrado. `app/ponto/turnos.py:3140-3202`.

**Contraexemplo concreto:** um desligado em 2024 ainda cadastrado em empresa ativa. Em dezembro de 2026, cada rodada pode carregar novamente seu histórico de batidas desde a primeira marca registrada, mesmo que sua pauta antiga já esteja encaminhada.

A deduplicação da pauta ocorre depois da carga. Portanto, ela não limita o volume de dados relidos. `app/escala/management/commands/lavrar_previsto_cego.py:49-53,75-85`.

Tempo, memória e quantidade de registros envolvidos em produção estão [nao verificado].

### FILA 3 — Batidas fora do universo de encaminhamento

O gerador seleciona candidatos desligados pela data e pela existência de batida apurável. A C14 começa somente com empresas ativas e colaboradores com `isento_ponto=False`. `app/ponto/portas/celula.py:209-217`, `app/escala/services/previsto_cego.py:172-179`.

**Contraexemplo concreto:** desligado isento com batida própria posterior à demissão, cuja célula foi adiada num ato de template. A próxima geração pode admitir a célula, mas a varredura C14 não inclui o colaborador.

O mesmo recorte exclui colaboradores de empresa inativa. A exclusão ordinária desses grupos possui teste explícito. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-237`.

A existência de outra pauta específica para essas batidas está [nao verificado]. Fica em FILA porque a ampliação do universo herdado da O143 para esses grupos não está demonstrada no aval fornecido.

---

## 13. Relógio civil nas portas

Os seguintes caminhos entregam `hoje` por nome:

| Caminho | Origem do dia |
|---|---|
| Plano de Folgas, individual e lote | `timezone.localdate(agora)`. `app/escala/views_plano_folgas.py:163-175,236-249` |
| Salvar template | `timezone.localdate()`, compartilhado entre passado e futuras. `app/escala/services/cadastro_tipo.py:312-330` |
| Admin de template | `timezone.localdate()`. `app/escala/admin.py:24-28` |
| Salvar calendário | Uma leitura local para os vínculos do calendário. `app/escala/folgas.py:664-666` |
| Troca de município do posto | `timezone.localdate()`. `app/colaboradores/services/estrutura.py:53-63` |
| Executar vínculo | `_hoje = timezone.localdate()`. `app/colaboradores/services/vinculo.py:224,251,279,362,367` |
| Desligamento pela tela | `timezone.localdate()`. `app/colaboradores/views.py:1574-1576` |
| Desligamentos agendados | Uma leitura local antes do lote. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:32-45` |
| Marcar feriado do posto | Dia local do instante capturado pelo comando. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:47,119-124` |
| Sincronização de feriado administrativo | Uma leitura local para o comando. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:42,73` |
| Corrigir vigência | Uma leitura local no comando. `app/escala/management/commands/corrigir_vinculo_vigencia.py:48,107-108` |
| Ajuste e reversão automáticos | Dia local no executor, repassado às portas. `app/escala/services/escala_auto_executor.py:98-108,127-148` |
| Signals de vínculo | Cada signal captura seu próprio `_hoje` local e o repassa ao regenerador e às futuras. `app/escala/signals.py:67-83,119-134` |

### FILA 4 — Ainda existem relógios independentes dentro de atos compostos

`aplicar_folgas_em_lote` recebe ou captura `hoje`, mas o ramo ordinário chama `relavrar_celulas_da_foto`, que lê novamente `timezone.localdate()`. O signal de migração de folgas também chama o lote sem fornecer `hoje`, permitindo uma nova leitura por folga migrada. `app/escala/folgas.py:297,459-476,574,594-606`, `app/escala/signals.py:204`.

**Contraexemplo concreto:** lote iniciado às 23h59 de 20/12, com re-lavra executada às 00h01 de 21/12. A decisão inicial de alcance utiliza o dia 20 e a regeneração pode utilizar o dia 21.

Também permanecem leituras por `datetime.date.today()` no gerador e na rota de aplicação de calendário em lote. O fuso configurado do Django é `America/Sao_Paulo`. `app/ponto/management/commands/gerar_celulas.py:344`, `app/escala/views.py:628`, `app/config/settings/base.py:94-96`.

A divergência efetiva entre o relógio do processo e o relógio civil configurado está [nao verificado]. A comparação exata com a implementação imediatamente anterior à volta 10 também está [nao verificado].

---

## 17. Dia adiado, aviso e geração posterior

### BLOQUEIA 3 — O wizard apresenta motivo falso para o adiamento

O regenerador acrescenta a `barrados` uma mensagem específica quando a entrega não precedeu o dono. `app/ponto/portas/celula.py:170-174,638-642`.

O serviço de template conserva essa mensagem em `tipo._barrados`. O wizard soma a quantidade de dias barrados e afirma que todos pertencem a competência já lavrada. `app/escala/services/cadastro_tipo.py:324-326`, `app/escala/views_wizard.py:119-124`.

**Contraexemplo concreto:** reproduzir o cenário do teste de template com dois colaboradores de empresas diferentes. O segundo, desligado, tem batida em 12/03 e competência aberta. Sua célula fica adiada pela ordem das travas. Quem salvou recebe a mensagem de que o dia pertence a competência lavrada. [nao verificado]

O teste existente confere a mensagem em `tipo._barrados`, antes da transformação realizada pelo wizard. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1324-1359`.

A entrega do aviso verdadeiro exigido pela decisão D5 da volta 13 está incompleta nesse caminho. `app/escala/views_wizard.py:119-124`.

### Censo dos avisos

| Chamador | Destino do aviso |
|---|---|
| Aceite de folga | A mensagem integra `acoes` e retorna em `msg` da validação. `app/ponto/services/declarar_dia.py:195-212`, `app/chamados/services/validacao.py:642-645` |
| Plano individual | Retorna os textos no JSON. `app/escala/views_plano_folgas.py:176` |
| Plano em lote | Retorna os textos no JSON e a tela os apresenta no toast. `app/escala/views_plano_folgas.py:250-254`, `app/templates/escala/plano_folgas.html:261` |
| Executar vínculo | Acrescenta cada texto à mensagem da ação. `app/colaboradores/services/vinculo.py:369-370` |
| Correção retroativa de escala | Imprime cada aviso na saída do comando. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231-239` |
| Aplicação de calendário em lote | Retorna os textos no JSON. A rota possui registro de ausência de uso humano. `app/escala/views.py:651-659`, `app/core/juizes.py:1112` |
| Wizard de template | Apresenta contagem com motivo incorreto. `app/escala/views_wizard.py:119-124` |
| Foto mensal de folgas | Descarta o retorno da re-lavra e devolve a quantidade de datas. `app/escala/folgas.py:233-237` |
| Troca de município | Consome somente a quantidade regenerada, sem fornecer `barrados`. `app/colaboradores/services/vinculo.py:1004-1011` |

A apresentação no navegador dos retornos individual, de aceite e de execução de vínculo está [nao verificado].

### FILA 5 — O cron seguinte pode nunca alcançar o dia adiado

O cron das 05h50 chama `gerar_celulas` cuja janela padrão é a união das competências correntes das empresas ativas. `app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:290-300,337-349`.

O gerador pode criar o dia posteriormente se ele ainda estiver nessa janela, tiver batida própria, continuar admissível e estiver em competência aberta. `app/ponto/portas/celula.py:150-177,1693-1707`.

**Contraexemplo concreto:** todas as empresas ativas com corte 21. Um desligado tem batida própria em 20/02/2026. Em 13/03, um ajuste de template alcança a competência anterior e adia esse dia. A geração padrão cobre 21/02 a 20/03 e não alcança 20/02.

`app/escala/services/cadastro_tipo.py:342-356`, `app/ponto/management/commands/gerar_celulas.py:290-300`, `app/ponto/janelas.py:72-78`.

O comando permite intervalo explícito, que pode alcançar o dia numa execução autorizada posterior. `app/ponto/management/commands/gerar_celulas.py:332-349`.

Para um desligado pertencente ao universo da C14, o fato continua elegível ao encaminhamento ao DP, inclusive em competência antiga ou entregue. A geração da pauta ocorre pelo cron das 08h30. `app/escala/services/previsto_cego.py:148-161`, `app/config/crons.py:554-555`.

A decisão da volta 13 já reconhece o limite da geração posterior. A pendência fica em FILA. A existência de dias efetivamente adiados que permaneceram sem célula em produção está [nao verificado].

---

## Certificação e limites

- O anexo `x_5_volta.txt:1` informa 21.054 testes, zero vermelhos e Ruff zero para o hash solicitado. Reprodução independente [nao verificado]. [nao verificado]
- O anexo `x_4_placar.txt` informa morte de mutantes relacionados aos leitores em lote, adiamento e encaminhamento ao DP. A causa individual de cada vermelho está [nao verificado].
- A cópia disponibilizada não contém metadados Git acessíveis. Correspondência independente do HEAD com o hash informado [nao verificado].
- Quantidades atuais de colaboradores afetados, minutos, rubricas gravadas, pautas e exportações de produção [nao verificado].

**Resultado: três bloqueios e cinco itens de fila**, fundamentados nos caminhos de código acima. Os bloqueios monetários exigem cobertura do fechamento real, especialmente da folga legítima anterior à demissão. `app/ponto/services/fechamento.py:1225-1252`, `app/ponto/services/esmeril_espelho.py:82-91`.

_5718 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
