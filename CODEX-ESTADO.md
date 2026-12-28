# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 17:04** · publicado em **28/12/2026 17:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 17:04 · sessao cd273cb300ca · DATA-DIGITADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: escrever pedido do construtor | onde: app/docs/CORTES.md:3019

**DIVERGENCIA**
Nenhuma encontrada na conferência do aval e do plano corrigido.

**OBSERVACAO**

1. O plano respeita o teto, a ordem das vagas, a dispensa de contrato e o rito de pouso. x_1_aval.txt:9-12; app/docs/CORTES.md:3120.
2. B8 ficou corretamente incluído, com RED próprio e leitura final do opus. Se exceder o teto, preservar a gaveta inteira. O censo da concorrência também é obrigatório. app/docs/CORTES.md:3019; CLAUDE.md:175-178.
3. Os três fatos técnicos conferem:
   - `data_declarada` troca o próprio bloco ao mudar. app/templates/colaboradores/partials/_fase_12x36.html:47-49.
   - Histórico reabre a gaveta ao mudar. app/templates/core/partials/_painel_campo_historico.html:2-7.
   - Dia a dia substitui a seção que contém o campo. app/templates/core/partials/_painel_campo_dia.html:8-9; app/templates/core/partials/_supervisores_script.html:736,750-755.
4. O painel de vínculo não tem campo de fim. Existem pares de datas em outras telas, cuja inclusão depende do defeito. app/templates/colaboradores/partials/painel_vinculo.html:145-188; app/templates/relatorios/espelho_lote.html:37-38.
5. FRONT SEM SMOKE NAO SOBE não alcança diretamente os três parciais. Se a peça comum alterar um include das cascas base, o smoke humano passa a ser obrigatório. .claude/skills/front-ui/SKILL.md:15; app/docs/LEIS.md:101.
6. Explicitar no pedido: saída do campo, Enter sem gravar, calendário imediato, Salvar direto e recusa de data incompleta. Se a espera exceder um segundo, travar o botão e mostrar o andamento. x_1_aval.txt:5-6; app/docs/LEIS-UI.md:56-60.

**NAO VERIFICADO**
Registro do corte DATA-DIGITADA na cópia, reprodução no Chromium, impacto em produção, censo completo dos campos e cumprimento futuro do teto. [nao verificado]

## 28/12 17:00 · sessao b8baf1c78733 · DATA-DIGITADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: ajustar o item 3 e seguir | onde: CLAUDE.md:177

**DIVERGENCIA**

- O item 3 condiciona o opus final à mão única. Isso vale pelo x_1 para a correção das datas, mas B8 acrescenta uma cura de concorrência, sem dispensa própria. A regra exige opus também por concorrência. Menor correção: acrescentar «ou quando incluir a cura B8». `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:54-57`, `app/docs/CORTES.md:3019`.

**OBSERVACAO**

1. A divergência anterior foi sanada. O segundo commit reúne o campo do Dia a dia e B8, conforme `app/docs/CORTES.md:3019` e `app/docs/BACKLOG.md:3078`.
2. Os três campos confirmam o defeito no código.
   - Vínculo: `change` troca o próprio painel. `app/templates/colaboradores/partials/_fase_12x36.html:47-50`.
   - Histórico: `change` envia o formulário e substitui o conteúdo da gaveta. `app/templates/core/partials/_painel_campo_historico.html:2-8`, `app/templates/core/_drawer_generico.html:24-34`.
   - Dia a dia: `change` provoca substituição da seção ou da gaveta. `app/templates/core/partials/_painel_campo_dia.html:8-10`, `app/templates/core/partials/_supervisores_script.html:735-756`.
3. O painel Vincular Escala não tem campo de fim. Existem telas com início e fim em outros pontos, cuja inclusão depende do levantamento do defeito. `app/templates/colaboradores/partials/painel_vinculo.html:150-191`, `app/templates/ponto/submeter_ausencia.html:37-42`.
4. FRONT SEM SMOKE NÃO SOBE não alcança diretamente os três parciais. Alcançará eventual alteração em include das bases. A prova nas duas cascas continua obrigatória pelo aval. `app/docs/LEIS.md:100-101`, `.claude/skills/front-ui/SKILL.md:15-16`, `x_1_aval.txt:12`.
5. O rito de pouso confere. A bateria de host é obrigatória no pouso. Registrar também os minutos da bateria e se o pouso foi conjunto ou sozinho. `.claude/skills/suite-e-pistas/SKILL.md:21-23`, `app/docs/CORTES.md:3120-3129`.

**NAO VERIFICADO**

- Registro do DATA-DIGITADA no CORTES.md, levantamento completo dos campos, reprodução no Chromium, impacto em produção e execução dos testes. [nao verificado] [nao verificado]

## 28/12 16:59 · sessao eb0fdab95929 · DATA-DIGITADA · leitura · origem=Code

RESUMO: achado | 3 campos com defeito em 76 campos de tela, mais 2 declarações de formulário | proximo: RED de teclado e clique direto em Salvar nas duas cascas | onde: app/templates/colaboradores/partials/_fase_12x36.html:47-50

## 1. A lista

Contagem por campo na fonte, independentemente de quantas vezes um template seja renderizado.

| Classificação | Campos |
|---|---:|
| TEM O DEFEITO | 3 |
| TEM MUDANÇA MAS NÃO TROCA O PRÓPRIO CAMPO | 13 |
| NÃO TEM — HTML sem gatilho | 53 |
| NÃO TEM — widgets implícitos do Django admin | 7 |
| Declarações Django sem renderização localizada | 2 |
| **Total inventariado** | **78** |

As referências abaixo sustentam a contagem.

### TEM O DEFEITO — 3

| Arquivo | Campo e tela | Mudança |
|---|---|---|
| app/templates/colaboradores/partials/_fase_12x36.html:47-50 | `data_declarada`, Vincular Escala | GET, `change`, troca `#fase` inteiro |
| app/templates/core/partials/_painel_campo_historico.html:2-7 | `dia`, Histórico | `requestSubmit()` abre novamente a gaveta |
| app/templates/core/partials/_painel_campo_dia.html:8-10 | Dia, sem `name`, Dia a dia | `campoTrocarDia()` substitui a seção ou a gaveta |

### TEM MUDANÇA MAS NÃO TROCA O PRÓPRIO CAMPO — 13

| Arquivo | Campo e tela | Mudança |
|---|---|---|
| app/templates/chamados/partials/_formulario_pergunta.html:79 | `resposta`, pergunta com data/hora | Marca resposta tocada. `_script_formulario_pergunta.html:101-107` |
| app/templates/chamados/resolver.html:40-41 | `de_data`, `ate_data`, Resolver (2) | GET e atualização da lista, preservando formulário. `partials/_js_resolver.html:79-99,228-241` |
| app/templates/core/painel_operacional.html:216,220 | `subst-dt-inicio`, `subst-dt-fim`, substituição (2) | Atualiza disponíveis. `painel_operacional.html:313-314,336-379` |
| app/templates/core/_filtro_campos.html:43,48 | `de_data`, `ate_data`, filtro universal (2) | GET com `change` implícito; alvo herdado da caixa. `core/_filtro_universal.html:20-22` |
| app/templates/ferias/lista.html:41,43 | `de`, `ate`, lista de férias (2) | Formulário com gatilho `change`, alvo `#ferias-tabela`. `ferias/lista.html:23-24,48` |
| app/templates/ferias/_secao_colab.html:65 | `data_inicio`, agendamento | `oninput` atualiza previsão de fim e retorno. `_secao_colab.html:192-205` |
| app/templates/ponto/partials/_troca_de_plantao.html:35 | `outro_dia`, troca de plantão | GET atualiza conferência separada. `_troca_de_plantao.html:43` |
| app/templates/ponto/lancar_ausencia.html:39 | `data`, lançar ausência | `onchange` atualiza validade e duração. `lancar_ausencia.html:112-137` |
| app/templates/colaboradores/partials/painel_vinculo.html:182 | `data_inicio`, início da apuração | `change from:#vinc-inicio-*`, alvo `#fase`, externo ao campo. `_fase_12x36.html:3-5` |

Dois cuidados na classificação:

- O Resolver preserva os inputs, mas os desabilita durante a consulta. Possível perda de foco [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:46-99`.
- A Gestão da Folha intercepta a troca OOB dos filtros e preserva seus elementos. `app/templates/folha/gestao.html:53-67`.

### NÃO TEM — 53 campos HTML sem gatilho de mudança

Prefixo dos arquivos desta lista: `app/templates/`. Cada linha agrupa os campos da respectiva tela. Alterar o campo não dispara consulta ou troca automática.

| Arquivo e linha | Campos | Nº |
|---|---|---:|
| chamados/regularizacao_editar.html:53 | `data` | 1 |
| chamados/partials/_busca_arquivados.html:14,19 | `arq-de`, `arq-ate` | 2 |
| chamados/partials/_meus_arquivados.html:22,27 | `ma-de`, `ma-ate` | 2 |
| chamados/form_abertura.html:150,165 | `data_fato`, `prazo` | 2 |
| colaboradores/admitir.html:67,118 | `data_admissao`, `data_nascimento` | 2 |
| colaboradores/detalhe.html:158,160 | `de`, `ate` — GPS | 2 |
| colaboradores/editar.html:77,94,275 | `data_admissao`, `data_nascimento`, `data_demissao` | 3 |
| colaboradores/partials/_form_regularizar.html:18 | `item_data` | 1 |
| core/_copiloto.html:114 | `hx-pauta-prazo` | 1 |
| core/config/feriado_form.html:16 | `data` | 1 |
| core/config/sindicato_form.html:28,32 | `cct_vigencia_inicio`, `cct_vigencia_fim` | 2 |
| core/log_auditoria.html:35,36 | `data_ini`, `data_fim` | 2 |
| ferias/_secao_colab.html:11,17,27,29,133,150 | Admissão desabilitada, `data_admissao`, `gozo_inicio`, `gozo_fim`, dois `data_inicio` | 6 |
| ferias/agendar.html:18 | `data_inicio` | 1 |
| ferias/agendar_lote.html:18,19 | `vence_ate`, `data_inicio` | 2 |
| ferias/cancelar_admin_massa.html:20,21 | `ini_de`, `ini_ate` | 2 |
| ferias/criar_periodo.html:14,18 | Admissão desabilitada, `data_admissao` | 2 |
| ferias/solicitar.html:14 | `data_inicio` | 1 |
| inteligencia/index.html:30,33 | `data_inicio`, `data_fim` | 2 |
| ponto/ausencias.html:74,75 | `de`, `ate` | 2 |
| ponto/justificativa_form.html:61 | `saida_informada` | 1 |
| ponto/materializar_saida_retroativa.html:43 | `hora_saida` | 1 |
| ponto/partials/painel_ausencia.html:155 | `data` | 1 |
| ponto/regularizar_retorno.html:28 | `hora_saida` | 1 |
| ponto/submeter_ausencia.html:37,42 | `data_inicio`, `data_fim` | 2 |
| relatorios/espelho_lote.html:37,38 | `data_ini`, `data_fim` | 2 |
| relatorios/espelho_pdf_avulso.html:68,73 | `data_ini`, `data_fim` | 2 |
| relatorios/furos.html:13,14 | `data_ini`, `data_fim` | 2 |
| relatorios/historico_chamados.html:33,39 | `data_ini`, `data_fim` | 2 |
| **Total** | | **53** |

### Django — 9 entradas

| Arquivo | Campo | Classificação |
|---|---|---|
| app/colaboradores/admin.py:7-19 | Empresa, `janela_he_desde` | NÃO TEM — 1 |
| app/colaboradores/admin.py:74-97 | Dispositivo, `revogado_em` | NÃO TEM — 1 |
| app/escala/admin.py:19-27 | Tipo de escala, `data_ancora` | NÃO TEM — 1 |
| app/ponto/admin.py:30-34 | Alerta geográfico, `obsoleto_em` | NÃO TEM — 1 |
| app/ferias/admin.py:4-14 | Afastamento, `data_inicio`, `data_retorno_estimada`, `data_retorno_real` | NÃO TEM — 3 |
| app/ponto/forms.py:49-50 | `data`, `data_fim` de `AusenciaForm` | Renderização [nao verificado] — 2 |

Os sete campos do admin são inferidos pelas declarações dos modelos e respectivos registros. `app/colaboradores/models.py:117,951`, `app/escala/models.py:191`, `app/ponto/models.py:253`, `app/ferias/models.py:514-519`.

Nenhum campo adicional `month`, `week` ou criado por JavaScript foi localizado [nao verificado].

## 2. Caminho dos três defeitos

**Vincular Escala — data declarada.**

- `change` → GET `fase_12x36` com data declarada, escala, mês e ano → projeção → `outerHTML` de `#fase`, contendo o próprio campo. `app/templates/colaboradores/partials/_fase_12x36.html:47-50`, `app/colaboradores/urls.py:15`, `app/colaboradores/views_fase.py:37-135`.
- A consulta calcula calendário, âncora, furos e recusa do piso. A gravação acontece pelo POST posterior. `app/escala/services/fase_na_tela.py:188-238`, `app/colaboradores/views.py:524-539`.

**Histórico da Gestão de campo.**

- `change` → `requestSubmit()` → `onsubmit` → `abrirDrawer()` → GET `?aba=historico&parcial=1&dia=...`. `app/templates/core/partials/_painel_campo_historico.html:2-7`.
- A gaveta substitui seu conteúdo por “Carregando...” imediatamente e depois pelo HTML recebido. O campo desaparece antes mesmo da resposta. `app/templates/core/_drawer_generico.html:24-34`.
- A porta lê os atos do dia e renderiza o histórico. `app/core/urls.py:48`, `app/core/views_painel_campo.py:74-82,85-103`.

**Dia a dia da Gestão de campo.**

- `change` → `campoTrocarDia()` → GET do dia escolhido. `app/templates/core/partials/_painel_campo_dia.html:8-9`, `app/templates/core/partials/_supervisores_script.html:710,750-756`.
- Na gaveta do supervisor, `secao.replaceWith(nova)` substitui o campo e tenta devolver o foco a outro elemento. Nas demais entradas, `abrirDrawer()` troca o corpo inteiro. `app/templates/core/partials/_supervisores_script.html:722-747,755`.
- A porta consulta pessoa, conta e atos do dia. `app/core/views_painel_campo.py:127-150,173-183`.

As três mudanças são consultas de leitura. A reprodução de oito dígitos com apenas um aceito está relatada no anexo fornecido, sem nova execução [nao verificado].

## 3. Início e fim

**Nenhuma das três telas com o defeito possui um par de início e fim.** `app/templates/colaboradores/partials/_fase_12x36.html:47-50`, `app/templates/core/partials/_painel_campo_historico.html:7`, `app/templates/core/partials/_painel_campo_dia.html:8-9`.

Nas telas relacionadas à escala do colaborador:

| Tela | Campos |
|---|---|
| Vínculo | Dois modos de informar o início. `app/templates/colaboradores/partials/painel_vinculo.html:182`, `_fase_12x36.html:47` |
| Folgas | Seletor de calendário. `app/templates/colaboradores/partials/painel_vinculo.html:204-228` |
| Calendário | Dias clicáveis. `app/templates/colaboradores/partials/_calendario_grade.html:139-158` |
| Submeter ausência | **Início e fim**, sem defeito de troca. `app/templates/ponto/submeter_ausencia.html:37,42` |
| Lançar ausência | Data e duração. `app/templates/ponto/lancar_ausencia.html:39,64` |
| Lista de ausências | Filtros de e até, sem o defeito. `app/templates/ponto/ausencias.html:74-75` |
| Troca de plantão | Uma data editável, `outro_dia`. `app/templates/ponto/partials/_troca_de_plantao.html:26,35` |
| Admin de vínculo | Início e fim somente para leitura. `app/escala/admin.py:32-46`, `app/core/admin.py:53-75` |

**AVISO:** pedir o print da tela relatada com início e fim. Sua identidade permanece [nao verificado].

## 4. O Salvar do vínculo

| Valor | Origem |
|---|---|
| `data_inicio` | Input externo à fase, preenchido pelo script da projeção. `app/templates/colaboradores/partials/painel_vinculo.html:182`, `_fase_12x36.html:55` |
| `data_ancora` | Hidden dentro da fase. `_fase_12x36.html:20` |
| `modo_inicio` | Rádio da opção escolhida. `_fase_12x36.html:34-44` |
| `data_declarada` | Campo visível da data. `_fase_12x36.html:47` |
| `confirm_txt` | Hidden preenchido pelo `onclick` de Salvar, com datas e furos da projeção. `painel_vinculo.html:178`, `_salvar_vinculo.html:5` |

O formulário envia POST para `colaboradores:vincular_escala`. `app/templates/colaboradores/partials/painel_vinculo.html:151-154`.

O juiz do POST consome `data_inicio`, `data_ancora`, `modo` e `confirm_txt`. `modo_inicio` e `data_declarada` alimentam a projeção GET. `app/colaboradores/views.py:524-539`, `app/colaboradores/services/vinculo.py:96-184`, `app/colaboradores/views_fase.py:86-100`.

A gravação compreende:

- Vigência e âncora em `EscalaColaborador`. `app/colaboradores/services/vinculo.py:297-336`.
- Histórico com de/para, data, vigência, autor, motivo, texto de confirmação e impacto calculado. `app/colaboradores/services/vinculo.py:383-391`, `app/colaboradores/services/historico_vinculo.py:7-17`.
- Auditoria com fotografia dos valores criados ou alterados. `app/colaboradores/services/vinculo.py:402-416`, `app/core/auditoria.py:8-24`.

**Ordem do htmx 1.9.10**

1. Troca OOB do botão Salvar.
2. Troca do bloco da fase.
3. `htmx:afterSwap`.
4. Execução do script durante o settle, com atraso padrão de 20 ms.
5. `htmx:afterSettle`.

Fonte da implementação examinada: `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

Existe, portanto, uma janela em que o botão está atualizado e `data_inicio` ainda contém o valor anterior. `app/templates/colaboradores/partials/_salvar_vinculo.html:1-5`, `_fase_12x36.html:55,61`.

As duas cascas carregam htmx 1.9.10 pela CDN. `app/templates/base.html:19`, `app/templates/base_app.html:19`.

## 5. As duas cascas

- **Vínculo dedicado:** `/colaboradores/vincular/`, estende `base.html` e carrega o painel por `fetch`, executando scripts e `htmx.process`. `app/templates/colaboradores/vincular.html:1,136-163`.
- **Vínculo nas duas cascas:** retrato da folha e portas de retenção abrem pelo drawer comum. `app/folha/retrato_folha.py:1162-1164`, `app/folha/portas_retencao.py:38`, `app/templates/core/_drawer_generico.html:12-40`, `base.html:416`, `base_app.html:154`.
- **Histórico:** `/gestao-de-campo/`, com `base_tpl`, botão Histórico ou endereço antigo com `aba=historico`. `app/core/urls.py:48`, `app/templates/core/painel_campo.html:1,26-32`, `app/core/views_painel_campo.py:36-61`.
- **Dia a dia:** clique no nome do Histórico ou na última atividade do supervisor. `app/templates/core/partials/_painel_campo_abrir.html:1`, `_supervisores_linha.html:14`, `_supervisores_script.html:414-416`.

**Molde para o RED do vínculo 12x36**

- `CaixaAlternaNoNavegadorTest.test_a_caixa_alterna_o_bloco_pelos_carregadores_reais_nas_DUAS_cascas` fornece a fixture e os carregadores. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:388-445`.
- `NavegadorComPortas` serve HTTP local, registra GET/POST reais e permite reter respostas para reproduzir a corrida. `app/core/tests/navegador_com_portas.py:104-174`.
- O molde de teclado e mouse reais já existe em `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, com `com_entrada_chromium`. `app/core/tests/test_smoke_supervisao_campo.py:116-139,883-965`.
- Node/CDP e htmx local estão em `app/core/tests/test_smoke_chromium.py:59,146-185` e `app/core/tests/smoke_feriado_chromium.js:22-25,337-363`.

## 6. Testes que cobram os templates [nao verificado]

| Teste | O que cobra | [nao verificado]
|---|---|
| app/colaboradores/tests/test_fase_12x36_tela.py:320-348,416-432 | Calendário, `hx-target="this"`, âncora, três opções e projeções, script literal do início |
| Mesmo arquivo:535-578,634-648,893-915 | Slot OOB único, um Salvar, `onclick`, `furosAntes`, `vinc-confirm-txt`, zero botão quando há recusa |
| app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:146-218 | Três rádios, três projeções, data declarada igual ao início e à âncora, vigência gravada |
| app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:66-119 | Uma linha de vínculo gravado, um hidden de âncora, rádio marcado e script literal |
| app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:125-228,438-461 | Dias de folga, calendário selecionado, padrão, link, `onchange`, mutante e carregadores reais |
| Mesmo arquivo:466-498 | Contrato de fonte dos seis leitores da rota do vínculo |
| app/core/tests/test_painel_campo.py:619-734,768-785 | Permissões, parcial, textos, contagem, atributos de navegação, dia normalizado, PDF e limite de nove consultas |
| app/core/tests/test_painel_campo_postos.py:232-253 | Contagem de `data-dia-a-dia`, script e cascas |
| app/core/tests/test_smoke_painel_campo.py:53-56,133-205 | Abertura nas duas cascas, mudança de data, Enter na busca, volta, PDF e pedidos |
| app/core/tests/test_smoke_supervisao_campo.py:1057-1170,1191-1287,1487-1528 | Respostas atrasadas, releitura, dia vazio, falha, preservação da busca e retorno |
| app/core/tests/test_smoke_gaveta_do_posto.py:294-317 | Formulário de data, tabela e sequência de pedidos |
| app/core/tests/test_largura_cheia_campo_resolver.py:71-79 | Contagem única do painel e largura nas duas cascas |

Contratos transversais de fonte:

- `app/core/tests/test_contract_template_bem_formado.py:140,162-207` — HTML, atributos, comentários e escape.
- `app/core/tests/test_hx_nao_se_captura_no_load.py:67-79` — resolução de funções `window.hx*` na hora do uso.
- `app/core/tests/test_contract_l8_dialogo.py:80-97,116-162` — diálogos da casa.
- `app/core/tests/test_selo_js_por_posicao.py:14-36` — localização de elementos sem depender da posição.
- `app/core/tests/test_tripwire_modo_app.py:50-71` — autoridade da casca.
- `app/holerite/tests/test_selo_csrf_no_drawer.py:54-80` — CSRF nos formulários HTMX POST.

Os testes atuais de mudança de data usam também `change` sintético. O RED novo precisa digitar tecla por tecla. `app/core/tests/test_smoke_painel_campo.py:53-56`, `app/core/tests/test_smoke_supervisao_campo.py:1201-1203,1246-1248`.

Resultado da execução da suíte [nao verificado]. [nao verificado]

## 7. Estilo e regras

- Não foi localizada política proibindo `onchange` ou `hx-on` na configuração examinada. `Caddyfile:7-19`, `app/config/settings/base.py:54-66`, `app/core/selo_js.py:29-31`. Política efetivamente entregue em produção [nao verificado].
- **L2:** tela e ação consultam a mesma função. `app/docs/LEIS-UI.md:23-25`.
- **L4:** botão só existe quando pode agir. `app/docs/LEIS-UI.md:39-55`.
- **L5:** ação lenta trava o botão e informa o progresso; erro recebe mensagem. `app/docs/LEIS-UI.md:56-66`.
- **L6:** campos do filtro universal seguem contrato único. `app/docs/LEIS-UI.md:68-75`.
- **L8:** diálogo nativo por `alert`, `confirm`, `prompt` ou `hx-confirm` é proibido. `app/docs/LEIS-UI.md:87-90`.

Para erro dentro do formulário existe o padrão `.hx-alert.hx-alert-error` com `role="alert"`. `app/templates/colaboradores/partials/painel_posto.html:28`, `app/static/css/hasner-ponto.css:476-480`.

O componente comum também oferece `showToast(texto, 'erro')` e tratamento de erros HTMX nas duas cascas. `app/templates/core/_dialogo.html:26-74`, `app/templates/base.html:405`, `app/templates/base_app.html:145`.

## leitores:

- Projeção do vínculo — `app/colaboradores/views_fase.py:37-135`.
- Calendário e impacto projetado — `app/escala/services/fase_na_tela.py:188-238`.
- Histórico e dia a dia — `app/core/views_painel_campo.py:74-103,127-150,173-183`.
- Fatos da trilha — `app/core/atos_de_gestao.py:517-519,603`.

## escritores:

- POST do vínculo — `app/colaboradores/views.py:524-539`.
- Vigência e âncora — `app/colaboradores/services/vinculo.py:297-336`.
- Histórico — `app/colaboradores/services/historico_vinculo.py:7-17`.
- Auditoria — `app/colaboradores/services/vinculo.py:402-416`, `app/core/auditoria.py:8-24`.

## decisoes:

Proposta técnica para caber no teto de 60 linhas de produto. Tamanho efetivo [nao verificado].

1. Marcar os três campos identificados e usar tratamento comum no JavaScript existente, carregado por ambas as cascas. `app/static/js/hasner-ui.js`, `app/templates/base.html:83`, `app/templates/base_app.html:77`.
2. Durante a digitação, acumular a alteração. Na saída do campo ou Enter, disparar uma única consulta válida. Na seleção pelo calendário, disparar imediatamente. `app/templates/colaboradores/partials/_fase_12x36.html:47-50`, `app/templates/core/partials/_painel_campo_historico.html:7`, `_painel_campo_dia.html:9`.
3. Cancelar o comportamento de submit do Enter no campo de data. Recusar valor incompleto com mensagem da casa. `app/templates/colaboradores/partials/painel_vinculo.html:151-154`, `app/templates/core/_dialogo.html:26-45`.
4. Guardar a intenção de Salvar no formulário estável, inclusive quando o clique começa antes da perda de foco. Aguardar `htmx:afterSettle` da projeção correspondente à data digitada. `app/templates/colaboradores/partials/_salvar_vinculo.html:1-5`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
5. Após o settle, conferir início, âncora e data declarada, reler o botão atualizado e gerar a confirmação pelo mecanismo existente. Enviar uma vez, se a projeção estiver válida. `app/templates/colaboradores/partials/_fase_12x36.html:20,55`, `_salvar_vinculo.html:5`.
6. O RED deve reter a resposta GET, clicar diretamente em Salvar e comprovar no POST e na trilha a data de 15/12/2026. Repetir com calendário e data incompleta nas duas cascas. `app/core/tests/navegador_com_portas.py:104-174`, `app/colaboradores/services/vinculo.py:383-416`.

Não há decisão nova de regra de negócio necessária para essa correção. `app/colaboradores/services/vinculo.py:96-184`.

**perguntas de lei: 0**

## 28/12 16:58 · sessao 387caae5f43c · - · - · origem=Ronald (tmux)

Inventário estático consolidado, por definição de campo:

- **81 campos de tela**: 69 tags HTML, cinco widgets em templates Django e sete campos implícitos no admin. Há duas declarações adicionais em `app/ponto/forms.py:49-50` sem renderização encontrada.
- Três campos têm o defeito, 13 apresentam mudança sem troca do próprio campo e 65 não apresentam gatilho.
- A lista completa por arquivo, os caminhos de troca e os cinco widgets descobertos foram enviados ao agente principal.

Nenhuma das três telas com defeito possui um par início/fim. O formulário de ausência tem esse par sem gatilho, em `app/templates/ponto/submeter_ausencia.html:37,42`.

O Resolver preserva os próprios campos, mas os desabilita temporariamente durante o GET. O efeito dessa desabilitação sobre a digitação está [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:46-99,228-241`.

## 28/12 16:57 · sessao ed9cb0c30d63 · - · - · origem=Ronald (tmux)

### 5. Cascas e navegador

- Vínculo dedicado em `/colaboradores/vincular/`, na `base.html`, abre o painel por `carregarPainel`, `fetch`, inserção de HTML, execução dos scripts e `htmx.process`. `app/templates/colaboradores/vincular.html:1,136-163`.
- Nas duas cascas, o retrato da folha abre o vínculo pelo drawer genérico. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:12-40`, `app/folha/retrato_folha.py:1162-1164`, `app/templates/folha/_retrato_o_que_fazer.html:79`.
- Gestão de campo usa `/gestao-de-campo/` com `base_tpl` e atalho Histórico. O nome na lista abre o dia a dia e a última atividade do supervisor também abre a gaveta. `app/core/urls.py:48-51`, `app/templates/core/painel_campo.html:1,26-32`, `app/core/views_painel_campo.py:36-61,91-103`, `app/templates/core/partials/_painel_campo_abrir.html:1`, `_supervisores_linha.html:14`.
- Molde do vínculo 12x36 nas três entradas existentes, `CaixaAlternaNoNavegadorTest.test_a_caixa_alterna_o_bloco_pelos_carregadores_reais_nas_DUAS_cascas`. Carrega o painel e fase das views reais, verifica um GET de fase, visibilidade e console. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:388-445`.
- Molde para teclado e mouse reais pelo CDP, `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, com adaptador `com_entrada_chromium`. `app/core/tests/test_smoke_supervisao_campo.py:116-139,883-965`.
- `NavegadorComPortas` usa HTTP local e Client Django na thread do teste, registra GET/POST, campos, status, usuário e templates, permite atrasar respostas. `app/core/tests/navegador_com_portas.py:104-174`. Molde de isolamento e verificação dos POSTs nas duas cascas em `app/core/tests/test_smoke_resolver_portas.py:155-228`.
- Driver Chromium headless via Node/CDP, htmx local 1.9.10. `app/core/tests/test_smoke_chromium.py:59,146-185`, `app/core/tests/smoke_feriado_chromium.js:22-25,337-363`.

### 6. Testes relevantes [nao verificado]

- `test_fase_12x36_tela.py` exige calendário abaixo do select, alvo próprio, âncora, um botão Salvar, três opções/projeções, valor literal do script, slot OOB único, `onclick`, `furosAntes` e `vinc-confirm-txt`. `app/colaboradores/tests/test_fase_12x36_tela.py:320-348,416-432,535-540,634-648,893-915`.
- `test_o207_vinculo_inicio_declarado.py` exige três rádios/projeções, sugestão derivada, data declarada no início e âncora, uma vigência gravada. `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:146-218`.
- `test_o308_a_reabertura_le_o_gravado.py` exige linha única do vínculo gravado com datas, âncora hidden única, script literal e rádio marcado. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:66-119`.
- `test_ui_vinculo_mostra_calendario.py` verifica dias, calendário selecionado/padrão, link, `onchange` das folgas, mutante e a fonte dos seis carregadores da rota. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:125-228,438-498`.
- `test_painel_campo.py` exige parcial sem cascas, linhas e números, textos de vazio e filtro, atributos/URLs normalizados, retorno, PDF e nome escapado. `app/core/tests/test_painel_campo.py:652-734`. Parcial limitado a nove consultas. `:768-785`.
- `test_smoke_painel_campo.py` verifica ambas as cascas, abertura pelo botão/endereço antigo, troca de data, busca Enter, pessoa/conta/supervisor, volta, PDF, sequência de pedidos e console. Usa mudança sintética de data. `app/core/tests/test_smoke_painel_campo.py:53-56,133-205`.
- `test_smoke_supervisao_campo.py` verifica releitura após gravação, respostas atrasadas, dia vazio, manutenção das marcações e falhas da atualização, preservação do texto digitado e retorno. `app/core/tests/test_smoke_supervisao_campo.py:1057-1170,1191-1287,1487-1528`.
- `test_smoke_gaveta_do_posto.py` abertura do Histórico após cancelar busca, form de data e tabela presentes. `app/core/tests/test_smoke_gaveta_do_posto.py:294-317`.

Contratos de fonte transversais incluem `test_contract_template_bem_formado.py:140,162-207` (markup e escape), `test_hx_nao_se_captura_no_load.py:67-79` (resolução de `window.hx*` no uso), `test_contract_l8_dialogo.py:80-97,116-162` (diálogos da casa), `test_tripwire_modo_app.py:50-71` (autoridade da casca), todos em `app/core/tests/`. Também `app/holerite/tests/test_selo_csrf_no_drawer.py:54-80` (CSRF em todo form HTMX POST).

Leitura realizada sem alterar arquivos; execução dos testes [nao verificado]. [nao verificado]

## 28/12 16:57 · sessao 34149d8ae060 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 120 de 120, teste 190 de 190 | proximo: Code certificar RED, mutantes, suíte e smoke | onde: app/core/views_contas_setores.py:205

**Decisões**

- D-1 — Leitor compartilhado por Atividades e Gestão de campo. `app/core/atos_de_gestao.py:586,658`
- D-2 — Atos em ordem decrescente, com conta e pessoa no instante, consultas em lote por tipo. `app/core/atos_de_gestao.py:440,586,598`
- D-3 — Acessos provenientes do LogAuditoria, com assunto, cor e frase próprios. `app/core/atos_de_gestao.py:38,79,606`
- D-4 — Área Atividades na mesma porta de leitura, com atalho ativo. `app/core/views_contas_setores.py:29,48,83,232`
- D-5 — Dia pelo `_dia` existente. `app/core/views_contas_setores.py:237`
- D-6 — Filtros cumulativos pela conta, busca e assunto. `app/core/views_contas_setores.py:206`
- D-7 — Pílulas contadas antes do filtro de assunto. `app/core/views_contas_setores.py:219`
- D-8 — Tabela nas quatro proporções previstas, com empilhamento no celular. `app/templates/core/config/contas_setores.html:23,28`
- D-9 — Textos de vazio e rodapé. `app/core/views_contas_setores.py:227`
- D-10 — Link Atividades na gaveta, preservando a casca. `app/templates/core/config/_contas_setores_conta.html:31`, `app/core/views_contas_setores.py:290`
- D-11 — Formulário GET e envio ao mudar o dia. `app/templates/core/config/_contas_setores_atividades.html:3`

**RED-CERTO**

Mutantes propostos para execução pelo Code. Resultado de cada RED e mutante [nao verificado].

| RED | Trecho correto | Defeito literal a plantar |
|---|---|---|
| A1 | `linhas.extend(Linha(ACESSO, usuario, instante, {}, {}, {}) ...` | Remover o `linhas.extend(...)`. Desaparecem os dois acessos. |
| A2 | `LogAuditoria.objects.filter(ACESSO.quando, usuario_id__in=usuarios, ...)` | `LogAuditoria.objects.filter(usuario_id__in=usuarios, ...)`. Entram registros indevidos. |
| A3 | `atos.atividades(dia, [escolhida] if escolhida else contas)` | `atos.atividades(dia, atos.contas_do_historico())`. Exclui a conta com ficha própria. |
| A4 | `if ligacao.inicio <= instante and (ligacao.fim is None or instante < ligacao.fim):` | `if ligacao.fim is None:`. Atribui os atos à pessoa atual. |
| A5 | `numeros = Counter(a['assunto'] for a in linhas)` | `numeros = Counter(a['assunto'] for a in filtro.aplicar(linhas, {'estado': estado}, leitor=leitor))`. Contadores ficam restritos ao assunto ativo. |
| A6 | `fuso = timezone.get_default_timezone()` | `fuso = timezone.get_fixed_timezone(0)`. O acesso das 23h30 sai do dia civil. |
| A7 | `nomes[dono[1]]` | `LigacaoConta.objects.filter(colaborador_id=dono[1]).first().colaborador.nome`. Introduz consultas por ato. |
| A8 | `'Nenhuma atividade neste dia com esse filtro.' if campos or escolhida else atos.DIA_VAZIO.capitalize()` | `atos.DIA_VAZIO.capitalize()`. Perde o vazio filtrado. |
| A9 | `extra={'app': '1'} if modo_app(request) else {}` | `extra={}`. Perde a casca app. |
| A10 | `onchange="this.form.requestSubmit()"` | Remover o atributo `onchange`. Mudar o dia deixa de navegar. |

A1–A9 estão em `app/core/tests/test_contas_setores_atividades.py:43`. A10 amplia o smoke existente em `app/core/tests/test_smoke_contas_setores.py:66,121`.

**Testes antigos alterados** [nao verificado]

- `test_R9_U9_compara_e_recarrega_nas_duas_cascas`, ampliado para percorrer Atividades em 1440 e 375 px, nas duas cascas. `app/core/tests/test_smoke_contas_setores.py:121`

**Vizinhos**

- Histórico, gaveta e PDF da Gestão de campo continuam consumindo `dia_a_dia`. `app/core/views_painel_campo.py:76,135,188`
- `_ler_atos` conserva sua assinatura. `app/core/atos_de_gestao.py:527`
- Nenhum ajuste adicional identificado nas enumerações consultadas. Compatibilidade integral [nao verificado].

**Conferência pendente**

- AST dos quatro arquivos Python conferido e `git diff --check` sem apontamentos.
- Execução dos RED, mutantes, igualdade das consultas, suíte, navegador real e comparação visual [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/atos_de_gestao.py:586, testemunha=leitor compartilhado da Gestão de campo, RED=A1 a A10, quem-mais-le=Histórico, gaveta, PDF e Atividades, juizes novos=0, padrao=Single Source of Truth.

## 28/12 16:57 · sessao 944a626922b9 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 4865582677e5c53dbce7eaca8609793ead0a8063 | proximo: devolver ao Ronald conforme x_1 | onde: app/ponto/signals.py:173

## Bloqueios da volta

1. **Selfie em dia sem célula gera aviso 1 em dobro.** O primeiro INSERT da batida emite 1. A API anexa a selfie, salva novamente a batida e dispara o cartório. O juiz dos dias inclui a própria marca mesmo quando seu dia permanece igual. O segundo aviso recebe outro UUID. `app/api/views.py:667,773`; `app/ponto/registro_batida.py:388,480`; `app/ponto/turnos.py:3272-3275`; `app/ponto/signals.py:113-117,173-178`; `app/chamados/services/avisos_resolver.py:7-11`.
   - RED: ampliar `test_pwa_com_foto_nao_cria_disputa_de_foto`, garantindo dia sem célula, foto gravada e exatamente um aviso 1. `app/api/tests/test_api_bater_pwa.py:98-109`.
   - Regressão da volta, no encontro dos bloqueios anteriores 2 e 3. Acrescenta uma emissão síncrona redundante no chão. `app/chamados/services/lista_resolver_lavrada.py:382-386`.

2. **Aviso 1 da primeira batida pode nascer fora da transação do fato.** O POST real chama `registrar_batida` em autocommit. O contexto `_batida_que_agenda_mensal` apenas manipula um `ContextVar`. O INSERT da batida precede o sinal, cujo aviso abre outra transação. `app/config/settings/saas.py:83-92`; `app/api/views.py:400-402,667`; `app/ponto/registro_batida.py:31-39,230-233`; `app/chamados/services/lista_resolver_lavrada.py:382-386`.
   - RED: ampliar `test_r16_aviso_dentro_da_transacao_do_ato` para executar a porta em `TransactionTestCase`, sem atomic externo, e conferir a transação dos dois INSERTs. O teste atual fornece a transação que falta na porta. `app/chamados/tests/test_avisos_resolver_chamados.py:472-477`.
   - Classe distinta, introduzida na cura do bloqueio 3. Viola a entrega obrigatória de atomicidade do aviso. `app/docs/CORTES.md:2495`; `CLAUDE.md:166-170`.

## Conferência dos três bloqueios anteriores

- **Rótulo fechado na classe.** SILENCIO, REABERTURA, RETRATACAO e ABSORCAO chegam ao escritor comum e recebem 12. RESPOSTA conserva 11. As linhas auxiliares de projeção são excluídas da classificação quando existe ato efetivo. `app/chamados/models.py:2372,2567,3999,5361-5366`; `app/chamados/services/disputa_emissao.py:1871`; `app/chamados/services/materializacao.py:1265`.
- **Selfie:** o aviso 2 indevido foi retirado. A foto recebida que resolve uma pendência continua produzindo resposta e validação pelas respectivas portas. `app/ponto/registro_batida.py:391-393`; `app/api/views.py:848-859`; `app/api/foto_recebida.py:86-97`.
- **Dia sem escala:** o cartório reutiliza a consulta existente. Emite somente no ramo de célula inexistente, para dias do fato, preservando os retornos de futuro e turno aberto. `app/ponto/signals.py:113-142`; `app/ponto/services/cartorio.py:2443-2449,2480-2486`.
- **Falha do aviso:** INSERT e sinal de falha têm isolamento próprio. A guarda escrita provoca erro SQL e exige preservação da retratação e da trilha. `app/chamados/services/lista_resolver_lavrada.py:382-401`; `app/chamados/tests/test_avisos_resolver_chamados.py:154-170`.
- **Trava do consumidor:** consulta, ordem, limite e `skip_locked` preservados. O atomic interno usa `savepoint=False` dentro da fotografia já transacional. A renomeação não altera a tabela travada. `app/chamados/services/lista_resolver_lavrada.py:288-300,459-469,512-518`.

## REDs

- Rótulo cairia com 11 em vez de 12. Selfie cairia pela presença de 2. `app/chamados/tests/test_c7_tela_admin_encerra.py:290-296`; `app/api/tests/test_api_bater_pwa.py:98-109`.
- Dia sem célula cairia pela frase envelhecida e ausência de 1. Retratação, exclusão, falha de emissão e rollback também cobram o novo aviso. `app/chamados/tests/test_avisos_resolver_chamados.py:116-131,154-194,472-477`.
- R4/R5 são guardas negativas, compatíveis com o código antigo. Os selos cobram número de INSERTs, seus três SQL e os tetos restantes. `app/chamados/tests/test_avisos_resolver_chamados.py:133-152`; `app/ponto/tests/test_selo_chokepoint_escrita.py:324-335,403,437,449,564-570`.

## Fila preservada — dono B2

- Atribuição concorrente da fotografia consolidada. `app/chamados/management/commands/backfill_fio_morto_e4b.py:576-580`.
- Cobertura conjunta de conflito, falha, savepoint e dois colaboradores. `app/chamados/tests/test_avisos_resolver_chamados.py:412-484`.
- Devolução de acervo, validação conjunta e rollback da retratação. `app/chamados/tests/test_avisos_resolver_chamados.py:326-383`.
- Agregação de INSERTs, redundâncias entre atos e cobertura dos tipos. `app/chamados/services/avisos_resolver.py:14-22`; `app/chamados/services/fio.py:2009-2012`.

Execução individual dos REDs, latência, produção e identidade Git da cópia [nao verificado].

## 28/12 16:56 · sessao 69190694326b · DATA-DIGITADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: conferir saldo da gaveta antes do construtor | onde: app/docs/CORTES.md:3019

**DIVERGENCIA**

- O aval inclui o Dia a dia no conserto. O corte anterior manda a “cura junto da proxima mudanca daquela gaveta”. O saldo continua registrado, e a gaveta inclui justamente o parcial que será alterado. Menor correção: incluir a cura pendente no escopo ou dispensá-la expressamente por corte. app/docs/CORTES.md:3019, app/docs/BACKLOG.md:3078, app/templates/core/partials/_supervisor_gaveta.html:32.

**OBSERVACAO**

1. A dispensa do contrato e do bloqueio pela ENTRADA-DE-OBRA é literal no aval fornecido. CLAUDE.md:255-283.
2. Confirmado: `data_declarada` dispara `change` e substitui o próprio bloco. app/templates/colaboradores/partials/_fase_12x36.html:47-49.
3. Confirmado também no Histórico e no Dia a dia. app/templates/core/partials/_painel_campo_historico.html:2-8, app/templates/core/partials/_painel_campo_dia.html:8-9, app/templates/core/partials/_supervisores_script.html:736-755.
4. O painel de vínculo tem início da apuração e âncora, sem campo de fim. app/templates/colaboradores/partials/painel_vinculo.html:172-189.
5. Há candidato com duas datas na tela Resolver. A mudança dispara busca e desabilita os campos, embora preserve o formulário. Deve entrar na investigação da classe. app/templates/chamados/resolver.html:35-41, app/templates/chamados/partials/_js_resolver.html:63-96,229-239.
6. FRONT SEM SMOKE não alcança os três parciais citados. Alcançará eventual alteração em `static/js/`, service worker, bases ou seus includes. app/docs/LEIS.md:101, .claude/skills/front-ui/SKILL.md:15-16.
7. O rito proposto é compatível. Nomear o padrão antes da construção e respeitar os 30 minutos do comboio, com bateria por árvore certificada. CLAUDE.md:62-70, app/docs/CORTES.md:3120-3129.

**NAO VERIFICADO**

- Registro do novo aval na cópia, reprodução no Chromium, impacto em produção e identidade da tela mencionada com início e fim. [nao verificado]

## 28/12 16:56 · sessao 8dfbe4d5ab01 · - · - · origem=Ronald (tmux)

### Vínculo, gatilho e gravação

- **TEM O DEFEITO** em `data_declarada`. O `change` faz GET com `modo_inicio=declarada`, mês, ano, âncora e template, substituindo o próprio `#fase-PK` por `outerHTML`. `app/templates/colaboradores/partials/_fase_12x36.html:2-5,47-50`.
- O campo externo `data_inicio` dispara o mesmo GET por `change from:#vinc-inicio-PK`, mas permanece fora do alvo. **TEM MUDANÇA MAS NAO TROCA O PROPRIO CAMPO**. `app/templates/colaboradores/partials/painel_vinculo.html:170-185` e `_fase_12x36.html:4`.
- A rota GET apenas lê e projeta. `app/colaboradores/urls.py:15`, `app/colaboradores/views_fase.py:37-135`, `app/escala/services/fase_na_tela.py:188-238`.

### POST e trilha

- `data_inicio` vem do campo externo, atualizado pelo script após a troca. `data_ancora` vem do hidden interno. `confirm_txt` vem do hidden preenchido pelo clique em Salvar. `app/templates/colaboradores/partials/painel_vinculo.html:178-185`, `_fase_12x36.html:20,55`, `_salvar_vinculo.html:4-6`.
- O POST passa esses valores ao juiz. `modo_inicio` e `data_declarada` são consumidos pelo GET, enquanto o POST lê `modo` e as datas já projetadas. `app/colaboradores/views.py:524-539`, `app/colaboradores/services/vinculo.py:96-184`, `app/colaboradores/views_fase.py:86-100`.
- O executor cria ou atualiza a vigência com início e âncora explícitos. O histórico grava de/para, início, turno, autor, motivo, vigência e observações com `confirm_txt` e impacto calculado. A auditoria grava criação ou alteração com fotografia final das datas. `app/colaboradores/services/vinculo.py:297-336,383-416`, `app/colaboradores/services/historico_vinculo.py:7-17`, `app/core/auditoria.py:8-24`.

### Ordem htmx

As duas cascas carregam htmx 1.9.10 da CDN em `app/templates/base.html:19` e `app/templates/base_app.html:19`.

A versão local de teste processa primeiro OOB (`je → Ce → Ee`), depois o alvo principal (`Fe`), e finalmente executa os scripts no settle (`m → Oe → Nt → At`) após `htmx:afterSwap`. O atraso padrão é 20 ms. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

O botão novo pode aparecer antes de o script atualizar `data_inicio`. `app/templates/colaboradores/partials/_fase_12x36.html:55,61`, `_salvar_vinculo.html:1-6`. A fila de `hx-sync` também pode ser liberada antes desse settle. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

### Decisões propostas

- Marcar apenas os campos que se substituem. Distinguir teclado de calendário com eventos delegados, disparando a projeção na saída, no Enter ou imediatamente na escolha do calendário.
- Enter cancela o submit e confirma a projeção. Validar a data antes do disparo.
- Preservar a intenção de Salvar no formulário estável enquanto a projeção termina. No `htmx:afterSettle`, reler as datas, o botão OOB e a confirmação e enviar uma única vez, se a projeção válida corresponder à data digitada.
- Data incompleta, erro ou veto impedem o POST e mostram a mensagem da casa.
- Validar a sequência, incluindo clique direto em Salvar, com teclado e calendário no Chromium das duas cascas. Implementação e resultado desses testes [nao verificado]. [nao verificado]

## 28/12 16:53 · sessao b0d956886add · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | A marca precisa sair de `last_login`, entrar na sessão em toda autenticação e alcançar também o painel público, cuja configuração hoje não instala o core | proximo: fechar o desenho da migration pública e construir pelo escritor único | onde: app/colaboradores/mixins.py:269-288; app/config/settings/saas.py:22-50

## 1. A marca hoje

**Usos como marca de senha provisória, que mudam**

- Juiz `precisa_trocar_senha`, que distingue colaborador de usuário sem colaborador. `app/colaboradores/mixins.py:269-288`.
- Redefinição administrativa apaga `last_login`. Criação de conta também o deixa nulo expressamente. `app/core/credenciais.py:252-261; app/core/views_usuarios.py:308-325`.
- As três portas de troca pelo dono preenchem `last_login` quando vazio. `app/core/views.py:307-315; app/api/views.py:2943-2947; app/api/views_core.py:1249-1253`.
- Testes que usam o campo como prova da obrigação. `app/core/tests/test_criar_usuario_senha.py:33; app/core/tests/test_novo_usuario_admin.py:91; app/core/tests/test_u3c_ficha_acoes.py:32`.

**Usos como data de acesso**

- Lista antiga e tela Contas e setores. `app/templates/core/config/usuarios_ad.html:62,78; app/core/views_contas_setores.py:113`.
- Painel situacional, placar, ficha e vínculo. `app/colaboradores/services/situacional.py:226-227,260,266; app/core/management/commands/lavrar_placar_situacional.py:66-71; app/templates/colaboradores/partials/_ps_linha.html:10; app/templates/colaboradores/partials/painel_colaborador.html:134-137; app/templates/colaboradores/partials/painel_vinculo.html:115-118`.
- Sinal de onboarding por primeiro acesso. `app/colaboradores/signals.py:99-102`.
- Deslogados, pautas e levantamento por comando. `app/ponto/services/deslogados.py:73-89,177-184; app/ponto/services/pautas_dos_deslogados.py:43; app/ponto/management/commands/lavrar_deslogados.py:63`.
- Testes de data continuam válidos. `app/core/tests/test_selo_placar_situacional.py:46-50; app/core/tests/test_contas_setores_sombra.py:56; app/colaboradores/tests/test_situacional_um_montador.py:78; app/ponto/tests/test_lista_viva_dos_deslogados.py:110-116,152,187,232`.
- Implementação interna do Django que atualiza a data no login [nao verificado].

## 2. Portas de entrada

| Porta | Situação e mudança necessária |
|---|---|
| Site | Consulta o juiz antes de `login()`. Passar a usar o resultado guardado na sessão pelo sinal. `app/core/views.py:58-76` |
| `/admin/` do site | Autenticação pelo Django. O sinal é a entrada comum. `app/config/urls.py:24; app/core/signals.py:53-81` |
| `/admin/` público | Entrada também usada para `/painel/` e `/painel/novo/`. Precisa de tratamento no schema público. `app/config/urls_public.py:7-12; app/tenants/views.py:21-43` |
| WebView | Consome token temporário, chama `login()` e grava dados da plataforma na sessão. `app/core/views.py:1247-1287` |
| API saas_ui | Emite JWT também para gestão sem colaborador. Conferir marca antes da emissão. `app/api/views.py:216-260` |
| API saas_core | Mesma mudança. `app/api/views_core.py:197-240` |
| Renovação JWT | Acrescentar a conferência antes da emissão na próxima renovação, nas duas portas. `app/api/views.py:79-144; app/api/views_core.py:129-194` |
| Troca por API | Emite novos tokens depois da troca. Limpar a marca antes dessa emissão. `app/api/views.py:2883-2957; app/api/views_core.py:1189-1263` |
| Emissão de token WebView | Já confere a credencial sob trava. Impedir emissão para gestão marcada. `app/api/views.py:3019-3050` |
| Personificação de diagnóstico | `health_crawl` monta sessão diretamente com usuário, backend e hash. Precisa do mesmo carimbo. `app/core/management/commands/health_crawl.py:78-101` |

- Aproveitar `_guardar_colab_na_sessao`, que já consulta o colaborador no `user_logged_in`. Guardar ali também a marca, inclusive nas entradas pelo admin e WebView. `app/core/signals.py:53-81`.
- Outro receptor existente encerra sessões anteriores de staff. `app/core/signals.py:46-52; app/core/views.py:31-44`.
- Outra personificação oferecida ao usuário ou chamada de `login()` em produção [nao verificado].

## 3. A cobrança

- Hoje, a cobrança por página está no dashboard. Glossário, manual, busca e admin escapam dessa guarda. `app/core/views.py:92-108,142-148,336-343; app/config/urls.py:24`.
- O levantamento estático encontrou 353 funções decoradas com `login_required`, das quais 351 não contêm essa cobrança explícita. Existem 429 declarações de rota nos módulos de tela, incluindo POST, JSON e gavetas. Quantidade exata de páginas HTML acessíveis por determinada conta [nao verificado].
- **Recomendação:** middleware próprio, depois de `AuthenticationMiddleware`, lendo a marca da sessão. O middleware de plataforma tem outra política e isenta API e WebView. `app/config/settings/base.py:54-67; app/core/middleware.py:240-289`.

Passagens permitidas:

- Trocar senha, sair, estáticos, manifesto, service worker e `/hora/`. `app/core/urls.py:23-30; app/core/middleware.py:249; app/core/views.py:17-29`.
- `/admin/logout/` e encaminhamento de `/admin/password_change/` à troca da casa. No public, essa rota precisa nascer. `app/config/urls.py:24; app/config/urls_public.py:7-12`.
- Página comum recebe redirecionamento. HTMX recebe `HX-Redirect`. JSON e POST recebem recusa com motivo, sem executar a ação. Há molde de resposta HTMX em `app/core/respostas.py:176-186`.

**Pedidos de fundo do template base**

| Pedido | Efeito atual da recusa |
|---|---|
| Service worker | Erro no console na instalação ou atualização. `app/static/pwa.js:14-30` |
| `/hora/` | Faz parse de JSON sem conferir status. Resposta sem timestamp pode produzir `NaN`. `app/static/pwa.js:83-96` |
| Sincronização de batidas | Própria de colaborador. HTTP 400 retira da fila, 403 mantém. `app/static/pwa.js:127-177,329-346` |
| Push, inscrição, recusa de push | Falha no console ou tratamento silencioso, conforme pedido. `app/static/pwa.js:239-270` |
| Ping de localização | Falha silenciosa. `app/static/pwa.js:386-422` |
| Copiloto e pautas | Pedidos disparados ao abrir ou agir no painel. Exibem erro em casos de recusa. `app/templates/core/_copiloto.html:173,219,239,328-364,502,560,636` |
| Gaveta | Pode acusar sessão expirada ou erro HTTP em vermelho. `app/templates/core/_drawer_generico.html:25-49` |
| Cobrança por botão | Toast de erro. `app/templates/chamados/partials/_js_cobranca.html:51-59` |

- Menor saída para a tela marcada é aproveitar seu formulário e suprimir menu, copiloto e fundos dispensáveis, deixando sair visível. `app/templates/core/trocar_senha.html:1-86; app/templates/base.html:16-20,405-418`.
- SSE precisa de guarda própria, pois roda fora do middleware Django. `app/sse_server.py:31-47,68-101`.

## 4. Quem é conta de gestão

Há predicados diferentes:

- `is_admin_user` reconhece staff, superusuário ou grupo administrativo. Tem forma `Q` para consulta em lote. `app/api/login_helpers.py:88-99`.
- `contas_de_gestao` acrescenta conta ativa e ausência de `Colaborador.usuario`. É o predicado mais próximo do corte. `app/colaboradores/services/estrutura.py:326-337`.
- Atividades usa universo histórico mais amplo, incluindo contas inativas e anteriormente ligadas. `app/core/atos_de_gestao.py:593-600`.

| Caso | Tratamento recomendado |
|---|---|
| Staff com colaborador próprio | Preservar `deve_trocar_senha`. `app/colaboradores/mixins.py:269-288` |
| Gestão sem LigacaoConta | Entra no universo da marca. `app/colaboradores/services/estrutura.py:326-337` |
| Conta ligada por LigacaoConta | A ligação identifica quem usa a conta de gestão. `app/colaboradores/models.py:670-690` |
| Superusuário sem colaborador próprio | Entra na marca, sujeito à CHAVE. `app/docs/CORTES.md:2886` |
| Admin e sistema | Preservar a proteção especial contra bloqueio. `app/docs/CORTES.md:2893; app/core/management/commands/garantir_user_sistema.py:12-39` |
| Conta public | Gestão sem consulta à tabela de colaboradores. A CHAVE já trata essa ausência. `app/core/credenciais.py:77-80; app/core/tests/test_chave_contas.py:594-612` |

## 5. Escritores de senha e conta

- Criação antiga pela tela embed usa `_criar_usuario_sistema`. Aceita senha digitada de seis caracteres ou gera 12 caracteres alfanuméricos. A porta clássica redireciona. `app/core/views_usuarios.py:78-79,286-346`.
- Criação e alteração pelo Django admin têm caminhos próprios. `app/core/admin.py:114-174`.
- Provisionamento de tenant cria superusuário com senha digitada. Hoje exige senha presente. `app/tenants/services.py:5-19; app/tenants/bootstrap.py:14-40; app/tenants/views.py:43-65`.
- Redefinição pela ficha chama `resetar_senha_de_sistema`. A promoção existente também usa esse escritor quando a conta não tem colaborador próprio. `app/core/views_usuarios.py:368-372; app/core/credenciais.py:252-275`.
- A promoção de conta com colaborador próprio chama o escritor da senha temporária pessoal. Preservar esse caminho. `app/core/credenciais.py:264-275`.

**Validadores atuais**

| Porta | Regra atual |
|---|---|
| Site | Senha atual, mínimo 6, confirmação. Permite repetir. `app/core/views.py:283-305` |
| API ui | Campos, senha atual, mínimo 6, confirmação, diferença da atual. `app/api/views.py:2883-2940` |
| API core | Mesmas regras. `app/api/views_core.py:1189-1246` |
| Criação antiga | Mínimo 6 para senha digitada. `app/core/views_usuarios.py:307-315` |
| Django | Configura mínimo 8, similaridade, senhas comuns e numéricas. Execução interna dos formulários [nao verificado]. `app/config/settings/base.py:148-156` |

- Mensagem do CPF aparece no formulário, na dica do campo e nas recusas do servidor. `app/templates/core/trocar_senha.html:14-22,44-51; app/core/views.py:291-294,304-305; app/api/views.py:2899-2906,2935-2937; app/api/views_core.py:1205-1212,1241-1243`.

## 6. Registro de escritores e selos

- Declarar o modelo em `app/core/models.py`, família `cadastro` e porta exclusiva `core/credenciais.py` no registro. `app/core/portas.py:40,82-90,458-477`.

| Selo | O que cobra |
|---|---|
| `test_chokepoint_cadastro_gate` | Escrita apenas nas portas declaradas. `app/core/tests/test_chokepoint_cadastro_gate.py:27-39,52-72` |
| `test_censo_escritas` | Modelo real, família válida e caminhos existentes no disco. `app/core/tests/test_censo_escritas.py:298-335,354-359` |
| `test_bug116_credencial_deixa_trilha` | Uma porta de escrita de credencial e caminho até `_trilha`. `app/core/tests/test_bug116_credencial_deixa_trilha.py:159-220` |
| `test_contract_trilha` | Escritor único de LogAuditoria. `app/core/tests/test_contract_trilha.py:57-68` |
| `test_contract_settings_herdam` | Middleware herdado pelos perfis de produção. `app/core/tests/test_contract_settings_herdam.py:66-110` |
| `test_selo_log_nao_e_cego` | Middleware de contexto presente e depois da autenticação. `app/core/tests/test_selo_log_nao_e_cego.py:103-137` |
| `test_selo_erro_com_mensagem` | Recusas JSON com mensagem. `app/core/tests/test_selo_erro_com_mensagem.py:31-90` |
| `test_contract_portas` e `test_rota_pede_sessao` | Guardas das portas, POST e rotas públicas declaradas. `app/core/tests/test_contract_portas.py:15-51; app/core/tests/test_rota_pede_sessao.py:255,318,333,339` |
| `test_acesso_nunca_em_lote` | Escrita letal de credencial estreitada por identificador único. `app/core/tests/test_acesso_nunca_em_lote.py:116-157` |
| `test_logauditoria_acao_larga` | Verbos de trilha livres dentro do campo. `app/core/tests/test_logauditoria_acao_larga.py:21-34` |
| Inventário pessoal | Detecta novas colunas pessoais sem regra de tratamento. `bin/inventario_pessoal_dos_modelos.py:52-93; bin/tests/test_inventario_pessoal_no_commit.sh:10-28,52-63` |
| `test_e4b_c12_selo` | Enumera migrations que escrevem `status_local`. A marca fica fora desse campo. `app/chamados/tests/test_e4b_c12_selo.py:120-165` |

- Selo geral que enumere nominalmente todas as tabelas e todas as migrations, além dos controles acima [nao verificado].

## 7. Migration

- Próxima na cópia: **0019**, após `0018_carga_semanal`. Dependência adicional em `colaboradores.0059_ligacao_conta` e no modelo de usuário. `app/core/migrations/0018_carga_semanal.py:37-40; app/colaboradores/migrations/0059_ligacao_conta.py:8-11`.
- Usar `apps.get_model`, alias do schema editor, consulta em lote e `bulk_create`. Há molde de semeadura e reversão em `app/core/migrations/0018_carga_semanal.py:20-33,98`.
- A trilha usa `modelo='User'`, `objeto_id=User.pk`, `criado_em` e os verbos:

  - `criar_usuario_adm`. `app/core/views_usuarios.py:324-329`.
  - `reset_senha_adm`. `app/core/credenciais.py:252-261`.
  - `senha_trocada_pelo_dono`. `app/core/credenciais.py:310-318`.

- Proposta de semeadura: obter o universo ativo sem login pessoal, ordenar seus eventos por data e PK, marcar criação/reset a partir de 10/09/2026 sem troca posterior e unir ao conjunto com `last_login` nulo. Contar contas anteriores separadamente. Os campos e índices permitem essa leitura em lote. `app/core/models.py:349-379; app/api/login_helpers.py:88-99`.

**Impedimento no public**

- `core` e `colaboradores` pertencem somente a `TENANT_APPS`. O public contém auth, admin e sessões. O deploy atualmente migra com `--tenant`. `app/config/settings/saas.py:22-53,93; bin/deploy.sh:166-187,295`.
- Recomendo roteamento seletivo da tabela nova e de seu `RunPython`, além da migration pública pela porta de deploy. A semeadura do public deve dispensar consultas a colaboradores e à trilha indisponível nesse schema. A execução e a presença física das tabelas [nao verificado]. [nao verificado]
- Provar isolamento, aplicar, reverter e reaplicar. `app/tenants/test_isolamento.py:28-38,63-94; app/core/tests/test_carga_semanal.py:487-504`.

## 8. Desligamento

- Ponto único em `_efetivar`, junto ao bloqueio pessoal, dentro da transação usada tanto no imediato como no agendado. `app/colaboradores/services/desligamento.py:156-186,212-232`.
- Ordem recomendada: colaborador, contas em ordem de PK e ligação viva. Reler o vínculo sob trava. `app/colaboradores/services/colaborador.py:72-82; app/core/credenciais.py:64-85; app/colaboradores/models.py:670-690`.
- **Atenção à concorrência:** `ligar_conta` confere a situação antes de travar a conta, enquanto `desligar_conta` trava primeiro a ligação. Harmonizar esses caminhos com a nova ordem. `app/colaboradores/services/estrutura.py:408-433,448-467`.
- Novo escritor de bloqueio absoluto e idempotente em `credenciais.py`, com trilha estrita `evento(..., estrito=True)`. O escritor atual de auditoria aceita falha. `app/core/credenciais.py:91-95,278-287; app/core/observ.py:94-110; app/core/auditoria.py:18-25`.
- Mensagem final nasce na view a partir do resultado do serviço. Acrescentar a conta bloqueada ou poupada ao retorno. `app/colaboradores/views.py:1726-1735; app/colaboradores/services/desligamento.py:185-186`.
- Histórico efetivado e trilha estrita já possuem local próprio. O cron chama o mesmo serviço. `app/colaboradores/services/desligamento.py:259-270; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45-61`.
- Reativação trata o login pessoal. Conservar esse alcance. `app/colaboradores/services/desligamento.py:318-339`.

## 9. Derrubar sessões

| Credencial | Efeito da redefinição |
|---|---|
| Sessão Django | Cai na próxima requisição pela mudança do hash da senha. `app/core/credenciais.py:295-321` |
| WebView pendente | Token tem validade temporal própria. A promoção já o inutiliza expressamente. Reutilizar no reset. `app/core/models.py:386-399; app/core/credenciais.py:264-275` |
| SSE aberto | Verifica validade temporal na abertura. Precisa de tratamento para encerrar conexão após redefinição. `app/sse_server.py:31-47,68-101` |
| JWT carimbado | A versão baseada na credencial detecta a mudança. `app/api/credencial.py:105-117` |
| JWT legado | Depende da observação da versão e do `iat`. `app/api/credencial.py:79-137` |

- Para SSE, apagar sessões do alvo na redefinição e conferir sua sobrevivência durante a conexão. Há scanner de sessões existente. `app/core/views.py:31-44; app/sse_server.py:68-101`.
- Publicação do processo SSE precisa entrar no pedido, pois o deploy recarrega três cascas. `bin/deploy.sh:335-338`.
- Replay obrigatório de 50 credenciais reais na sombra, antes e depois. `app/docs/CORTES.md:565; app/config/crons.py:1055-1060`.

## 10. Testes [nao verificado]

| Teste | Mudança e invariantes | [nao verificado]
|---|---|
| `test_u3c_ficha_acoes` | Semear acesso anterior, exigir marca e preservar a data. Manter senha retornada, dados, toggle e guarda da própria conta. `app/core/tests/test_u3c_ficha_acoes.py:17-48` |
| `test_criar_usuario_senha` | Ambas as criações nascem marcadas. Recusar seis e sete caracteres. Senhas gerada e digitada continuam autenticando. `app/core/tests/test_criar_usuario_senha.py:28-45` |
| `test_novo_usuario_admin` | Exigir marca. Preservar grupos, guardas de superusuário e duplicidade. `app/core/tests/test_novo_usuario_admin.py:50-91` |
| `test_contrato_trocar_senha` | Integralmente verde, inclusive mensagens de CPF do colaborador, ordem dos ramos, mínimo atual, tokens novos e antigos recusados. `app/core/tests/test_contrato_trocar_senha.py:63-168` |
| `test_bug116_credencial_deixa_trilha` | Preservar trilha sem segredo, queda de outra sessão e escritor único. Incluir marca e bloqueio na prova de trilha. `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-220` |
| `test_chave_contas` | Preservar todas as guardas de privilégio, concorrência, admin público e revogação na promoção. Adaptar a expectativa de reset pela ficha para conta com login pessoal. `app/core/tests/test_chave_contas.py:165-195,341-344,425-477,524-628,738-754,826-851,928-944` |

## 11. Tamanho

Estimativa por item do aval, incluindo os selos diretamente afetados. **[nao verificado]**

| Item | Produto | Testes | [nao verificado]
|---|---:|---:|
| 1. Marca, escritor e migration | 95–125 | 90–115 |
| 2. Entradas, middleware, tela e SSE | 105–140 | 140–175 |
| 3. Redefinir, Exigir e revogação | 45–65 | 65–85 |
| 4. Validação das senhas | 30–45 | 45–60 |
| 5. Desligamento e concorrência | 65–90 | 90–115 |
| Roteamento e troca no public | 45–75 | 50–75 |
| **Total** | **385–540** | **480–625** |

O teto de 400/550 é apertado. Menor desenho que preserva o Pronto: reaproveitar o sinal, formulário de troca, escritor de credenciais, invalidação WebView existente e histórico de desligamento. Exigir fica como serviço. As telas T1/T2 conservam os itens reservados no aval. `app/core/signals.py:53-81; app/core/credenciais.py:264-275; app/templates/core/trocar_senha.html:1-86; app/colaboradores/services/desligamento.py:259-270`.

Se ultrapassar o teto mesmo com esse desenho, separar a infraestrutura pública em pouso preparatório é o menor corte possível. Autorização para dividir o pouso definido em x_1 [nao verificado]. [nao verificado]

---

**leitores:**

- Juiz da senha. `app/colaboradores/mixins.py:269-288`.
- Entrada e sessão. `app/core/views.py:58-76,1247-1287; app/core/signals.py:53-81`.
- APIs e renovação. `app/api/views.py:79-144,216-260; app/api/views_core.py:129-194,197-240`.
- SSE. `app/sse_server.py:31-47,68-101`.
- Gestão e ligação. `app/api/login_helpers.py:88-99; app/colaboradores/services/estrutura.py:326-337`.
- Trilha de gestão. `app/core/atos_de_gestao.py:376-382,593-600`.

**escritores:**

- Credenciais e promoção. `app/core/credenciais.py:252-321`.
- Criação atual. `app/core/views_usuarios.py:286-329`.
- Django admin. `app/core/admin.py:151-174`.
- Bootstrap. `app/tenants/bootstrap.py:14-40`.
- Ligação e desligamento. `app/colaboradores/services/estrutura.py:408-475; app/colaboradores/services/desligamento.py:212-270`.
- Trilha estrita. `app/core/observ.py:94-110`.

**decisoes:**

- Tabela pequena e independente, com unicidade por conta, autor e instante da marca. Escrita runtime exclusiva em `credenciais.py`. `app/core/portas.py:458-477`.
- Compor o predicado existente de gestão com ausência de login pessoal. A marca persiste entre entradas até troca pelo dono. `app/api/login_helpers.py:

[truncado em 20000 de 21462 caracteres]

## 28/12 16:51 · sessao 985824298236 · - · - · origem=Ronald (tmux)

- Registro do escritor em `app/core/portas.py:9-16,40,82-90,458-477`, declarando a entidade em `FAMILIA_DE` e `PORTAS['cadastro']`.
- Selos de modelos e escritores em `app/core/tests/test_censo_escritas.py:298-335,354-359`, `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52-72` e `app/core/tests/test_bug116_credencial_deixa_trilha.py:159-220`.
- Migração seguinte 0019, dependente de core 0018 e colaboradores 0059. Usar modelos históricos e alias da conexão, conforme `app/core/migrations/0018_carga_semanal.py:20-40,98` e `app/colaboradores/migrations/0059_ligacao_conta.py:8-11`.
- Semear em lote pela última ocorrência de `reset_senha_adm` ou `criar_usuario_adm`, confrontada com `senha_trocada_pelo_dono`, usando modelo `User`, objeto_id e criado_em. `app/core/credenciais.py:91-95,252-261,315-318`, `app/core/views_usuarios.py:324-329`, `app/core/models.py:349-379`.
- Impedimento de esquema público. Core e colaboradores são exclusivamente tenant; deploy migra somente tenant. O painel público não tem rota de troca própria nem tabela de colaboradores. `app/config/settings/saas.py:22-53,93`, `bin/deploy.sh:166-187,295`, `app/config/urls_public.py:1-13`, `app/core/tests/test_chave_contas.py:594-612`. É necessário decidir a migração seletiva da marca em public e o correspondente deploy.
- Selos adicionais de trilha, middleware, verbos, inventário e migrations em `app/core/tests/test_contract_trilha.py:57-68`, `test_contract_settings_herdam.py:66-110`, `test_selo_erro_com_mensagem.py:31-90`, `test_auditoria_seletor_de_acao.py:32-59`, `test_acesso_nunca_em_lote.py:116-157`, `bin/inventario_pessoal_dos_modelos.py:52-93`, `bin/sombra.sh:404-426`, `bin/tests/test_suite_impacto.py:579-585`.
- Contrato do colaborador permanece integralmente válido, incluindo seis caracteres, mensagem de CPF, códigos, ordem das recusas, renovação e tokens antigos invalidados. `app/core/tests/test_contrato_trocar_senha.py:17-28,63-124,134-168`. O BUG116 conserva trilha, sigilo e queda da sessão anterior. `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-153`.

Contagens de produção [nao verificado].

## 28/12 16:51 · sessao 1324625e7f26 · - · - · origem=Ronald (tmux)

- A cobrança atual só existe em `login_view` e `dashboard`. Glossário, manual e busca escapam. Foram contadas 353 funções decoradas com `login_required` e 429 declarações de rotas em módulos de tela. Número exato de páginas acessíveis por uma conta marcada [nao verificado]. `app/core/views.py:60-76,92-108,142-148,336-343`.
- Recomendo aproveitar o sinal que já guarda o colaborador na sessão, acrescentando middleware após autenticação. A entrada sintética de `health_crawl` também precisa do carimbo. `app/core/signals.py:53-81; app/config/settings/base.py:54-67; app/core/management/commands/health_crawl.py:78-88`.
- O schema public tem autenticação e painel próprios. Core e colaboradores são exclusivos dos tenants na configuração atual. A tabela e a tela de troca pública exigem tratamento específico. `app/config/settings/saas.py:22-49,78,93; app/config/urls_public.py:7-12; app/tenants/views.py:21-43`.
- O SSE precisa conferir a marca na sessão e tratar conexões abertas. Hoje só verifica expiração na abertura. JWT carimbado cai pela mudança de hash; legado depende da versão observada. Token WebView pendente precisa ser consumido como já se faz na promoção. `app/sse_server.py:31-47,68-101; app/api/credencial.py:105-137; app/core/credenciais.py:264-275`.
- Inventário completo dos leitores, escritores, portas e comportamento dos pedidos de fundo enviado ao agente principal. Nenhum arquivo alterado.

## 28/12 16:50 · sessao 6de41fb0efda · - · - · origem=Ronald (tmux)

- **Gestão** — `is_admin_user` reconhece staff, superusuário ou grupos administrativos. `contas_de_gestao` acrescenta atividade e ausência de `Colaborador.usuario`. A ligação pela `LigacaoConta` identifica quem usa a conta. `app/api/login_helpers.py:88-99; app/colaboradores/services/estrutura.py:326-337; app/colaboradores/models.py:670-690`.
- **Desligamento** — incluir o bloqueio junto a `_gravar_acesso`, em `_efetivar`, dentro da transação comum ao desligamento imediato e agendado. `app/colaboradores/services/desligamento.py:156-186,212-232`.
- **Travas** — colaborador, contas por PK e ligação viva. Harmonizar os escritores existentes, pois atualmente `ligar_conta` verifica situação sem travá-la e `desligar_conta` trava ligação antes da conta. `app/colaboradores/services/estrutura.py:408-433,448-467; app/core/credenciais.py:64-85`.
- **Trilha e retorno** — usar `evento(..., estrito=True)`, seguindo o histórico já produzido pela efetivação. Retornar as contas bloqueadas ou poupadas à mensagem final da view. `app/core/observ.py:94-110; app/colaboradores/services/desligamento.py:259-270; app/colaboradores/views.py:1726-1735`.
- **Reativação** — conservar a reabertura do login pessoal, sem reabrir a conta da ligação. `app/colaboradores/services/desligamento.py:318-339`.
- **Public** — exige desenho explícito. `core` e `colaboradores` estão apenas em `TENANT_APPS`, e a configuração pública possui `/admin/` e `/painel/`, sem rota da casa para trocar senha. `app/config/settings/saas.py:22-50; app/config/urls_public.py:1-13`.

Demais referências dos itens 5 e 10 encaminhadas ao agente principal. Nenhum arquivo alterado.

## 28/12 16:47 · sessao 28d1862bd1cf · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar o corte e atualizar os pedidos | onde: app/docs/CORTES.md:2886

**DIVERGENCIA:** nenhuma encontrada. As emendas expressas cobrem as restrições anteriores de senha, acesso e desligamento (app/docs/CORTES.md:2886,3168).

**OBSERVACAO**
1. O plano corrigido contempla o import tardio, o APROVA-DIFF e o replay das 50 credenciais. Rito compatível com app/docs/LEIS.md:63, .claude/skills/codex-e-agentes/SKILL.md:30 e app/docs/CORTES.md:565.
2. O login consulta a troca obrigatória antes de chamar `login()`. O dashboard consulta novamente o juiz, que usa `last_login` vazio para contas sem colaborador (app/core/views.py:59-60,145; app/colaboradores/mixins.py:269-288).
3. Redefinir realmente apaga `last_login`. O teste indicado exige isso. A criação também usa esse campo como marca (app/core/credenciais.py:188-189; app/core/tests/test_u3c_ficha_acoes.py:32; app/core/views_usuarios.py:284-297).
4. A trilha da troca pelo dono está comprovada no código e o BUG 116 consta como feito em 10/09. A cobertura histórica do `/admin/` merece conferência (app/core/credenciais.py:207-231; app/docs/TICKETS.md:492; app/config/urls.py:24).
5. O desligamento imediato e o agendado convergem no mesmo serviço, que bloqueia `Colaborador.usuario`. A ligação de gestão é distinta (app/colaboradores/services/desligamento.py:231; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45; app/colaboradores/models.py:670-677).
6. A CHAVE e o item (5) são compatíveis. Preservar as travas do login pessoal e acrescentar o bloqueio pela ligação de gestão, pulando acesso integral inclusive quando o autor for superusuário (x_4, app/colaboradores/services/desligamento.py:183-190).
7. A trilha atual de credenciais pode engolir falhas. O bloqueio novo precisa da trilha estrita existente (app/core/auditoria.py:23; app/core/observ.py:94-110).
8. Uma linha nova de `CredencialUsuario` nasce aceitando o token legado. O risco está em mudar sua versão ou `desde`. Correta a tabela separada (app/api/credencial.py:79-135).
9. Ambas as APIs emitem pelo `get_tokens`, no login e na troca, e renovam por `HasnerTokenRefreshView` (app/api/views.py:28,78,232,2945; app/api/views_core.py:21,128,212,1251).
10. A ponte WebView chama `login()` diretamente; o SSE valida apenas existência e vencimento da sessão, inclusive sem revalidação durante o streaming. Ambos precisam entrar na prova de cobrança e derrubada (app/core/views.py:1256-1260; app/sse_server.py:31-44,88-99).

**Migration:** a dependência proposta não fecha ciclo no grafo atual. Já existe dependência de core para colaboradores, e a 0059 depende da 0058 e de auth (app/core/migrations/0018_carga_semanal.py:37-41; app/colaboradores/migrations/0059_ligacao_conta.py:8-11).

**NAO VERIFICADO:** fonte interna do sinal Django que atualiza `last_login`, dados de produção, RELATO das 16:35, pedidos T1/T2, corte UAC-NO-DESENHO e ref da CHAVE. [nao verificado]

## 28/12 16:44 · sessao 04a080f7c251 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 13 | proximo: corrigir o plano e registrar o corte | onde: app/docs/CORTES.md:565

**DIVERGENCIA**
- D1 — O aval manda preservar o acesso do colaborador. O plano omite o replay obrigatório de 50 credenciais na sombra, exigido pela ACESSO-NUNCA-EM-LOTE. Acrescentar ao item 4: “replay antes e depois da fatia, sem regressão”. app/docs/CORTES.md:565; app/config/crons.py:1055-1060.

**OBSERVACAO**
- O1 — As emendas à CHAVE e ao proibido de mudar senha antes da virada são expressas e suficientes. app/docs/CORTES.md:2886,2896,3169.
- O2 — As duas divergências anteriores foram corrigidas: import tardio e APROVA-DIFF. app/docs/CORTES.md:2385-2387; .claude/skills/codex-e-agentes/SKILL.md:28-32.
- O3 — O pedido deve conservar também as perguntas da ENTRADA-DE-OBRA e os tetos somados da T1/T2 de 250/300 linhas, conforme x_1; CLAUDE.md:255-279.
- O4 — Confirmado: o login consulta a obrigação antes de chamar `login()`, e o juiz usa `last_login` vazio para conta sem colaborador. app/core/views.py:58-73; app/colaboradores/mixins.py:269-288.
- O5 — Redefinir apaga o último acesso. Criar conta também usa esse campo como marca. app/core/credenciais.py:185-193; app/core/views_usuarios.py:283-305.
- O6 — A troca pelo dono deixa trilha, com origem documentada em 10/09. app/core/credenciais.py:220-228; app/core/tests/test_bug116_credencial_deixa_trilha.py:1,146-153.
- O7 — A primeira linha em CredencialUsuario, com `desde` nulo, preserva tokens legados. Uma versão posteriormente alterada pode derrubá-los. A tabela própria é adequada. app/api/credencial.py:79-135.
- O8 — As duas APIs emitem tokens no login e na troca de senha, e possuem renovadores próprios. app/api/views.py:28,78,232,2945; app/api/views_core.py:21,128,212,1251.
- O9 — A WebView possui outra entrada de sessão, e o `/admin/` usa o Django. Ambos precisam entrar no censo. app/core/views.py:1243-1260; app/config/urls.py:24.
- O10 — O SSE consulta diretamente a sessão e sua validade temporal. O pedido precisa prever a publicação desse processo separado, pois o deploy recarrega somente três cascas. app/sse_server.py:31-71; bin/deploy.sh:335-338.
- O11 — Confirmado: desligamento imediato e agendado chegam ao mesmo serviço, que bloqueia `Colaborador.usuario`, sem consultar LigacaoConta. app/colaboradores/services/desligamento.py:185,231; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45; app/core/credenciais.py:100-113.
- O12 — A trilha atual de credenciais pode engolir falhas. O bloqueio novo exige trilha estrita. app/core/auditoria.py:18-25; app/core/observ.py:94-110.
- O13 — Sem ciclo na dependência proposta sobre as migrations existentes. A CHAVE protege o login pessoal e o item (5) trata a conta de gestão ligada, preservando acesso integral conforme x_4. app/core/migrations/0018_carga_semanal.py:37-40; app/colaboradores/migrations/0059_ligacao_conta.py:8-11; app/colaboradores/services/estrutura.py:325-337.

**NAO VERIFICADO**
- [nao verificado] Registro de x_1, UAC-NO-DESENHO, pedidos T1/T2, ref da CHAVE e migrations futuras do miolo.
- [nao verificado] Implementação interna do sinal Django, data efetiva da primeira trilha em produção e contagens além das fornecidas.

## 28/12 16:39 · sessao e77d6ccc291f · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite; opus verificar | onde: app/ponto/views.py:1450

## Entrega

**30 linhas adicionadas de produto e 90 de testes**, respectivamente 22 e 3 removidas no diff. [nao verificado]

- A conferência conta a lavratura sem mensal uma vez por pessoa, excluindo a recuperável. A porta preserva a competência entregue. `app/relatorios/cartao_pela_celula.py:221`, `app/folha/porta_export.py:540`
- O ramo órfão de `divergencia` saiu. `_totais_da_lavratura` conserva seu outro leitor. `app/relatorios/cartao_pela_celula.py:273`, `app/relatorios/cartao_pela_celula.py:422`
- O placar publica o contador ausente usando a saída existente. `bin/placar_code.sh:330-334`
- Aprovar todos ou a última conta aberta permite a tranca pelo escritor existente. `app/ponto/views.py:1450-1452`

## RED-CERTO

REDs escritos antes da cura. Execução na BASE e nos mutantes **[nao verificado]**.

| RED esperado | Teste | Mutante literal | [nao verificado]
|---|---|---|
| Lavratura sem mensal conta 1 | `app/folha/tests/test_porta_conta_pendente.py:205` | Apagar a linha `ids.update(...)` em `app/relatorios/cartao_pela_celula.py:228`. |
| Recuperável conta 0 | `app/folha/tests/test_porta_conta_pendente.py:210` | Apagar a linha `ids.difference_update(...)` em `app/relatorios/cartao_pela_celula.py:229`. |
| Entregue mantém o resultado da porta | `app/folha/tests/test_porta_conta_pendente.py:217-222` | Substituir a atribuição de `exportadas` por `exportadas = []` em `app/folha/porta_export.py:541`. |
| Placar publica 1 | `app/folha/tests/test_porta_conta_pendente.py:234` | Substituir o `echo` de `bin/placar_code.sh:334` por `:`. |
| Todos aprovados, tranca e chamado encerrado | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:236` | Trocar `empresa_id and not (_pulados or _contas)` por `empresa_id and not _sel and not (_pulados or _contas)` em `app/ponto/views.py:1450`. |
| Uma de duas permanece aberta | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:256` | Apagar `and not abertos_empresa.exists()` em `app/ponto/views.py:1450`. |
| Botão para mês aprovado | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:270` | Restaurar `pode_aprovar = any(trava_do_grupo(r['travas']) is None for r in _abertos)` em `app/ponto/views.py:1220`. |
| POST sem seleção tranca | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271-272` | Apagar `and not _so_trancar` em `app/ponto/views.py:1400` e `:1411`. |
| Mês vazio permanece aberto, POST repetido é idempotente | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:264`, `:273` | Apagar `and aprovados_empresa.exists()` dos predicados em `app/ponto/views.py:1399`, `:1450`, ou apagar a guarda `and not _fech.periodo_trancado(empresa_id, mes, ano)` em `:1399`. |

**Teste da BASE restaurado:** antes cobrava `aviso`, período aberto e `assertIsNone`; agora cobra `sucesso`, período bloqueado e `assertIsNotNone`. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:226-228`

O teste do placar requer a cópia contendo `bin/`. `app/folha/tests/test_porta_conta_pendente.py:228-229`

Testes, mutantes, compilação e comportamento em produção **[nao verificado]**, conforme o brief. [nao verificado]

LEI-AKITA: origem=app/relatorios/cartao_pela_celula.py:221 e app/ponto/views.py:1450, testemunha=app/ponto/services/fechamento.py:1820 e :1929, RED=app/folha/tests/test_porta_conta_pendente.py:189 e app/ponto/tests/test_recalculo_apaga_aprovacao.py:236, quem-mais-le=app/folha/porta_export.py:540 e app/relatorios/management/commands/cartao_x_txt_divergentes.py:62 e bin/placar_code.sh:333 e app/templates/ponto/fechamento.html:223, juizes novos=0, padrao=juiz unico / escritor unico (app/docs/GLOSSARIO.md:12)

## 28/12 16:39 · sessao dc85e64e9413 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 11 | proximo: acertar o rito e registrar o corte | onde: app/docs/CORTES.md:2385

**DIVERGENCIA**
- 1. O plano omite o checador de import tardio. A regra exige sua execução antes de reservar a VM. Acrescentar a conferência contra o commit no ar e, se ainda empilhada, contra a CHAVE (app/docs/CORTES.md:2385-2387).
- 2. O plano prevê laudo `APROVADO`. A migration exige também `APROVA-DIFF` com o digest do pouso. Acrescentar o recibo literal (.claude/skills/codex-e-agentes/SKILL.md:29-32).

**OBSERVACAO**
- 1. O texto do aval preserva o escritor único, o juiz existente e as emendas autorizadas (CLAUDE.md:26-28; app/docs/CORTES.md:2886,2896,3168).
- 2. O item (5) é compatível com a CHAVE: bloqueia automaticamente a conta comum e avisa sobre a integral. O bloqueio original do login pessoal continua devido (app/docs/CORTES.md:2886; app/core/credenciais.py:103-115).
- 3. Registrar as perguntas de entrada, o brief e o acréscimo de teto compartilhado pelas T1/T2. Incluir os itens (6)-(10) no Pronto delas (CLAUDE.md:255-283; x_1_aval.txt:20,22).
- 4. Explicitar as provas de Exigir, desligamento comum e integral, e contrato intacto da troca de senha do app (x_1_aval.txt:22).
- 5. O AVISO exige, além das cinco contagens, os casos anteriores a 10/09 excluídos da marca e as contas integrais poupadas do bloqueio (x_1_aval.txt:6,10,22).
- 6. O site consulta a troca antes de `login()` e novamente no dashboard. Redefinir apaga `last_login` (app/core/views.py:58-60,144-146; app/core/credenciais.py:185-189).
- 7. A trilha da troca pelo dono está documentada desde 10/09 e tem teste próprio (app/core/credenciais.py:1,224-227; app/core/tests/test_bug116_credencial_deixa_trilha.py:145-153).
- 8. Desligamento imediato e agendado convergem no mesmo serviço. Hoje bloqueiam o usuário pessoal. A trilha do novo bloqueio precisa ser estrita (app/colaboradores/services/desligamento.py:230-231; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45; app/core/observ.py:94-110).
- 9. Linha nova em `CredencialUsuario`, por si só, não derruba o app. A recusa depende da versão ou de `desde` posterior ao token (app/api/credencial.py:78-97,109-135).
- 10. Ambas as APIs emitem e renovam JWT. Incluir a ponte WebView no censo. O SSE abre diretamente pela sessão do banco, fora do middleware Django (app/api/views.py:28,78,3014; app/api/views_core.py:21,128; app/core/views.py:1260; app/sse_server.py:31-82).
- 11. Na cópia atual, a nova dependência de colaboradores não fecha ciclo. Já existe dependência nesse sentido; a ligação está em 0059 (app/core/migrations/0018_carga_semanal.py:37-40; app/colaboradores/migrations/0059_ligacao_conta.py:8-11).

**NAO VERIFICADO**
- A cópia não contém `.git`. `git show refs/rescaldo/c26-chave` falhou. Implementação da CHAVE, árvore futura do miolo e pedidos T1/T2 [nao verificado].
- Implementação do sinal `update_last_login` dentro da biblioteca Django e cobertura histórica de todas as portas de troca [nao verificado].
- Cortes posteriores ao conteúdo da cópia, contagens de produção e eventual sobreposição entre contas integrais e logins pessoais [nao verificado].

## 28/12 16:33 · sessao abe09ea5040b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 12 | so B 11 | as duas 4 | nenhuma 3 | sem resposta 0 | proximo: conferir a chave | onde: app/docs/LEIS.md:138

```json
[
  {"i":1,"dia":"col080 2026-09-27","certa":"A","trab":720.9,"paga":60.0,"perto":null,"motivo":"27 18:53:22–28 06:54:15; sem pausa batida. Entrada e saída reais. app/docs/CORTES.md:927; app/docs/LEIS.md:79,117"},
  {"i":2,"dia":"col992 2026-11-29","certa":"A","trab":424.6,"paga":0,"perto":null,"motivo":"29 22:55:28–30 07:00:09; pausa 03:00:10–04:00:13. Entrada real. app/docs/CORTES.md:927; app/docs/LEIS.md:82,119"},
  {"i":3,"dia":"col491 2026-10-05","certa":"A","trab":418.6,"paga":0,"perto":null,"motivo":"05 22:51:27–06 06:50:03; pausa 02:00:04–03:00:04. Entrada real. app/docs/CORTES.md:927; app/docs/LEIS.md:82"},
  {"i":4,"dia":"col247 2026-12-19","certa":"as duas","trab":664.8,"paga":0,"perto":"A","motivo":"19 18:59:27–20 07:01:05; pausa 00:00:21–00:57:11. Supressão tolerada. app/docs/LEIS.md:80,117; app/docs/CORTES.md:927"},
  {"i":5,"dia":"col297 2026-11-03","certa":"as duas","trab":167.6,"paga":0,"perto":"B","motivo":"03 23:29:24–04 02:17:02; pausa até 03:17:16; jornada aberta. app/docs/CORTES.md:927,981; app/docs/LEIS.md:119"},
  {"i":6,"dia":"col129 2026-09-07","certa":"B","trab":779.5,"paga":60.0,"perto":null,"motivo":"07 17:30:39–08 06:30:10; sem pausa. Saída anterior pertence ao dia 06. app/docs/LEIS.md:79,119; app/docs/CORTES.md:927"},
  {"i":7,"dia":"col598 2026-12-24","certa":"A","trab":211.2,"paga":0,"perto":null,"motivo":"24 14:29:53–18:01:06; saída antes do intervalo; antecipada 208,8. app/docs/LEIS.md:113; app/docs/CORTES.md:927"},
  {"i":8,"dia":"col121 2026-11-03","certa":"A","trab":354.0,"paga":0,"perto":null,"motivo":"03 18:58:34–04 00:52:35; pausa até 01:55:08; falta saída. app/docs/CORTES.md:927,981; app/docs/LEIS.md:119"},
  {"i":9,"dia":"col382 2026-10-13","certa":"A","trab":409.5,"paga":0,"perto":null,"motivo":"13 23:47:01–14 07:50:47; pausa 04:11:32–05:25:50. Pontas reais. app/docs/LEIS.md:82,117; app/docs/CORTES.md:927"},
  {"i":10,"dia":"col843 2026-11-14","certa":"as duas","trab":660.1,"paga":0,"perto":"A","motivo":"14 18:59:54–15 07:00:09; pausa 03:00:04–04:00:15. Pontas reais. app/docs/LEIS.md:82,117; app/docs/CORTES.md:927"},
  {"i":11,"dia":"col923 2026-09-18","certa":"B","trab":544.6,"paga":0,"perto":null,"motivo":"18 23:19:55–19 09:20:17; pausa 04:04:05–04:59:54. Saída posicional apesar do tipo E. app/docs/LEIS.md:121,158; app/docs/CORTES.md:927"},
  {"i":12,"dia":"col1010 2026-11-05","certa":"nenhuma","trab":687.2,"paga":0,"perto":null,"motivo":"05 17:58:49–06 06:26:13; pausa 00:42:55–01:43:07. Madrugada anterior pertence ao dia 04. app/docs/LEIS.md:76,119,158"},
  {"i":13,"dia":"col879 2026-10-16","certa":"B","trab":484.6,"paga":0,"perto":null,"motivo":"16 19:55:22–17 05:00:00; pausa 00:00–01:00. Entrada 08:00 inicia outra jornada. app/docs/LEIS.md:119,158; app/docs/CORTES.md:927"},
  {"i":14,"dia":"col174 2026-11-14","certa":"nenhuma","trab":661.3,"paga":0,"perto":null,"motivo":"14 18:31:37–15 06:33:31; pausa 04:30:15–05:30:50. Pausa deslocada e saída fechada. app/docs/LEIS.md:80,158; app/docs/CORTES.md:3058"},
  {"i":15,"dia":"col992 2026-12-01","certa":"B","trab":426.1,"paga":0,"perto":null,"motivo":"01 22:55:03–02 07:00:43; pausa 03:00:09–03:59:42. Entrada real; teto zera antecipada. app/docs/CORTES.md:927; app/docs/LEIS.md:113"},
  {"i":16,"dia":"col081 2026-11-24","certa":"A","trab":420.6,"paga":0,"perto":null,"motivo":"24 15:57:14–23:59:11; pausa 18:33:26–19:34:47. Previsto líquido. app/docs/CORTES.md:927,1133; app/docs/LEIS.md:80"},
  {"i":17,"dia":"col627 2026-12-17","certa":"nenhuma","trab":1323.1,"paga":0,"perto":null,"motivo":"17 18:56:33–18 19:00:03; duas pausas válidas; interrupção 9,55 minutos integra trabalhado. app/docs/PROMPTS.md:2852; app/ponto/turnos.py:479"},
  {"i":18,"dia":"col601 2026-12-22","certa":"A","trab":655.8,"paga":0,"perto":null,"motivo":"22 22:54:48–23 10:50:14; pausa 02:02:48–03:02:28. Pausa real deslocada. app/docs/LEIS.md:80; app/docs/CORTES.md:927,3058"},
  {"i":19,"dia":"col499 2026-08-24","certa":"as duas","trab":240.8,"paga":0,"perto":"B","motivo":"24 18:59:17–23:00:03; pausa até 25 00:00:00; aberta. Marcos recuperáveis do vínculo. app/escala/models.py:1365; app/docs/CORTES.md:981"},
  {"i":20,"dia":"col189 2026-10-20","certa":"B","trab":592.3,"paga":0,"perto":null,"motivo":"20 18:07:45–21 06:04:17; pausa 23:59:33–02:03:45; antecipada 55,7. app/docs/CORTES.md:927; app/docs/LEIS.md:80,113"},
  {"i":21,"dia":"col331 2026-12-20","certa":"B","trab":314.6,"paga":0,"perto":null,"motivo":"20 19:58:34–21 01:13:10; retorno 07:27:19. Saída posterior excede 26h; aberta. app/docs/CORTES.md:922,981"},
  {"i":22,"dia":"col522 2026-10-25","certa":"A","trab":412.8,"paga":0,"perto":null,"motivo":"25 15:45:02–23:45:04; pausa 19:53:02–21:00:17; antecipada 7,2. app/docs/CORTES.md:927,1133"},
  {"i":23,"dia":"col245 2026-11-07","certa":"B","trab":426.2,"paga":0,"perto":null,"motivo":"07 15:51:57–23:59:00; pausa 20:00:29–21:01:23. Entrada real. app/docs/CORTES.md:927; app/docs/LEIS.md:82"},
  {"i":24,"dia":"col297 2026-12-16","certa":"A","trab":197.3,"paga":0,"perto":null,"motivo":"16 21:46:45–17 01:04:05; pausa não alcançada; antecipada limitada a 222,7. app/docs/CORTES.md:927; app/docs/LEIS.md:113"},
  {"i":25,"dia":"col907 2026-09-22","certa":"B","trab":655.8,"paga":0,"perto":null,"motivo":"22 18:57:18–23 07:01:31; pausa 01:30:51–02:39:19. Pontas reais. app/docs/CORTES.md:927; app/docs/LEIS.md:80,117"},
  {"i":26,"dia":"col1066 2026-12-19","certa":"B","trab":162.1,"paga":0,"perto":null,"motivo":"19 17:57:37–20:39:42; jornada curta sem pausa; antecipada 557,9. Retorno após 8h pertence ao dia 20. app/docs/CORTES.md:920; app/docs/PROMPTS.md:2852"},
  {"i":27,"dia":"col253 2026-11-01","certa":"B","trab":719.8,"paga":60.0,"perto":null,"motivo":"01 18:57:09–02 06:56:58; sem pausa batida. Antecipação integra trabalhado. app/docs/LEIS.md:79; app/docs/CORTES.md:927"},
  {"i":28,"dia":"col125 2026-11-05","certa":"A","trab":719.7,"paga":60.0,"perto":null,"motivo":"05 18:58:24–06 06:58:08; sem pausa batida. Pontas reais. app/docs/CORTES.md:927; app/docs/LEIS.md:79,117"},
  {"i":29,"dia":"col226 2026-11-24","certa":"A","trab":669.9,"paga":0,"perto":null,"motivo":"24 18:53:14–25 07:02:54; pausa 02:06:16–03:06:01. Pontas reais. app/docs/CORTES.md:927; app/docs/LEIS.md:80,117"},
  {"i":30,"dia":"col988 2026-12-17","certa":"B","trab":497.2,"paga":0,"perto":null,"motivo":"17 13:31:46–22:47:53; pausa 16:00:40–16:59:37. Jornada única; teto zera antecipada. app/docs/CORTES.md:927,3058; app/docs/LEIS.md:113"}
]
```

- **Entrada real:** 1–11, 13, 15–16, 18–30. ENTRADA-IGUAL-SAIDA-V2 inclui a antecipação no trabalhado e no noturno dos turnos que cruzam a meia-noite. `app/docs/CORTES.md:927`.
- **Saída real:** a emenda RAMO2 inclui a prorrogação no trabalhado. A decisão de HE classifica seu pagamento. `app/docs/LEIS.md:117`.
- **Pausa real:** 2–5, 8–16, 18–20, 22–23, 25, 29–30. Descontar sua duração efetiva. Supressão de até 10 minutos não indeniza. `app/docs/LEIS.md:80,82`.
- **Dia da jornada:** as marcas da madrugada pertencem ao início previsto do plantão, inclusive quando a entrada atrasa para depois da meia-noite. L-085. `app/docs/LEIS.md:119`.
- **6:** B acerta os minutos, mas suas jornadas exibidas estão erradas. A saída de 07 às 06:30 encerra o plantão de 06. `app/docs/LEIS.md:119`.
- **12:** as marcas de 05 às 01:04 e 05:59 pertencem à jornada iniciada em 04. A marca retratada fica excluída. `app/docs/LEIS.md:76,119`.
- **11, 14:** a última marca após pausa fechada constitui saída, inclusive longe do marco. L-115. `app/docs/LEIS.md:158`.
- **13:** às 05:00 termina a jornada de 16. A entrada às 08:00 pertence à jornada seguinte, cuja saída ultrapassaria 26h se anexada à anterior. `app/docs/CORTES.md:922`.
- **17:** jornada de 24h03min30s, com pausas válidas somando 120,4 minutos. A interrupção de 9,55 minutos mantém a continuidade e integra o trabalhado. `app/docs/PROMPTS.md:2852`; `app/ponto/turnos.py:479`.
- **21:** a saída de 22 às 10:03:30 excede o envelope de 26h, inclusive contado desde o retorno. Somente 314,6 minutos estão fechados. `app/docs/CORTES.md:922,981`.
- **26:** a segunda jornada, de 41 segundos, pertence ao dia 20, pois o descanso anterior supera 8h. `app/docs/PROMPTS.md:2852`.
- **Pontualidade:** antecipadas de 7, 20, 22, 24 e 26 conforme os valores indicados; demais jornadas fechadas resultam em zero. Jornadas abertas têm saída definitiva [nao verificado]. `app/docs/LEIS.md:113,118`; `app/docs/CORTES.md:1133`; `app/ponto/motor_calculo_v2.py:60`.
- **Troca de vínculo:** nenhuma troca dentro de jornada está demonstrada no dado. Aplicação adicional da L-132 [nao verificado]. `app/docs/LEIS.md:155`.
- **Ressalva de cadastro — 1, 6, 27, 28:** usei a flag indenizável fornecida como declaração válida. Sua trilha [nao verificado]. Sem trilha, o corte determina desconto da pausa e indenização zero, alterando os quatro vereditos para nenhuma. `app/docs/LEIS.md:79`; `app/docs/CORTES.md:984`.

## 28/12 16:33 · sessao f300ba7086b6 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 247 de 290, teste 263 de 330 | proximo: Code conferir RED, mutantes e suíte | onde: app/core/views_contas_setores.py:141

Lote 1 construído nos oito arquivos autorizados. A área Atividades fica para o lote 2. A execução dos testes está **[não verificado]**, conforme o rito do construtor. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Guarda, rota e GET preservados. `app/core/views_contas_setores.py:28` |
| D-2 | Etiqueta de avaliação e dois quadros da barra da casa. `app/templates/core/config/contas_setores.html:29` |
| D-3 | Pílulas e filtro compartilham a mesma função, com preservação de `grupo` e `app`. `app/core/views_contas_setores.py:76,202` |
| D-4 | Quatro colunas, pessoa ligada, setor por extenso e busca pelo novo código. `app/templates/core/config/_contas_setores_contas.html:3` |
| D-5 | Prefixos numéricos e exceção exata GERENCIAJULIANI. `app/core/regra_contas_setores.py:3` e `app/core/views_contas_setores.py:59` |
| D-6 | Barra e frase derivadas dos mesmos 14 módulos. `app/core/views_contas_setores.py:164` |
| D-7 | Último acesso local e destaque de Sem registro. `app/templates/core/config/_contas_setores_contas.html:26` |
| D-8 | Cinco botões de setor, seleção, endereço e foco. `app/templates/core/config/contas_setores.html:70` |
| D-9 | Cinco blocos exclusivos e linha discreta, com tratamento de Em parte. `app/core/views_contas_setores.py:141` |
| D-10 | Mensagens de acesso integral e setor indefinido. `app/templates/core/config/_contas_setores_conta.html:14` |
| D-11 | Uso, pessoa ligada e último acesso. `app/templates/core/config/_contas_setores_conta.html:31` |
| D-12 | Direitos acompanhados, descrições e ressalva do Campo. `app/templates/core/config/_contas_setores_conta.html:36` |
| D-13 | Cinco colunas de setores, contagens, cartões e notas. `app/templates/core/config/_contas_setores_setores.html:2` |
| D-14 | Lista e setores responsivos, gaveta com largura adaptável. `app/templates/core/config/contas_setores.html:5,83`. Aparência no navegador [não verificado]. |
| D-15 | Botões de setor com uma palavra e ação de comparação. `app/templates/core/config/_contas_setores_conta.html:10` |
| D-16 | Acrescentado o ícone `contas`, com duas pessoas. Setores reutiliza `lote`. `app/templates/core/_icone_barra.html:8` |
| D-17 | Preservada a leitura de direitos e pessoas em lote. Consultas efetivas [não verificado]. `app/core/views_contas_setores.py:104,173,213` |

### RED-CERTO

Defeitos identificados na BASE e mutantes propostos para execução pelo Code. Resultados de execução [não verificado].

| RED | Antes → depois | Mutante a conferir |
|---|---|---|
| U1 | `Ganha` e `Perde` → `Hoje mexe em 13, depois faz 4, só vê 5 e 5 não aparecem`, quatro blocos conferidos pelo nome. `app/core/tests/test_contas_setores_sombra.py:283` | Classificar `('Nada', 'Vê')` em Passa a só ver. |
| U2 | `return modulos` → `blocos_da_virada(modulos)`, com fechamento dos nove pares. `app/core/tests/test_contas_setores_sombra.py:313` | Classificar `('Vê', 'Vê')` em Passa a só ver. |
| U3 | Filtro somente `setor`, `q` → `_filtrar_grupo(contas, grupo)`. `app/core/tests/test_contas_setores_sombra.py:343` | Construir a lista com todas as contas, ignorando o grupo escolhido. |
| U4 | `startswith(prefixo)` → `CODIGOS_EXATOS` e sufixo numérico. `app/core/tests/test_contas_setores_sombra.py:378` | Retirar a exceção exata de Gerência ou a condição `numero.isdigit()`. |
| U5 | Coluna `Hoje` → marca `hoje em parte`, Tem e Falta. `app/core/tests/test_contas_setores_sombra.py:407` | Retirar `Em parte` da contagem de mexe. |
| U6 | `pessoas.get(conta.pk, 'Vaga')` → pessoa vazia e `Falta dizer quem é` na gaveta. `app/core/tests/test_contas_setores_sombra.py:419` | Restaurar o valor padrão `Vaga`. |
| U7 | GERENCIAJULIANI indefinida → cenário de teste `(12, 0)`. `app/core/tests/test_contas_setores_sombra.py:436` | Contar como ganho apenas módulos cujo nível anterior era Nada, eliminando ganhos de Vê para Faz. |
| U8 | `Ainda não tem conta` e lista simples → cartões, contagens e notas. `app/core/tests/test_contas_setores_sombra.py:445` | Substituir `numeros[setor]` por zero ou eliminar as notas específicas. |
| U9 | `#comparar-setor`, larguras 1366 e 480 → botões, quatro combinações de casca e largura, comparação e recarga. `app/core/tests/test_smoke_contas_setores.py:107` | Retirar a regra responsiva de empilhamento da lista ou a atualização de `ver_como` no endereço. |

### Testes antigos ajustados [nao verificado]

| Teste | Antes → depois | [nao verificado]
|---|---|
| DadosContas | Acrescentadas JSP04 e GERENCIAJULIANI. `app/core/tests/test_contas_setores_sombra.py:51` |
| R3 | Descrição dos direitos parciais → descrição e marca `hoje em parte`. `app/core/tests/test_contas_setores_sombra.py:126` |
| R5 | Campo recusado → Campo aceito, setor desconhecido ainda recusado e novas mensagens. `app/core/tests/test_contas_setores_sombra.py:150` |
| R7 | Lista de nomes → nomes extraídos dos cartões com notas, conservando a matriz esperada. `app/core/tests/test_contas_setores_sombra.py:191` |
| R8 | `Ainda não tem conta` → `Nenhuma conta ainda`. `app/core/tests/test_contas_setores_sombra.py:247` |
| R9 | Seletor JSP06 → botões JSP04, recarga e verificações em 1440 e 375. `app/core/tests/test_smoke_contas_setores.py:107` |
| R10 | Ressalva dentro de `<li>` → ressalva no pé da coluna Campo, com ausência em Supervisão. `app/core/tests/test_contas_setores_sombra.py:270` |

Preservados os testes de guarda, dos 33 direitos e das consultas. `app/core/tests/test_contas_setores_sombra.py:88,140,175`

### Achado em vizinho

`app/folha/tests/test_retrato_folha_duas_cascas.py:96,127` enumera telas da barra apenas quando o `extends` referencia uma casca literal. A tela Contas e setores usa `base_tpl`, portanto escapa dessa enumeração. O selo vizinho precisa contemplar as duas cascas dinâmicas. Mantido conforme a guarda do brief.

### Conferência pendente

- Sintaxe Python conferida por AST nos quatro arquivos Python alterados. `git diff --check` sem erros.
- RED, mutantes, suíte, consultas efetivas, navegador e sonda das 27 contas de produção [não verificado]. [nao verificado]
- Sintaxe JavaScript por Node [não verificado]. Executável indisponível na cópia.
- O smoke exige viewport de exatamente 375 px. A entrega dessa largura pelo navegador do executor precisa ser conferida. `app/core/tests/smoke_feriado_chromium.js:28,341`

LEI-AKITA: origem=app/core/views_contas_setores.py:141, testemunha=app/colaboradores/mixins.py::tem_acao, RED=U1 a U9, quem-mais-le=só esta tela, juizes novos=0, padrao=Single Source of Truth.

## 28/12 16:31 · sessao a9a2fef2c3c2 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: gravar a conferencia e abrir a volta curta | onde: CLAUDE.md:31 [nao verificado]

DIVERGENCIA: nenhuma identificada. A separação do pouso do placar atende à L-105 (app/docs/LEIS.md:133).

OBSERVACAO 1. Uma volta, dois pontos, teto de 30 linhas de produto, releitura restrita e parada se algum deles continuar bloqueado respeitam o aval (x_1_aval.txt:1; x_2_a_pergunta.txt:1). O teto de teste é definição técnica (.claude/skills/paradas-e-avais/SKILL.md:43).
OBSERVACAO 2. A regra sobre achados novos foi expressamente autorizada (x_1_aval.txt:1).
OBSERVACAO 3. A prova, a volta intermediária, a suíte certificada e a leitura final preservam o rito. Cabe também executar o verificador de import tardio antes de reservar a VM (CLAUDE.md:150-179; app/docs/CORTES.md:2385-2387).
OBSERVACAO 4. Os dois passos do produto já estão previstos no BACKLOG. O instrumento terá pouso próprio e primeiro efeito medido (app/docs/BACKLOG.md:826; .claude/skills/raias-e-pouso/SKILL.md:46-49,67-72).
OBSERVACAO 5. P2 e P3 respeitam a autoridade existente de competência entregue e a retirada de código órfão (app/folha/export.py:670; app/docs/LEIS.md:127,139).

NAO VERIFICADO: registro do aval das 16:26, pergunta das 16:16, base 26abb8c2d e código correspondente. A cópia disponível é anterior e não contém `referencias_ausentes` nem `conta_pendente.py` [nao verificado].
NAO VERIFICADO: números de produção, resultado das provas e preservação efetiva do estado da porta. A conferência é do plano, antes da construção [nao verificado].

_8045 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
