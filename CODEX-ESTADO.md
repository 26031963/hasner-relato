# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 22:23** · publicado em **29/12/2026 22:23** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 22:23 · sessao 09edfc20314c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: sonda so leitura da Equipe | onde: app/core/views_painel_campo.py:90

**Conferência item por item**
1. EQUIPE — conforme, inclusive a parada obrigatória se alguma conta perder acesso. x_1_aval.txt:1.
2. ESCALA — conforme, fora da fila e pelas portas atuais. app/docs/CORTES.md:2113.
3. ASSISTENTE — conforme, pela lista da Resolver. app/docs/CORTES.md:2112,2117.
4. REGISTRO — conforme. A construção e a retirada esperam novo aval. x_3_aval_da_lista.txt:9.
5. RITO — conforme nas etapas descritas. CLAUDE.md:150–154,175–178.
6. PORTA — conforme. Permanecem as condições do aval anterior. x_3_aval_da_lista.txt:5–7.

**DIVERGENCIA:** nenhuma encontrada nos cortes conferidos.

**OBSERVACAO**
- A sonda deve usar as duas permissões reais, pois hoje o quadro Equipe aparece na Central inteira. app/chamados/views.py:47,834–866; app/core/views_painel_campo.py:90.
- Se houver perda de acesso antes da virada das contas, a autorização deverá emendar expressamente essa restrição. app/docs/CORTES.md:2930.
- Antes de construir, fechar dossiê, censo e teto. CLAUDE.md:255–283; .claude/skills/fila-e-dossie/SKILL.md:34.
- Se houver exclusão de arquivo usado em produção, exige-se `!`. CLAUDE.md:193–196.
- A mudança no assistente exige smoke de clique nas duas cascas. app/templates/base.html:408; .claude/skills/front-ui/SKILL.md:15.
- Registrar também o recebido no PROMPTS e o despacho no RELATO. CLAUDE.md:322–327.

**NAO VERIFICADO:** contas atingidas, medidas pendentes de produção, registro dos avais de 29/12 na cópia e hash efetivo da árvore.

## 29/12 22:23 · sessao 906d9516ed12 · - · - · origem=Ronald (tmux)

- Porta nova em `app/ponto/calculador/`, chamada por modo explícito do DIFF, preservando a alimentação lateral atual. Chamadores existentes da porta antiga são `app/ponto/services/fechamento.py:1527-1556` e `app/ponto/management/commands/diff_calculador.py:345-460`.
- Carregamento em lote disponível em `app/ponto/turnos.py:3309-3387`, com células, vínculos, histórico e turnos. A filtragem por competência deve acontecer depois da herança.
- Atenção à diferença de separadores por classe. A regra escrita está em `app/docs/PROMPTS.md:2852`, confirmada por `app/docs/CORTES.md:956,3108,3554`. Base 3 h, partido 0, plantão 8 h, pausa expressa pela ata sem esse teto.
- O previsto mais 4 h virou aviso. A autoridade `pares_separados_pelo_teto`, em `app/ponto/turnos.py:190-220`, entrega o par separado exclusivamente pelo teto diário. A porta nova pode aplicar a lei vigente a esse fato, preservando o corte de 26 h, sem alterar o juiz compartilhado.
- Apoio ao caso de origem adicional da DIA em `app/docs/CORTES.md:3439,3550`, com 525 min. Cadastro real e segundos [nao verificado].
- Censo, referências dos leitores, isolamento e demais detalhes enviados ao agente principal. Nenhum arquivo editado nem teste executado. [nao verificado]

## 29/12 22:23 · sessao ef2c598c3ff6 · - · - · origem=Ronald (tmux)

- **Lei do vão:** `CORTES.md:3554,3557` estabelece 0–21.600 segundos inclusive, dia da primeira entrada, separação por nova entrada provada ou troca de vínculo, marca duvidosa em aberto. A jornada anterior precisa ter saída real. `LEIS.md:119,121,122,155`, `motor_calculo_v2.py:2865-2868`.
- **Teto:** a regra mais recente converte previsto + 4 horas em aviso e mantém 26 horas como limite de fechamento. `CORTES.md:956,3108`, `PROMPTS.md:2852`. O código compartilhado ainda corta pelo teto antigo. `turnos.py:1431-1461`. O caminho exclusivo precisa exercer a regra recente sem alterar respostas dos leitores existentes.
- **Separadores:** Base 3 h, Partido 0, Plantão 8 h. A pausa da ata não tem esse teto. A herança do dia mantém os blocos separados. `PROMPTS.md:2852`, `CORTES.md:3554`.
- **Autoridades:** `periodos_do_dia` responde papéis, bordas, abertura, ambiguidades e órfãs pela ata. O relógio da ata tem precisão de minuto. A aritmética usa os timestamps reais. `juiz_batida.py:89-120,225-240,293-357`, `turnos.py:873-895`.
- **Alimentação:** `papel_por_minuto_da_ata` recebe células, marcas e escalas carregadas. Preservar mapa e `atas_recusadas` separadamente, pois a apresentação dos turnos perde o subtipo ao recortar a janela. `turnos.py:1562-1619,1748-1845,3237-3247`.
- **Ausência de resposta:** distinguir ausência de célula de ata aberta, desalinhada, impossível de identificar ou concorrente. O mapa atual fica silencioso nessas situações. `turnos.py:1640-1708`. A marca duvidosa precisa aparecer como ocorrência em aberto. `CORTES.md:3439,3554`.
- **Marco:** `marcos_turno` fornece instantes previstos, `_match_marcos` faz o alinhamento temporal registrado. Uma entrada externa confirmada de outro dia prova jornada nova. O papel cru do botão é insuficiente. `escala/servico_jornada.py:69-94`, `escala/utils.py:617-696`, `core/juizes.py:223`.
- **Lote:** `batidas_apuraveis(None)` filtra retratadas, preservando pendentes de aprovação. `celulas_do_periodo`, `escalas_do_periodo_por_colab` e `marcos_dna_periodo` alimentam os juízes sem consultas nos laços. `turnos.py:2997-3030`, `escala/alimentacao.py:54-83,111-171,248-305`, `escala/utils.py:85-110`.
- **Registro:** adicionar a pergunta `o vao entre dois pares pertence a mesma jornada?` na família `turno/marcos`. `core/juizes.py:217-225`, `docs/MAPA-JUIZES.md:44`, `docs/PROMPTS.md:3497`, `docs/BACKLOG.md:2443`.
- **Guarda antiga:** o único predicado explícito de seis horas localizado está em `motor_calculo_v2.py:2838-2839`. A guarda `_vespera` trata bordas e envelope. `turnos.py:1241-1288`. A localização da segunda cópia de seis horas permanece [nao verificado].
- **DIA:** col922 tem 389 + 136 = 525 min no dia 20. `CORTES.md:3438,3550`. Col923, com escala corrigida 19:30–05:10, tem 350 + 173 = 523 min no dia 19. `CORTES.md:3608`. Os cadastros individuais dos demais casos guardados da sombra permanecem [nao verificado].

As fontes consultadas resolvem as perguntas de lei da fatia. A prova de código e as medidas permanecem [nao verificado].

## 29/12 22:22 · sessao 4b929bc165c6 · CENTRAL-DE-ACAO-LISTA-F5 · sonda · origem=Code

RESUMO: achado | 1 contas deixariam de ver | proximo: levar ao dono | onde: app/chamados/views.py:836

**1. Acesso atual**

Quem está autenticado e é staff ou pertence aos grupos `dp_rh`, `gestor` ou `admin_ti` vê o quadro. Não há outra trava de permissão no quadro Equipe. A sonda perguntou as funções certas. (app/chamados/views.py:36-50,832-865; app/templates/chamados/painel_gestao.html:131-140; app/core/views_painel_campo.py:90)

**2. Lista completa segundo o dado raspado fornecido**

- CONTA 911 | login fora do padrao | perfil dp_rh | 47 dias

Das 27 contas, 26 seguiriam vendo, uma perderia acesso e zero das afetadas entraram nos últimos 30 dias. Conferência independente em produção [nao verificado].

**3. O que perderia**

Ao restringir o quadro inteiro, perderia os números atuais (hoje, 48h, 72h e 7d), os contadores automáticos e o futuro clique. (app/templates/chamados/painel_gestao.html:131-140)

É possível manter os números para todos que abrem a Central e exigir `tem_acao('ver_gestao_de_campo')` somente para o novo detalhe, inclusive na sua rota. (app/chamados/views.py:895-933; app/core/views_painel_campo.py:90)

**4. Virada das contas por setor**

A resposta pode mudar. Hoje `ver_gestao_de_campo` equivale a `gerir_usuarios`, expressamente até a virada. (app/colaboradores/mixins.py:318-330,357-359)

O novo catálogo prevê Gerência como dona da Gestão de campo e Supervisão com direito de ver. (app/colaboradores/migrations/0061_contas_e_setores.py:21,39-42)

A lista de contas afetadas depois da virada ainda é [nao verificado].

## 29/12 22:22 · sessao e6c9e5852416 · - · - · origem=Ronald (tmux)

- **Teto vigente:** previsto + 4 h gera aviso. O corte continua em 26 h. A A6 deve cobrar 1.020 minutos fechados e aviso de excesso sobre 960 minutos na nova porta. O pino antigo deixou de representar a regra vigente. `app/docs/CORTES.md:956,3092,3108` e `app/ponto/tests/test_o280_bateria_da_lei.py:2291-2320`.
- **Bordas:** 0 e 60 segundos deixam entrada aberta e saída órfã. Aos 61 segundos forma-se par. 26 h exatas fecham e 26 h + 1 segundo deixam aberto. `app/ponto/turnos.py:88-138,1490-1499` e `app/ponto/tests/test_o316_par_de_um_minuto_nao_e_par.py:61-119`.
- **Isolamento:** manter a cadeia S5b atual e adicionar a porta exclusiva. A seleção nova precisa preservar a fonte apurável, a ata e a geometria da casa. Os testes atuais proíbem pareamento próprio no DIFF, tipo cru, consulta por dia e novo sítio sem autoridade. `app/ponto/tests/test_s5b_porta_unica.py:49-154,182-245`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:58-77` e `app/ponto/tests/test_contract_no_inline_turno_pairing.py:59-80`.
- **Provas:** originar casos na bateria independente, com herança 0/21.600/21.601 segundos, troca de vínculo, intervalo confirmado, turno aberto, duplicidade, ordem das 24 permutações, teto e competência. Os casos legados fornecem fixtures, não gabarito financeiro. `app/ponto/tests/test_ramo2_heranca_vao.py:326-394,854-903` e `app/ponto/tests/test_o280_bateria_da_lei.py:5335-5392`.
- **Registro:** adicionar o juiz à família turno/marcos, gerar o mapa, ter chamador real fora do registro e conservar os 23 sítios da dívida. `app/ponto/tests/test_contract_juiz_turno.py:24-82`, `app/docs/MAPA-JUIZES.md:1-5,29-47`, `bin/esmeril_turno_censo.py:346-354` e `app/ponto/tests/test_contract_no_batida_date.py:298-309,612-618`.
- **DIA:** os dados detalhados dos 40 dias corrigidos e os segundos do caso de origem não acompanham os anexos. [nao verificado]. Os 654 minutos demonstráveis pela hora e minuto podem ser usados na prova de dia e pares, com pausa em fatia 3. `app/docs/LEIS.md:79-82,119`.
- Estimativa de teste: 110–125 linhas de casos e 20–30 de selos, dentro de 160 linhas. [nao verificado]. [nao verificado]

Nenhum arquivo alterado, nenhuma suíte executada. A execução das provas permanece [nao verificado]. [nao verificado]

## 29/12 22:21 · sessao 996bfb3358dd · - · - · origem=Ronald (tmux)

Fatia 3 pode consumir os juízes atuais pela porta nova, sem criar outro juiz ou modificar os existentes.

- Pausas efetivas e abaixo do piso: `app/ponto/turnos.py:485-550`.
- Pausas declaradas e autoridade da ata: `app/ponto/juiz_batida.py:136-188,225-445`.
- Janela efetiva e separação entre trabalho e base da HE: `app/ponto/janela_he.py:20-200`.
- Autorização e recusas: `app/ponto/models.py:1306-1378`, `app/docs/LEIS.md:117`.
- Cadastro congelado, inclusive pausas múltiplas e HE fixa: `app/escala/models.py:1433-1504`.
- O piso de 4–6 horas e o cadastro de duração têm resposta no O270, `app/docs/BACKLOG.md:1774`. A unificação da indenização permanece na fatia 6.

Os cortes resolvem as bordas da janela e da pausa necessárias à alimentação. Dados completos dos casos guardados, números atuais da frota e desempenho efetivo permanecem [nao verificado].

Nenhum arquivo alterado e nenhum teste executado. [nao verificado]

## 29/12 22:21 · sessao 8e577f26b525 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: corrigir item (6) e abrir censo da peça A | onde: app/docs/CORTES.md:3572

**DIVERGENCIA**

- (6) «Na virada» para toda conta criada pelo + contraria a regra do Campo, «Vale assim que tem pessoa, sem esperar a virada». Correção mínima: acrescentar «somente nas contas internas em preparação». app/docs/CORTES.md:3572.

**OBSERVACAO**

1. Preservar os controles existentes de tentativas. Alterar a política de limite permanece fora da obra. app/docs/BACKLOG.md:2958.
2. Na peça B, os atos de alias devem consumir o escritor entregue pela A. app/core/portas.py:479; x_1_aval.txt:20.
3. A conta impedida de ganhar código pode mostrar o motivo, respeitando a regra de ausência de botão sem ação. app/docs/LEIS-UI.md:39.
4. Faltou explicitar no plano a entrega da competência 12/2026 nas três empresas como condição da virada. app/docs/CORTES.md:2927.
5. Faltaram as fotos exigidas no Pronto e, quando aplicável, o smoke das duas cascas. x_1_aval.txt:26; .claude/skills/front-ui/SKILL.md:15.

**ENTRADA-DE-OBRA**

- (a) Parcialmente. Já existem classificação, código, reserva e vínculo. app/colaboradores/services/contas_setores.py:295.
- (b) O escopo declarado não muda cálculo de folha, ponto ou batida. Impacto real em produção [nao verificado].
- (c) A tela existente comporta a reforma, mas o pedido exige comportamento novo. app/core/views_contas_setores.py:33.
- (d) Nenhuma mudança de juiz prevista. Dependência de outras obras vivas [nao verificado].
- (e) Tetos das duas peças e das voltas escritos. x_1_aval.txt:24; CLAUDE.md:277.

**CONFERÊNCIA DO AVAL**

- (1) Preservar CPF, conta de campo, preparação e sessões. A mudança de entrada está expressamente autorizada. x_1_aval.txt:6,20.
- (2) Compatível com escritor único e reserva histórica. app/core/portas.py:479.
- (3) Compatível com a distinção atual das contas em preparação. app/core/credenciais.py:313.
- (4) Compatível com contador e filtro da casa. app/docs/LEIS-UI.md:12,68.
- (5) Conversão aproveita a regra existente e exige atomicidade do lote. app/colaboradores/services/contas_setores.py:95.
- (6) Ressalva da divergência acima.
- (7) Compatível com atos e recusas do escritor. app/colaboradores/services/contas_setores.py:197.
- (8) Praça opcional expressamente emendada. x_1_aval.txt:20.
- (9) Desfazer pelo escritor único, com revisão. app/core/portas.py:480.
- (10) Compatível com leitor único de Atividades. app/core/atos_de_gestao.py:399.
- (11) Compatível com as leis de UI. app/docs/LEIS-UI.md:39,68,77.
- ETIQUETA, REGISTRAR, EMENDA, VEZ e QUEM E COMO sem outra divergência identificada. x_1_aval.txt:18–24.

**PLANO DA SESSÃO**

- 1–4. Compatíveis com teto, censo, RED obrigatório e construção em ordem. CLAUDE.md:277; .claude/skills/cura-e-selos/SKILL.md:18; x_1_aval.txt:22–24.
- 5. Compatível, observada a falta das fotos e do smoke aplicável. .claude/skills/raias-e-pouso/SKILL.md:19.
- 6. Compatível. Igualdade efetiva dos 33 direitos [nao verificado].
- 7. Incorporar a condição da competência entregue. app/docs/CORTES.md:2927.
- 8. Compatível com o registro e os avisos. x_1_aval.txt:19,26.

**RESPOSTAS 3, 4 E 6**

- 3. O aval identifica site, API e admin. Há referências ao login web e ao formulário administrativo. Inventário completo e centralização da autenticação [nao verificado]. app/core/juizes.py:1156; app/core/admin.py:140.
- 4. `_em_preparacao` considera classificação e histórico do nome anterior. Alterar o alias ativo deve conservar essa informação histórica e a resposta da função. app/core/credenciais.py:313.
- 6. O Proibido restringe os atos sobre contas reais. Nenhum arquivo fechado ao construtor é necessário entre os identificados. O arquivo de sombra indicado é permitido. x_1_aval.txt:25; CLAUDE.md:331–350; bin/codex_pergunta.sh:353.

**O QUE SEGURA O POUSO — A E B** [nao verificado]

- Perda indevida de entrada de quem já entra hoje. x_1_aval.txt:24.
- Nome abrindo conta de outra pessoa. x_1_aval.txt:24.
- Conta bloqueada ou de campo conseguindo entrar. x_1_aval.txt:24.
- Alteração de qualquer direito atual. x_1_aval.txt:24.
- Sessão derrubada pela subida. x_1_aval.txt:24.

**NAO VERIFICADO:** hash Git da cópia, desenho externo, dados atuais de produção e documentos posteriores ausentes da cópia.

## 29/12 22:21 · sessao 57fb7cd1fbef · - · - · origem=Ronald (tmux)

**Cerca recomendada:** manter `segmentos_do_motor`, `insumos_do_calculador`, `rubricas_por_dia` e seus auxiliares atuais. A porta nova recebe fatos da fatia 2, ganha pausa e janela julgadas e é chamada por modo explícito do DIFF e pela bateria. O fechamento lateral permanece na porta antiga. `alimentacao.py:35-50,350-362`; `fechamento.py:1525-1556`; `diff_calculador.py:345-346,451-461`.

**Selos complementares específicos da fatia 3:**

- A exigência de aplicar a janela vale para a porta nova e antiga. O detector atual aceita os carimbos do v2 e a chamada à porta antiga. Acrescentar prova do caminho novo com mutante que retire a aplicação da janela. `test_chamador_do_calculador_aplica_a_janela.py:60-120,124-169`.
- Manter os imports existentes e acrescentar verificação do módulo novo, sem duplicar o deslocamento do marco nem a aritmética da extra declarada. `test_janela_he_regra.py:115-159`; `test_janela_he_saida.py:187-202`; `test_o146_extra_declarada_da_escala.py:430-461`.
- Manter carimbo antigo e selo de escritores. `test_s5b_porta_unica.py:137-154`.
- Se aparecer recorte novo no inventário de turnos, registrar a ocorrência pela mesma pergunta, sem aumento de catraca. `app/core/tests/test_medida_turno_do_par.py:312-321,634-636`.
- Preservar teto de consultas, contagem de `on_commit`, ausência de dia civil e julgamento cru de tipo. `test_selo_chokepoint_escrita.py:344-353`, `test_contract_no_batida_date.py:427-449`, `test_contract_no_raw_tipo_judgment.py:58-75`.

Decisões de HE podem ser carregadas de uma vez, por empresa e janela, usando o mesmo filtro vigente já empregado em `app/ponto/services/he_pendente_lavrado.py:217-221`.

Censo de consumidores, escritores e caminhos de tela, espelho, calendário e TXT encaminhado ao agente principal. Frequência efetiva, desempenho e igualdade do dinheiro em produção [nao verificado].

## 29/12 22:21 · sessao 58ddc83b2de0 · - · - · origem=Ronald (tmux)

- A porta atual tem dois consumidores diretos, `app/ponto/services/fechamento.py:1525-1556` e `app/ponto/management/commands/diff_calculador.py:345-346,451-459`. É chamada por pessoa e competência. A falha da versão lateral pode impedir a marca de completude. `app/ponto/services/fechamento.py:1567-1580`
- O cadastro da CCT ainda é resolvido no início da janela. O vínculo é consultado diariamente, com retorno ao template declarado quando o juiz cala. `app/ponto/calculador/alimentacao.py:489-506,523-535,607-624`
- O fechamento carrega feriados e células em lote, mas volta a carregar vínculos e resolver feriados por pessoa. `app/ponto/services/fechamento.py:829-858,900-910`
- A consulta exclusiva da régua diária continua acessando o banco. Seus leitores diretos localizados são testes. `app/ponto/calculador/periodo.py:515-523`; `app/ponto/tests/test_o280_bateria_da_lei.py:3732,5541`.
- O fallback de feriado descrito na O300 já foi restringido no v2 vivo. O conjunto injetado responde inclusive os dias sem feriado. `app/ponto/motor_calculo_v2.py:1087-1098`
- A CCT exige alimentação em lote pela autoridade existente. O selo atualmente exige que somente `_aplicacao_vigente` consulte `AplicacaoConvencao`. Um carregador exclusivo no mesmo módulo deve ter papel de alimentação explicitamente provado, preservando o juiz e os quatro arquivos do inventário. `app/core/tests/test_regua_pela_empresa.py:320-416`
- Preservar integralmente a porta antiga, seus selos e escritores. A nova porta entra apenas pelo motor novo, bateria e ramo explícito do DIFF. Os selos exigem chamada das duas metades antigas, inexistência de pareamento direto no comando, vínculo diário e ausência de escolha silenciosa de flags CCT. `app/ponto/tests/test_s5b_porta_unica.py:49-135,182-246,393-449`
- A prova atual de desempenho cobre exclusivamente a conta pura. Acrescentar prova de carregamento constante para várias pessoas e dias e zero consultas dentro do processamento diário. `app/ponto/tests/test_o280_bateria_da_lei.py:3744-3769`; `app/docs/BACKLOG.md:1792,1808`
- Nenhuma medição de produção ou execução de testes foi realizada. [nao verificado] [nao verificado]

## 29/12 22:21 · sessao 7c4b7ec22c41 · - · - · origem=Ronald (tmux)

Leitura concluída, sem executar testes ou gravar arquivos. [nao verificado]

- **Pausa:** L-031 e L-032, `app/docs/LEIS.md:79-82`. A pausa batida sai do trabalho em qualquer duração. A presumida sem horário só sai quando a jornada ultrapassa 4 h, `app/docs/CORTES.md:954`. A pausa por duração sem trilha desconta sem indenizar e mantém a pergunta pertinente, `app/docs/CORTES.md:1018`. Quando não tem posição, desconta primeiro da base e do trecho diurno, `app/docs/CORTES.md:1015`.
- **Janela HE:** L-097, `app/docs/LEIS.md:117`. Saída além do marco conserva trabalho e noturno, mas classifica a HE pela decisão. A antecipação da entrada conserva trabalho exclusivamente no turno que cruza a meia-noite. O corte específico abrange 12x36 e Comercial, `app/docs/CORTES.md:961`. Saída de turno diurno também fica coberta pela RAMO2(b), `app/docs/PROMPTS.md:2846,2928,3065`.
- **DIA:** os quatro casos com pausa paga estão identificados em `app/docs/CORTES.md:3666`, mas só o de origem tem horários fornecidos. Outros dias com cadastro declarado certo estão registrados em `app/docs/CORTES.md:2284`. Filtrar pela regra posterior de `app/docs/CORTES.md:3613-3615`. Os dados completos desses dias estão [nao verificado].
- **Col992:** fixture disponível em `app/ponto/tests/test_par_repetido_pelo_marco.py:43-48`, com tipos trocados, órfã e cadastro divergente. Portanto vai ao DP. A conta documentada é 623 − 118 ≈ 505 minutos, `app/docs/CORTES.md:3479,3612`.
- **Casos da bateria:** pausa real curta `app/ponto/tests/test_o280_bateria_da_lei.py:3639`, duas pausas `:3709`, pausa deslocada `:3815`, par após meia-noite `:4972`, par inteiro antes do marco `:5042`, cauda I28 `:5092-5252`. Pausa fixa congelada, parcialmente alcançada, ausente e curta em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:355-455,549-566`.
- **Pergunta de lei 4–6 h:** a elegibilidade da pausa está respondida por `app/docs/CORTES.md:954`. A disputa sobre piso de indenização, cadastro de duração e default de 60 permanece para a fatia 6, `app/ponto/calculador/periodo.py:196-210,308-333`. Na fatia 3, entregar fato, fonte e elegibilidade preserva esse limite.

PERGUNTAS DE LEI DA FATIA 3: 0.

## 29/12 22:21 · sessao faec4143a23c · - · - · origem=Ronald (tmux)

- Vínculo diário: `escala/alimentacao.py:248-308`; geradora da célula dentro da vigência inclusiva. Geradora ausente da carga ou fora de vigência devolve `None`. Sem geradora, aplica precedência dos vínculos vigentes. Carregadores existentes em `:54-84,111-170,354-379`.
- Convenção: `core/regua_cct.py:237-280,344-433`. Empresa CLT vence CCT; aplicação vigente específica vence geral; empate e lacuna resultam em piso legal com motivo. A escolha é por dia. L-034 a L-036, `app/docs/LEIS.md:84-86`.
- Feriado: `core/feriados.py:57-83,96-168`. Local do vínculo diário; nacional para todos, estadual pela UF, municipal pela UF e município. Sem município, apenas nacional. Intervalo completo fornecido por carga.
- O300 registra custo histórico. O v2 já distingue calendário injetado de consulta ausente em `app/ponto/motor_calculo_v2.py:1087-1098`. A porta nova deve entregar calendário explicitamente injetado, inclusive vazio.
- A ausência de célula ainda pode consultar feriados indiretamente. Acrescentar alimentação opcional aos dois leitores `escala/utils.py:2394-2510`, encaminhando feriados a `EC.eh_dia_trabalho`. Esse caminho requer célula/DNA, folgas, vínculos e feriados carregados por lote.
- A prova de CCT deve migrar para teste da porta nova. Preservar o teste da lavra lateral com falha esperada e seu gêmeo histórico (`app/ponto/tests/test_v3_fator_noturno_vinculo.py:50-63`). Pela L-036, o caso tem 420 minutos noturnos no 12x36 e \(360\times60/52,5=411,42857\) no 6x1.
- Não criar segundo resolvedor de `AplicacaoConvencao`. O selo exige um único sítio de resolução, `app/core/tests/test_regua_pela_empresa.py:320-336,338-416`. Carregar em lote dentro de `core/regua_cct.py`, mantendo o predicado de vigência e precedência comum aos leitores.
- Não reconstruir históricos de regime empresarial ou alterações de convenção que o cadastro não preserva. Essa informação no período de produção está [nao verificado].
- Não houve alteração de arquivo, execução de teste nem consulta a produção. [nao verificado]

## 29/12 22:21 · sessao 4d6cf8331f77 · - · - · origem=Ronald (tmux)

- A regra do cadastro diário está decidida pelas L-020, L-021, L-034–036, L-085, L-086 e L-132. A L-086 foi parcialmente revogada quanto à dobra do feriado previsto. `app/docs/LEIS.md:71,72,84–86,119–120,155`.
- O caso S4 fixa 420 minutos noturnos no 12x36 e 411,428571 no 6x1. A prova atual passa pela lavra lateral, que permanece isolada. Escrever o caso equivalente pela porta nova. `app/ponto/tests/test_v3_fator_noturno_vinculo.py:19–62`.
- A ausência de vigência própria em `AplicacaoConvencao` impede recuperar historicamente a ativação da aplicação. A obra específica está registrada sem vez. A F4 pode resolver por dia a vigência da convenção e do vínculo com o cadastro existente. `app/core/models.py:146–166`, `app/docs/BACKLOG.md:1864`.
- O caso col922 tem 525 minutos, com cadastro exato [nao verificado]. `app/docs/CORTES.md:3438`. Os demais casos guardados pela DIA não foram individualizados integralmente no dado fornecido. `app/docs/CORTES.md:3661–3666`.
- Os casos e mutantes sugeridos foram encaminhados ao agente principal. Nenhum arquivo alterado ou teste executado. [nao verificado]

PERGUNTAS DE LEI: 0

## 29/12 22:20 · sessao 2120ccd87aa1 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila [nao verificado] | proximo: conferir a copia | onde: app/relatorios/views.py:1373

Os comandos exigidos ainda não foram executados. [nao verificado]

Não há laudo válido nesta resposta.

## 29/12 22:18 · sessao 61aa7bfa0c3f · ESCOPO-POR-BASE · verificador · origem=Code

Não consigo concluir a verificação solicitada. O fechamento do D-5 permanece [nao verificado].

O anexo x_9 informa suíte verde no hash indicado, com 23.385 testes executados. [nao verificado independentemente] [nao verificado]

## 29/12 21:32 · sessao ed6585b63c6f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | erradas 14 | esquecidas 10 | perguntas 3 | proximo: aviso ao Ronald | onde: app/docs/BACKLOG.md:3074

Conferência pelo anexo x_1. O arquivo da lista indicado no aval não existe na cópia [nao verificado]. Uso as abreviações de arquivos da própria lista.

### 1. Correções das linhas

- **1:** filtro Posto existe, mas a cobertura das inconsistências ainda precisa ser demonstrada. Condição parcialmente cumprida. T:50; CORTES.md:2114.
- **6:** o ✓ valida várias perguntas do chamado. O futuro lote aceita somente classe A. Confirmar individualmente já existe. A equivalência integral precisa de prova. app/chamados/views_cobrar.py:238–312; R:119.
- **11:** o link alternativo Gestão de HE atende inclusive à falta de retrato. Preservar esse caminho até comprovar cobertura. C:125; app/chamados/services/resolver.py:67–83.
- **12:** o calendário da Resolver é individual. A Central apresenta um quadro por competência e empresa. Equivalência parcial. H:73; partials/_he_da_central.html:7–19.
- **13:** Autorizar e Dar ciência substituem decisões, mas o link atual abre a Gestão de HE. A página antiga também atende Relatórios. partials/_he_da_central.html:19; app/templates/relatorios/index.html:115.
- **16:** abrir pessoa funciona para casos presentes no filtro. Um chamado fora dele pode levar a outro caso. app/chamados/views_resolver.py:411–424.
- **27:** acrescentar a emenda que manda Regularizar disputa para Mais, pelos botões pendentes. CORTES.md:2980 e 2984.
- **41:** abrir o registro de ausência também registra ciência e permite consultar pela permissão `ver_ausencias`. Aprovar/Rejeitar cobre apenas a decisão. app/chamados/views.py:1657–1680.
- **42:** a retirada de Mover para depende da cobertura dos atos que encerram os casos, inclusive os pendentes. CORTES.md:2114 e 2984.
- **44 e 45:** o corte exige o limite de uso em 30 dias. A medida individual de Assumir e Liberar está [nao verificado]. CORTES.md:2110–2114.
- **50:** a referência aponta para Abrir lote. A página também permite criar lote e acessar sua edição. regularizacao_painel.html:18,38.
- **51 e 52:** ficam no detalhe pela decisão vigente sobre batida sem localização. CORTES.md:2284 e 2988.

As demais referências conferem pelos controles citados, com a condição geral da nova porta, dos botões pendentes e da validação do dono. app/colaboradores/mixins.py:368; CORTES.md:2118; BACKLOG.md:3098.

### 2. Dez grupos de controles esquecidos

1. Pílulas Validar, Cobrar, Decidir e Arquivados. Precisam do novo significado de acompanhamento. C:46,49,91,94; CORTES.md:2115.
2. Coluna Atribuído a. Sua utilidade precisa ser revista junto da saída de Assumir/Liberar. L:25,96.
3. Filtro de urgência e filtro de encerrados. Preservar na consulta. C:164–185.
4. Links telefônicos na lista e no resumo. Preservar para contato. L:57; partials/_lista_resumo.html:39.
5. Abrir fio e Ficha completa. Preservar como consulta. partials/_lista_resumo.html:54; C:284.
6. Contagem do botão de lote e link Cadastro x Realidade da prévia. O destino do segundo precisa continuar acessível. C:17; partials/_lote_preview.html:17.
7. Números atuais de Equipe, contagem automática e placar de aceite. Precisam constar individualmente na troca. C:133–139; partials/_raiox_lente.html:18–36; CORTES.md:2291.
8. Editor dos lotes de regularização, com Remover, Adicionar e Enviar. regularizacao_editar.html:30–66.
9. Alterar status e Enviar no painel do turno, outra cópia do formulário de decisão. partials/painel_chamado_turno.html:69–84.
10. Links para detalhes de chamados externos na ficha e no fio. Preservar a consulta. F:291; M:735.

### 3. Portas e endereços que precisam sobreviver

- Regularização de batidas tem porta própria da Supervisão. app/chamados/views_regularizacao.py:19–34.
- Disputas administrativas mostram todas as disputas abertas da pessoa. Mais precisa alcançar também as que ficaram fora da fila da Resolver. app/chamados/views_disputa_admin.py:38–58; app/chamados/views_resolver.py:405–424.
- As ações de escala da Resolver ainda enviam ao endereço do detalhe. Preservar o servidor ao retirar os botões. R:265–280.
- Avisos externos omitidos incluem batida sem posto, tentativa em férias, ausência e escalonamento de disputa. app/ponto/utils.py:73,152; app/ponto/management/commands/detectar_ausencias.py:796; app/ponto/management/commands/escalonar_chamados_supervisao.py:102,118,176,192.
- Avisos de aceite de escala e agenda ao colaborador precisam continuar abrindo o detalhe. app/colaboradores/views.py:2765; app/colaboradores/services/vinculo.py:471.
- Quantidade de contas atingidas e uso efetivo dessas portas em produção [nao verificado].

### 4. Perguntas ao dono

**Pergunta original 1 respondida:** manter a decisão de GPS sem localização no detalhe. CORTES.md:2284,2988; LEIS.md:760.

1. **Quem pode abrir Equipe?** A) Quem abre a Central poderá conferir o trabalho realizado. B) Somente quem já tem direito à Gestão de campo. Recomendo B, por preservar o acesso atual. CORTES.md:2291; app/core/views_painel_campo.py:90.

2. **Onde decidir proposta de escala que só corrige cadastro?** A) Deixar os dois botões excepcionalmente no fio. B) Abrir a proposta na Resolver fora da fila, preservando a decisão para quem a utiliza hoje. Recomendo B. M:48–65; R:282; CORTES.md:2113.

3. **Onde confirmar o lote oferecido pelo assistente?** A) Manter a confirmação no próprio assistente, mediante exceção expressa. B) Abrir a lista da Resolver para revisar e confirmar. Recomendo B, conforme o lugar único de decisão. CORTES.md:2110–2112,2117; app/templates/core/_copiloto.html:239.

### 5. Ordem dos pousos

- **Antes:** botões pendentes no ar, validação pelo dono, nova porta e conferência das permissões. BACKLOG.md:3098; anexo x_2, itens 1–3.
- **Pouso 1:** aceite nas pílulas e Equipe, após decisão sobre seu acesso. Chegou e viu consta como entregue. BACKLOG.md:3087; CORTES.md:2291. [nao verificado]
- **Pouso 2:** cobertura das propostas sem caso e demais destinos pendentes. GPS sem localização pode permanecer no detalhe. CORTES.md:2284,2988. [nao verificado]
- **Pouso 3:** retirada autorizada dos controles, simultaneamente nas telas repetidas, com seus links de chegada funcionando. Depende dos anteriores, das medidas pendentes e de novo aval. CORTES.md:2114–2118; anexo x_2, item 4. [nao verificado]

Os três pousos fazem sentido com essas correções. Os tetos de linhas precisam ser revistos após incorporar os controles esquecidos [nao verificado].

## 29/12 21:32 · sessao 5798681c2a3b · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie da fatia 2, condicionada à prova verde da 1 | onde: .claude/skills/fila-e-dossie/SKILL.md:34

**DIVERGENCIA**
Nenhuma regra viva encontrada que contrarie o aval sem emenda expressa. A conferência não certifica código futuro nem impacto em produção. [nao verificado]

**1. ENTRADA-DE-OBRA**

- (a) O motor novo ainda recebe dia, pares, pausa e bases da HE julgados pelo v2. A CCT é consultada no início da janela. app/ponto/calculador/alimentacao.py:96-135,489-506
- (b) Existe risco pelos leitores compartilhados. `particionar_ft` já participa do dinheiro pago e o fechamento grava a versão lateral. Impacto zero efetivo [nao verificado]. app/ponto/services/fechamento.py:1241-1265,1525-1556
- (c) O trabalho exige alimentação própria do motor novo. O cadastro incorreto continua destinado à lista do DP. app/ponto/calculador/alimentacao.py:96; app/docs/CORTES.md:3605-3616
- (d) A DIA está parada pelo corte e o esmeril tem autorização de leitura. A situação operacional atual dos demais juízes está [nao verificado]. app/docs/CORTES.md:3615,3665
- (e) Os tetos de produto/teste/voltas coincidem entre x_1 e x_3, seção 6.1. F2: 220/160/2. F3: 150/140/2. F4: 140/100/1. Registro na cópia [nao verificado]. [nao verificado]

**2 e 5. CONFERÊNCIA DO AVAL E DO PLANO, ITEM POR ITEM**

- (1) Compatível. O v2 permanece inviolável. Herança inclusiva, L-085, L-087, L-088 e L-132 preservadas. As 26 h continuam cortando. app/docs/CORTES.md:3554,3557; app/docs/LEIS.md:119-122,155; CLAUDE.md:123
- (2) Compatível. A pausa segue L-031/L-032 e a janela segue L-097, inclusive a emenda da entrada antecipada no turno que cruza meia-noite. app/docs/LEIS.md:79-82,117
- (3) Compatível. Vínculo por vigência, DNA da célula soberana e grade como fonte única do previsto. Carregamento em lote obrigatório pelo aval. CLAUDE.md:129-136; app/core/juizes.py:193-197,1343
- (4) Compatível. Casos pela regra antes do código, incluindo propriedades fixas. CLAUDE.md:39-60
- (5) Compatível com isolamento da lavratura atual e prova antes/depois do que paga. app/ponto/services/fechamento.py:1470-1577
- (6) A corrente antecipada está expressamente autorizada em x_1, item (6). F3 e F4 dependem da F2, conforme x_3, §6.1. Registro atualizado [nao verificado].
- (7) A transferência da vaga está expressamente autorizada. A preservação do trabalho em voo respeita .claude/skills/fila-e-dossie/SKILL.md:17-21,35.
- (8) Mapa e aviso final estão autorizados em x_1. O mapa definitivo ainda não foi localizado. [nao verificado]
- EMENDA: a segunda porta e a duplicidade temporária do vão são dispensas expressas. A dívida dos 23 lugares e o placar 19/20 permanecem. app/docs/CORTES.md:3664; app/docs/LEIS.md:140,143
- QUEM E COMO e TETO: compatíveis com mão única, pergunta de lei numerada e limite escrito. CLAUDE.md:151-165,273-281

**OBSERVACAO — seis complementos ao plano**

- O1 — Item 2 do plano: completar o dossiê com fonte, unidade, universo, exclusões, escala, padrão, matriz de transições e arquivos em voo. .claude/skills/fila-e-dossie/SKILL.md:34
- O2 — F2: preservar a separação dos blocos dentro do mesmo dia. A herança exige período anterior encerrado. app/docs/CORTES.md:3554; app/ponto/motor_calculo_v2.py:2865-2868
- O3 — Item 5 do plano: demora maior reprova. Se leitor compartilhado mudar de resposta, retirar a mudança da fatia e devolver ao dono do aval, conforme x_1, item (5). Medições [nao verificado].
- O4 — Item 6 do plano: explicitar parada por teto ou voltas esgotadas, sem empilhar trabalho dependente. CLAUDE.md:278-281
- O5 — Item 6 do rito: incluir LEI-AKITA no commit, B3 regular, certificação e conferência da árvore que efetivamente sobe. CLAUDE.md:63-70; .claude/skills/paradas-e-avais/SKILL.md:15-26; .claude/skills/raias-e-pouso/SKILL.md:42-48
- O6 — Item 8 do plano: incluir no pedido final os tetos recalibrados das fatias 5–7, conforme x_1, item (8). Registro [nao verificado].

**3. SELOS E CONTRATOS**

- Porta atual e assinatura obrigatórias, DIFF chama ambas as metades, pareamento próprio proibido no comando e na alimentação atual. app/ponto/tests/test_s5b_porta_unica.py:49-135
- Vínculo diário pelo juiz existente, sem consulta crua no laço de dias. app/ponto/tests/test_s5b_porta_unica.py:182-245
- Juiz novo exige corte literal e mapa atualizado. bin/tests/test_juiz_novo_tem_corte.sh:28-44; bin/tests/test_mapa_juizes.sh:50-64
- Juiz declarado sem chamador e função órfã são cobrados pelo censo da superfície. Um chamador real no motor novo satisfaz a ligação. bin/esmeril_turno_censo.py:349-354; bin/tests/test_esmeril_turno_censo.sh:45-65
- O censo considera comandos Python de `app/` no universo de código de produção. bin/esmeril_comum.py:29-38
- Novas decisões por data civil, julgamento por tipo cru e falta de teto temporal têm contratos próprios. app/ponto/tests/test_contract_no_batida_date.py:427-448; app/ponto/tests/test_contract_no_raw_tipo_judgment.py:58; app/ponto/tests/test_contract_teto_temporal.py:108
- Conta pura com zero consultas e teto de custo do registro de batida. app/ponto/tests/test_o280_bateria_da_lei.py:3744-3769; app/ponto/tests/test_selo_chokepoint_escrita.py:344-353

**4. VERSÃO LATERAL**

- Recebe períodos, dia, bases, pausas, rubricas, mapas da grade e ajustes mensais. app/ponto/services/fechamento.py:1525-1556
- F2 alcançaria dia/pares, F3 pausa/HE e F4 cadastro/CCT/feriado se alterassem a alimentação compartilhada. app/ponto/calculador/alimentacao.py:96-135,445-548
- A cerca fica na porta exclusiva do motor novo. Preservar a cadeia atual `insumos_do_calculador` → `rubricas_por_dia` e seus auxiliares compartilhados. Falha lateral pode impedir a marca de lavratura completa. app/ponto/services/fechamento.py:1525-1577

**6. PROIBIDO**

Compatível. Manter v2, versão pagadora, guarda, DIA congelada e placar 19/20. A competência 09 está na guarda e a 10 saiu dela. O aval continua proibindo gravação em competência entregue. app/ponto/services/fechamento.py:39-55,782-815; app/docs/CORTES.md:3615,3664

**7. CASO-DE-ORIGEM**

Col1102: 18:57–01:01 = 364 min. 02:01–06:51 = 290 min. Total **654 min = 10h54**, com pausa de 60 min e jornada pertencente ao dia 20. L-085 e L-031, app/docs/LEIS.md:119,79-80. Os segundos que dariam 655 min e o cadastro exato da pausa estão [nao verificado].

**8. O QUE SEGURA CADA POUSO** [nao verificado]

- F2: F1 provada, juiz registrado, dia e pares pela lei, borda inclusiva, teto temporal, troca de vínculo e dúvidas em aberto. app/docs/LEIS.md:119-122,155; CLAUDE.md:74-76
- F3: F2 provada, pausa e janela pela lei, caso de origem completo. app/docs/LEIS.md:79-82,117; CLAUDE.md:46-49
- F4: F2 provada, cadastro por vigência e carregamento em lote. app/ponto/tests/test_s5b_porta_unica.py:182-245
- Todas: teto, RED certo, mutantes, volta intermediária, verificador independente, igualdade do pago, desempenho, inteira, selos, APROVA-DIFF e merge/deploy juntos. CLAUDE.md:151-165; .claude/skills/cura-e-selos/SKILL.md:38-57; .claude/skills/raias-e-pouso/SKILL.md:43-50

**NAO VERIFICADO:** registro literal do aval novo em CORTES.json/CORTES.md, alterações recentes das duas linhas do BACKLOG, prova da F1, localização exata da cópia do vão na guarda da véspera e resultados das provas de produção. Ausências na cópia não constituem divergência. [nao verificado]

## 29/12 21:26 · sessao 1d6f22ac4c88 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a limpeza depende da nova porta, dos botões pendentes e de uma saída para GPS sem localização | linhas 52 | pousos 3 | perguntas 4 | proximo: conferencia | onde: app/docs/BACKLOG.md:3074

## 1. Tabela da limpeza

**Referências abreviadas** — arquivos em `app/templates/chamados/`, salvo indicação.

- **C** = painel_gestao.html · **L** = partials/_lista_chamados.html · **M** = partials/modal_fio.html.
- **D** = detalhe_local.html · **F** = fio_colaborador.html · **P** = partials/_pergunta_card.html.
- **R** = `app/chamados/services/resolver_caso.py` · **H** = `app/chamados/services/resolver_he.py` · **T** = resolver.html.
- **Mapa** = CENTRAL-DE-ACAO-MAPA-DA-TROCA, `app/docs/CORTES.md:2111–2118`. **Tarde** = TARDE-TRES-ITENS, `app/docs/CORTES.md:2291`. **Nada falta** = RESOLVER-NADA-FALTA, `app/docs/CORTES.md:2983–2985`.
- **Caso** = Resolver na pessoa, chamado e dia. A gaveta já aceita esses elementos (`app/chamados/views_resolver.py:411–433`).

**Condição geral:** todos os cortes esperam a validação dos botões pelo dono e a abertura da Resolver para quem abre a Central. A porta atual ainda exige `ver_saude_sistema` (`app/colaboradores/mixins.py:368`, aval x_1, itens 1–4). Cumprida na tabela significa que o substituto existe na cópia. Sua validação em produção está [nao verificado].

| O que sai | Onde está hoje | Equivalente na Resolver | Condição do corte | Cumprimento | Destino |
|---|---|---|---|---|---|
| 1. Inconsistências por posto (link) | C:17 | Filtro Posto, T:50 | Mapa 4, filtro disponível | cumprida | Resolver, Batida por posto |
| 2. Página Inconsistências por posto | app/templates/colaboradores/painel_inconsistencias_posto.html:5 | Filtro Posto, T:50 | Mapa 4, cobertura dos casos | nao da para saber pela copia | Resolver, Batida por posto |
| 3. Validar em lote (botão) | C:17 | nenhum | Mapa 2 | nao cumprida | depende dos botoes que ainda vao subir |
| 4. Página de prévia do lote | partials/_lote_preview.html:21 | nenhum | Mapa 2 | nao cumprida | depende dos botoes que ainda vao subir |
| 5. Validar estas respostas | partials/_lote_preview.html:27 | nenhum | Mapa 2 | nao cumprida | depende dos botoes que ainda vao subir |
| 6. Validar pelo ✓ da lista | L:83 | Confirmar, R:111, uma pergunta por vez | Mapa 1–2, lote equivalente | nao cumprida | depende dos botoes que ainda vao subir |
| 7. Cobrar pelo sino da lista | L:85 | Cobrar, R:362 | Mapa 1 | cumprida | Caso, lado Cobrar |
| 8. Cobrar resposta no fio | M:394 | Cobrar, R:362 | Mapa 1 | cumprida | Caso, lado Cobrar |
| 9. Cobrar TODOS | C:104 | nenhum | Mapa 1, Nada falta 3, filtros e prévia | nao cumprida | depende dos botoes que ainda vao subir |
| 10. Pílula HE | C:120 | Motivo HE, H:79 | Mapa 4 | cumprida | Resolver, HE |
| 11. Link alternativo Gestão de HE | C:125 | Motivo HE, H:79 | Mapa 4 | cumprida | Resolver, HE |
| 12. Gaveta HE por competência e empresa | app/chamados/views.py:885 | Calendário HE, H:73 | Mapa 4 | cumprida | Resolver, HE |
| 13. Abrir Gestão de HE da gaveta | partials/_he_da_central.html:19 | Autorizar/Dar ciência, H:79–86 | Mapa 1 e 4 | cumprida | Resolver, HE |
| 14. Botão Raio-X | C:254 | Lista e filtros, T:35–98 | Mapa 4, Tarde 4, aceite e Equipe | nao cumprida | Pílula Resolver |
| 15. Página/gaveta Raio-X | app/chamados/urls.py:28, partials/_raiox_lente.html:11 | Lista Resolver, T:74, sem substituto pronto para o placar | Tarde 4, aceite nas pílulas e placar em Equipe | nao cumprida | Resolver e Equipe |
| 16. Clique nas pessoas do Raio-X | partials/_raiox_lente.html:47 | Abrir pessoa, T:87 | Mapa 4 e 7 | cumprida | Caso |
| 17. Filtro de empresa do Raio-X | partials/_raiox_lente.html:5 | Empresa, T:42 | Mapa 4, Tarde 4 | cumprida | Resolver com empresa |
| 18. Validar resposta | M:327, P:115 | Confirmar, R:111–119 | Mapa 1 | cumprida | Caso |
| 19. Validar assim mesmo | M:312, P:91 | Confirmar assim mesmo, R:115 | Mapa 1 | cumprida | Caso |
| 20. Rejeitar resposta | M:343, P:137 | Não aceitar, R:125 | Mapa 1 | cumprida | Caso |
| 21. Corrigir resposta | M:357 | Outro horário, R:122 | Mapa 1 | cumprida | Caso |
| 22. Conferir data | M:182 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 23. Aplicar hora escrita na conversa | M:146 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 24. Reabrir questionário | M:419, D:331 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 25. Reabertura administrativa | M:436–461 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 26. Perguntar ao colaborador | M:677 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 27. Regularizar disputa | M:404, D:306 | nenhum | Mapa 4, preservar materialização de validadas sem gravação | nao cumprida | depende dos botoes que ainda vao subir |
| 28. Link Disputas | F:13 | nenhum | Mapa 3, encerrar disputa pela TI | nao cumprida | depende dos botoes que ainda vao subir |
| 29. Página Disputas | disputa_admin.html:13 | nenhum | Mapa 3, seleção de perguntas e motivo | nao cumprida | depende dos botoes que ainda vao subir |
| 30. Encerrar perguntas marcadas | disputa_admin.html:35 | nenhum | Mapa 3 | nao cumprida | depende dos botoes que ainda vao subir |
| 31. Aceitar GPS | M:559, D:266 | Aceitar a batida, R:190 | Mapa 1 | cumprida | Caso, GPS |
| 32. Aceitar GPS com advertência | M:570, D:267 | Aceitar com advertência, R:191 | Mapa 3 | cumprida | Caso, GPS |
| 33. Recusar batida GPS | M:582, D:268 | Recusar a batida, R:195 | Mapa 3 | cumprida | Caso, GPS |
| 34. Aprovar exceção | M:649, D:241 | Aprovar a batida, R:340 | Mapa 3 | cumprida | Caso |
| 35. Aplicar proposta de escala | M:55 | Aplicar, R:292 | Mapa 3, inclusive proposta que só corrige cadastro (M:48) | nao cumprida | Caso, ressalva na pergunta 3 |
| 36. Recusar proposta de escala | M:65 | Recusar, R:293 | Mapa 3, mesma ressalva | nao cumprida | Caso, ressalva na pergunta 3 |
| 37. Aceitar folga | M:601 | Aceitar folga, R:270 | Mapa 3 | cumprida | Caso |
| 38. Confirmar cadastro errado | M:617 | Confirmar, R:276 | Mapa 3 | cumprida | Caso |
| 39. Realocar pela régua | M:626 | Realocar, R:280 | Mapa 3 | cumprida | Caso |
| 40. Troca de plantão | M:94, D:45 | Mesma janela, partials/_resolver_pessoa.html:166 | Mapa 1 | cumprida | Caso, Escala |
| 41. Abrir registro e validar ausência | D:214 | Aprovar/Rejeitar, R:252–256 | Mapa 1 | cumprida | Caso, Ausência |
| 42. Mover para / Alterar status | M:713, F:269, D:393 | nenhum para a mudança livre de status | Mapa 4, fechamento pelo ato | cumprida | Caso |
| 43. Enviar encerrando pedido | M:723, F:279, D:406 | Responder e encerrar, R:200–202 | Mapa 1 e 4 | cumprida | Caso, Pedido |
| 44. Assumir chamado | F:226 | nenhum | Mapa 4, uso em 30 dias não superior a 2 | cumprida segundo o corte | Ficha de consulta |
| 45. Liberar chamado | F:218 | nenhum | Mapa 4, mesma medida | cumprida segundo o corte | Ficha de consulta |
| 46. Pedir confirmação de âncora legada | M:693 | nenhum | Mapa 4, resolver os dois chamados vivos | nao da para saber pela copia | Vincular → Escala (M:688) |
| 47. Aplicar correção sugerida da pergunta cega | M:198 | nenhum | Mapa 4, botão sem tratador | cumprida segundo o corte | Retirar botão |
| 48. Apagar pergunta cega | M:205 | nenhum | Mapa 4, botão sem tratador | cumprida segundo o corte | Retirar botão |
| 49. Link Regularizar batidas | F:19 | nenhum | Mapa 4, medir lotes em 90 dias | nao da para saber pela copia | Mais, se houver uso |
| 50. Página Regularizar batidas | regularizacao_painel.html:38 | nenhum | Mapa 4, Nada falta 5 | nao da para saber pela copia | Mesma página por Mais se houver uso |
| 51. Autorizar batida sem localização | D:255–266 | Aceitar a batida, R:190, inacessível pela fila normal | DUAS-RESPOSTAS 1 | nao cumprida | Pergunta 1 |
| 52. Autorizar sem localização com advertência | D:267 | Aceitar com advertência, R:191, inacessível pela fila normal | DUAS-RESPOSTAS 1 | nao cumprida | Pergunta 1 |

A regularização de disputa materializa respostas já validadas (`app/chamados/services/acoes_disputa.py:183`). O saldo dessas respostas, dos lotes de regularização em 90 dias e das duas âncoras antigas está [nao verificado].

## 2. O que fica

Cara, lista, busca, conversa, Painel Situacional, Nova solicitação, Lista detalhada, Colunas, Equipe, Comunicados e Histórico (C:10–17, 106–109, 131–151, 220–266, 288); responder sem encerrar, anexar espelho, PDF, resgatar arquivados, ficha e detalhe de consulta, aceite de escala e agenda pelo colaborador (M:705, D:133–199, 342–407, L:86, F:6; Mapa 7 e emenda Nada falta).

## 3. Batida sem localização

- Hoje é decidida no detalhe, autorizando com ou sem advertência (D:255–268).
- A Resolver possui ambos os botões, mas o teste exclui esse tipo da fila GPS (`app/chamados/tests/test_resolver_decide.py:623`, `app/chamados/tests/test_resolver_lista.py:362`).
- Saídas possíveis: manter excepcionalmente os dois botões no detalhe ou abrir o registro diretamente na Resolver, fora da fila e dos totais (`app/docs/CORTES.md:2284`).

## 4. Quem chega por fora

| Origem atual | Destino após a troca |
|---|---|
| Barra do sistema e sino da Central (`app/templates/base.html:171`) | Central |
| Alertas do painel inicial (`app/templates/core/_d2_alertas.html:13`, `_painel_card.html:45`, `_painel_card.html:70`) | Central para acompanhar, Resolver quando o clique for para decidir |
| Folha, Validar/Decidir no fio (`app/chamados/services/tarefa_do_dia.py:919`, `:944`) | Caso |
| Folha, Cobrar/Abrir no fio (`app/folha/retrato_folha.py:1154`, `app/templates/folha/_retrato_o_que_fazer.html:72`) | Caso |
| Folha, célula por colaborador (`app/folha/views.py:787`) | Resolver na pessoa e dia |
| Espelho (`app/templates/ponto/espelho.html:251`) | Caso |
| Calendário (`app/templates/colaboradores/partials/_calendario_grade.html:121`) | Caso |
| Cadastro x Realidade (`app/escala/services/cadastro_realidade.py:857`, `:893`) | Caso |
| Assistente e pautas (`app/templates/core/_copiloto.html:555`, `app/pautas/semanal.py:137`) | Resolver para decidir |
| Assistente, validação direta em lote (`app/templates/core/_copiloto.html:77`, `:200`) | Pergunta 4 |
| Justificativa (`app/templates/ponto/partials/painel_justificativa.html:86`) | Caso |
| Painel do turno (`app/templates/chamados/partials/painel_chamado_turno.html:69`, `:92`) | Caso para decidir, conversa para consultar |
| Fila de benefícios (`app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`) | Conversa na Central, decisão no caso |
| Diagnóstico da ficha (`app/colaboradores/services/drawer.py:147`) | Caso |
| Aviso de reabertura (`app/chamados/services/acoes_disputa.py:323`) | Caso |
| Push de nova solicitação pelo celular (`app/api/views.py:2155`, `:2162`) | Caso para a equipe |
| Alertas de cobrança (`app/chamados/services/cobranca.py:275`, `:282`) | Resolver, Cobrar |
| Avisos e Atendimento do colaborador no celular (`app/templates/core/dashboard_colaborador_v2.html:74`, `:80`) | Permanecem nas telas do colaborador |
| Relatórios, retorno após anexar espelho (`app/relatorios/views.py:1046`, `:1074`) | Detalhe de consulta |
| Histórico de arquivados (partials/_busca_arquivados.html:44) | Detalhe de consulta |
| Mesa de atendimento, endereço adicional independente | [nao verificado] |

O Raio-X da Folha permanece e continua usando `placar_aceite` (`app/folha/views_retrato.py:580`). Os endereços externos já enviados precisam continuar funcionando (Mapa 7).

## 5. Em quantos pousos cabe

Estimativa de linhas tocadas, incluindo remoções, com teto proposto [nao verificado].

| Pouso | O que leva | Produto / teste (teto) | Precisa estar no ar antes | [nao verificado]
|---|---|---|---|
| 1 | Aceite nas pílulas e Equipe usando o Histórico existente | 180 / 200 (250 / 300) | Chegou e viu, registrado no ar em `app/docs/BACKLOG.md:3087`; Tarde 4 |
| 2 | Saída para GPS sem localização e propostas sem caso, conforme as respostas abaixo | 120 / 150 (180 / 220) | Nova porta e botões da Resolver, `app/docs/BACKLOG.md:3098` |
| 3 | Retirar os botões, atalhos e páginas autorizados e trocar os links externos no mesmo pouso | 550 / 300 (750 / 450) | Pousos 1 e 2, medidas pendentes, validação e novo aval, Mapa 7–8 | [nao verificado]

A cobrança de permissões antecede a limpeza pelo aval x_1. A retirada simultânea da Central, fio, detalhe e troca dos links decorre do Mapa 7 (`app/docs/CORTES.md:2117`).

## 6. Perguntas que só o dono responde

1. **Onde decidir a batida sem localização?** DUAS-RESPOSTAS 1 manda preservar a decisão, sem escolher a saída definitiva (`app/docs/CORTES.md:2284`). **A)** Manter os dois botões excepcionalmente no detalhe, custo pequeno. **B)** Abrir diretamente na Resolver, fora da fila, custo médio.
2. **Quem pode abrir Equipe?** Tarde 4 deixa essa decisão aberta (`app/docs/CORTES.md:2291`). Hoje o Histórico pede `ver_gestao_de_campo`, equivalente a `gerir_usuarios` na cópia (`app/core/views_painel_campo.py:90`, `app/colaboradores/mixins.py:330`). **A)** Quem abre a Central, custo pequeno a médio. **B)** Quem tem direito de Gestão de campo, custo pequeno.
3. **Onde aplicar ou recusar uma proposta de escala que só corrige cadastro?** Mapa 3 manda levar os atos à Resolver, mas o fio aceita proposta sem pergunta resolvida (M:48) e a Resolver exige um chamado associado (R:282). **A)** Manter essa exceção no fio, custo pequeno. **B)** Oferecer a proposta na Resolver fora da fila, custo médio.
4. **O botão Validar em lote do assistente também sai?** Mapa 2 e 7 tratam do lote da Central e dos links externos. O assistente já possui comando próprio de validação (`app/templates/core/_copiloto.html:77`, `:200`). **A)** Mantê-lo, custo zero. **B)** Levar o clique para a Resolver, custo pequeno.

Os custos das quatro opções são estimativas [nao verificado]. A identificação independente do hash também está [nao verificado], pois a cópia não possui metadados Git.

## 29/12 21:23 · sessao b72e592a71fa · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/views_resolver.py:494

Junção concluída na cópia, sem commit. Medição por `git diff --numstat` contra a BASE: **24/25 linhas de produto e 32/60 de teste**. `git diff --check` sem apontamentos. [nao verificado]

### Os oito trechos

1. `app/chamados/urls.py:32` — rota do aviso ADMIN e duas rotas dos botões.
2. `app/chamados/views_resolver.py:13` — `Http404`, `HttpResponse` e `JsonResponse`.
3. `app/chamados/views_resolver.py:30` — permissões do ar e funções de cobrança e validação dos botões.
4. `app/chamados/views_resolver.py:37` — resposta de ação e descrição da escala preservadas.
5. `app/chamados/views_resolver.py:47` — guarda canônica do ar.
6. `app/chamados/views_resolver.py:491` — contexto do aviso ADMIN e dos dois botões.
7. `app/templates/chamados/partials/_js_resolver.html:707` — mensagem “Abrindo conversa…” com o argumento `coletivo`.
8. `app/templates/chamados/resolver.html:41` — datas digitáveis do ar preservadas.

### Itens 2, 3 e 4

- **F5-51:** juiz único em `app/colaboradores/mixins.py:368`, usado também na origem dos atos em `app/chamados/views.py:58`.
- **F5-50:** imports recompostos e chamadas ligadas às portas existentes de cobrança e validação. `app/chamados/views_resolver.py:31`, `app/chamados/views_cobrar.py:153` e `:495`.
- **F5-52:** campos e endereços do link antigo retirados da Central, da lista e da gaveta. A seta Central permanece. Nenhum botão depende exclusivamente daquele campo. `app/chamados/views.py:873`, `app/chamados/views_resolver.py:464`, `:553`, `app/templates/chamados/resolver.html:26` e `app/templates/chamados/partials/_resolver_pessoa.html:197`.

### Testes [nao verificado]

Nos cinco arquivos autorizados, **107 → 109 métodos de teste**. Dois novos e um reforçado, sem retirada dos anteriores. [nao verificado]

| Selo | Mutante que deve fazê-lo falhar |
|---|---|
| `test_resolver_mais_portas.py:326` | Restaurar o juiz duplicado ou ignorar o juiz canônico na guarda. |
| `test_resolver_mais_portas.py:338` | Restaurar a propagação do envelope antigo nos endereços da Resolver. |
| `test_resolver_conversa.py:239` | Retirar a mensagem específica de abertura da conversa. |

**[nao verificado]** RED executado, morte dos mutantes, suíte e caso de origem no navegador. A certificação permanece com o Code e o opus verificador. [nao verificado]

Juízes novos: **0**.

## 29/12 21:20 · sessao 337b5cd906cd · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: leituras dos itens (2) e (4) | onde: app/colaboradores/mixins.py:368

**DIVERGENCIA**

Nenhuma encontrada. As emendas expressas autorizam a abertura da Resolver e preservam as portas dos atos existentes. app/docs/CORTES.md:2031,2134,2980.

**ENTRADA-DE-OBRA**

- (a) Ainda não faz. A Central exige `_is_gestor`, enquanto a Resolver exige também `ver_saude_sistema`. app/chamados/views.py:836; app/colaboradores/mixins.py:368.
- (b) Nenhum cálculo de folha, ponto ou batida precisa mudar. app/chamados/views_resolver.py:485,520.
- (c) Cadastro ou aviso não resolvem a diferença de acesso entre as telas. app/colaboradores/mixins.py:368.
- (d) A virada mantém as perguntas a `tem_acao` e altera sua fonte. A obra pode consumir essa função existente. app/docs/CORTES.md:2921.
- (e) Teto explícito no aval fornecido, 40 linhas de produto, 150 de teste, uma volta. Lista com uma leitura e uma conferência. CLAUDE.md:277. [nao verificado]

**OBSERVACAO**

1. Item (1) — A Central usa grupos e `is_staff`. A integração deve preservar essa pergunta, inclusive perante a futura virada das contas. app/chamados/views.py:36,47.
2. Item (1) — Conta Campo permanece sem login próprio. Supervisor de posto mantém seu recorte de escala e a recusa de edição. app/docs/CORTES.md:3573,2890; app/api/login_helpers.py:156.
3. Item (1) — O fio já permite ao gestor consultar pessoas sem recorte. A Resolver acrescenta previsto, batidas e respostas do dia. Documento de ausência, HE e espelho conservam suas travas particulares. app/chamados/views.py:772,805,878; app/chamados/services/resolver.py:360; app/chamados/services/resolver_caso.py:224; app/chamados/views_resolver.py:435.
4. Item (2) — Encerrar e reabrir disputa aceitam `is_staff` além do grupo TI. É matéria do AVISO determinado pelo aval. app/chamados/views_disputa_admin.py:38; app/chamados/services/acoes_disputa.py:275.
5. Item (2) — Tela e servidor devem compartilhar a pergunta de permissão de cada ato, inclusive área responsável e alcance. app/docs/LEIS-UI.md:23,39; app/chamados/utils.py:76.
6. Item (4) — Batida sem localização continua decidida no detalhe até existir destino para a limpeza. Preservar também as condições do Raio-X e do aceite das cobranças. app/docs/CORTES.md:2284,2291.
7. Item (4) e REGISTRAR — Inventariar fio, detalhe, páginas e links, mantendo a limpeza condicionada a outro aval. app/docs/CORTES.md:2114,2118,2987.
8. EMENDA, VEZ e QUEM E COMO — Compatíveis com a ordem das contas e o rito de mão única. Registrar censo dos consumidores e triagem dos achados. app/docs/CORTES.md:3460,3581; .claude/skills/cura-e-selos/SKILL.md:32,38.

**PLANO DA SESSAO**

- 1 e 2 — Compatíveis com a entrada e a comparação prévia das permissões. CLAUDE.md:255; app/docs/CORTES.md:2134.
- 3 e 4 — Lista em leitura e construção posterior em cópia, dentro da autorização. CLAUDE.md:33; app/docs/CORTES.md:2119.
- 5 — Rito correto, incluindo volta intermediária, certificação e leitura final. CLAUDE.md:150; .claude/skills/suite-e-pistas/SKILL.md:46.
- 6 e 7 — Compatíveis com a espera expressa no aval e a prioridade das contas. app/docs/CORTES.md:3460,3581.
- 8 e Proibido — Compatíveis. A mudança autorizada é de acesso à Resolver e igualdade das guardas, preservando os escritores e as regras de decisão. app/core/portas.py:254; app/chamados/views_resolver.py:485.

**NAO VERIFICADO**

- Hash Git, registro dos dois cortes das 21h, código reunido dos demais botões, condição efetiva de produção e quantidade de contas para o AVISO. [nao verificado]

**5. Os quatro lugares do ADMIN**

- Calendário — app/colaboradores/views.py:2309.
- Rota do botão — app/chamados/views_resolver.py:70.
- Pessoa na página — app/chamados/views_resolver.py:316.
- Quadro na gaveta — app/chamados/views_resolver.py:399.
- Nenhum quinto consumidor ADMIN encontrado. O futuro botão da Central será consumidor da porta geral, conforme o anexo. app/chamados/views_resolver.py:42; [nao verificado] na cópia futura.

**6. O QUE SEGURA O POUSO** [nao verificado]

- Qualquer ato permitido na Resolver e negado pela Central. app/docs/LEIS-UI.md:23.
- ADMIN acessível a quem não tem a permissão exigida. app/colaboradores/mixins.py:368.
- Outros botões no ar e autorização expressa após o teste do titular. [nao verificado] [nao verificado]
- Tabela completa, caso de origem com quatro contas, RED e defeitos plantados, volta intermediária verde, suíte certificada, bateria e APROVA-DIFF. CLAUDE.md:22,46,150,177; .claude/skills/suite-e-pistas/SKILL.md:46.
- Merge e deploy no mesmo ato. .claude/skills/raias-e-pouso/SKILL.md:19.

## 29/12 21:15 · sessao 00735546682b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suíte | onde: app/templates/chamados/painel_gestao.html:254

Construído na cópia, sem commit. [nao verificado]

- Botão Resolver entre Colunas e Raio-X, com navegação imediata. `app/templates/chamados/painel_gestao.html:254,679`
- Permissão consultada uma vez na página cheia. `app/chamados/views.py:858`
- Registro da etapa 3 conforme o aval x_1. `app/docs/BACKLOG.md:3074`

**Teto medido pelo diff**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 26 | 30 |
| Testes | 80 | 80 | [nao verificado]
| Registro BACKLOG | 1 | |

Produto mais registro totalizam 27 linhas. O teste novo foi contado com `git diff --no-index`. [nao verificado]

**Leitores do endereço**

| Parâmetros | Leitor |
|---|---|
| `status`, `urgencia`, `q`, `empresa_id`, `praca_id`, `verbo`, `modo` | `app/chamados/views.py:842-852` |
| `colab_id`, `pagina` | `app/chamados/views.py:845-848` |
| `chamado_id`, `pergunta_id`, `foco`, `_abrir_volta` | `app/templates/chamados/painel_gestao.html:490-500` |
| `lado`, `empresa` | `app/chamados/views_resolver.py:120-121` |
| Período inicial | `app/chamados/views_resolver.py:125-140` |

**Cinco mutantes a plantar**

| Defeito | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Ler a empresa do endereço antigo | R2, `test_smoke_central_abre_resolver.py:65` |
| Inverter o lado | R2/R3, mesmo teste, linha 65 | [nao verificado]
| Liberar botão sem permissão | R1, `test_resolver.py:154` |
| Suprimir `history.replaceState` | R2, `test_smoke_central_abre_resolver.py:69` |
| Desabilitar o botão no clique | R3, mesmo teste, linha 72 | [nao verificado]

**Pendente:** execução dos REDs, mutantes, suíte, retorno real pelo navegador, fotografia da barra e APROVA-DIFF. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/templates/chamados/painel_gestao.html:679, testemunha=campos da própria Central, RED=R1 a R3, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

_8552 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
