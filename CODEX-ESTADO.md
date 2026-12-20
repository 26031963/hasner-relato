# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:24** · publicado em **20/12/2026 15:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 15:24 · sessao f6dd77d5069f · - · - · origem=Ronald (tmux)

**Classes confirmadas**

- **Fotografia concorrente do regenerador — bB1.** A dispensa de C permite escrever pela fotografia anterior ao desligamento efetivado. Cura obrigatória na O50, demonstrando preservação integral da célula quando o desligamento acontece depois da leitura preliminar. `app/ponto/portas/celula.py:350-443,500-523`; `app/colaboradores/services/desligamento.py:156-184,230-232`.
- **Inversão de travas — bB2=dB2.** Tanto o calendário contra o cron quanto o template contra a edição humana admitem inversão. A preparação deve compreender o ato exterior inteiro. O precedente x3 referente à O10-D era um defeito na observação da ordem pelo teste. Aqui existe uma inversão executável. `app/escala/views.py:627-655`; `app/colaboradores/services/vinculo.py:490-496`; `app/ponto/management/commands/gerar_celulas.py:350-374`; `app/escala/services/cadastro_tipo.py:324-374`; `app/ponto/services/cadastro_futuro.py:30-40,59-65`.
- **Guarda ordinária da competência exportada — bB3.** Confirma-se a escrita ordinária sem consulta à lavra. O segundo laço protege especificamente os nascimentos pós-demissão. A origem anterior à obra consta do anexo, comparação direta com a main [nao verificado]. A cura geral pertence à fatia da guarda ordinária, relacionada à O10-B-FILA. Registro específico desse gerador [nao verificado]. `app/ponto/portas/celula.py:157-161,1653-1709`; `app/docs/BACKLOG.md:2804`.
- **Geradora apagada com DNA órfão — dB3.** Existe dona exata já cadastrada, SETNULL-ORFA-DNA. O defeito é anterior, mas a preservação O50 impede que a regeneração subsequente restaure a consistência. A proteção imediata da O50 deve recusar a exclusão da geradora do passivo até que a dona implemente sua porta. O contraexemplo de desfazer exige histórico válido, prazo de sete dias, vínculo antigo inativo encerrado na véspera do início do novo, e novo ainda futuro quando o desligamento é efetivado. Essas guardas são compatíveis com o caso. `app/escala/services/escala_auto_executor.py:127-148`; `app/colaboradores/services/vinculo.py:893-903,1081-1093,1190-1204`; `app/ponto/portas/celula.py:428-443`; `app/docs/BACKLOG.md:2867`.

O histórico registrado de SETNULL-ORFA-DNA informa zero geradoras nulas na sonda de 13/11 e uma divergência passada entre geradora e DNA. A ocorrência contemporânea dos quatro defeitos em produção está [nao verificado]. `app/docs/BACKLOG.md:2867`.

Nenhum arquivo alterado.

## 20/12 15:23 · sessao 8095278d9195 · - · - · origem=Ronald (tmux)

### Portas de ponto localizadas por leitura

Abreviações empregadas somente nesta comunicação: C = Colaborador, V = EscalaColaborador, E = Empresa, CD = CelulaDia, FM = FechamentoMensal. C é `FOR NO KEY UPDATE`, `app/chamados/models.py:3304`. E também é `FOR NO KEY UPDATE`, `app/folha/export.py:613-614`. CH/D/P são ChamadoColaborador, DisputaSupervisao e PerguntaDisputa.

| Porta | Ordem real e atomic | Releitura / guarda | Efeitos e origem |
|---|---|---|---|
| `regenerar_celulas_vinculo` | Atomic `ponto/portas/celula.py:267`. Com cobrança, E :278 → C :279 → CD INSERT/UPDATE :327,345,356 → CH pelo marcador :373. Sem cobrança inicial, CD primeiro. | Parcial. Relê as cobranças :280, células :282, usa EC recebido :285,341-342 e guarda exportada prévia :251. | Outbox :382,410-416, julgamento de folgas no atomic :379-381 e rabo do ato :626. Cadastro/cron. |
| `regenerar_celulas_dia` | Delegação da anterior :1297-1300. | Igual. | Comando/pessoa. |
| `editar_dia` | Atomic :726, C :728 → CD SFU :737 → CD INSERT/UPDATE :749-758 → CH :779. | Parcial. V carregado sob C :729 salvo argumento fornecido. Guarda exportada consultada antes de C :709-711. | Trilha :761-772, outbox :780, rabo :784 e :626. Pessoa. |
| `trocar_plantao` | Atomic :862, C por PK :872 → Ausencia/CartaPermuta por PK :874-878 → CD por C/data :886-889 → edições :905-907. | Sim para cartas/donos, conferência :880-899. V via edição; guarda exportada parcial. | Rabo on_commit :930 e :810. Pessoa. |
| `permutar_plantoes` | Atomic :1150, C :1160 → CartaPermuta :1162-1163 → CD :1180 → dois pares :1236-1237. | Sim para C relido :1182, cartas :1162 e barreiras :1224-1232. | Trilha :1244, rabo on_commit :1253 e :810. Pessoa. |
| `reverter_regeneracao_dia` | Atomic :1354, CD UPDATE :1365; eventual FK V. | Parcial. DNA e origem por CAS :1364-1369, guarda da lavra antes da trava :1345. | Outbox :1375, limpa futura :1379, rabo pós-atomic :1393. Pessoa. |
| `gerar_celulas_periodo` | Atomic :1414, CD INSERT :1468/UPDATE :1481, sem C explícita. | Não. Lê universo V e cadastro :1432-1444 e células :1451; depois usa fotografia. | Agenda mensal :1493, serializado no commit :1410-1411. Cron ou serviço. | [nao verificado]
| `gerar_celulas` comando | Atomic abrangente `ponto/management/commands/gerar_celulas.py:345-353`, regen hoje por CID :321-325, depois geração :349. | Parcial, herda as anteriores. | Cron declarado `docs/CRONS.md:44`. MetricaSnapshot `vigia_cadastro_futuro.py:113`. |
| `salvar_e_emitir` | CD UPDATE :1564 no atomic :1563. | Não; guarda de campos apenas. | EventoCelula :1566, mensal on_commit :1578. Chamador. |
| `lavrar_veredito` | CD UPDATE via anterior :1704,1717,1734. | Não por si, decide sobre instância :1666-1706 e preserva humano se já conhecido. | Outbox e trilha. |
| `desfazer_julgamento_da_futura` | Atomic :1790, CD UPDATE :1803. | Não por si, lê carimbo/decisão humana :1784,1791. | Outbox e trilha obrigatória :1803-1811. |
| `carimbar` | CD UPDATE por :1838→1564. | Não por si, compara instância :1826-1834. | Outbox conforme campos. |
| `carimbar_precedencia` | CD UPDATE por :1852→1564. | Não por si, usa ata instância :1846-1850. | Outbox. |
| `carimbar_insumos_em_lote` | CD bulk UPDATE :1873, atomic próprio explícito ausente. | Não, usa itens :1864-1872. | Sem outbox explícito. `backfill_b5_insumos`:81/84. |
| `gravar_furos` | FuroDiario update_or_create :1894 e DELETE :1902-1904, atomic :1892. FK C modelo `escala/models.py:2044`. | Não, usa linhas fornecidas. | Sem outbox explícito. |
| `regenerar_futuras_do_cadastro` | Atomic `ponto/services/cadastro_futuro.py:52`, CD SFU por C/data :31-33 → regen :65-67. | Parcial, relê donos :58-61, usa V recebido. | Rabo da regen. Evento de cadastro. |
| `regenerar_futuras_por_feriado` | Seleção :83-91, chama anterior :94-95. | Não para a geradora pré-selecionada, parcial para donos na delegação. | Recalculo=False. Evento. |
| `julgar_colab` | `reler_lote=True`: E :1064-1076 → C :1096-1100 → CD (UPDATE via carimbar :2235). CH/D/P em diferentes fases :1872,1900,2004,2256-2261. `reler_lote=False`: E tardia :1422,1761; locks conforme ramo. | Parcial, células relidas :1101; vínculos sob trava :1333, mas C recebido não relido e sua empresa/isento usados :1408. | Outbox no salvo da célula, chamadas de emissão/fecho no ato :2132,2241-2247. Cron/pessoa. |
| `julgar_celula` | Delegação `cartorio.py:2505`, E→C quando ordem normal, ou C já tomado com E ausente :2446-2449. | Parcial, adia quando ata especial :2458-2463, e captura exigência E :2529-2532. | `on_commit` para lavra adiada. Pessoa/signal/cron. |
| `processar_cartorio --apply` | Command :69-71 usa `reler_lote=True`. | Parcial. | Cron `docs/CRONS.md:72`. |
| `lavrar_status_competencia --apply` | Command :56-57 usa `completar_status=True`, `cartorio.py:1009`→CD UPDATE. | Não relê sob C. | Não acorda consumidor conforme campos :995-1013. |
| `vigia_de_hora` | Advisory sessão E chave 7180000+empresa `services/vigia_de_hora.py:148`, julgar :183, unlock :189, outbox prazo :123-124. | Parcial, pré-seleção :156-181. | Cron. |
| `veredito_celula` | Atomic `services/veredito_celula.py:365`, C :367, ramos Batida :485/Ausencia :504/CD geração :517, fecho D/CH/P :200 e lavra CD :236. | Parcial, `empresa_relida_na_instancia` :371 confirma, relê empresa/situação (helper `chamados/services/trava_do_colaborador.py:146-151`), marcos :384. | Fio e trilha dentro, batida delegada. Pessoa. |
| `resolver_horario` | Atomic :259, C :260→portas perguntas/justificativas :291-345. | Parcial, mesma guarda :261, consulta tranca e competência :262-267. | Delegadas. Pessoa. |
| `fechar_o_fio_do_dia` | Atomic do chamador, C :193→D/CH/P :200→CD :236/CH :241. | Guarda de fios e universo delegada. | Fecho e trilha no atomic. |
| `veredito_celula_view` | `views.py:3514`, resolver :3551 e veredito :3567-69. | Herda serviço. | Pós-vínculo fora dos atomics individuais :3581. Pessoa. |
| `feriado_vira_trabalho_view` | `views.py:3651`→editar_dia. | Calendário é verificado antes :3642-3649; `so_se_folga=True` revalida folga na porta, guarda exportada anterior à trava. | Pessoa. |
| `declarar_dia` | `services/declarar_dia.py:159-166`, por dia. Folga atomic :188, C :190→FolgaDia `escala/folgas.py:356`, regen :358→:308→E eventual, CD, CH. Falta :215→veredito_celula. | Parcial, V lido antes :181-184. | Mesmo atomic para fio :205-209, rabo delegado. Pessoa. |
| `carta_permuta.registrar` | Atomic :32-38 INSERT CartaPermuta, FK C/contraparte `ponto/models.py:938-939`. | Não há C explícita. | Storage no save, compensação :38-42. Pessoa. |
| `carta_permuta.decidir` | Atomic :46, CartaPermuta SFU :64, UPDATE :72. | Sim status relido, guarda permissão :54. | Trilha atomic. Pessoa. |
| `recalcular_fechamento_mes` | Atomic por C `services/fechamento.py:1104`. Para GUARDA_COMPETENCIA (09/2026 somente :39-54), E :1127→C :1132→FM :1192. Fora da guarda FM :1198,1385,1405. DiaPago :1447,1499; Pauta :1548→Contador. | Parcial, empresa conferida :1133-1135; células, batidas, escalas, feriados/ausência :840-910 e cálculo pré-lock. | Pauta dentro. Pessoa/cron. |
| `recalcular_fechamento_frota` | :569-583 delega, E por PK :791 quando lote e guarda. | Idem. | Chamador. |
| `recalcular_por_evento` | `serializar=True` E→C :2311-2332, lê C de novo e retry, depois mensal; `no_atomic_do_ato=True` :2228 usa atomic do ato. | Sim para dono/insumos quando serializado; parcial nos outros. | on_commit :2282-84 para caso normal. |
| `recalcular_na_revisao` | :2334-2357 sob E→C→Batida do chamador. | Relê C :2350, calcula depois. | Dentro do ato. |
| `lavrar_efeito_mensal_no_ato` | :2290-2307 sob E/C do chamador → FM. | Parcial, verifica competência/entrega/tranca. | Dentro do ato. |
| `aprovar_lote` | FM UPDATE :1630. | Não, seleção externa. | Sem atomic próprio. Pessoa/export. |
| `aprovar` | FM save :1643 ou atomic :1650→CAS :1651. | Parcial, status CAS, export lido antes. | Pessoa. |
| `reabrir_lote`/`reabrir` | FM UPDATE :1666 ou :1674. | Não. | Sem atomic próprio. Pessoa. |
| `restaurar_fechamento` | Atomic :1739, FM SFU of=self :1741→UPDATE :1749→Pauta se exportada :1751→Contador. | Parcial, FM relido, C e empresa sem própria trava. | Pauta no atomic. Pessoa/comando. |
| `trancar_periodo` | PeriodoFechado get_or_create :1766/save :1778→chamados :1786. | Não. | Sem atomic próprio, fila best-effort. |
| `reabrir_periodo` | PeriodoFechado save :1800→chamados :1807→FM UPDATE :1811. | Não. | Sem atomic próprio. |
| `invalidar_previsto` | Atomic :2014→FM UPDATE :2019. | Não, guarda lida antes :2016-18. | Sem outbox. |
| `invalidar_fechamento` | Savepoint :2057, por competência :2060→FM UPDATE :2069. | Parcial, C/empresa relidos mas sem própria trava. | Best effort, sem outbox próprio. |
| `restaurar_previsto_exato` | Atomic `portas/regen_exportada.py:146`, E :148→C :149→FM SFU :152-153. | Sim para identidade/guard/carimbo :150-160. | Snapshot callback e trilha dentro :171-181. |
| `regenerar_em_exportada` | Atomic :271→regen :279→FM :286→DiaPago :296. | Não para plano de EC pré-atomic :249-268; herda delegadas. | Trilha no atomic. |
| `lavrar_dias_pagos` | Command :108 deriva DiaPago, ramo exportada :124 retrata. `services/dia_pago.py:393-395` DELETE/bulk_create, FK C; retrato :618-630 UPDATE/INSERT. | Não, FM lido :545 sem trava própria. | Pessoa/comando. |
| `apurar_furo_da_exportada` | Atomic :759→DiaPago UPDATE :761-763. | Não, NULL lido :740 antes do UPDATE por pk. | Trilha no atomic. |
| `decidir_he` | `portas/he.py:177` atomic, C :167→DecisaoHE SFU :215→save/INSERT :66,84. | Parcial, decisão relida, minutos recebidos. | on_commit mensal sem serializar :251. Pessoa. |
| `recusar_em_lote` | :285 chama anterior por dia. | Igual. | Pessoa. |
| `recusar_ponta_pequena` | Atomic :316, E opcional :161-163→C :167→DecisaoHE :372→LOCK TABLE ExportacaoDominio SHARE :396→write :409. | Parcial, decisão relida, limite/minutos recebidos :359-371. | Cron/evento. |
| `revogar_recusa_do_sistema` | Atomic :460, E opcional→C→DecisaoHE SFU :513-514→save :443→FM `no_atomic_do_ato` :549-550→snapshot HE. | Parcial, decisão relida, minutos/limite fornecidos. | Dentro do atomic. |
| `autorizar_em_lote` | Atomic por dia :622, C :629→DecisaoHE SFU :630-631→decidir_he :642. | Parcial, limite da empresa recebido. | Pessoa. |
| `autorizacao_he_periodo.confirmar` | Atomic :343→decisões :277→Pauta se exportada :299-303→contador. | Parcial, mede antes/no fim :270,281, confere diff :345. | Pauta dentro, mensal on_commit. |
| `autorizacao_he_periodo.previa` | Atomic :321 e rollback :323. | Igual ao confirmar. | Reverte escritas. |
| `lavrar_he_pendente` | Command :38, apurar_lote :186-215, revoga em atos separados, snapshot SFU :275 ou advisory :280, escreve :249/254. | Relê decisões :227,230; empresa/limite anteriormente :193. | Cron `docs/CRONS.md:57`. |
| `relavrar_colaborador` | `services/he_pendente_lavrado.py:286-311`, snapshot SFU/advisory :275-282. | Relê decisões :297, não relê cadastro. | Atomic da relavra. |

### Inversões e guardas

- C→E em declarar folga com cobrança viva (`declarar_dia.py:188-191`, `escala/folgas.py:353-358,308`, `celula.py:278`) e E→C no cartório (`cartorio.py:1093,1100`). Alcançabilidade concorrente estrutural; ocorrência em produção [não verificado].
- V→CD em `sincronizar_foto_futura_do_calendario`, `escala/folgas.py:667-671`; CD→V pela alteração da FK `escala_geradora` em `editar_dia`, `celula.py:737,758`, FK `escala/migrations/0030_celuladia.py:28`. Conflito com V SFU pleno quando check FK é necessário; implantação e timing [não verificado]. C→CD→V neste caso.
- CD→C potencial quando a regeneração começa sem cobrança (`celula.py:267-280`), reescreve CD :356, e o marcador encontra cobrança criada no intervalo :373→`gerar_celulas.py:252-265`→`chamados/services/contexto.py:103-106`; inverso `editar_dia` C→CD :728,737. Também futuro gerado com trava explícita CD (`cadastro_futuro.py:32,52-67`) antes do marcador. Ocorrência [não verificado].
- Pauta cabeça→Contador→Pauta filha no recálculo exportado (`fechamento.py:1548,613-624`, `chamados/services/passivo_validado.py:257-263`, `pautas/services.py:203,211,392`). Pauta existente UPDATE→Contador nos atos `marcar_lida`, `marcar_feita`, `marcar_feita_pelo_sistema`, `cancelar`, `pautas/services.py:238,270,295,317` e respectivos `lavrar`.
- `exigir_colaboradores_travados` cabe onde C já adquirido, como editar_dia, troca/permuta, veredito/resolver horário, HE, recálculo serializado. Não cabe sem alterar fluxo em geração, regeneração sem cobrança, reversão, carimbos independentes, aprovação/invalidação/restauração mensal, retrato e lavras sem C. Não aplicar à batida de chão. A guarda verifica registro, não releitura (`trava_do_colaborador.py:92-112`).

### Chamadores adicionais encontrados pelo `rg`

`views.py:1278,1388,1393,1451,1486,1541,1569` chama recálculo, lote aprovação, tranca, lote reabertura, reabertura individual, aprovação individual, reabertura período. `views.py:538,621,716,762` chama HE dia, recusa lote, prévia, confirmação.

Comandos `aplicar_09_corte_b`:249,296; `aplicar_09_he_intra`:147; `desvio_o68b`:94,197; `diff_reclassificar_partido`:194,285; `aplicar_col900`:188,236; `diff_col900`:72; `plano_b_no_dinheiro`:110; `folga_que_sumiu`:70; `celula_veredito_velho`:172; `rejulgar_ausencia_em_folga`:78; `curar_residuo_bug115`:138,146; `backfill_b5_insumos`:81,84; `apurar_furo_da_exportada`:111,131; `zerar_dados_operacionais`:93→`fechamento.py:2181` (DELETE). Atomics externos, flags e disponibilidade efetiva desses comandos, quando não detalhados acima, [não verificado].

### Arquivos

Varridos por `rg` os fontes de `app/ponto/` excluindo testes/migrações, por classes e métodos de gravação/trava solicitados. Janelas efetivamente lidas em `ponto/portas/{celula,he,carta_permuta,regen_exportada}.py`, `ponto/services/{cartorio,veredito_celula,declarar_dia,fechamento,dia_pago,cadastro_futuro,vigia_cadastro_futuro,vigia_de_hora,he_pendente_lavrado,autorizacao_he_periodo}.py`, `ponto/management/commands/{gerar_celulas,processar_cartorio,lavrar_status_competencia,lavrar_dias_pagos,recalcular_fechamento}.py`, `ponto/{views,signals,models}.py`, `escala/{models,folgas}.py`, `escala/migrations/0030_celuladia.py`, `chamados/models.py`, `chamados/services/{trava_do_colaborador,contexto,passivo_validado}.py`, `pautas/services.py`, `folha/export.py`, `docs/CRONS.md`.

Demais comandos listados acima foram localizados por `rg`, sem leitura integral das rotas. Testes, migrações remanescentes e trechos não atingidos pelas janelas [não verificado]. Ausência, registro_batida e outros serviços de chamados de ponto foram atribuídos a outro explorador. Nenhuma alteração realizada. [nao verificado]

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

_5720 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
