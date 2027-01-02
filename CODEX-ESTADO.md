# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 03:00** · publicado em **02/01/2027 03:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 03:00 · sessao 560430d4060a · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: fechar o registro do corte e fixar o fuso do teste | onde: app/docs/PENDENTES_RONALD.json:622, app/chamados/tests/test_porta_chamado_ciclo.py:494

## 1. Decisões do pedido

| Decisão | Veredito | Prova |
|---|---|---|
| U-1 | Cumprida | `app/core/feriados.py:108` |
| U-2 | Cumprida | `app/colaboradores/models.py:1152`, `app/colaboradores/services/uniformes.py:214` |
| U-3 | Cumprida | `app/ponto/management/commands/escalonar_chamados_supervisao.py:25` e `:53` |
| U-4 | Cumprida | `app/core/feriados.py:57` e `:101` |
| U-5 | Condições e carimbos preservados, com ressalva na questão 7. | `app/ponto/management/commands/escalonar_chamados_supervisao.py:100`, `:114`, `:149`, `:188` |
| U-6 | Registro de código cumprido. Fechamento documental pendente. | `app/core/juizes.py:329`, `app/docs/PENDENTES_RONALD.json:622` |
| U-7 | Literal no código cumprido. | `app/core/juizes.py:329` |

**Bloqueio 1.** O item (3) do aval exige retirar o registro aberto em 24/09. Ele continua aberto, assim como FERI-11. Também falta inscrever o corte autorizado em `CORTES.md`, exigido pela trava de juiz novo. O construtor corretamente reservou essa tarefa à sessão, mas o lote ainda precisa dela para pousar. `app/docs/PENDENTES_RONALD.json:622`, `app/docs/BACKLOG.md:3413`, `bin/tests/test_juiz_novo_tem_corte.sh:47` e `:81`.

## 2. Números do mês e do uniforme

A fórmula anterior e a atual são equivalentes para as datas dos dois consumidores. Procurei um contraexemplo nos casos pedidos. `app/core/feriados.py:110`, `app/colaboradores/models.py:1158`, `app/colaboradores/services/uniformes.py:214`.

| Caso | Resultado antes e depois |
|---|---|
| Setembro de 2026, sem feriado | 22 |
| Com feriado nacional em segunda | 21 |
| Feriado no sábado | 22 |
| Dezembro, feriado municipal sem município | 23 |
| Município correspondente | 22 |
| Município diferente | 23 |

Prova dos números esperados em `app/colaboradores/tests/test_dia_util_pelo_feriado.py:27`.

- Estadual desconta somente quando a UF corresponde. `app/core/feriados.py:62`.
- Calendário vazio continua válido e não provoca nova consulta. `app/core/feriados.py:82` e `:111`.
- Uniforme conserva o intervalo `(pedido_em, hoje]` e reutiliza o calendário carregado pelo chamador. `app/colaboradores/services/uniformes.py:215` e `:240`.
- VA exibido no financeiro é calculado pelo valor mensal multiplicado pelos ativos. Sua fórmula também permanece intacta. `app/inteligencia/views.py:83`.

Nenhuma divergência numérica encontrada por leitura. Resultado em produção [nao verificado].

## 3. Fuso do aviso

O único chamador de `_em_janela_comercial` fornece `timezone.now()`. Com `USE_TZ=True`, o instante possui fuso. Não encontrei caminho ativo que entregue `dt` sem fuso. `app/config/settings/base.py:95`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:35` e `:53`.

O cron pertence ao host e dispara nos minutos 02, 07, ..., 57, durante todas as horas. O código registra que o horário local do host correspondia ao de São Paulo em 17/11. O fuso efetivo atual do host é [nao verificado]. `app/config/crons.py:425`, `:2115`, `bin/gerar_estado.py:250`.

A janela comercial agora depende da zona padrão do Django, independentemente do fuso do agendador. `app/ponto/management/commands/escalonar_chamados_supervisao.py:27`.

## 4. Outros leitores

Não encontrei outro consumidor que reproduza integralmente o predicado comercial de `dia_util`. Os candidatos encontrados respondem a outras perguntas.

| Local | Pergunta |
|---|---|
| `app/escala/models.py:1093`, `:1100`, `:1117`, `:1120`, `:1125` | Dia de trabalho conforme a escala. Outra. |
| `app/escala/models.py:1662` | Feriado transforma o dia em folga daquele vínculo. Outra. |
| `app/ponto/motor_calculo_v2.py:1081` | Folga semanal da jornada. Outra. |
| `app/ponto/management/commands/gerar_batidas_smoke_motor.py:143` | Dia de trabalho numa escala simulada. Outra. |
| `app/escala/services/meio_periodo.py:91`, `:172` | Meio período no sábado ou domingo. Outra. |
| `app/ponto/management/commands/fechar_chamados_meio_periodo.py:69` | Seleção de chamados de fim de semana. Outra. |
| `app/config/crons.py:2506` | Compatibilidade com o agendamento do cron. Outra. |
| `app/core/management/commands/pipeline_placar.py:34` | Disparos esperados do cron. Outra. |
| `bin/trava.sh:29` | Janela de deploy financeiro, distinguindo sábado e domingo. Outra. |
| `app/templates/escala/wizard_tipo_escala.html:290` | Cadastro de horários por dia da semana. Outra. |
| `app/templates/escala/plano_folgas.html:288` | Conferência de folga no domingo. Outra. |
| `app/templates/colaboradores/partials/_calendario_grade.html:69` | Separação visual da semana. Outra. |
| `app/templates/core/exclusao_dados.html:43` | Informação textual sobre prazo LGPD. Nenhuma contagem. |

A mensageria delega a pergunta sobre meio período ao core. `mensageria/nucleo/ferramentas.py:2081`, `mensageria/nucleo/core_client.py:202`, `app/api/views_mensageria.py:1390`.

Ocorrências de `date__week_day` ou `__week_day` no código de produto não foram localizadas [nao verificado por execução].

## 5. Registro e mapas

O registro está coerente. A composição declarada existe na chamada `dia_util → eh_feriado`. Ambas são autoridades de camada 1, combinação permitida para perguntas distintas. `app/core/juizes.py:1532`, `:1606`, `:1657`, `app/core/feriados.py:111`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:62`.

Os três documentos derivados concordam quanto às famílias alteradas. Feriado/prazo tem 7 juízes, 1 pergunta sem juiz e 10 pendentes. Tela tem 13, 1 e 104. `app/docs/MAPA-JUIZES.md:202`, `app/docs/MAPA.md:101`, `app/docs/ARQUITETURA.mmd:377` e `:388`.

O fechamento do corte continua sendo o bloqueio 1.

## 6. Testes [nao verificado]

| Teste | Resultado previsto contra a BASE | [nao verificado]
|---|---|
| Janela comercial | Falha em 05h, 07h59, 16h, 17h59 e feriado nacional. |
| Duas disputas | Falha por realizar zero consultas de feriado. |
| Mês | Falha porque a autoridade simulada não controla a contagem. |
| Uniforme | Falha pelo mesmo motivo. |
| Contrato e pirâmide | Falham pela ausência da delegação, inscrição e camada. |

Provas em `app/chamados/tests/test_porta_chamado_ciclo.py:488` e `:514`, `app/colaboradores/tests/test_dia_util_pelo_feriado.py:43`, `app/colaboradores/tests/test_uniformes.py:140`, `app/ponto/tests/test_contract_juiz_feriado.py:89`, `app/core/tests/test_piramide_dos_juizes.py:132`. Execução [nao verificado].

**Bloqueio 2.** O teste fixa UTC-3, mas deixa livre `settings.TIME_ZONE`. A régua de relógio desloca essa configuração para `Pacific/Kiritimati`. [nao verificado]

Exemplo determinístico. O subcaso de 04/01 às 08h de Brasília congela 11h UTC. Na zona da sonda, corresponde a 05/01 às 01h, fechando a janela quando o teste espera aberta. O teste precisa fixar a configuração de fuso junto do instante. `app/chamados/tests/test_porta_chamado_ciclo.py:490` e `:494`, `bin/regua_relogio.sh:19` e `:37`.

Os instantes dos testes novos estão congelados. Não identifiquei dependência da data real de execução nas suas asserções. `app/chamados/tests/test_porta_chamado_ciclo.py:495` e `:513`, `app/colaboradores/tests/test_uniformes.py:141`, `app/colaboradores/tests/test_dia_util_pelo_feriado.py:45`.

08h, 18h e a independência do N5 já eram verdes na BASE e servem como controles. `app/chamados/tests/test_porta_chamado_ciclo.py:490` e `:506`.

## 7. Mensagem do commit [nao verificado]

- **Das 5h às 15h de Brasília** — correta para UTC-3. O limite superior é exclusivo. `app/ponto/management/commands/escalonar_chamados_supervisao.py:28` e regra anterior fornecida em x_3.
- **Fila 1.** A frase «há mais de quatro horas» é imprecisa. Exatamente quatro horas já habilitam N4. `app/chamados/catalogo/motor.py:79`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:172`.
- **Fila 2.** Os demais níveis mantêm seus horários na execução normal. Entretanto, a nova consulta de feriado ocorre antes do laço inteiro. Uma falha nessa consulta interromperia também os outros quatro níveis. Ocorrência efetiva [nao verificado]. `app/ponto/management/commands/escalonar_chamados_supervisao.py:53`, `app/core/feriados.py:82`.

## 8. Tetos

Pela primeira coluna do numstat fornecido em x_3:

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 24 | 35 |
| Teste | 70 | 70 | [nao verificado]

Dentro do teto, excluídos os documentos derivados. Numstat independente [nao verificado].

**Saldo:** os dois bloqueios são de fechamento do aval e certificação do teste. Nenhum erro novo de número, direito ou gravação foi demonstrado pela leitura do caminho de produto. `app/colaboradores/models.py:1152`, `app/colaboradores/services/uniformes.py:214`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:172`.

## 02/01 02:56 · sessao df2fd6229fa7 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED na BASE, mutantes e suíte | onde: app/folha/export.py:91

Construção entregue na cópia, sem commit. Os sete arquivos passaram na análise sintática e o `git diff --check` passou. [nao verificado]

## Decisões

| Decisão | Entrega | Referência |
|---|---|---|
| A-1 | Oito delegações para `_q_cobertura`, cujo texto permanece idêntico à BASE. | `app/ponto/turnos.py:3012` |
| A-2 | Preservados efeitos, tipos, recortes, exclusões, ordenação e desempate. Mantida a avaliação das consultas. | `app/ponto/turnos.py:2752,2771,2973,3084,3615` |
| A-3 | A Folha passa a selecionar a ausência invertida, cuja expansão produz zero dia e zero minuto. | `app/folha/export.py:91,115,155` |
| A-4 | Ausência sem fim de tipo não indeterminado continua ocupando somente o dia inicial. | `app/ponto/turnos.py:3016` |
| A-5 | Zero juízes novos. | `app/core/juizes.py:199,200,266` |
| A-6 | Três explicações de datas encurtadas, preservando os registros históricos e o corte de desempate. | `app/ponto/turnos.py:2748,2758,3610` |

## Teto

Medido por `git diff --numstat HEAD`.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/turnos.py` | 9 | |
| `app/folha/export.py` | 3 | |
| `app/ponto/precedencia.py` | 2 | |
| `app/relatorios/views.py` | 2 | |
| `app/ponto/tests/test_ausencias_vigentes.py` | | 57 |
| `app/folha/tests/test_r8_datas_invariantes.py` | | 22 |
| `app/folha/tests/test_falta_coberta_por_abono.py` | | 11 |
| **Total** | **16/40** | **90/90** |

## RED entregues

- `test_sete_leitores_perguntam_ao_juiz` — cada leitor encontra o registro com o juiz real e deve retornar vazio com `Q(pk__in=[])`. `app/ponto/tests/test_ausencias_vigentes.py:97`.
- `test_absenteismo_pergunta_ao_juiz_de_datas` — a mesma prova pela rota do relatório. `app/folha/tests/test_falta_coberta_por_abono.py:279`.
- `test_invertida_na_janela_sem_dias_nem_minutos` — competência 01/2027, ausência invertida por `QuerySet.update`, seleção esperada e nenhuma parcela de falta. `app/folha/tests/test_r8_datas_invariantes.py:58`.
- `test_matriz_de_datas_por_leitor` — 14 combinações de datas e tipos, verificadas nos oito leitores por `subTest`, incluindo as duas bordas e os dois controles externos. `app/ponto/tests/test_ausencias_vigentes.py:108`.

## Dez defeitos a plantar

Nas oito restaurações, acrescentar o import local de `Q` quando necessário.

| Nº | Trecho literal atual e substituição | Teste que deve morder | [nao verificado]
|---:|---|---|
| 1 | `app/ponto/turnos.py:2752` — `_q_cobertura(ini, fim)` → `Q(data__lte=fim) & (Q(data__gte=ini) \| Q(data_fim__gte=ini) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | Sete leitores, subcaso `ausencias_do_periodo`. |
| 2 | `app/ponto/turnos.py:2771` — `_q_cobertura(data_ref, data_ref)` → `Q(data=data_ref) \| Q(data__lte=data_ref, data_fim__gte=data_ref) \| Q(data__lte=data_ref, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `ausencia_cobre`. |
| 3 | `app/ponto/turnos.py:2973` — `_q_cobertura(dia, dia)` → `Q(data=dia) \| Q(data__lte=dia, data_fim__gte=dia) \| Q(data__lte=dia, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `afastamentos_no_dia`. |
| 4 | `app/ponto/turnos.py:3084` — `_q_cobertura(ini, fim)` → `Q(data__gte=ini, data__lte=fim) \| Q(data__lte=fim, data_fim__gte=ini) \| Q(data__lte=fim, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `ausencias_sobrepostas`. |
| 5 | `app/ponto/turnos.py:3615` — `_q_cobertura(de, ate)` → `Q(data__lte=ate) & (Q(data__gte=de) \| Q(data_fim__gte=de) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | Sete leitores, subcaso `ausencias_vigentes`. |
| 6 | `app/folha/export.py:91` — `_q_cobertura(ini, fim)` → `Q(data__lte=fim) & (Q(data_fim__gte=ini) \| Q(data_fim__isnull=True, data__gte=ini) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | Sete leitores, subcaso `ausencias_na_janela`, e teste da invertida. |
| 7 | `app/ponto/precedencia.py:294` — `_q_cobertura(ini, fim)` → `Q(data__gte=ini, data__lte=fim) \| Q(data__lte=fim, data_fim__gte=ini) \| Q(data__lte=fim, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `_ausencias_da_janela`. |
| 8 | `app/relatorios/views.py:206` — `_q_cobertura(_ini, _fim)` → `Q(data__lte=_fim) & (Q(data__gte=_ini) \| Q(data_fim__gte=_ini) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | `test_absenteismo_pergunta_ao_juiz_de_datas`. |
| 9 | `app/ponto/turnos.py:3016` — `Q(data__lte=fim)` → `Q(data__lt=fim)` | Matriz, início igual ao fim da janela. |
| 10 | `app/ponto/turnos.py:3016` — `Q(data_fim__gte=ini)` → `Q(data_fim__gt=ini)` | Matriz, término igual ao início da janela. |

Os resultados dos RED, dos mutantes, da suíte e da sombra permanecem **[nao verificado]**. Cabem à sessão e ao verificador. [nao verificado]

**LEI-AKITA:** origem=app/ponto/turnos.py::_q_cobertura, testemunha=_q_cobertura, RED=app/ponto/tests/test_ausencias_vigentes.py:97, quem-mais-le=folha/cobrança/calendário/absenteísmo/robô, juizes novos=0, padrao=Single Source of Truth.

**AVISO AO RONALD:** a consulta da Folha passa a reconhecer o registro antigo invertido, com zero dia e zero minuto pela regra de expansão existente. `app/folha/export.py:91,115`. Impacto efetivo em produção [nao verificado].

## 02/01 02:52 · sessao cf285cf04474 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: seguir para a guarda e suíte do comboio | onde: mensageria/nucleo/ferramentas.py:182-187

**1. Bloqueio fechado**

- Porta indisponível ou antiga, sem `lote`: ambas devolvem somente `fonte`, `refs: []` e `erro`. Nenhum número. `mensageria/nucleo/ferramentas.py:182-187`.
- A view tolera as chaves ausentes e não arma proposta. `mensageria/nucleo/views.py:154-158`.
- O copiloto serializa o contexto e tem instrução explícita para dizer que a informação está indisponível quando recebe `erro`. A frase efetivamente produzida pelo modelo está [nao verificado]. `mensageria/nucleo/copiloto.py:133-136,367-381`.

**2. Testes** [nao verificado]

- Voltar com os zeros faz falhar a comparação do dicionário inteiro. `mensageria/nucleo/tests/test_contagem_do_lote.py:26-28`.
- O teste de ausência de gravação em `MensagemSaida` voltou a exercer uma proposta com `refs=[10]`. `mensageria/nucleo/tests/test_proposta_lote.py:81-84`.

**3. Mensagem do commit** [nao verificado]

- Mesma lista, corte de 200, número e rótulo da Central: correto. `app/chamados/services/validacao.py:1608-1617`, `app/chamados/tests/test_fila_validar_lote.py:489-503`.
- Contagem pelo tamanho do lote e separação dos casos sem classificação na proposta: correto. `mensageria/nucleo/ferramentas.py:197-199,1510-1514`.
- Ausência de números quando falta a resposta: correto. `mensageria/nucleo/ferramentas.py:182-187`.
- Uma classificação por pergunta: correto. `app/api/views_mensageria.py:556-561`, `app/chamados/services/validacao.py:1594-1601`.
- Opções do aplicativo filtradas pela regra da resposta, preservando objeto e ordem nos formatos usuais: correto. `app/api/views.py:2529-2531`, `app/api/tests/test_hx_api_chamado_vivo.py:81-97`.
- Código do Domínio formado por espaços conta como vazio: correto. `app/api/views_mensageria.py:1291-1293`, `app/colaboradores/services/cadastro.py:84-96`.

**4. Tetos**

- Recontagem do x_4 fornecido: produto **39/40**, testes **90/90**. Ambos dentro do teto. [nao verificado]
- HEAD e `git numstat` independentes [nao verificado]. A cópia não contém `.git`.

**5. Segunda volta**

Nenhum defeito novo identificado nas três alterações do x_3. `mensageria/nucleo/ferramentas.py:182-187`, `mensageria/nucleo/tests/test_contagem_do_lote.py:28`, `mensageria/nucleo/tests/test_proposta_lote.py:83`.

**Fila remanescente**

1. Confirmação do chat usa colaboradores visíveis e a Central usa a fila global. Divergência anterior à peça. `app/core/views_ia.py:152-162`, `app/chamados/views_cobrar.py:465-468`.
2. Lista de escolha iniciada por dicionário e seguida de texto pode derrubar a consulta. Existência desse formato no acervo [nao verificado]. `app/chamados/services/disputa_emissao.py:1620-1625`, `app/api/views.py:2529-2531`.

RED, mutantes, suíte e impacto em produção [nao verificado]. [nao verificado]

## 02/01 02:52 · sessao 6a2a29859b84 · PORTA-SEM-LOGIN · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: r1 | onde: app/core/tests/test_rota_pede_sessao.py:250

### Decisões

- **D-1 cumprida.** Decoradores nas duas views, conforme pedido. `app/ferias/views.py:416`, `:470`.
- **D-2 cumprida.** As três recusas passam diretamente por `resposta_acao`, com `ok=False`.
  - «Voce nao tem permissao para desfazer ferias (acao editar_ferias). Peca ao responsavel pelo DP.» `app/ferias/views.py:383`.
  - «Voce nao tem permissao para corrigir ferias concluidas (acao editar_ferias).» `app/ferias/views.py:433`.
  - «Voce nao tem permissao para corrigir datas de ferias (acao editar_ferias).» `app/ferias/views.py:501`.
- **D-3 cumprida.** Frases idênticas ao x₂, mesma ação exigida e mesma volta `/ferias/<cid>/saldo/`. Sucessos e demais recusas preservados no patch. `app/ferias/views.py:377`, `:427`, `:494`; `app/ferias/urls.py:13`.
- **D-4 cumprida.** Escape aplicado, frase e HTTP 400 preservados. `app/core/live_cell.py:27`.
- **D-5 cumprida.** GET 405 ou redirecionamento 301/302 sem consulta ao usuário provoca POST. Nenhuma acusação anterior é descartada pela condição nova. `app/core/tests/test_rota_pede_sessao.py:248`.
- **D-6 cumprida pelo x₂.** Somente os dois arquivos de produto autorizados. A comparação independente com o pai do commit ficou indisponível porque a cópia não contém `.git` [nao verificado]. [nao verificado]

### Respostas

- Sem ação, com HTMX, antes vinha HTML da seção e aviso. Agora vem 204 vazio e o mesmo aviso. Os formulários usam `outerHTML`, mas o HTMX não troca conteúdo em 204. A seção permanece inteira. `app/ferias/views.py:873`; `app/core/respostas.py:176`; `app/templates/ferias/_secao_colab.html:146`, `:162`, `:166`; `app/static/js/htmx-1.9.10.min.js:1`.
- Sem HTMX, permanece o redirecionamento com mensagem Django. A tela de saldo ainda exige `ver_ferias` ou ser o próprio colaborador. `app/core/respostas.py:184`; `app/ferias/views.py:119`.
- A recusa HTMX agora também registra o aviso no log de recusas críticas, conforme o contrato de `resposta_acao`. `app/core/respostas.py:164`; `app/core/recusa_critica.py:88`.

### Sonda e testes [nao verificado]

- GET 401/403 continua aceito, inclusive nas rotas do robô protegidas por token. Rotas opacas, públicas cadastradas e métodos diferentes de GET/POST continuam fora da sondagem. `app/api/views_mensageria.py:93`, `:104`; `app/core/tests/test_rota_pede_sessao.py:91`, `:134`, `:242`.
- Os quatro subtestes de visitante devem cair pelo redirecionamento incorreto na BASE. Os três de falta de ação devem cair pelo HTTP 200 em vez de 204. `app/ferias/test_corrigir_concluida.py:64`, `:72`.
- O teste do escape deve cair pela diferença literal no corpo. A sonda deve acusar cada decorador removido, pois a busca do agendamento antecede a consulta ao usuário. `app/core/tests/test_live_cell_exige_acao.py:72`; `app/ferias/views.py:424`, `:489`; `app/core/tests/test_rota_pede_sessao.py:101`, `:252`.
- Execução dos RED e mutantes [nao verificado].

### Fila — quatro achados

1. **Sessão expirada com HTMX.** As novas views agora seguem as vizinhas, com 302 para o login. Existe risco de o HTML do login substituir a seção. Navegação inteira no navegador [nao verificado]. `app/ferias/views.py:365`, `:416`, `:470`; `app/config/settings/base.py:108`; `app/templates/ferias/_secao_colab.html:146`.
2. **Outras três views sem decorador.** `cancelar_admin_massa`, `agendar_lote` e `vender_dias` têm guarda por ação e redirecionam na recusa. Nenhuma dessas recusas redesenha a seção. `app/ferias/views.py:576`, `:640`, `:1025`.
3. **Acusação anterior à mudança da sonda.** `core:live_cell` devolve 400 para tipo desconhecido antes de consultar o usuário. A regra antiga já a acusaria. Resultado efetivo da sonda [nao verificado]. `app/core/live_cell.py:25`; `app/core/tests/test_rota_pede_sessao.py:252`.
4. **Imprecisões na mensagem do commit.** A antiga renderização podia gravar a sincronização do período, contrariando «Nada se gravava». O título também generaliza a exigência de entrada. O caso de origem recebia diretamente a seção apenas com HTMX. `app/ferias/views.py:839`, `:377`, `:1025`; `app/ferias/services.py:396`. As demais afirmações conferem com D-1 a D-5.

**Teto pelo numstat fornecido no x₂** — produto **13/15**, testes **43/45**. Os 45 do x₃ antecedem o ajuste da sonda. Numstat independente [nao verificado]. [nao verificado]

## 02/01 02:49 · sessao 0f92679616b1 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e suíte | onde: app/chamados/tests/test_porta_chamado_ciclo.py:488

**Construção entregue na cópia, dentro do teto.** `git diff --numstat HEAD` registrou 24/35 linhas de produto e 70/70 linhas de teste. Os dez arquivos passaram pela análise sintática e pelo `git diff --check`. [nao verificado]

### Decisões atendidas

| Decisão | Entrega |
|---|---|
| U-1 | `dia_util` respeita o alcance do feriado e aceita conjunto vazio. `app/core/feriados.py:108` |
| U-2 | Mês e Uniformes delegam ao juiz, preservando intervalos e carregamento. `app/colaboradores/models.py:1152`, `app/colaboradores/services/uniformes.py:214` |
| U-3 | Janela das 08h às 18h de Brasília, calculada uma vez por execução. `app/ponto/management/commands/escalonar_chamados_supervisao.py:25,53,172` |
| U-4 | Feriados municipais e estaduais não impedem N4. `app/core/feriados.py:57,101,108` |
| U-5 | N1, N2, N3 e N5 preservam condições e carimbos. `app/ponto/management/commands/escalonar_chamados_supervisao.py:100,114,149,188` |
| U-6 | Novo juiz registrado em camada 1, com composição declarada e retirada das inscrições antigas. `app/core/juizes.py:329,376,517,768,1606,1657` |
| U-7 | Literal do corte registrado no código. Atualização documental reservada à sessão. `app/core/juizes.py:329` |

### RED preparado

- Horários, feriados, fim de semana, envio N4 e preservação dos demais níveis. `app/chamados/tests/test_porta_chamado_ciclo.py:488`
- Duas disputas com uma consulta SQL de feriados. `app/chamados/tests/test_porta_chamado_ciclo.py:514`
- Delegação efetiva e reaproveitamento do calendário mensal e do uniforme. `app/colaboradores/tests/test_dia_util_pelo_feriado.py:43`, `app/colaboradores/tests/test_uniformes.py:140`
- Delegação dos três leitores, registro e camada. `app/ponto/tests/test_contract_juiz_feriado.py:84,93`, `app/core/tests/test_piramide_dos_juizes.py:127`

Na BASE, 08h, 18h e a independência do N5 já obedecem à regra. Permanecem como controles de regressão. `app/ponto/management/commands/escalonar_chamados_supervisao.py:25,188` (comparação esperada [nao verificado] por execução).

### Oito defeitos a plantar

Mutantes propostos para certificação pela sessão, com os respectivos testes de captura esperada. [nao verificado]

| Nº | Trecho literal → troca | Teste | [nao verificado]
|---:|---|---|
| 1 | `dt = timezone.localtime(dt, timezone.get_default_timezone())` → remover a linha. | `app/chamados/tests/test_porta_chamado_ciclo.py:488` |
| 2 | `8 <= dt.hour < 18` → `8 <= dt.hour <= 18`. | Mesmo teste, subcaso 18h. | [nao verificado]
| 3 | `and dia_util(dt.date())` → `and dt.weekday() < 5`. | Mesmo teste, feriado nacional às 12h. `app/ponto/tests/test_contract_juiz_feriado.py:84` |
| 4 | `not eh_feriado(data, municipio)` → `not bool(_qs(data, data))`. | `app/chamados/tests/test_porta_chamado_ciclo.py:488`, subcasos municipal e estadual. |
| 5 | `janela_comercial = _em_janela_comercial(agora)` → mover para dentro do laço de chamados. | `app/chamados/tests/test_porta_chamado_ciclo.py:514` |
| 6 | `if idade_min >= ESCALONAMENTO_MIN_N5:` → acrescentar `and janela_comercial`. | `app/chamados/tests/test_porta_chamado_ciclo.py:488`, N5 em feriado e fim de semana. |
| 7 | `if feriados is None` → `if not feriados`. | `app/colaboradores/tests/test_dia_util_pelo_feriado.py:43`, `app/colaboradores/tests/test_uniformes.py:140` |
| 8 | `_F9: 'core/feriados.py::dia_util'` → devolver `_F9` a `SEM_JUIZ` e retirar `('feriado/prazo', 'o que e dia util?', 1)`. | `app/ponto/tests/test_contract_juiz_feriado.py:32,93`, `app/core/tests/test_piramide_dos_juizes.py:127` |

### Saldo para a sessão

- Registrar o corte em `CORTES.md`, fechar FERI-11 e o pendente Ronald, gerando os documentos derivados. `bin/tests/test_juiz_novo_tem_corte.sh:52`, `bin/tests/test_mapa_juizes.sh:53`, `app/docs/BACKLOG.md:3413`, `app/docs/PENDENTES_RONALD.json:622`.
- O leitor indicado em `app/core/views_campo_uniformes.py:23` não consta da BASE. [nao verificado]
- RED, GREEN, morte dos mutantes, suíte e APROVA-DIFF aguardam certificação. [nao verificado]

**Aviso ao Ronald:** o aviso comercial ao DP passa a seguir o horário de Brasília e o calendário nacional. Os resultados esperados de VT, VA e Uniformes permanecem iguais. `app/ponto/management/commands/escalonar_chamados_supervisao.py:25`, `app/inteligencia/views.py:83`, `app/colaboradores/tests/test_uniformes.py:118`. Impacto efetivo em produção [nao verificado].

## 02/01 02:48 · sessao b3f50e3c79f3 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: conferir REDs e medida na sombra | onde: app/ponto/services/adesao.py:49

**Decisões**

- F-1 cumprida. Uma chamada coletiva por recorte, antes do laço. `app/ponto/services/faltas_de_hoje.py:34`, `app/ponto/services/deslogados.py:156`
- F-2 cumprida. Batida retratada fica fora. Batida viva de qualquer idade conta. `app/ponto/services/adesao.py:42`
- F-3 cumprida. As duas pontas vêm do tipo da escala. `app/ponto/management/commands/gerar_celulas.py:128`
- F-4 cumprida pela leitura do código. Conversão e inclusão da chave equivalentes nos sete ciclos. `app/escala/models.py:91`, `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129`
- F-5 cumprida. Catálogo carregado em conjunto e descrições julgadas pela mesma função. `app/folha/pdf_export.py:89`, `app/folha/rubricas.py:13`
- F-6 cumprida. Prioridade da empresa, tipo e valores preservados. FK antiga também recebe o aviso. `app/folha/pdf_export.py:93`, `app/folha/pdf_export.py:122`
- F-7 cumprida. O escritor conserva a consulta exata, a seleção da rubrica e a derivação da unidade. `app/folha/rubricas.py:11`, `app/folha/rubricas.py:25`
- F-8 cumprida pelo diff fornecido. Lista de passivos vazia em `app/core/juizes.py:2125`. Confirmação pelo Git [nao verificado].

**Quem já bateu**

- Com dados fixos, mesmos resultados antes e depois. Fora de operação e sem escala vigente ficam fora dos dois recortes. `app/colaboradores/queries.py:70`
- Faltas mantém a ordem por nome. Deslogados mantém a ordem por quantidade de plantões decrescente e ID. `app/colaboradores/models.py:405`, `app/ponto/services/deslogados.py:190`
- O `list()` acrescenta referências em memória. A iteração anterior do QuerySet já carregava os resultados. `app/ponto/services/faltas_de_hoje.py:34`
- Iguais sob alterações concorrentes de batidas [nao verificado]. A consulta de adesão agora acontece antes do laço. `app/ponto/services/faltas_de_hoje.py:35`

**Extra combinada**

- Para os quatro casos, as pontas continuam iguais: somente antes, somente depois, ambas ou nenhuma. Em folga, a chave continua ausente. `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129`
- Dublês localizados receberam o método. `app/escala/tests/test_t2_lampadas.py:22`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:264`
- Cadastro futuro, edição, geração, tripwire, censo e prévia usam o mesmo produtor. `app/ponto/portas/celula.py:364`, `app/ponto/portas/celula.py:786`, `app/ponto/portas/celula.py:1697`, `app/ponto/management/commands/tripwire_celulas.py:29`, `app/ponto/management/commands/censo_col900.py:115`, `app/escala/folgas.py:975`
- Sem vínculo, o retorno continua anterior à chamada nova. `app/ponto/management/commands/gerar_celulas.py:80`

**Nome da rubrica**

- Zeros à esquerda continuam normalizados. Código não numérico continua entre as linhas não interpretadas. `app/folha/pdf_export.py:90`, `app/folha/pdf_export.py:118`
- Descrições iguais com unidades diferentes continuam inequívocas. Uma descrição vazia isolada mantém o texto de ausência. Vazia mais preenchida conta como duas strings distintas. O importador rejeita descrições vazias. `app/folha/rubricas.py:13`, `app/folha/pdf_export.py:274`, `app/folha/catalogo_rubricas.py:25`
- Códigos `270` e `0270` com descrições diferentes formam o mesmo grupo na tradução, como pede o formato do TXT. `app/folha/pdf_export.py:90`
- A ligação antiga da empresa recebe o aviso quando o código é ambíguo, conforme o aval. `app/folha/pdf_export.py:100`, `app/folha/pdf_export.py:122`
- Também recebem a nova descrição o histórico da rescisão e o PDF de validação. `app/folha/views_rescisao.py:170`, `app/folha/validacao_pdf.py:126`
- Nenhum ciclo de import identificado. `app/folha/pdf_export.py:26`, `app/folha/rubricas.py:8`, `app/folha/models.py:1`

**Testes e entrega** [nao verificado]

- R1 e R2 devem falhar na BASE pelas zero chamadas ao juiz. `app/ponto/tests/test_faltas_de_hoje_adesao.py:44`, `app/ponto/tests/test_lista_viva_dos_deslogados.py:136`
- R3 deve falhar pela ausência de chamada à autoridade da escala. `app/ponto/tests/test_o146_extra_declarada_da_escala.py:422`
- R4 e R5 devem falhar pela falta do aviso, com valores conferidos. `app/folha/tests/test_pdf_export_conservacao.py:270`, `app/folha/tests/test_rescisao_gaveta_txt.py:102`
- A troca de 3 por 40 dias amplia a cobertura temporal. O caso recente continua conferido em `app/ponto/tests/test_vigia_falta_de_hoje.py:47` e `app/ponto/tests/test_vigia_falta_de_hoje.py:78`.
- Teto pelo patch fornecido, produto 25/25 e teste 60/60. Git indisponível na cópia, hash e numstat independente [nao verificado]. [nao verificado]

**Fila — 3 achados**

1. O `distinct()` do juiz mantém a ordenação de Batida, incluindo timestamp. Pode transportar muitas linhas repetidas antes de formar o conjunto de IDs. Custo real [nao verificado]. `app/ponto/services/adesao.py:49`, `app/ponto/models.py:110`
2. Código ambíguo sem RubricaDominio cadastrada pode receber simultaneamente o aviso de ambiguidade e a mensagem de fora do catálogo. `app/folha/pdf_export.py:122`, `app/folha/pdf_export.py:134`
3. A mensagem do commit é imprecisa ao dizer que a descrição anterior era escolhida ao acaso. Pelo patch, prevalecia a última entrada na ordenação do catálogo. `app/folha/models.py:383`

As demais afirmações funcionais do commit conferem por leitura. Igualdade da folha nas competências abertas, DNA na sombra, execução dos REDs e defeitos plantados [nao verificado]. [nao verificado]

## 02/01 02:48 · sessao 7af847432471 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a resposta sem lote e conferir a segunda volta | onde: mensageria/nucleo/ferramentas.py:182-190

**Bloqueio**

- Sem a chave `lote`, `proposta_de_lote` entrega erro acompanhado de números zero. O prompt manda apresentar a quantidade e pedir confirmação mesmo nesse caso. O aval exige dizer que desconhece o número. A frase efetivamente produzida pelo modelo é [nao verificado]. `mensageria/nucleo/ferramentas.py:182-190`, `mensageria/nucleo/copiloto.py:219-223,328-336`.

**Decisões**

- R-1 cumprida. Uma chamada ao juiz e uma classificação por pergunta. `app/api/views_mensageria.py:556-559`, `app/chamados/services/validacao.py:1594-1601`.
- R-2 cumprida. Mesmos itens, ordenação por dia e PK, detalhes legados preservados. `app/api/views_mensageria.py:557-582`, `app/chamados/services/validacao.py:1596-1599`.
- R-3 cumprida. As oito chaves do lote vêm do juiz. `app/chamados/services/validacao.py:1614-1617`.
- R-4 cumprida. A Central continua usando a chamada padrão, sem detalhes adicionais. `app/chamados/views_cobrar.py:399,465`, `app/chamados/services/validacao.py:1584,1596-1599`.
- R-5 cumprida para os formatos usuais. Lista vazia retorna antes do import, julgamento pelo ID ou valor e preservação dos objetos aceitos. `app/api/views.py:2520-2531`.
- R-6 cumprida. Cinco tipos com controles positivos e negativos. `app/api/tests/test_hx_api_chamado_vivo.py:81-97`.
- R-7 cumprida. Mesmo recorte, ordenação e corte de 20. Espaços e tabulação são vazios. `" 9001 "` e `"ABC"` permanecem preenchidos. Sem consulta individual. `app/api/views_mensageria.py:1284-1293`, `app/colaboradores/services/cadastro.py:84-96`, `app/colaboradores/models.py:313-351`.
- R-8 cumprida pelo patch fornecido. Conferência independente do histórico Git [nao verificado].

**Lote, gravação e pouso** [nao verificado]

- Com 201 perguntas, o juiz entrega referências 1 a 200, enquanto a apresentação permanece de 201 a 1. Com menos de 200, entrega todas as referências A na ordem de chegada. Número e rótulo coincidem com os da Central. `app/chamados/services/validacao.py:1608-1617`, `app/chamados/juizes.py:1998-2003`, `app/chamados/tests/test_fila_validar_lote.py:464-503`.
- As duas ferramentas novas abandonaram a contagem própria. `contagem_do_lote` retorna somente erro quando falta `lote`. `mensageria/nucleo/ferramentas.py:186-202,1507-1516`.
- Robô velho com porta nova ainda pode informar 201 e sugerir o recorte antigo. A escrita permanece protegida porque o core recompõe a proposta antes de pedir confirmação. `app/core/views_ia.py:143-162`.
- Robô novo com porta velha retorna erro, sem referências para armar proposta. `mensageria/nucleo/ferramentas.py:182-190`, `mensageria/nucleo/views.py:154-157`.
- O sim aplica as referências guardadas na sessão, rechecando visibilidade e classe. Nenhuma gravação errada decorre exclusivamente da troca de versões. `app/core/views_ia.py:186-203,245-248`, `app/chamados/services/validacao.py:1305-1324`.
- Pelo patch fornecido, a conversa fora do lote permanece igual. Conferência independente [nao verificado].

**Aplicativo**

- A filtragem usa a mesma normalização e guarda do POST. Os cinco formatos testados preservam a opção boa. `app/api/views.py:2529-2531,2633-2642`, `app/chamados/services/disputa_emissao.py:1616-1644`.
- Uma pergunta sem opções continua no JSON, com `opcoes: []`. Antes, somente a filtragem de hora podia esvaziar a lista. Comportamento visual do aplicativo Android [nao verificado]. `app/api/views.py:2544,2580-2589`.

**Fila**

1. A confirmação do chat usa apenas colaboradores visíveis, enquanto a prévia indicada da Central usa a fila global. Divergência anterior à peça, possível para supervisão restrita. `app/core/views_ia.py:152-162`, `app/chamados/views_cobrar.py:465-468`, `app/colaboradores/mixins.py:256-263`.
2. Uma lista de escolha iniciada por dicionário e contendo posteriormente texto pode derrubar a consulta inteira, inclusive pelo histórico. Existência desse formato no acervo [nao verificado]. `app/chamados/services/disputa_emissao.py:1620-1625`, `app/api/views.py:2531,2556-2566`.
3. O teste de ausência de escrita perdeu o exercício de uma proposta com referências preenchidas. `mensageria/nucleo/tests/test_proposta_lote.py:36-40,81-84`.
4. A mensagem do commit generaliza a retirada de `d_sem_dado` de `fora_do_lote`. Isso vale para a proposta. Na contagem, continua entre os excluídos. `mensageria/nucleo/ferramentas.py:201-202,1514`.

**Testes, mensagem e teto** [nao verificado]

- Os oito defeitos indicados têm conferências adequadas por leitura. O teste das 201 preserva também as comparações entre Central, prévia e executor do chat. `app/chamados/tests/test_fila_validar_lote.py:489-522`, `app/api/tests/test_api_mensageria_validar.py:102-117`, `app/api/tests/test_hx_api_chamado_vivo.py:81-97`, `app/api/tests/test_api_mensageria_pend_cadastro.py:94-101`.
- Credencial, FALTA_DIA e igualdade de consultas permanecem cobertos. `app/api/tests/test_api_mensageria_validar.py:49-51`, `app/api/tests/test_hx_api_chamado_vivo.py:69-71`, `app/api/tests/test_f2_teto_consultas_app.py:54-61`.
- As demais frases técnicas da mensagem correspondem ao código, ressalvado o bloqueio e a fila acima.
- Pelo patch fornecido, produto **37/40**, testes **88/90**, total de 125 entradas. Ambos dentro do teto. `git numstat` e HEAD [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- RED, mutantes, suíte e impacto em produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 02/01 02:47 · sessao fbe6da08e741 · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes | onde: app/ferias/views.py:416

Diff entregue na cópia, sem commit. Sintaxe dos cinco arquivos conferida. [nao verificado]

### Decisões

- **D-1** — `@login_required` acrescentado nas duas views (app/ferias/views.py:416 e :470).
- **D-2** — As três recusas usam `resposta_acao` (app/ferias/views.py:383, :433 e :501).
- **D-3** — Permissões, frases e destinos preservados nessas três recusas.
- **D-4** — Mensagem escapada, mantendo HTTP 400 (app/core/live_cell.py:27).
- **D-5** — Sonda repete POST quando o GET não consulta o usuário, preservando acusações anteriores (app/core/tests/test_rota_pede_sessao.py:249).
- **D-6** — Diff restrito aos cinco arquivos autorizados.

### Teto conferido

| Arquivo | Entradas |
|---|---:|
| app/ferias/views.py | 11 |
| app/core/live_cell.py | 2 |
| app/ferias/test_corrigir_concluida.py | 37 |
| app/core/tests/test_rota_pede_sessao.py | 4 |
| app/core/tests/test_live_cell_exige_acao.py | 4 |

**Produto 13/15. Testes 45/45.** Medidos por `git diff --numstat HEAD`. Nada ficou pendente por falta de espaço. [nao verificado]

### Cinco defeitos para o RED-CERTO

| Defeito | Trecho e mutação | Teste esperado | [nao verificado]
|---|---|---|
| 1. Sessão | `@login_required` → remover, individualmente nas linhas 416 e 470 de `app/ferias/views.py` | `test_visitante_precisa_de_sessao` (:64) e sonda de rotas (:257) |
| 2. Recusa ao desfazer | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:383` | Subteste `cancelar_agendamento_admin` (:72) |
| 3. Recusa ao corrigir | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:433` | Subteste `corrigir_concluida_admin` (:72) |
| 4. Recusa ao editar datas | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:501` | Subteste `editar_datas_admin` (:72) |
| 5. Texto sem escape | Regressão da interpolação escapada em `app/core/live_cell.py:27` | `test_tipo_desconhecido_sai_escapado` (app/core/tests/test_live_cell_exige_acao.py:72) |

RED, mutantes, suíte e eventual acusação de outras rotas aguardam execução pelo Code [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ferias/views.py e app/core/live_cell.py, testemunha=login_required, tem_acao e resposta_acao, RED=app/ferias/test_corrigir_concluida.py e app/core/tests/, quem-mais-le=app/templates/ferias/_secao_colab.html:146, :162 e :166, juizes novos=0, padrao=Single Source of Truth.

## 02/01 02:42 · sessao 8cca6288b853 · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisar a correção defensiva | onde: app/ferias/views.py:421

Nenhuma alteração realizada. Os achados constam no censo fornecido, mas permanecem [nao verificado] no código da cópia.

## 02/01 02:42 · sessao 20a9278497dd · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisar as recusas e a cobertura de autenticação | onde: app/ferias/views.py:366

Nenhum arquivo alterado ou teste executado. Os achados permanecem [não verificado] na cópia local. [nao verificado]

## 02/01 02:42 · sessao c8a4bb8ce13c · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisão das recusas e cobertura de autenticação | onde: app/ferias/views.py:421

Nenhum arquivo alterado. Os achados constam no censo fornecido, mas permanecem [nao verificado] na cópia de trabalho.

## 02/01 02:41 · sessao 41347f0d89db · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: corrigir a frase sobre o que fica de fora | onde: app/core/recusa_critica.py:86

**Máscara e testes** [nao verificado]

- O x_3 cumpre a opção (a). Restaurou exatamente a alternativa pontuada na mesma expressão. `app/core/recusa_critica.py:85-87`
- Python em memória: 12/12 casos mascarados conforme esperado, inclusive colados a letras. Todos os identificadores da tabela ficaram intactos. `app/core/recusa_critica.py:86`
- Tabela executada isoladamente em memória: passou com o HEAD e falhou sem a alternativa restaurada. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- Os quatro formatos anteriores continuam na tabela. O caso de `colab` foi trocado conforme decidido. `app/core/tests/test_contrato_recusa_critica.py:273-274`

**Mensagem do commit** [nao verificado]

- Verdadeira quanto ao login, número da conta e máscara central. `app/core/recusa_critica.py:78-87`
- Falsa na expressão «fica de fora só». Separadores repetidos, agrupamentos diferentes e formatos não pontuados colados a letras também escapam. Confirmado em memória. `app/core/recusa_critica.py:86`
- Contador confirmado em memória: registro antigo e novo da mesma conta somam dois. ESTADO e robô usam o mesmo leitor. `app/core/recusa_critica.py:125-127`, `bin/recusa_estado.py:45`, `app/api/views_mensageria.py:1886`
- Tela, decisão e motivo preservados. As linhas antigas não são reescritas. `app/core/respostas.py:165-206`, `app/core/recusa_critica.py:98-108`
- Caso de origem contemplado pelo teste. Execução integrada [nao verificado]. `app/core/tests/test_contrato_recusa_critica.py:250-264`
- Tetos pelo x_4: produto **7/15**, testes **50/50**. Numstat independente [nao verificado], pois a cópia não dispõe de metadados Git. [nao verificado]

**Fila:** sete itens mantidos da decisão x_2, mais a correção da mensagem. `app/core/recusa_critica.py:86`

Suíte e incidência real em produção [nao verificado]. [nao verificado]

## 02/01 02:38 · sessao a06426610e25 · REGISTRO-DE-RECUSA-SEM-CPF · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: a, corrigir a regressão e colher prova nova | onde: app/core/recusa_critica.py:86

**1. Mesma classe? Sim.**

- x_1 — “CPF com espaços ou somente traço permanece reconhecível no registro.”
- x_2 — “CPF pontuado colado a uma letra escapava da nova máscara, enquanto a expressão da BASE o cobria.”
- Ambos tratam de CPF que escapa da máscara central. `app/core/recusa_critica.py:86`

**2. Impacto**

- O dado fornecido informa 23 de 91 linhas expondo CPF no usuário. Pessoas distintas e incidência mensal do caso residual [nao verificado].
- Admissão e edição possuem campo CEP de texto livre. O validador devolve o texto inválido integralmente ao envelope de recusa. `app/templates/colaboradores/admitir.html:193` `app/templates/colaboradores/editar.html:172` `app/core/identifiers.py:109-114` `app/colaboradores/views.py:1415-1419,1548-1553`
- Chamados e Resolver dia também recebem valores crus, embora seus campos correspondentes sejam ocultos na tela. `app/chamados/views.py:111` `app/ponto/views.py:3627-3634` `app/templates/chamados/form_abertura.html:130` `app/templates/ponto/partials/_veredito_dia.html:18`

**3. DECIDIDO PELA LEI PRINCIPIO — opção (a) | contestavel**

- “Bloqueiam a regressao criada pela volta”. O teto permite reduzir a entrega ao que cabe, sujeito ao PRINCIPIO. `CLAUDE.md:167,277-281`
- Restaurar a alternativa pontuada na mesma expressão e corrigir o comentário. Mantêm-se os tetos de linhas informados. Numstat independente [nao verificado].
- Conferi em memória a expressão `\d{3}\.\d{3}\.\d{3}-\d{2}|` seguida da máscara atual. Cobriu 11/11 formatos e preservou todos os identificadores da tabela. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-274`
- Comentário proposto: `# CPF pontuado sem limites de palavra; demais formatos 3-3-3-2 com separadores opcionais e limites de palavra e numero.` `app/core/recusa_critica.py:85`
- Trocar o CPF do campo `colab` da primeira linha da tabela pelo pontuado colado a uma letra, ajustando o resultado esperado nessa mesma linha. `app/core/tests/test_contrato_recusa_critica.py:273`
- Releitura do que mudou, RED da regressão, VERDE da correção e suíte inteira antes do pouso. Execução [nao verificado]. `CLAUDE.md:167-177` [nao verificado]

**4. Saldo**

Sim. Separadores repetidos, agrupamentos diferentes e corrido colado a letras já escapavam na primeira volta. A última forma também é ambígua com identificadores que o teste exige preservar. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-272`

Ficam os três casos na lista, além dos quatro itens do x_2. Incidência real [nao verificado]. O saldo segue o ESMERIL, conforme `CLAUDE.md:172-174`.

PERGUNTAS DE LEI: 0

## 02/01 02:34 · sessao 9139373a4cfa · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: fechar a máscara do registro | onde: app/core/recusa_critica.py:86

**1. Os bloqueios do x_2**

- **BLOQUEIA 1:** o CPF isolado passou a ser mascarado, mas a expressão preserva ocorrências adjacentes a outros caracteres. O teste exige essa preservação e chamados ainda entrega valores sem validação ao registrador. `app/core/recusa_critica.py:86`, `app/core/tests/test_contrato_recusa_critica.py:270-281`, `app/chamados/views.py:115`
- O nome continua aparecendo no registro da gaveta do posto. `app/colaboradores/views.py:790-794`
- **VERDE:** os quatro testes anteriormente incompatíveis foram corrigidos. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558`, `app/ponto/tests/test_aviso_abono_portas_f2.py:162`, `app/folha/tests/test_porta_sem_beco.py:117`, `app/folha/tests/test_he_retem_so_o_colab.py:327`
- **VERDE:** a regularização barrada por permissão registra somente identificadores numéricos e motivo fixo, sem login, CPF ou nome. `app/colaboradores/views.py:3323-3325`, `app/core/recusa_critica.py:77-88`

**2. Tela, campos, endereços e permissão**

- **VERDE:** casca, formulário, gaveta e endereço publicado coerentes com o aval. O juiz permanece `regularizar_batida`. `app/templates/colaboradores/regularizar.html:1-7`, `app/colaboradores/urls.py:97`, `app/colaboradores/views.py:3323`
- A junção dos blocos do template mantém seu conteúdo. `app/templates/colaboradores/regularizar.html:2`

**3. Recusa e gravação**

- **VERDE:** erros de validação impedem a chamada ao escritor. Vínculo encerrado impede a criação da regularização e seus itens. `app/colaboradores/views.py:3334-3349`, `app/chamados/services/regularizacao_ext.py:250-259`
- **VERDE:** a gravação aceita conserva o escritor, parâmetros, tratamento da observação e conversão dos horários. `app/colaboradores/views.py:3330-3345`

**4. Mensagem do commit** [nao verificado]

- Página da casa, retorno com filtros, nome e dias registrados, fallback para o Início — **VERDE**. `app/core/respostas.py:80-118`, `app/colaboradores/views.py:3350-3353`
- Observação preservada, inclusive a quebra inicial — **VERDE** no HTML. `app/colaboradores/views.py:3348`, `app/templates/colaboradores/partials/_form_regularizar.html:12-13`
- Data ou hora inválida recebe motivo de recusa — **VERDE** para linhas com dia. `app/colaboradores/views.py:3334-3342`
- Permissão barrada mantém 403 e ganha registro — **VERDE**. `app/colaboradores/views.py:3323-3325`

**5. Teto**

- Anexo x_1, contando somente entradas: produto **40/40**, teste **61/70**. Numstat Git efetivo [nao verificado]. [nao verificado]

**Fila**

1. A mudança anunciada para o envelope de recusa não aparece na cópia. Continua `render` direto. `app/colaboradores/views.py:3349`
2. «Tudo que digitou» tem ressalvas quanto aos valores aparados, categorias inválidas e horas sem dia. `app/colaboradores/views.py:3330-3341`
3. Retorno a parcial interno continua possível. `app/core/respostas.py:114-115`
4. Teste da permissão negada continua sem cobrar o registro. `app/chamados/tests/test_regularizacao_criar_view.py:50-56`
5. Navegador, três entradas, teclado e resoluções [nao verificado].
6. Identidade do HEAD, mensagem efetiva, produção e resultado da suíte [nao verificado]. [nao verificado]

Leitura somente. Nenhum arquivo alterado, nenhuma suíte executada. [nao verificado]

## 02/01 02:34 · sessao f4a697e5637a · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a perda de cobertura do CPF pontuado | onde: app/core/recusa_critica.py:86

### Bloqueios

- **B1 — Chamados.** Fechou para CPF isolado. Porém, CPF pontuado colado a uma letra escapava da nova máscara, enquanto a expressão da BASE o cobria. O 403 continua gravando a entrada crua. `app/chamados/views.py:111` `app/core/recusa_critica.py:86`
- **B2 — Envelopes.** A mesma regressão alcança a data inválida do Resolver dia e o CEP inválido da admissão. Ambos reproduzem a entrada recebida. `app/ponto/views.py:3633` `app/colaboradores/views.py:1419` `app/core/identifiers.py:113`

### Decisões e máscara

- V-1 e V-2 cumpridas literalmente. CPF isolado, pontuado, corrido, com traços, espaços, `_` ou separadores misturados entre os grupos 3-3-3-2 é mascarado. `app/core/recusa_critica.py:85-87`
- `colab`, `porta`, `objeto`, `dia`, `tipo` e `motivo` recebem essa mesma proteção. Espaços viram `_` nos campos sem espaço. `usuario` recebe somente PK ou `-`. `app/core/recusa_critica.py:53-87`
- Separadores repetidos, agrupamentos diferentes e CPF colado a letras ainda podem escapar. `app/core/recusa_critica.py:86`
- V-3 aceita o mascaramento de onze dígitos isolados. Concordo com a decisão sobre B3. A inexistência de contas desse tamanho em produção está [nao verificado]. `app/colaboradores/migrations/0001_initial.py:68`
- V-4 cumprida. Os novos casos entram na tabela existente. `app/core/tests/test_contrato_recusa_critica.py:270-281`

### Textos comuns

- Telefone `43 99999-0000`, valor `123.456.789,00`, datas, horas e listas separadas por vírgulas permanecem intactos. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- As competências das recusas da folha e dos alertas de ausência permanecem intactas. `app/folha/views.py:252` `app/ponto/views.py:2662-2663`
- A lista de PKs e os nomes da gaveta do posto continuam preservados, ressalvada a decisão dos onze dígitos. `app/colaboradores/views.py:787-794`
- CEP comum permanece intacto. A recusa por tamanho do endereço ou telefone informa somente o campo e o comprimento. `app/colaboradores/views.py:1415-1427` `app/core/validacao.py:62-69`
- Hora com milésimos do próprio registro fica fora da máscara. Ocorrência no motivo de uma recusa [nao verificado]. `app/config/settings/saas.py:122` `app/core/recusa_critica.py:88`

### Testes, leitores e entrega [nao verificado]

- Os dois casos novos ficam vermelhos na BASE, pela expressão antiga do x_5. As conferências anteriores permanecem. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- ESTADO e robô continuam lendo o contador único, com a conta histórica agrupada por PK. `bin/recusa_estado.py:52` `app/api/views_mensageria.py:1886-1889` `app/core/recusa_critica.py:125-127`
- Mensagem do commit verdadeira quanto ao login, agrupamento, telas, motivo da recusa e preservação das linhas antigas. Falsa quanto à cobertura integral do CPF. `app/core/recusa_critica.py:78-127` `app/core/respostas.py:165-206`
- Caso de origem coberto pelo teste. Execução [nao verificado]. `app/core/tests/test_contrato_recusa_critica.py:250-264`
- Pelo x_4, produto **7/15**, testes **50/50**. Pelo x_5, produto **2/2**, testes **3/8**. HEAD e numstat independentes [nao verificado], pois a cópia não dispõe de metadados Git. [nao verificado]

### Fila

1. Telefone corrido de onze dígitos pode ser mascarado. `app/core/recusa_critica.py:86`
2. REGEN grava o login do autor no mesmo arquivo. `app/ponto/portas/regen_exportada.py:332-334`
3. Upload de ausência registra o tipo cru antes da validação. `app/api/views.py:1801-1804` `app/ponto/views.py:2718-2723`
4. Regularização ainda possui recusa fora do envelope. `app/colaboradores/views.py:3324-3325`

## 02/01 02:34 · sessao 8e789b0137b9 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_fila_validar_lote.py:464

**Volta 1 entregue na cópia, dentro do teto.** Os sete arquivos alterados passaram pela análise sintática AST e pelo `git diff --check`. RED, mutantes e suíte aguardam certificação pela sessão [nao verificado]. [nao verificado]

### Decisões implementadas

| Decisão | Implementação |
|---|---|
| R-1 | Uma consulta a `fila_validar_classificada`. `app/api/views_mensageria.py:556` |
| R-2 | Ordenação de apresentação preservada, com detalhes legados e contagens canônicas. `app/api/views_mensageria.py:557-561` |
| R-3 | Bloco `lote` produzido pelo próprio juiz. `app/chamados/services/validacao.py:1614-1617` |
| R-4 | Os detalhes adicionais são condicionados ao pedido da API. `app/chamados/services/validacao.py:1584-1599` |
| R-5 | Opções avaliadas pela guarda da resposta, usando ID ou valor normalizado. `app/api/views.py:2520-2531` |
| R-6 | Cinco testes, cada um com opção aceita e recusada. `app/api/tests/test_hx_api_chamado_vivo.py:81-97` |
| R-7 | Pendência `codigo_folha` pelo juiz cadastral, com ordenação e corte de 20. `app/api/views_mensageria.py:1284-1293` |
| R-8 | Zero juízes novos. Autoridades reutilizadas nos três arquivos de produto acima. |

### Contrato do lote

Exemplo ilustrativo do JSON produzido em `app/chamados/services/validacao.py:1614-1617`.

```json
{
  "lote": {
    "refs": [1, 2],
    "elegiveis": 2,
    "chamados": 1,
    "rotulo": "2 perguntas em 1 chamado",
    "lote_parcial": false,
    "na_fila": "4 perguntas em 2 chamados",
    "rotulos_fora": {
      "b_conversa": "1 pergunta em 1 chamado",
      "d_sem_dado": "1 pergunta em 1 chamado"
    },
    "sem_classificacao": 1
  }
}
```

### Oito defeitos a plantar

| Mutante | Teste que deve pegá-lo | [nao verificado]
|---|---|
| Selecionar as 200 referências pela ordem de apresentação. | `test_fila_validar_lote.py:464` |
| Contar todas as 201 elegíveis antes do corte. | `test_fila_validar_lote.py:464` |
| Reintroduzir o classificador geral na API. | `test_api_mensageria_validar.py:102` |
| Filtrar OUTRO_MOTIVO somente em dicionário. | `test_hx_api_chamado_vivo.py:85` |
| Julgar posto e escala pelo valor em lugar do ID. | `test_hx_api_chamado_vivo.py:88,92` |
| Devolver todas as opções de escolha. | `test_hx_api_chamado_vivo.py:81` |
| Devolver todas as opções de data e hora. | `test_hx_api_chamado_vivo.py:96` |
| Considerar código vazio somente quando nulo ou `""`. | `test_api_mensageria_pend_cadastro.py:94` |

Na fixture das 200 respostas de hora, a leitura do código indica redução de 400 para 200 chamadas ao delta. Os controles adicionais verificam a preservação dos detalhes legados. Medição executada [nao verificado]. `app/api/tests/test_api_mensageria_validar.py:102-117`.

### Teto

Contagem pelo `git diff --numstat HEAD`.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/chamados/services/validacao.py` | 11 |
| `app/api/views_mensageria.py` | 10 |
| `app/api/views.py` | 7 |
| **Produto** | **28/28** |
| `app/chamados/tests/test_fila_validar_lote.py` | 7 |
| `app/api/tests/test_api_mensageria_validar.py` | 19 |
| `app/api/tests/test_hx_api_chamado_vivo.py` | 26 |
| `app/api/tests/test_api_mensageria_pend_cadastro.py` | 10 |
| **Testes** | **62/62** | [nao verificado]

### AVISO AO RONALD

O caso de origem está contemplado pelo teste das 201 perguntas, exigindo as mesmas 200 referências e o mesmo rótulo da Central. `app/chamados/tests/test_fila_validar_lote.py:464-503`.

Pelos dados fornecidos, AP20 apresentou zero diferenças em 267 e 279 comparações. AP28 apresentou zero diferenças em dois casos. Fonte informada no dossiê, `x_2_lista_3112.md:35,38`; conferência independente [nao verificado].

Uma atualização do dossiê já consta nesta BASE. O passivo de recálculo da pirâmide está vazio. `app/core/juizes.py:2125`.

A integração das ferramentas do robô permanece a cargo da sessão. `mensageria/nucleo/ferramentas.py:176,1526`.

**PERGUNTAS DE LEI: 0**

## 02/01 02:32 · sessao 55df6c6d7c73 · PORTA-SEM-LOGIN · censo · origem=Code

RESUMO: achado relatado | 2 sem exigência, 2 que redesenham na recusa [nao verificado] | proximo: correção e testes de autorização | onde: app/ferias/views.py:415,467 [nao verificado]

O anexo aponta uma falha de controle de acesso em duas views. A confirmação pelo código permanece pendente. [nao verificado]

A correção deve garantir autenticação, preservar as regras de autorização existentes e devolver uma recusa sem dados pessoais.

Os testes devem verificar: [nao verificado]

- Recusa de usuário anônimo.
- Recusa sem dados pessoais para usuário sem direito.
- Preservação do acesso autorizado.

O censo integral, as contagens e a estimativa de linhas permanecem [nao verificado].

PERGUNTAS DE LEI: 0

## 02/01 02:30 · sessao 5276f401d66f · PORTA-SEM-LOGIN · censo · origem=Code

RESUMO: suspeita de exposição de dados na recusa [nao verificado] | proximo: revisar controles de acesso no código | onde: app/ferias/views.py:415,467

O laudo fornecido aponta três funções para revisão.

- `corrigir_concluida_admin` — app/ferias/views.py:415.
- `editar_datas_admin` — app/ferias/views.py:467.
- `cancelar_agendamento_admin` — app/ferias/views.py:378.

O conserto proposto é exigir autenticação e aplicar a autorização existente antes de carregar dados pessoais, mantendo a resposta de recusa sem informações do colaborador.

O censo completo, os quantitativos e a confirmação dos testes permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: [nao verificado]

## 02/01 02:30 · sessao 905d8ba4c36f · REGISTRO-DE-RECUSA-SEM-CPF · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suíte | onde: app/core/recusa_critica.py:86

Alterações entregues na cópia.

- **V-1 e V-2:** expressão única com separadores opcionais e comentário atualizado. `app/core/recusa_critica.py:85-86`.
- **V-3:** onze dígitos isolados continuam mascarados. `app/core/recusa_critica.py:86`.
- **V-4:** formatos novos e identificadores intactos incluídos na tabela. `app/core/tests/test_contrato_recusa_critica.py:270-277`.

**RED e mutante:** restaurar a expressão da BASE na linha 86. Os dois subcasos novos deverão falhar na comparação integral do registro, pela exposição dos CPFs. `app/core/tests/test_contrato_recusa_critica.py:275-284`. Execução [nao verificado].

**Teto conferido por numstat:**

- Produto: **2/2**.
- Testes: **4/8**. [nao verificado]

Diff restrito aos dois arquivos autorizados. `git diff --check HEAD` passou. [nao verificado]

## 02/01 02:28 · sessao 0ad258795812 · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a máscara e o 403 de chamados | onde: app/core/recusa_critica.py:86

A cópia contém a máscara do x_3. A conferência independente do HEAD ficou [nao verificado], pois a cópia não possui metadados Git.

### Decisões

- C-1 — Cumprida. O usuário fornece somente PK ou `-`. `app/core/recusa_critica.py:78`
- C-2 — Parcial. A máscara é única e cobre a linha inteira, mas tem lacunas e pode destruir identificadores. `app/core/recusa_critica.py:80-87`
- C-3 — Cumprida. Conta antiga e nova agrupadas pelo PK. `app/core/recusa_critica.py:125-127`
- C-4 — Descumprida. O `colab` cru admite formatos que escapam da máscara. `app/chamados/views.py:111`
- C-5 — Cumprida. Nome comum preservado e mensagem da tela independente da máscara. `app/core/respostas.py:200-206`
- C-6 — Cumprida. Campos, ordem e leitura histórica preservados. `app/core/recusa_critica.py:46-49,80-95`

### Escritores e bloqueios

- **B1. Chamados.** O 403 registra o valor antes da validação. CPF com espaços ou somente traço permanece reconhecível no registro. `app/chamados/views.py:109-114`
- **B2. Envelopes.** Ambos recebem motivo textual. Resolver dia reproduz data inválida recebida, e admissão reproduz CEP inválido. Esses caminhos também deixam passar CPF nos formatos acima. `app/core/respostas.py:165,200` `app/ponto/views.py:3633` `app/colaboradores/views.py:1415-1419` `app/core/identifiers.py:113`
- A admissão normaliza o CPF repetido para onze dígitos, cobertos pela máscara. Exceções podem trazer outros formatos. `app/colaboradores/views.py:1382,1439,1494`
- Gaveta do posto registra lista de PKs, nome e posto. Texto dos nomes também passa pela máscara. `app/colaboradores/views.py:787-795`
- Exportação registra ator por PK, data, empresa, competência, UUID e motivo textual. CPF em exceção fica sujeito à mesma lacuna. `app/folha/porta_export.py:1089-1101,1114`
- Nos envelopes, `colab` normalmente é PK, `dia` é data, `tipo` é classificação e `objeto` vem dos argumentos da rota. `porta` vem do nome da rota, com caminho como alternativa. `app/core/respostas.py:163-166,198-201` `app/core/recusa_critica.py:58-67` `app/ponto/views.py:3656`

### Máscara, conferência mental

- Com pontos e traço, corrido isolado, ao fim da frase, entre parênteses, na URL, em `objeto`, junto a `_` e seguido de dois-pontos sem número adjacente, mascara. `app/core/recusa_critica.py:86`
- Com espaços, somente traço ou corrido junto a letras, pode escapar. `app/core/recusa_critica.py:54-55,86`
- Datas, horas, UUID, referências curtas de chamados e identificadores numéricos ligados por traços são preservados. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-281`
- **B3.** Uma lista de PKs perde qualquer elemento de onze dígitos isolado por vírgulas. O cadastro admite PKs `BigAutoField`. Isso contraria a preservação das listas em C-2. Ocorrência real [nao verificado]. `app/colaboradores/migrations/0001_initial.py:68` `app/colaboradores/views.py:794` `app/core/recusa_critica.py:86`

### Leitores

- ESTADO, `linha`, `linha_porta_export`, `resolver_dia_recusado` e a porta do robô aceitam o novo agrupamento. Nenhuma dependência do sufixo encontrada nesses consumidores. `bin/recusa_estado.py:45,52-54,68-77` `app/core/recusa_critica.py:130-142` `app/api/views_mensageria.py:1886-1889`
- O robô repassa o dicionário. A busca em `bin/` e `mensageria/` encontrou o gerador do ESTADO como consumidor adicional. `mensageria/nucleo/ferramentas.py:1907-1920` `bin/gerar_estado.py:245-256`

### Testes e entrega [nao verificado]

- Login e admissão repetida ficam vermelhos na BASE pelo motivo correto. O CPF fictício de zeros é expressamente aceito pelo validador. `app/core/tests/test_contrato_recusa_critica.py:250-264` `app/colaboradores/models.py:9-23`
- Os dois subcasos da máscara ficam vermelhos na BASE. A ausência de conta já funcionava e sua conferência protege contra regressão. Faltam os formatos que escapam. `app/core/tests/test_contrato_recusa_critica.py:269-281`
- Agrupamento histórico fica vermelho na BASE, tanto na API quanto no selo do ESTADO. `app/core/tests/test_contrato_recusa_critica.py:293-307` `bin/tests/test_recusa_estado.sh:108-116,228-233`
- As cinco expectativas externas mantêm suas demais conferências. `app/colaboradores/tests/test_gaveta_do_posto.py:278-280` `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558-1559` `app/ponto/tests/test_aviso_abono_portas_f2.py:162-164` `app/folha/tests/test_porta_sem_beco.py:117-120` `app/folha/tests/test_he_retem_so_o_colab.py:327-330`
- Pelo patch fornecido, produto **7/15** e testes **50/50**. Numstat independente, suíte e mutantes executados [nao verificado]. [nao verificado]

### Fila

1. Telefone de onze dígitos e referências numéricas longas podem ser mascarados indevidamente. `app/core/recusa_critica.py:86`
2. `REGEN-EM-EXPORTADA` grava o username do autor no mesmo arquivo. `app/ponto/portas/regen_exportada.py:332-334` `app/config/settings/saas.py:181`
3. Registro de ausência grava tipo recebido antes da validação, podendo conter CPF. `app/api/views.py:1742,1801-1804` `app/ponto/views.py:2691,2718-2723`
4. A afirmação de que toda ação recusada gera registro é excessiva. Regularização ainda tem 403 direto. `app/colaboradores/views.py:3324-3325`
5. Dois trechos literais dos mutantes descritos no x_4 correspondem à máscara anterior. `app/core/recusa_critica.py:86`

**Mensagem do commit:** verdadeira quanto ao agrupamento, à origem única, à preservação das telas, às regras de negócio e às linhas antigas. Falsa quanto à cobertura de qualquer CPF e à universalidade do registro. O caso de origem tem testemunha adequada no código, mas sua execução e a situação da produção após a cura estão [nao verificado]. `app/core/recusa_critica.py:78-88,98-139` `app/core/respostas.py:165-206` `app/core/tests/test_contrato_recusa_critica.py:250-264`

_3378 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
