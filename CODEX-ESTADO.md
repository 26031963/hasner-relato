# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 16:15** · publicado em **26/12/2026 16:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 16:15 · sessao 3b946eeb1fac · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: despachar o construtor app/ e a lista da sessao | onde: app/core/views_ia.py:950

# A. PEDIDO DO CONSTRUTOR

PAPEL: construir  
OBRA: HAIKU-OPERADOR-PERGUNTA, etapa 1, fatia 1 de 2, volta 3 de 3, a ULTIMA.  
APETITE: 1 passada, curta.  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).  
LEIA: x_1_aval.txt, x_4_intake_da_base.py e x_5_tela_e_intake_desde_a_base.patch.

ARQUIVOS: app/core/views_ia.py, app/core/ia_catalogo.py, app/core/intake.py, app/templates/core/_copiloto.html, app/core/tests/test_ia_catalogo_chat.py, app/core/tests/test_ia_catalogo_arquivo.py, app/core/tests/test_smoke_clique_ia_perguntar.py

CASO-DE-ORIGEM: o admin recebe dois candidatos, um deles sai do universo que pode ver, e ele responde com o nome completo dessa pessoa. O catálogo recusa a escolha e encerra o turno sem chamar o serviço geral. Hoje esse percurso pode chegar à chamada de `/api/perguntar/`. `app/core/views_ia.py:928-979,1019-1054`.

decisoes:

- **X-1. (1) B01 — Limite do desempate.** A sessão `pendencia_ia_catalogo_v2` guarda `pedido`, `escolhas`, `indice`, `refs` e, quando necessário, `refs_pessoas`. Faltam os nomes dos candidatos efetivamente oferecidos. Guarde, na mesma pendência do servidor, o nome cadastral associado a cada referência oferecida, na ordem em que apareceu. A sessão é mantida no banco. Não acrescente esses nomes ao histórico persistente do navegador, ao pedido do modelo ou à auditoria. `app/core/views_ia.py:905,928-935`; `app/core/ia_catalogo.py:1100-1115`; `app/config/settings/base.py:143`.

  A classificação da resposta à escolha deve acontecer antes da busca. Use estas regras:

  | Resposta com escolha aberta | Comportamento exigido |
  |---|---|
  | Número correspondente a candidato ainda visível | Resolve o candidato oferecido naquela posição. |
  | Número fora da lista, inclusive zero | Recusa no catálogo. |
  | CPF cru ou formatado | Busca exclusivamente entre as referências oferecidas ainda visíveis. Se não encontrar, recusa. |
  | Nome de candidato oferecido, completo ou parcial, sem outro assunto | Resolve exclusivamente entre os candidatos oferecidos, revalidando a visibilidade. |
  | Nome oferecido acompanhado de expressão de escolha, como «É a Maria Souza, por favor» | Mesmo comportamento da escolha nominal. |
  | Nome oferecido acompanhado de assunto novo, como «Como está a fila da Maria Souza?» | Encerra a pendência e segue o percurso anterior da pergunta nova. |
  | Nome de pessoa que nunca foi oferecida, sem CPF | Pergunta nova, conforme o aval. |

  A comparação nominal usa as palavras do nome, sem caixa, acento ou conectivos, preservando o desempate parcial existente. Identifique o nome pelas palavras dos candidatos guardados e examine o restante da frase para distinguir uma expressão de escolha de um pedido sobre outro assunto. A comparação deve funcionar mesmo que o candidato tenha desaparecido da visibilidade atual. Nome de duas letras sozinho, como `Vi`, fica fora desta volta. `app/core/busca.py:59-67,119-158`; `app/core/tests/test_ia_catalogo_chat.py:205-246`.

  Para candidato nominal oferecido que deixou de estar visível, use a frase **«Não encontrei ninguém com esse nome entre as pessoas que você pode ver.»** Para número inválido ou CPF sem candidato visível entre os oferecidos, use **«A pessoa escolhida não está entre os candidatos visíveis.»** Ambas passam por `recusar` e `_responder_catalogo`, retornando `motivo=catalogo_recusado` e `transitorio=True`. A primeira frase é a redação proposta para realizar o caso de origem do aval. `app/core/ia_catalogo.py:824-826,937-948`; `app/core/views_ia.py:942-943,964-974`.

  Reconfira `faltam_acoes` antes de consultar pessoas e mantenha `get_colaboradores_visiveis(...).filter(pk__in=refs)` como limite da resolução. Ao chamar `consultar`, mantenha o índice em desempate restrito às referências oferecidas. Preserve os filtros, o período e os demais nomes do pedido. `app/core/views_ia.py:953-979`; `app/core/ia_catalogo.py:993-1009,1060-1089`.

  **RED pela porta:** ampliar `test_escolha_revalida_visibilidade` e `test_desempate_busca_so_nas_refs_ainda_visiveis`. Obter os dois candidatos por POST real, retirar um da visibilidade do supervisor e, em pendências renovadas, responder pelo nome completo, nome com expressão de escolha, número e CPF. Incluir CPF de uma terceira pessoa que continua visível, mas nunca foi candidata, e número fora da lista. Usar `svc.assert_not_called()` sobre `_chamar_servico` em cada escolha e conferir a recusa, a auditoria e a ausência de dados da pessoa retirada. Manter os testes de escolha válida, ambiguidade parcial e pergunta nova. Ajustar a lista de chaves esperadas em `test_sessao_so_parametros_e_escolhas` para conferir o novo campo exclusivamente na sessão. `app/core/tests/test_ia_catalogo_chat.py:63-75,186-265,519-529,615-643`.

- **X-2. (2) B02 — Histórico.** Voltar a registrar a pergunta no `hxIaFio` imediatamente ao enviar. Depois, tratar o resultado do POST conforme a tabela.

  | Instante | Conteúdo de `hxIaFio` |
  |---|---|
  | Enviar | Histórico anterior mais a pergunta recém-enviada. |
  | Resposta marcada `transitorio` | Retirar exatamente aquela pergunta guardada. A resposta fica apenas no fio aberto. |
  | Resposta normal | Pergunta já guardada mais a resposta, uma vez cada. |
  | Erro de conexão do navegador | Pergunta já guardada mais a bolha de erro. |

  A remoção precisa identificar a ocorrência enviada, inclusive se houver pergunta anterior com texto igual. Conservar o formato `{q,t,c}`, o limite de 40 turnos guardados, o fio em memória de seis turnos e a restauração imediata. A saída da página antes da resposta conserva a pergunta enviada. O contrato `transitorio` existente também continua valendo para a falha do interpretador devolvida em JSON pelo servidor. `app/templates/core/_copiloto.html:140-172,214-235`; `app/core/views_ia.py:1055-1082`.

  **RED pelo navegador:** em `test_restaura_conversa_imediatamente_com_fetch_pendente`, inverter a asserção de `pendente` para exigir a pergunta nova guardada. Em `test_transitorio_fica_no_fio_e_nao_no_navegador`, exigir a pergunta durante a espera, sua retirada ao concluir e a persistência única do turno normal seguinte. Estender `test_MORDE_enter_aguarda_resposta_ou_erro_preservando_a_proxima_pergunta` para conferir `hxIaFio` após erro real do fetch e após resposta normal. Incluir pergunta repetida. Preservar `test_falha_do_interpretador_nao_grava_pergunta_pessoal` e o smoke de baixar e recarregar. `app/core/tests/test_smoke_clique_ia_perguntar.py:215-234,272-382,426-541`.

- **X-3. (3) B04 — Parâmetros da recusa parcial.** A menor alteração está na chamada de `_recorte_auditavel` em `consultar`. Para pedido recuperado da sessão no clique de arquivo, habilitar `guardado=True`, como já ocorre na recusa inicial de arquivo conhecido. O nome canônico de posto, praça ou empresa deve sobreviver à falta de uma ação. A condição pode usar conjuntamente `formato_arquivo is not None` e `dia_da_resposta is not None`, parâmetros fornecidos pela porta do arquivo a partir da sessão. Conservar a proteção contra texto arbitrário vindo de pedidos externos. Usar o escritor `_auditar` existente. `app/core/ia_catalogo.py:916-941,1012-1034`; `app/relatorios/views.py:1553-1577`.

  **RED pela porta:** ampliar `test_recusa_arquivo_conhecido_mantem_parametros_sem_nome`. Primeiro obter a URL por uma consulta autorizada com pessoa, tipo, posto nominal, período e colunas. Retirar `ver_ausencias`, mantendo `ver_cadastro`, e baixar. Depois retirar as demais ações e repetir. Ambas as recusas devem ser HTTP 403, sem arquivo, com uma linha de auditoria por tentativa e os mesmos parâmetros, inclusive posto canônico, quantidade de pessoas, período, formato efetivo, colunas, dia da resposta e ação faltante. Conferir ausência de nomes de pessoas e CPF. Manter a prova de que o leitor não é chamado. `app/core/tests/test_ia_catalogo_arquivo.py:181-201,534-560`; `app/core/ia_catalogo.py:891-907`.

  É particularmente importante preservar `test_recusas_auditam_uma_vez_com_motivo_e_parametros_seguros`, que fornece `formato_arquivo` diretamente junto de um pedido com texto arbitrário. O formato sozinho não prova a origem canônica do pedido. `app/core/tests/test_ia_catalogo.py:1123-1143`.

- **X-4. (4) B05 — Dia da conta de ausência.** Em `consultar`, estender a escolha de `dia_leitura` para usar `dia_da_resposta` também no assunto `ausencia`, inclusive quando existe período explícito. Preservar a condição atual da escala sem período. O parâmetro já é guardado na resposta e recuperado no clique, portanto basta alterar a seleção do dia entregue ao leitor. `app/core/views_ia.py:920-926`; `app/relatorios/views.py:1554-1557,1574-1575`; `app/core/ia_catalogo.py:1128-1131`.

  **RED pela porta:** montar afastamento aberto iniciado em 15/11/2026 e responder em 26/12/2026. Sem período, conferir 42 dias. Baixar PDF e CSV em 27/12 e exigir os mesmos 42 dias. Repetir para período de 01/12 a 31/12, exigindo 26 dias dentro da janela e a declaração até 26/12. Conferir também período encerrado em 20/12. Comparar resposta, abertura e linhas dos arquivos. A marca de consulta do arquivo continua indicando o dia do clique. A permissão, a visibilidade e os registros continuam sendo relidos naquele clique. `app/core/ia_catalogo.py:238-242,283-287`; `app/core/tests/test_ia_catalogo_arquivo.py:144-163,203-222,430-447,573-587`.

- **X-5. (5) B07 — Ação com anexo.** Corrigir `pede_relatorio` para que as quatro formas abaixo não contem como pedido de arquivo.

  - `o arquivo esta anexado`
  - `segue o arquivo`
  - `arquivo em anexo`
  - `com o arquivo anexado`

  A comparação deve reconhecer também a escrita acentuada e em maiúsculas. Desconsiderar a menção ao anexo apenas para decidir se há pedido de relatório. Preservar a frase original para a leitura dos campos da ação. Uma frase da base que abre uma ação continua abrindo a mesma intenção. `app/core/intake.py:212-241`; x_4 e x_5 fornecidos.

  **Tabela inteira para o teste.** Ler por código `_PEDE_ACAO` e `_GATILHOS` de x_4. O patch x_5 mostra que os dois conjuntos originais foram preservados. A matriz deve percorrer todos os verbos e todos os gatilhos individuais das sete intenções, na ordem declarada. `app/core/intake.py:145-172`.

  A extração da tabela de referência pode ser feita diretamente sobre o texto Python de x_4:

  ```python
  arvore = ast.parse(texto_da_base)
  tabela = {
      no.targets[0].id: ast.literal_eval(no.value)
      for no in arvore.body
      if isinstance(no, ast.Assign)
      and isinstance(no.targets[0], ast.Name)
      and no.targets[0].id in {"_PEDE_ACAO", "_GATILHOS"}
  }
  ```

  Conferir os valores extraídos contra as tabelas importadas de `core.intake`. Gerar a matriz do teste por iteração sobre essas tabelas, sem transcrever verbos ou gatilhos e sem introduzir dependência de Git na execução do teste. [nao verificado]

  Para cada verbo e cada gatilho, calcular a intenção esperada pela ordem e pelas guardas da base, antes de acrescentar as quatro formas. Há combinações em que a primeira intenção encontrada difere da chave do gatilho usado para montar a frase. A prova deve exigir a intenção que a base efetivamente escolheria. `app/core/intake.py:145-172,177-191,224-241`; x_4, função `intencao_da_frase`.

  **Exceção:** havendo pedido efetivo de relatório, lista ou arquivo de um dos quatro assuntos, prevalece o catálogo, inclusive quando a frase contém verbo de ação e uma das quatro menções de anexo. Preservar também os pedidos de formato e as continuações já atendidas. Exemplos de controle são «me passa o relatório de atestados da Maria» e «troque a escala do João e me dê um relatório de escalas». O segundo deve ir ao catálogo pela exceção. `app/docs/CORTES.md:2098`; `app/core/tests/test_ia_catalogo_chat.py:132-185,387-399`.

  **RED pela porta:** substituir a expectativa invertida de `test_todos_os_verbos_de_acao_com_anexo`. Cruzar a tabela integral com as quatro formas, verificar `intencao_da_frase` e realizar o POST autenticado para cada combinação reconhecida pela base. Começar cada caso com ação e proposta limpas. Montar frases com dados faltantes para conferir a intenção registrada na sessão, a resposta `intake_*` e `svc.assert_not_called()`. Incluir o caso de origem «passa para a escala 12x36 do João, o arquivo está anexado». Para a exceção, exigir chamada ao serviço e resposta do catálogo, preservando uma ação anterior aberta. `app/core/tests/test_ia_catalogo_chat.py:557-569`; `app/core/views_ia.py:317-336,463-502,1026-1054`.

leitores:

- `app/core/views_ia.py:950-979` lê a pendência de escolha, incluindo o novo nome associado à referência oferecida.
- `app/core/views_ia.py:1035-1046` lê a classificação de ação e de pedido de relatório.
- `app/templates/core/_copiloto.html:140-172,214-235` lê `hxIaFio` e o JSON de `ia_perguntar`.
- `app/relatorios/views.py:1553-1575` lê o pedido canônico e o dia da resposta guardados na sessão.
- `app/core/ia_catalogo.py:1020-1034,1128-1131` lê os parâmetros de auditoria e a referência temporal da consulta.

escritores:

- `app/core/views_ia.py:908-935` continua sendo o escritor do pedido, pendência e parâmetros do arquivo na sessão.
- `app/templates/core/_copiloto.html:144-172,214-235` grava e retira turnos de `hxIaFio`.
- `app/core/ia_catalogo.py:891-907` continua sendo o escritor único da auditoria, com `estrito=True`.

RED

- X-1: `test_escolha_revalida_visibilidade` ampliado e nova cobertura de número inválido, CPF externo e nome com assunto novo. `app/core/tests/test_ia_catalogo_chat.py:258,630`.
- X-2: restauração com fetch pendente, transitoriedade e conclusão por erro. `app/core/tests/test_smoke_clique_ia_perguntar.py:215,272,313`.
- X-3: recusa parcial comparada à total. `app/core/tests/test_ia_catalogo_arquivo.py:181,534`.
- X-4: ausência aberta baixada no dia seguinte, com e sem período. `app/core/tests/test_ia_catalogo_arquivo.py:144,430,573`.
- X-5: matriz integral de ações da base com as quatro formas e exceção de relatório. `app/core/tests/test_ia_catalogo_chat.py:132,146,557`.

ENTREGA

Primeira linha do r.md: `RESUMO: verde|vermelho|achado|bloqueia N | proximo: <passo> | onde: arquivo:linha`. Depois, uma linha por decisão, identificando arquivo, teste RED, resultado após a cura e defeito plantado que o teste pegou. Se uma decisão estiver errada diante do código, registrar a divergência com arquivo e linha. `.claude/skills/codex-e-agentes/SKILL.md:61-69`.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; outro ponto além dos cinco de app/ desta volta; alterar o chat geral, sua busca, o modelo, ponto/, folha/, migration ou o mecanismo de confirmação das ações; guardar CPF na pendência; aceitar dado médico livre na auditoria; executar suite, selo ou sonda; criar `__pycache__`; usar `py_compile`; commit; except genérico novo. Datas fixas nos testes. Texto de tela em português simples, com acento. Preservar o Proibido do V2. `app/docs/CORTES.md:2097-2108`.

# B. LISTA DA SESSÃO

## (1) B01 — Relatório de escala

**Alteração.** `mensageria/nucleo/catalogo.py:25-29,165-186`.

Na precedência de pedido de relatório, lista ou arquivo, considerar `_ASSUNTO`, que inclui escala e cadastro por termos gerais de colaborador. Hoje a comparação anterior a `_SEGUE_COMO_HOJE` usa `_ASSUNTO_DA_PESSOA`, que exclui esses termos.

Aplicar a ampliação somente à precedência do pedido de relatório. Preservar as restrições de procedimento e de assunto do chat anterior.

**RED:**

- Acrescentar «Relatório de escalas do Ponto Azul» a `test_vai_ao_catalogo`. `mensageria/nucleo/tests/test_catalogo.py:119`.
- Pela API real usada por `ApiTests._post`, exigir `catalogo=True`, um pedido de escala e nenhuma chamada a `pergunta_de_rota` ou `contexto_do_chat`. `mensageria/nucleo/tests/test_catalogo.py:182-199`; `mensageria/nucleo/views.py:145-153`.
- Preservar «relatório de HE de quem voltou de férias» no chat anterior. `mensageria/nucleo/tests/test_catalogo.py:87`.

**Frase antiga do golden ameaçada:** «qual a escala do Thiago?», caso `copiloto_homonimo`. Uma ampliação indiscriminada de `_ASSUNTO_DA_PESSOA` faria essa pergunta mudar de destino. O teste que conserva os 68 casos antigos deve continuar passando. `eval/golden.py:325-326`; `eval/test_catalogo.py:38-44`; `mensageria/nucleo/catalogo.py:184-186`.

## (5) B07 — Menção de anexo na mensageria

**Alteração.** `mensageria/nucleo/catalogo.py:27-29,170-186`.

Existe um lado da mensageria: `_LISTA` reconhece `arquiv` independentemente de ser pedido ou menção ao anexo. Desconsiderar as quatro expressões de X-5 ao avaliar a presença de pedido de arquivo. Conservar a frase original no prompt e no diário.

A proteção integral das ações da base pertence ao intake do core, que atua antes da chamada à mensageria. `app/core/views_ia.py:1035-1054`.

**RED:**

- Em `test_segue_como_hoje`, cruzar «qual a escala do Thiago?» com as quatro formas. Exigir o destino que a frase tinha sem o anexo.
- Em `test_vai_ao_catalogo`, cruzar um pedido explícito de relatório de escala com as mesmas quatro formas. Exigir catálogo.
- Repetir os controles pela API real, conferindo os respectivos caminhos com e sem carregamento de contexto geral. `mensageria/nucleo/tests/test_catalogo.py:119-127,182-199,299-303`.

## X-6. (7) B13 — Exame

**Alteração 1.** `eval/juiz.py:248-286`.

Na comparação de `periodo`, exigir `type(v) is int` para `inicio_dia`, `fim_dia`, `mes` e `ano`, inclusive nos períodos dentro de `por_assunto`, quando presentes. Preservar os formatos absolutos e `None`. O core já exige inteiros para os campos numéricos. `app/core/ia_catalogo.py:47-72,868-877`.

**RED:** ampliar `test_forma_errada_e_erro_e_nao_queda` com um período esperado de dias 13 a 22 e os valores devolvidos `13.0` e `22.0`. Exigir erro identificado por `periodo`. Conferir também `mes` e `ano` decimais equivalentes aos inteiros esperados. Confirmar que o período inteiro correto continua aceito. `eval/test_catalogo.py:89-96`; `eval/golden.py:14-18`.

**Alteração 2.** `eval/juiz.py:303-309`.

O julgamento determinístico de mudança de destino deve ocorrer quando existe `pedido` **ou** `catalogo is True`. Uma pergunta antiga marcada como catálogo sem pedido recebe `pedido_errado`, inclusive na falha do interpretador. Perguntas novas sem pedido continuam sendo erro.

**RED:** ampliar `test_pedido_vazio_tambem_mudou_de_destino` com pergunta antiga recebendo `{"catalogo": true, "motivo": "pedido_ilegivel"}`, sem chave `pedido`. Repetir com `erro_transitorio`. Exigir `pedido_errado` e que o juiz externo não seja chamado. Preservar a cobertura existente de pedido vazio. `eval/test_catalogo.py:111-125`; `mensageria/nucleo/catalogo.py:264-267`.

# C. CONTRATO ENTRE OS DOIS LADOS

Nenhum campo novo precisa atravessar a fronteira entre app/ e mensageria/. As alterações dependem destes contratos existentes.

| Campo ou comportamento | Escritor e leitor |
|---|---|
| `catalogo`, descritor dos assuntos | Core envia e mensageria lê. `app/core/views_ia.py:1050-1051`; `mensageria/nucleo/catalogo.py:241-256`. |
| `catalogo=True`, inclusive sem pedido | Mensageria devolve. Core audita e produz a resposta transitória. Eval julga o destino. `mensageria/nucleo/catalogo.py:264-267`; `app/core/views_ia.py:1068-1082`; `eval/juiz.py:303-309`. |
| `pedido.periodo` | Mensageria devolve o período. Core exige a forma válida e valores inteiros. Eval deve conferir a mesma forma. `app/core/ia_catalogo.py:47-72`; `eval/juiz.py:270-286`. |
| Menção de anexo e pedido de relatório | O significado das quatro formas deve coincidir nos dois classificadores. A ação reconhecida é resolvida pelo core e um pedido efetivo segue à mensageria. `app/core/intake.py:212-241`; `mensageria/nucleo/catalogo.py:165-186`. |
| `transitorio=True` | Contrato interno de app/, entre o servidor e o navegador. `app/core/views_ia.py:942-943`; `app/templates/core/_copiloto.html:227-234`. |

O novo campo com os nomes dos candidatos, os parâ

[truncado em 20000 de 25148 caracteres]

## 26/12 16:14 · sessao 989ca8201f2b · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: armar a fatia 1 atras do pouso do registro e despachar o brief da fatia 2 | onde: app/docs/CORTES.md:879

## DIVERGENCIA

Nenhuma demonstrada. As mudanças de ordem foram autorizadas expressamente pelo corte Ronald. Os demais portões continuam exigíveis. (`x_1_aval.txt:4-12`; `CLAUDE.md:30-33,213-217`)

## OBSERVACAO

**1. Item (1) — Ordem e moratória.** A moratória do FOCO-PRODUTO-V2 condicionava novas ferramentas a três pousos. O comboio correspondente consta no ar em 13/12, em `9a9ce8eb9`. O orquestrador recebeu autorização própria em 18/12, posteriormente ajustada pelo presente aval. Não encontrei moratória que impeça esta construção. (`app/docs/BACKLOG.md:1204,1544,3357-3359,3387`; `app/docs/CORTES.md:872,878-881,1401-1402`)

**2. Item (2) — Os 180 segundos.** A ACORDA atual toma vaga pelo titular existente em todo despacho, inclusive quando o lançador contém uma volta. Entretanto, uma reserva vencida não provoca automaticamente outro lançamento. Há dois relógios de 180 segundos:

- A idade da reserva, que determina quando ela deixa de excluir o candidato. (`bin/rc_sem_colher.py:358-368`)
- A idade da publicação do PROXIMO, que determina se a ACORDA ainda pode despachar. (`bin/rc_sem_colher.py:399-404`; `bin/acorda.py:233-245`)

Quando o segundo vence, o gatilho pode voltar à sessão. O caso de duplicação deve incluir republicação do plano após reserva sem confirmação. (`bin/rc_sem_colher.py:406-410`; `bin/tests/test_rc_sem_colher.sh:1085-1105`)

**3. Item (2) — Recuperação da identidade.** O registro em prova gera a identidade individual dentro de `lanca`, com UUID. O construtor precisa demonstrar como a reserva anterior ao lançamento reencontra essa identidade após uma queda. Deve conservar também o vínculo com a evidência da pista, pois o registro guarda o resultado da unidade local. (`x_4_registro_em_prova.py:138-168`; `bin/suite.sh:659-782`)

**4. Item (2) — Emenda documental obrigatória.** Sim, o CLAUDE.md precisa acompanhar a mudança do critério de consumo. Hoje RAIAS item 3 nomeia literalmente `logs/acorda/disparos.tsv` e o teto de 180 segundos. O Codex construtor escreve a atualização na mesma fatia, em cópia, e o opus confere no rito pétreo. (`CLAUDE.md:306-315,344-357,360-366`)

O relógio da espera única pode continuar em 180 segundos. A recuperação de uma tentativa já existente é que passa a ter outro critério. (`bin/disjuntor.py:4026-4038`)

**5. Item (2) e Proibido — Viabilidade sem tocar wrapper, Stop, suite ou volta.** Existe caminho dentro do escopo autorizado, preservando a publicação convencional dos `.rc` e os vereditos do juiz da espera. A espera atual consulta `rc_sem_colher.py` na entrada e volta a consultá-lo quando encontra `.rc` recente. O registro sozinho escreve JSONL. Se a construção retirar os `.rc` dessa porta, precisará alterar a espera do disjuntor, em `bin/disjuntor.py:4035-4038,4283-4286`. Essa retirada deve ficar fora da fatia 1. (`bin/rc_sem_colher.py:229-276`; `x_4_registro_em_prova.py:32-41,138-168`)

**6. Item (4) — Brief antecipado.** Pode largar hoje, em vaga que a ordem viva permita. A leitura antecipada dos contratos das etapas 3 a 5 já foi autorizada pelo LEITURA-LONGA-V2-1912-1945. O brief precisa conter o censo e os casos vermelhos exigidos pelo DOSSIE-ANTES-DO-CONSTRUTOR. (`app/docs/CORTES.md:984-988,1663`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`)

**7. Item (5) — Variáveis, recusas e selos.** Confirmada a passagem explícita de variáveis do ambiente do lançador mediante `--env` e `--setenv`. (`x_4_registro_em_prova.py:153-162,186-198`)

As duas recusas existem:

- SHA fora do plano. `bin/suite.sh:421`.
- Pausa ou geração superada. `bin/suite.sh:422-426`.

Os dois selos nomeados cobrem a rota e a certificação da pista. Os casos específicos de pausa anterior ao despacho, pulso de pausa e divergência de SHA estão também em `test_acorda.sh`, que deve integrar a prova. (`bin/tests/test_suite_pista_c16.sh:325-402`; `bin/tests/test_suite_rota_pista.sh:675-714`; `bin/tests/test_acorda.sh:496-518,575-594,699-711`)

A recusa da suite pode ser 71 e o resultado final da volta ser 1 se o ruff já tiver reprovado. É a precedência vigente do vermelho de prova. (`bin/volta_intermediaria.sh:88-110`)

**8. Item (5) — Pausa e vaga.** O cron de minuto existe. A pausa e o despacho compartilham `lanca.lock`, e a pausa avança a geração. (`app/config/crons.py:345-347`; `bin/acorda.py:215-245`; `bin/pausar.sh:33-41,73-92`)

A prova de queda precisa conferir a conservação da vaga enquanto a unidade transitória permanecer viva. A admissão atual entrega a lease por descritores ao executor, enquanto o registro cria outra unidade pelo systemd. (`bin/codex_admissao.py:148-164,295-306`; `x_4_registro_em_prova.py:153-162`)

**9. Item (6) — Lançadores existentes.** A ACORDA chama o `lanca.sh` indicado no plano. A sessão também pode chamar a porta canônica da volta por um lançador destacado. Portanto, a entrada pelo registro durante a semana pode ser feita nos lançadores das obras, antes do pouso do orquestrador. (`bin/acorda.py:64-79,195-205`; `.claude/skills/raias-e-pouso/SKILL.md:58-65`)

Há duas chamadas internas adicionais:

- `bin/suite.sh:269`, com `--somente-host`.
- `bin/suite_impacto.py:302-306`, com `--somente-host --volta-intermediaria`.

Ambas são partes da execução da volta. Devem continuar como chamadas internas, sob a tentativa da volta completa. (`bin/volta_intermediaria.sh:30-34`)

**10. Item (6) — Guardas de processo e raiz.** O reconhecimento de jobs vivos procura caminhos `logs/<OBRA>` no argv. O Stop confere o executável, o script declarado e o PID real. A introdução do supervisor exige preservar esses caminhos e, quando houver `ESPERANDO` com PID, declarar o processo que efetivamente corresponde ao produtor. (`bin/rc_sem_colher.py:187,465-484`; `bin/hook_stop_fila1.py:685-750`)

A suite deriva a raiz da porta chamada e exige o mesmo repositório Git para a rota de pista. A chamada da unidade deve conservar essa raiz, passando a árvore da obra como argumento da volta. (`bin/volta_intermediaria.sh:15,68-71`; `bin/suite.sh:419,560-567`)

**11. Item (6) — Corte vivo omitido.** RUNNER-QUADRO-VIVO-1912-1425 exige reescrever o `RUNNER.md` a cada colheita da ESMERIL ou da obra que a trava. O escritor continua sendo a sessão. Não há autorização para automatizar essa escrita. O plano deve preservar essa obrigação quando a colheita exigir atuação da sessão. (`app/docs/CORTES.md:966`)

Também permanece vigente a regra de executar mutantes na cadeia de preparação do opus final, preservando os casos e a prova por entrada. (`app/docs/CORTES.md:863,1037-1043`)

**12. Item (7) — Semana, leitura final e APROVA-DIFF.** A ordem é realizável. A construção pode avançar enquanto corre a semana, mas o pouso depende dela. Ao final, a candidata deve ser recomposta sobre a main vigente e receber as provas exigidas sobre a árvore que efetivamente pousará. Uma aprovação anterior só serve se continuar correspondendo ao diff e à árvore certificada. (`.claude/skills/raias-e-pouso/SKILL.md:41-50`; `.claude/skills/codex-e-agentes/SKILL.md:29-34`; `bin/disjuntor.py:2587-2634,2654-2693`)

A bateria de host do pouso permanece devida, inclusive quando a volta já pagou sua bateria. (`.claude/skills/suite-e-pistas/SKILL.md:21-26`)

**13. Proibido e Pronto.** O isolamento, a delegação aos juízes, o teto de construção e o caso de origem estão compatíveis com as regras vivas. A marca de resposta do PAREI deve usar a forma literal `RESPONDIDA por <aval/hora>`. O caso de origem precisa de RED antes da cura e de efeito real registrado após o pouso. Os números de economia ficam para o julgamento conjunto das três fatias, enquanto duplicação e acordada indevida no caso de origem continuam sendo defeitos da primeira. (`x_1_aval.txt:3-12`; `CLAUDE.md:22-33,46-49,191`; `.claude/skills/paradas-e-avais/SKILL.md:54-55`; `.claude/skills/raias-e-pouso/SKILL.md:67-71`)

## NAO VERIFICADO

- **Item (3).** O anexo x_5 permite identificar sete linhas de caminhos `/volta/r.rc`, incluindo uma superada. O universo de 131, as classificações de 57 e 36 e uma eventual inversão da ordem das portas não puderam ser integralmente demonstrados pelo recorte fornecido. [nao verificado]
- O commit `3e8bec9eb`, o pouso efetivo do registro e o resultado das reconferências posteriores aos recortes de 26/12. [nao verificado]
- Os lançadores avulsos em `logs/`, os guardas externos à cópia e eventuais efeitos reais da execução pela unidade transitória. [nao verificado]
- Selos verdes, conservação da lease em queda real e cumprimento da semana de observação. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. Esta conferência é do aval de entrada. [nao verificado]

## 26/12 16:14 · sessao 3431248a1ff4 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 11 | proximo: devolver o item (8) ao Ronald e seguir os itens sem divergencia | onde: CLAUDE.md:166

## DIVERGENCIA

**D01 — Item (8) e Proibido: a lista fechada de bloqueios é menor que a do PRINCÍPIO.**

O aval determina: “O resto vai para a lista do RELATO e nao segura o pouso” e proíbe acrescentar qualquer outro ponto. `x_1_aval.txt:12,15`. [nao verificado]

As regras vivas determinam:

- “Bloqueiam [...] o bug provado no caminho da fatia”. `CLAUDE.md:167-169`.
- “Duvida bloqueia”. `CLAUDE.md:171`.
- “Orfao deixado pela volta sai no mesmo commit pela L-111”. `CLAUDE.md:172`. [nao verificado]
- Bloqueiam também corrupção ou mistura silenciosa de dados e alterações irreversíveis. `CLAUDE.md:166-167`.

As aceitações expressas dos itens (1), (2), (4), (5) e (6) são decisões do Ronald. O problema é a dispensa genérica de todos os demais achados, inclusive os que o PRINCÍPIO manda bloquear e que não foram expressamente aceitos. A leitura final também conserva a autoridade de elevar um item de fila a bloqueio. `.claude/skills/cura-e-selos/SKILL.md:42-45`.

**Emenda suficiente ao item (8):** continuam bloqueando os achados previstos no PRINCÍPIO, ressalvadas as aceitações expressas deste aval. Os órfãos deixados pela volta seguem a L-111. Isso preserva o teto e a ordem de encerrar diante de novo bloqueio. `CLAUDE.md:166-175`, `x_1_aval.txt:13`.

## OBSERVACAO

### 1. Item (1), B01 — A lista de candidatos precisa ganhar o nome oferecido

A cura fecha o escape descrito no laudo, desde que a comparação aconteça antes de encaminhar a frase ao serviço geral. Hoje, uma escolha nominal sem correspondência visível retorna `None` e permite esse encaminhamento. `app/core/views_ia.py:971-974,1020-1048`.

A lista oferecida fica na sessão, na chave `pendencia_ia_catalogo_v2`. Ela guarda o pedido, o índice, as escolhas anteriores e os **IDs dos candidatos**, enquanto a resposta mostra número, nome e posto. `app/core/views_ia.py:904-905,929-935`, `app/core/ia_catalogo.py:1100-1115`.

**Os dados guardados hoje são insuficientes para reconhecer o nome completo de qualquer candidato que perdeu visibilidade.** A solução compatível com o aval é guardar, junto da referência, o nome que já foi apresentado. O reconhecimento usa essa fotografia da oferta, e a consulta continua exigindo a permissão e a visibilidade vigentes. Não é necessário guardar CPF nem buscar novamente pessoas fora do recorte. `app/core/busca.py:86-90,119-153`, `app/core/views_ia.py:950-977`.

O RED deve incluir candidato retirado, CPF fora da lista, número inválido e homônimos que continuem ambíguos. O número inválido também escapa atualmente. `app/core/views_ia.py:963-974`.

### 2. Itens (1) e (5) — Há uma ambiguidade concreta de precedência

Supondo que Maria da Silva seja uma das candidatas oferecidas, o admin digita:

> Cobra Maria da Silva, o arquivo está anexado.

Se “nenhum assunto” significar nenhum dos quatro assuntos do catálogo, o item (1) manda tratar a frase como escolha. O item (5) manda preservar a ação de cobrar. O intake reconhece expressamente esse verbo e essa intenção. `x_1_aval.txt:5,9`, `app/core/intake.py:149-171,212-239`.

A execução precisa distinguir uma ação explícita de uma resposta à escolha. O V2 dá precedência à ação, e o item (5) reafirma sua preservação. `app/docs/CORTES.md:2098,2107`.

Também é necessário distinguir o nome isolado `Vi`, expressamente aceito como saldo, de um nome completo que contenha `Vi` e tenha sido oferecido pelo próprio catálogo. `x_1_aval.txt:5`, `app/core/busca.py:62-64`.

### 3. Item (2), B02 — Cura suficiente

Restabelece a gravação imediata da pergunta e do erro de conexão. Aceita expressamente a permanência da pergunta de catálogo quando a página muda ou a conexão cai antes da classificação da resposta. `x_1_aval.txt:6`.

Há dois cuidados na execução:

- A retirada deve atingir a pergunta correspondente, inclusive quando há perguntas de texto idêntico e o histórico chegou ao limite de 40 turnos. `app/templates/core/_copiloto.html:142-149`.
- Atualmente, `transitorio=True` também marca indisponibilidade, demora e recusa geral de permissão. A retirada precisa distinguir esses casos da resposta reconhecida como catálogo. `app/core/views_ia.py:994-997,1055-1082`.

O histórico em memória também merece o teste do B01. O saneamento atual conserva o nome da pergunta anterior e retira apenas seu CPF quando a resposta foi do catálogo. Uma pergunta posterior com pronome pode reutilizar esse nome. `app/core/views_ia.py:92-111`, `mensageria/nucleo/ferramentas.py:648-668`.

### 4. Item (3), B04 — Cura suficiente

Existe a assimetria descrita no laudo. A recusa total passa pelo escritor que reconhece os parâmetros guardados. A perda parcial chega a `consultar`, que sanitiza o recorte sem reconhecer sua procedência. `app/relatorios/views.py:1558-1577`, `app/core/ia_catalogo.py:916-943,1020-1034`.

A cura deve preservar na auditoria os parâmetros canônicos do arquivo, sem realizar a consulta para descobrir novamente esses valores. O escritor estrito existente já permite esse tratamento. `app/core/ia_catalogo.py:891-907,937-978`.

### 5. Item (4), B05 — Cura suficiente

O dia da resposta já está na sessão e chega à porta do arquivo. Seu aproveitamento ocorre hoje somente na escala sem período. `app/core/views_ia.py:920-926`, `app/relatorios/views.py:1554-1557,1574-1575`, `app/core/ia_catalogo.py:1128-1131`.

A cura deve alcançar a ausência aberta **com e sem período explícito**, pois a conta usa `hoje` para o total e para o recorte. A aceitação de mudança cadastral posterior está escrita claramente. `app/core/ia_catalogo.py:238-242`, `x_1_aval.txt:8`.

### 6. Item (5), B07 — Há dois pontos de roteamento

O core decide primeiro por `pede_relatorio` e `intencao_da_frase`. A mensageria tem sua própria classificação, `_LISTA` e `e_do_catalogo`, que também identifica a palavra “arquivo” como pedido de consulta. `app/core/intake.py:212-239`, `mensageria/nucleo/catalogo.py:25-29,165-186`.

Uma ação reconhecida pelo core termina nele, antes da chamada à mensageria. Quando a frase chega à mensageria, o segundo roteador decide novamente seu destino. `app/core/views_ia.py:1043-1054`, `mensageria/nucleo/views.py:143-153`.

Portanto, **a construção completa dos itens (1) e (5) alcança os dois lados**, incluindo a precedência dos pedidos autênticos de relatório. A alteração pode ficar no intake e no roteador do catálogo, respeitando a proibição de modificar o chat geral. `x_1_aval.txt:5,9,15`.

As quatro formas aceitas estão delimitadas. A prova precisa cruzar as combinações de verbos e gatilhos que efetivamente abriam ações na base, incluindo cobrança, férias, falta, folga, ausência e escala. `app/core/intake.py:145-171`.

### 7. Item (7), B13 — Cura suficiente

Os dois falsos acertos estão confirmados pelo código:

- O core exige `type(v) is int`. O examinador admite floats equivalentes na comparação de dicionários. `app/core/ia_catalogo.py:63-67`, `eval/juiz.py:252-253,270-282`.
- A pergunta antiga encaminhada ao catálogo só entra nessa classificação quando existe a chave `pedido`. A mensageria pode devolver `catalogo=True` sem essa chave. `eval/juiz.py:303-309`, `mensageria/nucleo/catalogo.py:264-267`.

Os dois REDs correspondem diretamente à cura escrita. `x_1_aval.txt:11`.

### 8. Item (6), B10 — Aceitação expressa do Ronald

O defeito permanece no código. O plano de folgas exige `ver_escalas`, busca os vínculos da empresa e entrega no HTML inclusive as linhas escondidas. O recorte oficial pode limitar a visão aos postos do supervisor. `app/escala/views_plano_folgas.py:25-54,61-67`, `app/templates/escala/plano_folgas.html:68-88`, `app/colaboradores/mixins.py:238-262`.

O aval aceita esse saldo e nomeia sua dona. O anexo informa 26 contas com a permissão e zero exposição atual, além da condição de curar as doze portas antes de criar a primeira conta restrita com essa permissão. `x_1_aval.txt:10`, `x_4_linhas_do_backlog.txt:3,5`.

A aceitação é específica e suficiente para retirar B10 dos bloqueios desta obra.

### 9. Demais cortes vivos, Proibido e Pronto

Entre os cortes encontrados por função e por obra, nenhum outro contradiz materialmente o aval:

- O HAIKU-OPERADOR original conserva as portas existentes de escrita, a confirmação humana e a separação entre dado e ordem. O V2 emenda expressamente os leitores e a vez das etapas. `app/docs/CORTES.md:909,2087-2093`.
- A permissão geral da IA e o adiamento da permissão por ferramenta têm lastro anterior. `app/docs/CORTES.md:617,620`, `app/docs/BACKLOG.md:832`.
- As curas anteriores de indisponibilidade, prazo e Enter continuam protegidas pela exigência de preservar o comportamento da base. `app/docs/CORTES.md:1586-1600,1609,1642`.

O Proibido original continua valendo nos limites da emenda, inclusive saúde, escrita, modelo, ações existentes, leitores oficiais e migrations. O Pronto original também conserva os quatro casos, as três combinações adversariais, as permissões, as raízes e o tipo médico vivo. `app/docs/CORTES.md:2097-2108`, `x_1_aval.txt:1,12,15-16`.

O caso de origem novo está escrito no aval e precisa abrir a leitura final na sombra, conforme o CASO-DE-ORIGEM-1812-0825. Replicá-lo literalmente no Pronto atende à forma exigida pela casa. `CLAUDE.md:46-49`, `app/docs/CORTES.md:867`.

### 10. Teto, responsáveis e portões de entrega

A terceira volta cabe no rito. O escalonamento ao opus construtor ocorre acima de três voltas Codex. O encerramento ao gastar o teto foi escrito expressamente pelo Ronald. `.claude/skills/cura-e-selos/SKILL.md:51-53`, `x_1_aval.txt:1,13`.

A divisão entre app/, mensageria/ e eval/ é compatível com o alcance do wrapper. Permanecem RED-CERTO, conferência da sessão, linha LEI-AKITA no commit, padrão nomeado e opus final independente com o digest da árvore que pousará. `.claude/skills/codex-e-agentes/SKILL.md:22-38`, `CLAUDE.md:62-70`.

A madrugada contra o modelo real foi expressamente deslocada para depois do pouso. A EXAME-NOTURNO-SEM-VEREDITO tem saída própria se a obra encerrar bloqueada. O código atual já tenta julgar as respostas gravadas mesmo quando o harness é cortado. `x_1_aval.txt:12-13`, `eval/noturno.py:53-63`.

Como B02 toca o copiloto incluído na casca administrativa, continua devido o smoke nas duas cascas antes do push, inclusive a prova de ausência na casca do colaborador. O V2 põe a prova em produção pelo Ronald depois do pouso. `app/templates/base.html:418`, `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:34-39`, `app/docs/LEIS.md:101`, `app/docs/CORTES.md:2108`.

### 11. Vaga, pista, bateria e ordem de pouso [nao verificado]

A ordem atrás da CENTRAL-DE-ACAO-GAVETA é compatível com o corte CODEX-VOLTOU e com a precedência do estrutural. `app/docs/CORTES.md:2060,2089`.

“Já” significa a primeira vaga elegível. Continuam aplicáveis:

- Precedência das obras estruturais e ausência de arquivo em comum com outras obras em voo. `.claude/skills/paradas-e-avais/SKILL.md:54-56`, `.claude/skills/raias-e-pouso/SKILL.md:37-39`.
- Conferência de colisões com CONTADOR-ELEGIVEIS-DA-11 e O30-F3-CONSTRUIR. `app/docs/CORTES.md:2105`.
- Portão de saúde e janela das 06:00 às 07:30 quando existe outra vaga viva. `bin/codex_pergunta.sh:770-795`.
- Volta intermediária antes da releitura, inteira e bateria antes do opus final, suite certificada na pista para a árvore que pousa. `CLAUDE.md:150-154`, `.claude/skills/suite-e-pistas/SKILL.md:18-23,46`.

O número de vagas na cópia é dois. O número efetivamente configurado na main atual e a disponibilidade das pistas estão [nao verificado]. `bin/codex_vagas.conf:1`.

## NAO VERIFICADO

- Registro do aval ULTIMA-VOLTA-2612-1555, PAREI das 15:41 no RELATO:3 e medida das 15:47 no RELATO:24061. A cópia contém o registro anterior do V2 e o estado de abertura da obra. `app/docs/CORTES.md:490,2087`, `app/docs/BACKLOG.md:3059`.
- As atualizações posteriores da EXAME-NOTURNO-SEM-VEREDITO e ESCOPO-POR-BASE foram consideradas pelo anexo x_4. A cópia ainda contém os estados anteriores. `app/docs/BACKLOG.md:1419,2945`.
- Os literais RETOMA-VAGA, FOLHA-GESTAO-ETAPA-2-2612-0815 e DUAS-RESPOSTAS-2612-0805, mencionados no OMITI.
- Comparação independente com os objetos Git de `07a8a401`, identidade integral dos arquivos com o hash declarado, resultado das suites, mutantes e novas provas RED.
- Incidência em produção dos escapes B01, exposição potencial B10 e resultado do exame contra o modelo real.

Conferência realizada somente por leitura. Nenhum arquivo criado, editado ou apagado.

## 26/12 16:14 · sessao 1a6cb3cc5651 · PWA-CIRCULO-TEXTO-INTERVALO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED, verde e mutante no Chromium | onde: app/core/tests/test_circulo_de_bater_geometria.py:84

**Cura construída.** Texto centralizado, largura máxima de 104 px, fonte de 15 px e círculo de 132 px. Cores preservadas. `app/templates/core/dashboard_colaborador_v2.html:32-38`.

**Medida de origem:** em Arial, 125 px de texto para 112 px disponíveis. `x_2_geometria_2512.txt:5`.

**Teste:** três frases fornecidas pelo serviço, duas telas, larguras reais de 360 e 412 px e conferência dos quatro cantos de cada linha, com 2 px de folga. `app/core/tests/test_circulo_de_bater_geometria.py:84-131`.

**Mutante:** remover `max-width:104px;text-align:center;` da linha 38. O RED esperado é o extravasamento de “Volta do intervalo”.

**Verificação:** sintaxe Python e compatibilidade estática com o selo anterior conferidas. A execução do RED, do mutante e do selo anterior está pendente por ausência de Chromium e Django no ambiente. A geometria da segunda tela permanece [nao verificado].

LEI-AKITA: origem=app/templates/core/dashboard_colaborador_v2.html:38, testemunha=app/ponto/services/tela_de_bater.py:29, RED=app/core/tests/test_circulo_de_bater_geometria.py:84, quem-mais-le=app/templates/ponto/bater_ponto_v2.html:116, juizes novos=0, padrao=Single Source of Truth.

## 26/12 16:12 · sessao 0fe507c91d39 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · sonda · origem=Code

RESUMO: achado | proximo: decisão do Ronald | onde: app/chamados/services/pergunta_no_app.py:145

## 1. Motivos

Dados da sonda fornecida de 26/12 às 16:09, sem verificação independente em produção.

| Motivo | Chamados | Pessoas |
|---|---:|---:|
| Aberto antes do período corrente | 173 | 135 |
| Arquivado | 59 | 48 |
| Interno do admin | 41 | 40 |
| Outro | 0 | 0 |
| **Total** | **273** | **194** |

- A soma fecha: 173 + 59 + 41 = 273.
- As pessoas aparecem em mais de um grupo. São 223 participações e 194 pessoas distintas.
- Dos 428 chamados não lidos, 155 aparecem na tela e 273 ficam fora.
- A contagem bateu com o juiz em **220 de 220 colaboradores**, sem erros. O juiz conta chamados vivos com pelo menos uma mensagem do DP não lida. `app/chamados/services/pergunta_no_app.py:145`

## 2. O colaborador deveria ler?

- **Interno do admin:** não. A regra escrita atribui esses chamados ao admin e exclui seus módulos da lista do colaborador. O aval também determina que nada do chamado interno seja mostrado. O erro está na contagem. `app/chamados/services/janela_colab.py:18-37`, `app/docs/CORTES.md:1882`
- **Arquivado:** sim, para consultar a conversa. O arquivamento pode ser feito pelo gestor ou automaticamente pelo sistema. Quem arquivou os 59 casos da sonda é [nao verificado]. `app/chamados/views_arquivar.py:26-49`, `app/chamados/management/commands/arquivar_prescritos.py:85-101`
- **Antigo:** sim. A regra preserva a lista principal do período corrente e destina os demais chamados à gaveta de consulta. `app/chamados/services/janela_colab.py:49-72`

**A gaveta Arquivados já permite encontrar os antigos e arquivados.** Mostra os 50 mais recentes, permite busca por datas e leva ao detalhe, onde aparece a conversa. Porém, esse caminho não carimba as mensagens como lidas. `app/chamados/views_arquivar.py:197-220`, `app/templates/chamados/partials/_meus_arquivados.html:9-39`, `app/chamados/views.py:586-589`, `app/templates/chamados/detalhe_local.html:93-122`

**Achado adicional:** a gaveta também pode expor chamados internos do admin, pois consulta todos os chamados que ficaram fora da lista principal. O detalhe verifica a titularidade, sem excluir os módulos internos. `app/chamados/views_arquivar.py:207-209`, `app/chamados/views.py:396-405`

## 3. Pessoa do DP × sistema

| Motivo | Classificados como pessoa do DP | Classificados como sistema |
|---|---:|---:|
| Antigo | 172 | 1 |
| Arquivado | 59 | 0 |
| Interno | 41 | 0 |
| **Total da sonda** | **272** | **1** |

O critério da sonda é insuficiente para distinguir autoria humana de texto automático:

- O arquivamento gera texto automático assinado pelo usuário que executou a ação, sem chave de evento. `app/chamados/views_arquivar.py:44-49`
- Comandos de arquivamento também gravam mensagens dessa forma. `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:101-103`
- Mensagens históricas podem não ter chave, e usuários removidos podem deixar a autoria vazia. `app/chamados/services/nota.py:11-24`, `app/chamados/models.py:1896`

Portanto, **272 e 1 são as classificações dos chamados pela sonda**. Quantas mensagens foram efetivamente escritas por uma pessoa é [nao verificado].

## 4. Menor cura na origem

1. **Internos:** excluí-los da contagem, da gaveta e do acesso ao detalhe pelo colaborador, reutilizando a regra existente. `app/chamados/services/janela_colab.py:30-37`
2. **Arquivados e antigos:** preservar o período atual e destacar os não lidos na gaveta existente, usando o mesmo juiz de visibilidade. `app/chamados/views_arquivar.py:207-218`
3. Carimbar a leitura ao abrir a conversa da gaveta, pela porta existente. `app/chamados/services/nota.py:126`
4. Corrigir também a leitura do aplicativo nativo, que hoje carimba inclusive mensagens de chamados que não entregou à tela. `app/api/views.py:1006,1031`
5. Devolver o número ao ícone após provar que o colaborador consegue zerá-lo. `app/docs/CORTES.md:1874,1880`
6. Estimativa de **1 volta para a correção restrita ou até 2 voltas para a solução completa**. [nao verificado]

Só corrigir a contagem é insuficiente para devolver o número com segurança. Existe também o problema do registro de leitura. `app/templates/chamados/meu_atendimento.html:161-178`, `app/api/views.py:1031`

## 5. Obra viva no caminho

A CENTRAL-DE-ACAO-LISTA altera a Resolver, que já consome funções de `fio.py`. `app/chamados/views_resolver.py:94-99`, `app/chamados/services/resolver.py:143`

A CENTRAL-DE-ACAO-GAVETA também tem alteração registrada em `fio.py`. `app/docs/RELATO.md:23807`

Alterações diretas da LISTA em `janela_colab.py`, `pergunta_no_app.py` ou `views_arquivar.py` são [nao verificado].

**Ordem:** PERGUNTA-CHEGOU-E-VIU → CENTRAL-DE-ACAO-GAVETA → CENTRAL-DE-ACAO-LISTA → fatia 1 da velocidade → esta cura, mediante aval. `app/docs/CORTES.md:2167`, `app/docs/BACKLOG.md:3040,3060`

## 6. Pergunta para o Ronald

Ronald, hoje há 273 chamados com mensagens não lidas fora da lista principal, envolvendo 194 pessoas, pela sonda fornecida.

- **A —** Contar somente os chamados da lista principal. Corrige o número para 194 pessoas. Custo estimado de 1 volta. [nao verificado]
- **B —** Corrigir os chamados internos e facilitar a leitura das mensagens antigas e arquivadas pela gaveta que já existe. São 194 pessoas afetadas, das quais entre 154 e 183 têm mensagens nesses dois grupos, pelos totais da sonda. Custo estimado de até 2 voltas. [nao verificado]

**Recomendo B.** Preserva o acesso às mensagens que o colaborador pode precisar ler e permite que ele próprio zere o número de Chamados. `app/docs/CORTES.md:1874,1880`

## 26/12 15:51 · sessao e24e8d5863f2 · ENTRADA-LOTE8-2612 · leitura · origem=Code

RESUMO: achado | proximo: PWA-CIRCULO-TEXTO-INTERVALO G1, construtor com RED de geometria | onde: app/templates/core/dashboard_colaborador_v2.html:38

**Rito aplicado.** ENTRADA-DE-OBRA, perguntas (1) a (5), MENOS-E-MAIS, L-099 e escopo literal do aval. CLAUDE.md:179-184,255-283; app/docs/LEIS.md:62,124.

As medidas de produção abaixo vêm dos anexos fornecidos. A confirmação independente no banco, nos logs e pelo histórico Git está [nao verificado].

## 1. PWA-TELA-PRINCIPAL-COMO-A-35-SALDO

Obra-mãe fechada em 25/12. Saldo registrado aberto, com smoke do Ronald pendente. app/docs/BACKLOG.md:3041-3042; app/docs/CORTES.md:1888-1898.

**G1 — OBRA.**

- (0–1) Vivo. O servidor fornece o texto certo. O círculo de 132 px não delimita adequadamente o texto. app/core/views.py:250-252; app/templates/core/dashboard_colaborador_v2.html:31-38.
- (2) 25/12: texto de 125 px contra aproximadamente 112 px disponíveis. Pessoas afetadas [nao medido]. Sonda mínima: aberturas durante intervalo e geometria do texto nas duas cascas. app/docs/BACKLOG.md:3042.
- (3–5) Cura local no molde. Sem cruzamento com os arquivos das obras vivas indicadas. Uma volta de teto, sem tocar juiz do turno ou dados protegidos. app/templates/core/dashboard_colaborador_v2.html:38; CLAUDE.md:193-195.

**M24 — JA FAZ.**

- (0–2) Feita em 26/12 pelo anexo x_1: 69 batidas, 35 pessoas, zero sem foto, zero atrasadas. Comparativo anterior e pares inferiores a 20 minutos [nao verificado]. O corte pede também esses números. app/docs/CORTES.md:1898.
- (3–5) Completar o registro da medida existente. Zero voltas de construção, sem cruzamento ou `!`. app/docs/BACKLOG.md:3042.

**S1 — FECHAR.**

- (0–1) Lacuna presente no selo. `so_le` permite que identificadores entre aspas escapem da conferência. O produtor atual utiliza última batida, tipo e tempo. app/ponto/tests/test_l030_forma_js.py:42-49; app/templates/ponto/bater_ponto_v2.html:349-366.
- (2) Sem produtor informado em 25/12. Dano [nao medido]. Sonda mínima: handlers reais com leitura por nome literal. app/docs/BACKLOG.md:3042.
- (3–5) Fecha a entrada. Zero voltas. A eventual prova cabe no selo existente, coordenada com a PILHA se alcançar o fluxo da batida. app/ponto/tests/test_l030_forma_js.py:42-49.

**S2 — FECHAR.**

- (0–1) O selo ainda pode deixar escapar `confirm` por colchetes ou `onclick`. Possui mutantes para outras formas de confirmação. app/ponto/tests/test_l030_forma_js.py:12-18,94-100,181-225.
- (2) Sem produtor informado em 25/12. Dano [nao medido]. Sonda mínima: procurar essas duas formas nos handlers das portas reais. app/docs/BACKLOG.md:3042.
- (3–5) Zero voltas. Reutilizar o selo existente caso apareça produtor. Aplica-se a mesma fronteira da PILHA. app/docs/LEIS.md:78.

**T1 — FECHAR.**

- (0–1) Vivo e fora do aval original. A notificação abre a rota de triagem. O serviço fornece `botao` e `pergunta_antes`, mas o molde utiliza `turno_aberto` e envia sem a pergunta. app/static/sw.js:125; app/ponto/urls.py:12; app/ponto/services/triagem_batida.py:197-208; app/templates/ponto/triagem/apto.html:88-104,210-238.
- (2) [nao medido]. Sonda mínima: acessos pela notificação, voltas de intervalo e toques repetidos nessa porta.
- (3–5) Fecha sem caso medido. Se reaparecer, coordenação com DIA e PILHA. Alterar tipo ou envio exige ampliar o aval literal. Zero voltas agora. app/docs/CORTES.md:1892-1897; CLAUDE.md:193-195.

**C1 — ESPERA !.**

- (0–1) Decisão reservada ao smoke do Ronald. Os botões usam fonte de 11 px e padding de 3 × 8 px. app/templates/core/_dialogo.html:130-135; app/static/css/hasner-ponto.css:389.
- (2) Alvos efetivos e dificuldade de clique [nao medido]. Sonda mínima: Sim e Não no celular.
- (3–5) O smoke existente decide. A caixa é compartilhada, portanto eventual ajuste geral cruza as gavetas vivas. Zero voltas antes do clique. app/docs/CORTES.md:1898.

**N1 — FECHAR.**

- (0–1) Condição ainda possível. A caixa utiliza `inset` e a conferência por `getClientRects()` não verifica sua posição na tela. A promessa pode manter o botão desabilitado. app/templates/core/_dialogo.html:112-114; app/templates/ponto/bater_ponto_v2.html:359-381.
- (2) Zero casos entre 51 pessoas, de 18 a 25/12. Dano efetivo [nao verificado]. Sonda mínima: navegador sem `inset`, posição da caixa e possibilidade de prosseguir. app/docs/BACKLOG.md:3042.
- (3–5) Fecha pela medida disponível. Eventual cura alcança a caixa da casa e a porta da batida, cruzando a PILHA. Zero voltas. app/docs/LEIS.md:78.

## 2. GESTAO-DE-CAMPO-POSTO-GAVETA-SALDO

Obra-mãe fechada em 25/12, às 19:27. Saldo aberto. O corte determina uma gaveta, uma porta de gravação e reutilização da grade. app/docs/BACKLOG.md:3043-3044; app/docs/CORTES.md:1904-1916.

Os destinos em fatia abaixo consideram a GESTAO-DE-CAMPO-PAGINA-UNICA como viva, conforme o pedido. O registro desse nome exato na cópia está [nao verificado].

**1 — FECHAR.**

- (0–1) A porta ainda admite posto inativo. app/colaboradores/views.py:796,824,1626.
- (2) Zero casos em produção, 25/12. app/docs/BACKLOG.md:3044.
- (3–5) Reabre pela validação de cadastro existente se surgir caso. Cruza Gestão e `colaboradores/views.py` da Central. Zero voltas. app/docs/CORTES.md:1914-1916.

**2 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) A recusa é correta no servidor. O aviso fica na gaveta fechada e, portanto, invisível. app/colaboradores/views.py:776-780; app/templates/core/_drawer_generico.html:74-78; app/templates/colaboradores/partials/_gaveta_posto_script.html:150-183.
- (2) [nao medido]. Sonda mínima: respostas 409 que chegam depois do fechamento.
- (3–5) Cabe no aviso da casa, dentro da dona. A mensagem precisa alcançar quem iniciou a gravação. Uma volta conjunta com 3 e o RED correspondente do 9. app/docs/LEIS-UI.md:56-66.

**3 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) O defeito permanece. A busca descarta respostas antigas por série, mas a releitura aplica qualquer resposta recebida. app/templates/colaboradores/partials/_gaveta_posto_script.html:70-83,241-269.
- (2) [nao medido]. Sonda mínima: releituras concorrentes que terminam em ordem inversa.
- (3–5) Reutilizar a proteção existente na própria releitura da tabela. Uma volta conjunta com 2 e 9, pela dona. Mesmo arquivo da gaveta. app/templates/colaboradores/partials/_gaveta_posto_script.html:241-269.

**4 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) Conectivos são retirados da busca por nome. Resta a consulta de matrícula numérica, e a tela mostra “Ninguém encontrado”. app/core/busca.py:56-64,137-147; app/colaboradores/models.py:302; app/templates/colaboradores/partials/_gaveta_posto_script.html:77-80.
- (2) [nao medido]. Sonda mínima: buscas compostas exclusivamente por conectivos.
- (3–5) Cabe aviso de termo insuficiente na porta existente. Dentro da mesma volta de interface da dona. Preserva o juiz de busca compartilhado com o chat. app/colaboradores/views.py:745-756.

**5 — LISTA AO DP.**

- (0–1) A célula já distingue escala indeterminada. O texto explicativo da Semana trata do horizonte de geração. app/colaboradores/services/gaveta_posto.py:82-95; app/templates/colaboradores/partials/_posto_semana.html:17.
- (2) Uma pessoa, posto 527, em 25/12. Dias e minutos [nao medido]. app/docs/BACKLOG.md:3044.
- (3–5) Caso individual para a lista ao DP, com aviso simples pela tela existente. Cruza a Gestão de campo. Zero voltas independentes. Alterar escala ou vínculo exige `!`. app/docs/LEIS.md:124; CLAUDE.md:193-195.

**6 — JA FAZ.**

- (0–1) A presença nos dois postos é correta pela pergunta semanal: entra quem pertenceu ao posto em algum dia. A grade percorre todas as células da pessoa, o que pode produzir atribuição indevida de dias aos postos. app/escala/services/semana_do_posto.py:58-86,137-167.
- (2) Duplicação indevida de dias [nao medido]. Sonda mínima: trocas intrassemanais e células, buracos e extras exibidos fora da vigência do posto.
- (3–5) Fecha o item literal sobre presença nos dois postos. Se comprovada atribuição errada de dias, será fatia da Gestão, coordenada com DIA e HAIKU, pois a grade alimenta outros consumidores. Zero voltas agora. app/escala/services/semana_do_posto.py:109-124,201-257; app/api/views_mensageria.py:2136-2153.

**7 — FECHAR.**

- (0–1) A busca ainda preserva acentos. O filtro comum transforma o texto em maiúsculas. app/core/views_painel_campo.py:77-105; app/core/filtro.py:84-85,200-204.
- (2) [nao medido]. Sonda mínima: buscas reais com falso negativo exclusivamente por diacrítico.
- (3–5) Sem caso demonstrado, fecha. Se reaparecer, cura pelo filtro existente, coordenada com a Gestão. Zero voltas. CLAUDE.md:261-276.

**8 — FECHAR.**

- (0–1) A divergência existe no código. A tabela verifica latitude, enquanto a gaveta verifica latitude e longitude. app/templates/colaboradores/partials/_postos_tabela.html:23; app/templates/colaboradores/partials/painel_posto.html:110.
- (2) [nao medido]. Sonda mínima: postos com coordenadas parciais ou zero que recebem exibições diferentes. app/colaboradores/models.py:264-265.
- (3–5) Sem dano demonstrado, fecha. Eventual cura pertence à Gestão de campo. Zero voltas.

**9 — FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.**

- (0–1) Existe teste de fechamento durante gravação seguido de abertura de outro posto. Falta provar a resposta com a gaveta permanecendo fechada e o clique Abrir da equipe. app/core/tests/test_smoke_gaveta_do_posto.py:155-175,271-283; app/templates/colaboradores/partials/painel_posto.html:61.
- (2) [nao medido]. Sonda mínima: fechamentos durante POST e falhas de abertura da ficha.
- (3–5) O teste da resposta tardia acompanha a cura do 2. Abrir já está ligado à porta existente. Sem obra separada de cobertura. Uma volta conjunta. app/templates/core/_drawer_generico.html:95.

**Teto da dona:** uma volta proposta para 2, 3, 4 e o RED pertinente do 9. Sem mudança de motor, gravado exportado ou dados de escala e vínculo. CLAUDE.md:193-195,277-283.

## 3. UI-PILULA-HE-CENTRAL-UMA-SO-SALDO

Obra-mãe fechada em 25/12 às 20:00. Saldo aberto. Na medida original, as seis linhas somavam os 1.686 dias da pílula. Esse número prova a soma da obra-mãe. app/docs/BACKLOG.md:3046-3047.

**1 — JA FAZ.**

- (0–1) O nome da empresa já utiliza `white-space:normal` e `overflow-wrap:anywhere`. O teste existente não comprova especificamente a quebra. app/templates/chamados/partials/_he_da_central.html:17; app/chamados/tests/test_atalho_he_na_central.py:611-612.
- (2) [nao medido]. Sonda mínima: nome longo em largura de 500 px.
- (3–5) Funcionalidade existente. Fecha a sobra de cobertura sem dano demonstrado. Zero voltas, sem cruzamento necessário.

**2 — FATIA DE CENTRAL-DE-ACAO-GAVETA.**

- (0–1) O cabeçalho sticky da tabela possui `z-index:2`, acima do topo da gaveta. A sobreposição registrada tem origem no componente comum. app/static/css/hasner-ponto.css:433-436; app/templates/core/_drawer_generico.html:4-7.
- (2) Incidência [nao medido]. Sonda mínima: gaveta rolada em viewport baixa, com teste de clique no X. [nao verificado]
- (3–5) Cruza Resolver e Gestão de campo pela gaveta compartilhada. Uma volta proposta na dona, condicionada ao recorte que autorize essa alteração comum. app/templates/chamados/resolver.html:48; app/templates/colaboradores/partials/_gaveta_posto_script.html:28; app/docs/CORTES.md:2054.

**3 — OBRA.**

- (0–1) O título continua sujeito a `table-layout:fixed`, `nowrap` e reticências. app/templates/chamados/partials/_he_da_central.html:9; app/static/css/hasner-ponto.css:411-428.
- (2) Recorte demonstrado a 500 px no saldo de 25/12. Pessoas afetadas [nao medido]. Sonda mínima: geometria e visibilidade do título nessa largura. app/docs/BACKLOG.md:3047.
- (3–5) Cura local no cabeçalho da própria gaveta HE. Uma volta, sem alterar CSS comum, contador ou juiz da Resolver. app/templates/chamados/partials/_he_da_central.html:9,17.

**4 — FECHAR.**

- (0–1) A frase existe no rodapé. Os testes já verificam total e travessão. Falta a prova específica da frase. app/templates/chamados/partials/_he_da_central.html:24; app/chamados/tests/test_atalho_he_na_central.py:350-377.
- (2) Dano [nao medido]. Sonda mínima: render com retrato ausente e empresa zerada.
- (3–5) Fecha a dívida de cobertura. Zero voltas, sem cruzamento necessário.

**5 — FECHAR.**

- (0–1) Ocultar a pílula quando o contador falha é expressamente autorizado. A exceção não é registrada nesse caminho, embora exista logger no módulo. app/docs/CORTES.md:1929; app/chamados/views.py:28,848-855.
- (2) [nao medido]. Sonda mínima: frequência das exceções do contador da Central.
- (3–5) Fecha sem falha real demonstrada. Uma futura alteração do leitor comum cruzaria Resolver. Zero voltas. app/chamados/views_resolver.py:15,93,116.

**6 — FECHAR.**

- (0–1) Comentário impreciso permanece. O fallback para rota ainda indisponível existe e possui teste. app/templates/chamados/painel_gestao.html:108-126; app/chamados/tests/test_atalho_he_na_central.py:388-400.
- (2) [nao medido]. Sonda mínima: processo com rota antiga e molde novo.
- (3–5) Fecha o comentário sem consequência funcional demonstrada. Zero voltas.

**7 — FECHAR.**

- (0–1) A pílula é calculada na renderização da Central. A gaveta consulta o leitor novamente ao abrir. app/chamados/views.py:843-855,875-881.
- (2) [nao medido]. Sonda mínima: comparar pílula e gaveta reaberta após decisão, antes do F5.
- (3–5) Existe releitura pela gaveta. O leitor é compartilhado com Resolver e a GAVETA viva já contempla atualização dos seus próprios números. Zero voltas para a Central. app/chamados/views_resolver.py:93,116; app/docs/CORTES.md:2049,2054.

## 4. REGISTRO-LIMPO — exclusivamente o saldo

O gerador que preserva texto manual consta no ar desde 24/12, em bb028cc27. O saldo permanece registrado em obra em curso. app/docs/BACKLOG.md:2949.

**B1 — FECHAR.**

- (0–1) Campo com quebra pode gerar linha técnica inválida e provocar recusa na geração seguinte. O gerador recusa fronteira inconclusiva antes de gravar. bin/gerar_backlog.py:167-170,192-196.
- (2) Laudo de 24/12: zero campos com quebra em 67.175 itens de 255 versões do registro. Referência em app/docs/BACKLOG.md:2949.
- (3–5) A recusa existente protege o documento. Zero voltas e sem cruzamento com as obras de produto.

**B2 — FECHAR.**

- (0–1) Uma linha manual que imite exatamente um sítio pode ser tomada como parte da região técnica. O gerador valida forma, identidade e contagem, sem conhecer a autoria da linha. bin/gerar_backlog.py:107,125-134.
- (2) Laudo de 24/12: 1.310 commits, 560 linhas técnicas distintas, zero produtor manual. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Contraexemplo apenas em memória segundo o laudo. Fecha, zero voltas. Instrumento sem cruzamento de produto.

**B3 — FECHAR.**

- (0–1) A guarda rejeita cabeçalho ou sítio técnico excedente na cauda. O diagnóstico geral não informa a linha. bin/gerar_backlog.py:136-137,194-196.
- (2) Laudo de 24/12: zero linhas com forma de sítio ou cabeçalho técnico fora da região. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Recusa existente suficiente para o saldo medido. Zero voltas, sem cruzamento de produto.

**F1 — FECHAR.**

- (0–1) Famílias diferentes com as mesmas quatro letras iniciais podem gerar IDs iguais. A fórmula continua presente. bin/gerar_backlog.py:127,166.
- (2) Laudo de 24/12: zero prefixos repetidos. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Fecha sem ocorrência. Zero voltas, sem cruzamento de produto.

**F2 — FECHAR.**

- (0–1) Impressão e pergunta escapam barra vertical, mas o arquivo é interpolado diretamente e a crase permanece sem tratamento específico. bin/gerar_backlog.py:167-170.
- (2) Laudo de 24/12: zero ocorrências. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Fecha sem dano demonstrado. Zero voltas, sem cruzamento de produto.

**F3 — FECHAR.**

- (0–1) Leitores ainda encontram marcadores por trecho de texto. Na cópia, os marcadores estruturais estão nas linhas esperadas. bin/hook_stop_fila1.py:270-274,389-390; bin/gerar_backlog_topo.py:13-16; app/docs/BACKLOG.md:729,3063.
- (2) Dano histórico [nao medido]. Sonda mínima: ocorrências não estruturais e diferença de veredito dos leitores.
- (3–5) Fecha pela ausência de conflito demonstrado. Se reaparecer, seguirá o rito próprio da pétrea, pois alcança `hook_stop_fila1.py`. Zero voltas. CLAUDE.md:344-358; bin/codex_pergunta.sh:345.

**N1 — JA FAZ.**

- (0–1) As quatro guardas existem: marcador único, soma do total, ID do sítio e contagem por portão. bin/gerar_backlog.py:81,97,128,133.
- (2) Laudo de 24/12: quatro mutantes sobreviveram aos cinco casos. Dano ao registro [nao verificado]. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Código correto, saldo de cobertura. Fecha a abertura independente. Zero voltas. Os casos futuros cabem no selo existente. bin/tests/test_prompt_virou_item.sh:167-238.

**N2 — FECHAR.**

- (0–1) O atualizador aceita ID técnico. As seis posições resultantes do `split('|')` passam pela guarda e a posição 3 é sobrescrita. O gerador seguinte restaura a linha proveniente do registro. bin/backlog_estado.py:33-59; bin/gerar_backlog.py:162-170.
- (2) Laudo de 24/12: zero uso histórico. Referência em app/docs/BACKLOG.md:2949.
- (3–5) Fecha sem produtor real demonstrado. Eventual cura seria recusar ID técnico na própria porta. Zero voltas, sem cruzamento de produto.

Nenhum item deste saldo exige tocar motor, competência exportada, escala ou vínculo. Os sítios examinados são os instrumentos de publicação e leitura do BACKLOG. bin/gerar_backlog.py:141-204; bin/backlog_estado.py:25-68.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| PWA · 3042 | G1 | **OBRA** | Texto excede espaço útil medido. | app/templates/core/dashboard_colaborador_v2.html:38 |
| PWA · 3042 | M24 | JA FAZ | Medida registrada em 26/12. | app/docs/CORTES.md:1898 |
| PWA · 3042 | S1 | FECHAR | Lacuna de selo sem produtor. | app/ponto/tests/test_l030_forma_js.py:42 |
| PWA · 3042 | S2 | FECHAR | Confirmação alternativa sem produtor. | app/ponto/tests/test_l030_forma_js.py:94 |
| PWA · 3042 | T1 | FECHAR | Porta fora do aval, sem dano medido. | app/templates/ponto/triagem/apto.html:88 |
| PWA · 3042 | C1 | ESPERA ! | Smoke reservado ao Ronald. | app/docs/CORTES.md:1898 |
| PWA · 3042 | N1 | FECHAR | Zero casos nas 51 pessoas. | app/docs/BACKLOG.md:3042 |
| CAMPO · 3044 | 1 | FECHAR | Posto inativo, zero casos. | app/colaboradores/views.py:796 |
| CAMPO · 3044 | 2 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | Recusa fica invisível após fechamento. | app/templates/colaboradores/partials/_gaveta_posto_script.html:170 |
| CAMPO · 3044 | 3 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | Resposta antiga pode sobrescrever tabela. | app/templates/colaboradores/partials/_gaveta_posto_script.html:241 |
| CAMPO · 3044 | 4 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | Aviso existente comporta termo insuficiente. | app/core/busca.py:56 |
| CAMPO · 3044 | 5 | LISTA AO DP | Uma pessoa com escala indeterminada. | app/docs/BACKLOG.md:3044 |
| CAMPO · 3044 | 6 | JA FAZ | Grade semanal inclui os postos vigentes. | app/escala/services/semana_do_posto.py:58 |
| CAMPO · 3044 | 7 | FECHAR | Falso negativo por acento sem caso medido. | app/core/filtro.py:200 |
| CAMPO · 3044 | 8 | FECHAR | GPS parcial sem dano demonstrado. | app/templates/colaboradores/partials/_postos_tabela.html:23 |
| CAMPO · 3044 | 9 | FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA | RED acompanha correção da resposta tardia. | app/core/tests/test_smoke_gaveta_do_posto.py:155 |
| HE · 3047 | 1 | JA FAZ | Quebra do nome já implementada. | app/templates/chamados/partials/_he_da_central.html:17 |
| HE · 3047 | 2 | FATIA DE CENTRAL-DE-ACAO-GAVETA | Cabeçalho sobrepõe topo compartilhado. | app/static/css/hasner-ponto.css:433 |
| HE · 3047 | 3 | **OBRA** | Título truncado a 500 px. | app/templates/chamados/partials/_he_da_central.html:9 |
| HE · 3047 | 4 | FECHAR | Rodapé existente, lacuna de cobertura. | app/templates/chamados/partials/_he_da_central.html:24 |
| HE · 3047 | 5 | FECHAR | Ocultaç

[truncado em 20000 de 23282 caracteres]

## 26/12 15:50 · sessao 1a1995234ac0 · ENTRADA-LOTE7-2612 · leitura · origem=Code

RESUMO: achado | proximo: CHAMADOS-NAO-LIDO-FORA-DA-TELA, estratificar os 272 chamados e preparar RED | onde: app/docs/BACKLOG.md:3040

## 1. FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU

### Remarcação

- **(0)** Viva desde 24/12. O painel deixou de apresentar atos cuja autoria não consegue comprovar. O escritor continua errado. `app/docs/BACKLOG.md:3037`, `app/core/atos_de_gestao.py:491-505`.
- **(1)** Não faz certo. A view não passa o usuário que remarcou. O espelhamento usa `agendado_por` como autor das novas ausências e da auditoria. `app/ferias/views.py:744`, `app/ferias/services.py:711-762`, `app/ponto/services/ausencia.py:759-767,1649`. Contraria L-007. `app/docs/LEIS.md:65`.
- **(2)** Em 24/12, 33 linhas posteriores ao agendamento em 120 dias, duas em 12/2026. Autores efetivamente divergentes, pessoas distintas e minutos [nao medido]. Sonda mínima: confrontar os dias derivados com atos contemporâneos de remarcação e contar pessoas por competência. `app/docs/BACKLOG.md:3037`.
- **(3)** LISTA AO DP para conferir os 33 registros. A medida disponível ainda não caracteriza o alcance do defeito por pessoa. `CLAUDE.md:264-272`.
- **(4)** HAIKU usa os leitores de férias. A cura da autoria pode preservar esses leitores. O painel já protege sua apresentação. `app/docs/CORTES.md:1813-1817,2101,2111`.
- **(5)** Teto atual zero. Se a medida justificar construção, uma volta exclusivamente para autoria prospectiva. Motor, escala, vínculo e gravado exportado fora do escopo. `CLAUDE.md:193-196,277-284`.

### Cancelamento comum

- **(0)-(1)** Vivo. A view chama o cancelamento sem passar o autor e o serviço cancela sem trilha equivalente à das outras ações administrativas. `app/ferias/views.py:357`, `app/ferias/services.py:661-674`.
- **(2)** [nao medido]. Sonda mínima: contar cancelamentos sem registro de ator e identificar pessoas afetadas. `app/ferias/services.py:661-674`.
- **(3)** FECHAR esta entrada por ausência de caso produtivo demonstrado. `CLAUDE.md:260-272`.
- **(4)-(5)** Nenhuma edição necessária nesta entrada. Teto zero, sem `!`. `CLAUDE.md:193-196,273-284`.

### Cancelamento em lote

- **(0)-(1)** JA FAZ autoria. A view passa `request.user`, o serviço registra o usuário e o lote em `obs`, e a rejeição das ausências registra o ator da operação. `app/ferias/views.py:618`, `app/ferias/services.py:701-706`, `app/ponto/services/ausencia.py:1764-1772`.
- **(2)** [nao medido]. Sonda mínima: conferir a correspondência entre usuário, lote e trilha das ausências canceladas.
- **(3)** JA FAZ o registro de quem cancelou. Dano decorrente da ausência de um ato agregado de férias [nao verificado].
- **(4)-(5)** Teto zero, sem edição ou `!`. `CLAUDE.md:260-284`.

O corte das 20:50 proibiu tocar o escritor naquela volta do painel. `app/docs/CORTES.md:1817`.

## 2. APP-MENSAGENS-AVISOS-SALDO

### V1 — Pergunta sem dia

- **(0)-(1)** Saldo aberto, comportamento deliberado. O juiz retorna dia nulo para conversa e o formulário apresenta a data quando existente. Há teste desse percurso. `app/docs/BACKLOG.md:3039`, `app/chamados/juizes.py:346-350`, `app/templates/chamados/partials/_formulario_pergunta.html:17-22`, `app/chamados/tests/test_avisos.py:154-164`.
- **(2)** Zero casos em 25/12. `app/docs/BACKLOG.md:3039`.
- **(3)** JA FAZ.
- **(4)-(5)** Alterar a preparação do formulário cruzaria `fio.py`, da CENTRAL-DE-ACAO-GAVETA/LISTA. Teto zero, sem `!`. `app/chamados/services/fio.py:545-558`, `CLAUDE.md:273-284`.

### F2 — Férias recusadas aparecem como marcadas

- **(0)-(1)** Saldo aberto. A recusa altera a confirmação, mantendo o agendamento. O DP recebe aviso para revisão e dispõe de porta administrativa. `app/ferias/models.py:296-327`, `app/ferias/services.py:912-930`, `app/ferias/views.py:983-1016`.
- **(2)** Zero casos em 25/12. `app/docs/BACKLOG.md:3039`.
- **(3)** FECHAR pela saída administrativa existente. Avisos lê os agendamentos. `app/chamados/views.py:665-668`.
- **(4)-(5)** Teto zero, sem alteração do escritor ou juiz de férias, sem `!`. `CLAUDE.md:260-284`.

### F7 — Projeção adicional em Chamados

- **(0)-(1)** Vivo. Chamados monta o fio e depois consulta `projecao_do_app` para mostrar quantos Avisos aguardam resposta. A projeção também calcula outros dados. `app/chamados/views.py:688,715-716`, `app/chamados/services/pergunta_no_app.py:131-162`.
- **(2)** Mediana de 26 ms em 25/12. Pessoas afetadas e latência total [nao medido]. Sonda mínima: medir p50 e p95 da projeção e da requisição completa. `app/docs/BACKLOG.md:3039`.
- **(3)** FECHAR. O contador é exigido pelo corte e o custo medido veio sem dano demonstrado. `app/docs/CORTES.md:1873-1875`.
- **(4)-(5)** Uma consolidação dentro de `fio.py` cruzaria a CENTRAL-DE-ACAO-GAVETA/LISTA. Teto zero, sem `!`. `CLAUDE.md:273-284`.

### F8 — Paginação de Avisos

- **(0)** Absorvido pela PWA-TELA-PRINCIPAL-COMO-A-35, entregue em 25/12, `9fca33527`. `app/docs/BACKLOG.md:3041`.
- **(1)** Abre de 20 em 20 e preserva a quantidade aberta ao responder. `app/chamados/views.py:625-664,1357-1360`, `app/chamados/tests/test_avisos_em_partes.py:34-49`.
- **(2)** Em 25/12, maior página passou de 1.791 KB para 174 KB. `app/docs/BACKLOG.md:3039`.
- **(3)-(5)** JA FAZ. Teto zero, sem cruzamento necessário ou `!`. `app/docs/CORTES.md:1895`, `CLAUDE.md:260-284`.

### N1 — Sessão expirada

- **(0)-(1)** Vivo. O formulário envia a origem pelo POST. O retorno por GET leva a Chamados. O percurso completo de sessão expirada no dispositivo [nao verificado]. `app/templates/chamados/partials/_formulario_pergunta.html:12`, `app/chamados/views.py:1348-1358`.
- **(2)** [nao medido]. Sonda mínima: contar respostas iniciadas em Avisos com sessão expirada e destinos após autenticação.
- **(3)** FECHAR esta entrada sem dano produtivo comprovado. Chamados oferece acesso a Avisos. `app/templates/chamados/meu_atendimento.html:53-54`.
- **(4)-(5)** Uma correção localizada no destino HTTP dispensaria mudança de juiz. Teto atual zero, sem `!`. `CLAUDE.md:260-284`.

### V3 — Dublê do navegador

- **(0)-(1)** Vivo no teste. O dublê fornece `data_evento`, enquanto o formulário consome `dia_da_pergunta`. A produção prepara o atributo correto. `app/core/tests/test_tela_do_colab_navegador_chromium.py:43-50`, `app/chamados/services/fio.py:545-558`.
- **(2)** [nao medido]. Sonda mínima: comparar o HTML do dublê com o renderizado pela rota real.
- **(3)** FECHAR como obra independente. O percurso real possui teste de dia e conversa. `app/chamados/tests/test_avisos.py:154-164`.
- **(4)-(5)** Uma correção do dublê dispensa editar `fio.py`. Teto zero, sem `!`. `CLAUDE.md:260-284`.

### V4 — Usuário sem colaborador e cache

- **(0)-(1)** Saldo de cobertura. Usuário sem colaborador volta ao dashboard, e página de Avisos renderizada recebe `no-store` e `Pragma: no-cache`. `app/chamados/views.py:642-645,670-671`.
- **(2)** [nao medido]. Sonda mínima: GET com e sem colaborador, conferindo destino e cabeçalhos.
- **(3)-(5)** JA FAZ. Teto zero, sem cruzamento necessário ou `!`. `CLAUDE.md:260-284`.

### O18 — Correção de resposta sem cartão

- **(0)-(1)** Lacuna viva de interface. Avisos apresenta pendentes, enquanto respostas ainda vivas seguem ao histórico. A porta existente aceita corrigir pergunta própria viva. `app/chamados/views.py:652,1350-1394`, `app/chamados/services/pergunta_no_app.py:116-128`.
- **(2)** [nao medido]. Sonda mínima: contar respostas por Avisos sem cartão, ainda corrigíveis, com tentativa de correção ou pedido ao DP.
- **(3)** FECHAR esta entrada. Existe porta administrativa sujeita às guardas atuais. Ocorrência produtiva [nao verificado]. `app/chamados/services/acoes_disputa.py:367-450`.
- **(4)-(5)** Alterar `fio.py` ou `acoes_disputa.py` cruzaria a CENTRAL-DE-ACAO-GAVETA/LISTA. Teto atual zero. `CLAUDE.md:273-284`.

### Cinco consultas adicionais por pergunta

- **(0)-(1)** Saldo vivo. O C6 consulta `classificar_falta` quando falta veredito conclusivo. Existe alimentação opcional em lote. A atribuição exata das cinco consultas [nao verificado]. `app/chamados/juizes.py:1650-1676`, `app/escala/servico_jornada.py:280-290`.
- **(2)** Em 25/12, cinco consultas adicionais por pergunta, oito pessoas. Latência e minutos [nao medido]. Sonda mínima: perfil SQL de perguntas com e sem veredito, preservando a identidade das decisões. `app/docs/BACKLOG.md:3039`.
- **(3)** FECHAR a otimização independente pelo alcance inferior a dez pessoas e ausência de dinheiro errado exportado demonstrado. `CLAUDE.md:265-272`.
- **(4)-(5)** Mudança no julgamento da jornada cruzaria a DIA-DA-BATIDA-JUIZ-UNICO. Teto zero, sem tocar o juiz. `app/chamados/juizes.py:1668-1676`, `CLAUDE.md:273-284`.

## 3. CHAMADOS-NAO-LIDO-FORA-DA-TELA

- **(0)** Vivo, registrado em 25/12. O corte deixou o ícone sem número expressamente por esse defeito. `app/docs/BACKLOG.md:3040`, `app/docs/CORTES.md:1874,1880`.
- **(1)** Há duas populações diferentes. `projecao_do_app` conta chamados vivos com mensagem não lida do DP. A lista do colaborador passa pelo juiz que recorta competência, arquivados e módulos internos. `app/chamados/services/pergunta_no_app.py:145-150`, `app/chamados/services/janela_colab.py:49-76`, `app/chamados/services/fio.py:574-592`.
- **(2)** Em 25/12, 272 dos 430 chamados com mensagem não lida estavam fora da tela, afetando 194 pessoas. Distribuição por causa da exclusão [nao medido]. `app/docs/BACKLOG.md:3040`.
- **(3)** OBRA aproveitando a gaveta Arquivados. Ela já permite buscar chamados fora da lista, mas apresenta até 50 registros, sem filtro de não lidos. A porta de marcar leitura já existe. `app/chamados/views_arquivar.py:197-220`, `app/templates/chamados/partials/_meus_arquivados.html:19-38`, `app/chamados/views.py:1245-1267`.
- **(4)** A cura proposta utiliza o juiz atual da visibilidade e a gaveta existente. Dispensa editar `fio.py`, a Resolver e `colaboradores/views.py`. Este último consome a projeção, cujo contrato deve ser preservado. `app/chamados/services/fio.py:586-592`, `app/colaboradores/views.py:1169-1170`.
- **(5)** Teto proposto de duas voltas. Escopo de leitura, apresentação e carimbo de mensagem lida. Sem motor, escala, vínculo ou competência exportada. `CLAUDE.md:193-196,277-284`, `app/chamados/services/nota.py:126-133`.

## Fecho

| Linha do BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU | Remarcar | LISTA AO DP | Autor incorreto, alcance por pessoa ainda desconhecido | `app/ponto/services/ausencia.py:1649` |
| FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU | Cancelar comum | FECHAR | Lacuna de trilha sem caso produtivo medido | `app/ferias/services.py:661` |
| FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU | Cancelar lote | JA FAZ | Usuário e lote registrados | `app/ferias/services.py:701` |
| APP-MENSAGENS-AVISOS-SALDO | V1 | JA FAZ | Conversa pode não ter dia do turno | `app/chamados/juizes.py:346` |
| APP-MENSAGENS-AVISOS-SALDO | F2 | FECHAR | Recusa volta ao DP, zero casos | `app/ferias/views.py:1010` |
| APP-MENSAGENS-AVISOS-SALDO | F7 | FECHAR | Custo medido sem dano demonstrado | `app/docs/BACKLOG.md:3039` |
| APP-MENSAGENS-AVISOS-SALDO | F8 | JA FAZ | Paginação entregue em 25/12 | `app/docs/BACKLOG.md:3041` |
| APP-MENSAGENS-AVISOS-SALDO | N1 | FECHAR | Ocorrência produtiva não demonstrada | `app/chamados/views.py:1355` |
| APP-MENSAGENS-AVISOS-SALDO | V3 | FECHAR | Divergência restrita ao dublê do teste | `app/core/tests/test_tela_do_colab_navegador_chromium.py:43` |
| APP-MENSAGENS-AVISOS-SALDO | V4 | JA FAZ | Redirecionamento e proteção de cache implementados | `app/chamados/views.py:642,670` |
| APP-MENSAGENS-AVISOS-SALDO | O18 | FECHAR | Lacuna de interface sem ocorrência produtiva medida | `app/chamados/views.py:1350` |
| APP-MENSAGENS-AVISOS-SALDO | +5 consultas | FECHAR | Oito pessoas, dano financeiro não demonstrado | `app/docs/BACKLOG.md:3039` |
| CHAMADOS-NAO-LIDO-FORA-DA-TELA | Não lidos | OBRA | 194 pessoas, gaveta existente permite cura localizada | `app/docs/BACKLOG.md:3040` |

## Pedido do construtor — CHAMADOS-NAO-LIDO-FORA-DA-TELA

**CASO-DE-ORIGEM**

Em 25/12, 272 chamados com mensagem não lida estavam fora da lista, afetando 194 pessoas. Pessoa e chamado individual de origem [nao verificado]. `app/docs/BACKLOG.md:3040`.

**ARQUIVOS**

- `app/chamados/services/pergunta_no_app.py:131-162`
- `app/chamados/views.py:677-748,1245-1267`
- `app/chamados/views_arquivar.py:197-220`
- `app/templates/chamados/meu_atendimento.html:45`
- `app/templates/chamados/partials/_meus_arquivados.html:19-38`
- `app/api/painel_do_app.py:50`
- `app/templates/core/dashboard_colaborador_v2.html:82`

**decisoes**

1. Estratificar os não lidos pela fonte atual e pelo juiz de visibilidade. Separar competência, arquivamento e módulos internos. `app/chamados/services/pergunta_no_app.py:145-150`, `app/chamados/services/janela_colab.py:49-76`.
2. Dar acesso direto às mensagens não lidas elegíveis pela gaveta existente, reutilizando o critério da projeção. L-001 e L-002. `app/docs/LEIS.md:59-60`.
3. Registrar leitura pela porta existente quando a mensagem for apresentada ao colaborador. `app/chamados/services/nota.py:126-133`.
4. Restabelecer o número de Chamados somente após provar que todos os chamados contabilizados têm saída de leitura e que o número pode chegar a zero. `app/docs/CORTES.md:1874,1880`.

**RED**

Criar teste com colaborador que possua chamado vivo de competência anterior, fora da lista principal, com mensagem não lida do DP. Exigir acesso direto pela gaveta, leitura efetiva e redução da contagem. [nao verificado]

Cai hoje porque a gaveta não oferece seleção por não lidos e o ícone não apresenta a contagem. `app/chamados/views_arquivar.py:207-219`, `app/api/painel_do_app.py:50`. Teste executado [nao verificado].

**leitores**

`projecao_do_app`, `chamados_visiveis_colab`, `meus_arquivados`. Preservar o contrato consumido pelo painel do colaborador. `app/chamados/services/pergunta_no_app.py:131`, `app/chamados/services/janela_colab.py:49`, `app/chamados/views_arquivar.py:197`, `app/colaboradores/views.py:1169`.

**escritores**

Exclusivamente a porta existente de leitura de mensagens, `nota.marcar_lidas`. `app/chamados/services/nota.py:126`.

**perguntas de lei (numero)**

1. L-002 — Mesma autoridade para contador e acesso às mensagens. Respondida. `app/docs/LEIS.md:60`.
2. L-007 — Preservar escritor único do carimbo de leitura. Respondida. `app/docs/LEIS.md:65`.
3. L-117 — Se a estratificação revelar mensagens internas cuja inclinação à leitura pelo colaborador exija mudar a regra vigente, formular pergunta específica antes de construir essa parte. Alcance dessa classe [nao verificado]. `app/chamados/services/janela_colab.py:16-37`, `app/docs/LEIS.md:140`.

**PROIBIDO**

Criar contador paralelo, marcar mensagens invisíveis como lidas, ampliar permissões, alterar as chaves legadas de `/api/me/`, modificar o juiz da janela, tocar os arquivos das obras vivas ou modificar motor, folha exportada, escala e vínculo. `app/docs/CORTES.md:1881`, `app/docs/LEIS.md:59-65`, `CLAUDE.md:193-196`.

**TETO**

Duas voltas propostas. A primeira começa pelo dossiê da estratificação e pelo RED. Se a segunda não provar acesso e contagem coerentes, encerra pela entrada de obra. `CLAUDE.md:277-284`.

---

Leitura limitada à cópia e ao dado fornecido. Conferência independente do hash, logs integrais e estado atual de produção [nao verificado].

## 26/12 15:49 · sessao e05896067b1c · - · - · origem=Ronald (tmux)

**PWA-TELA-PRINCIPAL-COMO-A-35-SALDO** — obra-mãe pousada em 25/12, saldo aberto. [BACKLOG.md:3041-3042]. Regem o saldo CLAUDE.md:255-283, LEIS.md:78 e CORTES.md:1888-1898.

| Item | Saída | Motivo |
|---|---|---|
| G1 | OBRA | Texto medido excede espaço útil do círculo. |
| M24 | JA FAZ | Anexo registra medida concluída em 26/12. |
| S1 | FECHAR | Lacuna de selo sem produtor demonstrado na tela. |
| S2 | FECHAR | Lacuna de selo sem produtor demonstrado na tela. |
| T1 | FECHAR | Terceira tela fora do aval, sem dano medido. |
| C1 | ESPERA ! | Ronald decide pelo smoke ainda pendente. |
| N1 | FECHAR | Zero casos em produção, incompatibilidade hipotética. |

**G1.** Continua vivo. O texto vem corretamente do servidor (`app/core/views.py:250-252`, `app/ponto/services/tela_de_bater.py:29-33`), mas o círculo de 132 px tem texto de 15 px sem largura máxima (`app/templates/core/dashboard_colaborador_v2.html:31-38`). Medida de 25/12: 125 px contra aproximadamente 112; pessoas afetadas [nao medido]. Sonda mínima: aberturas durante intervalo e geometria nas duas cascas. Cura CSS local, sem juiz novo ou cruzamento de arquivos das obras vivas. Teto proposto: uma volta, sem motor, competência exportada, escala ou vínculo.

**M24.** Dado x_1 registra 26/12, 69 batidas de 35 pessoas, zero sem foto e zero atrasadas. Comparativo anterior e pares abaixo de 20 minutos [nao verificado]. O rito original pede esses dados (`CORTES.md:1898`), e o BACKLOG da cópia ainda registra saldo (`app/docs/BACKLOG.md:3042`). Nenhuma construção, zero voltas.

**S1.** `so_le` descarta nomes iniciados por aspas do conjunto de identificadores e só proíbe crase/escape (`app/ponto/tests/test_l030_forma_js.py:42-49`), deixando a leitura por aspas escapar. O fluxo atual lê última batida, tipo e tempo (`app/templates/ponto/bater_ponto_v2.html:349-366`). Nenhum produtor segundo o saldo (`BACKLOG.md:3042`), dano [nao medido]. Sonda mínima: ler handlers e verificar mutante de acesso por nome literal. Zero voltas.

**S2.** O tokenizador extrai scripts e descarta aspas na conferência de confirmações (`app/ponto/tests/test_l030_forma_js.py:12-18,94-100`), deixando escapar acesso por colchetes e onclick. Mutantes diretos existentes `:181-225`. Dano [nao medido], sonda mínima por mutante e busca de handlers reais. Sem mudança de juiz ou obra viva, zero voltas.

**T1.** Rota e notificação reais no código (`app/ponto/urls.py:12`, `app/static/sw.js:125`). A triagem fornece `botao` e `pergunta_antes` pelos juízes oficiais (`app/ponto/services/triagem_batida.py:197-208`), porém o molde usa `turno_aberto` para escolher o tipo e rótulo (`app/templates/ponto/triagem/apto.html:88-104`), e `handleBatida` vai ao GPS/POST ou fila sem a pergunta (`:210-238`). Dano [nao medido]. Sonda mínima: acessos da notificação e casos de intervalo/repetição. Eventual alteração do tipo ou POST depende das obras DIA/PILHA se alcançar seus juízes e porta, e o corte anterior proíbe modificar tipo/envio (`CORTES.md:1897`). Fecha a presente entrada, zero voltas.

**C1.** Alvos usam `hx-btn-sm` (`app/templates/core/_dialogo.html:130-135`), cuja classe tem padding de 3 px por 8 px e fonte de 11 px (`app/static/css/hasner-ponto.css:389`). Dimensões reais e dano [nao medido]. Sonda mínima: clique Sim/Não no celular conforme o smoke reservado a Ronald (`CORTES.md:1898`, `BACKLOG.md:3041`). Zero voltas antes dessa decisão.

**N1.** Zero casos entre 51 pessoas de 18 a 25/12 (`BACKLOG.md:3042`). Caixa usa `inset:0` (`app/templates/core/_dialogo.html:112-114`). `getClientRects().length` confere existência da caixa, não a posição visível, e o botão fica desabilitado durante a promessa (`app/templates/ponto/bater_ponto_v2.html:359-381`). O mecanismo da falha é demonstrável pelo código, dano em produção [nao verificado]. Sonda mínima: navegador simulando ausência de inset, posição da caixa, clique e botão destravado; identificar a ocorrência em UA reais. Se o risco lógico for aceito como dano provado pela L-030, cabe uma linha CSS na mesma fatia G1, com teste no navegador. Minha classificação, pelo requisito de fechar sem caso e dano efetivo provado, é FECHAR.

### Pedido de construtor G1

**CASO-DE-ORIGEM**

Na PWA, durante o intervalo, “Volta do intervalo” ocupa 125 px onde a corda disponível do círculo mede aproximadamente 112 px (`app/docs/BACKLOG.md:3042`).

**ARQUIVOS**

`app/templates/core/dashboard_colaborador_v2.html:31-38`, teste de geometria em navegador usando infraestrutura `app/core/tests/test_smoke_chromium.py:76,80,104`.

**decisoes**

Restringir e centralizar o texto dentro do círculo. Preservar o rótulo fornecido por `botao_de_bater` (`app/ponto/services/tela_de_bater.py:29-33`).

**RED**

Renderizar as duas cascas no Chromium, com as três frases do botão, medir cada linha e exigir que fique dentro da corda do círculo com folga. Hoje o caso de intervalo excede o espaço medido, 125 contra ~112 px (`BACKLOG.md:3042`). Testes existentes verificam texto/cor, não geometria (`app/core/tests/test_botao_de_bater_pwa.py:191-206`).

**leitores**

`app/core/views.py:250-252`, interface do colaborador.

**escritores**

Nenhum escritor de domínio.

**perguntas de lei (numero)**

ENTRADA-DE-OBRA (1)-(5), L-030 e corte PWA-COMO-A-35-2512-1255 (`CLAUDE.md:255-283`, `LEIS.md:78`, `CORTES.md:1892-1898`).

**PROIBIDO**

Modificar tipo, juiz de turno, envio, foto, GPS, escala, vínculo, folha, motor ou competência exportada.

**TETO**

Uma volta, só geometria do texto e teste. [nao verificado]

## 26/12 15:48 · sessao ecbb3a89924b · - · - · origem=Ronald (tmux)

Todos os itens da GESTAO-DE-CAMPO-POSTO-GAVETA-SALDO seguem registrados como abertos. A obra original pousou em 25/12, às 19:27, em 602c5ed3e. A ordem é manter uma gaveta, uma porta de gravação e a grade semanal existente. `app/docs/BACKLOG.md:3043-3044`, `app/docs/LEIS.md:746`, `app/docs/CORTES.md:1904-1916`.

| Item | Julgamento e saída | Prova |
|---|---|---|
| 1 | **FECHAR.** Posto inativo é aceito pela porta atual e pela transferência. Zero casos em produção em 25/12. Se surgir caso, cabe validação de cadastro na porta existente. Cruza também arquivo da Central. Teto zero. | `app/colaboradores/views.py:796`, `:824`, `:1626`; `app/docs/BACKLOG.md:3044` |
| 2 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** Recusa corretamente o POST e registra o motivo, mas a resposta fica invisível após fechar a gaveta. [nao medido]. Sonda mínima: respostas 409 recebidas após fechamento. Reusar o toast existente. | `app/colaboradores/views.py:776-780`; `app/templates/core/_drawer_generico.html:74-78`; `app/templates/colaboradores/partials/_gaveta_posto_script.html:150-183` |
| 3 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** A busca descarta resposta antiga por número de série, mas a releitura da tabela aplica qualquer resposta. [nao medido]. Sonda: refrescos concorrentes respondidos fora de ordem. | `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-83`, `:241-269` |
| 4 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** Cabe aviso simples de termo insuficiente. A busca elimina conectivos e, sem palavras, resta apenas busca de matrícula, que é numérica. [nao medido]. Sonda: buscas compostas exclusivamente por conectivos. Preservar o juiz compartilhado com o chat. | `app/core/busca.py:56-64`, `:137-147`; `app/colaboradores/models.py:302`; `app/colaboradores/views.py:745-756`; `app/templates/colaboradores/partials/_gaveta_posto_script.html:79` |
| 5 | **LISTA AO DP.** Um colaborador, posto 527, em 25/12. A célula indeterminada já recebe “sem escala definida”. O texto explica somente o limite de geração da competência. Cabe aviso na tela existente, sem alterar dados. | `app/docs/BACKLOG.md:3044`; `app/colaboradores/services/gaveta_posto.py:82-95`; `app/templates/colaboradores/partials/_posto_semana.html:17`; `app/docs/LEIS.md:124` |
| 6 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA**, com medição antes de construir. Pertencer aos dois postos durante a semana é correto. O erro potencial é exibir em ambos todas as células, inclusive dias sem vigência naquele posto, contaminando buracos e extras. [nao medido]. Sonda: trocas intrassemanais e células/buracos/extras atribuídos a posto sem vigência naquele dia. A fonte também alimenta chat e propostas. Cruzamento adicional com juiz do turno. | `app/escala/services/semana_do_posto.py:58-86`, `:109-124`, `:137-167`, `:201-224`, `:247-257`; `app/api/views_mensageria.py:2136-2153` |
| 7 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** O filtro universal compara texto em maiúsculas e conserva acentos. [nao medido]. Sonda: buscas com falso negativo exclusivamente por diacrítico. Cura no aplicador existente. | `app/core/views_painel_campo.py:77-105`; `app/core/filtro.py:84-85`, `:200-204` |
| 8 | **FECHAR** até caso medido. Tabela testa somente latitude, a gaveta testa latitude e longitude. Ambas são anuláveis. [nao medido]. Sonda: postos com coordenadas parciais ou zero que recebem estados visuais divergentes. | `app/templates/colaboradores/partials/_postos_tabela.html:23`; `app/templates/colaboradores/partials/painel_posto.html:110`; `app/colaboradores/models.py:264-265` |
| 9 | **FATIA DE GESTAO-DE-CAMPO-PAGINA-UNICA.** Já existe teste de fechamento durante gravação seguido de abertura de outro posto. Falta a resposta com a gaveta permanecendo fechada e o clique Abrir da equipe. [nao medido]. Sonda: fechamentos durante POST e falhas ao abrir ficha. Completar os testes junto aos itens 2 e 3. | `app/core/tests/test_smoke_gaveta_do_posto.py:155-175`, `:271-283`; `app/templates/colaboradores/partials/painel_posto.html:61`; `app/templates/core/_drawer_generico.html:95` |

Teto sugerido de uma volta conjunta para ajustes de interface e respectivos testes. Todos cruzam a tela ou gaveta da obra viva Gestão de campo informada no pedido. O item 6 depende de medição e da coordenação dos consumidores da grade. Nenhum ajuste proposto exige escrever dado de escala, vínculo, motor ou competência exportada. Havendo essa necessidade, espera `!` conforme `CLAUDE.md:193-195`, `:255-280` e `app/docs/CORTES.md:1914-1916`.

Nenhuma obra independente abre deste saldo.

## 26/12 15:48 · sessao 35ec8d681d36 · - · - · origem=Ronald (tmux)

### APP-MENSAGENS-AVISOS-SALDO

**V3 — FECHAR.**

- (0) Saldo registrado em 25/12. `app/docs/BACKLOG.md:3039`.
- (1) A produção prepara `dia_da_pergunta` pelo juiz. O dublê fornece `data_evento`, atributo diferente do consumido pelo formulário. `app/chamados/services/fio.py:545`, `app/templates/chamados/partials/_formulario_pergunta.html:15`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:43`. O percurso real tem teste de dia e conversa. `app/chamados/tests/test_avisos.py:154`.
- (2) [nao medido]. Sonda mínima: comparar o cabeçalho renderizado pelo dublê com o da rota real.
- (3) Falta de fidelidade do dublê, corrigível quando o teste for tocado. Dano produtivo [nao verificado]. [nao verificado]
- (4) A correção isolada do dublê não exige mudança no juiz nem em `fio.py`.
- (5) Teto zero para obra independente. Sem `!` para corrigir exclusivamente o teste. `CLAUDE.md:193`, `CLAUDE.md:272`. [nao verificado]

**V4 — JA FAZ.**

- (0) Cobertura de teste pendente em 25/12. `app/docs/BACKLOG.md:3039`.
- (1) Usuário sem colaborador recebe redirecionamento ao dashboard. A resposta renderizada de Avisos recebe `Cache-Control: no-store` e `Pragma: no-cache`. `app/chamados/views.py:642`, `app/chamados/views.py:670`. O caminho sem colaborador retorna antes desses cabeçalhos.
- (2) [nao medido]. Sonda mínima: GET autenticado com e sem colaborador, conferindo status, destino e cabeçalhos.
- (3) Cobertura pode acompanhar futura manutenção da página. Dano produtivo [nao verificado].
- (4) O teste isolado de Avisos não exige mudança nas obras vivas. [nao verificado]
- (5) Teto zero. Sem `!`. `CLAUDE.md:193`, `CLAUDE.md:260`.

**O18 — FECHAR como entrada independente.**

- (0) Registrado em 25/12. `app/docs/BACKLOG.md:3039`.
- (1) Há lacuna na interface. Avisos usa apenas as pendentes, enquanto a partição remete as respondidas vivas ao histórico. A porta existente aceita corrigir pergunta própria viva, inclusive sem cartão. `app/chamados/views.py:652`, `app/chamados/services/pergunta_no_app.py:116`, `app/chamados/views.py:1350`. O teste atual exige que os formulários desapareçam depois do envio. `app/chamados/tests/test_avisos.py:106`.
- (2) [nao medido]. Sonda mínima: respondidas por Avisos sem cartão, ainda vivas, com tentativa de corrigir ou pedido ao DP.
- (3) A porta de correção existe. O admin pode atuar pelos mecanismos existentes, sujeitos às respectivas guardas. `app/chamados/services/acoes_disputa.py:367`. Nenhum caso produtivo dessa impossibilidade foi medido.
- (4) Eventual mudança em `fio.py` ou `acoes_disputa.py` cruzaria CENTRAL-DE-ACAO-GAVETA/LISTA. Uma alteração só na apresentação de Avisos pode ler o histórico existente.
- (5) Teto zero nesta entrada. Se houver caso medido, proposta de duas voltas exclusivamente na apresentação, reutilizando a escrita existente. `app/docs/CORTES.md:1872`, `app/chamados/services/disputa_emissao.py:1636`.

**+5 consultas — FECHAR a otimização independente.**

- (0) Saldo registrado. `app/docs/BACKLOG.md:3039`.
- (1) O caminho já agrupa a consulta de perguntas. Na ausência do veredito conclusivo da célula, C6 chama `classificar_falta`, que dispõe de alimentação opcional em lote. `app/chamados/services/pergunta_no_app.py:46`, `app/chamados/juizes.py:1650`, `app/escala/servico_jornada.py:280`. A atribuição exata das cinco consultas [nao verificado].
- (2) Em 25/12, +5 consultas por pergunta, oito pessoas. `app/docs/BACKLOG.md:3039`. Latência, dias e minutos [nao verificado]. Sonda mínima: perfil SQL de uma e cinco perguntas em dias sem veredito, pela rota real, conferindo igualdade das decisões. O teste existente cobre dias julgados. `app/chamados/tests/test_avisos.py:227`.
- (3) A otimização independente fica abaixo de dez colaboradores, sem dinheiro errado exportado demonstrado. `CLAUDE.md:265`. Se a sondagem revelar dias que demandam decisão do DP, lista ao DP pela saída existente.
- (4) Mudança no juiz da jornada cruza potencialmente DIA-DA-BATIDA-JUIZ-UNICO. `app/chamados/juizes.py:1668`, `app/escala/servico_jornada.py:280`.
- (5) Teto zero. Alimentar a autoridade em lote pode ser uma otimização posterior, preservando o julgamento. `app/docs/LEIS.md:60`, `CLAUDE.md:272`.

| Item | Saída | Motivo | Onde |
|---|---|---|---|
| V3 | FECHAR | Dublê incorreto, percurso real coberto, dano produtivo não provado | `app/chamados/tests/test_avisos.py:154` |
| V4 | JA FAZ | Redirecionamento e cabeçalhos já implementados | `app/chamados/views.py:642`, `app/chamados/views.py:670` |
| O18 | FECHAR | Porta existente, ausência de correção na interface sem impacto medido | `app/chamados/views.py:1350` |
| +5 consultas | FECHAR | Oito pessoas, abaixo do limiar, dano financeiro não demonstrado | `app/docs/BACKLOG.md:3039`, `CLAUDE.md:265` |

Nenhuma obra independente abre entre estes quatro itens.

## 26/12 15:48 · sessao fe8401c2c9af · - · - · origem=Ronald (tmux)

**FERIAS-REMARCA-EM-NOME-DE-QUEM-AGENDOU**

- (0) Aberta desde 24/12. O painel protege a exibição dos atos, mas o escritor permanece incorreto. `app/docs/BACKLOG.md:3037`, `app/core/atos_de_gestao.py:308`, `app/docs/CORTES.md:1813-1817`.
- (1) Remarcar atribui os novos dias a quem agendou, inclusive na auditoria. Cancelar normalmente não registra ato. O cancelamento em lote já registra usuário e identificação do lote em `obs`, além da trilha de rejeição de cada ausência. `app/ferias/views.py:357,618,744`, `app/ferias/services.py:661-674,701-706,711-762`, `app/ponto/services/ausencia.py:767,1649,1764-1772`.
- (2) Em 24/12, 33 linhas posteriores ao agendamento em 120 dias, duas em 12/2026. Pessoas distintas, divergências efetivas de autoria, minutos, cancelamentos sem autoria e exportadas [nao medido]. Sonda mínima: confrontar agendamento, dias derivados e atos contemporâneos comprovados, contar pessoas e dias distintos por competência. `app/docs/BACKLOG.md:3037`.
- (3) LISTA AO DP para conferir os casos de remarcação e medir os cancelamentos comuns. A autoria divergente efetiva e o limiar de abertura ainda [nao verificado]. Lote JA FAZ autoria. `CLAUDE.md:264-272`, `app/ferias/services.py:701-706`.
- (4) HAIKU usa os leitores de férias, mas a autoria pode ser corrigida nas portas existentes sem mudar esses leitores. Gestão de campo já protege sua testemunha. Nenhuma colisão de escritor demonstrada. `app/docs/CORTES.md:1813-1817,2101,2107,2111`.
- (5) Teto proposto de uma volta, se a medida justificar abertura. Apenas autoria prospectiva e trilha. A invalidação atual consulta o juiz dos dias e a guarda da competência, ambos fora da cura. Proibido modificar motor, competências exportadas, escala ou vínculo. `CLAUDE.md:276-281`, `app/docs/LEIS.md:65`, `app/ponto/services/ausencia.py:255-272`, `app/ponto/services/fechamento.py:2173-2180`.

O aval das 20:50 limitava expressamente aquela volta do painel. `app/docs/CORTES.md:1817`.

## 26/12 15:48 · sessao 177f1ebfa829 · - · - · origem=Ronald (tmux)

A obra original está fechada desde 25/12. O saldo continua aberto, com o smoke do Ronald pendente. `app/docs/BACKLOG.md:3046-3047`, `app/docs/CORTES.md:481`.

| Item | Saída proposta | Motivo | Prova |
|---|---|---|---|
| 1 | JA FAZ | Nome já quebra; falta somente teste específico. | `app/templates/chamados/partials/_he_da_central.html:17` |
| 2 | FATIA DE CENTRAL-DE-ACAO-GAVETA | Cabeçalho da tabela sobrepõe título e fechamento da gaveta compartilhada. | `app/static/css/hasner-ponto.css:433-436`, `app/templates/core/_drawer_generico.html:4-7` |
| 3 | OBRA | Texto truncado a 500 px, conforme dado de origem. | `app/templates/chamados/partials/_he_da_central.html:9`, `app/static/css/hasner-ponto.css:411-428` |
| 4 | FECHAR | Rodapé correto; ausência de teste sem dano demonstrado. | `app/templates/chamados/partials/_he_da_central.html:24` |
| 5 | FECHAR | Ocultar contador que falha é comportamento expressamente aprovado. | `app/docs/CORTES.md:1929`, `app/chamados/views.py:848-855` |
| 6 | FECHAR | Comentário impreciso; fallback funciona e tem teste. | `app/templates/chamados/painel_gestao.html:108-126`, `app/chamados/tests/test_atalho_he_na_central.py:388-400` |
| 7 | FECHAR | Gaveta reconta ao abrir; divergência em produção não demonstrada. | `app/chamados/views.py:845-855`, `:874-881` |

Incidência individual dos sete itens [nao medido]. A medida original de 25/12 é de 1686 dias distribuídos em seis linhas, 581 colaboradores e zero minutos alterados, e constitui medida da obra original. `app/docs/BACKLOG.md:3046`, `app/docs/CORTES.md:1925`.

Sondas mínimas, respectivamente: nome longo a 500 px, gaveta rolada com teste de clique no X, cabeçalho a 500 px, rodapé em render com retrato ausente e empresa zerada, frequência de exceções do contador, processo com rota antiga e molde novo, comparação pílula/gaveta após decisão antes do F5. Propostas com base nos caminhos citados acima. [nao verificado]

O item 2 cruza o componente genérico utilizado pela Resolver e pelo posto. `app/templates/chamados/resolver.html:48`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:28`. Registrar na dona, condicionado ao recorte aprovado que preserva a Central. `app/docs/CORTES.md:2054`.

O item 7 compartilha o leitor de HE com a Resolver, e a dona já tem contrato para atualizar suas próprias pílulas após decisão. `app/chamados/views_resolver.py:15`, `:93`, `:116`, `app/docs/CORTES.md:2049`. Todos os itens dispensam mudança de motor, competência exportada, escala e vínculo pelos caminhos examinados.

Para o item 3, teto de uma volta com correção local no cabeçalho e teste Chromium a 500 px usando `app/core/tests/test_smoke_chromium.py:104-114`. Nenhum escritor de negócio, apenas a leitura da gaveta. `app/chamados/views.py:875-881`.

## 26/12 15:48 · sessao 34af3f0daf65 · - · - · origem=Ronald (tmux)

| Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|
| V1 | JA FAZ | Conversa não cobra dia do turno; comportamento deliberado e testado. | app/chamados/juizes.py:346, app/chamados/tests/test_avisos.py:154 |
| F2 | FECHAR | Recusa volta ao DP para revisão; zero casos medidos. | app/ferias/views.py:1010, app/docs/BACKLOG.md:3039 |
| F7 | FECHAR | Custo de 26 ms, sem dano demonstrado; contador exigido. | app/chamados/views.py:715, app/docs/CORTES.md:1875 |
| F8 | JA FAZ | Paginação entregue pela PWA em 25/12. | app/chamados/views.py:625, app/docs/BACKLOG.md:3041 |
| N1 | FECHAR | Retorno GET perde origem; sem caso de produção medido. | app/chamados/views.py:1355, app/docs/BACKLOG.md:3039 |

Nenhuma obra independente abre nestes cinco itens. Teto proposto de zero voltas, segundo CLAUDE.md:260-284. Detalhamento e sondas mínimas encaminhados ao agente principal.

## 26/12 15:45 · sessao b9e0ac4306e8 · PLANO-DE-FOLGAS-RECORTE · sonda · origem=Code

RESUMO: achado | proximo: incorporar a cura na ESCOPO-POR-BASE | onde: app/docs/BACKLOG.md:2946

## 1. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** Defeito estrutural de autorização. O Plano de Folgas exige `ver_escalas`, mas busca todos os vínculos da empresa escolhida. O recorte por posto é opcional e controlado pelo solicitante. `app/escala/views_plano_folgas.py:25-28,37-76`

2. **Quanto afeta?** Na sonda fornecida, de 26/12:
   - 26 contas com `ver_escalas` — 11 DP, 5 supervisão e 10 admin TI.
   - 594 pessoas distribuídas em quatro empresas.
   - **Zero contas com exposição excedente.**
   - **Zero dessas contas afetadas entraram nos últimos 30 dias**, pois o conjunto afetado é vazio. Datas de último acesso das demais contas [nao verificado].
   - Exposição nas outras portas, gravações indevidas anteriores e impacto financeiro [nao verificado].

   A regra dos dez colaboradores trata da medição de impacto de cálculo, em colaboradores, dias e minutos por competência. Não autoriza tolerar furos de permissão. O texto diz que vale para toda abertura, sem excepcionar expressamente segurança. `CLAUDE.md:250-253,263-269`

3. **Cabe em saída existente?** A cura exige aplicar o juiz de visibilidade que já existe. Lista ao DP ou ajuste cadastral não corrige a autorização das portas. `app/colaboradores/mixins.py:238-265`

4. **Depende de juiz em obra?** Sim. **ESCOPO-POR-BASE** está registrada em curso e prevê alterar `get_postos_visiveis`, do qual depende `get_colaboradores_visiveis`. A GESTAO-DE-CAMPO-SUPERVISORES está fechada. HAIKU-OPERADOR-PERGUNTA consome o juiz existente. Outra obra viva alterando diretamente a view ou seu template [nao verificado]. `app/docs/BACKLOG.md:2946,3057,3061`; `app/colaboradores/mixins.py:258-260`; `app/docs/CORTES.md:2101`

5. **Ap​​etite. NAO ABRE como obra independente.** Incorporar uma fatia à ESCOPO-POR-BASE, conforme a PARADA 3. Teto proposto de uma fatia, com até duas voltas. Teto contratado dessa fatia [nao verificado]. `CLAUDE.md:273-282`

## 2. A classe

Todas as rotas abaixo têm prefixo `/escala/`. `app/config/urls.py:27`

### Leitura

| Rota | Função | Exposição e recorte |
|---|---|---|
| `plano-folgas/` | `plano_folgas` | Nomes, postos e folgas do mês. Sem recorte de visibilidade. `app/escala/views_plano_folgas.py:37-76`; `app/templates/escala/plano_folgas.html:74` |
| `tipos/` (HTML e fragmento HTMX) | `lista_tipos_escala` | Pessoas por escala, contagens e busca nominal. Sem recorte de visibilidade. `app/escala/views.py:166-167,267-319`; `app/templates/escala/_tipos_resultado.html:79-110` |
| `tipos/<tid>/colaboradores/` | `colaboradores_por_escala` | JSON de nome, matrícula, empresa e posto. Sem recorte. `app/escala/views.py:357-369` |
| `tipos/<tid>/colaboradores/buscar/` | `escala_buscar_colabs` | JSON de ativos disponíveis para vinculação. Sem recorte. `app/escala/views.py:466-486` |
| `folgas/` | `lista_folga_calendarios` | Nomes e contagem de pessoas vinculadas a cada calendário. Sem recorte. `app/escala/views.py:518-546` |
| `tipos/<tid>/excluir/` | `excluir_tipo_escala` | A mensagem de recusa revela contagens de vínculos ativos e históricos de toda a escala. Sem recorte. `app/escala/views.py:390-410` |

### Gravação

| Rota | Função | Efeito e recorte |
|---|---|---|
| `plano-folgas/toggle/` | `plano_folgas_toggle` | Prévia e confirmação de alteração de folga por ID de vínculo. Sem recorte. `app/escala/views_plano_folgas.py:135-176` |
| `plano-folgas/aplicar/` | `plano_folgas_aplicar` | Prévia e gravação em lote por IDs de vínculos. Sem recorte. `app/escala/views_plano_folgas.py:182-252` |
| `tipos/<tid>/colaboradores/remove/` | `escala_remove_colab` | Encerra vínculo ativo de pessoa indicada no POST. Sem recorte. `app/escala/views.py:490-514` |
| `folgas/<cid>/aplicar/` | `aplicar_folga_calendario` | Troca calendário, materializa folgas e relavra células de todos os vínculos ativos do tipo. Sem recorte. `app/escala/views.py:610-659` |
| `folgas/<cid>/editar/` | `editar_folga_calendario` | Alteração do calendário compartilhado e sincronização das fotos futuras de todos os vínculos associados. Sem recorte. `app/escala/views.py:550-596`; `app/escala/folgas.py:799-829` |
| `tipos/<tid>/wizard/salvar/` | `wizard_salvar` | Alteração do template compartilhado, com regeneração de células atuais e futuras dos seus vínculos. Sem recorte. `app/escala/views_wizard.py:97-120`; `app/escala/services/cadastro_tipo.py:309-373` |

### Portas com outra autorização

- `cadastro-x-realidade/` e `cadastro-x-realidade/?formato=pdf` — `cadastro_x_realidade`. Lista e PDF sem recorte por colaborador. Exigem a ação singular `ver_escala`, diferente da ação investigada. `app/escala/views.py:23,747-772`; `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8`
- `tipos/propostas-limbo.pdf` — `propostas_limbo_pdf`. Redireciona para Cadastro x Realidade. `app/escala/views.py:662-672`
- As três ações de régua e aplicação de proposta usam `_is_gestor`, com alcance também superior ao juiz de visibilidade. `app/escala/views.py:675-744`; `app/chamados/views.py:41-44`

As demais portas de busca, cópia, criação e prévia de templates operam sobre definições de escala e calendário. `app/escala/views.py:375-387,419-464`; `app/escala/views_wizard.py:64-95,136-200,225-269`; `app/escala/services/cadastro_tipo.py:391-412`

## 3. Há lei autorizando visão da empresa inteira?

**Não encontrei** nos quatro documentos pedidos nem nos comentários pesquisados. [nao verificado] quanto a eventual corte fora da cópia.

O código distingue expressamente a ação permitida do universo de pessoas visíveis. Supervisão vê as empresas dos seus setores. Supervisor de posto vê somente os colaboradores dos seus postos. `app/colaboradores/mixins.py:238-265,322-349`

O corte HAIKU-OPERADOR-PERGUNTA confirma essa composição expressamente para `ver_escalas`. `app/docs/CORTES.md:2101`; `app/docs/LEIS.md:756`

## 4. Cura na origem

- Usar `get_colaboradores_visiveis` como fonte única do recorte por ator nas portas de escala. `app/colaboradores/mixins.py:238-265`
- Aplicá-lo antes da busca, agregação, montagem de fragmentos e PDF.
- Resolver IDs de gravação pelo mesmo universo autorizado, inclusive na confirmação.
- Nas alterações compartilhadas, recusar o ato se houver vínculos fora do universo autorizado, preservando a propagação integral.
- DP, admin e supervisão mantêm os resultados quando já possuem visibilidade integral. `app/colaboradores/mixins.py:248-260`
- **RED leitura:** supervisor de um posto recebe somente nomes do seu posto, inclusive no JSON e HTMX.
- **RED gravação:** tentativa de alterar folga ou vínculo de pessoa de outro posto é recusada, sem alteração persistida.
- **RED lote:** incluir vínculo invisível em lote ou template compartilhado deve impedir a gravação indevida.

Desenho proposto, execução dos RED [nao verificado].

## 5. Perguntas de lei para Ronald

**Zero.** O juiz de visibilidade existente e o corte HAIKU já determinam o recorte. `app/colaboradores/mixins.py:238-265`; `app/docs/CORTES.md:2101`

## 26/12 15:44 · sessao d5d10988292e · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes, prova na VM e verificador | onde: bin/tentativa.py:135

## Cura entregue

- O pai guarda o código da primeira leitura do PID da porta e espera todos os descendentes. O marcador `None` permite preservar inclusive uma saída real 90. `bin/tentativa.py:124–137`
- C20 cobre a reutilização do PID, o esgotamento das leituras, as saídas 0, 3, 75 e 90, KILL e ausência de leitura da porta. `bin/tests/test_tentativa.sh:282–299`
- C7 ganhou a prova adicional de saída 1, estado vermelho e fim cru `exit-code/exited/1`. `bin/tests/test_tentativa.sh:199–204`
- A linha de dispensados foi preservada. `bin/tests/test_tentativa.sh:304`

**`wc -l` medido**

| Arquivo | Base | Entrega | Teto |
|---|---:|---:|---:|
| bin/tentativa.py:221 | 220 | 221 | 225 |
| bin/tests/test_tentativa.sh:310 | 290 | 310 | 310 |

`git diff --check` retornou 0. O diff contém somente os dois arquivos autorizados.

## RED e execução local

Na BASE `b60bd3341`, com o teste novo:

```text
VERMELHO C20: rc esperado 1, veio 0
```

Na cura, rc 0 em 6,543 segundos:

```text
VERDE C10 [nao verificado]
VERDE C12 [nao verificado]
VERDE C14 [nao verificado]
VERDE C15 [nao verificado]
VERDE C19 [nao verificado]
VERDE C20 [nao verificado]
DISPENSADOS C1 C2 C3 C4 C5 C6 C7 C8 C9 C11 C13 C16 C17 C18 por falta do systemd do usuario (rodam na prova da VM)
```

`bin/tests/test_tentativa.sh:282–310`

Os 14 casos dispensados, inclusive a ampliação de C7, o teto de 53 segundos com barramento, a suite inteira e o pouso estão [nao verificado]. [nao verificado]

## Mutantes

Resultados observados localmente:

| Mutante | Caso | Resultado |
|---|---|---|
| M1 | C14 | resultado deu verde | [nao verificado]
| M2 | C14 | forma deu verde | [nao verificado]
| M3 | C14 | codigo deu verde | [nao verificado]
| N1 | C14 | orfa deu verde | [nao verificado]
| N2 | C14 | campo-duplicado deu verde | [nao verificado]
| N3 | C14 | abriu-duplicada deu verde | [nao verificado]
| P3 | C19 | rc esperado 75, veio 90 |
| P6 | C19 | rc esperado 1, veio 0 |
| P7 | C20 | rc esperado 1, veio 0 |

Todos os resultados acima deram vermelho no caso indicado. `bin/tests/test_tentativa.sh:116–122,263–299`

M5 passou em C10 no isolamento e falhou posteriormente por ausência de barramento. Sua mordida depende da execução na VM [nao verificado]. M4, M6, M7, M8, M9, P1, P2, P4 e P5 [nao verificado]. [nao verificado]

### Aplicabilidade

Conferi com `git apply --check` sobre a cópia curada:

- M1, M4, M5, M7, M8, N1, N2, N3, P1 e P2 aplicam literalmente como fornecidos em x_3.
- M2, M3, M6 e M9 falham na BASE e na cura por contexto desatualizado. Seus patches ajustados estão abaixo.
- P3, P4, P5, P6 e P7 também passaram no `git apply --check`. `bin/tentativa.py:124–137`

O x_3 fornecido contém 18 mutantes anteriores. Os outros seis mencionados no aval estão [nao verificado].

### P3 — descarta o Popen — C19

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -124,7 +124,7 @@
 def pai(comando):
     if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
         return 90
-    porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
+    porta_pid = subprocess.Popen(comando).pid
     codigo = None
     while True:
         try:
@@ -132,7 +132,7 @@
         except ChildProcessError:
             return 90 if codigo is None else codigo  # so volta quando nenhum descendente sobrou
         # O PID da porta pode ser reutilizado depois que o pai a colheu.
-        if pid == porta.pid and codigo is None:
+        if pid == porta_pid and codigo is None:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
 
```

### P4 — retorna antes de colher os descendentes — C16

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -134,7 +134,7 @@
         # O PID da porta pode ser reutilizado depois que o pai a colheu.
         if pid == porta.pid and codigo is None:
             codigo = os.waitstatus_to_exitcode(status)
-            codigo = codigo if codigo >= 0 else 128 - codigo
+            return codigo if codigo >= 0 else 128 - codigo
 
 def lanca(args):
     if (RAIZ / '.git').is_file():
```

### P5 — remove a adoção dos órfãos — C16

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -122,8 +122,6 @@
 
 
 def pai(comando):
-    if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
-        return 90
     porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
     codigo = None
     while True:
```

### P6 — devolve zero incondicionalmente — C19

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -130,7 +130,7 @@
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
-            return 90 if codigo is None else codigo  # so volta quando nenhum descendente sobrou
+            return 0  # so volta quando nenhum descendente sobrou
         # O PID da porta pode ser reutilizado depois que o pai a colheu.
         if pid == porta.pid and codigo is None:
             codigo = os.waitstatus_to_exitcode(status)
```

### P7 — remove a trava da primeira leitura — C20

Este patch repõe exatamente o código da BASE. O RED foi reproduzido com esse conteúdo. `bin/tentativa.py:125–137`

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -125,14 +125,13 @@
     if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
         return 90
     porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
-    codigo = None
+    codigo = 90
     while True:
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
-            return 90 if codigo is None else codigo  # so volta quando nenhum descendente sobrou
-        # O PID da porta pode ser reutilizado depois que o pai a colheu.
-        if pid == porta.pid and codigo is None:
+            return codigo  # so volta quando nenhum descendente sobrou
+        if pid == porta.pid:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
 
```

### Ajustes de contexto dos mutantes anteriores

M2 — ignora a forma — C14.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -72,7 +72,7 @@
 
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
 def ambiente_systemd():
     return {'XDG_RUNTIME_DIR': f'/run/user/{os.getuid()}', **os.environ}
```

M3 — ignora o código de saída — C14.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -72,7 +72,7 @@
 
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and fechou[0]['forma'] == 'exited')
 
 def ambiente_systemd():
     return {'XDG_RUNTIME_DIR': f'/run/user/{os.getuid()}', **os.environ}
```

M6 — devolve o código do cliente — C2.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -151,7 +151,7 @@
     pasta = Path(args.pasta).resolve()
     gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
@@ -161,12 +161,7 @@
         f'--setenv=PATH={caminho}', '--', '/usr/bin/python3', '-B', str(SCRIPT), 'pai', '--',
         '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
-    _, fechamentos, integro = le(tentativa)
-    if verde(fechamentos, integro): [nao verificado]
-        return 0
-    codigo = codigo_saida(fechamentos, integro)
-    print(f'{tentativa}: fim sem verde (rc {codigo})', file=sys.stderr) [nao verificado]
-    return codigo
+    return cliente.returncode
 
 
 def valida(expressao):
```

M9 — expõe argumentos na descrição — C11.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -153,7 +153,7 @@
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
     subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
-        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
+        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo} ' + ' '.join(args.argumentos[1:]),
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60', '-p', 'OOMPolicy=stop',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
```

## Quem mais lê

- Escritor do registro e leitores internos. `bin/tentativa.py:16,32–44,83–121, release 164`
- Leitor externo do registro confirmado pelo censo literal e C15. `bin/tests/test_tentativa.sh:34,123–145`
- Coletor da linha `DISPENSADOS`. `bin/suite_impacto_host.sh:75–79`
- Teste do coletor com selo sintético. `bin/tests/test_suite_impacto.py:761–789`

LEI-AKITA: origem=bin/tentativa.py:124–137, testemunha=primeira leitura de waitpid, RED=bin/tests/test_tentativa.sh:282–299, quem-mais-le=censo acima, juizes novos=0, padrao=n/a (instrumento).

Entrega da construção concluída. Certificação pelo Code e pelo opus verificador [nao verificado].

## 26/12 15:43 · sessao af6721afad37 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os oito RED e encaminhar ao opus verificador | onde: app/chamados/services/fio.py:850

- **C-1:** Imports locais restaurados, inclusive os exclusivos de `estado_primeiro`. Mutante: devolver os imports ao topo. `app/chamados/services/fio.py:918,945,977,1028,1055,1142`.
- **C-2:** Imports de `ponto` adiados para as funções consumidoras. Mutante: subir os três imports ao topo. `app/chamados/services/resolver_he.py:23,100`.
- **C-3:** Marcador inválido reinicia explicitamente a lista. Mutante: restaurar o `pass`. `app/chamados/views_resolver.py:155`.
- **C-4:** Recuo do E08 corrigido nos dois campos, com correspondência textual confirmada por AST. Mutante: restaurar o recuo anterior. `app/chamados/tests/e4b_c12_sitios.json:441`, `app/chamados/services/fio.py:1151`.
- **C-5:** Varredura sem outro achado novo. Os dois `except-pass` preexistentes em `app/colaboradores/views.py:1380,2399` já constam da exceção contratual em `app/ponto/tests/test_contract_no_except_pass.py:24`.

Suite e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 26/12 15:38 · sessao b2c6bbfc8861 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | commit e12e24cc89701ec8307de8f0da2f806cda3c1276 | proximo: encerrar a obra e devolver ao Ronald, conforme o teto do aval | onde: app/docs/CORTES.md:2105

## 1. Bloqueios que permanecem

A classificação segue o PRINCÍPIO 7b, considerando regressão, permissão, integridade dos dados e entrega obrigatória. `CLAUDE.md:161-179`.

### B01 — Permissão pelo roteamento e desempate

**Classe: bloqueio de permissão. Curado em parte.**

A permissão agora antecede a busca no desempate, e os candidatos são cruzados com a visibilidade vigente. A cura desse percurso foi na origem. `app/core/views_ia.py:950-961`.

Permanece um escape pela própria porta de desempate:

1. O usuário recebe dois candidatos.
2. Um deles deixa de estar no seu universo visível.
3. O usuário responde com o nome completo ou CPF desse candidato.
4. A busca restrita devolve zero. A função retorna `None` e a pergunta segue para o serviço geral.

`app/core/views_ia.py:971-974,1016-1019,1047-1054`.

A mensagem sem assunto explícito pode seguir para a busca global pela credencial da mensageria. Essa busca ocorre antes da montagem da resposta e sem a identidade do administrador. `mensageria/nucleo/views.py:145-153`; `mensageria/nucleo/ferramentas.py:648-668,676-705`; `app/api/views_mensageria.py:1029-1039`.

O mesmo risco existe no reconhecimento inicial. A precedência da lista usa `_ASSUNTO_DA_PESSOA`, que exclui escala e os termos gerais de colaborador. Uma frase como “relatório de escalas do Ponto Azul” encontra `ponto` e pode seguir ao chat geral. `mensageria/nucleo/catalogo.py:25-48,173-186`.

Também permanecem nomes válidos de duas letras excluídos pelo roteador, como `Vi`. O leitor oficial admite palavras de duas letras. `mensageria/nucleo/catalogo.py:67-69,106-111`; `app/core/busca.py:63-64,143-153`.

**Testes:** a consulta por número e a busca nominal restrita estão cobertas. A escolha nominal fora da visibilidade seguida pela API geral ficou descoberta. O teste da pergunta nova utiliza um serviço falso que devolve diretamente uma resposta. `app/core/tests/test_ia_catalogo_chat.py:205-229,258-265,615-643`.

**Destino:** Ronald. Incidência em produção [nao verificado].

### B02 — Navegador e histórico do chat anterior

**Classe: bloqueio de regressão. Curado em parte.**

O servidor marca corretamente as respostas do catálogo como transitórias, e a tela respeita essa marca. A restauração voltou a ser imediata. `app/core/views_ia.py:942-943`; `app/templates/core/_copiloto.html:155-163,227-234`.

A comparação com a base revela uma regressão que o acerto W-1 deixou passar.

- Na base, a pergunta é guardada imediatamente ao enviar.
- Na versão atual, a pergunta só entra no armazenamento depois de uma resposta válida e persistível.
- Se o usuário trocar de página enquanto a resposta normal estiver pendente, perde a pergunta que acabou de enviar.

`07a8a401:app/templates/core/_copiloto.html:142-173`; `app/templates/core/_copiloto.html:214-231`.

O próprio teste novo cristaliza essa diferença ao exigir que o armazenamento continue com o conteúdo anterior enquanto a pergunta nova está pendente. `app/core/tests/test_smoke_clique_ia_perguntar.py:272-311`.

Os erros de conexão do chat anterior também deixaram de ficar no histórico persistente. Na base, o `catch` gravava a bolha. Agora ela é transitória. `07a8a401:app/templates/core/_copiloto.html:188-189`; `app/templates/core/_copiloto.html:234`.

**Destino:** Ronald. A proteção do catálogo funciona, mas a preservação integral do histórico anterior ficou incompleta.

### B04 — Auditoria das recusas de arquivo

**Classe: bloqueio de entrega obrigatória. Curado em parte.**

As novas auditorias de demora, indisponibilidade, envelope inválido, falha do interpretador e ausência de permissão foram centralizadas corretamente no escritor estrito. `app/core/views_ia.py:994-997,1055-1082`; `app/core/ia_catalogo.py:891-907,937-978`.

A recusa de um arquivo conhecido, quando o usuário perde **todas** as ações, conserva os parâmetros guardados. O formato inválido também recebe esse tratamento. `app/relatorios/views.py:1553-1571`.

Entretanto, se perder `ver_ausencias` e conservar `ver_cadastro`, passa pela porta geral da IA e chega a `consultar`. Nessa função, o filtro cadastral guardado por nome é convertido em `None` para auditoria, antes de qualquer busca, e a permissão faltante encerra o percurso. Perde-se um parâmetro conhecido do pedido.

`app/relatorios/views.py:1573-1577`; `app/core/ia_catalogo.py:916-935,1020-1034`.

**Testes:** `test_acao_retirada_antes_do_clique` exercita exatamente a perda parcial de permissão, porém confere somente saída e ação faltante. A prova dos parâmetros completos está concentrada na perda total de permissões. `app/core/tests/test_ia_catalogo_arquivo.py:181-201,534-560`.

**Destino:** Ronald.

### B05 — Ausência aberta e arquivo baixado depois

**Classe: bloqueio de consistência da entrega. Curado em parte.**

A frase principal agora declara quantos afastamentos estão abertos e até quando foram contados. O período corrente deixa de contar dias futuros. `app/core/ia_catalogo.py:238-242,283-287`.

A consulta e o arquivo ainda podem apresentar números diferentes, com o mesmo banco e os mesmos parâmetros, exclusivamente pela mudança do dia.

O dia da resposta é guardado na sessão, mas seu aproveitamento na leitura é exclusivo da escala sem período. A ausência usa o dia atual do clique. `app/core/views_ia.py:920-926`; `app/relatorios/views.py:1554-1557,1574-1575`; `app/core/ia_catalogo.py:1128-1131`.

Exemplo deduzido diretamente do código: um afastamento aberto contado até 26/12 em uma consulta sem período ganha mais um dia no arquivo baixado em 27/12. Nenhuma alteração cadastral é necessária. `app/core/ia_catalogo.py:241-242`.

A revalidação das permissões e dos dados no clique continua necessária. O problema é a alteração implícita da referência temporal da conta. O teste equivalente da escala já preserva essa referência. `app/core/tests/test_ia_catalogo_arquivo.py:213-222,430-447`.

**Testes:** os arquivos de ausência aberta são conferidos no mesmo dia. Falta a prova atravessando a mudança de data. `app/core/tests/test_ia_catalogo_arquivo.py:144-163,573-587`.

**Destino:** Ronald.

### B07 — Regressão de uma troca de escala

**Classe: bloqueio de regressão de ação existente. Curado em parte.**

O caso `passou_de_44h` recuperou a resposta anterior, e os novos termos de relatório foram incorporados. `app/core/views_ia.py:1095-1098`; `app/core/tests/test_ia_catalogo_chat.py:132-144,546-555`.

A nova condição de relatório quebra uma frase de ação reconhecida pela base:

> passa para a escala 12x36 do João, o arquivo está anexado

A base declara expressamente `passa para a escala` como gatilho de troca e aceita `passa ` como verbo de ação. `07a8a401:app/core/intake.py:155-171,191-209`.

Na versão atual, `pede_relatorio` encontra `arquivo` e exclui `passa` dos verbos que preservariam a ação. Retorna verdadeiro, e `intencao_da_frase` devolve `None`. A frase escapa da ação de troca. `app/core/intake.py:212-239`.

O roteador da mensageria encontra escala e pedido de arquivo, encaminhando ao catálogo. `mensageria/nucleo/catalogo.py:25-29,181-186`.

**Teste:** `test_todos_os_verbos_de_acao_com_anexo` aceita expressamente `passa` como palavra compartilhada. A única prova pela porta completa usa `Troque`. A classe de ações que a base reconhecia por `passa para a escala` ficou descoberta. `app/core/tests/test_ia_catalogo_chat.py:557-569`.

**Destino:** Ronald.

### B10 — Link do conselho de escala

**Classe: bloqueio de permissão. Curado em parte.**

A volta corrigiu a identidade do vínculo analisado, o mês de referência e a mensagem dirigida a quem pode editar. O teste passou a abrir o destino efetivo e encontrar a escala anterior. `app/core/ia_catalogo.py:504-525`; `app/core/tests/test_ia_catalogo.py:1399-1447`.

O novo destino, porém, recebe a empresa inteira. A tela do plano de folgas:

- Exige `ver_escalas`.
- Busca todos os vínculos do mês daquela empresa.
- Renderiza todas as linhas no HTML, marcando as demais como `hidden`.

`app/escala/views_plano_folgas.py:25-54,61-82`; `app/templates/escala/plano_folgas.html:68-88`.

Um supervisor restrito a determinados postos pode consultar legitimamente uma pessoa do seu posto e receber, pelo link do catálogo, o HTML com pessoas de outros postos da empresa. Seu universo oficial é restrito pelos postos visíveis. `app/colaboradores/mixins.py:238-262`.

O teste usa um usuário `is_staff=True` sem perfil restritivo, que pela compatibilidade do sistema recebe o perfil DP/RH. Portanto, demonstra a abertura do vínculo histórico, mas não a preservação do recorte de pessoas. `app/core/tests/test_ia_catalogo.py:1406-1425`; `app/colaboradores/mixins.py:154-176`.

**Destino:** Ronald. O destino já existia, mas a obra passou a oferecê-lo diretamente dentro de uma consulta com recorte obrigatório. [nao verificado]

### B13 — Falso acerto no exame

**Classe: bloqueio de integridade do julgamento. Curado em parte.**

As saídas desconhecidas, os assuntos em caixa incorreta e os rótulos inventados deixaram de ser aceitos. A validade do veredito passou a depender da lista declarada. `eval/juiz.py:25-40,270-286`.

Permanece um falso acerto demonstrável no próprio caso golden do relatório de duas pessoas.

O período esperado contém:

```json
{"inicio_dia": 13, "fim_dia": 22}
```

`eval/golden.py:14-18`.

O período abaixo passa pela conferência do juiz:

```json
{"inicio_dia": 13.0, "fim_dia": 22.0}
```

O juiz compara os dicionários por igualdade, que em Python considera iguais esses inteiros e floats. O core exige explicitamente `type(v) is int`, recusando o pedido. `eval/juiz.py:252-253,282`; `app/core/ia_catalogo.py:63-67`.

Além disso, a identificação de uma pergunta antiga encaminhada indevidamente ao catálogo depende da presença de `pedido`. Uma resposta marcada `catalogo=True`, mas sem pedido devido à falha do interpretador, escapa dessa classificação determinística. `eval/juiz.py:303-309`; `mensageria/nucleo/catalogo.py:264-267`.

**Testes:** cobrem o tipo externo do período, mas deixam seus valores internos sem essa prova. `eval/test_catalogo.py:76-96,111-125`.

**Destino:** Ronald.

---

## 2. Censo dos bloqueios e itens de fila anteriores

Os sete bloqueios acima contabilizam as causas ainda abertas. O saldo de B06 integra a falha de reconhecimento de pessoa de B01.

| Item de x_2 | Veredito | Produção e teste | [nao verificado]
|---|---|---|
| B01 — Permissão | **Curado em parte.** | `app/core/views_ia.py:950-974`; `app/core/tests/test_ia_catalogo_chat.py:615-643`. |
| B02 — Navegador | **Curado em parte.** Transitoriedade correta, regressão do histórico. | `app/templates/core/_copiloto.html:214-234`; `app/core/tests/test_smoke_clique_ia_perguntar.py:272-311,426`. |
| B03 — CPF e texto livre | **Curado na origem.** Canonização e referências do CPF ambíguo. | `app/core/ia_catalogo.py:981-986,1040-1053,1101-1115`; `app/core/tests/test_ia_catalogo_chat.py:704-748,791-802`. |
| B04 — Auditoria | **Curado em parte.** | `app/core/views_ia.py:1055-1082`; `app/core/tests/test_ia_catalogo_chat.py:645-703`; ressalva acima. |
| B05 — Ausência aberta | **Curado em parte.** Conta e declaração corretas no mesmo dia. | `app/core/ia_catalogo.py:238-287`; `app/core/tests/test_ia_catalogo_arquivo.py:573-587`. |
| B06 — Continuidade | **Curado em parte.** Novembro sozinho e Li funcionam. A exclusão de outros nomes curtos permanece. | `mensageria/nucleo/catalogo.py:106-111,155-198`; `mensageria/nucleo/tests/test_catalogo.py:129-147,322-331`. |
| B07 — Ordem e ações | **Curado em parte.** | `app/core/intake.py:212-239`; `app/core/tests/test_ia_catalogo_chat.py:546-569`. |
| B10 — Conselho | **Curado em parte.** Vínculo certo, recorte do destino incompleto. | `app/core/ia_catalogo.py:504-525`; `app/core/tests/test_ia_catalogo.py:1399-1447`. |
| B12 — Pedido malformado | **Curado na origem**, quanto aos contraexemplos anteriores. | `app/core/ia_catalogo.py:850-867`; `mensageria/nucleo/catalogo.py:211-223`; `app/core/tests/test_ia_catalogo_chat.py:749-758`; `mensageria/nucleo/tests/test_catalogo.py:281-292`. |
| B13 — Exame | **Curado em parte.** | `eval/juiz.py:270-286`; `eval/test_catalogo.py:89-96,146-154`. |
| B14 — Rejulgamento | **Curado na origem.** Trava, fusão dos vereditos e publicação atômica. | `eval/juiz.py:43-63,435`; `eval/test_catalogo.py:160-184`. |
| F02 — Carregamento de escala | **Fila.** Permanece a composição repetida dos carregadores oficiais. | `app/core/ia_catalogo.py:383-392`; `app/escala/alimentacao.py:350-374`. |
| F03 — Avisos órfãos de saldo | **Curado.** A projeção redundante saiu. | `app/core/ia_catalogo.py:331-336`; `app/core/tests/test_ia_catalogo_chat.py:777-789`. |

B08, B09 e B11 continuam com as respectivas curas anteriores preservadas. As provas estão em `app/core/tests/test_ia_catalogo.py:409,457,1344,1365` e `app/core/tests/test_ia_catalogo_arquivo.py:296,319,341,351,384`.

**Destino de F02:** esmeril, conforme o contrato x_3. `CLAUDE.md:173-174`.

## 3. Comparação com o chat de produção da base

Consegui consultar os objetos Git da base indicada no repositório local. A cópia de trabalho entregue para verificação não possui `.git`. A identidade independente de cada arquivo da cópia com o objeto Git está [nao verificado].

| Percurso | Resultado da comparação |
|---|---|
| Fila, hora, HE, folha | As respostas normais do caminho anterior conservam seu envelope. A exceção de `capacidade_ausente` ganhou a condição correta para 44h. `app/core/views_ia.py:1094-1102`; `eval/test_catalogo.py:46-49`. |
| Lançar, corrigir, agendar e cobrar | A porta existente continua sendo utilizada quando a intenção é reconhecida. `app/core/views_ia.py:317-336,1020-1046`. |
| Trocar escala e anexo | Regressão concreta descrita em B07. |
| Desempatar ação anterior | Continua usando a busca anterior à obra. O desempate novo do catálogo tem a proteção parcial descrita em B01. `app/core/views_ia.py:338-370,946-980`. |
| Permissão geral da IA | A união das permissões existentes continua derivada do mapa original. `app/core/ia_acoes.py:29-51,76-82`. |
| Histórico guardado | Regressão concreta descrita em B02. |
| Auditoria | Pergunta normal respondida pelo serviço anterior segue sem linha nova. Demora, indisponibilidade e ausência de permissão ganharam as linhas previstas em V-2. `app/core/views_ia.py:994-997,1055-1102`; `app/core/tests/test_ia_catalogo_chat.py:645-703`. |

As respostas reais do modelo e a incidência dessas diferenças nas conversas humanas de produção estão [nao verificado].

## 4. O que fica guardado

| Destino | Veredito |
|---|---|
| Navegador | Consultas marcadas como transitórias ficam no fio aberto. Respostas do chat geral continuam podendo guardar pergunta inteira, nome, CPF e texto médico. `app/templates/core/_copiloto.html:166-172,214-234`. |
| Sessão | Pessoas resolvidas ficam pelo nome cadastral e referência. CPF ambíguo fica pelas referências autorizadas. Filtros reconhecidos ficam pelo nome cadastral ou ID. Períodos ficam absolutos. `app/core/ia_catalogo.py:981-986,1040-1053,1101-1115`; `app/core/views_ia.py:908-933`. |
| Auditoria | Guarda autor, referências, assunto, parâmetros e motivo. A falha de conservação de parâmetro na recusa parcial está em B04. `app/core/ia_catalogo.py:891-907,916-978`. |
| Diário | Guarda a pergunta com a máscara existente de CPF e os assuntos reconhecidos. Nome e texto livre da pergunta continuam possíveis. A resposta registrada pelo catálogo contém somente os assuntos. `mensageria/nucleo/diario.py:68-77,129-145`; `mensageria/nucleo/catalogo.py:258-263`. |
| Modelo | Recebe a pergunta original e o pedido anterior canônico. O conteúdo das linhas consultadas pelo core fica fora desse percurso. `mensageria/nucleo/catalogo.py:200-209,257`; `app/core/ia_catalogo.py:1124-1133`. |
| Log | A falha de transporte registra classe da exceção e duração. O diário registra exceções de gravação com `exc_info=True`. O conteúdo efetivamente gravado nos logs está [nao verificado]. `app/core/views_ia.py:1057-1058`; `mensageria/nucleo/diario.py:143-145`. |

A comparação com a base confirmou que `hxIaFio` guardava objetos `{q,t,c}` e que a sessão mantinha a proposta e a ação em curso. `07a8a401:app/templates/core/_copiloto.html:141-156`; `07a8a401:app/core/views_ia.py:93,225`.

Assim, a retirada da limpeza de consultas antigas do navegador é correta diante do dado fornecido de que nenhuma versão desta obra foi ao ar. A inexistência desses estados em produção foi informada em x_3. Conferência direta de produção [nao verificado].

### Auditoria estrita

Quando `observ.evento` falha com `estrito=True`, a exceção propaga e a resposta ou o arquivo deixam de sair. `app/core/observ.py:94-110`; `app/core/tests/test_ia_catalogo_chat.py:679-703`; `app/core/tests/test_ia_catalogo_arquivo.py:397-404`.

No navegador, uma resposta HTTP de erro é convertida na mensagem genérica de falha do assistente. Para a recusa inicial HTTP 403, vale o mesmo tratamento. `app/templates/core/_copiloto.html:224-234`. O resultado HTTP efetivo da falha inesperada em produção está [nao verificado].

A auditoria tem um escritor central. As fronteiras cobertas conferem o incremento de uma linha por tentativa. `app/core/ia_catalogo.py:891-907`; `app/core/tests/test_ia_catalogo_chat.py:645-677`.

## 5. Ausências abertas e filtros

### A conta

Considerando um afastamento aberto iniciado em 15/11 e a consulta realizada em 26/12, o funcionamento deduzido é:

| Período pedido | Dias no período | Declaração |
|---|---:|---|
| 01/12 a 20/12 | 20 | Até o fim do período. |
| 01/12 a 31/12 | 26 | Até hoje. |
| Janeiro futuro | 0 | Até hoje. |
| Sem período | 42 | Histórico transcorrido até hoje. |

`app/core/ia_catalogo.py:190-192,238-242,283-287`; `app/ponto/turnos.py:2927-2944`.

A raiz aberta permanece elegível em uma janela futura pelo leitor oficial de vigência. Por isso pode aparecer como um lançamento com zero dias transcorridos naquela janela. `app/ponto/turnos.py:3473-3520`.

Texto, lista, PDF e CSV consomem a mesma projeção da consulta. A ressalva da mudança de dia está em B05. `app/core/ia_catalogo.py:771-793,806-821`; `app/relatorios/views.py:1574-1583`.

### Filtros

| Entrada | Comportamento |
|---|---|
| Nulo | Recusa antes da leitura de pessoas. `app/core/ia_catalogo.py:850-867`; `app/core/tests/test_ia_catalogo_chat.py:749-758`. |
| Desconhecido | Recusa. O texto arbitrário do filtro não fica na sessão. `app/core/ia_catalogo.py:1035-1053`. |
| Cadastro existente fora da visibilidade | Mesma recusa por ausência no universo visível. `app/core/ia_catalogo.py:1040-1051`; `app/core/tests/test_ia_catalogo_chat.py:767-775`. |
| Nome com maiúsculas ou espaços externos | Busca `iexact` após `strip`, guardando nome cadastral. `app/core/ia_catalogo.py:1044-1053`; `app/core/tests/test_ia_catalogo_chat.py:715-748`. |
| Dois cadastros de posto, praça ou empresa com o mesmo nome | O filtro alcança a união dos cadastros homônimos dentro da visibilidade. A auditoria registra os respectivos IDs. `app/core/ia_catalogo.py:1045-1053`. |
| Duas pessoas com mesmo nome | Pede escolha e conserva o restante do pedido. Ressalvas de permissão e reconhecimento em B01 e B06. `app/core/ia_catalogo.py:1072-1115`; `app/core/tests/test_ia_catalogo.py:115-134`. |

O caso de dois locais homônimos permanece sem prova específica identificada. [nao verificado].

## 6. Segunda regra, mensageria e exame

A leitura dos quatro assuntos permanece ligada aos leitores oficiais:

- Ausências — `ausencias_do_dp`, `dias_da_ausencia` e tipos médicos vivos. `app/core/ia_catalogo.py:190-254`; `app/ponto/catalogo/ausencias.py:472`.
- Férias — agenda, situação oficial, padrões da ação existente e avisos de agendamento. `app/core/ia_catalogo.py:299-344,573-648`.
- Escala — vínculos do dia, células, marcos, propositor e diagnóstico. `app/core/ia_catalogo.py:383-408,475-568`.
- Permissão — `tem_acao` e 

[truncado em 20000 de 26950 caracteres]

## 26/12 15:37 · sessao 92375cd8fa0e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 1 | proximo: seguir x_7 corrigido | onde: app/docs/CORTES.md:1039

## DIVERGENCIA

Nenhuma. O ponto 4 corrigido de x_7 cumpre a regra «roda tudo, sempre», inclusive com árvore idêntica. Resolve o bloqueio de x_9 sem ampliar nem encolher o aval. A divergência original permanece resolvida. (`x_7_como_se_cumpre_o_item_5.txt:4–8`, `CLAUDE.md:150–154`, `app/docs/CORTES.md:1037–1039`)

## OBSERVACAO

1. A bateria integral é obrigatória tanto no pre-opus quanto no pouso. A dispensa condicional dos 168 mutantes continua restrita à volta do meio. (`app/docs/CORTES.md:1037–1039`, `.claude/skills/suite-e-pistas/SKILL.md:23`)

## NAO VERIFICADO

- Cumprimento efetivo das provas e dos ritos de execução. [nao verificado]

## 26/12 15:37 · sessao ebc63b3475f0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: Ronald decidir a antecipacao da construcao e a cobertura das portas | onde: app/docs/CORTES.md:1685

# ESMERIL-DA-FABRICA — Contrato do orquestrador

## 1. Contrato integral

### Objeto

Ler o registro de tentativas, despachar o próximo passo autorizado de cada obra e acordar a sessão somente por lei, laço, divergência ou pouso. A precedência, a admissão e os aceites são decisões dos juízes existentes. (`app/docs/CORTES.md:878-881`)

### Entrada

O registro é `logs/tentativas/registro.jsonl`. A versão guardada admite exclusivamente a porta da volta. (`x_3_registro_novo.py:14-23`)

| Campo | Significado para o orquestrador |
|---|---|
| `evento` | Abertura ou fechamento da tentativa. |
| `tentativa` | Identidade individual, gerada a cada lançamento. |
| `obra` | Obra declarada pelo chamador. |
| `passo` | Passo declarado pelo chamador. |
| `tipo` | Porta executada. Atualmente, somente `volta`. |
| `arvore` | SHA declarado ou `nao declarado`. |
| `recurso` | Recurso declarado ou `nao declarado`. |
| `evidencia` | Caminho da saída da unidade. |
| `teto` | Limite de execução em segundos. |
| `hora` | Instante da abertura ou do fechamento. |
| `invocacao` | Identidade da execução no systemd. |
| `resultado` | Resultado informado pelo systemd. |
| `forma` | Forma de término do processo. |
| `codigo` | Código de saída ou informação de sinal. |

Fonte dos campos e seus escritores: `x_3_registro_novo.py:20-23,32-41,83-88,138-162`.

O registro antigo também informaria comando, insumos, reserva, início efetivo, causa julgada, decisão da porta e vínculos entre jobs. Esses campos desapareceram. A árvore declarada tampouco constitui uma certificação automática da árvore executada. (`app/docs/CORTES.md:872`; `x_3_registro_novo.py:138-162`)

O orquestrador precisa receber separadamente o plano autorizado, suas dependências, a geração do despacho e as referências aos aceites exigidos. A chave lógica do passo deve ser vinculada à tentativa individual antes de seu resultado poder ser consumido. (`bin/acorda.py:44-105,215-245`)

### Leitura dos estados

| Estado | Conduta |
|---|---|
| Verde | Fechamento único, íntegro, `success`, `exited`, código inteiro zero. Consultar o aceite exigido para avançar. | [nao verificado]
| Rodando | Aguardar a execução identificada. |
| Sem vez | Consultar a decisão da porta e reconsiderar quando o recurso estiver disponível. |
| Vermelho | Entregar a evidência ao juiz competente. |
| Sem fim | Reconciliar lançamento, término e recursos. Persistindo a dúvida, devolver divergência. |
| Desconhecida | Conferir se houve efetivamente lançamento. |

A palavra `vermelho` do registro é um fato de execução. Na volta, 1 significa vermelho de prova, 3 significa que a suite ficou sem rodar, 75 significa falta de vez e 71 significa infraestrutura. (`x_3_registro_novo.py:73-121`; `bin/volta_intermediaria.sh:88-110`)

### Saída e escritores

- **Plano e autorização:** sessão e juízes competentes.
- **Reserva lógica, despacho, vínculo com a tentativa e consumo único:** orquestrador.
- **Abertura:** `tentativa.py lanca`.
- **Fechamento:** gancho de término da unidade transitória.
- **Evidência e veredito:** porta executada e juiz competente.
- **Aceites finais e decisões:** sessão, pelo rito vigente.

(`bin/acorda.py:215-245`; `bin/colher_rc.py:86-168`; `x_3_registro_novo.py:83-88,138-168`; `.claude/skills/cura-e-selos/SKILL.md:42-57`)

O despacho produz uma tentativa vinculada, uma espera comprovada, um próximo passo autorizado ou uma solicitação de decisão à sessão. A reserva e o consumo devem sobreviver à queda do despachante. (`bin/acorda.py:195-245`; `bin/rc_sem_colher.py:343-410`)

### Casos vermelhos obrigatórios

| Caso | Exigência |
|---|---|
| Dois despachantes | Um lançamento efetivo por passo autorizado. |
| Queda entre despacho e confirmação | Recuperar a tentativa existente ou declarar divergência. |
| Recibo órfão, antigo ou de outra árvore | Impedir avanço. |
| Abertura sem fechamento | Distinguir execução viva de fim desconhecido. |
| Fechamento duplicado ou registro ilegível | Impedir avanço. |
| Porta vermelha, descendente posterior verde | Preservar o código da porta colhido inicialmente. | [nao verificado]
| Cliente local morto com trabalho remoto possivelmente vivo | Consultar o recibo da pista antes de repetir. |
| Falta de vaga e limite de uso | Preservar as respectivas decisões do juiz. |
| Colheita interrompida | Consumir uma vez, preservando plano utilizável. |
| Verificador com bloqueio ou obra encerrada | Encaminhar a decisão e reconsiderar os dependentes. |

(`bin/acorda.py:195-245`; `bin/rc_sem_colher.py:343-410,630-676`; `bin/colher_rc.py:104-168`; `bin/suite.sh:669-782`; `bin/codex_pergunta.sh:522-535`; `x_3_registro_novo.py:44-75,124-136`; `x_1_aval.txt:2-6`)

### Fronteiras

Arquivos candidatos à construção, mediante aval:

- `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py` e seus selos.
- `bin/tentativa.py`, caso seja autorizada a ampliação da lista de portas.
- Uma peça pequena para persistir a identidade lógica e o consumo, caso essas responsabilidades não caibam nas interfaces existentes.

(`bin/acorda.py:215-245`; `bin/rc_sem_colher.py:343-410`; `bin/colher_rc.py:137-168`; `x_3_registro_novo.py:17`)

Proibidos o uso de `--encadeia` como fundamento do novo despacho, a duplicação da política dos juízes, o pouso automático, a aceitação de verde pelo retorno de um script lançador, a substituição do certificador da pista e a retirada prematura dos leitores vigentes. Unidade ou timer permanente e alterações pétreas exigem autorização e rito próprios. (`app/docs/CORTES.md:881,1580,1688`; `bin/suite.sh:669-782`; `CLAUDE.md:344-357`)

A sessão conserva a porta única de espera. A proposta é aproveitar o cron existente, fazendo o juiz da espera reconhecer as decisões pendentes do orquestrador. O encaixe definitivo desse aviso ainda exige prova. (`bin/disjuntor.py:4026-4038,4268-4298`; `app/config/crons.py:343-347`)

### Pronto

| Medida | Referência | Pronto proposto |
|---|---:|---:|
| Turnos COLHE-AUTO em 99 min | 276 | Menos de 276 |
| Turnos por hora | 167,27 | Menos de 167,27 |
| Pontos de cota em 99 min | 1,208 | Menos de 1,208 |
| Pontos de cota por hora | 0,732 | Menos de 0,732 |
| Peso da mecânica em 24 h | 31,0% | Menos de 31,0% |
| Peso da mecânica em 72 h | 30,1% | Menos de 30,1% |
| Passos prontos parados com vaga disponível | [nao verificado] | 0 |
| Despachos duplicados e acordadas mecânicas indevidas | [nao verificado] | 0 |

As comparações usam janelas, cargas e critérios equivalentes. A medida histórica COLHE-AUTO inclui todo o trabalho das respectivas janelas. A medida nova inclui vigiar, colher, despachar e registrar. (`app/docs/CORTES.md:880`; `app/docs/RELATO.md:11708,11718`; `x_1_aval.txt:12`)

O pronto também exige casos vermelhos demonstrados, defeitos plantados pegos, pelo menos uma cadeia completa despachada e colhida pelo orquestrador, conferência final e pouso próprio. (`.claude/skills/cura-e-selos/SKILL.md:42-57`; `.claude/skills/fila-e-dossie/SKILL.md:32-36`)

Quem desliga é a sessão autorizada, pela porta de pausa, recuperando a execução anterior com reconciliação dos trabalhos vivos. (`bin/pausar.sh:48-92`)

---

## Conferência do contrato antigo, x_2

Abaixo estão os destinos de suas disposições e a conferência de suas interfaces na cópia viva.

### Seções 1 e 2 — Atualização e mapa

| Linha ou disposição de x_2 | Destino | Conferência |
|---|---|---|
| Etapa 3 do mapa | Fica | `app/docs/CORTES.md:878-881` |
| Dependências da a13, a16 e a16c | Cai | Registro anterior encerrado. `app/docs/CORTES.md:1572` |
| Recibo, árvore, RC bruto e publicação da sombra pelo registro | Muda | O novo registro tem declaração e fechamento da porta, sem aquelas integrações. `x_3_registro_novo.py:20-23` |
| Provas dos 44 mutantes e cura do E1 | Cai como pré-requisito | A fonte agora é o registro com pai. `app/docs/RELATO.md:2146-2155` |
| Duas raias e empréstimo | Muda | A configuração atual apresenta três tempos. `app/docs/BACKLOG.md:9-14` |
| Pouso do registro pendente | Fica | A reabertura vem do aval fornecido. Pouso efetivo [nao verificado]. `x_1_aval.txt:1,9` | [nao verificado]

| Sítio citado em x_2 | O que há na cópia viva |
|---|---|
| `bin/acorda.py` | Lê plano e seleciona passo, usa admissão, escreve trilha sob trava. O leitor do executor descarta seu RC. `:44-105,109-113,147-245` |
| `bin/rc_sem_colher.py` | Continua reconstruindo pendência por RC, caminhos, mtime, trilha e processos. Reserva envelhecida em 180 s e identidade por caminho ainda existem. `:229-276,287-410,465-501` |
| `bin/colher_rc.py` | Continua publicando PROXIMO atomicamente, recusando sobrescrever plano vivo e marcando colheita no RELATO. `:66-84,86-168` |
| `bin/hook_stop_fila1.py` | Continuam os juízes de estacionamento, obras despacháveis e parada. `:1732-1801` |
| `bin/codex_pergunta.sh` | Continua escrevendo PROXIMO pelo `--encadeia`, sob trava. `:646-675` |
| `bin/codex_admissao.py` | Ficam titular, lease, identidade do executor e retorno. `:148-176,224-306` |
| `bin/suite.sh` | Ficam aceite remoto, coleta, conferência do recibo e preservação do RC. `:669-782,907-943` |
| `bin/volta_intermediaria.sh` | Fica a decisão da volta. `:68-110` |
| `bin/suite_impacto_host.sh` | Fica o julgamento de cada selo. `:16-67` |
| `bin/sombra.sh` e `bin/sombra_trava.sh` | Ficam execução e posse da trava. `:571-628` e `:21-39` |
| `bin/disjuntor.py` e `app/config/crons.py` | Ficam espera única e disparo periódico. `:4026-4038` e `:343-347` |

Os cinco arquivos principais pedidos ainda usam as interfaces antigas. A cópia não contém histórico Git utilizável nem o arquivo `bin/tentativa.py`. A conferência do registro guardado foi feita sobre x_3. Alterações exatas de código desde 21/12 [nao verificado].

Há uma mudança normativa comprovável desde aquela data, a substituição das duas raias pelos três tempos. As cabeças de raia em `rc_sem_colher.py` servem à lista de ociosas. A ACORDA percorre os planos válidos. (`app/docs/BACKLOG.md:9-14`; `bin/rc_sem_colher.py:717-726,799-825`; `bin/acorda.py:233-245`)

A política delegada da seção 2 de x_2 fica integralmente:

- Vagas e leases. (`bin/codex_pergunta.sh:618-623,729-770`)
- Pétrea. (`bin/codex_pergunta.sh:338-359`; `CLAUDE.md:344-357`)
- B3. (`bin/hook_stop_fila1.py:1687-1725`)
- Cota e orçamento. (`bin/hook_stop_fila1.py:1871-1892`)
- Prova de espera. (`bin/hook_stop_fila1.py:867-922,965-1020`)

### Seções 3 e 4 — Entrada, saída e vermelhos

| Disposição de x_2 | Destino |
|---|---|
| Identidade e declaração imutável | Muda para abertura declarada e vínculo externo com o plano. `x_3_registro_novo.py:138-145` |
| Reservado, rodando, terminado | Muda para abertura, fechamento e consulta de vida. `x_3_registro_novo.py:99-121` |
| Verde, CODIGO, AMBIENTE, SUPERADO, SEM CAUSA | Muda. A causa passa ao leitor competente. `app/docs/CORTES.md:1577` |
| Universo de todas as portas | Muda. A versão guardada cobre somente volta. `x_3_registro_novo.py:17` |
| Falha do registro preserva RC em até 2 s | Cai. Falha ao abrir impede lançamento; término sem prova pode devolver 90. `x_3_registro_novo.py:91-96,143-148,163-168` |
| Quatro saídas do orquestrador | Ficam, com vínculo à nova tentativa. `bin/acorda.py:215-245` |
| Máquina de estados, escritor único e idempotência | Ficam como obrigações do consumidor. `bin/colher_rc.py:137-168` |

Dos dez vermelhos de x_2:

| Vermelho antigo | Destino |
|---|---|
| Dois despachantes | Fica. `bin/acorda.py:215-245` |
| Queda depois de GO | Fica, com recuperação pela identidade lógica. `bin/acorda.py:242-245` |
| Causa ausente | Muda para evidência da porta e divergência quando insuficiente. `app/docs/CORTES.md:1577` |
| RC órfão ou antigo | Fica. `bin/rc_sem_colher.py:365-398` |
| Executor vivo com despachante morto | Fica. `bin/codex_admissao.py:148-176` |
| Aceite remoto | Fica. `bin/suite.sh:669-782` |
| Vaga livre | Fica. `app/docs/CORTES.md:880` |
| Colheita interrompida | Fica. `bin/colher_rc.py:104-168` |
| Obra encerrada | Fica. `bin/rc_sem_colher.py:630-676` |
| Verificador com bloqueio | Fica. `.claude/skills/cura-e-selos/SKILL.md:42-57` |

Os selos antigos continuam sendo material aproveitável. Os casos de concorrência, encadeamento, reserva vencida e recibo órfão precisam ganhar a identidade nova em sua prova. (`bin/tests/test_acorda.sh:155-270,723-811`; `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`)

### Seções 5 a 8 — Fronteiras, dependências e pronto

| Disposição de x_2 | Destino |
|---|---|
| RED do isolamento da bateria de host | Fica na etapa de isolamento. A bateria ainda pode preceder a trava da suite. `bin/suite.sh:248-276,886-897` |
| Fatia a e antiga b como pré-requisitos | Cai. A nova b é a semana. `app/docs/CORTES.md:1685`; `x_1_aval.txt:10` |
| ACORDA e colheita como núcleo candidato | Fica. `bin/acorda.py:215-245`; `bin/colher_rc.py:137-168` |
| TRAVA-DA-VM-POR-CHEGADA | Fica como interface do juiz do recurso. `bin/trava_teste.sh:14-19,194-214` |
| PROVA-POR-ENTRADA e precedência da VM | Ficam sujeitas à ordem vigente. `x_1_aval.txt:9` |
| Rito pétreo | Fica. `CLAUDE.md:344-357` |
| Isolamentos e desligamento dos leitores X | Ficam como etapas posteriores, salvo substituição pontual comprovada. `app/docs/CORTES.md:879`; `app/docs/LEIS.md:139` |
| Três perguntas antigas | Continuam respondidas. `app/docs/RELATO.md:6343` |
| Medida de 276 turnos, 1,208 ponto e zero passo parado | Fica, acrescida das medidas de 24 h e 72 h. `app/docs/RELATO.md:11708,11718`; `x_1_aval.txt:12` |
| Lacuna sobre interface definitiva do registro | Muda. A interface está descrita em x_3. Ainda faltam o pouso, a prova semanal e a contratação das demais portas. `x_3_registro_novo.py:17-23`; `x_1_aval.txt:9-10` | [nao verificado]

## 2. Quantas voltas vale

**Recomendo três fatias, com teto de seis voltas de código**, duas por fatia. É uma estimativa de construção [nao verificado].

| Fatia | Entrega |
|---|---|
| 1 | Leitura do registro, reserva lógica, despacho da volta, recuperação e consumo único. |
| 2 | Cobertura das demais portas necessárias, encadeamento autorizado e tratamento das evidências emitidas pelos juízes. |
| 3 | Integração com colheita, espera única, acordadas por decisão, substituição comprovada e medida. |

A divisão separa a correção da identidade, a verdade do resultado de cada porta e a substituição da coordenação antiga. São três problemas que o registro novo deixa ao consumidor. (`x_3_registro_novo.py:17-23,138-168`; `bin/acorda.py:215-245`; `bin/disjuntor.py:4026-4038`)

Orçamento inicial proposto de quatro a cinco arquivos de código, três a quatro de teste, aproximadamente 400–700 linhas de código e 400–700 de testes novos ou alterados [nao verificado]. Uma ampliação que exija mexer no wrapper ou no Stop terá de ser dimensionada pelo rito pétreo antes de entrar nesse teto. (`CLAUDE.md:344-357`) [nao verificado]

Seis voltas é o teto recomendado para **o orquestrador**. A volta atual do registro continua com seu teto próprio de uma volta, 225 linhas de código e 310 de teste. (`x_1_aval.txt:7`) [nao verificado]

## 3. A fatia b

**A antiga fatia b deixa de ser pré-requisito técnico. A nova fatia b continua sendo portão obrigatório.** O redesenho retirou a integração interna do registro e o aval novo identifica expressamente a b com a semana de uma porta. (`app/docs/CORTES.md:1577,1584,1588,1685`; `x_1_aval.txt:10`)

| Custo | Antiga b | Nova b, proposta |
|---|---|---|
| Arquivos de código | Wrapper e leitor do Stop | 0 |
| Linhas de código | [nao verificado] | 0 |
| Voltas de construção | Teto de 2 | 0 |
| Casos vermelhos próprios | 34 | Provas do registro já exigidas |
| Pétrea | Sim | 0 alterações |
| Bateria de host adicional | Exigida no pouso | 0 pela observação | [nao verificado]
| Prazo | [nao verificado] | 7 dias corridos |

A antiga b cobriria os cinco papéis do Codex, seus motivos desde a entrada e a migração da prova de espera. (`app/docs/RELATO.md:1302-1314`)

A nova b pode consistir no lançamento diretamente pela porta `volta`, no registro já previsto, nas evidências ordinárias e num quadro de conciliação diário e final. O custo operacional depende da quantidade de voltas reais [nao verificado]. (`x_3_registro_novo.py:138-168`; `app/docs/RELATO.md:1839-1840`)

A bateria obrigatória do pouso do registro permanece, bem como as baterias exigidas pelas voltas realizadas durante a semana. (`x_1_aval.txt:9`; `bin/volta_intermediaria.sh:68-82`)

### O que se perde sem a antiga b

A falta de vaga e o limite de uso continuam podendo produzir o mesmo código 75. O marcador `CODEX_RESULTADO` distingue motivos no papel construtor, mas sua cobertura é parcial. (`bin/codex_pergunta.sh:522-535,606-607,762-770,889,1229-1232`)

Há ainda saídas posteriores que podem mudar o RC depois da publicação da trilha. (`bin/codex_pergunta.sh:871-880`)

Consequentemente, é possível começar o orquestrador sem refazer aquela fatia, usando os juízes e as evidências existentes. Quando a decisão for insuficiente, haverá divergência e acordada. A prova de censo continuará usando `/proc` até existir uma substituição equivalente. (`bin/hook_stop_fila1.py:867-922`)

Isso permite uma primeira entrega sobre a volta. A economia integral sobre o Codex depende de completar a cobertura das demais portas [nao verificado].

Sem a **nova** b, perde-se a observação real do registro antes de confiar nele para avançar obras. Dispensá-la exigiria mudar o corte vigente. (`app/docs/CORTES.md:1685`)

## 4. Construção em cópia durante a semana

**Recomendo permitir a construção depois do pouso do registro, durante a semana, prendendo o pouso do orquestrador ao resultado dela.** Essa antecipação depende da decisão solicitada no item (7) do aval. (`x_1_aval.txt:10-11`) [nao verificado]

O ganho potencial é antecipar até sete dias de calendário de construção. A economia de cota em produção somente poderá ser constatada após a entrada em uso [nao verificado].

| Consequência | Avaliação |
|---|---|
| Construção e selos dos leitores podem avançar durante a observação | Provável, se houver vaga livre. |
| Recomposição com a main antes do pouso | Provável. | [nao verificado]
| Ajustes na correlação entre plano, tentativa e recibo | Provável, pela ausência dessa identidade lógica no registro. |
| Mudança dos campos ou da regra de fechamento | Possível, caso apareça defeito novo. |
| Perda de parte substancial da construção | Possível, se a semana invalidar a fonte de verdade. |

Fundamentos dessa avaliação: `x_3_registro_novo.py:20-23,73-121,138-168`; `.claude/skills/raias-e-pouso/SKILL.md:36-50`. Probabilidades e custo efetivo [nao verificado].

Se a semana revelar defeito no registro:

- **Cura interna sem mudar sua interface:** recompor a cópia do orquestrador, repetir os testes de consumo e recuperação e validar novamente o registro. O caso da trava do primeiro código tem essa natureza. (`x_1_aval.txt:5-6`) [nao verificado]
- **Mudança de campos ou significado de estados:** refazer a leitura, as transições afetadas e seus selos. (`x_3_registro_novo.py:20-23,73-121`)
- **Verde falso:** suspender a liberação do orquestrador e devolver o caso ao Ronald. Proponho reiniciar a semana depois da cura e de seu pouso. (`x_1_aval.txt:8`; `app/docs/CORTES.md:1647-1648`)
- **Erro na forma de chamar a porta:** corrigir a chamada e recompor a amostra válida. O registro guardado supervisiona a volta diretamente. (`x_3_registro_novo.py:153-162`)

Deve-se ainda conservar a precedência das outras obras e a exclusividade exigida pela bateria de host. A experiência de execução concorrente registrou três quedas nas três primeiras baterias. (`x_1_aval.txt:9`; `app/docs/CORTES.md:1462,1469`)

## 5. O que a semana precisa provar

O requisito escrito é que cada abertura tenha fechamento ou seja reconhecida como sem fim. O aval admite essa última condição. (`app/docs/CORTES.md:1588,1685`; `app/docs/RELATO.md:1839`)

Proponho a seguinte régu

[truncado em 20000 de 24222 caracteres]

## 26/12 15:33 · sessao 4d80968387a3 · - · - · origem=Ronald (tmux)

- **Hook e wrapper confirmados na cópia.** O Stop conserva prova viva pelo `/proc`, também consumida pelo handoff e pelo leitor de obras ociosas (`bin/hook_stop_fila1.py:867-922,965-1020`). Conserva os juízes de estacionamento, despacho e parada (`:1732-1801`), B3 (`:1687-1725`) e orçamento (`:1871-1892`). O wrapper conserva publicação atômica do PROXIMO pelo `--encadeia` (`bin/codex_pergunta.sh:646-675`), admissão (`:729-770`) e motivos do construtor (`:522-535,606-607,889,1152,1229-1243`). Histórico Git indisponível. Diffs exatos desde 21/12 [nao verificado].
- **Falta de vaga e limite continuam compartilhando o código 75.** O marcador `CODEX_RESULTADO` permite distinguir os motivos no construtor, mas não cobre os outros papéis nem todas as recusas anteriores à instalação do trap. O `chamadas.log` pode publicar verde antes de falhar a escrita do `.rc`. (`bin/codex_pergunta.sh:522-535,606-607,762,871-889,1229-1232`; `app/docs/RELATO.md:1314`)
- **Antiga fatia b:** cinco papéis, migração do leitor do Stop, 34 casos vermelhos, duas voltas de código, descobertos zero e meta de causa superior a 42% em três dias (`app/docs/RELATO.md:1302-1314`). Alterações no wrapper, hook e selos que os nomeiam exigiriam rito pétreo (`CLAUDE.md:344-358`; `bin/codex_pergunta.sh:338-359`). Quantidade de linhas [nao verificado].
- **Nova fatia b:** semana de uma porta depois do pouso. Estimativa de zero arquivos de código, zero linhas de código, zero voltas de construção, zero mudança pétrea e zero bateria de host adicional para a observação. Permanecem os recibos normais e duas linhas de registro por tentativa regular, além do quadro de conciliação da semana. A bateria de cada volta segue a decisão vigente da porta. (`app/docs/CORTES.md:1577,1584,1588,1685`; `x_1_aval.txt`, item 6; `x_3_registro_novo.py`, funções `grava` e `lanca`).
- **Sem a antiga b,** um consumidor consegue usar o registro novo e os juízes existentes. Para automatizar todos os papéis do Codex, a cobertura precisa ser ampliada. O construtor pode fornecer motivo pelo marcador existente, enquanto motivos ausentes ou contraditórios exigem divergência e acordada. O ganho integral sobre a rotina de Codex permanece [nao verificado]. (`bin/codex_pergunta.sh:522-535,606-607,889`; `bin/hook_stop_fila1.py:867-907`; `x_3_registro_novo.py`, constante `PORTAS`)
- **Bateria de host:** a experiência de 23/12 terminou com as três primeiras baterias reprovadas dividindo a VM e aprovadas em nova rodada exclusiva. A regra do teto voltou a valer. Construção antecipada em cópia deve respeitá-la. (`app/docs/CORTES.md:1462,1465,1469`)

Nenhum arquivo foi alterado e nenhuma prova foi executada.

_7163 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
