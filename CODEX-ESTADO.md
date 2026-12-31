# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 11:15** · publicado em **31/12/2026 11:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 11:15 · sessao 54d375ee0cd1 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/calculador/noturno.py:153

Diff entregue na cópia, sem commit. **Teto respeitado em 170/180.** A análise sintática passou. Suíte, REDs e mutantes executados [nao verificado]. [nao verificado]

## S-1 a S-5

| Decisão | Entrega |
|---|---|
| S-1 | Régua legal restrita ao turno partido pelo juiz existente. `noturno.py:153`, `escala/servico_jornada.py:130` |
| S-2 | Pausa devida sem julgamento cala os sete campos, inclusive fora da L-084. Preservada a exceção indenizável. `noturno.py:126-140` |
| S-3 | Declaração transportada em `PausaJanela.extras`, com padrão `(0, 0)`. Excedente com decisão vazia ou negada recebe a causa específica. `pausa_janela.py:19,75,126`, `noturno.py:58-63` |
| S-4 | Guardas mantidas. A saída órfã pode ter entrada ausente, enquanto a intrajornada verifica a saída ausente. A substituição mudaria a causa publicada. `noturno.py:120`, `intrajornada.py:63`, `dia_e_pares.py:47` | [nao verificado]
| S-5 | Ordem dos descontos preservada. `noturno.py:37-55` |

## Os oito casos

Valores esperados escritos à mão, em minutos. HE na ordem 50%, 100%, 50% noturna e 100% noturna. `None` representa dúvida.

| Caso | Trabalho | Noturno | Legal | HE | Prova |
|---|---:|---:|---:|---|---|
| 1. Origem CCT | 420 | 360 | 411,428571 | (60, 0, 0, 0) | `test_v3_noturno_dos_julgados.py:112` |
| 2. CCT exata | 360 | 360 | 411,428571 | (0, 0, 0, 0) | `:113` |
| 3. Partido | 360 | 240 | 274,285714 | (None,)*4 | `:114` |
| 4. Pausa sem confirmação | None | None | None | (None,)*4 | `:115` |
| 5. Indenizável | 480 | 480 | 548,571429 | (0, 0, 0, 0) | `:116` |
| 6. Extra declarada, decisão vazia | 480 | 480 | 548,571429 | (None,)*4 | `:117` |
| 7. Extra declarada, decisão não | 490 | 490 | 560 | (None,)*4 | `:118` |
| 8. Declaração sem excedente | 420 | 420 | 480 | (0, 0, 0, 0) | `:119` |

**Motivos dos REDs por leitura da base:**

- Casos 1 e 2: a guarda anterior calava a HE convencional autorizada.
- Caso 4: a guarda anterior exigia L-084.
- Caso 6: a causa anterior era `falta decisão da HE`.
- Caso 7: a negativa devolvia quatro zeros.

Casos 3, 5 e 8 são controles de preservação. O caso 8 detecta também a retirada da comparação entre base e previsto. As causas exatas são cobradas em `test_v3_noturno_dos_julgados.py:82-83,112-124`. Execução dos REDs [nao verificado].

## Teto

Conferido por `git diff --numstat HEAD~2`.

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 160 + 2 + 3 + 5 = **170** | 170 |
| Testes | 166 + 1 + 1 + 4 + 8 = **180** | 180 | [nao verificado]

As quatro linhas de produto foram recuperadas na simplificação de `_janela`, na atribuição de `retorno` e em uma linha em branco redundante. `noturno.py:29-34,107-109,142`.

## Cinco defeitos para plantar

| Onde | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| `noturno.py:59` | `r.decisao!='autorizado'` | `r.decisao is None` | 7 |
| `noturno.py:153` | `not (c.parametros.get('regua_excedente')=='legais' and any(eh_turno_partido(*pausa) for pausa in c.pausas))` | Restaurar `(legais==n or c.parametros.get('regua_excedente')!='legais' or all(r.decisao in (None,'nao') for r in rs))` | 1 e 2 |
| `noturno.py:153` | `any(eh_turno_partido(*pausa) for pausa in c.pausas)` | `False` | 3 |
| `noturno.py:126` | `(c.trabalha or l084 in pendencias_he)` | `l084 in pendencias_he` | 4 |
| `noturno.py:126` | `and not c.vinculo.tipo_escala.intervalo_indenizavel` | Remover a condição | 5 |

Mutantes descritos para certificação pelo Code [nao verificado].

**LEI-AKITA:** origem=app/ponto/calculador/noturno.py, testemunha=pausa_janela.py:19,75,126, RED=test_v3_noturno_dos_julgados.py:112-119, quem-mais-le=diff_calculador.py:95, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 31/12 11:02 · sessao ce9684324b80 · O280 · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: app/ponto/calculador/noturno.py:57

**1. Mesma classe?**

**Sim.** A porta consome parcialmente os julgamentos anteriores. As causas imediatas variam entre os três achados.
- Leitura anterior: “precedência da base sobre todo o diurno”, “dúvida indevida no adicional convencional” e “zero certo vira dúvida”. `noturno.py:47-55,72-79,148`.
- Leitura nova: “HE declarada pela escala desaparece”, “CCT autorizada perde até o zero certo” e “pausa fixa sem confirmação fora da L-084”. `noturno.py:61,126,155`.
- O gatilho por classe está satisfeito. `CLAUDE.md:216-235`.

**2. Julgamento dos três pontos**

**A — HE declarada pela escala. Confirmado por leitura.**
- CLT comum, escala 22–06, pausa batida 02–03, previsto 420, extra declarada depois de 60, janela ativa, saída às 07h. Consulta vazia.
- Pela regra: trabalho 480, noturno 480, legal 548,571429, HE `(60,0,60,0)`. Hoje devolve quatro campos sem número. `noturno.py:72-79`.
- Saída às 07h10, decisão `nao` sobre a ponta: trabalho e noturno 490, legal 560, HE `(60,0,60,0)`. Hoje devolve quatro zeros. `noturno.py:61-62`.
- Alcançável pela porta real: lê a autorização congelada do dia e recorta a base. `escala/models.py:1477-1506`, `pausa_janela.py:75,107-126`, `diff_calculador.py:95`.
- **DECIDIDO PELA LEI DOSSIES §7**, `app/docs/DOSSIES.md:177-190`. A declaração autoriza a extra efetivamente trabalhada. O caso simples pertence à 7 pelo N-9. A distribuição complexa por período pode ficar na 8.

**B — Régua convencional fora do turno partido. Confirmado por leitura.**
- B13: CCT, ciclo 6x1, base contínua, escala 22–05, pausa batida 02–03, previsto 360, sem prorrogação. Decisão `autorizado`.
- Jornada exata: trabalho 360, noturno 360, legal 411,428571 e quatro zeros. Saída às 06h: trabalho 420, mesmo noturno e legal, HE `(60,0,0,0)`. Hoje ambos devolvem HE indeterminada. `noturno.py:148-156`.
- A produção atribui `legais` à CCT e transporta esse parâmetro. `app/core/regua_cct.py:445`, `cadastro.py:83-88`.
- **DECIDIDO PELA LEI L-036 e O316, item 1.** A régua de excedente tem efeito somente no turno partido. A redução noturna segue o cadastro efetivo. `LEIS.md:86`, `app/docs/PROMPTS.md:1259`, `app/core/regua_cct.py:98-114,495-503`.
- Contínuos pertencem à 7. Cotas especiais do turno partido ficam na 8, conforme N-9.

**C — Pausa fixa sem confirmação. Confirmado por leitura.**
- CLT comum, escala 22–06, pausa fixa 02–03, previsto 420, marcas 22–06, sem célula, intervalo não indenizável, decisão `autorizado`.
- Hoje publica trabalho 480, noturno 480, legal 548,571429. A pausa permanece indeterminada. `pausa_janela.py:36-38,86-103`, `noturno.py:126-127,147-161`.
- A produção permite esse caminho. `dia_e_pares.py:99-106`. A intrajornada já responde `pré-assinalação sem confirmação`. `intrajornada.py:44-45`.
- **DECIDIDO PELA LEI L-031**, complementada pelo N-12. Os sete campos ficam sem número, com causa. Confirmada a pausa, seriam 420/420/480, com HE zero. `LEIS.md:79-82`. Pertence à 7.

**3. Cura na origem e teto**

| Ponto | Troca proposta | Produto entra/sai |
|---|---|---:|
| A | Transportar `extras` em `PausaJanela`, preservar `decisao` e consumir a autorização antes da negativa. A cota completa precisa distinguir minutos declarados efetivos das pontas pendentes. `pausa_janela.py:16-19,75,125-126`, `noturno.py:61-84` | Estimativa +8 a +12 líquidos [nao verificado] |
| B | Substituir a guarda geral pela família efetiva, usando o juiz existente `eh_turno_partido` e o desenho do dia. `escala/servico_jornada.py:130-156`, `noturno.py:155` | 2/1 |
| C | Retirar a dependência exclusiva da L-084. Consumir `Intrajornada.causa` e preservar a exceção indenizável e a dúvida específica da L-084. `noturno.py:126-127`, `intrajornada.py:44-45,88-89` | 2/2, estimativa [nao verificado] |

- A autorização efetiva ainda carece de campo próprio. `PausaJanela.decisao` contém a decisão administrativa, enquanto `base`, `trabalho_base` e `fora_entrada/saida/dia` contêm os recortes julgados. `pausa_janela.py:16-19,107-126`.
- Teto informado 170/170 e 180/180 pelo laudo. Conferência independente do diff [nao verificado].
- Cura integral estimada em 179–183 linhas de produto, antes de recuperar redundâncias, e pelo menos seis linhas adicionais de teste. Faltariam 9–13 e pelo menos 6, respectivamente [nao verificado]. [nao verificado]
- Redução proposta: transportar `extras` e acrescentar ao laço de impedimentos a causa `extra declarada na escala: cota da HE depende da fatia 8`. Preservar trabalho e noturno. `noturno.py:58-62,160-161`.
- Recuperar linhas consumindo as causas de turno aberto e par relâmpago já publicadas em `Intrajornada.causa`. `intrajornada.py:62-69,88-89`, `noturno.py:120-123`. Meta reduzida 170 de produto [nao verificado]. O encaixe dos testes ainda precisa de conferência. [nao verificado]
- **DECIDIDO PELA LEI N-9, N-12 e seção TETO do contrato.** Se faltar espaço, somente A perde a cota numérica. B e C precisam de cura. `CLAUDE.md:231-235`.

**4. Famílias de entrada que o contrato precisa explicitar**

| Família | Resposta esperada e prova |
|---|---|
| Decisão | Autorizada: excedente devido. Negada: zero ressalvada autorização da escala. Vazia: zero certo ou dúvida. Falha: dúvida. Testes existentes `test_v3_noturno_dos_julgados.py:106-112`. | [nao verificado]
| Autorização da escala | Minutos efetivamente autorizados pela declaração. Prova antiga `test_o146_extra_declarada_da_escala.py:185-240`. Falta prova na porta nova. |
| Régua | Relógio no contínuo; régua legal especial no partido. B13 cobre apenas consulta vazia. `regua_cct.py:112-114`, `test_v3_noturno_dos_julgados.py:102`. |
| Ciclo | Trabalho comum determinado; folga, dia misto ou cota especial aguardam classificação. `noturno.py:58,153-154`, `pontualidade.py:115-118`. |
| Pausa | Batida ou confirmada: descontar. Indenizável: conservar o trabalho. Indeterminada: dúvida. B15/B17 existentes, falta ausência de célula. `test_v3_noturno_dos_julgados.py:104,123-126`. |
| Feriado | Cota na 8, inclusive aviso específico da dobra 12x36. B10/B11/B20. `test_v3_noturno_dos_julgados.py:99-100,136-138`. |
| Crédito | Cota na 8 quando há interferência. Prova existente `test_v3_noturno_dos_julgados.py:148`. |

As leituras encontraram novas combinações porque os testes anteriores cobriam famílias isoladas e a guarda misturava seus efeitos. `noturno.py:61-84,126,155`. [nao verificado]

**5. Pedido ao construtor — terceira volta com escopo reduzido**

1. Curar B pelos dois casos escritos acima, conferindo também turno genuinamente partido com régua legal, cuja cota continua indeterminada. `regua_cct.py:98-114`.
2. Curar C pelo caso sem célula. Controle indenizável: mesmos 480 trabalhados e noturnos, legal 548,571429. Preservar B17. `LEIS.md:79`, `noturno.py:126-127`.
3. Em A, transportar a declaração e publicar causa específica nos quatro campos de HE até a fatia 8. Conservar as contas de trabalho e noturno dos casos acima. `DOSSIES.md:180-187`.
4. Plantar cinco defeitos: ignorar a declaração na negativa; restaurar a guarda global da CCT; liberar régua legal do partido; restringir novamente a dúvida de pausa à L-084; retirar a exceção indenizável. `noturno.py:61,126,155`.
5. Conferir 170/180 antes de entregar, preservar os REDs anteriores e a porta única. Se o escopo reduzido ainda exceder o teto, registrar a insuficiência sem pouso. `CLAUDE.md:166-178,231-235`. [nao verificado]

**6. Medida de produção, somente leitura**

Função real para as duas competências: `diff_calculador.py:69-97`, `_dia_e_pares_v3`, opção `--dia-e-pares-v3 --mes 11/12 --ano 2026`, respeitando `app/ponto/janelas.py:66-69`.

| Ponto | Filtro por causa e minutos a medir | 11/2026 e 12/2026 |
|---|---|---|
| A | `extra_declarada_do_dia` positiva, base excedente, decisão vazia ou negada. Somar minutos declarados trabalhados. `pausa_janela.py:75,107-126` | Pessoas/dias/minutos [nao verificado] |
| B | Régua legal, contínuo, autorizado, HE sem número. Somar excedente determinado e parcela noturna. `noturno.py:72,155-160` | Pessoas/dias/minutos [nao verificado] |
| C | `fonte='sem pausa julgada'`, pausa devida, não indenizável, fora da L-084. Somar pausa devida e minutos publicados indevidamente. `intrajornada.py:34-45` | Pessoas/dias/minutos [nao verificado] | [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 10:57 · sessao 8e1f45d7c923 · EMOJI-VIRA-ICONE · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 57 | proximo: registrar a lista | onde: app/docs/BACKLOG.md:3044

**57 telas identificadas, 285 pontos de emoji em 71 arquivos.** Contagem por ocorrência no código, incluindo seletores U+FE0F e sem multiplicar partials compartilhados. Uso efetivo em produção [nao verificado]. C = computador/web, A = aplicativo, C+A = ambas as cascas (`app/core/context_processors.py:200-216`). Os caminhos da tabela são relativos a `app/templates/`, salvo indicação.

| Pontos | Tela e rota | Aparelho | Arquivo:linha e emojis | Tipográficos |
|---:|---|---|---|---:|
| 27 | Manual do Administrador `/manual/` | C | `core/manual.html:36,93,108,121,138,150,159,208,212,219,265-282,362` ☐⚠️📊✅✏️💬📋⚡🚨📖 | 61 |
| 23 | Chamado local `/chamados/local/<id>/` | C+A | `chamados/detalhe_local.html:24-378`, `partials/_pergunta_card.html:29` 👁👤🚨⚡🏢🤖📋📅✅❌⚠️🔥🔧📎✏️💬 | 4 |
| 21 | Central de Atendimento e Solicitações VA/VT — conversa compartilhada | C | `chamados/partials/modal_fio.html:29-729` 📭🚨⚡⚠️⛓️🔔🔧👤🏢🤖✅⚓👁 | 6 |
| 14 | Férias `/ferias/` e aba Férias da ficha de Colaboradores, Postos, Benefícios, Folha e Retrato | C+A | `ferias/_secao_colab.html:16,77,83,95,103,106,129,140,141,162,165,202-204` ⚠💰🗑✎ | 0 |
| 14 | Chamados, Central, Meu Atendimento, Turnos abertos, Justificativas e Resolver `/chamados/resolver/` — notas gravadas | C+A | `app/chamados/views.py:1187,1191`, `services/acoes_chamado.py:132,171`, `utils.py:19-23`, `management/commands/alertar_chamados_sla.py:44`, `app/ponto/management/commands/detectar_ausencias.py:868,880` 🔓👤✅❌📎💬⚠️ | 0 |
| 13 | Bater Ponto `/ponto/bater/`, `/ponto/bater-v2/` | C | `ponto/bater_ponto_v2.html:68,91,99,126,220,293`, `triagem/fora_horario.html:5`, `triagem/turno_regularizar.html:5,8,25,37` ⚠️📷📍✅📋📅 | 1 |
| 10 | Chamado GLPI `/chamados/<id>/` | C | `chamados/detalhe.html:34-129` 👤🚨⚡🏢🤖📋✏️💬 | 0 |
| 10 | Glossário Trabalhista `/glossario/` | C | `core/glossario.html:118,123,128,133,154` ⚠️ | 1 |
| 10 | Painel Operacional `/painel/` | C | `core/painel_operacional.html:128,130,131,140`, `core/_painel_card.html:35,42,45,67,69,70` 🔴📍🔍📺⚠📋⚡ | 5 |
| 8 | Atendimento por pessoa `/chamados/colaborador/<id>/` | C | `chamados/fio_colaborador.html:119-286` 📍📭👤🔓🏢👁 | 1 |
| 8 | Turnos em Aberto `/ponto/turnos-abertos/` | C | `ponto/turnos_abertos.html:115,129`, `chamados/partials/painel_chamado_turno.html:11,15,17,53` 📋👤🚨⚡🏢🤖 | 1 |
| 8 | Painel Situacional inicial `/` | C | `core/dashboard2.html:81,264`, `core/_d2_feed.html:7,17-19` 🔨⚠️👤📍 | 1 |
| 8 | Vincular Colaboradores `/colaboradores/vincular/` | C | `colaboradores/partials/painel_vinculo.html:21,266`, `agenda_modal.html:142,170`, `agenda_edit_dia.html:35,115,123,128` 📞📅✎📤⚠📋 | 12 |
| 7 | Central de Atendimento `/chamados/`, `/chamados/painel/` | C | `chamados/painel_gestao.html:147,159,184,185`, `partials/_lista_chamados.html:85,97,99` 🔍👤🚨⚡🔔🔓 | 4 |
| 7 | Inteligência Operacional `/inteligencia/` | C | `inteligencia/index.html:49,55,72,154,204` ⚡🔴🟡🔵👤📍💰 | 2 |
| 7 | Bem-vindo `/onboarding/` | C+A | `core/onboarding.html:55,60,68,77,85,97,110` 📷📸🔔📍📱📋✅ | 0 |
| 7 | Fechamento `/ponto/fechamento/` | C | `ponto/fechamento.html:183,214,217,235,288`, `partials/painel_fechamento.html:84,109` 🔍⚠🔒📊✅ | 3 |
| 6 | Usuários e Permissões `/configuracoes/usuarios-ad/` | C | `core/config/usuarios_ad.html:53,62,78,88`, `_ficha_setor.html:4`, `_ficha_usuario.html:42` 📁💤👤 | 0 |
| 6 | Painel do Supervisor `/supervisor/` | C | `core/dashboard_supervisor.html:51,57,71,80,105` ✅⚠️📍📋 | 0 |
| 6 | Batidas Offline Pendentes `/ponto/offline-pendentes/` | C | `ponto/batidas_offline_pendentes.html:33,80,98,100` ✅⚠️📍 | 0 |
| 5 | Dados do colaborador `/colaboradores/<id>/detalhe/` | C | `colaboradores/detalhe.html:17,18,19,102,188` 🎯📍🔴 | 0 |
| 5 | Configurações `/configuracoes/` | C | `core/config/hub.html:11,25,33,65` 🏢📅📋⚙️ | 0 |
| 5 | Ausências `/ponto/ausencias/` | C | `ponto/ausencias.html:67,81,167`, `partials/painel_ausencia.html:98` 🔍⚠🗂️ | 1 |
| 4 | Central de Justificativas `/ponto/justificativa/fila/` | C | `ponto/fila_justificativas.html:64,77,129`, `partials/painel_justificativa.html:15` 🔍✗📋🔗 | 3 |
| 3 | Postos `/colaboradores/postos/` | C | `colaboradores/postos.html:42,56`, `partials/_postos_tabela.html:24` 🔍📍 | 2 |
| 3 | QR Code — App Hasner WK `/qrcode-app/` | C | `core/qrcode_empresa.html:6,12` 📱🖨️ | 0 |
| 3 | Meu Atendimento `/chamados/meu-atendimento/` | C+A | `chamados/meu_atendimento.html:87,123,140` 📋📭 | 0 |
| 3 | Regularizar retorno `/ponto/regularizar-retorno/` | C | `ponto/regularizar_retorno.html:17,51` 🚨⚠️ | 0 |
| 3 | Justificar Ponto `/ponto/justificativa/abrir/` | C+A | `ponto/justificativa_form.html:19,74` ✅⚠️ | 0 |
| 3 | Materializar Saída Retroativa `/ponto/justificativa/<id>/materializar-saida/` | C | `ponto/materializar_saida_retroativa.html:17,32` ⚠️⛔ | 0 |
| 2 | Mapa do Painel Operacional, Painel Situacional `/colaboradores/painel-situacional/`, Ficha, Dados do colaborador e Furos `/relatorios/furos/` | C+A | `ponto/partials/geo_detalhe_turno.html:10,34` ⚠🚩 | 0 |
| 2 | Verificação de PDF Auditável `/chamados/verificar/<hash>/` | C | `chamados/verificar_pdf.html:31,53` ⚠✗ | 1 |
| 2 | Histórico de chamados `/relatorios/historico-chamados/` | C | `relatorios/historico_chamados.html:77,89` 🔍ℹ️ | 1 |
| 2 | Feriados `/configuracoes/feriados/` | C | `core/config/feriados.html:20,28` 🌐 | 1 |
| 2 | Solicitações VA/VT `/colaboradores/beneficios/solicitacoes/` | C | `colaboradores/painel_solicitacao_beneficio.html:23,24` ✅❌ | 1 |
| 2 | Meus Holerites `/holerite/meus/` | C+A | `holerite/meus.html:16,24` ✅📄 | 0 |
| 1 | Login `/login/` | C | `login.html:143` ⚠ | 0 |
| 1 | Comunicados `/comunicados/console/` | C | `comunicados/console.html:13` 🔔 | 0 |
| 1 | Lançar ausência `/ponto/ausencias/lancar/` | C | `ponto/lancar_ausencia.html:16` 🔍 | 0 |
| 1 | Verificação de comprovante/documento `/holerite/verificar/<id>/`, `/holerite/verificar-documento/<id>/` | C | `holerite/verificar.html:43` ✗ | 1 |
| 1 | Confirmação de leitura `/holerite/confirmacao/` | C | `holerite/confirmacao.html:28` ✅ | 0 |
| 1 | Histórico de atestados `/ponto/ausencias/<id>/atestados/` | C | `ponto/historico_atestados.html:12` 🚨 | 0 |
| 1 | Exportar Domínio `/folha/exportar/` | C | `folha/exportar.html:56` 🔎 | 1 |
| 1 | Folha de Pagamento anterior `/folha/` | C | `folha/index.html:26` 🔎 | 0 |
| 1 | Exclusão de Dados Pessoais `/exclusao-dados/` | A | `core/exclusao_dados.html:14`, `app/core/views.py:962-966` 📄 | 0 |
| 1 | Novo/Editar posto `/colaboradores/postos/novo/`, `/postos/<id>/editar/` | C | `colaboradores/posto_form.html:81` 📍 | 0 |
| 1 | Colaboradores `/colaboradores/` | C | `colaboradores/lista.html:34` 🔍 | 1 |
| 1 | Menu Ajuda — compartilhado pelas telas autenticadas da casca web | C | `base.html:112,268` 📖 | 0 |
| 1 | Filtro Praça — Colaboradores, Postos e relatórios Horas `/relatorios/horas/`, Inconsistências `/inconsistencias/`, Absenteísmo `/absenteismo/`, Atestados `/atestados/`, Férias vencendo `/ferias-vencendo/`, Afastados `/afastados/`, Benefícios `/beneficios/` | C | `core/_filtro_praca.html:3` 🔍, `app/relatorios/urls.py:11-19` | 0 |
| 1 | Ficha — Colaboradores, Postos, Benefícios VA/VT `/colaboradores/beneficios/`, Folha `/folha/gestao/` e Retrato `/folha/exportar/retrato/` | C+A | `colaboradores/partials/painel_colaborador.html:95` ⚠ | 3 |
| 1 | Calendário da ficha, Dados do colaborador e diagnóstico do Painel Situacional | C+A | `ponto/partials/_veredito_lote_barra.html:6` ☑ | 4 |
| 1 | Botão compartilhado da Central, Vincular e Painel Operacional | C | `colaboradores/partials/botao_painel_situacional.html:26` 📊 | 0 |

**Fora das telas:** comentários 9 (`app/static/css/hasner-ui.css:1180`, `app/static/js/dropdown.js:2`); docstrings 13 (`app/chamados/models.py:4277`, `app/core/services/painel_op.py:4`); comandos 16 (`app/ponto/management/commands/checklist_golive.py:151`, `app/tools/check_frontend_urls.py:118`); log 1 (`app/static/js/hasner-icons.js:29`); notificações 34 (`app/api/views.py:2406`, `app/chamados/services/acoes_chamado.py:139`); WhatsApp 0; outros internos 8 (`app/chamados/services/painel.py:513`, `app/ponto/services/triagem_batida.py:67`).
**Renderização [nao verificado]:** outros 26 pontos em `ponto/bater_ponto.html:50-272` (17), `holerite/lista_dp.html:32,58` (2), `chamados/partials/tabela_chamados.html:34-61` (5), `core/_d2_alertas.html:6,36` (2).

**Tipográficos:** 169 no código, 135 com caminho de tela identificado. Além da tabela, Contas e setores 3 (`core/config/_contas_setores_contas.html:12,16`, `app/static/js/contas-setores.js:168`); Plano de Escalas 1 (`escala/_tipos_resultado.html:51`); Folha 4 (`folha/gestao.html:93`, `_gestao_lista.html:31`, `_gestao_colunas.html:16,29`); Fila de flip 2 (`ponto/flip_fila.html:15,17`); Histórico de lançamentos 1 (`holerite/historico_lotes.html:35`); Espelho PDF 1 (`relatorios/espelho_pdf_avulso.html:80`); paginação compartilhada 1 (`app/static/js/hasner-table.js:322`). A L10 libera expressamente as setas e ▶◀. Não menciona ✓✕★▾ expressamente (`app/docs/LEIS-UI.md:121-146`).

**Carona no quadro:** Absenteísmo, Atestados, Afastados e painel de Ausências → AUSENCIAS-UI; relatórios restantes → RELATORIOS-UI, respeitando as exclusões registradas; Resolver → RESOLVER-CALENDARIO-SOBRA-NO-CELULAR; menu e casca do colaborador → TELA-DO-COLAB-VISUAL (`app/docs/BACKLOG.md:3036,3043,3138,3590,2745`). Vincular → VINCULAR-UI (`:3034`); Central → CENTRAL-DE-ACAO-LISTA-F5 (`:3122`). Plano de Escalas tem somente seta tipográfica (`:3037`, `escala/_tipos_resultado.html:51`).
**Conferência:** Python e `rg`, com enumeração independente dos 1.252 arquivos, encontraram exatamente 432 pontos brutos em 112 arquivos e 169 tipográficos em 65 arquivos. Diferenças: zero. Retirados os 40 tipográficos sobrepostos, restam 392 pontos = 285 de tela + 81 fora de tela + 26 sem render comprovado. As 57 telas são as identificadas nominalmente, sem multiplicar o menu geral por todas as páginas herdeiras. Total adicional dessas páginas e renderização nativa [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 10:55 · sessao a7765e560b72 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 11 | proximo: terceira volta da fatia 7 | onde: app/ponto/calculador/noturno.py:61

**1. Os três pontos de x_3**

- Pausa sem horário: **aberto com o dono**. Precedência da base preservada. `noturno.py:47-55`.
- Hora reduzida convencional: **fechado**. Publica 411,428571 minutos legais sobre 360 de relógio. `noturno.py:148`.
- Zero sem decisão em dia normal: **fechado** nos casos originais CLT e 12x36. `noturno.py:72-79`.

**2. As quatro grandezas de HE**

Dia comum, cadastro certo, régua de relógio. `Z` = quatro zeros, `D` = quatro campos sem número, `H` = (sobra, 0, interseção noturna, 0). Cada casa mostra código → regra. `noturno.py:57-106`.

| Decisão | Sobra zero | Tolerada | Acima da tolerância |
|---|---|---|---|
| Sim | Z → Z | Z → Z | H → H até 120; depois D → D |
| Não | Z → Z | Z → Z | Z → Z |
| Vazia | Z → Z | Z → Z | D → D |
| Consulta falhou | D → D | D → D | D → D |

O zero da negativa sai **depois** das guardas de feriado, folga, crédito e compensação. Nos quatro casos retorna D, corretamente reservados à fatia 8. `noturno.py:58-62,151-156`; contrato N-9.

**Bloqueios**

1. **HE declarada pela escala desaparece.** Escala 22–06, pausa de 60, extra declarada de 60 após a saída, saída às 07h. Consulta vazia produz D; negativa sobre eventual ponta adicional produz Z. A regra já autoriza os 60 minutos declarados. `app/docs/DOSSIES.md:180-187`.
   Porta de produção: `pausa_janela.py:75,107-116` lê a autorização do cadastro; `diff_calculador.py:95` entrega o julgado. Conserto: transportar a autorização já julgada e consumi-la em `noturno.py:61,73-79`.
2. **CCT autorizada perde até o zero certo.** B13 com decisão `autorizado` devolve D mesmo com jornada exata. Com saída às 06h, numa escala contínua de base 12x36 e ciclo 6x1, deveria formar HE (60,0,0,0). A régua legal tem efeito reservado ao turno partido. `app/core/regua_cct.py:98-114`.
   Porta de produção: `cadastro.py:84-88` e `app/core/regua_cct.py:445`. Conserto: restringir a guarda de `noturno.py:155` à família que efetivamente usa essa régua.
3. **Pausa fixa sem confirmação fora da L-084.** Escala 22–06, pausa cadastrada 02–03, marcas 22–06, sem célula, intervalo não indenizável. Publica 480 trabalhados e noturnos apesar da pausa indeterminada. `app/docs/LEIS.md:79`; `intrajornada.py:44-45`.
   Porta de produção: `dia_e_pares.py:99-106`, `pausa_janela.py:36-38,91-103`. Conserto: aproveitar a dúvida da pausa já julgada em `noturno.py:126-127`, também fora da L-084.

**3. L-084**

Com pausa batida, publica trabalho e noturno normalmente. Cala as sete grandezas diante de turno aberto, par relâmpago, cadastro indeterminado, outras pendências, identidade ausente ou pausa por duração sem atribuição. A pausa devida sem julgamento e não indenizável está coberta dentro da L-084. `noturno.py:117-141`. Fora dela, permanece o bloqueio 3.

**4. Dupla contagem**

Dentro de cada bloco, base e pontas são disjuntas. `fora_dia` substitui as outras pontas, e os descontos por duração atualizam os respectivos campos. `pausa_janela.py:108-126,138-148`. Não encontrei dupla contagem no caminho normal. Sobreposição artificial entre blocos [nao verificado] em produção.

**5. Provas anteriores**

- B01–B12 e B14–B20 preservam os valores visíveis no patch. Os valores antigos raspados como `[cpf]` impedem certificar igualdade numérica integral. `test_v3_noturno_dos_julgados.py:90-137`; [nao verificado].
- B13 é o caso convencional pedido, com 360/360/411,428571 e quatro zeros para consulta vazia. `test_v3_noturno_dos_julgados.py:102`.
- B17 ganhou o caso de pausa sem julgamento. `test_v3_noturno_dos_julgados.py:124`.

**6. Legibilidade**

Pior linha: `noturno.py:155`. Reúne três condições de entrada e três exceções de régua, escondendo o bloqueio 2.

**7. Seis mutações silenciosas para acrescentar às provas**

Sobrevivência por leitura, execução [nao verificado].

- `noturno.py:58-62` — antecipar a negativa aos impedimentos. Produção: feriado com recusa.
- `noturno.py:75` — retirar `fora_entrada`. Produção: entrada antecipada não tolerada, sem decisão.
- `noturno.py:126` — retirar a exceção indenizável. Produção: L-084 com intervalo indenizável.
- `noturno.py:132` — retirar a guarda de múltiplas jornadas com pausa por duração. Produtor dessa combinação [nao verificado].
- `noturno.py:99` — aceitar cota superior à base. Em memória, pois a porta atual não fornece cotas externas.
- `noturno.py:103` — somar um minuto a HE100 positiva. B11 confere apenas a parcela noturna. Em memória. `test_v3_noturno_dos_julgados.py:74-85,100`.

Fila anterior preservada: pausa residual (`noturno.py:37-45`), empate de cotas (`noturno.py:88-105`), apelido indireto no selo (`test_s5b_porta_unica.py:38-44`), crédito parcial no dia anterior (`diff_calculador.py:96`) e cadastro da hora simples fora do 12x36 (`app/core/regua_cct.py:501-503`).

**8. Teto**

Pelo patch fornecido, produto **170/170** (162+3+5) e testes **180/180** (166+1+1+4+8). `git diff --numstat HEAD~2` falhou por ausência de repositório Git na cópia. Conferência independente [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 10:54 · sessao 1e7755ac91e7 · - · - · origem=Ronald (tmux)

Meu recorte tem 101 pictogramas em 30 arquivos, dos quais 82 em 28 arquivos com uso identificado. Há 19 pontos em dois templates sem render encontrado, `app/templates/ponto/bater_ponto.html` e `app/templates/holerite/lista_dp.html` (`app/ponto/views.py:378-379`, `app/holerite/views.py:97-103`).

Há 23 sinais tipográficos em 18 arquivos, dos quais um pertence ao template antigo de holerites (`app/templates/holerite/lista_dp.html:10`). Inventário detalhado, rotas e referências enviados ao agente principal.

## 31/12 10:54 · sessao 417b55b2297b · - · - · origem=Ronald (tmux)

Varredura do grupo concluída e consolidada com a coordenação.

- 196 pontos em 40 arquivos, 189 com ligação a interface encontrada e 7 sem tela comprovada.
- 114 sinais tipográficos, dos quais 110 aparecem em interfaces comprovadas.
- Sete telas de relatórios compartilham o pictograma de `app/templates/core/_filtro_praca.html:3`.
- As ocorrências compartilhadas, rotas, contagens e referências foram entregues à coordenação.

Nenhum arquivo foi alterado.

## 31/12 10:54 · sessao 7eb885ab499e · - · - · origem=Ronald (tmux)

- Python/JS/CSS somam 95 pontos de emoji em 38 arquivos e 32 caracteres tipográficos.
- 14 pontos aparecem em notas de chamados, em cinco arquivos: `chamados/views.py:1187,1191`, `chamados/services/acoes_chamado.py:132,171`, `chamados/utils.py:19–23`, `chamados/management/commands/alertar_chamados_sla.py:44`, `ponto/management/commands/detectar_ausencias.py:868,880`. Renderização compartilhada demonstrada em `templates/chamados/detalhe.html:108`, `detalhe_local.html:116`, `fio_colaborador.html:251`, `partials/modal_fio.html:521`, `partials/_card_atendimento.html:55`, `partials/_lista_resumo.html:79`, `partials/_lista_chamados.html:60`, `partials/_resolver_pessoa.html:5`, `partials/painel_chamado_turno.html:57`, `templates/ponto/partials/painel_justificativa.html:99`.
- 81 pontos restantes: comentários 9 (`static/css/hasner-ui.css:1180`, `static/js/dropdown.js:2`); docstrings 13 (`chamados/models.py:4277`, `core/services/painel_op.py:4`); comandos 16 (`ponto/management/commands/checklist_golive.py:151`, `tools/check_frontend_urls.py:118`); console/log 1 (`static/js/hasner-icons.js:29`); notificações 34 (`api/views.py:2406`, `chamados/services/acoes_chamado.py:139`); internos 8 (`chamados/services/painel.py:513`, `ponto/services/triagem_batida.py:67`). Os títulos de notificações seguem WebPush/FCM (`chamados/push_utils.py:29`, `chamados/fcm_utils.py:76`), impressão em painel [nao verificado].
- Tipográficos visíveis adicionais: `ponto/services/triagem_batida.py:278` → Bater ponto; `static/js/contas-setores.js:168` → Contas/setores; `static/js/hasner-table.js:322` → paginação compartilhada de 17 templates. `relatorios/pdf_espelho.py:576` ★ é documento PDF.

## 31/12 10:41 · sessao 223d76b40392 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | bloqueia 11 | fila 4 | proximo: aprovar novo teto | onde: bin/selos_pouso.py:68-112

**Condições do x_4, parte 5**

As estimativas abaixo são linhas que entram em ferramenta/teste, respectivamente. Ainda não foram implementadas. [nao verificado] [nao verificado]

- **Anotação — cumprida para os 53.** Três recibos, dois inteiramente verdes, nenhum vermelho entre os que seriam dispensados. Para os oito, faltam pelo menos dois comboios em anotação. Custo 0/0. (x_6_recibos.txt:1-9)
- **B3 — aberto, S.** Documento vigiado muda após a bateria e a cobrança aceita. Corrigir `igual` para preservar a comparação dos documentos vigiados, inclusive no merge exclusivamente documental. **5/8.** (bin/selos_pouso.py:11,105-110)
- **B4 — aberto, S.** Elo intermediário quebra uma dependência que o topo restaura. A prova do topo pode cobrir código que não foi testado. Exigir prova própria dos elos cujas entradas divergem, incluindo a ordem de subida. **12/12**, estimativa conservadora, com eventual custo adicional nos lançadores [nao verificado]. (bin/selos_pouso.py:48-49,110-112)
- **B5 — aberto, S.** Nova tentativa encontra vermelho, falha ao publicar e sobra recibo verde anterior. Registrar tentativa pendente antes da bateria e encerrá-la somente pela gravação válida. **10/10.** (bin/suite_impacto_host.sh:481-496; bin/selos_pouso.py:96-112)
- **B6 — aberto, S potencial.** O leitor do recibo confere nomes, mas não o tipo regular das entradas certificadas. O executor já recusa links. Conferir também o modo Git em `verde`. **5/5.** Passagem indevida efetiva [nao verificado]. (bin/selos_pouso.py:36-39; bin/suite_impacto_host.sh:24-27)
- **B7 — aberto, S.** Uma dependência transitiva omitida ou alteração ambiental pode deixar obrigatoriedade invisível. Fechar o mapa por selo e mandar rodar quando o ambiente não puder ser certificado. **8/10**, mais revisão dos dados. Censo completo das dependências [nao verificado]. (bin/selos_pouso.py:26-35,70-78)

**Condições do x_3, itens 4 a 9**

- **4 — aberto, R.** Carimbo avança durante a bateria por documento irrelevante e perde-se toda a rodada. Aceitar a equivalência segura da base em `grava`, preservando as demais conferências do plano. **3/6.** (bin/selos_pouso.py:80-82)
- **5 — aberto, S.** Mesmo problema do B4, incluindo reutilização posterior da prova ao retornar a elo antigo. Incluído no B4. (bin/selos_pouso.py:110-112)
- **6a — aberto, S.** Limpar os recibos apaga a lembrança do vermelho. A inteira seguinte pode renovar a possibilidade de dispensa. Guardar impedimento persistente, com ausência do registro tratada conservadoramente. **8/8.** (bin/selos_pouso.py:21-24,56-68)
- **6b — aberto, R.** Impressões envelhecidas tornam selos permanentemente obrigatórios. Acrescentar comando explícito de atualização que reutilize `impressao` após revisão das entradas. **9/6.** (bin/selos_pouso.py:26-35,72,115-122)
- **7 — aberto, R.** O censo rejeita como certificado a bateria parcialmente dispensada. Ler o recibo correspondente, reutilizar `verde` e preservar a exigência dos 168 defeitos executados pelo censo. **0/22.** (bin/tests/test_censo_antes_da_vaga.sh:238-267)
- **8 — aberto, R.** Recibo vermelho de comboio maior pode invalidar prova verde do menor. Restringir a seleção à cobertura efetivamente certificada, aproveitando o B4. **3/4 adicionais.** Fila técnica. (bin/selos_pouso.py:106-112)
- **9 — aberto, T.** A skill omite o import tardio da volta intermediária. Acrescentar a informação na linha 22. **0/0**, uma linha documental. (bin/volta_intermediaria.sh:3,68-73; .claude/skills/suite-e-pistas/SKILL.md:22)

**As duas linhas do x_7**

- **FILA, JSON — fechado.** A cópia tem 53 registros habilitados e oito em anotação. (bin/tests/test_selos_pouso.sh:101-104)
- **FILA, volta intermediária — aberto, S.** Conferente ausente deixa `tardio_rc=0`. Além disso, a base da obra é passada como se fosse o commit em produção. Recusar conferente ausente e usar o carimbo real. **5/8.** (bin/volta_intermediaria.sh:40,51,67-71,99-111)
- **FILA-2, hook — aberto, S potencial.** HEAD sem juiz deixa de cobrar recibo. Recusar essa ausência na main e testar a integração pelo hook real, inclusive a remoção do juiz na candidata. **4/14.** (bin/commit_msg.sh:53-60; bin/tests/test_hook_mensagem_em_toda_copia.sh:126-154)
- **FILA-2, comentário — aberto, T.** Nomear `test_hook_mensagem_em_toda_copia.sh` na referência ao caso 4. **0/1.** (bin/tests/test_wrapper2_lista_fechada.sh:247)

**O censo e o ganho**

- No pouso, o censo já executa os 168 defeitos. Continua fazendo isso com a dispensa ligada, pois está fora do mapa. (bin/suite_impacto_host.sh:50-53; bin/tests/test_censo_antes_da_vaga.sh:336-346,917-952)
- A perda acontece nas futuras voltas intermediárias. Sem certificado anterior aproveitável, executa novamente os 168. Pode ficar verde normalmente ou atingir o teto de 420 segundos. (bin/tests/test_censo_antes_da_vaga.sh:336-346,948-968; bin/suite_impacto_host.sh:29-30)
- As medições integrais foram de 206 a 254 segundos, aproximadamente 3,4 a 4,2 minutos. O dossiê estimou economia de 12min52s. O custo adicional exato e se elimina todo o ganho [nao verificado]. (app/docs/RELATO.md:2354,28569,30851)

**Teto e ordem**

- Obrigatórios são B3–B7, os itens 4, 6a, 6b e 7, a correção do import tardio e a cobrança pelo hook. Estimativa total de **69 linhas de ferramenta e 109 de teste** [nao verificado]. [nao verificado]
- Fila técnica de quatro pontos — completar anotação dos oito, item 8, skill e comentário. O adiamento dos pontos expressamente listados para antes da dispensa exige aval. (app/docs/BACKLOG.md:3599,3609)
- A soma informada de 124+45+18+9+1 é 197. Não há repositório Git nesta cópia para conferir o `numstat`. Contagem independente do diff e excesso atual de teste [nao verificado]. [nao verificado]
- Com a estimativa, chega-se a **266 linhas de ferramenta, 66 acima do teto**. Não identifiquei 66 linhas novas removíveis com segurança. Possibilidade de fechar em 200 [nao verificado].

**Comboio de telas das 10:20**

- **51 dos 53** seriam dispensados, mantendo as condições do terceiro recibo. Dos 58 candidatos, sete continuam em anotação. (x_6_recibos.txt:7-9; bin/tests/test_selos_pouso.sh:102-104)
- Os dois habilitados restantes, `test_medicao_de_cron_nao_expira.sh` e `test_sombra_texto_todo.sh`, têm impressões divergentes na cópia, conferidas pelos bytes. (bin/selos_pouso.json:414-424,636-642)
- No comboio que altera o próprio mapa, rodam os 149. (bin/selos_pouso.py:6,50,78)
- Dos 61 registros, 18 dependem de `juizes.py`, sendo 16 habilitados. As impressões envelhecem até atualização explícita dos dados. Não existe comando próprio de renovação. (bin/selos_pouso.json:6-758; bin/selos_pouso.py:115)

Cabe novo aval para teto, volta adicional e adiamento da fila indicada. (x_2_respostas.txt:3; app/docs/RELATO.md:31144)

PERGUNTAS DE LEI: 1

## 31/12 10:32 · sessao be47590072cb · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes; opus verificar com APROVA-DIFF | onde: bin/tests/test_selos_pouso.sh:104

**Construção entregue na cópia.**

- 8 selos em anotação e 53 fora de anotação. Os demais bytes do JSON foram preservados. `bin/selos_pouso.json:2`
- Teste exige os 61 registros, a leitura do próprio selo e exatamente os oito nomes de L-1. Três linhas adicionadas, dentro do teto. `bin/tests/test_selos_pouso.sh:102`

**L-3 — Impressões desatualizadas**

| Selo | Arquivo alterado |
|---|---|
| `test_medicao_de_cron_nao_expira.sh` | `app/config/crons.py` (`bin/selos_pouso.json:414`) |
| `test_sombra_texto_todo.sh` | `bin/sombra_regras_pessoais.py` (`bin/selos_pouso.json:636`) |

Ambos continuam obrigatórios pelo motivo `impressao mudou`. `bin/selos_pouso.py:72`

**Execução local**

`bash bin/tests/test_selos_pouso.sh` apresentou:

- JSON da BASE: rc 1, `VERMELHO: 61 registros, 8 em anotacao`.
- JSON novo: rc 0, `test_selos_pouso: OK`.

**Três defeitos plantados e revertidos**

| Onde | Troca literal | Caso que caiu |
|---|---|---|
| `bin/selos_pouso.json:48` | `"anota": true` → `"anota": false` | Faltou um dos oito |
| `bin/selos_pouso.json:26` | `"anota": false` → `"anota": true` | Sobrou um dos 53 |
| `bin/selos_pouso.json:48` e `:26` | Ambas as trocas simultâneas | Oito anotando, com nomes errados |

Os três retornaram rc 1 pelo caso de `bin/tests/test_selos_pouso.sh:104`. JSON restaurado ao resultado pretendido.

Diff restrito aos dois arquivos autorizados, `git diff --check` limpo e HEAD na BASE. Certificação final pendente do Code e do opus. Tempo e recibo do próximo pouso [nao verificado]. [nao verificado]

## 31/12 10:29 · sessao afb867558f8a · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/calculador/noturno.py:57

Cura e provas escritas na cópia, sem commit. Execução dos testes e mutantes [nao verificado]. [nao verificado]

### P-1 a P-6

| Decisão | Entrega | Onde |
|---|---|---|
| P-1 | Hora reduzida conforme o parâmetro efetivo da CCT. | `noturno.py:148` |
| P-2 | Soma do excedente e das pontas, tolerância já julgada, silêncio com zero, negativa e falha de consulta. | `noturno.py:61-84,151-156` |
| P-3 | L-084 preserva trabalho e noturno. Pausa sem julgamento conserva a dúvida. | `noturno.py:117-140` |
| P-4 | `_he` incluído na ordem alfabética de CLASSIFICAR. | `app/core/tests/test_medida_turno_do_par.py:318` |
| P-5 | Precedência da pausa preservada. | `noturno.py:37-55` |
| P-6 | Cura nas funções existentes. Zero juiz novo. | `noturno.py:57,109` |

### Oito contas de papel

Todos os valores em minutos. HE representa as quatro grandezas.

| Caso | Trabalho | Noturno | Legal | HE | Prova¹ |
|---|---:|---:|---:|---|---|
| 1. B13, 6x1 convencional | 360 | 360 | 411,428571 | 0 | 102 |
| 2. Dia normal | 480 | 0 | 0 | 0 | 106 |
| 3. Entrada 07:57, tolerada | 480 | 0 | 0 | 0 | 107 |
| 4. Saída 17:40 | 520 | 0 | 0 | Dúvida, falta decisão | 108 |
| 5. Plantão 12x36 | 660 | 360 | 411,428571 | 0 | 109 |
| 6. Consulta falhou | 480 | 0 | 0 | Dúvida, decisão indisponível | 110 |
| 7. Negativa com sobra de 40 | 520 | 0 | 0 | 0 | 111 |
| 8. L-084, pausa batida | 420 | 0 | 0 | Dúvida, cadastro | 112 |

¹ `app/ponto/tests/test_v3_noturno_dos_julgados.py`, linhas indicadas.

No caso 7, usei a janela desativada para produzir 40 minutos de excedente na própria base e provar que a negativa os zera. `test_v3_noturno_dos_julgados.py:111`.

### Teto contra HEAD~1

| Grupo | Linhas entrantes | Teto |
|---|---:|---:|
| Produto | 162 + 3 + 5 = **170** | 170 |
| Testes | 166 + 1 + 1 + 4 + 8 = **180** | 180 | [nao verificado]

Contagem conferida com `git diff --numstat HEAD~1`. A tabela de provas foi reunida em `test_v3_noturno_dos_julgados.py:88-121`.

### Cinco defeitos para plantar

Todos em `app/ponto/calculador/noturno.py`. Queda esperada nas subprovas de `test_B01_B16_e_decisoes_de_he`.

| Nº | Trecho literal | Troca | Prova que deve cair |
|---|---|---|---|
| 1 | `n if c.cct.hora_reduzida_afastada else n*8/7` (148) | `n` | B13 (102) |
| 2 | `if all(r.decisao=='nao' for r in rs):` seguido de `return [], None` (61-62) | `if any(r.decisao in (None,'nao') for r in rs):` seguido de `return None, 'autorização da HE indisponível'` | Dia normal, entrada tolerada, saída 17:40, plantão normal e HE negada (106-109,111) |
| 3 | `extra += sum(r.fora_entrada+r.fora_saida+r.fora_dia for r in rs)` (75) | `extra += 0` | Saída 17:40 (108) |
| 4 | `extra = 0` (77) | `pass` | Entrada tolerada (107) |
| 5 | `(*AVISOS,*pendencias_he,'escala incerta','classificação do cadastro indisponível')` (119) | `(*AVISOS,'escala incerta','classificação do cadastro indisponível')` | Consulta falhou e L-084 (110,112) |

RED na base e morte dos cinco mutantes [nao verificado]. Cabe ao Code certificá-los.

**PERGUNTAS DE LEI: 0**

## 31/12 10:24 · sessao 96a462b1a621 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: pedir aval para terceira volta | onde: app/chamados/services/fio.py:468

**1. Mesma classe?**

- **B1 — SIM.** Primeiro laudo: “Relógio congelado muda a explicação”. Segundo: “enquanto os demais conservam 17:59:59. A paridade fica quebrada”. Ambos tratam da divergência temporal introduzida pela carga. `x_1_leitura_1.md:5`, `x_2_leitura_2.md:6` (anexos).
- **B2 — NÃO.** Primeiro laudo: “Uma exceção nessa consulta interrompe o montador inteiro”. Segundo: “O contador parcial é dado incorreto introduzido pela volta”. São consequências distintas. `x_1_leitura_1.md:6`, `x_2_leitura_2.md:13` (anexos).

**2. Relógio**

- Antes, sim, cada pergunta que alcançava o juiz temporal lia o relógio naquele momento. A mistura de instantes já existia. `x_3_fatia_2.patch` (linhas removidas do explicador), `app/escala/servico_jornada.py:385-390`.
- Agora há menos instantes independentes, mas a distância temporal pode ser maior. O lote captura o relógio antes de carregar e julgar as perguntas. Os avulsos continuam lendo depois. `fio.py:448-479,661`, `explicador.py:209`.
- Se todas as explicações antigas fossem executadas depois das 18h, todas acusariam a saída faltante. Na versão nova, parte pode aparecer resolvida e parte acusada. É uma diferença efetiva de estado, texto e contagem, embora a variação temporal já existisse. `juizes.py:815-824`, `explicador.py:217-237`, `app/escala/servico_jornada.py:462-469`.
- Existe produtor de carimbo posterior à captura inicial. A validação grava `timezone.now()` e a carga das perguntas ocorre depois da captura. Ocorrência concreta em produção [nao verificado]. `validacao.py:169-182`, `fio.py:448-451,661`.

**3. Contador de órfãos**

- **Antes, sim**, uma exceção na contagem derrubava o modal, pois a soma chamava novamente o juiz fora da proteção. `x_3_fatia_2.patch` (linhas removidas de `views.py:1048` e `fio.py:899`).
- Existe caminho real para falha no segundo cartão. A cadeia é `chamado_orfao_e_regularizavel` → `motivo_fora_da_fabrica` → `cobra_marcos_da_ata` ou `dia_do_fato` → `_orfao_resolvido_cross_meianoite`. `disputa_emissao.py:788-905`.
- A leitura da célula verifica o veredito. A leitura dos marcos pode lançar exceção por estrutura JSON inesperada. Datas inválidas têm tratamento parcial. A existência desse JSON em produção está [nao verificado]. `fabrica_da_celula.py:87-89`, `ponto/marcos.py:48-54`, `ponto/services/lastro.py:64-84`, `juizes.py:92-168`.
- Dois órfãos de datas distintas podem executar consultas independentes de batidas, células e escalas. Uma consulta pode completar e a seguinte falhar. Existe inclusive emissor produtivo desses chamados. `disputa_emissao.py:805-818`, `ponto/turnos.py:1993-2011,3300-3368`, `ponto/management/commands/processar_alertas_turno.py:336-351`.
- O contador parcial altera o rótulo **e a confirmação da operação**. A porta recalcula os órfãos e pode encaminhar três quando o gestor confirmou um. Gravação incorreta de batida ou dinheiro [nao verificado]. `modal_fio.html:654-667`, `acoes_disputa.py:251-269`.

**4. Aplicação literal do PRINCÍPIO**

- **B1 bloqueia.** Há divergência de apresentação criada pela antecipação do relógio. A ausência de produtor pelas portas pertinentes não foi demonstrada. `CLAUDE.md:166-171`.
- **B2 bloqueia.** O contador parcial é regressão demonstrável pelo código, com consultas reais capazes de falhar individualmente. Aplica-se também “Duvida bloqueia”. `CLAUDE.md:166-171`, `fio.py:803-836`.

**5. Menor cura proposta**

- B1, `fio.py:480`. **+2/−0:** se alguma pergunta do universo explicativo não possuir carga, executar `cargas.clear()`. A conversa mista recupera a leitura avulsa anterior, preservando o lote quando completo.
- B2, `fio.py:808-809`. **+3/−2:** calcular primeiro a lista completa de resultados de `_orf` e somente depois atribuí-los aos cartões. Uma exceção deixa todos com o falso inicial.
- Total conservador de **207/250 linhas de produto e 300/300 de teste**. Execução e desempenho após essas curas [nao verificado]. [nao verificado]
- **Volta ao Ronald, sim.** O aval limita a duas voltas e determina retorno quando o teto for ultrapassado. Ambas já foram consumidas. `x_4_aval.txt:28` (anexo).

**6. Fila 1**

- Continua fila. A falha persistente pode multiplicar consultas e prolongar a montagem, sem alterar a classificação dos dois achados. `fio.py:734-747`.
- As 40 conversas com HTML idêntico demonstram a paridade da amostra fornecida. A passagem pelas 18h com carga mista e a falha no segundo órfão estão [nao verificado]. `x_5_medida.txt:5` (anexo).

## 31/12 10:19 · sessao 543f16df4b8b · O280 · leitura · origem=Code

RESUMO: achado | bloqueia 4 | fila 5 | proximo: decidir precedência da pausa e curar três guardas | onde: app/ponto/calculador/noturno.py:58

**1. Pausa sem horário — pergunta de lei.**

- O corte de 19/12 estabelece duas prioridades: base e trecho diurno. Não estabelece qual vence quando são disjuntos. `app/docs/CORTES.md:1069`
- A resposta 1a de 31/12 ordena cronologicamente os dois trechos diurnos num caso com HE. A N-7 do contrato generaliza essa resposta para todo o diurno, mas a precedência sobre a base permanece sem decisão expressa. `x_4_cortes_e_producao.txt:3` (anexo).
- **A — base primeiro:** descontar 22–23. Trabalho 480, base 360, noturno 360, legal 411,43.
- **B — diurno primeiro:** descontar 21–22. Trabalho 480, base 420, noturno 420, legal 480. Diferença de 68,57 minutos legais. Ambas as contas seguem `app/ponto/calculador/noturno.py:42-61,145`.
- Recomendo **A**, que preserva a precedência já implementada pela fatia 3 e seus consumidores. `app/ponto/calculador/pausa_janela.py:138-146`
- **V2:** há uma surpresa. A obra que implementaria o corte de 19/12 encerrou sem pouso. `_pausa_pre_assinalada` somente materializa pausas com janela cadastrada. Por duração, retorna vazio. `app/docs/CORTES.md:1174`, `app/ponto/motor_calculo_v2.py:2194-2257`
- Assim, `calcular_noturnas` calcula 420 − 0 = **420 noturnos**, enquanto o trabalhado permanece **540**. O resultado noturno coincide numericamente com B, por ausência do desconto. `app/ponto/motor_calculo_v2.py:1114-1118,3703-3740`

**2. Com autorização e prorrogação.**

| Condição | Pausa | Trabalho | Noturno |
|---|---|---:|---:|
| HE autorizada, sem prorrogação | 21–22 | 480 | 420 |
| HE autorizada, com prorrogação | 21–22 | 480 | 480 |

A base passa a abranger tudo. As duas prioridades deixam de disputar o desconto. O código já acerta esses casos. `app/ponto/calculador/pausa_janela.py:74,109-122`, `app/ponto/calculador/noturno.py:27-61`

Para uma cota autorizada de 60, a HE noturna é respectivamente 0 e 60. Se o previsto líquido for 360, a cota será 120, com 60 e 120 noturnos. `app/ponto/calculador/noturno.py:72-106`

Sem autorização, conceder prorrogação mantém a pergunta anterior aberta, agora entre 420 e 480 noturnos. `app/ponto/calculador/noturno.py:36,58-61`

**3. Hora de 60 minutos — bloqueia; cadastro da PR000573 é fila.**

- PR000251, 6x1, 360 noturnos: publicar **411,428571 minutos legais**. L-036 e o teste são explícitos. `app/docs/LEIS.md:86`, `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:140-147`
- A guarda indevida confunde a régua de excedente com a duração da hora noturna. O cadastro já limita o afastamento da redução ao 12x36. `app/core/regua_cct.py:445,501-503`, `app/ponto/calculador/noturno.py:147-149`
- PR000573 exige representação cadastral própria e validação antes da ativação, pela MENOS-E-MAIS. `app/core/models.py:50-51`, `CLAUDE.md:179-183`
- O dado fornecido indica PR000573 inativa e 18 vínculos ativos convencionais noturnos fora do 12x36. Quantos dias afetados [nao verificado].

**4. Zero de HE — bloqueia.**

- Consulta feita e vazia, excedente zero e nenhuma ponta pendente: **zero nas quatro grandezas de HE**. `app/docs/LEIS.md:117`
- Consulta falhou: dúvida de HE. A ausência da consulta é expressamente distinta da consulta vazia. `app/ponto/calculador/dia_e_pares.py:91-96`
- Minutos fora da janela aguardando decisão: dúvida de HE. Trabalho e noturno determinados continuam publicáveis. `app/docs/LEIS.md:117`, `app/ponto/calculador/noturno.py:118,156-161`
- A guarda atual recusa `None` mesmo quando significa consulta vazia e excedente zero. `app/ponto/calculador/noturno.py:77-84`

**5. Quarto bloqueio — L-084 cala trabalho factual.**

Escala 22–06, marcas fechadas 10–14/15–18, pausa batida. Trabalho 420, noturno zero. A L-084 manda contar as horas trabalhadas normalmente. A causa hoje suprime as sete grandezas simultaneamente. `app/docs/LEIS.md:118`, `app/ponto/calculador/pausa_janela.py:68-74`, `app/ponto/calculador/noturno.py:118,136-138`

A cura deve preservar a dúvida de HE e a eventual dúvida sobre pausa não confirmada. `app/ponto/calculador/noturno.py:134-138,152-161`

**6. Cura mínima e teto — contagem proposta, diff e RED [nao verificado].**

| Ponto | Produto entra/sai | Teste entra/sai | [nao verificado]
|---|---:|---:|
| 1, se A | 0/0 | 1/0 |
| 2, retirar guarda e corrigir B13 | 0/3 | 2/5 |
| 3, aceitar silêncio com zero e sem pendência | 3/2 | 4/2 |
| 4, restringir L-084 por grandeza | 4/2 | 1/0 |

Locais respectivos: `app/ponto/calculador/noturno.py:58,147-149,68-84,118-135`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:96-128`. Produto estimado **170/170**. Teste estimado **181/180**, exigindo recuperar uma linha. Se B, será necessário alinhar também a distribuição da pausa na fatia 3. Custo adicional [nao verificado].

Fila: quatro itens da primeira leitura preservados, mais cadastro da PR000573. `app/ponto/calculador/noturno.py:42-50,89-106`, `app/ponto/tests/test_s5b_porta_unica.py:37-44`, `app/ponto/management/commands/diff_calculador.py:96`, `CLAUDE.md:179-183`

PERGUNTAS DE LEI: 1

## 31/12 10:12 · sessao 37c41c6b2b55 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: fechar o relógio dos avulsos e evitar contador parcial de órfãos | onde: app/chamados/services/fio.py:468

**1. B1 — Relógio único**

- A prova compara a explicação completa e o item individual dos dez cartões nos dois instantes, atravessando as 18h durante a montagem. Execução [nao verificado]. `test_conversa_em_lote.py:188-205`.
- **Bloqueio 1:** acrescente ao cenário um cartão com carimbo posterior ao instante inicial. Ele fica fora do lote e será explicado depois das 18h, enquanto os demais conservam 17:59:59. A paridade fica quebrada. Contraexemplo pelo código, execução [nao verificado]. `fio.py:468-479`, `explicador.py:209`, `juizes.py:815-824`.
- Também continuam avulsas a testemunha de aplicação, a consulta de materialização sem veredito lavrado e a data dos órfãos. `fio.py:710,750`, `raiox.py:220-226`, `disputa_emissao.py:849`.

**2. B2 — Isolamento das falhas**

- Batidas: desaparece a explicação afetada. Mensagens, formulários e desenlace sobrevivem. A main protegia cada explicação individualmente. A proteção voltou, mas agora a consulta compartilhada pode afetar todas as disputas. `fio.py:730-747`, `test_conversa_em_lote.py:262-269`, `x_1_fatia_2.patch` (anexo).
- Órfãos: desaparece o desenlace de todos os cartões. A explicação permanece. A main ainda consultava os órfãos fora da proteção, podendo derrubar o GET. `fio.py:803-836`, `views.py:1048`, `x_1_fatia_2.patch` (anexo).
- **Bloqueio 2:** se o primeiro dos três órfãos retorna verdadeiro e o segundo lança exceção, a conversa anuncia apenas um. O botão pode encaminhar os três quando a leitura voltar. O contador parcial é dado incorreto introduzido pela volta. `fio.py:803-809,833-836,899`, `views.py:1048`, `modal_fio.html:654-667`, `acoes_disputa.py:251-264`.
- Ambos os erros são registrados em nível ERROR. O explicador registra a exceção, e o desenlace registra a operação e o traceback. `fio.py:746,834`, `app/core/observ.py:73-84`.
- **Fila 1 nova:** falha persistente na carga compartilhada pode repetir a consulta inteira N vezes, sendo N o número de cartões com disputa, inclusive cartões da mesma disputa. Tempo em segundos [nao verificado]. `fio.py:734-747`, `explicador.py:161-181`.

**3. Atributo dos órfãos**

- Sem explicação, o desenlace continua consultando `_orf(ch)` diretamente. Os únicos leitores do atributo novo para contagem são os dois contextos administrativos com explicação. `fio.py:828-829,869,899`, `views.py:1045-1048`.
- Aplicativo usa a fotografia da janela. Gestão de Campo retorna por `so_lista`. A página comum usa o montador sem explicação. Nenhum desses caminhos passou a consumir o falso inicial. `app/api/views.py:1018`, `janela_colab.py:98`, `app/core/views_gestao_campo.py:175`, `views.py:713,803`, `fio.py:646-647`.

**4. Testes** [nao verificado]

- Permanecem as provas anteriores de universo, identidade, paridade, HTML, propostas, órfãos e crescimento das consultas. `test_conversa_em_lote.py:48-149,152-239,242-289`.
- O teste novo de falha não verifica o registro do erro nem a falha no segundo órfão. A comparação exata com o arquivo anterior está [nao verificado]. `test_conversa_em_lote.py:262-269`. [nao verificado]
- A medida final foi expressamente adiada para depois do comboio. Sem bloqueio, conforme orientação desta releitura. [nao verificado].

**5. Resposta atrasada**

- Continua enfraquecida a prova da fila 3 anterior. A resposta velha é liberada logo após disponibilizar a nova ao servidor HTTP. O navegador pode recebê-la antes da nova. A asserção final continua válida, mas a ordem adversa de entrega deixou de ser garantida. `test_smoke_central_limpa.py:269-282`, `app/core/tests/navegador_com_portas.py:167-175`.

**6. Teto e Proibido**

- Contagem manual das entradas do patch anexado confirma **202/250 de produto e 300/300 de teste**. Conferência por Git [nao verificado]. [nao verificado]
- Validar, cobrar e decidir: portas preservadas, com as divergências de apresentação apontadas nos bloqueios. `fio.py:533-538,1040-1056`, `views_cobrar.py:139,242`.
- Pílulas, palavra da linha, direitos, informações e aparência da lista: nenhuma alteração identificada no patch anexado. Diff integral por Git [nao verificado].
- JS, ponto, folha e migrations: única entrada nessas áreas é o teste autorizado da folha. `app/folha/tests/test_os6_botao_do_dia_c2.py:155-189,306-335`.
- Resolver conserva a chamada sem `cargas`. Aplicativo, Gestão de Campo e página comum conservam os caminhos descritos no item 3. `resolver_caso.py:512-516`. Paridade integral do copiloto [nao verificado].

Critério dos dois bloqueios aplicado conforme `CLAUDE.md:166-174`. [nao verificado]

## 31/12 10:11 · sessao 838388bf4ae7 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: volta da fatia 7, RED dos tres achados | onde: app/ponto/calculador/noturno.py:58

**Bloqueios** — conta pela regra e entrega obrigatória, conforme CLAUDE.md:166-171.

1. **Pausa noturna com diurno ainda disponível.** Escala 22–05, marcas 21–06, pausa confirmada de 60 por duração, sem prorrogação e sem HE autorizada. A base é 22–05. A porta desconta 22–23 da noite, publicando 360 noturnos. Pela decisão N-7, deve descontar 21–22, preservando 420 noturnos. A precedência da base sobre todo o diurno produz a divergência. `app/ponto/calculador/pausa_janela.py:98-118`, `app/ponto/calculador/noturno.py:42-61`.
2. **Dúvida indevida no adicional convencional.** Toda CCT recebe `regua_excedente='legais'`. A guarda da fatia transforma qualquer noturno fora do 12x36 em dúvida. Vigilante 6x1, 360 minutos noturnos, continua tendo direito a 411,43 legais pela L-036. O próprio teste cadastral anterior reconhece essa conta. `app/core/regua_cct.py:445`, `app/ponto/calculador/noturno.py:147`, `app/ponto/tests/test_v3_cadastro_por_dia.py:25`, `app/docs/LEIS.md:86`.
3. **Zero certo vira dúvida nos dias normais.** CLT, escala e batidas 08–12/13–17, previsto 480, pausa integral, nenhuma decisão de HE necessária. A consulta bem-sucedida e vazia entrega `decisao=None`. A porta calcula excedente zero e depois recusa as quatro grandezas de HE. O mesmo problema alcança o plantão normal de 12x36. `app/ponto/calculador/dia_e_pares.py:91-96`, `app/ponto/calculador/pausa_janela.py:62`, `app/ponto/calculador/noturno.py:77-84`, `app/docs/LEIS.md:117`.

**1. Quatro contas de papel**

Premissas: jornadas fechadas, pausas batidas, cadastro certo e CLT comum, salvo indicação. Hora reduzida de 52min30s. `app/docs/LEIS.md:85-86`.

| Jornada | Trabalho | Noturno relógio | Noturno legal |
|---|---:|---:|---:|
| 18–06, pausa 20–21 | 660 | 480 | 548,57 |
| 04–12, pausa 08–09 | 420 | 420 | 480 |
| 18–01, pausa 20–21, outra jornada 06–10 | 600 | 180 | 205,71 |
| 12x36 CLT, 19–07, pausa 01–02 | 660 | 360 | 411,43 |
| Mesmo 12x36, CCT com prorrogação e hora simples | 660 | 480 | 480 |

As contas conferem com `app/ponto/calculador/noturno.py:27-39,127-145`. No terceiro caso, pressupõe-se identidade distinta já julgada e atribuição ao mesmo dia. Se atribuídas a dias diferentes, publicam-se separadamente. `app/ponto/calculador/dia_e_pares.py:51`.

**2. Prorrogação:** exige concessão pelo cadastro e interseção positiva com trabalho entre 00–05. Trabalhar somente 22–24 ou tocar exatamente as 05h não dispara prorrogação. Trabalhar 04–05 e continuar dispara, conforme o entendimento implementado pela casa. `app/ponto/calculador/noturno.py:36`, `app/ponto/motor_calculo_v2.py:105-116`, `app/docs/LEIS.md:85`.

**3. Pausa:** dentro da mesma base, a ordem cronológica está correta. O bloqueio 1 demonstra a precedência indevida quando resta diurno fora dela. `app/ponto/calculador/noturno.py:42-61`.

**4. HE noturna:** recua pelos segmentos efetivamente trabalhados, pula pausas, transborda e retira os cortes da base antes da próxima cota. As parcelas fecham por construção. O adicional noturno total inclui a HE noturna, cumulatividade prevista pela regra. `app/ponto/calculador/noturno.py:87-107`, `app/ponto/motor_calculo_v2.py:442-451`.

**5. Tolerância:** confere com a fatia 5. Com régua 5/10, 5+5 são tolerados, 5+6 geram 11 integrais. Uma marca isolada de 6 já excede a tolerância individual. A correção da chegada após o almoço repercute pela decisão `tolerada` e pelas variações entregues pela fatia 5. Alterar somente o valor do atraso não muda a HE nesta porta. `app/ponto/calculador/pontualidade.py:123-143`, `app/ponto/calculador/noturno.py:78,139-141`, `app/docs/PROMPTS.md:3636`.

**6. Classes comuns:** além dos bloqueios 2 e 3, o 12x36 CLT e o comercial diurno têm fator corretamente representado. A hora simples convencional fora do 12x36 continua exigindo informação cadastral específica. Incidência dos achados na frota [nao verificado]. `app/ponto/calculador/noturno.py:145-153`, `app/docs/LEIS.md:990`.

**7. Porta única:** incluída no selo, inclusive para importação com apelido. O único chamador em código de produto encontrado é `_dia_e_pares_v3`. `app/ponto/tests/test_s5b_porta_unica.py:66-84`, `app/ponto/management/commands/diff_calculador.py:95-101`.

**8. Consultas:** nenhuma nova identificada. A porta recebe mapas previamente carregados e tem teste de zero consultas para uma e trinta pessoas. Execução independente [nao verificado]. `app/ponto/management/commands/diff_calculador.py:76-97`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:151-155`.

**9. Proibido dos avais**

- Motor v2, fechamento, espelho e folha fora dos sete arquivos do patch fornecido. `app/ponto/tests/test_s5b_porta_unica.py:64-84`.
- Troca de quem paga, escrita em competência entregue ou chamada pela tela/TXT ausentes do caminho novo. `app/ponto/management/commands/diff_calculador.py:95-101`.
- DIA preservada. A alteração transporta a identidade já julgada. `app/ponto/calculador/dia_e_pares.py:50-52`.
- Fatia 8: continua aguardando cotas nas classes reservadas. `app/ponto/calculador/noturno.py:64-84,150-155`.
- Exceção por pessoa, nome, CPF e migration ausentes do patch fornecido. Lei aplicada com as divergências dos bloqueios acima. `app/ponto/calculador/noturno.py:110-162`.
- Teto pelo patch fornecido: produto **162+3+5 = 170/170**. Teste **167+1+4+8 = 180/180**. Conferência independente por Git [nao verificado], pois a cópia não contém `.git`. [nao verificado]

**Fila**

1. `_pausa` pode terminar com quantidade residual sem publicar causa. Falta propriedade explícita da conservação da pausa. Caso alcançável pelo produtor real [nao verificado]. `app/ponto/calculador/noturno.py:42-50`.
2. Cotas simultâneas com igual horário de saída podem distribuir HE50/HE100 noturnas conforme a ordem de entrada. Fixar contrato na alimentação futura. `app/ponto/calculador/noturno.py:89-106`.
3. O selo não captura atribuição indireta da função a outra variável. Nenhum chamador indevido encontrado. `app/ponto/tests/test_s5b_porta_unica.py:37-44,75-84`.
4. Crédito parcial sinaliza também o dia anterior indiscriminadamente, podendo suprimir uma cota daquele dia que esteja determinada. `app/ponto/management/commands/diff_calculador.py:96`.

Prova campo a campo do dinheiro, espelho, TXT e desempenho antes/depois permanece [nao verificado]. É exigência do aval original para o pouso. `app/docs/CORTES.md:3901`.

PERGUNTAS DE LEI: 0

## 31/12 09:16 · sessao 39a9a6803194 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs e mutantes | onde: app/chamados/services/fio.py:734

- **V-1:** carga preguiçosa dentro da proteção existente, com registro de exceção. `fio.py:734-747`.
- **V-2:** órfãos inicializados como falsos e calculados dentro do `try` do desenlace. `fio.py:803-835`.
- **V-3:** prova às 17:59:59 e 18:00:01, atravessando o horário de encerramento durante a montagem. Prevista verde na BASE pela passagem do instante em `explicador.py:209`. Execução [nao verificado]. `test_conversa_em_lote.py:188-205`. [nao verificado]
- **V-4:** GET com três chamados, mensagem e três botões, sob cada falha injetada. Preserva a seção não afetada. `test_conversa_em_lote.py:260-269`.

**Teto conferido por `git diff --numstat HEAD`**

- Produto: 12/20 entradas.
- Teste: 26/26 entradas. Arquivo de 285 para 289 linhas (+4). [nao verificado]

**Defeitos para plantar**

1. **V-1** — `fio.py:668`: trocar `batidas_explicador = None` por `batidas_explicador = explicador.carga_batidas_do_explicador(_disputa_por_pk, perguntas_por_disputa) if com_explicacao else {}`.
2. **V-2** — `fio.py:805`: mover o `try:` para depois de `ch.orfao_regularizavel = _orf(ch, turnos_por_dia=turnos_por_dia)`, desindentando o cálculo.
   - Ambos devem derrubar o respectivo subteste de `test_RED_orfao_uma_vez_por_cartao_e_turnos_uma_vez_por_dia`, linha 262, pela propagação da exceção no GET.
3. **V-3** — `fio.py:742`: trocar `cargas=cargas` por `cargas=None`.
   - Deve derrubar `test_RED_explicador_turnos_do_mes_e_paridade`, linha 204, pela leitura após as 18h.

Diff entregue na cópia, sem commit. Sintaxe e `git diff --check` conferidos. Suíte, REDs e mutantes [nao verificado]. [nao verificado]

## 31/12 09:13 · sessao c8b03e4c3525 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, suíte e mutantes | onde: app/ponto/calculador/noturno.py:110

Construção entregue na cópia da O280, sobre a BASE `091fe8f7fbea643c541566f44f3d22ccb86c5476`, com a porta nova ligada ao DIFF. Certificação dos resultados [nao verificado].

O caso de origem exige **480 minutos trabalhados, 480 noturnos, 548,571428 legais e 60 de HE50 noturna**. A resposta está escrita no RED `test_v3_noturno_dos_julgados.py:89`.

## Teto

Contagem das linhas acrescentadas, incluindo os dois arquivos novos.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `noturno.py` | 162 | |
| `dia_e_pares.py` | 3 | |
| `diff_calculador.py` | 5 | |
| `test_v3_noturno_dos_julgados.py` | | 167 |
| `test_s5b_porta_unica.py` | | 1 |
| `test_v3_cadastro_por_dia.py` | | 4 |
| `test_o280_bateria_da_lei.py` | | 8 |
| **Total** | **170/170** | **180/180** |

Os sete arquivos passaram pela leitura sintática AST. Execução da suíte, RED e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## N-1 a N-13

| Decisão | Implementação |
|---|---|
| N-1 | Porta exclusiva em `noturno.py:110`, chamada em `diff_calculador.py:95`. |
| N-2 | Janela unificada por jornada, com prorrogação e interseção temporal. `noturno.py:27-39,142-144`. |
| N-3 | Transporte da identidade publicada pelo juiz. `dia_e_pares.py:51`, `noturno.py:127-129`. | [nao verificado]
| N-4 | Trabalho admitido e base autorizada tratados pelas respectivas geometrias. `noturno.py:53-61`. |
| N-5 | Conversão única de 8/7 e tratamento da lacuna convencional fora do 12x36. `noturno.py:145-149`. |
| N-6 | Recuo pelos trechos trabalhados, com transbordo e classes separadas. `noturno.py:87-107`. |
| N-7 | Pausa por duração descontada primeiro do diurno mais antigo. `noturno.py:42-50`. |
| N-8 | Consumo da decisão de tolerância da fatia 5 para valorar a volta da pausa. `noturno.py:133-141`. |
| N-9 | Cota dos casos determinados e causas para as demais situações. `noturno.py:64-84,150-153`. |
| N-10 | Consumo do julgamento existente da pausa indenizável. `pausa_janela.py:82`, `test_v3_noturno_dos_julgados.py:111`. |
| N-11 | Aviso de cadastro para folga-feriado no 12x36 com dobra. `noturno.py:154-155`. |
| N-12 | Grandezas indeterminadas acompanhadas de causa. `noturno.py:114-137,156-161`. |
| N-13 | Inclusão da porta no selo de exclusividade. `test_s5b_porta_unica.py:66-84`. |

## RED-CERTO

O motivo comum do vermelho na BASE é a ausência da porta importada por `test_v3_noturno_dos_julgados.py:14`. A execução desse vermelho permanece [nao verificado].

| Caso | Regra que o RED exige | Onde |
|---|---|---|
| B01 | HE noturna prorrogada de 60 min | `test_v3_noturno_dos_julgados.py:89` |
| B02 | Pausa anterior às 05h preserva a prorrogação | `test_v3_noturno_dos_julgados.py:90` |
| B03 | Retorno tolerado, 360 min noturnos | `test_v3_noturno_dos_julgados.py:91` |
| B04 | Cinco minutos tolerados, HE zero | `test_v3_noturno_dos_julgados.py:92` |
| B05 | Seis minutos extraordinários integrais | `test_v3_noturno_dos_julgados.py:93` |
| B06 | Dez minutos tolerados no dia | `test_v3_noturno_dos_julgados.py:94` |
| B07 | Onze minutos extraordinários integrais | `test_v3_noturno_dos_julgados.py:95` |
| B08 | Entrada e cauda preservadas no noturno | `test_v3_noturno_dos_julgados.py:96` |
| B09 | HE de 180 min distribuída pelo trabalho | `test_v3_noturno_dos_julgados.py:97` |
| B10 | Janela estrita no 12x36 CLT | `test_v3_noturno_dos_julgados.py:106` |
| B11 | 420 min legais e 420 de HE100 noturna | `test_v3_noturno_dos_julgados.py:107` |
| B12 | Prorrogação convencional e hora simples | `test_v3_noturno_dos_julgados.py:108` |
| B13 | Dúvida cadastral no fator legal | `test_v3_noturno_dos_julgados.py:109` |
| B14 | União sem duplicação, 1.380 min noturnos | `test_v3_noturno_dos_julgados.py:110` |
| B15 | Pausa indenizável preserva 540 min | `test_v3_noturno_dos_julgados.py:111` |
| B16 | Pausa diurna mais antiga, HE noturna zero | `test_v3_noturno_dos_julgados.py:112` |
| B17 | Aberto, par relâmpago e cadastro indeterminado | `test_v3_noturno_dos_julgados.py:124` |
| B18 | Fator e identidade por dia do vínculo | `test_v3_noturno_dos_julgados.py:128`, `test_v3_cadastro_por_dia.py:78` |
| B19 | Ausência de trabalho entre 00h e 05h | `test_v3_noturno_dos_julgados.py:132` |
| B20 | Dobra indeterminada com aviso cadastral | `test_v3_noturno_dos_julgados.py:137` |
| F4d | HE50 noturna de 60 min pela nova porta | `test_o280_bateria_da_lei.py:4521` |

As provas de repetibilidade, limites, ordem das marcas, independência do previsto, consultas para 1 e 30 pessoas, identidade e transbordo estão em `test_v3_noturno_dos_julgados.py:82,141,151,157,164`.

## Dez defeitos a plantar

Mutantes especificados para execução pelo verificador.

| G | Trecho literal | Troca do mutante | RED que deve cair |
|---|---|---|---|
| 1 | `noturna = _medida(_dentro(cortes,janela))` — `noturno.py:103` | Usar `_janela(_unir(cortes), True)` como janela da HE. | B01 e B12 |
| 2 | `for a,z in reversed((*anteriores,*_dentro(base,((e,s),)))):` — `noturno.py:94` | Substituir o recuo por interseção com `(s-timedelta(minutes=x50+x100), s)`, prescindindo do transbordo. | B01 e B09 |
| 3 | `janela = _janela(trabalho,c.cct.prorrogacao_pos5h)` — `noturno.py:57` | Calcular por trecho, conservando a prorrogação somente no primeiro. | B02 e B09 |
| 4 | `if p.tolerada and extra <= sum(abs(d) for _,d in p.variacoes):` — `noturno.py:78` | Trocar a condição por `sum(abs(d) for _,d in p.variacoes) <= 10`. | B05 |
| 5 | `extra = max(0,_medida(base)-previsto-intra.devolucao)` — `noturno.py:77` | Subtrair ainda 10 minutos. | B07 |
| 6 | `n = _medida(_dentro(trabalho,janela))` — `noturno.py:144` | Trocar `trabalho` por `base`. | B08 |
| 7 | `legais = n if c.cct.hora_reduzida_afastada else n*8/7` — `noturno.py:145` | Aplicar sempre `n*8/7` e retirar a guarda de lacuna cadastral da linha 147. | B11 e B13 |
| 8 | `return _dentro(((inicio,fim),), _unir(janelas))` — `noturno.py:39` | Retornar janelas individuais recortadas, retirar sua união na linha 143 e somar suas interseções individualmente na linha 144. | B14 |
| 9 | `and not getattr(te, 'intervalo_indenizavel', False)` — `pausa_janela.py:82` | Remover essa guarda. | B15 |
| 10 | `_dentro(trabalho, ((zero,cinco),))` — `noturno.py:36` | Trocar por `inicio < cinco and fim > zero`. Adicionalmente, agrupar por `dia` na linha 127 reproduz a perda da identidade. | B19 e prova de identidade da linha 157 |

A captura efetiva dos dez mutantes permanece [nao verificado].

## Limites cadastrais e de composição

- A hora simples fora do 12x36 permanece sem representação geral no cadastro. A porta declara a grandeza legal indeterminada quando recebe essa lacuna convencional. `core/regua_cct.py:501-503`, `noturno.py:147-149`.
- B16 usa a premissa sintética de redução mantida. A aplicabilidade dessa combinação em cadastro real [nao verificado]. `test_v3_noturno_dos_julgados.py:112`.
- Feriados, folgas, crédito, compensação, classes acima de 120 minutos e cotas ainda indeterminadas ficam para a fatia 8. B09, B10 e B11 provam a interseção quando recebem as cotas expressas. `noturno.py:64-84`, `test_v3_noturno_dos_julgados.py:101,106-107,116`.
- A autorização do trabalho de construção encontra-se refletida na porta exclusiva e no seu selo. Impacto nos valores pagos em produção [nao verificado]. `diff_calculador.py:95`, `test_s5b_porta_unica.py:66-84`.

**LEI-AKITA:** origem `noturno.py:110`, testemunhas `dia_e_pares.py:51`, `pausa_janela.py:121`, `pontualidade.py:123` e `cadastro.py:91`, RED `test_v3_noturno_dos_julgados.py:87`, leitor `diff_calculador.py:95`. Juízes novos, zero. Padrão Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

## 31/12 09:04 · sessao beb97411c8a2 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a fronteira temporal, restaurar o isolamento de falhas e completar a medida | onde: app/chamados/services/fio.py:455

**Bloqueios** — critérios de CLAUDE.md:166-174.

- **B1. Relógio congelado muda a explicação.** Turno previsto até 18h, somente entrada registrada, pergunta anteriormente validada e carimbada por `completude_turno`. Carga às 17:59:59 e explicador depois das 18h. A carga absolve pelo teto temporal, enquanto o avulso acusa a saída faltante. Nenhuma batida futura é necessária. O filtro atual deixa passar esse caso. Contraexemplo pelo código, execução [nao verificado]. `fio.py:468-479`, `explicador.py:122,209`, `juizes.py:799-824`, `app/escala/servico_jornada.py:385-390,462-469`.
- **B2. Perda do isolamento de falhas.** A leitura das batidas do explicador saiu do bloco protegido por disputa. Uma exceção nessa consulta interrompe o montador inteiro e, consequentemente, o modal. Antes a explicação afetada podia desaparecer e os demais cartões sobreviver. `fio.py:668,730-743`, `explicador.py:179,205-207`, `app/chamados/views.py:1045`.
- **B3. Entrega da medida incompleta.** O anexo informa pesadas de 2.543/7.991 ms para 1.364/5.566 ms e comuns de 943/2.643 ms para 766/2.538 ms, antes do último corte. A tabela individual das 40 conversas e a medida final estão [nao verificado]. `x_4_medida.txt:1-7` (anexo), `x_2_aval.txt:23,30` (anexo).

**1. Continência das cargas**

- Abertas próprias eleitas pelo container trazem todas as perguntas. Fechadas próprias trazem todas para C7/explicador, mas somente candidatas de `q_vivas` confirmadas pelo C6 entram nos cartões. `fio.py:295-307,414-420,447-451,480-499`.
- Externa eleita pelo destino, inclusive sem container, traz a disputa inteira para explicação. Externas não eleitas ficam fora. Pergunta de outra disputa própria eleita entra pelo destino, ou pelo container quando não tem destino. `fio.py:100-120,167-201,439-451,485-499`.
- Sem dia, conversa e retratada permanecem no universo da explicação. Retratação é julgada pelo C6, e conversa datada civilmente fica fora do lote temporal. `fio.py:449-470`, `juizes.py:373-377,1632-1641`.
- Batidas cruas incluem retratadas, com recorte individual por disputa de D−1 a D+2. A prova de turno usa batidas apuráveis. Disputas inteiramente sem data conservam a leitura avulsa. `explicador.py:152-181,204-210`, `app/ponto/turnos.py:3126-3158`.
- Órfãos recebem todas as perguntas vinculadas ao destino, inclusive fora das disputas listadas. Propostas recebem todos os followups, filtrados por autor colaborador, prefixo e hora extraível. `fio.py:653-657,722-723`, `disputa_emissao.py:867-870`, `declaracao_texto.py:655-695`.

**2. Instante do lote**

- Ato posterior. Validação às 01h com instante às 23:59 do dia anterior produz projeções diferentes e conserva o avulso. Há teste específico. `fio.py:465-470`, `app/chamados/tests/test_conversa_em_lote.py:112-121`.
- Carimbo posterior. Materialização às 18:01 para carga às 18h é removida na projeção temporal. A diferença exclui a pergunta do lote. `juizes.py:1599-1620`, `fio.py:468-470`.
- Batida posterior. Entrada às 22h e saída às 06h futuras em relação à carga impedem o lote da pergunta carimbada. Para explicação, também se descarta a carga quando existe batida futura ligada pela origem da pergunta. `fio.py:455-479`.
- Conversa com dia civil preenchido fica fora. Pergunta sem data entra pelo ramo avulso de `perguntas_vivas_em_lote`, sem receber carga mensal. `juizes.py:373-377,2729-2737`.
- Quem saiu cedo pela validação continua com seus turnos disponíveis ao explicador. A carga agrupa por mês, acrescenta um dia em cada borda e consulta todo o histórico apurável, recortando posteriormente os turnos pedidos. `juizes.py:2873-2901`, `app/chamados/services/carga_pergunta_viva.py:82-85,163-183`.
- Resta a divergência de relógio do B1. Também é possível atravessar a virada da competência durante o render, reutilizando o C6 calculado sob a janela anterior. `juizes.py:676-712,987-1003`, `fio.py:475`.

**3. Memória e gravações**

- `_pv_memo` depende dos campos mutáveis e da estampa da trava. `DecisaoPergunta.registrar` descarta o memo e o prefetch da decisão na instância recebida. `juizes.py:921-1003`, `app/chamados/models.py:5372-5381`.
- Validar e reabrir chamam suas portas antes do render parcial. Recobrar também grava antes de reconstruir o contexto. Cada reconstrução cria novos objetos e dicionários de carga. Não identifiquei reutilização posterior à gravação nesses caminhos. `fio.py:863,968,1110,1151`, `app/chamados/services/acoes_disputa.py:37,91,396`, `app/chamados/views.py:1594,1633-1649`.
- Cobrança direta devolve JSON. A carga emprestada permanece local ao montador. `app/chamados/views_cobrar.py:139-150`, `fio.py:658-668`.

**4. Demais chamadores**

- `montar_chamados_fio` — atendimento do colaborador, página administrativa, modal, render parcial e Gestão de Campo. `app/chamados/views.py:713,803,1045`, `fio.py:863`, `app/core/views_gestao_campo.py:175`.
- `carga_dos_cartoes_do_fio` — detalhe do colaborador, modelo da disputa, disponibilidade das portas, montador e aplicativo. `app/chamados/views.py:256`, `app/chamados/models.py:2750`, `fio.py:574,660`, `app/chamados/services/janela_colab.py:98`.
- `perguntas_vivas_em_lote` — juiz dos containers/dias, Resolver, Gestão de Campo e nova conversa. Os chamadores anteriores conservam `cargas=None`. `juizes.py:2786,2868,2895`, `app/chamados/services/resolver_caso.py:512-516`, `app/core/views_gestao_campo.py:188`, `fio.py:473`.
- `por_que_nao_fecha` tem o montador como chamador de produção localizado. `explicar_pergunta` é seu leitor interno. `fio.py:739`, `explicador.py:209`.
- Aplicativo, Resolver, Gestão de Campo e página comum conservam seus caminhos anteriores. Copiloto utiliza os serviços de fila e histórico; paridade integral das respostas [nao verificado]. `app/api/views.py:1018`, `app/chamados/services/fila.py:4-15`, `app/chamados/services/historico.py:3`, `fio.py:647-648,658-663`.

**5–6. Cartões, direitos e posto**

- O HTML compartilhado contém somente resumo e itens da disputa. Validação, propostas e demais botões continuam calculados por cartão e condicionados a `pode_agir_map`. `app/templates/chamados/partials/_explicacao.html:1-12`, `modal_fio.html:126-173,287-302`.
- A carga maior conserva o filtro original dos cartões. A explicação das disputas externas já lia a disputa inteira. Não identifiquei ampliação do conteúdo exibido por posto. `fio.py:447-451,480-499`, `explicador.py:196-200`.
- **Fila 1.** A porta do modal verifica gestor e busca diretamente o colaborador, sem recorte explícito por posto nesse ponto. Condição anterior à fatia. `app/chamados/views.py:1025-1032`.

**7–8. Falhas e consultas**

- Além do B2, a apuração antecipada dos órfãos ocorre fora da proteção do desenlace. O erro ali também pode interromper a montagem. `fio.py:797-805`.
- **Fila 2.** Ainda há consultas por pergunta nas testemunhas de aplicação, materialização avulsa e preparação de formulário. O pior caso cresce com perguntas excepcionadas, dias, fatos distintos, meses e volume do histórico de batidas. A explicação repetida no HTML também cresce com perguntas vezes cartões da disputa. `fio.py:625,746-750`, `materializacao.py:1016-1050`, `carga_pergunta_viva.py:174-183`, `test_conversa_em_lote.py:282-284`. Custo exato dos 98/460 [nao verificado].

**9. Testes** [nao verificado]

- Teto de 1.238 para 100 ficou mais rigoroso, com medida declarada de 88. O teste da folha conserva as asserções que retiram Validar quando a testemunha falha, adequando os dublês à assinatura nova. `app/chamados/tests/test_selo_teto_modal.py:155-188`, `app/folha/tests/test_os6_botao_do_dia_c2.py:155-185,306-335`.
- **Fila 3.** O smoke libera a resposta antiga assim que chega `decidir`, dispensando a espera anterior pelo placar. Enfraquece a garantia da ordem de entrega das respostas. `app/chamados/tests/test_smoke_central_limpa.py:269-282`, `app/core/tests/navegador_com_portas.py:167-175`.
- **Fila 4.** Faltam provas da virada real do relógio, da falha da carga compartilhada no GET, de direitos distintos em cartões da mesma disputa e de batida futura ligada a pergunta de outro colaborador. Os testes novos congelam o relógio e usam superusuário. `test_conversa_em_lote.py:21,152-211,267-284`. [nao verificado]
- **Fila 5.** O reaproveitamento do container em `data_do_fato_de` alcança também leitores da validação e materialização. Frescor após alteração por outra instância ainda precisa de prova. `fio.py:83-95`, `app/chamados/services/validacao.py:1176`, `materializacao.py:191,656,2219`.

**10. Proibido do aval e teto**

- Validar, cobrar e decidir conservam as portas. O B1 viola a paridade exigida da leitura. Segunda conta das pílulas, alteração da aparência da lista, retirada de informação e direito novo não aparecem no diff fornecido. `fio.py:533-538,574,1110-1151`, `x_1_fatia_2.patch` (anexo).
- Nenhuma entrada em `app/static/js`, produto de `ponto/`, produto de `folha/` ou migrations no patch. A alteração em teste da folha é da categoria autorizada. `app/folha/tests/test_os6_botao_do_dia_c2.py:155-185`.
- Contagem manual das linhas acrescentadas no anexo, **194/250 de produto e 296/300 de teste**. Dentro do teto. Conferência por Git [nao verificado], pois a cópia não contém o repositório. [nao verificado]

## 31/12 09:03 · sessao 00800f0e1240 · O280 · leitura · origem=Code

RESUMO: achado | proximo: pedir ao Ronald uma volta curta adicional para a fatia 6 e abrir a 7 sobre a 5 | onde: app/docs/CORTES.md:3903

**1. Mesma classe? Não.** A primeira leitura aponta «Período curto legítimo confundido com turno relâmpago»; a segunda, «o código publica devido 60 sem causa». A primeira inventa dúvida; a segunda esconde dúvida. O laço por arquivo dispara igualmente. `x_1_leitura_1.md:5`, `x_2_leitura_2.md:25`, `CLAUDE.md:216-226`.

**2. O ponto é real.** Devido pode ser 30 ou 60. Hoje o DIFF publica a resposta integral e os testes leem o campo. Suprimido, indenizado e devolução são zero nas duas hipóteses. Nenhuma diferença financeira neste caso. `LEIS.md:961`, `intrajornada.py:28-47`, `diff_calculador.py:92-93`, `test_v3_intrajornada_julgada.py:70`. [nao verificado]

Os consumidores específicos das fatias 8 a 11 estão [nao verificado]. O mapa referido pelos avais está ausente da cópia. A ocorrência em produção também está [nao verificado].

**3. Segura o pouso.** «Bloqueiam a regressao criada pela volta» e «Duvida bloqueia». A segunda volta passou a publicar uma certeza indevida e o teste passou a exigi-la. `CLAUDE.md:167-171`, `x_4_construtor.md:9`, `test_v3_intrajornada_julgada.py:70`. [nao verificado]

O contrato exige respostas pela regra, inclusive sem impacto financeiro. `CORTES.md:3901`, `LEIS.md:138`. Frase específica dos avais sobre dúvida publicada como número [nao verificado]. [nao verificado]

**4. Não cabe outra volta automática.** «Fatia que estourar o teto, ou bloqueada depois das voltas dela, volta a mim com o que ficou pronto, e nada se empilha em cima dela.» `CORTES.md:3903`, `CLAUDE.md:277-281`.

O aval 2a fornecido contém somente a escolha, cujo enunciado está [nao verificado]. A lei resolve a conta, e o contrato resolve a autoridade. Pedir autorização para uma volta adicional.

**5. Conserto proposto**, `intrajornada.py:30-31`, antes
```python
        if fatos.ajuste_individual is None and c.regua.intra_cadastrada_min < piso and gozo < piso*60:
            return p._replace(gozado=gozo/60, causa=('ajuste individual não comprovado',)), 0 if fatos.sdf else None, 0
```
Depois
```python
        if fatos.ajuste_individual is None and c.regua.intra_cadastrada_min < piso:
            sem_supressao = gozo >= piso*60
            return p._replace(gozado=gozo/60, suprimido=0 if sem_supressao else None, causa=('ajuste individual não comprovado',)), 0 if sem_supressao or fatos.sdf else None, 0
```
Teste, `test_v3_intrajornada_julgada.py:70`, substituir `(480, 60, 60, 0, 0, 0)` por `(480, None, 60, 0, 0, 0)`. Na linha 75: [nao verificado]
```python
                self.assertEqual((numeros(p), p.causa), (esperado, ('ajuste individual não comprovado',) if esperado[1] is None else ()))
```
Teto calculado sobre o dado fornecido, 94/120 produto e 170/170 teste. Contagem executada [nao verificado]. [nao verificado]

As três curas permanecem: SDF sem supressão, cadastrado de 60 sem ajuste comprovado e trabalho zero. `intrajornada.py:30-39`, `test_v3_intrajornada_julgada.py:68-71`.

**6. A fatia 7 pode abrir sobre a 5.** O segundo bloco determina literalmente que as três dependem da 3 e da 4, independentemente entre si. `x_5_avais.txt:34-35` (anexo fornecido).

PERGUNTAS DE LEI: 0

## 31/12 08:59 · sessao e60b8929e098 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: preservar a dúvida do intervalo devido quando falta prova do ajuste individual | onde: app/ponto/calculador/intrajornada.py:30
Bloqueios da fatia 5 = 0. Fatia 6 = 1. `CLAUDE.md:166-171`

**1. Bloqueios anteriores**

- F5-B1 — Em parte. A consulta por pessoa permanece, encaminhada à fila conforme o enunciado. `dia_e_pares.py:95-105`, `escala_certa.py:31-47`
- F5-B2 — Curado. 231 + 360 = 591 minutos reais. A pausa comum de 60 minutos volta a exigir confirmação. Desconto indeterminado com causa. `pausa_janela.py:84-92,130-135`
- F5-B3 — Curado. Pontas de 430 e 60 minutos, sobrepostas em 10, resultam em bruto 480. Cobertura 10, real 210, teto e desconto 270. `pontualidade.py:71,128-142`
- F5-B4 — Curado. Ausência integral com previsto 480 e fechado 240 conserva desconto zero, teto `None` e causa do aberto. `pontualidade.py:95-107`
- F6-B1 — Curado. Envelope 08h–12h25, com pausa de 20 minutos, resulta em trabalho 245, devido 60 e indenizado 40. Na pontualidade, 120 + 5 = 125 trabalhados e 95 de antecipada no caso B08. `intrajornada.py:65`, `pontualidade.py:96`, `test_v3_intrajornada_julgada.py:67`, `test_o280_bateria_da_lei.py:6864`

**2. Fronteiras dos consertos**

- Dois blocos sem pausa cadastrada. A guarda especial fica falsa. Com duração cadastrada zero, nenhuma confirmação fictícia nasce. Sem identidade dos blocos, ambas as portas declaram dúvida. `pausa_janela.py:79-92`, `pontualidade.py:114-117`, `intrajornada.py:60-74`
- Dois turnos, um de 6 minutos e outro de 240. Conservam-se 246 minutos reais e a causa relâmpago impede julgar o dia. `pontualidade.py:87-104`, `intrajornada.py:62-74`
- Turno sem saída. Conserva o trabalho dos pares fechados e declara o aberto nas duas portas. `pausa_janela.py:98`, `pontualidade.py:94-104`, `intrajornada.py:63-74`
- Ausência integral em folga fechada. Previsto zero, desconto e teto zero. Sem cadastro, desconto zero, teto indeterminado e causa adicional. Só marca solta, desconto zero e causa da marca preservada. `pontualidade.py:83-110`
- Pontas independentes. Cadastro 08h–12h/15h–19h, batidas 08h10–12h/15h–18h50. Real 460, atraso 10, antecipada 10, teto 20. As duas uniões são independentes. `pontualidade.py:65-75,123-142`

**3. Fatia 6**

- SDF desconhecido com supressão de 40 minutos. Devido e gozado determinados, indenização e devolução indeterminadas. Com supressão zero, ambas ficam zero. `intrajornada.py:35-47,78-85`
- Ajuste desconhecido, cadastrado 30, gozado 20. Devido possível 30 ou 60, supressão 10 ou 40. A dúvida permanece corretamente. `intrajornada.py:28-31`
- Ajuste desconhecido, cadastrado 60. O devido permanece 60 em qualquer hipótese. Cura correta. `intrajornada.py:30-34`
- **B1 — Novo bloqueio.** Cadastrado 30, gozado 60, jornada acima de seis horas. Com ajuste, devido 30. Sem ajuste, devido 60. A indenização é zero nas duas hipóteses, mas o código publica devido 60 sem causa. O teste passou a exigir esse número. `intrajornada.py:30-35`, `test_v3_intrajornada_julgada.py:70`, `LEIS.md:961` [nao verificado]
- Jornada sem trabalho, cadastro de 60. Devido, suprimido, indenizado e devolução zero. Cura correta. `intrajornada.py:34-47`, `test_v3_intrajornada_julgada.py:71`

**4. Coerência e provas**

- Com blocos únicos, ambas somam o mesmo trabalho publicado. Aberto, relâmpago e pausa não confirmada têm causas compartilhadas. `pontualidade.py:85-104`, `intrajornada.py:13,62-74` [nao verificado]
- Diferença legítima: ausência integral determina desconto zero mesmo com aberto, enquanto a intrajornada permanece indeterminada. Ambas explicam a resposta. `pontualidade.py:100-104`, `intrajornada.py:23-24`
- B12/B13 mantêm cobrança de trabalho real, desconto, teto, total e causas. A tabela acrescenta os casos das curas. Perda de afirmação anterior não demonstrada. `test_o280_bateria_da_lei.py:6889-6900`
- O selo conserva as duas portas novas, a carga de créditos, chamadas por atributo, apelidos de importação e chamadas dentro do calculador antigo. `test_s5b_porta_unica.py:38-44,66-86`
- REDs, mutantes, suíte e prova do dinheiro [nao verificado]. [nao verificado]

**5. Proibido dos avais**

- V2, fechamento, espelho, TXT e DIA fora dos patches fornecidos. Identidade contra a base Git [nao verificado].
- Troca de pagador e gravação em competência entregue ausentes do caminho novo. Chamador exclusivo no comando de comparação. `diff_calculador.py:67-97`
- Fatia 8 em diante ausente dos patches. Lei nova e exceção por pessoa não identificadas nas duas portas. `pontualidade.py:19-144`, `intrajornada.py:12-90`
- Nome e CPF ausentes das alterações apresentadas. `diff_calculador.py:80-93`
- Teto F5, 180/180 produto e 200/200 testes, conforme anexo do construtor. Contagem independente contra a base [nao verificado]. [nao verificado]
- Teto F6, 93/120 produto e 170/170 testes pelas adições do patch fornecido. `intrajornada.py:90`, `test_v3_intrajornada_julgada.py:169` [nao verificado]

**Fila**

1. Carregar certeza da escala em lote, conforme encaminhamento do bloqueio anterior. `dia_e_pares.py:102-105`
2. Dia com ausência integral e nenhuma marca ou pendência fica fora da resposta. Cobrir essa fronteira. `pontualidade.py:83`
3. Selar ausência integral em folga, marca solta, pontas de rubricas distintas e dia com dois turnos sendo um relâmpago. `test_o280_bateria_da_lei.py:6862-6900`
4. Com cópia idêntica de `PausaJanela`, F5 deduplica e F6 soma novamente. Produtor dessa duplicação [nao verificado]. `pontualidade.py:85`, `intrajornada.py:57-61`

PERGUNTAS DE LEI: 0

## 31/12 08:56 · sessao 2e22fc5322e7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e medir as 40 conversas | onde: app/chamados/juizes.py:2895

**Diff entregue na cópia, sem commit.** [nao verificado]

| Decisão | Entrega |
|---|---|
| N-1 | Carga por pergunta, opcional. `chamados/juizes.py:2722,2900` |
| N-2 | Carga e instante chegam ao juiz de fato. `chamados/services/explicador.py:122,209` |
| N-3 | Conserva os colaboradores cujas perguntas validadas dispensaram turnos no C6. `chamados/juizes.py:2895` |
| N-4 | Batidas futuras preservam a consulta avulsa. Teste com ausência, retratação e dia sem turno. `chamados/services/fio.py:478`, `chamados/tests/test_conversa_em_lote.py:195` |
| N-5 | `escala/servico_jornada.py:249` já aceita a carga. Para `chamados/services/disputa_emissao.py:809`, preencher `turnos_por_dia` quando a carga cobrir integralmente a janela de seis dias. |

**Teto:** 35/60 linhas de produto e 22/22 de teste, por `git diff --numstat HEAD`. [nao verificado]

**Quatro mutantes para RED-CERTO**

Todos devem cair em `chamados/tests/test_conversa_em_lote.py:195`.

| Local | Trecho literal → troca | Motivo esperado do RED |
|---|---|---|
| `juizes.py:2900` | `cargas.update({p.pk: vida for p in lista})` → `cargas.update({})` | Retornam consultas avulsas. |
| `juizes.py:2895` | `ids_turnos = set(colabs) if cargas is not None else {p.disputa.colaborador_id for p in pediram}` → `ids_turnos = {p.disputa.colaborador_id for p in pediram}` | Perde o turno completo. |
| `explicador.py:122` | `if _pergunta_materializada_de_fato(p, carga=carga, agora=agora):` → `if _pergunta_materializada_de_fato(p):` | Retornam consultas avulsas. |
| `fio.py:478` | `if cargas is not None and (p.disputa.colaborador_id in futuras or p.pk in futuras_plantadas):` → `if False:` | A pergunta com batida futura recebe carga. |

AST e `git diff --check` passaram. Paridade do HTML, REDs, mutantes, suíte e meta de 1 s/2 s [nao verificado]. Selo de HTML em `chamados/tests/test_conversa_em_lote.py:152`.

**LEI-AKITA:** origem=`chamados/juizes.py:2873`, testemunha=`chamados/juizes.py:765`, RED=`chamados/tests/test_conversa_em_lote.py:195`, quem-mais-le=`chamados/services/fio.py:740`, juízes novos=0, padrão=n/a (medida).

**PERGUNTAS DE LEI: 0.**

_2495 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
