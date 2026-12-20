# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:11** · publicado em **20/12/2026 15:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 20/12 15:04 · sessao 3da8dcac079d · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: continuar | proximo: medir H/D/M na main e fechar o contrato da f21d | onde: app/docs/CORTES.md:717,767

## 1. Decisão do LAÇO

**DECIDIDO PELA LEI-AKITA 1, 4, 6, 8 e 9: continuar, condicionado à medida de impacto | contestável.** A f21c resolveu os sete contraexemplos anteriores segundo os laudos fornecidos. As três questões restantes têm origens identificáveis. A condição quantitativa para decidir definitivamente o LAÇO permanece [nao verificado]. `CLAUDE.md:11-32,212-218`, `app/docs/CORTES.md:717,767`.

A redução de sete para três bloqueios indica progresso. A reincidência da classe de perda de identidade escalar, mesmo em outro arquivo, justifica a intervenção do LAÇO pelo corte mais recente fornecido. O texto integral da emenda por classe permanece [nao verificado]. `x_4_cortes.md:856`, `x_1_laudo_f21c_a.md:1`, `x_2_laudo_f21c_b.md:1`, `x_3_laco_f20d.md:1`.

O diff informado contém 59 arquivos, 5.951 inserções e 761 exclusões. Uma nova reformulação geral do motor precisaria justificar seu alcance diante do corte que concentrou o julgamento da pausa em `periodos_do_dia`. `x_6_stat.txt`, `app/docs/CORTES.md:767`.

## 2. Julgamento dos três bloqueios

### H — HE noturna do crédito aberto

**CONFIRMA o defeito no escritor da rubrica. A produção do contraexemplo específico do laudo ainda exige prova.** `app/ponto/motor_calculo_v2.py:1150,3105-3175,3899-3908`.

#### Contraexemplo passo a passo

| Passo | Resultado |
|---|---|
| Cadastro comercial 16h–22h, intervalo60 | Previsto líquido300. `app/ponto/juiz_batida.py:920-945` |
| Composição da parcela fechada 16h–23h30 | Presença450, pausa60, trabalhado390. `app/ponto/juiz_batida.py:1176-1291` |
| Crédito entregue ao período aberto | O portador recebe o trabalhado, conservando `saida=None`. `app/ponto/motor_calculo_v2.py:3117-3175` |
| Reapuração comercial | 390 − 300 = 90 minutos de HE50. `app/ponto/motor_calculo_v2.py:3822-3837,3891-3905` |
| Split noturno | `_aplicar_he_noturna` retorna pela ausência de saída. HE50 noturna fica zero. `app/ponto/motor_calculo_v2.py:1150-1151` |
| Consumo da f21 | A alimentação publica o zero do escritor. `app/ponto/calculador/alimentacao.py:722-731`, `app/ponto/calculador/regras.py:905-919` |

Com uma pausa integralmente diurna e os 90 minutos excedentes depois das 22h, o split esperado dessa composição seria HE50 noturna90 pela própria régua do sistema. `app/ponto/motor_calculo_v2.py:401,1148-1169`.

#### Guardas anteriores

O contraexemplo precisa atravessar quatro condições:

- Existência de parcela efetivamente fechada pelo juiz do turno.
- Ausência de pagamento anterior da mesma parcela.
- Aceitação da geometria pela composição da pausa.
- Existência de HE após aplicação da janela, do previsto e do déficit.

`app/ponto/motor_calculo_v2.py:3064-3106,3137-3175,3881-3908`.

Há uma guarda importante omitida pelo laudo. Uma pausa marcada que termina depois do último fechamento disponível invalida a composição determinada. Portanto, simplesmente acrescentar uma entrada após a S23:30 pode destruir a premissa do contraexemplo. `app/ponto/juiz_batida.py:1199-1200`.

A geometria mais promissora para reprodução pela porta real é a variante de um RED existente:

- Comercial 16h–22h, pausa por duração60, dia normal e janela desligada.
- E16h, S17h, E18h, E23h30.
- Primeira parcela60, pausa60, segunda parcela creditada330.
- Total390, excedente90.

O teste existente possui uma composição posicional análoga. A aceitação integral dessa nova geometria pelo pareador permanece [nao verificado]. `app/ponto/tests/test_intervalo_he_parcela_f12.py:111-125`, `app/ponto/turnos.py:393-440,621-658`.

Mesmo quando a composição determinada é recusada, o ramo de conservação histórica ainda pode creditar a parte fechada. A possibilidade do defeito do split permanece nesse ramo. `app/ponto/motor_calculo_v2.py:3159-3175`.

#### Main contra a cópia

O motor da main fornecido em x7 contém o crédito histórico de períodos abertos e o retorno antecipado de `_aplicar_he_noturna` quando `saida` é ausente. Esses mecanismos antecedem a obra. O trecho fornecido termina antes do override comercial, de modo que a comparação integral desse override na main está [nao verificado].

A alteração específica da f21 é o consumo da HE publicada, inclusive seu zero noturno. `app/ponto/calculador/alimentacao.py:722-731`, `app/ponto/calculador/regras.py:905-919`.

| Pergunta | Resposta |
|---|---|
| A f21 muda o dinheiro pago por H? | O novo consumo atinge a versão oráculo. O split isolado fica fora dos eventos financeiros emitidos pelo TXT. `app/ponto/services/fechamento.py:1510-1543`, `app/folha/export.py:441-460` |
| Pode gravar número incorreto? | Sim, o split incorreto pode integrar o fechamento e o `DiaPago`. `app/ponto/services/fechamento.py:1218-1221,1423-1426`, `app/ponto/services/dia_pago.py:205-208` |
| Muda uma exportada? | Alteração de TXT efetivamente entregue [nao verificado]. |
| Corrompe dado em silêncio? | Existe possibilidade de rubrica derivada incorreta, sem erro explícito do escritor. `app/ponto/motor_calculo_v2.py:1150-1151` |
| É irreversível? | Irreversibilidade [nao verificado]. |

A recomposição do adicional noturno integral pela obra constitui outra questão financeira. Sua variação precisa ser medida independentemente de H. `app/ponto/motor_calculo_v2.py:3137-3175`.

### D — duração cadastrada fora da impressão

**CONFIRMA.** O defeito está na identidade dos insumos da lavra. `app/ponto/services/cartorio.py:507-515,1698-1702`.

#### Contraexemplo passo a passo

1. Cadastro comercial 07h–12h, por duração, inicialmente295 minutos. A jornada bruta é300 e o cadastro admite a duração. `app/escala/models.py:594-623,642-649`.
2. Duas batidas E07h e S11h50, presença290. As duas pontas estão dentro da condição de julgamento da L-084. `app/ponto/juiz_batida.py:275-295,836-844`.
3. O desconto escalar295 não cabe na presença290. O juiz deixa de publicar as duas faltas escalares. `app/ponto/juiz_batida.py:262-278,342-352`.
4. O administrador corrige a duração para60 pela porta de edição. O valor é persistido. A derivação de `minutos_jornada` naquele trecho está restrita à criação. `app/escala/services/cadastro_tipo.py:240-248,282-309`.
5. A porta propaga a alteração aos vínculos. O DNA não contém a duração e a célula pode permanecer igual para a regeneração. `app/escala/services/cadastro_tipo.py:324-352`, `app/ponto/management/commands/gerar_celulas.py:104-112`, `app/ponto/portas/celula.py:349-365`.
6. As batidas, os marcos, os chamados e a versão continuam iguais. A impressão permanece igual. `app/ponto/services/cartorio.py:507-593`.
7. Numa competência aberta, com ata ordinária anteriormente lavrada na versão6, o cartório pula a célula antes de consultar o juiz escalar. `app/ponto/services/cartorio.py:1684,1698-1702,1724-1751`.
8. Se consultado novamente, o juiz aceitaria o desconto60 e publicaria as duas identidades `intervalo_ida/S` e `intervalo_volta/E`, ambas sem hora nominal. `app/ponto/juiz_batida.py:262-278,342-352,840-849`.

#### Guardas anteriores

O contraexemplo exige dia encerrado, trabalho previsto, intervalo livre, família contínua, pontas externas reconhecidas, ausência de dispensa e ausência de condição impeditiva da apreciação. Essas condições são compatíveis com a construção acima. `app/ponto/juiz_batida.py:275-295,326-352,825-849`.

`forcar=True` contorna o pulo ordinário. Além disso, a existência de faltas anteriores já constitui condição especial de relavratura. Por isso, o sentido mais discriminante do RED é duração excessiva → duração admissível, começando com ata sem falta escalar. `app/ponto/services/cartorio.py:1698-1702`.

#### Main e dano

A lacuna de impressão pertence a uma família histórica documentada no BACKLOG. A consequência de omitir as perguntas escalares nasce da obra. A confirmação textual da impressão inteira da main está [nao verificado]. `app/docs/BACKLOG.md:1144-1148`, `app/ponto/juiz_batida.py:840-849`.

Há persistência potencial de ata desatualizada e perda silenciosa da pergunta devida. Dinheiro efetivamente incorreto, conteúdo de exportada alterado e irreversibilidade permanecem [nao verificado]. `app/ponto/services/cartorio.py:1698-1751`.

### M — materialização da volta escalar

**CONFIRMA.** A identidade criada pela obra é descartada no caminho de materialização. `app/chamados/juizes.py:604-646`, `app/chamados/services/materializacao.py:550-591`.

#### Contraexemplo passo a passo

1. Cadastro contínuo 07h–16h, intervalo livre por duração60, batidas externas E07h/S16h.
2. A presença é540 e comporta o desconto60. As duas identidades escalares são publicadas sem hora. [nao verificado]
3. A fábrica de disputas cria a pergunta de volta do intervalo, com motivo `intervalo_volta` e tipo esperado `E`.

`app/ponto/juiz_batida.py:262-295,825-849`, `app/chamados/services/disputa_emissao.py:830-832,924-950`.

O colaborador responde ida12h e volta13h. Na materialização da volta:

| Operação | Resultado |
|---|---|
| Procurar a identidade pelo motivo | O filtro exige `hora`, descartando a identidade escalar. `app/chamados/juizes.py:616,644` |
| Procurar marco nominal | A grade oferece E07h e S16h. `app/escala/services/leitor_celula.py:204` |
| Distância até E07h | 360 minutos. |
| Distância até S16h | 180 minutos. |
| Tolerância nominal | 240 minutos. `app/chamados/services/declaracao_texto.py:26` |
| Resultado | Seleção nominal `S`, seguida de incompatibilidade com o tipo esperado `E`. `app/chamados/services/materializacao.py:574-591,746-755` |

A guarda termina o ato antes do plantio. `app/chamados/services/materializacao.py:1554-1567`.

#### Guardas anteriores

A porta ordinária permite chegar ao materializador quando a pergunta está viva, possui resposta válida, pertence a competência aberta e satisfaz as guardas temporais. `app/chamados/services/validacao.py:773-809,2124-2191`.

A tentativa de materialização do par também utiliza o mesmo derivador de tipo. Se ele recusa a volta, a derivação conjunta pode falhar antes da materialização avulsa. Assim, a guarda anterior reproduz o defeito. `app/chamados/services/materializacao.py:186-252`, `app/chamados/services/validacao.py:835-849`.

**Recuperar o tipo em `entrada_de_marco` é insuficiente.** Se `_tipo_pelo_marco` continuar procurando o nominal, ainda poderá produzir `S` e acusar divergência contra `E`. `app/chamados/services/materializacao.py:556-591,750`.

O x8 anunciado na pergunta não consta do dado recebido. O comportamento textual de `entrada_de_marco` na main permanece [nao verificado].

A incompatibilidade nasce da representação introduzida pela obra. O efeito demonstrado é a recusa de resposta correta, com ausência de plantio. Dinheiro gravado incorretamente, corrupção de batida, alteração de exportada e irreversibilidade permanecem [nao verificado]. `app/ponto/juiz_batida.py:267-278`, `app/chamados/services/materializacao.py:746-755,1554-1567`.

## 3. Comparação com as sete classes anteriores

| Atual | Par anterior | Classe |
|---|---|---|
| H | B2 e B6 | Contrato de consumo da consequência financeira da pausa. Há afinidade de domínio, mas outra causa imediata. Em B2/B6 o leitor substituía a HE publicada. Em H o próprio escritor fornece split zero. `app/ponto/calculador/regras.py:905-919`, `app/ponto/motor_calculo_v2.py:1150,3905-3908` |
| D | B4 | Identidade incompleta da fotografia lavrada e reconhecimento insuficiente dos seus insumos. B4 tratava da fronteira da versão entregue. D trata do fato cadastral omitido. `app/ponto/services/cartorio.py:515,1432-1450,1698-1702` |
| M | B3 | Perda da identidade escalar por consumidor que exigia horário nominal. É a reincidência causal mais direta. `app/ponto/services/lastro.py:76-83`, `app/chamados/juizes.py:616,644` |

B5 permanece uma questão de horizonte e B7 de contribuição financeira posteriormente invalidada. Esses mecanismos são distintos dos três bloqueios atuais. `app/ponto/services/cartorio.py:1727-1731`, `app/ponto/motor_calculo_v2.py:1693-1712`.

## 4. Censo dos produtores e leitores

### H

A porta de produção é `recalcular_fechamento_mes`, pela apuração do vínculo em fatias e pelo resultado final do `MotorComercial`. O estado requer um dia de trabalho com crédito de parte fechada, HE positiva e o período aberto como destinatário da HE diária. `app/ponto/services/fechamento.py:167-248,648-673`, `app/ponto/motor_calculo_v2.py:3064-3175,3899-3908`.

O RED deve preferir cadastro comercial contínuo, jornada que alcance a noite, intervalo cadastrado, janela desligada ou exceção autorizada, com a geometria julgada pela porta real. A ocorrência efetiva em produção está [nao verificado].

### D — quem mais lê a duração

| Consumidor | Leitura |
|---|---|
| `intervalo_cadastrado` | Leitor do cadastro. `app/ponto/juiz_batida.py:136-188` |
| Juiz da ata | Produz e reconhece identidades escalares. `app/ponto/juiz_batida.py:793,835-849` |
| Juiz financeiro | Valora descontos, déficits e parcelas. `app/ponto/juiz_batida.py:509,993,1163` |
| Juiz do previsto e intervalo declarado | Consome a duração aplicável ao dia. `app/escala/utils.py:1789,2411,2498` |
| Validação cadastral | Confere a duração declarada. `app/escala/models.py:609-623` |
| Diagnóstico Cadastro × Realidade | Leitura do cadastro no diagnóstico. `app/escala/services/cadastro_realidade.py:93` |

Outro insumo fundamental fora da impressão é **`intervalo_livre`**, embora integre o DNA e seja consultado na publicação escalar. `app/ponto/management/commands/gerar_celulas.py:104-112`, `app/ponto/services/cartorio.py:515,1725`.

A família do cadastro, identificada por `tipo_base` e `tipo_ciclo`, também condiciona a decisão escalar. A flag `intervalo_indenizavel` participa da decisão financeira e igualmente fica fora daquele conjunto de insumos. `app/ponto/juiz_batida.py:258,326-339,566,870,1040`, `app/ponto/services/cartorio.py:515`.

### M — leitores de `marcos_faltantes`

O censo encontrou **três leitores que exigem hora explicitamente e um quarto que depende de horas ordenáveis**.

| Nº | Leitor | Dependência |
|---:|---|---|
| 1 | `entrada_de_marco` | Filtra identidade pelo preenchimento de `hora`, nos caminhos por motivo e legado. `app/chamados/juizes.py:616,644` |
| 2 | `motivo_retratacao` | Elimina marcos sem hora na construção do motivo. `app/ponto/supra_juiz.py:148-159` |
| 3 | `_marcar_cobrancas_orfas` | Exige hora para registrar a cobrança órfã. `app/ponto/management/commands/gerar_celulas.py:259-264` |
| 4 | `_relavrar_orfa` | Ordena horas. Uma lista com duas horas `None` pode levantar `TypeError`. `app/ponto/management/commands/reconciliar_grade.py:443-448` |

O segundo leitor pode produzir texto de retratação de dia completo embora existam identidades escalares cobradas. `app/ponto/supra_juiz.py:148-159,630-641`.

O quarto fica particularmente relevante quando o terceiro for corrigido. A ausência atual do marcador pode impedir que a lista escalar alcance essa ordenação. `app/ponto/management/commands/gerar_celulas.py:259-264`, `app/ponto/management/commands/reconciliar_grade.py:443-448`.

Existem ainda duas projeções que aceitam `None` e perdem a identidade:

- `chamados_por_celula`, que projeta tipo e hora. `app/escala/utils.py:1166-1172`.
- `fila_de_orfas`, que projeta `[None, None]`. `app/escala/services/regeneracao.py:196`.

Os leitores `_marcos_cobrados`, `marco_sem_par_do_chamado` e a fábrica de disputa possuem tratamento próprio da representação. O juiz da referência esperada se abstém para o escalar. `app/ponto/services/lastro.py:76-83`, `app/ponto/marcos.py:50-54`, `app/chamados/services/disputa_emissao.py:830-832,980-1001`, `app/chamados/juizes.py:2111-2116`.

## 5. QUANTO AFETA

### Números disponíveis

| Bloqueio | Comp. 10 | Comp. 11 | Comp. 12 |
|---|---|---|---|
| H | [nao verificado] | [nao verificado] | [nao verificado] |
| D | [nao verificado] | [nao verificado] | [nao verificado] |
| M | [nao verificado] | [nao verificado] | [nao verificado] |

Os 207 dias/74 colaboradores e 93 dias/43 colaboradores da medida original pertencem ao universo de entrada da INTERVALO. A correspondência com H, D e M está [nao verificado]. `app/docs/BACKLOG.md:2903`.

### Contrato da sonda

A sonda utiliza as portas reais, em transação PostgreSQL `READ ONLY`, na árvore da main.

- **H:** minutos noturnos de HE na geometria do crédito efetivamente utilizado pelo motor, comparados com o split publicado. [nao verificado]
- **D:** vínculos e dias com alteração de duração documentada posteriormente à lavra. Minutos correspondem ao previsto exposto.
- **M:** exposição de dias com duas batidas e intervalo livre por duração, nos quais uma resposta temporalmente possível de volta é recusável pelo reconhecimento nominal. Minutos correspondem à duração declarada.

`app/ponto/services/fechamento.py:648-673`, `app/ponto/motor_calculo_v2.py:3105-3175`, `app/escala/utils.py:2411`, `app/chamados/services/materializacao.py:527-591`.

**Limite indispensável de D:** a duração anterior não integra o DNA, e uma edição que conserva o DNA pode deixar a regeneração sem registro novo. `regenerada_em` não prova alteração de duração. A sonda procura alterações identificáveis no histórico administrativo do Django e devolve separadamente o universo sem prova histórica. A cobertura desse histórico para as demais portas de cadastro está [nao verificado]. `app/escala/models.py:109`, `app/escala/admin.py:24-28`, `app/escala/services/cadastro_tipo.py:309-352`, `app/ponto/portas/celula.py:349-365`.

A instrumentação de H observa em memória as parcelas que a main entrega ao próprio `calcular_periodo` para produzir o crédito aberto. Utiliza os nomes locais presentes no x7. A execução da sonda e sua compatibilidade integral com o hash da main permanecem [nao verificado].

```python
import io
import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.contrib.admin.models import CHANGE, LogEntry
from django.db import connection, transaction
from django.utils import timezone

from chamados.services.materializacao import _tipo_pelo_marco
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.models import Colaborador
from escala.models import CelulaDia, TipoEscala
from escala.servico_jornada import escala_vigente
from escala.services.leitor_celula import grade_da_celula
from escala.utils import minutos_previstos_do_dia
from ponto import motor_calculo_v2 as motor
from ponto.janelas import janela_atual
from ponto.juiz_batida import intervalo_cadastrado
from ponto.services import fechamento
from ponto.turnos import batidas_do_dia_turno


ANO = 2026
MESES = (10, 11, 12)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)

achados = defaultdict(dict)
erros = Counter()
lacunas = Counter()
universos = Counter()
entregas = {}
alteracoes = defaultdict(list)

creditos = defaultdict(list)
resultados_publicados = []


def erro(grupo, mes, exc):
    nomes = [type(exc).__name__]
    causa = exc.__cause__

    while causa is not None:
        nomes.append(type(causa).__name__)
        causa = causa.__cause__

    erros[(grupo, mes, " <- ".join(nomes))] += 1


def competencia(c, dia):
    fim = janela_atual(dia, c.empresa)[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.month

    return None


def registrar(bloqueio, c, dia, minutos, vinculo=None):
    mes = competencia(c, dia)
    if mes is None:
        return

    chave = (mes, c.pk, dia)
    item = achados[bloqueio].setdefault(chave, {
        "minutos": 0.0,
        "vinculos": set(),
        "entregue": bool(competencia_do_dia_entregue(
            dia, c.empresa, memo=entregas
        )),
    })

    item["minutos"] += float(minutos)

    if vinculo is not None:
        item["vinculos"].add(vinculo)


# H: observa o cálculo existente da parcela creditada.
# Os nomes locais abaixo pertencem ao corp

[truncado em 20000 de 44579 caracteres]

## 20/12 15:02 · sessao a83371d03cc5 · BO-ROTULO-FILA-DO-LAUDO-J1 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/folha/retrato_folha.py:581

## 1. Entrega

Cura construída sobre a base `acab1f73960a8dedf7ba6fa3489cac026baa9820`, nos quatro arquivos autorizados. Sintaxe e `git diff --check` aprovados. Suite, RED e mutantes [nao verificado].

A linha com múltiplos donos publicados passa a apresentar as contagens por dono e o encaminhamento por data. A gaveta usa a oferta vigente para apresentar a ação. (`app/folha/retrato_folha.py:581–649`).

LEI-AKITA: origem=app/folha/retrato_folha.py:581, testemunha=tarefas_retencao gravada e oferta vigente da gaveta, RED=app/folha/tests/test_dono_cadastral_do_dia.py:420, quem-mais-le=resumo, PDF, raio-X e gaveta, juizes novos=0, padrao=fonte única

## 2. Decisões

| Decisão | Implementação | Evidência |
|---|---|---|
| D1 | Contagem compartilhada de datas distintas por dono. | `app/folha/retrato_folha.py:587`, `:612`, `:645` |
| D2 | Preservação do caminho cadastral, do dono único e da foto legada. | `app/folha/retrato_folha.py:587`, `:602`, `:631`, `:1152` |
| D3 | Rótulo agregado com os donos e respectivas contagens. | `app/folha/retrato_folha.py:646`, `:683` |
| D4 | Ação vigente por data, estado informado pelo leitor e resposta no app. Sem oferta fornecida, leitura da ação gravada. | `app/folha/retrato_folha.py:595–608`, `:1214` |
| D5 | Dono diário, deduplicação do texto e preservação da negativa de acesso. | `app/folha/retrato_folha.py:600`, `:1127`, `:1150–1157` |
| D6 | Preservação dos rótulos de Hoje e das linhas que entram na folha ou seguem para módulo próprio. | `app/folha/retrato_folha.py:617`, `:643` |
| D7 | Alterações restritas à apresentação dos dados já carregados. | `app/folha/retrato_folha.py:581–649`, `:1150–1157`, `:1212–1227` |
| D8 | Uma única expectativa existente alterada. | `app/folha/tests/test_retrato_porta_pelo_motivo.py:439` |
| D9 | Três testes novos com datas fixas. | `app/folha/tests/test_dono_cadastral_do_dia.py:420`, `:452`, `app/folha/tests/test_retrato_folha_quadros.py:114` |

Na união de linhas parcialmente legadas, a condição nova considera os donos dos registros datados publicados. O caminho cadastral conserva a contagem histórica das partes legadas. Essa interpretação de D1 e D2 está coberta em `app/folha/tests/test_retrato_folha_quadros.py:165–168`.

## 3. RED-CERTO

Os motivos abaixo foram identificados por leitura da BASE. A execução permanece [nao verificado].

| Teste novo | RED esperado na BASE | [nao verificado]
|---|---|
| `test_dono_unico_em_dois_dias_e_misto_sem_aviso_nos_quatro_leitores` — `app/folha/tests/test_dono_cadastral_do_dia.py:420` | Depois da inclusão do dia Colab, falta `Admin (2)\nColab (1)` nos leitores e faltam os rótulos diários. |
| `test_misto_sem_aviso_le_estado_vigente_e_preserva_dono_sem_acesso` — `app/folha/tests/test_dono_cadastral_do_dia.py:452` | O estado da ação negada ou indisponível omite o dono publicado. |
| `test_misto_com_sem_porta_preserva_legado_e_le_a_mesma_contagem` — `app/folha/tests/test_retrato_folha_quadros.py:114` | A linha publicada conserva o rótulo agregado `Colab`, omitindo Admin e Sem porta. |

O primeiro teste também cobra os quatro leitores antes da inclusão do segundo dono. O terceiro cobra a preservação da foto legada e a dependência dos dois formatadores em relação ao mesmo ajudante. (`app/folha/tests/test_dono_cadastral_do_dia.py:427–429`, `app/folha/tests/test_retrato_folha_quadros.py:120–134`, `:161–168`).

## 4. Os dez testes da volta 1 [nao verificado]

Compatibilidade avaliada por leitura. Resultado da execução [nao verificado].

| Arquivo e linha | Motivo da compatibilidade ou alteração |
|---|---|
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:294` | Um dia Admin. Conserva o texto agregado do cartão. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:313` | Dias com o mesmo encaminhamento de vínculo, conforme a fixture em `:197`. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:316` | Um dia com encaminhamento ao editor, conforme `:205`. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:344` | Duas ações distintas do mesmo dono Admin. Conserva a união dos textos dos botões. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:411` | Um dia Admin com encaminhamento à ausência. |
| `app/folha/tests/test_retrato_porta_pelo_motivo.py:439` | **Alterado** de `Admin` para `Admin (1)\nSem leitura (1)`, conforme D8. |
| `app/folha/tests/test_os6_botao_do_dia_c3.py:85` | Um dia Admin sem verbo. Conserva `retrato sem verbo por data`. |
| `app/folha/tests/test_os6_botao_do_dia_c3.py:277` | Uma publicação Admin com cartão e calendário. Conserva o texto agregado. |
| `app/folha/tests/test_os6_botao_do_dia_c5.py:66` | Um dia Admin cuja oferta desapareceu. Conserva a ausência dos textos das ações indisponíveis. |
| `app/folha/tests/test_haiku_fora_da_folha.py:604` | A fixture retém um único dia da pessoa, conforme `:423–477`. Conserva as frases do fio nas transições em `:615`, `:619` e `:642`. |

Nenhum dos outros nove apresentou necessidade de alteração por leitura.

## 5. Mutantes propostos

Todos os mutantes estão pendentes de execução pelo Code.

### M1. Condição por qualquer dia publicado [nao verificado]

Em `app/folha/retrato_folha.py:587`:

**Antes**

```python
if not avisos and len(_datas_por_dono(linha)) <= 1:
```

**Depois**

```python
if not avisos and not any(
    r.get('data') for r in linha.get('tarefas_retencao') or ()
):
```

Asserção que deve matar o mutante em `app/folha/tests/test_dono_cadastral_do_dia.py:428`:

```python
self.assertEqual(self._resumo(resposta)['destrava'], 'Validar no fio')
```

### M2. Condição nova sempre falsa

Em `app/folha/retrato_folha.py:587`:

**Antes**

```python
if not avisos and len(_datas_por_dono(linha)) <= 1:
```

**Depois**

```python
if not avisos:
```

A igualdade dos rótulos diários em `app/folha/tests/test_dono_cadastral_do_dia.py:446` deve matar o mutante.

Para o formatador agregado, mutar `app/folha/retrato_folha.py:646`:

**Antes**

```python
if len(por_dono) > 1:
```

**Depois**

```python
if len(por_dono) > 1 and avisos_cadastrais_da_linha(linha):
```

A expectativa `Admin (2)\nColab (1)` em `app/folha/tests/test_dono_cadastral_do_dia.py:441` deve matar esse mutante.

### M3. Ação gravada em vez da vigente

Em `app/folha/retrato_folha.py:597`:

**Antes**

```python
texto_das_portas(p for p in portas_visiveis if p.get('data') == data)
```

**Depois**

```python
texto_das_portas_gravadas([registro]) or DESTRAVA.get(fio, '')
```

Asserção que deve matar o mutante em `app/folha/tests/test_dono_cadastral_do_dia.py:479`:

```python
self.assertNotIn('Validar no fio', self._resumo(resposta)['destrava'])
```

### M4. Contagem própria no formatador diário

Em `app/folha/retrato_folha.py:587`:

**Antes**

```python
if not avisos and len(_datas_por_dono(linha)) <= 1:
```

**Depois**

```python
nomes = {
    ROTULO_DO_DIA_SEM_ACAO.get(r.get('fio'))
    or ROTULO_DO_DONO.get(r.get('dono'), '')
    for parte in linha.get('linhas_gravadas') or (linha,)
    for r in parte.get('tarefas_retencao') or ()
    if r.get('data')
}
if not avisos and len(nomes - {''}) <= 1:
```

Asserção que deve matar o mutante em `app/folha/tests/test_retrato_folha_quadros.py:163`, dentro do controle do ajudante compartilhado:

```python
self.assertEqual(rf._rotulos_dos_dias_publicados(linha), {})
```

### M5. Dono repetido

Em `app/folha/retrato_folha.py:600`:

**Antes**

```python
' · '.join(dict.fromkeys(filter(None, (dono, acao, *estado.split(' · ')))))
```

**Depois**

```python
' · '.join(filter(None, (dono, acao, *estado.split(' · '))))
```

A igualdade em `app/folha/tests/test_retrato_folha_quadros.py:154` deve matar o mutante, pois exige `Sem porta` uma única vez.

## 6. Verificação e pendências

- Sintaxe dos quatro arquivos aprovada mediante `compile()` em memória, com `PYTHONDONTWRITEBYTECODE=1`.
- `git diff --check` concluído com código zero.
- Os escritores permanecem na BASE. (`app/folha/portas_retencao.py:367`, `app/folha/retrato_folha.py:1300`, `app/folha/management/commands/lavrar_retrato_folha.py:77`).
- Algumas janelas iniciais de leitura excederam o limite solicitado de aproximadamente 120 linhas.
- Execução da suite, comprovação dos REDs, morte dos mutantes, equivalência integral dos HTMLs e efeito sobre os 113 colaboradores da sonda [nao verificado]. [nao verificado]

A certificação da obra cabe ao Code e ao opus verificador.

## 20/12 15:00 · sessao a614493a15cb · - · - · origem=Ronald (tmux)

M confirma regressão da identidade escalar, mesma classe de B3. A perda ocorre em `app/chamados/juizes.py:616`, e a recusa se completa em `app/chamados/services/materializacao.py:556–591,746–755`. A correção precisa impedir a comparação nominal do marco escalar, pois recuperar o tipo sozinho ainda produziria divergência e recusa.

O censo encontrou três filtros que exigem hora e um quarto leitor que exige horas ordenáveis:

- `entrada_de_marco`, `app/chamados/juizes.py:616,644`.
- `motivo_retratacao`, `app/ponto/supra_juiz.py:148–159`.
- `_marcar_cobrancas_orfas`, `app/ponto/management/commands/gerar_celulas.py:259–264`.
- `_relavrar_orfa`, `app/ponto/management/commands/reconciliar_grade.py:443–448`, cuja ordenação de duas horas `None` levanta `TypeError`.

Duas projeções aceitam valores `None`, mas perdem a identidade completa (`app/escala/utils.py:1166–1172`, `app/escala/services/regeneracao.py:196`).

Censo, proposta de sonda para a main e guardas da emissão, validação e materialização enviados ao agente principal. O x8 anunciado não consta do dado fornecido. Comportamento exato dessa função na main [nao verificado].

Total de 17 comandos de leitura. Nenhum arquivo alterado.

## 20/12 14:58 · sessao a11fe9e7ddda · - · - · origem=Ronald (tmux)

**H confirma o defeito do split publicado.** A produção do contraexemplo de parcela única determinada exige passar pelas guardas da composição e permanece [nao verificado]. `app/ponto/juiz_batida.py:1176-1291`.

- O crédito histórico pode sobreviver mesmo quando a composição retorna `conservar_main=True`. O comercial reapura HE diária, atribui ao último período e retorna sem split se esse portador não tiver saída. `app/ponto/motor_calculo_v2.py:3159-3175,3830-3837,3891-3908,1150-1151`.
- O contraexemplo mais adequado ao RED pela porta real é o comercial 16–22, duração60, E16/S17/E18/E23:30. A geometria análoga já consta no teste de borda posicional, com primeira parcela paga e segunda creditada. A nova geometria precisa ser confirmada pelo teste. `app/ponto/tests/test_intervalo_he_parcela_f12.py:111-125`, `app/ponto/turnos.py:393-440,621-658`.
- Crédito e retorno prematuro do split existem no motor da main fornecido em x7. O restante do override comercial foi truncado no anexo, portanto a igualdade integral da reapuração mensal é [nao verificado].
- O split pode ser gravado incorretamente em motor e oráculo, mas o TXT emite HE integral por faixa e adicional noturno integral. O defeito isolado de split não altera os eventos de pagamento. `app/ponto/services/fechamento.py:1218-1221,1423-1426`, `app/ponto/calculador/alimentacao.py:722-731`, `app/folha/export.py:441-460`.
- A fila de mistura exige distinguir fatias. Nas famílias contínuas, `_consumir_intervalo` sempre publica uma decisão, inclusive para período aberto e antes de retornar. A mistura com `None` dentro de uma única fatia contínua fica impedida por essa guarda. `app/ponto/motor_calculo_v2.py:2267-2310,3711-3727`. Mistura efetiva entre diferentes famílias [nao verificado].

Foram utilizados 21 comandos de leitura. Nenhum arquivo alterado.

## 20/12 14:58 · sessao 91928ed257fb · - · - · origem=Ronald (tmux)

**D confirmado.** O caso 295→60 minutos é alcançável pela edição real do cadastro e pelo cartório normal de competência aberta. Com 290 minutos de presença, a guarda inicial rejeita o desconto de 295 e aceita 60 após a edição. A alteração preserva o DNA e a impressão, de modo que o cartório pula a célula antes da nova consulta ao juiz. `app/escala/services/cadastro_tipo.py:240,282,309`, `app/ponto/juiz_batida.py:262,342,840`, `app/ponto/management/commands/gerar_celulas.py:104`, `app/ponto/portas/celula.py:349`, `app/ponto/services/cartorio.py:515,1698,1724`.

A mesma lacuna alcança `intervalo_livre`, `tipo_base` e `tipo_ciclo`, insumos da pergunta escalar. A flag `intervalo_indenizavel` também fica fora da impressão e participa das respostas financeiras do juiz. `app/ponto/services/cartorio.py:515,1725`, `app/ponto/juiz_batida.py:258,326,566,870`.

A classe compartilhada é B4, insuficiência dos insumos para reconhecer corretamente uma fotografia já lavrada. O mecanismo histórico da impressão antecede a publicação escalar, cuja consequência nasce nesta obra. `app/ponto/services/cartorio.py:507,1442,1727`, `x_3_laco_f20d.md`, seção B4.

A medição histórica exata exige prova do instante da alteração da duração. O campo não integra o DNA, e a edição que mantém o DNA não produz regeneração. A trilha completa de alterações da duração permanece [nao verificado]. `app/escala/models.py:109`, `app/escala/services/cadastro_tipo.py:309–352`, `app/ponto/portas/celula.py:349–365`.

RED pela edição cadastral de 295 para 60 e lavra ordinária, exigindo duas identidades sem hora e impressão atualizada. Mutante que retire a duração dos insumos deve restaurar o pulo e falhar nesse RED. A proteção da fotografia entregue exige controle próprio quando apenas a versão muda. `app/ponto/services/cartorio.py:1432,1698,1724–1751`.

Utilizados 17 comandos de leitura. Nenhum arquivo alterado.

## 20/12 14:57 · sessao 91893532af8f · BUG-ORFAO-COM-PAR · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: absorver como fatia da DIA-DA-BATIDA-JUIZ-UNICO e provar a corrida da emissão | onde: app/docs/CORTES.md:854-857

## 1. Completude da sonda

**Sim, pelo envelope recebido.** `completa=1`, zero erros, zero interrupções, 115,69 segundos. Foram consultadas 35.314 perguntas e medidas 7.918 vivas pelo C6. `app/chamados/juizes.py:936-977,1595-1679`.

Dos 770 colaboradores consultados, 496 tiveram geometria medida. O motivo da exclusão dos outros 274 e a implementação de `sonda.py` estão [nao verificado].

Qualquer erro ou estouro de prazo que interrompesse a cobertura invalidaria a afirmação de total completo e eventual conclusão de impacto zero ou abaixo do limiar. Os casos individualmente comprovados continuariam sendo um limite inferior. `CLAUDE.md:233-238`.

## 2. Impacto

Números das respectivas chaves do envelope.

| Medida | Perguntas | Colabs | Colab-dias | Datas distintas |
|---|---:|---:|---:|---:|
| Indevida comprovada | **59** | **31** | **59** | 43 |
| Candidata por PK único do contexto | 10 | 7 | 10 | 9 |
| Ambíguas | 3.720 | 419 | 3.720 | 121 |
| Dia contendo algum par, limite geométrico | 404 | 138 | 404 | 111 |

A associação particular utiliza a identidade da entrada pelo C8. O contexto agregado fornece candidatos cuja identidade histórica permanece [nao verificado]. `app/chamados/juizes.py:2457-2465`, `app/chamados/services/disputa_emissao.py:261-293`.

Há ainda uma cobrança cuja entrada está fechada, mas cujo dia contém outra entrada aberta. A sonda conservadora excluiu esse caso das 59 comprovadas. `app/ponto/turnos.py:1864-1880`.

Os 10 candidatos são compatíveis com a decomposição das 3.720 ambíguas. A interseção individual dos conjuntos está [nao verificado]. Nenhuma dessas medidas foi somada.

## 3. Nascimento nos últimos 14 dias

Das 868 perguntas `orfao_14h` nascidas no período, 17 pertencem ao conjunto comprovado.

| Cronologia das 17 | Perguntas |
|---|---:|
| Saída registrada antes do nascimento, demonstradas | 0 |
| Saída registrada depois do nascimento | 2 |
| Cronologia indeterminada | 15 |

O zero é a quantidade demonstrada por exclusão das duas categorias informadas. A quantidade real que nasceu com a saída registrada está [nao verificado].

A auditoria identifica o nascimento e `Batida.criado_em` permite comparar os registros. A ordem dos commits e a geometria no nascimento estão [nao verificado]. `app/chamados/models.py:3685-3699`, `app/ponto/models.py:27,84`.

## 4. Porta existente

**Uma das 59** recebe `encerra` pelo juiz existente, segundo o envelope. Seu encerramento efetivo na próxima passagem depende de evento disponível e releitura favorável [nao verificado]. `app/chamados/reconciliador.py:1372-1418,1464-1481`.

Sobram **58 perguntas** sem esse veredito no corte medido.

- 15 com célula e lâmpada acesa.
- 43 com célula e lâmpada apagada.

A quantidade adicional encerrável pelas demais portas está [nao verificado]. `app/chamados/reconciliador.py:1868-1880`.

## 5. Entrada da obra

Impacto comprovado por empresa e competência, conforme envelope e juiz K6. `app/folha/export.py:668-708`.

| Empresa | Comp. | Colabs | Colab-dias | Minutos brutos dos pares | Entregue |
|---|---|---:|---:|---:|---|
| 2 | 09/26 | 14 | 24 | 6.136,43 | Sim |
| 2 | 10/26 | 6 | 6 | 1.236,28 | Não |
| 2 | 11/26 | 2 | 2 | 891,31 | Não |
| 2 | 12/26 | 10 | 19 | 10.048,77 | Não |
| 3 | 10/26 | 2 | 4 | 1.266,60 | Não |
| 3 | 11/26 | 3 | 3 | 557,59 | Não |
| 3 | 12/26 | 1 | 1 | 779,46 | Não |

Dinheiro errado exportado [nao verificado]. Os minutos medem a extensão bruta dos pares.

**DECIDIDO PELA LEI ENTRADA-DE-OBRA + LACO-MEDE-IMPACTO: vira fatia da DIA-DA-BATIDA-JUIZ-UNICO | contestavel.**

- **Já faz?** Parcialmente, pois a porta da lâmpada alcança uma das comprovadas. `app/chamados/reconciliador.py:1372-1418`.
- **Quanto afeta?** 31 colaboradores, dos quais 14 em competência entregue. Supera o limiar de dez. `CLAUDE.md:233-238`, `app/docs/CORTES.md:744`.
- **Cabe na origem?** Sim, na alimentação histórica do pareador consumido pelo emissor. `app/ponto/utils_turno_orfao.py:20-31`.
- **Depende de juiz em obra?** Sim. A entrada única pertence à DIA. `app/docs/BACKLOG.md:1929`, `app/docs/CORTES.md:854-857`.

## 6. Contrato da fatia

1. Emissor e consumidores de órfão utilizam a entrada histórica de `turnos_do_colab`. `app/ponto/turnos.py:1864-1880`.
2. A cobrança respeita a identidade particular da entrada e a geometria julgada. `app/chamados/juizes.py:2457-2465`.
3. Emissão e batida concorrentes garantem reavaliação após o último commit pela porta existente. `app/ponto/signals.py:245-257`, `app/chamados/signals.py:272-280`.
4. Releitura serializada pelo colaborador, inclusive nos casos sem célula. `app/chamados/reconciliador.py:1699-1706,1868-1880`.
5. Preservar resposta humana, teto temporal, competência entregue e disponibilidade da batida de chão. `app/chamados/reconciliador.py:1372-1418`, `CLAUDE.md:118-121`.

**REDs exigidos**

- Caso 52340, par noturno existente impede a emissão indevida. `app/docs/BACKLOG.md:3448`.
- Outra entrada realmente aberta no mesmo dia conserva sua cobrança legítima. `app/ponto/utils_turno_orfao.py:31-42`.
- Corrida com e sem célula, nas duas ordens de commit, termina sem a cobrança indevida viva. `app/chamados/reconciliador.py:726-738,1773-1798`.
- Repetição da reavaliação preserva idempotência, resposta humana e competência entregue. `app/chamados/reconciliador.py:1426-1437`, `app/folha/export.py:668-708`.

A reprodução concorrente e a suficiência das portas atuais para todos os casos residuais permanecem [nao verificado]. Esse é o bloqueio do PRONTO preventivo. O passivo segue para conferência do DP pela L-099. `CLAUDE.md:163-172`.

Nenhum arquivo criado, editado ou apagado.

## 20/12 14:57 · sessao 1fd02ae5f52c · O38 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: resolver conflito entre D5 e as assercoes existentes | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:208

**Parei conforme a regra expressa do brief.**

O teste `test_RED_lote_conta_gravada_com_irma_recusada` exige simultaneamente: [nao verificado]

- Uma pergunta validada.
- `nao_gravados == []`.
- `recusados == []`.
- Uma batida criada e a irmã recusada por `COMPETENCIA_APROVADA`.

`app/chamados/tests/test_validar_diz_o_desfecho.py:202–213`

D5 exige apresentar essa recusa no recibo. O template atual somente apresenta motivos pelas duas listas que o teste exige vazias. `app/templates/chamados/partials/_lote_preview.html:7–9`

Preservar ambas as asserções mediante uma chave adicional de avisos exigiria também alterar esse template, que está fora da lista autorizada.

**Entrega interrompida nesse conflito.** Nenhum arquivo alterado. D1–D8, T1–T7, REDs e mutantes permanecem [nao verificado].

## 20/12 14:55 · sessao e51146cac1f0 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e inteira | onde: app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:257

## 1. Entrega

- **D1:** renomeado para `test_RED_c1_par_persistido_recusa_e_colab_nao_reabre_resposta_retirada`. Preservada a primeira metade do teste. A segunda exige a recusa literal da porta, contador zero, fotografia idêntica da pergunta e igualdade integral dos atos persistidos. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:241-264`
- A busca pelo nome antigo encontrou somente sua declaração original na linha 241.
- **D2:** controle já existente. A supervisão reabre em T3, o colaborador responde em T4 e consegue reabrir em T5, totalizando dois atos de REABERTURA. Aproveitada essa cobertura, conforme a instrução de evitar duplicação. `app/chamados/tests/test_saida_noturna_c56_ancora.py:169-187`
- **D3:** acrescentado `q_texto_da_resposta` como `Predicado`, utilizando o `texto_vazio` da fonte. A composta e o juiz de resposta já estavam disponíveis no ambiente. Todas as asserções foram preservadas. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:323-330,362`

O diff contém exclusivamente os dois arquivos autorizados.

## 2. RED-CERTO

| Testemunha | Mutante para o Code | Falha esperada |
|---|---|---|
| D1, resposta retirada pelo ato | Remover `pergunta_respondida(DecisaoPergunta.composta(p)) and` de `app/chamados/juizes.py:1970`. | A porta devolve sucesso e consome uma reabertura, derrubando a igualdade de `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:257`. |
| D2, controle existente | Acrescentar em `app/chamados/juizes.py:1970` uma exclusão de toda pergunta com REABERTURA anterior, independentemente da resposta posterior. | A segunda reabertura recebe recusa, derrubando `app/chamados/tests/test_saida_noturna_c56_ancora.py:184`. |

O D3 é uma adequação do ambiente de execução dos selos existentes. Seu mutante de preservação do lastro continua podendo retirar `and pergunta_sem_lastro_ou_viva(p)` de `app/chamados/juizes.py:1970`, atingindo as expectativas de proteção das perguntas terminais em `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:434,442,513,528`.

Execução dos REDs e morte dos mutantes pelo Code [nao verificado].

## 3. D4 — censo dos demais testes [nao verificado]

| Local | Resultado esperado pela leitura |
|---|---|
| `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:302,335` | São os dois cenários cujo resultado muda com a rq6. Ambos já exigem o comportamento corrigido. |
| `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:247,264` | A precedência da cobrança da pendente viva já protege as respostas desde a rq5. |
| `app/chamados/tests/test_e4c_f5_guarda_par_s143.py:30,120,133` | Continua exigindo sucesso, pois a DEVOLUÇÃO retira a validação e conserva a resposta. `app/chamados/models.py:5006-5007` |
| `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:299,333,400` | Os casos de RECUSA com texto residual já exigem leitura composta sem resposta vigente. As expectativas permanecem compatíveis. |
| `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:561` | A divergência simulada está na validação. A resposta continua vigente. |

Nenhuma outra expectativa incompatível identificada no censo por leitura. Resultado da suíte desses arquivos [nao verificado]. [nao verificado]

## 4. Prova

- **py_compile:** rc 0 nos dois arquivos alterados, com saída temporária removida após a compilação.
- **C45 sem banco:** a execução direta encontrou `ModuleNotFoundError: django.template`, importado em `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:10`.
- **Ensaio auxiliar em memória:** 10/10 casos passaram com um dublê de `Context` fornecido exclusivamente durante a execução. Os mesmos 10 casos passaram com o seletor anterior simulado em memória. Nenhuma diferença observada nas asserções.
- **Django integral, RED-CERTO e inteira:** [nao verificado]. Homologação a cargo do Code e do opus verificador.

LEI-AKITA: origem=app/chamados/juizes.py:1962, testemunha=DecisaoPergunta.composta, RED=chamados.tests.test_e4c_f5_guarda_reconciliador, quem-mais-le=app/chamados/models.py:2769, app/chamados/services/acoes_disputa.py:121, app/chamados/templatetags/chamados_tags.py:258, app/chamados/views.py:1375, app/api/views.py:2649, juizes novos=0, padrao=juiz unico.

## 20/12 14:55 · sessao 0d1657c9b72f · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir a materialização escalar e a invalidação da impressão | onde: app/chamados/juizes.py:615, app/ponto/services/cartorio.py:515

A volta registra 21.055 testes, zero vermelhos e Ruff zero (`x_5_volta.txt:1`). A ocorrência dos contraexemplos abaixo na frota permanece [nao verificado]. [nao verificado]

## 6. Proteção da ata entregue

**Curada conforme o contrato da f21b.**

- No ramo sem adesão, a chamada original e a reprodução recebem as mesmas batidas, cobertura, chamados, DNA, isenção, cobertura parcial e `sem_adesao`. `app/ponto/services/cartorio.py:1515`, `:1524`.
- No ramo ordinário, ambas compartilham `insumos`, `cel.dna`, `isento` e `detalhes`, inclusive veto, teto, encerramento, fio, cobertura parcial e classe do vínculo. `app/ponto/services/cartorio.py:1675`, `:1693`.
- A reprodução respeita inclusive a inclusão condicional de `isento` pela versão. A condição mora dentro de `impressao_insumos`, que é chamada novamente com a versão anterior. `app/ponto/services/cartorio.py:584`.
- Uma impressão anterior à introdução de `sem_adesao`, quando esse marcador agora vale, pode deixar de ser reproduzível. A relavratura já era possível na f20d, cuja proteção alcançava as identidades especiais. O mesmo vale para outros insumos efetivamente alterados. `x_7_delta.patch`, `app/ponto/services/cartorio.py:1440`, `:1530`.

**Efeito sobre `forcar`.** São chamadores reais o comando `processar_cartorio --forcar`, a relavratura posterior à reescrita da célula, a segunda passada do próprio cartório e o comando administrativo de cobrar dia. A proteção ordinária agora prevalece sobre esses chamadores quando a impressão anterior é reproduzível e a competência está entregue. É a alteração expressa em D2 da f21b. `app/ponto/management/commands/processar_cartorio.py:29`, `:69`, `app/ponto/portas/celula.py:547`, `app/ponto/services/cartorio.py:1155`, `app/chamados/services/cobrar_dia.py:41`, `app/ponto/tests/test_intervalo_regressoes_f21.py:279`.

**Ordem das travas.** O lote toma Empresa antes de Colaborador. Na entrada unitária em ordem inversa, a consulta ordinária usa `obrigatoria=False`, enquanto as identidades especiais continuam exigindo adiamento quando necessário. O teste verifica a relavratura dentro do próprio atomic. `app/ponto/services/cartorio.py:1062`, `:1091`, `:1429`, `:1445`, `:2510`, `app/ponto/tests/test_intervalo_regressoes_f21.py:263`.

**FILA 1 — segunda fonte da versão.** A constante `VERSAO_INTERVALO_ESCALAR` declara 6, mas a proteção e a publicação consultam o literal 6. Uma renumeração da regra poderia alterar a declaração sem alterar os dois leitores. Hoje coincidem. `app/ponto/services/cartorio.py:162`, `:1440`, `:1727`.

## 7. Versão da regra e emissão

O dia da competência 10 recebe versão 4 mesmo diante de fato novo. O B5 verifica precisamente a relavratura desse dia sem introduzir a pergunta escalar. O estoque aberto da versão 5, alcançado pela versão 6, também tem RED próprio. `app/ponto/services/cartorio.py:304`, `:1727`, `app/ponto/tests/test_intervalo_regressoes_f21.py:300`, `app/ponto/tests/test_intervalo_regressoes_f20.py:344`.

**BLOQUEIA 1 — duração alterada sem invalidar a impressão.**

Contraexemplo de leitura:

- Comercial previsto das 07:00 às 12:00, com duas batidas às 07:00 e 11:50. Duração cadastrada inicialmente de 295 minutos. A presença de 290 minutos não comporta o desconto escalar. O juiz devolve zero faltas escalares. `app/ponto/juiz_batida.py:262`, `:342`, `:840`.
- O administrador corrige a duração para 60 minutos pela porta de cadastro. Essa edição é persistida. A derivação de `minutos_jornada` apresentada nessa porta é restrita à criação. `app/escala/services/cadastro_tipo.py:240`, `:282`, `:309`.
- A duração cadastrada não integra o DNA produzido nem a impressão. Mantidos os demais campos, a regeneração considera a célula igual. `app/ponto/management/commands/gerar_celulas.py:104`, `app/ponto/portas/celula.py:349`, `app/ponto/services/cartorio.py:515`.
- Com a célula ordinária já julgada na versão 6, a impressão igual permite o pulo antes de consultar novamente o juiz escalar. A falta que agora deveria produzir duas perguntas permanece sem publicação. `app/ponto/services/cartorio.py:1699`, `:1724`.

A mesma lacuna afeta a afirmação de que somente a versão mudou quando a duração é alterada simultaneamente ao bump. A impressão não testemunha esse insumo. `app/ponto/services/cartorio.py:1442`, `:515`, `app/ponto/juiz_batida.py:155`.

## 8. Consumidores da identidade escalar

Todos os leitores diretos encontrados de `_marcos_cobrados` tratam a identidade de forma compatível.

| Leitor | Tratamento |
|---|---|
| `_lampada` | Compara a identidade integral. `app/ponto/services/lastro.py:92` |
| `marcos_inexistentes` | Consulta a identidade e o modo do DNA. `app/ponto/services/lastro.py:123` |
| `marcos_acesos` | Separa escalares antes da leitura nominal. `app/ponto/services/lastro.py:228` |
| `julgar` | Consulta a ata antes do caminho que usa `split(':')`. `app/ponto/services/lastro.py:384`, `:397` |
| `_texto_da_nota` | Usa motivo, tipo e luz escalar. `app/ponto/services/lastro.py:467` |
| `cobra_marcos_da_ata` | Reconhece o escalar antes do leitor nominal. `app/chamados/services/disputa_emissao.py:830` |

Com `intervalo_livre` ausente, `marcos_inexistentes` devolve **False**, pois exige `is False` explícito. O cartório encerra por inexistência em sua lista `_velhos`, e o modelo usa a mesma resposta na guarda de reconciliação. A ausência da chave não autoriza esses dois encerramentos por inexistência. `app/ponto/services/lastro.py:133`, `app/ponto/services/cartorio.py:1944`, `app/chamados/models.py:1398`.

**BLOQUEIA 2 — leitor residual na materialização da pergunta.**

O problema está fora de `_marcos_cobrados`, em outro leitor do mesmo contexto.

- O produtor publica `intervalo_volta`, tipo `E`, `hora=None`. A fábrica cria a pergunta de hora com o chamado-destino. `app/ponto/juiz_batida.py:267`, `app/chamados/services/disputa_emissao.py:924`.
- `entrada_de_marco` rejeita essa entrada porque exige `_mk.get('hora')`. `app/chamados/juizes.py:615`.
- O materializador perde a prova do tipo `E` e consulta o marco nominal mais próximo. `app/chamados/services/materializacao.py:550`, `:568`.
- No próprio cadastro do B3, 07:00–16:00, a resposta correta de retorno do intervalo às 13:00 fica a 180 minutos da saída nominal `S`, dentro da tolerância de 240 minutos. O leitor da grade fornece os marcos das lâmpadas externas. `app/ponto/tests/test_intervalo_regressoes_f20.py:81`, `app/escala/services/leitor_celula.py:204`, `app/chamados/services/declaracao_texto.py:26`.
- Ao tentar materializar a resposta, `_ts_tipo_do_plantio` recebe `S` para uma pergunta de retorno `E` e recusa a batida por suposto marco oposto. A porta real de materialização retorna sem plantar. `app/chamados/services/materializacao.py:729`, `:750`, `:1554`, `:1561`.

É um chamado produzido legitimamente pela obra cuja resposta correta pode ser recusada pela perda da identidade escalar. O B3 insere as batidas posteriores diretamente pelo ORM, portanto não atravessa esse consumidor. `app/ponto/tests/test_intervalo_regressoes_f21.py:174`, `app/ponto/tests/test_intervalo_regressoes_f20.py:268`.

**FILA 2 — identidade perdida na regeneração.** O marcador `orfa_regeneracao` filtra apenas marcos com hora. Um chamado com as duas identidades escalares passa pelo reconhecimento de cobrança órfã, mas não recebe o marcador. A fila correspondente também apresenta `[None, None]` como marcos cobrados. `app/ponto/management/commands/gerar_celulas.py:257`, `app/escala/services/regeneracao.py:148`, `:196`. Consequência adicional sobre fechamento [nao verificado].

## 9. REDs e mutantes

Os REDs financeiros utilizam cadastro, DNA, batidas ORM e apuração por fatia. B1 passa pelo fechamento mensal e consulta `DiaPago` de motor e oráculo. Os demais conferem diretamente motor, rubricas e releitura. `app/ponto/tests/test_intervalo_regressoes_f17.py:29`, `:70`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:264`, `app/ponto/tests/test_intervalo_regressoes_f21.py:28`, `:57`.

Os REDs de ata atravessam `julgar_colab`, `julgar_celula` e `processar_cartorio`. A entrega é representada por uma linha ORM de `ExportacaoDominio`, reconhecida pelo juiz de entrega. `app/ponto/tests/test_intervalo_regressoes_f17.py:61`, `app/ponto/tests/test_intervalo_regressoes_f20.py:69`, `:77`, `app/folha/export.py:668`.

### Mutações da f21b

| Mutante | Mordida conferida pelo código e pelo placar |
|---|---|
| M1 | Batida de saída alterada em cinco minutos sem mover o carimbo de criação. Exige relavratura. `app/ponto/tests/test_intervalo_regressoes_f21.py:246`, `x_4_placar.txt:4` |
| M2 | A perda da proteção quebra as duas fotografias entregues, com e sem `forcar`. `app/ponto/tests/test_intervalo_regressoes_f21.py:235`, `:279`, `x_4_placar.txt:5` |
| M3 | A trava obrigatória impede a lavra ordinária dentro do atomic em ordem inversa. `app/ponto/tests/test_intervalo_regressoes_f21.py:263`, `x_4_placar.txt:6` |
| M4 | `forcar` deixa de preservar a fotografia cujo único delta é a versão. `app/ponto/tests/test_intervalo_regressoes_f21.py:279`, `x_4_placar.txt:7` |

### Demais mutações

| Mutantes | Evidência |
|---|---|
| N1 | Déficit de 60 na folga multipar. `app/ponto/tests/test_intervalo_regressoes_f21.py:28`, `x_4_placar.txt:10` |
| N2, N2b | HE publicada zero, positiva e com previsto zero. `app/ponto/tests/test_intervalo_regressoes_f21.py:83`, `:91`, `:126`, `x_4_placar.txt:11` e `:12` |
| N3, N3b, N3c, N3d | Identidade, testemunha, inexistência e nota. `app/ponto/tests/test_intervalo_regressoes_f21.py:163`, `x_4_placar.txt:13` a `:16` |
| N5 | Fato novo na competência 10. `app/ponto/tests/test_intervalo_regressoes_f21.py:300`, `x_4_placar.txt:9` |
| N6 | Preservação de HE60. `app/ponto/tests/test_intervalo_regressoes_f21.py:126`, `:147`, `x_4_placar.txt:17` |
| N7, N7b | Bloqueio total e preservação da pendência. `app/ponto/tests/test_intervalo_regressoes_f21.py:133`, `x_4_placar.txt:18` e `:19` |
| N8 | Preservação das faixas positivas e demais casos financeiros. `app/ponto/tests/test_intervalo_regressoes_f21.py:91`, `x_4_placar.txt:20` |
| N4b, N9 | Mortes registradas com múltiplos erros e falhas. `x_4_placar.txt:8`, `:21` |

O motivo individual dos mutantes N permanece [nao verificado]. O anexo fornece nomes e contagens, sem os respectivos patches e rastros das asserções.

## 10. Censo dos campos

| Campo ou conjunto | Escritor e leitores conferidos |
|---|---|
| `intervalo_livre`, `marcos`, `dna_versao` | `gerar_celulas.py:104` publica. `juiz_batida.py:342`, `cartorio.py:515`, `:1725` e `lastro.py:133` leem. |
| Duração cadastrada | `escala/services/cadastro_tipo.py:248` grava. `juiz_batida.py:155` lê. A ausência na impressão causa o bloqueio 1. |
| Previsto e intervalo declarado | `escala/utils.py:1789`, `:2411`, `:2498` consomem `duracao_descontada_do_dia`. A autoridade do previsto está registrada em `app/docs/JUIZES.md:136`. |
| `marcos_intervalo_faltantes`, `marcos_intervalo_acesos` | Juiz em `juiz_batida.py:842`, `:849`. Lavra em `cartorio.py:1746`, `:1751`. Leitores em `lastro.py:92`, `chamados/juizes.py:1027`, `:1068`, `:1559`, `relatorios/furos.py:66` e `folha/export.py:1335`. |
| `marcos_faltantes`, `horario_previsto`, `atraso_min` do chamado | Emissão e atualização em `detectar_ausencias.py:560`, `:721`. Fábrica em `disputa_emissao.py:831`, `:980`. Leitores residuais nos bloqueio 2 e fila 2. |
| `impressao`, `julgada_em`, `ata`, `veredito`, `protestos` | Cartório pelas portas de lavra e carimbo em `cartorio.py:2261`, `:2290`, `ponto/portas/celula.py:1646`, `:1817`. Proteção e idempotência em `cartorio.py:1432`, `:1698`. |
| `decisao_intervalo`, `classe`, `classes`, `conservar_main`, `pausas`, `atribuicao`, descontos, déficit e segmentos | Juiz em `juiz_batida.py:226`, `:447`, `:1295`. Motor recebe e publica em `motor_calculo_v2.py:2287`, `:2291`. Leitura financeira em `alimentacao.py:646`, `periodo.py:353`, `regras.py:814`. |
| `valoracao`, `base_financeira_main`, `base_he_comercial`, `regua_noturna`, `base_integral_noturna` | Juiz em `juiz_batida.py:881`, `:920`, `:946`, `:1334`, `:1338`, `:446`. Consumo em `motor_calculo_v2.py:2089`, `:2292`, `:3881`, `:1163`, `alimentacao.py:718`, `regras.py:896`. |
| `parcelas`, `composicao_aberta`, `pendencia_credito`, `parcelas_referencia`, `credito_com_autoridade` | Juiz em `juiz_batida.py:1278`, `:1309`. Motor em `motor_calculo_v2.py:3138`; projeção em `alimentacao.py:630`, `diff_calculador.py:485`. |
| HE50, HE100, dobra e subconjuntos noturnos | Motor em `motor_calculo_v2.py:2074`, `:2209`, `:1163`. Consumo em `alimentacao.py:722`, `regras.py:905`, `periodo.py:821`. |
| `dias_sem_previsto_fora_da_janela`, períodos bloqueados | Motor em `motor_calculo_v2.py:1711`, `:3320`. Identificação e exclusão em `alimentacao.py:45`, `:127`, `:612`, `periodo.py:633`. |
| `periodos_com_decisao_intervalo`, `he_publicada`, `valoracoes_intervalo` | Alimentação em `alimentacao.py:136`, `:722`, `:756`. Rubricas em `regras.py:815`, `:905`. Fechamento em `fechamento.py:1515`, `:1517`. |
| `classes_intervalo`, `respostas_intervalo_f5`, `pendencias_credito` | Projeção em `alimentacao.py:638`, `:768`, `:779`; medição em `diff_calculador.py:485`, `:579`. |
| Pontualidade, tupla com decisão e L-084 | `alimentacao.py:373`, `regras.py:292`, `motor_calculo_v2.py:1170`, `:1862`, `:1880`, `:3318`. |
| `dias_entregues` | Corpo do cartório em `cartorio.py:1448`, `:1742`; seleção da célula retornada à borda em `:1246`. |

O fechamento da cadeia de HE publicada é verificável nos consumidores da f21. A identidade escalar ainda tem um leitor concorrente que perde o tipo do marco, e a impressão omite a duração consumida pelo juiz. Esses são os dois bloqueios deste laudo. O censo exaustivo dos demais leitores transitivos e o alcance na produção permanecem [nao verificado]. [nao verificado]

## 20/12 14:54 · sessao 0383e434032d · O38 · sonda · origem=Code

RESUMO: bloqueia 2 | proximo: completar a medida e corrigir o recibo por pergunta na dz5 | onde: app/chamados/views_cobrar.py:227

## 1. A sonda saiu completa?

**Não.** O envelope registra `completa=0`, 537 erros e cobertura de apenas 247 das 542 disputas em B1 e B2 (45,6%). A autoridade `chamados.juizes.RAMOS_COM_BATIDA` está ausente.

- 91 erros em B1, 445 na etapa disputa e um no lastro da origem.
- 80,53 segundos de execução, nenhuma interrupção e nenhum bloqueio SQL. Prazo estourado [nao verificado].
- Hash efetivamente executado [nao verificado].

A ausência da autoridade compromete a classificação por testemunha de Batida, cuja decisão depende do ramo e do lastro. Os erros impedem tomar os totais de exposição como censo completo ou provar impacto inferior a dez colaboradores. Os registros parciais de guardas conservam seu valor. `app/chamados/juizes.py:751`, `app/docs/CORTES.md:744`.

## 2. Impacto por competência

### B1 — Contagem do par

Dados do envelope, chave `medidas`. A interpretação decorre da validação conjunta e da contagem por iteração. `app/chamados/services/validacao.py:676–689`, `app/chamados/views_cobrar.py:227–232`.

| Competência | Pares admitidos | Perguntas | Colabs | Dias | Minutos previstos |
|---|---:|---:|---:|---:|---:|
| 11/2026 | 2 | 4 | 2 | 2 | 1.320 |
| 12/2026 | 1 | 2 | 1 | 1 | 480 |
| Total parcial | 3 | 6 | 3 | 3 | 1.800 |

Os três pares têm leitura favorável. Se efetivamente validados juntos, projetam três perguntas a menos no contador. A ocorrência real dos três cliques e a confirmação independente das Batidas [nao verificado]. `app/chamados/tests/test_bug_par_projetado.py:108–117`.

### B2 — Repetição de aviso

Dados do envelope, chaves `medidas` e `B2_donas_amostra`. Principais deduplicadas por disputa dentro de cada classe. As recusas por guarda são sustentadas pela porta de escrita, e `invalida` vem da previsão do leitor. `app/chamados/services/materializacao.py:877–894,991–1006,2124–2169`.

| Competência | Evidência | Donas da recusa | Principais | Colabs | Dias | Avisos excedentes projetados | Minutos previstos |
|---|---|---:|---:|---:|---:|---:|---:|
| 09/2026 | Guarda | 9 | 10 | 3 | 5 | 29 | 2.400 |
| 09/2026 | Previsão | 5 | 11 | 3 | 5 | 16 | 2.820 |
| 10/2026 | Previsão | 15 | 27 | 4 | 4 | 84 | 1.860 |
| 11/2026 | Previsão | 1 | 2 | 1 | 1 | 1 | 480 |
| 12/2026 | Guarda | 2 | 43 | 1 | 1 | 84 | 420 |

Das guardas medidas:

- K6, competência 09/2026, oito perguntas donas, dois colaboradores, quatro dias.
- `DATA_EM_DISPUTA`, competência 09/2026, uma pergunta, um colaborador, um dia.
- `DATA_EM_DISPUTA`, competência 12/2026, duas perguntas, um colaborador, um dia.

`app/chamados/services/materializacao.py:2124–2169`.

Deduplicando o envelope inteiro, B2 apresenta **32 perguntas donas, nove colaboradores distintos e 12 colaborador-dias**, parcialmente medidos. Setembro tem quatro colaboradores distintos entre as duas classes. `app/chamados/services/materializacao.py:2376–2384`.

As 204 disputas com múltiplas admitidas representam exposição. Avisos efetivamente repetidos, validações concorrentes desfeitas e minutos financeiros efetivamente alterados [nao verificado]. `app/chamados/services/materializacao.py:2465–2492`.

## 3. Uso real

Registros por **competência atualmente associada à pergunta**, extraídos do envelope.

| Competência | `val_perg_disp` linhas / perguntas distintas | Folga | Folga já existente | Não gravou |
|---|---:|---:|---:|---:|
| 10/2026 | 1.634 / 1.605 | 51 | 35 | 272 |
| 11/2026 | 981 / 978 | 54 | 74 | 106 |
| 12/2026 | 280 / 280 | 5 | 11 | 23 |

`app/chamados/services/validacao.py:572,605,872–889`.

Lotes da prévia, por **mês civil do clique**.

| Mês | Cliques | Pedidas | Validadas no recibo | Recusadas no recibo |
|---|---:|---:|---:|---:|
| Outubro | 60 | 1.158 | 528 | 630 |
| Novembro | 39 | 2.510 | 516 | 1.994 |
| Dezembro | [nao verificado] | | | |

`app/chamados/views_cobrar.py:396–410`.

A auditoria reconheceu 113 registros de lote, dos quais 99 estão discriminados nessa tabela. Também há 1.002 registros `val_perg_disp` em outro formato. A reconciliação integral dos formatos [nao verificado].

O volume demonstra uso frequente da autoridade de validação e do lote. A frequência específica do inline, a competência das perguntas do lote e a probabilidade de ocorrência de cada defeito [nao verificado]. `app/chamados/services/validacao.py:872–876`, `app/chamados/views_cobrar.py:407–409`.

## 4. Decisão pela lei

| Bloqueio | Alcança dez colaboradores? | Competência entregue? | Origem |
|---|---|---|---|
| B1 | Três medidos, total [nao verificado] | [nao verificado] | Preexistente na main |
| B2 | Nove medidos, total [nao verificado] | Sim, dois colaboradores sob guarda K6 na 09 | Regressão de apresentação da dz4 |

**B1 já existe na main.** A porta valida ambas as metades, mas o inline incrementa uma vez por retorno de sucesso. No contraexemplo isolado, a main devolve `validadas=1`, `pendentes=1`. A dz4 corrige as pendências para zero e conserva a contagem incorreta de validações. `app/chamados/services/validacao.py:684–689`, `app/chamados/views_cobrar.py:204–232`, anexo x_1, seção 1.

**B2 é regressão da dz4.** Na main, a casca concatena o aviso, mas o JavaScript apresenta a contagem no sucesso ou somente o primeiro aviso na recusa. A dz4 passa a apresentar múltiplas mensagens, permitindo repetir a mesma dona da recusa. `app/chamados/services/acoes_disputa.py:66–74`, `app/templates/chamados/partials/_lista_chamados.html:156–168`, anexo x_1, seção 1.

O K6 comprova exposição de competência entregue a uma tentativa recusada. Dinheiro exportado incorretamente [nao verificado]. `app/chamados/services/materializacao.py:2124–2131`.

**DECIDIDO PELA LEI — PRINCÍPIO 7b e LACO-MEDE-IMPACTO: continuar com escopo reduzido à entrega obrigatória | contestavel.**

- B1 seria candidato à redução por volume se o censo completo comprovasse o limite. A entrega obrigatória da O38 exige contagem correta.
- B2 deve ser curado pela regra da regressão criada pela volta, independentemente do volume.

`CLAUDE.md:162–167,233–238`, `app/docs/CORTES.md:744`, `app/docs/BACKLOG.md:1499`.

O corte por classe já está presente nesta cópia e manda disparar o laço mesmo com redução do placar quando a classe se repete. `app/docs/CORTES.md:854–857`.

## 5. Contrato da dz5, por item da seção 6 de x_1

| Sítio | Destino |
|---|---|
| `app/chamados/services/validacao.py:684–706,908–913` | **Curar.** Conservar as PKs efetivamente validadas, incluindo a irmã Carolina do par. |
| `app/chamados/services/validacao.py:124–141,916–931` | **Curar.** Consolidar a recusa por dona, preservar causas distintas e erros sem dono. |
| `app/chamados/services/acoes_disputa.py:42–74` | **Curar.** Separar mensagem própria e avisos das irmãs, preservando as respostas do detalhe e do fio. |
| `app/chamados/views_cobrar.py:172,204–232` | **Curar.** Contar por PK selecionada, relida pela composta vigente, e calcular pendências na mesma leitura final. |
| `app/chamados/services/validacao.py:1144–1225` | **Curar.** Usar a mesma unidade no lote, preservando a classe A. A elegibilidade simultânea das duas metades [nao verificado]. |
| `app/templates/chamados/partials/_lista_chamados.html:156–168` | **Curar.** Um toast com contagem e avisos consolidados por dona. |

**Lista ou aviso ao DP:**

- As oito perguntas barradas por K6 devem conservar a competência entregue e seguir para Pauta DP. `app/chamados/services/materializacao.py:877–894`.
- As três perguntas com `DATA_EM_DISPUTA` devem indicar a necessidade de conferência da data. `app/chamados/services/materializacao.py:2135–2169`.
- As 21 recusas previstas como `invalida` entram como lista a conferir. Seu desfecho efetivo [nao verificado].

Os cinco REDs da seção 6 continuam pertinentes ao contrato de contagem e apresentação. A corrida efetiva em produção [nao verificado]. `app/chamados/services/disputa_emissao.py:1801`, `app/chamados/views_cobrar.py:204–232`.

N1 e N3 permanecem dúvidas do laudo. N2 e N4 são lacunas de cobertura descritas no anexo x_1, seção 7. `CLAUDE.md:166–167`.

## 6. Pergunta 25092

O envelope registra para col504, competência 09/2026:

- Disputa 4009 resolvida, K6 entregue e K4 destrancada.
- Validação na coluna e na composta ausentes.
- Materialização em 29/10/2026.
- C6 morta, L-130 não respondida.
- Zero Batidas vinculadas.
- Veto F6 e lastro efetivo [nao verificado].

O estado atual **muda o ponto de partida do caso de origem**. O carimbo de materialização pode corresponder a encerramento sem Batida, conforme o ramo do juiz. `app/chamados/juizes.py:751–810`.

A execução original exigida pelo BACKLOG permanece pendente de prova, com competência trancada e aberta na sombra, examinando mensagem, validação, materialização e Batida. A cura do BO original [nao verificado]. `app/docs/BACKLOG.md:1499`.

## 20/12 14:53 · sessao dab7950dec75 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: curar o split noturno da HE do crédito aberto e testar dias mistos | onde: app/ponto/motor_calculo_v2.py:1148

O placar fornecido registra 21.055 testes verdes e Ruff zero no hash solicitado. Os mutantes pertencem à f21b. `x_5_volta.txt:1`, `x_4_placar.txt`. [nao verificado]

O anexo x_8 termina no título da seção dos bloqueios. A correspondência B1–B7 foi recuperada pelo brief e pelos REDs. O x_9 não consta do material recebido. A confirmação independente do hash permanece [nao verificado].

## 1. Os sete bloqueios

Contas em minutos.

| Bloqueio | Verificação da cura |
|---|---|
| B1 — déficit na folga | **Curado.** T90 + 420 = 510, I60, HE100 = 450, HE100 noturna = 420, noturnas legais = 480. O déficit valorado chega antes da bifurcação. `app/ponto/calculador/regras.py:802-881`, `app/ponto/tests/test_intervalo_regressoes_f21.py:28-40`. |
| B2 — HE multipar | **Curado.** P660, T600 + 150 = 750, I60. Cada período publicou HE0. Os dois leitores conservam esse zero. `app/ponto/calculador/alimentacao.py:720-753`, `app/ponto/calculador/periodo.py:821-896`, `app/ponto/tests/test_intervalo_regressoes_f21.py:83-89`. |
| B3 — lastro escalar | **Curado.** As duas identidades sem hora passam de duas faltas para duas testemunhas, 12:40 e 13:40. A nota identifica motivo e luz. A troca para pausa fixa permite reconhecer a extinção dos marcos anteriores. `app/ponto/services/lastro.py:76-134`, `app/ponto/services/lastro.py:381-402`, `app/ponto/services/lastro.py:467-478`, `app/ponto/tests/test_intervalo_regressoes_f21.py:163-213`. |
| B4 — estoque entregue | **Curado no contrato da f21b.** A guarda reproduz a impressão com versão anterior, mantendo os demais argumentos. Protege a fotografia entregue inclusive com `forcar`. A batida alterada em cinco minutos invalida a proteção. `app/ponto/services/cartorio.py:1432-1450`, `app/ponto/services/cartorio.py:1525-1530`, `app/ponto/services/cartorio.py:1683-1697`, `app/ponto/tests/test_intervalo_regressoes_f21.py:235-287`. |
| B5 — competência anterior | **Curado.** Outubro permanece na versão 4. A condição `>= 6` impede as duas novas faltas escalares, mesmo com fato novo e emissão no horizonte. `app/ponto/services/cartorio.py:1727-1731`, `app/ponto/tests/test_intervalo_regressoes_f21.py:300-319`. |
| B6 — previsto zero | **Curado.** Bruto360 − desconto300 = T60. P0, I0, HE50 = 60 conforme o escritor. `app/ponto/tests/test_intervalo_regressoes_f21.py:103-131`, `app/ponto/calculador/regras.py:905-919`. |
| B7 — bloqueio total | **Curado no caso isolado.** Os 60 trabalhados tornam-se pendência60. T0, I0, HE0 e N0. A decisão anterior fica fora dos consumidores. `app/ponto/motor_calculo_v2.py:1693-1712`, `app/ponto/calculador/alimentacao.py:127-133`, `app/ponto/calculador/periodo.py:633-635`, `app/ponto/tests/test_intervalo_regressoes_f21.py:133-145`. |

A conservação de HE positiva também possui controle com T900, P660, HE240 repartida em 120/120 e 30 minutos noturnos em cada faixa. `app/ponto/tests/test_intervalo_regressoes_f21.py:91-101`.

## 2. Momento da publicação da HE

Nos resultados mensais fechados, a alimentação lê as rubricas após os escritores do motor. A janela antecede a valoração do período, o bloqueio total vem depois e o comercial reapura a HE por dia. A dobra composta possui escritor próprio. `app/ponto/motor_calculo_v2.py:3360-3379`, `app/ponto/motor_calculo_v2.py:3011`, `app/ponto/motor_calculo_v2.py:3820-3908`, `app/ponto/services/fechamento.py:1517`.

O abono posterior atua sobre atraso e os campos da grade. Alteração posterior das cinco rubricas de HE por esse caminho [nao verificado]. `app/ponto/services/fechamento.py:1256-1267`, `app/ponto/services/dia_pago.py:460`.

**BLOQUEIA 1 — HE noturna no portador aberto comercial.**

O motor possui produtor de crédito fechado representado por período aberto. A reapuração comercial grava o excedente no último período do dia e chama `_aplicar_he_noturna`. Essa função retorna imediatamente quando `periodo.saida` é ausente. `app/ponto/motor_calculo_v2.py:3105-3175`, `app/ponto/motor_calculo_v2.py:3899-3908`, `app/ponto/motor_calculo_v2.py:1148-1153`.

Contraexemplo calculado para uma composição reconhecida com uma única parcela creditada:

- Cadastro 16h–22h, pausa60, P300.
- Crédito fechado 16h–23h30, gozo60, T390, I0.
- HE50 = 390 − 300 = 90, integralmente após 22h.
- O portador aberto recebe HE50 = 90 e conserva HE50 noturna = 0. O oráculo publica esse zero. `app/ponto/motor_calculo_v2.py:3830-3835`, `app/ponto/motor_calculo_v2.py:3891-3908`, `app/ponto/calculador/alimentacao.py:722-731`.

O defeito está no escritor mensal. A f21 generaliza o consumo da publicação defeituosa. Reconhecimento dessas batidas específicas pelo pareador e ocorrência em estoque real [nao verificado].

## 3. Períodos mistos

**FILA 1 — mistura de períodos com e sem decisão.** A HE publicada soma todos os períodos normais sobreviventes. Porém, o déficit soma somente os períodos presentes em `periodos_com_decisao_intervalo`. `app/ponto/calculador/alimentacao.py:612-619`, `app/ponto/calculador/alimentacao.py:722-759`, `app/ponto/calculador/regras.py:815-834`.

Contraexemplo na entrada do consumidor. Dois períodos de T420 cada, ambos com I60 no motor, somente um com decisão. Motor I120, oráculo I60. Se existir uma única decisão determinada, a substituição de `mins` pelo período individual também permite perder os 420 minutos do outro período. `app/ponto/calculador/alimentacao.py:658-674`. Produção dessa combinação pelo pareamento e composição de fatias [nao verificado].

Para períodos bloqueados e sobreviventes, a exclusão fecha a soma da HE enquanto o objeto bloqueado conserva HE0. O caso isolado está provado pelo RED B7. A combinação multipar com bloqueio parcial [nao verificado]. `app/ponto/calculador/alimentacao.py:127-133`, `app/ponto/calculador/alimentacao.py:612-731`.

Na mistura normal e FT, há teste de partição com T240 normal, 240 de HE de feriado da FT e HE50 normal de 60. Os números entram juntos em `_rubricas_da_particao_ft`. A utilização integral dessa partição depende do ramo `folga_particionada`. Existência de dia misto classificado como trabalho na entrada de `do_dia` [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:1294`, `app/ponto/calculador/alimentacao.py:425-469`, `app/ponto/calculador/regras.py:802-846`.

## 4. Identidade do período bloqueado

**FILA 2 — identidade insuficiente.** O escritor registra dia, minutos e hora crua em HH:MM. O leitor exige dia, HH:MM e pontas efetivas iguais. Nenhuma identidade individual é conservada por esse casamento. `app/ponto/motor_calculo_v2.py:1693-1712`, `app/ponto/calculador/alimentacao.py:45-56`.

- Falso positivo possível na entrada do consumidor: dois objetos no mesmo dia julgado, entradas 07:00:05 e 07:00:45, ambos colapsados, somente um registrado na pendência. O leitor seleciona os dois. Produção dessa combinação após deduplicação [nao verificado].
- Falso negativo possível se o fuso ativo divergir do fuso da casa. O escritor usa `localizar`, enquanto o leitor usa `timezone.localtime`. Entrada 07:00 UTC−3, leitura em UTC = 10:00. Perde-se o casamento e a decisão de desconto300 do B7 volta à alimentação. Divergência de fuso em caminho de produção [nao verificado]. `app/ponto/motor_calculo_v2.py:73-79`, `app/ponto/calculador/alimentacao.py:55-56`, `app/ponto/calculador/alimentacao.py:658-674`.

## 5. Déficit antecipado e detalhe

Fora da folga particionada, a base continua sendo `_trab_he + _pausa_he` quando falta previsto. Na folga particionada usa-se o trabalhado integral mais a pausa. No intermitente, a seleção continua pelo primeiro caso. Mudança numérica causada exclusivamente pela movimentação do bloco nesses dias [nao verificado]. `app/ponto/calculador/regras.py:798-834`, `x_7_delta.patch`.

**FILA 3 — mudança de sentido do detalhe da HE.** `extra_min` passa a significar a soma publicada das faixas, descontada a dobra. `limite_he_min` continua representando a referência cadastral. `app/ponto/calculador/regras.py:904-919`.

Contraexemplo B2. A antiga explicação diária era T750 − limite720 = 30. A HE publicada é 0. Agora o detalhe contém limite720 e extra0. [nao verificado]

O leitor `--abrir-he50` do DIFF ainda apresenta os campos como componentes da explicação aritmética diária. A mudança atinge essa leitura diagnóstica. Leitor financeiro de `piso_base_min` [nao verificado]. `app/ponto/management/commands/diff_calculador.py:555-575`.

A lavratura do oráculo substitui os valores das rubricas na fotografia própria. A exportação utiliza a versão motor. `app/ponto/services/fechamento.py:1504-1542`, `app/ponto/services/dia_pago.py:354-366`.

## 20/12 14:52 · sessao f5e3a6257635 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: absorver como fatia da DIA-DA-BATIDA-JUIZ-UNICO e provar a corrida da emissão | onde: app/docs/CORTES.md:854-857

## A. Sonda de impacto

Três decisões de medição fundamentam a sonda.

- A vitalidade vem diretamente do C6, inclusive para perguntas com carimbo anterior. A geometria vem de uma chamada explícita a `turnos_do_colab` por colaborador, com instante comum de corte. Os juízes complementares conservam suas consultas internas. `app/chamados/juizes.py:936-977,1595-1679`, `app/ponto/turnos.py:1864-1880`.
- A associação particular exige testemunha. O contexto agregado da disputa oferece PKs candidatos, enquanto o chamado-destino pode identificar a entrada pelo C8. A sonda distingue essas duas forças de evidência. `app/chamados/models.py:3029-3045`, `app/chamados/services/disputa_emissao.py:261-293`, `app/chamados/juizes.py:2457-2465`.
- O nascimento individual é recuperado pela auditoria `pergunta_emitida`. A comparação utiliza `Batida.criado_em`, pois `timestamp` representa o instante da marca. A ordem efetiva dos commits e a geometria vigente no nascimento permanecem [nao verificado]. `app/chamados/models.py:3685-3699`, `app/ponto/models.py:27,84`.

A sonda abaixo foi elaborada para o envelope de x_2. Execução em produção [nao verificado].

```python
import datetime as dt                       # stdlib [nao verificado]
import json                                 # stdlib [nao verificado]
import logging                              # stdlib [nao verificado]
import re                                   # stdlib [nao verificado]
import signal                               # stdlib [nao verificado]
import time                                 # stdlib [nao verificado]

from collections import Counter, defaultdict  # stdlib [nao verificado]
from contextlib import redirect_stdout, redirect_stderr  # stdlib [nao verificado]
from itertools import groupby               # stdlib [nao verificado]
from zoneinfo import ZoneInfo               # stdlib [nao verificado]

from django.db import connection            # Django [nao verificado]
from django.utils import timezone            # Django [nao verificado]

from core.models import LogAuditoria         # app/core/models.py:285

from chamados.models import (                # app/chamados/models.py
    PerguntaDisputa,                         # :3005
    DecisaoPergunta,                         # :4816
)
from chamados.juizes import (                # app/chamados/juizes.py
    _dia_de_turno_da_pergunta,                # :346
    pergunta_viva,                           # :936
    fato_do_marco_no_espelho,                # :1004
    pergunta_respondida,                     # :1745
    motivos_atendidos,                       # :2443
    chave_do_turno,                          # :2457
)
from chamados.reconciliador import (         # app/chamados/reconciliador.py
    MOTIVOS_ORFA,                            # :1352
    _orfas_abertas,                           # :1355
    veredito_orfa,                            # :1372
)
from folha.export import competencia_entregue  # app/folha/export.py:668
from ponto.turnos import turnos_do_colab      # app/ponto/turnos.py:1864
from ponto.janelas import (                  # app/ponto/janelas.py
    corte_da_empresa,                        # :48
    periodo_apuracao_atual,                   # :36
)


TZ = ZoneInfo("America/Sao_Paulo")
PRAZO = 420
MAX_IDS_ERRO = 3000
MAX_IDS = 50
MAX_BYTES = 19500

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
DESDE = AGORA - dt.timedelta(days=14)
INICIO = time.monotonic()


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    """Suprime texto bruto, inclusive de excecoes e juizes."""

    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
cobertura = Counter()
contexto = [0, "inicio"]


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1
    if len(erros_colab) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()
    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        erro(*contexto)
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        erro(*contexto)
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def nova_metrica():
    return {
        "perguntas": set(),
        "colabs": set(),
        "dias": set(),
        "datas": set(),
        "pares": {},
    }


metricas = defaultdict(nova_metrica)
competencias = defaultdict(nova_metrica)
entregas = {}
residuos = []
total_residuos = 0
fim_normal = False
interrupcao = 0


def acumular(m, p, dia, pares=()):
    cid = p.disputa.colaborador_id

    m["perguntas"].add(p.pk)
    m["colabs"].add(cid)

    if dia is not None:
        m["dias"].add((cid, dia))
        m["datas"].add(dia)

    for t in pares:
        if t.entrada is None or t.saida is None:
            continue

        chave = (t.entrada.pk, t.saida.pk)
        # Intervalo bruto entre as pontas devolvidas pelo juiz.
        # app/ponto/turnos.py:43,319-331
        m["pares"][chave] = (
            t.saida.timestamp - t.entrada.timestamp
        ).total_seconds()


def marcar(estrato, chave, p, dia, pares=()):
    acumular(metricas[(estrato, chave)], p, dia, pares)


def resumir(m):
    return [
        len(m["perguntas"]),
        len(m["colabs"]),
        len(m["dias"]),
        len(m["datas"]),
        len(m["pares"]),
        round(sum(m["pares"].values()) / 60, 2),
    ]


def objeto(valor):
    return valor if isinstance(valor, dict) else {}


def pk_valido(valor):
    if type(valor) is int and valor > 0:
        return valor
    if isinstance(valor, str) and valor.isdecimal():
        return int(valor)
    return None


def ids_contexto(p):
    # Evidencia disponivel no agregado atual.
    # app/chamados/detector_anomalias.py:34-53
    # app/api/views.py:640-650
    ctx = objeto(p.disputa.contexto)
    orfao = objeto(ctx.get("orfao_14h"))
    consecutiva = objeto(ctx.get("entrada_sem_saida"))

    ids = {
        pk_valido(objeto(item).get("pk"))
        for item in (orfao.get("entradas_pendentes") or [])
        if isinstance(item, dict)
    }
    ids.add(pk_valido(consecutiva.get("entrada_id")))
    ids.discard(None)
    return ids


def estrato_da_pergunta(p, dia):
    if p.motivo == "saida_sem_entrada":
        return "saida_sem_entrada"

    # Legado S87, tambem emitido como orfao_14h.
    # app/api/views.py:608-632,737-745
    ctx = objeto(p.disputa.contexto)
    sse = objeto(ctx.get("saida_sem_entrada"))

    if sse and (
        not sse.get("data")
        or dia is None
        or sse.get("data") == dia.isoformat()
    ):
        return "orfao_14h_contexto_sse"

    return "orfao_14h"


def carregar_nascimentos(perguntas):
    # Trilha exclusivamente do nascimento real.
    # app/chamados/models.py:3685-3699
    # app/core/models.py:298-309
    registros = defaultdict(list)

    ids = [p.pk for p in perguntas]
    for i in range(0, len(ids), 500):
        qs = LogAuditoria.objects.filter(
            acao="pergunta_emitida",
            modelo="PerguntaDisputa",
            objeto_id__in=ids[i:i + 500],
        ).values_list("objeto_id", "criado_em", "valor_depois")

        for pid, quando, depois in qs:
            registros[pid].append((quando, objeto(depois)))

    return registros


def nascimento(p, registros):
    linhas = registros.get(p.pk, ())
    if len(linhas) != 1:
        return None, {}

    quando, depois = linhas[0]
    if quando > AGORA:
        return None, {}

    return quando, depois


def associar_entrada(p, dia, turnos_do_dia):
    """Classifica a evidencia; o pareamento ja veio do juiz."""

    if dia is None:
        return None, "sem_dia"

    ids = ids_contexto(p)

    candidatos = [
        t for t in turnos_do_dia
        if t.entrada.pk in ids
    ]

    ch = p.chamado_destino

    # C8: identidade particular do turno.
    # app/chamados/juizes.py:2443-2465
    if (
        ch is not None
        and ch.colaborador_id == p.disputa.colaborador_id
        and p.motivo in motivos_atendidos(
            ch.categoria, ch.subcategoria
        )
    ):
        chave = chave_do_turno(ch)
        if chave:
            casam = [
                t for t in turnos_do_dia
                if chave_do_turno(
                    entrada_timestamp=t.entrada.timestamp
                ) == chave
            ]

            if len(casam) == 1:
                t = casam[0]
                if candidatos and all(
                    x.entrada.pk != t.entrada.pk
                    for x in candidatos
                ):
                    return None, "conflito_contexto_destino"
                return t, "destino_C8"

            return None, "destino_sem_correspondencia_unica"

    if len(candidatos) == 1:
        return candidatos[0], "contexto_pk_unico"

    if candidatos:
        return None, "contexto_multiplas_entradas"

    return None, "sem_testemunha_particular"


def medir_nascimento(estrato, p, dia, quando, depois, turno):
    # O log e criado_em sao instantes de escrita.
    # app/chamados/models.py:3693-3696
    # app/ponto/models.py:84
    # Ordem de commits e geometria no nascimento [nao verificado]. [nao verificado]

    if quando is None or quando < DESDE:
        return

    if (
        turno.entrada.criado_em >= quando
        or turno.entrada.timestamp > quando
        or "destino_no_nascimento" not in depois
        or depois["destino_no_nascimento"] != p.chamado_destino_id
    ):
        chave = "14d_cronologia_indeterminada"

    elif (
        turno.saida.criado_em < quando
        and turno.saida.timestamp <= quando
    ):
        chave = "14d_saida_registrada_antes_do_nascimento"

    elif turno.saida.criado_em > quando:
        chave = "14d_saida_registrada_depois_do_nascimento"

    else:
        chave = "14d_cronologia_indeterminada"

    marcar(estrato, chave, p, dia, [turno])


def medir_competencia(estrato, p, dia, turno):
    c = p.disputa.colaborador

    if c.empresa_id is None:
        marcar(
            estrato, "competencia_indeterminada",
            p, dia, [turno],
        )
        return

    # Funcoes reais da janela e do K6.
    # app/ponto/janelas.py:36-63
    # app/folha/export.py:668-708
    fim = periodo_apuracao_atual(
        dia, corte_da_empresa(c.empresa)
    )[1]

    chave = (c.empresa_id, fim.year, fim.month)
    if chave not in entregas:
        entregas[chave] = competencia_entregue(
            c.empresa_id, fim.month, fim.year
        )

    entregue = entregas[chave]

    acumular(
        competencias[chave], p, dia, [turno]
    )

    marcar(
        estrato,
        "competencia_entregue" if entregue
        else "competencia_nao_entregue",
        p, dia, [turno],
    )


def residuo(p, dia, turno, motivo):
    global total_residuos
    total_residuos += 1

    if len(residuos) < MAX_IDS:
        residuos.append([
            p.pk,
            p.disputa.colaborador_id,
            dia.isoformat() if dia is not None else None,
            turno.entrada.pk if turno is not None else None,
            turno.saida.pk if (
                turno is not None and turno.saida is not None
            ) else None,
            motivo,
        ])


def medir_destino(estrato, p, dia, turno, universo_porta):
    # A propria lampada e o proprio predicado do carimbo.
    # app/chamados/juizes.py:1004-1043
    # app/chamados/reconciliador.py:1372-1418
    lampada = fato_do_marco_no_espelho(p)
    veredito = veredito_orfa(p, agora=AGORA)

    if p.celula_id is None:
        chave = "sem_celula"
    else:
        luz = {
            True: "acesa",
            False: "apagada",
            None: "indeterminada",
        }[lampada]
        chave = "com_celula_" + luz + "_" + (
            veredito or "sem_veredito"
        )

    marcar(estrato, chave, p, dia, [turno])

    marcar(
        estrato,
        "com_chamado_destino" if p.chamado_destino_id
        else "sem_chamado_destino",
        p, dia, [turno],
    )

    marcar(
        estrato,
        "pai_aberto" if p.disputa.fechada_em is None
        else "pai_fechado",
        p, dia,
    )

    if "gps_mock" in (p.disputa.motivos or []):
        marcar(estrato, "pai_gps_mock", p, dia)

    respondida = pergunta_respondida(
        DecisaoPergunta.composta(p)
    )
    marcar(
        estrato,
        "respondida" if respondida else "sem_resposta",
        p, dia,
    )

    if p.pk in universo_porta:
        marcar(estrato, "universo_porta_lampada", p, dia)
        if veredito == "encerra":
            marcar(estrato, "elegivel_porta_lampada", p, dia)
            return

    residuo(p, dia, turno, chave)


def medir_pergunta(p, por_dia, registros, universo_porta):
    dia = _dia_de_turno_da_pergunta(p)
    estrato = estrato_da_pergunta(p, dia)
    quando, depois = nascimento(p, registros)

    marcar(estrato, "vivas", p, dia)

    if quando is None:
        marcar(estrato, "nascimento_indeterminado", p, dia)
    elif DESDE <= quando <= AGORA:
        marcar(estrato, "nascidas_14d", p, dia)

    turnos = por_dia.get(dia, ())
    pares = [t for t in turnos if t.saida is not None]
    abertas = [t for t in turnos if t.aberto]

    if pares:
        marcar(estrato, "dia_contem_par", p, dia, pares)

    if abertas:
        marcar(estrato, "dia_contem_aberta", p, dia)

    if estrato != "orfao_14h":
        return

    alvo, evidencia = associar_entrada(p, dia, turnos)

    if alvo is None:
        marcar(estrato, "ambiguas", p, dia)
        marcar(estrato, evidencia, p, dia)
        residuo(p, dia, None, evidencia)
        return

    outra_aberta = any(
        t.entrada.pk != alvo.entrada.pk
        for t in abertas
    )

    if outra_aberta:
        marcar(estrato, "outra_entrada_aberta", p, dia)

    if evidencia != "destino_C8":
        marcar(estrato, "ambiguas", p, dia)

        chave = (
            "contexto_pk_unico_fechado"
            if alvo.saida is not None
            else "contexto_pk_unico_aberto"
        )
        marcar(estrato, chave, p, dia, [alvo])
        residuo(p, dia, alvo, chave)
        return

    if alvo.aberto:
        marcar(
            estrato, "entrada_cobrada_aberta",
            p, dia,
        )
        return

    if alvo.saida is None:
        marcar(estrato, "ambiguas", p, dia)
        residuo(p, dia, alvo, "geometria_indeterminada")
        return

    marcar(
        estrato, "entrada_cobrada_fechada",
        p, dia, [alvo],
    )

    if outra_aberta:
        # A denuncia particular perdeu a premissa,
        # mas outra entrada pode sustentar o marco do dia.
        # app/chamados/models.py:3029-3045
        marcar(
            estrato, "fechada_com_outra_aberta",
            p, dia, [alvo],
        )
        residuo(p, dia, alvo, "outra_entrada_aberta")
        return

    marcar(
        estrato, "indevida_comprovada",
        p, dia, [alvo],
    )

    if quando is None:
        marcar(
            estrato, "indevida_sem_nascimento_conhecido",
            p, dia, [alvo],
        )
    elif DESDE <= quando <= AGORA:
        marcar(
            estrato, "indevida_nascida_14d",
            p, dia, [alvo],
        )

    medir_nascimento(
        estrato, p, dia, quando, depois, alvo
    )
    medir_competencia(estrato, p, dia, alvo)
    medir_destino(
        estrato, p, dia, alvo, universo_porta
    )


def medir_colaborador(cid, perguntas):
    vivas = []

    contexto[:] = [cid, "C6"]
    for p in perguntas:
        cobertura["perguntas_consultadas_C6"] += 1
        try:
            if pergunta_viva(p, agora=AGORA):
                vivas.append(p)
        except Exception:
            erro(cid, "C6")

    cobertura["colabs_consultados_C6"] += 1

    if not vivas:
        return

    c = vivas[0].disputa.colaborador

    contexto[:] = [cid, "geometria"]

    # Uma chamada explicita por colaborador com perguntas vivas.
    # app/ponto/turnos.py:1864-1880,3140-3246
    turnos = turnos_do_colab(c, None, None, ate=AGORA)
    cobertura["colabs_com_geometria"] += 1

    # Deduplica a mesma geometria apresentada mais de uma vez.
    por_dia = defaultdict(dict)
    for t in turnos:
        if t.entrada is None:
            continue
        chave = (
            t.entrada.pk,
            t.saida.pk if t.saida is not None else None,
        )
        por_dia[t.data_turno][chave] = t

    por_dia = {
        dia: list(itens.values())
        for dia, itens in por_dia.items()
    }

    contexto[:] = [cid, "nascimentos"]
    registros = carregar_nascimentos(vivas)

    # Universo real da porta, separado da vitalidade C6.
    # app/chamados/reconciliador.py:1355-1362
    universo_porta = set(
        _orfas_abertas([cid]).values_list("pk", flat=True)
    )

    contexto[:] = [cid, "medidas"]
    for p in vivas:
        try:
            medir_pergunta(
                p, por_dia, registros, universo_porta
            )
            cobertura["perguntas_vivas_medidas"] += 1
        except Exception:
            erro(cid, "medidas")

    cobertura["colabs_medidos"] += 1


def executar():
    # C6 decide a vida. Inclui acervo carimbado e legado.
    # app/chamados/juizes.py:1595-1679
    qs = PerguntaDisputa.objects.filter(
        motivo__in=MOTIVOS_ORFA,
    ).select_related(
        "disputa__colaborador__empresa",
        "celula",
        "chamado_destino__celula",
    ).prefetch_related(
        "decisoes",
    ).order_by(
        "disputa__colaborador_id", "pk"
    )

    for cid, grupo in groupby(
        qs.iterator(chunk_size=100),
        key=lambda p: p.disputa.colaborador_id,
    ):
        contexto[:] = [cid, "colaborador"]

        try:
            medir_colaborador(cid, list(grupo))
        except Exception:
            erro(cid, contexto[1])


signal.signal(signal.SIGALRM, alarme)
signal.setitimer(signal.ITIMER_REAL, PRAZO)

try:
    with redirect_stdout(Descarte()), redirect_stderr(Descarte()):
        with timezone.override(TZ):
            with connection.execute_wrapper(so_select):
                with connection.cursor() as cur:
                    cur.execute(
                        "SELECT current_user, current_schema(), "
                        "current_setting('transaction_read_only')"
                    )
                    role, schema, leitura = cur.fetchone()

                    if (
                        role != "leitor"
                        or schema != "juliani"
                        or leitura != "on"
                    ):
                        raise RuntimeError("Ambiente invalido")

                    cur.execute(
                        "SELECT set_config("
                        "'statement_timeout', '8000', false)"
                    )
                    cur.execute(
                        "SELECT set_config("
                        "'lock_timeout', '2000', false)"
                    )

                executar()
                fim_normal = True

[truncado em 20000 de 27909 caracteres]

## 20/12 14:51 · sessao 47958e3bf9d9 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite, seguido do opus verificador | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:44

Construção concluída e sintaxe conferida. A certificação comportamental permanece [nao verificado].

## 1. Decisões executadas

- **D1.** O comando trava a linha de `falta`, invalida o cache e consulta `em_aberto_permitido('falta')` antes da criação do bot e das travas de empresa e colaborador. A recusa vale também no dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:37-49,57,98-101`
- **D2.** Quando a linha estiver ausente, a consulta da trava retorna uma lista vazia e o catálogo continua respondendo pela duração. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-47`; `app/ponto/catalogo/ausencias.py:193-205,278`
- **D3.** A recusa pertence ao comando. A edição do tipo continua disponível pela porta existente. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-49`; `app/ponto/views_tipos_ausencia.py:76-94`; `app/ponto/services/ausencia.py:1989-2002`
- **D4.** O censo estático encontrou a porta de edição do tipo sem aquisição anterior de trava de empresa ou colaborador. O signal correspondente apenas invalida o catálogo. Os leitores do catálogo fazem consulta comum. Nenhum caminho inverso foi encontrado no censo. Impasse em execução concorrente [nao verificado]. `app/ponto/views_tipos_ausencia.py:57-94`; `app/ponto/services/ausencia.py:1989-2002`; `app/ponto/models.py:1281-1284`; `app/ponto/catalogo/ausencias.py:247-251`

Mensagem da recusa, em `app/ponto/management/commands/marcar_abandono_provisorio.py:48-49`:

> O tipo falta esta cadastrado com fim indeterminado. O lote nao roda. Corrija no cadastro de tipos de ausencia.

## 2. Testes entregues [nao verificado]

Todos os cinco testes usam `freeze_time`, comentário com a resposta da regra e `addCleanup(invalidar_cache)` pelo ajudante comum. `app/ponto/tests/test_abandono_nucleo.py:340-449`

| Teste | Asserção exigida | Onde | [nao verificado]
|---|---|---|
| T1 | Recusa, zero ausências, zero chamadas à porta, à trava de empresa e à criação do bot | `app/ponto/tests/test_abandono_nucleo.py:355-372` |
| T2 | Recusa, rejeitada com fim nulo, linha e trilha íntegras, zero chamadas à porta | `app/ponto/tests/test_abandono_nucleo.py:375-402` |
| T3 | Recusa no dry-run | `app/ponto/tests/test_abandono_nucleo.py:405-410` |
| T4 | Cache aquecido com `por_lei`, alteração por `QuerySet.update` e recusa pelo cadastro atualizado | `app/ponto/tests/test_abandono_nucleo.py:413-421` |
| T5 | `FOR UPDATE` do tipo antecede a primeira trava de empresa e de colaborador | `app/ponto/tests/test_abandono_nucleo.py:424-449` |
| T6 | Cobertura existente de criação e reabertura com duração definida | `app/ponto/tests/test_abandono_nucleo.py:242-249,323-337` |

T5 captura também `FOR NO KEY UPDATE`, utilizado pelas travas existentes. O nome `ponto_tipoausencia` corresponde à declaração do modelo. `app/folha/export.py:610-611`; `app/chamados/models.py:3304`; `app/ponto/apps.py:5`; `app/ponto/migrations/0051_tipoausencia.py:13-31`

## 3. RED-CERTO e mutantes

Motivo previsto dos REDs na BASE, por leitura do código.

- T1 e T2. A guarda pode autorizar 20/10 e alcançar a porta de criação ou reabertura mesmo com falta indeterminada. `app/ponto/management/commands/marcar_abandono_provisorio.py:25,130-141`; `app/ponto/services/ausencia.py:576`; `app/ponto/turnos.py:2922-2933`
- T3 e T4. A BASE não possui a recusa cadastral exigida pelos testes. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-57`
- T5. A BASE não adquire a trava de `TipoAusencia`. `app/ponto/management/commands/marcar_abandono_provisorio.py:97-101`

Execução dos REDs [nao verificado].

| Mutante | Texto antes | Texto depois | Asserção que deve matá-lo |
|---|---|---|---|
| Sem recusa | `if em_aberto_permitido('falta'):` seguido de `raise CommandError(...)` | Suprimir o bloco inteiro | T1, T2, T3 e T4, `assertRaisesRegex`. Linhas 367, 396, 409 e 420 do teste | [nao verificado]
| Sem invalidação | `invalidar_cache()` | Suprimir a chamada | T4, `assertRaisesRegex`. Linha 420 |
| Sem trava | `TipoAusencia.objects.select_for_update().filter(...)` | `TipoAusencia.objects.filter(...)` | T5, `assertTrue(indices, ...)`. Linha 443 |
| Recusa tardia | Bloco `if em_aberto_permitido(...)` antes do bot | Mover o bloco para depois de `travar_entrega(empresa_id)` | T1, `travar.assert_not_called()` e `buscar_bot.assert_not_called()`. Linhas 371-372 |
| Recusa somente no apply | `if em_aberto_permitido('falta'):` | `if opts['apply'] and em_aberto_permitido('falta'):` | T3, `assertRaisesRegex`. Linha 409 |

Originais dos mutantes em `app/ponto/management/commands/marcar_abandono_provisorio.py:44-49,98`. Asserções em `app/ponto/tests/test_abandono_nucleo.py:367-449`. Execução dos mutantes [nao verificado].

## 4. Conferência

- `python3 -m py_compile` com `PYTHONDONTWRITEBYTECODE=1` terminou com código **0**, usando prefixo temporário de bytecode posteriormente removido.
- `git diff --check` passou. O diff contém exclusivamente os dois arquivos autorizados. [nao verificado]
- Suite, confirmação dos REDs, eficácia dos mutantes, concorrência e comportamento em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/management/commands/marcar_abandono_provisorio.py:44, testemunha=ponto.catalogo.ausencias.em_aberto_permitido (app/ponto/catalogo/ausencias.py:198), RED=T1-T5 (app/ponto/tests/test_abandono_nucleo.py:355-449), quem-mais-le=app/ponto/turnos.py:2922, app/folha/export.py:668, app/ponto/tests/test_lost_update_ausencia_c5.py:392 e test_lost_update_ausencia_c7.py:91, juizes novos=0, padrao=o mesmo da volta 1, conforme brief.

Classificação MAO UNICA. Certificação e APROVA-DIFF pendentes [nao verificado].

## 20/12 14:48 · sessao 79fcd495c4c5 · O38 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: rodar a sonda de impacto na main antes da nova volta | onde: app/chamados/views_cobrar.py:230

A sonda mede exposição atual ao B1 e ao B2. Para B2, separa as recusas identificadas pelas guardas anteriores à escrita das previstas pelo leitor de aplicação. O resultado posterior à escrita e a repetição efetiva dos avisos permanecem [nao verificado]. `app/chamados/services/materializacao.py:948–1047,2116–2288`

A presença de cada função na main `4c2c73a30` está [nao verificado]. A cópia não disponibiliza o Git. Os imports abaixo estão referenciados na cópia, e a sonda acusa autoridades ausentes sem substituí-las por regras inventadas.

```python
import datetime as dt
import json
import logging
import re
import signal
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

# Python e Django externos a copia: [nao verificado].
from django.db import connection
from django.utils import timezone


ANO = 2026
MESES = (9, 10, 11, 12)
TZ = ZoneInfo("America/Sao_Paulo")
PRAZO = 420
MAX_IDS_ERRO = 3000
MAX_IDS = 50
NV = "[nao verificado]"

AGORA = timezone.now()
HOJE = timezone.localdate(AGORA, TZ)
INICIO = time.monotonic()


class PrazoAtingido(BaseException):
    pass


class LimiteErros(BaseException):
    pass


class AutoridadeAusente(Exception):
    pass


def alarme(*args):
    raise PrazoAtingido()


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        return None


erros_colab = Counter()
erros_etapa = Counter()
avisos_internos = Counter()
cobertura = Counter()
contexto = [0, "inicio"]
faltas_main = set()
bloqueios_sql = 0


def erro(cid, etapa):
    erros_colab[int(cid or 0)] += 1
    erros_etapa[etapa] += 1
    if len(erros_colab) >= MAX_IDS_ERRO:
        raise LimiteErros()


class LogSeguro(logging.Handler):
    def emit(self, record):
        cid, etapa = contexto
        if record.levelno >= logging.ERROR or record.exc_info:
            erro(cid, etapa)
        elif record.levelno >= logging.WARNING:
            avisos_internos[etapa] += 1


raiz_logger = logging.getLogger()
raiz_logger.handlers[:] = [LogSeguro()]
raiz_logger.setLevel(logging.WARNING)

for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True
        logger.setLevel(logging.WARNING)


def so_select(execute, sql, params, many, ctx):
    global bloqueios_sql

    if time.monotonic() - INICIO >= PRAZO:
        raise PrazoAtingido()

    texto = str(sql).lstrip()
    if many or not re.match(r"SELECT\b", texto, re.IGNORECASE):
        bloqueios_sql += 1
        raise RuntimeError("SQL fora da sonda")

    if re.search(
        r"\bFOR\s+(UPDATE|SHARE|NO\s+KEY\s+UPDATE|KEY\s+SHARE)\b"
        r"|pg_advisory",
        texto,
        re.IGNORECASE,
    ):
        bloqueios_sql += 1
        raise RuntimeError("SQL de trava fora da sonda")

    return execute(sql, params, many, ctx)


def exigir(modulo, *nomes):
    ausentes = {
        modulo.__name__ + "." + nome
        for nome in nomes
        if not hasattr(modulo, nome)
    }
    faltas_main.update(ausentes)
    if ausentes:
        raise AutoridadeAusente()


def etapa(cid, nome, funcao, *args):
    contexto[:] = [cid, nome]
    try:
        retorno = funcao(*args)
        cobertura[nome] += 1
        return retorno
    except Exception:
        erro(cid, nome)
        return None


def nova_metrica():
    return {
        "registros": set(),
        "perguntas": set(),
        "disputas": set(),
        "colabs": set(),
        "dias": set(),
        "avisos_projetados": 0,
        "excedentes_projetados": 0,
    }


metricas = defaultdict(nova_metrica)
colaboradores = {}
minutos = {}
universo = Counter()
pares_por_dia = defaultdict(set)
donas_b2 = {}
auditoria = defaultdict(nova_metrica)
formatos_auditoria = Counter()
lote_civil = defaultdict(Counter)
origem = {"pergunta": 25092, "encontrada": NV}
fim_normal = False
interrupcao = 0


def competencia(c, dia):
    if dia is None:
        return "sem_dia"

    fim = janelas.periodo_apuracao_atual(
        dia, janelas.corte_da_empresa(c.empresa)
    )[1]

    if fim.year == ANO and fim.month in MESES:
        return fim.strftime("%Y-%m")
    return "fora"


def registrar(classe, c, dia, registro, did, pids,
              avisos=0, excedentes=0):
    mes = competencia(c, dia)
    m = metricas[(mes, classe)]
    novo = registro not in m["registros"]

    colaboradores[c.pk] = c
    m["registros"].add(registro)
    m["perguntas"].update(pids)
    m["disputas"].add(did)
    m["colabs"].add(c.pk)

    if dia is not None:
        m["dias"].add((c.pk, dia))

    if novo:
        m["avisos_projetados"] += avisos
        m["excedentes_projetados"] += excedentes


def composta(p):
    return CM.DecisaoPergunta.composta(p)


def dia_da(p):
    return J._dia_de_turno_da_pergunta(p)


def estado_aplicacao(d, p):
    return M.estado_aplicacao_pergunta(d, p) or {}


def principais_admitidas(vivas):
    # Guardas reais anteriores ao carimbo da validacao.
    # app/chamados/services/validacao.py:781-819
    exigir(
        V, "_resposta_de_hora", "_e_aceite_de_folga",
        "entrega_que_barra_a_validacao",
    )
    exigir(M, "espera_declarado_x_gravado")
    exigir(J, "motivo_implausivel_validacao")

    admitidas = []

    for p in vivas:
        if p.encerrada_no_desligamento():
            continue
        if composta(p).validada_em is not None:
            continue
        if V._resposta_de_hora(p):
            if M.espera_declarado_x_gravado(p):
                continue
        if J.motivo_implausivel_validacao(p):
            continue
        if V._e_aceite_de_folga(p):
            universo["aceite_folga_porta_propria"] += 1
            continue
        if V.entrega_que_barra_a_validacao(p):
            continue

        admitidas.append(p)

    return admitidas


def cartao_alcancavel(d, perguntas):
    # Mesmo seletor da porta inline.
    # app/chamados/services/fio.py:161-183
    # app/chamados/views_cobrar.py:169-177
    donos = {}

    if d.chamado_id:
        donos[d.chamado_id] = d.chamado.colaborador_id

    for p in perguntas:
        if p.chamado_destino_id:
            donos[p.chamado_destino_id] = (
                p.chamado_destino.colaborador_id
            )

    eleitas = F.disputas_do_chamado_em_lote(list(donos))

    return any(
        eleita.pk == d.pk
        and donos[chid] == d.colaborador_id
        for chid, eleita in eleitas.items()
    )


def medir_b1(d, vivas, admitidas, estados, cartao):
    # Funcao real, sem fornecer ts/tipo.
    # Assim chama _validar_o_par (validacao.py:674).
    exigir(M, "par_do_intervalo")
    ids_vivas = {p.pk for p in vivas}
    ids_admitidas = {p.pk for p in admitidas}
    pares = set()

    for p in vivas:
        q, slot, impede = M.par_do_intervalo(d, p)

        if q is None or slot is None or q.pk not in ids_vivas:
            continue

        par = tuple(sorted((p.pk, q.pk)))
        pares.add(par)
        dia = dia_da(p)

        registrar(
            "B1_par_admitido", d.colaborador,
            dia, par, d.pk, par,
        )

        pares_por_dia[
            (competencia(d.colaborador, dia),
             d.colaborador_id, dia)
        ].add(par)

        if cartao:
            registrar(
                "B1_par_com_cartao", d.colaborador,
                dia, par, d.pk, par,
            )

        if (
            p.pk in ids_admitidas
            and estados.get(p.pk) == "aplicavel"
        ):
            registrar(
                "B1_par_testemunha_favoravel",
                d.colaborador, dia, par, d.pk, par,
            )

    return pares


def causa_catalogo(detalhe, estado):
    # app/chamados/catalogo/recusa.py:95-106
    codigo = R.traduzir_recusa(detalhe)[0]
    return codigo if codigo != "OUTRO" else estado


def recusa_atual(d, p):
    """
    -> (causa, nivel).

    guarda: recusa identificada antes da escrita.
    previsao: testemunha real de aplicacao.
    terminal_possivel: pode sair da fila no primeiro ato.
    incerta: falta testemunha suficiente em leitura.
    """
    exigir(
        M, "_k6_que_barra", "_data_em_disputa",
        "espera_na_escrita", "estado_aplicacao_pergunta",
    )

    # Ordem da unidade real.
    # app/chamados/services/materializacao.py:2148-2186
    k6 = M._k6_que_barra(d.colaborador, (p,))
    if k6:
        return k6[0], "guarda"

    if M._data_em_disputa(p):
        return "DATA_EM_DISPUTA", "guarda"

    if M.espera_na_escrita(d, p):
        return "espera_declarado_x_gravado", "guarda"

    # Guarda de anuencia comum aos tres ramos.
    # app/chamados/services/materializacao.py:1475-1502
    if p.tipo_resposta in ("hora", "data_hora", "escolha"):
        if not J.pergunta_respondida(composta(p)):
            return "sem_anuencia", "guarda"

    if p.tipo_resposta == "data_hora":
        exigir(
            M, "instante_da_resposta_data_hora",
            "_recusa_ancora_do_slot", "_dia_do_plantio",
        )

        # app/chamados/services/materializacao.py:1804-1813
        ts = M.instante_da_resposta_data_hora(p, [])
        if ts is None:
            return "data_hora_invalida", "guarda"

        recusa = M._recusa_ancora_do_slot(
            p, M._dia_do_plantio(p, ts), ts
        )
        if recusa:
            return "ancora_recusada", "guarda"

        # O reuso do chokepoint antecede F6.
        # app/ponto/registro_batida.py:184-212
        if janelas.competencia_fechada(d.colaborador, ts):
            return "COMPETENCIA_APROVADA", "previsao"

        return "data_hora_desfecho_incerto", "incerta"

    if p.tipo_resposta != "hora":
        # app/chamados/services/materializacao.py:1871-1891
        return "fora_da_testemunha_hora", "incerta"

    # O plantio de uma irma ja validada exige que a outra
    # metade tambem esteja validada.
    # app/chamados/services/materializacao.py:1957-1967
    par_real = M.par_do_intervalo

    def par_validado(*args, **kwargs):
        kwargs["irma_validada"] = True
        return par_real(*args, **kwargs)

    with patch.object(M, "par_do_intervalo", par_validado):
        leitura = estado_aplicacao(d, p)

    estado = leitura.get("estado")
    detalhe = leitura.get("detalhe", "")

    if estado == "bloqueada_paridade":
        # Absolvicao por identidade pode retirar a dona
        # da proxima passagem.
        # app/chamados/services/materializacao.py:1661-1686
        exigir(J, "fato_do_marco_no_espelho")

        if J.fato_do_marco_no_espelho(p) is True:
            return "PARIDADE", "terminal_possivel"

        return causa_catalogo(detalhe, estado), "previsao"

    if estado in (
        "bloqueada_data",
        "bloqueada_competencia",
        "bloqueada_competencia_entregue",
        "bloqueada_sem_dia_do_fato",
        "invalida",
        "espera_declarado_x_gravado",
    ):
        return causa_catalogo(detalhe, estado), "previsao"

    if estado in ("aplicavel", "ja_satisfeita"):
        return estado, "favoravel"

    return "desfecho_incerto", "incerta"


def medir_b2(d, admitidas, estados, pares, cartao):
    if not cartao or len(admitidas) < 2:
        return

    # Universo real do materializador, incluindo legado.
    # app/chamados/services/materializacao.py:2401-2409
    exigir(M, "perguntas_prontas_da_disputa")

    universo["B2_disputas_com_multiplas_admitidas"] += 1

    k = len(admitidas)
    favoraveis = sum(
        estados.get(p.pk) in (
            "aplicavel", "ja_satisfeita", "carimbada"
        )
        for p in admitidas
    )

    participantes_par = {
        pid for par in pares for pid in par
    }
    k_sem_par = sum(
        p.pk not in participantes_par for p in admitidas
    )

    recusadas = []

    for p in M.perguntas_prontas_da_disputa(d):
        # Reconferencia feita pelo laco real.
        # app/chamados/services/materializacao.py:2515-2521
        if p.materializada_em is not None:
            continue
        if composta(p).validada_em is None:
            continue

        causa, nivel = recusa_atual(d, p)
        dia = dia_da(p)

        if nivel in ("incerta", "terminal_possivel"):
            registrar(
                "B2_" + nivel,
                d.colaborador, dia, p.pk, d.pk, (p.pk,),
            )
            continue

        if nivel == "favoravel":
            continue

        recusadas.append((p, causa, nivel))

        # Uma passagem por principal, na mesma foto.
        # app/chamados/services/validacao.py:878-879
        # app/chamados/services/materializacao.py:2493-2521
        registrar(
            "B2_" + nivel,
            d.colaborador, dia, p.pk, d.pk, (p.pk,),
            avisos=k, excedentes=k-1,
        )
        registrar(
            "B2_causa_" + nivel + "_" + causa,
            d.colaborador, dia, p.pk, d.pk, (p.pk,),
            avisos=k, excedentes=k-1,
        )

        donas_b2[p.pk] = (
            p.pk, d.pk, d.colaborador_id,
            dia.isoformat() if dia else None,
            competencia(d.colaborador, dia),
            causa, nivel, k, k-1,
            favoraveis, k_sem_par,
        )

    # Causas diferentes na mesma disputa.
    # Causa OUTRO sem discriminacao adicional nao prova
    # identidade entre motivos tecnicos.
    causas = {causa for _, causa, _ in recusadas}
    causas_guardas = {
        causa for _, causa, nivel in recusadas
        if nivel == "guarda"
    }

    if len(causas) >= 2:
        for p, _, _ in recusadas:
            registrar(
                "B2_disputa_causas_distintas",
                d.colaborador, dia_da(p), d.pk,
                d.pk, (p.pk,),
            )

    if len(causas_guardas) >= 2:
        for p, _, nivel in recusadas:
            if nivel == "guarda":
                registrar(
                    "B2_disputa_guardas_distintas",
                    d.colaborador, dia_da(p), d.pk,
                    d.pk, (p.pk,),
                )


def medir_disputa(d):
    exigir(CM.DecisaoPergunta, "composta")
    exigir(J, "pergunta_viva", "pergunta_respondida")
    exigir(F, "disputas_do_chamado_em_lote")

    perguntas = list(
        d.perguntas.select_related(
            "disputa__colaborador__empresa",
            "celula", "chamado_destino",
        ).prefetch_related("decisoes").order_by("pk")
    )

    universo["perguntas_em_disputas_abertas"] += len(perguntas)

    # C6 e L-130, a selecao atual da porta inline.
    # app/chamados/views_cobrar.py:177-181
    vivas = [
        p for p in perguntas
        if J.pergunta_respondida(composta(p))
        and J.pergunta_viva(p)
    ]

    universo["vivas_respondidas"] += len(vivas)
    if len(vivas) < 2:
        return

    cartao = cartao_alcancavel(d, perguntas)
    if not cartao:
        universo["multiplas_sem_cartao_eleito"] += 1

    admitidas = principais_admitidas(vivas)
    estados = {
        p.pk: estado_aplicacao(d, p).get("estado")
        for p in admitidas
    }

    pares = etapa(
        d.colaborador_id, "B1",
        medir_b1, d, vivas, admitidas, estados, cartao,
    )

    if pares is not None:
        etapa(
            d.colaborador_id, "B2",
            medir_b2, d, admitidas, estados, pares, cartao,
        )


def medir_exposicao():
    # Le todas as irmas, inclusive de competencia anterior
    # ou sem dia forte. A disputa pode abranger varios dias.
    # app/chamados/services/validacao.py:915-920
    qs = CM.DisputaSupervisao.objects.filter(
        fechada_em__isnull=True,
    ).select_related(
        "colaborador__empresa", "chamado"
    ).order_by("pk")

    universo["disputas_abertas"] = qs.count()

    for d in qs.iterator(chunk_size=50):
        etapa(
            d.colaborador_id, "disputa",
            medir_disputa, d,
        )


# Escritores conferidos na copia.
# app/chamados/services/validacao.py:898-913,923-927
# app/chamados/services/validacao.py:573-577,606-611
# app/chamados/views_cobrar.py:419-421
RE_VALIDADA = re.compile(
    r"^Pergunta \S+ validada por .+ \(erros=\d+\)"
    r"(?:; hora implausivel confirmada: .*)?$",
    re.DOTALL,
)
RE_FOLGA = re.compile(
    r"^O199 colab=(\d+) dia=(\d{4}-\d{2}-\d{2}):"
)
RE_NAO_GRAVOU = re.compile(
    r"^HX-LOG-VALIDACAO colab=(\d+) "
    r"dia=(\d{4}-\d{2}-\d{2}|None):"
)
RE_LOTE = re.compile(
    r"^lote por .+: (\d+) perguntas pedidas, "
    r"(\d+) validadas, (\d+) recusadas$",
    re.DOTALL,
)

ACOES = {
    "val_perg_disp": RE_VALIDADA,
    "val_perg_folga": RE_FOLGA,
    "val_perg_folga_ja": RE_FOLGA,
    "val_perg_nao_gravou": RE_NAO_GRAVOU,
    "validou_lote_tela": RE_LOTE,
}


def medir_auditoria():
    atos = Counter()

    # Sem corte temporal do ato para atribuir competencia.
    # Um ato posterior pode decidir um fato anterior.
    qs = LogAuditoria.objects.filter(
        modelo="PerguntaDisputa",
        acao__in=ACOES,
    ).values_list(
        "acao", "objeto_id", "descricao", "criado_em",
    ).order_by("pk")

    for acao, pid, descricao, quando in qs.iterator(
        chunk_size=500
    ):
        match = ACOES[acao].match(descricao or "")

        if match is None:
            formatos_auditoria[acao + "_outro_formato"] += 1
            continue

        formatos_auditoria[acao + "_casou"] += 1

        if acao == "validou_lote_tela":
            # Somente mes civil do ato.
            # Este escritor nao grava as refs.
            mes = timezone.localtime(quando, TZ).strftime(
                "%Y-%m"
            )

            if mes in ("2026-10", "2026-11", "2026-12"):
                pedidas, validadas, recusadas = map(
                    int, match.groups()
                )
                lote_civil[mes]["cliques"] += 1
                lote_civil[mes]["pedidas_recibo"] += pedidas
                lote_civil[mes]["validadas_recibo"] += validadas
                lote_civil[mes]["recusadas_recibo"] += recusadas
            continue

        if not pid:
            formatos_auditoria[acao + "_sem_ref"] += 1
            continue

        cid_log = None
        dia_log = None

        if acao != "val_perg_disp":
            cid_log = int(match.group(1))
            texto_dia = match.group(2)
            if texto_dia != "None":
                dia_log = dt.date.fromisoformat(texto_dia)

        atos[(acao, pid, cid_log, dia_log)] += 1

    por_pid = defaultdict(list)
    for (acao, pid, cid_log, dia_log), n in atos.items():
        por_pid[pid].append((acao, cid_log, dia_log, n))

    ids = sorted(por_pid)

    for inicio in range(0, len(ids), 500):
        lote = ids[inicio:inicio + 500]

        perguntas = CM.PerguntaDisputa.objects.filter(
            pk__in=lote
        ).select_related("disputa__colaborador__empresa")

        encontradas = set()

        for p in perguntas:
            encontradas.add(p.pk)
            c = p.disputa.colaborador

            for acao, cid_log, dia_log, n in por_pid[p.pk]:
                if cid_log is not None and cid_log != c.pk:
                    formatos_auditoria[
                        acao + "_dono_divergente"
                    ] += n
                    continue

                dia = (
                    dia_da(p) if acao == "val_perg_disp"
                    else dia_log
                )
                mes = competencia(c, dia)

                m = auditoria[(mes, acao)]
                m["perguntas"].add(p.pk)
                m["colabs"].add(c.pk)
                m["disputas"].add(p.disputa_id)
                m["avisos_projetados"] += n  # linhas do log

                if dia is not None:
                    m["dias"].add((c.pk, dia))

        for pid in set(lote) - encontradas:
            for acao, _, _, n in por_pid[pid]:
                formatos_auditoria[
                    acao + "_sem_pergunta_atual"
                ] += n


def iso(instante):
    return instante.isoformat() if instante else None


def medir_origem():
    p 

[truncado em 20000 de 33816 caracteres]

_5704 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
