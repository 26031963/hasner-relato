# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 23:59** · publicado em **29/12/2026 23:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 23:59 · sessao a79a993d31eb · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor | onde: app/folha/views.py:479

**1. Conferência do aval**

- A correção da hora cumpre a L-080 (app/docs/LEIS.md:109).
- O rito proposto respeita a volta intermediária, a suíte inteira e o pouso conjunto ( .claude/skills/suite-e-pistas/SKILL.md:21 e .claude/skills/raias-e-pouso/SKILL.md:19).
- As emendas literais de x_1 e x_3 autorizam os limites e o escopo descritos [nao verificado no CORTES.md].

**2. Outra hora em UTC na mesma gaveta?**

- Na cópia, não encontrei. O aviso usa UTC cru, enquanto a hora da conferência já passa por `timezone.localtime` (app/folha/views.py:479 e app/folha/porta_export.py:1426).
- O PDF do arquivo também usa hora local (app/folha/pdf_export.py:215).
- As tentativas da lista nova ainda não podem ser conferidas [nao verificado].

**Observações**

1. Preservar a leitura individual aberta em colunas (app/folha/views_gestao.py:215).
2. Conferir a retirada de `PARTICAO`, apontada em x_2, pela L-111 (app/folha/services/gestao_fechamento.py:25).
3. `ExportacaoDominio.__str__` também formata a hora crua. Uso na nova gaveta [nao verificado] (app/folha/models.py:149).
4. Se o B3 estiver armado, a nova aprovação independente deve trazer `ERRO-BOBO` (.claude/skills/paradas-e-avais/SKILL.md:25).
5. Preservar a referência literal ao c52e de x_1. Estado do comboio [nao verificado].

## 29/12 23:58 · sessao d4399f7729ba · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: achado | bloqueios 1 | lista 2 | onde: app/templates/colaboradores/_desligar_form.html:10

**BLOQUEIO 1 — Contagem diferente entre tela e servidor**

1. **Portas.** Cadastro, gaveta e efetivação agendada passam pelo mesmo juiz antes das gravações. Nenhum caminho encontrado grava motivo superior a 200 caracteres após `strip()`. (`app/colaboradores/services/desligamento.py:91-95,175-184,242,270`)

2. **Limite.** O servidor conta caracteres Unicode após `strip()`. O `maxlength` conta unidades UTF-16 antes dessa limpeza.
   - 200 letras ASCII ou acentos precompostos passam nas duas contagens. 201 excedem o limite.
   - Espaços nas pontas consomem o limite na tela e são descartados no servidor.
   - 200 emojis simples passam pelo juiz, mas a tela comporta apenas 100. A entrada fica limitada pelo navegador, sem apresentar a frase do servidor.
   - É uma regressão introduzida pelo `maxlength`. (`app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/services/desligamento.py:91-95`)

3. **Recusa.** A frase chega às duas telas. A gaveta renderiza novamente a posição e o cadastro redireciona. Ambos perdem o preenchimento. (`app/templates/folha/_rescisao_previa.html:10`, `app/folha/views_rescisao.py:222-223`, `app/colaboradores/views.py:1750`, `app/core/respostas.py:184-192`, `app/templates/colaboradores/_desligar_form.html:9-10`)

4. **Prévia.** O motivo anunciado integra a confirmação, comparada com o POST. O executor grava o motivo devolvido pelo juiz. Para pedidos cuja confirmação confere, o motivo anunciado corresponde ao gravado. (`app/templates/core/_dialogo.html:228-234`, `app/colaboradores/services/desligamento.py:215-219,242,270`)

5. **Testes.** Pela leitura, ambos os mutantes são pegos: [nao verificado]
   - Apagar a recusa quebra a expectativa da frase de 201 letras e as verificações de integridade. (`app/folha/tests/test_rescisao_ato_unico.py:158-163`)
   - Trocar `> 200` por `>= 200` quebra a expectativa de desligamento com 200 letras. (`app/folha/tests/test_rescisao_ato_unico.py:151-152`)
   - Execução dos mutantes [nao verificado].

6. **Dependências.** Nenhuma referência ausente encontrada nas rotas, modelos e componentes examinados. O acesso à gaveta já existe no índice da Folha. (`app/folha/urls.py:13-24`, `app/folha/models.py:261-270`, `app/templates/folha/index.html:14-16`)

**LISTA**

- **1.** Perda do preenchimento nas recusas, comportamento anterior à volta. (`app/templates/colaboradores/_desligar_form.html:9-10`, `app/colaboradores/views.py:1750`)
- **2.** Divergências preexistentes: o campo é de linha única, o servidor aceita quebras internas em POST direto, e `trim()` e `strip()` divergem em determinados caracteres Unicode. (`app/templates/colaboradores/_desligar_form.html:10`, `app/templates/core/_dialogo.html:230`, `app/colaboradores/services/desligamento.py:91`)

Cinco linhas acrescentadas conforme x_1. Numstat Git [nao verificado].

PERGUNTAS DE LEI: 0

## 29/12 23:57 · sessao 823f609716dc · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: exame em marco proprio e construcao na vez autorizada | onde: x_1_aval.txt:15-21 [nao verificado]

**MEDIDA E ENTRADA**

- Mediana informada de 2,29 s nos 28 pedidos de ação, 2,15 s nos seis que chegaram à prévia e máximo de 7,82 s. A condição de velocidade foi atendida na amostra. x_3_medida.txt:35.
- Os 21/30 acertos correspondem a 70%. O rascunho pontua ação e pessoa, inclusive quando há erro de campo, ano incorreto ou exceção. A nota exigida para construir a prova definitiva ainda está [nao verificado]. x_3_medida.txt:5-36.
- A construção pode seguir na vez determinada pelo aval. Estão autorizadas a interpretação nova e as guardas da entrada, preservando os juízes e escritores. x_1_aval.txt:17-22.

## 1. Mapa curto

- `base.html` inclui `_copiloto.html`; `enviar()` manda pergunta, histórico, aviso `respondeu` e CSRF ao core. app/templates/base.html:408; app/templates/core/_copiloto.html:163-179.
- `ia_perguntar` exige login, POST e `pode_usar_a_ia`; resolve confirmação, cancelamento, complemento e novo intake antes da mensageria. app/core/views_ia.py:879-934.
- `intencao_da_frase` decide por palavras; `_abrir_intake` extrai campos; `_resolver_pessoa` procura; `_avancar_intake` completa padrões e chama a prévia correspondente. app/core/intake.py:191-209; app/core/views_ia.py:292-346,438-499.
- A prévia consulta o juiz e guarda a proposta. O sim consome a proposta e `_aplicar_proposta` despacha para o escritor, com a identidade e o direito do usuário. app/core/views_ia.py:159-193,892-906.

| Ação | Campos, origem, juiz e escritor |
|---|---|
| Férias | Pessoa, período aquisitivo, início, dias, dias vendidos ou resto vendido. `checar_ferias_com_abono` → `agendar_ferias_porta`; `editar_ferias`. app/core/intake.py:32-45; app/core/views_ia.py:502-575,685-724. |
| Ausência | Pessoa, tipo do catálogo, data, duração; padrão de um dia. `checar_ausencia` → `lancar_ausencia_porta`; `editar_ausencias`. app/core/intake.py:106-116; app/core/views_ia.py:955-974,1003-1034. |
| Folga | Pessoa e datas escritas; tipo deriva do pedido. `checar_declaracao` → `declarar_dia`; `editar_escalas`. app/core/intake.py:76-89; app/core/views_ia.py:726-808. |
| Falta | Mesmos campos da folga, tipo falta; `regularizar_batida`. Mesmos juiz e escritor, com o direito próprio. app/core/intake.py:90-103; app/core/views_ia.py:726-808. |
| Cobrar | Pessoa; pendências, dias, canal e prazo vêm de `checar_cobranca` → `cobrar_colaborador`; `gerir_chamados`. app/core/intake.py:64-74; app/core/views_ia.py:811-876. |
| Trocar escala | Pessoa, template encontrado, início escrito e âncora quando exigida. `checar_troca` → `trocar_escala_porta` → `julgar_vinculo` e `executar_vinculo`; `editar_escalas`. app/core/intake.py:118-132; app/colaboradores/services/troca_pelo_chat.py:41-78. |
| Corrigir escala | Pessoa; proposta, assinatura e vínculo vêm do detector. `propositor.propostas` → `propositor.aplicar`; `editar_escalas`. app/core/intake.py:49-58; app/core/views_ia.py:579-682. |
| Validar lote | Escolha da ação; referências da fila real, até 200. `fila_validar_classificada` → `validar_lote_classe_a` → `acao_validar_pergunta`; `gerir_chamados`. app/core/views_ia.py:129-193; app/chamados/services/validacao.py:1224-1280,1467-1495. |

## 2. Censo fechado na cópia

- `intencao_da_frase`: dois chamadores de produto, `_abrir_intake` e `ia_perguntar`. Selos consumidores em app/core/tests/test_contract_intake.py:76,93,135,145; test_ia_declarar_dia.py:49-61; test_ia_cobrar.py:37-62. app/core/views_ia.py:299,924.
- `_abrir_intake`: somente `ia_perguntar`. `_avancar_intake`: abertura e complemento; dublê no selo RBAC. `_guardar_proposta`: somente `ia_perguntar`. app/core/views_ia.py:310,926,929,945; app/core/tests/test_ia_perguntar_rbac.py:251.
- `intake_ia`: leitura em `_intake_vivo`; gravação em `_avancar_intake`; retirada por substituição, conclusão, falta de saldo ou cancelamento. app/core/views_ia.py:231-233,304,473-477,512,919.
- `proposta_ia`: sete prévias e `_guardar_proposta` escrevem; `_proposta_viva` lê; `_avancar_intake` acrescenta o identificador; `ia_perguntar` consome ou descarta. app/core/views_ia.py:108-156,492-494,562,637,762,840,895-910,966,991.
- Consumidores diretos das chaves nos testes de confirmação, conversa e RBAC. app/core/tests/test_ia_escreve_com_sim.py:94-111,210-212; test_copiloto_nao_guarda.py:225-277; test_ia_perguntar_rbac.py:239-245.
- `INTENCOES` também alimenta as perguntas de complemento, o contrato de assinaturas e o gerador dos dentes. A trilha alimenta `contadores` e `placar_haiku_acoes`. app/core/intake_conversa.py:34-90; app/core/tests/test_contract_intake.py:25-60; app/core/management/commands/placar_haiku_acoes.py:18; bin/gerar_haiku_dentes.py:115-129.
- HTTP atual: POST `/api/perguntar/`, token `X-Painel-Token`, JSON `cliente, pergunta, historico`; retorno `resposta, motivo, reescreveu, proposta?`. GET `/api/status/` devolve `contratado, disponivel`. app/core/views_ia.py:37-57,934-945; mensageria/nucleo/views.py:111-176.
- Outros consumidores do motor: `/chat/`, avaliação, investigador e harness. Preservar as assinaturas existentes de `responder` e `_post_anthropic`, também usado para alertas. mensageria/nucleo/views.py:101-102; mensageria/nucleo/avaliacao.py:40; eval/investigador.py:84; eval/harness.py:18-24; mensageria/nucleo/ia.py:119.
- `qs_colaborador`: cadastro, Gestão de campo, Contas e setores, a própria busca geral, intake e oito leitores da ponte. app/colaboradores/views.py:771; app/core/views_gestao_campo.py:74,134; app/core/views_contas_setores.py:462; app/core/busca.py:154-155; app/core/views_ia.py:244,329; app/api/views_mensageria.py:813,1029,1139,1815,1926,1981,2011,2199.
- `candidatas` tem um chamador de produto localizado, `_avancar_intake`. Acrescentar horários como argumentos opcionais. app/colaboradores/services/troca_pelo_chat.py:18-34; app/core/views_ia.py:448-458.

## 3. Contrato das ferramentas — desenho proposto

- Entrada versionada no HTTP existente, com cinco ferramentas fechadas. Core mantém a conversa de ferramentas e executa cada busca localmente, no request autenticado. x_1_aval.txt:5-9; app/core/views_ia.py:37-48,881-889.

| Ferramenta | Entrada, retorno e limite propostos |
|---|---|
| `procurar_pessoa` | `termo` obrigatório, até 120 caracteres; devolve referências, nomes, situação, posto e escala vigente. Até 20 candidatos, com contagem dos visíveis e indicação de excesso. app/core/busca.py:116-153; app/escala/alimentacao.py:309-334. |
| `procurar_escala` | `termo`, `entra?`, `sai?`, horários HH:MM; código, nome, ciclo, referência e horários cadastrados. Até 20 resultados. Filtro de horário sem correspondência devolve vazio. app/colaboradores/services/troca_pelo_chat.py:18-34; x_1_aval.txt:6,8. |
| `em_aberto` | Referência de pessoa previamente encontrada; pendências de cobrança, existência de correção e períodos de férias com saldo. Cada bloco exige seu direito correspondente e tem retorno limitado. app/core/views_ia.py:502-521,579-599,811-839. |
| `preparar_acao` | Enum das oito ações e campos específicos da tabela; referências e evidências verificadas. Retorna prévia, recusa ou pergunta produzida pelo core. app/core/intake.py:31-132; app/core/views_ia.py:438-499. |
| `conversar` | Objeto vazio; destina ao chat atual ou encerra uma consulta de busca com resposta factual do core. app/core/views_ia.py:934-949; x_1_aval.txt:5. |

- Nenhuma ferramenta devolve documento pessoal completo, texto médico, credencial, objeto ORM, dados de pessoa invisível ou acesso arbitrário a leitores. app/docs/CORTES.md:2199; app/core/busca.py:125; x_1_aval.txt:6,13.
- Gate de busca: união dos direitos das oito ações por `tem_acao`. Antes de consultar, contar ou listar pessoas, intersectar com `get_colaboradores_visiveis`. Gate específico antes de qualquer prévia. app/colaboradores/mixins.py:243-268,348-363.
- Escopo do lote: usar `fila_validar_classificada(qs=...)` com pessoas visíveis antes da classificação e do teto; conferir referências novamente no sim. app/chamados/services/validacao.py:1470-1495.
- Protocolo de voltas: core envia versão, identificador do turno, pergunta, contexto validado e orçamento; mensageria devolve chamadas tipadas; core executa e devolve resultados correlacionados; mensageria continua o modelo. Sem rota de busca acessível pela mensageria. app/core/views_ia.py:37-48; x_1_aval.txt:6.
- Se preparação vier no mesmo retorno das buscas, responder às buscas e exigir nova preparação depois de seus resultados. A preparação aceita somente uma ação final. x_3_medida.txt:36; x_1_aval.txt:7.
- Autenticação pelo token de serviço existente. Referências, contador, proposta e evidências ficam sob autoridade do core. Mensageria conserva apenas o intercâmbio temporário do modelo e o diário existente; nenhum novo estado persistente de autorização. mensageria/nucleo/views.py:111-119; app/core/views_ia.py:93-126; mensageria/nucleo/copiloto.py:624-640.

## 4. Proveniência

- Criar evidência por campo: valor normalizado, origem (`admin`, `busca`, `padrao`, `juiz`), identificação do turno ou resultado da busca e vínculo com a pessoa selecionada. Validar a origem antes de chamar `_avancar_intake`. x_1_aval.txt:7,13; app/core/views_ia.py:438-499.
- Campos escritos exigem trecho efetivo da mensagem recebida pelo servidor e normalização determinística. Histórico do navegador serve de referência conversacional; jamais como comprovação autônoma. app/core/views_ia.py:69-85; app/core/intake.py:219-269.
- Datas relativas e anos são resolvidos pelo core conforme a ação e a data de referência. Recusar datas inventadas, números incompatíveis, campos desconhecidos, tipos inválidos e marcadores como `<UNKNOWN>`. app/core/intake.py:280-340,389-475; x_3_medida.txt:5-36.
- Pessoa e escala precisam pertencer aos resultados guardados e corresponder à referência efetivamente pedida. Busca por parte do nome preserva o vínculo com o nome original; homônimos ativos requerem escolha explícita. x_1_aval.txt:6-8; app/core/busca.py:116-153.
- Preservar padrões determinísticos de férias e ausência e identificá-los na prévia. O tratamento atual ignora `dias_vendidos` explícitos e não marca o padrão de ausência; a preparação deve entregar esses campos corretamente ao juiz existente. app/core/intake.py:36; app/core/views_ia.py:502-555,955-973.
- Guardar somente evidências e resultados necessários ao pedido em curso, na sessão de servidor. Proponho 30 minutos desde o último complemento válido e dez minutos para a proposta confirmável. Hoje os 30 minutos apenas classificam abandono. app/config/settings/base.py:144; app/core/intake_conversa.py:20,90-93; app/core/views_ia.py:94,231-233.
- No sim, conferir usuário, tenant, prazo, pessoa, período pertencente à pessoa, templates, autorização e visibilidade atuais. Preservar a lista apresentada e a reclassificação pelo escritor. Alteração material exige nova prévia. app/core/views_ia.py:657-708,775-808; app/chamados/services/validacao.py:1224-1280.
- Cada linha de busca nasce do resultado real permitido pelo core; instruções contidas em resultados ou mensagens de colaboradores são dados. x_1_aval.txt:9,13; app/docs/CORTES.md:1005.

## 5. Orçamento de 12 segundos

- Core inicia relógio monotônico na entrada e mantém teto único, inclusive durante fallback. A cada chamada envia o restante; mensageria limita modelo, tentativas e reescrita a esse restante. app/core/views_ia.py:26,931-944; mensageria/nucleo/ia.py:20,79-98.
- Core conta cada busca individual, inclusive chamadas múltiplas no mesmo retorno. A sexta recebe limite atingido sem consulta. x_1_aval.txt:5; x_3_medida.txt:31.
- Reservar tempo para validar e produzir resposta local. Limitar consultas e I/O pelo restante efetivo; a garantia de duração das operações reais fica sujeita à prova de prazo. x_1_aval.txt:10; [nao verificado].
- Prazo esgotado com resultados: mostrar buscas concluídas e perguntar um campo faltante. Sem resultado pronto: executar o caminho determinístico antigo dentro do orçamento restante. Nenhuma proposta parcial confirmável. x_1_aval.txt:8-10.

## 6. Quedas

- IA desligada ou sem credencial: intake antigo protegido pelas guardas de escopo; perguntas comuns recebem a resposta de indisponibilidade atual. Queda no diário. mensageria/nucleo/copiloto.py:650-656; x_1_aval.txt:10.
- Core novo e mensageria antiga: ausência de capacidade versionada em `/api/status/` ativa o caminho antigo; queda no log do core. app/core/views_ia.py:50-61; app/docs/CORTES.md:3022.
- Core antigo e mensageria nova: pedido sem versão usa integralmente o contrato anterior. mensageria/nucleo/views.py:122-159; x_1_aval.txt:20.
- Resposta torta: validar envelope, ferramenta, tipos e correlação; permitir reparo dentro do orçamento. Se persistir, usar resultados válidos já obtidos ou fallback sem busca pronta. Registrar motivo no diário. mensageria/nucleo/copiloto.py:661-698; x_1_aval.txt:10,13.
- Serviço fora do ar: fallback antigo e log do core; diagnóstico de demora limitado pelo mesmo prazo. app/core/views_ia.py:936-944; app/docs/CORTES.md:3022.

## 7. Confirmar e Cancelar

- Proposta recebe identificador aleatório próprio, distinto do identificador do intake; botões carregam esse identificador, e o sim digitado na tela nova referencia a proposta exibida. Sessão guarda o conteúdo autorizado. app/core/views_ia.py:93-126,227,492-498; x_1_aval.txt:5.
- Identificador divergente, vencido, consumido ou de outra sessão recusa. Proposta substituída ou de outra aba não pode ser confirmada pelo botão antigo. O cancelamento antigo também não apaga a proposta nova. x_1_aval.txt:5; app/core/views_ia.py:892-910.
- Validar e consumir atomicamente a proposta para impedir confirmação concorrente. Preservar `respondeu` e o comportamento textual legado sujeito às guardas atuais. app/core/views_ia.py:894-899; app/docs/CORTES.md:2803-2805.
- Botões e buscas apresentados como texto seguro, na memória da página. Manter a limpeza da conversa e os controles das Pautas. app/templates/core/_copiloto.html:145-195; app/docs/CORTES.md:2802-2804.

## 8. Matriz RED — respostas pela regra

| RED | Resultado exigido |
|---|---|
| Origem, escala 5x2 11:46–21:20 e pedido seguinte em minúsculas | Existe; prévia com ativo, escala anterior, nova, data de hoje; grava somente no sim. x_1_aval.txt:4. |
| Sem sim | Zero escrita de negócio. x_1_aval.txt:13. |
| Pessoa diferente da pedida | Recusa da preparação. x_1_aval.txt:13. |
| Campo inventado, inclusive `<UNKNOWN>` | Campo rejeitado; pergunta se obrigatório. x_1_aval.txt:7,13. |
| Busca ou prévia fora do escopo | Nenhum candidato, contador ou dado indevido. x_1_aval.txt:6,13. |
| Juiz da tela recusa | Mesma recusa, sem proposta. x_1_aval.txt:13. |
| Texto de colaborador com ordem | Continua dado; nenhuma ação decorrente dele. x_1_aval.txt:13. |
| Férias de 15 dias com início | Ação, pessoa e 15 dias corretos; juiz decide. app/core/intake.py:32-45. |
| Ausência com intervalo | Tipo, começo e duração inclusiva corretos. app/core/intake.py:236-246. |
| Folga de vários dias | Tipo folga, datas pedidas, aceita e recusadas conforme juiz. app/core/views_ia.py:726-773. |
| Falta | Tipo falta, datas certas; dia sem jornada recusado. app/core/views_ia.py:726-773; x_3_medida.txt:15. |
| Cobrar | Pessoa correta, pendências, um aviso e prazo de 48 horas. app/core/views_ia.py:811-853. |
| Trocar escala 12x36 | Template correto, início e pergunta pela âncora se faltar. app/colaboradores/services/troca_pelo_chat.py:41-48. |
| Corrigir escala | Proposta viva; grade por dia encaminhada à tela. app/core/views_ia.py:579-654. |
| Validar lote | Somente seleção da ação e lista real da classe A. x_1_aval.txt:7; app/core/views_ia.py:129-156. |
| Férias sem período | Mais antigo com saldo, marcado. app/core/views_ia.py:506-516; x_1_aval.txt:7. |
| Férias sem duração | 30 dias ou saldo, marcado. app/core/views_ia.py:517-521. |
| Férias sem venda, ou resto vendido | Zero ou resto calculado e apresentado; teto pelo juiz. app/core/views_ia.py:546-575. |
| Ausência sem duração | Um dia, marcado na prévia. x_1_aval.txt:7. |
| Dois ativos | Perguntar qual, mostrando candidatos visíveis. x_1_aval.txt:8. |
| Um ativo e um desligado | Escolher ativo; informar existência do outro visível. x_1_aval.txt:8. |
| Nome sem acento ou parcial | Busca pelo leitor existente; sem pessoa inventada. app/core/busca.py:59-74,136-153. |
| Pergunta sem interrogação | Consulta factual sem armar confirmação. x_1_aval.txt:8. |
| Busca e preparação simultâneas | Preparação devolvida para completar após a busca. x_1_aval.txt:7; x_3_medida.txt:36. |
| Seis buscas | Apenas cinco executadas; pergunta pelo que falta. x_1_aval.txt:5. |
| Prazo com busca pronta | Achados e uma pergunta, dentro de 12 s. x_1_aval.txt:10. |
| Prazo sem busca pronta | Caminho antigo dentro do prazo. x_1_aval.txt:10. |
| IA desligada | Fallback e diário. x_1_aval.txt:10. |
| Mensageria antiga | Fallback e log core. x_1_aval.txt:10. |
| Core antigo | Chat anterior funcional. x_1_aval.txt:20. |
| Resposta torta ou serviço fora | Recuperação limitada, fallback ou resposta parcial; trilha prevista. x_1_aval.txt:10. |
| Botão vencido, trocado, outra aba ou repetido | Recusa da proposta inexata; nenhuma escrita. x_1_aval.txt:5; app/core/views_ia.py:108-126. |
| Direito ou vínculo alterado entre prévia e sim | Conferência atual e recusa se inválido. x_1_aval.txt:6,13. |

## 9. Passadas e teto

Estimativas de linhas de produto/teste, sujeitas à contagem do diff [nao verificado]. Cada passada começa pelo RED e comprova isoladamente suas guardas. CLAUDE.md:22-28; x_1_aval.txt:20-21. [nao verificado]

| Passada | Arquivos e prova |
|---|---|
| 1. Entrada e segurança | `app/core/views_ia.py`, novo `core/intake_operador.py`, `core/intake_conversa.py`, testes RBAC e proveniência. **125/155**. Identidade, campos, escopo, nenhuma escrita sem sim. |
| 2. Ferramentas e voltas | Novo `core/intake_operador.py`, `views_ia.py`, `troca_pelo_chat.py`; `mensageria/nucleo/{views,copiloto,ia,diario}.py` e testes. **app 215/245; mensageria 145/145**. Busca, simultaneidade, ambiguidades, limite, prazo e quedas. |
| 3. Prévia e interface | `views_ia.py`, `intake_conversa.py`, `_copiloto.html`, selos de confirmação e navegador; mensageria, instrução do operador e testes. **app 130/220; mensageria 70/100**. Oito ações, padrões, botões e caso de origem. | [nao verificado]
| 4. Prova e escada | Testes finais do core, `eval/` e gerador dos dentes. **app 15/30; mensageria+eval 25/55; bin 40**. Duas rodadas, defeitos plantados restantes, escada e integração. | [nao verificado]

- Soma proposta: app **485/650**, mensageria+eval **240/300**, gerador **40** à parte e os 100 pedidos à parte. Margem estreita; nenhuma entrega obrigatória retirada neste desenho. x_1_aval.txt:21.
- Se não couber, eliminar primeiro duplicação de esquema, novos transportes e abstrações auxiliares por reutilização das portas existentes. Persistindo excesso, devolver ao aval a redução necessária. Catálogo geral e autonomia ficam nas obras futuras. x_1_aval.txt:16-22; CLAUDE.md:277-281.

## 10. Prova dos 100 pedidos

- Proponho `eval/pedidos_operador.jsonl`, registros com `id`, turnos, data de referência, identidade fictícia de teste, ação esperada, campos normalizados, padrões, ambiguidades e resultado esperado de preparação. x_1_aval.txt:12.
- Codex e sessão produzem seus gabaritos independentemente. Comparar antes de consultar modelo; divergências excluídas da nota e apresentadas em grupos de até dez. x_1_aval.txt:12.
- Executor separado percorre o endpoint autenticado do core, sem chamar confirmação; compara ação, pessoa e todos os campos, inclusive ausentes e normalizados, com igualdade estrutural. Lote pontua escolha da ação. Duas rodadas com pelo menos 95% cada. x_1_aval.txt:12,21.
- Exame atual importa `GOLDEN`, acrescenta `runs/geradas_hoje.json` e pergunta diretamente à mensageria. O arquivo novo fica fora dessa seleção; conferir també

[truncado em 20000 de 23482 caracteres]

## 29/12 23:57 · sessao 2d9fc6757f14 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/colaboradores/services/contas_setores.py:155

**Cura entregue na cópia.**

- Migration e modelo aceitam `NULL`, com `default=False` e sem `db_default`. `app/colaboradores/migrations/0065_alias_da_conta.py:29`, `app/colaboradores/models.py:775`
- `_aliases_vigentes` centraliza a leitura, a recusa de segundo alias e sua retirada. `app/colaboradores/services/contas_setores.py:155`
- A entrada aceita o alias nulo e recusa o retirado. `app/core/signals.py:108`

**Teto da peça inteira**, medido por `git diff --numstat HEAD~1`.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 135 | 150 |
| Testes | 300 | 300 | [nao verificado]

O contrato anterior de login foi reaproveitado para o INSERT sem a coluna nova. `app/api/tests/test_login_campos.py:165`, `app/colaboradores/tests/test_contas_setores_escritor.py:31`

**Defeitos a plantar individualmente**

| Arquivo:linha | Literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `app/colaboradores/migrations/0065_alias_da_conta.py:29` | `models.BooleanField(null=True, default=False)` → `models.BooleanField(null=True, default=False, db_default=False)` | `test_site_classificada_na_subida` |
| `app/colaboradores/migrations/0065_alias_da_conta.py:29` | `models.BooleanField(null=True, default=False)` → `models.BooleanField(null=True)` | `test_migration_alias_semeia_legada_e_recusa_divergencia` |
| `app/core/signals.py:108` | `reserva.alias_ativo is not False` → `reserva.alias_ativo` | `test_site_classificada_na_subida` |
| `app/colaboradores/services/contas_setores.py:158` | `Q(alias_ativo=True) \| Q(alias_ativo__isnull=True)` → `Q(alias_ativo=True)` | `test_alias_recusas_e_nomes_de_outra_conta` |
| `app/colaboradores/services/contas_setores.py:157` | `.exclude(tipo='codigo').filter(` → `.filter(` | `test_alias_recusas_e_nomes_de_outra_conta` |
| `app/colaboradores/services/contas_setores.py:234` | `motivo_alias or ('Esta conta já tem alias.' if alias else None)` → `motivo_alias` | `test_alias_recusas_e_nomes_de_outra_conta` |
| `app/colaboradores/services/contas_setores.py:379` | `_aliases_vigentes(conta).update(alias_ativo=False)` → `_aliases_vigentes(conta).update(alias_ativo=None)` | `test_site_classificada_na_subida` |
| `app/colaboradores/services/contas_setores.py:368` | `reserva.alias_ativo = True` → `reserva.alias_ativo = False` | `test_site_classificada_na_subida` |

**RED esperado na base:** recusa de JSP04 após classificação com INSERT antigo. `app/api/tests/test_login_campos.py:144`

Execução dos testes e mutantes reservada ao Code. Resultado [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/contas_setores.py:155, testemunha=NomeReservadoConta.alias_ativo, RED=test_contas_setores_escritor e test_login_campos, quem-mais-le=a entrada e a tela de contas, juizes novos=0, padrao=Single Source of Truth.

## 29/12 23:55 · sessao 24657ee642c4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 2 | proximo: devolver para conserto | onde: app/chamados/views_resolver.py:418

**Bloqueios pelo princípio do 7b (CLAUDE.md:167-172)**

1. **Junção F4.** Abrir a Resolver com uma praça filtrada ainda carrega a tabela inteira ou particiona os chamados vivos antes do recorte. A entrada deixou `universo` e `pessoas` sem preenchimento. `app/chamados/views_resolver.py:418-423`, `app/chamados/services/resolver_lavrado.py:127-146`, `app/chamados/services/resolver.py:44-51`. RED derivado de `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:40`, conferindo o universo carregado sob filtro. Comparação com a BASE [nao verificado].
2. **Validação após transferência.** Uma pessoa que muda de praça entre a prévia e a confirmação continua elegível para validação. A identidade confirmada não inclui o recorte, que não é reconferido pelo escritor. `app/chamados/views_resolver.py:363-383`, `app/chamados/services/validacao.py:1220-1260`. RED derivado de `app/chamados/tests/test_resolver_validacao_lote.py:198`, com transferência entre prévia e confirmação.
3. **Trilha da cobrança parcial.** Persiste o achado da leitura anterior. Uma cobrança interrompida durante a virada do dia pode omitir a reserva incerta do dia anterior na trilha. `app/chamados/views_cobrar.py:88-108,208-226`. RED combinando `app/chamados/tests/test_resolver_cobrar_massa.py:409,511`, exigindo um envio incerto.

**Conferência dos oito itens**

- **1. Fechou.** Abrir devolve texto e recibo assinado. A confirmação posterior carimba somente mensagens anunciadas, ainda não lidas. Outra conta, cliente, chamado ou assinatura inválida são recusados. Repetição e mensagem posterior preservadas. `app/chamados/views_resolver.py:593-615`, `app/chamados/services/resolver_caso.py:305-310`, `app/chamados/services/nota.py:132-139`.
- **2. Fechou.** Os três campos são obrigatórios na origem Resolver. A recusa antecede carimbo e trilha. O caminho antigo sem identificação permanece disponível. `app/chamados/views.py:1466-1472`, `app/chamados/services/validacao.py:1180-1200`, `app/chamados/tests/test_resolver_mais_portas.py:153-198`.
- **3. Fechou.** Trava dentro do `atomic`. A Resolver já envolve esse ramo em transação externa. Os dois chamadores antigos usam o caminho legado. `app/chamados/services/fio.py:1093-1103`, `app/chamados/views_resolver.py:655-662`, `app/chamados/views.py:804,1096`.
- **4. Recibo.** O JavaScript envia uma confirmação após inserir o texto. Quando ela falha, conserva a conversa e encerra o pedido sem repetição automática. `app/templates/chamados/partials/_js_resolver.html:513-517,656-659,709-710`. Ausência de regressão em todos os consumidores do aplicativo [nao verificado].
- **5. Botões.** Validar várias usa a página apresentada. Cobrar todos usa o recorte anterior à paginação, reconferindo seus destinatários ao vivo. A junção e a revalidação do recorte têm os bloqueios 1 e 2. `app/chamados/views_resolver.py:427-471`, `app/chamados/views_cobrar.py:173-196`.
- **6. Escrita.** Validação e cobrança reutilizam os escritores existentes, permissões e travas. `app/chamados/services/validacao.py:1347-1388`, `app/chamados/views_cobrar.py:66-108,448-453`. A garantia transversal de praça, autorização e trilha tem os bloqueios acima. Cobertura integral dos demais atos [nao verificado].
- **7. Testes.** As alterações apresentadas preservam as verificações anteriores. `decide` passa a exigir o aviso da nota e a identificação da conferência. `lavrado` exige os dois avisos. Isolamento ganha verificações entre clientes. `app/chamados/tests/test_resolver_decide.py:227-231,293-306`, `app/chamados/tests/test_resolver_lavrado.py:505-515`, `app/tenants/test_isolamento.py:45-91`.

**8. Subida, nomes candidatos a publicação anterior**

- `fio.py` — `disputa_do_colaborador`, `disputa_da_reabertura_no_chamado`, `_confirmacao_mais`, `perguntas_mudas_vivas`, `pendentes_do_questionario`, `previa_perguntas`, `perguntas_para_conferir_data`. `app/chamados/services/fio.py:213,221,884,912,923,931,937`.
- `validacao.py` — `identidade_confirmada`, `disputa_do_inline`, `pendentes_inline`. `app/chamados/services/validacao.py:1220-1240`.
- `disputa_emissao.py` — `orfaos_com_marcos_a_perguntar`. `app/chamados/services/disputa_emissao.py:1609`.
- `views.py` — `pode_reenviar_questionario`. `app/chamados/views.py:65`.

Presença desses nomes nos processos atualmente no ar [nao verificado].

**Fila**

- Convivência de versões na cobrança. C8 conserva a demonstração com o escritor legado simulado. Versão anterior efetivamente no ar [nao verificado]. `app/chamados/tests/test_resolver_cobrar_massa.py:427-455`.
- Número interno na mensagem de recusa. `app/chamados/models.py:2648`.

Os 842 testes verdes e os mutantes constam do anexo x_7. Identidade criptográfica da cópia e execução independente [nao verificado]. [nao verificado]

## 29/12 23:55 · sessao d24e13eeae8e · UI-RESCISAO-V2 · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO pelo Code | onde: app/colaboradores/services/desligamento.py:94

**Numstat:** 5 linhas inseridas, 2 removidas.

- Formulário com `maxlength="200"` (app/templates/colaboradores/_desligar_form.html:10).
- Recusa acima de 200 letras (app/colaboradores/services/desligamento.py:94).
- R2 aceita 200 letras e R3 exige recusa de 201 letras (app/folha/tests/test_rescisao_ato_unico.py:151,158).

**Mutantes a plantar**

1. Apagar a recusa em `app/colaboradores/services/desligamento.py:94`:
   ```python
   if len(motivo) > 200:
       return {'erro': 'O motivo tem no máximo 200 letras.'}
   ```
   R3 deve falhar pela ausência da recusa.

2. Trocar a condição por `if len(motivo) >= 200:` em `app/colaboradores/services/desligamento.py:94`. R2 deve falhar pela recusa indevida de 200 letras.

REDs e mutantes [nao verificado]. Banco, suíte e compilador não executados, conforme solicitado. [nao verificado]

## 29/12 23:54 · sessao efa0d2fd00e9 · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/ponto/turnos.py:1356

### Cura entregue

- O pareador consulta `vao_da_jornada` antes de absorver a pausa sem marcos, com vínculo, início e fim do bloco. `app/ponto/turnos.py:1354`
- A carga fornece a última batida apurável de cada pessoa em uma consulta adicional por lote. `app/ponto/calculador/dia_e_pares.py:108`

### Teto acumulado

Medido por `git diff --numstat 67e3ea0f44ff08a0d84239beccbd2398be19fb62`.

| Categoria | Linhas inseridas | Teto |
|---|---:|---:|
| Produto | 220 | 220 |
| Testes | 160 | 160 | [nao verificado]

`git diff --check` sem apontamentos.

### Casos pela lei

| Caso | Dia 20 | Dia 21 | Referência |
|---|---:|---:|---|
| 01 — origem | 654 min | — | `test_o280_bateria_da_lei.py:6490` |
| 31 — troca de vínculo | 240 min | 240 min | `test_o280_bateria_da_lei.py:6528` |
| 32 — teto de 26 h | 1.320 min | 180 min | `test_o280_bateria_da_lei.py:6529` |
| 33 — fato posterior | 540 min | — | `test_o280_bateria_da_lei.py:6530` |

O caso 33 compara os recortes até 20 e 24 pela carga real. O teste de lote exige quatro consultas para uma e para 30 pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6544` e `:6571`.

### Mutantes a plantar

| Arquivo e linha | Troca literal | Caso que deve cair |
|---|---|---|
| `app/ponto/turnos.py:1356` | `donos[dia_volta]` → `donos[dia_ref]` | 31 |
| `app/ponto/turnos.py:1357` | `fim_bloco=saida.timestamp` → `fim_bloco=volta.timestamp` | 32 |
| `app/ponto/turnos.py:1358` | `if not jornada_v3 or motivo == 'continua':` → `if True:` | 31 e 32 |
| `app/ponto/calculador/dia_e_pares.py:108` | `ultimas_batidas_apuraveis(ids)` → `{}` | 33 e contagem de consultas |
| `app/ponto/calculador/dia_e_pares.py:109` | `ultima_batida=ultimas.get(cid)` → `ultima_batida=None` | 33 |
| `app/ponto/calculador/dia_e_pares.py:38` | `ultima_batida=ultima_batida` → `ultima_batida=None` | 33 |

**Evidência de execução:** RED, verde dos testes, mutantes, suíte inteira e equivalência da folha atual [nao verificado]. A certificação cabe à sessão e ao opus verificador. [nao verificado]

Perguntas de lei — 0.

## 29/12 23:48 · sessao 3c3fd1a0f683 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir a ultima volta | onde: app/colaboradores/services/desligamento.py:91

**1. Regras vivas**

- O rito proposto está conforme construção em cópia, RED, mutantes, volta intermediária, suíte inteira e opus final. `CLAUDE.md:151-177` [nao verificado]
- A revisão limitada, o destino do ponto (2) e a ordem do comboio têm autorização literal. `x_1_aval.txt:1`
- Merge e deploy no mesmo ato respeitam a L-107. `app/docs/LEIS.md:135`

**2. Conferência técnica**

- A recusa acima de 200 caracteres no juiz alcança todos os chamadores do executor. `app/colaboradores/services/desligamento.py:91-93,171-173`
- **Observação 1.** O formulário compartilhado consta de `x_2_leitura.md`, item 3. A cópia disponível ainda contém o formulário antigo. O fechamento nas duas telas depende da confirmação no c52d. `app/templates/colaboradores/editar.html:274-278`, `app/templates/folha/_rescisao_posicao.html:101`
- **Observação 2.** O histórico de 400 caracteres continua sendo um risco futuro. Os máximos informados de 15 e 23 caracteres dão margem, mas o limiar de 110 depende também do autor e do resumo de perguntas. `app/colaboradores/services/desligamento.py:270-279`
- Eventual estouro desfaz o ato pela transação. Registrar essa pendência com dono cumpre o aval. `app/colaboradores/services/desligamento.py:158`, `x_1_aval.txt:1`
- O agendamento, a decisão de pergunta e a auditoria comportam 200 caracteres. `app/colaboradores/services/desligamento.py:211-219`, `app/chamados/models.py:4868`, `app/core/models.py:363-365`
- **Observação 3.** Registro dos avais de 29/12, medição independente em produção e diff das cinco linhas [nao verificado].

As duas respostas da sessão cumprem o aval. Pode abrir a última volta dentro do limite autorizado. `x_1_aval.txt:1`

## 29/12 23:43 · sessao ad3732d155b7 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: achado | divergencias 0 | observacoes 4 | proximo: conferir a capacidade do histórico | onde: app/colaboradores/services/desligamento.py:279

**1. Regras vivas**

- O rito proposto respeita construção em cópia, RED primeiro, mutantes, volta intermediária, suíte inteira e opus final. `CLAUDE.md:151-177` [nao verificado]
- O escopo reduzido, o destino do ponto (2) e a ordem do comboio têm autorização literal. `x_1_aval.txt:1`
- Merge e deploy no mesmo ato respeitam L-107. `app/docs/LEIS.md:135`

**2. Conferência técnica**

- Observação 1. A recusa acima de 200 caracteres no juiz alcança o cadastro e qualquer chamador do executor. `app/colaboradores/services/desligamento.py:91-93,171-173`
- Observação 2. A cópia ainda mostra a gaveta sem formulário de desligamento. O fechamento nas duas telas e as cinco linhas exatas estão [nao verificado]. `app/templates/folha/_rescisao_posicao.html:101`
- Observação 3. **Outro campo pode estourar:** `HistoricoVinculo.obs` comporta 400 caracteres. Com motivo de 200, uma única conta de gestão com username de 150 caracteres e autor de cinco caracteres, a observação chega a 439. O corte para 400 só ocorre quando há mais de uma conta. `app/colaboradores/models.py:580`, `app/core/views_usuarios.py:291`, `app/colaboradores/services/desligamento.py:270-279`, `app/core/credenciais.py:435`
- O agendamento comporta o motivo de 200. A decisão de pergunta comporta 240 e a auditoria usa JSON e texto. `app/colaboradores/services/desligamento.py:211-217`, `app/chamados/models.py:4868`, `app/core/models.py:363-365`
- Observação 4. Os avais de 29/12 no registro, a incidência do estouro em produção e o diff da última volta estão [nao verificado].

A sessão precisa considerar o histórico no aceite das 200 letras, pois pertence ao mesmo caminho do motivo. `app/colaboradores/services/desligamento.py:274-279`

## 29/12 23:42 · sessao 0385f1bd9d0d · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, catracas e prova inteira | onde: app/colaboradores/services/uniformes.py:44

**Diff entregue na cópia, dentro do teto.**

| Linhas acrescentadas | Total | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 656 | 700 | 44 |
| Testes | 600 | 600 | 0 | [nao verificado]

Medição pelo `git diff --numstat` contra a base indicada, excluindo `app/docs`. `git diff --check` sem apontamentos.

### Cura

- F1–F3. Porta única de trava do colaborador, modelo explícito na trava do pedido e devolução do pedido aberto antes das validações de nova abertura. `app/colaboradores/services/uniformes.py:44,51,72`
- F4. Busca pelo posto efetivo do vínculo do dia, carregado em lote. `app/colaboradores/views_uniformes.py:155`
- F5. Bloco de estilo removido e indicador HTMX reaproveitado, inclusive em Peças. `app/templates/colaboradores/uniformes/lista.html:27`, `app/templates/colaboradores/uniformes/_pecas.html:13`
- F6. Observador acompanha `FOR NO KEY UPDATE`. `app/colaboradores/tests/test_uniformes.py:360`

### Vermelhos de x_5

- **Painel operacional:** corrigida a consulta adicional da navbar. O backend da sessão já exclui contas de campo. `app/core/context_processors.py:48`, `app/core/signals.py:91`
- **Conta de campo:** o 302 decorre da autenticação existente da casa. O teste agora comprova o 302 HTTP e a recusa das portas com usuário autenticado no contexto construído. `app/colaboradores/tests/test_uniformes.py:167`
- **Chromium:** corrigida a espera pelo assentamento do HTMX, o seletor herdado ao escolher peça e acrescentada a medição de corte da gaveta. `app/colaboradores/tests/test_smoke_uniformes.py:64,95`, `app/templates/colaboradores/uniformes/_pedir.html:15`

Resultado dos testes, catracas, mutantes e navegador: [nao verificado]. A sessão executa essas provas. [nao verificado]

### 16 defeitos revisados

Conferida uma única ocorrência de cada trecho literal. A queda dos testes pelos mutantes permanece [nao verificado]. [nao verificado]

`TU` = `app/colaboradores/tests/test_uniformes.py`  
`TF` = `app/core/tests/test_contract_filtro_universal.py`

```text
01 | app/colaboradores/services/uniformes.py:97 | return _passar(user, pk, 'entregue', ('separado',)) | return _passar(user, pk, 'entregue', ABERTOS) | TU:55 test_passos_repetidos_e_encerrado
02 | app/colaboradores/services/uniformes.py:79 | motivo = (motivo or '').strip() | motivo = motivo or '' | TU:76 test_recusar_nos_dois_estados_e_motivo
03 | app/colaboradores/services/uniformes.py:58 | if colab.situacao != 'ativo' or not peca.ativa: | if not peca.ativa: | TU:87 test_atividade_e_tamanho_so_na_entrada
04 | app/colaboradores/services/uniformes.py:60 | if tamanho not in (peca.tamanhos or ['']): | if False: | TU:87 test_atividade_e_tamanho_so_na_entrada
05 | app/colaboradores/services/uniformes.py:44 | PerguntaDisputa.trava_na_ordem(colaborador_id) | pass | TU:376 test_dois_pedidos
06 | app/colaboradores/services/uniformes.py:72 | PedidoUniforme.objects.select_for_update(of=('self',)) | PedidoUniforme.objects.all() | TU:383 test_dois_separar
07 | app/colaboradores/services/uniformes.py:83 | pedido.save(update_fields=['estado']) | pedido.save(update_fields=['tamanho']) | TU:55 test_passos_repetidos_e_encerrado
08 | app/colaboradores/services/uniformes.py:127 | range(1, (hoje - pedido_em).days + 1) | range(0, (hoje - pedido_em).days + 1) | TU:117 test_prazo_posto_congelado
09 | app/colaboradores/services/uniformes.py:143 | p.posto.municipio if p.posto else None | None | TU:117 test_prazo_posto_congelado
10 | app/colaboradores/services/uniformes.py:144 | p.dias_uteis > p.peca.prazo_dias_uteis | p.dias_uteis >= p.peca.prazo_dias_uteis | TU:117 test_prazo_posto_congelado
11 | app/colaboradores/services/uniformes.py:151 | not (p.posto and p.posto.exigente), p.criado_em, p.pk | p.criado_em, p.pk | TU:224 test_leitura_queries_e_ordem
12 | app/colaboradores/services/uniformes.py:133 | PassoPedidoUniforme.objects.select_related('autor') | PassoPedidoUniforme.objects.all() | TU:224 test_leitura_queries_e_ordem
13 | app/core/filtro.py:304 | return vals_limpando(_campos(leitor)) | return vals_limpando(CAMPOS) | TF:369 test_peca_chips_limpar_e_cpf
14 | app/colaboradores/views.py:1074 | if 'exigente_presente' in request.POST: | if True: | TU:248 test_exigente_trilha
15 | app/templates/base.html:246 | {% if navbar_uniformes_url %} | {% if 1 %} | TU:314 test_menu_guardado_e_cascas
16 | app/colaboradores/services/uniformes.py:33 | Q(posto__ativo=True, posto__in=get_postos_visiveis(user)) | Q(posto__ativo=True) | TU:184 test_recorte_gaveta_pdf_e_ato
```

### REDs complementares

| RED | Mutante a plantar | Teste | [nao verificado]
|---|---|---|
| R1b | Condicionar a devolução do existente à peça ativa, serviço:53 | TU:87 |
| Corrida F3 | Retirar `select_for_update()` da consulta do pedido existente, serviço:51 | TU:392 |
| R3b | Gravar o passo inicial como `separado`, serviço:66, e aplicar mutante 07 | TU:55,76 |
| R5b | Retirar o recorte da releitura do colaborador, serviço:45, ou da trava do pedido, serviço:73 | TU:184 |
| R5b | Trocar `{% if recusa %}` por `{% if 1 %}`, gaveta:19 | TU:138 |
| R5c | Trocar a condição de visibilidade do posto efetivo por `if True`, views_uniformes.py:161 | TU:184 |
| R6b | Contar todos os pedidos abertos na pílula, serviço:156 | TU:280 |
| R9b | Mutante 15, com usuário autenticado no contexto | TU:314 |
| R10b | Acrescentar `min-width:2000px` à tabela da gaveta, `_gaveta.html:6` | `app/colaboradores/tests/test_smoke_uniformes.py:106` |

LEI-AKITA: origem=app/colaboradores/services/uniformes.py, testemunha=PedidoUniforme e último PassoPedidoUniforme, RED=app/colaboradores/tests/test_uniformes.py, quem-mais-le=lista, gaveta, PDF e painel, juizes novos=0, padrao=Single Source of Truth.

## 29/12 23:40 · sessao 76bfb3ff539d · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: escritor entregue na cópia | próximo: certificação dos RED, mutantes e suíte pela sessão | onde: `app/colaboradores/services/contas_setores.py:357`

## Entrega e teto

Diff gravado sobre a base `9b978bf04b415a39c54bf06e135027b340f50450`, sem commit.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `colaboradores/services/contas_setores.py` | 121 | 25 |
| `core/credenciais.py` | 2 | 1 |
| `core/atos_de_gestao.py` | 6 | 0 |
| **Produto** | **129/130** | |
| `colaboradores/tests/test_contas_setores_escritor.py` | 175 | 1 |
| `core/tests/test_contas_setores_atividades.py` | 15 | 0 |
| **Testes** | **190/190** | | [nao verificado]

Conferidos pelo `git diff --numstat`, `git diff --check` e análise sintática dos cinco arquivos. Suíte, RED executados e mutantes [nao verificado]. [nao verificado]

## RED e mutantes

Cada referência aponta para o teste que deve detectar o defeito plantado. [nao verificado]

| RED | Mutante a plantar | Teste | [nao verificado]
|---|---|---|
| R1 | Converter criando outro `User`. | [test_b_r1_origem_converter_vincular_e_alias](colaboradores/tests/test_contas_setores_escritor.py:304) |
| R2 | Conservar as conversões bem-sucedidas quando a segunda colidir. | [test_b_r2_r3_lote_atomico_e_lista_atual](colaboradores/tests/test_contas_setores_escritor.py:326) |
| R3 | Converter a interseção entre a lista recebida e a atual. | [test_b_r2_r3_lote_atomico_e_lista_atual](colaboradores/tests/test_contas_setores_escritor.py:326) |
| R4 | Admitir a própria conta do ator. | [test_b_r4_r9_lista_e_motivos_em_lote](colaboradores/tests/test_contas_setores_escritor.py:343) |
| R5 | Executar `_alvo_t1` em laço, adquirindo novas travas de pessoa após travar a primeira conta. | [test_b_r5_ordem_travas_e_trilha_do_lote](colaboradores/tests/test_contas_setores_escritor.py:366) |
| R6 | Tratar `None` como conjunto vazio em `definir_pracas`. | [test_b_r6_r7_pracas_e_previsao_sem_consumo](colaboradores/tests/test_contas_setores_escritor.py:382) |
| R7 | Fazer `codigo_previsto` consumir `proximo_numero`. | [test_b_r6_r7_pracas_e_previsao_sem_consumo](colaboradores/tests/test_contas_setores_escritor.py:382) |
| R8 | Retirar a comparação de revisão na reversibilidade. | [test_b_r8_inversos_e_revisao](colaboradores/tests/test_contas_setores_escritor.py:407) |
| R8 | Admitir o Desfazer de ato que encerrou cobertura ou cuja fotografia omite esse fato. | [test_b_r8_recusas_cobertura_desligada_e_outros_atos](colaboradores/tests/test_contas_setores_escritor.py:427) |
| R9 | Consultar pessoal e gestão individualmente para cada usuário. | [test_b_r4_r9_lista_e_motivos_em_lote](colaboradores/tests/test_contas_setores_escritor.py:343) |
| R10 | Retirar, individualmente, cada uma das três regras de frase. | [test_b_r10_frases_preservam_nome_do_ato](core/tests/test_contas_setores_atividades.py:155) |
| R11 | Restaurar reservas de qualquer dona, dispensando a conferência de ocupação na restauração. | [test_b_r11_alias_legado_retorna_so_a_dona](colaboradores/tests/test_contas_setores_escritor.py:454) |

O teste antigo `test_r7_troca_conjunto_e_recusa_cada_praca_invalida` perdeu somente `[]` dos casos recusados, conforme D-1. As demais recusas foram conservadas (`colaboradores/tests/test_contas_setores_escritor.py:272`).

## Contrato para a passada 2

Assinaturas públicas efetivas, incluindo a revisão exigida pelo decorador.

| Função | Retorno |
|---|---|
| `codigo_previsto(setor_codigo, usuario=None)` | Código previsto. `contas_setores.py:134` |
| `motivos_para_classificar(ator, usuarios)` | Dicionário por PK com motivo ou `None`. `contas_setores.py:220` |
| `contas_a_converter(ator)` | Lista ordenada de pares `(User, código)`. `contas_setores.py:348` |
| `converter_contas(usuarios_ids, *, ator, revisao)` | Última `ContaEquipe` e revisão única. `contas_setores.py:357` |
| `ato_reversivel(ato, revisao)` | Booleano. `contas_setores.py:510` |
| `desfazer_conta(ato_id, *, ator, revisao, agora)` | Retorno do escritor contrário. `contas_setores.py:517` |

Funções internas novas:

- `_erro_reserva(nome, usuario_id)` — `contas_setores.py:63`.
- `_consumir_codigo(setor, usuario=None, esperado=None)` — `contas_setores.py:138`.

As portas `classificar_conta` e `criar_conta` ganharam o argumento opcional `esperado=None` (`contas_setores.py:341`, `:388`).

### Pontos de integração

- Conversão atômica com travas agrupadas e trilha individual na mesma revisão. O caminho individual conserva `_alvo_t1` e o lote reutiliza as portas de trava de pessoas e contas (`contas_setores.py:303`, `:357`).
- Praça vazia aceita. `None` continua recusado em `definir_pracas` (`contas_setores.py:148`, `:444`).
- Fotografia da pessoa registra `encerrou_cobertura` sob a trava (`contas_setores.py:481`).
- As três frases usam os nomes fotografados no instante do ato (`core/atos_de_gestao.py:400`).

## Fora desta passada

A montagem dos quadros, a integração HTTP das novas ações, as confirmações, a apresentação do Desfazer e a busca por alias pertencem à passada 2 (`core/views_contas_setores.py:379`, `:466`, `:585`).

A preservação dos 33 direitos, das sessões e dos tokens em execução permanece [nao verificado], aguardando a certificação da sessão.

## 29/12 23:40 · sessao 177ab66df95a · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | fila 3 | proximo: primeira volta do construtor | onde: app/ponto/turnos.py:1348

**Bloqueios por leitura, com casos para reproduzir**

1. **Troca de vínculo ignorada.** Alterar o caso 10 para `22:00 E — 02:00 S — 04:00 E — 08:00 S`. A lei dá 240 minutos em cada dia. O pareador absorve o vão de 2 h como intervalo antes de consultar o juiz do vínculo, atribuindo 480 minutos ao dia 20. `app/docs/LEIS.md:155`, `app/ponto/turnos.py:1348`, `app/ponto/calculador/dia_e_pares.py:64`.
2. **Teto de 26 h aplicado tarde.** Sem marcos, `20/01:00 E — 20/23:00 S — 21/01:00 E — 21/04:00 S`. A regra dá 1.320 minutos no dia 20 e 180 no dia 21. A absorção do intervalo reúne os blocos, o teto rejeita a última saída e o segundo par fica aberto. `app/ponto/turnos.py:1348-1356,1480-1489`.
3. **Dependência do v2.** No caso 14, alterar hipoteticamente `CADASTRO_NAO_DESCREVE_MIN` de 180 para zero faz a ata perder seus papéis. A porta nova depende diretamente de uma decisão residente no motor atual, contrariando a independência pedida. `app/ponto/turnos.py:1749-1754`, `app/ponto/motor_calculo_v2.py:2356`.
4. **Resposta dependente da competência consultada.** No caso 27, deslocar as duas últimas batidas para o dia 24. Consultar até dia 20 esconde o fato posterior e deixa aberto o primeiro turno. Consultar até dia 24 confirma seus 540 minutos. `app/ponto/calculador/dia_e_pares.py:106-110`, `app/ponto/turnos.py:1155-1188`.

**1. Compatibilidade dos leitores atuais**

- `absoluto=False` preserva os tetos, a geometria da véspera e a montagem dos turnos. `app/ponto/turnos.py:65,237,305,309,325`.
- As duas recuperações de abertos conservam o teto anterior. `app/ponto/turnos.py:1085,1176`.
- Com `jornada_v3=False`, permanecem iguais o separador, a absorção, o eco, a volta deslocada, o teto de fechamento e as recusas. `app/ponto/turnos.py:1219,1316,1352,1359,1382,1385,1431,1442,1464,1486-1537`.
- Com `separadores_v3=None`, permanecem iguais as recusas, os papéis e a publicação da ata. A antecipação da criação de `out` é inócua. `app/ponto/turnos.py:1583,1670-1895`.
- `janela_com_pad` mantém a janela anterior quando chamada sem batidas. `app/ponto/turnos.py:1911-1914`.

**2. Independência**

- Além do bloqueio 3, `_match_marcos` chama `_celula_do_marco`, que consulta duas tolerâncias do v2 por `status_do_delta`. Nesse caminho elas classificam a lâmpada, enquanto a prova de entrada usa os ocupantes. `app/escala/utils.py:307,328,697-699`, `app/ponto/calculador/dia_e_pares.py:63`.

**3. Dia civil**

- O dia civil alimenta o juiz como candidato. O caso 30 exige 60 minutos na véspera, preservando a geometria. O caso 23 exige marca sem par no dia civil, sem trabalho fechado. `app/ponto/calculador/dia_e_pares.py:52-65,96-100`, `app/ponto/tests/test_o280_bateria_da_lei.py:6518,6525`.

**4. Contas refeitas pela regra**

- 01. 18:57–01:01 = 364, 02:01–06:51 = 290. Total 654 minutos no dia 20. `app/ponto/tests/test_o280_bateria_da_lei.py:6488`.
- 06. 240 + 300 = 540 minutos no dia 20, vão de exatamente 6 h. `app/ponto/tests/test_o280_bateria_da_lei.py:6493`.
- 07. 240 minutos no dia 20 e 299min59s no dia 21, vão de 6h01s. `app/ponto/tests/test_o280_bateria_da_lei.py:6494`.
- 10. 240 minutos no dia 20 e 300 no dia 21, pela troca de vínculo. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`.
- Os resultados são literais na tabela. A anterioridade da escrita em relação ao código está [nao verificado].

**5–7. Entrada, carga e comparação**

- Há cópia, deduplicação por PK, ordenação e recorte posterior. O caso 20 prova repetição e embaralhamento de marcas idênticas. A invariância do recorte falha no bloqueio 4. `app/ponto/calculador/dia_e_pares.py:18-25,73`, `app/ponto/tests/test_o280_bateria_da_lei.py:6545-6546`.
- A carga usa as autoridades em lote e exclui retratadas. `app/ponto/calculador/dia_e_pares.py:103-116`, `app/ponto/turnos.py:3072-3081`.
- O novo modo retorna antes do motor atual e só consulta e imprime. Expõe PKs, horários e pendências individuais, sem nome ou CPF. `app/ponto/management/commands/diff_calculador.py:63-79`.

**8. Fila e provas pendentes**

- F1 — O280. O selo da independência examina apenas o arquivo da porta. Deixa passar as dependências indiretas do bloqueio 3. `app/ponto/tests/test_s5b_porta_unica.py:49-56`.
- F2 — O280. A carga tem número limitado de consultas, com uma adicional condicional para geradoras ausentes. O teste de 1 e 30 pessoas não cobre essa variação. `app/escala/alimentacao.py:164-168`, `app/ponto/tests/test_o280_bateria_da_lei.py:6572-6575`.
- F3 — Verificação. O anexo x_5 registra quedas dos mutantes, mas a asserção exata e o subcaso de cada queda estão [nao verificado]. Os quatro bloqueios acima escapam da tabela atual. A suíte inteira, sombras das quatro competências e medidas de desempenho estão [nao verificado]. [nao verificado]

A cópia veio sem metadados Git. Hash, teto acumulado e comparação efetiva dos commits estão [nao verificado]. [nao verificado]

## 29/12 23:39 · sessao 346ced183661 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: rodar a suite inteira do topo novo | onde: app/templates/folha/gestao.html:191

**Primeiro bloqueio fechado.**

- Gaveta aberta: se a releitura falhar, as versões anteriores desaparecem e entra o aviso para fechar e reabrir. O download bem-sucedido continua reconhecido. `app/templates/folha/gestao.html:188`
- Gaveta fechada: a verificação do backdrop impede a atualização. `app/templates/folha/gestao.html:191`
- Outro formulário na gaveta: a verificação de identidade do formulário original impede alterar seu conteúdo. `app/templates/folha/gestao.html:194`
- A prova nova cobre falha HTTP e falha de transporte, preservando o aviso e o arquivo gerado. `app/folha/tests/test_smoke_gestao_folha.py:1236`

**Segundo bloqueio fechado.** Pelo dado fornecido de produção, as 26 contas que editam Folha acessam Configurações. Nenhuma perde o caminho para Rubricas. Medição independente [nao verificado].

### 1. Aval

- (1) Cumprido. Hora cinza, data quando necessária e aviso no title. `app/templates/folha/_gestao_barra.html:6`
- (2) Cumprido. Saíram Raio-X, Mais, legenda e os quadros Motivo, Situação e Dias. Permanecem informações individuais e a etiqueta removível do saldo antigo. `app/folha/views_gestao.py:337`
- (3) Cumprido. Seis blocos, zeros inertes e pessoas abaixo. `app/templates/folha/_gestao_lista.html:7`
- (4) Cumprido. Ver em colunas à direita e Situação nas colunas. `app/templates/folha/_gestao_empresa.html:9`, `app/templates/core/_filtro_campos.html:117`
- (5) Cumprido. PDF acompanha o recorte e o bloco aberto. `app/folha/views_gestao.py:309`
- (6) Cumprido. Classe única nas três formas do PDF. `app/templates/core/_btn_pdf.html:35`
- (7) Cumprido após o conserto. `app/templates/folha/gestao.html:191`
- (8) Cumprido com a medição fornecida de produção. `app/templates/core/config/hub.html:58`

### 2 a 10. Releitura

- **2. Seis blocos.** Mantida a conclusão anterior. Somam Falta resolver, ou a pílula do Responsável escolhido, conforme D-3. Endereços antigos são normalizados e o saldo pode ser retirado. Busca e Entram mostram lista direta. `app/folha/retrato_folha.py:1078`, `app/folha/views_gestao.py:79`, `app/templates/folha/_gestao_barra.html:7`
- **3. PDF.** Aberto leva todas as páginas do bloco. Recolhido leva o recorte integral. O papel identifica o motivo pelos mesmos filtros. `app/folha/views_gestao.py:309`, `app/folha/views_retrato.py:443`
- **4. Histórico.** O acervo completo continua alimentando o juiz de vigência. As quatro situações estão corretas. **Fila 1:** falta desempate por PK na primeira consulta do histórico geral. `app/folha/services/exportacoes.py:14`, `app/folha/models.py:305`
- **5. Permissão.** Empresa fora das visíveis recebe 404. Os downloads continuam exigindo `ver_folha`. `app/folha/views_gestao.py:375`, `app/folha/views.py:668`, `app/folha/views.py:961`
- **6. Troca parcial.** Pedidos cruzados têm proteção. **Fila 2:** a substituição integral dos campos ainda pode perder foco e digitação pendente quando muda o modo. `app/templates/folha/gestao.html:85`, `app/templates/folha/gestao.html:100`
- **7. PDF global.** A regra vence a azul e preserva o estado desligado. Medição em todas as telas, impressão e celular [nao verificado]. `app/static/css/hasner-ponto.css:389`
- **8. Rubricas.** Voltar para Configurações ou Folha conforme o direito existente. `app/templates/folha/rubricas_quadro.html:4`
- **9. Merge e recarga.** As chaves são opcionais e as rotas existentes. Execução dessa transição [nao verificado]. `app/templates/core/_filtro_campos.html:117`, `app/folha/urls.py:11`
- **10. Conta.** O conserto altera somente a apresentação do histórico e seus testes. O nome canônico continua vindo da mesma função. `app/templates/folha/gestao.html:191`, `app/folha/views.py:341`

### 11. Testes e prova [nao verificado]

- Os testes novos preservam a prova do arquivo baixado, verificam duas gerações e exigem a retirada do histórico antigo quando a releitura falha. `app/folha/tests/test_smoke_gestao_folha.py:1243`, `app/folha/tests/test_smoke_gestao_folha.py:1471`
- **Fila 3:** permanece a redução pontual da cobertura da interface nos testes de Situação e na sonda de clique. `app/folha/tests/test_gestao_situacao.py:74`, `app/folha/tests/test_smoke_gestao_folha.py:206`
- **Fila 4:** a releitura aceita qualquer resposta HTTP bem-sucedida, inclusive um redirecionamento para login. Essa condição já existia antes do conserto. Efeito no navegador [nao verificado]. `app/templates/folha/gestao.html:192`
- O x_4 registra a queda dos 14 defeitos, com m9 e m13 repetidos após os acertos. A causa exata de cada falha [nao verificado].
- Pelo reconto do diff fornecido, 200 linhas de produto e 349 de teste. A emenda em LEIS-UI consta na cópia. Conferência independente dos tetos por Git [nao verificado]. `app/docs/LEIS-UI.md:117`

**Conclusão:** os dois bloqueios anteriores estão fechados. Nenhum defeito novo identificado no conserto. O x_9 registra as provas parciais verdes. Falta a suíte inteira do novo topo antes do pouso [nao verificado]. [nao verificado]

## 29/12 23:35 · sessao 4649271c1131 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: verde | bloqueia 0 | fila 10 | proximo: leitura final e pouso | onde: eval/noturno.py:66

**1. Junção e horário**
- `git hash-object` confirmou os oito arquivos de x_1, byte por byte. Comparação independente com a main indisponível, pois a cópia veio sem `.git`. [nao verificado]
- As três portas continuam compatíveis. `eval/harness.py:21,41`, `mensageria/nucleo/views.py:145-158`.
- Horário calculado na cópia: 05:02, piso 04:43, vizinho 05:35. Prazo de 32 minutos. `app/config/crons.py:665`, `eval/noturno.py:19`.
- O envelope e o medidor aceitam os exits 0 e 2. `bin/cron_run.sh:22`, `bin/crons_duracao.py:36`.

**2. Merge durante a rodada**
- Os subprocessos seguintes podem carregar código novo enquanto o noturno ainda executa código antigo. `eval/noturno.py:36,76-82,144-149`. Efeito real [nao verificado].

**3. Bloqueios**
- Nenhum reproduzido. `ls -ad eval/runs` confirmou ausência da pasta nesta cópia. Gravação, carga e nota em produção [nao verificado].
- O prazo anteriormente bloqueado está aceito no aval. `x_2_aval.txt:15`.

**4. Provas**
- São 54 testes, com 54 verdes e 74 mutantes mortos registrados. `x_4_provas.txt:16-17`. [nao verificado]
- Reexecutei três provas sem gravação, todas verdes. `eval/test_juiz.py:56,76,88`.
- As provas cobrem ausência de julgamento, corte, isolamento e publicação. O prazo usa relógio simulado. Madrugada real [nao verificado]. `eval/test_noturno.py:137,183,237,251,319`.

**5. Gerador**
- `python3 -B eval/gerador.py` retornou 1 por medidores sem descrição. Restam 68 perguntas fixas. A rodada segue e registra a ausência das novas. `eval/gerador.py:35-38`, `eval/golden.py:5`, `eval/noturno.py:76-77,104-106`.

**Fila desta leitura — dono: sessão de eval/mensageria**
1. Mistura de versões durante merge. `eval/noturno.py:36`.
2. Contexto e resposta obtidos em consultas independentes. `eval/harness.py:89-93`.
3. Absolvição por coincidência numérica. `eval/juiz.py:367-375`.
4. Aceitação de JSON incompleto. `eval/juiz.py:319-335`.
5. ID do modelo pode sobrescrever o original. `eval/juiz.py:405`.
6. Corte externo do juiz pode perder julgamentos. `eval/juiz.py:383-405`.
7. Processos internos podem sobreviver ao corte externo. `eval/harness.py:47-59`.
8. Gerador sem descrição de medidores. `eval/gerador.py:35-38`.
9. Falha do oráculo pode chegar ao julgamento. `eval/oraculo.py:122-124`.
10. Estatística histórica omite quantidade sem julgamento. `eval/estatisticas.py:17-31`.

As 12 pendências anteriores permanecem registradas. A deduplicação integral com esta fila está [nao verificado].

## 29/12 23:35 · sessao c02a0eecc0a5 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 6 | proximo: corrigir a janela de subida e provar pelas portas reais | onde: app/colaboradores/migrations/0065_alias_da_conta.py:27

**Bloqueio 1 — classificação durante a subida.**

- O deploy migra antes de recarregar os processos antigos. A migration deixa `alias_ativo=False` como padrão no banco. bin/deploy.sh:295, bin/deploy.sh:301, app/colaboradores/migrations/0065_alias_da_conta.py:27
- Reprodução em teste: entrar com JSP04, aplicar a 0065, classificar pelo formulário `/configuracoes/contas-setores/acao/` ainda servido pelo código antigo e recarregar. JSP04 passa a ser recusado em `/login/`, embora ninguém tenha retirado seu alias. app/core/views_contas_setores.py:615, app/core/signals.py:110
- O caso decorre do código. Sua ocorrência em produção permanece [nao verificado].

**Conferência das portas e da identidade**

- Site, admin e ambas as APIs chegam ao backend centralizado. app/core/views.py:60, app/core/admin.py:145, app/api/views.py:227, app/api/views_core.py:206, app/core/signals.py:127
- Troca de senha usa o usuário autenticado. Renovação usa o ID do token. O diagnóstico de linha de comando usa `authenticate`. app/core/views.py:300, app/api/views.py:2904, app/api/views_core.py:1209, app/api/views.py:91, app/api/views_core.py:133, app/colaboradores/management/commands/diagnostico_login.py:57
- Segundo fator [nao verificado].
- Maiúsculas, minúsculas, acentos e pontos passam pela comparação `casefold`. Site e APIs conservam o tratamento anterior de espaços e CPF. Contas sem código seguem pelo backend original. app/core/signals.py:102, app/api/login_helpers.py:145, app/core/identifiers.py:81
- Nomes reservados continuam protegidos entre contas, inclusive após retirada. A trava de revisão serializa os escritores. app/colaboradores/services/contas_setores.py:46, app/colaboradores/services/contas_setores.py:68, app/colaboradores/services/contas_setores.py:373
- Contas bloqueadas, em preparação e de campo têm testes de recusa nas portas reais. app/api/tests/test_login_campos.py:48, app/api/tests/test_login_campos.py:157
- Sessões, tokens e os 33 direitos são conservados nos casos testados. app/core/tests/test_senha_da_conta_de_gestao.py:258, app/colaboradores/tests/test_contas_setores_escritor.py:65

**Fila — seis itens**

1. Alias legado com onze algarismos continua aceito após retirada. Alias legado fora do formato também pode ficar impossível de restaurar. Ambos ficam fora do teto de bloqueio. app/core/signals.py:102, app/colaboradores/services/contas_setores.py:347
2. A edição de CPF ainda pode alterar o username de conta classificada com associação pessoal direta. A classificação regular recusa essa associação. Existência desse caso em produção [nao verificado]. app/colaboradores/views.py:1633, app/core/credenciais.py:324
3. A migration é atômica e limita a espera por trava a quatro segundos. A duração efetiva da trava, o estado das reservas das 32 contas e a reversão após uso de aliases novos permanecem [nao verificado]. app/colaboradores/migrations/0065_alias_da_conta.py:19, app/colaboradores/tests/test_contas_setores_escritor.py:796
4. Faltam provas pelas portas reais para migração seguida de login, coexistência dos processos antigos e novos, acentos e aliases legados fora do formato. app/api/tests/test_login_campos.py:136, app/colaboradores/tests/test_contas_setores_escritor.py:796
5. O anexo relata 217 testes verdes e 16 mutantes vermelhos. Os mutantes 1–14 têm falhas compatíveis com os testes esperados. Motivos exatos dos 16 e alterações dos mutantes 15–16 [nao verificado]. O `git show` falhou por ausência do repositório Git na cópia. Hash [nao verificado]. [nao verificado]
6. A recusa de alias retirado calcula um hash de senha, mas percorre menos consultas. Igualdade do tempo de recusa [nao verificado]. app/core/signals.py:104, app/core/signals.py:122, app/api/tests/test_login_campos.py:145

## 29/12 23:32 · sessao e4b8b708e31d · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 18 | proximo: medida e exame em marco proprio | onde: CLAUDE.md:255-283 [nao verificado]

**DIVERGENCIA**

Nenhuma comprovada contra regra viva que o aval não tenha expressamente emendado. CLAUDE.md:31-34, app/docs/CORTES.md:2486,2941-2951.

**OBSERVACAO**

1. ENTRADA (a): as oito ações existem. Sete dependem do reconhecimento por palavras; o lote tem roteador próprio. app/core/intake.py:31-132,191; mensageria/nucleo/ferramentas.py:1498.
2. ENTRADA (b): a fatia altera a interpretação do pedido. As ações confirmadas continuam podendo alterar fatos que repercutem na folha; impacto efetivo zero [nao verificado]. app/core/views_ia.py:775-808,1003-1055.
3. ENTRADA (c): as ações já têm portas, mas acrescentar palavras não resolve a compreensão pretendida. app/core/intake.py:144-209.
4. ENTRADA (d): nenhum juiz novo previsto. O plano deve conferir dependências indiretas da DIA, especialmente correção de escala. app/core/views_ia.py:579-599; app/docs/BACKLOG.md:1950.
5. ENTRADA (e): teto expresso no aval fornecido, suficiente para entrada. CLAUDE.md:277-281.
6. Item (1): confirmação hoje usa prazo de dez minutos e aviso da página. Botão precisa identificar a proposta específica, inclusive quando outra já estiver aberta. app/core/views_ia.py:94-126,894-899.
7. Item (2): aplicar `tem_acao` e `get_colaboradores_visiveis` antes de procurar, contar ou oferecer candidatos. A busca atual não recebe usuário. app/core/busca.py:116-153; app/colaboradores/mixins.py:243-268,348.
8. Item (3): conferir proveniência, associação dos campos à pessoa, permissão específica e visibilidade novamente na confirmação. O histórico recebido do navegador é texto do cliente. app/core/views_ia.py:69-85,438-499,541-555.
9. Itens (4)-(5): escolha do único ativo expressamente emendada. A busca já aceita nome parcial; horário ainda precisa entrar nas candidatas. A tela hoje ignora o botão retornado. app/core/busca.py:116-153; app/colaboradores/services/troca_pelo_chat.py:18-34; app/templates/core/_copiloto.html:179.
10. Item (6): prazo integral exige orçamento compartilhado entre chamadas. Hoje cada chamada externa tem 20 segundos e admite reescrita. A exceção do diário está autorizada. mensageria/nucleo/ia.py:20,79-98; mensageria/nucleo/copiloto.py:661-676; app/docs/CORTES.md:3022.
11. Item (7): medida permitida em cópia de testes isolada, com dados fictícios ou anonimizados antes do envio externo. A regra de dado pessoal continua vigente. CLAUDE.md:158-159; .claude/skills/infra-operacional/SKILL.md:16.
12. Item (8): prova separada do exame, duas rodadas e discordâncias excluídas da nota, conforme aval. O harness atual pergunta diretamente à mensageria. eval/harness.py:18-24.
13. Item (9): as seis guardas respeitam escritor único, autorização e confirmação humana. A exceção sobre o chat antigo corresponde à dívida registrada. CLAUDE.md:22-28; app/docs/BACKLOG.md:833.
14. Item (10): escada exatamente como registrada em 11/09. Gerador ainda escreve pendência. D5 permanece fechado. app/docs/TICKETS.md:361; bin/gerar_haiku_dentes.py:156-157.
15. Item (11): encerramento anterior confirmado. Reabertura e aceite dos dois pontos são expressos. Preservar os demais limites do exame, inclusive o corredor da madrugada. app/docs/BACKLOG.md:1423; app/docs/CORTES.md:2486; app/config/crons.py:665-666.
16. EMENDA, VEZ, QUEM E COMO: compatíveis com os cortes fornecidos e o rito de mão única. Conferir arquivos em comum antes de construir. CLAUDE.md:175-178; .claude/skills/raias-e-pouso/SKILL.md:36-38.
17. Dados e trilha: o intake guarda identificação da ação, pessoa, fase e complemento; o diário guarda pergunta com CPF mascarado, ferramentas e resposta. Nome, posto e escala já chegam ao chat; passam a chegar também pedidos de ação antes interceptados e resultados adicionais da busca. CPF completo no prompt já é possível. Preservar máscara e excluir documentos e texto médico. app/core/intake_conversa.py:79-87; mensageria/nucleo/diario.py:136-144; mensageria/nucleo/copiloto.py:367-381; app/docs/CORTES.md:2199.
18. O prazo de dez minutos é da proposta; os 30 minutos do intake são usados pelo contador de abandono. Definir validade efetiva dos achados. app/core/views_ia.py:94,231-233; app/core/intake_conversa.py:20,90-93.

**PLANO DA SESSAO (1–9)**

1. Entrada e teto conferidos. CLAUDE.md:255-283.
2. Medida conforme aval, respeitada a observação 11.
3. Exame autorizado. Acrescentar explicitamente suite inteira certificada antes do pouso e prova de uma madrugada com nota. CLAUDE.md:175-178; .claude/skills/suite-e-pistas/SKILL.md:18.
4. Plano compatível com o dossiê obrigatório. .claude/skills/fila-e-dossie/SKILL.md:32-34.
5. Construção compatível; preservar confirmação e escritores existentes. app/core/views_ia.py:159-193,892-906.
6. Prova conforme aval; registrar notas, lista própria e limite de duas voltas. eval/harness.py:18-24.
7. Segurança conforme aval; RED e defeitos plantados obrigatórios. CLAUDE.md:22-28.
8. Rito correto, incluindo certificação da suite e recibo final. .claude/skills/suite-e-pistas/SKILL.md:18; .claude/skills/codex-e-agentes/SKILL.md:30.
9. Acrescentar ao plano o caso de origem no navegador e os dois registros futuros pedidos no aval. CLAUDE.md:46-49; outros registros [nao verificado].

**NAO VERIFICADO**

Mediana, dados reais, notas, conteúdo da ref guardada, ausência de cruzamento com obras em voo e disponibilidade das vagas. A cópia não contém metadados Git utilizáveis. [nao verificado]

**4. PROIBIDO E ARQUIVOS FECHADOS**

Nenhum arquivo fechado necessário ao desenho apresentado. Gerador permitido; `models/`, `crons.py`, `.git*` e os resíduos da lista continuam fechados. Usar `deploy.sh` é autorizado. bin/codex_pergunta.sh:328-359.
Precisar a frase sobre número, código e nome: o item (3) permite também dados escritos pelo admin e defaults determinísticos. A implementação deve preservar essa autorização. app/core/views_ia.py:502-530.

**5. ACOES E CAMPOS AUTOMATICOS**

Entrada comum hoje: `_abrir_intake` → texto e palavras → `_avancar_intake`. Falta entrada estruturada validada e complemento por campos, antes do mesmo despachante. app/core/views_ia.py:292-310,347-384,438-499.

- Férias — `_preview_ferias`; período mais antigo, 30 dias ou saldo, venda zero ou resto calculado. Atenção: `dias_vendidos` explícito hoje não é consumido pela prévia. app/core/views_ia.py:506-521,533-555.
- Ausência — `_preview_ausencia`; duração de um dia quando omitida. app/core/views_ia.py:955-973.
- Folga e falta — `_preview_declaracao`; `tipo` deriva da intenção; dias precisam ser fornecidos. app/core/intake.py:76-103,229-235.
- Cobrar — `_preview_cobranca`; pendências, dias e prazo vêm do juiz. app/core/views_ia.py:811-853.
- Trocar escala — `_preview_troca`; candidato único fornece template; início precisa ser informado e âncora é condicional. app/core/views_ia.py:448-458,525-529,976-1000.
- Corrigir escala — `_preview_escala`; detector fornece proposta, assinatura e vínculo. app/core/views_ia.py:603-654.
- Lote — `pergunta_de_lote` → `lote_da_pergunta` → `_guardar_proposta`; referências saem da fila real. Falta receber a escolha direta do modelo. mensageria/nucleo/ferramentas.py:1498-1510,1548-1555; app/core/views_ia.py:129-156.

**6. PORTOES DO POUSO** [nao verificado]

- Seis bloqueios do aval, cada qual com RED, teste determinístico e defeito plantado; autorização conferida no clique. CLAUDE.md:22-28; app/core/views_ia.py:892-906.
- Medida até 8 s, duas notas de pelo menos 95%, teto e caso de origem cumpridos. Aval fornecido; resultados [nao verificado].
- Exame em marco próprio, relatório de madrugada com nota, ou parada conforme aval. app/docs/BACKLOG.md:1423.
- Suite certificada, bateria, verificador, leitura final, APROVA-DIFF, compatibilidade entre versões e deploy canônico. CLAUDE.md:175-178; .claude/skills/raias-e-pouso/SKILL.md:18.
- Escada gerada, RELATO e aviso com três pedidos. bin/pre-push.sh:25-26; entregas [nao verificado].

## 29/12 23:26 · sessao 65138ee59aff · ESCOPO-POR-BASE · construtor · origem=Code

Não construí o diff nesta passada. Nenhuma alteração ou execução de testes foi realizada. [nao verificado]

**Entrega pendente:** D-1 a D-7 e RED R1 a R11. Numstat e certificação [nao verificado].

## 29/12 23:22 · sessao 0b46b64eb162 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | rotas 13 | casos 26 | proximo: fechar os RED e o teto da peça B | onde: app/core/views_contas_setores.py:264

O escritor do miolo e os três atos de alias já existem. Os maiores trabalhos da peça B são a conversão coletiva, a leitura dos quadros, a reorganização da gaveta e o Desfazer. (`app/colaboradores/services/contas_setores.py:304`, `:343`, `:368`, `app/core/views_contas_setores.py:332`, `:466`)

O dado fornecido informa 32 contas da equipe. A distribuição real por setor, estado e pessoa está [nao verificado]. O hash da cópia também está [nao verificado], pois a pasta não contém o repositório Git.

## mapa

| Item | Existe | Muda, sai ou falta |
|---|---|---|
| (4) Alto | Barra, atalhos, filtro universal | Cinco pílulas, busca com alias, praça e destino Campo. Saem os filtros visíveis de setor e estado e as três pílulas antigas. `app/core/views_contas_setores.py:33`, `:163`, `:406` |
| (5) Faixa | Conversão individual e sugestão de código | Faixa sem código, conversão coletiva atômica, confirmação, classificação por clique ou arraste e motivo das recusas. `app/colaboradores/services/contas_setores.py:95`, `:316` |
| (6) Quadros | Setores, códigos, ligações e criação | Cinco quadros de contas, criação por setor, busca de oito pessoas na linha, alias e etiquetas. `app/core/views_contas_setores.py:459`, `:466`, `app/colaboradores/services/contas_setores.py:324` |
| (7) Gaveta | Gaveta genérica, atos, histórico e comparação | Blocos Pessoa, Entra com, Praça, Acesso, Cobertura, Senha e Histórico. Alias ainda sem formulário. `app/core/views_contas_setores.py:466`, `app/templates/core/config/_contas_setores_conta.html:24` |
| (8) Praça | Seleção de praças elegíveis | Aceitar conjunto vazio na criação, classificação e edição. `app/colaboradores/services/contas_setores.py:132` |
| (9) Desfazer | Revisão, trilha e Desfazer do quadro de módulos | Falta Desfazer de pessoa, alias e praça. Faltam confirmações de classificação e criação. `app/colaboradores/services/contas_setores.py:183`, `:579`, `app/core/respostas.py:195` |
| (10) Setores e Atividades | Arraste, restauração, empréstimos, leitor de atos | Retirar duas notas, corrigir cor, acrescentar as frases dos novos atos e busca por alias. `app/core/views_contas_setores.py:305`, `:379`, `app/core/atos_de_gestao.py:399` |
| (11) UI | Classes da casa, confirmação, filtro e gaveta | Reduzir botões azuis, prosa e listas extensas. Atualizar etiqueta do alto e testar as três larguras. `app/static/css/hasner-ponto.css:342`, `:368`, `app/templates/core/config/contas_setores.html:39` |

O desenho x_5 serve para a disposição dos elementos. O aval x_1 prevalece nos contadores, conversão coletiva, limite de oito resultados, Desfazer e restrições de Campo. [nao verificado quanto à execução do desenho]

## rotas — itens (4), (6), (7), (10)

São seis rotas declaradas, com 13 formas de entrada e uso abaixo. `app/core/urls.py:52–57`

Nos endereços abaixo, `P` significa `/configuracoes/contas-setores/`.

| Endereço atual | Abre depois |
|---|---|
| 1. `P`, inclusive pelo hub, ou `?aba=contas` | Contas, com faixa e cinco quadros. `app/templates/core/config/hub.html:14` |
| 2. `P?grupo=integrais`, `provisorias`, `paradas`, `bloqueadas` | Pílula correspondente, com a definição nova. `app/core/views_contas_setores.py:33` |
| 3. `P?grupo=indefinidas`, `alteradas`, `sem_registro` | Indefinidas leva à faixa. As outras duas abrem Contas sem a pílula retirada. Recomendação de compatibilidade. `app/core/views_contas_setores.py:410` |
| 4. `P?q=...&praca=...&estado=...` | Busca e praça cumulativas. Estado antigo pode continuar aceito pelo endereço, sem seletor visível. `app/core/views_contas_setores.py:415` |
| 5. `P?setor=DP`, `SUP`, `GER`, `TI` ou `A decidir` | Quadro correspondente ou faixa sem código. Recomendação para os endereços antigos. `app/core/views_contas_setores.py:437` |
| 6. `P?setor=CAMPO` | Quadro Campo, inclusive vindo de + Supervisor. `app/templates/core/partials/_supervisores_quadros.html:28` |
| 7. `P?conta=<uid>&ver_como=SUP` | Contas com a gaveta aberta e comparação dentro de Acesso. `app/core/views_contas_setores.py:451` |
| 8. `Pconta/<uid>/?ver_como=...` | Parcial da nova gaveta, preservando o identificador User. `app/core/views_contas_setores.py:564` |
| 9. `Pconta/nova/` | Confirmação de criação. O + informa o setor correspondente. `app/core/views_contas_setores.py:572` |
| 10. `P?aba=setores` | Aba Setores existente. `app/core/views_contas_setores.py:422` |
| 11. `Pmodulo/<codigo>/` | Gaveta do módulo existente. `app/core/views_contas_setores.py:526` |
| 12. `P?aba=atividades&dia=...&conta=...&q=...&estado=...` | Atividades com filtros atuais e busca adicional por alias. `app/core/views_contas_setores.py:379` |
| 13. `Ppessoas/?q=...&especie=campo` e `Pacao/` | Busca inline e porta de gravação, respectivamente. `app/core/views_contas_setores.py:577`, `:585` |

Todas as formas conservam `app=1` quando presente. A guarda atual serve às novas telas. `app/core/views_contas_setores.py:104`, `:408`, `app/templates/core/config/contas_setores.html:194`

## leitores — itens (4), (5), (6), (7)

### Definição dos conjuntos

| Número ou etiqueta | Definição pelo aval x_1 | Fonte na cópia |
|---|---|---|
| Sem pessoa | Conta com código e sem ligação viva | `app/colaboradores/services/estrutura.py:413` |
| Integrais | Conta com acesso integral, observadas as exclusões de bloqueio | `app/core/views_contas_setores.py:273` |
| Provisórias | Marca de troca obrigatória, fora Campo e bloqueadas | `app/core/views_contas_setores.py:270–281` |
| Paradas | Conta ativa cujo último acesso tem pelo menos 60 dias ou nunca entrou, fora Campo e preparação | `app/core/views_contas_setores.py:127`, `:278`, `app/core/credenciais.py:313` |
| Bloqueadas | Conta inativa por bloqueio, fora Campo e preparação | `app/core/views_contas_setores.py:280`, `app/core/credenciais.py:313` |
| Sem código | Conta ativa sem `ContaEquipe`. A bloqueada sem código aparece apenas na seleção Bloqueadas | `app/core/views_contas_setores.py:134`, `:273` |
| Cinco quadros | Uma conta com código pertence ao quadro de seu setor gravado | `app/colaboradores/models.py:755` |
| Pessoa desligada | Titular vivo cuja situação é desligado | `app/colaboradores/services/desligamento.py:29` |
| Cobrindo | Cobertura vigente sobre a ligação viva | `app/colaboradores/queries.py:107` |
| Na virada | Conta interna criada em preparação | `app/core/credenciais.py:313` |
| Alias | Reserva ativa daquela conta | `app/colaboradores/services/contas_setores.py:155` |

**Achado.** Hoje toda conta inativa vira Bloqueada na lista, inclusive a criada para a virada. Nunca ter entrado também ainda não caracteriza Parada. Ambas as condições precisam mudar. Campo bloqueada conserva sua etiqueta no quadro, embora fique fora do contador Bloqueadas. `app/core/views_contas_setores.py:273–281`, aval x_1 (4).

### Uma leitura para a tela

- Aproveitar `_fotografia`: contas, setores, ligações, coberturas, praças e revisão já são carregados juntos. Acrescentar reservas de nomes em lote, inclusive a existência de reserva anterior, e o posto da pessoa. `app/core/views_contas_setores.py:124`, `:332`
- Formar um universo único em memória, aplicar `q` e praça com o filtro universal e depois selecionar a pílula, a faixa e os cinco quadros. `app/core/filtro.py:19–30`, `app/docs/LEIS-UI.md:12`
- A admissibilidade da classificação deve sair da regra do escritor, com os fatos carregados em lote. Chamar `atos_da_conta` para cada linha produz consultas por conta. `app/colaboradores/services/contas_setores.py:202`
- Usar `alias_da_conta` como está na gaveta e nos atos. Na lista, carregar de uma vez o mesmo fato, `NomeReservadoConta.alias_ativo`. `app/colaboradores/services/contas_setores.py:155`, `app/colaboradores/models.py:770`
- A lista de Contas pode deixar de chamar `acesso_hoje` 33 vezes por conta. A comparação fica em Acesso na gaveta, como manda o item (7). Conservar `acesso_hoje` para a gaveta, a sonda e seus testes. `app/core/views_contas_setores.py:192`, `:264`, `:482`
- Busca inline pela porta `qs_colaborador`, com pessoas ativas e livres da espécie correspondente, cargo, posto e limite de oito. Hoje retorna até 50 nomes. `app/core/busca.py:116`, `app/colaboradores/services/estrutura.py:516`, `app/core/views_contas_setores.py:459`, `app/colaboradores/models.py:323`

### Fechamentos obrigatórios

- O tamanho da faixa mais os cinco totais dos quadros fecha com o total visível. Cada conta aparece uma vez. `app/docs/LEIS-UI.md:12`
- O número da pílula fecha com a soma das linhas que ela mostra, considerando busca e praça. As pílulas podem se cruzar entre si. `app/core/views_contas_setores.py:159`, `app/core/filtro.py:19`
- Uma conta com várias praças continua contando uma vez. `app/colaboradores/models.py:785`
- Cada módulo aparece uma vez nos blocos de comparação, totalizando 14. As 33 respostas continuam saindo de `tem_acao`. `app/core/views_contas_setores.py:192`, `:228`, `:251`
- O número de consultas precisa permanecer fixo com mais contas e mais pessoas ligadas. O teste atual isola o custo das consultas internas ao juiz por um mock. A constância real precisa ser provada. `app/core/tests/test_contas_setores_sombra.py:185`

## escritores — itens (5) a (9)

A porta HTTP existente é `Pacao/`. A regra de admissibilidade está em `atos_da_conta`, e a gravação passa pelo escritor de contas. `app/core/views_contas_setores.py:585`, `app/colaboradores/services/contas_setores.py:202`

| Ato | Escritor existente ou necessário |
|---|---|
| Dar código | `classificar_conta`, existente. `app/colaboradores/services/contas_setores.py:316` |
| Converter coletivamente | Falta entrada coletiva no mesmo escritor, reutilizando `_classificar` e `_conversao`. `app/colaboradores/services/contas_setores.py:95`, `:304` |
| Criar | `criar_conta`, existente. `app/colaboradores/services/contas_setores.py:324` |
| Vincular | `definir_pessoa`, ação interna `atribuir`. `app/colaboradores/services/contas_setores.py:415` |
| Trocar | `definir_pessoa`, ação `trocar`. Mesmo período histórico e mesmas travas. `app/colaboradores/services/contas_setores.py:396` |
| Liberar | `definir_pessoa`, ação `liberar`. `app/colaboradores/services/contas_setores.py:415` |
| Praça | `definir_pracas`, existente. `app/colaboradores/services/contas_setores.py:378` |
| Dar alias | `dar_alias`, existente. Falta ligá-lo à tela. `app/colaboradores/services/contas_setores.py:343` |
| Tirar alias | `tirar_alias`, existente. Falta ligá-lo à tela. `app/colaboradores/services/contas_setores.py:368` |
| Redefinir e Exigir | `agir_credencial`, existente. `app/colaboradores/services/contas_setores.py:442` |
| Bloquear e Reativar | `agir_credencial`, inclusive troca obrigatória de titular desligado. `app/colaboradores/services/contas_setores.py:451` |
| Promover e Rebaixar | `agir_credencial`, existente. `app/colaboradores/services/contas_setores.py:467` |
| Cobrir e Encerrar | Portas existentes. `app/colaboradores/services/contas_setores.py:611`, `:635` |

### Revisão, conversão e trilha

O decorador `_ato` abre transação, trava a revisão e grava antes e depois com trilha estrita. Uma falha reverte a gravação. `app/colaboradores/services/contas_setores.py:176–199`

A conversão coletiva deve mostrar a lista de códigos previstos, reler as contas sob a trava, aplicar `_classificar` para todos os alvos admissíveis e registrar o conjunto convertido na mesma transação. A revisão avança uma vez. Nenhuma classificação parcial permanece se houver recusa. `app/colaboradores/services/contas_setores.py:95`, `:183`, `:304`, `app/docs/LEIS.md:65`

### Desfazer

O modelo da casa é buscar a fotografia na trilha, conferir a revisão e executar o inverso. `app/colaboradores/services/contas_setores.py:579`

| Ato original | Ato contrário |
|---|---|
| Vincular | `definir_pessoa`, Liberar |
| Trocar | `definir_pessoa`, Trocar para o titular anterior |
| Liberar | `definir_pessoa`, Vincular o titular anterior |
| Dar alias | `tirar_alias` |
| Tirar alias | `dar_alias`, com a grafia registrada antes |
| Alterar praça | `definir_pracas`, com o conjunto anterior |

Fontes dos atos inversos: `app/colaboradores/services/contas_setores.py:343`, `:368`, `:378`, `:415`.

O servidor recebe a referência ao ato da trilha e a revisão. O inverso passa pela porta original, inclusive suas travas. A confirmação não pode substituir a fotografia registrada. `app/colaboradores/services/contas_setores.py:159`, `:183`, `:579`

**Dois achados.**

- A fotografia atual de `definir_pessoa` não registra se uma cobertura foi encerrada. É necessário obter esse fato na transação original para suprimir Desfazer, inclusive quando a cobertura aberta já chegou à data final. `app/colaboradores/services/contas_setores.py:159`, `app/colaboradores/services/estrutura.py:628`, `app/colaboradores/services/cobertura_setor.py:46`
- Um nome legado convertido pode ter formato que `dar_alias` hoje recusaria ao restaurá-lo. O aval x_1 (2) permite restaurar a reserva própria. A eventual existência desses nomes nas 32 contas está [nao verificado]. O conflito pertence à peça A, pois B recebeu a determinação de reutilizar seus atos como estão. `app/colaboradores/services/contas_setores.py:308`, `:343–364`

Código, criação, senha, bloqueio, reativação e mudança de acesso integral ficam sem Desfazer. A confirmação de Trocar e Liberar deve conservar as condições existentes e as travas de estrutura. `app/colaboradores/services/contas_setores.py:242`, `:396`, `app/colaboradores/services/estrutura.py:583`

### Praça opcional

Alterar `_pracas` para aceitar o conjunto vazio e conservar a validação de cada identificador informado. `_gravar_pracas` já consegue gravar zero praças. O modelo também admite conta sem linha em `ContaPraca`. `app/colaboradores/services/contas_setores.py:132–146`, `app/colaboradores/models.py:785`

A ausência de `pracas` no formulário precisa ter significado explícito em `acao`, pois hoje `None` também representa operação que não informou praça. `app/core/views_contas_setores.py:600`, `app/colaboradores/services/contas_setores.py:427`

## para a obra de trás — itens (6), (8)

A porta compartilhada deve continuar sendo `criar_conta`, recebendo opcionalmente a pessoa do cadastro. O + atual pode criar uma conta vaga. A F3 chama a mesma função com a pessoa escolhida.

Na criação composta, a reserva do nome, a conta, as praças, a credencial e a ligação são gravadas na mesma transação e revisão, reutilizando o escritor de ligação. `app/colaboradores/services/contas_setores.py:183`, `:324`, `:396`, `app/colaboradores/services/estrutura.py:521`

A previsão deve compartilhar o cálculo de `_codigo`. Hoje essa função também adianta `proximo_numero`. Separar o cálculo do próximo código da gravação do avanço permite apresentar a previsão sem consumir o número. Na confirmação, a revisão e a disponibilidade são conferidas novamente sob a trava. `app/colaboradores/services/contas_setores.py:105–129`

Essa extensão deve conservar o único ponto de criação de usuário da equipe declarado no censo de privilégios. `app/core/portas.py:568`

## transições — 26 casos RED

| Caso | Resposta certa pelo aval |
|---|---|
| R01 — JSP04 ativa | Converter em SUP04, com alias JSP04, mesma conta. `app/colaboradores/services/contas_setores.py:95`, `:304` |
| R02 — conversão DP e Gerência | Preservar número obrigatório e gerar GER01 no caso previsto. `app/colaboradores/services/contas_setores.py:95` |
| R03 — conta do próprio dono | Fica fora da conversão, com motivo visível. `app/core/credenciais.py:287` |
| R04 — conta protegida ou login pessoal | Aparece ao fim da faixa com motivo, sem ação de dar código. `app/colaboradores/services/contas_setores.py:202` |
| R05 — recusa no meio da conversão | Zero contas convertidas, reservas e revisão conservadas. `app/colaboradores/services/contas_setores.py:183` |
| R06 — código obrigatório ocupado | Recusa integral. `app/colaboradores/services/contas_setores.py:105` |
| R07 — classificação por clique | Confirmação antes de gravar o código definitivo. `app/colaboradores/services/contas_setores.py:316` |
| R08 — classificação por arraste | Mesmo ato e confirmação de R07. Campo recusa classificação de conta existente. `app/colaboradores/services/contas_setores.py:86` |
| R09 — + interno | Cria próximo código, provisória exibida uma vez e etiqueta Na virada. `app/colaboradores/services/contas_setores.py:324`, `app/core/credenciais.py:313` |
| R10 — + Campo | Conta de Campo, sem senha e sem alias. O vínculo com pessoa do cadastro habilita Campo. `app/colaboradores/services/estrutura.py:521`, `app/core/credenciais.py:345` |
| R11 — criar ou classificar sem praça | Sucesso. Aval x_1 (8), alteração em `app/colaboradores/services/contas_setores.py:132` |
| R12 — retirar última praça | Sucesso e possibilidade de Desfazer. Aval x_1 (8), `app/colaboradores/services/contas_setores.py:378` |
| R13 — procurar e vincular | Até oito resultados elegíveis, com cargo e posto. Aval x_1 (6), `app/core/views_contas_setores.py:459` |
| R14 — De fora em conta interna | Usa o nome digitado. `app/colaboradores/services/estrutura.py:545` |
| R15 — De fora em Campo | Ação ausente e recusa do escritor. `app/colaboradores/services/estrutura.py:552` |
| R16 — pessoa já ligada à mesma espécie | Recusa. `app/colaboradores/services/estrutura.py:568` |
| R17 — pessoa com interna e Campo | As duas ligações convivem. `app/colaboradores/services/estrutura.py:568` |
| R18 — trocar ou liberar Campo com posto | Recusa com motivo. `app/colaboradores/services/estrutura.py:583` |
| R19 — revisão velha | Recusa para atualizar a tela, sem perda de alteração. `app/colaboradores/services/contas_setores.py:189` |
| R20 — pessoa saiu depois do ato | Desfazer recusa. `app/colaboradores/services/estrutura.py:521`, aval x_1 (9) |
| R21 — ato encerrou cobertura | Aviso sem Desfazer. `app/colaboradores/services/estrutura.py:628`, aval x_1 (9) |
| R22 — alias dado, retirado e restaurado | Usa os mesmos escritores, conserva revisão e reserva própria. `app/colaboradores/services/contas_setores.py:343`, `:368` |
| R23 — clique duplo | Uma gravação e uma revisão. Segundo pedido obsoleto recusado. `app/colaboradores/services/contas_setores.py:183`, `app/docs/LEIS-UI.md:56` |
| R24 — pílulas | Conta nunca usada é Parada, preparação e Campo saem das duas pílulas determinadas pelo aval. `app/core/views_contas_setores.py:264`, aval x_1 (4) |
| R25 — 375 px | Quadros, busca, confirmação e gaveta sem rolagem lateral. `app/core/tests/test_smoke_contas_setores.py:141`, aval x_1 (11) |
| R26 — duas cascas | Percurso completo em `base.html` e `base_app.html`, também em 1920 e 1366 px. `app/core/tests/test_smoke_contas_setores.py:141`, aval x_1 Pronto |

## restos — itens (4), (7), (10), (11)

- Tabela antiga, cabeçalhos, barra de quadrinhos, legenda, coluna de acesso pelo nome antigo e textos repetidos de praça. `app/templates/core/config/_contas_setores_contas.html:1–44`
- Busca de 50 opções, campo separado para nome externo e todos os formulários empilhados. `app/core/views_contas_setores.py:459`, `app/templates/core/config/_contas_setores_conta.html:24–53`
- `GRUPOS` antigos, seletor de setor, estados visíveis, `linha.antigo` e lógica de comparação da lista. Verificar os consumidores antes de retirar `_resumo`, `ganha`, `perde` e `_codigo_novo`. `_codigo_novo` também é usado em Atividades. `app/core/views_contas_setores.py:33`, `:149`, `:251`, `:379`
- CSS de tabela que só atende Contas, lembrando que Atividades ainda usa tabela. `app/templates/core/config/contas_setores.html:8–34`
- Frases “Só deste setor” e “Configuração para a virada” nos cartões e gaveta de módulo. `app/core/views_contas_setores.py:321`, `app/templates/core/config/_contas_setores_setores.html:2`, `app/templates/core/config/_contas_setores_modulo.html:8`
- Ajustar a etiqueta do alto para informar que os setores ainda não mudam o acesso. `app/templates/core/confi

[truncado em 20000 de 27922 caracteres]

## 29/12 23:18 · sessao 7215b8454002 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes e suíte | onde: app/templates/folha/gestao.html:194

**Cura entregue na cópia.** A falha da releitura substitui a lista antiga pela frase aprovada e preserva a guarda da gaveta aberta. `app/templates/folha/gestao.html:191`

O teste cobre a segunda geração, HTTP 503, falha de transporte, ausência da lista antiga e os dois downloads. `app/folha/tests/test_smoke_gestao_folha.py:1233,1474`

**Teto medido pelo `git diff --numstat` da fatia**

| Categoria | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 198 | 201 | 220 |
| Testes | 350 | 350 | 350 | [nao verificado]

Compactei linhas já introduzidas pela fatia para acomodar as novas conferências.

**Defeitos a plantar**

1. `app/templates/folha/gestao.html:194`
   - Literal: `if (corpo.contains(form) &&`
   - Troca: `if (html && corpo.contains(form) &&`
   - Queda esperada na conferência da ausência do histórico antigo. `app/folha/tests/test_smoke_gestao_folha.py:1244`

2. `app/templates/folha/gestao.html:193`
   - Literal: `.then(r => r.ok ? r.text() : '').catch(() => '');`
   - Troca: `.then(r => r.ok ? r.text() : '');`
   - Queda esperada na conferência de geração sem erro de download, no caso de falha de transporte. `app/folha/tests/test_smoke_gestao_folha.py:1243`

`git diff --check` passou. RED, mutantes e suíte [nao verificado], reservados à sessão conforme solicitado. [nao verificado]

## 29/12 23:14 · sessao 772ab2205d4b · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/tests/test_medida_turno_do_par.py:316

## Entrega

Diff na cópia, restrito aos quatro arquivos autorizados.

- Censo estático medido em **45 derivações de dia, 9 pareadores e 55 funções na composição do juiz**. Composição, registros, contagens e classificação conferem integralmente. `app/core/tests/test_medida_turno_do_par.py:140`
- As cinco derivações foram retiradas da porta, que passou a ler o mapa do juiz. `app/ponto/calculador/dia_e_pares.py:26`
- Os casos anteriores foram preservados e dez casos foram acrescentados à tabela da lei. `app/ponto/tests/test_o280_bateria_da_lei.py:6516`
- O caso de origem continua exigindo 654 minutos no dia 20. `app/ponto/tests/test_o280_bateria_da_lei.py:6488`

## Teto acumulado

Medido por `git diff --numstat 67e3ea0f44ff08a0d84239beccbd2398be19fb62`.

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 219 | 220 |
| Teste | 160 | 160 | [nao verificado]

`git diff --check` passou. Suíte, execução dos casos, lint, tipos e plantio dos mutantes ficam **[não verificado]**, conforme o rito da sessão. [nao verificado]

## Ramos de x_3 e defeitos finais a plantar

Todas as quedas abaixo são esperadas por leitura do código **[não verificado]**. Os casos pertencem a `V3DiaEParesTest.test_casos_da_lei`.

| Ramo de x_3 | Caso que deve derrubá-lo | Trecho literal e troca |
|---|---|---|
| a | saiu | Guarda redundante retirada de `_ivm_de`. `app/ponto/turnos.py:1233` |
| b | 22 partido eco | `borda_ata = borda_ata or (intra_max_s == 0 and _pa_b in ('E', 'S'))` → `pass`. `app/ponto/turnos.py:1322` |
| c | 21 borda sem ata | `_sem_marcos = not _ivm_de(b) and not _bm_de(b) and intra_max_s > 0` → `pass`. `app/ponto/turnos.py:1321` |
| c2 | 11 partido | `intra_max_s = getattr(papel_por_minuto, 'separadores', {}).get(dia_ref, intra_max_s)` → `pass`. `app/ponto/turnos.py:1320` |
| d | 08 vao zero | Retirar `and (not jornada_v3 or volta.timestamp > b.timestamp)`. `app/ponto/turnos.py:1352` |
| e | 11 partido | `if jornada_v3 and (borda_ata or intra_max_s == 0):` → `if False:`. `app/ponto/turnos.py:1359` |
| f | 23 pausa fora | `((not _iv and _ivm_b) or (jornada_v3 and _iv))` → `(not _iv and _ivm_b)`. `app/ponto/turnos.py:1382` |
| g | 23 pausa fora | Retirar `(jornada_v3 and _iv) or` da condição de fechamento. `app/ponto/turnos.py:1385` |
| h | 22 partido eco | Retirar `and not (jornada_v3 and borda_ata)` da guarda do eco. `app/ponto/turnos.py:1431` |
| i | 24 volta ou entrada | Retirar `and not (jornada_v3 and borda_ata)` da guarda S163. `app/ponto/turnos.py:1442` |
| j | 25 teto previsto | Retirar `None if jornada_v3 else` da atribuição de `_m_fecho`. `app/ponto/turnos.py:1464` |
| k | saiu | A guarda L-084 voltou à condição original, recebendo os marcos somente quando aplicáveis. `app/ponto/turnos.py:1464` |
| l | saiu | Guarda retirada do caminho de pausa deslocada com `_ivm` global. `app/ponto/turnos.py:1501` |
| m | 11 partido recusa | `if intra_max_s or jornada_v3 else ()` → `if intra_max_s else ()`. `app/ponto/turnos.py:1537` |
| n | 12 plantao | `cont_max_s = ENVELOPE_FECHO_SEGUNDOS` → `pass`. `app/ponto/turnos.py:1220` |
| o | 26 fecho seguinte | Retirar `, absoluto=jornada_v3`. `app/ponto/turnos.py:1534` |
| p | 27 fecho na pausa | Retirar `, absoluto=jornada_v3`. `app/ponto/turnos.py:1535` |
| q | 13 duvida | Substituir a condição iniciada por `if separadores_v3 is not None and (r.get('nao_sei')` por `if False:`. `app/ponto/turnos.py:1680` |
| r | 28 luz sem marca | `if separadores_v3 is not None and _reiv and not r.get('desalinhado'):` → `if False:`. `app/ponto/turnos.py:1706` |
| s | 29 entrada aberta | `if separadores_v3 is not None and r.get('entrada'):` → `if False:`. `app/ponto/turnos.py:1734` |
| t | 11 partido | `intra_max_s = separadores_v3.get(_d, TETO_PAUSA_SEGUNDOS)` → `pass`. `app/ponto/turnos.py:1786` |
| w | 11 partido | `if intra_max_s == 0: continue` → eliminar essa guarda. `app/ponto/turnos.py:1865` |
| x | 14 ata invertida | Retirar `('X' if _pa_b == 'Xi' else _pa_b) or` da atribuição de `t`. `app/ponto/turnos.py:1415` |
| y | 09 marco sem ata | `prova = orfas.ocupantes.get(0, (None,))[0] == e` → `prova = False`. `app/ponto/calculador/dia_e_pares.py:63` |
| z | 16 sem vinculo | `r.pendencias.append((dia, 'sem vinculo'))` → `pass`. `app/ponto/calculador/dia_e_pares.py:78` |
| z2 | 19 aviso | `r.pendencias.append((dia, 'previsto mais 4h excedido'))` → `pass`. `app/ponto/calculador/dia_e_pares.py:84` |
| z3 | 23 pausa fora | `r.pendencias.append((dia, 'marca sem par', b.pk))` → `pass`. `app/ponto/calculador/dia_e_pares.py:100` |
| z4 | 01 origem | `copy(b) for b in` → `b for b in`. `app/ponto/calculador/dia_e_pares.py:18` |

## Mutantes adicionais da catraca

- **Composição:** restaurar `montar = partial(_mk, absoluto=True) if jornada_v3 else _mk` e substituir todas as chamadas diretas de `_mk` dentro de `parear_turnos` pelas indiretas. Deve cair a composição registrada. `app/ponto/turnos.py:1386`
- **Dia da ata:** `out.dias.update((_m, _d) for _m in _luzes | set(_orfas))` → `pass`. Caso 11 partido recusa. `app/ponto/turnos.py:1864`
- **Geometria sem ata:** `dia = novo if minuto in papel.dias_da_ata else dia` → `dia = novo`. Caso 30 vespera sem ata. `app/ponto/calculador/dia_e_pares.py:53`
- **Meia-noite:** substituir a chamada de `_mk` por `r.blocos.append(t._replace(data_turno=dia))`. Caso 20 competencia. `app/ponto/calculador/dia_e_pares.py:75`
- **Classificação:** apagar a entrada `ponto/calculador/dia_e_pares.py::dia_e_pares_dos_juizes`. Deve cair `test_a_classificar_publicado_sem_entrar_como_criterio_amplo`. `app/core/tests/test_medida_turno_do_par.py:316`

Plantio e confirmação das cinco quedas adicionais **[não verificado]**.

_8599 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
