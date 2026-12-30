# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 18:43** · publicado em **30/12/2026 18:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 18:43 · sessao 22d75345366e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 0 | proximo: encerrar a peça neste teto | onde: app/chamados/services/resolver_caso.py:43-51

## 1. Bloqueio do laço

**Fechou.** A disputa manual de agrupamento conserva os textos anteriores nas quatro apresentações.

| Tela | Texto conservado | Prova |
|---|---|---|
| Lista viva | Assunto | `resolver_caso.py:252-266,621` |
| Lista lavrada | Assunto | `resolver_lavrado.py:174-175` |
| Gaveta | Assunto | `resolver_caso.py:522` |
| Botão | Título | `resolver.py:280`, `_resolver_pessoa.html:55` |

Arquivos de serviço em `app/chamados/services/`. Template em `app/templates/chamados/partials/`.

## 2. Quatro bloqueios novos

- **B1 — `orfao_14h`.** A API emprega esse motivo também para saída sem entrada. A fábrica das perguntas emprega-o para qualquer saída final faltante cujo prazo venceu. Nenhum desses caminhos exige 14 horas. `app/api/views.py:646-669`, `app/chamados/services/fabrica_da_celula.py:62-74,174`, `app/chamados/services/declaracao_texto.py:49`.
- **B2 — `saida_sem_entrada`.** A fábrica usa esse motivo para qualquer entrada faltante, inclusive quando ainda não houve saída. O botão pode anunciar uma saída inexistente. `app/chamados/services/declaracao_texto.py:48,133-145`, `app/chamados/services/fabrica_da_celula.py:62-74`, `app/chamados/services/resolver.py:280`.
- **B3 — `batida_fora_escala_grave`.** Bater em dia de folga também produz esse motivo, independentemente de desvio de horário. A frase inventa os 30 minutos nesses casos. `app/chamados/detector_anomalias.py:157-165,229-230`, `app/api/views.py:719-722`.
- **B4 — `device_comprometido`.** Uma falha na verificação de presença ou na assinatura também produz esse motivo. A frase «Aparelho diferente do registrado» pode atribuir uma ocorrência falsa à pessoa. `app/api/views.py:148-181,500-513`, `app/chamados/models.py:1980`.

### Conferência integral do mapa

O escritor comum grava a subcategoria recebida. A varredura escolhe o primeiro motivo em ordem alfabética. `app/chamados/services/disputa_emissao.py:623-633,746-754`.

As frases abaixo vêm de `app/chamados/services/resolver_caso.py:43-51` e `app/chamados/models.py:1968-1985`.

| Subcategoria | Quem emite | Frase | Verdadeira? |
|---|---|---|---|
| `orfao_14h` | Detector, API e fábrica | Turno aberto há mais de 14 horas | **Não — B1** |
| `saida_sem_entrada` | Triagem e fábrica (`app/ponto/services/triagem_batida.py:753-760`) | Saída sem entrada registrada | **Não — B2** |
| `colisao_escala` | `app/chamados/detector_anomalias.py:58-68` | Escalas conflitantes ativas | Sim |
| `ordem_substituicao_invalida` | `app/chamados/detector_anomalias.py:80-98` | Ordem de substituição inválida | Sim |
| `posto_desativado` | `app/chamados/detector_anomalias.py:101-106` | Posto inativo | Sim |
| `sem_posto` | `app/chamados/detector_anomalias.py:109-111` | Sem posto atribuído | Sim |
| `em_ferias` | `app/chamados/detector_anomalias.py:114-119` | Período de férias vigente | Sim |
| `batida_fora_escala_grave` | API | Batida mais de 30 minutos fora da escala | **Não — B3** |
| `gps_ausente` | Emissor atual [nao verificado] | GPS ausente na batida | [nao verificado] |
| `foto_ausente` | `app/api/views.py:475-478`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96-102` | Foto ausente na batida | Sim |
| `gps_mock` | `app/api/views.py:482-489` | GPS de localização alternativa detectado | Sim |
| `device_comprometido` | API | Aparelho diferente do registrado | **Não — B4** |
| `liveness_indisponivel` | `app/api/views.py:514-521` | Verificação de presença indisponível | Sim |
| `ancora_ausente` | Emissor encontrado é manual (`app/chamados/services/disputa_emissao.py:1521-1527`) | Âncora do ciclo ausente, falta a primeira entrada | Fora da tradução desse emissor. Acervo automático [nao verificado] |
| `intervalo_saida` | `app/chamados/services/declaracao_texto.py:50`, `app/chamados/services/fabrica_da_celula.py:71,174` | Saída para intervalo não registrada | Sim |
| `intervalo_volta` | `app/chamados/services/declaracao_texto.py:51`, `app/chamados/services/fabrica_da_celula.py:71,174` | Volta do intervalo não registrada | Sim |
| `declaracao_colab` | `app/chamados/services/declaracao_texto.py:397-399` | Declaração de horário | Sim |
| `declaracao_texto` | `app/chamados/services/declaracao_texto.py:716-718` | Declaração de horário | Sim |
| `batida_ausente` | O mapa de categorias deriva `orfao_14h` (`app/chamados/models.py:4661`). Emissor direto dessa subcategoria [nao verificado] | Disputa de supervisão | Genérica |
| Reserva | `grade` em `app/ponto/management/commands/reconciliar_grade.py:423-426`, `smoke` em `app/chamados/management/commands/smoke_chamados.py:100-102` | Disputa de supervisão | Verdadeira, genérica |

As duas outras origens traduzidas conferem com seus emissores. `app/chamados/services/adesao.py:62-78`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:48,101,152-165`.

## 3. Testes [nao verificado]

- O RED por comparação de texto é legítimo. A versão anterior devolveria o assunto cru onde o teste exige a frase traduzida. O teste do relógio também exige a frase correta. `app/chamados/tests/test_resolver_texto_em_portugues.py:16-19,36,64-66`, `x_1_o_diff.diff`.
- Os testes que chamam diretamente `_aviso_da_pergunta` ficariam vermelhos na versão anterior também pela inexistência da função. `app/chamados/tests/test_resolver_texto_em_portugues.py:75,109,128`.
- Uma cura errada que descartasse o impedimento e conservasse somente o alerta de horário incompatível passaria pelo teste das linhas 89-93. Uma tradução com os quatro bloqueios acima também escapa dos exemplos escolhidos nas linhas 15-22. [nao verificado]
- A execução dos testes e o navegador [nao verificado]. [nao verificado]

## 4. Subida

Existe referência circular entre módulos, mas as chamadas aos atributos acontecem dentro das funções. `resolver.horas` já existia e `hora_local` também. Pelos imports examinados, nenhum erro de subida demonstrado. `app/chamados/services/resolver.py:20,38,280`, `app/chamados/services/resolver_caso.py:30,33,250`, `app/core/fmt.py:10`.

Subida efetiva e convivência de processos com versões distintas [nao verificado].

## 5. Teto

| | Acrescentadas | Teto |
|---|---:|---:|
| Produto | 92 | 150 |
| Teste | 147 | 260 | [nao verificado]

Dentro do teto informado. `x_1_o_diff.diff:1-5`, `x_4_avais.txt:26`.

## 6. Proibido

Nenhuma alteração proibida identificada no diff fornecido. As mudanças estão na apresentação da Resolver e nos testes. `x_1_o_diff.diff`, `x_4_avais.txt:19`. [nao verificado]

**Conclusão:** o corte manual fechou o bloqueio anterior, mas quatro frases novas ainda podem induzir decisões erradas. `app/chamados/services/resolver_caso.py:43-51`.

PERGUNTAS DE LEI: 0

## 30/12 18:39 · sessao 14563f79f460 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suíte | onde: app/chamados/services/resolver_caso.py:43

- Corte aplicado. A origem manual volta ao texto original. `app/chamados/services/resolver_caso.py:43,56`
- Teste atualizado para as três leituras e o título no botão. `app/chamados/tests/test_resolver_texto_em_portugues.py:19-43`
- Mantido o mesmo dia. A cena usa `objects.create` e o modelo não impõe unicidade nessa chave. `app/chamados/tests/test_resolver.py:66-71`, `app/chamados/models.py:118-128`
- Nenhum leitor adicional encontrado. `app/chamados/services/resolver.py:280`, `app/chamados/services/resolver_lavrado.py:175`, `app/chamados/services/lista_resolver_lavrada.py:154`, `app/templates/chamados/partials/_resolver_pessoa.html:55,73`

**RED esperado na BASE:** a asserção da linha 36 recebe “Turno aberto há mais de 14 horas” em vez de “Disputa supervisao - Ana (3 pendencias)”.

**Mutante:** restaurar a condição original na linha 43 do produto.

RED e mutante [nao verificado], conforme ordem de não executar a suíte. [nao verificado]

**git diff --numstat**

```text
1	1	app/chamados/services/resolver_caso.py
3	2	app/chamados/tests/test_resolver_texto_em_portugues.py
```

Diff entregue dentro do teto, sem commit. [nao verificado]

## 30/12 18:36 · sessao f1f714a571bb · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: reduzir o recorte ou encerrar pelo aviso | onde: app/chamados/services/resolver_caso.py:43

DECIDIDO PELA LEI ENTRADA-DE-OBRA (5), CLAUDE.md:277-281: reduzir ao item (4), condicionado à eliminação do bloqueio, e encerrar o item (3) pelo aviso | contestavel

## 1. Mesma classe nas duas leituras?

**Sim.** A apresentação promete um efeito que a porta não garante.

- Primeira leitura: «`aplicada` promete registro sem prova de batida». `x_3_leitura_anterior_bloqueia4.md:5`. [nao verificado]
- Segunda leitura: «Confirmar uma resposta pode gravar outras respostas da disputa». `x_2_leitura_nova_bloqueia5.md:18`.

O LAÇO por classe se aplica. `CLAUDE.md:222-228`.

## 2. Quanto afeta?

| Universo | Colabs | Minutos |
|---|---:|---:|
| Alteração direta da folha pelos itens (3) e (4) | 0 | 0 |
| Respostas da classe do crivo do relógio desde 01/09 | 28 | 0 pela mudança de apresentação |
| Pessoas atualmente expostas às frases inexatas | [nao verificado] | [nao verificado] |

Fontes: `x_4_avais.txt:3,9,19`, `app/chamados/services/resolver_caso.py:7`.

Os 92 colabs e 86.172 minutos da sonda pertencem ao problema da escala e da HE. Não medem o alcance destes dois itens. `x_4_avais.txt:3`.

O limite de dez colabs não pode ser aplicado ao universo atual sem medição. `CLAUDE.md:250-269`. [nao verificado]

## 3. Destino pelo teto

- **Reduzir:** o item (4) tem 92 linhas de produto e 146 de teste, dentro do teto informado. O aval permite sua subida antecipada quando estiver pronto. O bloqueio abaixo impede considerar pronta esta cópia. `x_4_avais.txt:26`, `CLAUDE.md:168-169`. [nao verificado]
- **Encerrar:** cabe um aviso operacional pelas saídas existentes. Confirmar pode aplicar outras respostas validadas da disputa, inclusive ausências. `CLAUDE.md:270-272`, `app/chamados/services/materializacao.py:2504-2520`.

O item (3) fica encerrado neste teto. Se Ronald quiser retomar a entrega das frases individuais, cabe novo aval com alcance medido e custo explícito. A lei vigente já resolve o LAÇO. `CLAUDE.md:231-237,277-283`.

## 4. Desenho mais simples do item (3)

Confirmar chama `validar_pergunta` sem limitar a execução à pergunta escolhida. A materialização percorre também as demais respostas prontas da disputa. `app/chamados/services/acoes_disputa.py:37-43`, `app/chamados/services/validacao.py:714,914`.

Uma frase condicional já pode ser verdadeira:

> Confirma esta resposta e pode aplicar outras respostas já validadas da disputa, inclusive ausências.

Para informar a quantidade, basta reutilizar `perguntas_prontas_da_disputa`, que já é usada no botão Regularizar disputa. A quantidade representa candidatas à aplicação, sujeitas às recusas da porta. `app/chamados/services/materializacao.py:2450-2457,2534-2565`, `app/chamados/services/resolver_caso.py:464-472`.

**Custo estimado para B2:** 5–10 linhas de produto e 15–25 de teste. Contagem após implementação [nao verificado]. [nao verificado]

## 5. Conferência da peça reduzida

### Os quatro bloqueios anteriores

| Bloqueio | Resultado | Prova |
|---|---|---|
| Carimbo confundido com batida | Fechou | `materializacao.py:1009`, `resolver_caso.py:65` |
| Alerta de horário incompatível | Fechou | `fio.py:486-492`, `resolver_caso.py:196-203` |
| Mistura de datas e horários | Fechou nos formatos examinados | `materializacao.py:685-686,830-831,1077-1093`, `resolver_caso.py:81-89` |
| Perda dos impedimentos e do rótulo histórico | Fechou | `materializacao.py:198-264,308,1080-1105`, `resolver_caso.py:90-117` |

Arquivos da tabela em `app/chamados/services/`.

A importação direta de `validacao` apontada pelo segundo laudo desapareceu da peça reduzida. A falha específica daquela cadeia foi eliminada por leitura. Subida efetiva do Django [nao verificado]. `app/chamados/services/resolver_caso.py:26-33`.

### B1 — Motivo novo e falso em disputa agrupada

O emissor cria disputas manuais de agrupamento com `subcategoria='orfao_14h'`, inclusive para ocorrências de intervalo ausente. O próprio catálogo distingue essa classe de um turno aberto. `app/chamados/services/disputa_emissao.py:1262-1269,1295-1313`, `app/chamados/catalogo/premissa.py:50-52`.

A tradução transforma esse agrupamento em **«Turno aberto há mais de 14 horas»**. Antes, o assunto dizia que havia pendências agrupadas. É uma causa nova que pode induzir uma decisão errada. `app/chamados/services/resolver_caso.py:43-46`, `app/chamados/services/disputa_emissao.py:1266-1268`.

A correção cabe na própria função de apresentação, usando a origem do agrupamento já registrada. Custo estimado de 2–4 linhas de produto [nao verificado]. `app/chamados/services/disputa_emissao.py:1281-1284`.

### B2 do laudo anterior — fila

As promessas residuais de Confirmar têm o mesmo sentido do texto cru.

| Emissor anterior | Tradução |
|---|---|
| validar apenas encerra a pendencia | confirmar apenas encerra a pendência |
| validar vai registrar batida | Confirmar registra a batida |

O defeito de alcance já existia no emissor. Fica na fila do item (3). `app/chamados/services/materializacao.py:1047-1049,1091-1093`, `app/chamados/services/resolver_caso.py:95-96`.

A comparação utilizou o lado removido do diff fornecido. O histórico Git estava indisponível [nao verificado].

## 6. O que ainda fica na fila

Além do B2 acima, sobram dois achados.

- **Texto cru:** «nao contam (HE de ponta bloqueada)» e «Dentro da tolerancia» continuam chegando pelo classificador. `app/chamados/rotulos.py:149-170`, `app/chamados/services/resolver_caso.py:198`.
- **Texto livre:** as substituições percorrem o detalhe inteiro. O emissor de divergência pode interpolar a resposta original da pessoa. Uma substituição pode alterar esse conteúdo. Ocorrência real em nomes ou respostas de produção [nao verificado]. `app/chamados/services/materializacao.py:830-831`, `app/chamados/services/resolver_caso.py:81-111`.

**Conclusão:** o aval permite separar o item (4). Esta cópia ainda apresenta uma regressão de significado no agrupamento manual. `app/chamados/services/resolver_caso.py:43-46`.

Execução de testes, navegador e subida [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 18:36 · sessao 0e57d78d6189 · SMOKE-NAVEGADOR-ZUMBI-PISTA2 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila M | proximo: abre com 1 fatia e 2 voltas | onde: app/core/tests/smoke_processo.py:113

## 1. ENTRADA-DE-OBRA

- **Já faz ou é produção?** Defeito na ferramenta de testes. A espera já ignora zumbis de uma única thread. O BACKLOG precisa corrigir a descrição da causa. `app/core/tests/smoke_processo.py:106`
- **Impacto:** 0 colaboradores e 0 minutos de folha no escopo informado. [nao verificado]
- Contagem das ocorrências no anexo raspado:

| Dia | Falhas em x_1 | Pista |
|---|---:|---|
| 28/12 | 9 | [nao verificado] |
| 29/12 | 13 | [nao verificado] |
| 30/12 | 0 no anexo | [nao verificado] |
| Total | 22 | [nao verificado] |

- Em 30/12, o BACKLOG registra duas provas refeitas na pista 2, UNIFORMES e GPS, sendo 2 de 744 testes no GPS. Ambas passam na pista 3. `app/docs/BACKLOG.md:3026`
- **Saída existente:** refazer na pista 3 resolve a ocorrência imediata. O defeito permanece na porta compartilhada. `app/docs/BACKLOG.md:3026`
- **Juiz em obra:** a obra anterior do encerramento do navegador está fechada e seu saldo está somente registrado. `app/docs/BACKLOG.md:3106-3107`
- **Apetite proposto:** 1 fatia, 2 voltas, até 60 linhas de código auxiliar e 120 linhas de testes, zero linhas de produto. `CLAUDE.md:277-283` [nao verificado]

**ABRE.** Há precedente de cura independente de defeito de teste que reprova uma suíte correta. `app/docs/BACKLOG.md:3025`

## 2. CAUSA

O encerramento final envia `SIGKILL` ao grupo e depois espera seu desaparecimento. `app/core/tests/smoke_processo.py:79-83`, `app/core/processo_grupo.py:9`

O problema está na distinção entre três situações:

| Estado | Consequência |
|---|---|
| Z com uma thread | Já descartado pelo código. `app/core/tests/smoke_processo.py:106` |
| Z com várias threads | O líder morreu, mas outras threads podem manter recursos abertos. [nao verificado] |
| D | Uma thread presa no kernel pode continuar ocupando recursos até concluir sua operação. [nao verificado] |

Um `SIGKILL` pendente impede a retomada normal da execução em espaço de usuário, mas operações já iniciadas no kernel podem terminar e produzir efeitos. Arquivos, portas e recursos ainda podem permanecer ocupados durante o encerramento. [nao verificado]

O código atual consulta somente o `stat` do processo, sem examinar cada thread nem os sinais pendentes. `app/core/tests/smoke_processo.py:94-109`

A distinção conservadora exige observar:

- `/proc/<pid>/task/<tid>/status` e o estado de cada thread.
- `SigPnd` e `ShdPnd`, procurando o bit de `SIGKILL` (`0x100`).
- Threads em D com sinal fatal pendente têm evidência de encerramento solicitado.
- Threads em S ou R, estado desconhecido ou leitura inconclusiva continuam impedindo a aprovação. [nao verificado]

O sinal pendente pode desaparecer durante a própria saída. Sua ausência, isoladamente, também é inconclusiva. [nao verificado]

**Limite do diagnóstico:** o anexo traz estados dos processos, sem estados individuais das threads, sinais pendentes ou duração restante do encerramento. [nao verificado]

## 3. CURA

| Candidata | Decisão |
|---|---|
| Descartar todo Z e D | Rejeitada. Pode liberar recursos ainda ocupados e contraria a proteção existente. `app/core/tests/smoke_processo.py:105-109` |
| Espera adicional exclusiva para encerramento comprovadamente pendente | Escolhida, condicionada à prova por thread. [nao verificado] |

Proponho conservar os 5 segundos atuais e conceder até mais 5 segundos somente quando todas as threads restantes forem terminais ou estiverem em D com `SIGKILL` individual pendente. [nao verificado]

O limite total proposto é de 10 segundos desde o início da espera, sem renovação. O sucesso continua exigindo grupo sem membros vivos. Isso preserva o critério original de encerramento. `app/core/tests/smoke_processo.py:116-123`

A tolerância adicional atende exclusivamente ao encerramento já iniciado. Sua suficiência para as 22 ocorrências ainda não foi demonstrada. [nao verificado]

## 4. BRIEF PARA O CONSTRUTOR

**Arquivos e trocas literais**

- Em `app/core/tests/smoke_processo.py:16`, acrescentar `PRAZO_TERMINANDO_S = 5`.
- Após `_vivos_do_grupo`, acrescentar uma consulta conservadora às threads dos PIDs restantes, conferindo também o grupo.
- Em `app/core/tests/smoke_processo.py:121`, antes da reprovação por saldo esgotado, admitir a tolerância adicional apenas mediante essa consulta.
- Calcular ambos os limites a partir do mesmo `clock_gettime(CLOCK_MONOTONIC)`. Reavaliar a condição a cada consulta durante a tolerância.
- Preservar a precedência da exceção original e seu encadeamento. `app/core/tests/smoke_processo.py:80-87,124-127`
- Tratar desaparecimento concorrente com `FileNotFoundError` e `ProcessLookupError`. Leitura inconclusiva impede a tolerância. Nenhum `except` largo novo. `app/core/tests/smoke_processo.py:97-100`

**RED primeiro**, em `app/core/tests/test_smoke_processo_prazo.py:265`, ampliando a fixture de `/proc`:

- Líder Z com outra thread D e `SIGKILL` pendente, desaparecendo após o quinto segundo.
- Processo D com `SIGKILL` pendente, desaparecendo antes do limite total.

Ambos devem reprovar hoje no prazo de cinco segundos, por inspeção da espera atual. `app/core/tests/smoke_processo.py:116-122`

Controlar `clock_gettime` e `Event.wait` por dublês, sem depender de carga ou tempo real da máquina.

**Quatro defeitos a plantar**

1. Aprovar navegador realmente vivo em S ou R.
2. Ignorar toda thread de líder Z.
3. Conceder tolerância a D sem evidência de sinal fatal pendente.
4. Renovar indefinidamente o prazo adicional.

Referências das proteções existentes: `app/core/tests/test_smoke_processo_prazo.py:161-179,245-284`.

**Quem mais lê**

- Chromium e Node compartilham a porta. `app/core/tests/test_smoke_chromium.py:176`, `app/core/tests/test_setas_voltar_origem.py:308`
- O selo exige encerramento seguido de espera, inclusive quando a partida falha. `app/core/tests/test_selo_smoke_processo.py:2313-2334`
- Conferir também a bateria de encerramento e os mutantes existentes. `app/core/tests/smoke_feriado_chromium_mutantes.py:386-400`

Pronto quando os REDs passarem, os quatro defeitos forem pegos e as proteções anteriores permanecerem verdes. Execução dos testes [nao verificado]. [nao verificado]

## 5. SEGUNDO CASO

Outra obra. A leitura após 300 ms mede a tela antes de confirmar sua disponibilidade e exige uma condição de prontidão própria. `app/colaboradores/tests/test_situacional_um_montador.py:327-341`

PERGUNTAS DE LEI: 0

## 30/12 18:26 · sessao 7240350c49cc · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir a importação circular e as frases que divergem das portas | onde: app/chamados/services/resolver_caso.py:30

## Bloqueios

**B1. Importação circular na subida do Django.**

O caminho de produção é determinante.

- `app/chamados/apps.py:10` importa `signals`.
- `app/chamados/signals.py:16` importa `lista_resolver_lavrada`.
- `app/chamados/services/lista_resolver_lavrada.py:23` importa `resolver`.
- `app/chamados/services/resolver.py:20` importa `resolver_caso`.
- `app/chamados/services/resolver_caso.py:30` importa `validacao`.
- `app/chamados/services/validacao.py:53` tenta importar `avisar_ato_resolver` e `requisicao_resolver`, ainda indisponíveis no módulo parcialmente inicializado. Suas definições estão em `app/chamados/services/lista_resolver_lavrada.py:312,328`.

A dependência introduzida nesta peça impede a inicialização nessa ordem. Execução da subida [nao verificado].

**B2. Confirmar uma resposta pode gravar outras respostas da disputa.**

A frase mais perigosa é **«Apenas encerra a pendência.»**

A porta chamada pela gaveta usa `validar_pergunta` com `somente_pergunta=False`. Depois de tratar a pergunta escolhida, percorre todas as respostas validadas ainda por materializar da disputa. Pode criar outras batidas e até materializar uma declaração de ausência. A mesma omissão alcança as frases de confirmação de escolha, posto, escala e aplicação de hora da conversa. `app/chamados/services/resolver_caso.py:202-218`, `app/chamados/services/fio.py:1114`, `app/chamados/services/acoes_disputa.py:37`, `app/chamados/services/validacao.py:714,914`, `app/chamados/services/materializacao.py:2504-2565`, `app/chamados/services/declaracao_texto.py:770`.

Regularizar disputa também pode materializar ausências. Sua frase precisa contemplar esse efeito. `app/chamados/services/resolver_caso.py:60`, `app/chamados/services/fio.py:1191`, `app/chamados/services/materializacao.py:1937-1956`.

**B3. Rejeitar e aprovar ausência têm frases inexatas.**

Rejeitar oferece a frase «Ela deixa de produzir o efeito na folha». A gaveta e a porta só admitem ausências abertas. A folha considera ausências aprovadas. Portanto, essa ausência ainda não produzia o efeito anunciado. `app/chamados/services/resolver_caso.py:344,382`, `app/ponto/views.py:2912-2932`, `app/ponto/services/ausencia.py:1098`, `app/ponto/turnos.py:2738-2739`.

Aprovar também pode produzir supressão de jornada, como nos afastamentos pelo INSS. A frase contempla somente abono ou desconto. Ambas as decisões alcançam os registros abertos de todo o evento. `app/ponto/catalogo/ausencias.py:88-94`, `app/ponto/views.py:2825-2840,2922-2932`.

**B4. Validar todas mantém uma condição falsa sobre o intervalo.**

A frase afirma que o intervalo só é validado com as duas metades respondidas. A porta permite materializar uma metade isolada quando ela preenche o furo sem quebrar a sequência. O impedimento do par não impede necessariamente o registro individual. `app/templates/chamados/partials/_resolver_pessoa.html:156`, `app/chamados/services/materializacao.py:1050-1093`, `app/chamados/services/validacao.py:884-890`.

Essa condição já aparecia no texto anterior, mas integra a nova frase explicativa cuja veracidade o aval exige.

**B5. Recusar a batida omite o encerramento do chamado agregado.**

A porta retrata a batida escolhida e encerra o chamado, inclusive quando este reúne outras ocorrências. A frase explica a retratação e a eventual cobrança do dia, mas deixa sem aviso o encerramento do atendimento inteiro. `app/chamados/services/resolver_caso.py:48,310-323`, `app/chamados/services/acoes_chamado.py:296-342`.

## Os quatro bloqueios anteriores

| Bloqueio anterior | Conferência |
|---|---|
| Carimbo tratado como prova de batida | **Fechou.** A frase agora manda conferir as batidas. O emissor efetivamente devolve `aplicada` pelo carimbo. `app/chamados/services/materializacao.py:1009`, `app/chamados/services/resolver_caso.py:86` |
| Alerta de implausibilidade suprimido | **Fechou.** A condição `fora` preserva o alerta nos estados confirmáveis e continua exigindo justificativa. `app/chamados/services/fio.py:486-492`, `app/chamados/services/resolver_caso.py:236-244` |
| Mistura de horários | **Fechou para os formatos emitidos examinados.** Horários com dia, ISO com fuso e declarado × gravado conservam suas informações. `app/chamados/services/materializacao.py:685-686,830-844,1047-1093`, `app/chamados/services/resolver_caso.py:101-119` |
| Perda dos impedimentos e do rótulo histórico | **Fechou.** São preservadas as explicações sobre data, outra metade, ordem, vizinha, competência e batida retratada. `app/chamados/services/materializacao.py:198-264,295-308,1080-1083,1105`, `app/chamados/services/resolver_caso.py:112-138` |

### Extração do efeito de Confirmar

- Em `aplicavel`, o formato real do emissor produz efeito com tipo e horário. O eventual rótulo histórico fica no aviso. `app/chamados/services/materializacao.py:1077-1093`, `app/chamados/services/resolver_caso.py:206-209`.
- Em `ja_satisfeita`, permanece a identificação da batida existente. A afirmação de encerramento exclusivo é falsa pelo B2. `app/chamados/services/resolver_caso.py:204-205`.
- Em `aplicada`, o efeito genérico promete tentar registrar a resposta, embora a porta pule a materialização individual quando já existe carimbo. `app/chamados/services/resolver_caso.py:218`, `app/chamados/services/validacao.py:884`.
- A justificativa de horário incompatível continua visível quando exigida pela guarda compartilhada. `app/chamados/services/resolver_caso.py:233-244`.

Efeito vazio nos formatos reais examinados, nenhum identificado. `app/chamados/services/resolver_caso.py:202-218`.

## Cobertura, compatibilidade e consultas

- Todas as chamadas de `_formulario` em Resolver e HE recebem frase explícita ou pelo mapa `EFEITOS`. Os atos de Mais e a validação integral também recebem texto. `app/chamados/services/resolver_caso.py:41-60,145-150,436-517`, `app/chamados/services/resolver_he.py:79-89`, `app/templates/chamados/partials/_resolver_pessoa.html:156,172,176,181,192,215`.
- O template admite atos produzidos pelo programa antigo sem `efeito`. Todos os acessos novos são condicionais. A renderização efetiva [nao verificado]. `app/templates/chamados/partials/_resolver_pessoa.html:172-215`.
- Consulta adicional por linha ou gaveta não identificada na leitura. O chamado vivo já vem carregado, a projeção lavrada passou a carregar `subcategoria`, e o estado da pergunta continua sendo consultado uma vez. `app/chamados/services/resolver.py:66-71`, `app/chamados/services/resolver_lavrado.py:69-70`, `app/chamados/services/resolver_caso.py:228-233`. Medição [nao verificado].
- A subida da nova versão está bloqueada pelo B1. Recarga efetiva e coexistência dos workers [nao verificado].

## Testes e teto [nao verificado]

**260 linhas de teste conferidas na cópia**, sendo 114 em `app/chamados/tests/test_resolver_efeito_do_botao.py:114` e 146 em `app/chamados/tests/test_resolver_texto_em_portugues.py:146`.

Produto informado no dado fornecido, 149/150. Comparação independente contra a base [nao verificado].

Os testes ainda deixam passar defeitos importantes. [nao verificado]

- O teste de Confirmar exige precisamente a frase falsa «Apenas encerra a pendência» e injeta o estado sem executar a porta. `app/chamados/tests/test_resolver_efeito_do_botao.py:33-52`.
- O teste de ausência exige a frase inexata de Rejeitar e não distingue os três efeitos do catálogo. `app/chamados/tests/test_resolver_efeito_do_botao.py:62-67`.
- O teste estático de cobertura aceita a mera presença do argumento `efeito`, inclusive se seu valor for vazio. `app/chamados/tests/test_resolver_efeito_do_botao.py:91-98`.
- O teste de validação integral verifica o HTML, sem conferir a afirmação sobre as duas metades contra a porta. `app/chamados/tests/test_resolver_efeito_do_botao.py:100-114`.

Suíte, mutantes e navegador [nao verificado]. [nao verificado]

## Escopo

Pelo diff fornecido, as alterações concentram-se na apresentação da Resolver, no carregamento de `subcategoria` e nos testes. Nenhuma alteração direta dos escritores das decisões, crivo, fio, detalhe, motor, ponto ou folha foi identificada. Comparação integral contra a base [nao verificado]. [nao verificado]

## Fila

1. **Apresentação dos avisos.** Ainda chegam trechos como «nao contam (HE de ponta bloqueada)» e «Dentro da tolerancia». As substituições indiscriminadas também podem alterar conteúdo livre interpolado pelo emissor de divergência. Ocorrência em nomes de pessoa ou posto [nao verificado]. Destino em `app/chamados/services/resolver_caso.py:101-138,237-239`, `app/chamados/services/materializacao.py:830-831`, `app/chamados/rotulos.py:149-170`.
2. **Realocação de acervo.** O destino sugerido pode ser cíclico, condição em que a porta exige o assistente de escala. Existência de chamado vivo desse tipo em produção [nao verificado]. Destino em `app/escala/regua_defesa.py:238-280,305-306`, `app/chamados/services/resolver_caso.py:406`.
3. **Verificação após a cura.** Conferir subida, testes de gravação real, teto de consultas e navegador nas duas larguras. `app/chamados/tests/test_resolver_efeito_do_botao.py:33-114`. Resultados [nao verificado].

## Tabela botão por botão

As frases abaixo vêm de `app/chamados/services/resolver_caso.py:41-60,202-218,327,379,382,452,581` e `app/templates/chamados/partials/_resolver_pessoa.html:156`.

| Botão | Frase ou efeito anunciado | Porta real | Verdadeira? |
|---|---|---|---|
| Autorizar HE | Passa a contar como hora extra na folha | `app/ponto/portas/he.py:187`, `app/ponto/motor_calculo_v2.py:1964-1969` | Sim |
| Dar ciência neste dia ou em vários | Não conta como HE. Batidas ficam como estão | `app/chamados/services/resolver_he.py:114-135`, `app/ponto/motor_calculo_v2.py:1964-1969` | Sim |
| Confirmar hora aplicável | Grava a entrada ou saída identificada | `app/chamados/services/materializacao.py:1091-1093`, `app/chamados/services/validacao.py:914` | Parcial, B2 |
| Confirmar batida existente | Apenas encerra a pendência | `app/chamados/services/materializacao.py:1047-1049`, `app/chamados/services/validacao.py:914` | **Não, B2** |
| Confirmar intervalo | Grava as duas horas identificadas | `app/chamados/services/materializacao.py:1077-1079`, `app/chamados/services/validacao.py:884-914` | Parcial, B2 |
| Confirmar com impedimento | Tenta registrar a resposta no espelho | `app/chamados/services/validacao.py:884-914` | Parcial, B2 |
| Confirmar resposta já aplicada | Tenta registrar a resposta no espelho | `app/chamados/services/validacao.py:884,914` | **Não, B2** |
| Confirmar data e hora | Tenta gravar a primeira entrada. A fase precisa ser declarada | `app/chamados/services/materializacao.py:1864-1935` | Sim quanto à entrada escolhida, ressalva B2 |
| Confirmar escolha | Encerra sem nova batida | `app/chamados/services/materializacao.py:1937-1956`, `app/chamados/services/validacao.py:914` | **Não como efeito integral, B2** |
| Confirmar posto ou escala | Confirma sem criar batida | `app/chamados/services/validacao.py:914` | Parcial, B2 |
| Confirmar falta | Registra ausência para decisão do DP | `app/chamados/services/materializacao.py:1108-1139,1954` | Sim quanto à ausência escolhida, ressalva B2 |
| Confirmar folga | Tenta declarar o dia como folga | `app/chamados/services/validacao.py:520-641,818-819` | Sim quando oferecido |
| Outro horário | Tenta registrar a hora informada e guarda a resposta anterior | `app/chamados/services/acoes_disputa.py:510-552` | Parcial, alcance da validação B2 |
| Não aceitar | Devolve a pergunta com o motivo, sem mudar batidas | `app/chamados/services/validacao.py:1084-1108`, `app/chamados/services/disputa_emissao.py:1865-1894` | Sim |
| Aceitar GPS | Batidas continuam valendo e chamado encerra | `app/chamados/services/acoes_chamado.py:274-286` | Sim |
| Aceitar com advertência | Encerra e registra advertência | `app/chamados/services/acoes_chamado.py:251-286` | Sim |
| Recusar batida | Retira a escolhida e pode voltar a cobrar o dia | `app/chamados/services/acoes_chamado.py:326-342` | **Incompleta, B5** |
| Aprovar batida | Registra a tentativa e encerra o chamado | `app/chamados/services/acoes_chamado.py:77-128` | Sim |
| Aprovar ausência, inclusive com desconto | Aprova e aplica abono ou desconto | `app/ponto/views.py:2825-2840`, `app/ponto/catalogo/ausencias.py:88-94` | **Incompleta, B3** |
| Rejeitar ausência | Ela deixa de produzir efeito na folha | `app/ponto/views.py:2912-2932`, `app/ponto/turnos.py:2738-2739` | **Não, B3** |
| Rejeitar ausência já aprovada | — | `app/chamados/services/resolver_caso.py:344-349` | Botão indisponível |
| Aceitar folga | Grava folga fixa para todos que usam o cadastro | `app/chamados/services/limbo_folgas.py:80-135` | Sim |
| Confirmar cadastro errado | Suspende cobrança de furos até correção | `app/escala/regua_defesa.py:648-674` | Sim |
| Realocar | Vincula à escala a partir de hoje | `app/escala/regua_defesa.py:283-323` | Sim para destino não cíclico |
| Aplicar proposta | Corrige desde a data proposta e retira cobranças sem motivo | `app/escala/services/propositor.py:730-780` | Sim |
| Recusar proposta | Guarda a recusa com seu motivo | `app/escala/services/propositor.py:705-720` | Sim |
| Responder e encerrar | Envia mensagem e fecha | `app/chamados/services/acoes_chamado.py:348-395` | Sim |
| Só responder | Envia mensagem e mantém chamado aberto | `app/chamados/services/acoes_chamado.py:348-395` | Sim |
| Cobrar | Envia cobrança e registra envio | `app/chamados/views_cobrar.py:139-151` | Sim |
| Validar todas | Valida respostas apresentadas e grava marcações, exigindo ambas as metades | `app/chamados/services/validacao.py:884-914,1380-1393` | **Não, B2 e B4** |
| Reenviar questionário | Devolve respostas para correção ou cobra novamente | `app/chamados/views.py:1618-1645` | Sim |
| Conferir data | Confirma data e libera decisão | `app/chamados/services/validacao.py:1191-1203` | Sim |
| Encerrar perguntas | Encerra escolhidas sem gravar batidas | `app/chamados/models.py:2372-2410,2427-2437` | Sim |
| Regularizar batidas | Abre a tela de regularização | `app/chamados/views_regularizacao.py:26-37` | Sim |
| Perguntar ao colaborador | Envia perguntas dos atendimentos mostrados | `app/chamados/services/acoes_disputa.py:251-275` | Sim |
| Reabrir pela TI | Reabre e pede nova confirmação | `app/chamados/services/acoes_disputa.py:350-395` | Sim |
| Regularizar disputa | Grava respostas prontas e encerra se resolvido | `app/chamados/services/fio.py:1191`, `app/chamados/services/materializacao.py:2504-2565` | Parcial, B2 |
| Aplicar hora da conversa | Registra a hora declarada, se possível | `app/chamados/services/declaracao_texto.py:770-773`, `app/chamados/services/validacao.py:914` | Parcial, B2 |

PERGUNTAS DE LEI: 0

## 30/12 18:23 · sessao f404d723b2ab · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar a sonda x_1 | onde: app/chamados/services/resolver_caso.py:202

Import deslocado para `_efeito_confirmar`, preservando a constante original e a frase “Tenta declarar o dia como folga.” (`resolver_caso.py:202-211`, `validacao.py:96`).

**Cadeias conferidas**

- `lista_resolver_lavrada.py:23` → `resolver.py:20` → `resolver_caso.py:30`.
- `resolver_he.py:13-15` → `resolver`, `resolver_caso`, `lista_resolver_lavrada`.
- `resolver_lavrado.py:15` → `lista_resolver_lavrada` → `resolver` → `resolver_caso`.
- `views_resolver.py:26` → `lista_resolver_lavrada` e demais serviços.
- `core/views_gestao_campo.py:21-22` → `resolver`, `resolver_caso`, `resolver_lavrado`.

**Outros imports novos**

- `_DECLARA_FALTA_MAPA` → módulo já importado na base, com mapa definido em `chamados/models.py:4710`.
- `hora_local` → `core/fmt.py:8` → `django.utils.timezone`.
- `datetime` e `re` → biblioteca padrão (`resolver_caso.py:9-10`).
- `resolver` ↔ `resolver_caso` → importação mútua de módulos, com acesso aos atributos somente dentro das funções (`resolver.py:280`, `resolver_caso.py:291`).
- `_hoje` → `veredito_lavrado.py:88-95` → biblioteca padrão e Django (`tarefa_do_dia.py:69`).

**`git diff --numstat`**

```text
1	1	app/chamados/services/resolver_caso.py
```

Saldo de zero linhas de produto e zero de teste. [nao verificado]

**Mutante RED:** devolver o import de `resolver_caso.py:202` ao topo. Reconstitui o círculo registrado em `x_1_erro.txt` por `validacao.py:53`.

Sonda, suíte e mutante em execução: [nao verificado]. [nao verificado]

## 30/12 18:19 · sessao 436d515c7547 · - · - · origem=Ronald (tmux)

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 30/12 18:18 · sessao 0153070f091e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/resolver_caso.py:145

Construção entregue dentro do teto, na cópia indicada, sem commit. A execução dos testes, dos mutantes e a conferência visual estão [nao verificado]. [nao verificado]

## Conta contra a BASE

| Arquivo | Inserções |
|---|---:|
| `resolver_caso.py` | 52 |
| `_resolver_pessoa.html` | 6 |
| **Produto** | **58/58** |
| `test_resolver_efeito_do_botao.py` | **114/114** |

Medição por `git diff --numstat` e, para o teste novo, `git diff --no-index --numstat`. [nao verificado]

A primeira medição de produto deu 61 inserções. A organização final eliminou três linhas, preservando as frases completas.

## B-1 a B-9

| Decisão | Entrega |
|---|---|
| B-1 | Tabela única `EFEITOS` e campo `efeito`. As 28 chamadas foram conferidas por AST. `resolver_caso.py:41,145` |
| B-2 | Confirmação usa o estado já lido e o detalhe traduzido. `resolver_caso.py:202,228` |
| B-3 | Frases aplicadas conforme a tabela abaixo. `resolver_caso.py:41,202` | [nao verificado]
| B-4 | Efeitos abaixo dos atos diretos e dos formulários já abertos, acima da gravação nos passos, e junto aos atos de Mais. `_resolver_pessoa.html:172,176,181,192,215` |
| B-5 | Confirmação integral com efeito e condição das duas metades do intervalo. `_resolver_pessoa.html:156` |
| B-6 | Promessa de gravação retirada do aviso repetido, preservando contexto e alerta. `resolver_caso.py:202-239` |
| B-7 | Responder contempla as duas decisões. As tuplas de três elementos foram preservadas. `resolver_caso.py:327` |
| B-8 | Renderização condicionada à existência de `ato.efeito`. `_resolver_pessoa.html:172,176,181,192,215` |
| B-9 | Imports no topo e reaproveitamento da leitura existente. `resolver_caso.py:25,31,228`. Teto de consultas medido [nao verificado]. |

`resolver_he.py` recebe os efeitos pela importação do formulário comum, já existente na linha 14.

## Botão, frase e gravação

Referências abreviadas aos arquivos de `app/chamados/services/`. **†** indica frase ajustada ou condicionada após a leitura da porta.

| Botão | Frase entregue | Gravação da porta |
|---|---|---|
| Autorizar | Passa a contar como hora extra na folha. | Decisão HE autorizada. `ponto/portas/he.py:46` |
| Dar ciência neste dia ou em vários | Não conta como hora extra. As batidas ficam como estão. | Decisão HE negativa. `resolver_he.py:114` |
| Confirmar hora † | Grava a entrada às 08:00 no espelho. | Batida conforme tipo e horário da testemunha. `materializacao.py:1091` |
| Confirmar batida existente † | Apenas encerra a pendência. | Reaproveitamento da batida. `materializacao.py:1047` |
| Confirmar intervalo † | Grava as duas horas do intervalo no espelho, com ambas as marcações identificadas no detalhe. | Materialização do par. `materializacao.py:1077` |
| Confirmar hora com impedimento † | Tenta registrar a resposta no espelho. | Validação sujeita à recusa. `validacao.py:860` |
| Confirmar data e hora † | Tenta gravar a primeira entrada confirmada. A fase ainda precisa ser declarada no vínculo. | Batida de âncora, sujeita às guardas. `materializacao.py:1864` |
| Confirmar escolha | Valida a escolha e encerra a pendência, sem nova batida. | Validação e reconciliação. `materializacao.py:1937` |
| Confirmar falta | Registra a ausência para decisão do DP. | Criação de ausência. `materializacao.py:1108` |
| Confirmar folga † | Tenta declarar o dia como folga. | Declaração sujeita à checagem da porta. `validacao.py:586` |
| Confirmar posto ou escala | Confirma a resposta apresentada. Essa escolha não cria batida. | Validação da resposta. `materializacao.py:2257` |
| Outro horário † | Tenta registrar a hora que você escrever. Se aceita, a resposta da pessoa fica guardada. | Correção, validação e trilha, com possibilidade de recusa. `acoes_disputa.py:510`, `app/chamados/views_resolver.py:695` |
| Não aceitar | Nada muda no espelho. A pergunta volta para a pessoa com o seu texto. | Recusa e reabertura. `validacao.py:1084` |
| Aceitar GPS | As batidas continuam valendo e o chamado se encerra. | Fechamento. `acoes_chamado.py:223` |
| Com advertência | As batidas continuam valendo, o chamado se encerra e fica uma advertência no histórico da pessoa. | Fechamento e advertência. `acoes_chamado.py:251` |
| Recusar batida † | A batida escolhida sai da conta. Se faltar marcação, o dia volta a ser cobrado. | Retratação da batida escolhida. `acoes_chamado.py:312` |
| Aprovar batida | Registra a batida da tentativa no espelho e encerra o chamado. | Registro de exceção. `acoes_chamado.py:57` |
| Aprovar ausência | Aprova a ausência e aplica o abono ou desconto previsto para o tipo. | Aprovação e período. `app/ponto/views.py:2832` |
| Rejeitar ausência | Rejeita a ausência. Ela deixa de produzir o efeito na folha. | Rejeição. `app/ponto/views.py:2924` |
| Aceitar folga | Grava a folga fixa na escala de todos que usam esse cadastro. | Alteração do template. `limbo_folgas.py:80` |
| Confirmar cadastro errado | Suspende a cobrança de furos deste vínculo até corrigir o cadastro. | Corroboração da régua. `app/escala/regua_defesa.py:648` |
| Realocar | Vincula a pessoa à escala indicada a partir de hoje. | Alteração do vínculo. `app/escala/regua_defesa.py:283` |
| Aplicar proposta | Corrige a escala desde a data proposta e retira cobranças que perderem o motivo. | Correção retroativa e decisão aceita. `app/escala/services/propositor.py:730` |
| Recusar proposta | Guarda a recusa da proposta com seu motivo. | Decisão recusada. `app/escala/services/propositor.py:705` |
| Responder e encerrar / Só responder | Envia sua mensagem. Responder e encerrar fecha o chamado. Só responder mantém o chamado aberto. | Mensagem e transição opcional. `fio.py:1215` |
| Cobrar | Envia uma cobrança ao colaborador e registra o envio. | Reserva, envio e trilha. `app/chamados/views_cobrar.py:67` |
| Validar todas | Valida as respostas apresentadas e grava as marcações que puderem entrar no espelho. O intervalo só é validado com as duas metades respondidas. | Validação em lote. `app/chamados/views_resolver.py:384` |
| Mais — Reenviar questionário | As respostas voltarão para correção. / As perguntas sem resposta serão cobradas de novo. | Reabertura ou nova cobrança. `app/chamados/views.py:1618` |
| Mais — Conferir data | Confirma a data do fato e libera a pergunta para decidir. | Carimbo de conferência. `validacao.py:1191` |
| Mais — Encerrar perguntas | Encerra as perguntas escolhidas sem gravar batidas. | Encerramento administrativo. `app/chamados/views_disputa_admin.py:51` |
| Mais — Regularizar batidas | Abre a tela de regularização das batidas. | Navegação. `app/chamados/views_regularizacao.py:26` |
| Mais — Perguntar ao colaborador | Envia as perguntas dos atendimentos mostrados ao colaborador. | Repasse para disputa. `acoes_disputa.py:251` |
| Mais — Reabrir pela TI | Reabre o atendimento e pede nova confirmação ao colaborador. | Reabertura administrativa. `acoes_disputa.py:314` |
| Mais — Regularizar disputa | Grava as respostas prontas que puderem entrar no espelho e encerra o atendimento se ficar resolvido. | Materialização e fechamento condicionado. `fio.py:1151` |
| Mais — Aplicar hora da conversa | Registra a hora declarada na conversa no espelho, se puder ser gravada. | Aplicação e validação. `declaracao_texto.py:686` |

## RED-CERTO — oito defeitos a plantar

Arquivo `app/chamados/tests/test_resolver_efeito_do_botao.py`.

| Mutante | Teste que deve detectá-lo | [nao verificado]
|---|---|
| Trocar os efeitos de Autorizar e Dar ciência. | `test_he:24` |
| Suprimir o efeito da ciência em vários dias. | `test_he:24` |
| Prometer nova batida quando já existe. | `test_confirmar_hora_e_par:33` |
| Omitir uma das horas do intervalo. | `test_confirmar_hora_e_par:33` |
| Trocar os efeitos de Outro horário e Não aceitar. | `test_confirmar_hora_e_par:33` |
| Omitir a advertência no aceite GPS. | `test_gps:54` |
| Retirar Regularizar batidas da tabela. | `test_mais:77` e `test_toda_chamada_tem_efeito:91` |
| Retirar a condição de existência do efeito no template. | `test_ato_antigo_sem_efeito_e_posicao_dos_novos:100` |

**Motivos previstos do RED na BASE:** ausência do campo `efeito`, da tabela obrigatória e da linha no template. Testes escritos antes do produto. Execução e mordida dos mutantes [nao verificado]. [nao verificado]

A cena utiliza relógio congelado de `test_resolver.py:38-44`.

## Igualdades existentes

O censo por AST encontrou comparações integrais de listas vazias em `test_resolver_decide.py:679,812,1019,1195,1200,1436,1440` e `test_resolver_atos.py:65`. Nenhuma comparação integral de ato não vazio foi encontrada nos 23 arquivos examinados.

## Entrega

- [resolver_caso.py](chamados/services/resolver_caso.py:41)
- [_resolver_pessoa.html](templates/chamados/partials/_resolver_pessoa.html:156)
- [test_resolver_efeito_do_botao.py](chamados/tests/test_resolver_efeito_do_botao.py:24)

AST conferida, argumentos anteriores das 28 chamadas preservados e `git diff --check` sem apontamentos. Navegador em 1366 e 375, suíte, tempo de abertura e decisão [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`resolver_caso.py:145`, testemunha=`estado_aplicacao_no_fio`, RED=`test_resolver_efeito_do_botao.py`, quem-mais-le=gaveta pela Folha (`templates/folha/_gestao_lista.html:35`), juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 30/12 18:18 · sessao 29095687a352 · - · - · origem=Ronald (tmux)

- Criação de schema prevista em `app/tenants/models.py:20-21`, confirmada pelo provisionador em `app/tenants/services.py:11-13`. Duração e consumo de memória [nao verificado].
- Campos da semente válidos. Acrescentar `cidade` e `estado` à praça (`app/colaboradores/models.py:179-181`).
- Login textual válido, senha obrigatória desativada pelo campo existente, token em `tokens.access` (`app/core/identifiers.py:81-94`, `app/colaboradores/mixins.py:274-283`, `app/api/views_core.py:22-31,218-233`).
- Batidas de 45 horas atrás aceitas dentro das 48 horas. Espaçamento de seis minutos supera ambas as janelas de deduplicação (`app/api/hora_do_aparelho.py:62-63,141-153`, `app/api/views_core.py:531-549`, `app/ponto/registro_batida.py:54-62`). Conferir IDs e timestamps efetivamente gravados.
- `/health/` devolve schema; `/manual/` requer autenticação (`app/config/urls_core.py:5`, `app/core/views.py:348-350,1303-1307`).
- Os estáticos incluem caminhos absolutos no próprio manifesto (`app/static/manifest.json:12,18`). A prova deve verificar URLs e hashes, inclusive após a volta.
- Sobrescrever também configurações externas de GLPI, VAPID, Maps e IA (`app/config/settings/base.py:119-132,172-174`).

## 30/12 18:17 · sessao 29e1c618b8a7 · - · - · origem=Ronald (tmux)

- A rota de teste replica a divisão core/UI do `Caddyfile:8-10`. `/manual/` exige login (`app/core/views.py:348-350`) e `/health/` devolve o schema (`app/core/views.py:1303-1307`).
- O Caddy deve carimbar a geração planejada em cabeçalho próprio. O cliente compara este carimbo, os dois cabeçalhos da aplicação, a marca HTML e os prefixos dos estáticos. A fase transitória aceita A e B, mas cada resposta precisa ser internamente coerente.
- As falhas de troca precisam ser contabilizadas por fase antes/depois do pedido, preservando o resultado mesmo quando uma transição falhar.
- O gate estático do anexo tem erro de sintaxe. Deve exigir a existência do CSS original e dos arquivos indicados pelo manifesto. `app/config/settings/saas.py:101-104`; `app/config/settings/base.py:99-102`.
- O comando longo pode aguardar um sinal dentro de seu contêiner, com prazo máximo, e receber o sinal após a troca. Isso elimina a corrida do `sleep(90)`.
- O caso de origem precisa confirmar a ausência da tela plantada, a geração A e os mesmos hashes dos estáticos, inclusive depois da substituição do worker.
- A página contém dependência CDN e chave Maps literal. `app/templates/base.html:19,87`. A rede interna restringe saída do contêiner.
- O funcionamento efetivo do `docker cp` por cano e o comportamento de drenagem do Caddy permanecem [nao verificado]. O caminho via diretório temporário exclusivo evita depender da transferência direta por cano.

## 30/12 18:16 · sessao 47e6940004d5 · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/core/views_gestao_campo.py:105

**Cura entregue na cópia, dentro do teto.**

- **C-1.** Meu dia consulta `parcial_sem_falta` pelo dia do caso, preservando o comportamento sem data. `app/core/views_gestao_campo.py:102-106`.
- **C-2.** Import no topo, com dependência já existente via calendário. `app/core/views_gestao_campo.py:38`, `app/colaboradores/services/calendario.py:27`.
- **C-3.** Preservado o formato de Pessoa, exigido pelo teste em `app/core/tests/test_gestao_campo.py:400`. Retiradas duas linhas do cartão e duas de `dia_decidido`, com expressões equivalentes conferidas por AST. `app/relatorios/cartao_pela_celula.py:442-446`, `app/ponto/services/dia_decidido.py:486-488`.
- **C-4.** Teste novo percorre `_casos_meu_dia` com chamados reais da fixture e os três tipos em novembro e dezembro. `app/folha/tests/test_parcial_nao_e_dia.py:73-80`.
- **C-5.** Diff restrito aos quatro arquivos autorizados. Sintaxe conferida estaticamente. Execução dos testes [não verificado]. [nao verificado]

**Conta da peça inteira**

Linhas acrescentadas contra `ac81ae080b`, antes pelo x_3 e depois pelo `git diff --numstat`.

| Arquivo | Antes | Depois |
|---|---:|---:|
| app/colaboradores/services/calendario.py | 4 | 4 |
| app/core/views_gestao_campo.py | 3 | 7 |
| app/folha/export.py | 10 | 10 |
| app/ponto/services/dia_decidido.py | 8 | 6 |
| app/ponto/status_dia.py | 7 | 7 |
| app/relatorios/cartao_pela_celula.py | 10 | 8 |
| app/templates/core/_gestao_campo_pessoa.html | 3 | 3 |
| **Produto** | **45** | **45** |
| app/folha/tests/test_falta_coberta_por_abono.py | 2 | 2 |
| app/folha/tests/test_parcial_nao_e_dia.py | 123 | 123 |
| **Teste** | **125** | **125** | [nao verificado]

**Prova conservada.** `test_parcial_com_falta_e_abono` foi incorporado a `test_outros_descontos_iguais`, mantendo todos os tipos, datas e minutos esperados, inclusive a falta isolada de 440 minutos. `app/folha/tests/test_parcial_nao_e_dia.py:66-71`.

**Consultas adicionais previstas: zero.** Empresa e colaborador vêm no lote existente de ausências. `app/core/views_gestao_campo.py:86`, `app/folha/export.py:135-146`. Medição SQL [não verificado].

**RED e defeitos a plantar**

Todos devem cair em `test_parcial_meu_dia`, `app/folha/tests/test_parcial_nao_e_dia.py:73-80`.

| Mutante em `views_gestao_campo.py:105` | Falha esperada |
|---|---|
| Restaurar o ramo da BASE que devolve sempre `Falta` | Saída antecipada de dezembro |
| Consultar o juiz com `agora.date()` | Saída antecipada de novembro |
| Retirar a condição `parcial_sem_falta` e devolver o tipo diretamente | Falta verdadeira vira `Falta injustificada` |

O primeiro mutante corresponde ao RED da BASE. RED, mutantes e suíte permanecem para certificação pelo Code [não verificado]. [nao verificado]

## 30/12 18:14 · sessao 0c3bef4a47f5 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

RESUMO: achado | linhas [nao verificado] | proximo: revisar isolamento e preflight em ambiente dedicado | onde: x_1_aval.txt [nao verificado]

O roteiro fornecido pressupõe acesso ao daemon Docker de uma máquina que atende produção. Uma conferência textual não confirma as propriedades de isolamento exigidas pelo aval. [nao verificado]

Os pontos prioritários são:

- Confirmar o conteúdo das camadas da imagem de base.
- Validar a limpeza após interrupção durante a criação de recursos.
- Confirmar a compatibilidade das migrations e os campos da semente.
- Verificar a medição de falhas e versões durante as duas trocas.
- Confirmar o orçamento de disco e o tempo total.

Todos esses pontos permanecem [nao verificado]. Não tenho uma versão corrigida dos três arquivos validada dentro do teto de 200 linhas.

## 30/12 18:12 · sessao 82a0ccb335c6 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 30/12 18:06 · sessao 6d78af684d63 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: concluir a prova na pista e subir sem a marca | onde: app/folha/tests/test_smoke_gestao_folha.py:695

**1. Retirada da marca**

- Saiu inteira. A busca pelos rótulos, atributos, variáveis e ouvintes encontrou somente o teste que exige sua ausência. `app/folha/tests/test_gestao_folha.py:353`
- A Resolver conserva sua releitura, atualização dos contadores e avanço de pessoa. `app/templates/chamados/partials/_js_resolver.html:403,559`
- Conversa, trava de gravação, troca de plantão, espelho e devolução do foco permanecem. `app/templates/chamados/partials/_js_resolver_gaveta.html:165,230,269,390`, `app/templates/folha/gestao.html:51-62`

**2. Os três arquivos**

- Os hashes atuais correspondem exatamente aos hashes finais de x_2. `app/core/respostas.py:123`, `app/chamados/services/acoes_disputa.py:305`, `app/templates/ponto/partials/_troca_de_plantao.html:12`
- A resposta voltou a conter `msg` e `tipo`. `app/core/respostas.py:179`
- A igualdade com `HEAD~1`, relatada em x_4, ficou [nao verificado]. A cópia não contém o histórico Git.

**3. A foto e o caso vivo**

- A Folha conserva as linhas e informa a hora da foto. A gaveta relê o estado atual pela porta original. `app/templates/folha/_gestao_barra.html:6`, `app/templates/chamados/partials/_js_resolver_gaveta.html:57-78`
- Clicar novamente mostra **0 casos**, “Nenhum caso em aberto neste filtro”, o período e, havendo permissão, o espelho da competência. A mensagem é verdadeira dentro daquele recorte. `app/templates/chamados/partials/_resolver_pessoa.html:19,23,58,224`, `app/chamados/views_resolver.py:593`

**4. Testes** [nao verificado]

- As provas da marca deram lugar à igualdade das linhas, números e foto, inclusive após recusa, decisões e reabertura do bloco. `app/folha/tests/test_smoke_gestao_folha.py:677-704`
- Saiu também a prova dos dias da resposta de encerramento parcial. O contrato do toast e a prova de encerramento seletivo continuam cobertos. `app/core/tests/test_volta_ao_contexto.py:107`, `app/chamados/tests/test_resolver_mais_portas.py:249-264`
- Não identifiquei afrouxamento das provas exigidas para a gaveta. `app/chamados/tests/test_resolver_decide.py:1306-1328`

**5. Recortes e permissões**

- Cada pessoa usa o corte da própria empresa. Há provas escritas para cortes 10 e 21, releitura e zero caso. `app/chamados/views_resolver.py:550`, `app/chamados/tests/test_resolver_gaveta.py:179-233`
- Quem só tem Ficha continua abrindo a Ficha pelo nome. A porta da Resolver conserva o mesmo juiz de acesso. `app/templates/folha/_gestao_lista.html:35-36`, `app/templates/folha/_gestao_colunas.html:17-18`, `app/chamados/views_resolver.py:49-52`

**Fila anterior preservada**

1. Alcance de Regularizar disputa. `app/chamados/services/materializacao.py:2480-2485`
2. Guarda individual de visibilidade [nao verificado].
3. Espelho semanal de HE [nao verificado].
4. Navegador, RED, mutantes, suíte, mistura de versões e teto integral [nao verificado]. [nao verificado]

Nenhum bloqueio novo pelo PRINCÍPIO. `CLAUDE.md:166-172`. Aval de retirada recebido no enunciado, registro do aval na cópia [nao verificado].

## 30/12 18:05 · sessao 567d699d7c0b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED e mutantes da Parte A, redimensionar Parte B | onde: app/chamados/services/resolver_caso.py:59

**Parte A entregue integralmente na cópia. A Parte B excede o teto desta volta.**

### Conta contra a BASE

| | Inserções | Exclusões | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 54 | 14 | **68** | 95 |
| Testes | 80 | 24 | **104** | 165 | [nao verificado]

A Parte B exige pelo menos mais **46 linhas de produto**.

- 28 chamadas a `_formulario`, sendo nove de linha única e 19 multilinha, exigem no mínimo 37 linhas de diff. `resolver_caso.py:203-542`, `resolver_he.py:79-88`.
- Campo novo e apresentação nos cinco lugares exigem pelo menos outras nove linhas. `resolver_caso.py:124`, `_resolver_pessoa.html:149-213`.

O total combinado seria de pelo menos **114 linhas**, antes da composição dinâmica dos efeitos. Dimensionamento integral dos testes da Parte B [não verificado]. [nao verificado]

### Parte A

| Decisão | Entrega |
|---|---|
| A-1 | Carimbo aplicado sem promessa de batida. `resolver_caso.py:65`. | [nao verificado]
| A-2 | Alerta de implausibilidade exibido também nos estados bloqueados que permitem confirmar. `resolver_caso.py:196-198`. |
| A-3 | Tradução do detalhe completo, preservando datas, horas, tipos e comparação entre declarado e gravado. `resolver_caso.py:80-99`. |
| A-4 | Preservação da causa da paridade, data divergente, rótulo histórico, retratação e orientação de reabertura. `resolver_caso.py:90-115`. |
| A-5 | Assunto e título distintos nos testes. Classificação real de implausibilidade e detalhes completos dos emissores. `test_resolver_texto_em_portugues.py:14,76,94,115`. | [nao verificado]

### Estados e apresentação

| Estado | Detalhe do emissor | Frase ou informação apresentada |
|---|---|---|
| `aplicada` | Carimbo de materialização. `materializacao.py:1009` | Resposta já aplicada. Confira as batidas do dia. | [nao verificado]
| `aplicavel` | `validar vai registrar batida S 07:00 no espelho` | Confirmar registra a batida de saída às 07:00 no espelho. `materializacao.py:1091` |
| `aplicavel`, par | `E 21/12 13:00 e S 21/12 12:00` | Confirmar registra as duas batidas do intervalo: entrada em 21/12 às 13:00 e saída em 21/12 às 12:00. `materializacao.py:1077` |
| `ja_satisfeita` | `batida E 21/12 07:00 ja registrada` | A batida de entrada em 21/12 às 07:00 já está registrada — confirmar apenas encerra a pendência; o espelho não muda. `materializacao.py:1047` |
| `bloqueada_data` | Slot ISO `2026-12-21T13:45:00-03:00` | Data divergente, horário 21/12/2026 às 13:45 e orientação de conferir a data. `materializacao.py:684` |
| `bloqueada_paridade` | Detalhe do impedimento do par | Preserva a metade implausível, datas divergentes, ordem do intervalo ou batida vizinha do mesmo tipo. `materializacao.py:233-264,1080` |
| `bloqueada_competencia` | Competência fechada e batida | Preserva a competência, o horário e «reabra antes de ajustar». `ponto/janelas.py:115` |
| `bloqueada_competencia_entregue` | Folha entregue | A folha já foi entregue. A resposta fica guardada para o DP. `materializacao.py:915` |
| `bloqueada_sem_dia_do_fato` | Falta do dia do fato | Falta a data do dia. Nada será gravado. `materializacao.py:903` |
| `invalida`, retratação | `Batida S 21/12 07:00 retratada` | A batida de saída em 21/12 às 07:00 foi recusada. O marco segue sem batida. `materializacao.py:1105` |
| `invalida`, relógio | `default do relogio` | Frase literal do aval, com orientação de conferir a escala e usar Outro horário. `resolver_caso.py:61-63` |
| `espera_declarado_x_gravado` | Gravaria S 13:00; declarou S 12:00 | Horários divergentes: seria gravada a saída às 13:00, a pessoa declarou saída às 12:00 — aguarde a correção. `materializacao.py:830-843` |
| `recusada_paridade` | Encerramento sem batida | Pendência encerrada sem nova batida. Se discordar, corrija a batida vizinha. `materializacao.py:974` |
| `recusada_fato_ocupado` | Marcação oposta existente | Pendência encerrada e orientação de conferir a batida existente. `materializacao.py:977` |
| `encerrada_desligamento` | Encerramento por desligamento | Pergunta encerrada por desligamento. `materializacao.py:994` |
| `indisponivel` | Testemunha indisponível | Não foi possível conferir o registro. Tente novamente. `fio.py:473-483` |

A composição das frases está em `resolver_caso.py:59-117`.

### Parte B

| Decisão | Situação |
|---|---|
| E-1 | Pendente. `resolver_caso.py:124`. |
| E-2 | Pendente. `_resolver_pessoa.html:149-213`. |
| E-3 | Frases do dossiê, conferência individual das portas pendente. |
| E-4 | Pendente. Estado disponível em `resolver_caso.py:189`. |
| E-5 | Pendente. `resolver_caso.py:196-198`. |
| E-6 | Pendente. `resolver_caso.py:285-286`. |
| E-7 | Pendente. `resolver_caso.py:274-280`. |
| E-8 | Pendente. `_resolver_pessoa.html:163-213`. |
| E-9 | Entregue com A-2. `resolver_caso.py:197-198`. |
| E-10 | Imports no topo. Somente apresentação e testes alterados. Teto de consultas [não verificado]. | [nao verificado]

### Botões e efeitos previstos para a Parte B

Tabela do anexo x_3, com as referências das portas fornecidas. Conferência independente e implementação [não verificado]. O símbolo † marca frases já ajustadas pelo dossiê em relação ao texto inicial do aval.

| Botão | Frase proposta | Gravação descrita no dossiê |
|---|---|---|
| Autorizar | Passa a contar como hora extra na folha. | Decisão HE autorizada. `ponto/portas/he.py:46-111` |
| Dar ciência, um ou vários dias | Não conta como hora extra. As batidas ficam como estão. | Decisão HE negativa. `resolver_he.py:114-145` |
| Confirmar hora † | Grava a entrada às 08:00 no espelho. | Batida conforme estado. `materializacao.py:1091` |
| Confirmar batida existente † | Apenas encerra a pendência. | Reaproveitamento da batida. `materializacao.py:1047` |
| Confirmar par † | Grava as duas horas do intervalo. | Materialização do par. `materializacao.py:1077` |
| Confirmar data e hora | Grava a primeira entrada confirmada. A fase ainda precisa ser declarada no vínculo. | Âncora. `materializacao.py:1864-1935` |
| Confirmar escolha | Valida a escolha e encerra a pendência, sem nova batida. | Validação. `materializacao.py:1937-1956` |
| Confirmar falta ou folga | Registra a ausência para decisão do DP. Ou declara o dia como folga, conforme a resposta. | Ausência ou folga. `validacao.py:515-650` |
| Confirmar posto ou escala | Confirma a resposta apresentada. Essa escolha não cria batida. | Validação. `materializacao.py:2257-2279` |
| Outro horário † | Tenta registrar a hora que você escrever. Se aceita, a resposta da pessoa fica guardada. | Correção e validação. `acoes_disputa.py:423-546` |
| Não aceitar | Nada muda no espelho. A pergunta volta para a pessoa com o seu texto. | Recusa e reabertura. `validacao.py:1084-1131` |
| Aceitar batida GPS | As batidas continuam valendo e o chamado se encerra. | Fechamento. `acoes_chamado.py:223-288` |
| Com advertência | As batidas continuam valendo, o chamado se encerra e fica uma advertência no histórico da pessoa. | Fechamento e advertência. `acoes_chamado.py:223-288` |
| Recusar batida GPS † | A batida escolhida sai da conta. Se faltar marcação, o dia volta a ser cobrado. | Retratação. `acoes_chamado.py:312-364` |
| Aprovar batida | Registra a batida da tentativa no espelho e encerra o chamado. | Registro da tentativa. `acoes_chamado.py:57-135` |
| Aprovar ausência | Aprova a ausência e aplica o abono ou desconto previsto para o tipo. | Aprovação. `ponto/views.py:2797-2875` |
| Rejeitar ausência | Rejeita a ausência. Ela deixa de produzir o efeito na folha. | Rejeição. `ponto/views.py:2905-2952` |
| Aceitar folga | Grava a folga fixa na escala de todos que usam esse cadastro. | Folga fixa. `limbo_folgas.py:80-157` |
| Confirmar cadastro errado | Suspende a cobrança de furos deste vínculo até corrigir o cadastro. | Suspensão. `escala/regua_defesa.py:648-677` |
| Realocar | Vincula a pessoa à escala indicada a partir de hoje. | Vínculo. `escala/regua_defesa.py:283-335` |
| Aplicar proposta | Corrige a escala desde a data proposta e retira cobranças que perderem o motivo. | Aplicação da proposta. `escala/services/propositor.py:730-786` |
| Recusar proposta | Guarda a recusa da proposta com seu motivo. | Decisão recusada. `escala/services/propositor.py:705-719` |
| Responder | Responder e encerrar envia sua mensagem e encerra o chamado. Só responder envia sua mensagem e mantém o chamado aberto. | Mensagem e eventual fechamento. `fio.py:1215-1310` |
| Cobrar | Envia uma cobrança ao colaborador e registra o envio. | Envio e trilha. `views_cobrar.py:67-150` |
| Validar todas | Valida as respostas apresentadas e grava as marcações que puderem entrar no espelho. | Lote. `views_resolver.py:359-384` |
| Mais — Reenviar questionário | As respostas voltarão para correção. Ou as perguntas sem resposta serão cobradas de novo. | Reabertura ou cobrança. `chamados/views.py:1551-1668` |
| Mais — Conferir data | Confirma a data do fato e libera a pergunta para decidir. | Conferência. `validacao.py:1133-1202` |
| Mais — Encerrar perguntas | Encerra as perguntas escolhidas sem gravar batidas. | Encerramento. `views_disputa_admin.py:51-98` |
| Mais — Regularizar batidas | Abre a tela de regularização das batidas. | Navegação. `resolver_caso.py:440` |
| Mais — Perguntar | Envia as perguntas dos atendimentos mostrados ao colaborador. | Disputa e perguntas. `fio.py:993-1011` |
| Mais — Reabrir pela TI | Reabre o atendimento e pede nova confirmação ao colaborador. | Reabertura. `acoes_disputa.py:314-412` |
| Mais — Regularizar disputa | Grava as respostas prontas que puderem entrar no espelho e encerra o atendimento se ficar resolvido. | Materialização. `fio.py:1151-1214` |
| Mais — Aplicar hora | Registra a hora declarada na conversa no espelho, se puder ser gravada. | Validação e registro. `declaracao_texto.py:686-768` |

### Doze defeitos a plantar

**Parte A — testes escritos no diff** [nao verificado]

| Mutante | Teste que deve detectá-lo | [nao verificado]
|---|---|
| Restaurar a promessa de registro para `aplicada`. | `test_carimbo_nao_prova_batida:67` | [nao verificado]
| Restaurar a restrição do alerta a `aplicavel`. | `test_alerta_quando_a_guarda_permite_confirmar:76` |
| Restaurar a extração isolada de horas, descartando datas. | `test_horarios_dos_emissores:94` |
| Substituir os motivos completos por uma frase genérica de paridade. | `test_motivos_do_emissor_e_rotulo_historico:115` |

Arquivo `app/chamados/tests/test_resolver_texto_em_portugues.py`. Mordida dos mutantes [não verificado].

**Parte B — testes previstos, ainda pendentes** [nao verificado]

| Mutante | Teste previsto | [nao verificado]
|---|---|
| Trocar os efeitos de Autorizar e Dar ciência. | `test_he` |
| Omitir o efeito da ciência em vários dias. | `test_he` |
| Prometer nova batida quando já existe uma. | `test_confirmar_hora` |
| Omitir uma das duas horas do par. | `test_confirmar_par` |
| Trocar os efeitos de Outro horário e Não aceitar. | `test_corrigir_e_recusar_resposta` |
| Omitir advertência no aceite GPS. | `test_gps` |
| Omitir efeitos de ausência, proposta, Responder ou Mais. | `test_todos_os_atos_tem_efeito` |
| Tornar obrigatório `efeito` na renderização do processo antigo. | `test_ato_antigo_sem_efeito` |

Arquivo previsto `app/chamados/tests/test_resolver_efeito_do_botao.py` [não verificado].

### Entrega

Arquivos modificados:

- [resolver_caso.py](chamados/services/resolver_caso.py:59)
- [test_resolver_texto_em_portugues.py](chamados/tests/test_resolver_texto_em_portugues.py:67)

Testes escritos antes da cura. AST e `git diff --check` conferidos nos dois arquivos. RED executado, mutantes, suíte, navegador e produção [não verificado]. Diff entregue sem commit. [nao verificado]

**LEI-AKITA:** origem=resolver_caso.py:59, testemunha=estado_aplicacao_no_fio, RED=test_resolver_texto_em_portugues.py:67, quem-mais-le=gaveta pela Folha (`templates/folha/_gestao_lista.html:35`), juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 18:01 · sessao 28e78f534ef9 · ESPERA-O-ATESTADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: restaurar o alvo do mutante C10 e repetir a prova | onde: app/chamados/tests/e3_degrau_mutantes.py:49

## Bloqueio

**B1. A renomeação do C10 quebrou o instrumento de mutação da E3.**

O mutante `documento_da_colab` ainda procura `test_C10_documento_sem_porta_nao_da_colab`. O método agora se chama `test_C10_documento_sem_prazo_nao_da_colab`. O carregamento pelo nome antigo falhará antes de plantar o defeito, invalidando o controle verde obrigatório. `app/chamados/tests/e3_degrau_mutantes.py:49,198,217` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:156`.

Restaurar o nome anterior do C10 resolve o bloqueio dentro do teto de testes. [nao verificado]

## Entrega do aval

| Pedido | Verificação |
|---|---|
| Dono no último degrau | Cumprido. `app/chamados/services/tarefa_do_dia.py:814` |
| Frase na linha e na gaveta | Cumprido. `app/folha/retrato_folha.py:648,1246` |
| Frase no que destrava | Cumprido. `app/folha/fora_da_folha.py:361` |
| Prazo ausente ou vencido | Conserva o julgamento anterior. `app/chamados/services/tarefa_do_dia.py:816` |
| Dia continua retido | Cumprido. `app/folha/fora_da_folha.py:121,258` |
| Documento anexado devolve ao DP | Cumprido. `app/ponto/services/ausencia.py:1236` |
| Exclusão de Cobrar todos | Cumprido. `app/chamados/views_cobrar.py:176` |
| Aviso ao Ronald após publicação | [nao verificado] |

O caso literal de 21/12, competência 01/2027, está coberto por um teste que exige retenção, dono colaborador e a frase com 05/01 nas três apresentações. `app/folha/tests/test_dono_cadastral_do_dia.py:126-156`.

## Precedência

- Resolver dia, DP e donos anteriormente reconhecidos conservam sua vez. A promoção exige `fio == 'nada'` após esses degraus. `app/chamados/services/tarefa_do_dia.py:787-818`.
- Pergunta pendente no app, quando a ausência encobriu sua ação por instância, suprime o prazo da apresentação. `app/chamados/services/tarefa_do_dia.py:817-818`.
- Fora de vínculo, isento, trancado e dia sem trabalho saem antes de receber o prazo. `app/chamados/services/tarefa_do_dia.py:232-247,309-316`.
- Duas ausências sobrepostas seguem o desempate existente pela maior `(data, pk)`. O juiz recebe uma única ausência de cobertura. `app/ponto/turnos.py:3010-3025,3048,3555-3567`.

## Dinheiro e leitores

A classificação do TXT antecede a atribuição do fio. As contas e os dias retidos continuam vindo do juiz do export. `app/folha/export.py:900-902,953,1420` e `app/folha/fora_da_folha.py:148-159`.

| Leitor | Efeito da mudança |
|---|---|
| Folha | Redistribuição de `dias_por_fio` e `dias_sem_porta`. `app/folha/fora_da_folha.py:272-297` |
| Vigia do fio | Aumenta `fio_vivo` e `alcance_porta_app`. `app/chamados/services/vigia_fio.py:407,652` |
| Furo sem canal | Reduz o numerador e aumenta `com_porta_app`. O cron grava a métrica. `app/chamados/services/furo_sem_canal.py:105-118`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:48` |
| Retido calado | Pode reduzir `calados` e `roteados`. `app/folha/vigia_retido_calado.py:73-97` |
| Pauta dos discordantes | Pode retirar dias do alvo e fechar a pauta correspondente quando executado com `--apply`. É comando sob ordem. `app/ponto/services/pautas_dos_discordantes.py:95,211`, `app/config/crons.py:1603-1620` |
| C11 | Exclui dias que ganham porta dentro do seu universo. `app/escala/services/cadastro_realidade.py:558` |
| Backfill | Não recebe ação automática nova. Lê as ações por instância. `app/chamados/management/commands/backfill_fio_morto_e4b.py:80-118` |
| Gestão de campo e fila | Continuam lendo exigências por pergunta e verbos. `app/core/views_gestao_campo.py:88-105`, `app/chamados/juizes.py:2870-2886` |

A ação de Cobrar todos continua selecionando chamados com verbo `cobrar` e revalidando o verbo sob trava antes do envio. `app/chamados/views_cobrar.py:76,176`.

## Aplicativo do colaborador

- A nova classificação do dia não acrescenta perguntas à lista de pendências nem aumenta o badge. Ambos vêm da consulta por pergunta. `app/chamados/services/pergunta_no_app.py:119-171`.
- O bloco `anexo_pendente` continua restrito aos chamados de origem `ausencia_colab`. A resposta ATESTADO cria ausência vinculada ao chamado original. `app/api/views.py:1046-1066`, `app/chamados/services/materializacao.py:1170-1178`.
- A cobrança de documento já existente continua na rotina das 08:41. `app/config/crons.py:791`, `app/ponto/services/ausencia.py:1472-1484`.

A apresentação efetiva no aplicativo nativo permanece [nao verificado].

## Relógio, foto e textos

`_hoje(self.agora)` usa o dia civil de São Paulo, inclusive quando já virou o dia em UTC. O próprio dia do vencimento permanece válido. `app/config/settings/base.py:95-97`, `app/chamados/veredito_lavrado.py:95-104`, `app/chamados/services/tarefa_do_dia.py:816`.

A leitura de registros sem `prazo_documento` é compatível. O processo antigo também pode ler o registro novo, ignorando o campo adicional e conservando os textos anteriores durante a troca de versão. `app/folha/portas_retencao.py:150-156`, `app/chamados/services/tarefa_do_dia.py:1137-1155`. Execução simultânea das duas versões [nao verificado].

Para linhas sem espera, os ramos anteriores de texto foram conservados. Os números dos donos mistos continuam calculados por conjuntos de datas distintas. `app/folha/retrato_folha.py:587-610,617-650`.

Os dois imports novos não formam círculo estático. Os módulos importados mantêm suas dependências de retorno dentro das funções. `app/chamados/veredito_lavrado.py:88-104`, `app/folha/portas_retencao.py:373-374,481`.

## Fila

**F1. Frase vencida em foto antiga.** A linha conserva a frase lavrada mesmo após o vencimento. A gaveta reconsulta a porta vigente quando não há aviso cadastral. O frescor da foto já é determinado pela atualização do fechamento posterior à lavra, sem considerar a expiração do prazo. Trata-se da política existente de retratos gravados. `app/folha/retrato_folha.py:648-650,1233-1254,1672-1683`.

**F2. Falta uma prova específica da resposta ATESTADO ao motivo `falta`.** A cena corrigida passou a usar `orfao_14h`. Na pergunta de escolha respondida pelo escritor real, a ausência nasce, mas a absorção automática percorre as perguntas de hora. A pergunta de escolha ainda viva pode exigir validação do admin, que conserva a precedência anterior. Quando essa exigência termina, o prazo vigente pode ganhar o dono colaborador. `app/chamados/tests/test_e5b_cobrar_massa.py:66`, `app/chamados/services/materializacao.py:1170-1183`, `app/chamados/services/tarefa_do_dia.py:178-180,363-371,814-818`. Prova integral desse percurso [nao verificado].

**F3. Atualizar o contrato escrito de `porta_app`.** A documentação descreve exclusivamente a pergunta pendente no aplicativo, mas o novo degrau também publica essa rota para a entrega de documento. Os leitores de alcance passam a contar essa exceção mesmo sem botão de anexar. `app/chamados/services/tarefa_do_dia.py:51-53,818`, `app/chamados/services/vigia_fio.py:648-654`.

## Teto e prova

O diff fornecido declara 42/60 linhas de produto e 130/130 de teste. A comparação efetiva contra `6829204f66` não pôde ser conferida porque a cópia não contém metadados Git. [nao verificado].

L10 e C10 conservam os mesmos corpos e as mesmas assertivas. Continuam provando o comportamento da escada inicial sem prazo. O bloqueio está na referência externa ao C10. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:95-98,156-159`.

A execução de `r_1`, `r_2` e da suíte integral no hash final permanece [nao verificado]. [nao verificado]

O dado fornecido prevê seis dias migrando para colaborador, em três pessoas, e um permanecendo sem responsável. A confirmação em produção e o aviso correspondente permanecem [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 17:59 · sessao c24f61dd6d8b · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/folha/tests/test_smoke_gestao_folha.py:695

**Entrega M-1 a M-6**

- **M-1.** Retirados o rótulo, o conjunto de resolvidos, a pintura e seu ouvinte. `app/templates/folha/gestao.html:45`, `_gestao_lista.html:35`, `_gestao_colunas.html:17`.
- **M-2.** Retirados os dias do ato, os atributos exclusivos da marca e os campos adicionais das respostas. `app/templates/chamados/partials/_js_resolver_gaveta.html:217`, `_resolver_pessoa.html:10`, `app/chamados/views_resolver.py:405`.
- **M-3.** Confirmada igualdade byte a byte com `HEAD~1` nos três arquivos solicitados, conforme x_3. `app/core/respostas.py:123`, `app/chamados/services/acoes_disputa.py:306`, `app/templates/ponto/partials/_troca_de_plantao.html:12`.
- **M-4.** Removido o consumidor da Folha. O gancho compartilhado permanece para a releitura da tela Resolver. `app/templates/chamados/partials/_js_resolver.html:559`.
- **M-5.** Preservados clique, foco, competência, espelho, Ficha, permissões e trava de gravação. `app/templates/folha/gestao.html:51-60`, `app/chamados/views_resolver.py:550`, `app/templates/chamados/partials/_resolver_pessoa.html:227`, `_js_resolver_gaveta.html:221`.
- **M-6.** Provas ajustadas para igualdade das linhas e dos números da foto. Retirado o teste dos dias do encerramento parcial. `app/folha/tests/test_smoke_gestao_folha.py:695-698`, `app/chamados/tests/test_resolver_gaveta.py:179-202`.

**Censo dos leitores**

Saíram `diasDoAto`, `aviso.dias`, `aviso.decisao`, `data-dias-ato`, `data-periodo-de`, `data-periodo-ate`, `data-folha` da gaveta e o campo `dias` adicional das respostas.

Ficaram os campos com outros leitores.

- `data-folha-resolver`, usado pelo clique e pela devolução do foco.
- `host.releitura`, usado pela Resolver.
- `periodo_de` e `periodo_ate`, usados no período exibido.
- `ato.dias`, usado nos dias alcançados da decisão coletiva.
- `msg` e `tipo`, usados pelo toast compartilhado.

Referências — `app/templates/folha/gestao.html:51-60`, `app/templates/chamados/partials/_js_resolver.html:559`, `_resolver_pessoa.html:23,194`, `app/templates/core/_dialogo.html:85`.

**Testes alterados** [nao verificado]

| Teste | Prova mantida | [nao verificado]
|---|---|
| Smoke do nome | Esc, foco, largura, recusa, duas decisões, zero caso, espelho, linhas e foto preservadas. `app/folha/tests/test_smoke_gestao_folha.py:637` |
| Smoke da conversa | Conversa, cobrança, decisão nos dois lados do corte e resposta perdida. `app/folha/tests/test_smoke_gestao_folha.py:716` |
| Competência da pessoa | Cortes diferentes por empresa e releitura do recorte. `app/chamados/tests/test_resolver_gaveta.py:179` |
| Linha e permissões | Conteúdo da linha, Ficha, permissão e ausência da marca na lista e nas colunas. `app/folha/tests/test_gestao_folha.py:215,337` |

**RED e três defeitos a plantar**

1. Reintroduzir a marca após a última decisão. O smoke falha na igualdade das linhas. Esse é também o RED esperado na BASE. `app/folha/tests/test_smoke_gestao_folha.py:695`.
2. Reintroduzir o rótulo oculto somente nas colunas. O teste de permissões falha pela presença do texto. `app/folha/tests/test_gestao_folha.py:353`.
3. Reintroduzir a marca após resolver o dia 10/11 pelo espelho. O smoke falha na igualdade da foto. `app/folha/tests/test_smoke_gestao_folha.py:748`.

**Teto do diff**

| Categoria | Adicionadas | Retiradas | Teto |
|---|---:|---:|---:|
| Produto | 12 | 60 | 15 |
| Testes | 24 | 37 | 30 | [nao verificado]

Diff na cópia, sem commit. `git diff --check` sem apontamentos. Execução do RED, mutantes e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

LEI-AKITA: origem=app/templates/folha/gestao.html, testemunha=chamados:resolver_pessoa, RED=test_smoke_gestao_folha, quem-mais-le=tela Resolver, juizes novos=0, padrao=Single Source of Truth.

## 30/12 17:58 · sessao c900e50fd233 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit d5916c5961ce9ac09a8cf4a484e09188c72d0010 | proximo: proteger a competência entregue | onde: app/folha/export.py:141

**BLOQUEIO 1 — Competência entregue antes da mudança.**
- A vigência consulta o horizonte por empresa e a guarda. O mapa de exceções está vazio e somente setembro consta na guarda. app/folha/export.py:130-145; app/ponto/services/fechamento.py:39.
- Reprodução: entregar dezembro pelo código pai com o caso de origem na 8792. Após carregar este commit, abrir o cartão da mesma competência. O leitor recalcula e retira o dia que consta no TXT entregue. app/folha/views.py:314,365; app/ponto/services/fechamento.py:2282; app/relatorios/cartao_pela_celula.py:89-103.
- RED necessário: ampliar `test_parcial_horizonte_empresa_guarda` com entrega vigente anterior ao corte e exigir preservação das datas e minutos. app/folha/tests/test_parcial_nao_e_dia.py:82. Existência desse caso em produção [nao verificado].

**Conferência dos sete itens**

1. **Origem:** correto. Previsto 480 min, realizado 360 min, antecipada 120 min. A parcela deixa de descontar dia e minuto. O mensal grava 2h de antecipada, a 8069 emite `000000200` uma vez, sem 8792 nem registro 11 correspondente. app/ponto/motor_calculo_v2.py:2651; app/ponto/services/fechamento.py:1288; app/folha/export.py:170,477,526,922-934. Selo em app/folha/tests/test_parcial_nao_e_dia.py:29-49.

2. **Leitores:** cartão mensal, espelho, portal e PDF convergem pela mesma apuração. Rescisão também retira as datas. app/relatorios/cartao_pela_celula.py:89; app/ponto/services/espelho.py:1376; app/ponto/views.py:164; app/relatorios/pdf_espelho.py:243; app/folha/services/rescisao_txt.py:145,206.
   - Palavra específica chega ao calendário, Gestão de campo e API do app. app/ponto/services/dia_decidido.py:556; app/colaboradores/services/calendario.py:939,982; app/templates/core/_gestao_campo_pessoa.html:41; app/api/views.py:1542. Renderização instalada do app [nao verificado].
   - Absenteísmo conserva as ocorrências por tipo. app/relatorios/views.py:214; app/folha/export.py:175-177.

3. **Vigência:** decide pela competência que contém o dia, respeitando o corte empresarial. Novembro/2026 e anteriores permanecem iguais. Ressalva do bloqueio 1. app/ponto/janelas.py:36-46,72; app/folha/export.py:135-145.

4. **Demais descontos:** a exclusão é restrita aos dois tipos aprovados. Falta verdadeira conserva sua parcela, salvo abono integral vencedor pela regra anterior. Suspensão, desligamento e acompanhante continuam descontando. app/folha/export.py:132,164-172; app/ponto/turnos.py:2946-2959. Férias continuam contando exclusivamente registros de falta para o período aquisitivo. app/ferias/models.py:145-152.

5. **Consultas:** o relato do construtor subestima o custo. São consultas por **dia retirado**, com pelo menos duas consultas na chamada ao previsto, quando restam outras faltas no cartão. app/relatorios/cartao_pela_celula.py:447; app/escala/utils.py:2335,2377,2455-2457. Estouro de teto medido [nao verificado].

6. **Sem par fechado:** pode sair sem 8792 e sem 8069. A decisão permanece registrada e visível, mas o TXT não emite diagnóstico específico. app/ponto/motor_calculo_v2.py:3218; app/folha/export.py:170,922-936; app/relatorios/cartao_pela_celula.py:430,492. A retenção existente depende do veredito da célula. app/folha/export.py:1553-1569.

7. **Testes alterados:** corretos. F3 retira uma data e 20 minutos; F4 retira exclusivamente atraso e antecipada. app/folha/tests/test_falta_coberta_por_abono.py:125,135.

**Fila**

- Relatórios — medir e eliminar consultas adicionais por dia no cartão livre. app/relatorios/cartao_pela_celula.py:447.
- DP — confirmar lista de dias sem par fechado ou pontualidade zerada antes do pouso. O dossiê informa zero nas competências 12 e 01 [nao verificado]. [nao verificado]
- Testes — ampliar cobertura de férias sobrepostas, demais descontos coexistindo com parcial e paridade dos leitores sob horizonte próprio. app/folha/tests/test_parcial_nao_e_dia.py:66-123.

Impacto informado pelo dossiê: uma pessoa, um dia da 8792 e zero minuto de falta a retirar [nao verificado].

Leitura estática concluída. Hash efetivo da cópia e prova verde informada [nao verificado]. [nao verificado]

## 30/12 17:52 · sessao 1990ac032dbf · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: subir a gaveta sem a marca | onde: app/templates/chamados/partials/_resolver_pessoa.html:163

**1. Os oito atos**

- Caso — usa o dia da pergunta ou `null` para o caso do recorte. Há uma exceção bloqueante descrita abaixo. `app/templates/chamados/partials/_resolver_pessoa.html:163,180`
- Coletivo — o encerramento usa somente os dias das perguntas efetivamente carimbadas, inclusive quando a seleção atravessa o corte. `app/chamados/services/acoes_disputa.py:306`
- HE — extrai as datas do campo `dias`, inclusive no lote com minutos. `app/chamados/services/resolver_he.py:78,87`
- Resolver dia — usa `data` ou todas as `datas` selecionadas. Um sucesso integral marca se pelo menos um dia pertence à competência. `app/templates/chamados/partials/_js_resolver_gaveta.html:167`, `app/templates/folha/gestao.html:58`
- Cobrança — tanto pelo chamado quanto pelo espelho, fica sem marca. `app/templates/chamados/partials/_js_resolver_gaveta.html:246`
- Validação integral — usa as referências aceitas e materializadas, incluindo os pares. `app/chamados/views_resolver.py:409`, `app/chamados/services/validacao.py:1418`
- Troca de plantão — confirmação usa os dois dias do formulário. Desfazer usa os dias registrados na troca. `app/templates/ponto/partials/_troca_de_plantao.html:12,36`
- Conversa — abrir ou só responder fica sem marca. Responder e encerrar conta como decisão. `app/chamados/services/resolver_caso.py:245`, `app/templates/chamados/partials/_js_resolver_gaveta.html:246`

O ato próprio partindo de zero foi corrigido. O ato vizinho pelo espelho fica sem marca. `app/templates/folha/gestao.html:58-61`

**2. BLOQUEIO 1 — exclusivamente da marca**

A validação individual pode materializar outras perguntas da mesma disputa, inclusive de outra competência.

- A gaveta permite escolher uma pergunta cujo dia difere do dia do caso. `app/chamados/services/resolver_caso.py:112`, `app/templates/chamados/partials/_resolver_pessoa.html:117`
- A porta `resolver_decidir` chama a validação individual, que também materializa as perguntas anteriormente validadas da disputa inteira. `app/chamados/services/fio.py:1112`, `app/chamados/services/validacao.py:914`
- Contraexemplo pela porta de produção com corte no dia 10. Caso de 09/11, pergunta pronta de 09/11 e pergunta respondida de 10/11. Validar a segunda pode gravar ambas e quitar a disputa. `app/chamados/services/materializacao.py:2539,2563`
- O formulário informa somente 10/11 e a resposta dessa porta omite os dias adicionais. A Folha pode ficar com zero casos, sem reconhecer o ato realizado em 09/11. `app/templates/chamados/partials/_resolver_pessoa.html:180`, `app/chamados/views_resolver.py:718`, `app/templates/folha/gestao.html:58`

Execução desse contraexemplo no navegador [nao verificado]. A atribuição incorreta da marca é regressão da volta. `CLAUDE.md:167`

**3. Contratos e gravação**

- Resolver lê o toast e conserva sua própria releitura. Desktop e celular compartilham o consumidor de `msg` e `tipo`. `app/templates/chamados/partials/_js_resolver.html:559`, `app/templates/core/_dialogo.html:84`, `app/templates/base_app.html:145`
- Fio e lote convencional mantêm suas portas. A validação em massa da Resolver também conserva a resposta anterior. `app/chamados/views_cobrar.py:242,498`, `app/chamados/views_resolver.py:406`
- Há uma consulta adicional por resposta de encerramento seletivo e por validação integral do chamado. Nenhuma consulta adicional por pergunta. Tempo medido [nao verificado]. `app/chamados/services/acoes_disputa.py:306`, `app/chamados/views_resolver.py:410`
- A alteração de `acoes_disputa.py` acrescenta somente leitura e composição da resposta. `app/chamados/services/acoes_disputa.py:305-309`

**4. Troca de versão**

- Processo antigo com tela nova pode omitir uma marca por falta das datas ou da janela. Tela antiga com processo novo conserva a regra visual antiga. `app/templates/chamados/partials/_js_resolver_gaveta.html:135,163`, `app/templates/folha/gestao.html:58`
- Nenhum 500 identificado por leitura. A marca vive no `Set` da página. Execução com versões misturadas [nao verificado]. `app/templates/folha/gestao.html:48,62`

**5. Testes** [nao verificado]

As provas anteriores foram preservadas. Entraram a decisão intermediária sem marca, a última com marca e a cobrança e decisão nos dois lados do corte. `app/folha/tests/test_smoke_gestao_folha.py:691,710,755,785`

**6. Fila e decisão**

- Alcance real de Regularizar disputa. A prévia inclui possíveis dias de outras disputas abertas. `app/chamados/services/materializacao.py:2480`
- Guarda individual de visibilidade — saldo anterior [nao verificado].
- Espelho semanal de HE — saldo anterior [nao verificado].
- Navegador, RED, mutantes, mistura de versões, suíte e teto integral — [nao verificado]. [nao verificado]

**Bloqueio da gaveta em si: 0. Bloqueio da marca: 1.** `CLAUDE.md:166-169`

Pelo aval fornecido, a gaveta pode seguir sem a marca. A localização do novo aval no CORTES.md [nao verificado].

## 30/12 17:45 · sessao f55609eb984d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir os avisos e testar com os detalhes reais dos emissores | onde: app/chamados/services/resolver_caso.py:58

## Bloqueios

1. **`aplicada` promete registro sem prova de batida.** O emissor devolve esse estado pelo carimbo `materializada_em`. Existe teste anterior que espera `aplicada` após um carimbo pela via `VIA_ADMIN_DECIDIU`. A frase nova afirma que a resposta foi registrada no espelho.   [nao verificado]
   `app/chamados/services/resolver_caso.py:64`, `app/chamados/services/materializacao.py:1009`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:117-123`.

2. **O alerta de implausibilidade desaparece.** A guarda permite confirmar perguntas em `ja_satisfeita`, `bloqueada_data`, `bloqueada_paridade` e `bloqueada_competencia`. A condição nova suprime nesses estados o aviso de horário incompatível, embora continue exigindo a justificativa para confirmar.  
   `app/chamados/services/resolver_caso.py:153-162`, `app/chamados/services/fio.py:486-492`, `app/chamados/rotulos.py:141-145`.

3. **A extração de horários mistura informações.** O emissor usa `hora_local`, cujo formato padrão inclui a data. Um detalhe como `E 21/12 07:00` vira `entrada, 07:00`. Pior, um slot ISO como `2026-12-21T13:45:00-03:00` vira `45:00, 03:00`. Na espera declarado × gravado, também desaparece a identificação de qual horário foi declarado e qual seria gravado. Descumpre T-4.  
   `app/core/fmt.py:10`, `app/chamados/services/materializacao.py:685-686,830-831,1047-1083`, `app/chamados/services/resolver_caso.py:76-78`.

4. **A tradução apaga instruções necessárias à decisão.** O impedimento de paridade distingue outra metade implausível, data divergente, ordem incorreta e batida vizinha. Todos acabam no mesmo «Confira o dia». Também desaparece o rótulo histórico «anterior a 18/10», expressamente exigido pelo aval anterior e coberto por teste. A situação de batida retratada perde igualmente sua explicação.   [nao verificado]
   `app/chamados/services/materializacao.py:198-264,295-308,1080-1083,1105`, `app/chamados/tests/test_bug_par_projetado.py:689-690`, `app/chamados/services/resolver_caso.py:66-78`.

## Demais verificações

| Estado ou caminho | Veredito |
|---|---|
| `bloqueada_competencia` | Efeito correto para F6, mas perde a orientação de reabrir a competência. `app/ponto/janelas.py:112-115` |
| `bloqueada_competencia_entregue` | Frase coerente com a preservação para o DP. `app/chamados/services/materializacao.py:915-918` |
| `ja_satisfeita` | Frase coerente com o reuso da batida existente. `app/chamados/services/materializacao.py:1046-1049` |
| `recusada_paridade`, `recusada_fato_ocupado` | Traduções coerentes com os respectivos detalhes emitidos. `app/chamados/services/materializacao.py:971-979` |
| `encerrada_desligamento`, `indisponivel`, `bloqueada_sem_dia_do_fato` | Frases coerentes com os emissores. `app/chamados/services/materializacao.py:994,903-913`, `app/chamados/services/fio.py:473-483` |
| `resposta` | É usada no botão da gaveta. A coluna e a conferência do lote usam `resposta_lista`. `app/templates/chamados/partials/_resolver_pessoa.html:55`, `app/templates/chamados/resolver.html:122`, `app/chamados/views_resolver.py:366` |
| Busca, filtro, ordem e contagem | Usam campos próprios. `app/core/filtro.py:171-218`, `app/chamados/services/resolver.py:106-115,194-221` |
| Chamado nulo | Existe para HE e está protegido. `app/chamados/services/resolver.py:62-91,275-280` |
| Importação | Existe dependência circular entre módulos, mas o acesso a `resolver.horas` ocorre dentro da função. Falha na subida ou recarga [nao verificado]. `app/chamados/services/resolver.py:20`, `app/chamados/services/resolver_caso.py:30,210` |
| Consultas | A lista viva carrega o chamado completo e a lavrada inclui `subcategoria` no `.only()`. Meu Dia usa essas mesmas fontes. Aumento de consultas não identificado por leitura. Medição e Folha [nao verificado]. `app/chamados/services/resolver.py:66-71`, `app/chamados/services/resolver_lavrado.py:68-70`, `app/core/views_gestao_campo.py:78-108` |
| Gravação | A lavra continua guardando as referências e a frase calculada conforme a origem. `app/chamados/services/resolver_caso.py:197-223`, `app/chamados/services/lista_resolver_lavrada.py:173-177` |

## Fila

1. O trecho literal `default do relogio` pertence ao crivo de 00:00 e 07:00. A hora exibida vem da resposta vigente. A frase atende ao aval literal, embora o comentário do juiz caracterize o relógio intocado como ausência de resposta. `app/chamados/services/materializacao.py:711-734`, `app/chamados/services/apresentacao_resposta.py:40-41`, `app/chamados/services/resolver_caso.py:60-62`.
2. O teste de preservação do texto usa assunto e título idênticos, permitindo que uma cura que troque indevidamente um pelo outro passe. `app/chamados/tests/test_resolver_texto_em_portugues.py:21-22,42-43`.

## Teto e testes [nao verificado]

**60/60 de produto** pelo diff fornecido, com 51 adições e 9 exclusões. **90/90 de teste** conferidas no arquivo. Comparação independente contra a base [nao verificado]. [nao verificado]

O teste de estados injeta detalhes simplificados e desliga a classificação de implausibilidade. Assim, aceita os quatro bloqueios acima, inclusive a perda da data e do significado dos horários. `app/chamados/tests/test_resolver_texto_em_portugues.py:66-90`.

Banco, logs, execução dos testes e ocorrência desses defeitos em produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_8912 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
