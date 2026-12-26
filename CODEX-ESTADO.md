# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 18:05** · publicado em **26/12/2026 18:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 26/12 17:14 · sessao d7408c419abb · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit f90b9637c3bbdf3718a6046c6146aab42de86f9a | proximo: encerrar a obra pelo teto e devolver os achados ao Ronald, sem LACO | onde: app/chamados/services/resolver_he.py:88

## 1. Releitura dos cinco bloqueios

| Bloqueio | Veredito | Fundamentação |
|---|---|---|
| B1 — Exceção de batida | **Curado** | Oferta e POST consultam o mesmo predicado completo. `app/chamados/services/acoes_chamado.py:27`, `app/chamados/services/resolver_caso.py:247`, `app/chamados/views_resolver.py:267`. |
| B5 — HE | **Curado em parte** | A decisão avulsa protege estado e minutos vistos. O lote continua gravando minutos que podem ser diferentes dos apresentados. `app/chamados/services/resolver_he.py:82`, `:88`, `:126`, `:145`. |
| B9 — Lista e concorrência | **Curado em parte** | A atualização coletiva e a recuperação de resposta perdida ganharam tratamento. Permanecem sequências que misturam a identidade da pessoa ou encerram a navegação prematuramente. `app/templates/chamados/partials/_js_resolver.html:33`, `:117`, `:169`. |
| B10 — Paginação | **Curado em parte** | O marcador agora seleciona exclusivamente pessoas vivas ainda não vistas. A atualização coletiva da página perde parte do histórico de quem já apareceu. `app/chamados/views_resolver.py:156`, `:166`, `app/templates/chamados/partials/_js_resolver.html:50`. |
| B13 — Órfãos | **Curado** | Saíram o campo antigo da ausência, a conferência redundante do período e a transação interna redundante. `app/chamados/services/resolver_caso.py:172`, `app/chamados/services/resolver_he.py:49`, `app/chamados/services/fio.py:1140`. |

Há ainda uma entrega documental determinada pelo aval x_6 que permanece pendente na linha da CENTRAL-DE-ACAO-DEPOIS. `app/docs/BACKLOG.md:3050`.

## 2. Bloqueios e destino pelo PRINCÍPIO 7b

### B5 — A ciência em lote pode registrar uma fotografia que o admin nunca viu

**Classe:** bloqueio por incorreção silenciosa do dado de auditoria produzido pela gaveta. `CLAUDE.md:167`.

Sequência demonstrada pelo caminho produtivo:

1. O administrador abre dois dias de HE, de 122 e 137 minutos.
2. O formulário coletivo transporta as datas e o período. Os minutos dos dois dias ficam de fora. `app/chamados/services/resolver_he.py:87`.
3. O retrato é relavrado e passa a apresentar 133 e 149 minutos. Existe escritor produtivo dessa atualização. `app/ponto/services/he_pendente_lavrado.py:287`.
4. O POST antigo lê o retrato novo. `app/chamados/views_resolver.py:316`.
5. A ciência coletiva confere a decisão vigente e entrega os minutos novos à porta. `app/chamados/services/resolver_he.py:104`, `:122`, `:126`.

A porta grava esses minutos em `minutos_na_decisao`, campo cuja finalidade expressa é registrar a fotografia que o administrador decidiu. `app/ponto/portas/he.py:67`, `:183`.

A ciência continua sem autorizar pagamento. O erro demonstrado é a fotografia histórica da decisão. A Gestão de HE já transporta os minutos da tela em cada item do lote. `app/ponto/views.py:567`.

O teste novo de mudança dos minutos exercita exclusivamente os atos avulsos. `app/chamados/tests/test_resolver_atos.py:485`.

**Destino:** Ronald, pelo teto. A modalidade coletiva precisa preservar a identidade do retrato apresentado.

### B9 — A navegação pode declarar encerrada uma página que acabou de ganhar pessoas

**Classe:** bloqueio de entrega obrigatória do item 9 e de identidade entre contador e universo. `CLAUDE.md:168`, `app/docs/LEIS-UI.md:12`.

Considere 51 pessoas no filtro. O administrador está na última pessoa da primeira página e aceita uma folga que resolve também o chamado de outra pessoa.

- A porta coletiva efetivamente encerra chamados do mesmo template. `app/chamados/services/limbo_folgas.py:90`.
- A releitura calcula a pessoa seguinte pela lista antiga, encontrando nenhuma. `app/templates/chamados/partials/_js_resolver.html:229`.
- A busca coletiva recompõe a página e traz para ela a pessoa que anteriormente estava na segunda página. `app/templates/chamados/partials/_js_resolver.html:40`, `app/chamados/views_resolver.py:158`.
- Como agora todas as pessoas cabem numa página, desaparece o marcador Próxima. A gaveta apresenta **“Não há mais ninguém neste filtro”**, embora exista uma pessoa ainda por atender. O aviso de desatualização também é apagado. `app/templates/chamados/partials/_js_resolver.html:52`, `:169`.

Há outras duas sequências descobertas dentro de B9.

**Identidade da gaveta.** Abrir A, fechar enquanto o GET está pendente e abrir B permite que a resposta atrasada de A substitua o conteúdo de B. O componente genérico muda o título antes do GET e escreve a resposta no corpo compartilhado quando ela chega. O formulário recebido conserva a identidade de A. `app/templates/core/_drawer_generico.html:15`, `:27`, `:75`, `app/templates/chamados/partials/_resolver_pessoa.html:4`.

**Resposta perdida antes do commit.** O POST tem prazo de 60 segundos no navegador. Ao expirar, a releitura pode encontrar o estado anterior enquanto o escritor ainda espera a trava. A gaveta é então substituída por um formulário novamente utilizável. O ato Só responder admite outra nota quando reenviado, pois sua escrita é cumulativa. `app/templates/chamados/partials/_js_resolver.html:289`, `:334`, `:259`, `app/chamados/services/acoes_chamado.py:47`, `app/chamados/services/fio.py:1116`, `app/chamados/services/nota.py:99`.

Os testes de resposta perdida fornecidos fazem a porta gravar **antes** de perder a resposta. A sequência com gravação ainda em curso não foi executada nesta leitura. `app/core/tests/test_smoke_resolver_portas.py:510`.

**Destino:** Ronald, junto ao B10. As sequências estão demonstradas pela composição das portas e do controlador da gaveta. Sua reprodução executada é [nao verificado].

### B10 — A atualização coletiva pode repetir pessoa que já foi mostrada

**Classe:** bloqueio da navegação obrigatória. `CLAUDE.md:168`.

O algoritmo novo resolveu o defeito original quando se segue o marcador recebido. Entretanto, a busca coletiva refaz a página inteira e substitui também o marcador.

Exemplo com 52 pessoas:

1. A primeira página mostra as pessoas 1 a 50.
2. A pessoa 1 tem uma folga de cadastro antiga e outro caso mais recente. A aceitação resolve também o último caso da pessoa 2.
3. A pessoa 1 permanece viva, mas passa ao final da ordenação.
4. A busca coletiva mostra as pessoas 3 a 52 na primeira página.
5. O marcador novo contém somente essas 50 pessoas. A pessoa 1 volta a aparecer ao clicar Próxima.

A ordenação depende do caso mais antigo vigente. O marcador é reconstruído exclusivamente com as linhas da nova página, descartando as substituídas. `app/chamados/services/resolver.py:128`, `app/chamados/views_resolver.py:148`, `:166`, `app/templates/chamados/partials/_js_resolver.html:50`.

O teste da pessoa que mudou de posição conserva o marcador original. Ele prova a cura do defeito anterior, deixando descoberta sua interação com a atualização coletiva. `app/chamados/tests/test_resolver_gaveta.py:211`.

**Destino:** Ronald. Preservar o histórico de pessoas exibidas também durante a atualização da página.

### B14 — Registro determinado pelo aval x_6

**Classe:** bloqueio de entrega obrigatória. `CLAUDE.md:168`.

A decisão funcional do GPS ausente está respeitada. A linha da CENTRAL-DE-ACAO-DEPOIS registra a fatia futura, mas omite o compromisso específico de dar destino à decisão da batida sem localização antes de retirar as ações da Central. `app/docs/BACKLOG.md:3050`.

**Destino:** Ronald, conforme o item 1 do aval x_6. A existência desse registro fora da cópia é [nao verificado].

## 3. B1 — A exceção de batida

A cura ocorreu na origem do predicado:

- Módulo `batida_fora_horario`.
- Ausência de ticket GLPI.
- Tipo e hora da tentativa preenchidos.

Oferta e POST consultam `eh_pedido_de_excecao`. `app/chamados/services/acoes_chamado.py:27`, `app/chamados/services/resolver_caso.py:247`, `app/chamados/views_resolver.py:267`.

| Origem do chamado | Resultado na gaveta |
|---|---|
| Abertura manual com ticket | Sem Aprovar e sem resposta livre local. `app/chamados/services/fio.py:498`, `app/chamados/services/resolver_caso.py:271`. |
| Abertura manual sem ticket | Responder e Responder e encerrar. `app/chamados/services/abertura.py:47`, `app/chamados/services/resolver_caso.py:124`, `:271`. |
| Chamado criado pela tentativa de batida | Aprovar continua disponível para o papel autorizado. Os dois emissores gravam os campos exigidos. `app/ponto/services/triagem_batida.py:353`, `:468`. |

Os testes passam pela abertura real com GLPI simulado disponível ou indisponível, pela leitura da gaveta e pelo POST recusado. `app/chamados/tests/test_resolver_atos.py:51`, `:69`.

A aprovação bem-sucedida, com gravação da batida e aviso após commit, está coberta em `app/chamados/tests/test_resolver_decide.py:366` e `app/chamados/tests/test_resolver_atos.py:132`.

Um único teste integrando a tentativa original até a aprovação pela Resolver é [nao verificado]. [nao verificado]

## 4. B5 — Estado, minutos e correção legítima

| Ato | Comportamento |
|---|---|
| Autorizar dia pendente | Estado vivo diferente do apresentado causa recusa. Minutos diferentes também. `app/chamados/services/resolver_he.py:145`. |
| Ciência avulsa | Preserva autorização concorrente e recusa fotografia diferente. `app/chamados/services/resolver_he.py:140`, `:151`. |
| Repetir decisão idêntica | Retorna informação, sem nova escrita ou trilha. `app/chamados/services/resolver_he.py:149`. |
| Ciência coletiva | Preserva decisões concorrentes, nomeia dias inválidos e fora do período. Permanece o B5 quanto à fotografia dos minutos. `app/chamados/services/resolver_he.py:107`. |
| Transformar ciência em autorização pela gaveta | Continua possível quando o dia com ciência é aberto pelo calendário. `app/chamados/services/resolver_he.py:81`, `:141`. |
| Alterar decisão pela Gestão de HE | A porta antiga continua aceitando os dois estados e registrando a troca. `app/ponto/views.py:539`, `app/ponto/portas/he.py:218`. |

A leitura de minutos antes da trava, no ato avulso, pode deixar o retrato envelhecer durante a espera. O valor efetivamente gravado ainda precisa coincidir com o que veio da tela. A janela para gravar um número diferente do apresentado está no lote. `app/chamados/services/resolver_he.py:104`, `:126`, `:156`.

A porta de HE continua deliberadamente sem recalcular os minutos. `app/ponto/portas/he.py:183`.

Os testes comprovam a proteção contra decisões concorrentes, alteração de minutos, segundo clique e correção legítima de ciência. `app/chamados/tests/test_resolver_atos.py:436`, `:463`, `:476`, `:485`, `:510`, `:529`.

## 5. Fotografia dos demais atos

| Ato | Conferência efetuada |
|---|---|
| Pergunta | Identidade da pergunta, pertencimento ao chamado, resposta vigente, horário da resposta e validade. A leitura ocorre sob a trava do colaborador. `app/chamados/services/acoes_chamado.py:40`, `app/chamados/services/fio.py:945`, `:1009`, `:1039`. |
| GPS | Módulo admitido, chamado vivo, área e hash do contexto, incluindo ocorrências agregadas. `app/chamados/services/fio.py:912`, `:919`. |
| Pedido de batida | Chamado da pessoa, papel, área, vigência, predicado da exceção e contexto apresentado. `app/chamados/views_resolver.py:256`. |
| Proposta de escala | Assinatura do conteúdo, vínculo apresentado, permissão e proposta ainda disponível. A guarda é a existente no fio. `app/chamados/services/proposta_no_fio.py:96`, `:124`, `:158`. |
| Responder e encerrar | Vigência e área sob trava, transição admitida, nota e aviso após commit. A conversa apresentada não possui assinatura própria. `app/chamados/services/fio.py:1141`. |
| Ausência | Documento, pessoa, raiz, situação do registro e exigências da porta de aprovação. `app/chamados/services/resolver_caso.py:129`, `:175`. |
| Troca | Utiliza o formulário e a porta do calendário existente. `app/templates/ponto/partials/_troca_de_plantao.html:24`. |

As novas recusas de fotografia vencida são testadas pelos POSTs da Resolver em `app/chamados/tests/test_resolver_atos.py:195`, `:208`, `:224`, `:241`, `:265`.

As guardas herdadas do fio e das portas antigas que ainda deixam dados da apresentação sem conferência ficam em F5. A concorrência no transporte da resposta da nova gaveta integra B9.

## 6. B9 e B10 — O que os testes agora comprovam [nao verificado]

| Cenário | Resultado da releitura |
|---|---|
| Folga coletiva | Atualiza automaticamente as duas pessoas, os números e as linhas. `app/core/tests/test_smoke_resolver_portas.py:381`. |
| Troca de plantão | Atualiza a lista após a escrita efetiva da troca. `app/core/tests/test_smoke_resolver_portas.py:576`. |
| Resposta perdida após gravar | Relê o mesmo caso e impede repetição do GPS já encerrado. `app/core/tests/test_smoke_resolver_portas.py:559`. |
| Releitura indisponível | Mantém os botões travados e oferece nova leitura. `app/core/tests/test_smoke_resolver_portas.py:562`. |
| 5xx ou conteúdo ilegível | Tratamento de resultado incerto. `app/core/tests/test_smoke_resolver_portas.py:565`, `:568`. |
| Fechar durante POST | Preserva a outra gaveta e atualiza a pessoa original. `app/core/tests/test_smoke_resolver_portas.py:333`. |
| Troca com conexão interrompida | Libera a pessoa pelo `loadend` do próprio XHR. `app/templates/chamados/partials/_js_resolver.html:514`, `app/core/tests/test_smoke_resolver_portas.py:658`. |
| Segunda decisão durante a busca | Aguarda o POST concorrente, descarta a fotografia antiga e faz outra busca. `app/templates/chamados/partials/_js_resolver.html:48`, `app/core/tests/test_smoke_resolver_portas.py:432`. |
| Falha da busca completa | Conserva aviso e link de atualização. `app/core/tests/test_smoke_resolver_portas.py:481`. |

O laço de atualização faz outra consulta somente quando a revisão muda durante a busca. Com quantidade finita de decisões, ele termina. A substituição do HTML atinge a lista, enquanto a gaveta continua em outro elemento. `app/templates/chamados/partials/_js_resolver.html:38`, `:49`, `:50`, `app/templates/core/_drawer_generico.html:4`.

O item 9 é respeitado quanto à frequência das buscas. Atos ordinários fazem releitura individual. Aceitar folga do cadastro e trocar plantão acionam a busca completa. `app/templates/chamados/partials/_js_resolver.html:347`, `:361`, `:523`.

### Paginação isolada

- **Próxima:** elimina apenas os IDs visitados. A pessoa nunca vista que ganha um caso mais antigo entra na página seguinte. `app/chamados/views_resolver.py:158`, `app/chamados/tests/test_resolver_gaveta.py:171`.
- **Anterior:** usa o marcador com o último grupo de 50 pessoas retirado. Reconstitui a página correspondente ao universo vigente. `app/chamados/views_resolver.py:168`, `app/chamados/tests/test_resolver_gaveta.py:190`.
- **Número:** representa as páginas historicamente percorridas mais as ainda necessárias, conforme a própria descrição do componente. `app/chamados/views_resolver.py:160`, `:185`, `app/templates/chamados/resolver.html:68`.
- **Marcador adulterado ou inválido:** recomeça da primeira página. O marcador de outro filtro também é descartado. `app/chamados/views_resolver.py:150`, `app/chamados/tests/test_resolver_gaveta.py:162`.

A composição com a atualização coletiva permanece bloqueada por B10.

## 7. Regressão da volta e outros consumidores

### Responder e atomicidade

O único chamador produtivo encontrado que passa `estado_primeiro=True` continua envolvendo todo o despacho em `transaction.atomic()` e determina rollback para o resultado de erro. `app/chamados/views_resolver.py:288`.

Os chamadores anteriores do fio e modal conservam os argumentos padrão. `app/chamados/views.py:777`, `:1068`.

A retirada do atomic interno elimina redundância sem deixar descoberta a transação desse chamador. `app/chamados/services/fio.py:1140`. Os testes distinguem a falha de nota no fio da falha na gaveta. `app/chamados/tests/test_resolver_decide.py:173`, `:183`.

### Fotografia da batida

A limpeza agora recebe um callback de commit registrado antes dos demais callbacks. Em rollback, os arquivos novos são removidos. Confirmado o banco, a limpeza é desarmada. `app/chamados/views_resolver.py:287`, `:290`, `:303`.

Os testes cobrem foto anterior preservada, `SystemExit` durante a escrita e exceção posterior ao commit. `app/chamados/tests/test_resolver_atos.py:94`, `:115`, `:161`.

A garantia diante de encerramento abrupto do processo sem execução de código de limpeza, por exemplo SIGKILL, é [nao verificado].

### Demais consumidores

| Consumidor | Resultado |
|---|---|
| Fio | Mantém o comportamento anterior pelo argumento padrão. `app/chamados/services/fio.py:1138`, `:1163`. |
| Detalhe | Continua despachando pelos serviços anteriores. `app/chamados/views.py:470`, `:488`. |
| Gestão de HE | Conserva a porta, a fotografia e a possibilidade de trocar decisões. `app/ponto/views.py:508`. |
| Lista de ausências | A gaveta chama as portas existentes. `app/chamados/services/resolver_caso.py:184`, `:190`. |
| Ficha | As mudanças de comportamento ficam condicionadas a `na_gaveta`. `app/colaboradores/views.py:2240`. |
| Central | A Resolver continua consumindo a partição e a pendência de HE existentes. `app/chamados/services/resolver.py:37`, `app/chamados/views.py:858`. |
| Troca fora da gaveta | Conserva o alvo legado do calendário. `app/templates/ponto/partials/_troca_de_plantao.html:46`. |

### Permissão e saúde

A trava geral conserva gestor e `ver_saude_sistema`. `app/chamados/views_resolver.py:38`.

O documento médico permanece condicionado a `ver_ausencias`. A retirada da coleção antiga de ausências reduz o contexto entregue e o teste ainda confere a ausência do texto de CID. `app/chamados/services/resolver_caso.py:157`, `:172`, `app/chamados/tests/test_resolver_decide.py:751`.

Não identifiquei ampliação comprovada de permissão ou exposição médica causada pela volta 2 nesses caminhos.

## 8. Aval, item por item

| Item | Veredito |
|---|---|
| 1 — Filtro e conteúdo | **Cumprido**. `app/chamados/views_resolver.py:52`, `:200`. |
| 2 — Porta e permissão | **Cumprido nos percursos examinados**. `app/chamados/views_resolver.py:256`, `:294`. |
| 3 — HE | **Parcial**, B5. `app/chamados/services/resolver_he.py:68`, `:126`. |
| 4 — GPS | **Cumprido**, conforme o recorte de x_6. `app/chamados/services/resolver_caso.py:104`, `app/chamados/catalogo/natureza.py:21`. |
| 5 — Batida | **Cumprido**, inclusive a cura de B1. `app/chamados/services/resolver_caso.py:70`, `:261`. |
| 6 — Ausência e escala | **Cumprido nas portas**, com saldo de navegação coletiva em B9. `app/chamados/services/resolver_caso.py:129`, `:193`. |
| 7 — Pedido | **Cumprido na ordem da gravação**, com saldo de transporte em B9. `app/chamados/services/fio.py:1141`. |
| 8 — Espelho | **Cumprido nos percursos verificados**. `app/chamados/views_resolver.py:226`, `app/core/tests/test_smoke_resolver_portas.py:252`. |
| 9 — Depois de decidir | **Parcial**, B9 e B10. A frequência das buscas atende ao texto. `app/templates/chamados/partials/_js_resolver.html:334`. |
| 10a — Entregues | **Cumprido**. `app/chamados/services/resolver.py:116`. |
| 10b — Acesso | **Cumprido**. `app/chamados/views_resolver.py:38`. |
| 10c, d, g | Correspondem aos itens 4, 5 e 7 acima. |
| 10e, f — Fatia posterior | **Registrado**. `app/docs/BACKLOG.md:3050`. |
| 10h — Espera e velocidade | **Cumprido no recorte aprovado**. `app/templates/chamados/resolver.html:13`, `app/docs/BACKLOG.md:3051`. |
| 11 — Rito | Reexecução dos portões finais pendente, conforme o pedido. [nao verificado]. |
| Complemento x_6 | **Parcial**, B14. `app/docs/BACKLOG.md:3050`. |

### Proibido

As alterações de produção de x_3 reutilizam os escritores existentes de HE, chamado, escala e batida. `app/chamados/views_resolver.py:294`, `app/chamados/services/resolver_he.py:126`, `app/chamados/services/resolver_he.py:158`.

O espelho reaproveita o calendário da ficha e leva o parâmetro da gaveta. `app/chamados/views_resolver.py:232`, `app/colaboradores/views.py:224

[truncado em 20000 de 25845 caracteres]

## 26/12 17:13 · sessao 37b7ec12a81f · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite inteira; verificador e opus final | onde: app/chamados/views.py:301

- GET redireciona imediatamente ao detalhe. A guarda do POST permanece intacta. `app/chamados/views.py:302-313`
- Internos com ticket, sem ticket e número inexistente têm o mesmo percurso 302 → 404, com POST 404 e sem chamada ao GLPI. `app/chamados/tests/test_chamado_interno_colab.py:229-243`
- Controles positivos existentes preservados. `app/chamados/tests/test_chamado_interno_colab.py:244-252`
- Novo RED cobre os chamados comuns antigo e arquivado sem ticket, seguindo até o detalhe local e conferindo o título. `app/chamados/tests/test_chamado_interno_colab.py:255-265`
- **Mutante:** recolocar o redirecionamento depois da guarda do POST. O novo teste deve falhar na asserção de conteúdo, recebendo 404 em vez de 200. Execução [nao verificado]. [nao verificado]
- Sintaxe dos dois arquivos conferida por AST. RED, mutantes e suite pendentes de certificação [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/views.py:301, testemunha=app/chamados/services/janela_colab.py:49, RED=app/chamados/tests/test_chamado_interno_colab.py:255, quem-mais-le=detalhe app/chamados/views.py:248, juizes novos=0, padrao=juiz unico.

## 26/12 17:13 · sessao 0812b5d19b7e · EC141-JORNADA-42H-1012-1110 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 16 | proximo: corrigir o criterio do item 5(a); demais itens seguem | onde: app/docs/CORTES.md:1032
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 vermelho | 6 verde | 7 verde | ORDEM verde [nao verificado]

**DIVERGENCIA**

- **D1 — Item (5a).** O aval manda "repetir a sonda lista_dp" para determinar minutos a pagar. Essa sonda usou 42 h (`app/docs/RELATO.md:3814`). O EC141-SOLTA-E-MEDE determina expressamente o teto de **42h34 na semana mista de 14 a 20/12** (`app/docs/CORTES.md:1032`). A regra anterior permanece vigente. Repetir pelo teto de 2554 minutos. O item (5b) pode seguir.

**OBSERVACAO**

1. **Item (1).** O cadastro de 17/12 cabe na estrutura atual. A última migration de core continua sendo `app/core/migrations/0017_aplicacaoconvencao.py:10`; a 0018 está disponível. Colaboradores avançou até 0059 (`app/colaboradores/migrations/0059_ligacao_conta.py:8`). A dependência 0057 continua existente.

2. O campo `repousos_semana` já existe no patch, mas ainda precisa entrar na main. As três vigências e seus valores estão corretos. A migration nova semeia dados, conforme a exigência de vigência do `app/docs/BACKLOG.md:2044`. Fonte: x_5, migration proposta `0018_carga_semanal.py:14`.

3. Uma adaptação necessária no patch é impedir que a exceção de carga por posto reduza os repousos gerais. O formulário antigo permite informar ambos livremente, enquanto o novo aval determina os repousos para todos os postos (`x_1_aval.txt:5`; x_5, `app/core/views_config.py:438`).

4. Reancorar as URLs e telas sobre as configurações atuais, que ganharam supervisão de campo. Regenerar o MAPA, cujo censo passou de 199/174 para 206/181 portas/trilhas. `app/core/urls.py:48`, `app/templates/core/config/hub.html:45`, `app/docs/MAPA.md:240`.

5. **Item (2).** Criação e edição pelo wizard convergem em `salvar_tipo`. A origem pode ser passada explicitamente em `wizard_salvar`, preservando os demais chamadores. `app/escala/urls.py:26`, `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:143`.

6. O ciclo atualmente é imutável na edição. A tela declara isso e o payload só recebe ciclo na criação. Considerar a mudança de ciclo na trava sem abrir uma capacidade nova de edição. `app/templates/escala/wizard_tipo_escala.html:62`, `app/escala/views_wizard.py:49`.

7. A soma nominal do cadastro pode morar em TipoEscala, reutilizando `eh_dia_trabalho`, `marcos_do_dia`, `pausas_do_dia`, a geometria da jornada e `intervalo_cadastrado`. Evitar duplicação da autoridade do previsto efetivo por pessoa e dia. `app/escala/models.py:290,335,713,952`, `app/ponto/juiz_batida.py:136`, `app/core/juizes.py:194`, `CLAUDE.md:14`.

8. `evento(estrito=True)` comporta ator, tipo, identificador, motivo, números e instante. Gravar também antes/depois, exigidos pela LEI-AKITA 7, e incluir a gravação do tipo e da trilha na mesma transação. `app/core/observ.py:94-153`, `app/core/models.py:285-305`, `CLAUDE.md:24`.

9. **Item (3).** Aceitar folga pelo chamado utiliza o próprio `salvar_tipo`, portanto seria atingido por uma trava indiscriminada. Copiar, admin e derivar possuem portas distintas. `app/chamados/services/limbo_folgas.py:84`, `app/escala/services/cadastro_tipo.py:376,391,425`.

10. O 6x1 sem dia marcado exige atualmente calendário na criação. Contar uma folga nominal para a validação não deve alterar o julgamento efetivo, que mantém o dia ligado quando falta cadastro. `app/escala/services/cadastro_tipo.py:154`, `app/escala/models.py:971-987`.

11. A conta mensal do 12x36 confere pela proporcionalidade dias × teto semanal ÷ 7. Em 31 dias, 16 × 11h = 176h, abaixo de 186h (42h) e 177h08min34s (40h). Com 12h, são 192h, excedendo **6h** na fase de 42h e **14h51min26s** na de 40h. A fase de 11h cabe também nos meses de 28, 29 e 30 dias. `x_1_aval.txt:7`.

12. **Item (4).** Reutilizar o catálogo e a resolução dos vínculos do dia, explicitando o universo de pessoas ativas, o posto da eventual exceção e os tipos indeterminados. O vínculo já tem porta própria onde cabe o aviso. `app/escala/views.py:126,166,269`, `app/colaboradores/views.py:485`.

13. **Item (5a).** Funções reais: `autoridade_do_periodo` (`app/ponto/services/espelho.py:1031`), `apurar_por_fatia` (`app/ponto/services/fechamento.py:167`) e, para os valores lavrados, `linhas_do_periodo`, `folga_paga_do_dia` e `rubricas_do_dia` (`app/ponto/services/dia_pago.py:917,951,994`). Evitar descontar duas vezes HE de feriado ou subconjuntos noturnos.

14. **Item (5b).** A afirmação confere no ramo citado: MotorComercial desconta do limite somente a pausa com marcos, embora retire a pausa batida do trabalhado. O turno partido noturno herda a apuração diária que consulta `_jornada_do_dia`; o juiz do previsto ignora `intervalo_duracao_min`. A fábrica decide pela geometria. `app/ponto/motor_calculo_v2.py:3674-3678,3817-3856,3551,4009,4112`, `app/escala/utils.py:2427`.

15. A sonda (b) deve partir de `autoridade_do_periodo`, ler os períodos e `dia_da_jornada` reais, a marca `intra_descontada` e a duração por `intervalo_cadastrado`. A cura anterior fornece o predicado de elegibilidade da pausa batida, restrito à pontualidade. `app/ponto/services/espelho.py:1031`, `app/ponto/motor_calculo_v2.py:1155-1204,3743`, `app/ponto/juiz_batida.py:136`, `app/docs/CORTES.md:1072-1077`.

16. **Item (7).** O portão de zero mudança é coerente com o patch. `get_motor_cct` injeta parâmetros convencionais específicos; os três campos novos não entram nessa injeção. O banco de horas permanece com 2640 minutos. As datas são consultadas no início da fatia, sem necessidade de mudar essa fronteira nesta obra. `app/core/regua_cct.py:458-490`, `app/ponto/motor_calculo_v2.py:3631,3895`, `app/ponto/services/fechamento.py:977-1007`.

**DEMAIS CONFERENCIAS**

- Item (6) preserva a medida de 05/01 e o retorno dos resíduos ao Ronald. `app/docs/CORTES.md:1034`.
- ORDEM: compatível com a precedência expressa, a preservação do voo e o estacionamento só da obra bloqueada. `app/docs/CORTES.md:2167,2192`, `CLAUDE.md:191-202`.
- Proibido e Pronto: compatíveis com MENOS-E-MAIS, zonas invioláveis e escopo literal. Continuam exigidos dossiê atualizado, volta intermediária, censo de leitores/escritores e recibo APROVA-DIFF. `CLAUDE.md:124-136,150-183`, `.claude/skills/fila-e-dossie/SKILL.md:32`, `.claude/skills/codex-e-agentes/SKILL.md:27`.
- IMPACTO: 14 completos/3434 min e 15 parciais/1193 min conferem. Também conferem 186 ativos/111 tipos semanais, 346 ativos de outros ciclos e 91 acima da referência. `x_6_numeros_das_sondas.txt:1,8,9`.
- CASO-DE-ORIGEM: 6 × 440 = 2640 min; 5 × 504 = 2520 min; 5 × 528 = 2640 min. Corretos para jornadas líquidas, com os demais requisitos válidos. `x_1_aval.txt:4`, `app/escala/models.py:356`.

**NAO VERIFICADO**

- DOSSIE_v2/v3 integrais, PA2 literal, existência atual do commit e migrations efetivamente aplicadas em produção. A cópia é um arquivo de leitura sem histórico Git. [nao verificado] [nao verificado]
- O número de 102 sem medida consta no registro `app/docs/RELATO.md:3814`, mas o contador correspondente ficou truncado em x_6. Confirmação na fonte [nao verificado].
- A alegação de que a maior parte do excedente nasce da escala irregular exige cruzamento por pessoa, semana e causa. Os agregados fornecidos não demonstram essa proporção. [nao verificado]
- Posição atual da CHAMADO-INTERNO-NA-GAVETA-DO-COLAB na fila, minutos perdidos por HE no item (5b) e DIFF zero nas comps 12 e 01. [nao verificado]

## 26/12 17:10 · sessao d3b1e8f89988 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/chamados/tests/test_chamado_interno_fatia2.py:122

**Fatia 2, passo 1 construído** na cópia da base `ba7660249f984636b0d3ab027fe473203022d156`.

### Decisões

- Resposta pela tela e pelo app exige acesso ao chamado pelo universo do titular. `app/chamados/views.py:1151`, `app/api/views.py:981`.
- Leitura unitária, lote misto e GET do app respeitam esse universo. `app/chamados/views.py:1238,1255`, `app/api/views.py:1032`.
- A conta única alimenta `chamados_nao_lidos` e `chamados_badge`, preservando a precedência de Responder DP. `app/chamados/services/pergunta_no_app.py:146-156`.
- A seleção dos cartões corrigíveis consulta a autoridade existente. `app/chamados/models.py:2728`.
- A mensagem do DP grava e ambos os canais de aviso consultam a visibilidade do chamado. `app/chamados/services/acoes_chamado.py:351-369`.
- `_badge_colab` preservado. Seus únicos consumidores em templates estão na navbar de staff e no painel protegido de gestão. `app/core/context_processors.py:185`, `app/templates/base.html:126,173`, `app/templates/chamados/painel_gestao.html:207`, `app/chamados/views.py:814`.
- Avisos, cobrança e gestor titular têm controles de preservação nos testes novos. `app/chamados/tests/test_chamado_interno_fatia2.py:197,287`.
- Passo 2 permanece pendente, em `app/chamados/services/fio.py:1129`.

### RED e mutantes propostos

Todos os testes usam os módulos de `MODULOS_INTERNOS` e controles comuns antigo e arquivado. `app/chamados/tests/test_chamado_interno_fatia2.py:38-44`.

| Mutante a plantar | Teste que deve acusar o RED | [nao verificado]
|---|---|
| Restaurar busca crua na resposta web | `test_chamado_interno_fatia2.py:122` — aceita interno |
| Restaurar busca crua no POST do app | `test_chamado_interno_fatia2.py:126` — aceita interno |
| Restaurar busca crua no lido unitário | `test_chamado_interno_fatia2.py:149` — carimba interno |
| Restaurar filtro de titularidade no lote | `test_chamado_interno_fatia2.py:157` — `n` inclui internos |
| Restaurar carimbo global no GET | `test_chamado_interno_fatia2.py:169` — carimba interno |
| Restaurar queryset cru no contador | `test_chamado_interno_fatia2.py:197` — conta e bolinha indevidas |
| Restaurar seleção crua dos cartões | `test_chamado_interno_fatia2.py:250` — permite correção interna |
| Retirar a guarda de visibilidade no push do detalhe | `test_chamado_interno_fatia2.py:287` — envia Web Push ou FCM interno | [nao verificado]

**Conferência estática:** `git diff --check` e análise sintática dos seis arquivos concluídos. RED, mutantes, suíte e produção [nao verificado], conforme atribuição ao Code. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=chamados_do_colab, RED=app/chamados/tests/test_chamado_interno_fatia2.py:122, quem-mais-le=app/api/views_core.py:309 e app/colaboradores/views.py:1170, juizes novos=0, padrao=juiz unico.

## 26/12 17:10 · sessao 455acf77f87c · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit a9925a53a2f607c82091c1cb1d001f64232d9e7d | proximo: volta 1, corrigir GET da mensagem por ticket e certificar a inteira | onde: app/chamados/views.py:308

## Bloqueio

**1. A porta de mensagem fechou demais para chamados comuns sem ticket.**

- Antes, `GET /chamados/<pk>/followup/` redirecionava ao detalhe por ticket, que redirecionava ao detalhe local e abria o chamado comum do titular. (`x_4_diff.patch` fornecido, `app/chamados/views.py:252`)
- Agora, a guarda exige `ticket_id_glpi=<pk>` antes de permitir o redirecionamento. Um chamado comum sem ticket recebe 404. (`app/chamados/views.py:308-313`)
- O controle positivo dessa porta usa exclusivamente chamados com ticket. Os comuns sem ticket são abertos pela outra porta, deixando essa regressão escapar. (`app/chamados/tests/test_chamado_interno_colab.py:229-245`)

## Conferência das sete perguntas

**1. Caso 4389.** A exclusão precede a contagem e o limite de 50. O detalhe local usa a mesma consulta para interno e inexistente. O endereço por ticket recusa ambos antes de chamar o GLPI. (`app/chamados/views_arquivar.py:208-218`, `app/chamados/views.py:251-262,389-391`)

A sombra fornecida registra ausência na gaveta e 404 nos dois endereços, com zero colaboradores alcançando internos. Comparação integral dos cabeçalhos, corpo e tempos [nao verificado].

**2. Portas de leitura.**

| Porta | Resultado |
|---|---|
| Gaveta | Filtrada antes do total. `app/chamados/views_arquivar.py:208-218` |
| Detalhe local GET e POST | Guarda antes das mensagens e ações. `app/chamados/views.py:389-395` |
| Detalhe por ticket | Guarda antes do redirecionamento e do GLPI, inclusive na recuperação local. `app/chamados/views.py:251-285` |
| Mensagem por ticket | Internos recusados. Regressão descrita no bloqueio. `app/chamados/views.py:308-313` |
| Lista parcial | Consulta ao GLPI limitada aos tickets permitidos. `app/chamados/views.py:344-357` |
| Anexo | 403 antes da leitura do PDF. `app/relatorios/views.py:1093-1102` |

O acesso direto ao arquivo também está protegido para o colaborador comum. (`app/core/media_protegida.py:33-42`)

Outra porta de tela que exponha a conversa interna ao titular comum [nao verificado].

**3. Gestores.** Detalhe e mensagem preservam `is_staff` ou os grupos `dp_rh`, `gestor` e `admin_ti`. O anexo preserva `ver_relatorios` e o acesso do titular gestor. A gaveta pessoal exclui internos de todos. (`app/chamados/views.py:31-45,251,305-310,389-391`, `app/relatorios/views.py:21-24,1093-1102`, `app/chamados/views_arquivar.py:207-218`)

**4. Preservação.** A lista de trabalho conserva janela, silêncio, critérios de exceção e ordenação. Avisos mantém sua consulta independente e o teste responde à pergunta vinculada a cada interno. O fio administrativo conserva seu universo. (`app/chamados/services/janela_colab.py:73-134`, `app/chamados/views.py:624-658`, `app/chamados/tests/test_chamado_interno_colab.py:335-357`, `app/chamados/services/fio.py:574-598`)

**5. Regra única.** Os seis módulos estão na lista original, consumida por um único `exclude`. O campo admite vazio, tem valor padrão vazio e é não anulável. O vazio permanece acessível. (`app/chamados/services/janela_colab.py:30-53`, `app/chamados/models.py:60`)

**6. Testes.** Exercitam as rotas reais, os seis módulos da lista, controles comuns, gestores, usuário sem vínculo e duas consultas na lista de trabalho. A lacuna concreta é o GET descrito no bloqueio. (`app/chamados/tests/test_chamado_interno_colab.py:89-106,185-295,300-371`)

O anexo x_6 informa 623 testes verdes, RED na base e sete mutantes rejeitados. Execução independente [nao verificado]. [nao verificado]

**7. Escopo.** O diff fornecido contém os cinco arquivos autorizados. Alterações em ponto, folha, motor ou nas portas reservadas à fatia 2 não constam dele. Conferência independente do diff integral [nao verificado], pois a cópia não contém `.git`.

## Fila

1. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 1.** Comparar a resposta completa de interno e inexistente. O teste atual verifica status e, no alias, ausência de `Location`. (`app/chamados/tests/test_chamado_interno_colab.py:139-167`)
2. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 2.** Resolver a divergência de `chamados_badge` apontada em x_3. (`app/chamados/services/pergunta_no_app.py:145-161`)
3. **CHAMADOS-NAO-LIDO-FORA-DA-TELA.** A gaveta ainda encaminha chamados com ticket ao detalhe exclusivo de chamados sem ticket. É condição anterior à cura. (`app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`)
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB.** Investigar eventual compartilhamento de `ticket_id_glpi` entre comum e interno. O campo admite duplicidade e a autorização por ticket é existencial. Ocorrência efetiva [nao verificado]. (`app/chamados/models.py:53`, `app/chamados/views.py:260-272`)

**Inteira:** resultado pendente de confirmação [nao verificado]. Após a volta 1, cabe certificar a árvore corrigida e encaminhar à leitura final do opus conforme o aval fornecido.

## 26/12 17:05 · sessao 36f23baff581 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit 3e8bec9eb8af280f210d9ad3e3d0f3cfe9c2f1d4 | proximo: juncao com a main, suite inteira, bateria de host, leitura final, pouso e semana de uma porta | onde: bin/tentativa.py:135

## 1. Bloqueio anterior — curado

A primeira coleta da porta fixa seu código. `None` representa exclusivamente a ausência dessa coleta. Após a atribuição, nenhuma passagem posterior pelo laço pode alterar o código. `bin/tentativa.py:124–137`.

| Ordem das coletas | Retorno do pai |
|---|---:|
| Porta 1, PID reutilizado sai 0 | 1 |
| Porta 0, PID reutilizado sai 1 | 0 |
| Órfão de outro PID sai antes da porta | Código da porta |
| Porta 90, PID reutilizado sai 0 | 90 |
| Porta nunca coletada pelo laço | 90 |

Os cinco resultados decorrem de `bin/tentativa.py:128–137`. Enquanto a porta original ainda pode ser coletada, seu PID continua reservado. A reutilização posterior à coleta encontra o código já fixado.

Não encontrei outra ordem normal de coleta capaz de trocar o código da porta. A reprodução com reutilização real de PID é relatada no aval. A prova desta volta usa a substituição de `waitpid`. `x_3_avais.txt:2–6`, `bin/tests/test_tentativa.sh:285–298`.

## 2. Regressões da cura

| Situação | Resultado |
|---|---|
| Porta sai 90 normalmente | Pai devolve 90. Fechamento íntegro com esse código produz estado vermelho. `bin/tentativa.py:91–121,128–137`. |
| Porta morre isoladamente por sinal | Pai converte o sinal em `128+sinal`. C20 confere KILL → 137. `bin/tentativa.py:136–137`, `bin/tests/test_tentativa.sh:284`. |
| Porta sai 75 | Continua `sem vez`, com rc 75 no lançador. `bin/tests/test_tentativa.sh:199–202`. |
| Stop, TERM ou KILL antes do nascimento da porta | Se atingirem o pai, fechamento por sinal e vermelho. Sem fechamento, `sem fim`. Ensaio específico nesse instante [nao verificado]. `bin/tentativa.py:73–121,124–127`. |
| Stop, TERM ou KILL com a porta viva | C2 e C3 conferem vermelho e fim por TERM. O ensaio específico de KILL nessa fase [nao verificado]. `bin/tests/test_tentativa.sh:169–181`. |
| Stop, TERM ou KILL depois da coleta da porta, com filho vivo | C16 exige rc 90, vermelho e fim cru por sinal nos três ramos. `bin/tests/test_tentativa.sh:161–178,248`. |
| Tempo estourado com descendente vivo | C9 exige `timeout/killed/TERM`, rc 90 e vermelho. `bin/tests/test_tentativa.sh:213–217`. |
| OOM após a coleta da porta | C18 exige rc 90, vermelho e `oom-kill`. `bin/tests/test_tentativa.sh:258–261`. |
| OOM antes do nascimento, na porta ou no próprio pai | A política de parada e a regra do verde permanecem iguais. Vítima, fechamento e código exato em cada instante [nao verificado]. `bin/tentativa.py:73–96,157–160`. |
| Intervenção quando todos já terminaram | Se o pai concluiu normalmente em 0 antes da intervenção, o verde é legítimo. Se a intervenção determinar seu fim por sinal, será vermelho quando registrado. O desempate na VM [nao verificado]. `bin/tentativa.py:73–75,131–137`. |

A cura mantém o retorno normal condicionado a `ChildProcessError`. Um descendente que nunca termina continua podendo segurar o verbo `pai` direto. Na unidade existe o teto de execução e a fase de parada de 60 segundos. Nenhuma dessas condições mudou nesta volta. `bin/tentativa.py:124–137,157–158`, `x_6_so_esta_volta.patch:5–21`.

Matar deliberadamente apenas o filho continua no buraco **13**. Pista e contêiner sobrevivente continuam nos buracos **4 e 5**. `x_2_desenho.md:214–229`.

## 3. C20 e C7

**C20 prova a origem pelo motivo certo.** Percorre `main()` → `pai()` diretamente, sem lançar unidade, sem `sudo` e sem precisar fabricar uma reutilização real de PID. O primeiro status vem de uma porta real. A segunda resposta usa seu mesmo PID e status zero. `bin/tests/test_tentativa.sh:285–295`, `bin/tentativa.py:203–207`.

As duas respostas precisam ser consumidas. Se o pai retornar após a primeira ou a segunda entrega do gerador, `gi_frame` ainda existe e o ensaio devolve 2. O terceiro pedido chega ao `waitpid` real, que encerra o gerador por ausência de filhos. O teste também exige stderr vazio, impedindo que uma exceção com traceback e rc 1 passe pelo resultado esperado. `bin/tests/test_tentativa.sh:39–43,289–298`.

Há uma limitação nos subcasos com retorno esperado 90. Se a primeira espera real já encontrar ausência de filhos, o gerador encerra sem entregar status e pode satisfazer esse retorno. O subcaso principal, com retorno esperado 1, falharia nessa situação. A implementação lida mantém o `Popen` vivo e fixa o primeiro status recebido. `bin/tests/test_tentativa.sh:285–298`, `bin/tentativa.py:127–137`.

O RED contra o código guardado e o P7 apresentam exatamente `rc esperado 1, veio 0`. `x_4_provas.txt:12,31,78`.

**C7 entrega a segunda prova do aval.** A porta falsa sai 1 dentro da unidade. O teste exige simultaneamente: [nao verificado]

- rc 1 do lançador;
- estado `vermelho`, com rc 1 da consulta;
- duas linhas no registro;
- fechamento `exit-code/exited/1`.

`bin/tests/test_tentativa.sh:45–75,199–205`.

### Bateria e dispensas

C20 está entre os seis casos executados antes da verificação obrigatória do barramento. Os 14 casos dependentes de systemd aparecem integralmente na linha `DISPENSADOS`. O coletor da bateria preserva essa linha no resumo verde. `bin/tests/test_tentativa.sh:300–310`, `bin/suite_impacto_host.sh:75–90`.

**Ressalva na prova fornecida:** a seção denominada “a bateria sem o systemd” contém os mesmos 20 verdes da VM e nenhuma linha `DISPENSADOS`. Essa saída não corresponde ao ramo sem barramento do código. A execução efetivamente sem barramento fica **[nao verificado]**. `x_4_provas.txt:55–76`, `bin/tests/test_tentativa.sh:301–310`.

A inclusão de C20 na bateria está entregue pelo código. A prova da bateria completa pertence ao próximo passo autorizado. `x_3_avais.txt:6,8–9` e emenda, itens (2) e (3).

## 4. Teto e força dos casos anteriores

| Arquivo | Contagem conferida | Teto |
|---|---:|---:|
| `bin/tentativa.py:221` | 221 | 225 |
| `bin/tests/test_tentativa.sh:310` | 310 | 310 |

O código ganhou uma linha. O selo ganhou vinte. As alterações são o novo caso, sua seleção, sua integração na bateria e o reforço de C7. Nenhuma asserção anterior foi removida ou afrouxada nesta volta. `x_6_so_esta_volta.patch:5–73`.

Os 19 casos anteriores e C20 aparecem verdes na prova da VM. `x_4_provas.txt:33–54`.

Permanecem as limitações anteriores de C2/C3 quanto ao nascimento da porta, de C9 quanto à prova explícita da coleta da porta e de C17 quanto à distinção entre fim do pai e fim do cgroup. A margem do teto de 53 segundos sob carga também permanece [nao verificado]. `bin/tests/test_tentativa.sh:4–5,52–65,169–181,213–217,249–257`.

## 5. Escopo

O diff desta volta apresenta somente `bin/tentativa.py` e `bin/tests/test_tentativa.sh`. O diff inteiro de pouso também contém o coletor da dispensa e seu teste, provenientes das voltas anteriores. `x_6_so_esta_volta.patch:1–73`, `x_1_diff.patch`, `bin/suite_impacto_host.sh:75–90`, `bin/tests/test_suite_impacto.py:761–789`.

A unidade criada é transitória, com `--collect`. A busca na cópia encontrou referências ao registro e ao supervisor concentradas na implementação, no selo e no coletor da sua dispensa. Nenhuma ligação operacional nova foi encontrada. `bin/tentativa.py:16–17,154–163`, `bin/tests/test_tentativa.sh:123–145`, `bin/suite_impacto_host.sh:75–78`.

A comparação independente dos objetos Git com `b60bd3341` está [nao verificado]. A cópia disponível veio sem o repositório Git. A comparação desta volta se sustenta em x_6 e no conteúdo conferido dos arquivos.

## 6. Os 25 defeitos plantados

O anexo contabiliza 19 defeitos de código e seis de teste ou integração. Todos aparecem mortos. A tabela distingue o motivo demonstrado pelo diagnóstico. `x_4_provas.txt:2–31`. [nao verificado]

| Defeito | Motivo da queda | Onde |
|---|---|---|
| T1 | Modo VM aceitando falta de barramento | `test_tentativa.sh:303–308` |
| T2 | Falta da dispensa ou de um dos seis verdes | `test_tentativa.sh:302–305` |
| T3 | C10 falho aceito como verde | `test_tentativa.sh:99–104,300–302` | [nao verificado]
| I1 | Dispensa de outro selo incluída | `test_suite_impacto.py:767–781` |
| I2 | Ordem ou composição incorreta do resumo | `test_suite_impacto.py:781` |
| I3 | Dispensa após o resumo final | `suite_impacto_host.sh:88–90` |
| M1 | Resultado inválido aceito como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M2 | Forma inválida aceita como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M3 | Código inválido aceito como verde | `test_tentativa.sh:85–86,116–120` | [nao verificado]
| M4 | Unidade ausente com abertura classificada incorretamente | `test_tentativa.sh:182–187` |
| M5 | Porta executada sem abertura gravada | `test_tentativa.sh:99–104` |
| M6 | TERM produzindo rc 0 | `test_tentativa.sh:169–180` |
| M7 | Código 75 perdendo `sem vez` | `test_tentativa.sh:199–202` |
| M8 | Morte do esperador impedindo o fechamento verde posterior | `test_tentativa.sh:206–212` | [nao verificado]
| M9 | Argumento secreto exposto no diário | `test_tentativa.sh:218–232` |
| N1 | Fechamento órfão aceito como verde | `test_tentativa.sh:92,116–120` | [nao verificado]
| N2 | Campo duplicado aceito como verde | `test_tentativa.sh:93,116–120` | [nao verificado]
| N3 | Abertura duplicada aceita como verde | `test_tentativa.sh:92,116–120` | [nao verificado]
| P1 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P2 | OOM produzindo rc 0 | `test_tentativa.sh:258–261` |
| P3 | Saída 255 perdida, retornando 90 | `test_tentativa.sh:263–267` |
| P4 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P5 | Stop após coleta da porta produzindo rc 0 | `test_tentativa.sh:161–178,248` |
| P6 | Saída 1 perdida, retornando 0 | `test_tentativa.sh:263–267` |
| P7 | Segunda coleta sobrescrevendo o código 1 | `test_tentativa.sh:285–298` |

As mensagens de M1–M3, N1–N3 e P7 identificam diretamente a condição violada. P1, P4 e P5 apresentam o mesmo diagnóstico. A alteração exata de cada mutante, sua aplicação individual e a distinção entre esses três estão [nao verificado], pois x_4 fornece resultados e mensagens, sem os respectivos patches.

### Defeito que escaparia

Uma trava escrita como `and not codigo` aceitaria sobrescrever a primeira coleta quando a porta saísse 0. C20 exercita reutilização após 1 e 90, mas seu caso de saída 0 tem somente a coleta real. Portanto, uma sequência **0 → 1** com PID reutilizado escaparia desse ensaio.

O código entregue usa corretamente `codigo is None`, que fecha essa sequência. A lacuna de cobertura fica na fila dos selos. A execução desse mutante adicional está [nao verificado]. `bin/tentativa.py:135–137`, `bin/tests/test_tentativa.sh:282–298`.

Também falta um ensaio determinístico em que um órfão de PID diferente seja coletado antes da porta. A comparação de PID no código cobre essa ordem. `bin/tentativa.py:131–137`.

## 7. Fila — cinco itens mantidos

Nenhum item anterior se tornou bloqueio pela alteração desta volta. O bloqueio da reutilização de PID foi curado e a prova pendente do pouso recebeu prazo explícito no novo aval. `CLAUDE.md:166–174`, `x_3_avais.txt:5–10`. [nao verificado]

1. **Leitores do registro.** Vocabulário dos códigos 2, 3 e 137, diferença entre resultado da unidade e código, limite do censo literal. O código 71 permanece no buraco **12**. Registro forjado permanece nos **10 e 11**. `bin/tentativa.py:83–121`, `bin/volta_intermediaria.sh:8–13`, `x_2_desenho.md:214–229`.
2. **Selos do ESMERIL.** Limitações anteriores, cobertura de 0 → 1, coleta anterior de órfão e inconsistência da transcrição sem barramento. `bin/tests/test_tentativa.sh:4–5,169–181,213–217,254–298`, `x_4_provas.txt:55–76`.
3. **Isolamento da volta e da inteira.** Descendência fora da unidade, pistas e contêineres, buracos **4 e 5**. `bin/tentativa.py:157–158`, `x_2_desenho.md:218–219`.
4. **Exposição da porta.** Ambiente selecionado e diagnósticos em falhas de lançamento. C11 cobre o argumento secreto em uma execução bem-sucedida. `bin/tentativa.py:154–163,215–217`, `bin/tests/test_tentativa.sh:218–232`.
5. **RUNNER-ORQUESTRADOR.** Semana de uma porta depois do pouso e os demais portões do aval. `app/docs/CORTES.md:827–831`, `x_3_avais.txt:10–11`.

## Próximo

Seguir a precedência da emenda das 16:57, aguardar a GAVETA na condição autorizada e executar a junção com a main, suite inteira, bateria de host, leitura final Opus com APROVA-DIFF e pouso próprio. A volta do meio foi dispensada. A semana de uma porta começa depois do pouso. A execução dessas etapas está [nao verificado]. `x_3_avais.txt:8–10` e emenda, itens (1)–(5). [nao verificado]

Leitura exclusivamente estática, com as provas da VM fornecidas. Uma janela de leitura de 146 linhas excedeu o limite solicitado de aproximadamente 120. `bin/tests/test_tentativa.sh:1–146`.

## 26/12 17:01 · sessao 07812121e09d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: verificador sobre 3e8bec9eb, respeitada a vez da VM | onde: x_1_aval.txt:5
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem dispensa expressa. O corte do Ronald vale como ordem nos seus limites (CLAUDE.md:212-215).

**OBSERVACAO**

1. **Item (1).** Fatia 1 do sigilo → GAVETA → registro → Haiku. Obra encerrada, estacionada em lei ou `!`, ou devolvida ao Ronald libera a seguinte. Confere com CLAUDE.md:191-198 e .claude/skills/fila-e-dossie/SKILL.md:12-13. Dependência real de código continua valendo (:35).

2. **Item (2).** Pode rodar o verificador já, com x_5, assim que houver disponibilidade conforme o item (1). A exigência anterior de ruff, volta e bateria está integralmente abrangida pela dispensa (CLAUDE.md:150-154; app/docs/CORTES.md:848-849). A inteira antes do **opus final** continua obrigatória (.claude/skills/cura-e-selos/SKILL.md:50-54).

3. **Item (3).** PROVA-POR-ENTRADA exige que a bateria de pre-opus e pouso «roda tudo, sempre» (app/docs/CORTES.md:1039). A bateria única integral satisfaz essa exigência. A reutilização na mesma árvore está expressamente autorizada pelo novo corte. O pouso próprio satisfaz a L-105 (app/docs/LEIS.md:133).

4. **Item (3).** Se a junção mudar a árvore, repetir também os casos da VM e os defeitos plantados pertinentes, conforme x_3:8 e app/docs/CORTES.md:1605,1685. Certificar a inteira com motivo de pouso, conferir os arquivos contra a candidata e obter APROVA-DIFF do diff efetivo (.claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/raias-e-pouso/SKILL.md:41-42; .claude/skills/codex-e-agentes/SKILL.md:28-34).

5. **Itens (4) e (5).** O retorno da REGRA DO TETO está confirmado: três baterias caíram dividindo a VM (app/docs/CORTES.md:1462,1469). Largada com carga de 1 min <5, VM exclusiva até o rc, uma repetição por queda de teto, com os números registrados (x_4, TXT-ECONOMIA-PRODUTO-V2).

6. **Itens (4) e (5).** Se sigilo ou GAVETA precisarem da VM antes da largada da bateria, têm precedência. Durante a bateria, esperam o rc; depois retomam a prioridade. O sigilo pronto pousa antes do registro. Entrada de código autorizada exige refazer suite e bateria uma vez, dentro das mesmas três horas. A segunda queda de infra, prazo vencido ou virada do dia devolve o registro ao Ronald (x_1_aval.txt:4,7-8). O ensaio do dia continua exigível (.claude/skills/raias-e-pouso/SKILL.md:18).

7. **Item (6).** A exceção temporal do Haiku está escrita: antes da janela conserva a vez, inclusive de pouso se estiver pronto. Durante a janela, construção nas pistas segue. Não encontrei ordem viva incompatível e não dispensada. DUAS-RESPOSTAS preserva a ordem anterior das telas; as outras três predecessoras da GAVETA já pousaram (app/docs/CORTES.md:2093,2192; app/docs/BACKLOG.md:3053,3057,3060).

8. **Proibido e Pronto.** Compatíveis com o escopo literal e o rito do pouso (CLAUDE.md:31-34; app/docs/CORTES.md:1688-1689). A exceção documental conserva a L-106 (app/docs/LEIS.md:134). Registrar o início da semana e medir o primeiro efeito real antes de marcar o instrumento FEITO (.claude/skills/raias-e-pouso/SKILL.md:68-72).

9. **Conferência numérica.** Bate: hash 3e8bec9eb, rc=0 às 15:50:19, colhido às 15:52, 20/20 casos, 19+6=25 defeitos, 221/225 e 310/310 linhas, ruff=0. A linha do sigilo às 16:13 também bate (x_5, prova_reg6/r.rc:1; RELATO:24088,24106).

**NAO VERIFICADO**

- Registro dos cinco avais recentes de 26/12 ausentes do CORTES da cópia, considerados pelos anexos fornecidos. [nao verificado]
- Conteúdo integral da candidata, execução original da prova da VM, disponibilidade atual da VM e futuros recibos de pouso. [nao verificado] [nao verificado]

_7200 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
