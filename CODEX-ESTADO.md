# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 19:44** · publicado em **29/12/2026 19:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 19:44 · sessao a83fa761d34a · FOLHA-GESTAO-ETAPA-4 · censo · origem=Code

RESUMO: achado | Os oito itens cabem nas portas existentes, mas a soma dos motivos tem uma armadilha no contador de Falta resolver | proximo: RED da soma com Responsável e do histórico com versões anteriores | onde: app/folha/retrato_folha.py:901,1068

## (1) A hora

- A frase vermelha está na linha 6 da barra. A hora vem de `RetratoFolha.lavrado_em`, usando a foto mais antiga entre as empresas selecionadas. Sem foto, `atualizado=None`. app/templates/folha/_gestao_barra.html:6; app/folha/views_retrato.py:203-222
- Usar sempre `atualizado` em cinza, acrescentando a data quando diferente de `rec['hoje']`. Sem foto, conservar a mensagem da lista. app/folha/views_gestao.py:347; app/templates/folha/_gestao_lista.html:3-4
- Title integral, com os horários locais preenchidos por empresa: `retrato lavrado em DD/MM HH:MM -- DESATUALIZADO: o fechamento mudou em DD/MM HH:MM, depois dele A situação da pessoa é de agora. A lista por motivo é da foto de DD/MM/AAAA HH:MM.` Havendo vários avisos, reunir todos. app/folha/retrato_folha.py:1677-1692; app/folha/views_gestao.py:342-345

## (2) O que sai

- Da barra saem o Raio-X do recorte, a gaveta Mais e o include da legenda. Do contexto saem `raiox_href`, `retrato_legenda` e `_quadro_situacao`. De `_atalhos` saem `link`, `mais`, a chamada de `janela_fechamento` e os três links. app/templates/folha/_gestao_barra.html:7-22; app/folha/views_gestao.py:239-292,353-359
- `PARTICAO` e a contagem de situações perdem o leitor visual da gestão. `ler_fechamentos` também entrega cadastro e universo para colunas. Preservar seu contrato nesta fatia. app/folha/services/gestao_fechamento.py:25,57-105; app/folha/views_gestao.py:318-337
- Permanecem `legenda_dos_leds` e `_retrato_legenda.html`, usados pelo Fechamento e pela ficha individual. app/folha/views_retrato.py:355,369; app/colaboradores/views.py:1229-1240; app/templates/folha/_retrato_o_que_fazer.html:102
- Permanecem os dois Raio-X. O do retrato tem leitor em `_retrato_barra.html:72`. O diário tem leitores em ponto/fechamento.html:87, folha/index.html:38 e folha/exportar.html:56, todos sob app/templates/. Quem cobrar permanece em app/templates/relatorios/index.html:102.
- Dias entra por `saldo` em `ler_grupos`, passa por `no_periodo` e `recortar`, segue nos endereços e no PDF. Retirar somente o quadro visual. Dar saída ao saldo legado pelo limpar, pois hoje esse endereço conserva os grupos. app/folha/retrato_folha.py:716-787,891-898; app/folha/views_retrato.py:223-249,268-272,450

## (3) Os seis blocos

- `MOTIVOS_DA_GESTAO` ordena Batida, Escala, Ausência, HE, Cadastro, Sem causa. A função já calcula todos pela mesma chamada a `recortar`, descartando os zeros ao final. app/folha/retrato_folha.py:1036-1044,1068-1098
- Acrescentar opção de entrega dos seis para a Folha. Manter o comportamento padrão do outro chamador, o PDF, que lê também os quadros Motivo e Dias para rotular o recorte. app/folha/views_retrato.py:439-455
- **Atenção à soma:** `_alterna` ao escolher `f` descarta os outros grupos. Assim, Falta resolver pode contar fora do Responsável ou saldo selecionado enquanto os motivos conservam esses filtros. Ajustar na própria `quadros_da_gestao` o recorte e o endereço de Falta resolver para conservar os eixos pertinentes. Praça, posto, escala e período já chegam em `universo`. app/folha/retrato_folha.py:901-959,1082-1098; app/folha/views_retrato.py:223-238
- `_lista` recebe os motivos, monta os endereços `aberto`, recorta somente o aberto e pagina de 50 em 50. Entram, Rescisão e busca por nome são listas diretas. app/folha/views_gestao.py:79-144
- Normalizar `tipo` legado antes do recorte da Folha para `aberto`, retirando o filtro `tipo` dos endereços e campos ocultos. Para um tipo que pertence a um único motivo, abrir o motivo correspondente. Combinações antigas abrangendo motivos diferentes exigem conservar a leitura direta exata. app/folha/retrato_folha.py:716-741,1036-1044; app/folha/views_gestao.py:83-102
- Tirar os cabeçalhos de dentro de cada `tbody` e usar `.flex .flex-wrap` ou `.grid`, com largura igual utilizando o dimensionamento já empregado no filtro da casa. Uma única tabela abaixo, com as linhas existentes. Zero cinza sem link, `aria-expanded` somente no controle clicável. Se houver retrato vazio, apresentar os seis zeros. app/templates/folha/_gestao_lista.html:3-65; app/static/css/hasner-ponto.css:508-528; app/templates/core/_filtro_campos.html:27-33
- HTMX troca `#gestao-lista`, devolve barra, empresa, filtros e campos de estado por OOB e publica a canônica. Preservar paginação, detalhes, Aprovar e Reabrir. app/templates/folha/_gestao_parcial.html:1-12; app/folha/views_gestao.py:105-144,361-363

## (4) Ver em colunas

- Mover `modo_href` para a linha da Empresa, com atualização OOB própria. O filtro universal inclui `_filtro_campos.html`, lugar do campo opcional `fu.opcoes_situacao`. Preencher essa chave somente na gestão em colunas, após `_filtro_da_tela`. app/templates/folha/gestao.html:15-32; app/templates/core/_filtro_universal.html:20-24; app/folha/views_gestao.py:334-356
- As sete opções vêm de `SITUACOES`. Em Todas, omitir Sem âncora. Substituir o hidden `gestao-situacao` pelo select sem duplicar `name` ou `id`, inclusive no parcial. app/folha/services/gestao_fechamento.py:19-24; app/folha/views_gestao.py:147-155; app/templates/folha/gestao.html:28
- `_estado_colunas` sanitiza situação, ordem e direção. `retorno_ato` reencontra a pessoa na situação e página após um ato. Preservar ambas as funções. app/folha/views_gestao.py:147-199,224-227; app/ponto/views.py:1477

## (5) PDF da Folha

- Usar a posição existente junto ao campo de busca, na ponta direita de `_filtro_campos`, com `pdf_href` opcional, 30 × 128 px e mesmo title. O PDF atual usa link direto. app/templates/core/_filtro_campos.html:117-134; app/templates/folha/_gestao_barra.html:8
- O OOB dos filtros hoje só atualiza inputs e selects, cancelando o swap. Atualizar também o href do PDF pelo seu id, sem perder o foco. app/templates/folha/gestao.html:101-116
- Acrescentar ao `recorte_exportacao` o `tipo` completo de `MOTIVOS_DA_GESTAO` correspondente ao bloco aberto. `retrato_pdf` já aceita esse eixo pela porta comum, inclusive com outros filtros. Página e pessoa ficam fora do PDF. app/folha/views_gestao.py:302,357; app/folha/views_retrato.py:418-451

## (6) Botão PDF do sistema

- As três formas são `<a href>`, `<button type="submit">` e `<button type="button" onclick="hxAbrir(...)">`. O SVG usa `currentColor`. app/templates/core/_btn_pdf.html:34-46; app/templates/core/_icone_pdf.html:4
- Uma classe exclusiva nas três formas e uma regra `.hx-btn.hx-btn-pdf:not(:disabled)` vence fundo, cor e borda `!important` de submit/primary, inclusive hover. Branco, `#b91c1c`, peso 700 e sombra normal. Preservar o tratamento de disabled. app/static/css/hasner-ponto.css:342-390,543-565
- Censo dos 26 arquivos com include direto. Prefixo dos caminhos abaixo: `app/templates/`. A = link, B = botão comum, S = submit, D = classe padrão `hx-btn hx-btn-sm`.

| Arquivo:linha | Forma/classe |
|---|---|
| inteligencia/index.html:12 | A/D |
| ponto/gestao_he.html:38 | S/hx-btn |
| ponto/partials/painel_ausencia.html:220 | A/D |
| chamados/detalhe.html:111 | A/D |
| chamados/detalhe_local.html:119 | A/D |
| escala/cadastro_x_realidade.html:11 | A/D |
| holerite/_busca_resultado.html:29 | A/D |
| holerite/lista_dp.html:66 | A/D |
| holerite/ver.html:54 | A/D |
| holerite/_celula_lista.html:148 | A/D |
| ferias/lista.html:45 | B/D |
| relatorios/espelho_lote.html:80 | S/hx-btn hx-btn-primary |
| relatorios/furos.html:16 | S/hx-btn |
| relatorios/_lote_espelho_progresso.html:53 | A/hx-btn hx-btn-primary hx-btn-sm |
| relatorios/historico_chamados.html:80 | S/hx-btn hx-btn-primary |
| relatorios/ranking_furos.html:32 | B/D |
| relatorios/espelho_pdf_avulso.html:84 | S/hx-btn hx-btn-primary |
| core/_filtro_campos.html:133 | B/D |
| core/partials/_painel_campo_dia.html:12 | A/D |
| core/_quadro_pdf.html:23 | repassa parâmetros |
| folha/historico_exportacoes.html:31 | A/hx-btn |
| folha/_gestao_historico.html:23 | A/D |
| folha/_gestao_barra.html:8 | A/hx-btn |
| folha/_retrato_barra.html:51 | A/hx-btn |
| folha/_rescisao_emissoes.html:14 | A/D |
| folha/_rescisao_posicao.html:20 | S/D |

- Consumidores indiretos incluem os dois PDFs do holerite e os dois PDFs da prévia da Folha. app/templates/holerite/_celula_lista.html:49-51; app/folha/views.py:535-546
- L9 exige partial único, rótulo, title e SVG. Seu texto sobre peso precisa da emenda. O selo de HE exige a regra azul global intacta. app/docs/LEIS-UI.md:95-119; app/core/tests/test_contract_btn_pdf.py:87-137; app/ponto/tests/test_smoke_gestao_he_cascata.py:247-272
- As duas cascas já carregam o CSS pelo `{% static %}`. Produção usa manifesto por conteúdo e o deploy contempla collectstatic. SW usa cache-first para estáticos, cujo endereço versionado muda, e seu BUILD_ID governa outros cinco arquivos. Nenhuma alteração de casca ou SW necessária. app/templates/base.html:17; app/templates/base_app.html:17; app/config/settings/saas.py:111; bin/deploy.sh:242-256; app/core/views.py:541-574; app/static/sw.js:53-65. Selo de hash literal do CSS [nao verificado].

## (7) Gerar TXT

- A prévia atual é HTML montado em `preview_exportacao`, com `ver_folha` e, para origem gestão, `editar_folha`, empresa visível e competência válida. O formulário só nasce se houver elegíveis. app/folha/views.py:413-448,554-575
- `exportacoes_vigentes()` limita hoje os 200 registros globais antes de qualquer recorte por empresa. Chamadores são a gaveta e o histórico antigo. Acrescentar empresa antes do limite, eleger pela função existente e carregar todas as tentativas das competências representadas. Ordenar competências por ano/mês decrescentes. app/folha/services/exportacoes.py:6-24; app/folha/views_gestao.py:390-393; app/folha/views.py:649-661
- `anotar_vigencia` desempata por `(gerado_em, pk)` e consulta o acervo completo. `so_vigentes` seleciona o mais recente. **Último invalidado sem substituto:** `competencia_entregue` ainda verifica `invalidada_em`. Mostrar a invalidação, preservando esse juiz. app/folha/models.py:294-334; app/folha/export.py:724-763
- Registro guarda empresa, competência, arquivo, conteúdo, linhas, hash, autor, data, reexportação, invalidação, motivo e substituto. app/folha/models.py:106-148
- Baixar cópia de substituído já existe por `folha:baixar_exportacao`, com `ver_folha` e conteúdo gravado. PDF por `folha:baixar_exportacao_pdf`, com login, `ver_folha` e conteúdo. Ambas aceitam o id de versão antiga. Nenhuma rota nova necessária. app/folha/urls.py:33-34; app/folha/views.py:664-680,956-976
- Reutilizar trecho de histórico em ambas as gavetas, com `<details>` para tentativas, Baixar somente quando houver conteúdo e legenda `sem cópia`. Preservar Histórico quando não aparecer Gerar TXT. app/templates/folha/_gestao_historico.html:8-27; app/folha/views_gestao.py:260-270
- Após attachment, o JS baixa o blob e mostra feedback. Nesse ramo, reler somente o fragmento de histórico por GET com empresa explícita e atualizar a mesma gaveta. Guardar contra resposta tardia em gaveta trocada. HX-Redirect continua navegando. Recusa HE continua substituindo o corpo pelos casos; anexar o histórico também nessa resposta, se necessário. app/templates/folha/gestao.html:144-198; app/folha/views.py:328-331,353-392
- Atualizar a docstring do serviço e a skill, cuja proibição de versões anteriores foi emendada. Nome canônico e registro permanecem com os seus escritores. app/folha/services/exportacoes.py:7-11; .claude/skills/dinheiro-e-exportacao/SKILL.md:46-51; app/folha/views.py:338-367

## (8) Rubricas

- Link novo no quadro Pessoal & Folha. Hub exige `ver_configuracoes`, Rubricas exige `editar_folha`. Usar `tem_acao` em ambos os contextos para link e Voltar, conservando fallback Folha condicionado a `ver_folha`. app/templates/core/config/hub.html:32-60; app/core/views_config.py:33-37; app/folha/views.py:35-42; app/templates/folha/rubricas_quadro.html:4
- Outras portas permanecem em folha/index.html:156, folha/exportar.html:6, sob app/templates/, e app/folha/portas_retencao.py:71.
- Sonda fornecida: 26 contas editam Folha, zero sem Configurações, zero sem ver Folha. Revalidação independente [nao verificado]. O teste anterior já cobre a conta que edita Rubricas sem ver Folha. app/folha/tests/test_gestao_atalhos.py:133-147

## (9) Testes e selos a ajustar [nao verificado]

- app/folha/tests/test_gestao_folha.py::test_os_motivos_somam_falta_resolver_e_o_clique_abre_o_numero (148) — trocar clique da pílula pelo bloco, conservar soma e ids.
- app/folha/tests/test_gestao_folha.py::test_um_tipo_sozinho_filtra_e_nao_acende_a_pilula_de_varios (164) — abertura do motivo legado.
- app/folha/tests/test_gestao_folha.py::test_so_aparece_o_motivo_que_tem_gente_e_a_acesa_nunca_some (169) — seis, incluindo zeros inertes.
- app/folha/tests/test_gestao_folha.py::test_motivo_e_responsavel_juntos_contam_a_mesma_lista (180) — provar bloco e soma sob Responsável.
- app/folha/tests/test_gestao_folha.py::test_o_aviso_de_retrato_velho_e_o_do_fechamento (216) — testar title e texto cinza.
- app/folha/tests/test_gestao_folha.py::test_os_txt_sao_os_mesmos_do_historico_de_hoje_e_a_versao_velha_fica_fora (327) — uma linha principal, versão velha nas tentativas.
- app/folha/tests/test_gestao_folha.py::test_R1_fechada_e_numeros (447) — seis blocos e projeção zero.
- app/folha/tests/test_gestao_folha.py::test_R2_motivo_abre_e_recolhe (472) — abertura única sem pílula.
- app/folha/tests/test_gestao_folha.py::test_R3_tipo_exato_e_busca (486) — legado normalizado e busca direta.
- app/folha/tests/test_gestao_folha.py::test_R5_periodo_e_saldo (530) — manter dias e recorte, adaptar legado.
- app/folha/tests/test_gestao_folha.py::test_R6_baldes_e_pilulas (542) — blocos ausentes em Entram/Rescisão, soma sob bloqueados.
- app/folha/tests/test_gestao_folha.py::test_R12_pdf_integral_e_auditado (756) — bloco delimita todos os seus registros, independentemente da página.
- app/folha/tests/test_gestao_folha.py::test_A2_R2_raiox_integral_e_atualizado_no_parcial (876) — ausência na Folha, porta disponível.
- app/folha/tests/test_gestao_folha.py::test_A2_R3_legenda_da_autoridade_na_barra_e_no_oob (905) — ausência inicial e OOB.
- app/folha/tests/test_gestao_folha.py::test_A2_R4_dias_contam_pessoas_e_acumulam_filtros (930) — ausência do quadro, preservar recorte.
- app/folha/tests/test_gestao_folha.py::test_A2_R5_saldo_direto_na_url_e_periodo (952) — legado e saída do filtro.
- app/folha/tests/test_gestao_situacao.py::test_R1_3_exclusivo_do_retrato (88) — exclusão nas colunas pelo conjunto.
- app/folha/tests/test_gestao_situacao.py::test_R1_4_pendentes_somente_aberto_sem_turno (94) — filtro Situacao.
- app/folha/tests/test_gestao_situacao.py::test_R1_5_aprovado_com_turno_nos_dois_contadores (100) — pertencimento aos dois filtros.
- app/folha/tests/test_gestao_situacao.py::test_R1_7_precedencia_sem_ancora (129) — preservar precedência.
- app/folha/tests/test_gestao_situacao.py::test_R1_8_todas_nao_pergunta_juiz (147) — Sem âncora indisponível.
- app/folha/tests/test_gestao_situacao.py::test_R1_9_zero_ausente_na_barra (155) — quadro ausente, opção no select.
- app/folha/tests/test_gestao_situacao.py::test_R1_14_particao (305) — provar pessoas/partição pelo serviço.
- app/folha/tests/test_gestao_situacao.py::test_R1_16_T1_abertura (321) — ausência de situação no modo motivos.
- app/folha/tests/test_gestao_situacao.py::test_R1_16_T8_trocar_empresa (367) — valor do select persiste, página/pessoa reiniciam.
- app/folha/tests/test_gestao_atalhos.py::test_3_1_raiox_diario (37) — porta permanece, link sai.
- app/folha/tests/test_gestao_atalhos.py::test_3_3_quem_cobrar_janela_da_empresa (48) — porta por Relatórios.
- app/folha/tests/test_gestao_atalhos.py::test_3_4_rubricas (58) — porta em Configurações.
- app/folha/tests/test_gestao_atalhos.py::test_mais_respeita_as_portas (83) — Mais ausente para todos os perfis.
- app/folha/tests/test_gestao_atalhos.py::test_3_6_menu_le_o_formulario_apos_troca_htmx (91) — provar nova empresa no endereço TXT.
- app/folha/tests/test_gestao_atalhos.py::test_voltar_rubricas_exige_ver_folha (133) — Configurações, fallback e permissões.
- app/folha/tests/test_gestao_volta1.py::test_V6_duas_sessoes (78) — situação atual pelo filtro.
- app/folha/tests/test_gestao_volta1.py::test_V7_rescisao_viva (100) — pertinência consultada por situação.
- app/folha/tests/test_gestao_volta1.py::test_W1_recarga_conserva_sem_escala (111) — preservar resultado após recarga.
- app/folha/tests/test_gestao_volta1.py::test_V8_botoes_da_foto (259) — somente PDF em motivos, mesmos filtros.
- app/folha/tests/test_smoke_gestao_folha.py::test_do_numero_a_pessoa_e_ao_historico (666) — clique no bloco e novo destino histórico.
- app/folha/tests/test_smoke_gestao_folha.py::test_R15_recolher_abrir_e_voltar_nas_duas_cascas (709) — seletores de bloco, aviso e PDF.
- app/folha/tests/test_smoke_gestao_folha.py::test_R8_gaveta_txt_download_e_recusas_nas_duas_cascas (1219) — incluir atualização do histórico após download.

Contratos a preservar na bateria: porta única de recorte e imports (`app/folha/tests/test_gestao_folha.py:370-387`, `test_retrato_pdf.py:331-346`, `test_retrato_folha_um_derivador.py:55-98`, sob app/folha/tests/). L9 (`app/core/tests/test_contract_btn_pdf.py:87-137`), filtro universal (`app/core/tests/test_contract_filtro_universal.py:290-350`), censo de portas (`app/core/tests/test_contract_portas.py:32`), MAPA.md (`app/docs/MAPA.md:218-239`), CLASSIFICAR (`app/core/tests/test_medida_turno_do_par.py:401-403,635-636`). Manter funções e rotas enumeradas. Outros selos específicos de enumeração [nao verificado].

## (10) Vermelho antes

- Hora local/mais antiga/dia/title — mutante usa foto mais nova ou mantém frase visível. app/folha/views_retrato.py:211-222
- Seis zeros e ordem — mutante descarta zeros ou troca motivo. app/folha/retrato_folha.py:1036-1098
- Soma sob cada filtro — mutante limpa Responsável ou saldo. app/folha/retrato_folha.py:901-959
- Legado e abertura única — mutante conserva `tipo` escondido ou abre dois blocos. app/folha/views_gestao.py:83-103
- Situação e retorno — mutante duplica campo, perde filtro ou inclui Sem âncora em Todas. app/folha/views_gestao.py:147-183
- PDF do bloco — mutante ignora bloco ou limita à página. app/folha/views_gestao.py:302,357
- Histórico — mutante limita globalmente, troca vencedor no empate, perde tentativa, oferece cópia inexistente ou confunde inválido com substituído. app/folha/services/exportacoes.py:12-24; app/folha/models.py:305-334
- Rubricas — mutante libera link a leitor ou oferece configuração sem permissão. app/core/views_config.py:33-37; app/folha/views.py:35-42
- Navegador, 1920 e 1366 nas duas cascas: largura igual, quebra sem corte, lista inteira abaixo, foco, PDF atualizado e tamanho 30 × 128, três formas brancas/vermelhas inclusive submit/primary, gaveta que atualiza após download real. app/templates/folha/gestao.html:101-198; app/folha/tests/test_smoke_gestao_folha.py:1219-1228

## (11) Tamanho

Estimativa de linhas entradas, ainda sem diff [nao verificado]: (1) 6/15, (2) 4/30, (3) 45/70, (4) 23/30, (5) 15/30, (6) 12/25, (7) 91/105, (8) 12/25. Total **208 produto / 330 teste**. Usar os testes e gavetas existentes. Se estourar, cortar duplicação de markup, consulta repetida e novos helpers. Preservar todas as regras do corte. [nao verificado]

## (12) Entre merge e recarga

- Template novo recebe `quadros` velhos com Motivo/Situação/Dias e dados ainda esparsos. Usar guarda explícita do novo contexto, mantendo fallback antigo onde necessário. app/folha/views_gestao.py:347-359
- Campo Situação e PDF movido precisam de guardas para contextos ausentes e para OOB de versões diferentes. Histórico novo deve tolerar `regs` sem tentativas. Nenhuma `{% url %}` nova dependente de recarga. app/templates/folha/_gestao_parcial.html:1-12; app/templates/folha/ge

[truncado em 20000 de 22322 caracteres]

## 29/12 19:42 · sessao 54a58c3dcbf7 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | mesma classe sim | segura o pouso nao | proximo: aceitar a redução e seguir os portões | onde: CLAUDE.md:166-174,250-253,277-281 [nao verificado]

**1. MESMA CLASSE? Sim.**

- x_2: “conservam nomes digitados isoladamente”. x_1: “o recibo pode conservar a matrícula pessoal”. Ambos discutem valores legíveis na máscara. `bin/sombra_regras_pessoais.py:21-48`
- A perda de formato do TXT já estava na fila de x_2 e reaparece em x_1. `bin/sombra_regras_pessoais.py:55-65`

**2. BLOQUEIO 1.**

- Sim. O código permanece cru no cadastro e nas tabelas de participantes mensal e rescisório, quando preenchidas. `app/colaboradores/models.py:312-315; app/folha/models.py:253,278; bin/sombra_mascara.py:60-77`
- O conteúdo do TXT mensal recebe a máscara antiga. `bin/sombra_regras_pessoais.py:31-35,129`
- O inventário não classifica `codigo_dominio` como campo pessoal. A regra conserva números curtos. O recibo repete um identificador já disponível na sombra. `bin/sombra_regras_pessoais.py:10-12,21,48,192-195`
- O corte fala de texto, inclusive palavras isoladas e siglas. D-3 ressalva expressamente números curtos, embora armazenados como strings. O código segue essa decisão. `bin/sombra_regras_pessoais.py:48`

**3. BLOQUEIO 2.**

- A sonda fornecida encontrou zero ocorrências no cadastro e no recibo. O código de integração da empresa ficou sem medição [nao verificado].
- A porta de criação e edição da integração aceita esses caracteres. A validação do TXT usa `isdigit()`. `app/folha/views.py:611-618,629-633; app/folha/export.py:331-333`
- Se entrassem, haveria perda do formato da linha na sombra, com o conteúdo convertido em código. `bin/sombra_regras_pessoais.py:59-64`

**4. SEGURA O POUSO? Nenhum dos dois achados justifica bloqueio confirmado.** [nao verificado]

- Dinheiro errado e competência exportada: não. A escrita ocorre na sombra. `bin/sombra_mascara_pessoal.py:11-16,41-64`
- Corrupção ou mistura silenciosa: não demonstrada. A linha rejeitada recebe marcador visível. `bin/sombra_regras_pessoais.py:63`
- Sem volta: não. O dump permite reconstruir a cópia. `bin/sombra.sh:327-361`
- Regressão da volta: não demonstrada. A máscara nova preserva as linhas ASCII e mascara integralmente os textos livres. `bin/sombra_regras_pessoais.py:38-65`
- Bug reproduzido pela porta real: [nao verificado]. A possibilidade de entrada está demonstrada no código.
- Entrega obrigatória: o caso central está atendido no código. A redução deve registrar expressamente as duas exceções. `CLAUDE.md:172-174; bin/sombra_regras_pessoais.py:38-65`

**5. IMPACTO.** Sonda fornecida, linhas do arquivo [nao verificado].

- Cadastro: 1.030 pessoas, 888 com código, 885 com código curto, zero com algarismos fora de ASCII.
- Bloqueio 1: zero pessoas e zero linhas de recibo.
- Bloqueio 2: zero pessoas e zero linhas nos universos medidos.
- Impacto na folha: zero minutos, nenhuma competência. Tempo de execução do instrumento [nao verificado].

**6. DECISÃO — (a).** O commit já representa a redução praticável. Registrar os dois pontos como saldo na lista de **ESCOPO-POR-BASE**, fatia da máscara pessoal. Numeração da fatia [nao verificado]. A alternativa (b) encerraria a fatia com aviso interno, deixando a permissividade anterior. `CLAUDE.md:172-174,270-281; app/docs/BACKLOG.md:2956`

`DECIDIDO PELA LEI ENTRADA-DE-OBRA (5): reduzir ao que cabe no teto | contestavel`. Aplica-se também “Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso”. `CLAUDE.md:250-253,277-281`. Contagem independente do diff [nao verificado], pois a cópia não contém metadados Git.

**7. PRIMEIRA CÓPIA NOVA.** Refazer pelo dump completo → máscara inicial → máscara pessoal → selo pessoal → conferir o caso de origem e as exceções registradas → ensaio e carimbo. `bin/sombra.sh:327-431,530-536; CLAUDE.md:46-49`

## 29/12 19:42 · sessao 73bc719187c2 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 18 | proximo: conferir as duas emendas faltantes e abrir os itens liberados | onde: CLAUDE.md:269

## DIVERGENCIA

1. **ENTRADA-DE-OBRA.** O aval declara “0 colabs, 0 min” e abre obra nova. A regra exige: “Abaixo de 10 colabs e sem dinheiro errado ja exportado [...] nao obra”. Menor correção: dispensar expressamente o item (2) por ser pedido de produto, como no precedente da Gestão de Campo. (x_1_aval.txt:3, CLAUDE.md:269, app/docs/CORTES.md:1450).
2. **Item (1).** “Com o dia na frente quando a foto nao for de hoje” contraria o FOLHA-FOTO-COM-DIA-2712-1005, que exige dia, mês, hora e ano quando diferente, além de manter o aviso vermelho. Esse corte ficou fora da EMENDA. Menor correção: acrescentá-lo à EMENDA, exclusivamente quanto à apresentação da data e do aviso na Folha. (app/docs/CORTES.md:2774).

## OBSERVACAO

**Entrada de obra**

1. (a) e (c) — É mudança de apresentação e navegação. Cadastro, decisão administrativa ou lista ao DP não entregam a experiência pedida. Os leitores e as portas principais já existem. (app/folha/views_gestao.py:295).
2. (b) O escopo preserva o cálculo. Os seis números fornecidos somam exatamente 336. O impacto financeiro efetivo permanece [nao verificado]. (x_1_aval.txt:3–4).
3. (d) A fatia 1 utiliza autoridades existentes. A fatia 2 depende da Resolver. Contas e setores preserva a resposta de `tem_acao` até a virada, permitindo consumir essa função. (app/docs/CORTES.md:2921, app/chamados/views_resolver.py:392).
4. (e) Tetos escritos. Fatia 1: 220/350 linhas. Fatia 2: 200/300. Uma volta cada. (x_1_aval.txt:20).

**Conferência dos itens**

5. (1) Fora da divergência apontada, levar o aviso inteiro ao title preserva a autoridade do frescor e atende à L7. (app/folha/retrato_folha.py:1677, app/docs/LEIS-UI.md:77).
6. (2) Retirar os atalhos está expressamente autorizado. Preservar rotas, leitores e endereço com filtro Dias. (app/folha/views_gestao.py:272, app/folha/views_retrato.py:239).
7. (3) A abertura já é estado de apresentação separado do recorte. Os zeros podem aparecer como informação sem botão, conforme L4. Usar `recortar` e `quadros_da_gestao`. (app/folha/views_gestao.py:69, app/folha/retrato_folha.py:1079, app/docs/LEIS-UI.md:39).
8. (4) O campo Situação cabe no filtro existente, preservando as situações e os recortes atuais. (app/folha/services/gestao_fechamento.py:19, app/docs/LEIS-UI.md:68).
9. (5) O PDF deve receber o recorte efetivo do bloco pela mesma autoridade. A rota já lê `_recorte_da_barra`. (app/folha/views_retrato.py:376).
10. (6) A cor e o peso estão expressamente emendados. Conferidos 26 arquivos que incluem o partial. Atualizar também o texto da L9 e o comentário do componente. (app/docs/LEIS-UI.md:95, app/templates/core/_btn_pdf.html:18, app/static/css/hasner-ponto.css:368).
11. (7) A exibição das versões anteriores está expressamente liberada. Histórico, download e PDF já exigem `ver_folha`. Gerar exige `editar_folha`. Manter ambas as travas. (app/folha/views.py:654,667,963, app/folha/views_gestao.py:263).
12. (7) Atenção ao limite de 200, à competência sem versão válida e às tentativas fora do limite. `e_vigente` e `invalidada_em` são informações distintas. Preservar o juiz e o nome canônico. (app/folha/services/exportacoes.py:13, app/folha/models.py:160,294, app/folha/export.py:590).
13. (8) Configurações exige `ver_configuracoes`, hoje equivalente a `gerir_usuarios`. Rubricas exige `editar_folha`. O Voltar e o botão devem consultar os direitos correspondentes. (app/core/views_config.py:35, app/colaboradores/mixins.py:333, app/folha/views.py:38).
14. (9) Reutilizar a gaveta é compatível com a lei. Preservar também a trava `ver_cadastro` do calendário e a janela da competência pela L-090. (app/chamados/views_resolver.py:435, app/colaboradores/views.py:36, app/docs/LEIS.md:125).
15. (10) Medição pela leitura real de casos da pessoa, no período correto, sem gravação. (app/chamados/views_resolver.py:406, CLAUDE.md:29).

**Plano da sessão e Proibido**

16. Plano 1 e 2 — Fechar o dossiê e o censo antes do construtor, incluindo cruzamento de arquivos com obras vivas. Tetos e mudança da skill pelo Codex estão corretos. (.claude/skills/fila-e-dossie/SKILL.md:33, CLAUDE.md:348).
17. Plano 3 — Rito correto. Exigir também selos de host na volta intermediária, pois toca `.claude/`, linha LEI-AKITA no commit, fotos especificadas e aviso de subida. (CLAUDE.md:62,151, x_1_aval.txt:23). [nao verificado]
18. Plano 4 a 8 — Ordem, medidas e registros compatíveis com o aval. Os pontos de contato com o Proibido são o contador de motivo, a eleição do TXT vigente, as travas de acesso, a gaveta e o espelho. Todos devem reutilizar suas fontes existentes. (x_1_aval.txt:19–22, CLAUDE.md:14).

## NAO VERIFICADO

- [nao verificado] Contas reais com `editar_folha` e sem `ver_configuracoes`.
- [nao verificado] Quantidades por empresa em produção, impacto efetivo, acervo de tentativas e quantidade de casos zero da fatia 2.
- [nao verificado] Registro local do aval atual, do corte UM-CAMINHO-V2 e estado dos comboios. Os anexos foram considerados.

## O QUE SEGURA O POUSO DA FATIA 1 [nao verificado]

- (1) Emenda da data e do aviso, title completo e ausência de retrato corretamente indicada. (app/docs/CORTES.md:2774).
- (2) Elementos retirados e portas antigas preservadas. (x_1_aval.txt:7).
- (3) Seis blocos, soma correta por empresa, abertura única, filtros, paginação e endereço antigo. (x_1_aval.txt:8).
- (4) Situação somente em colunas, pela leitura existente. (x_1_aval.txt:9).
- (5) PDF acompanha todo recorte efetivo e desaparece em colunas. (x_1_aval.txt:10).
- (6) Três formas do botão corretas nos 26 consumidores, incluindo submit e classe principal. (x_1_aval.txt:11).
- (7) Histórico atualizado após gerar, tentativas acessíveis, cópias fiéis, vigência e permissões preservadas. (x_1_aval.txt:12).
- (8) Rubricas e Voltar respeitam as duas permissões; medida das contas entregue. (x_1_aval.txt:13).
- **Geral:** teto, RED, defeitos plantados, verificador, caso de origem a 1920 e 1366 nas duas cascas, três fotos, inteira certificada, bateria e APROVA-DIFF da árvore que sobe. (x_1_aval.txt:20–23, CLAUDE.md:175,352).

## 29/12 19:38 · sessao 865366f8c1d6 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: devolver os achados ao responsável pelo corte | onde: bin/sombra_regras_pessoais.py:48,59

**1. Os bloqueios anteriores**

- Os logins e o motivo de correção passaram a ser mascarados integralmente. `bin/sombra_regras_pessoais.py:38-39,184-188`
- Em cada uma das três colunas textuais, `palavraficticia`, `QZX`, `123`, `ação` e `linha\noutra` viram códigos. Vazio e nulo permanecem. `bin/sombra_regras_pessoais.py:38-39`
- No recibo, esses mesmos textos viram códigos sob a chave `motivo`. Número curto fora dessa chave permanece. Vazio e nulo permanecem. `bin/sombra_regras_pessoais.py:41-52`
- **Bloqueio 1.** O recibo pode conservar a matrícula pessoal quando ela contém até seis dígitos. O escritor guarda esse identificador como texto em `foto.codigo_dominio`. A exceção destinada a números acaba preservando também identificadores pessoais. `app/folha/services/rescisao_veredito.py:79,93,125; bin/sombra_regras_pessoais.py:21,48`
- **Fila 1.** Uma chave JSON contendo nome continuaria legível e o selo aceitaria. D-3 manda preservar chaves. Ocorrência real desse caso [nao verificado]. `bin/sombra_regras_pessoais.py:43; bin/sombra_selo_pessoal.py:53`

**2. Chave única**

- Código de 34 caracteres, dentro dos limites de 450 e 150. SHA256 truncado em 128 bits reduz a possibilidade de colisão. A segunda aplicação conserva o código. `app/colaboradores/models.py:768-769; bin/sombra_regras_pessoais.py:24,38-39`
- **Fila 2.** A unicidade prática atende D-2. Existe colisão determinística caso uma reserva original já seja exatamente o código produzido para outra reserva. Existência desse par [nao verificado]. `bin/sombra_regras_pessoais.py:39`

**3. TXT da rescisão**

- A montagem normal produz registros 10 de 43 caracteres e registros 11 de 11 caracteres. A máscara conserva posições, valores e quebras de linha nesses formatos ASCII. `app/folha/export.py:38-49,269-275; bin/sombra_regras_pessoais.py:55-65`
- **Bloqueio 2.** O escritor aceita código de integração com dígitos Unicode. Por exemplo, `１` passa pelo preenchimento e pela validação com `isdigit()`, mas escapa de `[0-9]` na máscara. A linha inteira vira código de 34 caracteres, perdendo o formato. Ocorrência em produção [nao verificado]. `app/folha/views.py:611-618; app/folha/export.py:37-49,331-333; bin/sombra_regras_pessoais.py:59-63`
- **Fila 3.** Uma matrícula original começando por `99` permanece crua e passa no selo. É consequência expressa de D-4. A mesma matrícula gera o mesmo código entre arquivos, mas uma pessoa que trocar de matrícula poderá receber outro código. `bin/sombra_regras_pessoais.py:60-61; bin/sombra_selo_pessoal.py:53`

**4. Selo e primeira cópia**

- O selo recusa valores que ainda seriam alterados nas três colunas textuais, no recibo e no TXT. As exceções apontadas acima também passam pelo selo. `bin/sombra_selo_pessoal.py:49-55,95-98`
- O resultado no banco de ontem está [nao verificado]. Códigos curtos antigos serão recusados pelo selo novo. `bin/sombra_regras_pessoais.py:24,39`
- A sessão precisa refazer a cópia completa antes do ensaio. Remascarar o TXT antigo não recupera as linhas perdidas. O refazer executa máscara e selo em sequência. `bin/sombra.sh:391-402; app/folha/views_rescisao.py:165-168`

**5. Outros leitores**

- O acervo abre para os arquivos de formato preservado. A tradução recebe diretamente a pessoa, independentemente da matrícula mascarada. `app/folha/views_rescisao.py:165-168; app/folha/pdf_export.py:145-147`
- **Fila 4.** Comparação e repetição da emissão podem deixar de reconhecer o recibo anterior. A tela mostra códigos nos motivos, e a consulta de nomes reservados procura o valor original. `app/folha/services/rescisao_emissao.py:27-31,91; app/folha/services/rescisao_veredito.py:153-155; app/colaboradores/services/contas_setores.py:60,161-162; app/templates/folha/_rescisao_previa.html:20`
- O comparador mensal monta novas linhas. Os juízes de correção e transferência consultam outras colunas. Impacto efetivo no ensaio [nao verificado]. `app/folha/management/commands/simular_folha.py:134-155; app/folha/services/rescisao.py:52-63; app/colaboradores/services/estrutura.py:55-58`

**6. Inventário e teto**

- Pelo diff fornecido, as mesmas cinco colunas foram redistribuídas entre três regras novas. Nenhuma alteração de cobertura adicional identificada. O TXT mensal conserva sua regra. `bin/sombra_regras_pessoais.py:129,184-189`
- Contagem do x_1: 39 linhas acrescentadas nos três instrumentos, mais uma no inventário, e 60 no teste. Dentro do teto geral. `git diff --numstat` independente [nao verificado]. [nao verificado]

**7. Prova dos defeitos**

- R1 acusa regra permissiva. R2 acusa recibo permissivo e motivo numérico cru. R3 acusa TXT destruído e matrícula intacta. R4 acusa hash curto e falta de idempotência. `bin/tests/test_sombra_texto_todo.sh:18-57`
- Os sete resultados de mutação fornecidos são coerentes com essas verificações. `x_4_prova.txt:1-9`
- Faltam casos de matrícula original `99`, dígitos Unicode, identificador numérico no recibo e execução do selo propriamente dito. Os testes atuais não detectam os dois bloqueios desta leitura. `bin/tests/test_sombra_texto_todo.sh:18-57`

## 29/12 19:36 · sessao 0b7cacd33d42 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: registrar conferencia e abrir construtor | onde: CLAUDE.md:31 [nao verificado]

**DIVERGENCIA**

Nenhuma identificada. A volta adicional está expressamente autorizada em x_1_aval.txt:1, emendando app/docs/CORTES.md:3699.

**OBSERVACAO**

1. **Construção:** compatível com o aval. A cópia disponível já mostra as duas etapas comuns travando somente a pessoa. app/chamados/reconciliador.py:1703-1718.
2. **Rito:** correto. Os mutantes pertencem à única cadeia candidata à leitura final. Preservar o RED pelo motivo certo e o censo obrigatório de concorrência. CLAUDE.md:150-153,177-178 e app/docs/CORTES.md:955.
3. **Medida:** os limites de empate são definição técnica permitida. Devem ser fixados antes da execução. .claude/skills/paradas-e-avais/SKILL.md:40-41.
4. **Pouso:** compatível. A junção deve anteceder a certificação da árvore que sobe. A bateria pertence à árvore do comboio. app/docs/CORTES.md:3158.
5. **Fracasso:** encerrar sem pouso nem segunda volta, apresentando os números. CLAUDE.md:31 e x_1_aval.txt:1. [nao verificado]
6. **Fila:** manter as demais obras andando e respeitar o limite de espera de 30 minutos do comboio. CLAUDE.md:191 e .claude/skills/raias-e-pouso/SKILL.md:41-45.
7. **Limites:** compatíveis com as zonas protegidas e com a chave desligada. O consumidor roda a cada minuto. CLAUDE.md:122-125,193-196, app/docs/CORTES.md:3703 e app/config/crons.py:451.

**ALCANCE DO AVAL**

O plano respeita a autorização de uma volta, os tetos, a mesma medida e a condição de pouso. As duas etapas comuns são o alvo autorizado. x_1_aval.txt:1. [nao verificado]

**NAO VERIFICADO**

- Base 2a8a74a69, teste de concorrência citado, roteiro mede_iso4 e ordem atual dos comboios. A cópia disponível apresenta código anterior ao brief. app/chamados/reconciliador.py:1703-1718.
- Ordem Empresa → pessoa → pedido na base candidata e resultados anteriores das provas [nao verificado].

**O QUE SEGURA O POUSO** [nao verificado]

- Excesso de teto, alteração fora do escopo ou chave ligada. x_1_aval.txt:1 e app/docs/CORTES.md:3703.
- RED, mutantes, volta intermediária ou verificação com bloqueio. CLAUDE.md:22-23,150-153,166-178.
- Qualquer falha de batida, impasse ou limite de empate ultrapassado. x_1_aval.txt:1 e x_2_parada.md:3.
- Dinheiro errado, gravado de competência entregue alterado ou batida perdida. app/docs/CORTES.md:3699.
- Suite inteira sem certificação da árvore que pousa, leitura final reprovada ou B3 ainda armado. .claude/skills/suite-e-pistas/SKILL.md:46 e .claude/skills/paradas-e-avais/SKILL.md:20-31.
- Selos obrigatórios vermelhos ou merge sem deploy no mesmo ato. .claude/skills/suite-e-pistas/SKILL.md:23 e app/docs/LEIS.md:135.

## 29/12 19:35 · sessao 05e03f826a9f · PILHA-DA-BATIDA-RECALCULO-INLINE · sonda · origem=Code

RESUMO: achado | proximo: completar o anexo de processos e obter os pares de bloqueio | onde: x_4_processos.txt.txt:623

**1. A amostra vale?**

- A coleta terminou com rc=0, 1.199 de 1.200 leituras previstas (99,92%). Início às 18:50, fim às 19:10:03. (x_2_r.rc.txt:1)
- O anexo 3 tem 1.199 registros. Falta o segundo 18:55:17. (x_3_portas.txt.txt:317-318)
- O anexo 4 fornecido tem 622 linhas completas e uma cortada. Faltam 577 segundos no texto recebido. (x_4_processos.txt.txt:136-137,622-623)
- A coleta vale como amostra parcial para esta análise.

**2. Quantos segundos tiveram espera?**

- 41 segundos com o estado `espera`, somando 55 registros individuais de espera no trecho completo. (x_4_processos.txt.txt:1-622)
- Maior sequência observável: seis leituras consecutivas da `vigia_de_hora`. Duração total da espera [nao verificado]. (x_4_processos.txt.txt:617-622)

**3. Quem esperava, do maior para o menor?**

| Rotina ou atendimento | Registros de espera | Evidência |
|---|---:|---|
| vigia_de_hora | 29 | Anexo 4:8-58,610-622 |
| atende | 25 | Anexo 4:12-49,312-320,492-494,612-622 |
| processar_alertas_turno | 1 | Anexo 4:58 |

- Quem segurava cada processo e qual tela estava sendo atendida [nao verificado]. Os anexos 3 e 4 apresentam identificação e estado dos processos, sem os pares de bloqueio.

**4. Minutos terminados em 0 ou 5**

- 39 segundos com espera em 143 leituras completas (27,3%).
- Outros minutos: dois segundos com espera em 479 leituras completas (0,4%).
- Ambos os números são parciais. (x_4_processos.txt.txt:1-622)

**5. O que fica provado?**

- O empilhamento existe. Às 19:00:03 estavam presentes 19 processos de 15 rotinas. (x_3_portas.txt.txt:603)
- As esperas observadas concentram-se nos minutos de largada conjunta, reforçando o motivo para espalhar as rotinas. (x_4_processos.txt.txt:1-622)
- A causa específica dos bloqueios e o ganho efetivo para quem bate ponto permanecem [nao verificado].
- A comprovação do benefício continua sendo a conferência após 24 horas prevista no aval. (x_1_aval.txt:8)

## 29/12 18:38 · sessao 019c58436371 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit af7cbf9e257c27b41e032760ad8b818a6fe7fe94 | proximo: bateria de selos e leitura final opus com APROVA-DIFF | onde: app/templates/chamados/partials/_js_resolver.html:617

## 1. O bloqueio 1 fechou?

**Sim.** A conclusão incerta impede novas antecipações e o consumo de qualquer guarda até recarregar a página. `app/templates/chamados/partials/_js_resolver.html:320,387,617`

- Incerto em B, voltando para A. B será aberta por GET normal.
- Incerto em A, avançando para B. A guarda de B fica inutilizável.
- Coletivo incerto. O impedimento aberto no início permanece após a conclusão.
- Outra gravação em curso. Sua conclusão certa não elimina o impedimento do incerto.

Os quatro caminhos estão cobertos pela mesma condição. `app/templates/chamados/partials/_js_resolver.html:387-397,607-629`

Trocar filtro ou atualizar a lista descarta a guarda e conserva o impedimento. `app/templates/chamados/partials/_js_resolver.html:134,180,230`

## 2. Comportamento sem incerto

Preservado. O contador sobe uma vez por coletivo e desce uma vez na conclusão certa. Cada conclusão está ligada à respectiva gravação, inclusive na troca via XHR. Não encontrei caminho que produza saldo negativo ou preso. `app/templates/chamados/partials/_js_resolver.html:604-621,674-689,856-861`

A espera pela lista continua dependendo de `gravando`, com os mesmos disparos e conferências de revisão. `app/templates/chamados/partials/_js_resolver.html:148-171,618-634`

## 3. Depois do incerto

Avançar, abrir pela lista e gravar continuam disponíveis pelas portas habituais. O avanço usa GET normal. `app/templates/chamados/partials/_js_resolver.html:353-397,663-689,756-762`

## 4. Testes [nao verificado]

Sim. A retenção espera a resposta do servidor antes de simular a perda. Os testes conferem estados no banco, quantidade de POSTs e, no individual, notas gravadas. `app/core/tests/test_smoke_resolver_lista.py:28-38`, `app/chamados/tests/test_resolver_decide.py:73-74`, `app/core/tests/test_smoke_resolver_proxima_guardada.py:35-40,99,126`

As conferências anteriores foram preservadas, ajustando a contagem para admitir o GET antecipado. `app/core/tests/test_smoke_resolver.py:380-393`, `app/core/tests/test_smoke_resolver_lista.py:347-365`, `app/core/tests/test_smoke_resolver_portas.py:1019-1043`

Correspondência dos defeitos informados em x_4:

- c1, c6, c10 — aproveitamento, retirada local e calendário. `app/core/tests/test_smoke_resolver_proxima_guardada.py:60-73`
- c2, c3, c9, c11 — marca, pedido antigo, fechamento e filtro. `app/core/tests/test_smoke_resolver_proxima_guardada.py:143-172`
- c7, c8 — prazo e limite de buscas. `app/core/tests/test_smoke_resolver_proxima_guardada.py:151-171`
- c4, c5, p1, p2 — gravações individuais e coletivas, certas e incertas. `app/core/tests/test_smoke_resolver_proxima_guardada.py:75-126`
- p3 — fecha a antiga fila 2. O modo `invalidacao` conserva a guarda anterior durante a gravação e exige um GET novo antes de liberar a releitura retida. `app/core/tests/test_smoke_resolver_proxima_guardada.py:82-98`

X_4 informa todos os mutantes detectados pelo motivo esperado. Alterações literais dos mutantes e mensagens das falhas [nao verificado].

## 5. Sobras e teto

Sem sobras identificadas. `app/templates/chamados/partials/_js_resolver.html:22,318-346,387,608-617`

Pelo patch x_5, produto **70/70** (60 adições e 10 exclusões) e testes **180/180** (178 adições e 2 exclusões). O `git diff --numstat` falhou por ausência dos metadados Git. Conferência independente do teto e do HEAD [nao verificado]. [nao verificado]

- **Fila 1:** relógio atrasado, já registrado. `app/templates/chamados/partials/_js_resolver.html:316`
- **Fila 2:** restante da antiga fila 3. Falta prova dedicada de consumo com diferença não nula e de antecipação sob incerto anterior ao commit. `app/core/tests/test_smoke_resolver_proxima_guardada.py:53-126`
- **Fila 3:** o vizinho vermelho informado em x_4 precisa de esclarecimento. Causa e vínculo com esta peça [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:2017`

A única falha da suíte informada em x_9 foi atribuída à documentação. Conforme o dado fornecido, fica fora dos bloqueios desta peça. `app/core/tests/test_crons_na_documentacao.py:87`

## 29/12 18:25 · sessao ea26cb7bea56 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | proximo: Code certificar R1 a R7 e mutantes | onde: app/chamados/services/resolver_lavrado.py:132

Cura aplicada na cópia. O Meu dia reutiliza a reconciliação da Resolver e relê somente as pessoas atingidas no recorte autorizado. `app/chamados/services/resolver_lavrado.py:32-52,132-138`

### Teto conferido

| Arquivo | Entradas | Saídas |
|---|---:|---:|
| `resolver_lavrado.py` | 19 | 6 |
| `lista_resolver_lavrada.py` | 3 | 3 |
| `test_gestao_campo.py` | 100 | 1 |
| **Produto** | **22/60** | |
| **Teste** | **100/100** | | [nao verificado]

Contagem medida pelo `git diff --numstat` solicitado. `git diff --check` passou. [nao verificado]

### Asserção trocada

- Antes, `self.assertEqual(medir(False)[0], vivos)`.
- Depois, igualdade dos casos, nenhuma chamada à fila viva, uma chamada à fonte com a pessoa avisada, igualdade da fotografia e ausência de escritas. `app/core/tests/test_gestao_campo.py:647-656`

### REDs preparados

| RED | Motivo previsto da falha na base | Local |
|---|---|---|
| R1 | Aviso dispara leitura viva mesmo sendo interno do titular. | `test_gestao_campo.py:734` |
| R2 | A página inteira é relida. | `test_gestao_campo.py:739` |
| R3 | Aviso externo dispara leitura viva. | `test_gestao_campo.py:745` |
| R4 | Vínculo cruzado não é reconciliado pelo alcance. | `test_gestao_campo.py:751` |
| R5 | Após retirar o aviso impeditivo, o aviso pendente restante ainda dispara leitura viva. | `test_gestao_campo.py:764-769` |
| R6 | A fonte seletiva não é utilizada. Com a cura, compara-se o custo de 1 e 20 pessoas. | `test_gestao_campo.py:682-694` |
| R7 | A releitura seletiva com resposta restrita não ocorre. | `test_gestao_campo.py:756` |

### Oito mutantes para o Code plantar

Trechos literais conferidos nos respectivos arquivos. Mortes previstas [nao verificado].

| Mutante | Trecho literal | Troca | RED |
|---|---|---|---|
| M1 — D-2 | `avisos = avisos.exclude(Q(chamado_id__in=internos.values('pk')) \| Q(pergunta_id__in=perguntas.values('pk')))` | `avisos = avisos.all()` | R1 |
| M2 — D-3 | `alcance.intersection_update(pessoas)` | `alcance.intersection_update(alcance)` | R3 |
| M3 — D-4 | `lidas=lidas, reler_alcance=reler_alcance, universo=universo)` | `lidas=lidas, reler_alcance=reler_alcance, universo=None)` | R2 |
| M4 — restrição da resposta | `casos = resolver.com_resposta(casos, agora=agora, lidas=lidas, restrito=universo is not None)` | `casos = resolver.com_resposta(casos, agora=agora, lidas=lidas, restrito=False)` | R7 |
| M5 — leitura viva restaurada | `linhas = _reconciliar(linhas, list(avisos), agora, universo=universo, pessoas=equipe)` | `linhas = _reconciliar(linhas, list(avisos), agora) if universo is None else (None if avisos.exists() else linhas)` | R2 |
| M6 — alcance vinculado perdido | `alcance = set().union(*alcances.values())` | `alcance = avisadas` | R4 |
| M7 — falha ignorada | `a.aviso_estado == 'falha' or a.colaborador_id is None` | `a.colaborador_id is None` | R5 |
| M8 — consulta por pessoa | `universo = universo.filter(colaborador_id__in=alcance)` | Inserir as duas linhas abaixo antes do trecho. | R6 |

Localização dos mutantes em `app/chamados/services/resolver_lavrado.py:33,44,46,49,136,138` e `app/chamados/services/lista_resolver_lavrada.py:146,153`.

M8:

```python
for pk in alcance:
    Colaborador.objects.filter(pk=pk).exists()
```

**LEI-AKITA:** origem=app/chamados/services/resolver_lavrado.py:32, testemunha=chamados.services.lista_resolver_lavrada:93, RED=R1 a R7, quem-mais-le=Resolver, juizes novos=0, padrao=Single Source of Truth

Certificação da suíte, dos REDs, dos mutantes e do tempo de resposta [nao verificado]. [nao verificado]

## 29/12 18:18 · sessao 7f568a2440d5 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: registrar a conferencia e abrir o construtor | onde: CLAUDE.md:239 [nao verificado]

**DIVERGENCIA**

Nenhuma encontrada. A volta adicional está expressamente autorizada no anexo x_1_aval.txt:1.

**CONFERENCIA DOS SETE ITENS**

1. Conforme. D-2 limita a exceção ao chamado interno do titular. D-3 e D-4 preservam a fonte comum. CLAUDE.md:14-15; app/chamados/services/janela_colab.py:30-54.
2. Conforme. A volta do meio antecede o verificador e a suíte inteira. CLAUDE.md:150-154. [nao verificado]
3. Conforme. Cem pessoas, doze aberturas por mediana e limite de 2 s atendem ao corte. app/docs/CORTES.md:3535.
4. Conforme. Suíte inteira antes da leitura final, seguida do pouso certificado. .claude/skills/cura-e-selos/SKILL.md:50-54; app/docs/LEIS.md:135.
5. Conforme. A volta única e o retorno à versão anterior estão autorizados. Os demais portões permanecem obrigatórios. x_1_aval.txt:1; CLAUDE.md:175-177.
6. Conforme. As demais obras seguem, respeitada a junção do leitor compartilhado. app/docs/CORTES.md:3537; CLAUDE.md:191.
7. Conforme. Preserva sigilo, acesso, escritores e relógio. app/docs/CORTES.md:3533-3540,3576,3593.

**OBSERVACAO**

- D-2 deve distinguir aviso em estado de falha da falha registrada na auditoria, cuja proteção permanece pela D-6. app/chamados/services/lista_resolver_lavrada.py:348-354.
- Executar os defeitos plantados uma única vez na cadeia final. app/docs/CORTES.md:955.
- Permanecem as provas nas duas cascas e no aplicativo a 375 px, e o caminho para testar no AVISO. app/docs/CORTES.md:3539-3541.

**NAO VERIFICADO**

- A cópia ainda contém o protótipo. As assinaturas com `universo`, os testes novos e o corte anterior do titular não puderam ser conferidos. app/core/views_gestao_campo.py:13-19; app/chamados/services/resolver_lavrado.py:104.
- Máximo simultâneo de 66 pessoas em 28 dias, resultados da nova medida e estado dos comboios. [nao verificado]

**O QUE SEGURA O POUSO** [nao verificado]

- Teto da volta, RED pelo motivo certo e defeitos plantados comprovados. x_1_aval.txt:1; CLAUDE.md:21-22.
- Volta do meio verde e verificador independente sem bloqueio. CLAUDE.md:150-153. [nao verificado]
- Acesso indevido, vazamento, gravação indevida, número errado ou página que cai. app/docs/CORTES.md:3536.
- Mediana até 2 s para a versão nova ou retorno à anterior conforme o aval. app/docs/CORTES.md:3535; x_1_aval.txt:1.
- Suíte certificada da árvore que sobe, leitura final, APROVA-DIFF e bateria verde. app/docs/CORTES.md:3539.
- Merge e deploy no mesmo ato. app/docs/LEIS.md:135.

## 29/12 18:15 · sessao b2bd31811366 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 5 | proximo: corrigir o pedido e reconferir | onde: CLAUDE.md:150

**DIVERGENCIA**

- Item 1 — O aval diz «aviso de chamado interno sobre o próprio supervisor». A D-2 exclui também avisos de chamados comuns, ampliando o escopo literal. Correção: restringir a exclusão aos avisos de internos do titular. CLAUDE.md:30, app/docs/CORTES.md:3530-3533.
- Item 2 — O plano chama a suíte inteira de volta do meio. A regra exige `bin/volta_intermediaria.sh` antes do verificador e da inteira. Correção: separar essas três etapas na ordem prescrita. CLAUDE.md:150-154.

**OBSERVACAO**

- Item 1 — O novo teto e a volta única estão autorizados pelo aval fornecido. Reutilizar `_reconciliar` e `_alcances` respeita a fonte única. x_1_aval.txt:1, CLAUDE.md:11-14.
- Item 3 — Medida compatível. São obrigatórias pelo menos dez aberturas para a mediana, com o resultado no AVISO. app/docs/CORTES.md:3535.
- Item 4 — O APROVA-DIFF é obrigatório nesta obra por determinação expressa do corte anterior. app/docs/CORTES.md:3539.
- Item 5 — A saída pela opção (a) está autorizada, mantendo os demais portões de pouso e o registro da demora. x_1_aval.txt:1, CLAUDE.md:166-176. [nao verificado]
- Itens 6 e 7 — A fila independente segue. Permanecem o sigilo, a conta de campo ativa, o escritor e o relógio de dez minutos. app/docs/CORTES.md:3537,3576,3593.

**NAO VERIFICADO**

- A cópia ainda contém o protótipo da tela e a assinatura anterior do leitor. O código específico de Meu dia descrito no pedido está [nao verificado]. app/core/views_gestao_campo.py:5-16, app/chamados/services/resolver_lavrado.py:104.
- Resultados das novas medidas, estado dos comboios, commits das peças e recibos de conferência [nao verificado]. [nao verificado]

**O QUE SEGURA O POUSO** [nao verificado]

1. Conferência verde registrada antes do construtor, teto 60/100 e volta única. CLAUDE.md:239-241, x_1_aval.txt:1. [nao verificado]
2. RED pelo motivo certo, GREEN, defeitos plantados e volta intermediária verde. .claude/skills/codex-e-agentes/SKILL.md:22-23, CLAUDE.md:150-154.
3. Verificador independente, sem bloqueios. .claude/skills/cura-e-selos/SKILL.md:38-54.
4. Medida na sombra dentro da condição autorizada. app/docs/CORTES.md:3535, x_1_aval.txt:1.
5. Sigilo, recorte, ausência de escrita, números corretos e página funcionando nas duas cascas e aplicativo em 375 px. app/docs/CORTES.md:3536-3539.
6. Conta de campo no ar e junção sobre a Resolver, conforme a dependência. app/docs/CORTES.md:3537,3576.
7. Inteira certificada, bateria, opus final com APROVA-DIFF, LEI-AKITA no commit e merge seguido imediatamente de deploy. app/docs/CORTES.md:3539, CLAUDE.md:60-63, .claude/skills/raias-e-pouso/SKILL.md:41-48.
8. AVISO com tempo medido e caminho para testar no aparelho. app/docs/CORTES.md:3541.

## 29/12 18:13 · sessao 54f452d0bdd0 · GESTAO-DE-CAMPO-CELULAR · sonda · origem=Code

RESUMO: achado | maior por equipe [nao verificado] | proximo: corrigir EQUIPE_10MIN vazia | onde: s_carga.py:[nao verificado]

**1. Resultado da sonda**

- Por equipe: máximo, p95 e p99 [nao verificado]. A sonda retornou apenas uma equipe de tamanho 1 e nenhuma janela por equipe.
- Casa inteira: máximo **66 pessoas**, p95 = 5, p99 = 12, em 310 janelas. Dado raspado.
- Avisos reais: 18 registros, atingindo uma pessoa numa única janela. Dado raspado.
- Ficaram 989 atos sem pessoa identificada. Lotes podem esconder várias pessoas, e gravações automáticas podem inflar a estimativa. Dado raspado, impacto [nao verificado].
- Mudanças de equipe durante os 28 dias: impacto [nao verificado].

**2. Uma decisão pode avisar várias pessoas?**

- Sim. Trocar ou desfazer plantões avisa todos os envolvidos. `app/chamados/signals.py:482`
- Alterar a folga fixa de uma escala avisa todos os colaboradores vinculados ao modelo. `app/chamados/services/limbo_folgas.py:125`

**3. Carga para medir a tela**

- Usar provisoriamente **66 pessoas com aviso pendente**, limitado ao tamanho da equipe, por ser o maior pico observado na casa inteira. Pico real por equipe [nao verificado].
- A rotina roda a cada dez minutos e confirma os avisos após reconstrução bem-sucedida. Atrasos podem acumular pendências. `app/config/crons.py:431`, `app/chamados/services/lista_resolver_lavrada.py:472`

## 29/12 17:53 · sessao 6143b7b7f671 · GESTAO-DE-CAMPO-CELULAR · sonda · origem=Code

RESUMO: achado | 0,9% das 08 as 18 | espera mediana 322,6 s | proximo: reconciliar apenas o alcance no Meu dia | onde: app/chamados/services/resolver_lavrado.py:30-45

**1. Cobertura e espera**

| Dia | 06–22 | 08–18 | Avisos |
|---|---:|---:|---:|
| 29/12 | 0,9% | 0,9% | 18 |

Todos confirmados, nenhum sem pessoa. Primeiro aviso às 08:08. (Sonda `s_avisos.py`, dado raspado fornecido.)

- Mediana de espera: **322,6 s**.
- P95: 332,2 s.
- Pior: 332,2 s.

Outros dias e cobertura integral das janelas [nao verificado].

**2. Quem confirma**

O comando automático `reconstruir_lista_resolver --apply`, programado de dez em dez minutos, nos minutos 04, 14, 24, 34, 44 e 54 de cada hora. `app/config/crons.py:429-432`

A confirmação ocorre após publicar a fotografia integral. `app/chamados/services/lista_resolver_lavrada.py:471-479`

**3. Aberturas lentas**

Estimativa de **0,9% das aberturas a 5,3 s por causa dos avisos**, supondo aberturas uniformemente distribuídas e as demais condições de leitura satisfeitas. `app/chamados/services/resolver_lavrado.py:114-136` (commit do anexo).

A sonda mede tempo com aviso pendente. A frequência real das aberturas, a representatividade do dia e a incidência de outras causas de leitura ao vivo estão [nao verificado].

**4. Reconciliação por equipe**

Sim. A Resolver já dispõe das peças necessárias.

- Calcular o alcance completo dos avisos, incluindo vínculos entre chamados e perguntas. `app/chamados/services/lista_resolver_lavrada.py:93-135`
- Reaproveitar as linhas gravadas das pessoas não atingidas e recalcular as atingidas. `app/chamados/services/resolver_lavrado.py:30-45`
- Aplicar o universo autorizado do supervisor antes de entregar os casos, preservando o sigilo e a leitura atual da Resolver. `app/core/views_gestao_campo.py:78-83` (anexo).
- Preservar a leitura ao vivo quando a reconciliação for insegura. `app/chamados/services/resolver_lavrado.py:31-33`

**Tamanho estimado:** uma fatia de 30–60 linhas de produto e 50–100 linhas de testes, sem migration. Cumprimento do teto de 2 s após a mudança [nao verificado]. [nao verificado]

## 29/12 17:51 · sessao 2c00ed291c48 · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | mesma classe sim | segura o pouso nao | proximo: decidir pelo encerramento da fatia | onde: app/chamados/services/resolver_lavrado.py:124

### 1. Mesma classe? Sim.

- Leitura anterior — “Meu dia ainda revela informação pela contagem de casos.” `x_2_leitura_anterior.md:3`
- Leitura nova — “Aviso de chamado interno ainda pode alterar a tela do titular.” `x_1_leitura_nova.md:3`

A classe é a interferência indireta do chamado interno na tela. A consequência concreta mudou. O LACO por classe se aplica. `CLAUDE.md:222-226`

### 2. O fato

O chamado aberto pela equipe já existe antes do aviso. A abertura pelo aplicativo não gera aviso da Resolver. `app/api/views.py:2133-2147`, `app/chamados/services/lista_resolver_lavrada.py:310-323`

A transição do interno gera um aviso. Qualquer aviso pendente ou falho faz Meu dia abandonar a fotografia e ler ao vivo. `app/chamados/signals.py:440-449`, `app/chamados/services/resolver_lavrado.py:124-127`, `app/core/views_gestao_campo.py:79-83`

- **(i) Conteúdo do interno:** no caminho do B1, nenhum fato do chamado interno chega à página. Os chamados próprios estão excluídos do universo nas duas leituras. `app/core/views_gestao_campo.py:79-83`
- **(ii) Atualidade:** aparece um Pedido da equipe que já existia. A contagem passa a refletir essa leitura mais recente. `app/core/views_gestao_campo.py:93-107`, `app/templates/core/_gestao_campo_meu_dia.html:26-29`

O titular consegue perceber uma atualização. Atribuí-la ao próprio chamado é impossível apenas por essa observação, pois qualquer aviso produz o mesmo efeito. `app/chamados/services/resolver_lavrado.py:124-127`

### 3. O corte proíbe?

A frase pertinente é “o titular ver chamado interno dele”. `app/docs/CORTES.md:3533`

A letra do corte protege o conteúdo, as listas e os números relativos ao interno. O efeito de atualização global descrito pelo B1 fica fora dessa proibição literal. `app/docs/CORTES.md:3530-3533`

### 4. Segura o pouso pelo PRINCIPIO? Não, por este achado. [nao verificado]

Nenhuma das hipóteses foi demonstrada pelo B1. A mudança ocorre na atualidade da leitura, sem gravação ou alteração de folha. Regressão introduzida pela volta e reprodução executada permanecem [nao verificado]. `CLAUDE.md:166-172`, `app/core/views_gestao_campo.py:79-83,109-120`

Na Resolver também existe atualização provocada por avisos. Entretanto, seu caminho normal reconcilia somente as pessoas alcançadas pelo aviso. Meu dia força a leitura viva integral do seu recorte. `app/chamados/views_resolver.py:324-329`, `app/chamados/services/resolver_lavrado.py:30-45,124-127`

A existência desse efeito na Resolver atualmente em produção é [nao verificado].

### 5. Impacto

- **B1 anterior:** 71 chamados em 67 pessoas, zero supervisores atingidos pela pergunta escondida. `x_5_medida.txt:3-5`
- **B1 atual:** um supervisor no universo medido. Quantos efetivamente experimentaram a atualização pelo aviso interno [nao verificado]. `x_5_medida.txt:3`
- **Minutos alterados:** zero em qualquer competência, pela natureza de leitura da tela. `app/docs/CORTES.md:3526`, `app/core/views_gestao_campo.py:109-120`

A redução prevista abaixo de dez pessoas, sem dinheiro exportado errado, é lista ao DP ou aviso simples. `CLAUDE.md:250-253`

### 6. Saídas

| Saída | Linhas de produto | Risco |
|---|---:|---|
| **(a) Subir como está** | 0 | Atualização global permanece. A leitura viva medida em 5,3 s excede o limite. `x_7_fatos.txt:3` |
| **(b) Reduzir Meu dia às informações operacionais**, deixando os casos em Pessoa | Estimativa de 4 inserções e 45 remoções | Perde a fila consolidada, mas elimina a consulta responsável pela leitura de 5,3 s. Tempo resultante [nao verificado]. `app/core/views_gestao_campo.py:62-107`, `app/templates/core/_gestao_campo_meu_dia.html:23-31` |
| **(c) Encerrar sem subir**, usando Pessoa | 0 | Perde a terceira tela. Os casos continuam disponíveis individualmente. `app/core/views_gestao_campo.py:220-246` |

A opção **(b)** preserva o leitor da Resolver. Exige aprovação da redução de escopo e nova medida de tempo. `app/docs/CORTES.md:3532-3533`

**Recomendo (c).** O teto está esgotado, existe uma saída pela tela Pessoa e o comboio independente já foi remontado. A lei viva favorece o encerramento nessas condições. O aval determina devolver a decisão ao seu autor. `CLAUDE.md:270-281`, `x_7_fatos.txt:4-5`, `x_6_conferencia_do_aval.md:14`

Identidade Git da cópia [nao verificado]. Nenhuma suíte executada ou arquivo alterado. [nao verificado]

## 29/12 17:43 · sessao 44fe2541d46a · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 2e4ffe908c6d7b9f6c49bcb1b988f4a94c17c230 | proximo: corrigir o efeito do aviso interno sobre Meu dia | onde: app/chamados/services/resolver_lavrado.py:124

**B1 — Aviso de chamado interno ainda pode alterar a tela do titular.**

- Qualquer aviso pendente força a leitura viva, independentemente do colaborador envolvido. `app/chamados/services/resolver_lavrado.py:114-136`.
- Reprodução prevista: com fotografia válida e pelo menos um caso da equipe, um subordinado abre novo Pedido por `/api/chamados/abrir/`. Essa porta não emite aviso da Resolver. O titular abre Meu dia e ainda recebe a fotografia anterior. `app/api/views.py:2133-2149`, `app/chamados/services/lista_resolver_lavrada.py:310-323`.
- Antes da próxima fotografia, o DP passa um chamado interno do titular para `em_analise` pela porta `chamados:resolver_decidir`. O aviso produzido força a leitura viva. O novo Pedido da equipe aparece e aumenta a contagem, embora a equipe permaneça idêntica entre as duas consultas. `app/chamados/services/fio.py:1153-1166`, `app/chamados/signals.py:440-449`, `app/core/views_gestao_campo.py:79-83`.
- Teste que falharia: ampliar `test_Meu_dia_R15_R19_fotografia_e_lote` com esse intervalo e comparar as páginas antes e depois do ato interno. O teste atual mantém a fotografia sincronizada ao conferir o aviso. `app/core/tests/test_gestao_campo.py:638-648`. Reprodução executada [nao verificado].

**Demais conferências**

1. O bloqueio direto de x_4 fechou. Todos os chamados do titular saem do universo antes da seleção por folha paga, nas duas leituras. `app/core/views_gestao_campo.py:79-83`.
2. Busca, presença e batidas usam cadastro e fatos operacionais. HE fica fora da fila. Números e frase de tela vazia derivam dos casos retornados. `app/core/views_gestao_campo.py:63-75,107`, `app/chamados/services/resolver.py:162`, `app/templates/core/_gestao_campo_meu_dia.html:23-31`.
3. A costura de pergunta para chamado de outro colaborador é recusada na porta de produção. Vínculos cruzados legados [nao verificado]. `app/chamados/services/fio.py:1333-1338,2265-2281`.
4. O Pedido próprio permanece em Pessoa, inclusive com conferência explícita na fixture. `app/core/views_gestao_campo.py:220,246`, `app/core/tests/test_gestao_campo.py:408-416`.
5. Para a equipe, permanecem o universo autorizado, o cálculo de dono, motivo, data, ordem e números. A expressão da data é a mesma do ramo anterior da equipe. `app/core/views_gestao_campo.py:79-107`.
6. O teste novo cruza efetivamente o corte de 20 para 21/12, confere `folha_paga` na fotografia, distingue os dois leitores e compara o HTML inteiro. `app/core/tests/test_gestao_campo.py:576-590`, `app/ponto/janelas.py:36-45`.
7. As conferências de dono, motivo, resposta, números, integridade e consultas permanecem. O limite que deixou m23 passar foi apertado. `app/core/tests/test_gestao_campo.py:557-574,621-634,664-671`.
8. As provas fornecidas registram os dez defeitos capturados após o ajuste. A asserção exata de cada falha não consta do relato [nao verificado]. `x_3_provas.txt:1-15`.
9. O patch fornecido respeita o aval quanto aos arquivos alterados. Identidade Git da cópia e ausência de outras alterações [nao verificado].

**Fila nova (1)**

- Testes Gestão de Campo — acrescentar conferência positiva da mudança de data de um Pedido da equipe e da ordem esperada dos casos. `app/core/tests/test_gestao_campo.py:571-590,638-640`.

Não executei suíte nem reprodução. A ocorrência do B1 em produção permanece [nao verificado]. [nao verificado]

## 29/12 17:42 · sessao ec44d32830b1 · UI-RESCISAO-V2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suíte | onde: app/folha/tests/test_rescisao_ato_unico.py:86

**Construção entregue na cópia.** A gaveta chama o mesmo executor do cadastro, com reconferência das permissões sob a trava e retorno à posição atualizada (`app/folha/views_rescisao.py:196`, `app/colaboradores/services/desligamento.py:165`).

### Teto

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 134 | 140 |
| Testes | 317 | 320 | [nao verificado]

Contagem por `git diff --numstat` contra a base, acrescida dos dois arquivos novos. `git diff --check` passou. [nao verificado]

### Mutantes para o RED-CERTO

Todos pendentes de execução [nao verificado]. As referências aos testes abaixo são de `app/folha/tests/test_rescisao_ato_unico.py`.

| RED | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|
| R1 | Trocar o predicado por `pode_desligar=colaborador.situacao == 'ativo'` (`app/folha/views_rescisao.py:176`). | Linha 86 |
| R1 | Remover `as desligar_url` da resolução da rota (`app/templates/folha/_rescisao_posicao.html:102`). | Linha 86 |
| R2 | Substituir a chamada ao executor na gaveta por `ok, mensagem = True, 'Desligamento efetuado. Acesso bloqueado.'` (`app/folha/views_rescisao.py:214`). | Linhas 126 e 144 |
| R3 | Trocar a condição de data obrigatória por `if False:` (`app/folha/views_rescisao.py:211`). | Linha 153 |
| R3 | Suprimir, individualmente, as recusas `if _dd > hoje + timedelta(days=TETO_AVISO_DIAS):` e `if not motivo:` (`app/colaboradores/services/desligamento.py:85`, `:92`). | Linha 153 |
| R3 | Trocar `return False, str(recusa)` por `raise` na conta protegida (`app/colaboradores/services/desligamento.py:216`). | Linha 153 |
| R3 | Trocar o retorno final por `return posicao`, suprimindo o registro da recusa (`app/folha/views_rescisao.py:222`). | Linha 153 |
| R4 | Suprimir individualmente `ver_folha`, o recorte de visibilidade e as conferências de `editar_cadastro` (`app/folha/views_rescisao.py:185`, `:187`, `:202`, `:209`). | Linha 167 |
| R4 | Suprimir `ator = conferir_acesso(dono)` e a condição que o envolve (`app/colaboradores/services/desligamento.py:165`). | Linha 167 |
| R4 | Remover `@require_POST` ou tornar a rota isenta de CSRF (`app/folha/views_rescisao.py:195`). | Linha 187 |
| R5 | Suprimir a recusa `if esta_desligado(colaborador):` (`app/colaboradores/services/desligamento.py:63`). | Linha 195 |
| R5 | Suprimir a guarda do agendamento idêntico. Em outro mutante, substituí-la por `if colaborador.data_demissao: return` (`app/colaboradores/services/desligamento.py:234`). | Linha 195 |
| R6 | Suprimir a condição `if(ok)` antes de `f.submit()` ou de `e.detail.issueRequest(true)` (`app/templates/core/_dialogo.html:249`, `:276`). | Linha 211 |
| R6 | Retirar o nome da composição do aviso ou suprimir as verificações `isConnected` da caixa (`app/templates/core/_dialogo.html:229`, `:184`). | Linha 211 |
| R6 | Retirar `hx-disabled-elt="#btn-desligar"` (`app/templates/colaboradores/_desligar_form.html:5`). | Linha 211 |
| R7 | Fixar `pessoa.sem_txt = True`, suprimir `por_pessoa[pk].sem_txt = False` ou inserir `pessoa.empresa.refresh_from_db()` no laço (`app/folha/services/rescisao.py:57`, `:63`). | Linha 268 |
| R7 | Suprimir `participante.substituido_por_id is None` do predicado compartilhado (`app/folha/services/rescisao_veredito.py:113`). | Linha 268 |
| R8 | Fixar `edita_cadastro=True` ou `edita=True`. Em outro mutante, remover `edita_cadastro and` do link da empresa (`app/folha/views_rescisao.py:157`, `:175`, `app/templates/folha/_rescisao_previa.html:31`). | Linha 298 |

**Certificação pendente:** REDs, mutantes, navegador, suíte inteira e APROVA-DIFF [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/views_rescisao.py:196, testemunha=executar_desligamento, RED=R1 a R8, quem-mais-le=2, juizes novos=0, padrao=Single Source of Truth.

**AVISO AO RONALD:** O DP poderá informar a data e o motivo, confirmar o desligamento e acompanhar a prévia e o TXT na própria gaveta (`app/templates/colaboradores/_desligar_form.html:2`, `app/folha/views_rescisao.py:221`).

## 29/12 17:34 · sessao 7513a22de76e · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: RED, mutantes, suíte e verificação final | onde: app/templates/chamados/partials/_js_resolver.html:617

**Cura gravada na cópia.** O resultado incerto passa a impedir a antecipação até o recarregamento da página.

Teto conferido por `git diff --numstat bc19cb4f2 -- app`.

| Peça | Total | Teto |
|---|---:|---:|
| Produto | 70 | 70 |
| Testes | 180 | 180 | [nao verificado]

### RED e defeitos a plantar

- **R1 — Individual incerto.** Em `:617`, substituir por `impedimentos += (aviso.incerto && coletivo ? 1 : 0) - (coletivo ? 1 : 0);`. Derruba `test_gravacao_retida_da_guardada`, modo `rede`, em `app/core/tests/test_smoke_resolver_proxima_guardada.py:94`.
- **R2 — Coletivo incerto.** Em `:617`, substituir por `impedimentos += (aviso.incerto && !coletivo ? 1 : 0) - (coletivo ? 1 : 0);`. Derruba `test_coletivo_durante_fotografia_retida`, modo `rede`, em `app/core/tests/test_smoke_resolver_proxima_guardada.py:122`.
- **Invalidação individual.** Em `:629`, substituir por `if (coletivo) descartarGuardada();`. Derruba `test_gravacao_retida_da_guardada`, modo `invalidacao`, em `app/core/tests/test_smoke_resolver_proxima_guardada.py:97`.

### Conferências reorganizadas

- Filtro, fechamento, fotografia, marca, falhas, prazo e limite de buscas reunidos em subtestes no mesmo percurso (`app/core/tests/test_smoke_resolver_proxima_guardada.py:128`).
- Conferência dos calendários reunida na verificação de contagens por rota (`app/core/tests/test_smoke_resolver_proxima_guardada.py:40`).
- Estado final no banco conferido pelo código dos dois percursos (`app/core/tests/test_smoke_resolver_proxima_guardada.py:36`).

RED, mutantes e suíte aguardam execução pela sessão [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html::concluir, testemunha=app/chamados/views_resolver.py:392, RED=R1 e R2, quem-mais-le=2, juizes novos=0, padrao=Single Source of Truth.

## 29/12 17:20 · sessao fc597377c512 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: medir quatro rajadas ADAD | onde: app/folha/export.py:668

**A demora já observada foi de 1,344 s na mediana.** A parcela devida à trava de Empresa permanece [nao verificado]. (x_2_medida_iso2.txt:7)

- Duas rodadas por variante, alternadas em `ADAD`, permitem verificar se a contribuição da trava se repete nos dois pares. É o mínimo para este diagnóstico. [nao verificado]
- A preparação anterior levou 525,5 s. Para respeitar o teto, proponho limitar o dreno inicial, fazer as quatro cópias em paralelo e limitar os disparos da rajada aos primeiros 40 s, preservando sua ordem e proporções. Isso altera as condições temporais do ensaio anterior. A duração resultante precisa ser medida. (x_2_medida_iso2.txt:2) [nao verificado]
- A sonda estima os segundos de espera por amostras a cada 50 ms, seguindo a fila de travas até o detentor. O veredito calcula a diferença das medianas e quanto dessa diferença desaparece ao descontar a espera atribuída a Empresa–consumidor de cada batida. [nao verificado]
- A fotografia reduzida de `furo_apurado` permite publicar eventuais divergências entre as rodadas curtas. A existência de duas datas distintas na divergência anterior permanece [nao verificado]. (app/ponto/models.py:374)

**Diff proposto.** Conferi a sintaxe das novas funções em memória. A aplicação do patch e a execução no banco de ensaio permanecem [nao verificado].

```diff
--- a/roteiro.py
+++ b/roteiro.py
@@ -17,7 +17,7 @@
 TETO = int(os.environ.get("PILHA_TETO", "2400"))
-PRAZO_PREPARO = 900
-JANELA_CANARIO = 166
-PRAZO_PARADA_CRON = 150
-JANELA = int(os.environ.get("PILHA_JANELA", "240"))
-RODADAS = "ADDA"
+PRAZO_PREPARO = 140
+JANELA_CANARIO = 166
+PRAZO_PARADA_CRON = 8
+JANELA = int(os.environ.get("PILHA_JANELA", "60"))
+RODADAS = "ADAD"
 REDE = "pilha_ensaio"
@@ -50,3 +50,101 @@
+def travas_agora(db, pids):
+    t0 = time.monotonic()
+    with db.cursor() as c:
+        c.execute(r"""
+            WITH l AS MATERIALIZED (
+                SELECT *, ROW(locktype, database, relation, page, tuple,
+                    virtualxid, transactionid, classid, objid, objsubid)::text AS tag
+                FROM pg_locks
+            )
+            SELECT a.pid, w.locktype, w.tag,
+                   CASE
+                     WHEN w.relation IS NOT NULL THEN coalesce(b.relname, r.relname)
+                     WHEN w.locktype = 'transactionid'
+                       AND a.query ~* '\mFOR\s+(NO\s+KEY\s+UPDATE|UPDATE|SHARE|KEY\s+SHARE)\M'
+                       AND a.query !~* '\m(JOIN|UNION|INTERSECT|EXCEPT)\M'
+                     THEN substring(lower(a.query) FROM '\mfrom\s+"?([a-z_][a-z0-9_]*)')
+                     WHEN w.locktype = 'transactionid'
+                       AND a.query ~* '^\s*(UPDATE|DELETE\s+FROM)\s+"?escala_eventocelula\M'
+                     THEN 'escala_eventocelula'
+                   END,
+                   pg_blocking_pids(a.pid),
+                   ARRAY(SELECT g.pid FROM l g
+                         WHERE g.granted AND g.tag = w.tag)
+              FROM pg_stat_activity a
+              LEFT JOIN l w ON w.pid = a.pid AND NOT w.granted
+              LEFT JOIN pg_class r ON r.oid = w.relation
+              LEFT JOIN pg_index i ON i.indexrelid = r.oid
+              LEFT JOIN pg_class b ON b.oid = i.indrelid
+             WHERE a.datname = current_database() AND a.wait_event_type = 'Lock'
+        """)
+        linhas = c.fetchall()
+    instante = (t0 + time.monotonic()) / 2
+    espera = {pid: (tipo, tag, rel, donos, set(titulares))
+              for pid, tipo, tag, rel, donos, titulares in linhas}
+
+    def raizes(pid, vistos):
+        if pid in vistos or pid not in espera:
+            return {None}
+        tipo, tag, rel, donos, titulares = espera[pid]
+        if not donos or tag is None:
+            return {None}
+        saida = set()
+        for dono in donos:
+            outra = espera.get(dono)
+            if dono in titulares:
+                # A fila de tuple locks pode estar atras de quem espera o XID
+                # do verdadeiro dono da linha. Nao seguir a espera do dono de XID.
+                if tipo == "tuple" and outra and outra[0] == "transactionid":
+                    saida.update(raizes(dono, vistos | {pid}))
+                else:
+                    saida.add(dono)
+            elif outra and outra[1] == tag:
+                saida.update(raizes(dono, vistos | {pid}))
+            else:
+                saida.add(None)
+        return saida
+
+    tabelas = {"colaboradores_empresa": "empresa",
+               "colaboradores_colaborador": "colaborador",
+               "escala_eventocelula": "evento"}
+    estados = {}
+    for pid, (_, _, rel, _, _) in espera.items():
+        if pids.get(pid) != "batida":
+            continue
+        donos = raizes(pid, set())
+        papeis = {pids.get(dono) for dono in donos}
+        incerto = rel is None or None in papeis or len(papeis) != 1
+        papel = next(iter(papeis)) if len(papeis) == 1 else None
+        quem = {"cron": "consumidor", "batida": "outra_batida"}.get(papel, "outro")
+        estados[pid] = (quem, tabelas.get(rel, "outra"), incerto)
+    return instante, estados
+
+
+def tempo_travas(r, amostras):
+    duracoes = Counter()
+    cobertura = incerto = 0.0
+    for i in range(1, len(amostras) - 1):
+        t, estados = amostras[i]
+        if not r["inicio"] <= t <= r["fim"]:
+            continue
+        a = (amostras[i - 1][0] + t) / 2
+        b = (t + amostras[i + 1][0]) / 2
+        dt = max(0, min(b, r["fim"]) - max(a, r["inicio"]))
+        cobertura += dt
+        estado = estados.get(r["pid"])
+        if estado:
+            quem, tabela, duvida = estado
+            duracoes[quem, tabela] += dt
+            incerto += dt * duvida
+    return {
+        "total_s": r["segundos"], "trava_s": sum(duracoes.values()),
+        "empresa_consumidor_s": duracoes["consumidor", "empresa"],
+        "incerto_s": incerto, "cobertura_s": cobertura,
+        "travas": [{"quem": q, "tabela": t, "s": s}
+                   for (q, t), s in sorted(duracoes.items())],
+    }
+
+
 def worker(jeito, banco, oid, cluster, dia, endereco):
     # app/config/settings/sombra.py:29,47-65
     import logging
@@ -153,3 +251,4 @@
         with mutex:
             pids[pid] = papel
+        local.pid = pid
         return db
@@ -227,4 +326,4 @@
-            # O consumidor adia alguns eventos e eles ficam na fila, como na producao: passa ate parar de baixar.
-            while len(passadas) < 8:
-                n = reconciliador.eventos_pendentes().count()
-                r = reconciliador.consumir_eventos_celula(limite=max(100, n))
+            # Uma passada curta: o estoque restante e comum aos quatro clones.
+            while len(passadas) < 1:
+                n = reconciliador.eventos_pendentes().count()
+                r = reconciliador.consumir_eventos_celula(limite=20, prazo_s=10)
@@ -263,2 +362,4 @@
     n = len(lote)
-    exigir(n > 0, "fotografia sem rajada elegivel")
+    exigir(n == 29, "rajada diferente de 29")
+    extensao = (lote[-1].criado_em - ini).total_seconds()
+    escala_tempo = min(1.0, 40 / max(extensao, 1))
@@ -495,2 +596,3 @@
                             segundos=fim_porta - inicio,
+                            inicio=inicio, fim=fim_porta, pid=local.pid,
                             consultas=local.consultas,
@@ -790,3 +892,4 @@
+    amostras_trava = []
     try:
         for t in threads:
             t.start()
@@ -807,2 +910,3 @@
         proxima_sonda = inicio_monotono
         proximo_evento = inicio_monotono
+        proxima_trava = time.monotonic()
@@ -818,3 +922,3 @@
-                    + (b.criado_em - ini).total_seconds()
+                    + (b.criado_em - ini).total_seconds() * escala_tempo
                 )
                 if agora < previsto:
@@ -831,3 +935,7 @@
-            if agora >= proximo_evento:
+            if jeito in ("A", "D") and agora >= proxima_trava:
+                amostras_trava.append(travas_agora(db, pids))
+                proxima_trava = agora + .05
+
+            if jeito == "B" and agora >= proximo_evento:
                 observar_eventos()
                 proximo_evento = agora + 1
@@ -849,5 +957,4 @@
-                if fila_viva() == 0:
-                    if jeito != "B":
-                        break
-
+                if jeito in ("A", "D") and not threads[-1].is_alive():
+                    break
+                if jeito == "B" and fila_viva() == 0:
                     novas_ids = [r["pk"] for r in respostas if "pk" in r]
@@ -867,3 +974,6 @@
-        observar_eventos()
+        if jeito == "B":
+            observar_eventos()
+        else:
+            amostras_trava.append(travas_agora(db, pids))
     except Exception:
         errar("instrumento")
@@ -876,2 +986,2 @@
-        ate_batidas = time.monotonic() + 60
+        ate_batidas = time.monotonic() + PRAZO_PARADA_CRON
         for t in threads[:-1]:
@@ -898,3 +1008,53 @@
     exigir(not vivas, "threads residuais batidas=%d cron=%d" % (vivas_batidas, vivas - vivas_batidas))
+    if jeito in ("A", "D"):
+        verificar_sessoes(db)
+        por_original = {r["original"]: r for r in respostas}
+        amostras = []
+        for ordem, batida in enumerate(lote, 1):
+            r = por_original.get(batida.pk, {})
+            item = {"batida": ordem, "erro": r.get("erro")}
+            if "inicio" in r:
+                item.update(tempo_travas(r, amostras_trava))
+                if r["fim"] > limite or r["segundos"] - item["cobertura_s"] > .25:
+                    errar("coleta_incompleta")
+            else:
+                item.update(total_s=None, trava_s=None, travas=[])
+            if "pk" not in r:
+                errar("batida_faltante")
+            elif r["atraso_disparo"] > 1:
+                errar("perfil_atrasado")
+            item["resposta"] = r.get("resposta")
+            amostras.append(item)
+
+        lacuna = max((b[0] - a[0] for a, b in zip(amostras_trava, amostras_trava[1:])),
+                     default=JANELA)
+        if lacuna > .25:
+            errar("lacuna_sonda")
+        if cron["disparos"] != 1 or cron["falhas"]:
+            errar("cron_incompleto")
+
+        # A mesma fotografia, restrita ao campo solicitado; aliases estaveis.
+        pessoas = {cid: f"col{i:02d}" for i, cid in
+                   enumerate(sorted({b.colaborador_id for b in lote}), 1)}
+        furo = {}
+        for cid, mes, ano, data, tipo, versao, valor in DiaPago.objects.filter(
+            colaborador_id__in=pessoas
+        ).values_list("colaborador_id", "mes", "ano", "data", "tipo", "versao", "furo_apurado"):
+            chave = json.dumps([pessoas[cid], mes, ano, data, tipo, versao], default=str)
+            exigir(chave not in furo, "dia duplicado")
+            furo[chave] = valor
+
+        dado = {
+            "jeito": jeito, "universo": n, "identidade": identidade,
+            "amostras": amostras, "furo": furo, "escala_tempo": escala_tempo,
+            "lacuna_s": lacuna, "pendentes_iniciais": pendentes_iniciais,
+            "resposta_s": estatistica([a["total_s"] for a in amostras
+                                      if a["total_s"] is not None]),
+            "erros": sum(erros.values()), "tipos_erro": dict(erros),
+        }
+        db.close()
+        print("RESULTADO " + json.dumps(dado), flush=True)
+        return
+
     observar_eventos()
     verificar_sessoes(db)
@@ -1340,4 +1500,72 @@
-def host(raiz_viva, copia, dia):
-    import fcntl
+def resumir_pilha(rodadas):
+    referencia = rodadas[0] if rodadas and rodadas[0]["jeito"] == "A" else None
+    for r in rodadas:
+        print("SONDA " + json.dumps({
+            k: r[k] for k in ("rodada", "jeito", "lacuna_s",
+                              "escala_tempo", "pendentes_iniciais")
+        }), flush=True)
+        for a in r["amostras"]:
+            print("BATIDA " + json.dumps({
+                "rodada": r["rodada"], "jeito": r["jeito"],
+                **{k: v for k, v in a.items() if k != "resposta"},
+            }), flush=True)
+        if referencia and r["identidade"] == referencia["identidade"]:
+            antes, depois = referencia["furo"], r["furo"]
+            for chave in sorted(antes.keys() | depois.keys()):
+                v0, v1 = antes.get(chave, "ausente"), depois.get(chave, "ausente")
+                if v0 != v1:
+                    pessoa, mes, ano, data, tipo, versao = json.loads(chave)
+                    print("FURO " + json.dumps({
+                        "pessoa": pessoa, "mes": mes, "ano": ano, "data": data,
+                        "tipo": tipo, "versao": versao, "rodada_ref": referencia["rodada"],
+                        "rodada": r["rodada"], "antes": v0, "depois": v1,
+                    }), flush=True)
+
+    if ("".join(r["jeito"] for r in rodadas) != RODADAS
+        or len({r["identidade"] for r in rodadas}) != 1
+        or len({r["pendentes_iniciais"] for r in rodadas}) != 1
+        or any(r["erros"] or len(r["amostras"]) != 29 for r in rodadas)
+        or any([a["resposta"] for a in r["amostras"]] !=
+               [a["resposta"] for a in referencia["amostras"]] for r in rodadas)):
+        return 1, {"situacao": "inconclusivo", "delta_s": None, "explicada_s": None}
+
+    def medida(aa, dd):
+        a = [b for r in aa for b in r["amostras"]]
+        d = [b for r in dd for b in r["amostras"]]
+        def medianas(bs):
+            return tuple(statistics.median(v) for v in (
+                [b["total_s"] for b in bs],
+                [b["empresa_consumidor_s"] for b in bs],
+                [b["total_s"] - b["empresa_consumidor_s"] for b in bs],
+                [b["total_s"] - b["empresa_consumidor_s"] - b["incerto_s"] for b in bs],
+            ))
+        ta, wa, sa, ia = medianas(a)
+        td, wd, sd, id_ = medianas(d)
+        delta = td - ta
+        explicada = delta - (sd - sa)
+        return {"delta_s": round(delta, 3), "explicada_s": round(explicada, 3),
+                "delta_p50_trava_s": round(wd - wa, 3),
+                "percentual": round(100 * explicada / delta, 1) if delta > 0 else None,
+                "faixa_incerta_s": [round(delta - (sd - ia), 3),
+                                   round(delta - (id_ - sa), 3)]}
+
+    pares = [medida([a], [d]) for a, d in zip(rodadas[::2], rodadas[1::2])]
+    total = medida(rodadas[::2], rodadas[1::2])
+    if all(p["delta_s"] > 0 and p["faixa_incerta_s"][0] > 0 for p in pares):
+        situacao = "contribui"
+    elif all(p["delta_s"] > 0 and p["faixa_incerta_s"][1] <= 0 for p in pares):
+        situacao = "sem_contribuicao"
+    elif all(p["delta_s"] <= 0 for p in pares):
+        situacao = "sem_aumento"
+    else:
+        situacao = "inconclusivo"
+    return int(situacao == "inconclusivo"), {
+        **total, "situacao": situacao, "pares": pares,
+    }
+
+
+def host(raiz_viva, copia, dia):
+    import fcntl
+    from concurrent.futures import ThreadPoolExecutor
 
     inicio = time.monotonic()
@@ -1360,3 +1588,4 @@
     bancos = set()
     runners = set()
     rodadas = []
+    clones = {}
@@ -1370,3 +1599,3 @@
     def prazo(maximo, limpeza=False):
-        reserva = 0 if limpeza else 60
+        reserva = 0 if limpeza else 120
         restante = fim - time.monotonic() - reserva
@@ -1470,3 +1699,4 @@
         exigir(arvore_a != arvore_b, "arvores iguais")
-        exigir(RODADAS == "ADDA" and LIMITE == 0, "medida incompleta")  # diagnostico: nunca certifica, sai rc=1 por faltar B
+        exigir(RODADAS == "ADAD" and LIMITE == 0 and JANELA == 60 and TETO <= 600,
+               "medida incompleta")
         for arvore, hash_esperado in (
@@ -1525,2 +1755,2 @@
         livre = int(df.splitlines()[-1].split()[3]) * 1024
-        exigir(livre >= 3 * tamanho, "espaco insuficiente para ensaio")
+        exigir(livre >= (1 + len(RODADAS)) * tamanho, "espaco insuficiente para ensaio")
@@ -1555,3 +1785,3 @@
                 if not preparo:
-                    rodada["criacao_s"] = criar(banco, base)
+                    rodada["criacao_s"] = clones[banco]
                 banco_oid = oid(banco)
@@ -1594,3 +1824,3 @@
-                    timeout=prazo(PRAZO_PREPARO if preparo else 900),
+                    timeout=prazo(PRAZO_PREPARO if preparo else JANELA + 22),
                 )
                 linhas = [
@@ -1605,2 +1835,2 @@
                     ult = (p.stderr.strip().splitlines() or [""])[-1]
-                    rodada["onde"].append(ult[:120] if ult.startswith("RuntimeError") else ult.split(":")[0][:60])
+                    rodada["onde"].append(ult.split(":")[0][:60])
@@ -1616,2 +1846,3 @@
-                    exigir(dado["universo"] == universo, "universo mudou")
+                    exigir(dado["universo"] == universo == 29, "universo mudou")
+                    dado["rodada"] = numero
                     rodadas.append(dado)
@@ -1642,2 +1873,4 @@
                     "medida_cpu": rodada.get("medida_cpu"), "resposta_s": rodada.get("resposta_s"),
+                    "pendentes_iniciais": rodada.get("pendentes_iniciais"),
+                    "parou_de_baixar": rodada.get("parou_de_baixar"),
                     "falha": rodada.get("falha"), "motivo": rodada.get("motivo"), "onde": rodada.get("onde"),
@@ -1650,11 +1883,18 @@
             exigir(not runners, "runner residual")
-            exigir(bancos == {base}, "lateral residual")
-            exigir(not canario or not erros, "canario com erro")
-            exigir(preparo or "falha" not in rodada, "rodada caiu, as seguintes nao rodam")
-            if preparo:
-                exigir(rodada.get("erros") == 0
-                       and rodada.get("parou_de_baixar") is True
-                       and "falha" not in rodada and "limpeza_falhou" not in rodada,
-                       "preparo falhou")
-                exigir(sessoes(base) == 0, "base ocupada")
-                pg(f'ALTER DATABASE "{base}" ALLOW_CONNECTIONS false')
+            futuros = {f"{PREFIXO}{token}_r{i:02d}"
+                       for i in range(numero + 1, len(RODADAS) + 1)} if not preparo else set()
+            exigir(bancos == {base} | futuros, "lateral residual")
+            exigir(not canario or not erros, "canario com erro")
+            exigir(preparo or "falha" not in rodada, "rodada caiu, as seguintes nao rodam")
+            if preparo:
+                exigir(rodada.get("erros") == 0
+                       and bool(rodada.get("passadas"))
+                       and not any(p[3] for p in rodada["passadas"])
+                       and "falha" not in rodada and "limpeza_falhou" not in rodada,
+                       "preparo falhou")
+                exigir(sessoes(base) == 0, "base ocupada")
+                pg(f'ALTER DATABASE "{base}" ALLOW_CONNECTIONS false')
+                nomes = [f"{PREFIXO}{token}_r{i:02d}" for i in range(1, len(RODADAS) + 1)]
+                with ThreadPoolExecutor(max_workers=4) as pool:
+                    clones = dict(zip(nomes, pool.map(lambda nome: criar(nome, base), nomes)))
+                print("CLONES_S " + json.dumps(list(clones.values())), flush=True)
@@ -1713,3 +1953,4 @@
-        erros += resumir_medida(rodadas)
+        erro_medida, veredito = resumir_pilha(rodadas)
+        erros += erro_medida
 
         try:
@@ -1741,2 +1982,3 @@
             f"CONCLUIU universo={universo} rodadas={len(rodadas)} "
-            f"residuo={residuo} erros={erros}", flush=True
+            f"residuo={residuo} erros={erros} VEREDITO "
+            + json.dumps(veredito), flush=True
```

**Comando em x_3**

`PILHA_TETO=600 PILHA_JANELA=60 PILHA_ARVORE_A=/home/ronald/wt-c39g-2912 PILHA_ARVORE_B=/home/ronald/wt-c40e-2912 python3 -B "$P/roteiro.py" "$PWD" /home/ronald/wt-c40e-2912 $(cat "$P/dia.txt") > "$P/saida.txt" 2>&1 </dev/null; r=$?`

O objetivo é obter 116 linhas `BATIDA`, as divergências `FURO` que reaparecerem e uma linha final `VER

[truncado em 20000 de 20147 caracteres]

## 29/12 17:18 · sessao 72b8bb3bdea4 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 82b3adecf5857141d7cd0e479eb62c36fa986150 | proximo: volta do construtor, suíte, bateria de selos e leitura final opus | onde: app/templates/chamados/partials/_js_resolver.html:615

## 1. O que o aval pede

- Prazo de 60 s desde o início da busca. Cumpre em condições normais de relógio. `app/templates/chamados/partials/_js_resolver.html:314-333`
- Próxima pessoa da mesma lista e filtro. Cumpre. `app/templates/chamados/partials/_js_resolver.html:301-316`
- Fotografia recebida do servidor. Descarta. `app/templates/chamados/partials/_js_resolver.html:179-180`
- Marca da linha alterada. Rejeita no recebimento e no consumo. `app/templates/chamados/partials/_js_resolver.html:314-336,387`
- Gravação individual. Descarta ao receber resultado certo ou incerto, com a ressalva do bloqueio abaixo. `app/templates/chamados/partials/_js_resolver.html:615-629`
- Ato coletivo. Impede consumo durante o POST e descarta na conclusão certa ou incerta. `app/templates/chamados/partials/_js_resolver.html:387,608,629`
- Fechamento. Descarta e cancela o temporizador. `app/templates/chamados/partials/_js_resolver.html:310-312,346`

## 2. Pessoa certa

- Resposta atrasada: identidade do pedido e da pessoa conferidas antes de guardar. `app/templates/chamados/partials/_js_resolver.html:336-342`
- Troca de filtro e volta pelo navegador: descarte, aposentadoria e instalação da fotografia vigente. `app/templates/chamados/partials/_js_resolver.html:134,179-186,250-257`
- Fechar, reabrir e clicar diretamente noutra linha: abertura numerada e descarte na mudança de pessoa. `app/templates/core/_drawer_generico.html:13-53,87-93` e `app/templates/chamados/partials/_js_resolver.html:353-358`
- Avanços sucessivos: cada instalação procura somente a próxima pessoa. Formulários e calendário entram na instalação efetiva. `app/templates/chamados/partials/_js_resolver.html:387-398,734-741` e `app/templates/core/_drawer_generico.html:33-44`

## 3. Diferença uma vez

- A antecipação guarda HTML em memória. A instalação chama o mesmo atualizador de linha e pilulas da abertura normal, conferindo a marca original. `app/templates/chamados/partials/_js_resolver.html:336-373`
- Guarda descartada: segue pelo GET normal, com o mesmo atualizador. A retirada local da linha conserva a antecipação válida. `app/templates/chamados/partials/_js_resolver.html:387-398,479-486`
- A prova cobre contadores até o fim da lista e após ato coletivo. `app/core/tests/test_smoke_resolver_proxima_guardada.py:53-109`

## 4. Gravação

**BLOQUEIO 1 — POST incerto ainda capaz de gravar.**

1. Abrir B, iniciar uma decisão de HE e voltar para A enquanto B aguarda a trava do servidor. `app/chamados/services/resolver_he.py:153-167` e `app/templates/chamados/partials/_js_resolver.html:353-358`
2. O POST pode vencer o prazo no navegador enquanto a execução no servidor continua. `app/templates/chamados/partials/_js_resolver.html:574-576` e `app/gunicorn.conf.py:19-21`
3. A conclusão incerta libera B, descarta a guarda anterior, relê e permite nova antecipação de B antes do commit atrasado. `app/templates/chamados/partials/_js_resolver.html:615-641`
4. Se o commit ocorrer depois dessa antecipação, avançar para B pode consumir o caso anterior à gravação. A conferência da guarda desconhece esse POST ainda capaz de terminar. `app/templates/chamados/partials/_js_resolver.html:314-316,387-398`

A ordem acima é possível pelo código. Sua ocorrência em produção é [nao verificado].

- Gravação ordinária de A conserva B. Recusa certa conserva a guarda. `app/templates/chamados/partials/_js_resolver.html:623-629`
- A porta continua conferindo pessoa, chamado, permissão, estado e minutos vistos. `app/chamados/views_resolver.py:485-539` e `app/chamados/services/resolver_he.py:150-167`

## 5. Outras telas

O argumento ausente conserva Carregando, GET, sessão expirada, erro HTTP, processamento e aposentadoria. `app/templates/core/_drawer_generico.html:13-53`

Conferidos os pontos de uso:

- `app/templates/base.html:413` e `app/templates/base_app.html:154`
- `app/templates/folha/_retrato_lista.html:61` e `app/templates/folha/index.html:16,37`
- `app/templates/colaboradores/partials/painel_colaborador.html:29-43`
- `app/templates/ponto/ausencias.html:235` e `app/templates/chamados/painel_gestao.html:17,120,444,669`

## 6. A lista nunca se busca sozinha

- Nenhum novo disparo de busca integral. A antecipação usa exclusivamente o endereço da pessoa. `app/templates/chamados/partials/_js_resolver.html:333,632,801-804`
- Uma leitura habitual adiantada substitui o GET do avanço. Até três GETs adicionais se forem desperdiçados. Aba oculta suspende renovação. `app/templates/chamados/partials/_js_resolver.html:318-345,387`
- **Fila 1:** relógio atrasado pode prolongar a validade além de 60 s, pois a idade usa `Date.now()`. Ocorrência concreta [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:316,330-332`

## 7. Segurança e registro

- A porta GET conserva autenticação e permissão. Na leitura examinada não encontrei gravação de negócio ou marcação de visto. `app/chamados/views_resolver.py:389-462`
- Existe registro técnico do GET, inclusive quando ninguém abriu a pessoa. O formato do access log registra método e caminho. `app/gunicorn.conf.py:42-49`
- Registro efetivo em produção [nao verificado].

## 8. Testes [nao verificado]

Os três ajustes antigos são estritos e conservam as conferências anteriores. `app/core/tests/test_smoke_resolver.py:380-393`, `app/core/tests/test_smoke_resolver_lista.py:350-361`, `app/core/tests/test_smoke_resolver_portas.py:1019-1043`

Correspondência dos defeitos plantados com os testes indicados em x_4: [nao verificado]

- c1, c6, c10: aproveitamento, retirada local e calendário. `app/core/tests/test_smoke_resolver_proxima_guardada.py:53-80`
- c2: marca literal. `app/core/tests/test_smoke_resolver_proxima_guardada.py:133-152`
- c3, c9, c11: pedido antigo, fechamento e filtro. `app/core/tests/test_smoke_resolver_proxima_guardada.py:111-131`
- c5: coletivo. `app/core/tests/test_smoke_resolver_proxima_guardada.py:97-109`
- c7, c8: prazo e limite de buscas. `app/core/tests/test_smoke_resolver_proxima_guardada.py:154-173`
- **Fila 2:** c4 corresponde ao teste de gravação, mas este descarta a guarda ao abrir B e impede nova antecipação durante o POST. A queda causada exclusivamente pela retirada da invalidação individual não está demonstrada. `app/core/tests/test_smoke_resolver_proxima_guardada.py:85-94`
- **Fila 3:** falta prova dedicada de consumo com diferença já não nula no HTML guardado e de invalidação após POST incerto que termina atrasado. `app/core/tests/test_smoke_resolver_proxima_guardada.py:53-109`

Os resultados fornecidos indicam RED, 11 mutantes detectados, 48 testes da cura verdes, 438 dos vizinhos verdes e suíte de 23.357 testes verde. Trechos literais dos mutantes e mensagens exatas das falhas [nao verificado]. [nao verificado]

## 9. Sobras

Nenhuma função, variável ou comentário novo sem uso identificado. `app/templates/chamados/partials/_js_resolver.html:22,310-346,608-629`

Teto pelo diff fornecido: **70 linhas de produto e 180 de teste**. Conferência independente por Git [nao verificado], pois a cópia disponível não contém metadados Git. Uma janela de leitura excedeu o limite solicitado [nao verificado]. [nao verificado]

## 29/12 17:16 · sessao 884e96b4a6ce · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/templates/base.html:137

**Diff entregue na cópia.** A conferência estática passou. RED, suíte, navegador e certificação final [nao verificado]. [nao verificado]

### Teto medido

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 29 | 60 |
| Testes | 180 | 180 | [nao verificado]

Medido por `git diff --numstat b7f40bb1471d829299ad92d29df6cdaaaf8925e3`.

### Asserções alteradas

| Antes | Depois | Onde |
|---|---|---|
| Menu Folha/Exportação presente e atualizado | Ausência nas telas e após trocas HTMX | `app/folha/tests/test_fechamento_para_folha.py:219` |
| Dois links antigos em Mais | Ambos ausentes e Mais oculto quando vazio | `app/folha/tests/test_gestao_atalhos.py:41`, `:62`, `:83` |
| Formulário lido pelo menu antigo | Troca de empresa e recorte HTMX preservados | `app/folha/tests/test_gestao_atalhos.py:91` |
| Histórico volta conforme o perfil | Ambos os perfis voltam à Folha | `app/core/tests/test_setas_voltar_origem.py:242` |
| Tela anterior acessada pelo link em Mais | Volta comprovada pelo endereço montado | `app/folha/tests/test_gestao_volta1.py:277` |
| Painel direciona ao Fechamento | Painel direciona à Folha | `app/colaboradores/tests/o122_antes/painel_barra_bloco.html:25` |

### Defeitos a plantar

Cada mutante abaixo deve derrubar o teste indicado. A execução permanece [nao verificado]. [nao verificado]

| RED | Mutação literal | Teste que deve falhar | [nao verificado]
|---|---|---|
| R1 | Restaurar `<a href="{% url 'folha:index' %}" id="menu-folha-exportacao">Folha/Exportação</a>` em `app/templates/base.html:249` | `test_menu_tem_apenas_a_folha_nova`, `app/folha/tests/test_fechamento_para_folha.py:219` |
| R2 | Trocar `'folha:gestao_folha'` por `'folha:index'` em cada Voltar, separadamente, em `app/templates/folha/rubricas_quadro.html:4` e `app/templates/folha/integracoes_lista.html:4` | `test_caso_de_origem_janeiro_2027`, `app/folha/tests/test_gestao_atalhos.py:175` |
| R2 | Retirar `{% if navbar_pode_ver_folha %}` e seu `{% endif %}` de Rubricas | `test_voltar_rubricas_exige_ver_folha`, `app/folha/tests/test_gestao_atalhos.py:135` |
| R3 | Restaurar `('folha:exportar', 'Exportar') if tem_acao(request.user, 'editar_folha') else ('folha:index', 'Folha')` em `app/folha/views.py:660` | `test_historico_volta_a_uma_tela_que_o_perfil_pode_abrir`, `app/core/tests/test_setas_voltar_origem.py:242` |
| R4 | Alterar `M20 12V8` para `M20 13V8`, ou deslocar `stroke="#A7F3D0"` para o primeiro traço, em `app/templates/base.html:143` | `test_icone_folha`, `app/folha/tests/test_gestao_atalhos.py:163` |
| R5 | Retirar separadamente as condições de Folha e Holerites, ou substituí-las por `{% if user.is_superuser %}`, em `app/templates/base.html:137` e `:247` | `test_menu_folha_e_holerites_por_direito`, `app/folha/tests/test_gestao_atalhos.py:115` |
| R5 | Substituir `SimpleLazyObject(_pode_ver_folha)` por `_pode_ver_folha()` em `app/core/context_processors.py:46` | Asserção de avaliação preguiçosa, `app/folha/tests/test_gestao_atalhos.py:128` |
| R6 | Restaurar `mais.append(link('Folha / Exportar', 'folha:exportar', **selecao))` e, separadamente, `mais.append(link('Tela anterior', 'ponto:fechamento', **selecao, contexto_volta=urlencode({'destino': aqui})))` em `app/folha/views_gestao.py:280` | `test_3_2_exportar` e `test_3_5_tela_anterior`, `app/folha/tests/test_gestao_atalhos.py:41` e `:62` |
| R6 | Substituir `if mais:` por `if True:` em `app/folha/views_gestao.py:287` | `test_mais_respeita_as_portas`, `app/folha/tests/test_gestao_atalhos.py:83` |
| R7 | Restaurar `reverse('ponto:fechamento') + '?next=/'` ou retirar `if ver_folha else []` em `app/colaboradores/views.py:2893` | `test_painel_ver_fechamento_por_direito`, `app/folha/tests/test_gestao_atalhos.py:150` |

**Referências remanescentes:** registro histórico dos links em `app/docs/CORTES.md:3006` e indicação da tela Exportar pelo copiloto em `app/api/views_mensageria.py:66`.

LEI-AKITA: origem=app/templates/base.html:137, testemunha=folha:gestao_folha, RED=R1 a R7, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

Perguntas de lei: 0.

## 29/12 17:11 · sessao 55a2d12df9d3 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte, seguido do opus final | onde: app/core/media_protegida.py:75

Diff gravado na cópia.

**Contagem de linhas adicionadas**

| Arquivo | Linhas |
|---|---:|
| `app/colaboradores/mixins.py:243` | 8 |
| `app/core/media_protegida.py:75` | 7 |
| `app/ponto/migrations/0084_indice_das_selfies.py:1` | 6 |
| `app/core/tests/test_media_protegida.py:180` | 45 |
| **Produto** | **21/30** |
| **Teste** | **45/45** | [nao verificado]

**Defeitos a plantar**

| RED | Trecho literal do mutante | Teste | [nao verificado]
|---|---|---|
| R1 | `return not Colaborador.objects.exclude(pk__in=get_colaboradores_visiveis(user).values('pk')).exists()` | `test_coletivos_exigem_alcance_integral` — teste:180, guarda:81 | [nao verificado]
| R2 | `integral = all(visivel for _, _, visivel in linhas)` | `test_holerite_empresa_historica_exige_alcance` — teste:192, guarda:87 | [nao verificado]
| R2 | `return {pk for pk, _ in linhas}, {empresa for _, empresa in linhas if empresa is not None}` | Mesmo teste — consulta:49 | [nao verificado]
| R3 | `atomic = True` | `test_indices_selfies_concorrentes` — teste:204, migration:6 | [nao verificado]
| R3 | Trocar cada `AddIndexConcurrently(` por `migrations.AddIndex(`, individualmente. | Mesmo teste — migration:9,11 | [nao verificado]

A lista de perfis permanece única, consumida pelos dois leitores (`app/colaboradores/mixins.py:243,260`; `app/core/media_protegida.py:81,87`).

`git diff --check` sem erros. RED, mutantes, suíte e execução da migration [nao verificado], conforme o rito solicitado. [nao verificado]

_8494 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
