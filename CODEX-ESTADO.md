# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 09:00** · publicado em **19/12/2026 09:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 09:00 · sessao bf3ffcd51f63 · REGISTRO-LIMPO · censo · origem=Code

RESUMO: achado 4 | proximo: fatia 1 — preservar integralmente a cauda do BACKLOG | onde: bin/gerar_backlog.py:119

# DOSSIE — REGISTRO-LIMPO, item 4

Aval vigente: opção A de x_2. O BACKLOG governa as obras, a GRADE deriva pelo ID e o PENDENTES aponta a obra dona.

## 1. MAPA CURTO

| Contrato de x_1, seção 5 | Já existe | Falta |
|---|---|---|
| Quem chama | Geradores existentes e publicação pelo RELATO. `bin/gerar_backlog.py:140–148`, `bin/relato.sh:93–209` | Conciliação pelo ID antes da emissão. |
| Quem espera | Publicação administrativa com conferência privada da GRADE. `bin/relato.sh:114–143` | Conferência contra a fonte BACKLOG. |
| Falha ou limite | Recusa de JSON inválido, conferência de Markdown e manifesto do inventário. `bin/placar_grade.py:243–313,531–549`, `bin/gerar_inventario.py:531–563` | Recusar ID ambíguo, dona ausente e perda de cauda. |
| Medida | Contadores derivados do registro técnico. `app/core/juizes.py:1511–1517` | Conservação das obras, identidade dos estados e igualdade dos saldos. |
| Quem desliga | Sessão e retenção da emissão pelo publicador existente. `bin/relato.sh:175–209` | Estender a retenção às recusas da conciliação. |

### Quatro achados confirmados

1. **Perda de dados.** O gerador preserva a janela até `OBRAS:FIM`, descarta a cauda documental e verifica apenas a sobrevivência dos marcadores. Na cópia, há 166 linhas de cauda, entre elas `RECALCULO-APAGA-APROVACAO` e `PUBLICADOR-NUMA-PASSADA`. `bin/gerar_backlog.py:102–140`, `app/docs/BACKLOG.md:3297–3462,3346,3355`.
2. **Estado duplicado.** A conciliação registra 469 → 236 obras ativas, enquanto a GRADE da cópia apresenta 469. O anexo x_4 comprova que houve atualização posterior de registros individuais no vivo. Seu total ativo atual é [nao verificado]. `app/docs/BACKLOG.md:2366`, `app/docs/GRADE-MESTRA.md:23`.
3. **Saldo antigo.** O BACKLOG apresenta 278 sítios. O PENDENTES contém 242, diferença de 36. `app/docs/BACKLOG.md:2978`, `app/core/juizes.py:494–515,770–1200`.
4. **Contador defeituoso.** `sitios_por_pergunta.py` reconhece a atribuição inicial de PENDENTES, mas ignora as atribuições posteriores por subscrito de família, onde estão os 242 sítios. `bin/sitios_por_pergunta.py:59–83`, `app/core/juizes.py:387–407,494,770,1073`.

## 2. CENSO FECHADO

### 2.1. GRADE — estado, dona e destino

O registro individual possui `estado`, `estado_nota`, `tipo` e `obra_mae`. A tabela de rescaldo possui também `dono`. São campos distintos que precisam de tratamento explícito na derivação. `bin/placar_grade.py:39–51`, `app/docs/GRADE-MESTRA.json:1280–1334`.

**escritores:**

- Sessão, atualização manual da fonte JSON no marco. `app/docs/GRADE-MESTRA.md:6`.
- Projeção Markdown e placar, `bin/placar_grade.py:443–516,520–549,722–767`.
- Publicação da emissão raspada, `bin/relato.sh:93–143,225–261`.
- Derivação da espinha e inventário, `bin/gerar_inventario.py:442–491,698–732`.

**leitores:**

| Leitor | Dependência que quebra | Selo |
|---|---|---|
| `bin/placar_grade.py:107–134,243–313` | Vocabulário de estado, relação mãe/complemento, campos obrigatórios e duplicatas. | `bin/tests/test_grade_fonte_em_dados.py:146–171,608–642` |
| `bin/placar_grade.py:443–509` | Agrupamento, obsoletas, destino e rescaldo com dono. | `bin/tests/test_placar_grade.sh:6–21` |
| `bin/relato.sh:93–143` | Igualdade entre JSON, MD e tomada privada. | `bin/tests/test_grade_fonte_em_dados.py:289–385` |
| `bin/gerar_inventario.py:349–363,433–491` | Estado atual, estado anterior, prova e classificação da espinha. | `bin/tests/test_grade_fonte_em_dados.py:1105–1187` |
| `bin/relato.sh:169–209` | Identidade da emissão e retenção do inventário. | `bin/tests/test_grade_publicada.py:454,571,923,932` |
| `bin/placar_grade.py:390–442,722–745` | Recibo e vínculo dos dados com a emissão. | `bin/tests/test_grade_publicada.py:437–568` |

**Decisão.** A sessão escreve situação, dona e destino no BACKLOG. A GRADE conserva seus dados próprios de planejamento, suas nove casas e as fotografias históricas datadas. O estado corrente e os destinos passam pelo mesmo resolvedor de IDs. `bin/placar_grade.py:31–51,499–509`, `bin/gerar_inventario.py:376–403,442–448`.

### 2.2. BACKLOG — janela preservada e cauda

**escritores:**

- Sessão, obras declaradas e ordem viva. `CLAUDE.md:272`, `app/docs/BACKLOG.md:8–9,1364`.
- `bin/backlog_estado.py:25–70`, escrita da célula de estado.
- `bin/gerar_backlog.py:63–140`, regeneração dos sítios e reposição da janela.
- `bin/gerar_backlog_topo.py:11–42`, escrita da projeção de topo.
- `bin/relato.sh:239–261`, publicação dos documentos.

**leitores:**

| Leitor | Dependência que quebra | Selo |
|---|---|---|
| `bin/hook_stop_fila1.py:247–310,381–435` | Marcadores, primeira célula, estado na coluna 3 e ordem física. | `bin/tests/test_hook_le_o_marcador.sh:49`, `bin/tests/test_hook_nao_cobra_congelado.sh:117`, `bin/tests/test_hook_estado_e_a_coluna.sh:80` |
| `bin/handoff_sessao.sh:58–85,300–327` | Fotografia da fila e retorno do juiz do Stop. | `bin/tests/test_handoff_sessao.sh:211–216` |
| `bin/disjuntor.py:3280–3291,3954–3956,4035–4037` | Identidade da obra e raias. | `bin/tests/test_raias_viva.sh:63–85` |
| `bin/rc_sem_colher.py:679–725,828–870,894` | Ordem das raias, dependência e obra seguinte. | `bin/tests/test_rc_sem_colher.sh:411–438` |
| `bin/rito.py:16,87`, `bin/colher_rc.py:16` | Consumo da colheita e rito. | `bin/tests/test_rc_sem_colher.sh:411–438` |
| `bin/interrompidas_estado.py:85–135`, `bin/gerar_estado.py:214–218` | Obra interrompida, interruptora, data e retorno. | `bin/tests/test_interrompidas_estado.sh:14` |
| `bin/gerar_backlog_topo.py:11–42` | Intervalo OBRAS e IDs numéricos O. | Ampliar selo existente `bin/tests/test_prompt_virou_item.sh:14–49`. |
| `bin/gerar_inventario.py:376–403,451–491` | ID literal e localização da prova. | `bin/tests/test_grade_fonte_em_dados.py:732–735,982–993` |
| `bin/fabricante_alvo.py:238–284` | Posição das colunas e portão. | `bin/tests/test_fabricante_backlog.sh:53–54`, `bin/tests/test_fabricante_le_a_ordem.sh:4–12` |
| `bin/nome_no_texto.py:29–37`, `bin/relato.sh:239–261` | Publicação raspada do documento integral. | `bin/tests/test_publicacao_sem_nome.sh:19` |
| `app/chamados/tests/e4b_c4_verificar.py:208–215` | Busca da linha da obra. | O próprio verificador. |

**Quebra adicional provada.** `backlog_estado.py` escolhe a primeira linha com o ID e testa a repetição do texto dessa linha. Duas linhas diferentes com o mesmo ID passam por essa guarda. `bin/backlog_estado.py:35–44`.

A perda da cauda e a invisibilidade para o Stop são defeitos distintos. Preservar a cauda resolve o primeiro. A incorporação das obras à janela autorizada exige conciliação de identidade, estado e ordem. `app/docs/BACKLOG.md:1255`, `bin/hook_stop_fila1.py:273–310`.

### 2.3. PENDENTES — dona da obra e chave da baixa

**escritores:**

- Declaração `_p` e famílias de PENDENTES. `app/core/juizes.py:382–387,494–515,770,1073`.
- Declaração de baixa pela fatia, com família, arquivo e impressão. `app/core/registro_baixa.py:10–19,27–41`.
- Aplicação da baixa pelo integrador antes da suíte, com reversão da cópia. `app/core/integrador_lote.py:324–340,410–480`.

**leitores:**

| Leitor | Dependência | Selo |
|---|---|---|
| `app/core/juizes.py:1396–1405,1511–1517` | Apelidos das famílias e comprimento das listas. | `app/core/tests/test_contract_juiz_tela.py:56–90` |
| `bin/gerar_backlog.py:63–100` | Projeção de cada sítio, portão e total. | Ampliar `bin/tests/test_prompt_virou_item.sh:35–49`. |
| `bin/sitios_por_pergunta.py:42–98` | Forma da declaração e agrupamento. | Fatia 3. |
| `bin/censo_registro.py:34–71`, `bin/fabricante_alvo.py:287–322` | Censo e seleção dos sítios. | `bin/tests/test_fabricante_backlog.sh:19–50` |
| `bin/gerar_mapa_juizes.py:23,54–69` | Registro por família. | `bin/tests/test_mapa_juizes.sh:1–29` |
| `app/core/management/commands/gerar_diagrama.py:341–347,627–650,751–775` | Cobertura, apelidos e associação dos selos. | `app/core/tests/test_selo_diagrama_do_codigo.py:167–185,261–297` |
| `app/core/contratos_estruturais.py:167,227,252,268,360,382,451` | Allowlist e situação estrutural. | `app/core/tests/test_selo_contratos_estruturais.py:81–108` |
| `app/core/placar_registro.py:17`, `bin/placar_code.sh:394,502–504` | Contadores técnicos. | `app/core/tests/test_placar_registro_ausencia.py:10–13` |
| `app/api/views_mensageria.py:1451–1475`, `mensageria/nucleo/core_client.py:211–213`, `mensageria/nucleo/ferramentas.py:1695–1726` | Total por família e zona. | `app/api/tests/test_api_mensageria_registros_pendentes.py:29–33` |
| `bin/mao_unica.py:84–154,199–221` | Gramática AST de `juizes.py` e localização das autoridades. | `bin/tests/test_mao_unica.sh:1` |
| `app/core/registro_baixa.py:44–104` | Remoção integral da declaração. Hoje a busca ignora a família. | `app/core/tests/test_selo_baixa_diferida.py:50–79,143–165` |

O acréscimo da referência `obra_dona` deve conservar as cinco informações técnicas existentes, a ordem das entradas e a forma dos apelidos. A remoção usa a chave completa `(familia, arquivo, impressao)`. `app/core/juizes.py:382–383,1396–1405`, `app/core/registro_baixa.py:44–104`.

**Selos das famílias que precisam continuar verdes:**

- `app/core/tests/test_contract_juiz_tela.py:36–90`, `app/core/tests/test_contract_portas.py:19–27`.
- `app/ponto/tests/test_contract_juiz_feriado.py:90–100`, `test_contract_juiz_ausencia.py:106–128`, `test_contract_juiz_fechamento.py:142–166`, `test_contract_juiz_celula.py:97–110`, `test_contract_juiz_batida.py:474–480`, `test_contract_juiz_turno.py:80–82`, todos no mesmo diretório.
- `app/chamados/tests/test_contract_juiz_chamado.py:79–94`, `app/escala/tests/test_contract_juiz_escala.py:321–331`.
- `app/core/tests/test_selo_baixa_diferida.py:100–129,194–202`, `bin/tests/test_baixa_diferida_host.sh:56–66`.

**Os 24 smokes consumidores de PENDENTES['portas']**, sob o prefixo `test_smoke_clique_`, são:

| Diretório | Arquivo e linha |
|---|---|
| `app/pautas/tests/` | `pauta_escrever.py:198`, `pauta_cancelar.py:172`, `pauta_feita.py:185` |
| `app/escala/tests/` | `wizard_preview.py:236`, `folga_calendario.py:444` |
| `app/chamados/tests/` | `regularizacao_criar.py:137`, `regularizacao_add_item.py:151`, `regularizacao_del_item.py:148` |
| `app/ponto/tests/` | `tipo_ausencia.py:171` |
| `app/core/tests/` | `console_sininho.py:143`, `comunicado_criar.py:130`, `quadro_setores_api.py:201`, `ficha_usuario_acao.py:191`, `comunicado_encerrar.py:134`, `feriado_form.py:154`, `grupo_salvar.py:165`, `ia_perguntar.py:159`, `excluir_feriado.py:145`, `grupo_criar.py:146`, `comunicado_confirmar.py:164`, `criar_usuario_ad.py:163`, `vincular_setor_usuario.py:139`, `ficha_setor_acao.py:189`, `criar_setor_ad.py:151` |

A instalação efetiva dos serviços e a execução desses consumidores em produção permanecem [nao verificado].

### 2.4. Contagem de `sitios_por_pergunta.py`

**escritores:**

- Autoridade do universo, `app/core/juizes.py:387,494–515,770–1200`.
- Agrupamento e emissão do ranking, `bin/sitios_por_pergunta.py:30–109`.

**leitores:**

- `bin/placar_code.sh:362–363`, linha `sitios_por_pergunta`.
- Censo da O31, `app/docs/BACKLOG.md:1489`.
- Selo existente a ampliar, `bin/tests/test_esmeril_familias.sh:13–20`.

A correção mínima é utilizar o PENDENTES efetivo, como já faz `gerar_backlog.py:22,76–83`. `core/juizes.py` contém as declarações e o contador correspondente, sem importações de Django. `app/core/juizes.py:382–387,1511–1517`.

## 3. FATIAS — ORDEM E POUSOS

Classificação de mão abaixo é deduzida dos caminhos propostos. O julgamento definitivo da árvore de cada pouso segue `bin/mao_unica.py:233–291`. A lista fechada inclui também os selos que nomeiam seus integrantes, no HEAD ou na candidata. `bin/codex_pergunta.sh:338–359`.

### Fatia 1 — Preservar a cauda

- **ARQUIVOS:** `bin/gerar_backlog.py`, `bin/tests/test_prompt_virou_item.sh`.
- **Mão:** dupla, instrumento. Lista fechada: não. `bin/mao_unica.py:233–291`, `bin/codex_pergunta.sh:345–358`.
- **RED:** regenerar uma fixture com obra após a última tabela de sítios. A obra desaparece pela implementação atual. `bin/gerar_backlog.py:119–140`.
- **3 mutantes:** voltar ao recorte antigo, duplicar a cauda na segunda geração, eliminar uma linha intermediária da cauda.
- **Reversão:** volta o risco de perda documental na regeneração. `bin/gerar_backlog.py:119–140`.

### Fatia 2 — Escritor de estado recusa ID ambíguo

- **ARQUIVOS:** `bin/backlog_estado.py`, `bin/tests/test_hook_stop_borda.sh`.
- **Mão:** única, instrumento. Lista fechada: sim, por intermédio do selo que nomeia `hook_stop_fila1.py`. `bin/tests/test_hook_stop_borda.sh:651`, `bin/codex_pergunta.sh:348–358`.
- **RED:** duas linhas diferentes com o mesmo ID; nenhuma pode ser escrita. Hoje a primeira é escolhida. `bin/backlog_estado.py:35–44`.
- **3 mutantes:** escolher primeira, escolher última, aceitar correspondência por prefixo.
- **Reversão:** volta a possibilidade de alterar a obra errada.

### Fatia 3 — Contador por pergunta lê o registro inteiro

- **ARQUIVOS:** `bin/sitios_por_pergunta.py`, `bin/tests/test_esmeril_familias.sh`.
- **Mão:** dupla, instrumento. Lista fechada: não. `bin/codex_pergunta.sh:345–358`.
- **RED:** fixture com declaração inicial vazia e famílias acrescentadas contendo perguntas. Hoje retorna zero. `bin/sitios_por_pergunta.py:59–92`.
- **3 mutantes:** ignorar atribuição por família, descartar pergunta declarada por constante, deduplicar sítios distintos que compartilham pergunta.
- **Reversão:** volta o contador incompleto publicado pelo PLACAR. `bin/placar_code.sh:362–363`.

### Fatia 4 — Baixa pela chave completa

- **ARQUIVOS:** `app/core/registro_baixa.py`, `app/core/integrador_lote.py`, `app/core/tests/test_selo_baixa_diferida.py`.
- **Mão:** dupla pelos caminhos propostos, produto. Lista fechada: não. `bin/mao_unica.py:233–251`, `bin/codex_pergunta.sh:345–358`.
- **RED:** dois sítios com arquivo e impressão idênticos em famílias diferentes. Baixar um deve remover exclusivamente o da família solicitada. Hoje a família é ignorada na busca. `app/core/registro_baixa.py:44–104`.
- **3 mutantes:** ignorar família, casar substring de impressão, escolher arbitrariamente uma chave completa duplicada.
- **Reversão:** volta a busca incompleta da baixa.
- **Pouso:** preservar o resultado explícito de baixa já aplicada e a reversão em caso de falha. Conferir também os caminhos de recópia de `app/core/integrador_lote.py:627–696,795–805`.

### Fatia 5 — PENDENTES aponta a dona

- **ARQUIVOS:** `app/core/juizes.py`, `app/core/tests/test_contract_juiz_tela.py`, `app/core/tests/test_selo_baixa_diferida.py`.
- **Mão:** dupla, produto. Lista fechada: não, condicionada à árvore final. `bin/mao_unica.py:84–154,233–251`.
- **RED:** cada sítio deve possuir referência explícita à obra comprovada ou indicação de titularidade inconclusiva. Hoje `_p` oferece apenas cinco campos. `app/core/juizes.py:382–383`.
- **3 mutantes:** retirar a referência, atribuir O31 aos sítios de feriado por conveniência, retirar sítio sem dona da contagem.
- **Reversão:** retira as referências explícitas, mantendo as declarações técnicas anteriores mediante reversão do marco.

### Fatia 6 — Conciliação da fonte e derivação da GRADE

- **ARQUIVOS:** `bin/placar_grade.py`, `bin/gerar_inventario.py`, `bin/tests/test_grade_fonte_em_dados.py`, `app/docs/BACKLOG.md`, `app/docs/GRADE-MESTRA.json`, `app/docs/GRADE-MESTRA.md`.
- **Mão:** dupla, instrumento com documentação do marco. Lista fechada: não. `bin/codex_pergunta.sh:345–358`, `app/docs/LEIS.md:133–134`.
- **RED:** fonte registra saída de uma obra, GRADE ainda a classifica como ativa. O caso concreto existe em `app/docs/BACKLOG.md:817` e `app/docs/GRADE-MESTRA.json:3`.
- **3 mutantes:** conservar estado antigo do JSON, aceitar o primeiro ID ambíguo, descartar obra arquivada sem destino e prova.
- **Reversão:** restaura a emissão anterior da GRADE e sua fonte de situação histórica.
- **Implementação:** reaproveitar o índice e a resolução existentes de `bin/gerar_inventario.py:376–403` pelo leitor compartilhado, evitando dependência circular. Normalizar somente registros com evidência suficiente. A conciliação das ambiguidades e da cauda viva é pré-requisito da emissão integral.

### Fatia 7 — Publicação conciliada

- **ARQUIVOS:** `bin/gerar_backlog.py`, `bin/relato.sh`, `bin/tests/test_prompt_virou_item.sh`, `bin/tests/test_grade_publicada.py`.
- **Mão:** dupla, instrumento. Lista fechada: não para esses caminhos e selos atuais. `bin/codex_pergunta.sh:345–358`.
- **RED:** fonte alterada entre a conferência da GRADE e a publicação do BACKLOG, ou sítio apontando para dona inexistente. Hoje a publicação usa leituras distintas e o gerador desconhece dona. `bin/relato.sh:93–114,239–240`, `bin/gerar_backlog.py:84–92`.
- **3 mutantes:** publicar apesar da recusa, reler BACKLOG diferente da tomada conferida, omitir sítio órfão para fazer o saldo fechar.
- **Reversão:** restaura o publicador anterior. O vínculo técnico e a fonte das obras permanecem protegidos pelas fatias antecedentes. [nao verificado]

A ordem acima é de dependência interna da REGISTRO-LIMPO. Cada instrumento tem pouso próprio, sujeito à ordem viva e à moratória vigente. A situação atual dos pousos que encerram a moratória é [nao verificado]. `app/docs/LEIS.md:133–134`, `app/docs/PROMPTS.md:3870`.

## 4. Os 242 sítios e suas donas

| Família | Saldo na cópia | Dona comprovada |
|---|---:|---|
| tela | 108 | **O31**, ESTEIRA-RETA-FINAL. `app/core/juizes.py:770–1071`, `app/docs/BACKLOG.md:1489` |
| portas | 123 | **O31**, ESTEIRA-RETA-FINAL. `app/core/juizes.py:1073–1200`, `app/docs/BACKLOG.md:1489` |
| feriado/prazo | 11 | Origem histórica **S6-JUIZ-FERIADO**. Dona atual no BACKLOG [nao verificado]. `app/core/juizes.py:494–515`, `app/docs/TICKETS.md:955,970` |
| **Total** | **242** | **231 com dona comprovada, 11 inconclusivos.** `app/core/juizes.py:494–1200` |

A O31 também recebe expressamente o tratamento por pergunta e o respectivo contador. `app/docs/CORTES.md:394`, `app/docs/BACKLOG.md:1489`.

**Lista integral dos 11 sem dona atual comprovada:**

| Pergunta | Sítios | Local |
|---|---:|---|
| F2 — feriado e trabalho | 1 | `app/core/juizes.py:495` |
| F3 — dobra ou simples | 5 | `app/core/juizes.py:505–509` |
| F5 — competência | 3 | `app/core/juizes.py:510–512` |
| F7 — prazo de justificativa | 1 | `app/core/juizes.py:513` |
| F9 — dia útil | 1 | `app/core/juizes.py:514` |

S6-JUIZ-FERIADO está registrado como feito na história do esmeril. A cura S6-INTERMITENTE-FERIADO-CURA-A possui mandato específico e prova de baixa de outro sítio. Essas referências são insuficientes para atribuir os 11 restantes a uma dona atual. `app/docs/TICKETS.md:970,1331`, `app/core/juizes.py:501–504`.

Saída prevista da conciliação: `DONA_AUSENTE`, com família, arquivo, impressão e referência histórica. Os 11 continuam compondo o saldo. `app/core/juizes.py:1511–1517`.

## 5. Identidade, aliases e recusas

### IDs repetidos no BACKLOG vivo

Localizadores do anexo x_4, referentes ao BACKLOG vivo.

| ID | Linhas no vivo | Decisão |
|---|---|---|
| AUSENCIA-EFEITO-PELO-ESTADO | 857, 872 | `ID_AMBIGUO` |
| UI-RESCISAO-V2 | 1524, 2943 | `ID_AMBIGUO` |
| VERIFICADOR-EM-FABLE | 2071, 2589 | `ID_AMBIGUO` |
| RAIZ-DA-DISPUTA-REAGE-A-REGEN | 2142, 2906 | `ID_AMBIGUO` |
| PAR-PELO-TURNO | 2174, 3354–3359 | `ID_AMBIGUO`, com identificação das fatias |
| BUG-PLANTIO-NOTURNO-MAIS-1 | 2290, 2734 | `ID_AMBIGUO` |
| TELA-DIZ-O-QUE-O-SERVIDOR-DISSE | 2319, 2638 | `ID_AMBIGUO` |
| DECLARADO-X-GRAVADO | 2622, 2928 | `ID_AMBIGUO` |

A cópia contém ainda O81 em duas linhas. Sua situação após x_4 é [nao verificado]. `app/docs/BACKLOG.md:1338,1579`.

As três ambiguidades que atingem diretamente a GRADE da cópia são DECLARADO-X-GRAVADO, VERIFICADOR-EM-FABLE e BUG-PLANTIO-NOTURNO-MAIS-1. `app/docs/GRADE-MESTRA.json:232,378,570`, `app/docs/BACKLOG.md:2612,2914,2062,2579,2280,2724`.

Em particular, as seis linhas adicion

[truncado em 20000 de 28047 caracteres]

## 19/12 09:00 · sessao 11f67ee828e6 · - · - · origem=Ronald (tmux)

RESUMO: achado 1 | proximo: encaminhar herança à INTERVALO-PRE-ASSINALADO-CONTRATO e isolar os testes de SUPRIME | onde: app/ponto/motor_calculo_v2.py:3068

### 1. Origem da hora a mais

O motor 12x36 condiciona o desconto da pausa à duração bruta superior a 360 minutos.

| Operação | Resultado | Referência |
|---|---:|---|
| Duração entre 07:00 e 13:00 | 360 min | `app/ponto/motor_calculo_v2.py:3058` |
| Condição `_liq > 360` | Falsa | `app/ponto/motor_calculo_v2.py:3068` |
| Desconto da pausa de 60 min | Ramo ignorado | `app/ponto/motor_calculo_v2.py:3082` |
| Minutos trabalhados | 360 min | `app/ponto/motor_calculo_v2.py:3093` |
| Horas publicadas | 6,00 h | `app/ponto/services/fechamento.py:1250` |

A hora adicional nasce da **pausa gozada sem desconto**. A indenização é zero, conforme a linha diária do anexo `x_1_diagnostico.txt:3`. A lavratura divide os minutos recebidos por 60 e publica a mesma rubrica (`app/ponto/services/dia_pago.py:202`, `:210`).

### 2. Quanto vale o dia pela regra

**5 horas.**

- CLT art. 71, §2 e L-032 determinam a exclusão do intervalo gozado. A conta é 240 + 60 = 300 minutos (`app/ponto/tests/test_o280_bateria_da_lei.py:2061`, `app/docs/LEIS.md:82`).
- L-031 e complemento determinam a indenização do suprimido. Cadastro de 60 minutos, gozo de 60 minutos, supressão de zero (`app/docs/LEIS.md:79`, `:80`).
- L-092 e L-094 disciplinam o impacto sobre o gravado e a publicação do DIFF, com as alterações posteriores da L-113 (`app/docs/LEIS.md:127`, `:114`, `:160`).
- L-110 determina que o gabarito deriva da regra aplicada ao cadastro e às batidas (`app/docs/LEIS.md:138`).

As grandezas têm origens distintas:

| Campo | Valor | Referência |
|---|---:|---|
| Realizado da ata | 300 min | `app/ponto/tests/test_abono_le_catalogo.py:224` |
| Realizado exigível após SUPRIME | 0 min | `app/ponto/services/dia_pago.py:430–444` |
| Horas trabalhadas financeiras devidas pela regra | 5 h | `app/docs/LEIS.md:82` |
| Horas trabalhadas publicadas pelo motor | 6 h | `app/ponto/motor_calculo_v2.py:3068–3093` |

### 3. Main ou obra?

**HERANÇA da main**, por análise estática.

Já existe o teste F7c, marcado `expectedFailure`, documentando precisamente o defeito do 12x36 que paga a pausa gozada quando a duração bruta fica abaixo de seis horas (`app/ponto/tests/test_o280_bateria_da_lei.py:2086–2110`).

O diff fornecido altera a derivação dos campos da grade. O cálculo financeiro permanece nas operações de `app/ponto/services/fechamento.py:1247–1251` e `app/ponto/services/dia_pago.py:197–210`.

Execução comparativa da main [nao verificado]. A cópia está sem metadados Git.

### 4. Veredito e cura única

**HERANÇA. Dono ESTRUTURA, obra INTERVALO-PRE-ASSINALADO-CONTRATO** (`app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2903`).

Texto para a fila existente:

> 12x36, cadastro 07–19, pausa 11–12. Batidas 07 E / 11 S / 12 E / 13 S. Pela CLT 71 §2 e L-032, 360 − 60 = 300 minutos trabalhados, intra indenizada zero. O portão de `motor_calculo_v2.py:3068` mantém indevidamente 360 minutos. Caso da família F7c.

Na ABONO, a cura mínima é isolar SUPRIME com a mesma pausa cadastrada e saída às 14:00. A conta passa a ser 420 − 60 = 360 minutos, atravessando o portão existente (`app/ponto/motor_calculo_v2.py:3068–3083`).

Substituir as batidas nos dois testes: [nao verificado]

```python
# CLT art. 71 §2 e L-032: 420 - 60 = 360 min trabalhados.
self._bater(DIA, ((7, 0, 'E'), (11, 0, 'S'), (12, 0, 'E'), (14, 0, 'S')))
```

| Arquivo | Linha | Substituição |
|---|---:|---|
| `app/ponto/tests/test_abono_le_catalogo.py` | 220 | Batidas acima |
| | 224 | `(660, 360)` |
| | 229 | `self.assertEqual(fech.horas_trabalhadas, 6)` |
| | 233 | `(0, 0, 0, 6)` |
| `app/relatorios/tests/test_lavratura_parcial.py` | 143 | Batidas acima |
| | 148 | `('suprime', 660, 360)` |
| | 151 | `(0, 6)` |
| | 160 | `(0, 6, 6)` |

O gabarito original de 5 horas continua válido para as batidas originais pela L-032 (`app/docs/LEIS.md:82`). A execução dos testes com a nova fixture está [nao verificado].

Nenhum arquivo alterado.

**perguntas de lei: 0**

## 19/12 09:00 · sessao e8b64142138a · - · - · origem=Ronald (tmux)

**HERANÇA da main, dono ESTRUTURA / INTERVALO-PRE-ASSINALADO-CONTRATO.** O defeito já está documentado e pinado com `@unittest.expectedFailure` no caso F7c. `app/ponto/tests/test_o280_bateria_da_lei.py:2087–2110`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2903`.

- A jornada pela regra vale **5h**. Presença 360 min, intervalo gozado 60 min, trabalho 300 min, indenização zero. CLT 71 §2 citado em `app/ponto/tests/test_o280_bateria_da_lei.py:2056–2068`, L-031 e L-032 em `app/docs/LEIS.md:79–82`.
- O motor desconta a pausa somente sob `_liq > 360`, deixando 360 min neste caso. `app/ponto/motor_calculo_v2.py:3058–3093`.
- O realizado da ata é fato de relógio e desconta a pausa reconhecida. `app/ponto/turnos.py:693–700,739–754`. O fechamento guarda horas remuneráveis, enquanto realizado mensal tem cap diário. `app/ponto/models.py:447–450`.
- Para isolar SUPRIME, alterar a saída dos dois testes para 14h. A conta passa a 420−60=360 min, sem tocar no motor. Atualizar os valores esperados para 360 min na ata e 6h financeiras e de saldo. `app/ponto/tests/test_abono_le_catalogo.py:220–233`, `app/relatorios/tests/test_lavratura_parcial.py:143–160`. Execução da variante [nao verificado].

O contrato de intervalo já contempla o F7c e a trava de 360 minutos. `app/docs/RELATO.md:10394`.

`perguntas de lei: 0`

## 19/12 09:00 · sessao 5e4efebc45f0 · - · - · origem=Ronald (tmux)

**HERANÇA da main.** A 12x36 registra o envelope 07:00–13:00, totalizando 360 minutos. O desconto da pausa fica dentro de `if _liq > 360`, condição falsa neste caso. O motor grava 360 minutos em `minutos_trabalhados`, correspondentes a 6 horas. `app/ponto/motor_calculo_v2.py:3058-3093`.

Pela regra, o dia vale **300 minutos trabalhados (5 h)**. O intervalo cadastrado e gozado é de 60 minutos, superior ao piso de 15 minutos. A indenização é zero. `app/escala/models.py:6-18`, `app/ponto/turnos.py:482-530`, `app/docs/LEIS.md:80-82`.

O realizado da célula representa o fato das batidas. O fechamento representa a apuração financeira do motor, e a lavratura recebe separadamente os mapas da grade. `app/ponto/turnos.py:690-755`, `app/ponto/services/fechamento.py:1244-1251`, `app/ponto/services/dia_pago.py:196-210,316-322`.

O x_2 preserva a origem da rubrica financeira. A igualdade com a main decorre da leitura do diff fornecido. Execução independente da main [nao verificado].

Dono da herança sugerido é **INTERVALO-PRE-ASSINALADO-CONTRATO**, `app/docs/BACKLOG.md:2903`. Os testes da obra podem isolar SUPRIME com 07E–11S, 12E–14S. A regra passa a produzir `420−60=360` minutos, 6 horas trabalhadas, zero indenização, previsto zero e saldo positivo de 6 horas. `app/ponto/tests/test_abono_le_catalogo.py:217-233`, `app/relatorios/tests/test_lavratura_parcial.py:140-161`. Resultado dessa fixture ainda não executado [nao verificado].

## 19/12 09:00 · sessao 89a76e9067c1 · - · - · origem=Ronald (tmux)

**HERANÇA da main, dono ESTRUTURA.** A bateria preexistente já documenta precisamente esse defeito como `expectedFailure` F7c, com pausa gozada paga como trabalho no 12x36 curto. [app/ponto/tests/test_o280_bateria_da_lei.py:2086–2110]

O cálculo correto é 360 − 60 = 300 minutos, ou 5 horas, conforme o art. 71 §2 reproduzido na bateria. O motor condiciona indevidamente o desconto da pausa a `_liq > 360`, devolvendo 360 minutos. [app/ponto/tests/test_o280_bateria_da_lei.py:2055–2067; app/ponto/motor_calculo_v2.py:3058–3093]

A fila já contempla o F7c e a trava dos 360 minutos na obra INTERVALO-PRE-ASSINALADO-CONTRATO. [app/docs/RELATO.md:10394; app/docs/BACKLOG.md:2903]

O diff fornecido preserva o cálculo do motor. A execução independente na main permanece [nao verificado], pois a cópia não contém repositório Git.

Para isolar os testes de SUPRIME, trocar a última saída para 14h em ambos. A conta passa a ser `420 − 60 = 360 min = 6 h`. Ajustar os gabaritos correspondentes, preservando o zero de previsto e abono. [app/ponto/tests/test_abono_le_catalogo.py:220–233; app/relatorios/tests/test_lavratura_parcial.py:143–160]

perguntas de lei: 0

## 19/12 08:58 · sessao a78937e709d5 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: completar a pergunta do B1 e seguir a volta dos bloqueios | onde: app/ponto/juiz_batida.py:407

**A. Aval confere no seu escopo.**

- 26/09 adia a leitura financeira da marca até cadastro com trilha. 24/11 determina o desconto do cadastrado. `app/docs/PROMPTS.md:38,2901`.
- A invariante (c) vale para intervalo não batido. A pausa batida a menor segue o complemento posterior, independentemente da marca. `app/docs/PROMPTS.md:3700,3704`; `app/docs/LEIS.md:79-82`.
- A ausência de trilha está comprovada nos tipos medidos, com cobertura parcial. A afirmação universal está [nao verificado]. Não muda a decisão para o universo medido. `x_4_medida.txt:18-20,35-37,52-54`.
- A cópia antecede os registros de 19/12. O RELATO:6 daquele dia e o hash da f14 estão [nao verificado]. O aval consta literalmente em x₂, `CORTES.md:797`. A diferença de versão não muda a decisão.

**B. f14 faz parcialmente a opção A.**

- **Desconta e zera a indenização.** `_pausa_duracao` e `_valorar_duracao_b1`, inclusive com marca verdadeira. Até 240 minutos conserva a presença integral. `x_5_juiz_batida_f14.py.txt:255-272`.
- **Falta a pergunta.** `_concluir_intervalo` não a publica. O leitor legado também exclui duração de `perguntas`, e o detector exige marcos fixos. `x_5_juiz_batida_f14.py.txt:337-356`; `app/ponto/juiz_batida.py:407-419`; `app/ponto/management/commands/detectar_intervalo_ausente.py:57-63`.
- **Uma ponta preserva a valoração histórica** pelos ramos de `_valorar_pausa` e `_valoracao_intervalo_main`. Paridade integral executada [nao verificado]. `x_5_juiz_batida_f14.py.txt:294-322,759-782`.

Menor ajuste — publicar a falta no juiz existente e alimentar a emissão de pergunta pelo fato julgado, sem inventar horário. `app/docs/CORTES.md:767`; `app/chamados/services/disputa_emissao.py:921-950`.

**C. Lei viva.** O corte literal resolve a tensão entre L-031 e o adiamento da marca. A pergunta mais recente prevalece dentro do caso autorizado. `CLAUDE.md:193-212`; `app/docs/LEIS.md:79-83`; `app/docs/BACKLOG.md:2903`.

Ressalva de alcance — as CCTs PR000573 e PR000687 registram exigência de ACT. Sua incidência nas empresas medidas está [nao verificado]. Isso limita a generalização do aval. `app/docs/LEIS.md:697,759`.

**D. Precisa de medida nova.** X₄ fornece a exposição B1 duração/True:

| Competência | Colabs | Dias | Horas de delta literal |
|---|---:|---:|---:|
| 10/2026 | 133 | 1.567 | 1.567 |
| 11/2026 | 142 | 1.649 | 1.649 |
| 12/2026 | 137 | 1.430 | 1.430 |

`x_4_medida.txt:14,31,48`. Falta cruzar escala, colaborador, dia julgado e delta efetivo contra a main.

Usar `recalcular_fechamento_mes(somente_leitura=True)`, `insumos_do_calculador` e `vinculo_do_dia`. A lista segue para Pauta DP no ato do pouso. `app/ponto/management/commands/diff_calculador.py:126-169`; `app/ponto/calculador/alimentacao.py:322`; `app/escala/alimentacao.py:240`; `app/docs/CORTES.md:699`.

**perguntas de lei: 0** — no recorte deste aval. `CLAUDE.md:193-212`.

## 19/12 08:57 · sessao 1c3d63949e09 · - · - · origem=Ronald (tmux)

**Sonda estática para f14**. Captura a apuração real do fechamento em leitura, incluindo os créditos temporários que desaparecem em B1. B2 mede a sensibilidade da HE ao limite líquido pelos escritores reais, inclusive o Comercial. B3 compara minutos de HE100 noturna entre motor e oráculo, com o mesmo total de HE100 feriado. Execução [nao verificado].

Referências:

- Leitura sem lavratura e partição real: `app/ponto/services/fechamento.py:746,1222-1226,1383-1390,1453`.
- Insumos do oráculo, capturados da própria chamada do fechamento: `app/ponto/services/fechamento.py:1514-1526`.
- B1: `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124`.
- B2: `app/ponto/motor_calculo_v2.py:2057-2094,2153-2176,3722,3845`.
- B3: `app/ponto/calculador/alimentacao.py:149-155,355-367,449-451`, `app/ponto/calculador/regras.py:938-955`.
- Entrega é classificação pelo juiz existente, sem provar erro do exportado: `app/folha/export.py:668-699`.

```python
from collections import defaultdict
import logging
import sys
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from folha.export import competencia_entregue
from ponto.services import fechamento as f
from ponto.motor_calculo_v2 import MotorBase
from ponto.calculador import regras
from ponto.calculador.alimentacao import (
    insumos_do_calculador, rubricas_por_dia,
)

orig_r = MotorBase._reapurar_he_das_parcelas
orig_l = MotorBase._limite_com_suprimido
orig_p = regras.particionar_ft
EPS = 1e-7
logging.disable(logging.CRITICAL)


def soma(ps, campo):
    return sum(getattr(p, campo) for p in ps)


def he(ps):
    return soma(ps, 'minutos_extra_50') + soma(ps, 'minutos_extra_100')


with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )
    agora = timezone.now()

    for mes in (10, 11, 12):
        b1, b2, b3 = {}, {}, {}
        antes, depois = {}, {}
        rastros1, rastros2, empresas = {}, {}, {}
        contrafactual = False

        def reapurar(m, pagos, creditos, dia):
            r = orig_r(m, pagos, creditos, dia)
            if pagos and creditos and m._feriado_dobra_no_dia(dia):
                perdida = soma(creditos, 'minutos_extra_100_feriado')
                deficit = soma(creditos, 'minutos_intrajornada_indenizada')
                if perdida > EPS and deficit > EPS:
                    rastros1[id(pagos[0])] = (pagos[0], perdida)
            return r

        def limite(m, valor, ps, quando):
            if len(ps) == 1 and ps[0].saida is not None:
                p = ps[0]
                d = p.decisao_intervalo
                if d and not d['conservar_main'] and not d.get('composicao_aberta'):
                    dur = [
                        x for x in d['pausas']
                        if x['modo'] == 'duracao'
                        and x['estado'] == 'B1'
                        and x['desconto'] > EPS
                    ]
                    if (
                        len(dur) == 1 and d['deficit'] == 0
                        and valor is not None
                        and valor > dur[0]['nominal']
                        and m._previsto_do_dia(quando) == valor
                        and m._intervalo_descontado_no_dia(quando) == 0
                    ):
                        data_lida = quando.date() if hasattr(quando, 'date') else quando
                        rastros2[id(p)] = (p, data_lida)
                        if contrafactual:
                            valor -= dur[0]['nominal']
            return orig_l(m, valor, ps, quando)

        def particao(c, resultado, contexto, cache, **vigencia):
            ft = orig_p(c, resultado, contexto, cache, **vigencia)
            loc = sys._getframe(1).f_locals
            empresas[c.pk] = c.empresa_id
            grupos = defaultdict(list)
            for p in resultado.periodos:
                grupos[resultado.dia_da_jornada[id(p)]].append(p)

            for dia, ps in grupos.items():
                chave = (c.pk, dia)
                if any(
                    id(p) in rastros2 and rastros2[id(p)][1] == dia
                    for p in ps
                ):
                    (depois if contrafactual else antes)[chave] = he(ps)
                if not contrafactual:
                    perdido = sum(
                        rastros1[id(p)][1] for p in ps
                        if id(p) in rastros1
                    )
                    if perdido > EPS:
                        b1[chave] = perdido

            if contrafactual:
                return ft

            ins = insumos_do_calculador(
                c, resultado, loc['_data_ini'], loc['_data_fim'],
                celulas=loc['_cels_lote'],
            )
            rub = rubricas_por_dia(
                c, resultado, loc['_data_ini'], loc['_data_fim'],
                insumos=ins, celulas=loc['_cels_lote'],
                certa_cache=cache, tipo_escala=loc['tipo_escala'],
                escala_colaborador=loc['esc'], feriados=loc['feriados'],
                particao_ft=ft if loc['feriado_classificado'] else None,
                feriado_classificado=loc['feriado_classificado'],
                batidas_locais=[
                    timezone.localtime(b.timestamp) for b in loc['batidas']
                ],
                dias_com_ausencia_inteira=loc['_dias_aus_inteira'],
            )
            rn = 'horas_extras_100_noturna'
            rf = 'horas_extras_100_feriado'
            for dia, ps in grupos.items():
                ds = [
                    p.decisao_intervalo for p in ps if p.decisao_intervalo
                ]
                if any(p.turno_aberto for p in ps) or not any(
                    not d['conservar_main'] and d['deficit'] > EPS
                    and d['regua_noturna'][0] is False
                    for d in ds
                ):
                    continue
                r = rub.get(dia)
                if (
                    r is None or rn not in r.valores or rf not in r.valores
                    or rn in r.nao_decide or rf in r.nao_decide
                ):
                    continue
                fer = soma(ps, 'minutos_extra_100_feriado')
                delta = soma(ps, 'minutos_extra_100_noturna') - 60 * r.valores[rn]
                if fer > EPS and abs(fer - 60 * r.valores[rf]) < EPS and delta > EPS:
                    b3[c.pk, dia] = delta
            return ft

        with (
            patch.object(MotorBase, '_reapurar_he_das_parcelas', reapurar),
            patch.object(MotorBase, '_limite_com_suprimido', limite),
            patch.object(regras, 'particionar_ft', particao),
        ):
            f.recalcular_fechamento_mes(
                mes, 2026, somente_leitura=True,
                lavrar_dias_pagos=False, propagar_falha=True, agora=agora,
            )
            contrafactual = True
            rastros2.clear()
            f.recalcular_fechamento_mes(
                mes, 2026, colaborador_ids=sorted({cid for cid, _ in antes}),
                somente_leitura=True, lavrar_dias_pagos=False,
                propagar_falha=True, agora=agora,
            )

        for chave in antes.keys() & depois.keys():
            delta = depois[chave] - antes[chave]
            if delta > EPS:
                b2[chave] = delta

        entregues = {
            eid for eid in set(empresas.values())
            if competencia_entregue(eid, mes, 2026)
        }
        for rotulo, medidas in [('B1', b1), ('B2', b2), ('B3', b3)]:
            ids = sorted({cid for cid, _ in medidas})
            exp = [k for k in medidas if empresas[k[0]] in entregues]
            print(
                mes, rotulo, 'colabs', len(ids), 'dias', len(medidas),
                'min', round(sum(medidas.values()), 3), 'ids', ids,
                'entregues_colabs', len({cid for cid, _ in exp}),
                'entregues_dias', len(exp),
            )
        sem_contra = antes.keys() - depois.keys()
        print(mes, 'B2_sem_contra', len(sem_contra),
              'ids', sorted({cid for cid, _ in sem_contra}))
```

B1 mede o caso específico de déficit creditado com HE feriado residual perdida. B2 troca somente o insumo do limite e deixa o escritor original calcular a HE. Sua atribuição exige a coincidência do dia efetivamente lido com o dia julgado. B3 usa horas do oráculo multiplicadas por 60 e minutos de relógio dos campos de HE do motor. O contrafactual é uma medida parcial da f14, e o DIFF integral contra a main segue [nao verificado].

## 19/12 08:56 · sessao 8062724744d6 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: certificar a suite integral da j1 | onde: app/ponto/services/esmeril_espelho.py:267

**Veredicto da junção j1:** nenhum bloqueio ou item novo de fila identificado na leitura estática. `app/ponto/services/esmeril_espelho.py:94-302`, `app/colaboradores/views.py:1088-1094,3106-3114`

## 1. Resolução do conflito

Os quatro trechos conservam as contribuições dos dois lados.

| Campo | Escritor | Leitor |
|---|---|---|
| `periodos_sem_dia` | Esmeril, linhas 208-220 e 277 | Retorno individual, acumulação da frota e teste | [nao verificado]
| `medido_ate` | Esmeril, linhas 274 e 297 | `cadastro_realidade.py:1136-1138` |
| `ecs_a11` | Esmeril, linhas 117-121 e 278-279 | `cadastro_realidade.py:1222-1226` |

`app/ponto/services/esmeril_espelho.py:201-302`, `app/ponto/tests/test_esmeril_espelho.py:234-242`

O escritor persiste o dicionário integral e o leitor recupera esse mesmo dicionário. Os três campos sobrevivem à gravação. `app/ponto/services/esmeril_espelho.py:374-401,405-424`

O contador individual também chega à API de mensageria. Consumidor específico do contador agregado da frota [nao verificado]. `app/api/views_mensageria.py:1824-1825`

Uma lavra antiga continua legível. A ausência de `medido_ate` ou `ecs_a11` impede a supressão da A11 agregada, conforme o comportamento aprovado na f4n. `app/escala/services/cadastro_realidade.py:1127-1138,1222-1226`

## 2. `colaboradores/views.py`

As duas entradas conservam suas respectivas alterações.

- O painel da Folha entrega ao resumo os estados por data calculados pelo detalhe. `app/colaboradores/views.py:1088-1092`
- A gaveta de diagnóstico exige a ação de calendário e restringe a consulta aos colaboradores visíveis. `app/colaboradores/views.py:3106-3114`
- O serviço de diagnóstico resolve os vínculos históricos pela mesma autoridade utilizada pela A11 datada. `app/colaboradores/services/drawer.py:120-136`, `app/escala/services/cadastro_realidade.py:677-693`

## 3. Interações com os commits da main [nao verificado]

| Obra | Conferência na junção |
|---|---|
| VINCULO-DE-HOJE-FORA-DO-CENSO | O novo leitor utiliza `vinculos_dos_dias`, cuja assinatura e autoridade permanecem compatíveis com a f4n. `app/colaboradores/services/drawer.py:120-136`, `app/escala/alimentacao.py:346-370` |
| LASTRO-FAIXA-SEM-DEFAULT | Há mudança semântica real na A2. Tipo desconhecido recebe recusa explícita. O tipo `declaracao`, usado no teste de ausência parcial da f4n, tem faixa declarada. `app/ponto/precedencia.py:50-109`, `app/folha/tests/test_dono_cadastral_do_dia.py:441-455` |
| DIA-DA-BATIDA-JUIZ-UNICO | A1 e A6 passam a contar dias distintos do turno. A11 continua utilizando o vínculo do fim medido. `app/ponto/services/esmeril_espelho.py:117-121,202-225` |
| ORFAS-VOLTOU | O reatamento imediato conserva a porta existente e acrescenta a trilha do desfecho. C19 continua consultando a âncora vigente da pergunta. `app/chamados/services/disputa_emissao.py:490-522`, `app/chamados/services/tarefa_do_dia.py:768-773`, `app/chamados/services/fio.py:117-118` |
| AVISO-ABONO-EM-DIA-TRABALHADO | O aviso consulta as batidas apuráveis e produz texto informativo. A retenção mantém a ação de conferir ausência parcial. `app/ponto/services/ausencia.py:260-285`, `app/folha/portas_retencao.py:14-18` |
| PREVISTO-ZERADO-SEM-GUARDA | Os dois invalidadores consultam a guarda da competência antes do update. `app/ponto/services/fechamento.py:2019-2031,2069-2081` |

A alteração da faixa de ausência alcança o C19 pela leitura de oferta do calendário. A recusa da A2 é explicitamente transportada ao predicado da oferta. Nenhuma segunda decisão de dono foi introduzida nesse caminho. `app/ponto/status_dia.py:270-281`, `app/colaboradores/services/calendario.py:212-217`, `app/chamados/services/tarefa_do_dia.py:766-785,814-838`

O desempate cadastral continua consultando `InsumosDoDono`, enquanto a publicação da Folha conserva o fio e a ação recebidos do C19. `app/escala/services/cadastro_realidade.py:1327-1347`, `app/folha/portas_retencao.py:387-411`

**Testes vizinhos:** permanecem as asserções sobre minutos e dias de turno da main, a recusa de faixa desconhecida e o encaminhamento da ausência parcial da f4n. Nenhuma incompatibilidade de assinatura encontrada nesses caminhos. `app/ponto/tests/test_esmeril_espelho.py:137-195`, `app/ponto/tests/test_faixa_sem_default.py:38-45`, `app/folha/tests/test_dono_cadastral_do_dia.py:441-455`

## 4. Dinheiro e competência exportada

Nenhuma alteração financeira adicional atribuível à junção demonstrada.

- O leitor monetário consulta `assinaturas_do_colab(so_escala=True)`, cujo retorno antecede o trecho alterado de A1/A6. `app/escala/services/escala_certa.py:42-46`, `app/ponto/services/esmeril_espelho.py:128-132`
- O TXT continua utilizando a apuração e `classificar_export`. A publicação dos avisos ocorre depois da classificação dos retidos. `app/folha/views.py:203-210`, `app/folha/fora_da_folha.py:218-258`
- A relavra do Retrato grava `linhas` e `lavrado_em`. O teste que compara hash, conteúdo do TXT e valores do fechamento permanece presente. `app/folha/management/commands/lavrar_retrato_folha.py:77-79`, `app/folha/tests/test_dono_cadastral_do_dia.py:1044-1059`

Igualdade efetiva de minutos, fechamentos e TXT na frota após a junção [nao verificado].

## 5. Resíduos da junção

A documentação dos campos de `medida` corresponde à execução. As importações necessárias aos dois lados estão presentes e utilizadas. `app/ponto/services/esmeril_espelho.py:94-124,202-225`

A busca nos 13 arquivos de x_1 não encontrou marcas de conflito. Os trechos resolvidos estão íntegros. `app/ponto/services/esmeril_espelho.py:97-102,266-302`

## Limites da verificação

A cópia não contém metadados Git. A identidade criptográfica do HEAD, a atribuição individual de todas as alterações aos commits de x_4 e o resultado da suíte integral sobre j1 permanecem [nao verificado]. [nao verificado]

Nenhum arquivo criado, editado ou apagado. Nenhum Django executado e nenhum subagente aberto.

## 19/12 08:56 · sessao c564951fe958 · - · - · origem=Ronald (tmux)

- **B1 real e alcançável:** a dobra recebe `(300,0,0)` e `(90,45,90)`, correspondentes a base, déficit e noturno. Retira 45 do diurno pago e conserva os 90 noturnos creditados. O resultado devido é 345 de HE100, dos quais 90 noturnos. A f14 publica apenas 255, contra 300 na main. O crédito temporário perde sua HE na transferência ao portador aberto. `app/ponto/motor_calculo_v2.py:782-819,2039-2055,2183-2199,3107-3124`.
- **B3 real e alcançável:** 540 − 58 = 482 trabalhados, 420 − 58 = 362 noturnos, déficit 2. Dobra correta de 480, com 362 noturnos. O oráculo recua 480 minutos trabalhados sobre a geometria original e começa às 22h02, resultando em 360 noturnos. A main teria HE482, split362 e déficit zero pela tolerância histórica. `app/ponto/juiz_batida.py:285-324,758-784`, `app/ponto/motor_calculo_v2.py:414-429,782-819`, `app/ponto/calculador/alimentacao.py:146-158`, `app/ponto/calculador/regras.py:939-955`.
- B1 e B3 decorrem da composição financeira e da publicação fragmentadas. B2 tem origem independente no produtor do previsto. Os três exigem um contrato coerente de consumo da decisão do juiz. `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:1102-1139`.
- O produtor normal usa `get_motor_cct` por fatia, admite geometria 12x36 com ciclo 6x1, feriado em dobra e régua estrita. A incidência efetiva dos três casos está [nao verificado]. `app/ponto/services/fechamento.py:961-989`, `app/ponto/motor_calculo_v2.py:4093-4104,4139-4151`, `app/core/regua_cct.py:466-479`.
- A flag decide somente a pausa não batida. Pausas batidas a menor indenizam o déficit exato em ambas as flags, pelo aval que corrige expressamente a invariante (c). `app/docs/LEIS.md:79-81`, `app/docs/PROMPTS.md:3703-3704,3715`.
- Redesenho condicionado à medida. Os casos abaixo de dez colaboradores, sem exportação errada, devem seguir para lista ao DP, conservando integralmente a valoração histórica da classe retirada. `CLAUDE.md:212-238`, `app/docs/CORTES.md:717`.

**perguntas de lei: 0**. Dobra, destino do déficit, pausa batida e regime noturno têm resposta escrita. `app/docs/PROMPTS.md:2956,3703-3704`, `app/docs/LEIS.md:80,85,120,154`.

## 19/12 08:55 · sessao 20e6f03a5a8e · - · - · origem=Ronald (tmux)

**B2 confirmado, com caminho de produção demonstrável e incidência na frota [nao verificado].**

- O cadastro determina o modo duração, retirando os marcos internos da pausa. O previsto recebe 07h–16h e nenhuma pausa com horário, devolvendo 540 minutos. Seu leitor complementar devolve zero. `app/escala/models.py:252-259,335-354,1245-1280,1313-1355`; `app/escala/utils.py:2358-2395,2419-2480`.
- A decisão financeira conhece os 60 minutos declarados e os subtrai dos 600 trabalhados entre 07h e 17h. O motor confronta 540 trabalhados com 540 previstos, zerando a HE50. Main tinha 600 trabalhados, 60 indenizados e 60 HE50. `app/ponto/juiz_batida.py:136-160,255-273`; `app/ponto/motor_calculo_v2.py:2153-2176`.
- A origem da cura é o juiz do previsto registrado em `app/core/juizes.py:193`. Os dois leitores de `app/escala/utils.py:2358-2480` devem compartilhar o valor efetivamente descontado e consultar o nominal pela autoridade existente `app/ponto/juiz_batida.py:136`. Há ainda um segundo produtor independente no builder da grade, que soma os segmentos E→S e expressamente ignora a duração livre. `app/escala/utils.py:1744-1785,1952-1956`.
- O `MotorComercial.calcular_mes` recompõe independentemente o limite pelos marcos. Corrigir o juiz do previsto exige migrar também esse consumidor para a resposta do dia julgado. `app/ponto/motor_calculo_v2.py:3797-3827`.
- O cartório copia o previsto da grade para a ata, e o leitor da célula prefere a ata existente, consultando o juiz somente quando o previsto está ausente. `app/ponto/services/cartorio.py:765-775`; `app/escala/services/leitor_celula.py:528-551`.
- Impactos a medir pela fonte corrigida: teto de atraso e saída antecipada, faltas e abonos, piso Art. 71, HE e DSR, banco semanal, saldo de espelho, minutos da ausência sem valor preenchido, cap do realizado e previsto mensal/DiaPago. `app/ponto/motor_calculo_v2.py:1338-1362,1471-1497,2223,3181-3185,3590,3861-3893`; `app/ponto/services/espelho.py:1212-1217,1336-1343`; `app/ponto/models.py:891-903`; `app/ponto/services/fechamento.py:1318-1336,1356`; `app/ponto/services/dia_pago.py:423-438`. O oráculo e a porta de exportação também consomem ambos os valores. `app/ponto/calculador/alimentacao.py:687-691`; `app/ponto/calculador/regras.py:857-883`; `app/folha/porta_export.py:585-591`.

**RED pela porta real:** escala diurna 6x1, modo duração de 60 minutos, flag falsa, 07h–16h, batidas 07h E/17h S. Esperado previsto 480, intervalo descontado do previsto 60, trabalhado/base 540, HE50 60, indenização e noturno zero. Fazer nas geometrias comercial e 12x36, sem injetar os memos do teste atual. Controle 07h E/16h S resulta em 480 trabalhados e zero HE. Interrupção 07h–11h contabiliza a presença inteira de 240 minutos. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:719`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:68-85`.

O DNA congela marcos e modo livre, mas não a duração nominal. A edição histórica do nominal está [nao verificado]. Preservar L-020 e não inventar valores históricos. `app/ponto/management/commands/gerar_celulas.py:103-116`; `app/docs/LEIS.md:71`. Preservar também os controles existentes de duas pausas e a colisão conhecida da célula sem marco. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:58-109`.

Caso a medida determine retirada de B2 nesta obra, conservar integralmente a valoração da main para a classe duração pelo juiz existente, mantendo previsto e respectivas leituras históricas. Nesse exemplo, volta a pagar 60 HE50 e 60 intra, com 600 trabalhados, até a correção de origem. A decisão permanece sujeita ao corte de impacto. `app/ponto/juiz_batida.py:758-784`; `CLAUDE.md:233-238`; `app/docs/CORTES.md:717`.

A L-032 e o corte dos turnos curtos respondem à matemática de B2. A L-031 distingue a pausa não batida da pausa batida a menor. A questão residual de histórico do cadastro exige evidência, atualmente [nao verificado]. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:719`.

## 19/12 08:54 · sessao c65899b6898f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir impacto e selar as duas reducoes na origem | onde: app/ponto/turnos.py:1566

## 1. BLOQUEIO 1 — Borda financeira

**Confirmado por leitura estática.** A nova autorização de fecho alcança uma saída que a carga financeira da competência consegue excluir. `app/ponto/turnos.py:1553-1567`, `app/ponto/janelas.py:12-20`.

### 1.1. Caminho real

Cadastro contínuo de 21:30–05:42, sem ata interveniente, competência com corte 21.

| Fato | Valor |
|---|---|
| E | 20/10, 23:00 |
| S | 22/10, 01:00 |
| Vão | 1.560 minutos |
| Teto declarado | 732 minutos |
| Último instante da carga financeira da competência 10 | 21/10, 23:59:59 |

A geometria vem do controle existente de duração. A competência e seu limite vêm da autoridade de janelas. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651-666`, `app/ponto/janelas.py:12-33`.

**Histórico**

1. `turnos_do_colab` delega a `_carregar_dias_das_batidas`. `app/ponto/turnos.py:1946-1960`.
2. A carga histórica reúne as marcas apuráveis. Seu último dia considera a última marca, portanto alcança D+2. `app/ponto/turnos.py:3247-3253,3274-3280`.
3. Os dias consecutivos com o mesmo vínculo formam um segmento. O segmento recebe E e S. `app/ponto/turnos.py:2007-2044`.
4. O excesso de 828 minutos autoriza um candidato a fecho com aviso, pois o vão cabe nas 26 horas e a jornada cruza meia-noite. `app/ponto/turnos.py:1453-1485`.
5. O candidato sobrevive às pós-passagens. A continuidade do vínculo e o uso exclusivo das pontas permitem a materialização. `app/ponto/turnos.py:1532-1568`.
6. O resultado histórico é recortado **depois** do julgamento. O turno fechado aparece em 20/10, inclusive na consulta restrita a esse dia. `app/ponto/turnos.py:3312-3320`.

**Espelho e fechamento**

1. `espelho_do_colab` entra por `autoridade_do_periodo`. Esta consulta `limites_das_batidas_da_apuracao` e carrega as batidas até o limite retornado. `app/ponto/services/espelho.py:1298-1303,1080-1081`.
2. O fechamento mensal usa a mesma função de limites. A S de 22/10 fica fora da consulta. `app/ponto/services/fechamento.py:868-870`.
3. Ambas as portas chegam a `apurar_por_fatia`. Existe ainda o recorte próprio da fatia até D+1. `app/ponto/services/espelho.py:1223-1228`, `app/ponto/services/fechamento.py:991-993,317-318,395-418`.
4. O motor recebe somente a E. A autoridade produz o período aberto, que segue ao adaptador e ao cálculo ordinário. `app/ponto/motor_calculo_v2.py:2599-2606,3033-3050`, `app/ponto/adaptador_motor.py:74-86`.

**Conclusão:** o bloqueio é alcançável pelas portas de produção. A execução integrada desse contraexemplo está [nao verificado].

### 1.2. A MAIN já divergia?

| Porta | MAIN | Cópia |
|---|---|---|
| Histórico | E aberta e S órfã | Fechado com aviso |
| Financeiro da competência da E | E aberta | E aberta |
| Geometria do turno vivo, recebendo ambas as marcas | Pode fechar pelo envelope de 26 h | Fecha com aviso |

A MAIN já tinha diferença de carga entre histórico e financeiro, inclusive a ausência da órfã na carga financeira da competência 10. Naquela competência, ambos recusavam o fecho. A divergência nova de **fechado versus aberto** nasce nesta obra. O turno vivo da MAIN já podia divergir do histórico porque recebia somente os marcos fixos usados naquela chamada, sem o mapa diário. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:1453-1493,2398-2401`, lado removido de x_2 nos hunks correspondentes.

Na competência seguinte, existe ainda a possibilidade herdada de a borda fornecer E e S ao motor e o período, atribuído ao dia anterior, ser descartado pelo filtro da competência. Esse controle merece o RED de não duplicação. `app/ponto/services/espelho.py:1080-1081,1107-1109`, `app/ponto/motor_calculo_v2.py:2713-2716`. Execução [nao verificado].

### 1.3. Cura escolhida

**DECIDIDO PELA LEI — reduzir o alcance da autorização nova à borda financeira comum do dia julgado | contestável, pendente da medida.**

Acrescentar à guarda existente, imediatamente antes de `_materializar_fecho_com_aviso`, a exigência de que todas as marcas das duas peças alcancem, no máximo, o limite superior de `limites_das_batidas_da_apuracao(dia, dia)`. `dia` é o dia do fecho já decidido pelo pareador. `app/ponto/turnos.py:1553-1567`, `app/ponto/janelas.py:12-20`.

A recusa conserva as duas peças e o carimbo de separado pelo caminho já existente. Nenhum novo escritor ou mecanismo de composição é necessário. `app/ponto/turnos.py:1569-1572`.

| Alternativa | Consequência |
|---|---|
| Ampliar a carga financeira | Exige alcançar também o recorte da fatia, a alimentação de DNA e os consumidores da margem existente. `app/ponto/services/fechamento.py:318,395`, `app/ponto/motor_calculo_v2.py:983-985`, `app/ponto/registro_batida.py:45-48`. |
| Restringir a materialização nova | Uma guarda localizada reutiliza o limite existente e vale para qualquer recorte consultado. `app/ponto/turnos.py:1553-1572`, `app/ponto/janelas.py:12-20`. |

Escolho a segunda. Usar a competência pedida como condição permitiria que um par fechasse numa consulta ampla e separasse numa consulta diária. A restrição uniforme pelo dia julgado evita essa dependência. `app/ponto/turnos.py:1946-1960,3312-3320`, `app/docs/LEIS.md:124,159`.

A restrição deve alcançar **somente a autorização nova de fecho com aviso**. Existe um controle de jornada prevista de 23 horas cujo teto admite um par ordinário de 1.620 minutos. Ele já fechava antes desta alteração e permanece como saldo herdado. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:667-673`.

### 1.4. Lei e motor

- A igualdade das portas está escrita na L-099 e constitui propriedade de certificação na L-114. `app/docs/LEIS.md:124,159`.
- O corte TETO-VIRA-AVISO autoriza a classe e conserva o envelope de 26 horas. A redução adicional de alcance precisa passar pela medida do LACO, preservando os casos de origem. `app/docs/CORTES.md:717,721,728,730-733`.
- A MENOS-E-MAIS e a LEI-AKITA favorecem a guarda na origem, reutilizando a autoridade já existente. `CLAUDE.md:11-32,175-179`.

**Motor v2: nenhuma alteração necessária para a cura escolhida.** O aval x_6 veda essa alteração e o rumo correspondente está registrado em `app/docs/CORTES.md:721,767` e `CLAUDE.md:188-192`.

---

## 2. BLOQUEIO 2 — Turno vivo diurno

**Confirmado por leitura estática.** O laudo identifica corretamente a regressão, com uma ressalva sobre a alimentação anterior: a MAIN já lia os marcos do dia corrente pelo vínculo. A novidade da cópia é entregar ao pareador o mapa diário de toda a janela. `app/ponto/turnos.py:2374-2385,2398-2401`, lado removido de x_2.

### 2.1. Caminho real

Vínculo contínuo diurno 08:00–17:00, sem pausa e sem ata, E às 04:00 e S às 17:01.

O vão é de 781 minutos, contra teto de 780. A L-084 não afasta o teto, pois a saída está a um minuto do marco cadastrado. `app/ponto/turnos.py:73-89,1255-1263`, `app/docs/LEIS.md:118`.

1. `_turno_aberto_calc` carrega o vínculo vigente e as batidas apuráveis da janela de três dias. `app/ponto/turnos.py:2286-2297,2322-2337`.
2. `_turno_aberto_puro` lê os marcos, a ata e, nesta volta, o mapa diário de DNA. `app/ponto/turnos.py:2354-2401`.
3. `parear_turnos` aplica o teto civil. A classe diurna impede a autorização de fecho com aviso. `app/ponto/turnos.py:1453-1493`.
4. O68b recusa a recuperação acima do teto. O95 não possui uma saída interna que encerre esse aberto. `app/ponto/turnos.py:1069-1080,1155-1162`.
5. `turno_aberto_vivo` encontra a E ainda aberta. Às 20:30 ela permanece viva, pois sua expiração ocorre às 21:00. `app/ponto/turnos.py:2054-2080`.
6. `proximo_tipo_de` devolve S. O turno aberto não está em intervalo. `app/ponto/turnos.py:2651-2656,2675-2685`.
7. As duas APIs calculam a sequência da jornada e consultam o tipo sugerido no instante efetivo da próxima batida. Em registro ao vivo, substituem o tipo informado pelo tipo do servidor. `app/api/views.py:560-584`, `app/api/views_core.py:543-567`.
8. O tipo chega a `registrar_batida`, que materializa a marca. `app/api/views.py:660-675`, `app/api/views_core.py:648-662`, `app/ponto/registro_batida.py:202-227`.

Portanto, para um POST de E às 20:30 que passe pelas guardas ordinárias, a cópia pode gravar S com sequência 2, onde a MAIN gravaria E com sequência 1. `app/ponto/turnos.py:2551-2552,2651-2656`, `app/api/views.py:560-584,660`.

O POST integrado ainda está [nao verificado].

### 2.2. A MAIN já divergia?

| Porta | MAIN | Cópia |
|---|---|---|
| Histórico | Separado | Separado |
| Financeiro, com DNA do dia | Separado | Separado |
| Turno vivo | Fechado | Separado |
| Presença às 20:30 | Falso | Verdadeiro |
| Sugestão às 20:30 | E | S |

O lado removido de x_2 demonstra que a MAIN chamava o pareador do turno vivo sem `marcos_por_dia`. Nesse caminho, o teto do fecho era o envelope de 26 horas. A divergência histórica entre portas já existia. A alteração da presença e da tipagem é regressão introduzida pelo transporte novo. `app/ponto/turnos.py:1255-1263,1453-1456,2040-2044,2398-2401,2651-2656`.

### 2.3. Cura escolhida

**DECIDIDO PELA LEI — reduzir a alimentação nova do turno vivo aos dias da classe autorizada | contestável.**

Em `_turno_aberto_puro`, restringir o mapa diário acrescentado nesta obra às entradas cujos marcos satisfazem a autoridade existente `turno_cruza_meia_noite`. `app/ponto/turnos.py:2398-2401`, `app/escala/servico_jornada.py:104-112`.

O recorte é por dia do DNA. Consultar somente a classe do template vigente hoje deixaria incorretas as janelas mistas. `app/ponto/turnos.py:1231-1245,1304-1307`.

O mapa de papéis continua transportando a resposta do dono do vínculo, inclusive quando vazio de papéis. `app/ponto/turnos.py:1622-1627,1823-1825,2390-2394`.

| Alternativa | Consequência |
|---|---|
| Migrar definitivamente todo o turno vivo para o mapa diário | Amplia a mudança de tipagem à classe diurna e exige certificar essa outra mudança de comportamento. `app/ponto/turnos.py:1453-1493,2398-2401`. |
| Restringir a alimentação diária introduzida pela fatia | Conserva o caminho anterior do diurno e fornece ao fecho noturno a alimentação necessária. `app/ponto/turnos.py:1555-1567,2390-2401`. |

Escolho a segunda. O filtro usa a autoridade de classificação existente. O pareador continua decidindo o fecho e as APIs continuam consumindo a sua resposta. `app/escala/servico_jornada.py:104-112`, `app/ponto/turnos.py:1453-1572`.

**Atenção ao RED de janela mista.** Um mapa não vazio muda também a consulta à véspera e aos marcos da pausa. É necessário certificar o recorte proposto com dias diurnos, noturnos, folgas, marcos iguais e intervalo2. `app/ponto/turnos.py:1231-1245,1304-1307,2372-2385`.

### 2.4. Lei e motor

O alcance pela classe que cruza meia-noite está expressamente decidido. As classes Comercial, L-084, DIA e NOTURNO D+1 possuem outras fatias na fila. `app/docs/CORTES.md:730-733`, `app/docs/BACKLOG.md:2538`.

O contrato D5 exige o dono nas portas que alcançam a autorização nova. A alimentação de DNA de toda a classe diurna excede essa necessidade, pois o ramo autorizado exige jornada cruzada. `app/ponto/turnos.py:1474-1476,1555-1567`.

**Motor v2: nenhuma alteração necessária.** A regressão nasce na alimentação de `app/ponto/turnos.py:2398`.

---

## 3. Perguntas de lei

**Zero.**

| Candidata lida | Resposta aplicável |
|---|---|
| L-085 | O limite diário da redução toma o dia julgado da jornada. `app/docs/LEIS.md:119`. |
| L-084 | Preservar a exceção existente das duas pontas distantes. `app/docs/LEIS.md:118`. |
| L-097 | Fecho não autoriza HE crua. `app/docs/LEIS.md:117`. |
| L-095, L-099 e L-114 | Coerência dos leitores, destino do saldo e certificação pela regra. `app/docs/LEIS.md:115,124,159`. |
| L-110 | Testar os casos pela regra e medir o impacto da troca. `app/docs/LEIS.md:138`. |
| L-113 | Recalcular conforme o regime vigente, preservando a trilha e publicando as diferenças. `app/docs/LEIS.md:160-161`. |
| Alcance da fatia | Classe que cruza meia-noite, sem absorver outras fatias. `app/docs/CORTES.md:730-733`. |
| MENOS-E-MAIS e LACO | Redução na origem, condicionada à medida. `CLAUDE.md:175-179,233-238`, `app/docs/CORTES.md:717`. |

O dado necessário para aplicar definitivamente a decisão do LACO continua [nao verificado].

## 4. Medida de folha MAIN × n1v

A medida permanece devida nas competências 10, 11 e 12. Sua validação como fotografia da candidata curada depende da nova árvore. `app/docs/CORTES.md:730-733`, `app/docs/LEIS.md:138,159`.

| Grupo | Efeito esperado após a cura |
|---|---|
| B1, E no último dia e S fora da carga | A competência da E já recebia período aberto na n1v. A retirada do fecho histórico corrige a divergência desse par. `app/ponto/services/fechamento.py:868-870`, `app/ponto/adaptador_motor.py:74-86`. |
| Avisos com S em D+2 no interior da competência | Podem perder fecho que a carga mensal ampla alcançava. Podem mudar rubricas. `app/ponto/turnos.py:1566-1568`, `app/ponto/services/fechamento.py:395-418`. |
| Pares seguintes aos fechos retirados | A herança financeira de até seis horas pode mudar sua atribuição de dia. `app/ponto/motor_calculo_v2.py:2665-2707`. |
| B2, mesmas marcas já gravadas | A redução do mapa do turno vivo não altera diretamente a alimentação do cálculo financeiro. Pode alterar o indicador de dias em aberto. `app/ponto/motor_calculo_v2.py:521-554,970-985`, `app/relatorios/cartao_pela_celula.py:449-472`. |
| B2, batidas futuras | A correção de tipo e sequência pode alterar a apuração subsequente. `app/api/views.py:560-584,660`, `app/api/views_core.py:543-567,648`. |

Os onze mais três casos de origem representados nos testes terminam em D+1 e ficam dentro do alcance diário proposto. Seu fecho, a pendência nas pontas e a dobra de feriado devida pelo ciclo devem continuar certificados. `app/ponto/tests/test_teto_vira_aviso.py:21-42,55-75,544-586,812-838`.

A continuidade desses casos nas marcas reais e o DIFF financeiro após ambas as curas estão [nao verificado].

O caso col879 permanece sujeito ao gabarito do aval x_6, representado pelo controle financeiro existente. `app/ponto/tests/test_teto_vira_aviso.py:693-757`.

**Decisão:** concluir a medida da sombra sobre MAIN × candidata curada. A fotografia MAIN já obtida pode ser reaproveitada se a base de dados e o corte forem os mesmos. Essa identidade está [nao verificado].

## 5. Contrato da próxima volta

### Arquivos tocados

| Arquivo | Alteração |
|---|---|
| `app/ponto/turnos.py:1553-1572` | Completar a guarda da materialização com o limite da carga diária. |
| `app/ponto/turnos.py:2398-2401` | Restringir a alimentação nova do turno vivo à classe. |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631-673` | RED financeiro de borda e controles de alcance. |
| `app/ponto/tests/test_teto_vira_aviso.py:104-131,604-652` | Selos do alcance autorizado e das janelas mistas. |
| `app/api/tests/test_l030_batida_pela_porta.py:22-65` | RED integrado de presença, sugestão, tipo e sequência gravados nos dois kernels, pelo padrão de POST existente. |
| `app/ponto/tests/test_colabs_em_turno_stored.py:46-59,164-181` | Selo do turno vivo em lote, incluindo candidato a fecho. |

O registro da composição e o contrato de data já contêm os símbolos envolvidos. A proposta reutiliza funções existentes, sem acrescentar leitura civil própria. Conferir os selos em `app/core/tests/test_medida_turno_do_par.py:134-192` e `app/ponto/tests/test_contract_no_batida_date.py:355-371`.

### CENSO FECHADO — leitores e escritores atingidos

Censo dos consumidores diretos identificados por busca de chamadas e aliases. A exaustividade de consumidores indiretos por despacho dinâmico está [nao verificado].

**Origem, alimentação e escritores**

| Papel | Sítio |
|---|---|
| Autoridade da carga financeira | `app/ponto/janelas.py:12-20` |
| Consumidores financeiros dessa carga | `app/ponto/services/espelho.py:1080-1081`, `app/ponto/services/fechamento.py:868-870` |
| Outros consumidores da margem existente | `app/ponto/registro_batida.py:45-48`, `app/ponto/services/fechamento.py:629-644` |
| Autoridade do dono | `app/escala/alimentacao.py:281-298,346-371` |
| Autoridade da classe | `app/escala/servico_jornada.py:104-112` |
| Publicadores da alimentação | `app/escala/utils.py:85-169`, `app/ponto/turnos.py:1620-1627,1823-1825` |
| Autor da decisão do candidato | `app/ponto/turnos.py:1453-1485,1536-1572` |
| Materializador único | `app/ponto/turnos.py:1177-1181` |
| Escritor do carimbo de excesso | `app/ponto/turnos.py:177-181` |
| Leitor do carimbo e lavra C9 | `app/ponto/turnos.py:189-222`, `app/ponto/services/teto_na_lista.py:59-78,101-108` |
| Leitor da lavra C9 | `app/escala/services/cadastro_realidade.py:425-443` |

**Portas que alcançam a autorização nova**

- Histórico e tentativa: `app/ponto/turnos.py:1946-1960,2040-2044,3169-3173,3312-3320`.
- Dia do motor e períodos: `app/ponto/turnos.py:1608`, `app/ponto/motor_calculo_v2.py:521-554,983-985`.
- Fatia financeira: `app/ponto/services/fechamento.py:395-418`.
- Turno vivo individual e em lote: `app/ponto/turnos.py:2337,2390-2401,2538-2539`.
- Outros leitores do mapa diário: `app/escala/utils.py:1618`.

**Chamadores diretos sem mapa diário para o fecho novo**

`app/chamados/services/fila_por_causa.py:197`, `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/triagem_batida.py:176`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/escala/services/propositor.py:117,152`.

Essas chamadas não alcançam o candidato baseado no teto diário sem a alimentação correspondente. `app/ponto/turnos.py:1453-1485`.

**Leitores do turno vivo**

| Família | Leitores |
|---|---|
| API, presença e sugestão | `app/api/views.py:314-316,578,622,642,2344`, `app/api/views_core.py:299-301,561,610,630,893` |
| Triagem e consulta | `app/ponto/services/triagem_batida.py:197-202,663`, `app/ponto/utils.py:239`, `app/ponto/views.py:3210` |
| Geofence e painel individual | `app/ponto/services/geofence.py:219`, `app/colaboradores/painel_cell.py:69` |
| Painéis em lote | `app/core/views.py:122,366,770`, `app/ponto/views.py:390`, `app/core/services/painel_op.py:80`, `app/colaboradores/services/situacional.py:155` |
| Cartão e exportação | `app/relatorios/cartao_pela_celula.py:449-472`, `app/folha/porta_export.py:762-768` |
| Sequência da jornada | `app/ponto/turnos.py:2551-2552,2564`, `app/api/views.py:561`, `app/api/views_core.py:544`, `app/ponto/services/triagem_batida.py:687`, `app/chamados/services/acoes_chamado.py:42` |

**Escritores consumidores da resposta:** registro de batida pelas APIs e triagem em `app/api/views.py:660`, `app/api/views_core.py:648`, `app/ponto/services/triagem_batida.py:715-727`, com materialização em `app/ponto/registro_batida.py:223-225`. Lavratura diária, mensal e TXT em `app/ponto/services/fechamento.py:1417-1475` e `app/folha/export.py:1109-1147`.

### Decisões

- **D1.** Guarda financeira única, no candidato ao fecho com aviso. Consultar o limite real da carga diária com o dia do fecho já decidido. Todas as marcas das peças devem alcançá-lo. `app/ponto/turnos.py:1553-1567`, `app/ponto/janelas.py:12-20`.
- **D2.** Recusado pela nova guarda, conservar a separação e o carimbo existente. `app/ponto/turnos.py:1569-1572`.
- **D3.** Conservar os fechos ordinários e as exceções anteriores. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:667-673`, `app/ponto/tests/test_teto_vira_aviso.py:104-131`.
- **D4.** Restringir a alimentação adicional do turno vivo por dia do DNA, pela autoridade `turno_cruza_meia_noite`. `app/ponto/turnos.py:2398-2401`, `app/escala/servico_jornada.py:104-112`.
- **D5.** Preservar o transporte do dono pelo mapa de papéis e os selos de continuidade, uso exclusivo e identidade sem PK de x_3. `app/ponto/turnos.py:1536-1567,1622-1

[truncado em 20000 de 36342 caracteres]

## 19/12 08:54 · sessao 432728457493 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor_c1b | onde: bin/tests/test_censo_antes_da_vaga.sh:696

**A. Conferência do aval**

- **BO:** C19 corresponde ao juiz `tarefa_do_dia`. O limiar de três voltas do Codex confere. O anexo x_2 registra aprovação às 03:22, zero bloqueios e B3 LIVRE. `app/core/juizes.py:313`, `bin/disjuntor.py:152`, `logs/BO-ROTULO-TERCEIRO-VOCABULARIO/PROXIMO.md:2-5`. A contagem exata de 20.748 testes, as três reprovações individuais e os quatro leitores na candidata são [nao verificado]. A liberação permanece válida, com a junção sujeita ao rito.
- **SELOS:** 423,4 s excedem o teto em 3,4 s. Conferem os 168 mutantes, oito origens, oito controles, quatro lotes e teto de 420 s. A p9 espera o pouso. `bin/tests/test_censo_antes_da_vaga.sh:33-34`, `bin/suite_impacto_host.sh:25-26`, `logs/B3-SOLTA-INSTAVEL/PROXIMO.md:1-2`.
- **REGISTRO:** confirmados 469 na GRADE, 278 na tabela histórica e 242 em PENDENTES. O risco de perda da cauda existe. **A opção A confere.** `app/docs/GRADE-MESTRA.md:23`, `app/docs/BACKLOG.md:2978`, `app/core/juizes.py:494,770,1073`, `bin/gerar_backlog.py:119-140`.

A cópia documental antecede a coleta x_2. Identidade Git [nao verificado]. Os registros posteriores fornecidos sustentam a decisão. `app/docs/RELATO.md:1-5`, `app/docs/BACKLOG.md:1528,2715`.

**B. Brief**

Cabe integralmente no item 2, com uma correção de remissão: os barateamentos estão em **x_4, seção 3**.

- D1 preserva os recibos vigentes. `bin/tests/test_censo_antes_da_vaga.sh:654-701`.
- D2 exige isolar também o `HOME` consultado pelos leitores e transportá-lo pelo protocolo do forno. `bin/disjuntor.py:4494,4785`, `bin/tests/test_censo_antes_da_vaga.sh:439-447,493-496,534`.
- D3 preserva caminhos, atributos e conferência. `bin/tests/test_censo_antes_da_vaga.sh:241-247,290-328`.

Os três mutantes adicionais de prova do próprio selo cabem como ensaios separados, conservando o inventário de 168. `bin/tests/test_censo_antes_da_vaga.sh:34,157-158,2238-2251`.

**C. Lei**

Nenhuma oposição de mérito. O corte literal resolve a restrição anterior nos seus limites. Permanecem o rito da pétrea, a prova integral, o pouso próprio e uma bateria de host por vez. `CLAUDE.md:208-225,293-299`, `app/docs/CORTES.md:709,720,727`, `app/docs/BACKLOG.md:3328`, `app/docs/LEIS.md:133,149`.

O item 3 autoriza construir o contrato da seção 5 de x_5. Preservam-se a fonte única, a ordem viva e as condições de baixa da L-118. `app/docs/LEIS.md:140-142,146`, `CLAUDE.md:11-32`.

**D. Pronto verificável**

- **BO:** junção, inteira verde, convergência dos leitores do C19 e pouso. `app/core/juizes.py:313`, `CLAUDE.md:146-169`.
- **SELOS:** rc=0, 184 unidades completas, 168 mutantes mortos e tempo dentro de 420 s sob carga normal. Ganho da cura [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:140-161`, `bin/suite_impacto_host.sh:25-60`.
- **REGISTRO:** zero obras perdidas, zero vínculos órfãos, saldo idêntico ao PENDENTES e zero estados divergentes. Retenção e reversão da publicação também verificáveis. `bin/gerar_backlog.py:63-140`, `bin/placar_grade.py:542-549`, `bin/gerar_inventario.py:531-563,669-695`.

perguntas de lei: 0

## 19/12 08:49 · sessao a799a76cce98 · - · - · origem=Ronald (tmux)

Sonda encaminhada ao agente principal, com cinco contagens:

- `A_civil` e `A_julgado` medem o excesso da carga financeira pela competência civil da E e pelo dia julgado, respectivamente. `app/ponto/janelas.py:12-20,72-75`.
- `retirada` mede os fechos com aviso atingidos pela redução proposta, incluindo todas as marcas. `app/ponto/turnos.py:1536-1572`.
- `B` compara as mesmas PKs fechadas na projeção da main e separadas no turno vivo atual. `app/ponto/turnos.py:2354-2401`.
- `B_vivo` identifica a mudança efetiva de presença no instante posterior à saída. `app/ponto/turnos.py:2048-2061`.

A sonda emprega ORM, schema do cliente e transação somente leitura, seguindo `app/chamados/tests/cef_c3_sonda.py:8-22`. A exposição a TXT utiliza os registros e o juiz existente. `app/folha/models.py:75-105`, `app/folha/export.py:310-321,668-706`.

O replay usa a fotografia cadastral e as atas atuais, com marcas limitadas ao fim de 18/12. A reprodução histórica integral, incidência real e dinheiro exportado errado permanecem [nao verificado]. A main é simulada conforme o diff fornecido, pois a cópia não disponibiliza o repositório Git [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 19/12 08:49 · sessao 3bfe97ba8e80 · - · - · origem=Ronald (tmux)

**B2 confirmado por leitura estática.** O turno vivo passou a fornecer DNA dos três dias (`app/ponto/turnos.py:2398-2401`), enquanto a MAIN fornecia os marcos de hoje, sem esse mapa, conforme o diff x_2.

- E04:00/S17:01, cadastro 08:00–17:00, excede o teto de 780 minutos. A cópia separa e O68b não recupera. `app/ponto/turnos.py:73-89,1451-1490,1069-1080`.
- Às 20:30 a E permanece aberta, pois expira às 21:00. A sugestão passa de E para S. `app/ponto/turnos.py:2054-2080,2651-2655`.
- Os dois kernels calculam previamente a sequência, consultam a tipagem em `ts_efetivo`, substituem o tipo informado e encaminham à gravação. `app/api/views.py:561,576-584,660-674`, `app/api/views_core.py:544,559-567,648-662`, `app/ponto/registro_batida.py:223-225`.
- Na MAIN, o histórico já separava esse par e o vivo fechava pelo envelope. O diff x_2 demonstra a alimentação anteriormente distinta. A regressão de tipagem é da volta atual.

**Cura escolhida:** restringir a alimentação diária nova, em `_turno_aberto_puro`, aos dias cujos marcos satisfazem `turno_cruza_meia_noite`. É o recorte autorizado em `app/docs/CORTES.md:730-733`, pela autoridade de `app/escala/servico_jornada.py:104-111`. O mapa de papéis continua transportando o dono. `app/ponto/turnos.py:1823-1825,2390-2394`.

O filtro deve respeitar os dias de uma janela mista, inclusive véspera noturna, folga, marcos iguais e intervalo2. Um mapa vazio conserva a geometria sem mapa usada na MAIN. Um mapa misto pode modificar a resposta da véspera, por isso exige selo próprio. `app/ponto/turnos.py:1230-1245,1304-1307,2372-2385`.

**RED:** preservar, nos dois kernels reais, presença falsa, sugestão E e nova E efetivamente gravada com sequência 1. Usar data fixa e o padrão `APIRequestFactory` já existente. `app/api/tests/test_desligado_recusa_chamado.py:27-44`. Mutantes obrigatórios: reintroduzir mapa diurno integral, desligar toda alimentação noturna ou selecionar pelo template vigente hoje em uma janela mista.

A cura não exige modificar o motor v2. A medida financeira sobre a mesma fotografia deve preservar as rubricas do cenário diurno. O leitor do turno vivo no cartão altera o contador de dias em aberto, explicitamente fora do bloqueio da exportação. `app/relatorios/cartao_pela_celula.py:376-392,449-472`, `app/folha/porta_export.py:762-768`.

Incidência real, execução dos REDs, mutantes e efeito financeiro medido [nao verificado].

## 19/12 08:48 · sessao 00515375afa4 · - · - · origem=Ronald (tmux)

**BLOQUEIO 1 confirmado por leitura estática.** A cura mínima proposta é restringir o novo fecho com aviso à janela diária que a autoridade financeira já alcança, com a guarda no pareador. `app/ponto/turnos.py:1553–1572`, `app/ponto/janelas.py:12–19`.

- A divergência na competência da entrada nasce nesta obra. MAIN separava o par de 1.560 minutos pelo teto de 732, e o financeiro recebia apenas a E. A candidata fecha no histórico porque julga todas as marcas antes do recorte. `app/ponto/turnos.py:3247–3253,3274–3280,3310–3320`; `app/ponto/services/fechamento.py:859,868–870`; lado removido de x_2.
- Para D=20/10, S=22/10 às 01:00 ultrapassa a carga de 21/10 às 23:59:59. O recorte da fatia também termina em D+1. `app/ponto/janelas.py:12–33`, `app/ponto/services/fechamento.py:317–318,395–418`.
- A guarda deve consultar `limites_das_batidas_da_apuracao(dia, dia)` com o dia já julgado e exigir que todas as marcas das peças estejam dentro dos limites. Isso protege inclusive consultas financeiras estreitas e conserva o fecho ordinário herdado de 1.620 minutos. `app/ponto/turnos.py:1553–1567`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:667–673`.
- Ampliar a margem de carga exigiria também ampliar o recorte por fatia e investigar os consumidores da margem, inclusive o registro. `app/ponto/services/fechamento.py:318,395`, `app/ponto/registro_batida.py:45–48`.
- A redução é contestável até medir os avisos novos que perderiam o fecho, inclusive D+2 no interior da competência. O critério de menos de dez colaboradores e nenhuma exportada errada autoriza a saída simples, mas a regressão exige RED. `app/docs/CORTES.md:717,721,731–733`, `CLAUDE.md:162–179,233–238`.
- RED principal reproduz 1.560 minutos em vínculo contínuo na borda financeira, conserva aberto e órfã no histórico, tentativa e gravação, espelho e mensal. Controles preservam 1.560 minutos terminando em D+1, recusam 1.561 e mantêm o fecho ordinário de 1.620. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651–673`, `app/ponto/tests/test_teto_vira_aviso.py:105–120`.
- Mutantes retiram a guarda, comparam apenas a data civil, usam o dia civil da E em lugar do julgado, cortam toda duração superior a 24 horas ou aplicam a restrição ao fecho ordinário. `app/ponto/turnos.py:255–332,1553–1572`, `app/ponto/janelas.py:18`.
- O DIFF financeiro deve ser repetido, pois a retirada de avisos no interior da competência pode alterar rubricas e pares seguintes por herança de até seis horas. `app/ponto/motor_calculo_v2.py:2665–2707`.

Arquivos de produção para essa cura B1 somente `app/ponto/turnos.py`. O motor fica fora conforme x_6. A cobertura executada e a incidência real permanecem [nao verificado].

## 19/12 08:48 · sessao d77daf8b50d8 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a dobra das parcelas creditadas e conferir a valoração contra o previsto real | onde: app/ponto/motor_calculo_v2.py:3107

Verificação estática da cópia no diretório do hash informado. Identidade Git, execução dos testes e incidência em produção [nao verificado]. O material recebido termina durante x_4. Os anexos x_5 a x_9 estão [nao verificado]. [nao verificado]

## 0. Bloqueios de x_4

| Bloqueio | Veredito | Implementação | Teste | [nao verificado]
|---|---|---|---|
| Déficit migra para a parcela creditada | **MUDOU**. Cura o contraexemplo original, mas resta B1 abaixo. | `app/ponto/motor_calculo_v2.py:2161-2164,2183-2199` | `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-92` |
| Contadores duplicados na reapuração | **CURADO**. Reutiliza o previsto da primeira valoração. | `app/ponto/motor_calculo_v2.py:2153-2157` | `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145` |

## BLOQUEIOS

### B1 — A dobra calcula a HE da creditada e perde essa contribuição

A f14 reapura a dobra sobre pagos **e** créditos. Em seguida, transporta somente trabalhado, base, déficit e noturno do crédito para o portador aberto. A HE residual da creditada fica no objeto temporário. `app/ponto/motor_calculo_v2.py:2188-2191,3107-3124,2255-2258`.

Contraexemplo alcançável pelo mesmo mecanismo posicional de x_4:

- Cadastro 17h–23h45, pausa fixa 19h–20h, feriado com dobra, janela desligada.
- Batidas 17h E, 22h S, 22h15 E, 23h45 E.
- Parcela paga de 300 minutos diurnos e creditada de 90 minutos noturnos.
- Pausa reconhecida de 15 minutos, déficit de 45 minutos atribuído à creditada. `app/ponto/turnos.py:621-687`, `app/ponto/juiz_batida.py:1061-1085`.

| Minutos | Main | F14 | Regra da dobra |
|---|---:|---:|---:|
| Trabalhado | 390 | 390 | 390 |
| Déficit | 0 | 45 | 45 |
| HE100 feriado | 300 | **255** | **345** |

A dobra retira os 45 minutos diurnos da paga e mantém 90 de HE100 noturna na creditada. O motor publica somente os 255. A insuficiência aumenta de 45 para 90 minutos em relação à regra da composição. A regra exige retirar o suprimido do trabalhado do dia, primeiro dos minutos diurnos. `app/ponto/motor_calculo_v2.py:782-817,2045-2055,3107-3124`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-12`.

**Bloqueia:** há agravamento monetário em relação à main. A soma das parcelas efetivamente publicadas chega ao mensal e ao DiaPago. `app/ponto/motor_calculo_v2.py:351-365`, `app/ponto/services/dia_pago.py:202-211`.

### B2 — Duração descontada do trabalhado com previsto bruto

Este defeito está no conjunto anterior à f13.

Cadastro 07h–16h, duração de intervalo 60 minutos, sem marcos fixos, batidas 07h E e 17h S, dia comum, janela desligada. Pela L-032, são 540 minutos trabalhados contra jornada líquida de 480, portanto 60 minutos de HE. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`.

O produtor real de previsto responde **540**, pois ignora `intervalo_duracao_min`. O produtor de intervalo descontado do previsto responde zero. A decisão nova desconta os 60 do trabalhado.

| Minutos | Main | F14 |
|---|---:|---:|
| Trabalhado | 600 | 540 |
| Déficit | 60 | 0 |
| Limite HE | 540 | 540 |
| HE50 | 60 | **0** |

`app/escala/models.py:335-354`, `app/escala/utils.py:2358-2394,2470-2480`, `app/ponto/juiz_batida.py:262-273`, `app/ponto/motor_calculo_v2.py:2158-2176`.

Os testes de duração alimentam diretamente o previsto e o nominal. Assim, podem passar com previsto líquido de 480 sem exercitar a resposta real de 540. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:68-85`.

**Bloqueia:** perda de 60 minutos de HE causada pela interação entre o desconto novo e o previsto histórico.

### B3 — Split noturno divergente na lavra do oráculo

Também anterior ao delta da f13.

Feriado com dobra, régua noturna estrita, jornada fechada 22h–07h, pausa noturna batida de 58 minutos contra 60 declarados. A combinação de dobra e régua estrita é admitida pela fábrica CCT. `app/core/regua_cct.py:466-479`.

- Trabalhado = 540 − 58 = 482.
- Déficit = 2.
- HE100 = 480.
- Noturno trabalhado = 420 − 58 = 362.
- HE100 noturna correta = 362, pois os dois minutos suprimidos saem do diurno.

O motor obtém 362. O oráculo recebe HE100 já reduzida para 480 e reconstrói a ponta retrocedendo 480 minutos trabalhados, eliminando dois minutos noturnos do início. Resultado do oráculo = **360**. `app/ponto/motor_calculo_v2.py:414-429,782-817,2045-2055`, `app/ponto/calculador/alimentacao.py:149-155`, `app/ponto/calculador/regras.py:938-950`.

Na main, o déficit de dois minutos zerava pela tolerância. A obra cria a divergência neste caso ao corrigir a indenização. `app/ponto/juiz_batida.py:285-324,758-784`.

**Bloqueia pela divergência persistida.** A versão `oraculo` do DiaPago recebe essa rubrica por substituição. Mensal e TXT continuam lendo os números do motor. `app/ponto/services/fechamento.py:1506-1544`, `app/ponto/services/dia_pago.py:353-365`.

## 1. Contraexemplo original de x_4

07h E, 16h S, 16h15 E, 16h25 E. Previsto 480, nominal 60.

Trabalhado = 540 + 10 = 550. Gozo = 15. Déficit = 45, integralmente no crédito. `app/ponto/juiz_batida.py:1017-1029,1061-1085`.

| Rubrica em minutos | Main | F12 | F14 |
|---|---:|---:|---:|
| HE50, dia comum | 0 | 60 | **15** |
| HE100, feriado com dobra | 480 | 540 | **505** |

- Comum: `540 − (480 + 45) = 15`. Os 10 creditados ficam fora da HE por par.
- Feriado: `550 − 45 = 505`. Consomem-se os 10 diurnos creditados e 35 diurnos pagos.

`app/ponto/motor_calculo_v2.py:2045-2055,2158-2176`, `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-92`. Valores da main reconstruídos pelo delta x_1.

**Alcançabilidade real:** com as condições cadastrais do contraexemplo, o pareador admite o primeiro par fechado e duas entradas abertas. A diferença de dez minutos entre as entradas supera o limite de duplicata de três minutos. `app/ponto/motor_calculo_v2.py:70,1009-1024`, `app/ponto/turnos.py:1440-1458,1532-1549`.

O adaptador publica esses períodos. A borda posicional reconhece exatamente um vão interior de 15 minutos. O motor reúne o pago e o crédito e entrega ambos ao juiz da composição. `app/ponto/adaptador_motor.py:65-81`, `app/ponto/turnos.py:621-687`, `app/ponto/motor_calculo_v2.py:3028-3094`.

O teste f13 usa pareador substituído e espera um único aberto. A alimentação real pode entregar dois abertos, permanecendo válida a composição financeira. `app/ponto/tests/test_intervalo_he_parcela_f13.py:42-60`, `app/ponto/tests/test_intervalo_reducao_f9.py:35-55`.

## 2. Duas pagas e uma creditada

Previsto 480 por par, déficit creditado 30. Contas em minutos.

| Bases pagas em ordem cronológica | HE da primeira | HE da segunda | Total |
|---|---:|---:|---:|
| 540, 540 | 30 | 60 | 90 |
| 500, 540 | 0 | 60 | **60** |
| 540, 500 | 30 | 20 | **50** |
| 515, 540 | 0 | 60 | **60** |
| 540, 515 | 30 | 35 | **65** |
| 480, 540 | 0 | 30 | 30 |

No segundo caso, somente 20 dos 30 minutos de déficit encontram excedente na primeira parcela. Os dez restantes somem da redução. No quarto caso, a tolerância elimina os cinco minutos remanescentes da primeira HE. Um par sem excedente é corretamente pulado. `app/ponto/motor_calculo_v2.py:2161-2176,2183-2199`.

**FILA 1 — ausência de produtor demonstrável para três parcelas numa composição admitida.**

- Com borda posicional, exige-se exatamente um turno com fim fechado e acrescenta-se uma parcela. Máximo de duas.
- Sem borda posicional, um vão positivo entre parcelas precisa coincidir com pausa reconhecida dentro dos turnos. As demais guardas recusam sobreposição e testemunhas duplicadas. Três parcelas contíguas exigiriam repetir instantes de fronteira, recusados pela comparação das testemunhas cruas.

`app/ponto/turnos.py:657-687`, `app/ponto/juiz_batida.py:1002-1049`.

O teste de três parcelas chama diretamente o escritor financeiro. Seu gabarito simétrico 540/540 é correto, mas não distingue perda de déficit residual. `app/ponto/tests/test_intervalo_he_parcela_f13.py:176-209`.

## 3. Déficit descontado duas vezes

- Na dobra, a segunda valoração parte da base trabalhada, substitui os campos de HE e usa `dobra_reapurada` para preservar o resultado do cálculo conjunto. `app/ponto/motor_calculo_v2.py:2045-2055,2100-2107,2131`.
- No dia comum, o déficit próprio e o creditado entram juntos no limite. O juiz atribui o déficit integral a um único destinatário. `app/ponto/motor_calculo_v2.py:2160-2164`, `app/ponto/juiz_batida.py:1061-1085`.
- A primeira valoração é sobrescrita pela segunda. O defeito de B1 é a perda da contribuição residual, e o da fila 1 é o consumo incompleto do déficit entre parcelas.

## 4. Contadores, alertas e estado

**Contadores:** a reapuração deixa de invocar `_jornada_do_dia`. Os testes distinguem resposta zero de ausência de juiz, exigindo respectivamente um `_dias_sem_previsto` e um `_dias_sem_juiz`. `app/ponto/motor_calculo_v2.py:1454-1469,2153-2157`, `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145`.

**Alertas:** a segunda valoração remove o alerta antigo de supressão e o de feriado antes de publicar o novo. Os splits de HE são zerados para reapuração. `app/ponto/motor_calculo_v2.py:2100-2112,2251-2267`.

**Estado novo:** `_previsto_he` pertence à instância do período. O contexto financeiro do par é limpo em `finally`. Os contextos abertos são locais ao cálculo mensal. `app/ponto/motor_calculo_v2.py:264,2916,2949-2965`.

**FILA 2:** `_previsto_do_dia` e `_intervalo_descontado_no_dia` continuam consultando a data civil da entrada efetiva. É comportamento anterior à f13. `app/ponto/motor_calculo_v2.py:1420-1426,1499-1518`.

**FILA 3:** os memos e contadores históricos são mantidos na instância. A reutilização arbitrária do mesmo motor entre colaboradores pode reter respostas antigas. O fechamento normal constrói motor por fatia. Agravamento pela f13 [nao verificado]. `app/ponto/motor_calculo_v2.py:960-966,1505-1509`, `app/ponto/services/fechamento.py:961-989`.

## 5. Primeira valoração nos quatro motores

Conferência contra x_1 e x_3, pois a base Git não está disponível.

| Motor | Resultado |
|---|---|
| 12x36 | A f13 preserva a fórmula para primeira valoração. As decisões determinadas da obra alteram valores, inclusive B2. `app/ponto/motor_calculo_v2.py:2153-2176,3315-3345` |
| Comercial | Conserva o ramo por par e a reapuração mensal. `app/ponto/motor_calculo_v2.py:3677-3744,3761-3859` |
| Partido | Conserva a valoração histórica por período e agregação diária. `app/ponto/motor_calculo_v2.py:3366-3386,3561-3592` |
| Plantão | Reutiliza o 12x36, preservando o limite da oitava hora e a ausência da tolerância específica do 12x36. `app/ponto/motor_calculo_v2.py:2170,3949-3980` |

Para classes de conservação, os gatilhos históricos de desconto, mínimo e tolerância foram transferidos ao juiz. `app/ponto/juiz_batida.py:758-784`.

Identidade integral executada contra a main [nao verificado].

## 6. Demais impactos monetários

Os caminhos novos demonstrados são B1, B2 e B3.

- **FILA 4:** aplicação da flag `intervalo_indenizavel`, já reservada ao Ronald. `app/docs/LEIS.md:79`, `app/ponto/tests/test_intervalo_nucleo_f2.py:174-178`.
- **FILA 5:** precedência entre base noturna e cauda diurna, já reservada. `app/ponto/juiz_batida.py:262-273,344-359`.

Piora dessas duas reservas pela f13 [nao verificado].

## 7. Gabaritos e asserções antigas

Os testes f13 a–f têm contas independentes e explícitas. O teste g comprova a inversão da lista devolvida pelo juiz, com somente uma parcela paga. O teste de três parcelas é limitado pelo exemplo simétrico. `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-209`.

O teste d, que espera 600 de HE100 diante de 610 trabalhados e déficit zero, preserva a exclusão da HE do crédito. Esse gabarito perpetua a insuficiência histórica da dobra, relevante para B1. `app/ponto/tests/test_intervalo_he_parcela_f13.py:108-120`.

**Asserções antigas alteradas no conjunto da obra:**

- Pausa de 59 minutos passa de zero para um minuto indenizado. `app/ponto/tests/test_intra_tolerancia.py:19-22`.
- Noturno da fatia 6x1 passa de 10,29h para 9,14h. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-98`.
- O teste do espelho passa a exigir 11,0h com desconto da pausa. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120-123`.
- O teste da troca de plantão passa a distinguir o noturno do dia trabalhado e da folga, comparando também dois plantões com os mesmos marcos. `app/ponto/tests/test_o10b_editar_dia_troca.py:188-201`.

O selo L-086 exige chamada ao escritor da dobra dentro do juízo positivo. A forma da f14 satisfaz essa estrutura. Execução do selo, RED e seis mutantes [nao verificado]. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385-395`, `app/ponto/motor_calculo_v2.py:2188-2191`.

## 8. Quatro invariantes do aval

O aval localizado na árvore é COMBOIO-PELA-REGRA-1012-2130. `app/docs/PROMPTS.md:3700`.

| Invariante | Veredito |
|---|---|
| Sem juiz novo | Atendido no desenho. A decisão reside no juiz registrado. `app/core/juizes.py:1220`, `app/ponto/juiz_batida.py:1102-1139` |
| Sem default fora do juiz nem data civil | Decisão nova recusa dia ausente ou divergente. Subsiste a dívida histórica da fila 2. `app/ponto/juiz_batida.py:869-876`, `app/ponto/motor_calculo_v2.py:1420-1426` |
| L-031/L-032/CLT 58 §1 | Parcial. Déficit exato e tolerância de HE separados, com B1–B3 e as reservas registradas. `app/ponto/juiz_batida.py:285-324`, `app/ponto/motor_calculo_v2.py:2165-2176` |
| DIFF sombra e opus final | [nao verificado] |

**Batidas:** o cálculo trabalha sobre cópias. Os contextos financeiros são fornecidos pelo motor. `app/ponto/motor_calculo_v2.py:2681-2707,2248,3087`.

**Banco:** alcança a lavra existente de mensal e DiaPago. `app/ponto/services/fechamento.py:1215-1221,1383-1408,1470-1544`.

**Exportadas:** a competência 09/2026 guardada tem recusa anterior à escrita e reconferência transacional. A guarda específica contempla somente essa competência. Para demais competências entregues, a L-113 mantém a possibilidade histórica de recálculo. Exportadas efetivamente intocadas pela obra [nao verificado]. `app/ponto/services/fechamento.py:39-56,773-789,1106-1134,1932-1946`, `app/docs/LEIS.md:160`.

## 9. Predicados do DIFF da sombra 10, 11 e 12

A comparação precisa de main, f11, f12 e f14 sobre os mesmos insumos. A diferença f11→f12 identifica a reapuração da parcela paga. A diferença f12→f14 identifica a migração do déficit e a reutilização do previsto. `app/ponto/motor_calculo_v2.py:2153-2199,3107`.

Por empresa, colaborador e dia de jornada, exigir:

- Classe da decisão, `conservar_main`, composição aberta, pendência, família e ciclo.
- Parcelas pagas e creditadas, bases, descontos, déficit de cada parcela e destinatário.
- Previsto real, intervalo descontado do previsto, `_previsto_he`, data civil e dia julgado.
- Dobra, HE50/100, respectivos splits noturnos, déficit, trabalhado e HE remanescente nos créditos.
- Quantidade de abertos, contadores, alertas e recusas.
- Estado `entregue`, guarda, hashes dos exportados e rubricas gravadas.

O instrumento atual publica R1/R2, pendências, escalares, dono e estado de entrega. A decomposição financeira específica da f13 precisa ser acrescentada à medida. `app/ponto/management/commands/diff_calculador.py:440-470,539-568`.

**Veredito:** a cura dos contadores procede e a aritmética do contraexemplo original procede. A volta permanece bloqueada pela perda demonstrada na dobra, pelo previsto bruto no intervalo por duração e pela divergência do split noturno lavrado. Os respectivos resultados de execução e números da frota permanecem [nao verificado].

## 19/12 08:46 · sessao 9575fa51f1e5 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 5 | proximo: Code executar REDs, mutantes e inteira, seguido do opus | onde: app/ponto/services/cartorio.py:1420

**ABONO-LE-O-CATALOGO — a4 construída.** Base `ba70a841d23e496266b8770adefc42f14b51a80d`, confirmada por `git rev-parse`.

Os dez arquivos autorizados foram alterados. A conferência de sintaxe e `git diff --check` passaram. Django, banco, migrations, mutantes executados e inteira permanecem [nao verificado]. Não houve commit. [nao verificado]

## 1. Entrega por decisão

| Decisão | Construção | Local |
|---|---|---|
| D1 | Recusa nomeada `EfeitoAusenciaRecusado`, com validação de toda a seleção antes da primeira escrita, nos dois ramos. Tratamento individual no lote. | `app/ponto/services/cartorio.py:1280,1420,1464,1589,2548` e `app/ponto/management/commands/processar_cartorio.py:80` |
| D2 | SUPRIME deixa zero explícito no mapa de abono. A data continua fora do previsto exigível. | `app/ponto/services/dia_pago.py:431-443` |
| D3 | Zero do cartão comprovado pelas datas do DiaPago e pelas atas correspondentes, consumidas pelo derivador existente. | `app/ponto/services/dia_pago.py:447-468` e `app/relatorios/cartao_pela_celula.py:147-166,340` |
| D4 | Afastado exige jornada originalmente positiva suprimida. A precedência da órfã permanece nos dois ramos. | `app/folha/causas.py:28-38,81-90,163-165` |
| D5 | Tipo `declaracao_acompanhante_sem_ab` criado pela tela e ausência lançada e aprovada pela porta do DP. Removida a faixa artificial. | `app/ponto/tests/test_abono_le_catalogo.py:58-83,102-169` |
| D6 | Corrigido exclusivamente o comentário sobre chamadores do derivador. | `app/ponto/services/fechamento.py:1320-1321` |
| D7 | Provas de lote INSS, transição unitária, horizonte, entrega, guarda da 09, folga e cobrança encerrada. | `app/ponto/tests/test_abono_a4_portas.py:52-215` |

A prova do zero reaproveita a distinção produzida pelo próprio derivador. Um dia SUPRIME possui chave de abono e fica fora do mapa de previsto. Todas as datas com linha diária no recorte precisam satisfazer essa condição. Recorte vazio, dia sem ata e ata legada conservam `None`. `app/ponto/services/dia_pago.py:434-468`, `app/relatorios/cartao_pela_celula.py:161-166`.

## 2. RED pela regra

Os resultados abaixo são os **REDs esperados por inspeção da base**, com as respectivas asserções entregues. O resultado efetivo de cada execução permanece [nao verificado].

| Caso | Resposta exigida | Comportamento da base e prova entregue |
|---|---|---|
| DESCONTA parcial, 660/600 | 660 previstos, 600 realizados, zero abono, prontidão 91% | Controle da regra já existente. `app/folha/tests/test_abono_le_catalogo.py:65-66,94-100` |
| SUPRIME integral, 300 batidos | 0/0/0 e 5h trabalhadas | A base produz os três mapas vazios, perdendo a evidência diária do abono zero. `app/ponto/tests/test_abono_le_catalogo.py:217-234` |
| SUPRIME sem batida | Linha diária com zero explícito | A base elimina as chaves dos três mapas. `app/folha/tests/test_abono_le_catalogo.py:94-99` |
| SUPRIME parcial de 60 min | Recusa, ata e impressão anteriores intactas | A base aceita o efeito e permite zerar a jornada exigível. `app/ponto/tests/test_abono_le_catalogo.py:199-215` |
| Inativação, ramo nunca bateu | Recusa, 660 abonados preservados | A base admite efeito `None` na ata, sem a recusa exigida. `app/ponto/tests/test_abono_le_catalogo.py:172-194` |
| Inativação, ramo com adesão | Mesma recusa e preservação dos 660 minutos | A base admite a relavra inválida também neste ramo. `app/ponto/tests/test_abono_le_catalogo.py:172-192,196-197` |
| Primeiro colaborador recusado | Nenhuma escrita para ele, segundo colaborador julgado | A base carece da recusa e do relatório individual de efeito inválido. `app/ponto/tests/test_abono_a4_portas.py:149-183` |
| Cartão SUPRIME, 5h trabalhadas | Previsto 0, saldo +5h, inclusive após edição para ABONA | A base descarta zero, conservando o previsto de 11h e saldo −6h. `app/relatorios/tests/test_lavratura_parcial.py:140-162` |
| Lavra legada, dia sem ata e recorte misto | `None` | Controles da semântica preexistente. `app/relatorios/tests/test_lavratura_parcial.py:164-190` |
| Folga coberta originalmente zerada | Causa `sem_escala` | A base classifica como `afastado`. Há prova pela grade e pelo cartório real. `app/folha/tests/test_abono_le_catalogo.py:76`, `app/ponto/tests/test_abono_a4_portas.py:131-147` |
| Jornada SUPRIME com órfã | `sem_previsao_escala` | Controle da precedência nos dois ramos. `app/folha/tests/test_abono_le_catalogo.py:115-137` |
| Cadastro real, v5 → v6 → SUPRIME | 660/660 → 660/0 → 0/0 | A prova anterior dependia da faixa artificial. A prova atual também exige a chave de abono zero ao final. `app/ponto/tests/test_abono_le_catalogo.py:58-83,102-169` |

### D7 — provas pela porta real

- **Lote integral:** dois dias de INSS, 1.320 previstos e abonados antes da v6. Após o lote, zero previsto, zero abono, zero dias previstos, causa `afastado` e duas linhas diárias zeradas. Segunda passada compara mensal, DiaPago e células integralmente. `app/ponto/tests/test_abono_a4_portas.py:52-92`.
- **Transição unitária:** acrescentada prova do estado intermediário 660/660 e da sua recomposição pelo lote seguinte. `app/ponto/tests/test_abono_a4_portas.py:65-96`.
- **B3:** provas de setembro v1, outubro v4, novembro e posteriores v6, antes e depois da entrega. Prova adicional de preservação do mensal e DiaPago da 09 guardada. `app/ponto/tests/test_abono_a4_portas.py:97-129`.
- **F5:** cobrança encerrada pelo admin, com `resolvido_em` preenchido e ausência de fato novo conferida pela autoridade existente. O teste exige mudança da impressão, zero emissões e igualdade do estado dos chamados. `app/ponto/tests/test_abono_a4_portas.py:185-215`.

B3 e a proteção de F5 são controles de regras existentes. A expectativa em F5 se fundamenta na recusa `admin_sem_fato_novo` e no retorno de emissão vetada. O desfecho efetivo está [nao verificado]. `app/chamados/models.py:1447-1451`, `app/ponto/management/commands/detectar_ausencias.py:750-752`.

## 3. Censo dos leitores

| Leitor | Consequência conferida no código |
|---|---|
| Cartório | Efeito e versão permanecem insumos da impressão. A validação precede a lavra. `app/ponto/services/cartorio.py:592-593,814-815,1420-1434,1506,1652` |
| Fechamento | Soma valores de abono e realizado. Conta dias pelas chaves de **previsto**, das quais SUPRIME continua excluído. `app/ponto/services/fechamento.py:1323-1326,1345-1348` |
| Escritor do DiaPago | A chave de abono zero cria a linha diária pela porta existente. `app/ponto/services/dia_pago.py:318-323` |
| Retrato da exportada | A união dos mapas determina as datas retratadas e permite materializar SUPRIME. `app/ponto/services/dia_pago.py:528-555` |
| Conferência da folha | Soma os valores do mapa correspondente. `app/folha/porta_export.py:145-150` |
| Prontidão ao vivo | Soma previsto, abono e realizado. `app/folha/export.py:1272-1283` |
| Soma da competência | Agrega os campos das linhas lavradas. `app/ponto/services/dia_pago.py:614-634` |
| Dias abonados | Filtra `minutos_abonados__gt=0`. Portanto a nova linha zerada fica fora da contagem. `app/ponto/services/dia_pago.py:757-777` |
| Cartão | Consome a soma e a prova de zero, aplicando os totais antes de calcular o saldo. `app/relatorios/cartao_pela_celula.py:143-166,340,376,397,429` |
| Causas | Exige SUPRIME sobre jornada positiva e previsto exigível zerado. `app/folha/causas.py:28-38` |
| Foto e retrato da folha | Consomem a causa materializada. `app/ponto/services/fechamento.py:1342`, `app/folha/export.py:1244`, `app/folha/retrato_folha.py:295,432,1185` |

**Contagem de chaves:** no censo fechado, a união em `retratar_exportada` usa as chaves para materializar dias. A quantidade de dias abonados é determinada pelo filtro de valor positivo em `dias_com_abono`. `app/ponto/services/dia_pago.py:529,769`.

### Chamadores de `julgar_colab`

| Chamador | Tratamento da nova exceção |
|---|---|
| `processar_cartorio` | Linha própria de recusa e continuação para o próximo colaborador. `app/ponto/management/commands/processar_cartorio.py:70-82` |
| `julgar_celula` | Propaga pela transação da seleção unitária. O tratamento da precedência também reconhece a exceção nominalmente. `app/ponto/services/cartorio.py:2527-2551` |
| `rejulgar_furos_do_vinculo` | Propaga ao chamador. `app/escala/regua_defesa.py:690-692` |
| `celula_veredito_velho` | Propaga e desfaz a transação do ensaio. `app/ponto/management/commands/celula_veredito_velho.py:158-198` |
| `lavrar_status_competencia` | Propaga e interrompe o comando. `app/ponto/management/commands/lavrar_status_competencia.py:56-57` |

## 4. Mutantes para o Code

Os dez mutantes seguintes estão descritos para execução individual. A morte efetiva de cada um permanece [nao verificado].

**M1 — Retirar a recusa do ramo sem batida.**

Teste que deve morrer: `test_inativacao_recusa_sem_batida`, `app/ponto/tests/test_abono_le_catalogo.py:193`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@
     if adesao is None:
-        _validar_efeitos_da_lavra()
         _chamados_nb = cache(lambda: chamados_que_falam_de_batida(c))
```

**M2 — Retirar a recusa do ramo com batida.**

Teste que deve morrer: `test_inativacao_recusa_com_adesao`, `app/ponto/tests/test_abono_le_catalogo.py:196`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@
         return  # HX-CARTORIO-NB-IDEM
-    _validar_efeitos_da_lavra()
     chs = chamados_que_falam_de_batida(c)
```

**M3 — Aceitar parcial SUPRIME.**

Teste que deve morrer: `test_desconta_600_e_suprime_parcial_recusada`, `app/ponto/tests/test_abono_le_catalogo.py:199`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@
-            if efeito == SUPRIME and dia.get('cobertura_parcial'):
-                raise EfeitoAusenciaRecusado(f'SUPRIME parcial: {tipo} em {cel.data}')
```

**M4 — Eliminar a evidência diária de SUPRIME.**

Testes que devem morrer: `test_suprime_deixa_zero_explicito_e_desconta_nao_deixa_abono`, `app/folha/tests/test_abono_le_catalogo.py:94`, e `test_lote_inss_recompoe_mensal_e_diapago_e_e_idempotente`, `app/ponto/tests/test_abono_a4_portas.py:91`.

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@
-        if _suprimido:
-            abono.setdefault(_k, 0.0)
-        elif _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
             abono[_k] = abono.get(_k, 0.0) + (_pv - _coberto)
```

**M5 — Contar zero como dia abonado.**

Teste que deve morrer: `test_suprime_batido_conserva_horas_trabalhadas`, `app/ponto/tests/test_abono_le_catalogo.py:217`.

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@
     linhas = DiaPago.objects.filter(colaborador=colab, versao=versao,
-                                   tipo=DiaPago.TIPO_DIA, minutos_abonados__gt=0)
+                                   tipo=DiaPago.TIPO_DIA)
```

**M6 — Cartão descarta todo zero.**

Teste que deve morrer: `test_suprime_lavrado_com_batida_imprime_zero_e_saldo_positivo`, `app/relatorios/tests/test_lavratura_parcial.py:140`.

```diff
--- a/app/relatorios/cartao_pela_celula.py
+++ b/app/relatorios/cartao_pela_celula.py
@@
     _prev = _f('minutos_previstos') / 60 if _f('minutos_previstos') else None
-    if s.get('minutos_previstos') == 0:
-        from ponto.services.dia_pago import previsto_zero_lavrado
-
-        if previsto_zero_lavrado(colab, periodo=periodo, competencia=competencia):
-            _prev = 0.0
```

**M7 — Cartão imprime zero mesmo sem testemunha.**

Testes que devem morrer: `test_lavra_antiga_e_dia_sem_ata_conservam_previsto_desconhecido` e `test_recorte_misto_e_ajuste_sem_testemunha_conservam_none`, `app/relatorios/tests/test_lavratura_parcial.py:164,176`.

```diff
--- a/app/relatorios/cartao_pela_celula.py
+++ b/app/relatorios/cartao_pela_celula.py
@@
-    _prev = _f('minutos_previstos') / 60 if _f('minutos_previstos') else None
+    _prev = _f('minutos_previstos') / 60
```

**M8 — Afastado sem jornada original positiva.**

Testes que devem morrer: `test_matriz_D7_e_igualdade_foto_ao_vivo`, `app/folha/tests/test_abono_le_catalogo.py:56`, e `test_folga_coberta_por_suprime_sem_jornada_e_sem_escala`, `app/ponto/tests/test_abono_a4_portas.py:131`.

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@
     if not any(d.get('tipo_dia') == 'ausencia' and d.get('ausencia_efeito') == SUPRIME
-               and (d.get('minutos_previstos') or 0) > 0
                for d in uteis):
```

**M9 — Retirar a precedência da órfã nos dois ramos.**

Teste que deve morrer: `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa`, `app/folha/tests/test_abono_le_catalogo.py:115`.

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@
-        if com_orfa:
+        if com_orfa and not afastado:
             return dict(base, causa='sem_previsao_escala',
@@
-        causa = 'sem_previsao_escala' if orfas else 'afastado' if afastado else 'sem_escala'  # (i)
+        causa = 'afastado' if afastado else 'sem_previsao_escala' if orfas else 'sem_escala'  # (i)
```

**M10 — Retirar o tratamento da exceção nova do lote.**

Teste que deve morrer: `test_recusa_primeiro_colaborador_e_lote_continua`, `app/ponto/tests/test_abono_a4_portas.py:149`.

```diff
--- a/app/ponto/management/commands/processar_cartorio.py
+++ b/app/ponto/management/commands/processar_cartorio.py
@@
-            except EfeitoAusenciaRecusado as exc:
-                self.stderr.write(f'{prefix}[EFEITO-AUSENCIA-RECUSADO] colab={cid}: {exc}')
-                continue
```

Para as provas complementares das regras preservadas, os mutantes correspondentes são antecipar o horizonte v6 à competência 10, retirar a guarda da 09 e apagar a recusa `admin_sem_fato_novo`. Os testes correspondentes estão em `app/ponto/tests/test_abono_a4_portas.py:97,110,185`. A execução permanece [nao verificado].

## 5. Pendências de certificação

- RED de cada caso na base, pelo motivo funcional esperado, e morte de cada mutante [nao verificado].
- Recomposição pós-commit, igualdade da segunda passada, cinco horas trabalhadas e proteção F5 pela execução Django [nao verificado]. [nao verificado]
- Suite inteira e aprovação do opus [nao verificado]. [nao verificado]
- Impacto efetivo por colaborador, rubrica, TXT e eventual reabertura em produção [nao verificado].

O dado raspado informa zero empresas entregues nas competências 10/2026 a 01/2027 e nenhuma parcial SUPRIME no universo medido. O estado posterior à sonda permanece [nao verificado]. `x_4_medida_prod.txt:33-36,38-98`.

**LEI-AKITA:** origem=`app/ponto/services/cartorio.py::_julgar_colab_corpo` e `app/ponto/services/dia_pago.py::por_dia_da_grade`, testemunha=efeito lavrado na ata, RED=casos da seção 4 de x_2, quem-mais-le=fechamento, retrato, porta_export, export, causas, cartão, juizes novos=0, padrao=juiz unico.

Perguntas de lei: **0**.

## 19/12 08:45 · sessao 60fb5d15e191 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes, Ruff e suite | onde: app/ponto/tests/test_envio_justificativa_unico.py:384.

## 1. Cura

- Escala real de 19h às 7h, jornada de 660 minutos, criada antes da entrada nos dois R13. `app/ponto/tests/test_envio_justificativa_unico.py:361`.
- Saída informada e asserção ajustadas para 7h do dia seguinte. `app/ponto/tests/test_envio_justificativa_unico.py:366,380`.
- Lavra explícita da célula antes do envio, com verificação do carimbo e da cobrança viva. `app/ponto/tests/test_envio_justificativa_unico.py:394-398`.
- Escala e cenário isolados pelo atomic de cada subTest, com rollback ao final. `app/ponto/tests/test_envio_justificativa_unico.py:389,406,417,445`.

**Decisão adicional:** no R13 sem cobrança, os casos com entrada usam o relógio às 8h do dia seguinte. O turno permanece dentro da margem de quatro horas, preservando a premissa de ausência de cobrança antes do envio. `app/ponto/tests/test_envio_justificativa_unico.py:412-427`, `app/ponto/turnos.py:1966-1998`.

## 2. Conferência dos 24 subTests

Os dois R13 conservam quatro estados terminais e três portas cada. `app/chamados/catalogo/motor.py:30-31`, `app/ponto/tests/test_envio_justificativa_unico.py:387-388,413-414`.

| Porta | R13 com cobrança | R13 sem cobrança |
|---|---|---|
| App | Sem batida, o cartório segue pelo ramo sem adesão. | O serviço cria o envelope do dia. |
| Web por dia | Mesmo ramo sem adesão. | Cria e reutiliza o envelope pela data. |
| Web por entrada | Escala real e célula lavrada sustentam a cobrança existente. | A margem do turno aberto permite lavrar a célula antes da emissão de cobrança. |

Fundamentação em `app/ponto/services/cartorio.py:1426-1434,1555,2141-2165`, `app/ponto/services/justificativa.py:105-120` e `app/ponto/turnos.py:2074-2091`.

O envelope de justificativa pertence a um módulo fora do universo de cobranças de batida. `app/chamados/catalogo/furo_modulos.py:15-16`.

A permanência da cobrança viva e a reutilização do envelope continuam exigidas pelas asserções. `app/ponto/tests/test_envio_justificativa_unico.py:377,434-444`. Resultado em execução [nao verificado].

## 3. RED-CERTO e mutantes da c15

Pela leitura, os quatro mutantes continuam cobertos.

| Mutante | Asserção que deve matá-lo |
|---|---|
| M1 — Remover a exigência de origem viva para recusar divergência | Sucesso do envio nos dois R13. |
| M2 — Remover a recusa de origem viva divergente | Recusa e estado preservado no R8/E4. |
| M3 — Sobrescrever a origem encerrada | Conservação do PK da origem. |
| M4 — Suprimir o apontamento para J | Igualdade do ponteiro persistido com o PK da J. |

Respectivamente, `app/ponto/tests/test_envio_justificativa_unico.py:369,429`, `:343-346`, `:375` e `:376`.

Mutante do cenário: retirar a chamada a `gerar_escala` da linha 361, mantendo a lavra e a asserção de cobrança viva. O RED esperado é a cobrança encerrada no R13 web com entrada.

Morte dos mutantes e RED em execução [nao verificado].

## 4. Entrega

- Diff restrito a `app/ponto/tests/test_envio_justificativa_unico.py`, com 29 adições e 6 remoções.
- AST válida, `git diff --check` aprovado e todas as asserções preexistentes preservadas por comparação estrutural. `app/ponto/tests/test_envio_justificativa_unico.py:349-445`.
- Django, GREEN, suite e Ruff [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/tests/test_envio_justificativa_unico.py, testemunha=célula do dia lavrada (:395,424), RED=R13 web com entrada, quem-mais-le=0, juizes novos=0, padrao=escritor unico.

## 19/12 08:44 · sessao 9317bb730f2a · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 11 | proximo: selar a borda financeira e a tipagem do turno vivo | onde: app/ponto/janelas.py:12

Os dois bloqueios da n1r foram resolvidos nos contraexemplos originais. A árvore atual apresenta dois outros problemas alcançáveis por portas de produção. `app/ponto/turnos.py:1553-1572,2398-2401`, `app/ponto/janelas.py:12-20`.

A identidade Git da cópia está [nao verificado]. A comparação com a MAIN utiliza o lado anterior do diff x_1 fornecido.

## Bloqueios anteriores de x_5

| Bloqueio | Veredito | Teste que morde | [nao verificado]
|---|---|---|
| Fecho financeiro recusado pelo histórico | **Resolvido.** A ausência de segmento já não autoriza o fecho. | Dissensos de 870 e 1.050 min, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:533,619`. M1 e M3 morrem no placar x_10. |
| Tentativa sem PK recebe outro dia depois de gravada | **Resolvido.** A composição saiu e a identidade sem PK funciona dentro do julgamento local. | R4 e controle contínuo, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389-423`. M1, M2 e M3 morrem no placar x_10. |

A origem das duas curas está em `app/ponto/turnos.py:184-186,1536-1572,2040-2044`.

## BLOQUEIA 1 — A borda financeira perde um fecho autorizado

O próprio teste de duração fornece o contraexemplo. Vínculo contínuo de 21:30–05:42, E em D às 23:00 e S em D+2 às 01:00. O par de 1.560 minutos fecha com aviso. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651-666`.

Coloque D em 20/10, último dia da competência com corte 21.

| Porta | Resultado deduzido |
|---|---|
| Histórico | Fechado em 20/10. `app/ponto/turnos.py:3252-3320`. |
| Espelho da competência 10 | A carga termina em 21/10 às 23:59:59. A S fica fora. `app/ponto/services/espelho.py:1080-1081`. |
| Fechamento mensal | Aplica o mesmo limite e ainda recorta a fatia em D+1. `app/ponto/services/fechamento.py:869-870,318,395-396`. |
| C9 | Pode publicar o par fechado, pois lê o histórico. `app/ponto/services/teto_na_lista.py:59-78`. |

A porta financeira recebe somente a E. O adaptador produz período aberto, sem duração trabalhada pelo cálculo ordinário. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:3045-3050`.

**MAIN:** separava esse par de 1.560 minutos pelo teto de 732. A divergência entre o fecho histórico autorizado e a apuração nasce nesta obra. `app/ponto/turnos.py:1453-1489`, lado anterior de x_1.

**Classificação:** BLOQUEIA por descumprimento de D5, com produtor financeiro. O controle existente verifica o limite pelo histórico e precisa alcançar o fechamento da competência. Execução do contraexemplo e incidência na frota [nao verificado].

## BLOQUEIA 2 — O DNA do turno vivo altera a tipagem fora da classe autorizada

Contraexemplo estático, com vínculo diurno contínuo 08:00–17:00, DNA correspondente, sem pausa e sem ata interveniente.

- E às 04:00, S às 17:01. Vão de 781 minutos, teto de 780. O histórico conserva a separação. `app/ponto/turnos.py:73-89,1453-1493`.
- Na MAIN, o turno vivo passava os marcos do template, sem mapa diário. O par fechava pelo envelope de 26 horas. Na árvore atual, a alimentação diária faz o turno vivo separar também esse par diurno. `app/ponto/turnos.py:2398-2401`, lado anterior de x_1.
- Às 20:30, a entrada aberta ainda está dentro da margem de expiração de quatro horas. A presença passa a responder verdadeiro e a próxima E recebe sugestão S. `app/ponto/turnos.py:2054-2083,2651-2656`.
- Os dois kernels da API substituem o tipo informado pelo tipo sugerido e encaminham esse tipo à gravação. `app/api/views.py:575-584,660`, `app/api/views_core.py:558-567,648`.

**MAIN:** nesse contraexemplo o turno vivo estava fechado e a próxima entrada recebia E. A mudança alcança cadastro diurno, fora da classe autorizada em x_7.

**Classificação:** BLOQUEIA por regressão na tipagem de produção. O RED deve cobrar presença, sugestão e tipo efetivamente gravado. Execução e incidência real [nao verificado].

## 1. GUARDA

**D1 cumprida na materialização.** A condição exige:

- Uso exclusivo das duas pontas.
- Os dias das duas peças, o dia do fecho e os dias civis de todas as marcas.
- Um mesmo dono presente em cada dia do intervalo inclusivo.
- Pertencimento ao segmento, quando fornecido.

`app/ponto/turnos.py:1536-1569`.

A troca A→B→A e o dia intermediário sem dono são recusados. Os testes correspondentes mordem M5. O controle R5 preserva o fecho legítimo dentro de A e morde M6. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457-479,631-649`, placar x_10.

A insuficiência encontrada está na carga financeira do BLOQUEIA 1. Não depende de afrouxamento da guarda.

## 2. ALIMENTAÇÃO

O dono sai de `vinculo_do_dia`, diretamente ou através de `vinculos_dos_dias`. A otimização pela geradora carregada também consulta a mesma juíza, inclusive para verificar sua vigência. `app/escala/utils.py:85-143`, `app/escala/alimentacao.py:281-298,346-371`.

| Porta | Transporte conferido |
|---|---|
| Histórico | Papéis compartilhados pelos segmentos. `app/ponto/turnos.py:1987,2040`. |
| Fatia financeira | Papéis conservados no contexto do ato. `app/ponto/services/fechamento.py:404-417`, `app/ponto/juiz_batida.py:201-208`. |
| Dia do motor | DNA reutiliza o carregador do ato. `app/escala/utils.py:163-169`, `app/ponto/motor_calculo_v2.py:983-985`. |
| Motor partido | A reconstrução do DNA perde o atributo. O mapa de papéis alimentado o conserva. `app/ponto/motor_calculo_v2.py:523-554`. |
| Turno vivo | Recebe ambos os mapas. `app/ponto/turnos.py:2390-2401`. |

Existe uma perda residual no partido sem células alimentadas, inclusive no vigia de produção. A guarda recusa o aviso nessa situação, conforme D5. `app/ponto/management/commands/vigiar_motor_autoridade.py:57-65`, `app/ponto/motor_calculo_v2.py:906,523-554`, `app/ponto/turnos.py:1558-1559`. Fila 9.

## 3. SEM MAPA

A exceção pura exige ausência de segmento, ausência do carregador de donos e todas as marcas sem atributo `colaborador_id`. `app/ponto/turnos.py:1556-1559`.

A `Batida` ORM possui esse atributo. A tentativa sem PK também o recebe expressamente. `app/ponto/models.py:27`, `app/ponto/turnos.py:3169-3173`.

Há objetos sintéticos em produção, mas o caminho conferido de simulação passa pela grade e pelo histórico alimentado. `app/ponto/services/simular_dia.py:5-7,26-33`, `app/escala/utils.py:1655-1660`.

Nenhum produtor que alcance indevidamente a exceção pura foi identificado. Prova exaustiva de inalcançabilidade [nao verificado].

## 4. `__bool__` DO MAPA DE PAPÉIS

Dois efeitos encontrados:

- O mapa vazio sobrevive ao `or None` do motor partido. É a cura exigida em D4. `app/ponto/turnos.py:1620-1627`, `app/ponto/motor_calculo_v2.py:548-554`.
- `_papel_da_ata` passa pela busca do minuto mesmo quando o mapa contém zero papéis. O `get()` devolve `None` e a resposta para marcas válidas continua `(None, False)`. `app/ponto/turnos.py:873-894`.

O teste do partido compara expressamente o mapa vazio e exige fecho contínuo e separação na troca. M7 morre exclusivamente nesse teste segundo x_10. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.

## 5. TURNO VIVO

Além do BLOQUEIA 2, a alteração alcança:

- Presença e sugestão da próxima batida. `app/api/views.py:314-315`.
- Sequência gravada da jornada. `app/ponto/turnos.py:2549-2552`, `app/api/views.py:560`.
- Posto efetivo utilizado pelo geofence. `app/ponto/services/geofence.py:219-224`.
- Motivos de entrada sem saída e saída sem entrada. `app/api/views.py:621-650`.

**A batida de chão continua sem barreira por turno aberto.** As anomalias conduzem à gravação, a regularização obrigatória permanece falsa e a guarda de competência exclui fato de chão. As colisões seguem pela regra existente. `app/api/views.py:335-337,621-675`, `app/ponto/registro_batida.py:202-227`.

Teste integrado do POST com o novo comportamento do turno vivo [nao verificado]. [nao verificado]

## 6. MESMA RESPOSTA

| Caso | Cobertura conferida |
|---|---|
| R4 separado | Histórico, motor, dia do motor, espelho, tentativa e turno vivo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389-406`. |
| R5 contínuo | Histórico, motor e espelho fechados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631-649`. |
| Troca artificial de col129 | Acrescenta C9 e marca gravada com ata. `app/ponto/tests/test_teto_vira_aviso.py:604-652`. |
| Histórico `[d,d]`, competência e mês civil | Julgamento precede o recorte. Há selo de invariância. `app/ponto/turnos.py:3312-3320`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:183-192`. |

A igualdade universal das portas não está cumprida, conforme BLOQUEIA 1. O C9 de um par separado também exige a presença das duas peças no recorte, conforme fila 8.

## 7. DINHEIRO

O par de referência, 17:30–06:30, com janela ativa e sem decisão, possui os seguintes gabaritos:

| Parcela | Minutos |
|---|---:|
| Vão bruto | 780 |
| Pendência antes/depois | 240 + 48 |
| Base da HE | 492 |
| Intrajornada indenizada | 60 |
| HE comum | 0 |
| HE100 de feriado, quando devida pelo ciclo | 432 |

`app/ponto/tests/test_teto_vira_aviso.py:812-838`.

O caminho de produção foi conferido:

- **Fechado:** o adaptador entrega E/S e o motor aplica janela de HE e rubricas. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:1878-1973,3045-3096`.
- **Separado:** a E gera período aberto, a S gera anomalia. `app/ponto/adaptador_motor.py:60-86`.
- **Diária:** recebe os períodos e seu mapa de jornada. Soma e grava as rubricas. `app/ponto/services/fechamento.py:1462-1475`, `app/ponto/services/dia_pago.py:197-210,394-395`.
- **Mensal:** grava o resultado calculado. `app/ponto/services/fechamento.py:1417-1447`.
- **TXT:** lê o mensal e emite eventos por rubrica. A pendência sem decisão pode reter o colaborador quando a trava está ativa. `app/folha/export.py:824-854,1109-1147`.

**Exportada pode ter o gravado tocado**, pelo regime vigente da L-113. Há trilha e publicação da diferença ao DP. A guarda específica da 09 permanece. `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-54,613-625,754-765,1559-1560`.

A medida financeira das competências 10–12 permanece na etapa separada determinada pelo usuário. Resultados reais, rubricas exportadas e impacto líquido [nao verificado].

## 8. CONSULTAS

O histórico e o lote de presença reutilizam candidatos já fornecidos. A verificação diária usa a juíza pura. `app/ponto/turnos.py:2007-2016,2519-2539`, `app/escala/utils.py:102-109`.

A fatia financeira ganhou carga adicional por colaborador/fatia nos candidatos cujo aviso depende de dias fora da competência. É uma carga em lote das bordas, memorizada, e não uma consulta individual para cada dia. Fila 10. `app/escala/utils.py:111-120,138-141`.

Selos encontrados:

- Partido alimentado: zero cargas adicionais e zero consultas dentro do ato. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:443-451`.
- Motor direto: uma carga de vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:644-649`.
- Presença em lote: `app/ponto/tests/test_colabs_em_turno_stored.py:46-59`.
- Escrita da batida: `app/ponto/tests/test_selo_chokepoint_escrita.py:380-415`.

O selo de presença citado utiliza entradas abertas, sem exercitar a nova carga de donos de um candidato a fecho. Contagens completas [nao verificado].

## 9. RETIRADA E TESTES [nao verificado]

A busca por `_compor_fechos_adiados`, `fechos_adiados` e `_declara_separado_pelo_teto` não encontrou referências Python remanescentes. A catraca registra os símbolos atuais. `_pks_do_turno` conserva consumidores próprios. `app/core/tests/test_medida_turno_do_par.py:135-192`, `app/ponto/turnos.py:2242-2278`.

As mudanças de gabarito conferidas têm correspondência com a regra autorizada:

| Asserção alterada | Motivo |
|---|---|
| R4 e templates diferentes | Separar na troca de vínculo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:515-531`. |
| Duas órfãs | Preservar as três marcas e o carimbo E–S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:570-582`. |
| Três vínculos | Recusar composição apesar da concordância geométrica. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:601-608`. |
| COL129 puro | Fecho autorizado pela exceção geométrica. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`. |
| Lista C9 sem vínculo | Separado, com controle positivo de vínculo contínuo. `app/ponto/tests/test_col129_teto_vira_lista.py:74-108`. |
| Fixture col129 e misto | Continuidade dentro do noturno e teste próprio da troca artificial. `app/ponto/tests/test_teto_vira_aviso.py:500-523,604-652,868-872`. |
| Col879 puro | Véspera aberta permite aviso. O caso financeiro real representado conserva a separação autorizada em x_8. `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`, `app/ponto/tests/test_teto_vira_aviso.py:693-757`. |

O placar fornecido registra 89 testes verdes no controle, 14 falhas no RED e todos os nove mutantes mortos. A suíte integral na cópia está [nao verificado]. [nao verificado]

## 10. CLASSES DE REPROVAÇÃO

- **Segundo juiz:** nenhuma nova autoridade independente para escolher o dono foi encontrada. `app/escala/utils.py:95-131`.
- **Segundo escritor:** materializador único do aviso e escritor histórico do snapshot. `app/ponto/turnos.py:1177-1181,1567`, `app/ponto/services/teto_na_lista.py:101-108`.
- **Relógio fora da borda:** a guarda acrescentada utiliza dias das marcas e respeita a alimentação histórica cortada por `ate`. `app/ponto/turnos.py:1553-1566,3248-3275`.
- **Derivação paralela do dia:** o materializador recebe o dia julgado. A herança financeira anterior permanece, conforme fila 11. `app/ponto/turnos.py:1179-1181`, `app/ponto/motor_calculo_v2.py:2665-2707`.

## Fila consolidada

| FILA | Contraexemplo e relação com a MAIN |
|---|---|
| 1 | Reparear as mesmas instâncias com cadastro corrigido apaga o carimbo retido antes. Mutação nova. Consumidor que conserve simultaneamente ambos os resultados [nao verificado]. `app/ponto/turnos.py:1311-1312`. |
| 2 | Falha de um colaborador permite gravar snapshot parcial antes da saída com erro. Herdado. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`. |
| 3 | Véspera 23:00–01:30, civil 04:00–06:00, E00:00/S08:00. C9 pode apresentar teto civil no dia da véspera. Herdado. `app/ponto/turnos.py:208-221,309-322,1453-1491`. |
| 4 | Excesso de um segundo pode aparecer como 732/732 minutos. Arredondamento herdado. `app/ponto/turnos.py:221,1455-1458`. |
| 5 | Universo da lavra e lista filtrada por empresa possuem contagens distintas, conforme seus escopos. Herdado. `app/ponto/services/teto_na_lista.py:48-92`, `app/escala/services/cadastro_realidade.py:1078`. |
| 6 | Envelope do plantão de 26 h no motor versus 14 h no histórico. Parâmetros herdados, agora alcançam a guarda da cauda. `app/ponto/turnos.py:1185,1470-1478`, `app/ponto/motor_calculo_v2.py:827,3810`. |
| 7 | R3 perde S1, R6 perde S2 e o controle concorrente conserva E duas vezes. Herança da MAIN. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:506-513,584-599,684-700`. |
| 8 | E aberta em D e S órfã em D+1 produzem C9 na consulta ampla, mas o recorte `[D,D]` exclui a órfã. Herdado. `app/ponto/turnos.py:208-211,3316`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`. |
| 9 | Partido sem células no vigia perde o dono ao reconstruir DNA. Conserva separação, como a MAIN. `app/ponto/management/commands/vigiar_motor_autoridade.py:57-65`, `app/ponto/motor_calculo_v2.py:523-554`. |
| 10 | E17:30 no último dia da competência e S06:30 no seguinte podem exigir carga adicional de vínculos por colaborador/fatia. Novo custo, limitado às bordas candidatas. `app/escala/utils.py:111-141`. |
| 11 | E14:00/S04:30, seguida de E05:00/S08:00. O histórico conserva o segundo par em D+1, mas a herança financeira de seis horas pode atribuí-lo a D após o novo fecho do primeiro. Mecanismo herdado, novo alcance. Remetido ao motor v3 conforme x_8. `app/ponto/tests/test_teto_vira_aviso.py:654-691`, `app/ponto/motor_calculo_v2.py:2665-2707`. |

## Dado de produção

O trecho visível de x_9 confirma a geometria noturna dos pares apresentados de col129 e o teto de 732 minutos. Os identificadores dos vínculos de cada dia não estão no recorte visível, que termina durante o registro de 29/11. A continuidade efetiva dos 19 pares está [nao verificado].

**Veredito final:** os dois bloqueios originais estão curados. A borda de 26 horas da apuração e a regressão de tipagem diurna impedem o verde desta fatia. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:2398-2401`, `app/api/views.py:575-584`.

Conferência exclusivamente por leitura. Nenhum arquivo criado, editado ou apagado.

## 19/12 08:40 · sessao 7d08eb26531f · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar RED, M1–M3 e suíte | onde: app/ponto/tests/test_regen_previsto_exato_orm.py:41

## Cura entregue

- Auxiliar único que descobre a sequência com `pg_get_serial_sequence` e aplica `setval` com `GREATEST` entre o maior PK gravado e o valor atual da sequência. (`app/ponto/tests/test_regen_previsto_exato_orm.py:41-52`)
- Chamadas pelos escritores de Empresa e Colaborador, abrangendo também o PK 936. (`app/ponto/tests/test_regen_previsto_exato_orm.py:35`, `:58`, `:113`)
- PKs fixos e asserções existentes preservados.

## RED determinístico

Teste novo em `app/ponto/tests/test_regen_previsto_exato_orm.py:151-179`.

| Sequência preparada | Falha esperada sem a cura |
|---|---|
| Colaborador = 611 | Colisão no PK 612 |
| Colaborador = 934 | Colisão no PK 935 |
| Empresa = 1 | Colisão no PK 2 |
| Ambas adiantadas | Recuo detectado pelas asserções com M3 |

O teste chama o próprio `setUp` e reutiliza `SeloL092Test.setUpTestData`, a mesma rotina envolvida no erro original. (`app/ponto/tests/test_regen_previsto_exato_orm.py:175-178`)

## Mutantes para certificação

**M1 — retirar o avanço de Colaborador.** Deve morrer nos subtestes 611 e 934 (`:168-176`).

```diff
--- a/app/ponto/tests/test_regen_previsto_exato_orm.py
+++ b/app/ponto/tests/test_regen_previsto_exato_orm.py
@@ -55,5 +55,4 @@
     def _colaborador(cls, pk, cpf, empresa):
         colaborador = Colaborador.objects.create(pk=pk, cpf=cpf, empresa=empresa, nome=f'Fixture {pk}',
                                                data_admissao=date(2025, 1, 1), matricula_hasner=1000 + pk)
-        cls._avancar_sequencia(Colaborador)
         return colaborador
```

**M2 — retirar o avanço de Empresa.** Deve morrer no subteste com sequência em 1 (`:168-176`).

```diff
--- a/app/ponto/tests/test_regen_previsto_exato_orm.py
+++ b/app/ponto/tests/test_regen_previsto_exato_orm.py
@@ -35,1 +35,0 @@
-        self._avancar_sequencia(Empresa)
```

**M3 — retirar `GREATEST`.** Deve morrer no caso das sequências adiantadas (`:177-178`).

```diff
--- a/app/ponto/tests/test_regen_previsto_exato_orm.py
+++ b/app/ponto/tests/test_regen_previsto_exato_orm.py
@@ -48,5 +48,4 @@
             cursor.execute(
-                f'SELECT setval(%s::regclass, GREATEST((SELECT MAX({coluna}) FROM {tabela}), '
-                f'(SELECT last_value FROM {sequencia})))',
+                f'SELECT setval(%s::regclass, (SELECT MAX({coluna}) FROM {tabela}))',
                 [sequencia],
             )
```

## Verificação

Sintaxe Python compilada em memória e `git diff --check` aprovado. Único arquivo alterado: `app/ponto/tests/test_regen_previsto_exato_orm.py`.

**Linhas não provadas por execução:**

- `:41-59` — comportamento do auxiliar no PostgreSQL.
- `:113` — avanço após criação do PK 936.
- `:151-179` — RED, cura e morte dos três mutantes.
- Suíte completa — [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_regen_previsto_exato_orm.py::setUp, testemunha=sequencia do banco, RED=sequencia em 934, quem-mais-le=0, juizes novos=0, padrao=escritor unico.

_4900 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
