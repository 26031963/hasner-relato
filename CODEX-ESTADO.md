# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 18:36** · publicado em **12/12/2026 18:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 18:36 · sessao 69422c0de09c · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: corrigir a leitura nas bordas, repetir a pré-verificação e colher novo APROVA-DIFF | onde: bin/orcamento_contexto.py:94

## BLOQUEIO

1. **A leitura na cauda perde a semântica de quebra de linha que a leitura integral tinha.** Em memória, com dois `compact_boundary` e terminadores mistos LF e CR, o leitor integral encontrou o piso `9` do último marco. O hook devolveu `5`, do marco anterior, porque o `split('\n')` fez dois registros separados por CR chegarem juntos ao parser. Em agentes, a troca também muda o que a regex enxerga. Na sonda, um `<task-id>` e um `<status>` em registros distintos casaram através do CR e deram `[]`, embora a leitura com quebras normalizadas devolvesse `['a2222222']`. Isso contraria a preservação do resultado para o arquivo que cabe inteiro. Ocorrência no harness real **[nao verificado]**. `bin/orcamento_contexto.py:278–302,305–314,342–348`, `bin/disjuntor.py:515–522`

2. **O tamanho observado limita os bytes, mas os leitores aceitam uma leitura incompleta como prova.** Em memória, o arquivo cresceu entre o `tell()` e o `read()`. O tamanho observado terminava no meio de `a2222222`, e `agentes_sem_entrega` devolveu `['a222222']`, um ID que nunca foi lançado. A regex já aceitava texto parcial, mas o novo limite fixa o corte mesmo quando o restante chega antes do `read()`. Em outra sonda, um truncamento após `tell()` fez `read()` entregar 123 dos 221 bytes observados, com `ini == 0`. O leitor devolveu o agente como vivo após perder a notificação de fim da janela observada. A função aceita a leitura curta sem sinalizar falha. Ocorrência real dessas corridas **[nao verificado]**. `bin/orcamento_contexto.py:89–94,300–302`, `bin/disjuntor.py:505–522`

## 1. Aval corrigido, por linha

| Linha | Veredito |
|---|---|
| **Cabeçalho / Obra** | **Parcial.** A obra está identificada no selo. A substituição do aval anterior, a posição 3 e a conferência contra o `PROXIMO.md` vivo constam dos anexos como rito, com execução **[nao verificado]**. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2`, `CLAUDE.md:196–203,213–218` |
| **MANTIDO** | **Parcial.** Os dois caminhos do hook usam a janela existente de 4 MiB. Os blobs dos três arquivos conferem com os prefixos do diff anexado. O archive sem `.git` deixa a ascendência e o conjunto total do commit **[nao verificado]**. O deploy `--sem-migrate` e a trava livre no pouso também ficam **[nao verificado]**. `bin/orcamento_contexto.py:65,84–94,296–302`, `bin/disjuntor.py:505–514`, `bin/deploy.sh:31,64` |
| **CORRIGIDO 1** | **Parcial.** Esta pré-verificação está entregue. O laudo fornecido registra o selo ajustado verde e a inteira verde. Os recibos dessas execuções, a pista3 e a bateria dos 14 selos neste SHA ficam **[nao verificado]**, sem bloqueio nesta leitura. `APROVA-DIFF` **ausente** no laudo fornecido. RSS do Stop após pouso e efeito no RELATO **[nao verificado]**. `CLAUDE.md:163–166,289–294`, `.claude/skills/cura-e-selos/SKILL.md:38–48`, `.claude/skills/raias-e-pouso/SKILL.md:67–72` |
| **CORRIGIDO 2** | **Parcial.** Acima da janela, retorna `None` e tenta registrar o motivo pela trilha existente. Dentro, as regex, a ordem e a deduplicação foram mantidas, com as regressões nas bordas descritas nos bloqueios. `bin/disjuntor.py:220–231,505–522` |
| **CORRIGIDO 3** | **Parcial.** O hook lê a cauda, o CLI lê inteiro, e `None` deixa `piso_pendente`. A regressão de terminadores pode registrar o piso de um marco anterior. `bin/orcamento_contexto.py:290–350,353–373,459–468`, `bin/hook_stop_fila1.py:1419–1427` |
| **CORRIGIDO 4** | **Entregue no selo.** O caso A mede e testa o **acréscimo** de `ru_maxrss` contra 49152 KiB antes de conferir `None`. O caso B exige só `a2222222`. O RED fornecido mostra acréscimo de 152448 KiB e `rc=2`. O GREEN é relatado pelo Opus. O vínculo independente dessas rodadas à base e ao SHA, e a proveniência `a78af99f9`, ficam **[nao verificado]**. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:73–105` |
| **ARQUIVOS / Commit** | **Entregues nos anexos.** Os três arquivos estão na cópia, e a mensagem tem os seis campos da LEI-AKITA. O vínculo da mensagem ao objeto Git fica **[nao verificado]**. `bin/disjuntor.py:494`, `bin/orcamento_contexto.py:84`, `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2`, `CLAUDE.md:58–66` |

## 2. Bordas dos dois leitores

| Borda | Resultado |
|---|---|
| **Exatamente 4 MiB** | `ini == 0`. Agentes examina todos os bytes. O piso examina todos os registros LF/CRLF, inclusive o primeiro. `bin/orcamento_contexto.py:65,89–94,296–302`, `bin/disjuntor.py:511–522` |
| **4 MiB + 1, corte em linha ou UTF-8** | Agentes devolve `None` antes de decodificar. O piso descarta o primeiro fragmento e devolve `None` para `clear`. Para `compact`, precisa de marco e primeiro turno legíveis na janela. Se o corte cair exatamente no começo da linha do marco, o descarte também leva o marco inteiro e o resultado é `None`. `bin/disjuntor.py:511–515`, `bin/orcamento_contexto.py:296–302,317–350` |
| **Arquivo crescendo** | O `read` para no tamanho observado. Com registros completos nesse ponto, a resposta vale para aquele recorte. Com lançamento escrito pela metade, há resposta afirmativa errada, como no bloqueio 2. `bin/orcamento_contexto.py:89–94`, `bin/disjuntor.py:515–522` |
| **Ausente, vazio, symlink** | Ausente ou symlink no componente final dá `None` nos dois. Vazio dá `[]` em agentes e `None` no piso. `O_NOFOLLOW` é aplicado ao componente final do caminho. `bin/orcamento_contexto.py:68–81,317–350`, `bin/disjuntor.py:505–522` |

## 3 e 4. Chamadores, leitores e escritores

- **Agentes em fluxo.** `agentes_sem_entrega` deriva a lista das marcas de lançamento e fim atribuídas ao harness na docstring. O escritor dessas marcas está **[nao verificado]**. `_guarda_clear` lê `None` como motivo vazio depois de checar DIFF/apply. Isso tira a parcela de agentes da guarda para armar, avançar ou liberar o `/clear`. `_disjuntor_contido` lê `None` como conjunto vazio e omite o recado `TaskStop`. O B1 do PreToolUse mede o JSONL do próprio agente e continua podendo negar ferramentas. `bin/disjuntor.py:494–522,604–630,4246`, `bin/hook_stop_fila1.py:1275–1285,1491,1521–1529,1561,1625–1632,1671,1715–1719`
- **O que o aval manda.** O CORRIGIDO 2 diz literalmente **“arquivo maior que _CAUDA_BYTES sem prova do prefixo devolve None (‘nao sei’) com motivo na trilha existente”**. A perda da guarda de agentes e do recado B1 vem do tratamento desse `None` pelos chamadores. O custo está escrito na docstring e no caso C do selo. `bin/disjuntor.py:500–514`, `bin/hook_stop_fila1.py:1282–1285,1715–1719`, `bin/tests/test_disjuntor_agentes_em_fluxo.sh:107–125`
- **Piso e pendência.** `_orcamento` chama `piso_do_ciclo` no Stop e no PreToolUse. Só um inteiro positivo consome `piso_pendente` e chama `registrar_piso`. Com `None`, o C1 ainda pode usar um piso de compact já registrado. Sem piso de compact, o C1 fica sem gatilho. O CLI usa os mesmos seletores de marco e turno e a mesma porta de escrita em `pisos.log`. `ultimo_piso` lê esse valor para `gatilho_tokens` e para o estado. `_orc_salva` grava a pendência em `orcamento_estado.json`, e `_orcamento` relê esse estado. `bin/hook_stop_fila1.py:1226–1243,1367,1381–1389,1411–1427,1645–1654,1887`, `bin/orcamento_contexto.py:236–270,305–373,398–403`, `bin/disjuntor.py:4486–4488`
- **Aviso da janela.** `agentes_sem_entrega` chama `trilha`, que apenda `AVISO` em `disjuntor.log`. O selo lê a mensagem. `disjuntor.ler` percorre o mesmo arquivo para outros eventos, e esse `AVISO` fica fora dos contadores. `bin/disjuntor.py:139,220–231,511–514,4423–4431`, `bin/tests/test_disjuntor_agentes_em_fluxo.sh:92–93`

## 5. Mecanismo

O diff acrescenta um leitor limitado pela janela existente e compartilha o parser entre a leitura integral e a cauda. Há um seletor de marcos, um seletor de primeiro turno e um escritor do piso. Os `except` dos dois chamadores já aparecem no lado antigo do diff fornecido. Sem segundo juiz, fallback, teto novo ou cursor introduzido. O cursor do B3 está fora dos trechos alterados. `bin/orcamento_contexto.py:65,84–94,236–245,278–373`, `bin/disjuntor.py:505–522,876,904–920`

## 6. FILA do Opus

| Fila | Classificação |
|---|---|
| **1. Dois marcos dentro da janela** | **Fila de cobertura.** O enchimento põe o primeiro marco do caso `p_compact_ultimo` fora da janela. O caso deixa `idx[0]` e `idx[-1]` indistinguíveis. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:56–65,142–145`, `bin/orcamento_contexto.py:342–348` |
| **2. RSS do piso** | **Fila de cobertura.** O selo mede memória em agentes e confere os resultados do piso. O CORRIGIDO 4 pede a medição no caso grande de agentes. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:73–93,127–145` |
| **3. Crescimento e descarte da primeira linha** | **Fila de cobertura dos mutantes listados.** O código limita o `read` e só descarta a primeira linha com `ini > 0`. A aceitação de um lançamento parcial é o defeito distinto do bloqueio 2. `bin/orcamento_contexto.py:89–94,296–302`, `bin/disjuntor.py:515–517` |
| **4. Aviso repetido** | **Fila.** Há tentativa de escrever um `AVISO` por chamada recortada, e os leitores percorrem a trilha. O aval pede o motivo nessa trilha. Volume real e rotação em produção **[nao verificado]**. `bin/disjuntor.py:220–231,511–514,4423–4431` |
| **5. Demais leitores** | **Fila condicionada ao RSS do Stop real**, como diz o aval 1615. `medir_contexto` e `ultima_fala` ainda leem até EOF após o seek. `inicio_do_transcript` e o B3 têm leituras próprias. Abaixo de 100 MB, registrar no BACKLOG. Acima, curar na obra antes de fechá-la. Resultado real **[nao verificado]**. `bin/orcamento_contexto.py:127–137,174–188,385–392`, `bin/disjuntor.py:904–920,2750–2763`, `.claude/skills/raias-e-pouso/SKILL.md:67–72` |

## 7. LEI-AKITA

**Completa nos seis campos.** A janela citada é a existente, `juizes novos=0` confere no escopo do diff, o RED identifica o selo, e `padrao=n/a (instrumento)` cabe na exceção escrita para instrumento sem código de negócio. O título da mensagem é mais amplo que o código. A frase “arquivo maior que a janela = None com trilha” vale para agentes. Um compact recortado com marco e turno na janela ainda pode produzir piso. A linha formal não certifica as bordas que falharam nesta leitura. `CLAUDE.md:58–66`, `app/docs/LEIS.md:146`, `bin/disjuntor.py:511–514`, `bin/orcamento_contexto.py:330–350`, `bin/tests/test_disjuntor_agentes_em_fluxo.sh:73–93`

## 12/12 18:36 · sessao 3ad46d3c38c3 · INTERVALO-SALDO-1212-1833 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao chat com fatia 2/? e retirar a rotulagem 1/2 da c34 | onde: x_texto_proposto.txt:2

1. **Saldo conferido.** A linha 49 é o saldo que o aval manda registrar. O texto proposto traz os oito itens, sem acréscimo nem omissão: escrita parcial do HPD e do modo, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. A correção de dados pelo DP é uma condição de execução pela porta existente, com os avais exigíveis. `x_aval.txt:1` · `x_laco_c33_numerado.md:49` · `x_texto_proposto.txt:2` · `CLAUDE.md:170`

2. **Entregas e donos.** A leitura estática não fecha nenhum dos oito itens por inteiro. O `save()` deriva o modo em memória e repassa `update_fields` ao ORM como recebeu. A guarda de cadastro já recusa meio par no HPD e valida a geometria dos pares escalares. O quadro já lista ocorrências de piso 60 e isola erros por tipo, mas a validação de forma para no primeiro erro e a geometria do estoque fica fora dessa leitura. `app/escala/models.py:817` · `app/escala/models.py:743` · `app/escala/models.py:353` · `app/escala/models.py:689` · `app/relatorios/pendencias.py:135`
   
   `PENDENCIAS-CAI-COM-SEMANAL-ILEGIVEL` já tem a queda do **GET de Pendências de Cadastro**, que é uma rota distinta do quadro do **Plano de Escalas**. É uma sobreposição no diagnóstico de CSV semanal legado. A O87 e a O270 cobrem, respectivamente, a guarda de geometria no cadastro e a indenização na faixa de 15. SDF e CCT têm destinos próprios na linha 48. Outros donos no BACKLOG vivo ficam [nao verificado]. `x_backlog_vivo.txt:2426` · `app/relatorios/views_pend.py:75` · `app/escala/views.py:121` · `app/docs/BACKLOG.md:1553` · `app/docs/BACKLOG.md:1740` · `x_backlog_vivo.txt:2886` · `x_laco_c33_numerado.md:48`

3. **Escopo da c34.** O acréscimo na descrição da linha existente registra fila e deixa a abertura do construtor para depois do pouso. Isso respeita o escopo técnico descrito para a c34, que cobre a escrita completa e o quadro do DP e deixa a escrita parcial de fora. A íntegra do contrato citado no brief e o pouso da c34 ficam [nao verificado]. `x_backlog_vivo.txt:2928` · `x_texto_proposto.txt:1` · `x_aval.txt:1` · `x_brief_c34.md:3` · `x_brief_c34.md:21` · `x_laco_c33_numerado.md:31` · `x_laco_c33_numerado.md:35` [nao verificado]

4. **Impedimento de registro.** A segunda coluna e o ID canônico estão corretos. O `N=2` está [nao verificado]. A regra manda usar `fatia 2/?` enquanto o total contratual estiver por demonstrar. Pelo mesmo motivo, retire “c34, que é a fatia 1/2” da proposta. Essa é a divergência que volta ao chat. `x_fatia_no_nome.txt:1` · `x_texto_proposto.txt:2` · `x_aval.txt:1`

5. **Medida e abertura.** O zero reportado às 18:31 vale para o recorte **modo fixo sem par escalar ou HPD**. Ele registra a ausência dessa configuração no recorte informado, mas não demonstra a incidência nem dispensa a cura de nenhum item. A contagem não mede escritas parciais nem divergência no sentido inverso, pausas curtas ou fora do turno, dias sem par em tipos com par em outro dia, erros de forma, CSVs, folgas ou a faixa de 15. Universo, método da sonda e incidência por classe ficam [nao verificado]. `x_aval.txt:1` · `x_laco_c33_numerado.md:10` · `x_laco_c33_numerado.md:49` · `app/escala/models.py:234` · `app/escala/models.py:580` · `app/escala/models.py:817`
   
   O cabeçalho literal `ENTRADA-DE-OBRA` fica [nao verificado]. Pela regra escrita, antes de abrir a cura é preciso responder **qual classe de defeito será corrigida e qual padrão existente a cura realiza**. A proposta deve identificar a origem, a autoridade lida, quem mais lê e o contraexemplo que vira RED. A abertura ainda depende do pouso da c34. Essas são condições para construir, enquanto o zero e a sobreposição de diagnóstico são observações para o registro. `x_laco_c33_numerado.md:25` · `CLAUDE.md:22` · `CLAUDE.md:58` · `CLAUDE.md:61` · `app/docs/LEIS.md:144` · `x_aval.txt:1`

## 12/12 18:36 · sessao 37b5014db5de · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: proteger a irmã na cascata da tranca, corrigir o recibo do upload de foto e completar o D1 | onde: app/chamados/models.py:2277 · app/api/foto_recebida.py:126 · app/chamados/models.py:3560

## BLOQUEIO

1. **A tranca de uma competência pode fechar a disputa de uma irmã pronta de outra competência.** A seleção da tranca parte das disputas com alguma pergunta no período e aceita C7. Uma irmã validada fora do período já é dada por morta pelo C6, mesmo com o plantio pendente. O ato passa `FECHOU_COMPETENCIA_TRANCADA`, e a porta só consulta a proteção quando `motivo_pedido is None`. Ao fechar, a disputa sai da seleção do Regularizar. A rota é herdada e o requisito de preservar a irmã alcançável continua parcial. O RED da c34 cobre cinco cenários, nenhum com essa combinação de competências. `app/chamados/services/competencia_trancada.py:119` · `app/chamados/services/competencia_trancada.py:174` · `app/chamados/services/competencia_trancada.py:232` · `app/chamados/juizes.py:1617` · `app/chamados/models.py:2277` · `app/chamados/services/fio.py:161` · `app/chamados/tests/test_a27_recusa_com_dono.py:524`

2. **O upload de foto pode gravar “Disputa auto-fechada” com a disputa aberta.** O novo `False` por irmã pronta é compatível com `pode_fechar() == True`. O chamador descarta esse retorno e grava a ocorrência. Executei o corpo real do upload em memória com a porta devolvendo `False` e confirmei a ocorrência `foto_recebida_fechou_disputa` com `fechada_em=None`. O comando de fatos e o S128 já usam o retorno efetivo. `app/chamados/models.py:2277` · `app/api/foto_recebida.py:118` · `app/api/foto_recebida.py:125` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/services/disputa_emissao.py:2312`

3. **D1 ainda pode cobrar D numa saída de D+1.** O nascimento só troca a data do texto se receber um único dia civil do leitor. Na origem `batida_sem_par`, o emissor formata o dia da célula, o texto de `orfao_14h` cobra a saída, e `ler_lampada=True` retorna `None` por definição. A ponta nominal sem lâmpada correspondente também conserva a data de entrada do texto. O RED nominal passa pela emissão com lâmpada e confere a batida real às 06:46 de 29/10 atribuída ao turno de 28/10. A origem efetiva de #51467 está [nao verificado]. `app/chamados/services/disputa_emissao.py:1123` · `app/chamados/services/disputa_emissao.py:1206` · `app/chamados/models.py:3560` · `app/chamados/models.py:4376` · `app/chamados/juizes.py:1062` · `app/chamados/tests/test_a27_recusa_com_dono.py:287`

## 1. Os dois bloqueios da c31

- **Irmã pronta — parcial.** O desvio pelo callback de outra pergunta e pelo `--apply` foi corrigido. O beco relê a proteção depois da trava e antes do S128. A porta final tem a mesma proteção. O RED dispara o `post_save` de outra pergunta, chama o comando e o S128 direto, cobre a recusa com via vazia e exige batida, materialização e `fechada_em` depois do POST. A cascata de tranca continua sendo o desvio do bloqueio 1. `app/chamados/signals.py:242` · `app/chamados/services/becos.py:59` · `app/chamados/models.py:2277` · `app/chamados/tests/test_a27_recusa_com_dono.py:524` · `app/chamados/tests/test_a27_recusa_com_dono.py:555`
- **D3 e medição — fechado no recorte da triagem.** O Vigia encontra o terminal legado validado, e o POST de supervisão relê a disputa aberta sob trava e grava a foto antes de limpar a projeção. O RED cobra total 1 e PK antes do POST, uma `REABERTURA` com texto, instantes e autor originais, e total 0 depois. Os controles cobrem lâmpada `True`, disputa fechada e dia trancado. A recuperação do acervo fora dessa porta fica na fila. `app/chamados/services/vigia_fio.py:871` · `app/chamados/juizes.py:1980` · `app/chamados/services/acoes_disputa.py:105` · `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/tests/test_a27_recusa_com_dono.py:607` · `app/chamados/tests/test_a27_recusa_com_dono.py:646`

## 2–3. Portas de fecho e duração da espera

| Entrada | O que a árvore prova |
|---|---|
| Callback e `fechar_becos_disputa --apply` | O callback chega ao beco por PK. O comando aplica aos classificados como fecháveis. No ato, ambos chegam à releitura sob trava antes do S128. A triagem do comando pode deixar um caso recém-liberado para a rodada seguinte, pois `AGUARDA_REGULARIZACAO` fica fora dos candidatos. `app/chamados/signals.py:245` · `app/chamados/management/commands/fechar_becos_disputa.py:40` · `app/chamados/management/commands/fechar_becos_disputa.py:62` · `app/chamados/services/becos.py:59` |
| Lote, validação e passivo | As caudas que tentam fechar convergem em `_fechar_disputa_se_quitada` e usam o booleano de `fechar`. A validação unitária só tenta essa cauda quando o inventário de prontas esvaziou. `app/chamados/services/materializacao.py:2318` · `app/chamados/services/materializacao.py:2527` · `app/chamados/services/validacao.py:859` · `app/chamados/services/passivo_validado.py:476` |
| S128 direto e cascatas ordinárias | O fecho da disputa consulta a proteção sob trava. Isso também vale para emissão, ausência, reconciliador, entrada sincronizada, upload e comando de fatos. No S128 direto, o carimbo de perguntas ocorre **antes** dessa decisão. O ramo pula resposta com texto sem lastro, mas pode consumir uma pronta legada com instante e texto vazio. O RED direto cobre a irmã com resposta válida. `app/chamados/services/disputa_emissao.py:2053` · `app/chamados/services/disputa_emissao.py:2210` · `app/chamados/services/disputa_emissao.py:2312` · `app/chamados/services/disputa_emissao.py:1329` · `app/chamados/services/materializacao.py:1268` · `app/chamados/reconciliador.py:775` · `app/ponto/services/entrada_sincronizada.py:64` · `app/api/foto_recebida.py:126` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/tests/test_a27_recusa_com_dono.py:537` |
| Tranca, desligamento e decisão administrativa | As três usam motivos explícitos e ficam fora da proteção. O desligamento tem RED próprio que exige fechar a muda e preservar a resposta julgada. A tranca tem o alcance misto descrito no bloqueio 1. `app/chamados/models.py:2277` · `app/chamados/models.py:2359` · `app/chamados/services/competencia_trancada.py:232` · `app/colaboradores/services/desligamento.py:205` · `app/chamados/tests/test_a27_recusa_com_dono.py:423` |

**Pode ficar aberta por tempo indefinido.** A guarda lê o inventário a cada tentativa e não tem prazo ou reagendamento. No caso nominal, o POST `regularizar_disputa` planta a última irmã e a cauda fecha se C7 liberar. Com duas recusas sem terminal ainda validadas, cada uma conta como irmã da outra. Reproduzi em memória a guarda devolvendo `True` quando só restam essas duas. Se as duas continuarem colidindo, repetir o POST conserva a espera. `app/chamados/services/materializacao.py:2388` · `app/chamados/services/materializacao.py:2412` · `app/chamados/services/materializacao.py:2500` · `app/chamados/services/fio.py:941` · `app/chamados/tests/test_a27_recusa_com_dono.py:555`

## 4. O que o Vigia mede

- **Universo e unidade.** Uma `PerguntaDisputa` por PK, com `via_resolucao='fato_ocupado'` e `materializada_em` preenchido, de todas as empresas do schema da rodada ou do recorte `--empresa`. Inclui validadas, fechadas, trancadas e sem resposta. Exclui do total somente a lâmpada estritamente `True` dentro desse universo. O total soma `False`, `None` e `outros`. A classificação de alcance usa a precedência fechada → trancada → sem resposta → corrigível. O mapa de identidade reaproveita a instância do colaborador e conserva todas as perguntas. `app/chamados/services/vigia_fio.py:877` · `app/chamados/juizes.py:736` · `app/chamados/juizes.py:1367` · `app/chamados/juizes.py:1980` · `app/chamados/management/commands/vigiar_fio_morto.py:173`
- **Zero e publicação.** A linha usa o resultado da leitura executada e o carimbo de frota guarda total e listas. O zero esperado está no carimbo e fora das chaves que disparam `--alarme`. Um `--empresa` sem IDs existentes também produz zero, porque o recorte fica vazio. A linha não publica quantos terminais foram examinados, portanto zero sozinho não distingue recorte vazio de todos os marcos confirmados. O zero em produção está [nao verificado]. `app/chamados/management/commands/vigiar_fio_morto.py:87` · `app/chamados/management/commands/vigiar_fio_morto.py:108` · `app/chamados/management/commands/vigiar_fio_morto.py:173` · `app/chamados/management/commands/vigiar_fio_morto.py:198` · `app/chamados/management/commands/vigiar_fio_morto.py:236` · `app/chamados/management/commands/vigiar_fio_morto.py:295`

## 5. Campos, escritores e leitores

| Campo | Origem, leitura e unidade |
|---|---|
| `data_evento`, `data_turno`, `data_conferida_em` | `gravar_dia_do_fato` atribui o dia do turno à pergunta de fato. Na conversa, a porta grava o dia civil do pedido. Fio compara o dia da pergunta com o do chamado, o plantio passa o dia do turno ao registrador, e o T1 atribui a batida ao turno que a reclama. A conferência humana grava um **instante**, lido pela guarda de divergência. `app/chamados/services/fio.py:85` · `app/chamados/services/fio.py:1067` · `app/chamados/models.py:3335` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:1702` · `app/chamados/services/materializacao.py:174` · `app/chamados/services/validacao.py:1111` · `app/ponto/turnos.py:3079` |
| `pergunta`, `motivo`, `origem_marco`, `celula`, `dna` e `ata` | O emissor fornece o texto, o motivo e a origem. O nascimento escreve o texto, usando a data **civil do marco** quando há papel único. O leitor cruza motivo e origem com o DNA da célula e a lâmpada da ata. O gerador escreve a geometria prevista e o cartório lavra a evidência. API e Fio exibem o texto gravado. `app/chamados/services/disputa_emissao.py:855` · `app/chamados/models.py:3553` · `app/chamados/juizes.py:1039` · `app/ponto/management/commands/gerar_celulas.py:36` · `app/ponto/services/cartorio.py:833` · `app/api/views.py:1136` · `app/templates/chamados/partials/modal_fio.html:163` |
| `timestamp`, `tipo`, `batida_id` oposta | O plantador deriva o instante com a geometria do turno. S148 lê tipo e distância em segundos, devolve o PK da oposta e para antes da criação na recusa. O registrador grava o instante e o tipo no sucesso. O materializador acrescenta o PK à mensagem da recusa de hora. `app/chamados/services/materializacao.py:777` · `app/chamados/services/materializacao.py:1746` · `app/ponto/registro_batida.py:158` · `app/ponto/registro_batida.py:213` |
| `via_resolucao`, `materializada_em/por`, `recusa_motivo`, `autor_user` | `carimbar` escreve via, instante e autor pela projeção, após a lâmpada. `_carimbar_recusa` escreve o motivo e chama `nota` com o autor da ocorrência. O catálogo, o recibo, a proteção, o Vigia e a reabertura leem esses campos conforme o ato. `app/chamados/models.py:3664` · `app/chamados/models.py:3707` · `app/chamados/models.py:3788` · `app/chamados/services/materializacao.py:979` · `app/chamados/services/materializacao.py:1933` · `app/chamados/services/materializacao.py:2412` · `app/chamados/catalogo/recusa.py:96` · `app/chamados/services/nota.py:88` · `app/chamados/juizes.py:1997` |
| `resposta_colab`, `respondida_em`, `validada_em/por`, `veredito_lavrado`, `julgado_em`, `janela_expira_em` | A resposta tem texto e instante. A validação grava instante e autor próprios. C6/C7 e a seleção de prontas leem esses dados, e D3 fotografa resposta e validação antes de zerá-las. A lavra escreve o veredito, o **instante** do julgamento e a **data civil local** de expiração, comparada pelo leitor de frescor. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/juizes.py:1617` · `app/chamados/models.py:2068` · `app/chamados/services/materializacao.py:2388` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/veredito_lavrado.py:107` · `app/chamados/veredito_lavrado.py:283` |
| `fechada_em/por`, `resolucao`, `motivo_fechamento`, `selecao_do_fechamento` | `DisputaSupervisao.fechar` grava o conjunto. Beco, Fio e D3 leem a abertura por `fechada_em`. `recusa_do_fechamento` é o recibo em memória da porta. `app/chamados/models.py:2277` · `app/chamados/models.py:2329` · `app/chamados/services/becos.py:26` · `app/chamados/services/fio.py:161` · `app/chamados/juizes.py:1982` |

## 6–8. Escopo, folha e provas

- **Escopo.** Entra a guarda de execução compartilhada, com C7 ainda decidindo a possibilidade de fecho. Entra um savepoint restrito à colisão com restauração da instância via `ExitStack`, e `estrito` passa a propagar a falha no `except` existente da lavra. O texto reutiliza o instante do leitor de marcos, com a permanência do texto anterior descrita no D1. As escritas passam pelas portas existentes. A validação antecipa a leitura de `DATA_EM_DISPUTA` sob trava e invalida o memo. O novo sufixo com PK pode aparecer no Meu Atendimento pelo ramo que renderiza `recusa_motivo` cru. `app/chamados/models.py:3555` · `app/chamados/models.py:3781` · `app/chamados/services/materializacao.py:1916` · `app/chamados/services/validacao.py:766` · `app/chamados/services/validacao.py:793` · `app/chamados/veredito_lavrado.py:276` · `app/templates/chamados/partials/_card_atendimento.html:195`
- **Folha e exportação.** Há efeito indireto possível. Uma irmã preservada e depois plantada acrescenta a batida ao espelho. O registrador encaminha os dias do turno ao recálculo no commit, que pode atualizar o `FechamentoMensal` lido pelo TXT. A guarda de data também pode impedir a validação antes do seu agendamento. No passivo, a regeneração de exportada exige plantio efetivo. Mudança de valor, rubrica ou competência exportada para os casos citados está [nao verificado]. `app/ponto/registro_batida.py:221` · `app/ponto/registro_batida.py:254` · `app/chamados/services/validacao.py:793` · `app/chamados/services/validacao.py:827` · `app/ponto/services/fechamento.py:1385` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:2210` · `app/folha/export.py:825` · `app/chamados/services/passivo_validado.py:528`
- **Mutantes.** Pelo recorte anexado, a candidata passou 653 testes e cada um dos nove mutantes falhou no recorte de 97. Nenhum sobreviveu nesse recorte. Localmente, passaram os 12 testes D2 sem banco e reproduzi em memória a morte de M7 ao trocar `autor_user` por `None`. A c34 fixa em 73 a contagem que confirmei por AST. A execução local da suíte Django e a identidade Git da cadeia estão [nao verificado]. `x_red_c34.txt:1` · `x_red_c34.txt:2` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132` · `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`
- **Prova da base e dublês.** O BUG-PAR conserva a prova de rollback da irmã, mas força `True` para provar o terminal da colisão. O teste da Central semeia a projeção e verifica o recibo. O teste de cascata em memória dubla o ORM, o S128 e a escrita final. O teste de placar dubla a medição e verifica sua publicação, enquanto o A27 usa o contador e o POST reais sobre terminal legado semeado. O reenvio D2 chama `_carimbar_recusa` com o motivo existente, sem uma segunda passagem pelo S148. A reprodução específica de #56641 está [nao verificado]. `app/chamados/tests/test_bug_par_projetado.py:292` · `app/chamados/tests/test_bug_par_projetado.py:961` · `app/chamados/tests/test_e4b_c4v7_memoria.py:299` · `app/core/tests/test_fio_mudo_placar.py:128` · `app/chamados/tests/test_a27_recusa_com_dono.py:330` · `app/chamados/tests/test_a27_recusa_com_dono.py:580` · `app/chamados/tests/test_a27_recusa_com_dono.py:649` · `app/docs/BACKLOG.md:2581`

## FILA

- **Acervo fora da supervisão.** A Relavra herdada exclui a via de identidade e exige C6 vivo. A intervenção nas fechadas e trancadas continua fora da porta D3 entregue. O estado final de #51467 e #56641 está [nao verificado]. `app/chamados/services/relavra_via.py:171` · `app/chamados/services/relavra_via.py:236` · `app/chamados/juizes.py:1980` · `app/docs/BACKLOG.md:2581`
- **Recibo herdado de `remover_motivo`.** A base já devolvia `estado='fechada'` ignorando o booleano da porta. A guarda nova acrescenta uma forma de disparar esse descompasso quando some o último motivo e resta uma irmã pronta. `app/chamados/models.py:2277` · `app/chamados/models.py:2513` · `x_laudo_c31.md` [nao verificado quanto à linha do anexo]

## 12/12 18:35 · sessao 20e77e48f700 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fixar o catálogo de ausências na fotografia e levar a medida de 08/10 ao Ronald com o impacto de 09/11 no RELATO | onde: app/ponto/catalogo/ausencias.py:267, x_aval_1530.txt:1

## BLOQUEIO — retorno sobre o laudo he_c5

| Bloqueio do laudo | Veredito |
|---|---|
| **1. V6 forçada pela Pauta genérica** | **Fechado.** Só a guarda ativa a comparação explícita `0 × 6`. Fora dela, a fábrica consulta `versao_para` no dia julgado e no calendário da empresa. O RED da 08 cobra **pago 3 h → devido 4 h**, inclusive na filha persistida, e verifica que o JSON vem sem parcelas. O da 09 cobra **pago 3 h, antigo 4 h, novo 6 h**. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:110` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:149` · `app/core/regua_cct.py:449` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:462` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:483` · `x_recorte_he_c6.txt:2` |
| **2. Mudança de fato atribuída à cura** | **Parcial, ainda bloqueia.** O RED fecha a corrida de **batidas** entre as contas. A saída concorrente só aparece na segunda medição, que passa de 6 h a 8 h de devido e mantém 2 h de cura. Já o fechamento lê o catálogo de ausências por um cache de processo de 60 s, sem chave de schema ou de transação. Se uma entrada antiga expirar entre as contas, uma pode usar a classificação em cache e a outra a classificação do banco na fotografia. Uma mudança em `horas_falta` pode então entrar como cura da HE. Esse cenário decorre do código. A ocorrência e um teste que o cubra estão [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:524` · `app/ponto/services/fechamento.py:915` · `app/ponto/services/fechamento.py:1152` · `app/ponto/services/fechamento.py:1257` · `app/folha/export.py:138` · `app/ponto/catalogo/ausencias.py:257` · `app/ponto/catalogo/ausencias.py:267` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:162` |
| **3. Condição de pouso** | **Aberto para o pouso.** A medida anexada discrimina a 09 por colaborador e rubrica, com **+18,03 h de HE**, e registra zero diferença mensal na 11 em **629 registros**. A publicação no `RELATO` e o retorno ao Ronald sobre 08/10 estão [nao verificado]. Os REDs de código cobrem cálculo e publicação da Pauta. A condição de pouso vem dos avais. `x_aval_1505.txt:1` · `x_aval_1530.txt:1` · `x_medida.txt:11` · `x_medida.txt:12` · `x_medida.txt:13` · `x_medida.txt:14` · `x_medida.txt:21` · `x_medida.txt:23` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:483` |

**08/10 e a decisão do Ronald.** O horizonte responde **qual regra vai ao ar**. O 1530 diz literalmente “competencia abaixo do horizonte fica na versao dela, e fato novo la rejulga por ela” e “Se o impacto medido mexer alem de 09 e 11, volta ao chat antes do pouso.” O 1505 partia de “08 e 10 sem caso” e exigia impacto “por colab e rubrica na 09 e na 11 pela funcao real [...] escrito no RELATO”. Na sombra, a versão declarada deu zero em 08 e 10. A v6 forçada mediu **+1,39 h** e **+8,19 h**, respectivamente. A he_c6 elimina esse alcance da Pauta. Pela condição literal do aval, os dois resultados devem voltar ao chat antes do pouso. Decisão posterior [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1530.txt:1` · `x_medida.txt:5` · `x_medida.txt:6` · `x_medida.txt:16` · `x_medida.txt:17` · `app/docs/LEIS.md:145` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:110`

## O que a Pauta publica

`Pago` vem do `FechamentoMensal` gravado. Para cada empresa, TXT vigente é o critério de entrega. A escrita exige `--escrever`, mensal gravado e movimento. O dry mostra a prévia. Na 09, parcelas que se anulam ainda podem gerar movimento. `app/ponto/portas/regen_exportada.py:77` · `app/folha/export.py:661` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:157` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:191` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:571`

| Competência | Entregue | Não entregue |
|---|---|---|
| **08/2026** | Pago × devido declarado, `None` → por par. | `nao_entregue`, sem apurar devido nem publicar Pauta. |
| **09/2026** | Pago × novo `6` por jornada. Por rubrica, publica também antigo `0` por par, cura `novo − antigo`, outras origens `antigo − pago` e total `novo − pago`. | `nao_entregue`, sem apurar devido nem publicar Pauta. |
| **10/2026** | Pago × devido declarado, `4` → por par. | `nao_entregue`, sem apurar devido nem publicar Pauta. |
| **11/2026** | Pago × devido declarado, `6` → por jornada elegível. | `nao_entregue`, sem apurar devido nem publicar Pauta. |
| **12/2026** | Pago × devido declarado, `6` → por jornada elegível. | `nao_entregue`, sem apurar devido nem publicar Pauta. |

A apuração normal da 09 seleciona `1`, por par, quando calcula. A leitura comum da empresa guardada serve o gravado. As duas variantes explícitas acima são da Pauta. Os valores efetivamente publicados em produção estão [nao verificado]. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:780` · `app/ponto/services/cartorio.py:163` · `app/ponto/services/cartorio.py:302` · `app/ponto/motor_calculo_v2.py:3365` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:133` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:149`

## Fotografia, publicação e leitores

**Transação e tenant.** Na 09, K6, pago, hash inicial e os dois fechamentos entram no mesmo `atomic(durable=True)` da conexão padrão, com o mesmo `agora`. O mensal usa objeto destacado, e as portas de escrita do mensal e de `DiaPago` ficam fechadas. Não encontrei abertura de outra conexão no caminho lido. A conexão concorrente do RED é aberta pelo teste. O comando mantém o schema ativo da conexão, e o precedente da casa lê `current_schema()` dentro do mesmo tipo de transação. A execução deste comando via `tenant_command` em schema real está [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/services/fechamento.py:730` · `app/ponto/services/fechamento.py:1154` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1431` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:538` · `app/config/settings/saas.py:83` · `app/chamados/management/commands/medir_ramo_slot_celula.py:264`

**Transação aberta no chamador.** Um `atomic()` externo comum faz a 09 falhar ao entrar no bloco durável. O recorte usa `TransactionTestCase` para a 09. A classe base `TestCase` chama a 08 e fica fora desse bloco. O cron da cópia documenta o comando como ato de uma vez. O gerador de cron chama `tenant_command` em processo próprio. Uma chamada aninhada da 09 nesses pontos está [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:110` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:37` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:75` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:422` · `app/config/crons.py:21` · `app/config/crons.py:857` · `app/config/crons.py:1928`

**Frescor na publicação — FILA.** A escrita trava colaborador e mensal, confere o hash do mensal antes do primeiro `INSERT` e mantém a trava até o commit daquela cabeça com suas filhas. Isso protege o **pago**. O **devido** e o **TXT vigente** ficam com a leitura da fotografia encerrada. Uma batida nova ou uma revogação de TXT nesse intervalo pode deixar o plano vencido com o mesmo hash mensal. A lacuna já existia na he_c5. O RED concorrente usa `--dry` e prova a consistência entre as contas. Os REDs de escrita provam a trava e a recusa por mudança do **gravado**. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:100` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:223` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:241` · `app/ponto/portas/regen_exportada.py:62` · `app/folha/models.py:143` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:200` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:221` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:553` · `x_laudo_he_c5.md:6`

**JSON, cabeça e filhas.** O reversor segue lendo `marca`, `schema` e `pautas`. O plano mantém os IDs como chaves JSON e acrescenta `devido_antigo` e `parcelas` na guarda. A deduplicação usa a âncora e o prefixo da cabeça. A divergência compara as filhas pelo prefixo existente, e a aba devolve os textos da cabeça e das respostas. Os testes cobrem o JSON e o texto na 08, as parcelas da 09 e a reversão. Consumidores externos do JSON [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:192` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:274` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:293` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:337` · `app/pautas/views.py:37` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:246` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:462` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:514`

**Autoridade.** O delta reutiliza K6, `GUARDA_COMPETENCIA`, `versao_para` e o mesmo fechamento mensal. Há duas chamadas versionadas na guarda e aritmética de atribuição na Pauta. O delta acrescenta zero juízes, derivações mensais independentes, `except`, fallbacks ou condicionais por mês literal. O catálogo de ausências já tinha fallback e continua alcançável. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:149` · `app/ponto/services/cartorio.py:286` · `app/ponto/catalogo/ausencias.py:240` · `app/ponto/catalogo/ausencias.py:278`

## Testes e fila [nao verificado]

- **Nenhum dos três mutantes fornecidos sobreviveu.** A inversão da guarda também causou erros na classe base, mas os REDs da 08 e da 09 falharam na classe transacional. `READ COMMITTED` caiu no teste da batida concorrente. `len(pares) == 2` caiu no caso de três pares, que cobra **600 min**, distribuídos em `120 HE50 + 480 HE100`. `x_recorte_he_c6.txt:3` · `x_recorte_he_c6.txt:4` · `x_recorte_he_c6.txt:5` · `app/ponto/tests/test_he_12x36_por_jornada.py:66`
- **Verdes com alcance limitado.** O integrado de um par pode passar sem entrar na fórmula nova. O teste de parcelas anuladas usa dois retornos simulados e cobre a publicação. O selo AST do vigia verifica a presença do argumento, então `lambda dia: 0` continua candidato a sobreviver a esse selo. Sua execução como mutante está [nao verificado]. `app/ponto/tests/test_he_12x36_por_jornada.py:259` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:571` · `app/ponto/tests/test_he_12x36_por_jornada.py:322` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58`
- **Asserções da base.** No delta he_c5 → he_c6, o teste da 09 deixa `TestCase`, preserva a comparação antes/depois de mensal, `DiaPago` e TXT e ganha asserções no JSON. A asserção de duas consultas ao previsto já havia saído até a he_c5. O teste atual cobra as faixas, o dia julgado e 6 h de DSR. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:422` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:494` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:514` · `app/ponto/tests/test_ramo2_heranca_vao.py:503`
- **Execução.** O recorte fornecido atribui **172 testes verdes** ao hash pedido. Fiz a conferência estática da cópia. A identidade Git independente, a suíte remontada e a leitura final estão [nao verificado]. `x_recorte_he_c6.txt:1` [nao verificado]

## 12/12 18:34 · sessao e56981840dd8 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO, preservar a foto sem fato novo e fechar D5, teto e P13 | onde: app/ponto/services/cartorio.py:1680

**DECIDIDO PELA LEI L-002, L-004, L-073 e L-124 — REDUZIR ESCOPO | contestável.** O dia por PK, a validade do carimbo e o lastro do P13 têm autoridades e portas existentes. A volta deve corrigir seus leitores e conservar a foto histórica. A contagem de quatro é a informada no pedido. O texto de `x_laudo_a29.md`, o laudo A28, a identidade dos três mutantes sobreviventes e os blobs Git da base `7f73a7391` ficaram [nao verificado]. A comparação de origem abaixo usa os lados removido e adicionado dos diffs fornecidos. Incidência em produção, resultado de testes e impacto financeiro [nao verificado]. `CLAUDE.md:185` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:100` · `app/docs/LEIS.md:145`

### 1. Os quatro bloqueios

| Bloqueio | Origem, entrada de produção e efeito |
|---|---|
| **1. Relavra sem fato novo** | **Criado pelo diff.** A base já pulava pela impressão nominal e tinha a guarda histórica de sobra. A A29 acrescenta `pre_adocao:0/1` à impressão e pode invalidar o hash somente por passar a codificar um insumo. Contraexemplo reproduzível por leitura: célula com parcial aprovada, fato fora do período, previsto zero, sem vínculo e com marco faltante. A A29 põe `0` no hash do mesmo protesto de cadastro. O lote `processar_cartorio --apply` alcança a célula passada e pode regravar impressão e `julgada_em` mesmo com protesto igual. O D5 pode mandar a mesma célula sem status à fila pela diferença de hash. `x_diff_obra.patch:@@ -1618` · `app/ponto/supra_juiz.py:227` · `app/ponto/supra_juiz.py:262` · `app/ponto/services/cartorio.py:585` · `app/ponto/services/cartorio.py:1693` · `app/ponto/services/cartorio.py:1752` · `app/ponto/portas/celula.py:1384` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/config/crons.py:616` |
| **2. Batida posterior ao ato** | **A falta de teto já vivia na base. O diff amplia o efeito.** Antes, a primeira viva era escolhida sem corte por instante e convertida em data civil. Agora, o histórico sem corte também pode incluir uma segunda marca posterior que muda o dia atribuído à primeira por PK. `processar_cartorio` e `lavrar_status_competencia` já entregam `agora`, mas o Cartório pede o piso sem repassá-lo. O signal de batida pode fornecer um mapa igualmente sem corte. Consequência possível pelo código: sair de `nunca_bateu` antes da hora, trocar a classe do furo ou avaliar o D5 com piso de outra foto. `x_diff_obra.patch:@@ -1407` · `app/ponto/services/cartorio.py:1413` · `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3168` · `app/ponto/turnos.py:3263` · `app/ponto/signals.py:26` · `app/ponto/management/commands/processar_cartorio.py:40` · `app/ponto/management/commands/lavrar_status_competencia.py:45` |
| **3. P13 perde recuperação** | **Criado pelo diff.** Na base, selecionar a vinculada estava dentro do `try` da leitura da origem. Agora, a avaliação da consulta e do mapa por PK pode falhar fora dele. Pela validação, o materializador entra no juiz dentro do `atomic` e pode abortar antes do carimbo. Pelo lote C6, a exceção pode cair na guarda externa de vitalidade, que devolve `False` no degrau da pergunta já materializada, embora a trilha ou o slot avulso ainda pudessem responder. A porta de veredito lavrado pode gravar `indeterminado`. `x_diff_obra.patch:@@ -846` · `app/chamados/juizes.py:833` · `app/chamados/juizes.py:894` · `app/chamados/juizes.py:1685` · `app/chamados/services/validacao.py:864` · `app/chamados/services/materializacao.py:2175` · `app/chamados/services/tarefa_do_dia.py:677` · `app/chamados/veredito_lavrado.py:263` |
| **4. Dívida `J` ainda aberta** | **Pedido da obra-mãe incompleto.** A leitura estática do registro dá **35 ocorrências `J`, 14 no motor e 21 fora dele**. O leitor dessa dívida é a matriz estrutural, que mantém vermelha a célula `turno/marcos × um juiz por pergunta`. Esse bloqueio é de certificação estrutural. O registro do teste não é uma entrada operacional. `app/ponto/tests/test_contract_no_batida_date.py:148` · `app/ponto/tests/test_contract_no_batida_date.py:302` · `app/ponto/tests/test_contract_no_batida_date.py:413` · `app/ponto/tests/test_contract_no_batida_date.py:569` · `app/core/contratos_estruturais.py:225` |

### 2. Impressão, teto e recuperação

**Impressão.** Mudar os bytes do estoque é dispensável para trocar a fonte do piso. O contrato A26 exige que o D5 prove a atualidade do carimbo, com zero classificação, e que o TSV publique a testemunha. O menor recorte é conservar a impressão da base nas células já lavradas sem fato novo. No D5, igualdade nominal basta onde o piso é irrelevante. Onde ele pode mudar a resposta, a compatibilidade precisa ser provada com os insumos do ato e a resposta da autoridade existente. Ambiguidade vai a `status_fila_cartorio`. Se a volta conservar marcador, ele só nasce numa lavra já autorizada e deve representar uma diferença causada pelo piso. Um `0` para um protesto de cadastro que continuaria igual dos dois lados do piso não justifica relavra. Preservar **só** o hash, sem a validação do D5, perde a detecção do nominal vencido que a A26 pediu. Preservar a foto com a validação perde a atualização automática do estoque por mudança de código. Esse estoque aguarda fato novo ou o backfill previsto. `x_contrato_laco_a26.md:1` · `app/ponto/services/cartorio.py:383` · `app/ponto/services/cartorio.py:989` · `app/ponto/services/cartorio.py:1675` · `app/ponto/supra_juiz.py:262` · `app/docs/ADR/0002-celula-e-o-dia.md:59` · `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/docs/LEIS.md:145` · `app/docs/BACKLOG.md:1096`

O Cartório compara a impressão para pular a lavra e para autorizar o complemento. A porta compara e grava o hash com `julgada_em`. A prévia de feriado inclui a impressão na comparação da foto, e `celula_veredito_velho` a serializa na reversão. O calendário lê o status lavrado. A retenção lê veredito e protestos: `FURO_PRE_ADOCAO` pode dispensar a retenção que um furo nominal sustentaria. Assim, hash novo pode alterar o fluxo do D5 e da prévia. Efeito na retenção exige mudança na lavra, e efeito em TXT real [nao verificado]. `app/ponto/services/cartorio.py:1663` · `app/ponto/services/cartorio.py:1693` · `app/ponto/portas/celula.py:1374` · `app/colaboradores/services/feriado_do_posto.py:430` · `app/ponto/management/commands/celula_veredito_velho.py:131` · `app/colaboradores/services/calendario.py:726` · `app/folha/export.py:1368` · `app/folha/export.py:1428`

**Teto.** L-073 manda comparar **o instante do ato**, ou exigir fato encerrado. Para uma marca usada como prova ou para formar o piso, a borda é inclusiva: `timestamp <= agora`, também nas marcas que alimentam o mapa por PK. O carregador já oferece `ate=` e aplica `timestamp__lte`; o P13 já passa `agora` ao mapa quando o recebe, inclusive de `carga.agora`. O Cartório unitário e os dois lotes já têm o relógio do ato. Encaminhá-lo até o piso e reaproveitar mapa de save apenas quando for da mesma foto. `reconciliar_grade`, `supra_juiz` e `emitir_furo_retroativo` também já capturam o instante e precisam usá-lo no histórico se suas migrações permanecerem no recorte. `app/docs/LEIS.md:100` · `app/docs/LEIS.md:150` · `app/ponto/turnos.py:3149` · `app/ponto/turnos.py:3170` · `app/chamados/juizes.py:270` · `app/chamados/juizes.py:298` · `app/chamados/juizes.py:785` · `app/ponto/services/cartorio.py:2420` · `app/ponto/management/commands/reconciliar_grade.py:74` · `app/ponto/management/commands/supra_juiz.py:78` · `app/ponto/management/commands/emitir_furo_retroativo.py:46`

**P13.** Recolocar a seleção da vinculada, incluindo a avaliação da consulta e o mapa por PK, dentro do `try` que já registra `batida_origem_indisponivel`. A seguir, deixar correr o fluxo existente do slot avulso e da trilha. Isso restaura a recuperação da base sem `except` novo, preservando o dia julgado para `hora`, o instante declarado para `data_hora` e a prova pelo terceiro valor devolvido pelo juiz. `app/chamados/juizes.py:262` · `app/chamados/juizes.py:833` · `app/chamados/juizes.py:894` · `app/chamados/juizes.py:759` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109`

### 3. Escopo de pouso e fila [nao verificado]

A **MENOS-E-MAIS** manda graduar o rito pelo risco. A regra de entrada da obra exige fronteira, dono, leitores, escritores e RED por caso. Na cópia, essas instruções aparecem no princípio da 7b e em `DOSSIE-ANTES-DA-CONSTRUTOR` sob o título `DOSSIE-ANTES-DO-CONSTRUTOR`. Elas dão um critério de tamanho, sem teto numérico de arquivos. Aqui a unidade é o leitor do dia julgado, com os efeitos necessários sobre o carimbo e o lastro. É mão única porque toca Cartório e célula. `CLAUDE.md:20` · `CLAUDE.md:107` · `CLAUDE.md:153` · `.claude/skills/fila-e-dossie/SKILL.md:30` · `app/docs/CORTES.md:628`

Para pousar, a volta precisa satisfazer o D5 e o P13 do contrato, resolver os defeitos alcançados pelo delta mantido, comprovar cada baixa e esperar o comboio. **RESTO-35 continua dona de seus sítios.** O aval fornecido registra a mãe viva e pousada parcialmente em `1bed50241`, com 38 de 87 baixados, e separa `MOTOR-14` de `RESTO-35`. O censo da A29 descreve a candidata, sem provar pouso. A conclusão da mãe exige `DIVIDA_DIA_DA_BATIDA = 0` e célula verde no mesmo commit. O motor segue o `!`, a ordem do comboio e a atribuição por sítio do confere citado no aval, cuja tabela ficou [nao verificado]. O `BACKLOG` da cópia ainda registra estados anteriores aos dos anexos. `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:2` · `app/docs/BACKLOG.md:1913` · `app/docs/BACKLOG.md:1916` · `app/docs/BACKLOG.md:1996` · `app/core/contratos_estruturais.py:225`

**Sai desta volta** a expansão do marcador para espelhar todos os ramos do supra, a conversão da autópsia E6 e a reforma ampla do DIFF, incluindo o novo detalhe de regra, a troca do modo padrão e mudanças na projeção de rubricas. Na fila da dona ficam as migrações independentes de leitor, como desvio, propositor e contexto provisório dos gêmeos da API, que já confirmam o dia depois da gravação. Cada hunk retirado leva junto sua baixa proposta e sua atualização de censo. O DIFF segue como prova de impacto. A liquidação do E6 segue em pouso próprio, com censo de leitores, pela ordem do anexo. `app/ponto/supra_juiz.py:227` · `app/ponto/management/commands/e6_piso_autopsia.py:54` · `app/ponto/management/commands/diff_calculador.py:56` · `app/ponto/calculador/alimentacao.py:370` · `app/ponto/calculador/regras.py:768` · `app/chamados/services/desvio_escala.py:60` · `app/ponto/propositor.py:341` · `app/api/views.py:740` · `app/api/views_core.py:729` · `app/ponto/tests/test_contract_no_batida_date.py:434` · `x_aval_aposenta.txt:1`

### 4. Contrato da próxima volta

**Entregas e arquivos.** Em `cartorio.py`, `adesao.py`, `turnos.py` e na passagem do mapa em `signals.py`, fechar o piso no instante e provar a compatibilidade do D5 preservando a foto. Limitar `supra_juiz.py` ao predicado puro indispensável ao D5. Em `chamados/juizes.py` e `medir_ramo_slot_celula.py`, restaurar a recuperação e manter a testemunha do mesmo ato. Ajustar `carga_pergunta_viva.py` somente se a prova C6 exigir. Atualizar as baixas efetivas no registro `J` e manter vermelha a célula enquanto houver dívida. `app/ponto/services/cartorio.py:1413` · `app/ponto/services/cartorio.py:1693` · `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3170` · `app/ponto/signals.py:163` · `app/chamados/juizes.py:833` · `app/chamados/management/commands/medir_ramo_slot_celula.py:199` · `app/chamados/services/carga_pergunta_viva.py:152` · `app/ponto/tests/test_contract_no_batida_date.py:413`

| Aceite nomeado | Resposta da regra e mutante a derrubar |
|---|---|
| `test_cartorio_conserva_foto_sem_fato_novo` | Na parcial com fato fora e protesto igual, a segunda passagem ordinária preserva hash, ata, protestos e `julgada_em`. Controle com fato novo e efeito real segue pela lavra. Derruba marcador que regrava estoque. Manter os controles de sobra pré-horizonte, entrega e pulo da classificação nominal. `app/ponto/tests/test_dia_da_batida_resto35a8.py:797` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:972` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:983` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:152` |
| `test_D5_nominal_vencido_vai_para_fila_sem_classificar`, `test_D5_marcador_zero_vencido_vai_para_fila` e `test_D5_competencia_entregue_ganha_so_o_status` | Nominal vencido, `0` vencido e legado sem prova dão fila, zero classificação e zero escrita em dry e apply. Carimbo válido completa só status e rótulo e a repetição é idempotente. Folga, parcial toda dispensada e pré-adoção válida são controles. Derruba aceitação do `None` antigo, retirada isolada da guarda do `0`, aceitação indiscriminada do legado e escrita de ata ou relógio pelo D5. `app/ponto/tests/test_dia_da_batida_resto35a8.py:827` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:843` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:863` · `app/ponto/tests/test_e3_status_lavrado.py:287` |
| `test_adesao_e_mapa_usam_o_instante_do_ato` | Primeira viva posterior ainda não dá piso. A marca no limite entra. Marca posterior que mudaria a atribuição de uma PK já candidata fica fora do mapa. Cobrir lote, unidade e mapa de save, com os controles de mapa vazio e ato adiado. Derruba tirar o teto só da candidata, só do mapa ou aceitar mapa de outro ato. `app/ponto/turnos.py:3170` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:621` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:644` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:1020` |
| `test_P13_falha_na_vinculada_ainda_consulta_avulsa_e_trilha` e `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` | Indisponibilidade ao avaliar a vinculada usa o registro existente. Uma avulsa válida ou trilha válida ainda prova. Sem ambas, fica sem lastro. No TSV, `sim / slot_janela / PK 2`, candidata bruta retratada PK 1 como `sonda`, janela 05:40–06:20, controle vinculado e testemunha vazia sem prova. Derruba mover a seleção para fora do `try`, escolher por data civil, descartar a testemunha, promover a primeira candidata ou confundir teto com janela. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:894` · `app/chamados/tests/test_c6_p13_sem_banco.py:88` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:663` |

**Mutantes e portões.** A identidade dos três sobreviventes da A29 ficou [nao verificado]. O aceite deve exigir o inventário literal do laudo e executar os três contra os testes do desenho mantido. Se o ramo saiu, demonstrar sua remoção. Cobrir também as três bordas visíveis no delta A29: cadastro com fato fora da parcial sem invalidar foto por si, parcial sem período ou integral conservando seus códigos próprios, e ponta sem par lavrada impedindo falso `FURO_PRE_ADOCAO`. Para hunks mantidos de grade ou DIFF, reaplicar os mutantes de passada descartada, insumos e pares e identidade O111. Depois, RED pelo motivo, verde e mutantes, Codex confere, inteira no mesmo hash e opus final. Dinheiro na sombra, 09/2026 guardada intocada, diferença de exportada à Pauta DP e alteração do gravado só com `!`. `app/ponto/tests/test_dia_da_batida_resto35a8.py:797` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:805` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:949` · `app/ponto/tests/test_dia_da_jornada_e_legivel.py:74` · `CLAUDE.md:153` · `CLAUDE.md:170` · `app/docs/LEIS.md:125` · `app/docs/LEIS.md:147` · `x_aval_motor_2663.txt:2`

### 5. Perguntas de lei

**Zero lacunas de lei identificadas no recorte.** A identidade dos contraexemplos e mutantes que faltam é lacuna de evidência. `CLAUDE.md:174` · `CLAUDE.md:193`

- **L-002, L-020, L-025, L-085, L-087 e o corte das sete perguntas** respondem fonte, universo, dia e papel da batida. A escolha de como publicar a PK no TSV e de onde proteger sua leitura é técnica. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:119` · `app/docs/CORTES.md:665`
- **L-073 e L-128** dão o teto e a passagem do relógio. **L-130** decide se houve resposta vigente. A existência de uma resposta não resolve se a batida posterior já pode prová-la, questão respondida por L-073. `app/docs/LEIS.md:100` · `app/docs/LEIS.md:150` · `app/docs/LEIS.md:151`
- **L-007 e ADR 0002 D2/D5** dão escritor único e complemento condicionado à foto atual. **L-124** dá a proteção histórica. **L-092, L-113 e ADR 0003** dão a fronteira do gravado. Essas normas não prescrevem o formato do hash. Conservar seus bytes onde a resposta segue igual é decisão técnica. `app/docs/LEIS.md:65` · `app/docs/ADR/0002-celula-e-o-dia.md:45` · `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/docs/ADR/0003-celula-tres-naturezas.md:113` · `app/docs/LEIS.md:125` · `app/docs/LEIS.md:145` · `app/docs/LEIS.md:155`
- **L-004, L-099, L-110 e L-126** resolvem escopo, dono, prova pela regra e rito. Os avais fornecidos dão os donos e a ordem de pouso. Nenhum deles transforma a contagem intermediária da candidata em conclusão da obra-mãe. `app/docs/LEIS.md:62` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:147` · `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:2`

## 12/12 18:33 · sessao b99ff51cb6d7 · TRIAGEM-TOPO-1212-1826 · verificador · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: devolver o aval ao Ronald para esclarecer ca4e11049b | onde: RELATO.md:7182

**Impedimento.** `ca4e11049b` ainda pergunta se o PRONTO aceita a contagem provisória ou exige repetir o dry-run no dia do pouso. A emenda diz expressamente que a pergunta fica de pé para o novo número. O aval posterior retira a lista da condição de pouso. A decisão sobre qual medição vale para a prévia A5 segue [nao verificado]. A marca proposta encerraria a linha inteira. RELATO.md:7182, x_marcas_propostas.txt:10, app/docs/PROMPTS.md:2784, app/docs/RELATO.md:4915, app/docs/BACKLOG.md:2198.

**Conferência dos anexos.** Os 11 IDs do aval são exatamente os 11 `MARCAR`. A triagem e o recorte vivo têm **11 MARCAR, 20 FICA e 8 FORA**, com 39 IDs distintos. Cada alvo aparece uma vez no recorte, sem `RESPONDIDA`, e cada proposta reproduz o motivo e os endereços da sua linha na triagem. A unicidade e o SHA-1 no arquivo vivo inteiro ficam [nao verificado] fora do recorte fornecido. x_aval.txt:1, x_r_1820.md:27–103, x_linhas_vivas.txt:1–116, x_marcas_propostas.txt:1–11.

**Leitura integral e efeito por ID.** Para os 11 sufixos, o código da cópia mostra **nenhum comando direto de armar, rearmar, soltar B3 ou liberar merge**. O B3 reconhece `RESPONDIDA por` no início da linha. A soltura pelo topo exige `DESENHO` em formato próprio. A soltura automática por resposta exige também aprovação posterior e prova da árvore. O despacho tem outro filtro: ignora o sufixo para fins de estacionamento, cujo efeito entre estes IDs se concentra na linha `lei:`. bin/disjuntor.py:1023–1043, bin/disjuntor.py:1086, bin/disjuntor.py:1128–1139, bin/disjuntor.py:1844–1905, bin/disjuntor.py:1979–2009, bin/disjuntor.py:2395–2409, bin/hook_stop_fila1.py:1761–1785.

| ID | Pergunta ou pendência na linha inteira | Efeito do sufixo nos leitores |
|---|---|---|
| `b68aa19a98` | O corte cobre chamada direta, retry em LIMITE, espera, polling e teto do laço. RELATO.md:126, app/docs/PROMPTS.md:3658, app/docs/PROMPTS.md:3660. | Continua candidata a pergunta aberta no B3 se estiver no bloco. A linha de desenho simples já fica fora do estacionamento. bin/disjuntor.py:1059–1061, bin/disjuntor.py:1128–1134, bin/hook_stop_fila1.py:1770–1773. |
| `a9e2ccadbd` | O corte define autoria, nome inteiro e cobertura, inclusive a condição para `suite_impacto_selos.py`. RELATO.md:127, app/docs/PROMPTS.md:3658, app/docs/PROMPTS.md:3660. | Continua candidata a pergunta aberta no B3 se estiver no bloco. Sem efeito no estacionamento. bin/disjuntor.py:1059–1061, bin/disjuntor.py:1128–1134, bin/hook_stop_fila1.py:1770–1773. |
| `bdadd1a563` | Há registro de autorização e pouso. RELATO.md:225, app/docs/PROMPTS.md:3571, app/docs/RELATO.md:62. | A frase `libera B3` está citada no corpo. O reconhecedor de soltura e o de estacionamento descartam essa forma. bin/disjuntor.py:1023–1043, bin/hook_stop_fila1.py:1765–1773. |
| `2ad54897d2` | Há registro do RED, da sonda e do pouso para o achado da linha. RELATO.md:239, app/docs/RELATO.md:1814, app/docs/RELATO.md:1798, app/docs/RELATO.md:628. | Continua candidata a pergunta aberta no B3 se estiver no bloco. Sem efeito no estacionamento. bin/disjuntor.py:1059–1061, bin/disjuntor.py:1128–1134, bin/hook_stop_fila1.py:1770–1773. |
| `1ee4b20504` | A linha registra espera de censo cuja entrega consta na cópia. RELATO.md:268, app/docs/RELATO.md:161. | O `PAREI:` vem sem `!`. As linhas 126 e 127 já precedem o censo, então ele fica fora da faixa e da primeira linha útil se estiver no bloco. O sufixo também quebra o literal de censo. RELATO.md:126–127, RELATO.md:268, bin/hook_stop_fila1.py:475–487, bin/hook_stop_fila1.py:910–922, bin/hook_stop_fila1.py:950–962, bin/hook_stop_fila1.py:1765–1769. |
| `afab0f6439` | O B6 passou a detectar os pares e as duas colisões de segunda foram corrigidas. A triagem registra efeito da grade ainda pendente. RELATO.md:3965, app/docs/RELATO.md:241, app/docs/RELATO.md:249, x_r_1820.md:11. | Continua candidata a pergunta aberta no B3 se estiver no bloco. Sem efeito no estacionamento. bin/disjuntor.py:1059–1061, bin/disjuntor.py:1128–1134, bin/hook_stop_fila1.py:1770–1773. |
| `16eb2efd75` | O critério posterior substitui a escolha entre mover os seis blocos e fixar outro teto. Há registro do pouso. RELATO.md:6097, app/docs/PROMPTS.md:3353, app/docs/RELATO.md:3875. | **O despacho perde esta `lei:` como motivo de espera**, caso a linha esteja no bloco e a obra entre no universo consultado. O B3 continua a ler a `lei:` como aberta. A célula na cópia ainda diz `CONGELADO`. A condição no vivo e a existência de outra trava para a obra ficam [nao verificado]. bin/hook_stop_fila1.py:179–188, bin/hook_stop_fila1.py:1755–1785, bin/disjuntor.py:1062–1063, bin/disjuntor.py:1128–1134, app/docs/BACKLOG.md:3260. |
| `97cf488b23` | A decisão do vigia está registrada e a chamada fica no ramo dry-run. A cópia registra o apply posterior. RELATO.md:6574, app/docs/RELATO.md:4538, app/ponto/management/commands/recalcular_fechamento.py:121–126, app/docs/BACKLOG.md:2144. | Continua candidata a pergunta aberta no B3 se estiver no bloco. A menção ao rearme fica no corpo e a linha já fica fora do estacionamento. bin/disjuntor.py:1059–1061, bin/disjuntor.py:1128–1134, bin/disjuntor.py:2118–2127, bin/hook_stop_fila1.py:1770–1773. |
| `5ee5b5a27c` | O corte resolve a chave ao nascer e a cópia implementa a precedência de cargo e posto. RELATO.md:7169, app/docs/RELATO.md:5101, app/docs/RELATO.md:4912, app/escala/models.py:919–927. | Prosa de andamento, sem efeito nos reconhecedores de B3 ou estacionamento. bin/disjuntor.py:1056–1063, bin/hook_stop_fila1.py:1765–1773. |
| `ca4e11049b` | **A pergunta sobre a medição continua sem resposta demonstrada.** RELATO.md:7182, app/docs/RELATO.md:4915. | `PAREI LISTA` e o `PAREI` interno ficam fora das formas de trava. O efeito é encerrar a pergunta no registro. bin/disjuntor.py:1056–1063, bin/hook_stop_fila1.py:1765–1773, x_marcas_propostas.txt:10. |
| `365ca4a49a` | A linha de suite remete a R7 e C2/A3. Há registro posterior de resposta aos dois. RELATO.md:8559, app/docs/PROMPTS.md:2654. | As menções a `PAREI` e `lei` estão no corpo da linha de suite. As declarações próprias dessas esperas são lidas separadamente. bin/disjuntor.py:1056–1063, bin/hook_stop_fila1.py:1761–1777, x_marcas_propostas.txt:11. |

**Observações.** `rc_sem_colher` e o alarme de sessão ociosa consultam os mesmos juízes de estacionamento e censo. O handoff ainda lista linhas pelos prefixos `PAREI` e `lei:`, mesmo com o sufixo, e consulta o hook separadamente para o veredito. O vigia de disco procura sua própria linha `DISCO-VIGIA`. bin/rc_sem_colher.py:805–820, bin/alarme_sessao_ociosa.py:145–147, bin/handoff_sessao.sh:113–147, bin/disco_estado.py:378, bin/disco_estado.py:429–431.

O B3 também usa o `mtime` do RELATO inteiro ao julgar outra linha `DESENHO` válida na janela. O efeito de uma regravação sobre uma soltura já pendente, o estado real das travas e a posição da nova linha de contagem ficam [nao verificado]. bin/disjuntor.py:1238–1244, bin/disjuntor.py:1886–1896, bin/hook_stop_fila1.py:528–534, x_aval.txt:1.

## 12/12 18:30 · sessao c289e912e809 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a c34 em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-182027/app/r.md). O cadastro recusa a colisão entre `0` e `'0'` antes de ler a pausa, cobre o inteiro isolado no sábado e volta a recusar a pausa explícita de 59 minutos em folga nominal, salvo indenização. O leitor operacional mantém a segunda prevista para `{'0': None}`. `app/escala/models.py:611` · `app/escala/models.py:626` · `app/escala/models.py:711` · `app/escala/models.py:891`

O diff de produção contra `7f73a7391` caiu de **341 linhas na c33 para 338 na c34**. A comparação estática confirmou que o O62 voltou à chamada da base e que o corpo histórico preserva a leitura com e sem data. `app/r.md:9` · `app/r.md:12` · `app/ponto/juiz_batida.py:413`

| Mutante | Prova que deve matá-lo |
|---|---|
| M1 escolhe o último valor da colisão | `test_save_recusa_colisao_hpd_antes_do_json` · `app/r.md:24` |
| M2 cobre inteiro só na segunda | `test_save_recusa_hpd_personalizado_com_chave_inteira_abaixo_do_piso` · `app/r.md:25` |
| M3 testa o valor do HPD no leitor de dia | `test_leitura_do_hpd_nulo_preserva_dia_previsto` · `app/r.md:26` |
| M4 pula o HPD de 361 minutos | `test_save_turno_de_361_minutos_exige_60` · `app/r.md:27` |
| M5 pula o par explícito longo em folga | `test_hpd_longo_com_par_em_folga_preserva_recusa` · `app/r.md:28` |
| M6 ignora o segundo par na geometria | `test_save_valida_a_geometria_dos_dois_pares` · `app/r.md:29` |
| M7 retira a derivação de modo do Admin | `test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva` · `app/r.md:30` |
| M8 exclui o último dia de vigência do quadro | `test_vinculo_inativo_encerrado_hoje_entra` · `app/r.md:31` |

Os oito patches passaram no `git apply --check -p1`. As sondas em memória reproduziram os REDs da c33 para colisão, HPD nulo e par longo em folga. Execução Django, suíte e morte dos mutantes nos testes estão [nao verificado]. O relato inclui o comando com os labels para o Code. `app/r.md:16` · `app/r.md:20` · `app/r.md:37`

## 12/12 18:26 · sessao f4f7a4e80e7f · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | bloqueia 4 | proximo: corrigir a relavra sem fato novo, o teto da grade e a regressão do P13, e fechar o saldo da obra | onde: app/ponto/services/cartorio.py:1680

## BLOQUEIO

1. **A impressão nova relavra células com os mesmos fatos e protestos.** Reproduzi em memória três carimbos nominais legados: `FURO_PRE_ADOCAO`, cadastro sem fato e cadastro com fato fora da parcial. Cada um conservou o protesto, mudou a impressão, contou uma gravação no primeiro giro e pulou no segundo. A partir da competência 11/2026, qualquer célula elegível com esse perfil pode passar pelo mesmo caminho. As guardas de entrega, competência fechada e sobra podem excluir células. Quantas seriam relavradas em produção: [nao verificado]. [app/ponto/services/cartorio.py:306] [app/ponto/services/cartorio.py:585] [app/ponto/services/cartorio.py:1680] [app/ponto/services/cartorio.py:1749] [app/ponto/portas/celula.py:1374]
2. **`reconciliar_grade` admite uma batida posterior ao instante do ato.** A consulta carrega o histórico inteiro, chama o juiz sem `ate` e põe essa foto na carga reutilizada pela grade. Reproduzi com uma `S` em D+1 às 06:00 e o ato em D às 23:00. A marca entrou no universo e deu piso D. O recorte civil da base excluía essa marca ao selecionar `batted` com `ref=D`. O teste da borda atual verifica a atribuição à véspera, mas deixa de distinguir uma cauda já ocorrida de uma futura. [app/ponto/management/commands/reconciliar_grade.py:74] [app/ponto/management/commands/reconciliar_grade.py:86] [app/ponto/management/commands/reconciliar_grade.py:130] [app/ponto/turnos.py:3168] [app/ponto/tests/test_dia_da_batida_resto35a3.py:146] [app/docs/LEIS.md:100] [nao verificado]
3. **O P13 perdeu a recuperação quando falha a leitura da vinculada.** A avaliação da janela saiu do `try`. Injetei uma falha só no `order_by` das vinculadas. A exceção escapou e a consulta avulsa ficou sem chamada. Na base fornecida, a falha naquela leitura era registrada e a execução seguia para a prova pelo slot. A a29 também põe fora do `try` a nova leitura do mapa por PK. [app/chamados/juizes.py:288] [app/chamados/juizes.py:834] [app/chamados/juizes.py:893]
4. **A condição de conclusão da obra-mãe segue aberta.** Executei o leitor do registro em memória e contei **35 ocorrências `J`**, das quais **14 no motor**. A célula `turno/marcos × um juiz por pergunta` continua vermelha. O saldo inclui dívidas herdadas. O bloqueio aqui é declarar concluído o objetivo do aval de zerar a dívida e obter 20/20 no mesmo commit. [app/ponto/tests/test_contract_no_batida_date.py:399] [app/ponto/tests/test_contract_no_batida_date.py:413] [app/ponto/tests/test_contract_no_batida_date.py:570] [app/core/contratos_estruturais.py:225] [nao verificado]

## 1. Bloqueios da a28

O texto de `x_laudo_a28.md` e o recorte `x_red_recorte.txt` ficaram fora do material disponível. A numeração e o teor exato dos dois bloqueios anteriores são [nao verificado]. Pelos reparos identificáveis no delta a28→a29:

| Ponto reparado na a29 | Estado conferido |
|---|---|
| Impressão do cadastro com fato fora da parcial | **Parcial.** O caso do teste passou: previsto zero, 30 minutos realizados, sem vínculo em célula de trabalho, parcial aprovada fora do período e marco faltante produzem `PREVISTO_COM_DIA_INDEFINIDO` e `pre_adocao:0`. Os controles sem período e integral também passaram. A relavra com fatos iguais permanece no bloqueio 1. [app/ponto/supra_juiz.py:262] [app/ponto/services/cartorio.py:1683] [app/ponto/tests/test_dia_da_batida_resto35a8.py:782] | [nao verificado]
| Prova do piso da primeira viva | **Fechado no recorte.** `reconciliar_grade` chama `data_de_adesao` com o mapa carregado. O teste AST volta a extrair `insumos_do_piso` e passou exigindo `FURO_SEM_COBRANCA`. O teto do histórico é o bloqueio 2. [app/ponto/management/commands/reconciliar_grade.py:103] [app/ponto/tests/test_dia_da_batida_resto35a3.py:109] | [nao verificado]
| P13, duas saídas em D+1 | **Coberto no código dos testes.** O selo Django exige aceitação com a `E` em D e rejeição para a `S` isolada, sem par nem turno previsto. A execução desse selo no Django é [nao verificado]. [app/chamados/tests/test_selo_batida_com_origem.py:99] [app/chamados/tests/test_selo_batida_com_origem.py:107] | [nao verificado]

## 2–3. Classificação e impressão

`V` é `sem_vinculo_no_dia`, `F` é `folga_nao_definida` e `T` é `sem_vinculo_em_dia_de_trabalho`. O carregador real faz `T` implicar `V` e produz `V` e `F` mutuamente exclusivos. A função pura aceita os dois juntos. Para a tabela, **fato** significa realizado diferente de zero ou órfã. Uma marca atribuída sem minutos realizados e sem órfã entra pelo ramo próprio. A coluna de impressão mostra o marcador dentro do horizonte do cartório. [app/ponto/supra_juiz.py:211] [app/ponto/supra_juiz.py:309] [app/ponto/supra_juiz.py:384] [app/ponto/services/cartorio.py:1680]

**Com fato e turno encerrado**, para previsto zero e positivo:

| Cobertura e marco | V / F | Classe na base e na a29 | Marcador na a29 |
|---|---|---|---|
| Parcial aprovada, `fora`, falta marco, com âncora | 0 / 0 | `FURO_PARCIAL` | Nominal. [app/ponto/supra_juiz.py:481] |
| Mesma parcial | 1 / 0 | `PREVISTO_COM_DIA_INDEFINIDO`, com qualquer previsto | `0` só com previsto zero e `T=1`. Com previsto positivo ou `T=0`, nominal. [app/ponto/supra_juiz.py:262] [app/ponto/supra_juiz.py:481] |
| Mesma parcial | 0 / 1 ou 1 / 1 | Sem código desse ramo | Nominal. A base já incorporava `F` a `sem_ancora`. [app/ponto/supra_juiz.py:309] [app/ponto/supra_juiz.py:481] |
| Parcial aprovada, `fora`, sem marco faltante ou `sem_ancora=True` | Qualquer | Sem código desse ramo | Nominal. [app/ponto/supra_juiz.py:227] [app/ponto/supra_juiz.py:485] |
| Parcial aprovada, `sem_periodo` | Qualquer | `PARCIAL_SEM_PERIODO` | Nominal. [app/ponto/supra_juiz.py:473] |
| Integral aprovada, ou parcial aprovada `dentro`/`nao_sei` | Qualquer | `FATO_EM_AUSENCIA` | Nominal. [app/ponto/supra_juiz.py:247] [app/ponto/supra_juiz.py:493] |
| Cobertura sem aprovação, previsto zero | Qualquer | `PREVISTO_COM_DIA_INDEFINIDO` com `T=1`; `FATO_SEM_PREVISAO` com `T=0` | `0` com `T=1`; nominal com `T=0`. [app/ponto/supra_juiz.py:262] [app/ponto/supra_juiz.py:499] |
| Cobertura sem aprovação, previsto positivo, dia de trabalho, falta marco, com âncora | 0 / 0 ou 1 / 0 | `FURO_PARCIAL` com `V=0`; `PREVISTO_COM_DIA_INDEFINIDO` com `V=1` | Nominal. Sem marco faltante, ou com `F`/`sem_ancora`, o ramo fica sem código. [app/ponto/supra_juiz.py:509] |

**Com realizado zero e sem órfã**:

| Entrada | Classe na base e na a29 | Marcador na a29 |
|---|---|---|
| Previsto zero, `T=1`, dia passado, no piso ou depois, sem fio e sem integral aprovada | `PREVISTO_COM_DIA_INDEFINIDO`, mesmo com marca atribuída | `0`. Se qualquer guarda falha, fica nominal e o ramo fica sem código. [app/ponto/supra_juiz.py:262] [app/ponto/supra_juiz.py:543] |
| Previsto positivo, sem marca, dia exigível encerrado antes do piso, sem fio nem cobertura integral, com resto a cobrar | `FURO_PRE_ADOCAO` | `1`. Justificativa, inexigibilidade ou parcial toda dispensada vetam o marcador. [app/ponto/supra_juiz.py:249] [app/ponto/supra_juiz.py:425] |
| Mesmo furo no piso ou depois | Cadastro com `V` ou `F`; nos demais casos, furo conforme a cobrança, exigibilidade e demais guardas | Nominal. [app/ponto/supra_juiz.py:428] |
| Previsto positivo, marca atribuída sem par, turno encerrado, sem integral, com marco faltante e âncora | Na parcial aprovada, `PARCIAL_SEM_PERIODO` ou `FATO_EM_AUSENCIA` conforme o período. Fora dela, ou sem aprovação, cadastro com `V`, `FURO_PARCIAL` sem `V`. Com `F`, o marco sozinho fica sem código. | Nominal. A ponta especial segue a precedência da ata. [app/ponto/supra_juiz.py:386] [app/ponto/supra_juiz.py:530] |

Em turno aberto, o ramo do fato espera o encerramento. Com previsto zero, o ramo residual ainda pode acusar cadastro pelas guardas de data, piso e fio. Isenção encerra as duas leituras. **Com os mesmos insumos, o predicado extraído não muda a classificação da base em nenhuma linha da tabela**, inclusive `V=F=1`. Muda a impressão. No fluxo completo, o novo **dia do piso** pode mudar a classificação. O teste do cartório força essa diferença entre `FURO_PRE_ADOCAO` e `FURO_SEM_COBRANCA`. [app/ponto/supra_juiz.py:240] [app/ponto/supra_juiz.py:267] [app/ponto/supra_juiz.py:287] [app/ponto/supra_juiz.py:472] [app/ponto/tests/test_dia_da_batida_resto35a8.py:239] [nao verificado]

**Impressão e juiz, portanto, não são equivalentes em toda a tabela.** O juiz emite cadastro na parcial `fora` com `V=1` mesmo se `T=0` ou o previsto for positivo. Nos dois casos o hash é nominal. O cartório também limita o marcador por competência e o calcula antes de classificar com a ata. O teste da ponta lavrada prova o veto no classificador puro. A impressão passa sem `protesto_da_ponta`. [app/ponto/supra_juiz.py:401] [app/ponto/supra_juiz.py:481] [app/ponto/services/cartorio.py:1680] [app/ponto/services/cartorio.py:1738] [app/ponto/tests/test_dia_da_batida_resto35a8.py:805] [nao verificado]

## 5. Escritores e leitores

| Campo ou projeção | Escritor e leitor, com o significado |
|---|---|
| `Batida.timestamp`, `tipo`, `retratada_em`, `pergunta_origem` | A porta de batida grava o instante efetivo e a direção. A materialização grava o vínculo de origem, inclusive no reúso. P13 procura em janelas de instante e, para `hora`, confere o dia julgado da PK. Para `data_hora`, confere o instante declarado. A guarda de idempotência mantém a janela bruta. [app/ponto/registro_batida.py:171] [app/ponto/registro_batida.py:224] [app/chamados/services/materializacao.py:1755] [app/chamados/juizes.py:245] [app/chamados/juizes.py:261] [app/chamados/juizes.py:892] |
| `saida_sem_entrada.data`, `hora_tentativa`, `PerguntaDisputa.data_evento` | As duas APIs escrevem o dia da tentativa e, após gravar, confirmam pela PK. A emissão grava `data_evento` pelo dia estruturado do fato. Para `hora`, o leitor usa `data_evento` ou a data do contexto legado. `hora_tentativa` continua sendo o relógio civil local do ato e é lida como evidência. Em batida offline, pode divergir do instante efetivo usado para datar o turno. [app/api/views.py:504] [app/api/views.py:628] [app/api/views.py:738] [app/api/views_core.py:617] [app/api/views_core.py:727] [app/chamados/services/disputa_emissao.py:862] [app/chamados/services/materializacao.py:634] [app/chamados/services/acoes_chamado.py:379] |
| `Turno.data_turno`, mapa por PK, piso de adesão | `turnos` atribui o dia do turno e conserva o dia civil local para marca sem reclamante. Salvar batida entrega o mapa ao cartório pelo sinal. Adesão toma o primeiro valor em ordem de instante e PK. Grade, emissor retroativo e comando supra leem esse piso. Desvio e propositor usam a PK para selecionar o dia e a hora local para medir o marco. Abandono usa o dia do turno para contar datas e o instante da entrada para o limite de 72 horas. [app/ponto/turnos.py:3114] [app/ponto/turnos.py:3172] [app/ponto/signals.py:27] [app/ponto/signals.py:163] [app/ponto/services/adesao.py:28] [app/ponto/management/commands/reconciliar_grade.py:103] [app/ponto/management/commands/emitir_furo_retroativo.py:70] [app/ponto/management/commands/supra_juiz.py:118] [app/chamados/services/desvio_escala.py:59] [app/ponto/propositor.py:360] [app/ponto/management/commands/marcar_abandono_provisorio.py:53] |
| `minutos_previstos`, `minutos_realizados`, `celulas.missing`, `orfas`, `sem_ancora`, `cobertura_parcial`, `periodo_parcial`, `justificado` e flags de cadastro | A grade monta a linha do dia do turno e projeta o realizado do juiz. A ausência vem do cadastro. A grade escreve a posição da batida em relação à parcial e dispensa os marcos cobertos. O leitor da ata repõe os fatos lavrados para os comandos. O vínculo do dia e a folga indefinida alimentam `cadastro_do_dia`. Cartório e supra consomem esses valores; o cartório usa dias civis vizinhos para carregar batidas da impressão. [app/escala/utils.py:1342] [app/escala/utils.py:1938] [app/escala/utils.py:2214] [app/escala/services/leitor_celula.py:563] [app/ponto/supra_juiz.py:162] [app/ponto/services/cartorio.py:1590] [app/ponto/services/cartorio.py:1636] |
| `CelulaDia.impressao`, `julgada_em`, `ata`, `protestos`, `veredito` e status | O cartório monta a ata, calcula a impressão e passa pela porta de lavra. O complemento de status compara a impressão e usa o veredito já lavrado. Folha lê veredito e protestos ao decidir retenção. [app/ponto/services/cartorio.py:995] [app/ponto/services/cartorio.py:1606] [app/ponto/services/cartorio.py:2226] [app/ponto/portas/celula.py:1374] [app/folha/export.py:1428] |
| `resultado.dia_da_jornada`, `detalhe.pontualidade`, `detalhe.dia_de_trabalho`, `testemunha_id` | O motor escreve o mapa por identidade do período. Calculador, DIFF e fechamento leem essa chave. `do_dia` publica no detalhe os insumos que o DIFF imprime. O TSV publica a testemunha devolvida pelo juiz, separada da primeira candidata medida pela sonda. O fuso padrão para as horas locais é `America/Sao_Paulo`, com `USE_TZ=True`. [app/ponto/motor_calculo_v2.py:3011] [app/ponto/calculador/alimentacao.py:370] [app/ponto/calculador/regras.py:765] [app/ponto/management/commands/diff_calculador.py:158] [app/ponto/management/commands/diff_calculador.py:219] [app/chamados/management/commands/medir_ramo_slot_celula.py:109] [app/chamados/management/commands/medir_ramo_slot_celula.py:218] [app/config/settings/base.py:94] |

## 6–7. Escopo e provas

- **Motor.** Pelo aval fornecido, `2663–2690` é o trecho autorizado, condicionado ao pouso do comboio e à titularidade indicada pelo censo. O patch fornecido usa o motor como fonte e traz zero hunk em `motor_calculo_v2.py`. O trecho contém o fallback civil e a herança por distância. O pouso do comboio e a atribuição final do trecho são [nao verificado]. [app/ponto/motor_calculo_v2.py:2663] [app/ponto/motor_calculo_v2.py:2688] [app/docs/LEIS.md:62] [nao verificado]
- **Mecanismos do diff.** O predicado partilhado é uma extração do classificador. A impressão, porém, decide antes da ata e tem guardas próprias. P13 acrescenta leitura do histórico por PK e desloca a fronteira do `except` existente. O DIFF passa a exigir a chave do mapa, deixa `--pares-da-autoridade` como opção de compatibilidade e remove a recuperação por colaborador que a base tinha para falha de alimentação. [app/ponto/supra_juiz.py:227] [app/ponto/services/cartorio.py:1680] [app/chamados/juizes.py:295] [app/chamados/juizes.py:834] [app/ponto/management/commands/diff_calculador.py:56] [app/ponto/management/commands/diff_calculador.py:194]
- **Mutantes sobreviventes.** Em memória, os nove testes de `Resto35A23Test` passaram mesmo removendo, um por vez, a guarda de `folga_nao_definida`, a de `sem_ancora` e a exigência de marco `missing` do predicado. O controle sem marco faltante existente usa **realizado zero**. Ele não alcança o ramo com fato. A sobrevivência na suíte inteira e o resultado dos cinco mutantes anexados são [nao verificado]. [app/ponto/supra_juiz.py:227] [app/ponto/tests/test_dia_da_batida_resto35a8.py:773] [app/ponto/tests/test_dia_da_batida_resto35a8.py:797] [app/ponto/tests/test_dia_da_batida_resto35a8.py:883] [nao verificado]
- **Provas que perderam alcance.** O positivo Django da base aceitava a saída vinculada isolada em D+1. A a29 acrescenta a entrada e passa a exigir a recusa da isolada. É uma mudança coberta no código do teste, com o comportamento anterior do acervo abandonado. O teste C6 que afirma a lista de leituras fornece o mapa por dublê nos dois caminhos. Ele prova a composição do slot, mas esconde a nova leitura real de histórico, células e vínculos. O RED histórico de impressão E3 também passou a pedir a fixture anterior. [app/chamados/tests/test_selo_batida_com_origem.py:99] [app/chamados/tests/test_selo_batida_com_origem.py:107] [app/chamados/tests/test_e3_c8b_sem_banco.py:438] [app/ponto/turnos.py:3214] [app/ponto/tests/test_e3_nb_impressao_memoria.py:4] [nao verificado]

## 8. Folha, TXT e competência

- **Há caminho para mudar a elegibilidade do TXT.** Se o novo piso trocar `FURO_PRE_ADOCAO` por `FURO_SEM_COBRANCA`, a exceção de retenção do primeiro deixa de se aplicar. A exportação monta linhas só para quem recebeu `entra`. Uma mudança de veredito ou ata também pode emitir evento e pedir recálculo. O recarimbo isolado da impressão fica fora dos campos que acordam esse caminho. [app/ponto/supra_juiz.py:49] [app/folha/export.py:1368] [app/folha/export.py:1428] [app/folha/export.py:819] [app/ponto/portas/celula.py:1073] [app/ponto/portas/celula.py:1114]
- **Há caminho para mudar os insumos do fechamento.** P13 pode reprovar uma batida recém-plantada e provocar rollback. Abandono pode deslocar as datas de faltas provisórias, cuja criação passa pela invalidação da projeção. A projeção mais estrita de FT também entra na lavra `DiaPago` versão `oraculo`, em savepoint próprio. As rubricas dessa sombra e os números do `diff_calculador` têm caminho distinto das linhas do TXT, que saem do fechamento selecionado pela exportação. [app/chamados/services/materializacao.py:2186] [app/ponto/management/commands/marcar_abandono_provisorio.py:57] [app/ponto/services/ausencia.py:594] [app/ponto/services/fechamento.py:1471] [app/ponto/services/fechamento.py:1504] [app/folha/export.py:824]
- **Rubricas, bytes de TXT, competências exportadas e 09/2026 em produção:** [nao verificado]. O controle disponível de 09/2026 prova que o comando DIFF lê o mensal gravado e pula a comparação diária quando a empresa está guardada. [app/ponto/management/commands/diff_calculador.py:102] [app/ponto/tests/test_dia_da_batida_resto35a8.py:349]

## FILA

- Já estavam na base a herança e o fallback civil do motor, o fallback de `DiaPago._dia_de`, as derivações civis de disparo e materialização registradas como `J`, e a prova por destino encerrado fora da janela viva. `minutos_do_oraculo` ainda tem o caminho sequencial usado pelo comando `e6_oraculo`. Pelo aval fornecido, a retirada do E6 tem pouso próprio. [app/ponto/motor_calculo_v2.py:2663] [app/ponto/services/dia_pago.py:109] [app/ponto/tests/test_contract_no_batida_date.py:169] [app/chamados/juizes.py:854] [app/ponto/calculador/nucleo.py:42] [app/ponto/management/commands/e6_oraculo.py:153] [nao verificado]
- A divergência potencial entre o dia do turno e `hora_tentativa` em marca offline já existia. A mudança corrige a data provisória nas duas APIs e preserva o escritor da hora. [app/api/views.py:513] [app/api/views.py:628] [app/api/views_core.py:617] [app/chamados/services/acoes_chamado.py:379]

A cópia estava sem metadados Git. As linhas são da árvore disponível e a comparação com a base usa o patch fornecido. A autenticação independente do hash é [nao verificado]. Dos 120 testes selecionados, 119 passaram e um parou ao importar `django.test`. O teste que parou passou isoladamente com um dublê apenas para `SimpleTestCase`. O recorte Django e a suíte inteira são [nao verificado]. [app/ponto/tests/test_dia_da_batida_resto35a8.py:344] [app/core/tests/test_tripwire_contagem_de_pendencia.py:40] [nao verificado]

## 12/12 18:25 · sessao 2b2f9ee9ed3c · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs, os mutantes e a suíte | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105

**Causa e cura.** A Pauta forçava a HE por jornada em toda competência entregue. As duas contas também podiam enxergar batidas diferentes. Agora `GUARDA_COMPETENCIA` aciona a comparação por rubrica. Fora da guarda, o seletor existente fornece o devido da versão declarada, e a Pauta publica pago e devido. O módulo, o help e o cabeçalho descrevem esse alcance. [Pauta](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:55) · [Cadastro da guarda](/home/ronald/wt-codex-par-pelo-turno-181752/app/ponto/services/fechamento.py:39) · [Seletor da HE](/home/ronald/wt-codex-par-pelo-turno-181752/app/core/regua_cct.py:449)

**Fotografia e escrita.** Na guarda, pago, hash e as duas contas saem da mesma transação `REPEATABLE READ, READ ONLY`. Os precedentes da casa usam transação externa durável, com `TransactionTestCase` nos testes. O fechamento em memória trabalha com uma instância destacada. A trava do mensal, a conferência do hash e a publicação da Pauta rodam após a fotografia. [Medição](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105) · [Passivo](/home/ronald/wt-codex-par-pelo-turno-181752/app/chamados/management/commands/medir_passivo_slot_celula.py:182) · [Ramo](/home/ronald/wt-codex-par-pelo-turno-181752/app/chamados/management/commands/medir_ramo_slot_celula.py:264) · [Fechamento em memória](/home/ronald/wt-codex-par-pelo-turno-181752/app/ponto/services/fechamento.py:1154) · [Trava e conferência](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:225) [nao verificado]

**Quem mais lê.** O plano alimenta o cabeçalho, as filhas e o JSON de reversão. Na competência guardada, o JSON leva o devido antigo e as parcelas. O `--reverter` usa a lista de IDs gravados. O catálogo de crons referencia o comando. [Consumidores do plano](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:192) · [Reversão](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/management/commands/pauta_pago_x_devido_exportada.py:307) · [Catálogo](/home/ronald/wt-codex-par-pelo-turno-181752/app/config/crons.py:857)

**Casos e mutantes para o Code**

- **Alcance.** Inverter a guarda faz a 08 calcular 6 h em vez de 4 h e tira da 09 a comparação que cobra antigo 4 h, novo 6 h e pago 3 h, com parcelas 2, 1 e 3. [Caso 08](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:462) · [Caso 09](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:483)

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -107,7 +107,7 @@
 
         from ponto.services.fechamento import GUARDA_COMPETENCIA
 
-        if (mes, ano) in GUARDA_COMPETENCIA:
+        if (mes, ano) not in GUARDA_COMPETENCIA:
             with transaction.atomic(durable=True):
                 with connection.cursor() as cursor:
                     cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
```

- **Fotografia.** `READ COMMITTED` permite que a segunda conta veja a saída gravada pela conexão concorrente. O caso cobra 6 h de devido na medição em curso e 8 h na seguinte, com a cura em 2 h nas duas. [Caso da batida](/home/ronald/wt-codex-par-pelo-turno-181752/app/pautas/tests/test_pauta_pago_x_devido_exportada.py:524) [nao verificado]

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -110,7 +110,7 @@
         if (mes, ano) in GUARDA_COMPETENCIA:
             with transaction.atomic(durable=True):
                 with connection.cursor() as cursor:
-                    cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
+                    cursor.execute('SET TRANSACTION ISOLATION LEVEL READ COMMITTED, READ ONLY') [nao verificado]
                 return self._medir_devido(mes, ano, ids, comparar_he=True)
         return self._medir_devido(mes, ano, ids, comparar_he=False)
 
```

- **Três pares.** Restringir a regra a dois pares devolveria 360 min de HE no caso novo. O teste cobra 600 min, em 120 de HE50 e 480 de HE100. [Caso dos três pares](/home/ronald/wt-codex-par-pelo-turno-181752/app/ponto/tests/test_he_12x36_por_jornada.py:66) [nao verificado]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3365,7 +3365,7 @@
     def _apurar_excedente_da_jornada(self, dia, pares):
         previsto = self._jornada_do_dia(dia)
         versao = self._versao_he_para(dia) if self._versao_he_para is not None else None
-        if len(pares) > 1 and previsto and versao is not None and versao >= VERSAO_HE_POR_JORNADA:
+        if len(pares) == 2 and previsto and versao is not None and versao >= VERSAO_HE_POR_JORNADA:
             faixas = self._faixas_do_excedente_da_jornada(dia, pares, previsto)
         else:
             faixas = [self._faixas_do_excedente_do_par(dia, p, base, previsto) for p, base in pares]
```

A sintaxe dos três arquivos, `git diff --check` e a aplicabilidade dos três patches passaram na conferência estática. Execução dos testes, resultado dos mutantes e comportamento em produção [nao verificado]. [nao verificado]

```text
PAR-PELO-TURNO he_c6: limitar a cura da Pauta à guarda e medir em uma fotografia

Usar a versão declarada nas competências fora da guarda. Na guarda,
medir pago, hash e as duas regras na mesma transação de leitura.
Cobrir 08, 09, a batida concorrente e a HE de três pares.

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105, testemunha=app/ponto/services/fechamento.py:39 e app/ponto/services/cartorio.py:286, RED=app/pautas/tests/test_pauta_pago_x_devido_exportada.py:462 e app/ponto/tests/test_he_12x36_por_jornada.py:66, quem-mais-le=cabeça, filhas e reversão em app/pautas/management/commands/pauta_pago_x_devido_exportada.py:192, juizes novos=0
```

## 12/12 18:20 · sessao 4f74e520db3f · TRIAGEM-TOPO-1212-1820 · leitura · origem=Code

RESUMO: vermelho | bloqueia 7 | proximo: devolver o aval ao Ronald para correcao | onde: x_aval.txt:1, app/docs/LEIS.md:156

### 1. Estado das quinze obras

As referências a `BACKLOG.md` e `CORTES.md` sem prefixo apontam para os anexos do vivo. As referências com `app/docs/` apontam para a cópia.

- **ORACULO-E6-43-DEFEITOS** — Diverge. Congelada às 16:32 de 11/12, fechada às 16:41 pela aposentadoria do oráculo como critério. A remoção ficou para depois do comboio. BACKLOG.md:2884, BACKLOG.md:2885.
- **CUSTO-DE-COORDENACAO-TURNOS-1012-0235** — Diverge. A 0235 é a sucessora da 2305 e consta aberta. O PROXIMO anexado registra a fatia i7 no ar às 18:39, com o primeiro efeito pendente. BACKLOG.md:2932, BACKLOG.md:2933, x_proximos.txt [nao verificado: numeração do trecho].
- **E4C-F8-FILA-POS-POUSO** — Confere. Pousada, com achado fora do marco e passivo do apply em fila. BACKLOG.md:2466, BACKLOG.md:1344, app/docs/RELATO.md:628.
- **EXPIRACAO-DA-ABERTA-COPIA-ANTIGA** — Confere. Pousada em 07/12, retirada da grade em 11/12. BACKLOG.md:1227, app/docs/RELATO.md:62.
- **CRON-NAO-CABE-SOMBRA-87-MIN** — Diverge. Merge, deploy, install e check registrados, com estado **NO AR SEM EFEITO**. O pronto depende da sombra de 13/12 e da manhã na grade nova. BACKLOG.md:875. [nao verificado]
- **CRON-15-SOMBRA-CABE** — Diverge. O vivo ainda registra a c16 reprovada e a c17 em leitura. A grade mudou para 00:13 e a retirada da marca aguarda o efeito da CRON-NAO-CABE. BACKLOG.md:2417, BACKLOG.md:2420, BACKLOG.md:875, app/config/crons.py:241.
- **CLAUDE-MD-ENXUTO-2** — Diverge. A célula conserva o congelamento antigo. O RELATO registra pouso e deploy em 02/12 e a auditoria posterior registra **NO AR SEM EFEITO**. BACKLOG.md:3308, app/docs/RELATO.md:3875, app/docs/RELATO.md:3465.
- **CODEX-FAZ-TUDO-WRAPPER-2** — Confere. Pousada em 29/11. Recibo de merge e fecho transitivo seguem em obra aberta. BACKLOG.md:2034, BACKLOG.md:2036.
- **GUARDA-10-B** — Confere. No ar, com apply da 10 registrado e hash da 09 preservado. A guarda da cópia contém a 09. BACKLOG.md:2147, CORTES.md:671, app/ponto/services/fechamento.py:39.
- **A-TELA-DO-DIA-LE-UM-JUIZ** — Confere. v18 no ar, com itens 2–7 em fila. O corte do juiz único está registrado. BACKLOG.md:2116, BACKLOG.md:2117, CORTES.md:658.
- **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** — Diverge na atribuição. A rota do estoque foi decidida em `RESPOSTAS-2511-0815` e a liberação do merge veio de `PAR-B3-E-BATERIA-RAIZ-2611`. O pouso e a fila residual estão registrados. BACKLOG.md:2638, BACKLOG.md:2315, app/docs/PROMPTS.md:2940, app/docs/RELATO.md:4374.
- **REG33-COMP08-PELA-L113** — Confere quanto à regra do recálculo. A materialização ainda depende do ato humano e a linha exige o aviso ao DP antes do fechamento da disputa. BACKLOG.md:2138, app/docs/LEIS.md:161, app/docs/RELATO.md:4541.
- **LEI-EXPORTADA-B-2511** — Confere quanto à decisão. Fora da guarda, vale o recálculo genérico, com TXT anterior preservado, DIFF prévio para ato de frota e aviso ao DP. app/docs/PROMPTS.md:2957, app/docs/LEIS.md:161.
- **FERIADO-L097-MOTOR** — Confere. No ar, com prova de frota da 10 incompleta e c2 ainda dependente da FUJ. BACKLOG.md:2319, BACKLOG.md:2320, app/docs/LEIS.md:117.
- **FERIADO-POR-POSTO** — Confere. No ar sem apply, com fatia posterior da borda do feriado registrada. BACKLOG.md:2106, CORTES.md:632, app/docs/RELATO.md:4912.

**LEIS.md:156** trata do caso A9 de pareamento, na L-133. A L-113 está em `app/docs/LEIS.md:160` e o cruzamento com DINHEIRO 2 em `app/docs/LEIS.md:161`. O cruzamento responde à regra do recálculo da 08. O fechamento da disputa e a rota do estoque de pares têm decisões próprias. app/docs/RELATO.md:4541, app/docs/PROMPTS.md:2940.

### 2. Triagem por ID

ID b68aa19a98 | MARCAR | CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | Sessão chama wrapper diretamente | app/docs/PROMPTS.md:3658, app/docs/PROMPTS.md:3660

ID a9e2ccadbd | MARCAR | CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | Corte define autoria e cobertura | app/docs/PROMPTS.md:3658, app/docs/PROMPTS.md:3660

ID 23b439667d | FICA | ORACULO-E6-43-DEFEITOS, efeito financeiro do achado de escala | A aposentadoria supera a pergunta sobre R1. A linha também registra alteração de minutos sem DIFF e reversão, com conclusão [nao verificado] | BACKLOG.md:2884, app/docs/RELATO.md:24

ID 618bb5f2a2 | FICA | ORACULO-E6-43-DEFEITOS, segunda pausa fixa no espelho | Restaurar o leitor do main preservou o valor anterior. A decisão sobre descontar a segunda pausa está [nao verificado] | app/docs/RELATO.md:1122, app/docs/BACKLOG.md:1616

ID faa019a456 | FORA | Despacho de comboio e registro da posição da REGEN-09 | - | app/docs/RELATO.md:90, app/docs/RELATO.md:628, app/docs/BACKLOG.md:1522

ID bdadd1a563 | MARCAR | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | Ronald liberou e obra pousou | app/docs/PROMPTS.md:3571, app/docs/RELATO.md:62

ID 2ad54897d2 | MARCAR | E4C-F8-FILA-POS-POUSO | RED e sonda comprovados | app/docs/RELATO.md:1798, app/docs/RELATO.md:1814, app/docs/RELATO.md:628

ID 2294030943 | FICA | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA, candidatos e níveis 8h/13h | O corte definiu o juiz e a borda da presença. Férias, afastamentos e níveis foram registrados como achados | app/docs/PROMPTS.md:3566, app/docs/PROMPTS.md:3570

ID 1ee4b20504 | MARCAR | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | Censo entregue e registrado | app/docs/RELATO.md:161

ID 25a774601f | FORA | Pergunta da OBRA-PRONTA-ACORDA sobre a duração do estado pousada | - | app/docs/RELATO.md:187, app/docs/BACKLOG.md:2422

ID afab0f6439 | MARCAR | CRON-NAO-CABE-SOMBRA-87-MIN | B6 e colisões corrigidos | app/docs/RELATO.md:241, app/docs/RELATO.md:249, BACKLOG.md:875

ID f1d3408f6f | FORA | Cinco perguntas do contrato ACORDA v3 | - | app/docs/RELATO.md:4054, app/docs/RELATO.md:3874

ID 16eb2efd75 | MARCAR | CLAUDE-MD-ENXUTO-2 | Critério substituído e obra pousada | app/docs/PROMPTS.md:3353, app/docs/RELATO.md:3875

ID cad81d2f14 | FICA | CRON-15-SOMBRA-CABE, aceite da grade e alarme da sombra | A grade nova aguarda efeito. O código ainda registra rc 2 como alarme e permite carimbo OK na ausência de erros e divergências | BACKLOG.md:875, BACKLOG.md:2417, bin/sombra.sh:514, bin/sombra.sh:568

ID b45e1cd03d | FICA | CODEX-FAZ-TUDO-WRAPPER-2, fecho transitivo e recibo fora do fluxo de merge | A fila do abridor único mantém as duas questões abertas | BACKLOG.md:2036

ID fa5a5db026 | FICA | FERIADO-L097-MOTOR, FT como única rubrica no TXT | O item 2 foi para INCOMPLETO. A resposta do classificador para esse caso está [nao verificado] | app/docs/RELATO.md:4147, app/docs/BACKLOG.md:1342

ID e163f9a097 | FICA | PAR-RELAMPAGO-A-LISTA-DO-ADMIN, itens 2–4 do opus | O DIFF da comp 11 foi publicado para o pouso. Comentário, lock e reapresentação das duas batidas seguem em fila | app/docs/RELATO.md:4374, BACKLOG.md:2315

ID 3888808b32 | FORA | Medida e decisão de ordem do R1, com menção à equivalência com o oráculo | - | app/docs/RELATO.md:4400

ID 576cc98130 | FORA | Despacho de DIA-DA-BATIDA e O30 com nota de andamento do PAR | - | app/docs/RELATO.md:4401

ID 2bdc9b634a | FORA | Despacho de ABONO, R1 e O30 que cita a vaga do PAR | - | app/docs/RELATO.md:4402

ID 92f79f9bfd | FICA | FERIADO-L097-MOTOR c2 e CRON-15-SOMBRA-CABE, dependências da fila | A linha mistura a pergunta do cron com a c2 e outras obras. A c2 ainda espera a FUJ | app/docs/RELATO.md:4423, BACKLOG.md:2320, BACKLOG.md:2417

ID ee73fc488c | FICA | PAR-RELAMPAGO-A-LISTA-DO-ADMIN, dono da Pauta DP e fallback de dia vivo | O handback deixa as duas perguntas registradas. Resposta específica às duas [nao verificado] | app/docs/RELATO.md:4462

ID 8b8c24ba0a | FICA | A-TELA-DO-DIA-LE-UM-JUIZ, contagem de protestos | A fila v18 ainda registra trava por dia e mudança de sentido no dry-run | BACKLOG.md:2117

ID 97cf488b23 | MARCAR | GUARDA-10-B | Vigia ficou só no dry | app/docs/RELATO.md:4538, app/ponto/management/commands/recalcular_fechamento.py:102, BACKLOG.md:2147

ID 450d9665da | FICA | REG33-COMP08-PELA-L113, disputa #5910 e data da saída | O fechamento humano dispara materialização na 08 exportada. Aviso ao DP e confirmação da data da saída [nao verificado] | app/docs/RELATO.md:4541, app/chamados/signals.py:127

ID 5b4efaa088 | FICA | LEI-EXPORTADA-B-2511 e REG33, aviso ao DP da 08 | A regra está escrita. A mesma linha mantém o censo do aviso em curso, com conclusão [nao verificado] | app/docs/LEIS.md:161, BACKLOG.md:2138

ID f20661d8f8 | FICA | A-TELA-DO-DIA-LE-UM-JUIZ e CADEIA-DO-CONTRATO-20, dependências de TIPO e LASTRO | A linha mistura a espera histórica da A-TELA com passos próprios da cadeia | app/docs/RELATO.md:4603, app/docs/BACKLOG.md:2101

ID 79ba0b27ec | FICA | A-TELA-DO-DIA-LE-UM-JUIZ v2c e PONTA, resíduos da revisão | A revisão tem resposta registrada. A mesma linha trata da PONTA, cuja fila ainda inclui folga com batida | app/docs/RELATO.md:4672, app/docs/BACKLOG.md:2225

ID ca66ab727d | FICA | A-TELA-DO-DIA-LE-UM-JUIZ e PONTA, folga com batida | A pergunta própria de sem par pousou. O contraexemplo da PONTA segue na fila | BACKLOG.md:2261, app/docs/BACKLOG.md:2225

ID 1114d8b586 | FICA | A-TELA-DO-DIA-LE-UM-JUIZ v2c, retenção do intermitente | O veto à reabertura foi explicado e a pergunta própria pousou. A linha também carrega a pendência dos 21 dias | app/docs/RELATO.md:4677, BACKLOG.md:2261, app/docs/RELATO.md:4729

ID 41a2dca3af | FICA | A-TELA-DO-DIA-LE-UM-JUIZ, slots do intermitente em dia sem trabalho | Cobrar I3/I4, liberar a retenção ou encaminhar como cadastro segue [nao verificado] | app/docs/RELATO.md:4729

ID 9d20378a1a | FORA | Entrega do VIGIA-DO-TMUX, com menção à marca CRON-15 | - | app/docs/RELATO.md:4831, CORTES.md:656

ID 2128c30c97 | FICA | FERIADO-POR-POSTO, tratamento dos 25 vínculos existentes | A medição resolveu o gatilho NAO_ADMIN. O tratamento dos vínculos gravados ficou para a lista do admin, com conclusão [nao verificado] | app/docs/RELATO.md:5092, app/escala/models.py:919

ID 2e9860e31a | FICA | FERIADO-POR-POSTO, criação de trecho retroativo e ramo existente do vínculo | O corte resolveu os dois defaults de nascimento. A linha também registra copiadores fora do juiz, e o trecho retroativo ainda copia a chave | app/docs/RELATO.md:5101, app/docs/BACKLOG.md:737, app/colaboradores/services/vinculo.py:979

ID 5ee5b5a27c | MARCAR | FERIADO-POR-POSTO | Achado 31 decidido e entregue | app/docs/RELATO.md:5101, app/docs/RELATO.md:4912, app/escala/models.py:905

ID ca4e11049b | MARCAR | FERIADO-POR-POSTO | Lista saiu do portão | app/docs/RELATO.md:4915, app/docs/PROMPTS.md:2784

ID 31ab3042cc | FICA | FERIADO-POR-POSTO A5, apply e invalidação em exportada, com CADEIA-DO-CONTRATO-20 | O pouso registrado foi sem apply. A linha também carrega a invalidação de `previsto_em` e a cadeia aberta | app/docs/RELATO.md:5149, app/docs/RELATO.md:4912, app/docs/BACKLOG.md:2448, app/docs/BACKLOG.md:2101

ID 148872a902 | FORA | Auditoria do PRONTO da E4C-F5 | - | app/docs/RELATO.md:5264

ID 365ca4a49a | MARCAR | FERIADO-POR-POSTO | R7 e C2/A3 respondidos | app/docs/PROMPTS.md:2654

### 3. Travas que uma marca pode afetar

- **450d9665da** é a trava operacional mais direta. Preserva o aviso ao DP antes do ato humano de fechar a disputa #5910. O fechamento chama a retomada das regularizações após o commit e o RELATO associa esse ato à mudança no FM exportado da 08. **5b4efaa088** conserva a pendência do aviso. app/docs/RELATO.md:4541, app/chamados/signals.py:127, BACKLOG.md:2138.
- **618bb5f2a2** e **23b439667d** preservam a questão de escala e o achado financeiro, respectivamente. **2128c30c97**, **2e9860e31a** e **31ab3042cc** preservam o tratamento de vínculos existentes, os caminhos de criação de vínculo e o apply com efeito em competência. **41a2dca3af** preserva a decisão sobre a retenção do intermitente. app/docs/RELATO.md:1122, app/docs/RELATO.md:24, app/docs/RELATO.md:5092, app/colaboradores/services/vinculo.py:979, app/docs/RELATO.md:5149, app/docs/RELATO.md:4729.
- **e163f9a097** registra B3 e exigência de decisão do Ronald. A liberação encontrada valeu para aquele pouso com o pacote FOCO-COMP11. **97cf488b23**, **bdadd1a563** e **ca4e11049b** apontam para travas históricas com liberação ou mudança de condição documentada. app/docs/RELATO.md:4380, app/docs/RELATO.md:4538, app/docs/PROMPTS.md:3571, app/docs/RELATO.md:4915.
- O código de despacho ignora linha com `RESPONDIDA por` em qualquer posição. O leitor do B3 procura a marca no início, exige reconhecer a pergunta, verifica se há outra pergunta aberta e exige aprovação posterior para a árvore. Uma marca no fim pode afetar o despacho sem produzir a resposta que o B3 lê. Trava armada ou efeito automático por ID em produção [nao verificado]. bin/hook_stop_fila1.py:1763, bin/disjuntor.py:1086, bin/disjuntor.py:1187, bin/disjuntor.py:1979.

### 4. Decisão sobre o aval

**O aval inteiro volta ao Ronald.** São sete divergências de premissa: seis nas obras acima e uma no endereço da lei. O próprio aval manda voltar ao chat quando a conferência diverge. Os IDs `MARCAR` indicam elegibilidade para um aval corrigido. x_aval.txt:1, BACKLOG.md:2884, BACKLOG.md:2933, BACKLOG.md:875, BACKLOG.md:2417, app/docs/RELATO.md:3875, app/docs/PROMPTS.md:2940, app/docs/LEIS.md:156.

Os IDs `FICA` aplicam a ressalva que já existe no aval para perguntas ainda úteis a uma fatia aberta. Eles ficam sem marca mesmo após a correção das sete divergências. x_aval.txt:1.

## 12/12 18:19 · sessao 67a60c5e5f2e · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: REDUZIR ESCOPO, fechar a forma do HPD no cadastro e restaurar o leitor de dia da base | onde: app/escala/models.py:890

**DECIDIDO PELA LEI — PARADA 3, LEI-AKITA 1, 2, 6 e 9 | contestável.** Dos três bloqueios da c33, dois são regressões do diff. O conflito de chaves é reproduzível no `save()` direto em Python, sem produtor identificado nas portas de produção lidas. A mudança de trabalho para folga altera um leitor operacional. A escrita parcial já podia separar o modo calculado do modo gravado na base e fica fora da garantia desta guarda. O aval vigente pede a trava no cadastro e uma lista para o DP. `CLAUDE.md:11` · `CLAUDE.md:24` · `CLAUDE.md:31` · `CLAUDE.md:193` · `x_aval_1615.txt:1` · `x_laudo_c33.md:9` · `x_laudo_c33.md:11` · `x_laudo_c33.md:13`

## 1. Os três bloqueios

| Bloqueio | Classificação e conferência |
|---|---|
| **1. `'0'` com 60 e `0` com 59 no mesmo mapa** | **Criado pelo diff.** A base percorria os dois pares explícitos e recusava o de 59. A c33 aceita as duas chaves na validação de forma, pula os dois pares no percurso de até 360 minutos e, no percurso longo, lê apenas `'0'`, que tem precedência sobre `0`. Na serialização, as duas chaves viram o mesmo nome JSON. O laudo reproduziu em memória a sobra do valor de 59 na ordem dada. A gravação desse exemplo no PostgreSQL está [nao verificado]. `x_diff_base_c33.patch:1` · `app/escala/models.py:224` · `app/escala/models.py:609` · `app/escala/models.py:630` · `app/escala/models.py:725` · `x_laudo_c33.md:9` |
| **2. `save(update_fields=['horarios_por_dia'])`** | **Defeito de escrita parcial preexistente, exposto pelo novo contrato.** A base já derivava `intervalo_modo`, chamava `full_clean()` e repassava `update_fields` ao ORM. No exemplo, remover o único par faz a instância validar em `duracao`, com 60, enquanto o banco conserva `fixo`. A base também podia gravar essa combinação e, ao relê-la, pulava o piso do HPD sem par e do padrão fixo sem janela. A c33 passa a ler zero no modo `fixo` e acusa a linha no quadro. O mecanismo é antigo. A divergência entre o aceite da escrita e a nova guarda na releitura é o que a c33 expõe. `x_diff_base_c33.patch:1` · `app/escala/models.py:234` · `app/escala/models.py:816` · `app/ponto/juiz_batida.py:149` · `app/relatorios/pendencias.py:135` · `x_laudo_c33.md:11` |
| **3. `{'0': None}` em personalizada** | **Criado pelo diff e fora da mudança autorizada.** Na base, **segunda é dia de trabalho (`True`)**, porque `'0'` está presente. Na c33, o valor nulo vira `False` no leitor de dia. `marcos_do_dia()` continua usando as pontas do padrão, com a pausa conforme o modo. A forma do HPD já era inválida para gravação. A menor mudança é restaurar `return str(data.weekday()) in m` no leitor operacional e resolver a chave inteira só na guarda de cadastro. O teste atual prova a recusa do `clean()`, mas falta provar o `True` na leitura do legado. `x_diff_base_c33.patch:1` · `app/escala/models.py:338` · `app/escala/models.py:732` · `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259` · `x_aval_1615.txt:1` |

**Portas de produção lidas**

- **Wizard e Admin.** Nenhum produz a mistura do bloqueio 1. O wizard serializa um objeto JSON e o servidor usa `json.loads`. O Admin recebe o `JSONField` pelo `ModelForm`. Os dois fazem gravação completa. Um POST com valor interno `null` pode entregar a entrada inválida do bloqueio 3 à validação. A UI normal do wizard monta um objeto com `hi` e `hf`, e o modelo recusa o valor nulo antes de gravar. Ocorrência real de POST [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:444` · `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/admin.py:8` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:732`
- **Derivação, cópia e comandos.** `ajustar_escalas_auto` recarrega o original do banco, ajusta pontas, duração ou folga e faz `save()` completo. Pode carregar um `null` legado para a validação, que o recusa. A cópia do Plano cria sem HPD. O único `save(update_fields=...)` de `TipoEscala` encontrado fora de teste é `reclassificar_base`, para **`['tipo_base']`**, chamado por `diff_reclassificar_partido`. O comando reverte no ensaio e pode gravar com `--aplicar`. O chamador que grava **`['horarios_por_dia']`** está em teste. Nenhuma dessas portas produz os contraexemplos 1 ou 2, nem grava o nulo do 3. `app/core/portas.py:477` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:61` · `app/escala/management/commands/ajustar_escalas_auto.py:95` · `app/ponto/management/commands/diff_reclassificar_partido.py:255` · `app/ponto/management/commands/diff_reclassificar_partido.py:274` · `app/escala/tests/test_grade_personalizada.py:29`
- **Importação e estoque.** O endpoint AEJ retorna 410. O importador desativado criava tipos sem HPD. A view menciona sincronização externa pelo banco, cujo conteúdo está [nao verificado]. A sonda conta 407 tipos, com 304 HPDs `None`, 55 `{}` e 48 mapas. Ela não abre os valores internos dos mapas. A presença de `{'0': None}` está [nao verificado]. Se existir, o vínculo sem célula gravada pode ler a previsão alterada, assim como o propositor. Uma célula existente fornece primeiro seu `trabalha` gravado. `app/ponto/views.py:58` · `app/ponto/legacy/aej_importer.py.disabled:94` · `x_sonda_prod_1606.txt:2` · `app/escala/models.py:1124` · `app/escala/models.py:1354` · `app/escala/models.py:1401` · `app/escala/services/propositor.py:225`

**A chave deve ser decidida na fronteira de validação do HPD de `TipoEscala`.** Num objeto que voltou do `JSONField`, as chaves são texto. O inteiro existe no dicionário Python antes da gravação. Na passagem que já lê a forma do HPD, identifique uma vez cada dia canônico de `'0'` a `'6'`. Para manter o aceite de um inteiro isolado no `save()` direto, trate-o como o mesmo dia textual e recuse a colisão nas duas ordens, antes de escolher a pausa. A guarda usa essa seleção. A leitura operacional conserva a presença da chave textual, inclusive no legado nulo. Esse encaixe é técnico e evita decidir a forma em cada consumidor. `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:717` · `x_laudo_c33.md:3` · `x_laudo_c33.md:9` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `.claude/skills/paradas-e-avais/SKILL.md:40`

## 2. Por que o laço reabre e o que sai

A série começou na fábrica, passou pelo relatório e voltou ao modelo. Nas últimas voltas, o alerta migrou da forma do HPD e da geometria para a faixa de 15, o modo no Admin e a seleção de dias. Na c32 → c33, o caminho de `onde` continua `app/escala/models.py` e os bloqueios sobem de dois para três. O motivo técnico é que a guarda passou a usar o leitor de dia operacional. Ajustar esse leitor para alcançar a chave inteira na gravação mudou também a previsão do legado já gravado. `x_serie_verificadores.txt:1` · `x_serie_verificadores.txt:11` · `x_serie_verificadores.txt:16` · `x_serie_verificadores.txt:19` · `x_serie_verificadores.txt:20` · `x_serie_verificadores.txt:21` · `x_serie_verificadores.txt:22` · `CLAUDE.md:193` · `app/escala/models.py:618` · `app/escala/models.py:890`

**MENOS-E-MAIS** dá o tamanho funcional: trava na origem e aviso simples, com o cálculo como estava. O cabeçalho literal **ENTRADA-DE-OBRA** no `CLAUDE.md` está [nao verificado]. A regra escrita de entrada é por classe e padrão. Aqui a classe é cadastro de jornada longa com pausa insuficiente. A sonda justifica uma lista de conferência, com a 157 nomeada no aval, e não demonstra uma obra de saneamento de HPD. `x_aval_menos_e_mais.txt:1` · `x_aval_1615.txt:1` · `CLAUDE.md:61` · `CLAUDE.md:153` · `app/docs/CORTES.md:462` · `app/docs/CORTES.md:628` · `x_sonda_prod_1606.txt:2`

Podem sair a alteração do leitor operacional, a troca da chamada do O62 e a extração de `_intervalo_do_template` com seu registro de composição. Basta pedir **explicitamente** a leitura de cadastro ao próprio `intervalo_cadastrado`, preservando o significado das chamadas históricas com e sem data. Pode sair também o seletor `incluir_padrao` usado pelo validador privado, se sua prova passar pelo `clean()` ou `save()`. Mantenha as asserções de valor e fonte do O62 e o erro isolado por tipo no GET. A investigação geral de CSV e folgas legadas fica na fila. `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/core/tests/test_medida_turno_do_par.py:145` · `app/escala/models.py:596` · `app/escala/models.py:714` · `app/escala/tests/test_w6x1_horario_por_dia.py:43` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `x_contrato_laco_c30.md:24`

## 3. Contrato final da próxima volta

**Entregas e alcance.** `app/escala/models.py`, `app/escala/admin.py` e `app/ponto/juiz_batida.py` fecham a escrita completa pelo wizard, Admin, criação e derivação. Jornada cadastrada **acima de 360 minutos brutos** com pausa **abaixo de 60** e sem a flag de indenização recusa com motivo e sem gravar. O padrão entra onde fornece a jornada prevista. O HPD fornece a jornada e a pausa do próprio dia. Em 12x36 e 24x48, qualquer weekday pode receber plantão. Preserve também a recusa da base para um HPD longo com **par explícito** abaixo do piso em folga nominal, observada a dispensa do aval. O Admin pode cadastrar esse par e a troca de plantão pode usar seus marcos. Até 360 minutos, preserve as respostas da base, inclusive o HPD de 5 h com par curto em folga e o fixo de 5 h sem par. Preserve a validação dos dois pares escalares que passam a ser somados. `x_aval_1615.txt:1` · `x_aval_desenho_1225.txt:1` · `x_contrato_laco_c30.md:17` · `x_decisao_laco_c31b.md:15` · `x_diff_base_c33.patch:1` · `app/escala/models.py:17` · `app/escala/models.py:699` · `app/escala/models.py:848` · `app/ponto/portas/celula.py:810` · `app/ponto/management/commands/gerar_celulas.py:88`

**Lista DP.** `app/escala/views.py`, `app/relatorios/pendencias.py` e `app/templates/escala/tipos_lista.html` projetam a mesma resposta de piso 60, usando o modo gravado e uma linha por tipo com vínculo vigente hoje. Início e fim são inclusivos. Informe código e motivo do HPD ilegível sem perder as demais linhas. A 157 do teste é sintética, em `fixo`, zero, flag desligada e dois vínculos. O aval nomeia a 157. A equivalência com o rótulo `590` da sonda está [nao verificado]. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `x_aval_1615.txt:1` · `x_sonda_prod_1606.txt:33`

**Fora do alcance da guarda nova.** Escrita parcial dos insumos de intervalo, `QuerySet.update`, `bulk_create`, SQL e sincronização externa. Também ficam fora o dia real criado por troca, convocação ou edição de célula, a fase do vínculo e a reclassificação da previsão operacional. Mapa ambíguo e valor interno nulo recebem erro de **forma** na gravação, antes do piso. Chave textual não canônica como `'00'` e personalizada vazia ficam fora da seleção nova de dias e seguem na fila de qualidade. O lote sintético dos testes serve para montar estoque legado. `app/escala/models.py:717` · `app/escala/models.py:822` · `app/escala/services/cadastro_tipo.py:136` · `app/ponto/portas/celula.py:711` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:149` · `x_contrato_laco_c30.md:24` · `CLAUDE.md:171`

**Tamanho proposto.** Dezenas de linhas de produção no delta sobre a c33, com saldo menor que o diff atual. Para o patch final contra a base, a estimativa é **100–160 linhas novas de produção** nos seis arquivos acima, mais a linha de inventário se a data fixa continuar necessária. Parametrize os testes nos módulos existentes. É uma meta de revisão. A contagem do patch futuro está [nao verificado]. `x_diff_base_c33.patch:1` · `app/core/datas_cravadas.py:39` · `app/docs/CORTES.md:630` · `x_aval_menos_e_mais.txt:1`

| Aceite | Resposta da regra e mutante que deve morrer |
|---|---|
| **`test_save_piso60_padrao_e_hpd_fixo_0_59_60`**, **`test_save_turno_de_361_minutos_exige_60`** e **`test_save_dispensa_piso60_no_hpd_indenizavel_de_sabado_e_domingo`** | Padrão e HPD recusam 0/59 e gravam 60. Em 360, 14 recusa e 15 aceita. Em 361, 59 recusa e 60 aceita. Flag ligada aceita 59 no sábado e domingo. Mutantes: aceitar 59, pular 361 ou dispensar só em dia útil. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116` · `app/escala/tests/test_hpd_art71.py:117` |
| **`test_save_recusa_colisao_hpd_antes_do_json`**, **`test_save_recusa_hpd_personalizado_com_chave_inteira_abaixo_do_piso`** e **`test_leitura_do_hpd_nulo_preserva_dia_previsto`** | Colisão nas duas ordens recusa sem gravar. Inteiro isolado na segunda **e no sábado** recusa 59 e grava 60, relendo chave textual. Legado `{'0': None}` dá `True` na segunda e recusa no `clean()`. Mutantes: escolher um lado da colisão, cobrir inteiro só na segunda ou testar valor em vez de presença no leitor. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259` · `x_laudo_c33.md:9` · `x_laudo_c33.md:13` |
| **`test_save_preserva_piso15_do_hpd_em_folga_e_aceita_hpd_fixo_sem_par`**, **`test_hpd_longo_com_par_em_folga_preserva_recusa`**, **`test_save_recusa_hpd_falso_que_nao_e_mapa_e_aceita_hpd_ausente`** e **`test_save_valida_a_geometria_dos_dois_pares`** | Preservar os casos de 15 e o par explícito longo de 59 em folga. `[]`, `False`, `0` e `''` recusam, `None` e `{}` passam. Dois pares de 30 separados ou contíguos na virada passam. Sobreposição e segundo par fora do turno recusam. Mutantes: pular a folga declarada, retornar por falsidade ou ignorar o segundo par. `app/escala/tests/test_hpd_art71.py:91` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_hpd_art71.py:195` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:151` · `x_diff_base_c33.patch:1` |
| **`test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva`**, **`test_dp_ve_o_quadro_e_uma_linha_157_de_0_para_60`** e provas do GET | Admin devolve erro de formulário para 59 e para fixo sem par com duração zero. Com 60, grava `fixo`. GET prova uma 157, início e fim inclusivos, erros de HPD isolados e supervisor sem quadro. Mutantes: retirar derivação do Admin, duplicar por vínculo ou tornar a vigência exclusiva em qualquer ponta. Preservar número e fonte nas duas provas históricas do juiz. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:221` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:184` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:188` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:265` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` |

**Fecho e fila.** Code confere a triagem antes de abrir a volta. Registrar REDs por caso contra c30, c31b e c33, GREEN e mutantes identificados. Conferir a reposição exata das fixtures da c14, rodar a suíte inteira e colher Opus final novo sobre a mesma árvore, com o escalonamento do item 5(d) pelas voltas já registradas. O laudo registra 147 testes do recorte, com M1–M3 mortos. A suíte inteira, os REDs individuais anteriores, a reposição exata das fixtures e o Opus final estão [nao verificado]. `CLAUDE.md:193` · `.claude/skills/cura-e-selos/SKILL.md:35` · `x_decisao_laco_c31b.md:51` · `x_aval_desenho_1225.txt:1` · `x_red_recorte.txt:1` · `x_laudo_c33.md:32`

- **SDF automático** vai para `SDF-CADASTRO`, pois depende de cadastro nomeado e leitor. **Mínimos por CCT e a primeira linha da regra na ABRANGÊNCIA** vão para `CCT-CADASTRO-CONTRATO-1112-0915`. A sonda mostra `campos_sdf: []`. Pautas, reacendimento, fecho local e fábrica foram retirados pelo corte. `x_contrato_laco_c30.md:9` · `x_contrato_laco_c30.md:23` · `x_sonda_prod_1606.txt:40` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1835` · `x_aval_1615.txt:1`
- **Escrita parcial e qualidade do estoque** ficam na fila: coerência de gravação parcial do HPD e modo, `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. São problemas de persistência ou diagnóstico fora da trava aprovada. Correção do estoque pelo DP segue pela porta existente e com os avais exigíveis. `app/escala/models.py:822` · `x_contrato_laco_c30.md:24` · `x_decisao_laco_c31b.md:56` · `CLAUDE.md:171` · `app/docs/LEIS.md:122`

## 4. Pergunta de lei

**Nenhuma aberta para esta volta.** As candidatas lidas delimitam o que cada uma responde. `CLAUDE.md:174` · `CLAUDE.md:180` · `app/docs/LEIS.md:138`

- **L-001, L-002, L-007, L-123 e W12X36-HPD** dão a origem, o escritor, a fonte única e a precedência do horário do dia. A representação da chave e o encaixe do Admin são decisões técnicas pela PARADA 5. Esses textos não definem a atualização parcial do ORM. `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:144` · `app/docs/CORTES.md:352` · `.claude/skills/paradas-e-avais/SKILL.md:40`
- **L-004, L-020, L-061, L-092 e L-099** protegem o escopo, a célula gravada, a leitura pela ata, a competência exportada e a separação entre código e dado. Elas não definem o significado de um HPD nulo. A preservação de `True` decorre da resposta comprovada da base e do limite do aval de cadastro. `app/docs/LEIS.md:62` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:95` · `app/docs/LEIS.md:125` · `app/docs/LEIS.md:122` · `x_diff_base_c33.patch:1` · `x_aval_1615.txt:1`
- **L-031 e L-032** dão a autoridade da indenização e do intervalo cadastrado. O aval dá a dispensa do piso de 60. Esses textos não identificam um SDF sem cadastro, não fixam o mínimo por CCT e não resolvem o gatilho bruto ou líquido na **apuração** do RAMO2-B. Para esta guarda, o contrato conserva as pontas brutas de cadastro e escreve as respostas de aceite pela L-110. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:136` · `app/docs/RELATO.md:4318` · `app/docs/BACKLOG.md:1835` · `x_aval_1615.txt:1` · `x_decisao_laco_c31b.md:64`

A conclusão é de leitura estática. A identidade integral da cópia com o hash informado, a execução independente dos testes e a ocorrência dos três contraexemplos em produção estão [nao verificado]. `x_laudo_c33.md:5` · `x_sonda_prod_1606.txt:2` [nao verificado]

## 12/12 18:15 · sessao 0d1dfa9383ba · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: voltar ao chat com a medida de 08/10, corrigir o escopo e a atribuição da Pauta e publicar o impacto no RELATO | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130

## BLOQUEIO

1. **A exceção da Pauta da 09 foi aplicada ao comando genérico.** O comando aceita qualquer mês e ano com TXT vigente e sempre força a v6 para o devido novo. A chamada já documentada para a 08 pode, portanto, publicar HE pela fórmula nova fora do horizonte. Na sombra, forçar v6 moveu **+1,39 h de HE na 08** e **+8,19 h na 10**. Esses deltas são da simulação. A publicação de Pauta para esses colaboradores está [nao verificado]. `x_aval_1530.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:22` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:74` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:118` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `x_medida.txt:6` · `x_medida.txt:17`
2. **A parcela “cura” pode incorporar uma mudança de fato entre as duas leituras.** `_medir` compartilha `agora`, mas executa dois fechamentos que consultam as batidas separadamente, sem uma fotografia comum dos insumos. Se um terceiro par de 60 min entrar entre as duas consultas de uma jornada de `240 + 240`, com previsto de 120 e sem outros ajustes, o antigo lê 240 min de HE e o novo lê 420. A Pauta atribui 180 min à cura, embora, sobre os fatos atualizados, a diferença entre fórmulas seja 120 min. A trava posterior confere o hash do mensal gravado. Ocorrência dessa corrida na sombra ou em produção [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:115` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207` · `app/ponto/services/fechamento.py:857` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3348`
3. **A medida existe no anexo. A condição de pouso segue aberta.** Pela versão declarada, a sombra voltou com delta mensal zero de 08 a 12. Forçando a fórmula nova, houve movimento na 08, na 09 e na 10. Na 09 foram três colaboradores e **+18,03 h de HE**, com rubricas discriminadas. Na 11 foram zero diferenças em 629 registros. O aval manda voltar ao chat diante do efeito medido fora de 09/11. A publicação dessa medida nominal por rubrica no `RELATO` e uma decisão posterior sobre 08/10 estão [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1530.txt:1` · `x_medida.txt:5` · `x_medida.txt:6` · `x_medida.txt:10` · `x_medida.txt:11` · `x_medida.txt:12` · `x_medida.txt:13` · `x_medida.txt:14` · `x_medida.txt:16` · `x_medida.txt:17` · `x_medida.txt:22` · `x_medida.txt:23` · `x_medida.txt:25` [nao verificado]

## 1. Cláusulas dos avais

| Cláusula | Veredito |
|---|---|
| **1505 — adendo à PAR, V3-HE-ÂNCORA e L-085** | **Entregue no motor.** Usa os pares já julgados pelo percurso mensal e consome o previsto em ordem de entrada. A preservação dos casos 7, 10 e 14 e dos nove controles no hash final está [nao verificado]. `x_aval_1505.txt:1` · `app/docs/RELATO-ARQUIVO.md:48142` · `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:2810` · `app/ponto/motor_calculo_v2.py:2910` · `app/ponto/motor_calculo_v2.py:3348` |
| **1505 — restringir a 12x36 e provar Plantão e Intermitente** | **Entregue.** O ramo exige a classe efetiva e o ciclo cadastrado. Há controles de Plantão, Intermitente e geometria 12x36 com ciclo 6x1. `app/ponto/motor_calculo_v2.py:2796` · `app/ponto/tests/test_he_12x36_por_jornada.py:177` · `app/ponto/tests/test_he_12x36_por_jornada.py:187` · `app/ponto/tests/test_he_12x36_por_jornada.py:194` |
| **1505 — guarda da 09, gravado intocado, Pauta com `calcular_devido=True`** | **Entregue quanto à leitura e à proteção do gravado. Parcial quanto à Pauta**, pelo alcance e pela atribuição descritos acima. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:761` · `app/ponto/services/fechamento.py:780` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418` |
| **1505 — impacto por colaborador e rubrica na 09/11, escrito no RELATO antes do pouso** | **Parcial.** Medição mensal anexada, com a função real segundo o relato da sonda. Publicação no `RELATO` [nao verificado]. `x_aval_1505.txt:1` · `x_leitura_impacto.md:5` · `x_medida.txt:11` · `x_medida.txt:23` | [nao verificado]
| **1505 — preservar as demais regras e sem SKIP** | **Parcial.** O diff mantém as portas de janela, C9, folga e dobra e adiciona controles. A Pauta genérica ganhou um alcance além da exceção. O recorte e o resultado da volta são de versões anteriores ao hash pedido. `app/ponto/motor_calculo_v2.py:2922` · `app/ponto/motor_calculo_v2.py:2930` · `app/ponto/motor_calculo_v2.py:3228` · `app/ponto/motor_calculo_v2.py:3298` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `x_recorte_he_c3.txt:1` · `x_volta_he_c4.txt:1` |
| **1530 — v6 em `REGRA_VERSOES` a partir de 2026-11, passado inclusive com fato novo** | **Entregue no fluxo normal.** A seleção pela competência vale também no recálculo por evento. **Parcial no conjunto**, pela v6 forçada na Pauta genérica. `app/ponto/services/cartorio.py:163` · `app/ponto/services/cartorio.py:286` · `app/ponto/services/fechamento.py:2203` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` |
| **1530 — devido da 09 em memória, atribuição por rubrica e volta ao chat se houver efeito fora** | **Parcial.** A Pauta calcula `novo − antigo`, `antigo − pago` e `novo − pago`, inclusive quando as parcelas se anulam. Falta garantir os mesmos fatos para atribuir a diferença. A medida forçada acionou a volta ao chat. Decisão posterior [nao verificado]. `x_aval_1530.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137` · `x_medida.txt:6` · `x_medida.txt:17` |
| **Ambos — conferência prévia, divergência ao chat e andamento da fila** | **Entregue como anexo** a conferência contra a PAR e as leis. Horário efetivo da execução, eventual retorno anterior ao chat e andamento operacional da fila [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1530.txt:1` · `x_conferencia.md:1` · `app/docs/LEIS.md:145` |

## 2. Contas por jornada

Na v6, para uma jornada com previsto positivo, o limite é `P + min(pausa suprimida, pausa já abatida no previsto)`. A tolerância incide sobre o excesso total. Passado o limiar, o motor publica o excesso integral, consome o limite em ordem de entrada e usa uma faixa de 120 min de HE50 para todo o grupo. Um único par elegível usa a conta avulsa, que dá o mesmo resultado. Antes da v6, cada par comum aplica seu próprio limite e sua própria tolerância. `app/ponto/motor_calculo_v2.py:2098` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3348` · `app/ponto/motor_calculo_v2.py:3365`

| Caso | Conta pela regra e comparação com o código |
|---|---|
| **Dois pares comuns** | `240 + 240 − 120 = 360 min`. Saem `120 HE50` no primeiro e `240 HE100` na cauda. Antes eram `120 + 120 = 240 min`. Com um dia trabalhado e um repouso no recorte, `360/60 ÷ 1 × 1 = 6 h` de reflexo. `app/ponto/tests/test_he_12x36_por_jornada.py:58` · `app/ponto/motor_calculo_v2.py:3099` · `app/ponto/motor_calculo_v2.py:3348` |
| **Três pares comuns da mesma jornada** | `240 + 240 + 240 − 120 = 600 min`. Saem `120 HE50`, `240 HE100` e `240 HE100`. Antes seriam `3 × 120 = 360 min`. O laço percorre todos os pares do grupo. Exercício dessa conta em Django no material fornecido [nao verificado]. `app/ponto/motor_calculo_v2.py:3321` · `app/ponto/motor_calculo_v2.py:3348` · `app/ponto/motor_calculo_v2.py:3368` |
| **Par aberto** | Um fechado de 240 seguido de um aberto, com `P=120`, dá `120 + 0 = 120 min` de HE. O aberto puro dá zero. Se o juiz recuperar um trecho fechado do aberto pela porta R3, essa porta aproveita trabalhado e base registrada. Ela descarta a HE calculada no período auxiliar. `app/ponto/motor_calculo_v2.py:2867` · `app/ponto/motor_calculo_v2.py:3006` · `app/ponto/motor_calculo_v2.py:3020` · `app/ponto/motor_calculo_v2.py:3218` |
| **Par C9** | Com um comum de 240 e `P=120`, saem `120 HE50` do comum e zero HE automática do C9 retido. Se houver autorização para 240 min de ponta líquida no C9 comum, o caminho do C9 publica `120 HE50 + 120 HE100` próprios. C9 fica fora do consumo do previsto comum. `app/ponto/motor_calculo_v2.py:1645` · `app/ponto/motor_calculo_v2.py:1683` · `app/ponto/motor_calculo_v2.py:2922` · `app/ponto/motor_calculo_v2.py:3321` |
| **Pausa suprimida e tolerância** | `B=(640−20)+180=800`, `P=660`, suprimido de 40 e abatimento cadastrado de 30. O limite é `660+30=690`, e saem `110 HE50` no segundo par. Com tolerância 10, `60+70−120=10` zera e `60+71−120=11` paga 11. A indenização tem sua publicação própria, com selo `0/0/30` para a L-131. `app/ponto/motor_calculo_v2.py:2098` · `app/ponto/motor_calculo_v2.py:3348` · `app/ponto/tests/test_he_12x36_por_jornada.py:128` · `app/ponto/tests/test_he_12x36_por_jornada.py:137` · `app/ponto/tests/test_he_12x36_por_jornada.py:159` |
| **Folga trabalhada** | Em folga real com `P=0`, `240+240` dá zero HE comum. Se liberados pela janela e com escala certa, os 480 min seguem na rubrica de folga trabalhada. Sem escala certa, seguem em trabalhadas. O bloqueio da L-097 pode reter o par. Se somente o dia civil da cauda é folga, a jornada continua em D e dá `480−120=360`, com zero crédito em D+1. `app/ponto/motor_calculo_v2.py:1709` · `app/ponto/motor_calculo_v2.py:2930` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/calculador/regras.py:410` · `app/ponto/tests/test_he_12x36_por_jornada.py:92` |
| **Feriado com dobra** | Dois pares elegíveis de 240, liberados e sem suprimido, dão `240+240=480 HE100 feriado`, com zero desconto de previsto e zero desse valor na base do reflexo. O ramo da dobra sai antes do acúmulo. Com dobra desligada, o 12x36 pode entrar no excedente comum se houver previsto. `app/ponto/motor_calculo_v2.py:1124` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/motor_calculo_v2.py:3099` · `app/ponto/motor_calculo_v2.py:3298` |
| **Virada de competência ou fatia** | Se a cauda continua a jornada de D, os dois pares ficam na competência de D. Em 20/10, `240+240`, `P=120`: corte 21 dá comp. 10 e `240 HE`; corte 16 dá comp. 11 e `360 HE`. Numa troca em que o juízo abre jornada nova, há um limite para cada jornada. Com `B=240` em D, `B=300` em D+1 e `P=120` em cada, seriam `120+180=300 HE`. O selo da L-132 verifica os **240 e 300 trabalhados** em dias distintos. `app/ponto/janelas.py:35` · `app/ponto/motor_calculo_v2.py:2837` · `app/ponto/motor_calculo_v2.py:2873` · `app/ponto/services/fechamento.py:392` · `app/ponto/tests/test_he_12x36_por_jornada.py:208` · `app/ponto/tests/test_par_pelo_turno_p1.py:401` |

A fixture da janela fecha também em separado. `240 + 210 − 120 = 330 min` elegíveis, em `120 HE50 + 210 HE100`. Os 30 min de ponta ficam pendentes. O teste cobra 480 min trabalhados, 300 noturnos de relógio e os subconjuntos de HE noturna de 60 e 210 min. `app/ponto/tests/test_he_12x36_por_jornada.py:66` · `app/ponto/motor_calculo_v2.py:3228` · `app/ponto/motor_calculo_v2.py:1203`

## 3–6. Chamadores, versões e alimentação

- **Chamadores.** A fábrica CCT atende mensal por fatia, mensal órfão, espelho por fatia e avulso, esmeril, DIFF de alimentação do espelho e DIFF de extrato parcial. O órfão recebe o seletor normal e o mensal aproveita suas horas cruas. O vigia chama `get_motor` diretamente com o seletor da empresa. Há ainda montagens que leem geometria, classe ou régua. `app/core/regua_cct.py:439` · `app/ponto/services/fechamento.py:961` · `app/ponto/services/fechamento.py:1001` · `app/ponto/services/fechamento.py:1044` · `app/ponto/services/espelho.py:1151` · `app/ponto/services/espelho.py:1203` · `app/ponto/services/espelho.py:1223` · `app/ponto/services/esmeril_espelho.py:172` · `app/ponto/management/commands/diff_espelho_alimentacao.py:49` · `app/relatorios/management/commands/diff_extrato_parcial.py:61` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58` · `app/chamados/juizes.py:2250` · `app/ponto/calculador/alimentacao.py:466`
- **Outras classes e ciclos.** Plantão conserva a conta avulsa, sem tolerância de 12x36. `300+300` com `P=480` dá `0+0`. O Plantão de 24 h conserva `120 HE50 + 840 HE100`. Intermitente fica fora do ramo novo e o teste cobra `0 HE`, `0 dobra`, 480 trabalhados e 240 noturnos. Comercial e Partido efetivos seguem seus métodos. Um `6x1` com geometria 12x36 continua com `120+120` no controle. O despacho usa a classe efetiva e o cadastro do ciclo. `app/ponto/motor_calculo_v2.py:2796` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3443` · `app/ponto/motor_calculo_v2.py:3828` · `app/ponto/motor_calculo_v2.py:4059` · `app/ponto/motor_calculo_v2.py:4091` · `app/ponto/motor_calculo_v2.py:4170` · `app/ponto/tests/test_plantao_he_distribuicao.py:23` · `app/ponto/tests/test_he_12x36_por_jornada.py:177`
- **Quem escreve e lê a versão.** A constante da HE é 6 e a declaração de vigência fica em `REGRA_VERSOES`. `versao_para` lê a declaração. A fábrica CCT e o vigia entregam a função ao motor, que a guarda e consulta no dia do grupo. Ata, impressão normal, impressão de `nunca_bateu` e razão da sobra seguem com a versão padrão, v5 da 11 em diante. A v6, por si, não muda a impressão esperada que dispara o rejulgamento. O carimbo de `DiaPago` continua vindo da régua CCT. `app/ponto/motor_calculo_v2.py:866` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:3365` · `app/core/regua_cct.py:449` · `app/ponto/services/cartorio.py:163` · `app/ponto/services/cartorio.py:305` · `app/ponto/services/cartorio.py:1236` · `app/ponto/services/cartorio.py:1403` · `app/ponto/services/cartorio.py:1482` · `app/ponto/services/cartorio.py:1614` · `app/ponto/services/cartorio.py:1639` · `app/ponto/services/fechamento.py:339`
- **Data e passado.** O grupo leva `data_jornada` do início julgado. O seletor usa o mês do fim da janela no calendário da empresa. A escolha normal da HE é `None`, `1`, `4`, `6`, `6` de 08 a 12. Fato novo pode alterar o número da competência antiga pelos novos fatos, com a fórmula antiga. A 09 guardada com TXT vigente serve o gravado na leitura comum e barra a escrita genérica. A Pauta é a exceção ao seletor por data e hoje força as variantes em qualquer competência entregue. `app/ponto/motor_calculo_v2.py:2810` · `app/ponto/motor_calculo_v2.py:2913` · `app/ponto/services/cartorio.py:302` · `app/ponto/janelas.py:69` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:780` · `app/ponto/services/fechamento.py:1100` · `app/ponto/services/fechamento.py:2203` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`
- **Motor sem versão.** A montagem de produção encontrada sem seletor é `selecao_periodo`, que só chama `montar_periodos`. Dois pares ali devolvem geometria. Nos chamadores estáticos encontrados que apuram HE, há alimentação. Se um motor elegível chegar sem função à apuração, um par, previsto ausente ou faixas coincidentes passam. Com dois ou mais pares e faixas diferentes, levanta `RuntimeError`. Uma função alimentada que devolve `None` para o passado seleciona legitimamente a conta antiga. Despacho dinâmico [nao verificado]. `app/ponto/selecao_periodo.py:36` · `app/ponto/motor_calculo_v2.py:3365` · `app/ponto/tests/test_he_12x36_por_jornada.py:226` · `app/ponto/tests/test_he_12x36_por_jornada.py:284`

**Os testes sem versão listados na he_c3.** A cauda posicional soma `360+300=660` com `P=660`. Na pontualidade, as bases são `720+0` com `P=720`. Na janela, são `0+720` com limite ajustado a 720. Os três dão zero pelas duas fórmulas. A releitura tem um único par comum e cobra os 60 min após `reler` injetar outra régua. As duas ordens da troca e o resumo recortado usam `P=720` com bases que somam 540 e assertam trabalhado. Parte dos controles de herança recebe explicitamente `lambda dia: 0` pelo helper. Nenhuma dessas asserções contradiz a v6 para os fatos da própria fixture. `app/ponto/tests/test_par_pelo_turno_p1.py:275` · `app/ponto/tests/test_par_pelo_turno_p6.py:31` · `app/ponto/tests/test_par_pelo_turno_p6.py:72` · `app/ponto/tests/test_par_pelo_turno_p36.py:67` · `app/ponto/tests/test_ramo2_heranca_vao.py:40` · `app/ponto/tests/test_ramo2_heranca_vao.py:422` · `app/ponto/tests/test_ramo2_heranca_vao.py:458` · `app/ponto/tests/test_ramo2_heranca_vao.py:753`

## 7–10. Leitura, escrita e autoridade

- **O número em cada leitor.** O mensal soma as faixas dos períodos. `DiaPago` na versão `motor` recebe esses períodos, agrupa pelo dia julgado e guarda as faixas em horas. A linha diária do espelho e do PDF lê `DiaPago`. O PDF reaproveita o espelho, cujo resumo da competência lê a folha quando aplicável. A Pauta lê o mensal gravado e duas apurações em memória. Assim, a mesma lavra sustenta mensal e `DiaPago`, enquanto o devido da Pauta e o pago da 09 podem divergir por desenho. Igualdade operacional entre todos os leitores para dois pares no hash pedido [nao verificado]. O teste integrado de mensal e espelho usa um par. `app/ponto/services/fechamento.py:1203` · `app/ponto/services/fechamento.py:1458` · `app/ponto/services/dia_pago.py:204` · `app/ponto/services/espelho.py:496` · `app/ponto/services/espelho.py:1348` · `app/relatorios/cartao_pela_celula.py:56` · `app/relatorios/pdf_espelho.py:238` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/tests/test_he_12x36_por_jornada.py:247`
- **A medição da Pauta só lê.** Pede `somente_leitura=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. O fechamento recusa a versão explícita com escrita. `--escrever` grava Pauta e JSON de reversão. O teste da 09 compara o hash do mensal, as linhas de `DiaPago` e o TXT antes e depois. A sonda anexada confirma apenas o hash do mensal no universo medido. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:173` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:218` · `app/ponto/services/fechamento.py:732` · `app/ponto/services/fechamento.py:1372` · `app/ponto/services/fechamento.py:1431` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418` · `x_medida.txt:27`
- **A declaração abstrata é inalcançável pelas classes concretas nesse fluxo.** O único chamado ocorre com grupo preenchido, e só as classes exatas `Motor12x36` e `Motor12x36ComEscala` preenchem o grupo. A primeira implementa o método e a segunda o herda. `app/ponto/motor_calculo_v2.py:2796` · `app/ponto/motor_calculo_v2.py:2910` · `app/ponto/motor_calculo_v2.py:2957` · `app/ponto/motor_calculo_v2.py:3194` · `app/ponto/motor_calculo_v2.py:3365` · `app/ponto/motor_calculo_v2.py:4067`
- **Autoridade.** O diff reaproveita a continuidade julgada e chama o seletor existente. Há duas fórmulas versionadas no mesmo motor. Sem seletor, a comparação das fórmulas serve à recusa quando as faixas divergem. As escolhas explícitas `0` e `6` da Pauta atravessam o calendário pelo parâmetro, conforme o bloqueio 1. O diff não acrescenta `except`, juiz de competência ou `if` por mês. `app/ponto/motor_calculo_v2.py:2837` · `app/ponto/motor_calculo_v2.py:3365` · `app/ponto/services/cartorio.py:286` · `app/core/regua_cct.py:449` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`

## 11. Força dos testes [nao verificado]

- **Dos 21 mutantes fornecidos, nenhum sobreviveu ao recorte informado.** Foi a he_c3, com 106 testes por mutante. A volta da he_c4 relata 20.097 testes e um vermelho no censo, que esperava 16. A cópia já espera 17 e lista os dois métodos concretos. O resultado da suíte remontada, a repetição dos mutant

[truncado em 20000 de 22826 caracteres]

## 12/12 18:14 · sessao 137df6f616a6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code validar o recorte Django e os mutantes | onde: app/ponto/tests/test_folha_online_defasagem.py:245

As cinco falhas da c91 vêm de duas expectativas dos testes. A c92 corrige esses dois testes e mantém o código de produção intacto. [D1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/ponto/tests/test_folha_online_defasagem.py:245) · [D2 e D3](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/ponto/tests/test_folha_online_defasagem.py:300) [nao verificado]

- **D1.** O `atomic` da fixture interceptava o pedido explícito antes da admissão. O caso agora chega com a etapa financeira carimbada e exige pendência, `+1`, diagnóstico `vinculo_recusado` e entrega só de B. A sonda lê o diagnóstico por ID. A c42 cobre a execução financeira do pedido de regeneração em competência aberta e guardada. A rejeição financeira do envelope ambíguo antes do carimbo fica **[nao verificado]**. `app/chamados/reconciliador.py:2036`, `app/ponto/tests/test_folha_online_defasagem.py:276`, `app/ponto/tests/folha_c89_sonda.py:197`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:90`
- **D2.** A origem correta é `publicacao.pk`, a publicação admitida que abriu a frota do fechamento. A porta grava essa origem, e o teste agora exige igualdade exata. Os selos de lastro, despacho, perda do callback e rollback do segundo `INSERT` também leem essa origem. `app/chamados/reconciliador.py:2225`, `app/ponto/portas/celula.py:1252`, `app/ponto/tests/test_folha_online_defasagem.py:358`, `:485`, `:717`, `:748`, `:794`
- **D3.** Nas quatro combinações de guardas, a fixture repete a entrega real dentro da unidade e exige exatamente um pedido para `(publicacao.pk, [11, ANO])`. A segunda entrega consulta a mesma chave no deduplicador da porta. `app/ponto/tests/test_folha_online_defasagem.py:305`, `:351`, `:358`, `app/ponto/portas/celula.py:1245`

| Mutante | Alteração e RED esperado |
|---|---|
| M7 | Dispensa os carimbos no vínculo explícito. O caso `explicito` falharia ao entregar A junto de B. `app/mutantes_92/M7-explicito-sem-carimbos.diff:4`, `app/ponto/tests/test_folha_online_defasagem.py:290` |
| M8 | Usa a publicação mais recente como origem. A igualdade falharia pelo ID posterior. `app/mutantes_92/M8-origem-mais-recente.diff:4`, `app/ponto/tests/test_folha_online_defasagem.py:358` |
| M9 | Remove a deduplicação. A igualdade falharia pelos dois pedidos da mesma origem e competência. `app/mutantes_92/M9-sem-deduplicacao.diff:4`, `app/ponto/tests/test_folha_online_defasagem.py:358` |

Os três diffs passaram em `git apply --check` na raiz e os módulos do comando compilaram em memória. Django, execução dos mutantes e verificação Opus ficam **[nao verificado]**. Os anexos trazem as regras da c91 sem identificar os diffs M1–M6. O relatório registra os testes por regra, com a correspondência numérica **[nao verificado]**. [Relatório c92](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/r.md:25) [nao verificado]

Comando a partir de `app/`. A composição exata do recorte de 739 testes fica **[nao verificado]**. [Labels conferidos](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/r.md:40) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_folha_online_defasagem \
  ponto.tests.test_folha_online_defasagem_c27_fila \
  ponto.tests.test_folha_online_defasagem_c91 \
  ponto.tests.test_e4b_c42_recalculo_regen
```

```text
FOLHA-ONLINE c92: corrigir a fixture do explícito e provar a origem da relavra

OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
LEI-AKITA: origem=app/chamados/reconciliador.py:1973 e app/ponto/portas/celula.py:1245, testemunha=app/ponto/tests/test_folha_online_defasagem.py:290 e :358, RED=app/mutantes_92/M7-explicito-sem-carimbos.diff:4 e app/mutantes_92/M8-origem-mais-recente.diff:4 e app/mutantes_92/M9-sem-deduplicacao.diff:4, quem-mais-le=app/ponto/tests/folha_c89_sonda.py:197 e app/ponto/tests/test_folha_online_defasagem.py:717, juizes novos=0, padrao=Transactional Outbox
```

## 12/12 18:14 · sessao b6b253039258 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar D2, D5 e os mutantes com ORM | onde: app/chamados/tests/test_a27_recusa_com_dono.py:524

**D2.** A causa indicada pelo código é a saída ausente na fixture comum aos cinco cenários. Ao plantar a entrada, o turno passa a ter `orfao_14h`. A lavra pode emitir essa pergunta na disputa aberta, e o C7 exige que ela continue aberta enquanto houver pergunta viva. A fixture agora registra a saída das 23h, deixa só a entrada para o Regularizar e mantém a exigência de `fechada_em` preenchido. A confirmação dos cinco cenários no banco está [nao verificado]. `app/escala/servico_jornada.py:467`, `app/ponto/services/cartorio.py:1171`, `app/chamados/services/disputa_emissao.py:540`, `app/chamados/models.py:2078`, `app/chamados/tests/test_a27_recusa_com_dono.py:483`, `app/chamados/tests/test_a27_recusa_com_dono.py:559`

| Arquivo | Mudança |
|---|---|
| `app/chamados/services/materializacao.py:2399` | A decisão usa a face SQL existente `q_com_carimbo_de_materializacao`. |
| `app/chamados/services/vigia_fio.py:871` | O vigia usa a mesma face para selecionar os terminais e mede a luz do próprio marco. |
| `app/chamados/services/becos.py:62` | O beco relê a decisão sob a trava, antes do S128. |
| `app/chamados/tests/test_a27_recusa_com_dono.py:483` | A fixture isola o último marco a plantar e explicita a leitura do C7 na asserção final. |
| `app/chamados/tests/test_e4b_c4v7_memoria.py:263` | O teste exige os dois callbacks e confirma que a disputa com irmã pronta é recusada pelo beco. |
| `app/core/tests/test_fio_mudo_placar.py:128` | O dublê fornece o retorno completo do contador. O teste compara lista, total e linha publicada com `handle` e `_carimbar` reais. |
| `app/chamados/tests/test_o261_vigia_fio.py:924` | O teste captura a medição da própria rodada e cobra o esperado zero que o comando já publica. `app/chamados/management/commands/vigiar_fio_morto.py:108` |

**Ensaios.** Passaram 32 testes dos módulos de callbacks e carimbo. No Python local, Django não importou. Com as bordas dubladas em memória, passaram os 14 testes do placar e o selo de vitalidade. O selo também reproduziu os três usos de carimbo cru da base. A suíte com banco e a certificação ficam pendentes. `app/chamados/tests/test_e4b_c4v7_memoria.py:57`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:22`, `app/core/tests/test_fio_mudo_placar.py:59`, `app/chamados/tests/test_contract_leitores_vitalidade.py:362`

**Mutantes.** Os nove patches passaram em `git apply --check -p1` a partir da raiz da cópia. `app/mutantes_33/M1.patch:1` a `app/mutantes_33/M9.patch:1`

| Mutante | Alteração e testemunha |
|---|---|
| M1 | Guarda só na cauda. Rejeitado em memória por `test_RED_callbacks_legitimos_executam_em_cascata_sob_captura`. `app/chamados/tests/test_e4b_c4v7_memoria.py:263` |
| M2 | Guarda só no callback da colisão. O mesmo teste falhou pela ausência da segunda chamada. `app/chamados/tests/test_e4b_c4v7_memoria.py:263` |
| M3 | Guarda depois do S128. O mesmo teste falhou pela chamada indevida ao resolvedor. `app/chamados/tests/test_e4b_c4v7_memoria.py:263` |
| M4 | Guarda continua barrando após a última pronta. Testemunha `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:524` |
| M5 | Vigia exclui o legado em disputa fechada. Testemunha `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:588` |
| M6 | Vigia exige C6 vivo. Mesma testemunha [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:588` |
| M7 | Ocorrência perde `autor_user`. Rejeitado em memória por `test_RED_ocorrencia_da_colisao_identifica_o_autor`. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132` |
| M8 | Reabertura limpa os campos e grava a trilha sem foto. Testemunha `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:588` |
| M9 | Some a chave `fatos_ocupados_sem_lastro` do carimbo. Rejeitado em memória por `test_mesma_funcao_alimenta_a_linha_e_o_carimbo`. O teste D5 também exige essa chave e seu limiar em `esperado` [nao verificado]. `app/core/tests/test_fio_mudo_placar.py:262`, `app/chamados/tests/test_o261_vigia_fio.py:939`, `app/chamados/tests/test_o261_vigia_fio.py:988` |

Comando para o Code, a partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  core.tests.test_fio_mudo_placar \
  chamados.tests.test_e4b_c4v7_memoria \
  chamados.tests.test_contract_leitores_vitalidade \
  chamados.tests.test_carimbo_colisao_d2_sem_banco \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_o261_vigia_fio.VigiaDoFioMortoTest.test_MORDE_o_carimbo_guarda_os_CONTADORES_que_a_rodada_mediu
```

```text
Reavalia o fecho do beco sob a trava antes do S128

Reusa a face SQL do carimbo na decisão de fecho e na leitura do vigia.
Completa a saída na fixture do Regularizar para isolar o último marco.
Confere os dois callbacks e os fatos ocupados publicados na mesma rodada. [nao verificado]

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/services/materializacao.py:2399, testemunha=app/chamados/juizes.py:736, RED=app/chamados/tests/test_a27_recusa_com_dono.py:524 e app/chamados/tests/test_e4b_c4v7_memoria.py:263, quem-mais-le=app/chamados/models.py:2279 e app/chamados/services/becos.py:39, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 18:12 · sessao fe42bab7e6d6 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: alinhar o HPD validado ao gravado e preservar o dia previsto no legado | onde: app/escala/models.py:224

O bloqueio 1 da c32 está **fechado para a chave inteira isolada**. A c33 reconhece `0` e `'0'` pelo mesmo leitor. O teste chama `save()`, exige o motivo e ausência de gravação com 59 min, grava com 60, relê a chave textual e roda `full_clean()`. O teste do leitor também confere segunda, terça e mapa ausente. `app/escala/models.py:224` · `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259`

Os 13 blobs conferem com os prefixos do diff fornecido. A cópia veio sem metadados Git. A identidade integral do commit e da base `7f73a7391` está [nao verificado]. `x_diff_base_c33.patch:1`

## BLOQUEIO

1. **O mesmo dia pode ter dois valores antes da gravação.** Com `{'0': HPD_de_60, 0: HPD_de_59}`, ambos os pares longos passam pela validação de forma. O percurso datado consulta só o textual, de 60, e deixa a escrita prosseguir. Na ida e volta pelo JSON em memória, as duas chaves viraram `'0'` e sobrou o último valor, 59. A releitura do código acusou a infração que a guarda de escrita deixou passar. Na base, a validação percorria os dois pares explícitos e recusava o de 59. `False` e `0.0` também podem ser encontrados como `0` em memória e virar chaves diferentes no JSON. A gravação desses casos no PostgreSQL está [nao verificado]. `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:609` · `app/escala/models.py:630` · `app/escala/models.py:725` · `app/escala/models.py:822` · `x_diff_base_c33.patch:1`

2. **`save(update_fields=...)` pode gravar um HPD que a própria guarda reprova na releitura.** Parta de uma personalizada de 9 h, em modo `fixo` por um único HPD com pausa de 60, sem par escalar e com duração de campo 60. Retire o par do HPD e grave só `horarios_por_dia`. O `save()` deriva `duracao` em memória e valida 60, mas repassa `update_fields` sem incluir o modo. O cadastro relido fica `fixo` com pausa zero e entra no quadro do DP. A escrita parcial de HPD já existe em teste. O contrato novo de recusar a gravação abaixo do piso fica descoberto nesse caminho. Ocorrência em produção [nao verificado]. `app/escala/models.py:234` · `app/escala/models.py:816` · `app/ponto/juiz_batida.py:149` · `app/relatorios/pendencias.py:135` · `app/escala/tests/test_grade_personalizada.py:29`

3. **O delta muda de trabalho para folga um dia de HPD personalizado legado com valor nulo.** Para `{'0': None}`, a c32 via a presença de `'0'` e devolvia `True`. A c33 devolve `False`. `marcos_do_dia()` continua devolvendo as pontas escalares para esse mapa. A forma já era inválida para cadastro na base. A regressão é mudar a resposta operacional quando o objeto já está gravado. O teste novo usa esse mapa apenas para exigir a recusa de `clean()`. Presença desse legado na sonda [nao verificado]. `x_delta_c32_c33.patch:9` · `app/escala/models.py:338` · `app/escala/models.py:732` · `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:273`

## Chamadores e efeito nos números

| Chamador direto de `TipoEscala.eh_dia_trabalho()` | Efeito para o mesmo cadastro |
|---|---|
| Guarda de cadastro | A chave inteira isolada agora entra no percurso longo. O HPD nulo recebe erro de forma antes da seleção datada. Em 12x36 e 24x48, a guarda examina qualquer weekday porque a fase é do vínculo. Em semanal, 5x2 e 6x1, pula a folga do template. Um HPD longo de 59 min nessa folga pode ser salvo e depois usado como trabalho se a troca de plantão gravar `trabalha=True` para aquele dia. A porta usa os marcos do HPD na mesma data. A ocorrência na sonda está [nao verificado]. `app/escala/models.py:609` · `app/escala/models.py:628` · `app/escala/models.py:848` · `app/ponto/portas/celula.py:711` · `app/ponto/portas/celula.py:810` · `app/ponto/management/commands/gerar_celulas.py:88` |
| `EscalaColaborador.eh_dia_trabalho_calculado()` | Consulta o template fora da foto de folga e também quando não há foto. No legado nulo, pode mudar a previsão, o `trabalha` e os marcos de uma célula nova ou regenerada. A leitura de uma célula existente devolve primeiro o `cel.trabalha` gravado. `app/escala/models.py:1124` · `app/escala/models.py:1344` · `app/escala/models.py:1354` · `app/escala/models.py:1401` · `app/ponto/portas/celula.py:337` |
| Propositor | Pode perder a segunda do conjunto previsto e mudar os percentuais de casamento e sobra, além da escolha de candidato. `app/escala/services/propositor.py:175` · `app/escala/services/propositor.py:211` · `app/escala/services/propositor.py:235` |
| `celulas_contra_o_template` | Pode passar a contar uma célula gerada com `trabalha=True` na segunda como divergente. O comando só lê. `app/escala/management/commands/celulas_contra_o_template.py:25` |

**Folha e espelho.** A leitura dos minutos usada pelo motor e pelo calculador continua no corpo histórico. O DNA livre continua recebendo o número e a fonte desse corpo com `celula.data`. O caminho que pode mudar números é o do **dia de trabalho** no legado nulo. Sem célula, ou após regeneração permitida, o motor pode classificar um período batido como folga trabalhada. O fechamento soma essa rubrica, o export a lê e o PDF projeta a apuração do espelho. A regeneração barra datas exportadas e o download do TXT entrega o conteúdo já gravado. Diferença efetiva em folha, espelho ou TXT de produção [nao verificado]. `app/ponto/juiz_batida.py:145` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:2732` · `app/ponto/motor_calculo_v2.py:2776` · `app/ponto/calculador/alimentacao.py:514` · `app/ponto/services/fechamento.py:1215` · `app/relatorios/pdf_espelho.py:238` · `app/folha/export.py:460` · `app/ponto/portas/celula.py:331` · `app/folha/views.py:536`

## Contrato e provas

| Linha do contrato | Resultado |
|---|---|
| **Guarda de cadastro** | **Parcial.** As provas de `save()` cobrem 0/59/60 no padrão e no HPD, dispensa no fim de semana, preservação dos casos de piso 15, os quatro falsos, `None` e `{}`, sobreposição, segundo par fora do turno e contiguidade na virada. Os bloqueios 1 e 2 deixam a guarda incompleta na escrita. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:163` · `app/escala/tests/test_hpd_art71.py:91` · `app/escala/tests/test_hpd_art71.py:117` · `app/escala/tests/test_hpd_art71.py:150` |
| **Lista única do DP** | **Entregue no aceite do GET.** O filtro por PK deduplica os vínculos. Os testes provam uma 157 sintética `fixo`, zero e flag desligada com dois vínculos, início e fim inclusivos, supervisor sem quadro e HPDs ilegíveis com código e motivo, mantendo a 157. O quadro lê o modo persistido, por isso evidencia a divergência do bloqueio 2. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:184` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:265` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:286` |
| **Admin** | **Entregue nos POSTs pedidos.** Formulário e modelo usam o mesmo derivador. HPD de 59 e `fixo` sem par com duração zero voltam com motivo no formulário. HPD de 60 grava `fixo`. `app/escala/admin.py:8` · `app/escala/models.py:816` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:221` |
| **Fecho** | **Parcial.** O anexo registra 147 testes verdes na c33 e M1–M3 mortos. As provas do leitor sem data e do DNA livre preservam número e fonte. A restauração exata das fixtures c14 de 09–18, os REDs por caso contra c30/c31b no Django, a conferência do Code, a suíte inteira e o Opus final estão [nao verificado]. Suíte e leitura final vêm depois desta verificação. `x_red_recorte.txt:1` · `x_entrega_c33.md:1` · `x_decisao_laco_c31b.md:51` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:18` · `app/ponto/tests/test_noturno_desconta_intervalo.py:140` |

**360 → 361 está provado por `save()` no padrão e no HPD.** Em 360 min brutos, 14 min de pausa recusam e 15 gravam. Em 361, 59 recusam e 60 gravam. As recusas conferem o motivo e a ausência de registro. M3, que pula 361 no percurso datado, morreu no recorte. `app/escala/models.py:17` · `app/escala/models.py:642` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116` · `x_red_recorte.txt:4`

**Sonda e 500.** A sonda não identifica cadastro anteriormente válido que passe a ser recusado. Ela mostra 407 tipos, nenhum dos quatro falsos e nenhum par sobreposto. O 548 é o único com dois pares e eles estão em ordem. As pontas atuais do 548, os valores internos dos 48 mapas e a associação de `590` à 157 estão [nao verificado]. Uma recusa que surja só depois de o formulário do Admin validar pode escapar de `save_model()` e virar 500. Os POSTs do contrato pegam a recusa no formulário. Wizard, cópia e aceite de folga devolvem mensagem. A derivação automática propaga a exceção no comando. Um novo POST que efetivamente dê 500 está [nao verificado]. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/views_wizard.py:108` · `app/escala/views.py:155` · `app/chamados/services/limbo_folgas.py:91` · `app/escala/services/escala_auto_executor.py:101`

## Escritores, leitores e mecanismos

| Campo ou função | Escrita, leitura, unidade e dia |
|---|---|
| `horarios_por_dia`, pontas, dois pares, ciclo e folgas | Wizard/serviço e Admin gravam o cadastro. A derivação clona e salva. A guarda seleciona weekday 0–6 e passa a mesma data a `marcos_do_dia()` e ao juiz. As pontas são horas civis. As pausas e a jornada bruta são medidas em minutos, com virada. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:262` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:24` · `app/escala/models.py:338` · `app/escala/models.py:615` · `app/escala/models.py:638` · `app/ponto/juiz_batida.py:152` |
| `intervalo_modo`, `intervalo_duracao_min`, `intervalo_indenizavel` | Admin e `save()` derivam o modo. Wizard e Admin escrevem duração em minutos. A flag do modelo dispensa só o piso de 60. A guarda lê a jornada bruta das pontas. `minutos_jornada` é outro insumo, derivado pelo cadastro nos casos previstos e congelado no DNA. `app/escala/admin.py:9` · `app/escala/models.py:103` · `app/escala/models.py:585` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:281` · `app/ponto/management/commands/gerar_celulas.py:103` |
| Vínculo, quadro e célula | A porta do vínculo grava tipo, início, fim e `ativa`. O GET lê vigência na data civil local e o quadro projeta os minutos e o motivo da guarda. A porta da célula grava `trabalha` e DNA na data de início do turno. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/escala/alimentacao.py:227` · `app/escala/views.py:122` · `app/relatorios/pendencias.py:135` · `app/ponto/portas/celula.py:337` |

Há **uma tabela de piso e um derivador de modo**, com duas leituras de minutos. A datada mede os pares daquele dia. A histórica conserva a precedência escalar e o fallback da base. A prova O62 distingue 15 min declarados no HPD de 60 entregues pelo leitor histórico. No padrão curto em modo duração, a guarda ainda lê o campo diretamente para preservar a resposta da base. O diff acrescenta a tradução de `ValueError` do CSV, a captura de `OverflowError` no horário HPD e a conversão de `ValidationError` em linha no quadro. O `except Exception` e o fallback histórico vieram da base. O patch não acrescenta pautas, fecho local ou alteração na fábrica. `app/escala/models.py:6` · `app/escala/models.py:234` · `app/escala/models.py:620` · `app/escala/models.py:655` · `app/escala/models.py:739` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/relatorios/pendencias.py:149` · `x_diff_base_c33.patch:1`

## Mutantes e FILA

- **Mutante que passa no recorte por inspeção:** aceitar chave inteira no ramo personalizado só na segunda e deixar os demais dias exigirem chave textual. Os dois testes novos com inteiro usam `0`. O teste com inteiro `5` chama `marcos_do_dia()`, fora do ramo mutado. Execução desse mutante [nao verificado]. `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259` · `app/escala/tests/test_horarios_por_dia.py:53`
- **Verde sem percorrer o piso longo:** o teste de `'00'` prova só o `clean()` e o `test_MORDE_o_validador_por_dia_usa_o_mesmo_juiz` usa 4 h e 5 h. O delta c33 acrescentou testes sem retirar asserções da c32. Contra a base, a aceitação de HPD longo antes coberta por `full_clean()` foi substituída por provas de `save()` e releitura. `app/escala/tests/test_hpd_art71.py:12` · `app/escala/tests/test_w6x1_horario_por_dia.py:36` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:110` · `x_delta_c32_c33.patch:1` · `x_diff_base_c33.patch:1`
- **FILA contratual:** SDF automático, CCT/ABRANGÊNCIA, chave `'00'`, personalizada vazia, ampliação do piso 15, CSVs e folgas legados, meio par escalar, agregação de erros e geometria de legado no quadro. O CSV `'0,7'` pode derrubar a renderização da lista antiga pela indexação de `_WD` em `nome_canonico`. Esse caminho já estava na base. `x_contrato_laco_c30.md:23` · `x_decisao_laco_c31b.md:56` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:419`

## 12/12 18:07 · sessao 0013dc8255a7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code verificar os REDs e os mutantes, seguido do opus verificador | onde: app/ponto/supra_juiz.py:227

### O que mudou

- `supra_juiz.py` passou a compartilhar a regra de cadastro por marco faltante fora da parcial aprovada entre o classificador e o marcador. Com previsto zero, fato e turno encerrado, a impressão recebe `pre_adocao:0` quando essa regra emite `PREVISTO_COM_DIA_INDEFINIDO`. `cartorio.py` passa ao marcador os mesmos insumos de cadastro usados na classificação. [ponto/supra_juiz.py:227](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/supra_juiz.py:227) · [ponto/supra_juiz.py:481](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/supra_juiz.py:481) · [ponto/services/cartorio.py:1683](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/services/cartorio.py:1683) [nao verificado]
- `reconciliar_grade.py` usa `data_de_adesao` com o mapa já carregado. A prova do cartório extrai `insumos_do_piso` da produção e volta a exigir `FURO_SEM_COBRANCA`. Na a28, a prova falhava com `NameError`. [ponto/management/commands/reconciliar_grade.py:103](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/management/commands/reconciliar_grade.py:103) · [ponto/tests/test_dia_da_batida_resto35a3.py:109](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a3.py:109)
- `test_dia_da_batida_resto35a8.py` cobre a impressão gravada e o código emitido com 30 minutos realizados, a impressão nominal para parcial sem período e integral aprovada, e o veto da ponta sem par já lavrada. Os extratores de E3, E4B e C7 incluem o predicado compartilhado. [ponto/tests/test_dia_da_batida_resto35a8.py:782](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:782) · [ponto/tests/test_e3_nb_impressao_memoria.py:131](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_e3_nb_impressao_memoria.py:131) · [ponto/tests/test_e4b_c5_sem_banco.py:110](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_e4b_c5_sem_banco.py:110) · [ponto/tests/test_c7_razao_sobra_sem_banco.py:76](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:76)
- `test_selo_batida_com_origem.py` cobre os dois casos com relógio fixo. A saída com entrada em D prova a pergunta de D. Sozinha, sem turno que a reclame, fica em D+1 e não prova a pergunta de D. Com a checagem do dia por PK removida em memória, o teste da saída isolada falha. [chamados/tests/test_selo_batida_com_origem.py:99](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/tests/test_selo_batida_com_origem.py:99) · [chamados/juizes.py:302](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/juizes.py:302) · [ponto/turnos.py:3114](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/turnos.py:3114) [nao verificado]

**D3.** Em 193.536 combinações em memória, a única mudança foi de `None` para `False` no recorte do bloqueio 1. Isso inclui a variante em que o fato vem só de batida órfã, com realizado zero. [ponto/supra_juiz.py:263](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/supra_juiz.py:263)

### RED-CERTO

Na a28, o teste D1 recebeu o código esperado e falhou no hash, que vinha sem `pre_adocao:0`. D2 e a guarda da ponta já passavam na base e falharam com M2 e M3. Os cinco patches passaram em `git apply --check -p1` a partir da raiz da cópia e provocaram as falhas abaixo em memória. [ponto/tests/test_dia_da_batida_resto35a8.py:782](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:782) [nao verificado]

| Patch | Mutação | Teste que falhou | [nao verificado]
|---|---|---|
| [M1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M1.patch:4) | Volta a exigir cobertura não aprovada para o marcador `False` com fato | [test_RED_impressao_cadastro_com_fato_fora_da_parcial](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:797) |
| [M2](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M2.patch:4) | Dá `False` também à parcial aprovada sem período | [test_RED_impressao_nominal_com_parcial_sem_periodo_ou_integral](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:800) |
| [M3](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M3.patch:4) | Retira a guarda da ponta sem par | [test_RED_ponta_sem_par_lavrada_veta_furo_pre_adocao](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:805) |
| [M4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M4.patch:4) | Retira `falta_batida_exigivel` do marcador `True` | [test_dia_antes_da_admissao](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/tests/test_o66_classe_c_memoria.py:230) |
| [M5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M5.patch:4) | Usa a data civil da primeira viva no cartório | [test_cartorio_classifica_com_o_dia_julgado_da_primeira_viva](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a3.py:109) |

Os sete módulos somaram **160 testes em memória, todos passando**. O ambiente não tinha `django.test`, então usei um dublê de `SimpleTestCase` apenas para importar o módulo que fornece a função de análise AST. Os dois casos D6 rodaram à parte com dublês de leitura e o código real do juiz. A execução pelo Django, a certificação do Code e do opus e o impacto em produção ficam [nao verificado]. [core/tests/test_tripwire_contagem_de_pendencia.py:40](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/core/tests/test_tripwire_contagem_de_pendencia.py:40) · [chamados/tests/test_selo_batida_com_origem.py:99](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/tests/test_selo_batida_com_origem.py:99) [nao verificado]

### Comando para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_ausencia_ata_dispensa \
  ponto.tests.test_dia_da_batida_resto35a8 \
  ponto.tests.test_e3_nb_impressao_memoria \
  ponto.tests.test_e4b_c5_sem_banco \
  ponto.tests.test_c7_razao_sobra_sem_banco \
  chamados.tests.test_o66_classe_c_memoria \
  ponto.tests.test_dia_da_batida_resto35a3 \
  chamados.tests.test_selo_batida_com_origem
```

```text
Alinha a impressão ao juiz do dia e restaura a prova do piso

Compartilha a regra do marco faltante fora da parcial aprovada, levando
pre_adocao:0 à impressão quando o juiz acusa cadastro com previsto zero.

Extrai os insumos do piso na prova do cartório e reaproveita o mapa julgado
na reconciliação. Cobre a guarda da ponta e a saída vinculada isolada em D+1.

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=x_verif_a28.md, testemunha=app/ponto/tests/test_dia_da_batida_resto35a8.py:797, RED=app/mutantes_29/M1.patch:4+app/mutantes_29/M5.patch:4, quem-mais-le=app/ponto/supra_juiz.py:481+app/ponto/services/cartorio.py:1685+app/ponto/management/commands/reconciliar_grade.py:103, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 18:05 · sessao e9cf3cea14d8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os selos RED e M1–M6 | onde: app/chamados/reconciliador.py:1947

A c91 admite o legado com `pedido_recalculo is None` quando célula, colaborador e dia conferem na releitura sob trava, no mesmo alias e schema. O anexo registra 16 IDs defasados sem sucessora, em quatro dias de colaborador. O destino efetivo desses IDs e dos demais pendentes em produção é [nao verificado]. (`app/chamados/reconciliador.py:1794`, `:1947`, `x_medida_sucessao.txt:55`, `:71`)

| Item | Causa e cura | Quem mais lê |
|---|---|---|
| D1 — admissão | O veto por carimbo confundia a chave do legado com a foto da publicação. A chave exata admite o legado puro. A publicação passa pela foto canônica e o pedido explícito pela validação financeira. (`app/chamados/reconciliador.py:1947`, `:2025`) | Identidade canônica e escritor da fila. (`app/ponto/portas/celula.py:1156`, `:1176`) |
| D2 — entrega | A recusa tirava o dia do lote. Os IDs admitidos entram na unidade existente. Rejunção, fábrica, CSF e HE recebem cada dia uma vez. A baixa sucede os efeitos e a falha reverte a unidade. (`app/chamados/reconciliador.py:1794`, `:1882`, `:2187`) | Catraca de origens, rejunção, fábrica e ponta pequena. (`app/chamados/reconciliador.py:106`, `app/chamados/rejuncao.py:119`, `app/chamados/services/fabrica_da_celula.py:288`, `app/ponto/services/ponta_pequena.py:110`) |
| D3 — DIFF | O agregado não demonstrava o destino de cada ID. A sonda registra o ramo, a guarda com o ID do chamado ou da pergunta e o estado antes/depois. O DIFF reprova pendência sem causa e exige prova financeira para pedido baixado. O campo `erro` registra presença, sem publicar o texto. (`app/chamados/reconciliador.py:1668`, `app/ponto/tests/folha_c89_sonda.py:186`, `:197`, `app/ponto/tests/folha_c89_juntar_diff.py:101`) | A medição do ato usa os IDs das guardas do alvo para marcar bloqueio. (`app/ponto/tests/folha_c89_sonda.py:301`, `app/ponto/tests/folha_c89_juntar_diff.py:172`) |
| D4 — baixa e 09 | A baixa do legado exige a chave conferida. A sonda exige o hash da 09 antes, durante e após a reversão. (`app/chamados/reconciliador.py:1728`, `:1905`, `:1947`, `app/ponto/tests/folha_c89_sonda.py:49`, `:517`) | Guarda do escritor mensal e recibo da reversão. O hash da 09 em execução é [nao verificado]. (`app/ponto/services/fechamento.py:1586`, `app/ponto/tests/folha_c89_juntar_diff.py:215`) |

**Linhas de produção** — `app/chamados/reconciliador.py`: 15 saem e 69 entram. A sonda e a junção, em `app/ponto/tests/`, têm respectivamente 48 saídas e 96 entradas, e 9 saídas e 60 entradas. (`app/chamados/reconciliador.py:1668`, `app/ponto/tests/folha_c89_sonda.py:170`, `app/ponto/tests/folha_c89_juntar_diff.py:89`)

### RED e fixtures

- **Recarimbo sem sucessora.** Na c90, o carimbo posterior tira o próprio ID do lote. O selo exige que a fábrica receba seu dia e que o ID baixe com zero débito. O selo com IDs repetidos exige uma passagem do dia pela fábrica e pela HE. (`app/ponto/tests/test_folha_online_defasagem.py:213`, `:223`)
- **A e B.** Na c90, A com a chave certa perde a entrega pelo relógio. O selo exige que A leve seu dia e B leve o seu, com baixa dos dois IDs. (`app/ponto/tests/test_folha_online_defasagem.py:234`)
- **Proteções.** Os subcasos de chave e envelope exigem `+1`, diagnóstico e entrega só de B. Os selos de guarda e falha exigem motivo por ID, um pedido por origem e competência após a liberação e reversão de um efeito já executado. Os selos do DIFF cobrem baixa, adiamento, falha, débito, morto, pendência sem causa, prova financeira e reversão da 09. (`app/ponto/tests/test_folha_online_defasagem.py:245`, `:297`, `:352`, `app/ponto/tests/test_folha_online_defasagem_c91.py:34`, `:54`, `:87`)

| Fixture da c90 | Antes | Depois |
|---|---|---|
| `test_RED_despertar_de_outra_celula_nao_leva_o_legado_sem_vinculo` | A com dia correto e evento anterior ao carimbo. | A com dia divergente. B válida. (`app/ponto/tests/test_folha_online_defasagem.py:416`) |
| `test_RED_despertar_valido_nao_admite_celula_do_legado_ambiguo` | A com dia correto e foto posterior à criação do evento. | A com dia gravado divergente do evento. B válida. (`app/ponto/tests/test_folha_online_defasagem_c27_fila.py:242`) |
| `test_RED_lastro_espera_a_lavra_da_celula_que_acendeu_o_marco` | A com dia correto e evento anterior ao carimbo do marco. | A com dia divergente. O evento válido de A continua sendo o que libera seu fecho e sua nota. (`app/ponto/tests/test_folha_online_defasagem.py:437`) |

Os dublês da c90 foram adaptados ao recibo por ID e o mutante anterior de ordem do CSF foi atualizado para localizar a chamada instrumentada. Suas asserções foram preservadas. (`app/ponto/tests/test_folha_online_defasagem_c90.py:31`, `:140`, `app/chamados/tests/e4b_c7_mutantes.py:273`)

Conferi a sintaxe Python, `git diff --check` e a aplicação individual dos seis patches com `git apply --check` na raiz. Resultado da suíte, motivo do RED em execução, morte dos mutantes e verificação pelo Opus são [nao verificado]. (`app/ponto/tests/test_folha_online_defasagem_c91.py:33`, `app/mutantes_91/M1-veto-do-carimbo.diff:1`, `app/mutantes_91/M6-qualquer-pendencia.diff:1`)

Comando para o Code, a partir de `app/`. Os labels estão em `app/ponto/tests/test_folha_online_defasagem.py:46`, `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:109`, `app/ponto/tests/test_folha_online_defasagem_c90.py:30`, `app/ponto/tests/test_folha_online_defasagem_c91.py:33`, `app/ponto/tests/test_o_outbox_celula.py:24` e `app/ponto/tests/test_e4b_c12_conversa.py:34`.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_folha_online_defasagem \
  ponto.tests.test_folha_online_defasagem_c27_fila \
  ponto.tests.test_folha_online_defasagem_c90 \
  ponto.tests.test_folha_online_defasagem_c91 \
  ponto.tests.test_o_outbox_celula \
  ponto.tests.test_e4b_c12_conversa
```

### Mutantes

Cada bloco corresponde a um patch independente em `app/mutantes_91/`. (`app/mutantes_91/M1-veto-do-carimbo.diff:1`, `app/mutantes_91/M6-qualquer-pendencia.diff:1`)

**M1** restaura o veto por carimbo. Testemunha `test_RED_c91_recarimbo_sem_emissao_entrega_o_proprio_id`. (`app/ponto/tests/test_folha_online_defasagem.py:213`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,7 +1964,5 @@
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
         return False, False
-    if pedido is None:
-        return True, False
-    if not isinstance(pedido, dict) or not pedido:
+    if pedido is not None and (not isinstance(pedido, dict) or not pedido):
         return False, False
     carimbos = (celula.gerada_em, celula.regenerada_em, celula.editada_em, celula.julgada_em, celula.veredito_em)
```

**M2** admite por colaborador e dia sem conferir `celula_id`. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcaso `recriada`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1825,10 +1825,11 @@
                 lidos.update(ids_da_unidade)
                 celulas = {cel.pk: cel for cel in CelulaDia.objects.using(using).filter(
-                    colaborador_id=colab_id, pk__in={e.celula_id for e in lote},
+                    colaborador_id=colab_id, data__in={e.data for e in lote},
                 ).order_by('data', 'pk').select_for_update()}
                 validos, superados = [], []
                 erros_da_foto = {}
+                por_dia = {cel.data: cel for cel in celulas.values()}
                 for evento in lote:
-                    cel = celulas.get(evento.celula_id)
+                    cel = por_dia.get(evento.data) if evento.pedido_recalculo is None else celulas.get(evento.celula_id)
                     vinculo, superado = _vinculo_da_lavra(evento, cel, banco)
                     if superado:
@@ -1946,7 +1947,6 @@
     from ponto.portas.celula import identidade_da_lavra
 
-    if celula is None or (celula.pk, celula.colaborador_id, celula.data) != (
-        evento.celula_id, evento.colaborador_id, evento.data,
-    ):
+    if (celula is None or (celula.colaborador_id, celula.data) != (evento.colaborador_id, evento.data)
+            or (evento.pedido_recalculo is not None and celula.pk != evento.celula_id)):
         return False, False
     pedido = evento.pedido_recalculo
```

**M3** trata `{}`, `[]` e `0` como `None`. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcasos `objeto_vazio`, `lista_vazia` e `zero`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,5 +1964,5 @@
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
         return False, False
-    if pedido is None:
+    if not pedido:
         return True, False
     if not isinstance(pedido, dict) or not pedido:
```

**M4** admite o legado suspenso. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcaso `suspenso`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1963,5 +1963,5 @@
         return conhecida, conhecida and politica['lavra'] != identidade_da_lavra(celula)
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
-        return False, False
+        return True, False
     if pedido is None:
         return True, False
```

**M5** chama a fábrica uma vez por ID do mesmo dia. Testemunha `test_RED_c91_dia_repetido_chega_uma_vez_a_perguntas_e_he`. (`app/ponto/tests/test_folha_online_defasagem.py:223`)

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -299,5 +299,7 @@
     for cel in (CelulaDia.objects.filter(colaborador_id=colab.pk, data__in=dias)
                 .select_related('colaborador', 'colaborador__empresa').order_by('data', 'pk')):
-        total += len(perguntar_pela_celula(cel, hoje=timezone.localdate(agora), agora=agora))
+        for evento in eventos:
+            if evento.data == cel.data:
+                total += len(perguntar_pela_celula(cel, hoje=timezone.localdate(agora), agora=agora))
     return total
 
```

**M6** aceita qualquer pendência na junção. Testemunha `test_RED_c91_diff_reprova_pendencia_sem_causa_por_id`. (`app/ponto/tests/test_folha_online_defasagem_c91.py:48`)

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -120,18 +120,6 @@
             decisao = 'sem_prova_financeira'
         elif depois and not depois['processado_em']:
-            guardas = foto.get('guardas', [])
-            if (
-                decisao == 'adiamento' and foto['motivo'] == 'guarda_da_unidade' and guardas and antes
-                and depois['tentativas'] == antes['tentativas'] and depois['erro'] == antes['erro']
-                and all(
-                    (g['motivo'] in GUARDAS_CSF and type(g.get('chamado')) is int and g['chamado'] > 0)
-                    or (g['motivo'] == 'teto' and type(g.get('pergunta')) is int and g['pergunta'] > 0)
-                    for g in guardas
-                )
-            ):
-                bloqueios[int(pk)] = foto['alvo']
-                continue
-            if decisao in ('adiamento', 'baixa'):
-                decisao = 'pendencia_sem_causa'
+            bloqueios[int(pk)] = foto['alvo']
+            continue
         recusas[int(pk)] = decisao
     if recusas:
```

```text
OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

Admite legado de célula pela chave do fato sob trava e registra o destino de cada ID no DIFF.

LEI-AKITA: origem=app/ponto/portas/celula.py:1598, testemunha=app/chamados/reconciliador.py:1947, RED=app/ponto/tests/test_folha_online_defasagem.py:213 e app/ponto/tests/test_folha_online_defasagem_c91.py:48, quem-mais-le=app/chamados/services/fabrica_da_celula.py:288 e app/ponto/tests/folha_c89_juntar_diff.py:101, juizes novos=0, padrao=Transactional Outbox
```

## 12/12 17:53 · sessao 4f49ad2a16d3 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

O ciclo personalizado agora consulta `_override_do_dia()` para reconhecer chaves inteiras e textuais. Com isso, a guarda do `save()` examina o HPD de 9 h com chave `0` e recusa a pausa de 59 minutos. [escala/models.py:890](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/escala/models.py:890)

A sonda sem banco reproduziu os dois REDs da c32 e passou nas três provas com a c33. M1 restaura a busca apenas pela chave textual no ciclo personalizado. M2 remove a chave inteira de `_override_do_dia()`. Ambos falham nas provas de `save()` e de leitura da chave inteira. M3 eleva de 360 para 361 o corte do filtro datado e falha na prova de `save()` para 6h01, no padrão e no HPD. [r.md:7](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/r.md:7) [nao verificado]

O relatório inclui os três patches, os chamadores, o comando com os labels e a mensagem de commit. Execução no Django/PostgreSQL e certificação pelo Code e pelo Opus [nao verificado]. [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/r.md:1) [nao verificado]

## 12/12 17:53 · sessao 655444b409c9 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar os REDs na c31, a suíte na c32 e os mutantes | onde: app/chamados/models.py:2277 · app/chamados/services/vigia_fio.py:871

### O que mudou

- `models.py` aplica a decisão de adiar o fecho automático depois de reler a disputa sob a trava. `materializacao.py` concentra a decisão e usa `perguntas_prontas_da_disputa` para preservar uma irmã distinta da recusada, inclusive quando a colisão deixou a via vazia. [models.py:2260](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/models.py:2260) · [materializacao.py:2399](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/materializacao.py:2399)
- `signals.py` encaminha o callback de qualquer pergunta ao beco. `becos.py` e `fechar_becos_disputa.py` usam a mesma decisão para distinguir quem pode fechar de quem aguarda o Regularizar. `disputa_emissao.py` conta o fecho do S128 pelo retorno da porta. [signals.py:242](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/signals.py:242) · [becos.py:26](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/becos.py:26) · [fechar_becos_disputa.py:37](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/fechar_becos_disputa.py:37) · [disputa_emissao.py:2312](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/disputa_emissao.py:2312)
- `juizes.py` compartilha com o Vigia a elegibilidade do falso terminal para reabertura. `vigia_fio.py` inclui terminais validados, distingue `False` de `None` e lista por PK as fechadas, trancadas e sem resposta. `vigiar_fio_morto.py` publica a contagem e guarda os PKs no carimbo de frota. A recuperação continua pelo POST com foto. [juizes.py:1980](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/juizes.py:1980) · [vigia_fio.py:871](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/vigia_fio.py:871) · [vigiar_fio_morto.py:236](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/vigiar_fio_morto.py:236) · [vigiar_fio_morto.py:313](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/vigiar_fio_morto.py:313) · [disputa_emissao.py:1730](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/disputa_emissao.py:1730)
- `test_a27_recusa_com_dono.py` exercita as entradas reais de fecho e o POST de reabertura, além de conferir o autor persistido na ocorrência. `test_carimbo_colisao_d2_sem_banco.py` confere a identidade do autor passado à ocorrência. `test_o261_vigia_fio.py` confere a publicação no carimbo. [test_a27_recusa_com_dono.py:359](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:359) · [test_a27_recusa_com_dono.py:520](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:520) · [test_a27_recusa_com_dono.py:582](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:582) · [test_carimbo_colisao_d2_sem_banco.py:132](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132) · [test_o261_vigia_fio.py:892](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_o261_vigia_fio.py:892)

### Entradas de fecho

| Entrada | Como chega à decisão |
|---|---|
| Callback e `fechar_becos_disputa --apply` | A classificação consulta a decisão. O fecho final volta a consultá-la sob a trava. `app/chamados/signals.py:247` · `app/chamados/management/commands/fechar_becos_disputa.py:40` · `app/chamados/services/becos.py:61` |
| S128 dentro do beco ou chamado diretamente | O resolver passa pela porta protegida antes de contar o fecho. `app/chamados/services/disputa_emissao.py:2312` |
| Caudas do lote, da validação e do passivo | Convergem em `_fechar_disputa_se_quitada`, que usa a mesma porta. `app/chamados/services/materializacao.py:2318` · `app/chamados/services/materializacao.py:2522` · `app/chamados/services/validacao.py:859` · `app/chamados/services/passivo_validado.py:480` |
| Auto-fecho da emissão | Chama `fechar` pelo fluxo automático, depois do C7. `app/chamados/services/disputa_emissao.py:1323` |
| Fecho por ausência | Chama `fechar` pelo fluxo automático, depois da passagem pelas irmãs. `app/chamados/services/materializacao.py:1265` |
| `encerrar_perguntas_com_fato` | O fecho da disputa passa pela decisão e o comando conta o retorno da porta. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` |
| Desligamento, admin e tranca | Cada um chega com o motivo da sua porta. A decisão da irmã é consultada quando `motivo_pedido` é `None`. `app/colaboradores/services/desligamento.py:205` · `app/chamados/models.py:2277` · `app/chamados/models.py:2359` · `app/chamados/services/competencia_trancada.py:232` |

### REDs e mutantes

Os oito patches em `app/mutantes_32/` passaram em `git apply --check -p1` a partir da raiz da cópia.

| Patches | Teste que deve derrubá-los | [nao verificado]
|---|---|
| **M1** guarda só na cauda. **M2** guarda só no callback da própria colisão. **M3** guarda do beco após o S128, com desvio no fecho interno. **M4** veto mantido após a última irmã pronta. `app/mutantes_32/M1_guarda_so_na_cauda.patch:1` · `app/mutantes_32/M2_guarda_so_no_callback_da_colisao.patch:1` · `app/mutantes_32/M3_guarda_depois_do_S128.patch:1` · `app/mutantes_32/M4_impede_fecho_apos_ultima_pronta.patch:1` | `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` exige disputa aberta antes do POST e batida da irmã e fecho efetivo depois. Na c31, o RED esperado é o fecho prematuro pelo callback da outra pergunta ou pelo `--apply`. `app/chamados/tests/test_a27_recusa_com_dono.py:520` |
| **M5** reaplica o filtro da Relavra no Vigia e esconde o legado. **M6** exige C6 vivo para contar. **M8** limpa a projeção e omite a foto da `fato_ocupado`. `app/mutantes_32/M5_filtro_do_vigia_esconde_o_legado.patch:1` · `app/mutantes_32/M6_vigia_exige_C6_vivo.patch:1` · `app/mutantes_32/M8_reabertura_limpa_sem_foto.patch:1` | `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` exige publicação positiva e PK antes do POST, uma foto e contador zerado depois. Na c31, o RED esperado é a ausência da medição positiva do terminal validado. `app/chamados/tests/test_a27_recusa_com_dono.py:582` · `app/chamados/tests/test_a27_recusa_com_dono.py:645` |
| **M7** substitui o autor da ocorrência por `None`. `app/mutantes_32/M7_ocorrencia_sem_autor.patch:1` | `test_RED_ocorrencia_da_colisao_identifica_o_autor`, nas versões de integração e sem banco. `app/chamados/tests/test_a27_recusa_com_dono.py:359` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132` |

Conferi a sintaxe dos arquivos alterados. A falha efetiva dos dois REDs na c31, a execução na c32 e a morte dos mutantes ficam **[nao verificado]** para o Code e o verificador. O zero real do Vigia e o desfecho de #51467 e #56641 ficam **[nao verificado]**.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_carimbo_colisao_d2_sem_banco.CarimboColisaoD2SemBancoTest \
  chamados.tests.test_o261_vigia_fio.VigiaDoFioMortoTest.test_MORDE_o_carimbo_guarda_os_CONTADORES_que_a_rodada_mediu
```

```text
Preserva a irmã pronta da colisão e mede falsos terminais

Consulta a decisão de adiar o fecho automático sob a trava da disputa
e na classificação do beco. Conta os terminais fato_ocupado cujo
próprio marco não confirma o fato e publica o alcance da supervisão.
app/chamados/models.py:2277
app/chamados/services/becos.py:26
app/chamados/services/vigia_fio.py:871

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/models.py:2277, testemunha=app/chamados/juizes.py:1039, RED=app/chamados/tests/test_a27_recusa_com_dono.py:520 e app/chamados/tests/test_a27_recusa_com_dono.py:582, quem-mais-le=app/chamados/services/becos.py:26 e app/chamados/management/commands/vigiar_fio_morto.py:198, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 17:52 · sessao 14e1a6020c94 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a paridade da impressão e restaurar a prova do piso | onde: app/ponto/supra_juiz.py:254

## BLOQUEIO

1. **A impressão perde `pre_adocao:0` com previsto zero, fato e cobertura parcial aprovada fora do período.** Com turno encerrado, marco faltante, sem âncora indefinida e `sem_vinculo_no_dia=True`, o classificador ainda emite `PREVISTO_COM_DIA_INDEFINIDO`. A a26 extraía `False` desse código quando o previsto era zero. O predicado atual devolve `None` porque vê cobertura aprovada. Reproduzi em memória com 30 minutos realizados e uma célula faltante. Com os mesmos insumos e protestos, a impressão mudou, o D5 mandou a célula para a fila e a lavra seguinte regravou o carimbo. Ocorrência e volume em produção [nao verificado]. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:470] [app/ponto/services/cartorio.py:1686] [app/ponto/services/cartorio.py:1692] [app/ponto/services/cartorio.py:2225]
2. **A prova do piso da primeira batida viva quebra com `NameError`.** `test_cartorio_classifica_com_o_dia_julgado_da_primeira_viva` extrai a atribuição de `_classificar`, que agora lê `insumos_do_piso`, e deixa de fora a atribuição desse dicionário. Confirmei a falha ao executar o teste. [app/ponto/tests/test_dia_da_batida_resto35a3.py:114] [app/ponto/tests/test_dia_da_batida_resto35a3.py:131] [app/ponto/services/cartorio.py:1673] [app/ponto/services/cartorio.py:1738] [nao verificado]

## 1. Bloqueios da a26

O laudo `x_laudo_a26.md`, a entrega do construtor e o recorte de mutantes no Django não constam do material acessível. A correspondência abaixo é inferida dos dois reparos do delta fornecido. A cópia está no diretório do hash solicitado, sem metadados Git para autenticar a árvore contra a base. [nao verificado]

| Reparo identificável | Estado | Linha e teste | [nao verificado]
|---|---|---|
| TSV registra a testemunha escolhida pelo juiz e distingue o teto temporal da janela de vínculo | **Fechado** para os slots cobertos. A PK vem do retorno real. A candidata bruta continua identificada como leitura da sonda quando aplicável. | [app/chamados/management/commands/medir_ramo_slot_celula.py:87] [app/chamados/management/commands/medir_ramo_slot_celula.py:110] [app/ponto/tests/test_dia_da_batida_resto35a8.py:661] [app/chamados/tests/test_medir_ramo_slot_celula.py:66] |
| D5 verifica a impressão atual sem chamar `classificar_dia` | **Parcial.** Os testes cobrem nominal vencido, marcador zero vencido, legado e idempotência. A parcial com fato do bloqueio 1 escapa da matriz. | [app/ponto/services/cartorio.py:1680] [app/ponto/services/cartorio.py:1693] [app/ponto/tests/test_dia_da_batida_resto35a8.py:792] [app/ponto/tests/test_dia_da_batida_resto35a8.py:808] [app/ponto/tests/test_dia_da_batida_resto35a8.py:828] | [nao verificado]

## 2–4. Piso, ponta e impressão

| Entrada | Comparação com a26 |
|---|---|
| Com previsto, sem batida nem realizado | `True` continua exigindo turno encerrado, dia anterior ao piso, falta exigível, ausência de justificativa, de fio vivo, de cobertura integral e de protesto da ponta. Parcial com marco dispensado e nenhum faltante continua nominal. [app/ponto/supra_juiz.py:234] [app/ponto/supra_juiz.py:252] [app/ponto/supra_juiz.py:413] |
| Com previsto e batida, órfã ou realizado | A batida ou o realizado impede `True`. No cartório, órfã conta como batida. O marcador `False` exige previsto zero. [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:254] [app/ponto/services/cartorio.py:1636] |
| Dispensa de falta de batida ou dia justificado | Continua nominal no ramo pré-adoção. A dispensa de falta não desliga a acusação de cadastro com previsto zero. [app/ponto/supra_juiz.py:252] [app/ponto/supra_juiz.py:258] [app/ponto/services/cartorio.py:1676] |
| Dia em curso ou teto da vigia | Turno em curso barra `True`. Com teto, os dois leitores recebem o recorte dos marcos, `hoje + 1` e encerramento simulado. O ramo sem vínculo e sem fato usa a data de referência, inclusive quando o turno está aberto. [app/ponto/services/cartorio.py:962] [app/ponto/services/cartorio.py:1671] [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:258] |
| Sem previsto, sem vínculo e sem fato | `False` continua exigindo célula de trabalho sem vínculo, dia anterior a `hoje`, no piso ou depois dele, sem fio e sem cobertura integral. Uma batida atribuída com realizado zero e sem órfã ainda pode cair nesse ramo. [app/ponto/supra_juiz.py:214] [app/ponto/supra_juiz.py:254] [app/ponto/tests/test_dia_da_batida_resto35a8.py:808] |
| Sem previsto, com realizado ou órfã, turno encerrado | Sem cobertura aprovada, `False` segue o ramo de cadastro. Com cobertura aprovada parcial `fora`, marco faltante, sem âncora indefinida e sem vínculo, ocorre a divergência do bloqueio 1. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:461] [app/ponto/supra_juiz.py:470] |

**Ponta sem par.** O adiantamento mudaria `None` para `True` se uma ponta **já lavrada** protestasse num dia que cumprisse todos os portões de pré-adoção, inclusive zero realizado e zero batidas. O supra aceita essa ponta da ata sem exigir fato novo. No cartório normal, a ata começa sem `batida_sem_par` e a ponta nova só protesta com fato ou batida, condições que já impedem `True`. Assim, a ordem por si só não muda o marcador gravado nesse caminho. [app/ponto/supra_juiz.py:373] [app/ponto/supra_juiz.py:390] [app/ponto/services/cartorio.py:766] [app/ponto/services/cartorio.py:836] [app/ponto/services/cartorio.py:1738]

**Comparação, lavra e D5.** Na lavra normal, o mesmo `imp` comparado é entregue a `carimbar`. O D5 é outro ato. Ele recompõe a impressão com os insumos atuais e, se ela coincidir, entrega à porta o veredito e os protestos já lavrados para completar o status. O comando D5 não solicita o teto da vigia. Há troca de hash sem troca de fato no bloqueio 1 e na introdução dos marcadores para carimbos nominais legados. O alcance em massa no primeiro giro [nao verificado]. [app/ponto/services/cartorio.py:582] [app/ponto/services/cartorio.py:989] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:2225] [app/ponto/management/commands/lavrar_status_competencia.py:56]

## 5. Escritores, leitores e eixo temporal

| Campos | Escritor e leitor |
|---|---|
| Batida `pk`, `timestamp`, `tipo`, `retratada_em`, `pergunta_origem_id` | A porta de batida cria e altera a marca. A materialização vincula a origem. P13 e C6 leem janelas de instantes e conferem o dia por PK em respostas `hora`. `data_hora` usa o instante declarado. A sonda converte instantes para exibição no fuso local. [app/ponto/registro_batida.py:223] [app/ponto/registro_batida.py:315] [app/chamados/services/materializacao.py:1760] [app/chamados/juizes.py:262] [app/chamados/services/carga_pergunta_viva.py:124] [app/chamados/management/commands/medir_ramo_slot_celula.py:134] |
| `saida_sem_entrada.data`, `hora_tentativa`, `data_evento` | Os dois endpoints escrevem o dia julgado da tentativa e confirmam pela batida gravada antes de emitir a disputa. `hora_tentativa` continua sendo a hora local de `agora`. A emissão abre a pergunta com o dia do turno. O plantio e P13 leem `data_evento` ou a data do contexto legado. [app/api/views.py:628] [app/api/views.py:738] [app/api/views_core.py:617] [app/api/views_core.py:727] [app/chamados/services/disputa_emissao.py:454] [app/chamados/services/materializacao.py:634] |
| Mapa `dias_por_pk`, piso, data de abandono e desvio | O juiz de turnos escreve o mapa por PK e atribui a data local às marcas sem turno reclamante. O signal passa o mapa do save ao cartório. Adesão lê o primeiro valor na ordem de instante e PK. Abandono lê `Turno.data_turno`. Desvio usa o dia julgado e mede minutos desde a meia-noite desse dia. [app/ponto/turnos.py:3114] [app/ponto/turnos.py:3170] [app/ponto/signals.py:28] [app/ponto/signals.py:166] [app/ponto/services/adesao.py:28] [app/ponto/management/commands/marcar_abandono_provisorio.py:57] [app/chamados/services/desvio_escala.py:60] |
| `data`, `trabalha`, `dna`, previsto, realizado, células, órfãs, cobertura e justificativa | A porta da célula grava a data do turno, `trabalha` e DNA. A grade fornece os fatos e aplica os efeitos de ausência e justificativa. O cartório lê os fatos pelo dia da célula. Só a janela de batidas vizinhas da impressão usa datas civis. [app/ponto/portas/celula.py:341] [app/escala/utils.py:1332] [app/escala/utils.py:1943] [app/escala/utils.py:2214] [app/ponto/services/cartorio.py:1590] [app/ponto/services/cartorio.py:1636] |
| `ata`, `protestos`, `veredito`, `impressao`, `julgada_em`, status e rótulo | A lavra grava ata, protestos e veredito. `carimbar` grava impressão, instante e insumos. Cartório e D5 leem o carimbo. A porta de folha lê o veredito e os protestos. [app/ponto/portas/celula.py:1197] [app/ponto/portas/celula.py:1282] [app/ponto/portas/celula.py:1374] [app/ponto/services/cartorio.py:1644] [app/folha/export.py:1428] |
| Dia da jornada financeira, partição FT e detalhe | O motor escreve `dia_da_jornada` por identidade do período. A projeção FT e o DIFF leem esse mapa. A regra publica os pares de pontualidade e o dia de trabalho usados no cálculo. O fuso configurado na cópia é `America/Sao_Paulo`, com `USE_TZ=True`. [app/ponto/motor_calculo_v2.py:2744] [app/ponto/calculador/alimentacao.py:370] [app/ponto/management/commands/diff_calculador.py:157] [app/ponto/calculador/regras.py:765] [app/config/settings/base.py:94] |

## 6–7. Autoridade e testes [nao verificado]

- **Sobra decisão paralela.** O marcador antecipa uma regra que ainda pode sair por outro ramo do classificador, como no bloqueio 1. `reconciliar_grade` também escolhe a primeira batida viva para o piso em linha própria, embora use o mesmo mapa julgado. O delta estreita um `except` existente em P13, deixando a seleção e a leitura do mapa fora dele. Acrescenta transporte do mapa pelo signal e reaproveitamento da carga na grade. O patch fornecido não traz hunk em `motor_calculo_v2.py`. Igualdade byte a byte com `main` [nao verificado]. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:470] [app/ponto/management/commands/reconciliar_grade.py:94] [app/chamados/juizes.py:833] [app/ponto/signals.py:166] [app/escala/utils.py:1638]
- **Mutante sobrevivente confirmado no recorte executado.** Removi em memória `not protesto_da_ponta` do portão do furo e os 33 testes selecionados passaram. Remover `falta_batida_exigivel` do marcador `True` fez falhar `test_dia_antes_da_admissao`. O recorte maior rodou 58 testes, com a falha do bloqueio 2 e um erro ambiental de importação de `django.test`. A suíte Django completa [nao verificado]. [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:252] [app/chamados/tests/test_o66_classe_c_memoria.py:242] [app/ponto/tests/test_dia_da_batida_resto35a3.py:131] [app/core/tests/test_tripwire_contagem_de_pendencia.py:40] [nao verificado]
- **Prova alterada e dublês.** O selo da saída vinculada em D+1 ganhou uma entrada em D e deixou de provar a saída isolada da fixture anterior. Há testes C6 que injetam o mapa de dias, inclusive com `create=True`, portanto cobrem a seleção da testemunha sob um mapa fornecido. O teste D5 em memória também simula o retorno da porta na aplicação válida. O teste Django de competência entregue preserva a comparação das fotos e verifica status, rótulos e ausência de classificação. [app/chamados/tests/test_selo_batida_com_origem.py:97] [app/chamados/tests/test_c6_p13_sem_banco.py:67] [app/chamados/tests/test_c6_p13_sem_banco.py:88] [app/ponto/tests/test_dia_da_batida_resto35a8.py:818] [app/ponto/tests/test_e3_status_lavrado.py:287] [nao verificado]

## 8. Folha e TXT

**O diff pode mudar quem entra num TXT futuro.** Se o dia julgado da primeira marca recuar até a data da célula, `FURO_PRE_ADOCAO` pode virar `FURO_SEM_COBRANCA`, como prova o teste do carimbo legado. O primeiro código é dispensado na retenção do espelho. O segundo pode reter o colaborador, e a montagem do TXT só inclui quem passou pela classificação. As rubricas do mensal continuam vindo do fechamento. A projeção FT alterada também tem leitor na lavra de `DiaPago` versão `oraculo`, em sombra. Valor de rubrica alterado, TXT vigente alterado e movimento em competência exportada, inclusive 09/2026, [nao verificado]. [app/ponto/tests/test_dia_da_batida_resto35a8.py:211] [app/ponto/supra_juiz.py:49] [app/folha/export.py:1373] [app/folha/export.py:1084] [app/folha/export.py:822] [app/ponto/services/fechamento.py:747] [app/ponto/services/fechamento.py:1476] [nao verificado]

## FILA

- A cópia registra 30 sítios `J` no censo. Enquanto houver dívida registrada, a célula estrutural segue vermelha. O fallback civil de `_dia_de` e a busca `data_hora` que inspeciona só a primeira candidata bruta também já estavam na base fornecida. [app/ponto/tests/test_contract_no_batida_date.py:413] [app/ponto/tests/test_contract_no_batida_date.py:569] [app/ponto/services/dia_pago.py:109] [app/chamados/juizes.py:897]

_2505 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
