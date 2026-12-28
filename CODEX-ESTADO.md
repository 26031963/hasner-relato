# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 05:35** · publicado em **28/12/2026 05:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 05:35 · sessao 4b2efe361131 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 185 de 340, teste 340 de 340 | proximo: Code ajustar dublês fora da lista e executar RED-CERTO | onde: app/ponto/services/espelho.py:153

Diff entregue na cópia, sem commit. Conferidos o HEAD, a sintaxe de 15 arquivos Python, `git diff --check` e a ausência de `__pycache__`. [nao verificado]

[Relatório completo r.md](/tmp/tmp.mIbJWCupQ5/r.md)

## Decisões

| Decisão | Construção |
|---|---|
| F2-9 | Consulta em lote e transporte do mapa aos produtores. `app/ponto/services/espelho.py:153`, `app/relatorios/furos.py:147` |
| F2-10 | Número lavrado preservado, inclusive zero, com marca textual comum. Dia sem lavratura apresenta o cálculo com seu rótulo. `app/ponto/services/espelho.py:178` |
| F2-11 | Total marcado pela competência efetivamente contada. `app/relatorios/cartao_pela_celula.py:404`, `app/ponto/services/espelho.py:1446` |
| F2-12 | Marca no PDF, cartão e página servida ao app. `app/relatorios/pdf_espelho.py:299`, `app/templates/ponto/espelho.html:40` |
| F2-13 | Marca na posição, no saldo da rescisão e na ficha. `app/folha/services/rescisao.py:98`, `app/colaboradores/services/ficha.py:212` |

## RED e mutantes

Provas escritas. Execução e morte dos mutantes **[nao verificado]**.

| Prova | Defeito literal a plantar |
|---|---|
| Dia lavrado antigo. `app/ponto/tests/test_espelho_conta_pendente.py:54` | `round(pago, 2)` → `horas_do_dia(None, periodos)[0]` |
| Zero lavrado. Mesmo arquivo:65 | `if linha is None:` → `if linha is None or not pago_do_dia(linha):` |
| Dia sem lavratura. Mesmo arquivo:74 | `horas, _ = horas_do_dia(linha, periodos)` → `horas = 0`. Retirar isoladamente `'mostrar_sem_apuracao': True`. |
| Duas competências. Mesmo arquivo:86 | `competencias_do_intervalo(inicio, fim, colaborador.empresa)` → `[(inicio.month, inicio.year)]`. Retirar isoladamente `resumo.update(marca_da_conta())`. |
| Espelho, cartão e PDF antes e depois do consumo. `app/relatorios/tests/test_cartao_conta_pendente.py:18` | `pendente = (colab.pk, mes, ano) in contas` → `pendente = False`. Retirar isoladamente as marcas do cabeçalho, da coluna diária e do total do PDF. Retirar `pago_txt = '0h'`. |
| Calendário, gaveta e furos. `app/colaboradores/tests/test_calendario_conta_pendente.py:15` | Retirar `**conta_do_dia(...)` ou `contas=contas` em furos. Retirar isoladamente `{{ dia.marca_conta }}` da grade. |
| Página do app e JSON nativo. `app/api/tests/test_conta_pendente_webview.py:11` | Retirar isoladamente as marcas do dia e do total. Substituir o retorno nativo por `return Response({'erro': 'Atualize o app'}, status=426)`. |
| Caso de origem. `app/ponto/tests/test_espelho_conta_pendente.py:122` | `contas=contas` → `contas={}` na chamada de `montar_dias`. |
| Rescisão e ficha. `app/relatorios/tests/test_cartao_conta_pendente.py:50` | Retirar a projeção de `marca_da_conta()` do saldo e `horas['conta_chegando'] = r['conta_chegando']` da ficha. |
| Custo com 1 e 300 pessoas. `app/ponto/tests/test_espelho_conta_pendente.py:97`, `app/colaboradores/tests/test_calendario_conta_pendente.py:33` | Substituir `conta_pendente(pessoas=pessoas, ...)` por consultas individuais dentro de um laço. |

## Testes vizinhos [nao verificado]

Extensões pelo aval TARDE-TRES-ITENS-2612-1415 (`app/docs/CORTES.md:2246`).

- O48 ganha o ramo pendente, preservando a leitura online sem pendência. `app/relatorios/tests/test_o48_passo3_cartao_le_online.py:122`
- Calendário conserva a identidade da linha lavrada. `app/colaboradores/tests/test_calendario_le_dia_pago.py:180`
- S3 confere a marca no total lavrado. `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:215`
- App confere a marca na página servida e a compatibilidade do JSON. `app/api/tests/test_espelho_app_fonte_e_geometria.py:91`

## Achados fora da lista autorizada

Dublês que precisam receber a nova carga financeira ou o argumento `contas`:

- `app/relatorios/tests/test_ramo2_c15_pdf.py:34`
- `app/relatorios/tests/test_lavratura_parcial.py:21`
- `app/ponto/tests/test_ramo2_heranca_vao.py:714`
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:511`
- `app/chamados/tests/e3_lu3_apoio.py:31`

Impacto efetivo na suíte **[nao verificado]**. [nao verificado]

## O que o lote 3 recebe

Mapa por pessoa e competência, incluindo obrigações recuperáveis e esgotadas, e componente textual compartilhado. `app/ponto/services/conta_pendente.py:4`, `app/ponto/services/espelho.py:145`

## Pendências de certificação

RED-CERTO, mutantes, suíte, igualdade OFF, medidas de consultas, consumo financeiro e leitura final **[nao verificado]**. O custo adicional da medição também requer reconferência. `app/folha/porta_export.py:560`

**LEI-AKITA** — origem=`app/ponto/services/espelho.py:178`, testemunha=`conta_pendente` e número gravado, RED=os do lote 2, quem-mais-le=cartão, PDF, calendário, furos, app e rescisão, juízes novos=0, padrão=Single Source of Truth.

## 28/12 05:32 · sessao 3785919bf7f2 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: achado | produto 90 de 90, teste 150 de 150 | proximo: Code confere REDs, mutantes e sonda | onde: app/folha/retrato_folha.py:1643

**Decisões construídas**

- D-1 — Carga restrita a pessoa, dia e geradora. A carga direta continua completa. `app/escala/alimentacao.py:54-83`.
- D-2 — A escolha continua em `vinculo_do_dia`, incluindo a alimentação das geradoras pelo `mais=`. `app/escala/alimentacao.py:248,376-379`.
- D-3 — Frescor em duas consultas para todo o universo, preservando ordem e rótulos. `app/folha/retrato_folha.py:1643-1674`.
- D-4 — Corte adicional dos campos e junções dos vínculos na abertura por motivos. O clique individual continua recebendo o vínculo completo. `app/folha/views_gestao.py:216,320`, `app/escala/alimentacao.py:155-158`.

**Consultas**

Pelo anexo x_2, saem 14 consultas do frescor (16 → 2). A redução prevista para dezembro é empresa 2 de 37 → 23 e Todas de 36 → 22. `app/folha/retrato_folha.py:1652-1657`. [nao verificado]

**RED-CERTO**

| RED | BASE prevista | Teste | [nao verificado]
|---|---|---|
| 4.1 | Cai, 5 contra 17 consultas | `app/folha/tests/test_frescor_do_retrato.py:165` |
| 4.2 | Passa | `app/folha/tests/test_frescor_do_retrato.py:183` |
| 4.3 | Cai pela presença do DNA no SQL | `app/escala/tests/test_carregadores_contrato.py:146` |
| 4.4 | Passa | `app/escala/tests/test_carregadores_contrato.py:159` |
| 4.5 | Passa, pela leitura estática | `app/folha/tests/test_gestao_situacao.py:220` |

Execução dos REDs [nao verificado].

**Mutantes para o Code aplicar**

- **4.1** — `app/folha/retrato_folha.py:1661-1662`

  Antes:
  ```python
  _lav = _lavras.get((_eid, _m, _an))
  _novo = _fechamentos.get((_eid, _m, _an))
  ```

  Depois:
  ```python
  _r = RetratoFolha.objects.filter(empresa_id=_eid, mes=_m, ano=_an).first()
  _lav = _r.lavrado_em if _r is not None else None
  _novo = FechamentoMensal.objects.filter(
      colaborador__empresa_id=_eid, mes=_m, ano=_an
  ).aggregate(_x=Max('atualizado_em'))['_x']
  ```

- **4.2** — `app/folha/retrato_folha.py:1655-1662`

  Trocar `.values_list('colaborador__empresa_id', 'mes', 'ano')` por `.values_list('mes', 'ano')`, a chave do mapa por `(_m, _an)` e a leitura por `_fechamentos.get((_m, _an))`.

- **4.3** — `app/escala/alimentacao.py:376`

  `_cels = celulas_do_periodo(_ids, _ini, _fim, somente_geradora=True)` → `_cels = celulas_do_periodo(_ids, _ini, _fim)`.

- **4.4** — `app/escala/alimentacao.py:290`

  `ger = getattr(cel, 'escala_geradora_id', None)` → `ger = None`.

- **4.5** — `app/folha/services/gestao_fechamento.py:82`

  `por_id = {f.colaborador_id: f for f in mensais}` → `por_id = {c.pk: f for c in pessoas if (f := mensais.filter(colaborador_id=c.pk).first()) is not None}`.

- **D-4**, guarda adicional em `app/folha/tests/test_gestao_situacao.py:353` — trocar `somente_vigencia=not colunas` por `somente_vigencia=False` em `app/folha/views_gestao.py:321`.

**Guardas existentes**

Os carregadores mantêm os argumentos anteriores. Conferir especialmente os dublês de aridade fixa em `app/ponto/tests/test_juiz_unico_eventos.py:168` e `app/ponto/tests/test_ramo2_heranca_vao.py:585,640`, caso alcancem o novo argumento `somente_geradora`. [nao verificado]

**Entrega e pendências**

Diff de sete arquivos, com 57 inclusões e 33 exclusões de produto e 147 inclusões e três exclusões de testes. Leitura sintática por AST e `git diff --check` passaram. [nao verificado]

Suite, mutantes, igualdade dos números nos dez recortes e metas de 202 ms e 262 ms [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/alimentacao.py:376, testemunha=CelulaDia.escala_geradora por vinculo_do_dia, RED=4.1–4.5, quem-mais-le=app/ponto/services/fechamento_lista.py:83, app/folha/services/ranking_he.py:141, app/folha/fora_da_folha.py:227, juizes novos=0, padrao=Single Source of Truth.

## 28/12 05:22 · sessao eb35b1517a60 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: E | mesma classe: sim | regressao da volta: 2 | ja no ar hoje: 4 | perguntas de lei: 0 | onde: CLAUDE.md:277

**Contagem:** P3 e P4 são regressões em relação à versão anterior à volta. Somente P3 é inédito em relação ao ar. P4 reabre uma falha herdada. `app/templates/core/config/usuarios_ad.html:191`, `app/colaboradores/services/desligamento.py:186-188`.

As comparações foram feitas pelas cópias dos três hashes. A identidade Git delas está [nao verificado].

## 1. Mesma classe? Sim.

- x_2, bloqueio 1: “Escalada em dois passos”. x_4, bloqueios 1 e 2: acesso superusuário mediante credencial anterior à promoção. `app/core/credenciais.py:257-267,298-306`.
- x_2, bloqueio 5: “CPF antigo regravado silenciosamente”. x_4, bloqueios 4 e 5: restauração silenciosa de dados antigos. `app/colaboradores/services/colaborador.py:163-168`.

O gatilho do LAÇO por classe está satisfeito. `CLAUDE.md:223-227`.

## 2. Impacto

| Bloqueio x_4 | Universo e frequência conhecidos |
|---|---|
| 1. Senha própria | 16 comuns com `gerir_usuarios`, 17 comuns ativos potencialmente promovíveis. 20 resets por comuns e uma promoção em 180 dias. Coincidência e exploração [nao verificado]. `x_5_producao_hoje.txt:2,10,15-16` |
| 2. WebView | Mesmo universo. Uma promoção em 180 dias. Quantidade de links emitidos e intercalações [nao verificado]. `x_5_producao_hoje.txt:2,10,15` |
| 3. Ficha errada | 10 superusuários podem promover. Uma promoção em 180 dias. Trocas de ficha durante a resposta [nao verificado]. `x_5_producao_hoje.txt:2,15` |
| 4. Agendamento | Um agendamento vivo. Zero colaboradores diretamente ligados a superusuário. Uma conta da equipe diretamente ligada a colaborador. A identidade do agendamento e sua frequência de substituição [nao verificado]. `x_5_producao_hoje.txt:12-15` |
| 5. Formulário antigo | 16 comuns podem editar postos. Número de editores de cadastro, contas expostas e frequência de alteração do documento [nao verificado]. `x_5_producao_hoje.txt:11-13` |

Colaboradores efetivamente afetados, minutos por competência e dinheiro exportado errado [nao verificado]. A medida disponível não permite dispensar a proteção expressamente exigida pelo corte. `CLAUDE.md:250-253`, `app/docs/CORTES.md:2871`.

## 3. Comparação com o ar

`3935:` identifica a versão no ar. Referências sem prefixo identificam a volta.

| Bloqueio | Hoje | Passos no ar | Passos na volta |
|---|---|---|---|
| 1 | **Pior** | Comum redefine senha de super diretamente. Também pode redefinir senha de comum antes da promoção, que conserva a senha. `3935:app/core/views_usuarios.py:70-89,324-352` | Reset direto recusado. Promoção troca senha. Troca da própria senha iniciada anteriormente sobrescreve a provisória. `app/core/credenciais.py:65-69,257-267,298-306` |
| 2 | **Pior** | Promoção conserva credencial e links. Usuário autenticado emite e consome link com a conta promovida. `3935:app/core/views_usuarios.py:82-83`, `3935:app/api/views.py:2995-3023`, `3935:app/core/views.py:1252-1259` | Promoção invalida links pendentes. Emissão iniciada antes pode terminar depois. Consumo iniciado antes também pode carregar a conta já promovida. `app/core/credenciais.py:266`, `app/api/views.py:2995-3023`, `app/core/views.py:1252-1259` |
| 3 | **Não existe** | Promoção somente recarrega a ficha. `3935:app/templates/core/config/usuarios_ad.html:177-192` | Super promove uma conta, seleciona outra e recebe a primeira senha na segunda ficha, sem identificação do titular. `app/templates/core/config/usuarios_ad.html:112-125,185-192` |
| 4 | **Igual no efeito** | Cadastro antigo restaura agendamento substituído. Cron aceita o histórico anterior e bloqueia a conta. `3935:app/colaboradores/services/colaborador.py:152-161`, `3935:app/colaboradores/services/desligamento.py:160-166,230-231` | Cadastro continua restaurando data e motivo anteriores. Cron reconhece a intenção antiga e efetiva sem conferir o privilégio do autor. `app/colaboradores/services/colaborador.py:163-168`, `app/colaboradores/services/desligamento.py:161-188,233-234` |
| 5 | **Igual** | Formulário aberto com valor A, alteração para B, envio do formulário antigo. A é gravado novamente no cadastro e no login. `3935:app/colaboradores/views.py:1545-1552,1584-1587` | Repete os passos porque A é interpretado como alteração expressa. `app/colaboradores/views.py:1562-1569,1601-1606` |

**O que a chave efetivamente fecha:**

| Poder da conta comum hoje | Porta fechada pela chave |
|---|---|
| Alterar setor de conta, criar, editar ou excluir setor | `3935:app/core/views_usuarios.py:191-206,239-254,356-385` → `app/core/views_usuarios.py:217-227,268-278,388-411` |
| Conceder e retirar direitos | `3935:app/core/views_quadro.py:14-45` → `app/core/views_quadro.py:22-23` |
| Criar conta da equipe | `3935:app/core/views_usuarios.py:262-280,309-316` → `app/core/views_usuarios.py:289-290,335-345` |
| Alterar perfil de colaborador | `3935:app/colaboradores/views.py:1727-1737` → `app/core/credenciais.py:186-197` |
| Editar dados, redefinir senha e bloquear diretamente superusuário | `3935:app/core/credenciais.py:185-204` → `app/core/credenciais.py:65-69,245-253,270-280` |

Nenhum dos cinco demonstra ampliação de autorização direta frente ao ar. P3 cria uma possibilidade nova de entregar senha superusuária à pessoa errada, que passaria a ter acesso indevido. Entrega efetiva [nao verificado]. `app/templates/core/config/usuarios_ad.html:185-192`.

## 4. Julgamento pelo PRINCÍPIO

| Bloqueio | No ar | Na volta |
|---|---|---|
| 1 | Bug herdado | «Entrega obrigatoria [...] nao cumprida». Proteção da senha superusuária incompleta. |
| 2 | Bug herdado | «Entrega obrigatoria [...] nao cumprida». A credencial anterior ainda permite alcançar a conta protegida. |
| 3 | Inexistente | «Regressao criada pela volta». |
| 4 | Corrupção herdada | «Corrompe ou mistura dado em silencio». A volta também reabre a efetivação que a primeira construção recusava. |
| 5 | Corrupção herdada | «Corrompe ou mistura dado em silencio» e «bug provado no caminho da fatia». |

Fundamento dos cinco: `CLAUDE.md:166-171`, `app/docs/CORTES.md:2871,2882`. Nenhum reúne as condições para saldo elegível de ESTRUTURA. `CLAUDE.md:169-173`.

## 5. Decisão E — encerrar

A redução possível por mera retirada de código não fecha o portão.

| Retirada examinada | Consequência |
|---|---|
| Apresentação da senha nova em `app/templates/core/config/usuarios_ad.html:179-195` | Elimina P3, mas deixa a senha provisória sem entrega ao promotor. |
| Troca de senha acrescentada em `app/core/credenciais.py:257-267`, `app/core/views_usuarios.py:99` e `app/core/admin.py:170-174` | Reabre x_2 nº 1, que já existe no ar. P1 e P2 voltam inclusive na sequência simples. |
| Dispensa de autorização do cron em `app/colaboradores/services/desligamento.py:186-188,234` | Reabre x_2 nº 4, interrupção do lote, inexistente no ar. Permanece a restauração silenciosa do agendamento. |
| Proteção acrescentada em `app/colaboradores/services/colaborador.py:163-168` | Reabre x_2 nº 5, existente no ar. P5 continua. |

A cura de x_2 nº 6, ordem das travas administrativas, pode permanecer. `app/core/admin.py:137-191`. Sua permanência não resolve os cinco bloqueios.

**DECIDIDO PELA LEI — CLAUDE.md:277-281, PRINCÍPIO: E | contestavel.**

Teto gasto, entrega obrigatória incompleta e nenhuma redução admissível demonstrada. Perguntas de lei: zero. Outra volta exige novo aval de escopo. `CLAUDE.md:203-207,231-236`.

## 6. As duas opções

- **Encerrar e guardar a cópia.** Zero linhas novas. Continuam abertas as portas atuais de alteração de contas e direitos. `3935:app/core/views_usuarios.py:324-352`.
- **Autorizar mais uma volta.** Estimativa de 50–86 linhas de produto e 105–165 de teste, a confirmar [nao verificado]. Até a prova final, permanece o risco de acesso indevido e restauração de dados antigos. `CLAUDE.md:166-171`. [nao verificado]
- P1: 18–30 + 30–45 linhas. `app/core/credenciais.py:298`, `app/core/views.py:286`, `app/api/views.py:2880`, `app/api/views_core.py:1203`.
- P2: 20–32 + 35–50. `app/api/views.py:2995`, `app/core/views.py:1252`.
- P3: 3–6 + 10–20. `app/templates/core/config/usuarios_ad.html:191`.
- P4: 1–3 + 15–25. `app/colaboradores/services/colaborador.py:163`.
- P5: 8–15 + 15–25. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1562`.
- Provas concentradas em `app/core/tests/test_chave_contas.py:191,323,546,752` e `app/core/tests/test_webview_bridge.py:22`. Contagem efetiva [nao verificado].

## 7. Quatro pontos e miolo

- **Quatro pontos:** nenhuma dependência da chave demonstrada nos respectivos caminhos. Podem construir e pousar independentemente, respeitados os próprios avais e portões. `app/chamados/views.py:458-478`, `app/chamados/services/resolver_caso.py:270-290`, `app/escala/admin.py:20-28`, `app/escala/views_wizard.py:166-178`. Conteúdo efetivo de `refs/rescaldo/escopo-quatro3` [nao verificado].
- **Miolo:** pode construir em cópia expressamente. A chave no ar não é condição literal para seu pouso. Este depende da ordem e da equivalência comprovada dos 33 direitos. Contrato e prova efetiva [nao verificado]. `app/docs/CORTES.md:2872,2879-2882`, `app/docs/PROMPTS.md:3677`.

O setor Campo espera o miolo. A virada espera a competência entregue e o aval específico. `app/docs/CORTES.md:2870,2877-2878`.

## 28/12 05:21 · sessao ea45d196496e · - · - · origem=Ronald (tmux)

- Chave fecha a concessão de direitos, criação e alteração de setores, criação de contas da equipe, alteração de perfil e edição/reset/bloqueio de superusuários. A conta comum pode hoje exercer essas operações pelas portas de `app/core/views_usuarios.py:191-389`, `app/core/views_quadro.py:14-45` e `app/colaboradores/views.py:1727-1737` da base. Na volta, as recusas estão em `app/core/views_usuarios.py:217,268,289,361,388`, `app/core/views_quadro.py:22` e `app/core/credenciais.py:65-69,186-187`.
- Miolo pode construir em cópia expressamente. A letra não estabelece a chave como condição explícita de pouso do miolo, embora exija respeito à ordem e igualdade dos direitos. `app/docs/CORTES.md:2872,2879-2882`; `app/docs/PROMPTS.md:3677`. Campo espera o miolo e a virada espera a competência entregue e autorização. `app/docs/CORTES.md:2870,2877-2878`.
- Os arquivos dos quatro pontos identificados em x_3 são iguais entre a base e a volta, inclusive o juiz de acesso. Não há dependência demonstrada da chave. A autorização específica, o conteúdo da referência e seus portões de pouso permanecem [nao verificado]. `app/chamados/views.py:458-478`, `app/chamados/services/resolver_caso.py:270-290`, `app/escala/admin.py:20-28`, `app/escala/views_wizard.py:166-178`. Dois saldos continuam registrados em `app/docs/BACKLOG.md:882-883`, conforme `app/docs/CORTES.md:2885`.

## 28/12 05:20 · sessao 7dfd03854440 · - · - · origem=Ronald (tmux)

- **#1 — No ar, pior.** A conta comum com `gerir_usuarios` pode redefinir diretamente a senha de uma conta superusuária, editar seus dados e bloquear seu acesso. A promoção conserva a senha conhecida. No ar, `app/core/views_usuarios.py:16-17,70-89,324-352` e `app/core/credenciais.py:185-203`. Na volta, a proteção recusa reset direto, e a promoção troca a senha, mas a troca própria ainda pode sobrescrevê-la depois dessa promoção (`app/core/credenciais.py:65-69,257-267,283-306`). A gravação restrita à senha já existia antes da volta (`8af092ee/app/core/credenciais.py:268`). A intercalação idêntica no ar pode inclusive desfazer a promoção pelo save completo, embora o ataque sequencial já baste (`3935de20b/app/core/credenciais.py:222-223`).
- **#2 — No ar, pior.** A promoção mantém senha e tokens anteriores. A emissão e o consumo do link têm o mesmo código no ar e na volta (`app/api/views.py:2995-3023`, `app/core/views.py:1252-1259`). A volta invalida os links pendentes, mas deixa as duas janelas concorrentes (`app/core/credenciais.py:266`). Conta staff sem vínculo pessoal também pode obter os tokens pelo login desktop da API (`app/api/login_helpers.py:88-99,145-162`, `app/api/views.py:217-257`).
- Ambos bloqueiam pela frase “o bug provado no caminho da fatia e a entrega obrigatoria […] nao cumpridos” (`CLAUDE.md:167-171`). Retirar a rotação de senha reabre x2 #1. Retirar a invalidação do link permite novamente seu uso sequencial. Nenhuma redução resolve esses dois.
- Impacto potencial de 16 comuns contra 17 contas comuns promovíveis, com uma promoção e 20 resets por comuns em 180 dias. No ar, há dez superusuários diretamente alcançáveis pelo reset. Ocorrência e frequência das intercalações [nao verificado]. `x_5_producao_hoje.txt:2,10-15`.
- Estimativa de cura de #1, 18–30 linhas de produto em `core/credenciais.py`, `core/views.py` e nos dois kernels da API, mais 30–45 de teste (`core/tests/test_chave_contas.py:752-772`). #2, 20–32 de produto em `api/views.py` e `core/views.py`, mais 35–50 de teste (`core/tests/test_webview_bridge.py:22-51`). Contagem efetiva e execução [nao verificado].

## 28/12 05:20 · sessao 184a97e1ec04 · - · - · origem=Ronald (tmux)

Dos três bloqueios examinados, dois reproduzem falhas que já existem no ar e um é regressão da volta.

| Bloqueio x_4 | Estado no ar | Efeito da redução |
|---|---|---|
| 3. Senha na ficha errada | Não existe. A promoção anterior apenas recarrega a ficha. `3935:app/templates/core/config/usuarios_ad.html:177-192` | Retirar a apresentação elimina a mistura, mas perde a entrega da senha provisória. Retirar a troca de senha reabre x_2 #1. `app/core/views_usuarios.py:97-105` |
| 4. Agendamento restaurado | Igual. O cadastro grava todos os campos e o cron aceita a intenção anterior. `3935:app/colaboradores/services/colaborador.py:152-161`, `3935:app/colaboradores/services/desligamento.py:160-166,230-231` | Retirar a dispensa da autorização na efetivação reabre x_2 #4, inexistente no ar. `app/colaboradores/services/desligamento.py:186-188,234` |
| 5. Formulário antigo restaura identificador | Igual. O formulário antigo é interpretado como alteração expressa. `3935:app/colaboradores/views.py:1545-1552,1584-1587` | Retirar a proteção da gravação reabre x_2 #5, já existente no ar. `app/colaboradores/services/colaborador.py:163-168` |

Estimativas de cura, ainda [nao verificado]:

- #3: 3–6 linhas de produto e 10–20 de teste. `app/templates/core/config/usuarios_ad.html:191`, `app/core/tests/test_chave_contas.py:191-221`.
- #4: 1–3 linhas de produto e 15–25 de teste. `app/colaboradores/services/colaborador.py:163-168`, `app/core/tests/test_chave_contas.py:323-342`.
- #5: 8–15 linhas de produto e 15–25 de teste. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1562-1606`, `app/core/tests/test_chave_contas.py:546-560`.

**E**, pois a redução não encerra os bloqueios remanescentes. `CLAUDE.md:166-171`.

## 28/12 05:17 · sessao e2a4aa6bfc02 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 3124030f54ebc542abe2501e436014887eda4e72 | proximo: voltar ao Ronald | onde: app/core/credenciais.py:298

## Bloqueios

1. **P1 — Troca da própria senha durante a promoção.** C redefine a senha de T, entra como T e inicia uma troca de senha. S promove T depois da conferência da senha atual e antes da gravação. C prossegue, sobrescreve a provisória e consegue entrar como superusuário. O escritor não relê a credencial sob trava. Mesma classe do bloqueio 1 de x_4. `app/core/views.py:286-299`, `app/core/credenciais.py:298-306`, `app/api/views.py:2880-2915`, `app/api/views_core.py:1203-1238`. RED faltante: intercalar a promoção no RED70 e exigir a sobrevivência da provisória.

2. **P1 — WebView atravessa a promoção.** C autentica a emissão do link como T. S promove T e inutiliza os tokens existentes. C conclui a emissão depois disso e consome o novo link. O bridge autentica com a conta já promovida. Também há janela entre marcar o token consumido e carregar seu usuário. Mesma classe do bloqueio 1 de x_4. `app/api/views.py:2995-3024`, `app/core/credenciais.py:267`, `app/core/views.py:1252-1259`. RED faltante: intercalar a promoção nos dois momentos do bridge real.

3. **P2 — Provisória apresentada na ficha errada.** S confirma a promoção de T, seleciona outra conta enquanto o POST está pendente e recebe a resposta depois de carregar a segunda ficha. A senha de T substitui essa ficha sem identificar T. O reset anterior identifica expressamente o titular. Regressão da volta. `app/templates/core/config/usuarios_ad.html:112-125,185-192,220-228`. RED faltante: variante do navegador da linha 191 com resposta retida e seleção de outra conta.

4. **P3 — Agendamento substituído pode voltar.** C agenda T para D1 e inicia edição ordinária do cadastro. S promove T e substitui o agendamento por D2. C conclui o save antigo, restaurando D1 e seu motivo. O histórico de D1 continua existente e o cron aceita essa intenção antiga, bloqueando T. Mesma classe de corrupção silenciosa do bloqueio 5 de x_4, agravada pela dispensa de ator na efetivação. `app/colaboradores/views.py:1601-1606`, `app/colaboradores/services/colaborador.py:159-168`, `app/colaboradores/services/desligamento.py:161-187,200-209`. RED faltante: variante intercalada do RED22.

5. **P5 — Formulário antigo ainda restaura CPF.** C abre a edição de uma conta comum com CPF A. S altera para B. C envia o formulário antigo depois da alteração. A view carrega B, interpreta A como troca intencional e grava novamente A na pessoa e na conta. O teste atual intercala somente depois da leitura da instância. Mesma classe do bloqueio 5 de x_4. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1492-1496,1561-1569,1601-1606`. RED faltante: GET anterior à alteração e POST posterior, exigindo preservação de B.

## Demais conferências

- **P1:** promoção sequencial troca a senha dentro do atomic. Rebaixamento conserva a senha. Senha anterior, sessão anterior, JWT carimbado e token WebView pendente têm provas sequenciais. `app/core/views_usuarios.py:83-105`, `app/core/tests/test_chave_contas.py:151-189`.
- **Admin:** criação por comum recusada. Promoção de conta existente troca a senha dentro da transação. `app/core/admin.py:117-118,153-174`. Troca obrigatória pelo login nativo [nao verificado].
- **Sigilo:** a provisória fica fora dos valores da trilha e da URL construída. A prova consulta LogAuditoria e LogEntry. Vazamento por infraestrutura, cookies ou logs externos [nao verificado]. `app/core/credenciais.py:112-126,244-268`, `app/core/tests/test_chave_contas.py:187-189`.
- **P2:** promoção, rebaixamento e recusa sequenciais coerentes. Os demais chamadores encontrados são testes. `app/core/views_usuarios.py:84-105`, `app/templates/core/config/usuarios_ad.html:179-195`, `app/core/tests/test_u1_niveis.py:37-56`.
- **P3:** agendar conta já superusuária exige a chave. O POST manual entrega sempre uma proposta. O cron passa `None`. `app/colaboradores/services/desligamento.py:173-175`, `app/colaboradores/views.py:1719-1721`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`.
- **P4:** as quatro portas do Admin e a promoção adquirem Colaborador antes de User. Admissão cria User novo e a gaveta trabalha com LigacaoConta. Nenhum ciclo adicional demonstrado nesses caminhos. `app/core/admin.py:137-191`, `app/core/views_usuarios.py:91-92`, `app/colaboradores/views.py:1419-1449`, `app/colaboradores/services/estrutura.py:370-459`.
- **P5:** os três chamadores de produção de `salvar_inteiro` foram contemplados. A releitura protege a instância antiga e a troca expressa sincroniza o login. `app/colaboradores/views.py:438,1603-1606,1660`, `app/colaboradores/services/colaborador.py:163-168`.
- **P6:** contraprovas de leitura, senha, acesso, CPF intencional, desligamento e reativação comuns presentes. `app/core/tests/test_chave_contas.py:643-699`.
- **P7:** os REDs sequenciais têm motivo de queda no código antigo. O navegador espera condições do DOM e troca o cliente antes de entregar a ficha, sem atraso fixo para acertar a recusa. Execução [nao verificado]. `app/core/tests/test_chave_contas.py:151-221,323-342,481-494,546-560`, `app/core/tests/navegador_com_portas.py:164-171`.

## x_7 e defeito plantado

- **Selo:** passou a aceitar trilha por chamada transitiva no mesmo arquivo. A retirada da trilha de `_gravar_acesso` continua acusando `definir_acesso`. A análise é existencial, sem garantia por ramo. `app/core/tests/test_bug116_credencial_deixa_trilha.py:199-224`.
- **Travas:** o lote agora trava todos os PKs capturados ainda existentes, inclusive conta que deixou de satisfazer o filtro original. A exclusão conserva o filtro e o limite dos PKs. `app/core/admin.py:185-191`, `app/core/credenciais.py:61-62`.
- **Teste sem banco:** a porta simulada recebe a credencial e continua examinando a cascata do desligamento. `app/chamados/tests/test_os6_relogio_memoria.py:225-274`.
- **P8:** retiradas as duas menções a `is_superuser`, a guarda de `senha_de_promocao` ainda relê a conta promovida e recusa o ator comum. Isso alcança também a autopromoção. O atomic externo desfaz a gravação. Retirada também essa última guarda, o RED33 deve cair na comparação do retrato. `app/core/admin.py:153-174`, `app/core/credenciais.py:65-80,248-263`, `app/core/tests/test_chave_contas.py:83-87,437-441`. Falta prova isolada das guardas administrativas.

**Fila:** sete saldos herdados, incluindo a gaveta retirada pelo teto, conforme x_5 e x_6, mais a prova isolada do P8, dono Testes. Persistência dos saldos no registro [nao verificado]. [nao verificado]

Identidade Git, exploração em produção e resultados de execução [nao verificado]. Os bloqueios decorrem das portas de produção identificadas no código, pelo PRINCÍPIO de `CLAUDE.md:166-173`.

## 28/12 05:11 · sessao 1f19d33bb821 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 299 de 480, teste 620 de 620 | proximo: Code ajustar os dublês fora da lista e executar RED-CERTO | onde: app/ponto/services/conta_pendente.py:8

Diff entregue na cópia, sem commit. Análise sintática dos 22 arquivos alterados e `git diff --check` concluídos. Certificação pelo Code **[nao verificado]**. [nao verificado]

## Decisões

| Decisão | Construção |
|---|---|
| F2-1 | Pergunta única em lote, usando os dias da obrigação e o cadastro vigente. `app/ponto/services/conta_pendente.py:8` |
| F2-2 | Obrigações financeiras sem baixa, inclusive excepcionais e esgotadas. Deduplicação por pessoa e competência. `app/ponto/services/conta_pendente.py:33` |
| F2-3 | Juiz registrado com o corte literal autorizado. `app/core/juizes.py:330` |
| F2-4 | Quarta trava antes das saídas antecipadas do classificador. `app/folha/export.py:962` |
| F2-5 | Reconferência da aprovação sob Empresa e Colaborador, com nomes dos pulados. `app/ponto/services/fechamento.py:1658`, `app/ponto/views.py:1397` |
| F2-6 | Tranca consulta toda a empresa dentro da transação, inclusive pessoas sem mensal. `app/ponto/services/fechamento.py:1820` |
| F2-7 | TXT conserva sua montagem, com o número efetivamente carimbado na trilha e a frase condicional na recusa. `app/folha/views.py:249`, `app/folha/views.py:345` |
| F2-8 | Recuperáveis excluídos da cobertura estrutural dos dois laços e do cartão, com contador persistido. Esgotados permanecem medidos. `app/folha/porta_export.py:547`, `app/folha/porta_export.py:710`, `app/folha/porta_export.py:830` |

A coleta de HE necessária ao retrato foi preservada durante a exclusão estrutural, pois esse retrato participa da decisão de entrada no TXT. `app/folha/porta_export.py:555`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:47`

## RED e mutantes

Provas escritas. Motivo efetivo do RED e morte dos mutantes **[nao verificado]**.

| Prova | Defeito literal a plantar |
|---|---|
| Financeiro vivo, morto, baixado e ordinário. `app/ponto/tests/test_conta_pendente.py:34` | Acrescentar `.filter(esgotado=False)` à consulta financeira. |
| Falha dupla, cinco tentativas e exclusão. `app/ponto/tests/test_conta_pendente.py:48` | `batidas = list(...)` → `batidas = []`. Separadamente, `exclusoes = list(...)` → `exclusoes = []`. |
| Deduplicação por competência. `app/ponto/tests/test_conta_pendente.py:64` | `competencia_do_fato(cadastro[cid], dia)` → `(dia.month, dia.year)`. |
| Transferência com desdobramento. `app/ponto/tests/test_conta_pendente.py:73` | Filtrar os pedidos por `pedido_recalculo__empresa_id` original. |
| Aprovação individual, cega e selecionada. `app/ponto/tests/test_aprovacao_conta_pendente.py:58` | `IGNORA_NO_SELECIONADO = ('conta_vazia',)` → `('conta_vazia', 'conta_pendente')`. |
| Travas coexistentes. `app/ponto/tests/test_aprovacao_conta_pendente.py:66` | Mover `'conta_pendente'` para o fim de `ORDEM_TRAVA`. |
| Tranca com obrigação de pessoa sem mensal. `app/ponto/tests/test_aprovacao_conta_pendente.py:76` | Retirar `raise ContaPendente(nomes)`. |
| TXT durante a espera. `app/folha/tests/test_txt_conta_pendente.py:86` | Acrescentar `'conta_pendente'` a `TRAVAS_FORA_DO_CARIMBO_DO_TXT` ou fazê-la alterar `item['status']` para `'fora'`. |
| Guarda sem mensal elegível. `app/folha/tests/test_txt_conta_pendente.py:96` | Retirar `if conta_pendente(...)`, tornando a frase incondicional. |
| Cobertura com recuperável e morto. `app/folha/tests/test_porta_conta_pendente.py:50` | `if estado == RECUPERAVEL` → `if estado == ESGOTADA`. |
| Segundo universo e cartão. `app/folha/tests/test_porta_conta_pendente.py:50`, `:58` | `_com_dado - _vistos - recuperaveis` → `_com_dado - _vistos`. Separadamente, retirar o `continue` do cartão. |
| Persistência do contador. `app/folha/tests/test_porta_conta_pendente.py:67` | `'contas_chegando': r.get('contas_chegando', 0)` → `'contas_chegando': 0`. |
| Custo com 1 e 300 pessoas. `app/ponto/tests/test_conta_pendente.py:81` | Substituir a consulta em lote por consultas dentro de um laço por pessoa. |

## Concorrência e TXT

- **Concorrência:** `TransactionTestCase`, conexões independentes e barreiras com prazo. Foram escritas as intercalações de batida primeiro, obrigação sem pedido primeiro e aprovação primeiro. Mutantes: `pendentes = conta_pendente(...)` → `pendentes = {}`, antecipar a consulta para antes de `travar_entrega` ou deslocar a escrita para fora do `atomic`. `app/ponto/tests/test_aprovacao_conta_pendente.py:127`
- **Dois TXT:** isolamento por rollback integral entre os cliques, confrontando conteúdo, matrícula, rubrica, quantidade, tentativa e carimbo. A prova também consulta a HE nova pela L-097 e exige mudança efetiva de veredito. Mutantes: retirar `transaction.set_rollback(True)`, conferir apenas a fotografia anterior ou omitir a mudança de veredito. `app/folha/tests/test_txt_conta_pendente.py:115`
- **Caso de origem:** col707, 24/12/2026, 07:00:07, competência 01/2027. A fixture sintética foi ampliada com rubrica exportável conhecida e aprovação durante a espera. Valores reais de produção **[nao verificado]**. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199`

Execução PostgreSQL, igualdade efetiva dos TXT e medição das consultas **[nao verificado]**.

## Testes vizinhos [nao verificado]

- Quarta trava e mensagem nominal. `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:125`
- Trava antes da saída antecipada do classificador. `app/folha/tests/test_contrato_export_um_juiz.py:153`
- Carimbo do TXT sem dispensa da pendência. `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:284`
- Quantidade efetivamente aprovada. `app/folha/tests/test_porta_folha.py:44`
- Reconferência sob as duas travas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271`
- Exibição condicional da exclusão medida. `app/folha/tests/test_porta_do_export.py:589`

## Achado fora da lista autorizada

Três fixtures sem banco precisam fornecer a nova resposta do juiz por meio de seus dublês:

- `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:11`
- `app/folha/tests/test_ferias_com_batida.py:116`, compartilhada também por `app/folha/tests/test_retrato_portas_ferias_com_batida.py:81`
- `app/folha/tests/test_raiox_dias_deriva.py:26`

Esses arquivos estão fora da lista desta entrega. O efeito na suíte permanece **[nao verificado]**. [nao verificado]

## O que os lotes 2 e 3 recebem

Mapa por `(colaborador_id, mês, ano)`, com estados `RECUPERAVEL` e `ESGOTADA`, disponível para os leitores financeiros e suas telas. `app/ponto/services/conta_pendente.py:4`

**Pendente de certificação:** RED-CERTO, mutantes, suíte inteira, concorrência, igualdade dos TXT, custos efetivos e opus final **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/conta_pendente.py:8, testemunha=EventoCelula.pedido_recalculo e marca da batida, RED=os do lote 1, quem-mais-le=aprovação, TXT, medida e telas, juizes novos=conta_pendente (CORTES.md:2244), padrao=Single Source of Truth

## 28/12 05:04 · sessao f41ac44dcfd7 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | tempo estimado 15 min [nao verificado] | perguntas de lei: 0 | onde: app/folha/views_retrato.py:164

```python
"""Sonda FOLHA-GESTAO-ETAPA-3. Django carregado. PostgreSQL de ensaio."""
import sys
sys.dont_write_bytecode = True
import logging
import os
import re
from html.parser import HTMLParser
from statistics import median
from time import perf_counter
from urllib.parse import urlencode
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.core.cache import cache
from django.db import connection, transaction
from django.test import RequestFactory, override_settings
from django.urls import resolve, reverse

from colaboradores.mixins import tem_acao
from colaboradores.models import Empresa, PreferenciaUI
from folha.views_gestao import gestao_folha

logging.disable(logging.CRITICAL)
RF = RequestFactory()
ERROS = 0
COLS = "pront folha causa trabalhadas noturnas extras dsr abertos status".split()
ROT = dict(total="Total", ativos="Ativos", desligados="Desligados",
           outros="Afast./férias", aprovados="Aprovados", pendentes="Pendentes",
           turno_aberto="Turno aberto", sem_escala="Sem escala",
           sem_ancora="Sem âncora", sem_calculo="Sem cálculo")
GRUPOS = list(ROT)[4:]


class No:
    def __init__(self, tag="", attrs=()):
        self.tag, self.a, self.c = tag, dict(attrs), []

    def filhos(self, tag=None):
        return [n for n in self.c if isinstance(n, No) and (tag is None or n.tag == tag)]

    def todos(self, tag=None):
        for n in self.filhos():
            if tag is None or n.tag == tag:
                yield n
            yield from n.todos(tag)

    def bruto(self):
        return "".join(n.bruto() if isinstance(n, No) else n for n in self.c)

    def txt(self):
        return " ".join(self.bruto().split())


class HTML(HTMLParser):
    VAZIOS = set("area base br col embed hr img input link meta param source track wbr".split())

    def __init__(self, conteudo):
        super().__init__()
        self.raiz = No()
        self.pilha = [self.raiz]
        self.feed(conteudo)
        self.close()

    def handle_starttag(self, tag, attrs):
        n = No(tag, attrs)
        self.pilha[-1].c.append(n)
        if tag not in self.VAZIOS:
            self.pilha.append(n)

    def handle_startendtag(self, tag, attrs):
        self.pilha[-1].c.append(No(tag, attrs))

    def handle_endtag(self, tag):
        for i in range(len(self.pilha) - 1, 0, -1):
            if self.pilha[i].tag == tag:
                del self.pilha[i:]
                break

    def handle_data(self, data):
        self.pilha[-1].c.append(data)


def url(rota, **q):
    return reverse(rota) + "?" + urlencode(q)


def pedido(view, endereco):
    r = RF.get(endereco)
    r.user = get_user_model().objects.get(pk=USUARIO)
    r.resolver_match = resolve(r.path_info)
    return r


def resposta(view, r):
    resp = view(r)
    if resp.status_code != 200:
        raise RuntimeError("HTTP")
    return resp


def html(view, endereco):
    resp = resposta(view, pedido(view, endereco))
    return HTML(resp.content.decode(resp.charset)).raiz


def linha(tr, antiga):
    td = {n.a["data-col"]: n for n in tr.filhos("td") if "data-col" in n.a}
    c = {k: td[k].txt() for k in COLS if k != "folha"}
    c["_escala"] = td["escala"].txt()
    c["_estado"] = tr.a.get("data-status", "")
    c["status"] = next(n.txt() for n in td["status"].todos("span")
                       if "badge" in n.a.get("class", "").split())
    if antiga:
        p = td["pront"].filhos("span")[0]
        bs = p.filhos("b")
        c["pront"] = bs[0].txt() if bs else p.txt()
        itens = p.filhos()
        depois = itens[itens.index(bs[0]) + 1:] if bs else []
        c["folha"] = " ".join(n.txt() for n in depois + td["pront"].filhos("a")
                              if n.txt())
    else:
        c["folha"] = td["folha"].txt()
    return int(tr.a["data-colab" if antiga else "data-pessoa"]), c


def paginas(view, endereco, antiga=False):
    dados, visitadas, primeira = [], set(), None
    while endereco:
        if endereco in visitadas:
            raise RuntimeError("paginacao_circular")
        visitadas.add(endereco)
        doc = html(view, endereco)
        primeira = doc if primeira is None else primeira
        marca = "data-colab" if antiga else "data-pessoa"
        dados.extend(linha(tr, antiga) for tr in doc.todos("tr") if marca in tr.a)
        if antiga:
            endereco = next((tr.a["hx-get"] for tr in doc.todos("tr")
                             if "offset=" in tr.a.get("hx-get", "")), "")
            if endereco:
                view = fechamento_linhas
        else:
            endereco = next((a.a["href"] for nav in doc.todos("nav")
                             if nav.a.get("aria-label") == "Páginas de pessoas"
                             for a in nav.todos("a") if a.txt() == "Próxima"), "")
    if len(dados) != len(dict(dados)):
        raise RuntimeError("id_repetido")
    return primeira, dict(dados)


def pilulas(doc, antiga=False):
    if antiga:
        bloco = next(n for n in doc.todos("div") if n.a.get("class") == "fc-topo")
    else:
        bloco = next(n for n in doc.todos("div")
                     if any(f.txt() == "Situação" for f in n.filhos("div")))
    out = {}
    for n in bloco.todos("span"):
        if "hx-stat" not in n.a.get("class", "").split() or not n.filhos("b"):
            continue
        b = n.filhos("b")[-1].txt()
        rotulo = n.txt().removesuffix(b).strip()
        out[rotulo] = (int(b.replace(".", "").replace("\xa0", "")),
                       re.search(r"location.href='([^']+)'", n.a.get("onclick", "")))
    return out


def membros(dados, antigo=False):
    from colaboradores.models import Colaborador
    from colaboradores.services.desligamento import esta_desligado
    m = {k: set() for k in ROT}
    m["total"] = set(dados)
    for c in Colaborador.objects.filter(pk__in=dados).only("situacao"):
        m["ativos" if c.situacao == "ativo" else
          "desligados" if esta_desligado(c) else "outros"].add(c.pk)
    for cid, r in dados.items():
        for k, cond in (
            ("aprovados", r["status"] == "Aprovado"),
            ("pendentes", r["status"] == "Pendente" and r["_estado"] != "exportado"),
            ("turno_aberto", int(r["abertos"]) > 0),
            ("sem_escala", r["_escala"] == "A definir"),
            ("sem_calculo", r["status"] == "Sem dados"),
        ):
            if cond:
                m[k].add(cid)
    return m


def comparar(emp, mes):
    q = dict(empresa=emp, mes=mes, ano=2026)
    qold = dict(q, empresa="" if emp == "todas" else emp)
    velho, a = paginas(fechamento_mensal, url("ponto:fechamento", **qold), True)
    novo, b = paginas(gestao_folha, url("folha:gestao_folha", **q, modo="colunas"))
    motivos = html(gestao_folha, url("folha:gestao_folha", **q))
    comuns = a.keys() & b.keys()
    excecao = {i for i in comuns if a[i]["_estado"] == "exportado" and b[i]["status"] == ""}
    print("LINHAS antigo/novo", len(a), len(b), "exclusivos", len(a.keys()-b.keys()), len(b.keys()-a.keys()))
    print("ORDEM", list(a) == list(b), "EXPORTADO excecao", len(excecao), sorted(excecao)[:5])
    for k in COLS:
        dif = [i for i in comuns if a[i][k] != b[i][k] and not (k == "status" and i in excecao)]
        print("COLUNA", k, len(dif), sorted(dif)[:5])
    va, vb = membros(a, True), membros(b)
    pa, pb, pm = pilulas(velho, True), pilulas(novo), pilulas(motivos)
    for k, rot in ROT.items():
        n = len(vb[k])
        if k == "sem_ancora" and emp == "todas":
            print("QUADRO", k, "ausente", rot not in pb and rot not in pm)
            continue
        if k in GRUPOS:
            item = pb.get(rot)
            href = item[1].group(1) if item and item[1] else url(
                "folha:gestao_folha", **q, modo="colunas", situacao=k)
            _, filtradas = paginas(gestao_folha, href)
            n = len(filtradas) if k == "sem_ancora" else n
            print("FILTRO", k, len(filtradas), "ok",
                  set(filtradas) <= b.keys() if k == "sem_ancora" else set(filtradas) == vb[k])
        rotold = {"sem_ancora": "Sem ancora", "sem_calculo": "Sem calculo"}.get(k, rot)
        antigo = pa.get(rotold, (None, None))[0]
        col = pb.get(rot, (None, None))[0]
        mot = pm.get(rot, (None, None))[0]
        esperado = n or None
        print("QUADRO", k, "motivos", mot, "colunas", col, "linhas", n,
              "antigo_visivel", antigo, "antigo_linhas", len(va[k]) if k != "sem_ancora" else None,
              "ok_colunas", col == esperado,
              "ok_motivos", mot == (None if k == "sem_ancora" else esperado))


def peso(emp, mes):
    amostras = []
    for _ in range(3):
        r = pedido(gestao_folha, url("folha:gestao_folha", empresa=emp, mes=mes, ano=2026))
        consultas = []
        def contar(execute, sql, params, many, context):
            consultas.append(1)
            return execute(sql, params, many, context)
        with connection.execute_wrapper(contar):
            t = perf_counter()
            resposta(gestao_folha, r)
            amostras.append((len(consultas), round((perf_counter()-t)*1000, 2)))
    print("PESO", amostras, "MEDIANA consultas/ms", *(median(v) for v in zip(*amostras)))


def rodar(func, recortes):
    global ERROS
    for emp, mes in recortes:
        print(func.__name__, "empresa", emp, "competencia", mes, 2026)
        try:
            with transaction.atomic():
                func(emp, mes)
        except Exception as e:
            ERROS += 1
            print("ERRO", type(e).__name__)


try:
    with override_settings(ALLOWED_HOSTS=["testserver"], CACHES={
        "default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}
    }), patch.object(PreferenciaUI, "set_pref", return_value=None), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cache.set("ia_hasner_estado", "indisponivel", timeout=None)
        USUARIO = next(u.pk for u in get_user_model().objects.filter(is_active=True)
                       .order_by("-is_superuser", "-is_staff", "pk")
                       if tem_acao(u, "ver_folha") and tem_acao(u, "ver_saude_sistema"))
        empresas = list(Empresa.objects.filter(ativa=True).order_by("pk").values_list("pk", flat=True))
        recortes = [(e, m) for m in (12, 11) for e in empresas + ["todas"]]
        rodar(peso, recortes)
        if os.environ.get("SO_PESO") != "1":
            from freezegun import freeze_time
            from django.utils import timezone
            from ponto.views import fechamento_mensal, fechamento_linhas
            with freeze_time(timezone.now()):
                rodar(comparar, recortes)
except Exception as e:
    ERROS += 1
    print("ERRO GERAL", type(e).__name__)
print("FIM ERROS", ERROS)
```

- **Paginação** antiga de 30 linhas, seguida de lotes de 100 pela sentinela HTMX. Nova de 50 linhas. `app/ponto/views.py:1085`, `app/ponto/views.py:1183`, `app/templates/ponto/_fech_lote.html:8`, `app/folha/views_gestao.py:185`.
- **Identidade** antiga `data-colab`, nova `data-pessoa`. `app/templates/ponto/_fech_linha.html:2`, `app/templates/folha/_gestao_colunas.html:10`.
- **Decoradores** atravessados normalmente com usuário autenticado e autorizado. `app/ponto/views.py:1066`, `app/folha/views_gestao.py:32`, `app/folha/views_gestao.py:367`.
- **Gravação evitada** substituindo `PreferenciaUI.set_pref` durante a sonda. Cache exclusivamente em memória e transação PostgreSQL somente leitura. `app/folha/views_retrato.py:164`, `app/colaboradores/models.py:212`, `app/core/context_processors_ia.py:29`, `app/pautas/context_processors.py:33`.
- **Achado de texto** `sem vigencia` versus `sem vigência`, `sem calculo` versus `sem cálculo` e `✓` versus `✓ Entra` contam como diferenças. `app/templates/ponto/_fech_linha.html:9`, `app/templates/ponto/_fech_linha.html:16`, `app/templates/folha/_gestao_pessoa.html:9`, `app/templates/folha/_gestao_colunas.html:28`.
- **Sem âncora** é contado ao abrir colunas, por depender das travas do juiz. `app/folha/services/gestao_fechamento.py:35`, `app/folha/services/gestao_fechamento.py:85`.
- **Pendentes** na tela antiga tem contador agregado oculto. A referência da sonda é a etiqueta individual, com a exceção exportado prevista em x_5. `app/templates/ponto/fechamento.html:167`, `app/templates/ponto/_fech_linha.html:72`.
- **Todas as empresas** tem diferença potencial de universo, pois a nova restringe às empresas visíveis. `app/folha/services/gestao_fechamento.py:60`, `app/ponto/services/fechamento.py:569`.
- Execução, `ast.parse`, resultados, duração efetiva e compatibilidade com `3935de20b` [nao verificado].

## 28/12 04:58 · sessao af9aa216b960 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | linhas mudadas 139 | tempo estimado da rodada inteira 45 min | perguntas de lei: 0 | onde: preparo, chave da empresa, relógio, quitação e projeção final [nao verificado]

```diff
--- a/roteiro.py
+++ b/roteiro.py
@@ -74,18 +74,19 @@
     django.setup()
 
-    from django.conf import settings
     from django.db import connections, transaction
     from django.db.models import Max
     from django.utils import timezone
 
     from colaboradores.models import Colaborador
-    from ponto.models import Batida, FechamentoMensal, DiaPago
+    from colaboradores.services.estrutura import atualizar_empresa
+    from core.models import LogAuditoria
+    from chamados.models import PerguntaDisputa
+    from ponto.models import Batida, FechamentoMensal, DiaPago, DecisaoHE
     from ponto import registro_batida as registro, turnos
     from ponto.services import fechamento
     from escala.models import EventoCelula
     from chamados import reconciliador
 
-    settings.PILHA_MEDIDA_FILA = jeito == "B"
     registro.exigir_banco_de_ensaio("pilha_medida")
 
     erros = Counter()
@@ -101,6 +102,8 @@
     dias_esperados = {}
     mensais_a = defaultdict(list)
     baixas_visiveis = {}
+    quitacoes_visiveis = {}
+    falhas_sem_pedido = set()
     eventos = {}
     cron = Counter()
     bloqueios = Counter()
@@ -201,7 +204,7 @@
             # O consumidor adia alguns eventos e eles ficam na fila, como na producao: passa ate parar de baixar.
             while len(passadas) < 8:
                 n = reconciliador.eventos_pendentes().count()
-                r = reconciliador.consumir_eventos_celula(limite=100, prazo_s=PRAZO_PREPARO)
+                r = reconciliador.consumir_eventos_celula(limite=max(100, n))
                 passadas.append([n, reconciliador.eventos_pendentes().count(), r["adiados"], r["falhas"]])
                 print("PASSADA", *passadas[-1], flush=True)
                 if passadas[-1][1] >= n and not r["falhas"]:
@@ -244,6 +247,12 @@
     lote = lote[:LIMITE] if LIMITE else lote
     n = len(lote)
     exigir(n > 0, "fotografia sem rajada elegivel")
+
+    empresas = {b.colaborador.empresa_id: b.colaborador.empresa for b in lote}
+    for empresa in empresas.values():
+        atualizar_empresa(empresa, batida_recalculo_na_fila=jeito == "B")
+        exigir(registro.batida_recalculo_na_fila(empresa.pk) == (jeito == "B"),
+               "chave nao gravada")
 
     perfil = Counter(
         (int((b.criado_em - ini).total_seconds()),
@@ -283,6 +292,7 @@
     ultimo_evento = EventoCelula.objects.aggregate(
         maior=Max("pk")
     )["maior"] or 0
+    ultimo_log = LogAuditoria.objects.aggregate(maior=Max("pk"))["maior"] or 0
     pendentes_iniciais = reconciliador.eventos_pendentes().count()
 
     # Captura os dias entregues pela porta em ambos os jeitos.
@@ -327,15 +337,27 @@
         if not da_batida:
             return mensal_real(mes, ano, *args, **kwargs)
 
-        sem_dia = kwargs.setdefault("lavras_sem_dia", set())
-        retorno = mensal_real(mes, ano, *args, **kwargs)
-        with mutex:
-            mensais_a[original].append(
-                (mes, ano, bool(retorno) and not sem_dia)
-            )
+        retorno, vetos = mensal_real(
+            mes, ano, *args, retornar_barrados=True, **kwargs)
+        def confirmar():
+            with mutex:
+                mensais_a[original].append(
+                    (mes, ano, bool(retorno) or
+                     "competencia_entregue" in vetos.values(),
+                     timezone.now()))
+        transaction.on_commit(confirmar)
         return retorno
 
     fechamento.recalcular_fechamento_mes = mensal_observado
+
+    def registrar_observado(*args, **kwargs):
+        def capturar(execute, sql, params, many, context):
+            retorno = execute(sql, params, many, context)
+            if sql.lstrip().upper().startswith('INSERT INTO "PONTO_BATIDA"'):
+                transaction.on_commit(lambda: setattr(local, "commit_em", timezone.now())) [nao verificado]
+            return retorno
+        with connections["default"].execute_wrapper(capturar):
+            return registro.registrar_batida(*args, **kwargs)
 
     # N conexões da rajada, uma do cron e uma do observador.
     N = min(n, 80)
@@ -355,6 +377,7 @@
                 try:
                     colab = Colaborador.objects.get(pk=b.colaborador_id)
                     local.original = b.pk
+                    local.commit_em = None [nao verificado]
 
                     inicio = time.monotonic()
                     with mutex:
@@ -364,7 +387,7 @@
                         max_ativos = max(max_ativos, ativos)
 
                     try:
-                        nova, conflito = registro.registrar_batida(
+                        nova, conflito = registrar_observado(
                             colab, b.timestamp, b.tipo, "app",
                             autoridade_humana=False,
                             canal=b.canal,
@@ -393,10 +416,11 @@
                            and not conexao.run_on_commit,
                            "transacao residual")
 
+                    exigir(local.commit_em is not None, "commit nao observado") [nao verificado]
                     resultado.update(
                         pk=nova.pk,
                         cid=nova.colaborador_id,
-                        criado_em=nova.criado_em,
+                        commit_em=local.commit_em, [nao verificado]
                         segundos=fim_porta - inicio,
                         atraso_disparo=max(0, inicio - previsto),
                     )
@@ -435,7 +459,8 @@
 
                 with reconciliador.consumidor_exclusivo() as pegou:
                     if pegou:
-                        r = reconciliador.consumir_eventos_celula()
+                        r = reconciliador.consumir_eventos_celula(
+                            prazo_s=reconciliador.PRAZO_CONSUMO_S)
                         with mutex:
                             cron["disparos"] += 1
                             cron["falhas"] += r["falhas"]
@@ -460,7 +485,7 @@
         # app/escala/models.py:2027-2028
         linhas = list(EventoCelula.objects.filter(
             pk__gt=ultimo_evento,
-            pedido_recalculo__has_key="batida_id",
+            pedido_recalculo__tipo="batida",
         ).values(
             "pk", "colaborador_id", "data",
             "pedido_recalculo", "recalculado_em",
@@ -474,6 +499,17 @@
             eventos[pk] = linha
             if linha["recalculado_em"] is not None:
                 baixas_visiveis.setdefault(pk, agora)
+
+        for pk, acao in LogAuditoria.objects.filter(
+            pk__gt=ultimo_log, modelo="Batida", acao__in=(
+                "quitar_recalculo_batida",
+                "recalculo_batida_falhou",
+                "tentativa_recalculo_batida",
+            ),
+        ).values_list("objeto_id", "acao"):
+            if acao == "quitar_recalculo_batida":
+                quitacoes_visiveis.setdefault(pk, timezone.now())
+            else:
+                falhas_sem_pedido.add(pk)
 
     threads = [
         threading.Thread(target=executar_batidas, daemon=True)
@@ -494,7 +530,7 @@
         pronta.wait(timeout=35)
         verificar_sessoes(db)
 
-        inicio_monotono = time.monotonic() + 1
+        inicio_monotono = time.monotonic() + 61 - (time.time() + 1) % 60
         partida.set()
 
         indice = 0
@@ -533,6 +569,7 @@
     except Exception:
         errar("instrumento")
     finally:
+        janela_fim_em = timezone.now()
         parar.set()
         ate_cron = time.monotonic() + PRAZO_PARADA_CRON
         partida.set()
@@ -601,52 +638,47 @@
         erros["pedido_estranho"] += 1
 
     atrasos = []
-    vetos = Counter()
+    atrasos_visiveis = []
+    sem_carimbo = 0
     censuradas = 0
 
     for r in boas:
         original = r["original"]
         comps = esperadas.get(original, set())
         if jeito == "A":
-            feitas = mensais_a[original]
-            realizadas = {(m, a) for m, a, ok in feitas if ok}
-            if realizadas != comps:
+            feitas = [f for f in mensais_a[original] if f[3] <= janela_fim_em]
+            realizadas = {(m, a) for m, a, ok, t in feitas if ok}
+            if not comps or realizadas != comps:
                 erros["mensal_A_incompleto"] += 1
+                censuradas += 1
+            else:
+                atrasos.append((max(f[3] for f in feitas) - r["commit_em"]).total_seconds()) [nao verificado]
             if len(feitas) != len(comps):
                 erros["mensal_A_repetido_ou_ausente"] += 1
             continue
 
         pedidos = por_batida[r["pk"]]
-        realizados = set()
-        vistos = []
-        for e in pedidos:
-            comp = fechamento.competencia_do_fato(
-                colabs[r["cid"]], e["data"]
-            )
-            realizados.add(comp)
-            resultado = e["pedido_recalculo"].get("resultado_medida")
-            if (e["pk"] in baixas_visiveis and resultado == "lavra"):
-                vistos.append(baixas_visiveis[e["pk"]])
-            elif resultado:
-                vetos[resultado] += 1
-
-        if realizados != comps or len(pedidos) != len(comps):
+        realizados = {
+            (e["pedido_recalculo"]["mes"], e["pedido_recalculo"]["ano"])
+            for e in pedidos
+        }
+        if not realizados <= comps or len(pedidos) != len(realizados):
             erros["cobertura_B"] += 1
 
-        if pedidos and len(vistos) == len(pedidos) and realizados == comps:
-            atrasos.append(
-                (max(vistos) - r["criado_em"]).total_seconds()
-            )
-        else:
+        quitada = quitacoes_visiveis.get(r["pk"])
+        if not comps or quitada is None or any(
+            e["pk"] not in baixas_visiveis for e in pedidos
+        ):
             censuradas += 1
+            continue
+
+        atrasos_visiveis.append((quitada - r["commit_em"]).total_seconds()) [nao verificado]
+        if pedidos:
+            atrasos.append((max(e["recalculado_em"] for e in pedidos)
+                            - r["commit_em"]).total_seconds()) [nao verificado]
+        else:
+            sem_carimbo += 1
 
     if jeito == "B":
         erros["fila_incompleta"] += censuradas
 
@@ -680,6 +712,25 @@
             (cid, mes, ano, sorted(fm, key=str), sorted(dp, key=str))
         )
 
+    perguntas = PerguntaDisputa.objects.filter(
+        colaborador_id__in=colabs
+    ).values_list(
+        "colaborador_id", "data_evento", "motivo", "instancia_marco",
+        "conversa", "batida_origem__timestamp", "batida_origem__tipo",
+        "origem_marco", "tipo_resposta", "opcoes", "pergunta",
+        "resposta_colab", "via_resolucao", "pendencia_admin",
+        "veredito_lavrado", "respondida_em", "validada_em", "materializada_em",
+    )
+    perguntas = [(*r[:-3], *(v is not None for v in r[-3:])) for r in perguntas]
+    decisoes = DecisaoHE.objects.filter(
+        colaborador_id__in=colabs
+    ).values_list(
+        "colaborador_id", "data", "estado", "minutos_na_decisao",
+        "origem", "motivo", "decidida_por_id", "revogada_motivo",
+        "minutos_na_revogacao", "revogada_em",
+    )
+    decisoes = [(*r[:-1], r[-1] is not None) for r in decisoes]
+
     resultado = {
         "universo": n,
         "foto_total": len(foto),
@@ -699,13 +750,21 @@
         "atraso_disparo_s": estatistica(
             [r["atraso_disparo"] for r in boas]
         ),
-        "fila_s": estatistica(atrasos),
+        "conta_s": estatistica(atrasos),
+        "fila_s": estatistica(atrasos if jeito == "B" else []),
+        "conta_visivel_s": estatistica(atrasos_visiveis if jeito == "B" else atrasos),
         "censuradas": censuradas,
-        "vetos": dict(vetos),
+        "contas_para_tras": censuradas,
+        "contas_sem_carimbo_quitadas": sem_carimbo,
+        "carimbos_antes_commit": sum(t < 0 for t in atrasos),
         "competencias": digest(sorted(
             (pk, sorted(comps)) for pk, comps in esperadas.items()
         )),
         "projecao_numerica": digest(projecao),
+        "projecao_perguntas": digest(sorted(perguntas, key=str)),
+        "projecao_he": digest(sorted(decisoes, key=str)),
         "pedidos_financeiros": len(eventos),
+        "pedidos_falharam": sum(e["tentativas"] > 0 for e in eventos.values()),
+        "pedidos_para_tras": sum(e["recalculado_em"] is None for e in eventos.values()),
+        "batidas_falharam_sem_pedido": len(falhas_sem_pedido & novas),
         "pendentes_iniciais": pendentes_iniciais,
         "cron": dict(cron),
         "amostras_bloqueio": dict(bloqueios),
@@ -897,7 +956,7 @@
                     stdout=subprocess.PIPE,
                     stderr=subprocess.PIPE,
                     text=True,
-                    timeout=prazo(PRAZO_PREPARO if preparo else max(310, janela + 100)),
+                    timeout=prazo(PRAZO_PREPARO if preparo else max(370, janela + 160)),
                 )
                 linhas = [
                     linha[len("RESULTADO "):]
@@ -905,8 +964,6 @@
                     for linha in p.stdout.splitlines()
                     if linha.startswith("RESULTADO ")
                 ]
-                if len(linhas) != 1:
-                    print("STDERR " + p.stderr[-1500:], flush=True)
                 exigir(len(linhas) == 1, "runner sem resultado")
                 dado = json.loads(linhas[0])
                 rodada.update(dado)
@@ -931,8 +988,6 @@
             except Exception as exc:
                 erros += 1
                 rodada["falha"] = type(exc).__name__
-                ate = getattr(exc, "stdout", None) or b""
-                rodada["ate_onde"] = (ate if isinstance(ate, str) else ate.decode())[-300:]
             finally:
                 try:
                     remover_runner(nome)
@@ -963,6 +1018,7 @@
 
         for campo in (
             "identidade", "competencias", "projecao_numerica",
+            "projecao_perguntas", "projecao_he",
             "pendentes_iniciais",
         ):
             if len({r[campo] for r in rodadas}) != 1:
```

- Chave `batida_recalculo_na_fila`, gravada pelo cadastro em `ParametroSistema`, lida por `registrar_batida`. A/B usam a mesma cópia. `app/colaboradores/services/estrutura.py:29-38`, `app/ponto/registro_batida.py:171-187`.
- Sem migration na fatia. Os campos necessários existem. `app/core/models.py:251-274`, `app/ponto/models.py:32`, `app/escala/models.py:2150-2154`.
- Obrigação gravada por competência sob o atomic da batida. `app/ponto/registro_batida.py:182-185,314-348`, `app/ponto/portas/celula.py:1763-1791`.
- **Achado:** `recalculado_em` recebe o horário tomado antes da execução do lote. Pode subestimar a espera real. O JSON mantém também a espera até a quitação visível. `app/chamados/reconciliador.py:1716,1824`, `app/ponto/portas/celula.py:1746-1759`.
- Tarefa a cada minuto, prazo de 45 segundos e advisory lock por esquema, isolado por banco. `app/config/crons.py:446`, `app/chamados/reconciliador.py:1545-1576`.
- Perguntas e decisões comparadas por projeções ordenadas, publicadas somente por hash. `app/chamados/models.py:3033-3060,3173-3214`, `app/ponto/models.py:1353-1409`.
- Rodada extra dispensada pelo teste `SeloAppOffTest.test_RED_tres_portas_off_mesmo_percurso`. Confere resposta, consultas, callbacks e mensal. `app/ponto/tests/test_selo_chokepoint_escrita.py:587-631`. Comparação direta com `3935de20b` [nao verificado].
- O instante do commit é aproximado pela confirmação ao cliente. Aplicabilidade do diff, execução, contagem de linhas e duração efetiva [nao verificado]. [nao verificado]

## 28/12 04:58 · sessao c2b634454a02 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 115 de 180, teste 196 de 220 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/views_gestao.py:256

Diff entregue na cópia, sem commit. Verde da conferência estática dos arquivos Python e do `git diff --check`. Certificação funcional [nao verificado]. [nao verificado]

## Decisões

- D-1. Mais integrado ao quadro Atalhos, com os cinco destinos e suas permissões existentes. `app/folha/views_gestao.py:256-294`
- D-2. Quem cobrar recebe a janela explícita da competência da empresa. `app/folha/views_gestao.py:288-290`
- D-3. Folha/Exportação utiliza o formulário vigente após troca HTMX. `app/templates/folha/gestao.html:4-5`
- D-4. Salto de página utiliza endereços canônicos nos dois modos. `app/folha/views_gestao.py:144,199`
- D-5. Janela, rescisão e permissão do espelho consumidas pelas autoridades existentes. `app/folha/views_gestao.py:14-29,224-232`
- HE por motivos utiliza os dias, minutos e endereços publicados na fotografia. `app/folha/views_gestao.py:56-69,119`

## REDs e mutantes

Morte dos mutantes e execução dos REDs na BASE [nao verificado].

| RED | Teste em `app/folha/tests/test_gestao_atalhos.py` | Mutante literal antes → depois |
|---|---|---|
| 3.1 | :36 | `'folha:raiox_export'` → `'folha:retrato_raiox'` |
| 3.2 | :40 | `'folha:exportar'` → `'folha:preview_exportacao'` |
| 3.3 | :47 | `data_ini=ini.isoformat(), data_fim=fim.isoformat()` → `**competencia` |
| 3.4 | :57 | `link('Rubricas', 'folha:lista_rubricas', **empresa)` → `link('Rubricas', 'folha:lista_rubricas')` |
| 3.5 | :61 | `link('Tela anterior', 'ponto:fechamento', **selecao)` → `link('Tela anterior', 'ponto:fechamento', **empresa)` |
| 3.6 | :84 | `{% block menu_folha_form %}gestao-form{% endblock %}` → `{% block menu_folha_form %}retrato-form{% endblock %}` |
| 3.7 | :100 | `{% voltar rotulo='Painel de Gestão' %}` → `{% voltar fallback='folha:index' rotulo='Folha de Pagamento' %}` |
| 3.8 | :109 | `r.colaborador.data_demissao` → `r.colaborador.data_admissao` |
| 3.9 | :122 | `href="{{ dia.href }}"` → `href="{{ dia.href\|cut:'&dia=' }}"`. Mutante da leitura visível `{{ dia.dia_minutos }}` → vazio. |
| 3.10 | :143 | `endereco(pagina=n)` → `rec['url'] + '?' + urlencode({'pagina': n})`. Nos motivos, `link_pagina(n)` → `rota + '?' + urlencode({'pagina': n})`. |
| 3.11 | :168 | `{% if ver_espelho and r.colaborador %}` → `{% if ver_espelho and r.colaborador and abre_pessoa %}` |
| 3.12 | :184 | `r.escala.data_inicio` → `r.colaborador.escalas.first.data_inicio` |
| Permissões de Mais | :76 | `if pode_editar:` → `if True:` nos atalhos de Exportar e Rubricas, individualmente. |

## Comparação x_4

| ID | Leitura | Onde ficou | Testemunha |
|---|---|---|---|
| R75 | Menu com recorte | `app/templates/folha/gestao.html:4-5` | RED 3.6 |
| A02 | Voltar com contexto | `app/templates/folha/gestao.html:10-12` | RED 3.7 |
| A03 | Fallback Painel de Gestão | `app/templates/folha/gestao.html:14` | RED 3.7 |
| A09 | Total clicável | `app/folha/views_gestao.py:243-247` | Bloco 1 |
| A21 | Total do universo | `app/folha/services/gestao_fechamento.py:89` | RED 1.14 |
| A22 | Ativos | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A23 | Desligados | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A24 | Afastados/férias | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A48 | Selo de desligamento | `app/templates/folha/_gestao_colunas.html:19-22` | RED 3.8 |
| A51 | HE com link, dia e minutos | `app/templates/folha/_gestao_pessoa.html:1-4,23` | RED 3.9 |
| A70 | Seletor de página | `app/templates/folha/_gestao_colunas.html:2-8` | RED 3.10 |
| A77 | Ver espelho | `app/templates/folha/_gestao_pessoa.html:19-22` | RED 3.11 |
| A97 | Início da escala de referência | `app/templates/folha/_gestao_colunas.html:38` | RED 3.12 |
| A98 | Menu com recorte após HTMX | `app/templates/folha/gestao.html:5,16-25` | RED 3.6 |
| R39 | LED clicável | `app/templates/folha/_gestao_lista.html:40` | `app/folha/tests/test_gestao_situacao.py:329` |
| A66 | Largura persistente | `app/templates/folha/gestao.html:60` | `app/folha/tests/test_gestao_situacao.py:329` |

## Pendências

REDs na BASE, morte dos mutantes, suíte, navegador em 1920 e 1366, desempenho e igualdade com produção [nao verificado]. [nao verificado]

Compilação dos templates [nao verificado], pois o ambiente local não disponibilizou `django.conf`.

LEI-AKITA: origem `app/folha/views_gestao.py:256`, testemunhas `app/ponto/janelas.py:66` e rotas existentes, REDs em `app/folha/tests/test_gestao_atalhos.py:36-196`, quem-mais-lê Folha, juízes novos 0, padrão Single Source of Truth.

## 28/12 04:56 · sessao d7a890ab284f · - · - · origem=Ronald (tmux)

- A tarefa usa `prazo_s=45` e trava exclusiva por esquema, com isolamento entre bancos. `app/chamados/reconciliador.py:1545-1576`, `app/config/crons.py:446`.
- O preparo deve omitir `prazo_s` para evitar esperar os 2.700 segundos mesmo após drenar a fila. `app/chamados/reconciliador.py:1708-1728`.
- O commit pode ser observado com `transaction.on_commit` registrado após o INSERT da batida. `criado_em` antecede o commit. `app/ponto/models.py:84`, `app/ponto/registro_batida.py:177-187`.
- `recalculado_em` recebe o horário do início do lote. Conservar também a latência até a visibilidade da baixa. `app/chamados/reconciliador.py:1716,1824`, `app/ponto/portas/celula.py:1747-1748`.
- O teste `SeloAppOffTest.test_RED_tres_portas_off_mesmo_percurso` confere resposta, sequência SQL, leitura adicional da chave, callbacks e mensal nas três portas. `app/ponto/tests/test_selo_chokepoint_escrita.py:587-631`. Comparação direta com o commit 3935de20b [nao verificado].

## 28/12 04:55 · sessao 46dd7495da1b · - · - · origem=Ronald (tmux)

- Identidade das perguntas por colaborador, dia, motivo, instância e episódio. Compare também resposta, estado, via de resolução e presença dos carimbos. Normalize o episódio por timestamp/tipo da batida para evitar dependência da sequência de PKs. `app/chamados/models.py:3033-3060,3173-3214,4310-4326`.
- Identidade das decisões de HE por colaborador/dia, estado, minutos decididos, origem e condição de revogação. `app/ponto/models.py:1353-1409`.
- Retorne somente os hashes das projeções ordenadas, incluindo os campos textuais no digest.
- O carimbo `recalculado_em` representa o instante tomado pelo consumidor antes da lavra. A visibilidade pós-commit continua relevante como medida complementar. `app/chamados/reconciliador.py:1714-1718,1796-1824`.

## 28/12 04:52 · sessao 8dcbc3e9c7d6 · BOTAO-PRESO-NO-ENVIANDO · leitura · origem=Code

RESUMO: E | mesma classe: sim | sobra no ar: 3 | perguntas de lei: 0 | onde: CLAUDE.md:166-174

1. **Mesma classe? Sim.** Perda da trava durante um POST por recriação do botão.

   - x_3, bloqueio 2 — “recria o botão habilitado, enquanto o POST original continua”. `app/templates/holerite/_celula_parcial.html:8`
   - x_4, bloqueio 3 — “criando botões habilitados e uma fila independente enquanto o POST anterior continua”. `app/templates/core/_drawer_generico.html:24-40`

2. **Impacto.** Em 120 dias, 6 eventos de envio e 1 de disparo de job, segundo x_5. Podem corresponder ao mesmo envio. `app/holerite/servicos.py:134-141`, `app/holerite/views.py:671-678`

   - Pessoas afetadas e minutos perdidos por competência [nao verificado].
   - Impacto direto sobre o cálculo da folha: zero, pelo alcance da cura. `app/templates/holerite/_celula_lista.html:27-41`
   - Enquadramento abaixo de dez colaboradores [nao verificado]. `CLAUDE.md:263-269`

3. **R1 — Sim, quanto às regressões introduzidas pela fila.** Sem `hx-sync`, emissores distintos disparam pedidos independentes. Desaparece o descarte pela fila compartilhada. Permanece a corrida preexistente pela ordem das respostas. `app/templates/holerite/_drawer_celula.html:16`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`

4. **R2 — Sim.** A regra que devolve opacidade `.75` e cursor `progress` ao Ver mais independe da fila. `app/templates/holerite/_drawer_celula.html:65`, `app/templates/holerite/_celula_lista.html:160-163`

5. **R3 — Os dois defeitos são preexistentes**, considerando a base fornecida em x_1. Identidade Git do commit de produção [nao verificado]. [nao verificado]

   | Percurso | Produção, conforme x_1 | Cura reduzida |
   |---|---|---|
   | Filtro | GET → POST → GET substitui a lista → botão novo habilitado → segundo POST possível. | Mesmo percurso. O formulário conserva o indicador, mas o botão novo está habilitado e mostra repouso. |
   | Reabertura | POST → fechar → reabrir por `fetch` → formulário novo → segundo POST possível. | Mesmo percurso. O indicador pertence ao formulário antigo. |

   Evidências: `app/templates/core/_filtro_universal.html:20-24`, `app/templates/holerite/_celula_parcial.html:8`, `app/templates/core/_drawer_generico.html:13-40,87-94`, `app/templates/holerite/_drawer_celula.html:61-65`.

   Nos estados descritos, a redução não agrava os dois defeitos. A proteção perdida continua sendo a do elemento recriado. Demais estados e execução independente [nao verificado].

6. **R4 — Proteção no servidor.**

   - **Validar e enviar:** exclui holerites já avisados. `app/holerite/servicos.py:92-93,144-157`
   - **Reenviar:** exclui os já lidos e os avisados nas últimas 24 horas. `app/holerite/servicos.py:17,103-108`
   - **Sem proteção:** dois pedidos concorrentes podem carregar o mesmo estado anterior ao carimbo. O push precede a atualização de `avisado_em`. O caminho por job também admite disparos concorrentes. `app/holerite/servicos.py:109-115`, `app/holerite/views.py:553-584,635-649`

   Duplicidade efetiva em produção [nao verificado].

7. **R5 — Bloqueiam a cura reduzida.** A distinção legal é explícita.

   - Bloqueio — “Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia”. `CLAUDE.md:167-168`
   - Saldo — “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo”. `CLAUDE.md:170`
   - Persistindo dúvida — “Duvida bloqueia”. `CLAUDE.md:171`

   Os dois percursos têm produtores nas próprias portas dos botões curados e contrariam a trava exigida pela L5. A ausência de duplicidade medida não demonstra ausência desses produtores. `app/docs/LEIS-UI.md:56-60`, `app/holerite/views.py:605-619,734-747`

8. **DECIDIDO PELA LEI PRINCIPIO + ENTRADA-DE-OBRA (5): E — ENCERRAR | contestavel.** O teto gasto permite redução somente se satisfeitos os bloqueios vigentes. `CLAUDE.md:277-281`

   **Registro de saldo proposto:** BOTAO-PRESO-NO-ENVIANDO — encerrada sem pouso, cópia a guardar. Permanecem o defeito original nos dois botões e os dois percursos de perda da trava. Pendência estrutural de envio concorrente registrada para futura entrada, conforme `CLAUDE.md:283-284` e `app/holerite/servicos.py:92-115`.

## 28/12 04:49 · sessao da84d2271e90 · BOTAO-PRESO-NO-ENVIANDO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | commit 59c21acf111400f44094725402763471e8eb0871 | proximo: devolver ao construtor | onde: app/templates/holerite/_drawer_celula.html:16

**Os dois bloqueios anteriores fecharam.**

- O Ver mais recuperou opacidade `.75` e cursor `progress` durante o GET. `app/templates/holerite/_drawer_celula.html:65`.
- Filtro e envio deixaram de correr simultaneamente na mesma gaveta. `app/templates/holerite/_drawer_celula.html:16`.

**Bloqueios desta leitura**

1. **Envio clicado desaparece silenciosamente.** Regressão criada pela volta, sujeita ao `CLAUDE.md:166-171`.
   - Mudar a praça, clicar em Validar e enviar durante o GET e receber o filtro 200. O botão antigo desaparece, nenhum POST sai e o novo botão aparece em repouso. Vale para Reenviar. `app/templates/holerite/_celula_parcial.html:8`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
   - Se houver outra mudança de filtro antes da resposta, `queue last` também elimina o envio pendente. Antes, o POST era efetivamente disparado. `app/templates/holerite/_drawer_celula.html:16`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
   - RED necessário no caso `a`, exigindo que o primeiro clique tenha desfecho perceptível. O teste atual aceita expressamente zero POSTs e precisa clicar novamente. `app/core/tests/test_smoke_holerite_botao_envio.py:69-83`.

2. **Filtro visível diverge permanentemente da lista.** Regressão com risco de ação sobre público diferente daquele apresentado. `CLAUDE.md:166-171`.
   - Mudar a praça, reter o GET, mudar a faixa de nomes e clicar em Todos. A fila conserva apenas Todos. A primeira resposta substitui essa pílula por OOB, descartando também seu pedido. A faixa permanece alterada enquanto a lista e os contadores refletem o primeiro GET. `app/templates/core/_filtro_campos.html:59-80`, `app/templates/core/_filtro_estados.html:14-23`, `app/templates/holerite/_celula_parcial.html:8-10`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
   - O próximo envio lê os campos atuais e pode alcançar pessoas diferentes das exibidas. Antes, os emissores distintos disparavam seus GETs, sujeitos à corrida de respostas. `app/templates/holerite/_celula_lista.html:30-39`, `app/holerite/views.py:560-581`.
   - RED necessário no percurso de concorrência, conferindo campos, lista, contador e parâmetros do POST após os três gestos. `app/core/tests/test_smoke_holerite_botao_envio.py:46-84`.

3. **Fechar e reabrir a mesma célula contorna a trava.** Bug preexistente no caminho da fatia. `CLAUDE.md:166-171`.
   - Iniciar envio, fechar pelo X, reabrir o quadrinho antes da resposta e clicar novamente. A abertura usa `fetch` e substitui o conteúdo, criando botões habilitados e uma fila independente enquanto o POST anterior continua. `app/templates/core/_drawer_generico.html:13-38`, `app/templates/core/_drawer_generico.html:87-94`, `app/templates/holerite/_quadrinho_celula.html:17`.
   - RED necessário após `pendente('POST', 1)`, fechando, reabrindo e repetindo o clique. Duplicidade efetiva em produção [nao verificado]. `app/core/tests/test_smoke_holerite_botao_envio.py:73-74`.

**Alcance e funcionamento da fila**

- Todos os pedidos HTMX internos herdam a fila, incluindo filtro, links superiores, pílulas, Ver mais e ambos os envios. O alvo próprio do filtro não interfere na herança. `app/templates/holerite/_drawer_celula.html:16-53`, `app/templates/core/_filtro_universal.html:20-24`, `app/templates/holerite/_celula_lista.html:27-39`, `app/templates/holerite/_celula_lista.html:160-163`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- Ficam fora a abertura externa por `fetch`, a navegação para PDFs e a tela de progresso com polling próprio. `app/templates/core/_drawer_generico.html:25-38`, `app/templates/core/_btn_pdf.html:34-45`, `app/templates/holerite/_envio_progresso.html:11-13`.
- No 200 com troca inteira, `Ne()` limpa os dados internos da gaveta antiga, inclusive a fila. A nova nasce limpa. No caso `c`, o segundo envio desaparece e a pessoa recebe somente o resultado do primeiro. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/core/tests/test_smoke_holerite_botao_envio.py:73-77`.
- Esperar mais de 30 segundos é aceitável pela L5 enquanto o envio permanece travado e identificado. O filtro enfileirado fica sem feedback próprio. Acima do corte de 50, há caminho por job. O timeout padrão é zero. Duração efetiva em produção [nao verificado]. `app/docs/LEIS-UI.md:56-60`, `app/holerite/views.py:600-649`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

**Testes** [nao verificado]

- O percurso original permanece inteiro, nas duas cascas. Cairia na base pelo rótulo preso após 500 ou queda de rede. Os casos `a/b/c` detectam ausência de serialização e `d` detecta a regressão visual da volta anterior. `app/core/tests/test_smoke_holerite_botao_envio.py:56-103`, `app/core/tests/test_smoke_holerite_botao_envio.py:133-188`.
- Os casos `a/c` consolidam o descarte silencioso como comportamento esperado, deixando passar o bloqueio 1. `app/core/tests/test_smoke_holerite_botao_envio.py:75-83`, `app/core/tests/test_smoke_holerite_botao_envio.py:171-178`.

**Fila**

- Holerite/serviços — concorrência entre abas ou sessões distintas sobre os mesmos holerites. `app/holerite/servicos.py:92-115`.
- Testes Holerite — conferir repouso após POST 204, timeout, cancelamento e ausência de classe residual. `app/core/tests/test_smoke_holerite_botao_envio.py:83`, `app/core/tests/test_smoke_holerite_botao_envio.py:183-188`.

Identidade Git da cópia, execução dos REDs e resultado independente de r_3 [nao verificado].

## 28/12 04:47 · sessao 5445cfc2f6df · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 300 de 300, teste 369 de 380 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/services/gestao_fechamento.py:100

Bloco 2 entregue na cópia, sem commit. O verde corresponde à conferência estática dos seis arquivos Python alterados e ao `git diff --check`. A certificação dos testes permanece [nao verificado]. [nao verificado]

## Decisões

- **D-1.** Detalhe pelo mensal gravado e pela projeção do bloco 1. O clique nas colunas atualiza somente a linha individual e seu detalhe. `app/folha/services/gestao_fechamento.py:100,132`
- **D-2.** Tranca, guarda e permissão controlam a oferta dos atos pela empresa da pessoa. `app/folha/services/gestao_fechamento.py:123-128`
- **D-3.** POST normal pelas portas existentes, com envelope de retorno validado. `app/templates/folha/_gestao_pessoa.html:52`, `app/ponto/views.py:1461`
- **D-4.** A volta encontra a situação e a página vigentes da pessoa, inclusive após uma recusa. `app/folha/views_gestao.py:137-178`
- **D-5.** Submissão desabilitada enquanto o POST está pendente. `app/templates/folha/gestao.html:122-137`
- **D-6.** Importação das autoridades de leitura no serviço próprio. `app/folha/services/gestao_fechamento.py:4-17`
- **Resposta 3.** A frase acompanha o aviso existente, usando `lavrado_em` do juiz de frescor. `app/folha/views_gestao.py:284-291`

## REDs e mutantes

Os mutantes abaixo ficam descritos para execução pelo Code. Sua morte permanece [nao verificado].

| RED | Teste em `app/folha/tests/test_gestao_atos.py` | Trecho antes → depois |
|---|---|---|
| 2.1 | :74 | `FechamentoMensal.objects.filter(...).order_by().first()` → `fechamento_lido(colab, mes, ano)` |
| 2.2 | :92 | `<span data-causa-evidencia>{{ r.causa.evidencia }}</span>` → vazio |
| 2.3 | :97 | `.order_by('-criado_em')[:10]` → `.order_by('-criado_em')` e, separadamente, `data_turno__range=janela` → `criado_em__range=janela` |
| 2.4 | :117 | `ler_fechamentos(rec, colunas=False)` → `ler_fechamentos(rec, colunas=True)` |
| 2.5 | :138 | `estado['situacao'] = next(...)` → `pass` |
| 2.6 | :157 | `redirect_url=_destino_ato_colaborador(...)` na recusa → `redirect_url=f"/ponto/fechamento/?mes={mes}&ano={ano}&empresa={empresa_id}"` |
| 2.7 | :169 | `_t not in IGNORA_NO_SELECIONADO` → `True` e, separadamente, `_t not in IGNORA_NO_SELECIONADO and _t != 'sem_ancora_12x36'` |
| 2.8 | :186 | `periodo_trancado(empresa_id, mes, ano)` → `periodo_trancado(rec['emp'].pk if rec['emp'] else None, mes, ano)` |
| 2.9 | :198 | `empresas_com_competencia_guardada(mes, ano, empresa_id)` → `empresas_com_competencia_guardada(mes, ano)` |
| 2.10 | :208 | `tem_acao(user, 'editar_folha')` → `tem_acao(user, 'ver_folha')` |
| 2.11 | :217 | `botao.disabled = true` → `botao.disabled = false` |
| 2.12 | :235 | `return caminho + '?' + urlencode(estado)` → `return dict(parse_qsl(contexto_volta(request)))['destino']` |
| 2.13 | :249 | `fechamento_lido(fechamento.colaborador, fechamento.mes, fechamento.ano)` → `fechamento_lido(fechamento.colaborador, int(mes), int(ano))` |
| 2.14 | :261 | `for f in rec['frescor_aviso']` → `for f in ([] if request.GET.get('retorno_ato') == '1' else rec['frescor_aviso'])` |
| 2.16 | :261 | `timezone.localtime(f['lavrado_em'])` → `timezone.localtime(timezone.now())`. Mutante de exibição permanente: `for f in rec['frescor_aviso']` → `for f in rec['frescor_aviso'] or [dict(rotulo_admin='', lavrado_em=rec['atualizado'])]` |

### RED 2.15 — matriz A10

As células T4, T5 e T6 estão identificadas por `subTest`, com prova das ofertas, desabilitação e resultados pelas portas reais. `app/folha/tests/test_gestao_atos.py:283`

| Estado | T4: mutante da etiqueta | T5 e T6: oferta esperada |
|---|---|---|
| S0 | `'Sem dados'` → `'Pendente'` | Ambas ausentes |
| S1 | `'Pendente'` → `'Aprovado'` | Aprovar disponível |
| S2 | `'T. Aberto'` → `'Pendente'` | Aprovar desabilitado |
| S3 | `'Aprovado'` → `'Pendente' if not turnos else 'Aprovado'` | Reabrir disponível |
| S4 | `'Aprovado'` → `'T. Aberto' if turnos else 'Aprovado'` | Reabrir disponível |
| S5 | `''` → `'Pendente' if not turnos else ''` | Aprovar disponível |
| S6 | `''` → `'T. Aberto' if turnos else ''` | Aprovar desabilitado |

Mutantes de oferta e resultado, aplicáveis individualmente às células da matriz:

- Oferta sem mensal: `{% if r.ato %}` → `{% if r.ato or not r.fechamento %}`. `app/templates/folha/_gestao_pessoa.html:46`
- Inversão da oferta: `'reabrir' if mensal.status == 'aprovado' else 'aprovar'` → `'aprovar' if mensal.status == 'aprovado' else 'reabrir'`. `app/folha/services/gestao_fechamento.py:128`
- Desabilitação: `disabled` → vazio. `app/templates/folha/_gestao_pessoa.html:63`
- Resultado da aprovação: `_fech.aprovar(fechamento, por=request.user)` → `pass`. `app/ponto/views.py:1563`
- Resultado da reabertura: `_fech.reabrir(f)` → `pass`. `app/ponto/views.py:1500`

A matriz também percorre os sete estados sob tranca, guarda e ausência da permissão de edição. `app/folha/tests/test_gestao_atos.py:309`

## Duas sessões

O teste prepara duas sessões com a mesma leitura inicial e submete os atos sucessivamente. `app/folha/tests/test_gestao_atos.py:338`

- Segunda reabertura: recusa pelo estado já aberto. `app/ponto/views.py:1495`
- Segunda aprovação: `ValueError` pelo UPDATE condicionado existente. `app/ponto/services/fechamento.py:1671-1686`
- Reaberturas efetivamente simultâneas, ambas lendo aprovado antes da gravação: unicidade da auditoria [nao verificado].

## Encadeamento

O bloco 3 recebe o detalhe compartilhado, os endereços canônicos com pessoa aberta e as colunas com fragmento individual. `app/templates/folha/_gestao_pessoa.html:1`, `app/folha/views_gestao.py:181-209`

O selo SQL foi atualizado para cobrar as leituras individuais autorizadas, mantendo a prova de custo independente da quantidade de pessoas. O leitor visual da tranca foi declarado no selo O44. `app/folha/tests/test_gestao_folha.py:1060-1088`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:403`

**Pendências de verificação:** REDs na BASE, morte dos mutantes, suíte, navegador em 1920 e 1366, custo SQL efetivo e igualdade com produção [nao verificado]. A compilação dos templates também permanece [nao verificado], pois o ambiente local não disponibilizou `django.template`. [nao verificado]

LEI-AKITA: origem=`app/folha/services/gestao_fechamento.py:100`, testemunha=mensal gravado e portas individuais, RED=`app/folha/tests/test_gestao_atos.py:74`, quem-mais-le=Folha, juizes novos=0, padrao=Single Writer Principle.

## 28/12 04:38 · sessao cd1882547eb5 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: entregar os tres lotes ao construtor, na ordem de dependencia | onde: app/ponto/services/fechamento.py:1650

## 1. Conferência da fatia 1

- A cópia contém o produto da fatia 1, inclusive seus testes de concorrência, recuperação e caso de origem. A identificação criptográfica do commit não pôde ser conferida porque a cópia não contém `.git`. Nenhuma suíte foi executada. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198` [nao verificado].

### A pergunta única

| Fonte existente | O que entrega | Referência |
|---|---|---|
| `batidas_sem_pedido_recalculo` | Batidas da fila sem pedido materializado e sem quitação | `app/ponto/registro_batida.py:354-370` |
| `exclusoes_sem_quitacao` | Obrigações sobreviventes à exclusão da batida | `app/ponto/registro_batida.py:373-380` |
| `obrigacoes_sem_pedido_recalculo` | Obrigações recuperáveis pelo consumidor, limitadas e com tentativas disponíveis | `app/ponto/registro_batida.py:383-395` |
| `eventos_pendentes` | Eventos vivos | `app/chamados/reconciliador.py:1580` |
| `filtro_evento_morto` | Eventos que esgotaram tentativas | `app/chamados/reconciliador.py:1586` |
| `contas_paradas` | Obrigações financeiras alarmáveis, materializadas ou excepcionais | `app/chamados/reconciliador.py:1599-1631` |
| `baixar_pedido_recalculo` | Confirmação da quitação financeira | `app/ponto/portas/celula.py:1740` |

**Achado principal:** `obrigacoes_sem_pedido_recalculo` sozinho é insuficiente para `conta_pendente`. Ele exclui os mortos, limita o universo e devolve somente identidades, sem competência. `contas_paradas` também é insuficiente sozinho, pois exclui contas jovens ainda recuperáveis. As fontes primárias necessárias já existem. `app/ponto/registro_batida.py:383-395`, `app/chamados/reconciliador.py:1615-1631`.

O construtor deve compartilhar os predicados financeiros existentes e a determinação dos dias hoje feita pelo consumidor. Assim, a pergunta terá uma única origem e nenhuma regra paralela de apuração. `app/chamados/reconciliador.py:1796-1860`.

A resposta precisa distinguir:

- Pendente recuperável.
- Pendente com tentativas esgotadas.
- Quitado.
- Evento ordinário sem obrigação financeira.

A aprovação e as telas consideram os dois primeiros pendentes. A medição exclui temporariamente somente quem possui obrigação recuperável. Se coexistirem um pedido morto e outro vivo, permanece uma conta recuperável naquela competência. `app/docs/CORTES.md:2244`, `app/chamados/reconciliador.py:1615-1628`.

### Identidade da competência

O consumidor já relê o cadastro atual e determina as competências pelos dias do pedido. Para REGEN anterior, usa a data do evento. Para batida, usa os dias registrados no JSON. A pergunta precisa compartilhar essa resolução, inclusive quando uma troca de corte desdobra a competência original. `app/chamados/reconciliador.py:1807-1818`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:98`.

Para obrigação sem pedido, compartilhar também a união dos dias julgados, dos dias da exclusão e dos dias registrados na trilha da falha. A identidade original permanece disponível para diagnóstico. `app/chamados/reconciliador.py:1830-1860`.

## 2. BRIEF PARA O CONSTRUTOR

### Lote 1 — Juiz, aprovação, TXT e medição

**ARQUIVOS de produção**

- `app/ponto/services/conta_pendente.py` — novo módulo proposto. Origem dos predicados em `app/ponto/registro_batida.py:354-395` e `app/chamados/reconciliador.py:1599-1631`.
- `app/core/juizes.py` — registrar a autoridade `conta_pendente`, ao lado da família financeira. O corte literal está presente na cópia. `app/core/juizes.py:330-339`, `app/docs/CORTES.md:2244`.
- `app/ponto/registro_batida.py`, `app/chamados/reconciliador.py` — compartilhar as fontes de obrigação, tentativas e resolução de competência com recuperação e vigia. `app/ponto/registro_batida.py:354-395`, `app/chamados/reconciliador.py:1830-1860`.
- `app/ponto/services/fechamento.py` — `aprovar`, `aprovar_lote`, coordenação com `trancar_periodo`, reutilizando `_colaborador_do_evento_travado`. `app/ponto/services/fechamento.py:1650-1691`, `app/ponto/services/fechamento.py:1788`, `app/ponto/services/fechamento.py:2475`.
- `app/ponto/views.py` — `ORDEM_TRAVA`, `trava_do_grupo`, `aprovar_fechamento`, `aprovar_colaborador`. `app/ponto/views.py:43-55`, `app/ponto/views.py:1285-1403`, `app/ponto/views.py:1489-1545`.
- `app/folha/export.py` — `classificar_export`, acrescentar `conta_pendente` às travas de aprovação de todos os itens pertinentes. `app/folha/export.py:881-974`.
- `app/folha/views.py` — `gerar_dominio_txt`, recusa sem mensal elegível, quantidade efetivamente carimbada e resultado da aprovação. `app/folha/views.py:248-269`, `app/folha/views.py:294-343`.
- `app/folha/porta_export.py`, `app/templates/folha/_estado_da_porta.html`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py` — `medir`, `lavrar`, `bloco_do_estado` e a testemunha cartão × TXT. `app/folha/porta_export.py:537-551`, `app/folha/porta_export.py:681-804`, `app/folha/porta_export.py:1430-1456`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:48-74`.

**Construção**

1. `conta_pendente` recebe o recorte de pessoas, empresas e competências, responde em lote e informa se há obrigação recuperável ou esgotada. O chamador reutiliza a resposta em seus produtores internos. Compartilhar a identificação de dias e competências com o consumidor existente. `app/chamados/reconciliador.py:1796-1860`.

2. A pergunta financeira termina na baixa financeira, mesmo quando restarem efeitos ordinários do evento. A existência de vários pedidos da mesma pessoa resulta em uma pessoa pendente no contador da competência. `app/chamados/reconciliador.py:1615-1622`, `app/escala/models.py:2142-2151`.

3. Acrescentar a trava antes das saídas antecipadas de `classificar_export`. Ela deve estar presente também quando coexistir com conta vazia, turno aberto, falta de âncora ou retenção ordinária. Nenhuma dispensa do modo selecionado ou do carimbo automático pode dispensá-la. `app/folha/export.py:942-967`, `app/folha/export.py:875`, `app/ponto/views.py:43-55`.

4. No escritor de aprovação, adquirir Empresa e Colaborador na ordem existente, reler as linhas candidatas e perguntar novamente usando o instante da gravação. Devolver os efetivamente aprovados e os pulados ao chamador, preservando os retornos exigidos pelos consumidores atuais. O nome de quem ficou pendente aparece na resposta do clique. `app/ponto/services/fechamento.py:1650-1687`, `app/ponto/services/fechamento.py:2475-2498`, `app/folha/tests/test_porta_folha.py:33-36`.

5. Manter a decisão de trancar dentro da mesma proteção transacional do ato. Uma conta pendente descoberta na reconferência impede a tranca daquela empresa e competência. Considerar também obrigação da pessoa que ainda não tem mensal. `app/ponto/views.py:1390-1399`, `app/ponto/services/fechamento.py:1788-1818`, `app/docs/CORTES.md:2244`.

6. No TXT, conservar o caminho atual de `somente_leitura=True`, a classificação de entrada e a montagem das rubricas pelos mesmos objetos recalculados. Usar a pendência exclusivamente no carimbo e na frase da guarda sem mensal elegível. O contador da trilha de aprovação deve vir da quantidade efetivamente gravada. `app/folha/views.py:248-343`.

7. Na medição, retirar os recuperáveis de ambos os universos antes de incrementar denominadores ou executar testemunhas. O segundo laço e o comando cartão × TXT também devem consumir a exclusão. Persistir a quantidade de pessoas temporariamente excluídas no resultado da medição e mostrá-la no bloco de estado quando positiva. `app/folha/porta_export.py:537-551`, `app/folha/porta_export.py:681-804`, `app/folha/porta_export.py:807-833`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:48-74`.

8. O carimbo e a tentativa continuam regidos pelo estado atual da porta. A chegada de um pedido financeiro, por si, não dispara nova medição nem recusa o TXT. `app/folha/porta_export.py:1377-1417`, `app/docs/CORTES.md:2246`.

**RED e mutantes**

Arquivos novos propostos em cada linha. [nao verificado].

| Dado e ato | Esperado pela regra | Mutante | Teste | [nao verificado]
|---|---|---|---|
| Evento ordinário, financeiro vivo, morto e baixado | Somente financeiro sem baixa permanece pendente | Incluir evento ordinário ou excluir morto | `app/ponto/tests/test_conta_pendente.py` |
| Falha dupla sem pedido, depois cinco falhas e exclusão da batida | Obrigação continua identificável até quitação | Ler apenas `EventoCelula` | Mesmo arquivo |
| Duas obrigações da mesma pessoa e uma de outra competência | Uma pessoa no contador do mês correto | Contar pedidos ou usar mês civil | Mesmo arquivo |
| Troca de empresa ou corte, inclusive desdobramento | Resposta acompanha as competências que o consumidor vai liquidar | Usar apenas empresa/mês original do JSON | Mesmo arquivo |
| Individual, lote cego e selecionado com uma pessoa pendente e uma limpa | Pendente conserva carimbo, resposta diz seu nome, limpa segue | Dispensar trava no modo selecionado | `app/ponto/tests/test_aprovacao_conta_pendente.py` |
| Pendente com conta vazia ou turno aberto | Mensagem identifica conta chegando e conserva as outras travas | Primeira trava esconde pendência | Mesmo arquivo |
| TXT com mensal aberto, pessoa elegível e conta pendente | Rubricas corretas no TXT, carimbo antigo preservado | Retirar pessoa do TXT ou carimbar pelo recálculo lido | `app/folha/tests/test_txt_conta_pendente.py` |
| Empresa sem mensal elegível e com conta chegando | Recusa atual acrescida da frase; após a conta, TXT correto | Aplicar frase indiscriminadamente ou remover guarda | Mesmo arquivo |
| Medição com pessoa limpa, recuperável e morta | Recuperável fora da cobertura; morta volta a ser medida | Medir vivo, excluir morto ou contar excluído como certo | `app/folha/tests/test_porta_conta_pendente.py` |
| Pessoa pendente exclusiva do segundo universo ou cartão × TXT | Também excluída, uma vez por pessoa | Filtrar apenas primeiro laço | Mesmo arquivo |

Referências das regras dos RED acima: `app/docs/CORTES.md:2244`, `app/docs/CORTES.md:2246`, `app/ponto/registro_batida.py:373-395`, `app/chamados/reconciliador.py:1796-1860`, `app/folha/export.py:942-967`, `app/folha/porta_export.py:681-804`.

#### Concorrência real da aprovação

Acrescentar `TransactionTestCase` em `app/ponto/tests/test_aprovacao_conta_pendente.py`, seguindo o precedente das duas conexões da fatia 1. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:20-53`.

- **Conexão A:** consulta de aprovação vê pessoa limpa e para antes da aquisição das travas do escritor.
- **Conexão B:** registra pelo chokepoint real uma batida do app, com chave ligada, e confirma a transação com o pedido durável.
- **Conexão A:** retoma a aprovação real, adquire as travas e refaz a pergunta. Deve pular a pessoa, mostrar seu nome e conservar o carimbo anterior. No lote, aprova as demais e deixa a competência aberta.
- Repetir com ordem inversa. A aprovação que adquiriu as travas primeiro pode terminar antes da nova batida. A batida posterior permanece livre e durável.
- Repetir a primeira ordem para obrigação sem pedido materializado.
- Usar barreiras com prazo, conexões independentes, commits reais e as travas reais. Mutantes: retirar a reconferência, antecipá-la para antes da trava e soltar a trava antes da escrita. [nao verificado]

Fundamento: `app/docs/CORTES.md:2244`, `app/ponto/services/fechamento.py:1650-1687`, `app/ponto/services/fechamento.py:2475-2498`, `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:55-77`.

#### CASO-DE-ORIGEM e prova dos dois TXT

- **CASO-DE-ORIGEM: col707, 24/12/2026, 07:00:07, competência 01/2027 → resposta antes da conta mensal, pedido durável, TXT correto durante a espera e mesmo resultado financeiro após consumo.** A fatia 1 já contém a entrada sintética correspondente, com mensal aberto, dia lavrado e corte 21. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198-249`. A confirmação dos valores individuais reais de produção está [nao verificado].

- Estender esse teste e acrescentar a prova por `app/folha/tests/test_txt_conta_pendente.py`. O caso sintético atual tem zero minutos nas rubricas verificadas e um turno aberto. Para exigir presença física no TXT, preparar também rubrica exportável conhecida pela regra e demonstrar o valor esperado da matrícula. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199-205`, `app/folha/export.py:842-855`.

- Preparar duas bases de teste independentes com os mesmos cadastros, batidas, mensais, TXT vigente e carimbo verde. Na A, gerar o TXT com pedidos pendentes. Na B, consumir completamente os pedidos e posteriormente gerar pela mesma porta. Comparar conteúdo integral, matrícula, rubrica, quantidade e inclusão de pessoas. Conferir a tentativa e o carimbo iniciais e finais. `app/docs/CORTES.md:2246`, `app/folha/porta_export.py:1377-1417`.

**Os três cuidados obrigatórios:**

- Independência das duas execuções, pois o primeiro TXT altera `matriculas_entregues`, que participa do crivo de HE do segundo. Mutante: executar os dois cliques sequencialmente sobre a mesma base. `app/folha/export.py:1121-1129`.
- Caso de HE genuinamente nova antes ou depois do marco, acima do limite aplicável. Conferir os minutos, sua exclusão do pagamento sem decisão e a pendência pela L-097, além da igualdade dos arquivos. Mutante: ambos os TXT concordarem lendo o mesmo retrato antigo. `app/docs/LEIS.md:117`, `app/folha/export.py:1129-1149`.
- Caso com veredito efetivamente diferente após a batida. Assertar os valores anterior e posterior do veredito e o resultado de `_dias_sem_decisao`. Mutante: escolher um caso cujo veredito permaneça igual. `app/folha/export.py:1428-1487`, `app/docs/CORTES.md:2246`.

Empresa sem mensal fica em prova própria, incluindo a variante em que existem mensais, todos fora dos estados elegíveis. `app/folha/views.py:233-249`, `app/docs/CORTES.md:2246`.

Qualquer alteração de linha, inclusão ou exclusão causada pela conta pendente interrompe a obra e volta ao responsável pelo aval. `app/docs/CORTES.md:2246`.

**Testes atuais a estender** [nao verificado]

- `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:107` — o teste dos três crivos ganha cenário com a quarta trava, conforme “Aprovar, um ou em lote, pula a pessoa e diz o nome”. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:252` e `app/folha/tests/test_contrato_export_um_juiz.py:143-218` — acrescentar pendência às travas sem alterar `status` e `motivo` de entrada. Os casos atuais sem obrigação conservam as expectativas. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_porta_folha.py:33-36` e `app/ponto/tests/test_recalculo_apaga_aprovacao.py:234-271` — conservar idempotência, carimbos e comportamento de reabertura, acrescentando reconferência sob trava. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_porta_do_export.py:226-597` — acrescentar exclusão temporária da cobertura sem enfraquecer divergência efetiva, validade do carimbo ou tentativa. `app/docs/CORTES.md:2244`.
- `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198` — completar o CASO-DE-ORIGEM com a geração do TXT durante a espera. `app/docs/CORTES.md:2246`.

**Tamanho estimado:** 380–540 linhas de produção e 450–620 de teste. [nao verificado]. [nao verificado]

---

### Lote 2 — Dia, total, espelho, calendário, PDF, cartão e página do app

**ARQUIVOS de produção**

- `app/ponto/services/espelho.py` — `horas_do_dia`, `montar_dias`, `espelho_do_colab`. `app/ponto/services/espelho.py:122-138`, `app/ponto/services/espelho.py:800-854`, `app/ponto/services/espelho.py:1267`.
- `app/relatorios/cartao_pela_celula.py` — `_ler_folha`, `_totais_do_fechamento`, `folha_manda`. `app/relatorios/cartao_pela_celula.py:54-100`, `app/relatorios/cartao_pela_celula.py:292-386`.
- `app/relatorios/pdf_espelho.py` — `_coletar_dados_espelho`, `_coletar_dados_espelho_mes`, `_build_story`. `app/relatorios/pdf_espelho.py:176`, `app/relatorios/pdf_espelho.py:314`, `app/relatorios/pdf_espelho.py:363`.
- `app/colaboradores/services/calendario.py`, `app/colaboradores/services/drawer.py`, `app/colaboradores/views.py` — `contexto_calendario`, `contexto_drawer`, `calendario_ponto`. `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:871-906`, `app/colaboradores/services/drawer.py:141-142`, `app/colaboradores/views.py:2211`.
- `app/relatorios/furos.py`, `app/ponto/views.py` — consumidores do calendário em `dataset_furos` e do espelho em `espelho_ponto`. `app/relatorios/furos.py:122-184`, `app/ponto/views.py:100-214`, `app/ponto/views.py:3701-3728`.
- `app/templates/ponto/espelho.html`, `app/templates/colaboradores/calendario_partial.html`, `app/templates/colaboradores/partials/_calendario_grade.html`, `app/templates/colaboradores/partials/painel_colaborador.html`, `app/templates/relatorios/furos.html`. `app/templates/ponto/espelho.html:290`, `app/templates/colaboradores/calendario_partial.html:69-73`, `app/colaboradores/views.py:3254-3256`, `app/relatorios/views.py:1634`.
- `app/folha/services/rescisao.py`, `app/templates/folha/_rescisao_posicao.html` — `posicao` e `saldo_banco_da_rescisao`. `app/folha/services/rescisao.py:73-127`, `app/folha/views_rescisao.py:53-57`.
- `app/colaboradores/services/ficha.py` — propagar a marca do resumo já consumido por `ficha_do_colab`. `app/colaboradores/services/ficha.py:198-211`.

**Construção**

- Levantar a carga de `conta_pendente` uma vez por pessoa e pelas competências abrangidas pela janela. Reusar o mapa no calendário, espelho, totais e PDF. A associação de dia e competência vem da autoridade existente. `app/ponto/services/fechamento.py:2014-2020`, `app/ponto/services/dia_pago.py:786`.

- Dia com `DiaPago` existente, inclusive zero, conserva o número lavrado. Acrescentar a marca **conta chegando** junto da informação financeira. Dia sem lavratura usa `horas_do_dia` e o rótulo **sem apuração ainda**, com a fonte discriminada. `app/ponto/services/espelho.py:122-138`, `app/docs/CORTES.md:2246`.

- O total mensal correspondente recebe a marca. Reutilizar o mapeamento financeiro existente. O PDF conserva a mesma resposta do produtor, inclusive quando a janela cruza competências. `app/relatorios/cartao_pela_celula.py:77-100`, `app/relatorios/pdf_espelho.py:298-299`, `app/relatorios/pdf_espelho.py:448-515`.

- A página `/ponto/espelho/` servida dentro do aplicativo consome o mesmo template web. O JSON nativo mantém sua apresentação contratada. `app/api/painel_do_app.py:41-46`, `app/api/views.py:1328`, `app/docs/CORTES.md:2246`.

- Rescisão que apresenta o período e o saldo individual transporta a marca pela competência efetiva do número mostrado. O cálculo e a emissão do TXT de rescisão ficam sob a obra própria. `app/folha/services/rescisao.py:73-127`, `app/docs/BACKLOG.md:1558`.

**RED e mutantes**

| Dado e ato | Esperado | Mutante | Teste | [nao verificado]
|---|---|---|---|
| Dia lavrado com número antigo e batida nova na fila | Número antigo e marca no dia | Substituir pelo cálculo instantâneo | `app/ponto/tests/test_espelho_conta_pendente.py` |
| Dia lavrado em zero, cálculo atual positivo | Zero gravado com marca | Tratar zero como ausência | Mesmo arquivo |
| Dia sem `DiaPago` | Número de `horas_do_dia` e rótulo sem apuração | Mostrar zero ou apresentar número como lavrado | Mesmo arquivo |
| Janela com duas competências e pendência em uma delas | Marca no recorte afetado e total correspondente | Usar mês civil ou marcar competência alheia | Mesmo arquivo |
| Abrir espelho, PDF e cartão antes e depois do consumo | Mesma marca antes, retirada após baixa e número novo | Omitir marca em um dos três | `app/relatorios/tests/test_cartao_conta_pendente.py` |
| Calendário individual, gaveta e relatório de furos | Mesma marca na informação financeira comum | Marcar apenas a página principal | `app/colaboradores/tests/test_calendario_conta_pendente.py`

[truncado em 20000 de 47094 caracteres]

## 28/12 04:37 · sessao 736c0c703c6a · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 16 de 25, teste 17 de 60 | proximo: Code conferir os sete REDs, mutantes e suite | onde: app/chamados/services/declaracao_texto.py:665

### Sete quedas

- `test_declaracao_textual_reusada_recortada` — pergunta duplicada. Antecipei a montagem à emissão do cartório e acrescentei a conferência da identidade reaproveitada. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:312`.
- `test_inline_misto_e_botoes` — entrada já emitida. Reaproveitei essa pergunta, mantendo a contestação no marco da saída. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:274`.
- `test_a_fila_do_supervisor_gateia_o_aplicar_pelo_aceita` — procura pelo antigo `if`. Agora exige o `elif` e verifica os limites do ramo, incluindo o formulário. `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:300`.
- `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` — import no topo incompatível com o módulo isolado. Restaurei o import anterior e coloquei os novos imports nos consumidores. `app/chamados/services/fio.py:232,478,491`.
- `test_producao_respeita_catraca` — atribuição condicional não reconhecida pela catraca. As duas leituras agora usam atribuição direta do compositor. `app/chamados/services/declaracao_texto.py:667,708`.
- `test_MORDE_get_do_app_com_pergunta_crua` — consequência da mesma infração. Cura por R-1. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:37`.
- `test_MORDE_par_do_intervalo_com_pergunta_crua` — consequência da mesma infração. Cura por R-1. `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:33`.

### Defeitos a plantar

| Teste | Trecho corrigido → mutante | [nao verificado]
|---|---|
| Três testes da catraca | `resposta = DecisaoPergunta.composta(canonica)` → `resposta = DecisaoPergunta.composta(canonica) if canonica is not None else None`. Plantar em cada sítio separadamente. `declaracao_texto.py:667,708` | [nao verificado]
| OS6 | `from chamados.models import ChamadoColaborador` → `from chamados.models import ChamadoColaborador, DecisaoPergunta, perguntas_vivas_de` no topo. `fio.py:232` |
| O318 | Mover o formulário contendo `Aplicar {{ pt.hora }} e validar` para depois do `{% endif %}` que fecha o ramo. `modal_fio.html:142–154` |
| O199 inline | `hora = PerguntaDisputa.do_fato(c.pk, 'saida_sem_entrada', self._dia()).get()` → restaurar o `PerguntaDisputa.objects.create(...)` da base para o mesmo fato. `test_o199_aceite_de_folga_decide_o_dia.py:274` |
| O199 textual | Mover `ch, d, (p,) = self._questionario(c, dia, ['FOLGA_CONTESTA'])` para depois de `call_command('processar_cartorio', '--empresa', str(self.emp.pk), '--apply', verbosity=0)`. `test_o199_aceite_de_folga_decide_o_dia.py:313–318` |

O teste textual exige a mesma identidade do marco para provar o reaproveitamento. Por isso, antecipei a criação da pergunta e acrescentei a conferência do seu PK após o cartório. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:319`.

**LEI-AKITA:** origem=app/chamados/services/declaracao_texto.py:665, testemunha=DecisaoPergunta.composta, RED=sete quedas de x_1, quem-mais-le=seção D do dossiê, juízes novos=0, padrão=Policy Enforcement Point.

**Conferência:** AST dos quatro arquivos e `git diff --check` passaram. Contagem pelas linhas adicionadas. Execução dos REDs, mordida dos mutantes e suite [nao verificado]. [nao verificado]

## 28/12 04:33 · sessao 30400c8ad89a · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: encerra e volta | pioras confirmadas 15 de 15 | commit df1dfea4f83fc0026eb044364be8a94c38e077a5 | proximo: devolver lista de regressões | onde: app/ponto/turnos.py:1417

## 1. Os 15 dias

Valores em minutos trabalhados, hoje → candidato, conforme x_3.

- **col288 22/10 — piora confirmada.** 351 → 60. Jornada até 23:00, pausa prevista anterior à entrada. `app/docs/LEIS.md:82,117,121`.
- **col465 21/09 — piora confirmada.** 360 → 391. Bruto 391, menos 31 de sobreposição da pausa. Indenização zero. `app/docs/LEIS.md:79,82,117`.
- **col934 16/10 — piora confirmada.** 420 → 1378. Primeiro bloco fechado, retorno aberto, próxima entrada quase 16 horas depois. `app/docs/CORTES.md:908,970`.
- **col516 23/11 — piora confirmada.** 651 → 711. Bruto 711 menos pré-assinalação de 60. Indenização zero. `app/docs/LEIS.md:79,82,119`.
- **col898 30/11 — piora confirmada.** 298 → 358. Bruto 358 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,119`.
- **col288 23/12 — piora confirmada.** 337 → 61. Entrada 17:23, saída computável 23:00, pausa anterior à entrada. `app/docs/LEIS.md:82,117,121`.
- **col355 25/10 — piora confirmada.** 352 → 54. Jornada 15:00–20:52, pausa anterior à entrada. `app/docs/LEIS.md:82,121`.
- **col992 03/11 — piora confirmada.** 368 → 368, mas surge indenização indevida de 60. Pausa registrada de 55, déficit tolerado de 5. Saída retratada excluída. `app/docs/LEIS.md:76,80`.
- **col320 18/12 — piora confirmada.** 355 → 61. Trabalho comprovado entre retorno 13:05 e saída 19:00. `app/docs/LEIS.md:121,122`.
- **col489 28/08 — piora confirmada.** 839 → 420. Dois blocos de jornada, com descontos de 60 cada, pertencem ao vínculo iniciado em 28/08. `app/docs/LEIS.md:155`.
- **col922 04/11 — piora confirmada.** 398 → 458. Bruto 458 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,121`.
- **col820 28/10 — piora confirmada.** 174 → 610. DNA daquele dia termina às 22:00, entrada às 19:06. `app/docs/CORTES.md:562,916`, `app/docs/LEIS.md:117`.
- **col1074 09/12 — piora confirmada.** 300 → 554. Janela 12:50–19:00 menos pausa de 70. `app/docs/LEIS.md:79,82,117`.
- **col489 27/08 — piora confirmada.** Saída órfã passa a carregar 419 minutos pertencentes ao dia seguinte e ao novo vínculo. `app/docs/LEIS.md:119,122,155`.
- **col922 07/11 — piora confirmada.** 399 → 459. Bruto 459 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,113`.

O recorte da pausa ao trecho alcançado também está explicitamente decidido em `app/docs/PROMPTS.md:3990`. As demais rubricas ausentes de x_3 são [nao verificado].

## 2–3. Causas e padrões para contar

**A. L-084 aplicada prematuramente ao par provisório — 7 dias.** col288 (2), col465, col355, col320, col898 e col1074. O candidato testa a distância da primeira S ao hf antes de conhecer a saída definitiva. Pode impedir a absorção e encerrar precocemente a jornada. Regressão introduzida em `parear_turnos`, `app/ponto/turnos.py:1417-1427`, x_2.
- Padrão. E–S–S, pausa com horário, primeira E distante mais de 180 min de hi, primeira S distante mais de 180 min de hf e próxima de um marco interno em até 90 min. Segunda S próxima da saída prevista. Classes x_5 E `not,trab`, E `atraso,not,trab`, E `trab`, C `atraso,desc,paga,trab`, C `atraso,desc,trab` e C `desc,e50,extra,paga,trab`. `app/ponto/turnos.py:1410-1427`.

**B. Borda ou propriedade da ata prevalece sobre pausa incompleta — 4 dias.** col516, col992 e col922 (2). O candidato passa a consumir propriedade mesmo de luzes cuja ata não publicou papel e veta absorção por borda. Ramos novos em `papel_por_minuto_da_ata`, `app/ponto/turnos.py:1694-1715`, e `parear_turnos`, `:1314-1326,1389-1410,1469`.
- Padrão. Turno noturno, três marcas E–S–S, E–E–S ou E–S–E sem saída apurável, marca intermediária próxima da pausa cadastrada. Classes x_5 C `atraso,desc,not,paga,trab`, C `antec,atraso,desc,not,paga,trab` e D 1→2 `not,paga`. A luz e a guarda efetivamente acionadas em cada caso são [nao verificado].

**Efeito financeiro comum a A e B.** A geometria partida impede a pré-assinalação quando `_pausa_pre_assinalada` exige exatamente um turno. A substituição de períodos pela ata pode ainda recuperar o bruto integral. Defeito preexistente exposto pela regressão do pareamento. `app/ponto/motor_calculo_v2.py:2198-2207,676-751`.

**C. Fecho posicional atravessa descanso — 1 dia.** col934. A retirada do teto previsto+4h permite que a pós-passagem tome a entrada do dia seguinte como saída, quando não encontra hi concorrente. Falta preservar a separação nesse caminho. `app/ponto/turnos.py:972-990,1036-1059`.
- Padrão. E–S–E–E, pausa fechada até 180 min, última E no dia seguinte, vão superior a 180 min após retorno, total inferior a 26h. Classe E `desc,e100,e50,extra,not,trab`, um dia em x_5. `app/docs/CORTES.md:911`, `app/docs/PROMPTS.md:2852`.

**D. Propriedade atravessa vínculo — 2 dias.** col489. A propriedade nova pode anteceder o julgamento da vigência na formação de `data_turno`. O recorte por segmento aceita o dia assim atribuído. Regressão do candidato. `app/ponto/turnos.py:301-302,1192,1709-1712,2026-2032`.
- Padrão. Troca de vínculo à meia-noite, véspera sem marcos, S órfã na véspera e E–S–E–S na madrugada do novo vínculo. Classe em x_4 `caso que piorou ou em duvida`. Correspondência exata em x_5 [nao verificado].

**E. Herança financeira — 1 dia.** col820. O motor conserva a herança legada de até seis horas entre períodos, mesmo diante de outro dia do juiz. Defeito anterior potencialmente exposto. `app/ponto/motor_calculo_v2.py:2815-2843`. A composição exata dos 610 minutos é [nao verificado].
- Padrão para investigação. E–S e E–S subsequente iniciada na madrugada, vão inferior a seis horas, DNA do primeiro dia diurno e template noturno. Classe E `desc,paga,trab`, um dia em x_5.

## 4. Origem e casos separados

- **col922 20/12 — fecha.** 585 − 60 = 525 minutos, indenização zero. x_1, caso de origem, e x_6, caso #148.
- col263 24/08 — ainda paga 13, devido zero. x_6, #54.
- col911 08/09 — ainda paga 21, devido 12. x_6, #143.
- col788 19/12 — ainda paga zero, devido 12. x_6, #129.

## 5. Proibido

- O diff altera reconhecimento de pausas e remove o teto de `_pausa_fechada_carimbada`. A preservação do separador por classe nesse caminho é [nao verificado]. `app/ponto/turnos.py:876-893`.
- Altera a alimentação financeira fora da antecipação ao publicar `atas_curtas` junto às recusadas. `app/ponto/adaptador_motor.py:54-56`, `app/ponto/motor_calculo_v2.py:676`.
- Altera a base da HE e o recorte da pausa para recuperação da entrada, previstos no aval. Os limites numéricos de tolerância permanecem iguais no diff fornecido. `app/ponto/motor_calculo_v2.py:2055-2079,3227-3262,3700-3734`.
- A catraca e o placar não têm alteração direta no diff x_2. Efeito indireto sobre a porta da batida [nao verificado]. `app/api/views_core.py:617-641`, `app/ponto/turnos.py:2372-2379`.
- A decisão de pareamento continua dentro de `parear_turnos`. A coerência entre todos os leitores é [nao verificado].

## 6–7. Decisão e eventual outra volta

**Encerra e volta.** O item (4) de x_1 determina literalmente: “na segunda, se ainda piora alguem ou o caso de origem segue errado sem causa provada, encerra e volta a mim com a lista.”

Além dos 15, x_6 registra 2 regressões entre os 174 casos, col489 28/08 e col988 16/10. A segunda exige investigação própria [nao verificado].

Onde concentrar eventual correção: `app/ponto/turnos.py:1314-1427,1036-1059,301-302,1709-1712`. A herança permanece localizada em `app/ponto/motor_calculo_v2.py:2815-2843`. Preservação dos 54 acertos da leitura cega após outra correção [nao verificado].

A cópia contém o produto apresentado, mas não disponibiliza `.git` para conferência independente do hash e da base [nao verificado].

## 28/12 04:31 · sessao e4251c67fb61 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | commit cd0054b31628e41fdca64ba9e5e855ca5881fe92 | proximo: devolver ao Ronald conforme x_1 | onde: app/chamados/models.py:5364

## Bloqueios

1. **D-2 ainda aberto na classe.** O carimbo de validação pedido explicitamente foi curado. Mas `admin_encerra` → `fechar` → `fechar_por_admin` → `carimbar_identidade` registra SILENCIO e emite 11, embora seja decisão do admin. A mesma classificação incorreta alcança REABERTURA, RETRATACAO e ABSORCAO. `app/chamados/models.py:2372,3741,3755,3999,5364,5738-5739`.
   - RED: ampliar `test_encerrar_uma_pergunta_deixa_a_irma_viva_e_a_disputa_aberta` para exigir 12 e ausência de 11. A disputa permanece aberta, portanto o aviso 9 não salva esse caminho. `app/chamados/tests/test_c7_tela_admin_encerra.py:290-302`.

2. **Batida de chão com selfie ganha aviso de retratação.** A API registra a batida, chama `anexar_foto`, que chama `anotar`, que emite 2 incondicionalmente após qualquer alteração. São três SQL síncronos adicionais no caminho da batida normal. Contraria o corte do item 6. Mesma classe de classificação do D-2, com custo adicional no chão. `app/api/views.py:667,773`, `app/api/views_core.py:762`, `app/ponto/registro_batida.py:391,480`, `app/docs/CORTES.md:2495`.
   - RED: ampliar `test_pwa_com_foto_nao_cria_disputa_de_foto` para exigir ausência do aviso 2. `app/api/tests/test_api_bater_pwa.py:95`.

3. **Batida sem célula pode deixar a frase da Resolver envelhecida.** Reproduzir com chamado vivo, duas perguntas pendentes ancoradas nele, sem célula e sem batida no dia. Publicar a fotografia e registrar a primeira entrada pela porta real. A presença muda «Falta o dia inteiro» para «Falta a entrada e a saída». O cartório retorna sem célula, a primeira entrada não fecha turno anterior e as perguntas sem carimbo continuam vivas. `app/chamados/services/resolver_caso.py:84-95,424-439`, `app/ponto/registro_batida.py:233-241`, `app/ponto/services/cartorio.py:2445-2447`, `app/ponto/nucleo.py:64-71`, `app/chamados/juizes.py:1707-1708`.
   - RED: adaptar a montagem de `test_1_1_falta_dia_inteiro_ou_as_pontas` para esse ramo e exigir igualdade incremental após `registrar_batida`. Classe distinta de D-2/D-4. Execução [nao verificado]. `app/chamados/tests/test_resolver_lista_autoridades.py:534-541`.

## Demais verificações

- **D-4 fechado na classe examinada.** Os quatro registros do emissor e consumidor passam causa sanitizada e `com_rastro=False`. O teste da restrição real cobra SQLSTATE, origem e ausência do conteúdo da linha. `app/chamados/services/lista_resolver_lavrada.py:360-401,484-492,534`, `app/core/observ.py:73-82`, `app/chamados/tests/test_avisos_resolver.py:121-138`.
- **Transporte.** Um receptor com `dispatch_uid` e envio síncrono. Sem receptor registrado, o sinal não grava aviso. As configurações base e SaaS incluem chamados. Escrita durante inicialização ou em processo sem esse app pronto [nao verificado]. `app/chamados/services/avisos_resolver.py:5-11`, `app/chamados/signals.py:19`, `app/chamados/apps.py:8-10`, `app/config/settings/base.py:9-32`, `app/config/settings/saas.py:35-53`.
- **Redundância.** A costura pode emitir 12 pelo save, 13 pela identidade e 4 pelo evento da célula. O x_6 cobra exatamente um 4 por emissão direta e zero quando suprimido. `app/chamados/signals.py:295-312`, `app/chamados/services/fio.py:1258-1263`, `app/chamados/models.py:4075-4080`, `app/chamados/tests/test_avisos_resolver_chamados.py:104-112`.
- **Atomicidade e carga.** Edição, permuta, regeneração, insumos, vínculo e decisões têm emissão dentro das respectivas transações. Os INSERTs do aviso e da falha têm savepoints próprios. Tempo de espera do INSERT e mediana das 200 batidas [nao verificado]. `app/ponto/portas/celula.py:406,809,1399,1479,1600,1725,1749-1752,1803-1807,2115-2117`, `app/chamados/services/vinculos.py:87-104`, `app/chamados/services/lista_resolver_lavrada.py:382-401`.
- **A16 verdadeiro.** O módulo importa UUID, Signal e relógio. A ligação ao escritor fica no módulo de sinais carregado pelo `ready`. O selo restaura `sys.modules` após provar a inércia. `app/chamados/services/avisos_resolver.py:1-5`, `app/chamados/signals.py:18-19`, `app/core/tests/test_contract_direcao_a16.py:140-172`.
- **Consumidor.** Trava exclusiva por schema, conferência da sessão, reserva dos IDs selecionados e publicação com relógio renovado em REPEATABLE READ. Aviso novo da mesma pessoa permanece pendente se nasceu fora da seleção. Rollback da publicação conserva a tentativa e permite repetir. `app/chamados/services/lista_resolver_lavrada.py:48-94,288-300,459-474,510-529`, `app/chamados/tests/test_avisos_resolver.py:178-237,550-566`.
- **Captura.** A chave de aviso de savepoint desfeito pode permanecer na memória, mas a linha revertida desaparece da fotografia. O teste de cerca cobra reversão conjunta da ata e do aviso. `app/chamados/services/foto_e4b.py:135-138,340-343`, `app/chamados/tests/test_e4b_c4_orm.py:218-245`.

## Tetos e os 34 testes [nao verificado]

- Vínculo 6→8 SQL, sendo três do aviso e um SELECT eliminado. E2 conserva 15 SQL por vivo; C20 conserva delta original 2 e cobra delta total 5. `app/chamados/tests/test_porta_vinculos.py:81,376-393`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:256-257`, `app/chamados/tests/test_c20_juiz3_outbox.py:194-197`.
- O teto de três furos que ficam subiu 225→226. A igualdade de 256 SQL entre base e cura está declarada, sem captura SQL fornecida para conferência independente. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-293` [nao verificado].
- **A1–A9:** os contadores exigem 8/10, 2 e 4/10 avisos conforme os cenários. Conferem quantidade e tripleto SQL, mas os tipos estão somente nos comentários. Trocar 12 por 11 pode conservar todos esses números. A correspondência integral entre cada ocorrência e a regra segue [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:324-335,489,524,559`.
- **B1–B10:** as nove identidades correspondem aos sítios atuais. B11–B14 corrigem falso positivo da catraca: o literal do dicionário conserva a fotografia sem produzir argumento nomeado `data_evento`. `app/chamados/tests/e4b_c12_ast.py:20-28`, `app/chamados/models.py:232,338,503,710,882,902,1548,1846,1866,3637`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126`.
- **C1–C11:** os dublês recebem os atributos exigidos pelo aviso e a assinatura real de `dias_do_salvamento`. `app/ponto/tests/test_justificativa_entrada_c13.py:58-59`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`, `app/ponto/turnos.py:3302`.
- **REDs:** W1, W2, W4 e x_6 mordem perda de emissão. W3 morde a forma AST, preservando a semântica da fotografia. Os motivos efetivos das 61 quedas e o total de linhas contra a base [nao verificado]. `app/chamados/veredito_lavrado.py:300-301`, `app/ponto/tests/test_selo_chokepoint_escrita.py:405-421,524`, `app/chamados/tests/test_porta_vinculos.py:243-244`.

## Fila de x_3

- **B2:** fotografia consolidada ainda pode atribuir mudanças concorrentes de avisos antigos ao relato. `app/chamados/management/commands/backfill_fio_morto_e4b.py:576-580`.
- **B2:** cobertura conjunta de conflito, falha, savepoint desfeito e dois colaboradores no comando real continua incompleta. `app/chamados/tests/test_avisos_resolver_chamados.py:412-484`.
- **B2:** devolução de acervo, validação real de duas perguntas antigas e rollback da retratação continuam sem prova integral. `app/chamados/tests/test_avisos_resolver_chamados.py:326-383`.
- **B2:** agregação dos INSERTs e redução das emissões redundantes, incluindo prova dos tipos por cenário. `app/chamados/services/avisos_resolver.py:14-22`, `app/chamados/services/fio.py:2009-2012`.

Prevalência em produção, latência efetiva e execução dos REDs aqui identificados [nao verificado].

_7868 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
