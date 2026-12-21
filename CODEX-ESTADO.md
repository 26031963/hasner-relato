# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 00:47** · publicado em **21/12/2026 00:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 00:47 · sessao be4e10eadbb0 · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: RED F6 → espera_163 → F6 com motivo persistido idêntico | onde: app/chamados/services/validacao.py:1330

A dz15 cura os 16 cenários novos, mas permanece uma variante do B1 em que a causa vigente muda sem alterar o texto persistido. `test_validar_diz_o_desfecho.py:624-698`, `validacao.py:1330`, `x_6_volta.txt:1`.

## 0. Contrato dos retornos

**Sem bloqueio.**

- Os retornos antecipados sem `motivos_no_ato` trazem erros vazios. Os retornos com irmãs nominais passam pela construção da foto. `validacao.py:762-830,887-905,916-1004`.
- A foto e a separação dos erros usam o mesmo `dono_do_erro`. A principal também entra explicitamente em `donos`, cobrindo o erro nominal sintetizado por `erros_da_pergunta`. `validacao.py:125-163,900-905`.
- O contrato anterior da casca poderia produzir `KeyError` se entregasse uma irmã nominal sem a foto. Nenhum produtor desse retorno foi encontrado nas portas reais examinadas. `validacao.py:1254-1257,1270-1286`.

| Porta | Consumo |
|---|---|
| Inline e lote | Recolhem a foto e fazem a releitura. `views_cobrar.py:230-240`, `validacao.py:1444-1462` |
| Detalhe e fio | Recebem a mensagem formatada pela ação. `views.py:534`, `fio.py:891`, `acoes_disputa.py:34-38` |
| Copiloto e chat | Consomem o resultado agregado. `_copiloto.html:249-261`, `views_ia.py:181-209` |

## 1. Trava e posição da foto

**Sem bloqueio demonstrado.**

As duas portas agregadoras mantêm a trava do colaborador durante a chamada inteira de `acao_validar_pergunta`, incluindo a foto. `views_cobrar.py:219-230`, `validacao.py:1427-1444`.

A foto sucede a devolução da validação, o laço da disputa e sua cauda de fechamento. Os escritores síncronos de recusa do materializador executam antes dela. `validacao.py:875-905`, `materializacao.py:1565-1566,1935-1937,2292,2521-2533`.

Após a foto, a validação relê carimbos, registra auditoria e compõe o retorno. `validacao.py:908-1004`, `core/auditoria.py:8-22`.

Existem callbacks posteriores ao commit, mas um escritor de motivo alcançado por eles que produza recibo incorreto está [nao verificado]. `chamados/signals.py:252-265,398-403`.

## 2. B1 residual — igualdade textual sem identidade da tentativa

**BLOQUEIA 1.**

A comparação da linha 1330 identifica mudanças no conteúdo da coluna. Uma nova recusa pelo mesmo texto é indistinguível da ausência de alteração. O próprio escritor canônico omite a gravação quando o motivo coincide. `validacao.py:1330`, `materializacao.py:1931-1937`.

### Contraexemplo pelas portas de produção

Considere C, irmã anteriormente validada, sem materialização, integrante das 163, cuja hora declarada diverge do marco. É o estado exercitado pelo RED novo. `test_validar_diz_o_desfecho.py:636-648`.

1. **Competência aprovada, sem entrega K6.** Uma tentativa anterior de materializar C devolve F6 e grava o motivo M de competência aprovada. F6 precede a espera das 163. `materializacao.py:1042-1047,1682-1698,1736-1738,2292`, `registro_batida.py:206-210`.
2. O DP reabre a competência pela porta real. O escritor altera os campos de aprovação do mensal. `ponto/views.py:1457-1480`, `ponto/services/fechamento.py:1681-1687`.
3. O administrador valida A. C agora cai na espera das 163, conserva M e fornece o erro de espera. A foto guarda M. `materializacao.py:2195-2202`, `validacao.py:889-905`.
4. Entre os itens, o DP aprova novamente o mensal elegível. Outro administrador valida B pelo detalhe. O laço tenta C novamente e devolve F6, com o mesmo texto M, pois competência, instante e situação de aprovação coincidem. `_carimbar_recusa` considera o motivo idêntico. `ponto/views.py:1530-1538`, `ponto/janelas.py:101-105`, `views.py:534`, `materializacao.py:1931-1937,2503-2524`.
5. Na releitura do clique original, C continua sem materialização. Como `perg.recusa_motivo == motivo_no_ato`, o recibo apresenta a espera das 163, embora a tentativa posterior tenha sido recusada por F6. `juizes.py:1698-1702`, `validacao.py:1317-1333`.

A janela entre itens existe nas duas portas. O RED anterior já emprega o mecanismo de outro administrador validar B antes da releitura final. `views_cobrar.py:230-240`, `validacao.py:1444-1462`, `test_validar_diz_o_desfecho.py:588-613`.

**O contraexemplo é demonstrável pelo código dos escritores reais.** A ocorrência efetiva em produção e sua execução como teste estão [nao verificado]. [nao verificado]

O RED anterior de `COMPETENCIA_APROVADA` permanece correto porque nele o motivo muda de conteúdo. `test_validar_diz_o_desfecho.py:597-622`, `validacao.py:1330`, `x_6_volta.txt:1`.

## 3. REDs novos e mutantes

| Verificação | Parecer |
|---|---|
| Duas portas, dois vetos, quatro motivos | 16 combinações. `test_validar_diz_o_desfecho.py:628-632` |
| K6 | Exportação criada e guarda real exercitada. `test_validar_diz_o_desfecho.py:650-667`, `materializacao.py:2150-2154` |
| Espera das 163 | Pertencimento injetado, derivação e veto reais. `test_validar_diz_o_desfecho.py:650-667`, `materializacao.py:819-827,2198-2202` |
| Preservação do registro e espelho | Asserções explícitas de validação, materialização, motivo e batidas. `test_validar_diz_o_desfecho.py:669-674` |

Os motivos anteriores são injetados diretamente. Representam as categorias de dados pretendidas, embora as duas sentinelas curtas de paridade e data sejam simplificações dos textos dos produtores. `test_validar_diz_o_desfecho.py:628,640`, `materializacao.py:1627-1632,2172-2178`.

A linha **676** verifica o PK da irmã. A causa nominal é exigida na linha **680**. O placar comprova 16 falhas na dz12, mas o traceback individual está [nao verificado]. `test_validar_diz_o_desfecho.py:675-680`, `x_5_placar.txt:2`.

O mutante `o38_causa_veto_sem_carimbo` deve morrer na linha 680, pois restaura precisamente a seleção do motivo anterior. Sua morte individual executada está [nao verificado]. `e4c_f5_voltaD_mutantes.py:59-61`.

O novo `else` abrange exclusivamente `espera_163`. O laço contém exatamente os dois vetos esperados. `test_validar_diz_o_desfecho.py:630,684-687`.

## 4. Exposição de texto

**FILA nova 1 — ampliação do texto bruto.**

Para K6 e espera com motivo anterior contendo identificação do administrador, a cura elimina essa identificação do aviso. Se o motivo persistido mudar posteriormente, ele continua sujeito ao comportamento anterior do catálogo. `validacao.py:1133-1134,1330`, `test_validar_diz_o_desfecho.py:689-694`, `catalogo/recusa.py:96-107`.

Há, porém, uma ampliação do conteúdo apresentado quando se escolhe o erro bruto. O escritor limita `recusa_motivo` a 240 caracteres, enquanto o agregador novo pode devolver o erro integral. `materializacao.py:1908`, `validacao.py:1330`.

Contraexemplo concreto de entrada aceita pela produção. Uma resposta `data_hora` com prefixo válido no formato, data impossível e texto adicional maior que 240 caracteres passa pelo crivo da resposta. O parser recusa e inclui a resposta integral no erro. O catálogo preserva esse texto desconhecido, agora alcançando também o recibo agregado e o chat. `views.py:1296-1315`, `disputa_emissao.py:1623-1625`, `materializacao.py:1784-1798`, `catalogo/recusa.py:107`, `views_ia.py:206-209`.

Ampliação de público autorizado ou exposição efetiva de identificação pessoal em produção [nao verificado].

## 5. Classes de regressão

| Classe | Parecer |
|---|---|
| Segundo juiz de materialização | Nenhum acrescentado pelo delta. A comparação textual defeituosa está no B1 acima. `validacao.py:1317-1333` |
| Campo com dois significados | A tupla nominal fica no acumulador interno. O retorno público `irmas` continua sendo lista de erros. `validacao.py:948-1004,1270-1286,1326-1333` |
| Relógio fora da borda | Nenhuma nova leitura de relógio na foto. `validacao.py:896-905` |
| Competência exportada | O delta acrescenta leitura da pergunta. O veto K6 permanece no escritor, antes da materialização. `validacao.py:904`, `materializacao.py:2150-2154` |
| Consulta adicional | **FILA nova 2.** Uma consulta agrupada por tentativa com erros, dentro do laço de itens. `validacao.py:896-905,1407-1448` |

Um lote com dez tentativas que produzam erros pode acrescentar dez consultas, independentemente de quantas irmãs cada tentativa alcance. O custo medido está [nao verificado]. `validacao.py:896-905,1407-1448`.

## 6. Dz15 — foto, dublês e M1

- **A.** A hipótese de `get` por dono corresponde à dz14. Na cópia dz15 há `dict.fromkeys(donos)` seguido de uma consulta `filter().values_list()`. O dono ausente conserva a chave com `None`, evitando o `DoesNotExist` daquela implementação. `validacao.py:900-905`, `x_9_volta_dz14.txt:1-4`.
- **B.** O `None` permite recolher a irmã nominal. Para um dono inexistente na releitura final, não há pergunta iterada que possa fabricar uma causa. `validacao.py:1275,1317-1333`.
- **C.** Os dublês reproduzem adequadamente essa operação específica. Aceitam `pk__in` com conjunto e devolvem pares. A ordem é irrelevante para `dict.update`. A semântica geral do ORM, inclusive combinações inválidas de `flat`, permanece além da cobertura desses dublês. `test_cef_c1_sem_banco.py:80-96`, `test_saida_noturna_c45_sem_banco.py:32-55,88-92`, `test_resolver_f1a.py:33-56`, `test_resolver_passa_na_frente.py:77`.
- **D.** Nenhum ramo exclusivo de teste foi acrescentado à produção para essa consulta. `validacao.py:896-905`. [nao verificado]
- **E.** M1 morreu efetivamente. O teste 01 exige a chave `999999: None`, ausente quando se substitui `dict.fromkeys(donos)` por `{}`. `test_validar_diz_o_seu.py:61`, `x_5_placar.txt:3`. [nao verificado]

O número máximo real de donos por tentativa está [nao verificado]. O seletor pode alcançar todas as irmãs validadas e ainda não materializadas da disputa. `materializacao.py:2405-2413`.

## 7. Placar e decisão

| Prova fornecida | Resultado |
|---|---|
| Controle | 550 verdes. `x_5_placar.txt:1` |
| RED dz12 | 16 falhas e 1 erro. `x_5_placar.txt:2` |
| M1 | 1 falha. `x_5_placar.txt:3` |
| Volta dz15 | 21.020 testes, zero vermelhos, Ruff zero. `x_6_volta.txt:1` | [nao verificado]

Fila total de cinco, considerando as duas ressalvas novas e as três herdadas do laudo dz12 — procedência da batida substituída, envelope vazio do Copiloto e fatia 2. `validacao.py:1351-1357`, `views_cobrar.py:301-303`, `app/docs/BACKLOG.md:1499`.

**O pouso permanece bloqueado pelo B1 na sequência F6 → espera_163 → F6.** O próximo RED deve comprovar a causa vigente nas duas portas quando a tentativa posterior conserva exatamente o motivo persistido anterior. `validacao.py:1330`. [nao verificado]

Hash confirmado independentemente, execução independente dos testes e dados efetivos de produção [nao verificado]. [nao verificado]

## 21/12 00:44 · sessao 90233d988e80 · ORDEM-VIVA-1912-1012 · leitura · origem=Code

RESUMO: diverge | proximo: corrigir as duas travas mortas comprovadas e conferir os produtores da jp4 | onde: app/docs/RELATO.md:1536,2150,643

## 1. Conferência de disponibilidade — 21/12 00:42

- Último HEAD registrado: `f5b2f93bd`, em 20/12, com colheitas até 21:34. `app/docs/HANDOFF-SESSAO.md:5`.
- `bin/trava_teste.sh --quem`, às 00:41:23, retornou `volta-sozinha:1659797`, da BO-ROTULO-FILA-DO-VERIF-RF2, desde 00:04:06. O PID não apareceu no `ps` da cópia às 00:42:48. Ocupação efetiva da VM [nao verificado]. Leitor: `bin/trava_teste.sh:28`.
- A cópia não contém `logs/` nem metadados Git. Existência atual dos arquivos `.rc`, processos de produção, jobs das pistas e vagas de construtor [nao verificado].

A precedência vigente dá a primeira vaga andável à cadeia SELOS-LENTOS → ESMERIL e à PISTA-PESO. A referência atual é `app/docs/CORTES.md:838`.

## 2. Conferência por obra

### PUBLICADOR-NUMA-PASSADA — TRAVA MORTA [nao verificado]

**Prova.** A `inteira_cj2/r.rc` saiu às 10:42 de 20/12 com rc=9, cancelada antes de rodar e superada pela cj4. A cj4 virou cj5 às 14:36. O pouso_in1 também foi superado às 19:29 pela in2. `app/docs/RELATO.md:1534-1539,1713-1714,797`.

**Espera verdadeira.** O pouso da SEM-TRANSBORDO-VM da PISTA-PESO. A st2 `48e1643e6`, sobre `2327d979d`, caiu por infraestrutura às 02:49, rc=71, e seus verificadores e inteira ficaram sem abrir. A cura prévia segue pelo pouso_in2, cuja inteira verde foi colhida às 20:35. A situação posterior da host_in2 [nao verificado]. `app/docs/RELATO.md:1115,1200-1202,814,920,2073`.

**PROXIMO pronto:**

> - 21/12 00:42: p6 espera SEM-TRANSBORDO-VM no ar; cj2 superada, ultimo comboio registrado in2 -- travada por: pouso da PISTA-PESO [nao verificado]

**Passo andável.** A p6 deve recompor a p2 `b47b63aad` sobre a main após o pouso da PISTA-PESO e repetir volta, verificador e inteira. Reusar a cadeia p5 como molde, com `bin/suite.sh --volta`. Existência do lançador específico [nao verificado]. A PISTA-PESO tem precedência para a própria retomada. `app/docs/RELATO.md:107,920-922,2073`, `bin/suite.sh:27`, `app/docs/CORTES.md:838`.

**RELATO pronto:**

> - 21/12 00:42 PUBLICADOR-NUMA-PASSADA: TRAVA MORTA, inteira_cj2 rc=9 (20/12 10:42); espera o pouso da PISTA-PESO, cuja cura depende do comboio in2; p6 depois desse pouso. [nao verificado]

### CUSTO-DE-COORDENACAO-TURNOS-1012-0235 — ESPERA VIVA

**Prova.** O instrumento pousou em `77853afbf` em 17/12 às 12:30. Em 18/12 às 17:06 havia zero ocorrências de processo de fundo vivo na trilha e nos 885 agentes examinados. O corte exige o primeiro efeito real. `app/docs/RELATO.md:11757,13538`, `app/docs/CORTES.md:803`.

O produtor do evento permanece previsto em `medir_b1`, que devolve `disparo=False` quando encontra um filho vivo e registra o motivo no estado do agente. `bin/disjuntor.py:690-720`. Ocorrências posteriores a 18/12 17:06 [nao verificado].

**Passo andável.** Conferir a trilha do disjuntor e o estado dos agentes. Encontrado o efeito, registrar arquivo e hora e encerrar. A espera atual é válida. Nenhuma etapa de construção decorre desse corte. `app/docs/BACKLOG.md:2989`, `app/docs/CORTES.md:803`.

**RELATO pronto:**

> - 21/12 00:42 CUSTO-DE-COORDENACAO-TURNOS-1012-0235: ESPERA VIVA pelo primeiro efeito real do item 2; ultimo censo 18/12 17:06, 0 em 885 agentes; efeito posterior [nao verificado].

### VAO-DA-JORNADA-JUIZ — ESPERA VIVA

**Prova.** Existe PROXIMO no anexo x_4, que registra a obra estacionada até 20/20. O RELATO também registra a criação do arquivo às 22:50. O último placar disponível continua 19/20. `x_4_proximo_VAO-DA-JORNADA-JUIZ.md:1-5`, `app/docs/RELATO.md:10144`, `app/docs/HANDOFF-SESSAO.md:34`.

O antigo impedimento pelo pouso da DIA caiu em 05/12 às 18:24, mas o corte TRES-NUM estabeleceu a vez da ESMERIL-V2 após 20/20. `app/docs/RELATO.md:2035`, `app/docs/PROMPTS.md:3545`, `app/docs/BACKLOG.md:2416`.

**Passo andável.** Construtor Codex após 20/20, reutilizando o DOSSIE colhido às 22:28, com um sítio e zero perguntas de lei. Base histórica `aa0fc4cf2`; base de execução será a main disponível na ocasião. O `!` do motor acompanha o sítio :2691. `app/docs/RELATO.md:9576,9580,5296`. Lançador específico [nao verificado].

**RELATO pronto:**

> - 21/12 00:42 VAO-DA-JORNADA-JUIZ: ESPERA VIVA, PROXIMO existente; fatia da ESMERIL-V2 sem vez antes do 20/20, ultimo placar 19/20; DOSSIE pronto.

### PIRAMIDE-DOS-JUIZES — ESPERA VIVA documental

**Prova.** A jp4 `a032ea33c`, sobre `72b4c4691`, foi despachada em 20/12 às 16:49 para volta na pista e três verificadores Codex. `app/docs/RELATO.md:643`, `x_5_proximo_PIRAMIDE-DOS-JUIZES.md:1`.

RCs, jobs e produtores atuais dos três verificadores [nao verificado]. A existência do despacho permite reconhecer a espera registrada, mas seu veredito operacional atual permanece [nao verificado].

**Passo andável condicionado à colheita.**

- Se os três verificadores estiverem verdes, bateria de host, inteira, opus final com APROVA-DIFF e pouso próprio. [nao verificado]
- Se a volta tiver sido interrompida e os produtores desapareceram, retomar a cadeia jp4 sobre a árvore `a032ea33c`, conferindo a recomposição necessária.

Fonte: `x_5_proximo_PIRAMIDE-DOS-JUIZES.md:1`, `app/docs/RELATO.md:643`. Os lançadores específicos [nao verificado]. Cabe na vaga compatível após a precedência de `app/docs/CORTES.md:838`.

A P1 foi respondida pela opção B em 19/12 às 19:45. P1 e P2 estão fechadas. `app/docs/RELATO.md:54`, `app/docs/BACKLOG.md:2406`. L-117 manda a fila seguir, `app/docs/LEIS.md:140`.

**RELATO pronto:**

> - 21/12 00:42 PIRAMIDE-DOS-JUIZES: ultimo despacho jp4 a032ea33c, 20/12 16:49; produtores e rcs atuais [nao verificado]; conferir volta e tres verificadores para retomar a P3; P1 respondida.

### CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA — TRAVA MORTA

**Prova.** O opus final da tf1 `568e1ba29` terminou às 18:19 com REPROVADO DESENHO. A tf2 `291417fb5`, árvore `6768d4ee`, foi entregue às 18:49 e também reprovada por desenho às 18:57. `app/docs/RELATO.md:2031,2144,2150`.

**Espera verdadeira.** Resposta à lei da tf2, às 18:56, sobre a validade temporal do pouso para `cabecas()`, incluindo obras reabertas. `app/docs/RELATO.md:597`.

**PROXIMO pronto:**

> - 21/12 00:42: tf1 superada pela tf2 291417fb5, opus final REPROVADO DESENHO -- travada por: lei: CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA tf2 (RELATO.md:597)

**Passo andável.** Após a resposta, retomar a mesma cópia em `291417fb5`, com construtor opus para a parte pétrea, RED, mutantes e novo opus final. `app/docs/RELATO.md:2033,2144,2150`. A obra já tem destino no runner da ESMERIL, registrado em `app/docs/BACKLOG.md:2645,2997`. Sua admissão depende da vez da obra dona.

**RELATO pronto:**

> - 21/12 00:42 CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA: TRAVA MORTA, opus tf1 encerrado 18:19 e tf2 REPROVADO DESENHO 18:57; espera a lei tf2 do RELATO:597.

## 3. B3-SOLTA-INSTAVEL

**FEITA**, comprovada documentalmente. A bateria da volta_cl1 fechou em 19/12 às 23:39, com 142 selos verdes e o selo B3 dentro do teto. A volta saiu rc=0 em 20/12 às 01:17. O efeito foi registrado às 01:28. `app/docs/RELATO.md:1116,1124`.

O ESTADO já começa por `**FECHADA** 20/12 01:28`, conforme o vocabulário do hook. `app/docs/BACKLOG.md:1198`, `bin/hook_stop_fila1.py:66,175-177`.

**Texto exato para BACKLOG.md:9**, retirando exclusivamente B3-SOLTA-INSTAVEL:

```html
<!-- RAIAS ORDEM-VIVA-1912-1012: INSTRUMENTO=SELOS-LENTOS-CENSO-300,ESMERIL-DA-FABRICA,PISTA-PESO,PUBLICADOR-NUMA-PASSADA,CUSTO-DE-COORDENACAO-TURNOS-1012-0235,PIRAMIDE-DOS-JUIZES,LIMPEZA-3-ORIGEM-1212-2010,REGISTRO-LIMPO;PRODUTO=DIA-DA-BATIDA-JUIZ-UNICO,COMPETENCIA-PAGA-UM-JUIZ,VAO-DA-JORNADA-JUIZ,EC141-JORNADA-42H-1012-1110;PAREI=ESMERIL-V2,O243 --> [nao verificado]
```

## 4. TRAVA-VENCIDA-0512-1306

A dona está em `app/docs/BACKLOG.md:2468`. O aval literal está em `app/docs/PROMPTS.md:3537`. As fatias existentes estão em:

- `app/docs/BACKLOG.md:1529-1530` — TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO e TRAVA-VENCIDA-FONTE.
- `app/docs/BACKLOG.md:1540` — E4B-PROXIMO-ARMADA-VELHA.
- `app/docs/BACKLOG.md:2963` — VIGIA-OCIOSA-LE-SO-A-1A-LINHA.

**Texto pronto para anexar à prova da família:**

> 21/12 00:42 — Casos ORDEM-VIVA-TRAVA-MORTA-2112-0045: PUBLICADOR retido por rc=9 de comboio superado (RELATO:1536,797); a propria CUSTO-OBRA-PRONTA-ACORDA conserva opus final tf1 em voo depois das reprovacoes tf1 e tf2 (RELATO:2031,2150). B3 FECHADA com efeito medido continua em RAIAS (BACKLOG:9,1198). Controles: CUSTO-TURNOS espera evento real (RELATO:13538); VAO espera 20/20 (HANDOFF-SESSAO:34); PIRAMIDE jp4 tem despacho registrado, produtores atuais [nao verificado] (RELATO:643). Anexar às fatias existentes da TRAVA-VENCIDA, destino runner da ESMERIL. [nao verificado]

## 5. Divergências do aval

| Premissa | Conferência |
|---|---|
| B3 feita e ainda na ORDEM VIVA | Confere. `BACKLOG.md:9,1198` |
| PUBLICADOR espera comboio desfeito | Confere. A sequência chegou à in2. `RELATO.md:1536,1714,797` | [nao verificado]
| CUSTO-TURNOS espera evento | Confere. `RELATO.md:13538` |
| VAO sem PROXIMO | Diverge. `x_4_proximo_VAO-DA-JORNADA-JUIZ.md:1-5`, `RELATO.md:10144` |
| PIRAMIDE com lei P1 aberta | Diverge. Respondida em 19/12 19:45. `RELATO.md:54` |
| Três verificadores jp4 ainda vivos | [nao verificado]. Último despacho em `RELATO.md:643`. |
| EC141 espera sua lei e COMPETENCIA | Lei registrada em `RELATO.md:431`, INTERVALO encerrada em `CORTES.md:920`. Exclusividade dessas duas esperas [nao verificado]. |
| Opus final da ACORDA em voo | Diverge. Tf2 reprovada às 18:57, com lei pendente. `RELATO.md:597,2150` |
| Vagas atualmente ociosas | [nao verificado]. |

**Conclusão:** duas travas mortas comprovadas, duas esperas válidas e uma espera com situação operacional pendente de verificação. Nenhum despacho imediato de construção ficou comprovado pelo material disponível. `RELATO.md:1536,2150,13538,643`, `HANDOFF-SESSAO.md:34`.

Conferência devolvida ao chat conforme o aval. Nenhum arquivo foi criado, editado ou apagado.

## 21/12 00:41 · sessao 885991105b9d · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: devolver ao chat a incompatibilidade entre K1, B4 e a reducao sem travas | onde: wt-m9/app/folha/services/competencia_paga.py:108

## 1. Partição

A redução é viável como direção de escopo, mas há dois impedimentos para despachar o construtor pelo texto literal de x_1.

- O cadastro de pagamento externo, indispensável à LU2-06, adquire Empresa.
- A complementação incremental da pauta corrente, mantida juntamente com B4, pode introduzir duplicação concorrente ao perder a serialização da m9.

`app/docs/CORTES.md:652`; `wt-m9/app/folha/services/competencia_paga.py:108,130`; `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105-203`

### Base comprovada

Na worktree indicada, `git rev-parse main HEAD` e `git merge-base main HEAD` retornaram:

```text
main       86c488ede858d030cc148b9647df3583a342b990
HEAD m9    f309e69d14c3995d5860419b4f8980311a88d729
merge-base e3b107e69bf13fb63ffcf5fb36df95c6291a3f70
```

O HEAD da m9 coincide com `app/docs/RELATO.md:812`.

Adoto `wt-m9/` como prefixo da worktree indicada. Os demais caminhos correspondem à cópia do vivo fornecida.

**Base do construtor deve ser main.** O diff `main...HEAD` delimita 67 arquivos da obra. A comparação direta `main HEAD` alcança 215 arquivos, incluindo alterações posteriores de outras obras. Há inclusive diferença na assinatura de `_carga_do_cadastro`, que no vivo exige `agora`. `app/escala/services/cadastro_realidade.py:186-203,573`; `wt-m9/app/escala/services/cadastro_realidade.py:587`.

### 1.1. Consumidores que ficam

A tabela indica os trechos aproveitáveis, preservando as fronteiras transacionais do vivo.

| Arquivo | Vivo | m9 | Fica |
|---|---:|---:|---|
| `app/chamados/services/cobranca_folha.py` | 39-70 | 39-70 | K10, cache e fonte do pagamento. |
| `app/ponto/services/he_pendente_lavrado.py` | 330-350 | 330-350 | Seleção das competências a lavrar. |
| `app/ponto/services/gestao_he.py` | 459-520 | 459-520 | Leitura de pagamento no resumo da HE. |
| `app/ponto/services/ponta_pequena.py` | 39-64 | 39-65 | Predicado K10 e motivo da recusa. |
| `app/folha/export.py` | 715-740 | 715-740 | K9 passa a compor K10 com holerite individual. |
| `app/ponto/management/commands/gerar_celulas.py` | 135-213 | 135-217 | Enumeração das competências fechadas, incluindo marca ativa, e fonte da lavra. |
| `app/escala/services/cadastro_realidade.py` | 501-640 | 501-661,1120-1121 | C11, conferência cadastral de leitura, janela paga e destino do beco. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py` | 72-99 | 72-105 | Substituição K6 → K10 sob as travas já existentes no vivo. |
| `app/folha/views.py` | 155-158 | 155-159 | Releitura de Empresa após aquisição preexistente, sem mudar sua ordem. |
| `app/templates/relatorios/index.html` | 127-131 | 128-132 | Texto e apresentação das competências pagas. |

Ficam também as adaptações instrumentais de leitura que sustentam K6/K10 em uma leitura coerente do acervo. `app/folha/models.py:203-225`; `wt-m9/app/folha/models.py:234-265`; `wt-m9/app/folha/export.py:699-701`; `wt-m9/app/folha/haiku_export.py:69`; `wt-m9/app/folha/services/vigia_txt.py:215,300`; `wt-m9/app/folha/management/commands/regerar_txt_dominio.py:75-76`; `wt-m9/app/chamados/services/tarefa_do_dia.py:619`.

O selo de motivo da lavra s1/s2 é separável da aquisição de Empresa. `wt-m9/app/ponto/portas/celula.py:140,175,714,924,1363`; `wt-m9/app/ponto/portas/regen_exportada.py:95-102`; `wt-m9/app/ponto/management/commands/aplicar_col900.py:144-150`; `wt-m9/app/colaboradores/management/commands/corrigir_escala_retroativa.py:62-64`.

### 1.2. Aquisições e mudanças de ordem que saem

| Parte | Vivo | m9 |
|---|---|---|
| Regeneração autônoma e composta | `app/ponto/portas/celula.py:248-279` | `wt-m9/app/ponto/portas/celula.py:251-293` |
| Edição | `app/ponto/portas/celula.py:698-721` | `wt-m9/app/ponto/portas/celula.py:711-738` |
| Reversão | `app/ponto/portas/celula.py:1335-1355` | `wt-m9/app/ponto/portas/celula.py:1360-1391` |
| Recusa de ponta pequena, ampliação da trava e exigência E → C | `app/ponto/portas/he.py:151-167,371-397` | `wt-m9/app/ponto/portas/he.py:369-410` |
| Segundo atomic do outbox, que sustenta a nova exigência acima | `app/chamados/reconciliador.py:1712-1722` | `wt-m9/app/chamados/reconciliador.py:1714-1734` |
| Antecipação das Empresas no fechamento em lote | `app/ponto/services/fechamento.py:770-791,1109-1136` | `wt-m9/app/ponto/services/fechamento.py:747-763,1135-1142` |
| Pauta, aquisição E → C e releitura sob trava | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:92-133` | `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-132` |
| Reata do beco, aquisição e reconfirmação sob trava | `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-119` | `wt-m9/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:103-137` |
| Publicador | `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147` |

Nas portas da célula, fica a pergunta a K9 nos pontos do vivo. Na HE, fica a troca do predicado por K10, preservada a trava original da guarda e o `LOCK TABLE` do TXT. `app/ponto/portas/celula.py:248-279,698-721,1335-1355`; `app/ponto/portas/he.py:371-397`.

O conjunto destinado à ORDEM-CADASTRO-CELULA inclui todas as entradas abaixo, mesmo quando sua correção ainda não foi construída na m9.

| Entrada | Prova no vivo |
|---|---|
| B1: salvar calendário | `app/escala/folgas.py:667-688` |
| Trocar calendário do vínculo | `app/colaboradores/services/vinculo.py:478-493` |
| Fechar e reabrir vigência | `app/colaboradores/services/vinculo.py:668-692,757-780` |
| Restaurar snapshot | `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | `app/escala/services/cadastro_tipo.py:334-388` |
| Declarar folga | `app/ponto/services/declarar_dia.py:179-211` |
| Desfazer ajuste ESCALA-AUTO | `app/escala/services/escala_auto_executor.py:118-153` |
| Suplemento futuro do executor de vínculo | `app/colaboradores/services/vinculo.py:244-277,355-366` |
| Signals de vigência e âncora | `app/escala/signals.py:19-134` |
| Trocar e permutar plantões | `app/ponto/portas/celula.py:872-907,1160-1237` |
| Aplicação de calendário em lote | `app/escala/views.py:625-655` |
| Correção retroativa de escala | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` |
| Reparentar folgas, comando e signal | `app/escala/folgas.py:562-575`; `app/escala/signals.py:184-206`; `app/escala/management/commands/reparentar_folgas.py:22-34` |
| Cron `gerar_celulas` | `app/config/crons.py:467`; `app/ponto/management/commands/gerar_celulas.py:321-352` |
| Cron `lavrar_foto_folgas` | `app/config/crons.py:466`; `app/escala/management/commands/lavrar_foto_folgas.py:163-171`; `app/escala/folgas.py:171-177,231-234,308-314` |
| B2: transferência | `app/colaboradores/services/colaborador.py:84-91,152-161` |
| B3: publicador | `app/holerite/management/commands/processar_lote_holerite.py:124-147` |
| B5: abandono e filiação relida | `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |
| Feriado do posto | `app/colaboradores/services/feriado_do_posto.py:364-372`; `app/colaboradores/services/vinculo.py:928-952` |
| Município do posto | `app/colaboradores/services/estrutura.py:66-79`; `app/colaboradores/services/vinculo.py:989-998` |
| Feriado por signal | `app/core/signals.py:28-43`; `app/ponto/services/cadastro_futuro.py:52-66` |

Os três últimos caminhos também estão registrados expressamente em `app/docs/RELATO.md:2,879`.

### 1.3. Dependências e regressões

**Primeiro impedimento — K1.** A marca externa depende do modelo, migração e escritores novos. As portas `marcar` e `desfazer` tomam Empresa. A carga histórica também toma Empresa antes da leitura. O contrato de K10 exige a própria trava para quem decide escrita pela resposta do juiz.

- `wt-m9/app/folha/models.py:77-105`
- `wt-m9/app/folha/migrations/0014_competenciapagaforadosistema.py:59-97`
- `wt-m9/app/folha/services/competencia_paga.py:37-46,101-144`
- `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:88,115`
- `wt-m9/app/folha/admin.py:48-56`

O vivo ainda carece da marca. Portanto, manter esses escritores requer esclarecer o alcance de «qualquer aquisição de Empresa» em x_1. Retirá-los impede cumprir a tela com trilha e desfazimento do corte LU2-06. `app/folha/admin.py:1-2`; `app/docs/CORTES.md:652`.

**Segundo impedimento — pauta corrente.** Há um contraexemplo de regressão independente de B1.

1. Existe uma cabeça corrente já escrita.
2. Duas execuções encontram o mesmo novo `col<ID>` e dia sem cobertura.
3. Ambas leem as mesmas filhas existentes.
4. Sem a serialização da m9, ambas podem criar a filha.

A m9 permite complemento em cabeça existente. O vivo encerra a rodada nessa condição. O escritor cria diretamente e o modelo carece de unicidade dessa identidade. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`; `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-145`; `app/pautas/services.py:203-212`; `app/pautas/models.py:111-132`.

Assim, a premissa de x_1 de conservar a corrida do vivo ainda falha para a complementação incremental. Incidência em produção [nao verificado].

Há dependência adicional entre o outbox e a exigência de Empresa na recusa da HE. Retirar o primeiro e conservar a segunda pode provocar `EntregaNaoTravada`. Ambos precisam sair em conjunto, conservando o caminho do vivo. `wt-m9/app/chamados/reconciliador.py:1724-1734`; `wt-m9/app/ponto/portas/he.py:374-399`.

**Compila e passa isoladamente?** [nao verificado]. A suíte verde de 21.021 testes refere-se à m9 completa. Há REDs que exigem precisamente as travas retiradas. `app/docs/RELATO.md:823,829`; `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:186-222,278-326,1075-1236`.

O sentinela E2 deve retornar à expectativa do vivo de um callback e teto de quatro consultas, pois o segundo callback da m9 representa a aquisição adicional retirada. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-340`; `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`.

## 2. B4

Mudança proposta em `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`:

- Remover `nomes_unicos`, a consulta `Count('pk')` e a união `cobertos[nome]`.
- Aceitar cobertura somente de item com identificador explícito `col<ID> - nome`.
- Ignorar a legada sem ID no cálculo da cobertura identificada. Remover também o fallback `chave = pessoa`, pois um texto legado pode coincidir com a chave de um ID.
- Preservar a cabeça e as filhas históricas. Encaminhar os itens sem titular demonstrável ao DP.

No teste `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691`, substituir a expectativa de reconhecimento pelo nome. A nova filha identificada deve conter 25/10 e 26/10, a segunda rodada deve ser idempotente e a fotografia da filha legada deve permanecer igual. Acrescentar os casos de nome reutilizado, renomeação e homônimo descritos no B4 de x_3.

É alteração de código e teste. A consulta ao DP é leitura. A eventual criação posterior de filha identificada acontece pela porta já existente. A segurança concorrente desse complemento continua sendo o impedimento do item 1.3. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

## 3. Saldo F1

**É consumidor. Fica.**

O comando consulta os marcos antes de realizar o backfill. Sua documentação já explicita a publicação concorrente sem serialização. O atomic do recálculo existe na porta chamada pelo comando. `app/ponto/management/commands/materializar_turnos.py:3-5,24-48`; `wt-m9/app/ponto/management/commands/materializar_turnos.py:37-48`; `app/ponto/nucleo.py:40-70`.

O marco `paga` continua representando holerite publicado. Uma marca externa ativa sem TXT ou holerite passa pela guarda atual. `app/ponto/services/fechamento.py:1880-1907`; `wt-m9/app/ponto/services/fechamento.py:1897-1924`.

Cabe consultar K10 adicionalmente, preservando as recusas existentes. RED: marca externa ativa, sem TXT e sem holerite, recusa antes do backfill. Mutante: retirar a pergunta a K10. O comando permanece avulso sob ordem. `app/config/crons.py:1514`.

## 4. Portão LU2-06

### Telas e leitores

Para a competência 10/2026 das empresas 2, 3 e 4, o comportamento esperado após uma fatia reduzida válida seria:

| Tela ou caminho | Vivo | m9 e comportamento pretendido |
|---|---|---|
| Cadastro Django | `app/folha/admin.py:1-2` | Marcar/desfazer pela tela, com motivo e trilha. `wt-m9/app/folha/admin.py:12-56` |
| Central de chamados e card de HE dos relatórios | K6 em `app/ponto/services/gestao_he.py:459-524` | K10 e `todas_pagas`. `wt-m9/app/ponto/services/gestao_he.py:459-524`; `wt-m9/app/templates/relatorios/index.html:129` |
| Gestão de HE, tela/PDF | `app/ponto/views.py:780-795,898-973` | Seleção da janela anterior por K10. `wt-m9/app/ponto/services/he_pendente_lavrado.py:330-346` |
| Cadastro × Realidade, lista C11 | `app/escala/views.py:756`; `app/escala/services/cadastro_realidade.py:620-640` | Anterior paga excluída, corrente com tratamento explícito. `wt-m9/app/escala/services/cadastro_realidade.py:631-660,1121` |
| Cobrança em massa | K6 em `app/chamados/services/cobranca_folha.py:39-72` | K10 exclui candidatos pagos externamente. `wt-m9/app/chamados/services/cobranca_folha.py:39-72` |
| Calendário e edição da célula | K9 = K6 ou holerite individual. `app/folha/export.py:709-739` | K9 = K10 ou holerite individual. `wt-m9/app/folha/export.py:715-740` |
| Fechamento | Guarda de exportação K6. `app/ponto/services/fechamento.py:1880-1907` | Preserva essa distinção. `wt-m9/app/ponto/services/fechamento.py:1897-1924` |

A distinção fechamento/célula está decidida expressamente em `app/docs/RELATO.md:1692`.

**Há uma lacuna no destino da cobrança.** A prévia da cobrança em massa ainda publica os contadores de exportada e sem data, embora o leitor m9 passe a contar `paga_fora`. Excluir envio em massa não demonstra o destino dos chamados vivos. `app/chamados/views_cobrar.py:78-115`; `wt-m9/app/chamados/services/cobranca_folha.py:68-70`.

Além disso, os pontos atualmente correspondentes à família da espinha ainda chamam `competencia_do_dia_entregue`, que delega a K6, em ambas as árvores. `app/chamados/models.py:405-416`; `app/chamados/services/fio.py:1056-1058,1645-1655`; `app/chamados/services/vigia_fio.py:839-860`; mesmos sítios na wt-m9.

A chegada da espinha à condição histórica de pouso e a migração integral desses destinos estão [nao verificado]. [nao verificado]

### Medida na sombra

A referência histórica é **620 colaboradores e 1.134 chamados vivos**, obtida com três triplas marcadas mediante cadastro simulado em memória. A tabela da marca ainda não existia naquela sombra. `app/docs/RELATO-ARQUIVO.md:45711`.

O portão deve comparar antes/depois, por empresa, os colaboradores que mudam de estado, chamados que saem da cobrança e seus destinos, mais a integridade da competência 09. `app/docs/CORTES.md:652`.

Comandos auxiliares existentes, para execução futura no ambiente autorizado:

```bash
python manage.py tenant_command vigiar_txt_dominio --schema=juliani --empresa 2,3,4

python manage.py tenant_command pauta_folga_nao_definida_exportada --schema=juliani --mes 10 --ano 2026 --dry

python manage.py tenant_command lavrar_he_pendente --schema=juliani --empresas 2,3,4
```

Referências `app/folha/management/commands/vigiar_txt_dominio.py:46-74`; `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:41-45`; `app/ponto/management/commands/lavrar_he_pendente.py:21-42`.

Para o censo contratual, as funções existentes são K9/K10, `muda_a_folha`, `particionar_verbos`, `pendentes_na_central`, `competencias_a_lavrar` e `q1_vigente_x_gravado`. `wt-m9/app/folha/services/competencia_paga.py:23-69`; `wt-m9/app/folha/export.py:728-739`; `app/chamados/views_cobrar.py:78`; `app/ponto/services/gestao_he.py:459-524`; `app/folha/services/vigia_txt.py:207-271`.

Comando único existente que entregue a medida completa de 1.134/620, destinos e hash da 09 [nao verificado]. A tentativa `roda_m10` registrada falhou pela ausência da tabela K10 na sombra. `app/docs/RELATO.md:868`.

### Condições literais de pouso [nao verificado]

De `app/docs/CORTES.md:652`:

> COMPETENCIA-PAGA pousa so depois da espinha passar por chamados/models.py:364 e fio.py:815; tela do cadastro e medida na sombra (item 3) como lateral; JUSTIFICATIVA-PAGA reabre pelo censo como lateral

> Valor nasce como CADASTRO pela tela (competencia paga por empresa), com trilha e desfazivel pela mesma tela, nada por shell; antes de valer em prod, medida na sombra com o cadastro real (chamados que saem da cobranca com destino, colaboradores que mudam de estado; 09 intacta com hash); surpresa contra 1.134 e 620 = PAREI com a tabela. Nao entra na frente de BUG-PAR, F1 B2, F2 nem F4; BUG-PAR sem condicao nova.

Resultado efetivo antes/depois [nao verificado].

## 5. Textos de registro

Minutas retidas para o chat pela divergência identificada. O próprio x_1 determina a conferência antes do registro.

### (a) BACKLOG — ESTADO

Terceira célula da linha `app/docs/BACKLOG.md:2552`, com 272 caracteres contando os espaços exteriores, conforme `bin/backlog_estado.py:22,47-59`.

```text
LU2-06 comp10 emp2/3/4 PAGA (admin,trilha,desfazivel); pouso apos chamados/models.py:364/fio.py:815; sombra 1.134/620. COMPETENCIA-REDUZ-2112-0035: 1 fatia/1 verif; B4 lista DP, F1; travas -> ORDEM-CADASTRO-CELULA. Diverge: K1 e pauta; retida, chat; estourou: saida (3).
```

### (b) CORTES.md

Preservar **integralmente** a minuta (b) de x_2 para o V3, inclusive seu estado de divergência, e o texto RELATO correspondente. Após ela, inserir a seguinte linha, no formato das vizinhas de `app/docs/CORTES.md:922`.

```markdown
| **COMPETENCIA-REDUZ-2112-0035** | 2026-12-21 00:35 | conferencia diverge: K1 adquire Empresa; complemento da pauta sem trava cria corrida nova; registro retido, retorna ao chat | COMPETENCIA-PAGA-UM-JUIZ; ORDEM-CADASTRO-CELULA | aval Ronald: COMPETENCIA-REDUZ-2112-0035 -- corte Ronald; responde o PAREI do topo (00:26) pela conferencia_m10c (logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10c/r.md): teto do COMPETENCIA-M10-OPCAO-A-V3-2112-0025 estourou. Resposta: (a) REDUZIR. Ficam consumidores m1-m9 que so leem o juiz da competencia sem adquirir Empresa e B4 (retirar imputacao pelo nome atual; legadas sem titular na lista do DP pela consulta 3(d) do laudo). Todas as travas B1 (todas as entradas, inclusive gerar_celulas e lavrar_foto_folgas), B2, B3, B5 e os 3 caminhos passam inteiras para ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), com provas conferencia_m10, m10b e m10c. Corrida igual ao vivo; nenhuma trava nova pousa. A ORDEM espera este pouso, a COMPETENCIA reduzida nao espera a ORDEM. MAPA-TRAVAS nao responde. Registro: valem (b) CORTES e RELATO de m10c como divergencia V3; ESTADO reescrito; 2/2 nao se aplica. Teto 1 fatia e 1 volta de verificador; estourou, encerra pela saida (3) da ENTRADA-COM-APETITE-V2-2012-1905. F1 classificado nessa volta (se trava, vai a ORDEM). LU2-06: comp10 emp2/3/4 PAGA fora, portao telas+sombra antes/depois e condicoes CORTE-LU2-06-PAGA; JUSTIFICATIVA-PAGA-O-PERIODO lateral. PROIBIDO: lei nova, aquisicao de Empresa nesta obra, tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: RED B4 e consumidores mantidos, caso origem conferido, lista DP, registro e travas na ORDEM com provas. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

A linha é a representação Markdown. O registro efetivo nasce no `CORTES.json` pelo gerador existente. `bin/gerar_cortes.py:1-10,23-24,99`.

### (c) ORDEM-CADASTRO-CELULA

Acrescentar à **segunda célula**, preservando o contrato existente. O teto de 300 car

[truncado em 20000 de 29790 caracteres]

## 21/12 00:38 · sessao 2be8563e3d7c · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: encerrar | proximo: registrar encerramento sem pouso da jan4–jan6 e encaminhar D7 à bateria v3 | onde: app/docs/CORTES.md:922

## 1. Teto confirmado e estourado

O contrato jan4 fixa **uma fatia, um sítio, uma volta construtora**. A referência correta nesta cópia é `app/docs/RELATO.md:852`.

O contrato vizinho da COMPETENCIA especifica expressamente «1 volta de verificador». A distinção confirma que a volta intermediária consome o apetite da jan4, inclusive quando termina vermelha. `app/docs/RELATO.md:869`, `CLAUDE.md:212-218`

Pelo histórico fornecido, foram consumidas três voltas de uma autorizada. A jan6 tem dois vermelhos comprovados pelo x_2. Os laudos completos da jan4 e jan5 estão [nao verificado].

**DECIDIDO PELA LEI ENTRADA-COM-APETITE-V2 (3)(5): encerrar sem pouso | contestável.** A decisão CONTINUAR do x_1 fica superada. `app/docs/CORTES.md:922`

## 2. Por que nenhuma redução cabe

A jan6 já contém a troca estrutural de D7, selecionando as batidas pelo dia atribuído à PK pelo juiz existente. `app/ponto/propositor.py:341-369`

Entretanto:

- O selo de escrita registrou 230 consultas para um teto de 224, conforme x_2. A economia das seis consultas pela antecipação proposta no desempate permanece [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,531-534`, `app/chamados/services/disputa_emissao.py:138-167`
- O lote introduziu a contagem `len(candidatos) > 1` que disparou o tripwire. Retirar o lote preservando D7 e satisfazendo o teto de consultas está [nao verificado]. `app/chamados/reconciliador.py:1957-1978`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`

**Saldo apto a pousar dentro do teto: nenhum demonstrado.** A suíte verde e a ausência de regressões são condições obrigatórias do pouso. `CLAUDE.md:162-174` [nao verificado]

## 3. Destinos pela saída existente

| Item | Destino |
|---|---|
| D7 | V3-BATERIA-DE-CASOS-PELA-REGRA. Preservar os casos de pertencimento na virada, veto posicional, furo real e comportamento conservador. `app/docs/BACKLOG.md:1768`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-115` |
| Regressão de consultas | ESMERIL, como subsídio à fila existente DIA-FILA-CUSTO-DAS-CARGAS. A identidade da causa das seis consultas permanece [nao verificado]. `app/docs/BACKLOG.md:1935`, `CLAUDE.md:168-170` |
| Regressão do tripwire | ESMERIL, preservando o laudo e o selo existente. Manter o universo VIVOS da reconciliação e a exigência de allowlist decrescente. `app/chamados/reconciliador.py:1936-1963`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381` |

A ocorrência das duas regressões na main permanece [nao verificado].

## 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

Os 181, 184 e 325 colaboradores com turnos abertos nas competências 10, 11 e 12, informados no x_3, medem exposição. O delta funcional, os minutos corrigidos e o dinheiro errado exportado estão [nao verificado]. A própria colheita do contrato registra a falta do delta. `app/docs/RELATO.md:852,871-878`

- **Lista ao DP:** somente casos individualizados de CADASTRO/BATIDA, quando apurados pela L-099. Quantidade elegível [nao verificado]. `app/docs/LEIS.md:124`
- **MENOS-E-MAIS:** eventual erro cadastral recebe validação na origem ou aviso simples. `CLAUDE.md:175-180`
- **ENTRADA-DE-OBRA:** a retomada depende da medida estratificada do impacto e da saída existente. `app/docs/CORTES.md:752,759,922`

## 5. Encerramento operacional

- Preservar as cópias jan4–jan6, recortes e laudos como história, sem pouso, pelo precedente da INTERVALO. `app/docs/BACKLOG.md:2935`
- Declarar superado o recorte e cancelar sua execução caso ainda esteja ativa. Estado atual [nao verificado]. `app/docs/PROMPTS.md:3906`
- Registrar o encerramento do contrato ativo da DIA no RELATO e no BACKLOG, com o teto consumido e os destinos acima. `app/docs/CORTES.md:922`

**O saldo estrutural permanece pendente.** O PRONTO global exige catraca zero e 20/20 contratos verdes, condição ainda aberta. `app/docs/CORTES.md:786-791`

Nenhum arquivo foi criado, editado ou apagado.

## 21/12 00:37 · sessao 05ac933ef688 · - · - · origem=Ronald (tmux)

**Diverge.** Há dois impedimentos específicos à redução literal.

1. O cadastro da marca, introduzido em k1 e ainda ausente do vivo, adquire Empresa em `wt-m9/app/folha/services/competencia_paga.py:108,130`. A carga também adquire em `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:88,115`. O corte exige cadastrar pela tela com trilha e desfazimento, e simultaneamente proíbe qualquer aquisição de Empresa. `app/docs/CORTES.md:652`
2. A complementação incremental da pauta corrente depende de serialização. Retirar E/C de `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105-132`, mantendo `:145-203`, permite duas rodadas criarem a mesma nova filha. No vivo, encontrar cabeça existente encerra a rodada em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:111-122`. O escritor cria diretamente e o modelo carece de unicidade para essa identidade. `app/pautas/services.py:203-212`, `app/pautas/models.py:111-132`

**Base da recomposição:** main `86c488ede858d030cc148b9647df3583a342b990`, m9 `f309e69d14c3995d5860419b4f8980311a88d729`, ancestral comum `e3b107e69bf13fb63ffcf5fb36df95c6291a3f70`. Prova pelos comandos `git rev-parse main HEAD`, `git merge-base main HEAD` na wt. Há 67 arquivos no diff da obra (`main...HEAD`), 215 na comparação direta e dez arquivos modificados também pela main pós-ancestral. A m9 contém a versão anterior de `_carga_do_cadastro` sem `agora`, enquanto a main exige o relógio. `app/escala/services/cadastro_realidade.py:186-203,573`; `wt-m9/app/escala/services/cadastro_realidade.py:587`.

### Inventário complementar

- Leitores sem aquisição: cobrança `chamados/services/cobranca_folha.py:39-70`; HE `ponto/services/he_pendente_lavrado.py:330-350`, `ponto/services/gestao_he.py:459-520`; ponta `ponto/services/ponta_pequena.py:39-65`; enumeração K9 `ponto/management/commands/gerar_celulas.py:135-217`; K9 `folha/export.py:715-740` (faixas m9, correspondências do vivo enviadas).
- Vigência K6 em uma leitura fica com `wt-m9/app/folha/models.py:234-265`, `export.py:699-701`, `haiku_export.py:69`, `services/vigia_txt.py:215,300`, `management/commands/regerar_txt_dominio.py:75-76`, `app/chamados/services/tarefa_do_dia.py:619`.
- Selo de motivo da lavra s1/s2 fica em `wt-m9/app/ponto/portas/celula.py:140,175,714,924,1363`, `ponto/portas/regen_exportada.py:95-102`, `ponto/management/commands/aplicar_col900.py:144-150`, `colaboradores/management/commands/corrigir_escala_retroativa.py:62-64`.
- O lote de fechamento antecipa E na m9 `app/ponto/services/fechamento.py:747-763`, contra vivo `:770-791`. Deve preservar a ordem viva. Releitura simples sobre aquisição preexistente pode ficar em `folha/views.py:155-159` da m9, vivo `:155-158`.
- A rejeição da ponta pequena exige E antes de C na m9 `ponto/portas/he.py:369-410`, extrapolando a trava preexistente restrita à guarda do vivo `:151-167,371-397`. Preservar o caminho vivo e substituir o predicado pelo K10. O segundo atomic do outbox m9 deve sair com essa exigência. `wt-m9/app/chamados/reconciliador.py:1714-1734`
- O abandono pode ler K10 dentro das travas já existentes. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,72-99`, `wt-m9/app/ponto/management/commands/marcar_abandono_provisorio.py:24-25,72-105`.
- Ficam as partes exclusivamente de leitura da conferência de cadastro, empresa esperada e atividade, inclusive lista administrativa, mantendo a assinatura `agora` da main. `app/escala/services/cadastro_realidade.py:501-640`, `wt-m9/app/escala/services/cadastro_realidade.py:501-661`. A reata com aquisição E→C sai. `wt-m9/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:103-137`.

### RED

- Preservar REDs funcionais T1, T2, T3, T5, T6, T7, T8 funcional e T6h. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:98,119,129,149,172,252,506,538,946,964,982`.
- Encaminhar os REDs específicos de concorrência e ordem T4, T9, T6b–g, T8a/b/d com suas exigências de trava. Mesmo arquivo `:186-222,278-326,722-940,1075-1236`. Separar os asserts funcionais de T9a/b/c e T10 `:384-441`.
- B4 deve aceitar somente a chave demonstrável `col<ID> - nome`. Eliminar também o fallback `chave=pessoa`, que permite que um texto legado coincida com a chave estável. A legada fica intacta e vai ao DP. Sob complemento autorizado, o RED de `:672-691` exige os dois dias 25/10 e 26/10 na nova filha identificada, segunda execução idempotente e fotografia da legada intacta. Matar mutantes que restauram a identificação por nome corrente, removem ID ou repetem dias identificados. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`.
- E2 deve voltar a exigir exatamente um callback e teto de quatro consultas conforme o vivo. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-340`. Os dois callbacks da m9 incorporam a aquisição removida. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`.
- K10 depende da migração `wt-m9/app/folha/migrations/0014_competenciapagaforadosistema.py:8-55,59-97`, modelo `app/folha/models.py:77-105` e escritores certificados por `app/folha/tests/test_competencia_ja_paga.py:111-154,234-313,425-458,496-579` na m9.

A suíte isolada e a compilação da partição permanecem [nao verificado]. O verde registrado da m9 abrange a árvore completa, com as travas. `app/docs/RELATO.md:823,829`

Nenhum arquivo foi alterado. Houve sobreposição de cinco linhas em duas janelas de leitura de `test_competencia_paga_lote2.py:168-172`.

## 21/12 00:37 · sessao 070ff4efb8a3 · - · - · origem=Ronald (tmux)

- F1 fica como consumidor. A guarda de `materializar_turnos` consulta pagamento antes do backfill. A publicação concorrente já está expressamente fora da serialização. O RED deve exigir recusa diante da marca externa ativa sem TXT ou holerite. `app/ponto/management/commands/materializar_turnos.py:3-5,24-48`; `wt-m9/app/ponto/services/fechamento.py:1897-1924`.

- LU2-06 mantém como portão as condições de `CORTES.md:652`, inclusive cadastro pela tela, trilha, reversibilidade, medida real em sombra, destinos dos chamados, hash intacto da 09 e PAREI perante surpresa contra 1.134/620. Esses números vieram de cadastro simulado em memória. `app/docs/RELATO-ARQUIVO.md:45711`. Resultado real antes/depois [nao verificado].

- A tela de marcação da m9 exige aquisição da Empresa pelas portas `marcar` e `desfazer`. O próprio contrato K10 também exige essa trava para decisões de escrita. A proibição literal da redução cria divergência a resolver. `wt-m9/app/folha/admin.py:48-56`; `wt-m9/app/folha/services/competencia_paga.py:37-46,108,130`.

- A cobrança em massa consulta K10 na m9, mas a prévia não publica o contador específico de pagamento externo e a exclusão do envio não prova destino do chamado. `wt-m9/app/chamados/services/cobranca_folha.py:68-70`; `wt-m9/app/chamados/views_cobrar.py:78-115`. Os pontos da espinha ainda delegam à composição K6. `wt-m9/app/chamados/models.py:405-416`; `wt-m9/app/chamados/services/fio.py:1645-1655`; `wt-m9/app/chamados/services/vigia_fio.py:839-860`.

Comandos auxiliares e referências foram enviados ao agente principal. Comando único da medida contratual completa [nao verificado]. Nenhum arquivo alterado.

## 21/12 00:37 · sessao f459900c7f0c · - · - · origem=Ronald (tmux)

**ENCERRAR a fatia jan4–jan6 sem pouso.** Nenhum recorte menor demonstrou atender aos dois selos dentro do teto. `CLAUDE.md:162-174`, `app/docs/CORTES.md:922`

- **D7:** a cópia seleciona as batidas pelo dia atribuído à PK pelo juiz existente. Preservar os casos de virada e veto posicional como insumo da V3-BATERIA-DE-CASOS-PELA-REGRA. `app/ponto/propositor.py:341-367`, `app/ponto/turnos.py:3027-3063`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-180`, `app/docs/BACKLOG.md:1768`
- **Regressão de custo:** a seleção do lote da jan6 alcança classe distinta daquela exercitada pelo selo de 224 queries. A cura por redução do lote permanece [nao verificado]. Guardar o achado na fila de custos de carga e no ESMERIL. `app/chamados/catalogo/premissa.py:47-59`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,512-534`, `app/docs/BACKLOG.md:1935`
- **Regressão do tripwire:** o `len(candidatos)` introduz a contagem detectada. Encerrar a cópia elimina a necessidade de curá-la nesta fatia. Preservar o universo VIVOS na reconciliação e o selo original. `app/chamados/reconciliador.py:1957-1978`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:266-305,368-381`, `app/chamados/services/painel.py:158-190`
- **Lista ao DP:** os casos individualizados de CADASTRO/BATIDA são [nao verificado]. Os agregados fornecidos não identificam quais dias possuem erro funcional. `app/docs/LEIS.md:124`
- Guardar cópias, recorte e laudos como referência histórica, pelo precedente da INTERVALO. Registrar o saldo estrutural sem declarar o PRONTO da dívida. `app/docs/BACKLOG.md:2935`, `app/docs/CORTES.md:786-791,920,922`

Nenhum arquivo foi alterado.

## 21/12 00:37 · sessao d235b468caff · - · - · origem=Ronald (tmux)

**ENCERRAR SEM POUSO a fatia jan4–jan6.** As regressões impedem pouso e nenhum subconjunto verde está demonstrado. `CLAUDE.md:162-174`, `app/docs/CORTES.md:922`.

- **D7:** preservar os casos pela regra na `V3-BATERIA-DE-CASOS-PELA-REGRA`, conforme o precedente da INTERVALO. `app/docs/BACKLOG.md:1768,2935`.
- **Regressões:** conservar evidências nos selos existentes e registrar o saldo no ESMERIL para eventual retomada. Não há prova de que ocorram na main [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:531-534`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`, `.claude/skills/cura-e-selos/SKILL.md:23-29`.
- **Lista DP:** depende do delta funcional estratificado. A exposição de D7 não constitui medida de afetados. `app/docs/RELATO.md:852,871-878`, `app/docs/CORTES.md:752,759`. CADASTRO/BATIDA seguem L-099. Diferença exportada segue L-092. `app/docs/LEIS.md:124,127`.
- **Cópias:** conservar jan4–jan6 e seus laudos como referência, sem pouso. Cancelar recorte superado caso ainda ativo, estado atual [nao verificado]. `app/docs/BACKLOG.md:2935`, `app/docs/PROMPTS.md:3906`.
- **Saldo estrutural:** o encerramento deste contrato não comprova o PRONTO global da DIA. A exigência de catraca zero e 20/20 continua registrada. `app/docs/CORTES.md:786-791`.

A localização do teto na cópia consultada é `app/docs/RELATO.md:852`. Nenhum arquivo foi alterado.

## 21/12 00:37 · sessao ce57aef9a1bf · - · - · origem=Ronald (tmux)

**Teto estourado.** O contrato registrado limita D7 a uma fatia, um sítio e uma volta (`app/docs/RELATO.md:852`, na cópia consultada). O anexo x_3, §2, especifica uma volta construtora. O contrato vizinho da COMPETENCIA distingue expressamente uma volta de verificador (`app/docs/RELATO.md:869`).

A volta vermelha também conta para o LACO-SUITE, independentemente de chegar ao verificador (`CLAUDE.md:212-218`). As três voltas fornecidas esgotaram o teto. A decisão CONTINUAR deve ser substituída por REDUZIR ou ENCERRAR (`app/docs/CORTES.md:922`).

Recomendo **ENCERRAR a fatia sem pouso**, considerando as duas regressões comprovadas no anexo x_2 e a ausência de prova de um recorte verde separável. O encerramento da fatia conserva registrada a dívida estrutural exigida pelo corte DIA-DA-BATIDA-DIVIDA-A-ZERO (`app/docs/CORTES.md:786-791`).

## 21/12 00:37 · sessao a3e3bd261ed6 · - · - · origem=Ronald (tmux)

**Registro retido por divergência.** O corte literal elimina toda aquisição nova de Empresa, mas a marca externa da LU2-06 depende das portas `marcar` e `desfazer`, que adquirem essa trava. A pauta incremental também introduz cenário concorrente ausente no vivo. `wt-m9/app/folha/services/competencia_paga.py:37-42,100-144`, `wt-m9/app/folha/admin.py:48-56`, `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-203`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-145`.

Minutas completas, consulta DP em transação somente leitura e respectivas referências foram transmitidas ao agente principal. O estado proposto da COMPETENCIA tem 272 caracteres e o da ORDEM, 192, contando espaços extremos. `bin/backlog_estado.py:22,47-59`.

O corte de redução decorre de ordem literal e do teto já vigente. Não exige lei nova, nem `!` para o trabalho autorizado exclusivamente em código. A incompatibilidade do cadastro exige reconciliação do escopo antes do construtor. `CLAUDE.md:189-192,204-211`, `app/docs/LEIS.md:140`, `app/docs/CORTES.md:652,922`.

Nenhum arquivo foi alterado. Contagem e identidade efetiva das legadas [nao verificado].

## 21/12 00:34 · sessao bc7d2d43f34e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: continuar | proximo: medir e suprimir a consulta dispensável no desempate da emissão, curar o tripwire e repetir os selos 148/224 | onde: app/chamados/services/disputa_emissao.py:138

## 1. Decisão pela lei viva

**CONTINUAR**, com a próxima volta restrita às duas regressões. O LACO-SUITE disparou corretamente. A obra segue viva pelo corte DIA-DA-BATIDA-DIVIDA-A-ZERO, cujo PRONTO exige catraca zero e 20/20 contratos verdes. `CLAUDE.md:212-218`, `app/docs/CORTES.md:786-791`, `app/docs/BACKLOG.md:1930`

A MENOS-E-MAIS favorece eliminar a consulta dispensável na função existente. A ENTRADA-DE-OBRA mantém a cura na obra dona do juiz. `CLAUDE.md:175-180`, `CLAUDE.md:233-238`, `app/docs/CORTES.md:862-864`

O teto de voltas da obra permanece [nao verificado]. O Code deve conferi-lo antes de despachar o construtor, conforme a regra mais recente de apetite. `app/docs/CORTES.md:922`

## 2. O que as voltas demonstram

| Volta | Queries | Excesso sobre 224 | Prova |
|---|---:|---:|---|
| Jan4 | 238 | 14 | Informado, sem laudo [nao verificado] |
| Jan5 | 233 | 9 | Anexo x_1 |
| Jan6 | 230 | 6 | Anexo x_2 |

O teto continua 224, com folga zero na medição histórica registrada ao lado do número. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`

Executei a função real `censo()` na cópia. Os resultados coincidem com o laudo x_3. `app/core/medida_turno_do_par.py:447`

| Medida | Cópia |
|---|---:|
| Arquivos | 804 |
| Pareadores | 9 |
| Derivações | 46 |
| B1 | 43 |
| B2 | 164 |

O registro real `DIVIDA_DIA_DA_BATIDA` contém 29 sítios J, sendo 14 no motor e 15 fora dele. A catraca continua aberta. `app/ponto/tests/test_contract_no_batida_date.py:387-406`

## 3. Onde procurar as seis queries

**O RED da jan6 exercita outra classe de chamado.**

Os três FICAM são `batida_ausente`, classificados como `FATO_FALTA_DESCOBERTA`. O lote introduzido na jan6 seleciona `FATO_TURNO_ABERTO`, classe do novo teste dos três chamados de turno aberto. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-524`, `app/chamados/catalogo/premissa.py:59`, `app/chamados/reconciliador.py:1957-1978`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:134-158`

O caminho candidato dentro da escrita é:

1. `registrar_batida` grava a batida. `app/ponto/registro_batida.py:221`
2. O signal aciona o cartório, que pode fabricar a pergunta. `app/ponto/signals.py:168`, `app/ponto/services/cartorio.py:1164-1183`
3. A emissão deriva o chamado destino e, diante de vários candidatos, chama `_desempatar_pelo_turno`. `app/chamados/services/fabrica_da_celula.py:160-176`, `app/chamados/services/disputa_emissao.py:230-242`
4. O desempate consulta o juiz do turno antes de descobrir que nenhum candidato possui chave de entrada para casar. `app/chamados/services/disputa_emissao.py:138-167`

### Custo estático de uma passagem pelo desempate

| Leitura | SELECTs possíveis | Origem |
|---|---:|---|
| Turno materializado | 1 | `app/chamados/reconciliador.py:98-105` |
| Escala vigente sem geradora | 2 | `app/escala/servico_jornada.py:41-66` |
| Batidas apuráveis | 1 | `app/ponto/turnos.py:3168-3173` |
| Células | 1 | `app/ponto/turnos.py:3210-3214` |
| Vínculos | 1 | `app/escala/alimentacao.py:150-162` |
| **Total condicionado** | **6** | |

A composição coincide aritmeticamente com o excesso da jan6. Sua ocorrência efetiva no selo e o diferencial SQL contra a base da obra estão [nao verificado]. A cópia disponibilizada não contém histórico Git consultável.

Há também um custo por candidato na derivação do destino, com `exists()` e possível carregamento da FK da célula. A introdução desse custo pela obra está [nao verificado]. `app/chamados/services/disputa_emissao.py:230-239`, `app/chamados/juizes.py:102-103`

A participação de `reconciliar_fantasmas` no caminho do selo está [nao verificado]. O sítio indicado pertence à varredura do comando. `app/ponto/management/commands/reconciliar_fantasmas.py:226-227`

## 4. Brief do próximo construtor

### A. Curar o desempate na origem

Antecipar em `_desempatar_pelo_turno` a devolução dos candidatos quando todos têm `chave_do_turno` igual a `None`. A decisão existente já devolve essa lista após consultar o núcleo. `app/chamados/services/disputa_emissao.py:138-167`, `app/chamados/juizes.py:2457-2464`

Executei a função real em memória, com leitor controlado do núcleo, comparando a condição proposta com o código atual. [nao verificado]

| Caso | Chamadas atuais | Proposta | Resultado |
|---|---:|---:|---|
| Três sem chave | 1 | 0 | Mesma lista |
| Um candidato com chave correspondente | 1 | 1 | Mesmo destino |
| Dois estágios da mesma entrada | 1 | 1 | Mesmo destino |
| Chave sem casamento | 1 | 1 | Mesma lista |

`app/chamados/services/disputa_emissao.py:102-167`

Primeiro medir a base e a candidata pelo `registrar_batida` real, com zero, um e três chamados. Agrupar as consultas pela pilha de execução e registrar quantas cargas do juiz cada chamador paga. A economia efetiva deverá ser demonstrada pelo selo. `app/ponto/tests/test_selo_chokepoint_escrita.py:501-534`

### B. Curar o tripwire na origem

Executei `contagens_por_status()` da cópia. O resultado reproduz exatamente o vermelho do anexo x_2: [nao verificado]

```text
retratar_premissa_morta_colab:1963 — VIVOS, conforme=False
```

`app/core/tests/test_tripwire_contagem_de_pendencia.py:287`, `app/chamados/reconciliador.py:1963`

A lei distingue o ciclo de vida VIVOS da pendência publicada por `qs_na_fila`, que exclui registrados e silenciados. A reconciliação precisa alcançar o universo do ciclo de vida. `app/docs/CORTES.md:550-551`, `app/chamados/services/painel.py:158-190`

Eliminar a necessidade da contagem `len(candidatos) > 1`, coletando os dias para qualquer cardinalidade. Conservar a carga preguiçosa após as recusas de escala e marcos, evitando custo adicional para o candidato único. A substituição experimental em memória eliminou o achado do AST. O custo SQL do protótipo permanece [nao verificado]. `app/chamados/reconciliador.py:1957-1978`, `app/ponto/propositor.py:350-360`

## 5. RED, mutantes e portão

| RED exigido | Mutante que deve morrer |
|---|---|
| Três candidatos sem chave, mesma ambiguidade e zero chamadas ao núcleo. `app/chamados/tests/test_selo_desempate_destino.py:86-115` | Retirar a recusa antecipada. |
| Lote com zero, um e três candidatos, preservando o caminho avulso e compartilhando a carga. `app/chamados/tests/test_turno_aberto_veto_posicional.py:134-158` | Restaurar `carga = None` no reconciliador. |
| Reconciliação de premissa morta de registrado ou silenciado. `app/chamados/catalogo/motor.py:24-29,111` | Trocar o universo VIVOS por `qs_na_fila`. |
| Tripwire sem sítio novo. `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381` | Restaurar `len(candidatos) > 1`. |

**PRONTO da volta:**

- Um FICA ≤148 e três FICAM ≤224, com respectivamente três e quatro registros de `on_commit`. `app/ponto/tests/test_selo_chokepoint_escrita.py:277,291,309-310`
- Confirmar os três chamados efetivamente vivos. O selo atual exige apenas pelo menos um. `app/ponto/tests/test_selo_chokepoint_escrita.py:531-534`
- Suíte verde, tripwire verde e mutantes mortos no rito vigente. `CLAUDE.md:162-174`, `app/docs/CORTES.md:755`
- Preservar o juiz existente e os universos apuráveis. Achados laterais comprovados seguem pelo ESMERIL e pela L-099. `app/docs/CORTES.md:786-791`, `app/docs/LEIS.md:124`, `CLAUDE.md:162-174`

**Teto 224 mantido.** C8 exige justificar por escrito qualquer aumento e manda retirar o incremento em caso de dúvida. `PLANO_PISCADA.md:10-15`

A causa exata das seis consultas adicionais e o sucesso da cura na suíte permanecem [nao verificado]. As medições desta leitura foram realizadas em memória, sem alteração de arquivos. [nao verificado]

## 21/12 00:33 · sessao 3a55d621cc72 · - · - · origem=Ronald (tmux)

**Achado de origem** — os 3 chamados FICAM são `batida_ausente` e têm contexto sem `entrada_timestamp`. A classe é `FATO_FALTA_DESCOBERTA`, portanto o lote restrito a `FATO_TURNO_ABERTO` não os seleciona diretamente. `app/ponto/tests/test_selo_chokepoint_escrita.py:512-524`; `app/chamados/catalogo/premissa.py:59`; `app/chamados/reconciliador.py:1957-1978`.

O desempate da emissão é candidato mais preciso. Quando nenhum candidato tem chave de entrada, consulta o turno e depois devolve os candidatos originais. Antecipar essa recusa usando `chave_do_turno` preserva o resultado e evita a consulta. `app/chamados/services/disputa_emissao.py:138-167`; `app/chamados/juizes.py:2457-2464`.

Executei em memória as funções reais com leitor ORM controlado: [nao verificado]

| Caso | Atual | Protótipo |
|---|---:|---:|
| Três candidatos sem chave, mesma lista devolvida | 1 chamada ao núcleo | 0 |
| Um candidato com chave correspondente, escolhido corretamente | 1 | 1 |

A passagem avulsa pelo núcleo pode custar seis SELECTs: um de turno materializado, dois de escala vigente sem geradora e três do carregador canônico. A atribuição desse custo à suíte permanece [nao verificado]. `app/chamados/reconciliador.py:98-105`; `app/ponto/propositor.py:350-360`; `app/escala/servico_jornada.py:41-66`; `app/ponto/turnos.py:3168-3227`.

**Tripwire** — executei as funções AST reais da cópia. Resultado exato: 25 sítios não conformes, 24 declarados e somente o novo `retratar_premissa_morta_colab:1963`. Remover em memória o limiar `len(candidatos)>1` e coletar os dias de qualquer cardinalidade elimina o novo achado. `app/core/tests/test_tripwire_contagem_de_pendencia.py:287-355`.

A cura deve manter VIVOS no ciclo de vida. O juiz da fila exclui registrados e silenciados, enquanto o motor permite reconciliar registrados. `app/chamados/catalogo/motor.py:24-29,111`; `app/chamados/services/painel.py:188-190`.

**RED e mutantes propostos**

- Três candidatos sem chave, destino ambíguo preservado e nenhuma chamada a `turnos_abertos_de`. Mutante remove a recusa antecipada. `app/chamados/tests/test_selo_desempate_destino.py:54-95`.
- Lote com zero, um e três candidatos. Preservar leitura preguiçosa após a guarda de escala e marcos, carga compartilhada e descarte ao final. Mutante força recarga individual. `app/ponto/propositor.py:350-360`; `app/chamados/reconciliador.py:1915-1933`; `app/chamados/tests/test_turno_aberto_veto_posicional.py:134-158`.
- Premissa morta de pai registrado ou silenciado continua reconciliada. Mutante substitui VIVOS por `qs_na_fila`. A fixture existente de pai com filho terminal permite adaptar o caso. `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:59-68,183-187`.

S141 é um comando de varredura, com julgamento por data na linha 227. Sua participação no caminho medido permanece [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:143,226-227`.

Nenhum arquivo foi criado ou alterado. Base Git indisponível e delta SQL efetivo [nao verificado].

## 21/12 00:33 · sessao 09a934d47354 · - · - · origem=Ronald (tmux)

**Decisão sugerida: CONTINUAR**, com a próxima volta centrada na emissão e no reate do caso realmente vermelho.

### Origem do custo

- Os três chamados do selo são `batida_ausente`, classificados como `FATO_FALTA_DESCOBERTA`. O lote entregue na jan6 seleciona `FATO_TURNO_ABERTO`, portanto seu novo RED exercita uma classe diferente. `app/ponto/tests/test_selo_chokepoint_escrita.py:512`, `app/chamados/catalogo/premissa.py:59`, `app/chamados/reconciliador.py:1960`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:143`.
- A fabricação de pergunta durante a batida alcança `_derivar_chamado_destino`, que consulta o núcleo mesmo quando nenhum candidato tem chave de entrada para desempatar. `app/ponto/services/cartorio.py:1180`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:769`, `app/chamados/services/disputa_emissao.py:436`, `app/chamados/services/disputa_emissao.py:140`.
- A carga canônica executa três SELECTs explícitos de batidas, células e vínculos, com uma leitura condicional adicional de vínculos. `app/ponto/turnos.py:3172`, `app/ponto/turnos.py:3212`, `app/escala/alimentacao.py:150`.
- O comando `reconciliar_fantasmas` tem outra chamada ao mesmo veto, mas sua participação no selo permanece [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:227`, `app/config/crons.py:427`.

### Medição isolada

Executei os corpos reais das funções da cópia, extraídos por AST, com ORM, escala e atribuição simulados, em memória. Para três candidatos sem entrada e um turno aberto: [nao verificado]

| Operação | Consultas de turno | Leituras de escala | Cargas do juiz |
|---|---:|---:|---:|
| Desempate avulso | 1 | 1 | 1 |
| Desempate e lavra no mesmo lote | 2 | 2 | 1 |
| Novo lote do reconciliador | 2 | 2 | 1 |

`app/chamados/services/disputa_emissao.py:102`, `app/chamados/reconciliador.py:84`, `app/chamados/reconciliador.py:1898`, `app/ponto/propositor.py:341`.

A atribuição SQL exata dos seis excedentes da jan6 e o diferencial contra a base permanecem [nao verificado].

### Brief

1. Medir no selo real com zero, um e três chamados, agrupando SQL por pilha de chamada. `app/ponto/tests/test_selo_chokepoint_escrita.py:501`.
2. Antecipar a recusa do desempate quando todas as chaves de entrada são `None`. A decisão atual já preserva os candidatos nessa circunstância. `app/chamados/services/disputa_emissao.py:149`, `app/chamados/juizes.py:2457`.
3. RED exigindo zero consultas ao núcleo nesse desempate e preservação dos candidatos. Mutante retira a guarda. Manter os casos de candidatos mistos, dois estágios e ausência de turno. `app/chamados/tests/test_selo_desempate_destino.py:86`.
4. Exigir ambos os tetos 148/224, contagem de `on_commit` e o resultado funcional dos chamados. `app/ponto/tests/test_selo_chokepoint_escrita.py:277`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `app/ponto/tests/test_selo_chokepoint_escrita.py:343`.

Nenhum arquivo foi criado, alterado ou removido.

## 21/12 00:30 · sessao 871cd3cb786c · - · - · origem=Ronald (tmux)

**CONTINUAR**, com cura delimitada às duas regressões comprovadas da volta. O gatilho LACO-SUITE incide pela repetição do teste nas duas suítes. O Code deve conferir e aplicar a decisão antes de despachar construtor. `CLAUDE.md:212-218` [nao verificado]

- **Dívida estrutural:** o corte específico mantém a DIA viva até zerar `DIVIDA_DIA_DA_BATIDA`, com o juiz existente, 20/20 e preservação da regra de cálculo. `app/docs/CORTES.md:786-791`; `app/docs/BACKLOG.md:1930`
- **Performance:** curar o trabalho incremental atribuído à migração. A dúvida exige retirar o incremento, e o teto permanece 224. A dívida histórica da cadeia de signals tem frente própria. `PLANO_PISCADA.md:10-15,65-68,74-86`
- **Contagem:** `REGISTRADO` continua em VIVOS para o ciclo de vida e sai das pendências pelo `qs_na_fila`. O critério do tripwire é semântico. `app/docs/CORTES.md:550-551`; `app/docs/LEIS.md:60`
- **Escopo:** regressão criada pela volta e bug provado no caminho impedem pouso. Achados anteriores fora do marco recebem destino pelo ESMERIL. Cadastro e batida vão à lista do admin. `CLAUDE.md:162-174`; `app/docs/LEIS.md:124`; `.claude/skills/cura-e-selos/SKILL.md:22-29`
- **Portão:** RED evidenciado, adversarial, medição pela função real e cura na origem. Mutantes na cadeia que abre o opus final, conforme o corte mais recente. `CLAUDE.md:11-32`; `app/docs/CORTES.md:755`

**Entrada e apetite.** O corte posterior de 20/12 exige teto escrito e revisão das obras vivas, limitando a decisão a reduzir ou encerrar quando estourado. As dez fatias referidas no corte da DIA são planejamento e o teto explícito da obra permanece [nao verificado]. O impacto atual em colaboradores e minutos por competência também está [nao verificado]. A fixture evidencia regressão estrutural de escrita. `CLAUDE.md:175-180,233-238`; `app/docs/CORTES.md:752,840,922`

A própria DIA é dona da entrada unificada do juiz. O corte posterior manda incorporar dependências da mesma autoridade como fatia da dona existente. `app/docs/CORTES.md:850-851,862-864`

A decisão de continuidade deve ser conferida contra o apetite escrito antes de novo despacho. `app/docs/CORTES.md:922`

## 21/12 00:24 · sessao 1f7c5b5791a2 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: aplicar o teto do V3 e voltar ao chat para reduzir ou encerrar | onde: app/ponto/management/commands/gerar_celulas.py:345

## 1. Conferência do V3

O V3 responde aos três pontos da conferencia_m10b, mas o comboio ainda deixa entradas de B1 e ciclos entre Empresas.

| Ponto do x_2 | V3 |
|---|---|
| Quatro entradas adicionais de B1 | Confere. Todas incorporadas. `x_1_aval_v3.txt:2` |
| Pouso isolado proibido | Confere. Pouso único m10+2/2. `x_1_aval_v3.txt:3,5` | [nao verificado]
| B4 | Confere. Lista ao DP e retirada da imputação pelo nome atual. `x_1_aval_v3.txt:2-3` |

### B1 residual que estoura o teto

**Há dois contraexemplos em crons da grade diária, suficientes para reprovar o corte.**

**A. Cron `gerar_celulas` — ciclo Empresa × Empresa.**

O cron das 05:50 percorre colaboradores por PK dentro de um atomic que abrange toda a frota. A m9 passa a adquirir Empresa durante a regeneração de cada colaborador. `app/config/crons.py:467` `app/ponto/management/commands/gerar_celulas.py:321-325,345-352` `wt-m9/app/ponto/portas/celula.py:279-290`

| Cron | Calendário corrigido pela m10 |
|---|---|
| Adquire Empresa 3 | Adquire Empresa 2 |
| Solicita Empresa 2 pelo colaborador seguinte | Solicita Empresa 3 |
| Espera | Espera |

O ciclo independe de transferência, cobrança viva ou publicador. B2 e B3 corrigidos não o eliminam. `app/folha/export.py:599-618` `app/escala/folgas.py:648-671`

**B. Cron `lavrar_foto_folgas` — ciclo Empresa × vínculo.**

O cron das 05:47 chama `gerar_foto_folgas`, que trava o vínculo antes de relavrar a fotografia, podendo alcançar o suplemento futuro. `app/config/crons.py:466` `app/escala/management/commands/lavrar_foto_folgas.py:163-171` `app/escala/folgas.py:171-177,231-234,308-314`

O calendário m10 possuirá Empresa e aguardará esse vínculo. O cron possui o vínculo e solicita Empresa pela regeneração da m9. `app/escala/folgas.py:667-688` `wt-m9/app/ponto/portas/celula.py:279-290`

### Outras entradas residuais

| Entrada | Evidência |
|---|---|
| Trocar plantão e permutar plantões | Travam colaboradores e células antes de chamar a edição. A edição m9 solicita Empresa posteriormente. `app/ponto/portas/celula.py:872-907,1160-1237` `wt-m9/app/ponto/portas/celula.py:726-736,896-932,1185-1262` |
| Aplicar calendário em lote | Atomic exterior percorre vários vínculos. Corrigir somente `trocar_calendario_de_folga` permite aquisição intercalada de Empresas. `app/escala/views.py:625-655` |
| Correção retroativa de escala | Alcança o suplemento que trava células antes de Empresa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` `app/ponto/services/cadastro_futuro.py:52-66` |
| Reparentar folgas | Alcança a relavra e o suplemento, inclusive por comando próprio e por outro signal. `app/escala/folgas.py:562-575` `app/escala/signals.py:184-206` `app/escala/management/commands/reparentar_folgas.py:22-34` |

Chamadores de produção da troca e permuta [nao verificado]. Incidência efetiva das corridas em produção [nao verificado].

### Ciclo que permanece mesmo corrigindo B2

A aquisição tardia está também nas próprias portas de edição, regeneração autônoma e reversão da m9.

1. A porta lê Empresa 3.
2. A transferência para Empresa 2 confirma antes da primeira trava.
3. A porta adquire Empresa 3.
4. Outro ato adquire Empresa 2 e espera Empresa 3.
5. A primeira porta relê a filiação e solicita Empresa 2.

`app/colaboradores/services/colaborador.py:84-91,152-161` `wt-m9/app/ponto/portas/celula.py:279-290,726-736,1381-1389`

Serializar a transferência continua necessário. A mudança da filiação entre seleção e primeira trava exige recompor o ato antes de adquirir outra Empresa fora da ordem.

**Conclusão:** o próprio V3 determina que entrada nova de B1 estoura o teto. Cabe reduzir ou encerrar pela saída existente, com a parte de travas passando inteira para ORDEM-CADASTRO-CELULA. `x_1_aval_v3.txt:4` `app/docs/CORTES.md:922` `app/docs/BACKLOG.md:2217`

## 2. Regressão, lei viva e `!`

**O comboio descrito pode deixar o estado pior que o vivo.** A regeneração viva sem cobrança não adquire Empresa naquele trecho. A m9 introduz essa aquisição, permitindo o ciclo do cron com o calendário corrigido. `app/ponto/portas/celula.py:269-279` `wt-m9/app/ponto/portas/celula.py:279-290`

| Lei | Parecer |
|---|---|
| L-117 | Confere. A precedência foi decidida por corte literal Ronald. `app/docs/LEIS.md:140` `CLAUDE.md:207-211` |
| PARADA 2 | Alterar ordem de travas e releitura no código dispensa `!`. Intervir no dado de escala ou vínculo, gravado de exportada ou motor exige `!`. `CLAUDE.md:189-192` |
| PRINCIPIO | Bloqueia o pouso do comboio pelos contraexemplos e pelo PRONTO incompleto. `CLAUDE.md:162-174` | [nao verificado]
| MENOS-E-MAIS | Confere reutilizar a trava existente e encaminhar identidade indeterminada ao DP. `CLAUDE.md:175-180` `app/docs/CORTES.md:922` |
| D1 | Preservar a ausência de trava adicional do Colaborador na regeneração composta sem cobrança. `app/docs/RELATO.md:753` |

### B4

Retirar a imputação pelo nome atual é mudança **no código da m9 e no teste correspondente**. A inferência está em `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`.

A cobertura corrente deve usar exclusivamente a identidade `col<ID>` demonstrável. Uma legada sem titular pode ocasionar uma nova filha identificada referente ao mesmo dia, exigindo triagem pelo DP. O estoque legado continua preservado. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`

O teste m9 que exige reconhecer a legada pelo nome atual precisa ser substituído pela expectativa autorizada no V3. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691`

Quantidade de legadas e eventual repetição factual de dias [nao verificado].

### Saldo F1 do verif_m9

Continua pendente a classificação de `materializar_turnos`. Sua guarda usa os marcos `exportada` e `paga`, podendo permitir backfill numa competência marcada externamente pela K10. É comando avulso sob ordem. `app/ponto/management/commands/materializar_turnos.py:37-48` `app/ponto/services/fechamento.py:1880-1904` `app/config/crons.py:1514`

Cabe conferir esse saldo antes de declarar a migração integral, exigida em `app/docs/BACKLOG.md:2552`. Sua inclusão nas duas fatias do V3 está [nao verificado].

## 3. Textos prontos para registro

As minutas registram a divergência e ficam retidas até a decisão do destino pelo chat, conforme `x_1_aval_v3.txt:7` e `app/docs/CORTES.md:922`.

### (a) BACKLOG — ESTADO

Terceira célula de `app/docs/BACKLOG.md:2552`, com **295 caracteres**, incluindo os dois espaços externos. `bin/backlog_estado.py:22,47-59`

```text
LU2-06 16/11 comp10 emp2/3/4 PAGA (admin,trilha,desfazivel); pouso apos chamados/models.py:364/fio.py:815; tela+sombra 1.134/620. V3: m10+2/2, 1 verif cada, pouso unico; B4 lista DP. B1 novo estoura: reduzir ao teto ou saida (3); parte de travas inteira -> ORDEM-CADASTRO-CELULA. Corte diverge.
```

### (b) CORTES.md

Após `app/docs/CORTES.md:922`, no formato das vizinhas.

```markdown
| **COMPETENCIA-M10-OPCAO-A-V3-2112-0025** | 2026-12-21 00:25 | conferencia diverge: B1 residual e ciclo Empresa; teto estourado; retorna ao chat | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-V3-2112-0025 -- corte Ronald; substitui inteiro o COMPETENCIA-M10-OPCAO-A-V2-2112-0010 (e com ele o COMPETENCIA-M10-OPCAO-A-2012-2120), corrigido pela conferencia_m10b (PAREI do topo, 00:16; laudo logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10b/r.md). Resposta: (a). Motivo: ordem de trava e global; pousar metade cria espera circular nova (conferencia_m10b item 2), entao nada dela pousa sozinho. Segue a decisao da lei: COMPETENCIA-PAGA-UM-JUIZ: a obra adquire a Empresa antes de vinculo e celula, com releitura, em TODAS as entradas que a conferencia achou; a ordenacao dos Colaboradores por PK fica na ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), que herda as entradas prontas. Nao responde: MAPA-TRAVAS (BACKLOG.md:2216, mapeia a ordem global, nao a precedencia entre as duas obras). Fatia m10 (1/2): B1 nas 6 entradas (5 origens + reabrir) e nas 4 novas (declarar folga, desfazer ajuste da ESCALA-AUTO, suplemento futuro do executor de vinculo, signals de vigencia e ancora), e tira a imputacao da legada pelo nome atual. So construida e certificada na copia. Fatia 2/2: B2 transferencia, B3 publicador, B5 abandono e os 3 caminhos (feriado do posto, municipio do posto, feriado por signal). As duas pousam juntas, em comboio, num pouso so. B4: as legadas sem titular vao a lista do DP (CORTES.md:922), sem fatia. Teto da obra, reescrito: estas duas fatias, 1 volta de verificador cada. Se o verificador de qualquer uma achar entrada nova de B1, o teto estourou: o laco so escolhe entre reduzir ao que cabe ou encerrar pela saida do item (3) da ENTRADA-COM-APETITE-V2-2012-1905, e a parte de travas passa inteira para a ORDEM-CADASTRO-CELULA. PROIBIDO: lei nova; pousar m10 sem a 2/2; ordenar Colaboradores alem das entradas; tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: m10 e 2/2 com RED de cada entrada; um pouso em comboio; lista do DP com as legadas sem titular; teto no contrato e no RELATO. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

### (c) Fatia 2/2

Inserção proposta após `app/docs/BACKLOG.md:3377`, antes de RECALCULO-APAGA-APROVACAO. Nome canônico conforme `CLAUDE.md:169` e `app/docs/PROMPTS.md:3848`.

```markdown
| COMPETENCIA-PAGA-UM-JUIZ | fatia 2/2: B2 transferencia, B3 publicador, B5 abandono; feriado do posto, municipio do posto e feriado por signal | COMPETENCIA-M10-OPCAO-A-V3-2112-0025; 1 volta de verificador; B1 novo estoura: reduzir ao que cabe ou saida (3), travas inteiras para ORDEM-CADASTRO-CELULA | RETIDA: conferencia diverge, teto estourado; aguarda corte; pouso unico m10+2/2 se mantido | 21/12 | [nao verificado]
```

**RELATO**, para cumprir o registro do teto exigido em `app/docs/CORTES.md:922`.

```text
COMPETENCIA-PAGA-UM-JUIZ: revisao ENTRADA-COM-APETITE-V2. Corte V3: 2 fatias, 1 volta de verificador cada, pouso unico. Conferencia diverge: cron gerar_celulas (gerar_celulas.py:321,345) e cron lavrar_foto_folgas (folgas.py:174,231) deixam B1 residual. Teto estourado: reduzir ao que cabe ou saida (3); parte de travas inteira para ORDEM-CADASTRO-CELULA; B4 lista DP. Retorna ao chat. [nao verificado]
```

### (d) Lista do DP

Comando específico de inventário das legadas sem titular [nao verificado].

A menor saída existente é reutilizar as consultas da pauta, em leitura:

1. Selecionar todas as cabeças não canceladas, inclusive feitas, com `ancora_tipo='competencia'`, `pai__isnull=True` e as marcas `[FOLGA NAO DEFINIDA - EXPORTADA]` ou `[FOLGA NAO DEFINIDA - PAGA FORA DO SISTEMA]`. `app/pautas/models.py:60-64` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-126` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:29-30,145-148`
2. Reutilizar `cabeca.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-162`
3. Selecionar os itens sem `col<ID>` explícito e sem outra prova de identidade histórica. Usar a separação dos itens e dias já presente no comando. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:157-162`
4. Entregar PK da cabeça, PK da filha, âncora, criação e texto/dias ao DP. `app/pautas/models.py:83-104`

O `--dry` existente mede o beco corrente e mostra o texto que seria pautado. A consulta das pautas existentes é necessária para inventariar o estoque histórico. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`

Lista efetiva e cardinalidade [nao verificado].

## 4. Brief do construtor_m10

**Despacho retido pelo teto estourado.** A minuta abaixo documenta o contrato solicitado das dez entradas, condicionado à decisão sobre o destino da obra. `x_1_aval_v3.txt:4,7`

PAPEL: construir  
AGENTE: Codex construtor  
BASE: HEAD da `wt-codex-competencia-paga-um-juiz-195854`.

Prova obtida em leitura:

```text
$ git -C /home/ronald/wt-codex-competencia-paga-um-juiz-195854 rev-parse HEAD
f309e69d14c3995d5860419b4f8980311a88d729
```

Coincide com o commit registrado em `app/docs/RELATO.md:812`. A worktree será referenciada como `wt-m9` neste laudo.

ARQUIVOS:

- `app/escala/folgas.py:620-688`
- `app/colaboradores/services/vinculo.py:199-277,352-366,478-493,608-780,1033-1071,1157-1177`
- `app/escala/services/cadastro_tipo.py:334-388`
- `app/ponto/services/declarar_dia.py:179-211`
- `app/escala/services/escala_auto_executor.py:118-153`
- `app/escala/signals.py:19-134`
- `app/ponto/services/cadastro_futuro.py:20-66`
- `app/folha/export.py:599-665`
- `wt-m9/app/ponto/portas/celula.py:272-293`
- `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`
- `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691,1035-1236`

DECISOES:

- Adquirir o conjunto completo de Empresas em PK crescente, na origem do atomic composto, antes das travas de vínculo e célula. Reutilizar `travar_entrega`. `app/folha/export.py:599-665`
- Reler filiações, alcance e objetos. Se o conjunto mudou, recompor o atomic antes da primeira escrita. `wt-m9/app/ponto/portas/celula.py:279-293`
- Cobrir os dois signals na origem da gravação, antes do UPDATE que precede o `post_save`. `app/escala/signals.py:19-35,87-134`
- Preservar D1, K9/K10 e o sentinela E2. `app/docs/RELATO.md:753,812` `wt-m9/app/folha/export.py:728-739`
- Deduplicar filhas correntes pela identidade estável, mantendo a cobertura e a idempotência. Encaminhar a identidade legada indeterminada à lista do DP. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`
- Respeitar o teto e o escopo literal do corte. `x_1_aval_v3.txt:4-5`

perguntas de lei: 0

### RED de cada entrada

| RED | Motivo certo do vermelho na m9 |
|---|---|
| R1 — salvar calendário | Trava de vínculo/célula antes de Empresa. Exercitar calendário multiempresa. `app/escala/folgas.py:667-688` |
| R2 — trocar calendário | UPDATE antes de Empresa. Exercitar também o atomic da aplicação em lote. `app/colaboradores/services/vinculo.py:488-493` `app/escala/views.py:642-655` |
| R3 — fechar vigência | UPDATE em lote precede Empresa. `app/colaboradores/services/vinculo.py:668-692` |
| R4 — reabrir vigência | UPDATE da reabertura precede Empresa. `app/colaboradores/services/vinculo.py:757-780` |
| R5 — restaurar snapshot | Trava vínculos/células antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| R6 — propagar template | Aquisição durante o percurso, inclusive titulares com células futuras e vinculados encerrados. `app/escala/services/cadastro_tipo.py:342-372` |
| R7 — declarar folga | Trava Colaborador antes da relavra. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:353-360` |
| R8 — desfazer ESCALA-AUTO | Ramo de remoção do vínculo futuro trava vínculo/célula antes de Empresa. `app/escala/services/escala_auto_executor.py:144-148` `app/colaboradores/services/vinculo.py:1168-1177` |
| R9 — executor de vínculo | Os fechamentos anteriores ficam sem alvos e o suplemento futuro ainda recebe célula sob trava antes de Empresa. `app/colaboradores/services/vinculo.py:244-249,271-277,355-366` |
| R10a/b — signals de vigência e âncora | Exercitar separadamente os dois `post_save` dentro do ato que grava o vínculo. `app/escala/signals.py:34-83,86-134` |
| R11 — imputação pelo nome | Nome reutilizado por terceiro, renomeação e homônimo. Exigir cobertura corrente, idempotência por ID e fotografia das legadas intacta. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178` |

Os REDs de concorrência devem usar PIDs distintos, barreiras determinísticas e `pg_blocking_pids`, reutilizando o molde da m9. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072`

Além dos REDs acima, os dois crons demonstrados no item 1 impedem despachar o contrato como fechado. `app/config/crons.py:466-467`

### Mutantes

- Omitir individualmente a antecipação em R1–R10, inclusive cada signal. Cada RED correspondente deve morrer.
- Adquirir Empresas em ordem decrescente ou uma por vez durante a iteração.
- Suprimir a releitura ou adquirir Empresa recém-descoberta depois das travas inferiores.
- Restaurar a imputação legada por nome atual.
- Reintroduzir a trava adicional de Colaborador sem cobrança viva, pelo mutante existente `regen_trava_sem_cobranca`.

`app/folha/export.py:599-665` `app/chamados/tests/e4b_c7_mutantes.py:155` `app/ponto/tests/test_e4b_c5_sem_banco.py:1503-1506` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178`

Preservar o selo E2 de dois callbacks, sentinela da Empresa correta e teto de quatro consultas. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

```text
LEI-AKITA: origem=folgas.py+vinculo.py+cadastro_tipo.py+declarar_dia.py+escala_auto_executor.py+escala/signals.py+pauta_folga_nao_definida_exportada.py, testemunha=travar_entrega+K9/K10+identidade col<ID>, RED=R1-R11, quem-mais-le=cadastro_futuro.py+celula.py, juizes novos=0, padrao=juiz unico
```

Padrão cadastrado em `app/docs/GLOSSARIO.md:12`. Formato obrigatório em `CLAUDE.md:59-64`.

### Paralelismo da 2/2

**Construção em série na mesma worktree**, caso o novo corte mantenha o comboio. As fatias cruzam `vinculo.py`, `celula.py` e as respectivas guardas. A regra de arquivos em comum determina um construtor por vez. `app/docs/PISTA.md:48-54` `app/docs/CORTES.md:704,709`

A leitura e preparação do brief da 2/2 podem ocorrer em paralelo. A construção seria sobre o commit da m10 certificada, seguida da certificação da árvore conjunta e de um único pouso. `CLAUDE.md:162-174` `x_1_aval_v3.txt:3` [nao verificado]

Resultados dos REDs, mutantes e suíte conjunta [nao verificado]. [nao verificado]

---

Conferência somente em leitura. A identidade Git do vivo pelo hash informado está [nao verificado], pois a cópia fornecida não possui metadados Git acessíveis. O HEAD da m9 foi comprovado.

Na exploração houve uma janela solicitada ao `sed` de 170 linhas, com exibição limitada a 120, em `app/escala/folgas.py:260-429`, sem justificativa prévia. Nenhum arquivo foi alterado.

## 21/12 00:24 · sessao 4c0c03801bae · - · - · origem=Ronald (tmux)

**Diverge por entrada residual de B1.** O cron `gerar_celulas` percorre os colaboradores por PK dentro de uma transação única. Na m9, cada regeneração adquire a respectiva Empresa. Pode adquirir E3 antes de E2 e entrar em espera circular com o calendário m10, que adquire E2 antes de E3. `app/ponto/management/commands/gerar_celulas.py:306-352`, `app/config/crons.py:467`, wt-m9 `app/ponto/portas/celula.py:272-293`. Isso aciona o teto do V3. Incidência em produção [nao verificado].

- **Leis:** zero lei nova, conforme L-117 e o corte literal Ronald. Alterações de ordem e releitura dispensam `!`. O ciclo residual impede pouso pelo PRINCIPIO. `app/docs/LEIS.md:140`, `CLAUDE.md:162-192,207-211`.
- **B4:** retirar somente a associação pelo nome atual, preservando deduplicação pela chave `col<ID>`. Emitir os dias correntes sem cobertura por ID explícito, com segunda execução idempotente. A identidade histórica indeterminada segue ao DP. Pode haver trabalho administrativo adicional quando a legada e a nova filha dizem respeito à mesma pessoa e dia. Preservar os registros antigos integralmente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`, wt-m9 mesmo arquivo `:145-203`. Alterar o teste m9 que exige reconhecer o dia antigo pelo nome (`app/folha/tests/test_consumidores_competencia_paga.py:672-690` da wt).
- **Lista DP:** consulta existente `Pauta.objects.nao_canceladas()` por âncora de competência e pelas duas marcas da m9, seguida de `ja.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`. Enumerar todas as cabeças e itens sem ID expresso, inclusive feitos. Campos disponíveis `app/pautas/models.py:60-64,83-104`. O `--dry` gera o beco corrente e a tela DP limita resultados. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`, wt-m9 mesmo arquivo `:145-162`, `app/pautas/views.py:29-68`. Comando dedicado ao inventário [nao verificado].
- **F1:** `materializar_turnos` permanece uma lacuna semântica do novo cadastro K10. O mesmo comando já permite a escrita no vivo quando inexiste TXT ou holerite publicado. É avulso sob ordem, mas sua classificação deve respeitar a obrigação de migração integral. `app/ponto/management/commands/materializar_turnos.py:37-48`, `app/config/crons.py:1514`, `app/docs/BACKLOG.md:2552`, `app/docs/CORTES.md:652`.

HEAD da worktree real m9 confirmado por `git rev-parse HEAD`, `f309e69d14c3995d5860419b4f8980311a88d729`, também registrado em `app/docs/RELATO.md:812`.

## 21/12 00:22 · sessao 39755979bc2c · - · - · origem=Ronald (tmux)

**Diverge.** O V3 acolhe os três apontamentos do x_2, porém seu comboio deixa entradas adicionais:

- Cron `gerar_celulas`, diário às 05:50. Percorre colaboradores por PK dentro do mesmo atomic, podendo adquirir E3 antes de E2, enquanto a m10 possui E2 e espera E3. `app/config/crons.py:467` `app/ponto/management/commands/gerar_celulas.py:321-325,345-352` `wt-m9/app/ponto/portas/celula.py:279-290`
- Cron `lavrar_foto_folgas`, diário às 05:47. Adquire vínculo antes da regeneração, enquanto o calendário corrigido adquire Empresa antes do vínculo. `app/config/crons.py:466` `app/escala/management/commands/lavrar_foto_folgas.py:163-171` `app/escala/folgas.py:175-177,231-234,308-314` `wt-m9/app/ponto/portas/celula.py:279-290`
- `trocar_plantao` e `permutar_plantoes` adquirem colaboradores e células antes de pedir Empresa pela edição, criando ciclo com edição autônoma. `app/ponto/portas/celula.py:872,886,907,1160,1180,1237` `wt-m9/app/ponto/portas/celula.py:726-736,896,910,932,1185,1205,1262`. Chamadores em produção [nao verificado].
- Aplicação de calendário em lote compõe várias trocas dentro de um atomic. A correção por vínculo isolado deixa aquisição intercalada de Empresas. `app/escala/views.py:611,625,642-655`
- Correção retroativa e reparentar folgas chegam ao suplemento futuro sem antecipar Empresa. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` `app/escala/folgas.py:562-575` `app/escala/management/commands/reparentar_folgas.py:22-34` `app/ponto/services/cadastro_futuro.py:52-66`

Serializar a transferência em B2 também exige tratar a janela em que uma porta lê E3, a transferência para E2 confirma, a porta adquire E3 e depois tenta E2. A edição, regeneração autônoma e reversão da m9 têm essa aquisição tardia. `wt-m9/app/ponto/portas/celula.py:279-290,726-736,1381-1389`

Os dois crons constituem regressões estruturais suficientes para bloquear o comboio e estourar o teto. Incidência em produção [nao verificado].

Dieta de leitura: houve uma chamada `sed -n '260,429p' app/escala/folgas.py | head -n 120`, com 120 linhas apresentadas, embora o intervalo solicitado ao `sed` excedesse o limite. Nenhum arquivo alterado.

## 21/12 00:21 · sessao c4a3e61bf9d3 · - · - · origem=Ronald (tmux)

Minutas e referências enviadas ao agente principal.

- HEAD da m9 confirmado como `f309e69d14c3995d5860419b4f8980311a88d729`, coincidente com `app/docs/RELATO.md:812`.
- Identidade Git da cópia viva [nao verificado].
- ESTADO proposto com 295 caracteres, incluindo a divergência e espaços externos. `bin/backlog_estado.py:22,47-59`
- Fatia 2/2 retida, com nome canônico, após `app/docs/BACKLOG.md:3377`.
- Construção em série na worktree da obra, condicionada ao novo corte. `app/docs/CORTES.md:704,709` `app/docs/PISTA.md:48-54`

Nenhum arquivo alterado.

## 21/12 00:15 · sessao ec75d14ec6f7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: voltar ao chat para fechar o alcance residual de B1 e condicionar o pouso das fatias | onde: app/ponto/services/cadastro_futuro.py:32

## 1. Alcance do corte V2

O V2 corrige a omissão do reabrir vigência e explicita o destino dos cinco bloqueios da m9. A divisão é auditável, mas ainda deixa inversões de trava fora das bordas nomeadas. `app/docs/RELATO.md:2` `app/ponto/services/cadastro_futuro.py:30-33`

### As cinco famílias

| Origem | Conferência no vivo |
|---|---|
| Salvar calendário | Trava vínculo e célula antes da regeneração. `app/escala/folgas.py:667-688` |
| Trocar calendário | Grava vínculo antes da sincronização. `app/colaboradores/services/vinculo.py:488-493` |
| Fechar vigência | UPDATE anterior à regeneração. `app/colaboradores/services/vinculo.py:668-692` |
| Reabrir vigência | **Confere.** `reabrir_vigencia_impossivel` pertence à mesma família do fechamento. `app/colaboradores/services/vinculo.py:702,757-780` |
| Restaurar snapshot | Trava vínculo e célula antes de regenerar. `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | Percorre vínculos, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:342-372` |

### B1 fora da m10

Os três caminhos destinados à fatia seguinte têm inversões demonstráveis.

| Caminho | Evidência no vivo |
|---|---|
| Feriado do posto | Grava vínculo e alcança regeneração futura. `app/colaboradores/services/feriado_do_posto.py:364-372` `app/colaboradores/services/vinculo.py:928-952` |
| Município do posto | Ato composto percorre vínculos em ordem de colaborador. `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998` |
| Feriado por signal | Seleciona células sob trava antes de entrar na regeneração. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:30-33,52-66,94-96` |

O terceiro caminho reproduz a família do B1 diretamente. Na m9, a regeneração pede Empresa enquanto a edição pode possuir Empresa e esperar célula. `wt-m9/app/ponto/portas/celula.py:279-293,726-761`

**Há ainda outras bordas fora das cinco famílias e dos três caminhos:**

- Declaração de folga adquire Colaborador antes de alcançar a regeneração, permitindo ciclo Empresa × Colaborador. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:305-314,353-360`
- Desfazer ajuste da ESCALA-AUTO pode travar célula antes da regeneração. `app/escala/services/escala_auto_executor.py:144-148` `app/colaboradores/services/vinculo.py:1168-1177`
- O executor de vínculo pode chegar ao suplemento futuro mesmo quando o fechamento anterior não encontra alvos. Precisa entrar no censo de origens. `app/colaboradores/services/vinculo.py:198-205,244-249,271-277,355-366`
- Os signals de vigência e âncora também precisam ser classificados. `app/escala/signals.py:34-83,86-134`

Logo, a exaustividade das origens de B1 **diverge**. A incidência efetiva em produção está [nao verificado].

## 2. Divisão e possibilidade de pouso [nao verificado]

| Bloqueio | Parecer |
|---|---|
| B1 | Cabe uma m10 auditável pelas seis entradas nomeadas. Restam as bordas acima. `app/docs/RELATO.md:2` |
| B2 | A antecipação de Empresa preserva a possibilidade de transferência depois da releitura, porque a transferência escreve sob trava de Colaborador. `app/colaboradores/services/colaborador.py:84-91,152-161` |
| B3 | Permanece a aquisição tardia de Empresas pelo publicador da m9. `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147` |
| B4 | A lista ao DP é saída existente. A inferência automática pelo nome atual ainda constitui defeito estrutural na m9. `app/docs/CORTES.md:922` `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:165-178` |
| B5 | Continua possível consultar K10 pela empresa da seleção anterior. `wt-m9/app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |

### A m10 pode piorar o estado?

**Sim, existe um contraexemplo estrutural.** Considere a antecipação das Empresas 2 e 3 em ordem crescente.

1. O calendário m10 possui E2 e espera E3.
2. O publicador m9 possui E3 pela seleção inicial. [nao verificado]
3. Após reler um titular transferido para E2, o publicador solicita E2. [nao verificado]
4. Forma-se espera circular entre Empresas.

O novo encontro decorre da antecipação multiempresa e da aquisição tardia do publicador. `app/escala/folgas.py:667-688` `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:139-145`

Existe situação equivalente entre template e município do posto, cuja ordem de percurso ainda pode produzir aquisição decrescente de Empresas. `app/escala/services/cadastro_tipo.py:342-356` `app/colaboradores/services/vinculo.py:989-998`

Além disso, o publicador **vivo** carimba o lote diretamente no atomic final. A m9 introduz as travas responsáveis por B3. Portanto, pousar a candidata m9+m10 levaria essa regressão ao vivo. `app/holerite/management/commands/processar_lote_holerite.py:124-131` `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147`

**Parecer de pouso:** a m10 pode ser construída e certificada como candidata em sua worktree, após o acerto do corte. O pouso isolado está bloqueado pelo PRINCIPIO. `CLAUDE.md:162-170` [nao verificado]

### B4 e a saída existente

O item (3) da ENTRADA-COM-APETITE-V2-2012-1905 diz literalmente:

> CABE NA ORIGEM? vira CABE EM SAIDA QUE JA EXISTE?: lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.

`app/docs/CORTES.md:922`

A saída administrativa está autorizada. Para concluir B4, é preciso demonstrar que as legadas encaminhadas ao DP ficam livres da imputação automática por nome atual e que a cobertura da pauta é preservada. A lista isolada ainda permite os contraexemplos da m9. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:155-178`

## 3. Lei viva e necessidade de `!`

- **L-117:** confere. O corte Ronald resolve literalmente a precedência entre as obras. Zero lei nova necessária. `app/docs/LEIS.md:140` `CLAUDE.md:207-211`
- **PARADA 2:** a antecipação de travas no código dispensa `!`. Alteração de dados de escala ou vínculo, gravado de exportada ou motor exige `!`. `CLAUDE.md:189-192`
- **PRINCIPIO:** bloqueia pouso com regressão, bug provado no caminho ou PRONTO incompleto. Os contraexemplos acima impedem o pouso isolado. `CLAUDE.md:162-174` [nao verificado]
- **MENOS-E-MAIS:** confere reutilizar a trava existente e encaminhar a identidade histórica indeterminada ao DP. `CLAUDE.md:175-180` `app/folha/export.py:599-665`
- **D1:** preservar a ausência de trava adicional de Colaborador na regeneração sem cobrança viva. A decisão está no RELATO vivo em `:753`. `app/docs/RELATO.md:753`

A intervenção da m10 deve mudar a ordem de aquisição e a releitura dos objetos, preservando as escritas de vínculo já existentes. `app/colaboradores/services/vinculo.py:488-493,668-692,757-780` `CLAUDE.md:189-192`

## 4. Textos prontos para registro

Minutas para registrar a divergência e, após o acerto, liberar a construção. `CLAUDE.md:204-225` `app/docs/RELATO.md:2`

### (a) BACKLOG — célula ESTADO

`app/docs/BACKLOG.md:2552`. **295 caracteres**, contando os dois espaços externos. A célula é a terceira, conforme `bin/backlog_estado.py:47-59`.

```text
LU2-06 16/11: comp 10 emp2/3/4 PAGA (admin, trilha, desfazivel). Pouso apos espinha chamados/models.py:364 e fio.py:815; tela+sombra 1.134/620. V2: m10 B1 e fatia 2/2, 1 volta de verificador cada. Estourou: reduzir ao que cabe ou saida item (3). B4 lista DP. Aguarda acerto; sem pouso isolado.
```

### (b) CORTES.md

Linha seguinte a `app/docs/CORTES.md:922`, no formato de `:394-395`, com o literal do x_1 e resultado desta conferência.

```markdown
| **COMPETENCIA-M10-OPCAO-A-V2-2112-0010** | 2026-12-21 00:10 | conferencia diverge: B1 residual e risco de pouso isolado; aguarda acerto e reconferencia | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-V2-2112-0010 -- corte Ronald; substitui inteiro o COMPETENCIA-M10-OPCAO-A-2012-2120, corrigido pela conferencia_m10 (PAREI do topo, 21:30; laudo logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10/r.md). Resposta: (b), em pedacos auditaveis. Segue (A) da lei: COMPETENCIA-PAGA-UM-JUIZ: a COMPETENCIA-PAGA-UM-JUIZ antecipa so a aquisicao da Empresa antes de vinculo e celula, com releitura; a ordenacao integral dos Colaboradores fica na ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), que herda as bordas prontas e nao as refaz. Nao responde: MAPA-TRAVAS (BACKLOG.md:2216, mapeia a ordem global, nao a precedencia entre as duas obras). Fatia m10: so o B1 (espera circular) nas 5 origens do contrato_m10 mais o reabrir vigencia (vinculo.py:757-780, mesma familia do fechar). Teto: 1 volta de verificador. Fatia seguinte (k/N, propria): B2 transferencia, B3 publicador e B5 abandono nas bordas que a conferencia achou, e os 3 caminhos sem resposta (feriado do posto, municipio do posto, feriado por signal), cobertos ou excluidos com fundamento. Teto: 1 volta de verificador. O B4 (identidade legada sem titular) e caso de saida que ja existe: as legadas sem titular vao a lista do DP (ENTRADA-COM-APETITE-V2-2012-1905 item 3), sem fatia. Estourado qualquer teto, o laco so escolhe entre reduzir ao que cabe ou encerrar pela saida do item (3). PROIBIDO: lei nova; ordenar Colaboradores alem das origens; tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: m10 com RED de cada origem e do reabrir; fatia seguinte registrada com os tetos; lista do DP com as legadas sem titular; tetos no contrato da obra e no RELATO. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

### (c) Fatia seguinte

Proponho **2/2** para as duas fatias deste corte. Nome canônico na primeira coluna e numeração na descrição, conforme `app/docs/PROMPTS.md:3848`.

```markdown
| COMPETENCIA-PAGA-UM-JUIZ | fatia 2/2: B2 transferencia, B3 publicador, B5 abandono; feriado do posto, municipio do posto e feriado por signal cobertos ou excluidos com fundamento; conferir B1 residual das demais origens | COMPETENCIA-M10-OPCAO-A-V2-2112-0010; teto 1 volta de verificador; estourado, reduzir ao que cabe ou saida item (3) | REGISTRADA, aguarda m10 e acerto do alcance; pouso condicionado a certificacao das bordas | 21/12 | [nao verificado]
```

Inserir junto às linhas de fatias em `app/docs/BACKLOG.md:3373-3377`, mantendo o mesmo identificador na raia PRODUTO. A execução vem depois da m10 e antes de liberar a ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:9,2217`

### (d) Lista ao DP

Reutilizar as consultas existentes da pauta:

- Seleção de cabeças não canceladas por competência, âncora e marcador. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140`
- Seleção das filhas pela consulta `ja.respostas.nao_canceladas().filter(remetente_departamento='ti', destinatario_departamento='dp')`, considerando as duas marcas da m9. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-162`

Percorrer todas as cabeças pertinentes, inclusive feitas, e encaminhar os itens legados sem `col<ID>` e sem titular demonstrável. Campos da lista: PK da cabeça, PK da filha, âncora, criação, texto e dias. `app/pautas/models.py:60-64,83-104`

O `--dry` atual inventaria o beco corrente e não todas as legadas. Comando específico de inventário B4 [nao verificado]. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-129`

A lista efetiva e sua cardinalidade estão [nao verificado].

### RELATO

```text
COMPETENCIA-PAGA-UM-JUIZ: revisao ENTRADA-COM-APETITE-V2. Corte V2 divide m10 B1 e fatia 2/2, cada qual com teto de 1 volta de verificador; B4 lista DP. Conferencia diverge por B1 residual e interacao com B3. Retorna ao chat para acerto do alcance e condicao de pouso. [nao verificado]
```

`app/docs/CORTES.md:922` `app/docs/RELATO.md:2`

## 5. Brief do construtor_m10

**Despacho condicionado à reconferência verde do corte.** `CLAUDE.md:220-225` [nao verificado]

PAPEL: construir  
AGENTE: Codex construtor  
BASE: HEAD da `wt-codex-competencia-paga-um-juiz-195854`, `f309e69d14c3995d5860419b4f8980311a88d729`, conferido por `git rev-parse HEAD`. O commit da m9 consta em `app/docs/RELATO.md:812`.

ARQUIVOS:

- `app/escala/folgas.py:620-688`
- `app/colaboradores/services/vinculo.py:478-493,608-692,702-780,1033-1071`
- `app/escala/services/cadastro_tipo.py:334-372`
- `app/ponto/services/cadastro_futuro.py:20-66`
- `app/ponto/portas/celula.py:272-293` (m9)
- `app/folha/export.py:599-665`
- `app/folha/tests/test_consumidores_competencia_paga.py:1035-1236` (m9)

DECISOES:

- Adquirir todas as Empresas pertinentes ao ato composto, em PK crescente, antes de vínculo e célula. Reutilizar `travar_entrega` e seu registro transacional. `app/folha/export.py:599-665`
- Reler filiação e objetos após aquisição. Se o conjunto de Empresas mudou, recompor o atomic inteiro antes das escritas. Aquisição tardia recria a inversão. `wt-m9/app/ponto/portas/celula.py:272-293`
- Preservar D1. `app/docs/RELATO.md:753`
- Limitar a mudança às cinco famílias e à reabertura autorizadas. A ordenação integral dos Colaboradores pertence à ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2217`
- Preservar K9, K10, escritores e selos existentes. `wt-m9/app/folha/services/competencia_paga.py:52-69` `wt-m9/app/folha/export.py:728-739`
- Registrar a candidata e seu saldo antes de qualquer pouso. `CLAUDE.md:162-174` [nao verificado]

perguntas de lei: 0

### REDs propostos

| RED | Motivo certo do vermelho na m9 |
|---|---|
| R1 — salvar calendário multiempresa | Vínculo ou célula travados antes de completar o conjunto de Empresas. `app/escala/folgas.py:667-688` |
| R2 — trocar calendário | UPDATE do vínculo precede Empresa. `app/colaboradores/services/vinculo.py:488-493` |
| R3a — fechar vigência | UPDATE do fechamento precede Empresa. `app/colaboradores/services/vinculo.py:668-692` |
| R3b — reabrir vigência | UPDATE da reabertura precede Empresa. `app/colaboradores/services/vinculo.py:757-780` |
| R4 — restaurar snapshot | Seleção travada de vínculo/célula precede Empresa. `app/colaboradores/services/vinculo.py:1053-1071` |
| R5 — propagar template | Início da regeneração antes de completar o conjunto de Empresas, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:342-372` |

Usar concorrência real, com PIDs distintos e prova da espera por `pg_blocking_pids`. Exercitar Empresa × célula contra a edição de feriado e Empresa × vínculo contra o plano de folgas. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:1035-1072` `app/escala/views_plano_folgas.py:115-124`

### Mutantes

- Omitir a antecipação individualmente em cada uma das seis entradas. Cada RED correspondente deve morrer.
- Adquirir Empresas em ordem decrescente ou parcialmente durante a iteração.
- Suprimir a releitura e reutilizar a filiação anterior.
- Reintroduzir aquisição tardia de Empresa após vínculo/célula.
- Reintroduzir a trava adicional de Colaborador na frota sem cobrança, com o mutante existente `regen_trava_sem_cobranca`.

`app/folha/export.py:599-665` `app/chamados/tests/e4b_c7_mutantes.py:155` `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`

Preservar o selo E2 da m9: exatamente dois callbacks, sentinela da Empresa correta e teto de quatro consultas dos callbacks. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`

```text
LEI-AKITA: origem=folgas.py:620-688+vinculo.py:478-780,1033-1071+cadastro_tipo.py:334-372, testemunha=folha/export.py:599-665 e K9/K10 da m9, RED=R1,R2,R3a,R3b,R4,R5, quem-mais-le=cadastro_futuro.py:20-66+celula.py:272-293, juizes novos=0, padrao=juiz unico
```

Padrão existente em `app/docs/GLOSSARIO.md:12`.

**PRONTO da m10:** seis REDs pelo motivo certo, mutantes mortos, D1 e E2 preservados, uma volta de verificador dentro do teto, candidata guardada e saldo registrado. Execução dos testes, mutantes e inteira [nao verificado]. [nao verificado]

---

Conferência realizada em leitura. O vivo corresponde à cópia fornecida pelo hash, cuja identidade Git está [nao verificado]. O HEAD da worktree m9 foi confirmado. Na exploração houve duas janelas acima do limite solicitado, de 145 e 149 linhas, e uma sobreposição em `app/docs/RELATO.md:745-752`. Nenhum arquivo foi alterado.

## 21/12 00:13 · sessao 55f9e2f8110f · - · - · origem=Ronald (tmux)

**Diverge quanto à exaustividade de B1 e ao pouso isolado da m10.** [nao verificado]

- Reabrir vigência existe e pertence à família do fechamento. Ambas escrevem o vínculo no atomic antes do suplemento de regeneração. `app/colaboradores/services/vinculo.py:668-692,757-780`
- As cinco origens estão confirmadas. `app/escala/folgas.py:667-688` `app/colaboradores/services/vinculo.py:488-493,668-692,1053-1071` `app/escala/services/cadastro_tipo.py:342-372`
- Os três caminhos adiados conservam aquisição tardia de Empresa. O signal de feriado é suficiente para demonstrar B1 fora da m10, quando há célula futura gerada e vínculo aplicável. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:30-33,52-66,94-96` `m9/app/ponto/portas/celula.py:279-293,726-761`
- Outras bordas exigem classificação. A declaração de folga adquire Colaborador antes de Empresa, permitindo ciclo E×Colaborador. O desfazer da ESCALA-AUTO adquire célula antes da regeneração, permitindo ciclo E×célula. `app/ponto/services/declarar_dia.py:188-193` `app/escala/folgas.py:305-314,353-360` `app/colaboradores/services/vinculo.py:1168-1177` `app/escala/services/escala_auto_executor.py:144-148`
- Antecipar Empresas em ordem crescente no template pode introduzir uma inversão E×E com a alteração do município, que percorre vínculos pela ordem dos colaboradores. A correção isolada precisa demonstrar ausência de regressão antes de pousar. `app/escala/services/cadastro_tipo.py:342-356` `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998`
- A worktree m9 tem HEAD `f309e69d14c3995d5860419b4f8980311a88d729`. A diferença de implementação é verificável na guarda anterior ao atomic do vivo e na aquisição de Empresa dentro do atomic da m9. `app/ponto/portas/celula.py:248-267` `m9/app/ponto/portas/celula.py:272-293`

Incidência em produção [nao verificado]. Nenhuma escrita realizada. Uma janela de exploração de `app/escala/signals.py:1-145` ultrapassou o limite de aproximadamente 120 linhas informado.

_5999 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
