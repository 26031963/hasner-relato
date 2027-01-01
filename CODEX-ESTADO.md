# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 18:25** · publicado em **01/01/2027 18:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 18:25 · sessao 3aefdc55fc8e · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar suíte | onde: app/chamados/services/acoes_chamado.py:567

Concordo com o anexo. Diff aplicado integralmente, com hash de blob idêntico. [nao verificado]

- Produto: +1/−1 linha.
- Testes: nenhuma alteração. [nao verificado]
- Mutante descrito: devolver o import ao topo, violando `app/core/tests/test_contract_direcao_a16.py:112`.

RED e verde em execução: [nao verificado]. [nao verificado]

## 01/01 18:25 · sessao dd71149f540d · ENTRADA-LOTE52-0101 · leitura · origem=Code

RESUMO: achado | proximo: QUARENTENA-VENCIDA, curar os três testes excluídos | onde: app/core/testes_em_quarentena.txt:6

O anexo fornecido substituiu `x_1_linhas.md`, ausente na cópia. Hash Git [nao verificado]. Nenhuma sonda de produção executada. Os resultados históricos abaixo vêm dos registros fornecidos.
**Critério:** abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída simples. Fechamentos abaixo têm teto zero. Alterações protegidas exigem `!`. CLAUDE.md:123,255-283.

### Leitura das 18 linhas

- **2242 — MAPA-TRAVAS:** entrada encerrada em 20/12, 18:31. F1, 15 pessoas/106 dias contrafactuais, ainda tem ordem conflitante em `app/ponto/services/cadastro_futuro.py:49` e `app/ponto/portas/celula.py:762`. Duas fatias encerradas sem pouso, 0 de 17 travamentos medidos. F2/F3/F5/F6 viraram avisos, F6 DIFF 0/0. F4 segue na 2247. Censo universal [nao verificado]. Corte de 20/12 liberou somente leitura até a conferência. app/docs/BACKLOG.md:2242-2243, app/docs/CORTES.md:1192-1195.
- **2244(2):** individual e massa já consultam competência paga. Cron, cobrança por pessoa e recobrança conservam caminhos anteriores. Cobrar este dia é autorizado. Exemplo sintético, 15/12 09h, uma disputa ressuscitada de competência paga pode gerar um push, quando deveria gerar zero e entrar na lista DP. Pílula pertence à Central. Impacto desse saldo [nao medido]. app/chamados/services/cobranca_folha.py:39, app/ponto/management/commands/alertar_disputas_pendentes.py:33, app/chamados/services/cobranca.py:140, app/chamados/services/disputa_emissao.py:1999, app/docs/CORTES.md:955,3069,3582.
- **2244(10):** lista textual ao DP expressamente autorizada em 17/11, sem escrita. O cadastro de pagamento externo guarda marca e competência, sem valores pagos. Diferença monetária [nao medido]. app/docs/CORTES.md:955, app/folha/models.py:78.
- **2245:** sem data continua excluído da massa e cobravel individualmente. Exemplo sintético, 15/12 09h, massa exclui um, individual admite um. Trata-se de triagem, conforme corte anterior. Em 28/09 eram 113 chamados sem data, 102 de disputa. app/chamados/views_cobrar.py:84, app/docs/BACKLOG.md:1306,2245.
- **2246:** erro possível permanece. Exemplo sintético, 31/12 19h, 12x36 sem célula, fotos de 27/12 e 01/01: leitor de dezembro responde folga, distância quatro dias. A foto mais próxima responde trabalho, distância um dia. O280 já carrega margem de 31 dias. O121 encerrada definitivamente em 24/12, medida 0/14.025 dias. Fechar pelo impacto. app/escala/models.py:1639, app/escala/alimentacao.py:87, app/ponto/calculador/cadastro.py:36, app/docs/LEIS.md:73, app/docs/CORTES.md:1789,1855.
- **2247:** reset individual já atômico, Colaborador antes de User. Restam atomicidade da troca pelo dono e ordem do lote. Medida histórica de 20/12 de 220 desligados alcançáveis, 702 dia-colab. Dano efetivo [nao verificado]. Cruza livro dos toques e ESMERIL em `app/api/views.py` e livro em `app/api/views_core.py`. Teto sugerido de uma volta após autorização, com portão de autenticação. Ronald autoriza colocar o saldo da ORDEM-CREDENCIAL na ordem viva? app/core/credenciais.py:99,515, app/colaboradores/management/commands/regerar_senhas_iniciais.py:65, app/api/views.py:2940, app/api/views_core.py:1245, app/docs/BACKLOG.md:2247, app/docs/CORTES.md:685,691.
- **2248:** régua e pre-push continuam com lançadores próprios. A moratória de ferramenta de 13/12 permanece, com exceção específica para a receita da prova em 01/01. Falhas atuais [nao medido]. Ronald autoriza o watchdog desses dois lançadores? bin/regua.sh:165, bin/pre-push.sh:142, app/docs/BACKLOG.md:3445, app/docs/CORTES.md:5157.
- **2254(5–7):** identificação HASNER_JOB já escrita e conferida, ambiente com imagem e árvore já registrado. Cópia medida antes da fila e sob trava, conferência posterior [nao verificado]. bin/pista_roda.sh:87, bin/pista_certifica.sh:73, app/core/tests/test_ambiente_do_run.py:50, bin/suite.sh:143,877.
- **2254(8–11):** B3 restrito ao merge pelo corte de 22/11. Certificador lê labels da régua, parser próprio sem divergência demonstrada. Comentários atualizados; resíduos vazios já excluídos da medida, corrigindo a classe da recusa rc3 registrada em 22/11 22:35. app/docs/CORTES.md:993-995, app/docs/LEIS.md:104, bin/pista_certifica.sh:86, bin/hook_stop_fila1.py:3, bin/suite.sh:118,155.
- **2255:** absorvida pela CLAUDE-MD-ENXUTO-2 em 18/12. Redução em bytes [nao verificado]. app/docs/BACKLOG.md:2255, app/docs/RELATO-ARQUIVO.md:60013.
- **2256:** ainda viva e autorizada como obra própria. Em 01/01, três testes com prazo vencido desde setembro continuam excluídos pelo runner. O correto é zero exclusões vencidas. Resultado isolado atual [nao verificado]. Perda de cobertura comprovada no instrumento. app/core/testes_em_quarentena.txt:6-8, app/core/runner_quarentena.py:115, app/docs/PROMPTS.md:2802, app/docs/CORTES.md:715.
- **2257:** ensaio concluído 22/11 21:36, contador 31.948→0, segunda passada zero, 47 absorvidas preservadas, ato futuro zero, reversão registrada. Duas perguntas movidas pelo consumidor ficaram com E4D-PROJECAO-UM-ESCRITOR. app/docs/BACKLOG.md:2257,2464.
- **2260:** prévia já recusa fora da sombra antes de aplicar e desfaz a transação. Arquivada em 18/12, condição histórica sombra_c2b=0. app/colaboradores/services/feriado_do_posto.py:390, app/colaboradores/tests/test_feriado_previa_da_marca.py:159, app/docs/BACKLOG.md:2260.
- **2261:** A3 cartão misto, A4 revalidação D1 sob trava, A5 carga em lote, A6/R4 teste de queries, A8 ordenação comum, R3 desempate por PK e eleitor API já corrigidos. Registro de 03/12 21:16, oito RED e 12/12 mutantes; prova individual dos mutantes [nao verificado]. Arquivo comum API com livro e ESMERIL, item já fechado. app/docs/BACKLOG.md:2261, app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:146,361,515,596,661, app/chamados/models.py:2796, app/api/views.py:1021.
- **2262:** pousada 23/12 08:44. Dos 119 cartões inicialmente medidos, 117 de 68 pessoas perderam formulário indevido. Hoje cabeçalho e formulário elegem alvo próprio. app/docs/BACKLOG.md:2262, app/chamados/services/fio.py:679, app/templates/chamados/partials/modal_fio.html:429.
- **2263:** já inclui disputas externas na carga e passa perguntas, decisões e batidas ao explicador. Medida de desempenho atual [nao medido]. app/chamados/services/fio.py:443,737, app/chamados/services/explicador.py:160.
- **2264:** permanece saldo. Exemplo sintético, 15/12 09h, uma pergunta ressuscitada em silêncio, competência aberta: tarefa responde `silencio_decidido`, zero ações; regra exige um caso ao admin. Corte de 17/11 registra e libera construção na fatia leitora da tarefa, após medida do estoque. Cruza PIRAMIDE pelo juiz registrado em `app/core/juizes.py:368`. Teto proposto uma volta, condicionado à medida. Literal do corte de 20/11 e quatro perguntas [nao verificado]. app/chamados/services/tarefa_do_dia.py:196,411, app/docs/CORTES.md:955.
- **2265:** escritor HLC centralizado em `registrar`, I23 mantido. Arquivada 18/12. app/chamados/models.py:5263,5368, app/chamados/services/validacao.py:181,315,394, app/chamados/management/commands/auditar_invariantes_chamados.py:1125.
- **2231:** absorvida pela B2b, E2 coleta e carimba pelo juiz sob trava. **2232:** absorvida pela F8, relógio injetado na borda e propagado ao CSF. Ambas arquivadas em 18/12. app/chamados/reconciliador.py:730,1782, app/ponto/services/cartorio.py:1361,2423, app/docs/BACKLOG.md:2231-2232.

### Sondas de leitura

- Para cada competência `(mes,ano)=(12,2026),(1,2027)`, usar `i,f=janela_fechamento(mes,ano,c.empresa)`; contar, em cada conjunto `R` de pares pessoa-dia, `len({cid for cid,d in R})` e `len(R)`. Limitar pelos dias inclusivos `i<=d<=f`. Dia/hora real e resultados destas sondas [nao medido]. app/ponto/janelas.py:66, app/colaboradores/models.py:323.
- **2242:** `CelulaDia.objects.filter(origem='gerada',data__range=(i,f)).values('colaborador_id','data').distinct()`, por empresa. Mede alcance, deadlocks efetivos [nao verificado]. app/escala/models.py:1975.
- **2247:** `LogAuditoria.objects.filter(modelo='User',acao='reset_senha_adm',criado_em__date__range=(i,f),valor_depois__has_key='colaborador_id').values('valor_depois__colaborador_id','criado_em__date').distinct()`. Mede atos registrados, dano concorrente [nao verificado]. app/core/models.py:349, app/core/credenciais.py:136.
- **2244(2)/2245:** `C=ChamadoColaborador.objects.filter(status_local__in=VIVOS).select_related('colaborador__empresa')`; selecionar `particionar_verbos(C)['mapa'][ch.pk]=='cobrar'`. Separar recusas de `muda_a_folha(ch,excluidos=lista)` por `exportada`, `paga_fora`, `sem_data`. Sem data, contar chamados e pessoas pelo mês de `criado_em`, dias do fato desconhecidos. app/chamados/models.py:50,80, app/chamados/services/verbos.py:30, app/chamados/services/cobranca_folha.py:39.
- **2244 cron/recobrança:** `DisputaSupervisao.objects.filter(fechada_em__isnull=True).prefetch_related('perguntas')`; para cron, todas as perguntas; para recobrança, `pendentes_do_questionario(d)[1]`; para cobrança por pessoa, `checar_cobranca(colaborador=c)['ok']` e `consulta_do_app(c)['pendentes']`. Filtrar pelo dia do turno da pergunta e `competencia_ja_paga`. app/chamados/models.py:1988,3038, app/chamados/juizes.py:373, app/chamados/services/disputa_vista.py:45, app/chamados/services/cobranca.py:75, app/folha/services/competencia_paga.py:23.
- **2246:** para cada colaborador, carregar todas as escalas e `celulas_do_periodo([c.pk],i,f)`. Por dia `d`, `ec=vinculo_do_dia(c.pk,d,escalas,celulas=celulas)`; para 12x36 comparar `ec.eh_dia_trabalho(d,celulas=celulas,folgas=folgas_do_periodo([ec.pk],d,d))` com `ec.eh_dia_trabalho(d,celulas=celulas)`. Contar divergentes. app/escala/alimentacao.py:54,87,248, app/escala/models.py:1130,1339,1879.
- **2257:** `linhas_a_criar()` retorna baldes por empresa/mês/ano. Unir PKs dos baldes `resposta` e `validacao`; consultar `PerguntaDisputa.objects.filter(pk__in=pks).values('colaborador_id','data_evento').distinct()`. app/chamados/management/commands/backfill_decisoes_pergunta.py:44, app/chamados/models.py:3051.
- **2261/2262/2263:** `montar_chamados_fio(c,com_explicacao=True)`; comparar aberta eleita com `_disputa_do_chamado(ch)`, alvo admin com `disputa_da_reabertura_no_chamado(ch,confirmar=True)` e ordem com `chave_ordem_pergunta`. Contar dias das perguntas divergentes. Medir N+1 por `CaptureQueriesContext`, um versus quatro cartões externos. Corrida GET→POST exige RED concorrente, fotografia atual insuficiente. app/chamados/services/fio.py:123,635,679, app/chamados/services/disputa_vista.py:33, app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:661.
- **2244(10)/2264:** `DecisaoPergunta.objects.filter(ato='reabertura',da_ressuscitacao=True).select_related('pergunta__colaborador__empresa').prefetch_related('pergunta__decisoes')`; por pergunta, selecionar último ato marcado e último ato anterior não marcado igual a `silencio`; consultar `pergunta_viva`, dia do turno, K10 e `tarefa_do_dia`. Separar lista DP e casos abertos sem ação ADMIN. app/chamados/models.py:4886, app/chamados/juizes.py:963, app/chamados/services/tarefa_do_dia.py:1317.
- **2265/2232:** usar exatamente `_atos_i23` de `app/chamados/management/commands/auditar_invariantes_chamados.py:1131`, buscar `PerguntaDisputa.objects.filter(pk__in=_atos_i23.values('pergunta_id'))`, agrupar por pessoa e data_evento. Relógio histórico da borda [nao verificado].
- **2231:** `{(p.colaborador_id,p.data_evento) for c in Colaborador.objects.all() for p in perguntas_absolvidas_pela_celula(c,agora=agora) if p.data_evento and i<=p.data_evento<=f}`. Mede candidatas E2 atuais. app/chamados/reconciliador.py:829.
- Instrumentos **2248/2254/2255/2256** têm unidade run/teste, sem equivalência em colab-dia. Sonda da quarentena `len(quarentena_vencida(ler_quarentena(),agora.timestamp()))`; demais, registros dos runs [nao medido]. **2260** tem prova somente na sombra. app/core/esteira_vigia.py:1127, app/core/quarentena_lista.py:27, app/colaboradores/services/feriado_do_posto.py:390.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2242 | F1 | FECHAR | Dona registrada, duas fatias encerradas sem impacto | app/docs/BACKLOG.md:2243 |
| 2242 | F2 | FECHAR | Aviso de regularização | app/docs/BACKLOG.md:2242 |
| 2242 | F3 | FECHAR | Aviso de matrícula | app/docs/BACKLOG.md:2242 |
| 2242 | F4 | FATIA DE ORDEM-CREDENCIAL | Dona existente | app/docs/BACKLOG.md:2247 |
| 2242 | F5 | FECHAR | Aviso de lote | app/docs/BACKLOG.md:2242 |
| 2242 | F6 | FECHAR | DIFF zero | app/docs/BACKLOG.md:2242 |
| 2244 | 2 | FATIA DE CENTRAL-DE-ACAO | Pílula na dona, restante sem impacto medido | app/docs/CORTES.md:3069 |
| 2244 | 10 | LISTA AO DP | Saída textual ordenada | app/docs/CORTES.md:955 |
| 2245 | 3 | LISTA AO DP | Triagem de data | app/chamados/services/cobranca_folha.py:67 |
| 2246 | Margem | FECHAR | Zero divergências medidas | app/docs/BACKLOG.md:2246 |
| 2247 | F4 | ESPERA PALAVRA | Fora da ordem viva | app/docs/BACKLOG.md:2247 |
| 2248 | 1 | ESPERA PALAVRA | Moratória vigente | app/docs/CORTES.md:5157 |
| 2254 | 5 | JA FAZ | Identidade do run escrita | bin/pista_roda.sh:87 |
| 2254 | 6 | JA FAZ | Ambiente registrado | bin/suite.sh:877 |
| 2254 | 7 | FECHAR | Dano atual sem medida | bin/suite.sh:165 |
| 2254 | 8 | FECHAR | Corte limita B3 ao merge | app/docs/CORTES.md:993 |
| 2254 | 9 | FECHAR | Divergência sem prova | bin/pista_certifica.sh:86 |
| 2254 | 10 | JA FAZ | Comentários contextualizados | bin/hook_stop_fila1.py:3 |
| 2254 | 11 | JA FAZ | Resíduos tratados na medição | bin/suite.sh:118 |
| 2255 | Poda | FECHAR | Absorvida | app/docs/BACKLOG.md:2255 |
| 2256 | Três testes | OBRA | Três exclusões vencidas ainda ativas | app/core/testes_em_quarentena.txt:6 |
| 2257 | Ensaio | FECHAR | Ensaio concluído | app/docs/BACKLOG.md:2257 |
| 2260 | Prévia | JA FAZ | Guarda na origem | app/colaboradores/services/feriado_do_posto.py:390 |
| 2261 | A3 | FECHAR | Cartão misto coberto | app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:146 |
| 2261 | A4 | FECHAR | Revalidação sob trava | app/chamados/models.py:2796 |
| 2261 | A5 | JA FAZ | Carga em lote | app/chamados/services/fio.py:443 |
| 2261 | A6 | FECHAR | Teste de inclinação das queries | app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:661 |
| 2261 | A8 | JA FAZ | Ordem comum | app/chamados/services/ordem_perguntas.py:1 |
| 2261 | R3/R4 | FECHAR | Selos presentes, pouso registrado | app/docs/BACKLOG.md:2261 |
| 2261 | API | FECHAR | Eleição compartilhada | app/api/views.py:1021 |
| 2262 | A9 | FECHAR | 117 cartões corrigidos | app/docs/BACKLOG.md:2262 |
| 2263 | N+1 | JA FAZ | Externas incluídas na carga | app/chamados/services/fio.py:443 |
| 2264 | Silêncio | FATIA DE PIRAMIDE-DOS-JUIZES | Leitor depende do juiz, falta medida | app/core/juizes.py:368 |
| 2265 | HLC | FECHAR | Escritor único existente | app/chamados/models.py:5368 |
| 2231 | CSF | FECHAR | Absorvida pela B2b | app/docs/BACKLOG.md:2231 |
| 2232 | Relógio | FECHAR | Absorvida pela F8 | app/docs/BACKLOG.md:2232 |

### Pedido do construtor — QUARENTENA-VENCIDA

**CASO-DE-ORIGEM**  
Em 01/01/2027, três testes ainda podados da suíte por prazos vencidos em setembro. app/core/testes_em_quarentena.txt:6-8.
**ARQUIVOS**  
`app/pautas/tests/test_pauta_do_dia.py:47`, `app/ponto/tests/test_esmeril_espelho.py:48,57`, `app/core/testes_em_quarentena.txt:6`. Lápide somente se demonstrada obsolescência, conforme app/docs/BACKLOG.md:2256.
**decisoes**  
Curar fixtures e relógio na origem. Remover as três exclusões depois da prova isolada. app/core/testes_em_quarentena.txt:4.
**RED**  
Conferir `len(ler_quarentena())==0`: hoje dá três pela lista versionada. Executar isoladamente os três testes para localizar as falhas antes da cura. app/core/quarentena_lista.py:27.
**leitores**  
Runner e vigia da árvore. app/core/runner_quarentena.py:115, app/core/quarentena_lista.py:1.
**escritores**  
Somente testes e lista de quarentena. app/core/testes_em_quarentena.txt:5.
**perguntas de lei (número)**  
Zero. Autorização registrada em app/docs/PROMPTS.md:2802.
**PROIBIDO**  
Produto, motor, escalas, migrations, competência exportada, enfraquecer asserções ou tocar tela guardada. CLAUDE.md:123,255-283.
**TETO**  
Uma volta proposta. Arquivo comum com as obras guardadas [nao verificado]. Se exigir cura de produto, devolver à dona correspondente.

## 01/01 18:25 · sessao b4747da3f619 · ENTRADA-LOTE51-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2184

**ENTRADA-LOTE51-0101 — 01/01/2027.** Usei o anexo transcrito no pedido. A identidade Git da cópia e os logs originais estão [nao verificado].

Critério aplicado a todos os itens, incluindo o teto de zero voltas para entradas encerradas. Abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída simples. Motor, competência exportada e alterações de escala ou vínculo exigem `!`. CLAUDE.md:193-195,255-283, app/docs/LEIS.md:124,140, app/docs/CORTES.md:1208.

### Resultado por entrada

- **2182:** pousada em 29/11. O motor desconta o intra indenizado da dobra. No teste de 20/11, 15h–23h, antes HE100=480 min, correto=420 min e intra=60 min. Medida original: duas pessoas, dois dias, 16,3 e 60 minutos de intra. Cruza O280 e o motor antigo. app/docs/BACKLOG.md:2182, app/ponto/motor_calculo_v2.py:789-828, app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172-186.
- **2183:** pousada em 25/11. Espelho, PDF e API reconhecem ausência aberta pelos estados oficiais. Erro atual [nao verificado]. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`. app/ponto/services/espelho.py:616, app/relatorios/pdf_espelho.py:641, app/api/views.py:1579, app/docs/BACKLOG.md:2183.
- **2184 (1):** os dois conjuntos coincidem hoje. Estado futuro sem palavra poderia quebrar o leitor. Nenhum caso atual provado. app/ponto/services/dia_decidido.py:147-150,480, app/ponto/services/ausencia.py:1098.
- **2184 (2):** comentário desatualizado, pois a implementação consulta `ESPERA`. Sem efeito comprovado no produto. app/ponto/services/dia_decidido.py:145-150,480.
- **2184 (3) e 2185:** pousada em 17/12. Eram 21 lançamentos de 12 pessoas com duas esperas na frase. Histórico atualmente usa a palavra do veredito. app/docs/BACKLOG.md:2185, app/ponto/services/dia_decidido.py:674-681.
- **2184 (4):** ainda existe oferta de anexo para férias abertas, cuja porta recusa o anexo. Correto seria omitir a oferta. Dia, horário e pessoa reais [nao verificado]. O registro de 19/12 informa zero férias abertas. Cruza livro e ESMERIL-V2. app/api/views.py:1050-1067, app/ponto/services/ausencia.py:173-179, app/docs/RELATO.md:7063.
- **2186 (1):** o badge usa `get_status_display`, enquanto o veredito usa `ESPERA`. Duas fontes, mesma espera. **(2):** falta acento. Exemplos registrados em 25/11 e 04/06, smoke aprovado, horários [nao verificado]. Acabamento de tela. Aval registrado sem construção, prazo de liberação [nao verificado]. app/templates/ponto/espelho.html:206, app/ponto/models.py:711, app/ponto/services/dia_decidido.py:149, app/docs/BACKLOG.md:2186, app/docs/PROMPTS.md:2993.
- **2187:** absorvida em 18/12 pelas quatro donas registradas. Nove selos em 25/11 às 21h40, zero no lote empurrado. Instrumento, sem medida de pessoas ou dias aplicável. app/docs/BACKLOG.md:2187, app/docs/RELATO-ARQUIVO.md:59866-59871.
- **2215:** pousada em 22/11. A tela oferece o ato para um dia, `editar_dia` grava célula e trilha, Resolver dia permite lançar a falta. Teste de 02/11 demonstra a troca `False→True`. Horário real [nao verificado]. Cruza livro e aparência. app/ponto/views.py:3770-3783, app/ponto/portas/celula.py:792-826, app/ponto/tests/test_kaua_feriado_pela_tela.py:149-180.
- **2218 (1):** col1036, 20/11, 7,29 h trabalhadas e HE100=0 no dado original. Autópsia individual completa [nao verificado]. **(2):** medida posterior registrada de 42 pessoas, 75 dias, 533,95 h na comp. 11. **(3):** absorvida pela FERIADO-UM-JUIZ. A regra atual classifica pelo ciclo, escala certa e causa da folga. Cruza O280 em `app/ponto/calculador/regras.py`. app/docs/BACKLOG.md:2218,2381-2382, app/docs/LEIS.md:117,120, app/ponto/calculador/regras.py:390-450.
- **2222 (1):** col1041, em 28/11, ficou fora do TXT pelo motivo próprio. **(2):** formulário recusa `VIGIA`. Ambas pousadas, erros de layout=0 na comp. 11 emp2. **(3):** conta teste registrada, dano [nao verificado]. app/docs/BACKLOG.md:2222, app/folha/export.py:1066-1075, app/colaboradores/views.py:1360-1364.
- **2224:** chave crua ainda aparece na mensageria. Correto seria “Código Domínio inválido”. Cinco ocorrências entre outubro e dezembro, três colaboradores da comp. 11 encaminhados ao DP. Fechada em 18/12, reabre com dez pessoas. app/docs/BACKLOG.md:2224,1371, mensageria/nucleo/ferramentas.py:1198-1203, app/folha/views.py:23.
- **2236:** a consulta da porta de feriado continua sem aplicar o filtro das empresas visíveis. O drawer já consulta colaboradores autorizados. Registro de 19/12 indica zero expostos, 26 usuários autorizados e 571 ativos visíveis. Caso real indevido [nao verificado]. Cruza livro em `app/ponto/views.py`. app/ponto/views.py:3759, app/colaboradores/views.py:3295-3303, app/docs/RELATO.md:6999.
- **2237:** o botão continua disponível em feriado que coincide com folga do ciclo. A edição humana transforma efetivamente a célula em dia trabalhável. Regra proibindo esse ato [nao verificado]. Cabe aviso caso se prove confusão. Cruza aparência e livro. app/colaboradores/services/calendario.py:990-1034, app/ponto/portas/celula.py:792-809.
- **2238:** chave sem edição direta pela tela. Já existe escritor com trilha e regeneração. Corte CANCELA-UI-TRABALHA-EM-FERIADO-1911-1130, de 19/11, determinou registro sem construir. Texto literal em CORTES [nao verificado]. O corte semanal limita o efeito da chave. **Ronald, autoriza transformar a chave do vínculo em decisão humana pela tela?** Exige `!`, cruza aparência e P4. app/docs/BACKLOG.md:2238,2844, app/docs/CORTES.md:981, app/escala/models.py:1155-1188, app/colaboradores/services/vinculo.py:977-1032.
- **2239:** formulário comum não grava a marca. A porta `aplicar_marca` já oferece trilha e propagação aos vínculos pertinentes. Proibição sem aval registrada em 22/11, liberação [nao verificado]. **Ronald, autoriza ligar o formulário do posto à porta existente da marca?** Exige `!`, cruza aparência. app/docs/BACKLOG.md:2239, app/colaboradores/views.py:1035-1066, app/colaboradores/services/estrutura.py:157-163, app/colaboradores/services/feriado_do_posto.py:298-375.
- **2240:** O198 já recusa falta em dia sem jornada. Col945 e col911 em 02/11 recusados. Restaram dois dias de cadastro, col741 e col474. Alterar ausência aprovada exige autorização. app/docs/BACKLOG.md:2240, app/ponto/precedencia.py:611-635, app/docs/CORTES.md:752.
- **2241:** MAPA-TRAVAS cumpriu a entrada e K1 pousou em 23/12, liberando a dependência. P4 ainda calcula a chave antes da trava necessária. C2 também guarda decisão antes da transação. Corrida real, pessoas e dias [nao medido]. Teto proposto de uma volta, condicionado a prova e `!`. app/docs/BACKLOG.md:2241-2243, app/docs/CORTES.md:1192-1194, app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-73, app/chamados/services/acoes_chamado.py:154-175.
- **2233:** produtor carimba o total, mas falta a projeção no Estado e Relato. Medida original de 3.735 perguntas reatáveis às 11h, data [nao verificado]. Resto já pertence à ORFAS-VOLTOU. Teto proposto de uma volta de instrumento. app/docs/BACKLOG.md:2233,2293, app/chamados/management/commands/reconciliar_chamados.py:113-133, bin/gerar_estado.py:302-305, bin/relato.sh:43-53.
- **2229 (1):** OS6 pousou em 04/12. O teste de 42148 cobre 30/11, E07h, S19h e reconciliação às 19h45. O legado 36403 ainda tem pergunta de lei. **Ronald, a saída comprovada pode encerrar chamado legado sem marco nomeado quando existe outro marco faltante?** app/docs/BACKLOG.md:2228-2229, app/chamados/tests/test_os6_turno_aberto_saida.py:554-582, app/docs/RELATO.md:17801-17805.
- **2229 (2):** 160 casos com saída não retratada, número de pessoas distintas [nao verificado]. A homologação de 11/12 já passou. Apply continua condicionado à reversão prévia, SO_FOTO, prova de frota e `!` na competência entregue. **(3):** amostra de dez registrada, resultado bruto [nao verificado]. app/docs/BACKLOG.md:2229, app/docs/PROMPTS.md:3397,3650, app/docs/LEIS.md:160.

### Sondas somente leitura

Para cada consulta, repetir `(m,y)` em `[(12,2026),(1,2027)]`. Para cada empresa `e`, usar `ini,fim=janela_fechamento(m,y,e)`. Contar o conjunto `P` de pares `(colaborador_id,data)` por `len({c for c,d in P}),len(P)`. Resultados atuais de todas as sondas [nao medido]. app/ponto/janelas.py:66-69, app/escala/models.py:1978-1988.

- **2182:** `R=medir(e,m,y)['minuto_em_duas_rubricas']`. `P={(x['colab'],date.fromisoformat(x['dia'])) for x in R if feriados_do_colab(x['colab'],date.fromisoformat(x['dia']),date.fromisoformat(x['dia']))}`. Separar os casos que o medidor declara sem medida. app/folha/porta_export.py:378,591-599,727-728, app/core/feriados.py:135-166.
- **2183, 2184(1), 2186:** para cada `c` da empresa, `A=cobertura_ausencia_periodo(c,ini,fim,para='cobranca')`. `P={(c.pk,d) for d,a in A.items() if a.esta_aberta}`. Para 2184(1), acrescentar `a.status not in ESPERA`. Para 2186, `a.status=='aguardando_decisao'`. Comentário do item 2 não tem universo de produção. app/ponto/turnos.py:3001-3030, app/ponto/models.py:721-730.
- **2184(3), 2185:** para cada `c`, `H=linha_do_tempo(c)`. Selecionar `h` em que `sum(s in h['rotulo'].lower() for s in ESPERA.values())>1`. `P={(c.pk,d) for h in H selecionado for d in decididos_do_periodo(c,ini,fim,ausencias=[h['ausencia']])}`. app/ponto/services/dia_decidido.py:595-629,654-691.
- **2184(4):** para cada `c`, obter `ids={ch.contexto_json.get('ausencia_id') for ch in chamados_visiveis_colab(c,hoje=fim,fotografia={}) if ch.modulo_origem=='ausencia_colab'}`. `q=Ausencia.objects.filter(colaborador=c,pk__in=ids,tipo='ferias',status__in=ABERTAS).filter(Q(documento='')|Q(documento__isnull=True))`. Contar pares de `decididos_do_periodo(c,ini,fim,ausencias=q)`. app/chamados/models.py:52-67, app/ponto/models.py:754-824, app/api/views.py:1018-1067.
- **2215, 2236:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),pk__in=LogAuditoria.objects.filter(acao='editar_dia',modelo='CelulaDia',valor_depois__motivo__startswith='feriado vira dia de trabalho:').values('objeto_id')).values_list('colaborador_id','data').distinct()`. Para 2236, acrescentar `.exclude(colaborador__empresa__in=empresas_visiveis())`; mede atos gravados segundo visibilidade atual, histórico [nao verificado]. app/core/models.py:349-371, app/ponto/portas/celula.py:811-821, app/colaboradores/queries.py:83-93.
- **2218:** candidatos `DiaPago.objects.filter(colaborador__empresa=e,mes=m,ano=y,tipo='dia',versao='motor',minutos_realizados__gt=0,horas_extras_100_feriado=0)`. Manter feriado real, célula `trabalha=False` e veredito HE100 de `rubrica_da_folga` usando `escala_certa_no_dia`, `feriado_em_dobra_do_ciclo` e vínculo de `escala_vigente`. Contar `(x.colaborador_id,x.data)`. DIFF exato em minutos exige excluir supressão total e dias sem par. app/ponto/models.py:320-356, app/ponto/calculador/regras.py:333-450.
- **2222, 2224:** `ids={i['colaborador_id'] for i in classificar_export(e,m,y) if i['motivo']=='codigo_dominio_invalido'}`. Pessoas=`len(ids)`. Dias de exposição=`CelulaDia.objects.filter(colaborador_id__in=ids,data__range=(ini,fim)).values_list('colaborador_id','data').distinct()`. Cadastro retido não possui dia próprio de retenção. Uso do copiloto e conta teste [nao verificado]. app/folha/export.py:960-968,1066-1075, app/folha/fora_da_folha.py:190-196, app/colaboradores/models.py:313-327.
- **2237:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),trabalha=False)`; para cada célula `x`, obter `v=escala_vigente(x.colaborador,x.data)`. Manter feriado da pessoa, ciclo `6x1`, `v.tipo_escala.eh_dia_trabalho(x.data) is False` e ausência de veto em `motivo_que_barra_ato_humano`. Contar os pares. app/colaboradores/services/calendario.py:990-1034, app/ponto/services/fechamento.py:2048-2101.
- **2238, 2239:** para cada `c` da empresa e `d in feriados_do_colab(c,ini,fim)`, obter `v=vinculo_do_dia_carregado(c.pk,d)`. Para 2238, comparar `v.trabalha_em_feriado` com `v.padrao_trabalha_em_feriado(v.tipo_escala,v.posto,cargo=c.cargo)` quando houver vínculo. Para 2239, filtrar `segue_a_marca(v.tipo_escala,c.cargo)` e `v.posto.opera_em_feriado is not None` e chave divergente da marca. Contam divergências cadastrais, demanda pela tela [nao verificado]. app/escala/models.py:1130-1188, app/escala/alimentacao.py:309, app/colaboradores/services/feriado_do_posto.py:209-239.
- **2240:** para cada `c`, `P={(c.pk,d) for a in ausencias_na_janela(c,'falta',ini,fim) for d in datas_no_periodo(a,ini,fim) if (v:=escala_vigente(c,d)) is not None and v.eh_dia_trabalho(d) is False}`. Limbo e ausência de vínculo em estratos separados. app/folha/export.py:67-95, app/escala/models.py:1339-1365.
- **2241:** a corrida histórica não pode ser contada pelo cadastro atual. Sonda mínima de exposição é comparar a chave desejada pelo predicado de `sincronizar_feriado_admin` com a chave gravada nos vínculos vigentes, recortando os dias gerados da competência. A concorrência e o C2 permanecem [nao medido]. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-65, app/escala/models.py:1932-1995.
- **2233:** para cada `c`, `P.update((c.pk,d) for d in perguntas_orfas_reatavies(c).filter(data_evento__range=(ini,fim)).values_list('data_evento',flat=True))`. Contar perguntas sem data separadamente. app/chamados/reconciliador.py:1955-1975, app/chamados/models.py:4337-4348.
- **2229:** `ChamadoColaborador.objects.filter(status_local__in=VIVOS,modulo_origem__in=MODULOS_DE_TURNO)`; selecionar `d=dia_do_fato(ch,estruturado=True)` na janela. `ts=[t for t in turnos_do_colab(ch.colaborador,d,d) if t.entrada and (not chave_do_turno(ch) or chave_do_turno(entrada_timestamp=t.entrada.timestamp)==chave_do_turno(ch))]`. Contar `(ch.colaborador_id,d)` quando `len(ts)==1`, saída presente, `tipo=='S'`, `retratada_em is None` e `not ts[0].aberto`. Separar ambiguidades. O filtro histórico dos 160 permanece [nao verificado]. app/chamados/models.py:52-69, app/chamados/juizes.py:92-142,2484-2491, app/ponto/turnos.py:1993-2017,3126-3159.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2182 | Dobra | JA FAZ | Intra descontado da dobra | app/ponto/motor_calculo_v2.py:789 |
| 2183 | Espelho | JA FAZ | Espera lida pelo estado | app/ponto/services/espelho.py:616 |
| 2184 | 1 | FECHAR | Conjuntos coincidem | app/ponto/services/dia_decidido.py:147 |
| 2184 | 2 | FECHAR | Comentário sem efeito | app/ponto/services/dia_decidido.py:145 |
| 2184 | 3 | JA FAZ | Histórico já corrigido | app/docs/BACKLOG.md:2185 |
| 2184 | 4 | FECHAR | Oferta indevida, zero caso registrado | app/docs/RELATO.md:7063 |
| 2185 | Histórico | JA FAZ | Uma espera por lançamento | app/ponto/services/dia_decidido.py:674 |
| 2186 | 1 | FECHAR | Duas fontes concordam | app/templates/ponto/espelho.html:206 |
| 2186 | 2 | FECHAR | Acento, sem dano provado | app/ponto/services/dia_decidido.py:149 |
| 2187 | Selos | FECHAR | Absorvida pelas donas | app/docs/BACKLOG.md:2187 |
| 2215 | Tela | JA FAZ | Edição individual com trilha | app/ponto/views.py:3778 |
| 2218 | 1 | FECHAR | Absorvida pelo juiz único | app/docs/BACKLOG.md:2218 |
| 2218 | 2 | FECHAR | Medida histórica registrada | app/docs/BACKLOG.md:2381 |
| 2218 | 3 | FECHAR | Dona já pousada | app/docs/BACKLOG.md:2382 |
| 2222 | 1 | JA FAZ | Retenção com motivo próprio | app/folha/export.py:1070 |
| 2222 | 2 | JA FAZ | Cadastro recusa código inválido | app/colaboradores/views.py:1361 |
| 2222 | 3 | FECHAR | Só registro da conta teste | app/docs/BACKLOG.md:2222 |
| 2224 | Rótulo | FECHAR | Cinco ocorrências, saída ao DP | app/docs/BACKLOG.md:2224 |
| 2236 | Visibilidade | FECHAR | Zero exposto na medida registrada | app/docs/RELATO.md:6999 |
| 2237 | Botão | FECHAR | Dano da oferta não provado | app/ponto/portas/celula.py:792 |
| 2238 | Vínculo | ESPERA PALAVRA | Decisão humana pede corte | app/docs/BACKLOG.md:2844 |
| 2239 | Posto | ESPERA PALAVRA | Porta geral exige aval | app/docs/BACKLOG.md:2239 |
| 2240 | Falta | LISTA AO DP | Dois dias de cadastro | app/docs/BACKLOG.md:2240 |
| 2241 | P4 e C2 | ESPERA ! | Travas e escrita de vínculo | app/docs/BACKLOG.md:2243 |
| 2233 | Vigia | FATIA DE ORFAS-VOLTOU | Leitor pendente na dona | app/docs/BACKLOG.md:2293 |
| 2229 | 1, 42148 | JA FAZ | RED incorporado à OS6 | app/docs/RELATO.md:17805 |
| 2229 | 1, 36403 | ESPERA PALAVRA | Marco legado exige regra | app/docs/RELATO.md:17801 |
| 2229 | 2 | ESPERA ! | Apply em competência entregue | app/docs/BACKLOG.md:2229 |
| 2229 | 3 | FECHAR | Amostra registrada | app/docs/RELATO.md:17694 |

**Nenhuma obra independente abre.** As entradas restantes têm dona, dependem de autorização ou carecem de impacto provado pela ENTRADA-DE-OBRA. CLAUDE.md:259-283.

## 01/01 18:23 · sessao 6733704ca6b3 · - · - · origem=Ronald (tmux)

- **2187 — FECHAR.** Absorvida em 18/12 pelas quatro donas registradas. Nove selos vermelhos em 25/11 21h40, nenhum do lote. A contagem atual é [nao verificado]. Consulta de pessoas e dias inaplicável a selos de host. Teto zero. `app/docs/BACKLOG.md:2187,1552,2725`, `app/docs/CORTES.md:1094`.
- **2233 — FATIA DE ORFAS-VOLTOU.** Produtor carimba UTC e publica 3735 órfãs às 11h, segundo a medida antiga. Falta projeção no ESTADO/RELATO, entrega explicitamente incluída no saldo da dona. Cruza PUBLICADOR-NUMA-PASSADA em `bin/relato.sh`. Proposta de uma volta de instrumento, pouso próprio pela L-105. `app/docs/BACKLOG.md:2233,2293,3472`, `app/chamados/management/commands/reconciliar_chamados.py:113,131`, `bin/gerar_estado.py:302`, `bin/relato.sh:50`, `app/docs/LEIS.md:133`.
- **2241 — ESPERA !.** MAPA-TRAVAS concluída em 20/12 e ORDEM-CADASTRO-CELULA pousada em 23/12, desbloqueando P4. A origem ainda seleciona e decide antes da trava e grava vínculo/regenera. C2 ainda consulta encerramento antes da transação. Impacto de concorrência [nao medido]. Exige vínculo e pode recalcular dinheiro. Teto proposto uma volta, subordinada à medida. `app/docs/BACKLOG.md:2241-2243`, `app/docs/CORTES.md:1192`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73`, `app/colaboradores/services/vinculo.py:977,1004-1027`, `app/chamados/services/acoes_chamado.py:154-174`.
- **2229(1) — ESPERA PALAVRA pelo legado.** 42148 tem RED na árvore, fixture 30/11, E 07h, S 19h, emissão 19h20, sincronização 19h45. 36403 legado sem marco nomeado saiu da OS6. A geometria da entrada fechada basta para encerrar a cobrança legada mesmo com outro marco real faltante no dia? O caso de múltiplos turnos sem entrada declarada também espera decisão. `app/ponto/tests/test_os6_turno_aberto_saida.py:104,131,554`, `app/docs/RELATO.md:17801-17805`, `app/ponto/services/cartorio.py:1819`.
- **2229(2) — ESPERA !.** Os 160 registros com S não retratada são medida antiga, número de pessoas distintas desconhecido. DESTRAVA exige reversão, SO_FOTO e prova de frota. ORDEM-RESTAURA registrou sem vez até homologação de 11/12. Apply posterior [nao verificado]. Teto zero voltas de código. `app/docs/BACKLOG.md:2229`, `app/docs/PROMPTS.md:3397,3650`, `app/docs/LEIS.md:160`. Literal desses dois cortes em CORTES [nao verificado].
- **2229(3) — FECHAR.** Amostra de dez consta como realizada em `app/docs/RELATO.md:17694`, sem log bruto, resultado atual [nao verificado]. Sondas de exposição, classificação pelos juízes reais e campos dos modelos foram encaminhadas ao agente principal.

## 01/01 18:23 · sessao a09cb3eedb73 · O280 · leitura · origem=Code

RESUMO: script pronto | embrulha lavratura_dos_julgados e ajustes_semanais | onde: app/ponto/management/commands/diff_calculador.py:102,113

```python
import json
import logging
from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.db import connection, transaction
from colaboradores.models import Colaborador
from ponto.management.commands import diff_calculador as diff


CAMPOS_DIA = (
    "atraso", "antecipada", "abono", "extra",
    "tolerado", "descoberto", "trabalho", "falta",
)
CAMPOS_SEMANA = (
    "excedente", "ja_pago", "pendente", "autorizada",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass

    def isatty(self):
        return False


def medir(mes, ano, acumulado):
    comp = f"{mes:02d}/{ano}"
    totais = Counter(dict.fromkeys((
        "pessoas_alvo", "pessoas", "pessoas_completas",
        "dias", "semanas", "trechos", "trechos_suspeitos",
        "trechos_duracao_zero", "trechos_duracao_subsegundo",
        "dias_subsegundo", "semanas_subsegundo",
        "erros", "erros_lote", "erros_ocorrencias",
        "pessoas_retentadas",
        "pessoas_dia_individual", "pessoas_semana_individual",
    ), 0))

    campos_dia = Counter(dict.fromkeys(CAMPOS_DIA, 0))
    campos_semana = Counter(
        dict.fromkeys((*CAMPOS_SEMANA, "ja_pago_conhecido"), 0)
    )
    erros_tipos = Counter()
    erros_pessoas = set()
    linhas = Counter()
    omitidas = Counter()

    diarios = {}
    semanais = {}
    atual = None
    silencio = Silencio()

    def emitir(tipo, cid, dia, campo, segundos):
        if linhas[tipo] < 60:
            print(
                f"FAM1 {comp} {tipo} col{cid} "
                f"{dia} {campo} {segundos:.9f}",
                flush=True,
            )
            linhas[tipo] += 1
        else:
            omitidas[tipo] += 1

    def registrar_erro(cid, nome):
        erros_tipos[nome] += 1
        totais["erros_ocorrencias"] += 1
        if cid is None:
            totais["erros_lote"] += 1
            emitir("ERRO_LOTE", 0, "-", nome, 0)
        else:
            erros_pessoas.add(cid)
            emitir("ERRO", cid, "-", nome, 0)

    original_dia = diff.lavratura_dos_julgados
    original_semana = diff.ajustes_semanais

    # diff_calculador.py:102-104
    def capturar_dia(colab, *args, **kwargs):
        nonlocal atual
        atual = colab.pk
        resposta = original_dia(colab, *args, **kwargs)
        diarios.setdefault(atual, resposta)
        return resposta

    # diff_calculador.py:105-115
    def capturar_semana(*args, **kwargs):
        resposta = original_semana(*args, **kwargs)
        semanais.setdefault(atual, resposta)
        return resposta

    def executar(selecao=""):
        nonlocal atual
        atual = None
        # Savepoint para permitir continuar após erro de consulta.
        with transaction.atomic():
            with redirect_stdout(silencio), redirect_stderr(silencio):
                comando = diff.Command(
                    stdout=silencio, stderr=silencio
                )
                # Porta real: diff_calculador.py:117-119.
                comando.handle(
                    dia_e_pares_v3=True,
                    mes=mes,
                    ano=ano,
                    colab=selecao,
                    limite_colabs=0,
                )

    def pessoa_do_erro(exc):
        # Identifica o cid quando a exceção saiu do laço individual.
        # diff_calculador.py:94-115.
        tb = exc.__traceback__
        while tb is not None:
            if (
                tb.tb_frame.f_code
                is diff.Command._dia_e_pares_v3.__code__
                and 94 <= tb.tb_lineno <= 115
            ):
                return tb.tb_frame.f_locals.get("cid")
            tb = tb.tb_next
        return None

    # Mesmo universo de diff_calculador.py:78-83.
    try:
        with transaction.atomic():
            ids = list(
                Colaborador.objects.filter(empresa__ativa=True)
                .order_by("empresa_id", "pk")
                .values_list("pk", flat=True)
            )
        totais["pessoas_alvo"] = len(ids)
    except Exception as exc:
        ids = []
        totais["pessoas_alvo"] = None
        registrar_erro(None, type(exc).__name__)

    if ids:
        with patch.object(
            diff, "lavratura_dos_julgados", capturar_dia
        ), patch.object(
            diff, "ajustes_semanais", capturar_semana
        ):
            # Primeira passagem: carga integral original por empresa.
            # diff_calculador.py:78-115.
            try:
                executar()
            except Exception as exc:
                registrar_erro(
                    pessoa_do_erro(exc), type(exc).__name__
                )

            # Retoma pessoas cuja resposta ficou incompleta.
            # Usa a seleção individual do próprio comando (80-81).
            for cid in ids:
                faltou_dia = cid not in diarios
                faltou_semana = cid not in semanais

                if not faltou_dia and not faltou_semana:
                    continue

                totais["pessoas_retentadas"] += 1

                try:
                    executar(str(cid))
                    if cid not in diarios or cid not in semanais:
                        registrar_erro(cid, "RespostaAusente")
                except Exception as exc:
                    registrar_erro(cid, type(exc).__name__)

                if faltou_dia and cid in diarios:
                    totais["pessoas_dia_individual"] += 1
                if faltou_semana and cid in semanais:
                    totais["pessoas_semana_individual"] += 1

    totais["pessoas"] = len(diarios.keys() | semanais.keys())
    totais["pessoas_completas"] = len(
        diarios.keys() & semanais.keys()
    )

    for cid in ids:
        # Campos em minutos: lavratura_dia.py:106-113.
        try:
            for dia, linha in diarios.get(cid, {}).items():
                totais["dias"] += 1
                suspeito = False

                for campo in CAMPOS_DIA:
                    valor = linha[campo]
                    if valor is None:
                        continue

                    segundos = valor * 60
                    if 0 < abs(segundos) < 1:
                        suspeito = True
                        campos_dia[campo] += 1
                        emitir("DIA", cid, dia, campo, segundos)

                if suspeito:
                    totais["dias_subsegundo"] += 1

        except Exception as exc:
            registrar_erro(cid, type(exc).__name__)

        # Semana e Trecho: ajustes_semanais.py:12-14,95-106.
        try:
            for semana in semanais.get(cid, ()):
                totais["semanas"] += 1
                suspeita = False
                campos = CAMPOS_SEMANA

                if semana.ja_pago is None:
                    campos += ("ja_pago_conhecido",)

                for campo in campos:
                    valor = getattr(semana, campo)
                    if valor is None:
                        continue

                    segundos = valor * 60
                    if 0 < segundos < 1:
                        suspeita = True
                        campos_semana[campo] += 1
                        emitir(
                            "SEMANA", cid, semana.domingo,
                            campo, segundos,
                        )

                if suspeita:
                    totais["semanas_subsegundo"] += 1

                for trecho in semana.trechos:
                    totais["trechos"] += 1
                    duracao = (
                        trecho.fim - trecho.inicio
                    ).total_seconds()

                    if trecho.minutos > 0 and 0 <= duracao < 1:
                        totais["trechos_suspeitos"] += 1

                        if duracao == 0:
                            campo = "minutos_duracao_zero"
                            totais["trechos_duracao_zero"] += 1
                        else:
                            campo = "minutos_duracao_subsegundo"
                            totais["trechos_duracao_subsegundo"] += 1

                        emitir(
                            "TRECHO", cid, trecho.dia,
                            campo, trecho.minutos * 60,
                        )

        except Exception as exc:
            registrar_erro(cid, type(exc).__name__)

    totais["erros"] = len(erros_pessoas)
    acumulado += totais["trechos"]

    resultado = dict(totais)
    resultado["campos_dia"] = dict(campos_dia)
    resultado["campos_semana"] = dict(campos_semana)
    resultado["erros_tipos"] = dict(erros_tipos)
    resultado["linhas_omitidas"] = dict(omitidas)
    resultado["trechos_acumulados"] = acumulado

    print(
        f"FAM1 {comp} TOTAL "
        f"{json.dumps(resultado, sort_keys=True)}",
        flush=True,
    )

    return acumulado


def sonda():
    acumulado = 0
    nivel_logging = logging.root.manager.disable
    logging.disable(logging.CRITICAL)

    try:
        with transaction.atomic():
            try:
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION READ ONLY")

                for mes, ano in ((11, 2026), (12, 2026), (1, 2027)):
                    acumulado = medir(mes, ano, acumulado)
            finally:
                transaction.set_rollback(True)
    finally:
        logging.disable(nivel_logging)

    print("FAM1 FIM", flush=True)


sonda()
```

- Os dois embrulhos devolvem o próprio objeto recebido do motor, conforme os pontos de chamada em `diff_calculador.py:102,113`.
- `TRECHO` mostra os segundos creditados e distingue duração física zero de duração inferior a um segundo. `ajustes_semanais.py:95`.
- `SEMANA` usa o domingo como data de referência. `ajustes_semanais.py:41-42`.
- Valores indeterminados (`None`) e semanas sem trechos limitam a observação. `ajustes_semanais.py:84-86`.
- A retentativa individual pode ter uma janela de carga diferente da integral. `dia_e_pares.py:83-90`.
- `col0` identifica erro de lote sem pessoa identificada.
- Ocorrências reais, cobertura efetiva e execução na sombra [nao verificado].

## 01/01 18:23 · sessao 56090e534603 · - · - · origem=Ronald (tmux)

- **2244/2** Parcial. Cobrança individual e massa já consultam K10, porém cron diário, cobrança por colaborador e recobrança não. A cobrança manual de dia permanece autorizada pelo corte. Pílula entra como fatia da Central, após medida. [app/chamados/services/cobranca_folha.py:39], [app/chamados/views_cobrar.py:84], [app/docs/CORTES.md:3069], [app/docs/CORTES.md:3582].
- **2244/10** LISTA AO DP, sem escrita. O corte de 17/11 manda listar a ressuscitada de competência paga. O cadastro de pagamento externo não armazena valores pagos. [app/docs/CORTES.md:955], [app/folha/models.py:78].
- **2245** LISTA AO DP. A exclusão da massa e permissão individual permanecem. Em 28/09 havia 113 chamados sem data, a maior parte de disputa; o corte anterior proibia alterar a cobrança individual. [app/docs/BACKLOG.md:1306], [app/chamados/views_cobrar.py:84].
- **2261** FECHAR subitens A3/A4/A5/A6/A8/R3/R4/API pelo pouso registrado e código atual. Mutantes específicos [nao verificado]. [app/docs/BACKLOG.md:2261], [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:146], [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:361], [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:529], [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:661], [app/api/views.py:1029]. [nao verificado]
- **2262** FECHAR. 117 cartões de 68 pessoas corrigidos em 23/12. [app/docs/BACKLOG.md:2262], [app/chamados/services/fio.py:688], [app/templates/chamados/partials/modal_fio.html:431].
- **2263** JA FAZ. Carga inclui disputas externas, perguntas, decisões e batidas em lote. [app/chamados/services/fio.py:443], [app/chamados/services/explicador.py:160].
- **2264** FATIA da obra dona da tarefa do dia. O corte de 17/11 libera construção na fatia leitora, com estoque publicado previamente. A carga atual ignora o ato compensador da ressuscitação e silêncio ainda dá zero ações. [app/docs/CORTES.md:955], [app/chamados/services/tarefa_do_dia.py:196], [app/chamados/services/tarefa_do_dia.py:416]. O corte literal 20/11 e as quatro perguntas [nao verificado]. [nao verificado]
- **2265** FECHAR. HLC centralizado em `DecisaoPergunta.registrar`, com I23 preservado. [app/chamados/models.py:5272], [app/chamados/models.py:5368], [app/chamados/management/commands/auditar_invariantes_chamados.py:1125].

As sondas somente leitura com campos, filtros, dimensões e funções reais foram encaminhadas ao agente principal. Nenhuma consulta de produção foi executada.

## 01/01 18:22 · sessao c573e1adfc58 · - · - · origem=Ronald (tmux)

- 2183 — **JA FAZ**. Espelho e PDF compartilham a palavra do juiz, e a API usa os estados abertos. `app/ponto/services/espelho.py:317`, `app/relatorios/pdf_espelho.py:641`, `app/api/views.py:1579`.
- 2184/1–2 — **FECHAR**. Os conjuntos coincidem hoje; comentário desatualizado, sem dano comprovado. `app/ponto/services/dia_decidido.py:145`, `app/ponto/services/ausencia.py:1098`.
- 2184/3 e 2185 — **JA FAZ**. Histórico usa uma espera desde 17/12, após 21 lançamentos de 12 pessoas. `app/docs/BACKLOG.md:2185`, `app/ponto/services/dia_decidido.py:674`.
- 2184/4 — Oferta incompatível com a recusa para férias abertas ainda existe. Sem caso medido, **FECHAR**, futura fatia do ESMERIL-V2. `app/api/views.py:1062`, `app/ponto/services/ausencia.py:173`.
- 2186/1–2 — **FECHAR** sem dano comprovado. Crachá usa `get_status_display`; palavra usa `ESPERA`. Falta acento nas duas fontes. `app/templates/ponto/espelho.html:206`, `app/ponto/models.py:711`, `app/ponto/services/dia_decidido.py:149`. Corte literal com prazo e condição de liberação [nao verificado].
- 2222/1–2 — **JA FAZ**, validação ASCII e retenção com motivo próprio. Item 3 **FECHAR**, registro somente. `app/folha/export.py:1070`, `app/colaboradores/services/cadastro.py:53`, `app/colaboradores/views.py:1361`, `app/docs/BACKLOG.md:2222`.
- 2224 — **FECHAR**. Chave ainda aparece crua, mas registro fechou com cinco ocorrências em outubro–dezembro e três colaboradores encaminhados ao DP. `mensageria/nucleo/ferramentas.py:1198`, `app/docs/BACKLOG.md:2224`. Reabre com dez colaboradores.

Sondas somente leitura e referências dos modelos entregues ao agente principal. Nenhuma medição de produção foi executada.

## 01/01 18:22 · sessao 0c74b74b6399 · - · - · origem=Ronald (tmux)

- **2182 — JA FAZ.** A dobra desconta o intervalo indenizado. No caso de teste de 20/11, 15h–23h, paga 420 minutos de HE100 e 60 de intra. Pousada em 29/11. `app/ponto/motor_calculo_v2.py:789`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:181`, `app/docs/BACKLOG.md:2182`.
- **2215 — JA FAZ.** Calendário, porta e trilha permitem tornar somente aquele dia trabalhável e lançar falta depois. `app/ponto/views.py:3771`, `app/ponto/portas/celula.py:792`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:173`.
- **2218 — FECHAR.** Absorvida pela FERIADO-UM-JUIZ, já fechada. A rubrica segue o ciclo e a causa da folga. `app/docs/BACKLOG.md:2382`, `app/ponto/calculador/regras.py:390`.
- **2237 — FECHAR.** A edição de dia de folga é deliberada, congela os marcos do template e altera a célula. Dano ou proibição específica [nao verificado]. `app/ponto/portas/celula.py:792`, `app/ponto/management/commands/gerar_celulas.py:73`.
- **2240 — LISTA AO DP.** O198 impede a criação de falta em dia de folga. Passivo de dois dias de cadastro em novembro; alteração de ausência aprovada exige autorização. `app/ponto/precedencia.py:629`, `app/docs/BACKLOG.md:2240`, `app/docs/CORTES.md:752`.

Sondas, referências dos modelos e cruzamentos enviados à raiz. Impactos de dezembro e janeiro [nao medido].

## 01/01 18:21 · sessao 7fee2c09a82a · - · - · origem=Ronald (tmux)

- **2248 – ESPERA PALAVRA.** Régua e pre-push continuam com lançadores próprios (`bin/regua.sh:165`, `bin/pre-push.sh:142`). O corte de 22/11 deixou ambos na fila (`app/docs/PROMPTS.md:2776`). A exceção atual à moratória serve exclusivamente à receita da prova (`app/docs/CORTES.md:5157`). Ronald autoriza agora o watchdog desses dois lançadores?
- **2254 (5, 6) – JA FAZ.** O lançador fornece identidade e ambiente, o teste imprime e o certificador confere (`bin/pista_roda.sh:87`, `app/core/tests/test_ambiente_do_run.py:50`, `bin/pista_certifica.sh:73`). Execução real [nao verificado].
- **2254 (7, 8, 9) – FECHAR.** Medição antes da fila e sob trava (`bin/suite.sh:143`, `:165`), B3 restrito ao merge pelo corte (`app/docs/CORTES.md:993`), fonte das labels única (`bin/pista_certifica.sh:86`). Dano atual [nao medido].
- **2254 (10, 11) – JA FAZ.** Comentário contextualiza suspensão do bloqueio (`bin/hook_stop_fila1.py:3`). Resíduos de montagem excluídos da medida (`bin/suite.sh:118`, `:155`).
- **2255 – FECHAR.** Absorvida 18/12 (`app/docs/BACKLOG.md:2255`).
- **2256 – OBRA.** Os três testes continuam excluídos (`app/core/testes_em_quarentena.txt:6`, `app/core/runner_quarentena.py:115`). Autorização própria de 22/11 (`app/docs/PROMPTS.md:2802`). Teto sugerido de uma volta nos testes e na lista. Resultado real dos testes [nao verificado].
- **2257 – FECHAR.** Ensaio feito 22/11, contador 31.948→0, saldo absorvido (`app/docs/BACKLOG.md:2257`, `:2464`). Sonda de leitura `linhas_a_criar()` (`app/chamados/management/commands/backfill_decisoes_pergunta.py:48`) e agrupamento dos pares `colaborador_id,data_evento` das perguntas recuperadas pelos respectivos PK por competência (`app/chamados/models.py:3051`).
- **2260 – JA FAZ.** Prévia exclusivamente na sombra, recusa antes da porta e desfaz transação (`app/colaboradores/services/feriado_do_posto.py:390`), prova por chave e valor (`app/colaboradores/tests/test_feriado_previa_da_marca.py:159`), arquivada 18/12 (`app/docs/BACKLOG.md:2260`). 

Nos itens de instrumento, contagem de pessoas e dias de produção é inaplicável. Nenhuma consulta foi executada.

## 01/01 18:21 · sessao 10862b6640f7 · - · - · origem=Ronald (tmux)

- **2242 MAPA-TRAVAS — FECHAR.** Entrada encerrada em 20/12, 18:31. F1 e F4 ganharam donas, F2/F3/F5/F6 saíram como aviso. A F1 retirou duas fatias sem pouso por ausência de impacto medido. A certificação universal está [nao verificado]. `app/docs/BACKLOG.md:2242-2243`, `app/docs/CORTES.md:1192-1195`.
- **2247 ORDEM-CREDENCIAL — ESPERA PALAVRA.** A porta já adquiriu atomicidade e ordem correta nos resets individuais. Continuam pendentes a atomicidade do ato completo na troca pelo dono e a ordem global do lote. Há arquivos comuns com o livro dos toques e ESMERIL-V2. Teto sugerido de uma volta. Ronald autoriza colocar o saldo na ordem viva? `app/core/credenciais.py:99-160,515-548`, `app/api/views.py:2940-2952`, `app/api/views_core.py:1245-1257`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:65-71`, `app/docs/BACKLOG.md:2247`.
- **2231 OS6-CSF-UNIVERSO-B2b — FECHAR.** Absorvida. O E2 agora julga e carimba sob trava com cerca e coleta das retidas. `app/chamados/reconciliador.py:730-765,1782-1791`, `app/docs/BACKLOG.md:2231`.
- **2232 OS6-RELOGIO-DO-ATO-E4C — FECHAR.** Absorvida. A E4C-F8 pousou em 30/11 às 03:30. A borda injeta o relógio e o CSF transmite esse instante aos escritores. `app/docs/BACKLOG.md:2232,2529`, `app/ponto/services/cartorio.py:1361-1374,2423-2431`, `app/docs/LEIS.md:152`.

Sondas defensivas, referências de modelos e demais detalhes já encaminhados ao agente principal.

## 01/01 18:03 · sessao b5fa3a3ffe1f · ENTRADA-LOTE50-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2191

Leitura da cópia concluída. O BACKLOG está em `app/docs/BACKLOG.md`. A confirmação independente do hash e dos resultados de produção ficou [nao verificado].

### Sondas de leitura

Para todas as sondas abaixo, executar separadamente `(mes,ano)=(12,2026),(1,2027)`. Para cada colaborador `c`, usar `ini,fim=janela_fechamento(mes,ano,c.empresa)`. Deduplicar em um conjunto `S` de `(colaborador_id,data)` e devolver `len({p for p,d in S}),len(S)`. Competência segue o cadastro da empresa, conforme L-026, `app/ponto/janelas.py:66-69` e `app/colaboradores/models.py:330`.

**Nenhuma sonda foi executada em produção.** Os resultados de dezembro e janeiro permanecem [nao verificado], salvo as medidas datadas do anexo.

### Conferência das 18 linhas

- **2188 — Parcial.** Cura presente. Col306, 24/11, S 15:54, ausência 15:54–19:00. Antes dentro, agora fora, corretamente. Marco previsto continua inclusivo. Sonda: para `cobertura_ausencia_periodo(c,ini,fim,para='folha')`, selecionar `cobre_parte_do_dia(a)`, agrupar `batidas_apuraveis(c)` pelo mapa `dia_das_batidas(c,ini,fim)` e comparar `periodo_da_parcial_no_dia` com `batida_dentro_da_parcial`, usando minutos desde o dia do turno e direção. Conta alcance [nao medido]. Cruza PIRÂMIDE em `app/core/juizes.py:281`. Corte cumprido no código, `app/docs/CORTES.md:1013`, `app/ponto/turnos.py:2838-2896`.
- **2191 — E1 (1).** Validação do horário padrão existe. Horário por dia ainda admite geometria diferente. Exemplo de leitura, 07/12, 07:30–12:00–13:00–11:00 do dia seguinte, cadeia de 1.650 min, deveria recusar acima de 1.440. `app/escala/models.py:684-762`, `app/escala/utils.py:331-352`.
- **2191 — E1 (2–3).** Veredito `PREVISAO INVALIDA` ausente do catálogo atual. Contador específico [nao verificado]. Sonda comum 1–3: `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim),trabalha=True).exclude(dna__tipo_ciclo='intermitente')`. Para cada célula, calcular `z=encadear_marcos(cel.data,[(t,time.fromisoformat(h)) for t,k,h in CelulaDia.marcos_presentes(cel.dna['marcos'])])`. Contar duração superior a 86.400 segundos e separar marcos ausentes/inválidos. `app/escala/models.py:1965-1994,2050-2057`.
- **2191 — E1 (4).** Comparar `recalcular_fechamento_mes(mes,ano,colaborador_ids=ids,somente_leitura=True,calcular_devido=True,retornar_objeto=True)` com `FechamentoMensal.objects.filter(mes=mes,ano=ano,colaborador_id__in=ids)`. IDs vêm da causa anterior. Comparar previsto, abono, falta e realizado. DIFF histórico [nao verificado]. `app/ponto/services/fechamento.py:654-681`, `app/ponto/models.py:403-450`.
- **E1, destino comum.** Em 19/12, uma pessoa por competência, 6–16 dias. Lista ao admin pela entrada de obra, teto zero. Cruzamento O280 pelo DNA da célula e PIRÂMIDE se criar juiz. Dado de escala/vínculo e motor exigem `!`. Aval original em `app/docs/PROMPTS.md:2960-2962`, texto correspondente em CORTES [nao verificado]. `app/docs/BACKLOG.md:2191`, `CLAUDE.md:193-196,259-270`.
- **2195 — Par longo.** Intermitente sem juiz de previsão aplicável. E 07:00/S 08:00 seguinte pode formar 1.500 min, mas o corte atual do pareamento é 26 h. Dano [nao verificado]. Outubro–dezembro, zero em 19/12. Sonda `turnos_do_colab(c,ini,fim)`, vínculo do dia intermitente e `(t.saida.timestamp-t.entrada.timestamp).total_seconds()>86400`. `app/ponto/turnos.py:390,1492-1515,1993`, `app/ponto/models.py:1249-1265`, `app/docs/BACKLOG.md:2195`.
- **2198 — Wrapper.** A guarda atual confere identidade durante admissão e lease no descarte. A identidade de uma cópia substituída permanece sem comprovação no descarte posterior. Sem ocorrência [nao medido], sem pessoa/dia de ponto aplicável. Sonda mínima seria conferir a trilha de identidade das cópias nos descartes. Teto zero pela entrada. `bin/codex_admissao.py:179-208`, `bin/codex_pergunta.sh:1204-1215`, `app/docs/PROMPTS.md:2990`. Corte integral em CORTES [nao verificado].
- **2200 (1) — Feriado.** Feito. Caso sintético 17:00–23:30, 390 min trabalhados, 60 indenizados: dobra correta 330 min, noturna 90. Sonda `medir(empresa,mes,ano)['minuto_em_duas_rubricas']`, chaves `colab,dia`, restringindo feriado pelo juiz. Incidência atual [nao medido]. Cruza O280 e motor, `!` para nova mudança. `app/ponto/motor_calculo_v2.py:788-826,2102-2125`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:103-143`, `app/folha/porta_export.py:321-376,599`.
- **2200 (2) — E4D.** Rota B no ar, matriz de 25/11 com 46 casos, 34 RED e 12 verdes. A reabertura antiga saiu; existe porta própria. Sonda atual dos 46 casos exatos [nao verificado], pois falta a matriz com predicados. `app/docs/BACKLOG.md:850,2200`, `app/chamados/services/fio.py:1200`, `app/chamados/views.py:1594`.
- **2200 (3) — DXG.** Fechada em 18/12; col876 para DP, col516 sem desfecho comprovado no anexo. Sonda `PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=(ini,fim),tipo_resposta='hora').prefetch_related('batidas_plantadas')`; contar dias com `divergencia_declarado_x_gravado(p,b.timestamp,b.tipo)` nas batidas apuráveis. Horários e quantidade atual [nao verificado]. Cruza livro dos toques pela materialização. `app/docs/BACKLOG.md:2193,2200`, `app/docs/CORTES.md:1012`, `app/chamados/services/materializacao.py:820-854`, `app/ponto/models.py:44-47`.
- **2203 — Mesa.** Validar já distingue recusa e reaproveitamento; Corrigir conserva frase fixa de sucesso. Casos 37336, 35243 (07:05 versus S12:00/E13:00) e 34070: repetição atual [nao verificado]. Medida 19/12, out 38/88, nov 25/46, dez 5/5. Sonda `PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=(ini,fim),tipo_resposta='hora',validada_em__isnull=False,batidas_plantadas__isnull=True)`; estratificar `estado_aplicacao_pergunta(p.disputa,p)` e `fato_do_marco_no_espelho(p)`. Cabe aviso ao DP, teto zero. `app/chamados/services/validacao.py:929-968`, `app/chamados/services/acoes_disputa.py:55-84,541-546`, `app/chamados/juizes.py:1031-1059`.
- **2204 — Raiz.** Fechada, smoke de raiz 391 em 24/11. Lápis presente e copiar retorna à lista. Sonda de alcance `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim),escala_geradora__tipo_escala__template_pai__isnull=True,escala_geradora__tipo_escala__editavel=True,escala_geradora__tipo_escala__variantes__isnull=True)`. Dia/horário de batida inaplicável. `app/templates/escala/_tipos_resultado.html:24-25`, `app/escala/views_wizard.py:84-93`, `app/escala/views.py:562-579`, `app/docs/BACKLOG.md:2204`.
- **2206 — Intermitente.** Erro ainda presente no ramo que desativa recuperação da cauda. C32 de 13/12, E19:00/S07:30, marco 07:00, sem pausa, 720 contra 750 min. Sonda `r=autoridade_do_periodo(c,ini,fim).resultado`; em `r.periodos+r.periodos_ft`, filtrar vínculo intermitente no `r.dia_da_jornada[id(p)]`, turno noturno e `p.saida>p.efetivo_saida`; somar diferença em minutos. Alcance [nao medido]. Cruza O280, motor; teto proposto uma volta. **Dá `!` para corrigir somente a cauda do intermitente?** `app/ponto/motor_calculo_v2.py:2014-2035,4061-4076`, `app/docs/LEIS.md:117`, `app/docs/BACKLOG.md:2206`.
- **2207 — Guarda.** Superada. Em 23/11, 06[4], 07[3,4], 08[2], 09[2,3,4]; a lei posterior conserva setembro na guarda. Sonda `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor',colaborador__empresa_id__in=empresas_com_competencia_guardada(mes,ano)).values_list('colaborador_id','data').distinct()`. Alterar exportada exige `!`. `app/ponto/services/fechamento.py:39-55,1956-1968`, `app/docs/LEIS.md:160-161`.
- **2208 — Interjornada.** Alerta geral ausente; ESC-09 pulado. Caso de teste 09/11 S22:00, 10/11 E08:00, repouso 600 min, devia alertar déficit de 60. Sonda `turnos_do_colab(c,ini-timedelta(days=2),fim)`, ordenar pares fechados pela entrada, contar o segundo dia quando `0<=(b.entrada.timestamp-a.saida.timestamp).total_seconds()<39600`. [nao medido]. Cabe lista ao DP, teto zero. Guarda de permuta já existe. `app/ponto/tests/test_inventario_escala.py:349-379`, `app/ponto/portas/celula.py:1178-1204`, L-132 `app/docs/LEIS.md:155`.
- **2209 — Resolver.** Pousada 03/12. Oferta com pergunta aberta, motivo, encerramento pela porta e histórico no app; também o item (b). Sonda `DecisaoPergunta.objects.filter(ato='silencio',ato_motivo__startswith=TRILHA_ANTES_DA_RESPOSTA,pergunta__colaborador=c,pergunta__data_evento__range=(ini,fim)).values_list('pergunta__colaborador_id','pergunta__data_evento').distinct()`. Mapa 30/11 registra uso, incluindo 9.632 esquecimentos, 4.923 intervalos e 1.702 escalas. Erro atual dos casos literais [nao verificado]. Cruza livro/ESMERIL em `app/api/views.py:2499,2552`. `app/ponto/services/veredito_celula.py:215-244,523-565`, `app/docs/CORTES.md:996,1010`.
- **2210 — Porta.** Ainda aceita atos sem consultar integralmente a oferta. Em 19/12 havia 14.394 dias de dezembro sem oferta nem tranca; POST efetivo [nao medido]. Sonda `resolver_dia_oferecido_nas_datas(c,datas,agora=agora)[d] is False and not dia_da_pergunta_trancado(colaborador=c,dia=d)`; confrontar com `LogAuditoria.objects.filter(acao='veredito_celula',modelo='CelulaDia',objeto_id__in=ids_celulas)`. Oferta anterior ao ato [nao verificado]. Cruza livro em `app/ponto/views.py:3615-3685`. Registro sem vez, teto proposto uma volta. **Autoriza conferir a oferta na porta quando houver dano medido?** `app/docs/PROMPTS.md:2896`, `app/docs/BACKLOG.md:2210`; texto integral do corte [nao verificado].
- **2212 — A-TELA.** Duas fontes continuam. Em 17/12, comp11, 79 dias/55 pessoas divergentes; aberto+ok 101/66. Caso histórico 31/10, 726/720 min, dia cheio pela tolerância; horário [nao verificado]. Sonda `P=_coletar_dados_espelho(c,ini,fim,agora=agora)` e `C=contexto_calendario(c,{'modo':'custom','data_ini':str(ini),'data_fim':str(fim)},agora=agora)['dias']`; comparar datas `veredito_dia=='em_aberto'` com `P['resumo']['datas_em_aberto']`, somente dias impressos e anteriores a hoje; contar também `status=='ok'` com aberto. Cruza PIRÂMIDE, `app/core/juizes.py:2247-2255`. Corte 31/12, outra palavra para cada conserto, teto proposto duas voltas. **Autoriza a parte 2 depois da guarda dos juízes?** `app/colaboradores/services/calendario.py:824-867`, `app/docs/CORTES.md:1007,4702-4709`.
- **2220 — PDF.** Obra reaberta, 25 defeitos na pista em 27/12. Texto ainda cru/cortado no retrato, férias, HE, inteligência e alto do histórico. Exemplo férias corta nome em 32 caracteres e posto em 20; deve mostrar inteiro. Teto autorizado um pouso/duas voltas. Cruza livro em `app/ponto/views.py:859-866`. `app/folha/views_retrato.py:481-502`, `app/relatorios/services.py:343-356`, `app/inteligencia/views.py:579-591`, `app/relatorios/pdf_chamados.py:62-91`, `app/docs/CORTES.md:2788-2802`.
- **2221 — PDF saldo, itens 1–7.** Corte de 27/12 registra até o retrato estar no ar. Teto de construção ainda não autorizado; dia/hora de batida não se aplica. **Autoriza uma nova fatia destes papéis depois do retrato no ar?** `app/docs/CORTES.md:2796-2802`, `app/docs/BACKLOG.md:2221`.
- **2221 (1–4).** Espelho corta em 120 caracteres, tabela 280/273 mm; TXT tem descrição sem quebra; retidos corta em 220 caracteres; inteligência usa 210/180 mm. Erros demonstráveis por leitura, pessoas/dias [nao medido]. `app/relatorios/pdf_espelho.py:681,709-715`, `app/folha/pdf_export.py:247-272`, `app/folha/retidos_pdf.py:95-106`, `app/inteligencia/views.py:565,607`.
- **2221 (5–7).** Histórico corta assunto 120, descrição 1.500 e mensagem 1.000 caracteres. Cabeçalhos/margens dos demais precisam de prova individual. Escape ausente nos quatro títulos/recortes. Cruza livro em `app/ponto/views.py:845-849`. `app/relatorios/pdf_chamados.py:119,133,146`, `app/relatorios/pdf_base.py:152-181`, `app/folha/views_retrato.py:469-473`, `app/inteligencia/views.py:597`, `app/relatorios/services.py:332`.
- **Sonda PDF 2220/2221.** `RegistroPDFAuditavel.objects.filter(gerado_em__date__range=(ini,fim)).values('tipo').annotate(emissoes=Count('pk'),pessoas=Count('colaborador_id',distinct=True),dias=Count(TruncDate('gerado_em'),distinct=True))` conta emissões, sujeitos individuais e datas de emissão. O modelo não registra defeitos ou participantes das listas. `app/relatorios/models.py:28-65`.
- **Sonda complementar PDF.** Medir larguras dos nomes/postos/empresas de `CelulaDia.objects.filter(data__range=(ini,fim)).values_list('colaborador_id','data','colaborador__nome','colaborador__posto__nome','colaborador__empresa__razao_social')` conforme cada coluna. Para histórico, `ChamadoColaborador.objects.filter(celula__data__range=(ini,fim)).prefetch_related('followups')`, filtrar os três limites acima. Para retidos, `dias_que_seguram(empresa,mes,ano,hoje=hoje)` e detalhe superior a 220. Para TXT, `ExportacaoDominio.objects.filter(mes=mes,ano=ano)` e `traduzir_conteudo(reg)`; rubrica mensal sem dia. Contagem de dano visual [nao verificado]. `app/escala/models.py:1978-1994`, `app/chamados/models.py:52-68,1899-1909`, `app/folha/fora_da_folha.py:131-188`, `app/folha/pdf_export.py:114-169`.
- **2225 — CDV.** Transferir/vincular posto já releem sob trava; desligamento usa campos explícitos. A porta geral conserva gravação ampla, mas os caminhos citados mitigam a instância velha. 19/12, 92 expostas; 20/12, zero sobrescritas encontradas; código Domínio sem trilha [nao verificado]. Sonda alcance `HistoricoVinculo.objects.filter(colaborador=c,motivo__in=['transferencia','desligamento'],data__range=(ini,fim))`; não mede sobrescrita. Teto zero. `app/colaboradores/views.py:439-445,772-780,1676-1682`, `app/colaboradores/services/desligamento.py:222,250`, `app/colaboradores/services/colaborador.py:156-177`.
- **2234 — Feriado editado.** Ainda erra. Fixture 02/11, escala 08:00–17:00, uma célula editada para trabalho; precedência pode responder feriado apesar de trabalho=True. Correto: trabalho, feriado no pagamento. 19/12, nov 8/13, dez 2/2. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(ini,fim),origem='editada',trabalha=True)`; contar quando `fatos_do_dia(c,cel.data)['faixa']=='feriado'`. Lista ao admin enquanto aguarda aval. **Autoriza corrigir esse leitor?** Corte registrado em `app/docs/PROMPTS.md:2627`, texto integral [nao verificado]. `app/ponto/precedencia.py:429-472`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:54-60,149-165`.
- **2235 (2).** Popover continua sem aviso de posto fechado. Sonda dias de `contexto_calendario` com `feriado_vira_trabalho_oferecido=True` e `vinculo_do_dia_carregado(c.pk,d).posto.opera_em_feriado is False`. [nao medido]. Cabe aviso; corte de 19/11 registrado, íntegra [nao verificado]. `app/templates/ponto/partials/_feriado_vira_trabalho.html:11`, `app/colaboradores/models.py:257`, `app/docs/PROMPTS.md:2628`.
- **2235 (3–4).** Oferta tem leitor comum no POST e na tela, mas registro específico do juiz [nao verificado]. K9–K10c usam ganchos, K4d/e param na permissão. Sonda do alcance da oferta é a anterior, sem filtro do posto; ocorrência histórica de concorrência/entrada inválida [nao medido]. Cruza PIRÂMIDE em `app/core/juizes.py` e livro em `app/ponto/views.py`. **Autoriza registrar a oferta na PIRÂMIDE depois da guarda?** `app/colaboradores/services/calendario.py:988-1034`, `app/ponto/views.py:3741-3779`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:384-409,532-575`, `app/docs/CORTES.md:4702-4709`.

### Fecho

Teto zero para entradas encerradas, listas e funções já existentes. Alteração de motor, gravado exportado, escala/vínculo ou migration sujeita ao aval pedido. `CLAUDE.md:193-196,255-283`.

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 2188 | Borda | JA FAZ | Juiz direcional implantado | `app/ponto/turnos.py:2868` |
| 2191 | 1 | LISTA AO DP | Geometria inválida, alcance abaixo de dez pessoas | `app/escala/models.py:731` |
| 2191 | 2 | LISTA AO DP | Falta rótulo específico de cadastro | `app/escala/models.py:2050` |
| 2191 | 3 | LISTA AO DP | Contador não comprovado | `app/docs/BACKLOG.md:2191` |
| 2191 | 4 | FECHAR | Comparação já dispõe de porta de leitura | `app/ponto/services/fechamento.py:654` |
| 2195 | Par longo | FECHAR | Zero casos medidos | `app/docs/BACKLOG.md:2195` |
| 2198 | Descarte | FECHAR | Ocorrência e dano sem medida | `bin/codex_pergunta.sh:1210` |
| 2200 | 1 | JA FAZ | Dobra exclui suprimido | `app/ponto/motor_calculo_v2.py:788` |
| 2200 | 2 | FECHAR | Absorvida pela rota B | `app/docs/BACKLOG.md:850` |
| 2200 | 3 | FECHAR | Arquivada; residual ao DP | `app/docs/BACKLOG.md:2193` |
| 2203 | Mesa | LISTA AO DP | Estoque pequeno, aviso resolve | `app/docs/BACKLOG.md:2203` |
| 2204 | Raiz | JA FAZ | Editar disponível | `app/templates/escala/_tipos_resultado.html:25` |
| 2206 | Cauda | ESPERA ! | Mudança no motor sob aval | `app/ponto/motor_calculo_v2.py:4061` |
| 2207 | Guarda | FECHAR | Corte substituído | `app/docs/LEIS.md:161` |
| 2208 | Alerta | LISTA AO DP | Déficit cabe em aviso | `app/ponto/tests/test_inventario_escala.py:349` |
| 2209 | Resolver, b, furo4 | JA FAZ | Obra pousada | `app/docs/BACKLOG.md:2209` |
| 2210 | Oferta | ESPERA PALAVRA | Registro sem vez | `app/docs/PROMPTS.md:2896` |
| 2212 | Aberto | ESPERA PALAVRA | Divergência cruza juízes guardados | `app/docs/CORTES.md:4705` |
| 2220 | Cinco PDFs | FATIA DE RETRATO-PDF-CORTA-POR-QUE | Contrato vigente, obra em curso | `app/docs/CORTES.md:2788` |
| 2221 | 1 | ESPERA PALAVRA | Espelho registrado para depois | `app/relatorios/pdf_espelho.py:681` |
| 2221 | 2 | ESPERA PALAVRA | Descrição TXT registrada | `app/folha/pdf_export.py:247` |
| 2221 | 3 | ESPERA PALAVRA | Retidos corta texto | `app/folha/retidos_pdf.py:95` |
| 2221 | 4 | ESPERA PALAVRA | Resumo excede margem | `app/inteligencia/views.py:607` |
| 2221 | 5 | ESPERA PALAVRA | Histórico corta conteúdo | `app/relatorios/pdf_chamados.py:119` |
| 2221 | 6 | ESPERA PALAVRA | Censo individual pendente | `app/docs/CORTES.md:2796` |
| 2221 | 7 | ESPERA PALAVRA | Escape na fila posterior | `app/docs/BACKLOG.md:2221` |
| 2225 | Save integral | FECHAR | Caminhos citados protegidos; zero sobrescritas encontradas | `app/colaboradores/views.py:772` |
| 2234 | 1 | ESPERA PALAVRA | Precedência erra; aval próprio exigido | `app/docs/BACKLOG.md:2234` |
| 2235 | 2 | FECHAR | Aviso sem caso medido | `app/docs/BACKLOG.md:2235` |
| 2235 | 3 | ESPERA PALAVRA | Cruzamento com registro dos juízes | `app/docs/CORTES.md:4705` |
| 2235 | 4 | FECHAR | Lacuna de teste sem dano provado | `app/ponto/tests/test_kaua_feriado_pela_tela.py:563` |

**Nenhuma obra independente abre.** O pedido de construtor fica dispensado nesta entrada pelas travas, medidas e destinos acima. `CLAUDE.md:259-283`.

## 01/01 18:01 · sessao 57a93147ae3f · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | familia 1 | fila 4 | proximo: acerto do descoberto na origem e sonda da família | onde: app/ponto/calculador/lavratura_dia.py:99

### Os oito pontos

1. **Fechou.** 6,999999 ÷ 7 = 0,999999857 s. Sete casas preservam a distinção de 1 s. `pontualidade.py:73; test_v3_ajustes_semanais.py:66–68`.
2. **Fechou parcialmente.** As duas pontas de 0,6 s ficam escritas, mas o descoberto contém um resíduo positivo de computador. O teste arredonda esse resíduo e aceita zero. O aval exige zero no próprio caso de origem. `lavratura_dia.py:95–99; test_v3_lavratura_dia.py:145–147; x_4_aval.txt:4`. [nao verificado]
3. **Fechou.** 0,6 + 0,6 = 1,2 s noturnos. A condição semanal agora produz a causa PR000573. `ajustes_semanais.py:60–62; test_v3_ajustes_semanais.py:63–64`.
4. **Fechou.** Crédito de 0,5 s, trabalho indeterminado, abono zero. `lavratura_dia.py:87; test_v3_lavratura_dia.py:154–155`.
5. **Fechou.** Excedente físico de 1 s mais 2/7 s noturnos. O laço distribui 8/7 + 1/7 = 9/7 s. `ajustes_semanais.py:92–96; test_v3_ajustes_semanais.py:69–74`.
6. **Fechou.** Tolerado de 0,6 s mais resto de 0,6 s. A soma de 1,2 s conserva ambos. `lavratura_dia.py:91–103; test_v3_lavratura_dia.py:152–153`.
7. **Fechou.** Trabalho de 0,6 s fica abaixo do limiar de conflito. Falta integral de 60 min. `lavratura_dia.py:72; test_v3_lavratura_dia.py:156–158`.
8. **Fechou.** Trabalho de 0,6 s resulta em extra zero, conforme a regra aprovada. `lavratura_dia.py:88; test_v3_lavratura_dia.py:159`.

### Caso de origem

- 13/01/2027, grade 08–17, pausa 12–13, batidas 08:00:00.600000, 12:06, 13:06, 16:59:59.400000. Trabalho calculado em Python = 479,97999999999996 min.
- Resíduo = 480 − 479,97999999999996 − 0,01 − 0,01 = **3,8653108491715216e-14 min**. A limpeza conjunta conserva inclusive esse resíduo. `he_diaria.py:16–17; noturno.py:116; lavratura_dia.py:89–99`.
- Furo falso e nenhuma frase de identidade. O teste usa 07/01 e arredonda o descoberto a seis casas em segundos. O mesmo defeito escapa à conferência. `test_v3_lavratura_dia.py:13,145–147; lavratura_dia.py:100–103`. [nao verificado]

### FAMILIA

1. **Trecho de duração física zero.** Semana de 04–10/01/2027, CLT, carga 2.520 min, janela desativada. Segunda a quarta, grade 08–17:24, pausa 12–13, batidas exatamente na grade. Quinta e sexta, grade 12:36–22, pausa 16–17.
   - Quinta, HE recusada. Batidas 12:35:59.000001, 16:06, 17:06, 22:00:00.000001.
   - Sexta, HE autorizada. Batidas 12:36:01, 16:06, 17:06, 22:00:01.
   - Pela conta, excedente de aproximadamente 1,142857286 s. Depois do primeiro trecho sobram 0,000000143 s. O motor escreve outro trecho com início e fim às 22:00:00 e minutos positivos. A regra exige conservar o total sem produzir trecho físico vazio. `noturno.py:77; ajustes_semanais.py:87–96`.
   - Ocorrência em batida gravada nas três competências [nao verificado].

### Demais conferências

- **Partes do dia.** A perda absoluta conjunta impede apagar um segundo inteiro nessa limpeza. Pode conservar poeira numérica, como demonstrado na origem. O comando imprime o dicionário bruto. Leitura pela tela ou pela 11a [nao verificado]. `lavratura_dia.py:95–99; diff_calculador.py:104`.
- **Laço.** Termina porque percorre uma lista finita. Com parcelas válidas e fator positivo, não consome minutos negativos nem ultrapassa aritmeticamente a falta restante. Pode produzir o trecho vazio demonstrado acima. `ajustes_semanais.py:23–30,91–96`.
- **Sete casas.** Conferi em Python ±0,999999 s e ±1 s sobre 12.480 min. Comparações resultam em 0, 0, +1 e −1. A distinção de 6,999999/7 e 7/7 também funciona. `pontualidade.py:73; test_v3_lavratura_dia.py:130–131`.
- **Dia e semana comuns.** Comparei todas as trocas do x_2. Sem parcelas ou diferenças inferiores a um segundo, não encontrei alteração numérica. Conferência integral em execução [nao verificado]. `lavratura_dia.py:72–103; ajustes_semanais.py:60,87–96`.
- **Testes.** Causa completa do domingo restaurada. Nenhuma outra conferência anterior foi retirada ou afrouxada nesta volta. `test_v3_ajustes_semanais.py:168; x_2_so_a_volta.patch`. [nao verificado]
- **Defeitos.** Os 22 mutantes falharam e a cura passou 273 testes, com 13 falhas esperadas. Os mutantes y1–y12 têm testemunhas compatíveis. `x_5_placar.txt:1–23`. [nao verificado]
- **Ressalva do placar.** x3, relativo ao laço semanal, registra falha exclusivamente no teste diário. Motivo exato dessa falha e dos demais mutantes [nao verificado]. `x_5_placar.txt:8`. [nao verificado]
- **Teto e Proibido.** Conferidos 14/15 de produto e 33/35 de teste. Os cinco hashes dos arquivos correspondem aos destinos do patch. Sem alteração proibida identificada no x_2. `x_7_construtor.md:9–15; x_4_aval.txt:15`. Hash do commit e igualdade do dinheiro [nao verificado]. [nao verificado]

**Fila restante (4).** Causa de 4h excedidas, gabarito do feriado, pendência indeterminada na 11a e linhas longas. `test_v3_lavratura_dia.py:34,93,162–166; lavratura_dia.py:88`. O carimbo foi resolvido e os pontos de noturno e HE diária seguem as decisões já tomadas.

## 01/01 17:59 · sessao d87be08f490b · - · - · origem=Ronald (tmux)

- **2203 — LISTA AO DP.** Aviso decidido em 19/12, 5 pessoas/5 dias em dezembro. Validar já diferencia recusa e reaproveitamento. Corrigir ainda tem mensagem fixa após sucesso. `app/docs/BACKLOG.md:2203`, `app/chamados/services/validacao.py:929-968`, `app/chamados/services/acoes_disputa.py:541-546`.
- **2207 — FECHAR.** Corte superado, só setembro permanece protegido. `app/docs/LEIS.md:161`, `app/ponto/services/fechamento.py:39-55`.
- **2209 — JA FAZ.** Pousada em 03/12, com motivo obrigatório, encerramento pela porta, trilha e histórico no app. `app/docs/BACKLOG.md:2209`, `app/ponto/services/veredito_celula.py:215-244`, `:534-565`, `app/chamados/services/pergunta_no_app.py:95-116`.
- **2210 — ESPERA PALAVRA.** Oferta e porta continuam separadas, mas dano efetivo [nao medido]. Registro sem vez. `app/docs/BACKLOG.md:2210`, `app/docs/PROMPTS.md:2896`, `app/ponto/views.py:3615-3685`.
- **2212 — ESPERA PALAVRA.** Divergência medida em 17/12 continua sustentada por duas fontes. Alteração toca caminho registrado na PIRAMIDE, agora guardada. `app/docs/BACKLOG.md:2212`, `app/colaboradores/services/calendario.py:824-867`, `app/core/juizes.py:2247-2255`, `app/docs/CORTES.md:1007`, `:4693-4715`, `:5092`.

Consultas, exemplos, referências e análise dos cortes foram enviados ao agente principal. Nenhuma consulta a produção foi executada.

## 01/01 17:59 · sessao 8addaf5a8e9a · - · - · origem=Ronald (tmux)

- 2188 — JA FAZ. A regra direcional está implementada e registrada em `app/ponto/turnos.py:2868-2896`, `app/core/juizes.py:281` e `app/escala/utils.py:1359-1379`.
- 2191 — LISTA AO DP. A validação do cadastro cobre o padrão, mas não toda a geometria dos horários por dia (`app/escala/models.py:684-762`). O veredito específico não consta em `app/escala/models.py:2050-2057`. A medida fornecida tem uma pessoa por competência.
- 2195 — FECHAR. Zero casos medidos em outubro a dezembro (`app/docs/BACKLOG.md:2195`).
- 2206 — ESPERA !. A classe intermitente desativa expressamente a inclusão da cauda no trabalhado (`app/ponto/motor_calculo_v2.py:4061-4076`).
- 2208 — LISTA AO DP. O alerta geral continua com teste pulado (`app/ponto/tests/test_inventario_escala.py:349-379`). A sonda de turnos sucessivos permite apurar a incidência sem escrita.

Consultas, exemplos, referências e cruzamentos enviados ao agente principal.

## 01/01 17:58 · sessao 5cc010a8f144 · - · - · origem=Ronald (tmux)

2204 — JA FAZ. O lápis da raiz editável existe e copiar retorna à lista corretamente. Fechada em 23/11, com smoke em 24/11. `app/docs/BACKLOG.md:2204`, `app/templates/escala/_tipos_resultado.html:25`, `app/escala/views.py:562-579`.

2220 — FATIA DE RETRATO-PDF-CORTA-POR-QUE. A correção continua ausente na cópia. Teto autorizado de dois ciclos e um pouso, impacto declarado de zero minutos. Cruza o livro dos toques em `app/ponto/views.py:859-866`. `app/docs/CORTES.md:2788-2802`.

2221 — ESPERA PALAVRA para os sete itens. O corte manda registrá-los e aguardar a obra anterior. Pergunta: autoriza nova fatia desses PDFs depois de RETRATO-PDF-CORTA-POR-QUE no ar? `app/docs/BACKLOG.md:2221`, `app/docs/CORTES.md:2796`.

As provas detalhadas, consultas de leitura e referências de cada subitem foram encaminhadas ao agente principal.

## 01/01 17:57 · sessao 57585d9a7ba5 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 4 | fila 9 | proximo: acerto dentro do mesmo teto | onde: app/ponto/livro_marcacao.py:46

**Bloqueios por leitura do código**

- **B1 — Confirmação do pedido errado.** Pedido A às 18:50, pedido B às 18:56, confirmação de A às 18:57. A marca de B cobre indevidamente o pedido vencido de A. Se B nunca for confirmado, falta uma linha. `app/ponto/views.py:340-355`, `app/ponto/livro_marcacao.py:46-51`.
- Produtor: formulário de entrada mantido aberto em outra aba e botão “Sim, registrar entrada”, que não envia identificador do pedido. `app/templates/ponto/triagem/apto.html:86-103`, `app/templates/ponto/triagem/turno_confirmar.html:8-17`.
- **B2 — Consumo concorrente.** Duas confirmações em segundos diferentes podem ler a mesma sessão antes de a primeira gravação terminar. Ambas gastam a marca e retornam sem INSERT. O `atomic` começa depois da leitura. `app/ponto/livro_marcacao.py:46-51`.
- Produtor: duas abas do formulário de confirmação. Sessão em banco e servidor com atendimento concorrente. O teste dispara a segunda confirmação somente depois da gravação antecipada. `app/config/settings/base.py:144`, `app/gunicorn.conf.py:18-20`, `app/ponto/tests/test_livro_da_marcacao.py:213-217`.
- **B3 — Relógio recuando parcialmente.** Se passarem seis minutos reais e o relógio recuar dois, a diferença calculada será quatro minutos. A confirmação vencida fica sem linha. Produtor: o mesmo formulário de confirmação. Ocorrência do recuo [nao verificado]. `app/ponto/livro_marcacao.py:46-48`, `app/templates/ponto/triagem/turno_confirmar.html:8-17`.
- **B4 — Hora gravada após falha da sessão.** Se a gravação antecipada gastar um segundo e falhar, o INSERT seguinte mede somente sua própria demora. A batida nova incorpora aquele segundo, contrariando o item 3b. Produtor: botão de confirmação do navegador. `app/ponto/livro_marcacao.py:49-52,25-41`, `app/ponto/services/triagem_batida.py:645,721-729`.
- Reprodução executada dos quatro contraexemplos [nao verificado].

**O que fechou**

- Pedido sem pergunta não deixa marca. Saída ganha linha. Pedido vencido, falha do INSERT e confirmação após consumo normal também ganham linha. Recuo que produz idade negativa ganha linha. `app/ponto/views.py:340-355`, `app/ponto/livro_marcacao.py:25-52`, `app/ponto/tests/test_livro_da_marcacao.py:176-224`.
- Falha isolada da gravação antecipada da sessão preserva batida e linha no teste. O `atomic` isola a falha antes de `engolir` capturá-la. `app/ponto/tests/test_livro_da_marcacao.py:219-222`, `app/core/observ.py:85-91`.
- Foto e localização permanecem disponíveis para a recuperação normal. A gravação antecipada salva a sessão inteira, inclusive a pendência ainda existente. `app/ponto/livro_marcacao.py:46-51`, `app/ponto/services/triagem_batida.py:509-529`.
- A prova parada compara status, corpo e todos os campos de `Batida` nas três portas. A prova andando compara tipo e timestamp. O relógio avança dentro de `hora_lida` e de `SessionStore.save`. `app/ponto/tests/test_livro_da_marcacao.py:226-254`.
- O caso de origem derruba a implementação anterior pela segunda confirmação suprimida. RED específico contra o commit anterior [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:199-224`, `x_2_so_a_volta.patch` (anexo).
- Nenhuma referência restante a `confirmacao_ate` encontrada. Os chamadores das APIs recebem a duração pelo índice zero. O navegador desempacota a tupla e os dublês acompanham o contrato. `app/ponto/livro_marcacao.py:55-61`, `app/ponto/views.py:274`, `app/ponto/tests/test_livro_da_marcacao.py:75,228,311`.
- Placar fornecido: 718 testes, um pulado, 37 defeitos plantados apanhados, todos com `certo=sim`. Motivos individuais além dos testes nominados [nao verificado]. `x_5_placar.txt:1-43`. [nao verificado]
- UPDATE, DELETE e TRUNCATE cobertos. Os defeitos de sessão, vencimento, resposta e hora atingiram os testes pertinentes. `app/ponto/tests/test_livro_da_marcacao.py:199-254,277-305`, `x_5_placar.txt:10-11,20,25-36`.
- Teto pelas adições da peça inteira: **209/240 produto, 370/370 teste**, incluindo migration. Numstat Git contra o pai [nao verificado]. Nenhum arquivo de tela, motor, folha ou dependências aparece na peça. `x_7_construtor.md:25-33`, `x_1_peca.patch` (anexo). [nao verificado]

**Fila**

1. Origem usa 10:00 como base. As horas 18:50/18:51/18:53 aparecem somente no comentário. Perdeu-se a antiga conferência explícita das chegadas e do identificador no limite. `app/ponto/tests/test_livro_da_marcacao.py:26,199-224`.
2. A prova remove qualquer sequência alfanumérica de 64 caracteres do HTML. Cabeçalhos não são comparados. O placar permaneceu verde. `app/ponto/tests/test_livro_da_marcacao.py:241-254`.
3. Custo da gravação antecipada precisa de medida nova. O teste das três consultas não passa pela confirmação do navegador. `app/ponto/tests/test_livro_da_marcacao.py:307-319`, `x_4_aval.txt:9`.
4. Sessão expirada ou substituída perde a cobertura quando a confirmação alcança a visão. Recusa anterior por login ou CSRF e sessão compartilhada entre aparelhos em produção [nao verificado]. `app/core/views.py:63,90,1214-1241`, `app/ponto/views.py:264-274`.
5. `ignore_conflicts` pode devolver marca sem INSERT novo. Os formulários atuais não enviam hora do aparelho. Outro produtor dessa combinação [nao verificado]. `app/ponto/livro_marcacao.py:32-40`, `app/templates/ponto/triagem/apto.html:86-91`.
6. Transação externa e falha persistente da sessão podem comprometer a persistência ou a resposta; ocorrência nas portas reais [nao verificado]. `app/ponto/livro_marcacao.py:38-51`.
7. Reversão da migration e transição entre processos antigos e novos exigem conferência de subida. `app/ponto/migrations/0084_livro_da_marcacao.py:14-55`, `bin/deploy.sh:295-338`.
8. As contagens podem associar várias batidas ao mesmo toque. `app/ponto/livro_marcacao.py:77-88`.
9. Texto arbitrário no campo da hora pode conter dado pessoal. Presença em produção [nao verificado]. `app/ponto/livro_marcacao.py:32-36`.



## 01/01 17:56 · sessao 9c1133882f69 · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão conferir RED, mutantes e suíte | onde: app/ponto/calculador/pontualidade.py:73

## Entrega

Patch `x_1_troca.patch` aplicado literalmente, com os cinco hashes de destino conferidos. Sintaxe válida e `git diff --check` limpo. Nenhuma divergência de implementação em relação ao aval fornecido. [nao verificado]

| Arquivo | Linhas que entram |
|---|---:|
| `ajustes_semanais.py:60` | 3 |
| `lavratura_dia.py:72` | 10 |
| `pontualidade.py:73` | 1 |
| `test_v3_ajustes_semanais.py:63` | 13 |
| `test_v3_lavratura_dia.py:131` | 20 |

**Total medido: 14/15 de produto e 33/35 de teste.** Maior linha adicionada com 199 bytes. [nao verificado]

## Decisões

- **D-1.** `sobra` conserva o valor original e compara com sete casas. `pontualidade.py:73`.
- **D-2.** As seis parcelas são julgadas pela perda absoluta acumulada. `lavratura_dia.py:95–98`.
- **D-3.** Soma semanal das noites, limpeza única da falta e preservação do restante no rateio. `ajustes_semanais.py:60,88,92`.
- **D-4.** Abono, conflito, extra, identidade, furo e causa consultam `sobra`. `lavratura_dia.py:72,87–88,100–103`.
- **D-5.** Carimbo completo do turno aberto. `test_v3_ajustes_semanais.py:168`.
- **D-6.** Os valores originais são preservados quando a soma exige. `pontualidade.py:73`, `lavratura_dia.py:98`.

## Oito pontos da triagem e mutantes

| Ponto | Cura | RED e mutante proposto |
|---|---|---|
| 1. Precisão noturna | `pontualidade.py:73` | Restaurar seis casas. `test_v3_ajustes_semanais.py:66–68`. |
| 2. Duas pontas de 0,6 s | `lavratura_dia.py:98` | Limpar individualmente. `test_v3_lavratura_dia.py:146–147`. |
| 3. Duas noites de 0,6 s | `ajustes_semanais.py:60` | Restaurar `any(sobra(...))`. `test_v3_ajustes_semanais.py:63–64`. |
| 4. Crédito de 0,5 s | `lavratura_dia.py:87` | Restaurar `credito == 0`. `test_v3_lavratura_dia.py:154–155`. |
| 5. Rateio semanal | `ajustes_semanais.py:92` | Restaurar o mínimo de um segundo no laço. `test_v3_ajustes_semanais.py:69–74`. |
| 6. Tolerado e resto | `lavratura_dia.py:95–103` | Limpar ambas as parcelas individualmente. `test_v3_lavratura_dia.py:152–153`. |
| 7. Conflito de falta | `lavratura_dia.py:72` | Restaurar `trabalho != 0`. `test_v3_lavratura_dia.py:157–158`. |
| 8. Extra indeterminada | `lavratura_dia.py:88` | Restaurar `trabalho == 0`. `test_v3_lavratura_dia.py:159`. |

Mutantes complementares previstos pela leitura:

- Retirar a limpeza inicial da falta semanal. `ajustes_semanais.py:88`, `test_v3_ajustes_semanais.py:62`.
- Preservar sempre as parcelas ou permitir cancelamento entre sinais. `lavratura_dia.py:98`, `test_v3_lavratura_dia.py:149–151`.
- Restaurar as comparações literais de identidade, furo e tolerado. `lavratura_dia.py:100–103`, `test_v3_lavratura_dia.py:151–153`.
- Omitir a causa do julgamento semanal. `ajustes_semanais.py:75–76`, `test_v3_ajustes_semanais.py:168`.

**Ressalva de conferência:** o teste reproduz as batidas e a resposta do caso de origem usando a data de 07/01/2027 da fixture. O aval cita 13/01/2027. Mantive o anexo literal. `test_v3_lavratura_dia.py:13,146–147`. [nao verificado]

LEI-AKITA: origem=app/ponto/calculador/pontualidade.py:73, testemunha=marcações julgadas e carga do cadastro, RED=app/ponto/tests/test_v3_lavratura_dia.py:141, quem-mais-le=diff_calculador.py:98–113, juizes novos=0, padrao=Single Source of Truth.

Diff entregue na cópia, sem commit. RED executado, mutantes mortos, suíte e prova do dinheiro **[nao verificado]**, conforme divisão de trabalho solicitada. [nao verificado]

## 01/01 17:56 · sessao f0338bc78d6b · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: suíte do comboio | onde: app/chamados/tests/test_chamado_no_modelo.py:88

1. **Quadro a quadro**, comparando com o anexo x_1:
- Cabeçalho, identificação, situação, urgência, datas, Voltar, troca de plantão e Meu Atendimento preservados. `app/templates/chamados/detalhe_local.html:11-68`
- Descrição, atualizações, autores, horários e PDF preservados. `app/templates/chamados/detalhe_local.html:73-114`
- Escala, agenda, horários e folgas continuam disponíveis ao titular nas condições anteriores. `app/templates/chamados/detalhe_local.html:117-182`
- Ausência, comprovante, endereço de validação, exceção, GPS e advertências preservados. `app/templates/chamados/detalhe_local.html:185-253`
- Disputa, perguntas, reabertura, espelho e resposta preservados, com os ajustes autorizados. `app/templates/chamados/detalhe_local.html:256-394`

2. **Formulários.** Mesmos destinos, ações, campos e confirmações. Para gestor de outra área, os dois controles impedidos viraram avisos, sem formulário. `app/templates/chamados/detalhe_local.html:218-229,274-291`

3. **Competência correta.** Usa a data local, empresa do colaborador e mês/ano do fim da janela. A única consulta adicional identificada busca o corte da empresa. `app/chamados/services/acoes_chamado.py:565-576`, `app/ponto/janelas.py:36-75`
- A escolha manual continua chegando ao gerador do PDF. `app/relatorios/views.py:1048-1064`

4. **Disputa.** A frase nova é verdadeira. O cálculo inclui a pessoa e o fechamento pode ser gravado. Furos do espelho ainda podem reter a exportação. `app/ponto/services/fechamento.py:820-823`, `app/ponto/models.py:497-508`

5. **Cores.** Recusas de escala, agenda, GPS e autorização com advertência ficam vermelhas, inclusive no hover. Demais envios azuis. `app/templates/chamados/detalhe_local.html:135,176,245-247`, `app/static/css/hasner-ponto.css:378-410`

6. **Fila 1.** O navegador conferiu larguras, campos, rolagem e ações nas três resoluções. Texto excepcionalmente comprido, cor efetivamente renderizada no hover e toque nativo [nao verificado]. `app/chamados/tests/test_chamado_no_modelo.py:91-137`

7. **Aplicativo.** Meu Atendimento pode encaminhar ao detalhe pelos arquivados. A API entrega situação e rótulo em JSON. Leitura da classe HTML pelo aplicativo nativo [nao verificado]. `app/templates/chamados/partials/_meus_arquivados.html:11-12`, `app/api/views.py:1142-1155`
- **Fila 2.** A prova força a casca do aplicativo no teste. O detalhe continua herdando `base.html`, como antes. `app/chamados/tests/test_chamado_no_modelo.py:88-107`, `app/templates/chamados/detalhe_local.html:1`

8. **CSS.** Todas as regras acrescentadas estão restritas a `#chamado-aberto`. `app/static/css/hasner-ponto.css:406-432`

9. **Teto.** Pelo anexo x_1, 176 linhas brutas de produto, até 174 descontando os dois condicionais deslocados. Teste 139/140. `app/templates/chamados/detalhe_local.html:218,275`, `app/chamados/tests/test_chamado_no_modelo.py:138`, `app/api/tests/test_rotulo_da_espera_no_app.py:85`

**Prova fornecida:** cura verde e 14 defeitos plantados detectados. `x_5_placar.txt:1-15` [nao verificado]

A cópia não contém histórico Git. Comparação realizada pelo patch fornecido. Fotos de antes e depois [nao verificado].

## 01/01 17:55 · sessao 391de602decf · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: suíte do comboio | onde: app/core/tests/test_configuracoes_no_modelo.py:24

1. Os 21 itens preservam ordem, endereços e condições de acesso, conforme o patch fornecido. app/templates/core/config/hub.html:13-70.
2. Nenhum texto ou link desapareceu. Os quatro emojis ganharam ícones equivalentes. app/templates/core/config/hub.html:11-65.
3. Capítulo 11 e índice removidos. Os demais mantêm seus números e endereços. A busca na cópia não encontrou referências restantes a `#s11`. app/templates/core/manual.html:56-59,305.
4. O placar confirma a grade nas três resoluções, nas duas cascas, com mouse e teclado. Corte de texto e igualdade das alturas sem ajuste de espaçamento [nao verificado]. app/core/tests/test_configuracoes_no_modelo.py:22-45.
5. As três regras novas estão restritas ao identificador exclusivo da capa. app/static/css/hasner-ponto.css:442-444.
6. Teto respeitado. Entram 18 linhas de produto e 50 de teste, pelo patch fornecido. app/templates/core/config/hub.html:5, app/static/css/hasner-ponto.css:442, app/core/tests/test_configuracoes_no_modelo.py:1-49, app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160.

Fila, sem bloqueio

- A prova de altura comprime as letras em 1px e não confere todos os possíveis encobrimentos. app/core/tests/test_configuracoes_no_modelo.py:22-26.
- O perfil de TI é simulado por injeção de contexto. app/core/tests/test_configuracoes_no_modelo.py:38.
- A casca do aplicativo é forçada pelo teste. Essa limitação já existia na herança do template. app/core/tests/test_configuracoes_no_modelo.py:40-43, app/templates/core/config/hub.html:1.

Placar fornecido verde, com os oito defeitos plantados detectados. Conferência independente do placar, fotos e comparação via Git [nao verificado]. [nao verificado]

## 01/01 17:54 · sessao 488e8f317659 · ENTRADA-LOTE49-0101 · leitura · origem=Code

RESUMO: achado | proximo: VIGIA-RETESTE-SEGURO, contrato de uma volta | onde: app/core/esteira_vigia.py:750

O anexo foi conferido contra `app/docs/BACKLOG.md:2133-2181`. O arquivo avulso `x_1_linhas.md` e a confirmação do hash pelo Git estão [nao verificado].
**Regra de decisão.** Menos de dez pessoas e sem dinheiro exportado errado significa lista ou aviso. Juiz em obra significa fatia. Teto zero para entradas encerradas. CLAUDE.md:260-283. Motor, escala, vínculo e gravado exportado exigem !, CLAUDE.md:193-195.
**Sondas comuns.** Para cada `(m,a)` em `[(12,2026),(1,2027)]` e empresa `emp`, usar `i,f=janela_fechamento(m,a,emp)`. Contar `N(S)=(len({c for c,d in S}),len(set(S)))` sobre pares pessoa/dia. `ponto/janelas.py:66-69`. Resultados em produção [nao medido].
`C=CelulaDia.objects.filter(colaborador__empresa=emp,data__range=(i,f))`. `G=DiaPago.objects.filter(colaborador__empresa=emp,mes=m,ano=a,tipo='dia',versao='motor')`. Campos conferidos em `escala/models.py:1978-2077`, `ponto/models.py:319-355`.
Para sondas do motor, iterar `c` em `universo_da_competencia(m,a,emp.pk)`, obter `A=autoridade_do_periodo(c,i,f,competencia=(m,a))`, `R=A.resultado`, `ps=R.periodos+R.periodos_ft`. Usar `d(p)=R.dia_da_jornada.get(id(p))`. Executar futuramente com conexão somente leitura. `ponto/services/fechamento.py:511`, `ponto/services/espelho.py:1057-1288`.

- **2133.** Vivo em três leitores. Tipo desconhecido em dia previsto de 480 min pode suprimir falta, ficar sem efeito ou aparecer ABONADO. A precedência já recusa tipo sem faixa. Correto, encaminhar ao DP para classificação. 05/11, seis registros, três aprovados, zero em aberta. Sonda `Ausencia.objects.filter(data__lte=f).filter(Q(data__gte=i)|Q(data_fim__gte=i)).exclude(tipo__in=codigos_validos())`, expandir cobertura por dia/status e contar. `ponto/services/fechamento.py:929-954`, `efeito_ausencia.py:52-63`, `dia_decidido.py:521-534`, `ponto/precedencia.py:96-109`, `ponto/models.py:759-819`, `BACKLOG.md:2133`.
- **2142.** Duplicação permanece. Exemplo sintético 01/12, 10:00:01 e 10:15:59, distância 15min58s: grade fora da rajada, cluster aceita 15 min pelo HH:MM. 20/12, zero divergência em 72 pares comparáveis. Sonda em `C`, com lâmpada apagada e órfãs com instante, comparar `bool(_em_rajada(xs,lambda x:x))` com `bool(_leitura_da_celula(cel))`, `xs` são instantes ordenados em minutos. Excluir retorno `None`. `escala/orfa_classe.py:16-24,84-93`, `ponto/services/cluster_espurio.py:16-38`, LEIS.md:148.
- **2146.** Absorvida por 858b5d7a. Atestado de 720 min já sai inteiro pela porta `cobre_parte_do_dia`, que exige `0<minutos<480`. 30 linhas da comp11, dry de 28 mudanças e duas puladas. Apply e segunda rodada [nao verificado]. Sonda `cobertura_ausencia_periodo(c,i,f,para='folha').items()`, contar divergência `bool(a.minutos)!=cobre_parte_do_dia(a)` nos tipos pagos e falta de um dia com `a.minutos!=minutos_previstos_do_dia(c,d)`. `ponto/turnos.py:2807-2824,3001-3039`, `escala/utils.py:2428`, `BACKLOG.md:2146-2148`.
- **2151(1).** Quadro por classe já existe, 477 dias na comp11, medido 17/12. Sonda `N((cel.colaborador_id,cel.data) for cel in C for r in sobras_da_ata(cel.ata or {}))`, estratificar `r['razao']`. Horários individuais [nao verificado]. `escala/services/leitor_celula.py:254-274`, `ponto/services/cartorio.py:818-839`, LEIS.md:124.
- **2151(2).** 175 dias sem trabalho na comp11. A porta Decidir HE já existe. Sonda `N((cel.colaborador_id,cel.data) for cel in C if dia_sem_trabalho(cel) and sobras_da_ata(cel.ata or {}))`. `chamados/juizes.py:529-546`, `templates/ponto/espelho.html:204`, `ponto/portas/he.py:187`.
- **2151(3).** Uma marca com tipo oposto pode ocupar posição legítima. A grade preserva papel e tipo real. A sonda de candidatos é `C` com lâmpada E, `tipo_real=='S'` e `estado_da_lampada(l) is True`. Erro de número [nao medido]. Eventual cura do pareamento pertence ao O280. `escala/utils.py:315-329,648-699`, LEIS.md:158.
- **2151(4).** Tela já pousada. Mostra ação para decidir HE e tratar sobra. Sonda do item 1 por razão. Sem defeito adicional demonstrado. Se alterar a view, cruza o livro em `ponto/views.py`. `templates/ponto/espelho.html:204-210`, BACKLOG.md:2533.
- **2152.** Rótulo ainda usa somente data de demissão. Exemplo sintético, 20/12, demissão futura: uma pessoa ativa aparece desligada. Sonda `u=dias_que_seguram(emp,m,a,hoje=timezone.localdate())`, contar `(cid,d['data'])` para `cid,(_,dias)` em `u['dias'].items()` quando `bool(u['colabs'][cid].data_demissao)!=esta_desligado(u['colabs'][cid])`. O teste citado ainda compara resposta com a função. Sem número errado medido, triagem 17/12. `folha/views.py:706-779`, `colaboradores/services/desligamento.py:29-49`, `api/tests/test_falta_na_resposta.py:48-52`.
- **2157, marca e borda.** A marca única pousou em 22/11, duas cascas verdes. Ramo2 passou a respeitar o dia do turno, com guarda de cobertura e vínculo. Caso do corte 20/11: 240+300=540 min pertencem ao feriado, inclusive 06–11 de 21/11. Sonda nos pares de `turnos_do_colab(c,i,f)`, folga entre pares inferior a seis horas e feriado no vínculo do dia, comparar `G` nos dois dias. A1-A5/R1-R8 individualmente [nao verificado]. `colaboradores/services/feriado_do_posto.py:182-225,307-373`, `ponto/motor_calculo_v2.py:2833-2860`, CORTES.md:1015.
- **2157, P4.** Ainda espera mapa de travas e contrato. Sonda por dia, `vinculos_divergentes_da_marca_do_posto(hoje=d)['pks']`, cruzar com `vinculos_que_seguem_a_marca(hoje=d)` e `eh_feriado_do_posto(ec.posto,d)`, contar `(ec.colaborador_id,d)`. Cadastro atual, história [nao verificado]. Exige ! de vínculo. Corte 20/12, sem prazo fixo, só libera depois de leitura e contrato. Ronald autoriza construir P4 após o mapa e o contrato? `colaboradores/services/feriado_do_posto.py:211-240`, CORTES.md:1192.
- **2158.** Arquivada sem prova em 18/12. Quatro dias, três pessoas, 28/11. Sonda `C.filter(origem='gerada',trabalha=False)`, consultar vínculo histórico, feriado do posto e turno fechado desse dia pela função `turnos_do_colab`. Horas e erro residual [nao verificado]. Cadastro vai ao admin, rubrica ao DP. Proibido editar célula/escala por código. Reabre somente com caso real. BACKLOG.md:2158, CORTES.md:1094.
- **2165, porta e C20.** Feita em 18/12. A porta confere todos os donos antes da gravação, entrega colaborador relido ao juiz, estampa apenas para cache. Censo 23/11, 43 portas e 654 funções. Sonda de alcance `DecisaoPergunta.objects.filter(pergunta__colaborador__empresa=emp,pergunta__data_evento__range=(i,f)).values_list('pergunta__colaborador_id','pergunta__data_evento')`. Trava histórica não persistida, violação [nao medido]. `chamados/models.py:2341-2343,5330-5369`, `chamados/juizes.py:1183-1197,1260-1269`, CORTES.md:1004.
- **2166.** Ainda pode errar. Exemplo sintético 20/12, 10h, reaparece uma resposta sem veredito sob trava. X aborta o lote, Y recusa aquela disputa e continua a pauta. Sonda de alcance `r=medir(emp.pk,m,a)` e `PerguntaDisputa.objects.filter(disputa_id__in=r['disputas'],data_evento__range=(i,f)).values_list('colaborador_id','data_evento')`. Corrida ocorrida [nao medido]. `chamados/models.py:2290-2304,2350-2356`, `chamados/services/competencia_trancada.py:66-108,221-237`, LEIS.md:124.
- **2168(2).** Rotina normal relê sob trava. Chamadores especiais permanecem. `N(C.exclude(protestos=[]).filter(julgada_em__isnull=False).values_list('colaborador_id','data'))` mede alcance, corrida [nao medido]. `ponto/services/cartorio.py:1063-1102,1233-1241`.
- **2168(3).** O `write` no finally ainda pode mascarar exceção original. Exemplo sintético, um ValueError seguido de OSError, sai OSError. Correto preservar a falha original. Ocorrência e pessoa/dia [nao medido], sonda mínima de exceção simulada em sombra. `ponto/services/cartorio.py:2538-2540`.
- **2168(4).** Dry conta protestos gravados conforme decisão B. Dia 22, E08:00, teste distingue dry zero de apply com protesto. Sonda de alcance do item 2. `ponto/tests/test_a_tela_v18_protestos_gravado.py:205-227`.
- **2168(5).** O222 tem contador próprio, duas releituras do dia 22 contam um protesto. Histórico 17/10, 31/9.008 dias, 14 pessoas. Sonda histórica de releitura [nao verificado], contador `relidas_pos_emissao` em sombra. `ponto/services/cartorio.py:1192-1232`, `ponto/tests/test_a_tela_v18_protestos_gravado.py:285-296`.
- **2168(6).** Dedupe e ordem K6 já têm casos de teste. Sonda do item 2, duplicidade ou dinheiro errado [nao medido]. `ponto/tests/test_a_tela_v18_protestos_gravado.py:331-369`.
- **2168(7).** Identidade dos dois mutantes HAND­BACK e respectivos casos [nao verificado]. Sem consulta de afetados definível sem essa descrição. BACKLOG.md:2168.
- **2170.** Pousada. Caso de teste col113, turno 30/10, marcas 31/10 03:00–07:02, antigo zero, atual 242 min. 25 pares, 18 pessoas, 4.370 min em 24/11. Sonda do motor, contar pares cuja entrada civil difere de `d(p)`, conferir janela e rubrica. `ponto/motor_calculo_v2.py:1050-1065,1801-1821`, `ponto/tests/test_noturno_v4_janela_dia_do_turno.py:59-76`, LEIS.md:119.
- **2172.** A véspera ainda tem guarda própria. Contraprova col1010, 05/11, 01:04–05:59 e 17:58–06:26, erro atual de minutos [nao verificado]. 23 pares comp11 e dez comp10. Sonda `J=turnos_do_colab(c,i,f)`, mapa dos pares fechados `(entrada.timestamp,saida.timestamp)→data_turno`, comparar com `d(p)`, separar marcas retratadas. Fatia 2 O280, duas voltas. Motor v2 suspenso até troca. `ponto/turnos.py:1256-1304`, `ponto/motor_calculo_v2.py:2835-2863`, CORTES.md:3746-3755,3929-3943.
- **2174.** Segue texto genérico. Exemplo sintético 24/11, E09:00, previsto 10:00, diferença 60 min. Correto mostrar a fotografia desses fatos no nascimento. Sonda `PerguntaDisputa.objects.filter(colaborador__empresa=emp,data_evento__range=(i,f),motivo='batida_fora_escala_grave',celula__regenerada_em__isnull=False).values_list('colaborador_id','data_evento')`, candidatos apenas. Corte 25/11, só registrar, depois da A-TELA e cadeia do 20, prazo [nao verificado]. Ronald autoriza agora a foto do nascimento pelo juiz único? `chamados/catalogo/perguntas.py:81-86`, `chamados/models.py:3066-3070`, PROMPTS.md:2942. Literal no CORTES [nao verificado].
- **2177(3).** Riscado já lê o recorte efetivo do motor. Sonda `recortes_da_janela_por_dia(R)` contra pontas da grade, divergência atual [nao medido]. Arquivo comum O280 `ponto/calculador/nucleo.py`, leitor `ponto/janela_he.py:203-310`.
- **2177(4), janela e dobra.** Entrada assimétrica curada no 12x36/comercial, Partido conserva saldo. Dobra usa dia da jornada, mas existe fallback sem juiz. 19/12, comp12, 42 dias/35 pessoas sem juiz, nove dias discordantes, zero dobras divergentes. Sonda `M={timezone.localtime(b.timestamp):t.data_turno for t in J if t.entrada for b in t.batidas if b.tipo=='E'}`, contar `p.entrada not in M` e `M.get(p.entrada,p.entrada.date())!=d(p)`. O280 fatias 2/3, duas voltas. `ponto/motor_calculo_v2.py:998-1009,2039-2066,3376,3743`, CORTES.md:3929-3943.
- **2177, F4.** Declaração ainda fala em data local da entrada. Sonda de saldo pela divergência do item 4, efeito próprio [nao medido]. Arquivo comum `app/core/juizes.py:373-379`, PIRAMIDE-DOS-JUIZES.
- **2177, lavra.** Fechamento registra exceção e pode propagá-la. DiaPago e exportação recusam mapa ausente. Sonda `N((c.pk,p.entrada.date()) for p in ps if id(p) not in R.dia_da_jornada)`, ocorrência de exceção [nao medido]. `ponto/services/fechamento.py:1250,1284,1587-1597`, `ponto/services/dia_pago.py:113-119`, `folha/porta_export.py:106-112`.
- **2177, L-084.** Zero recortes em 46 dias na comp12, 19/12. Sonda `d(p)` em `R.dias_cadastro_x_realidade` de causa `l084_do_dia` e ponta efetiva diferente da bruta. `ponto/motor_calculo_v2.py:1824-1899`, LEIS.md:118.
- **2177, 23:59/00:01.** Caso atualizado e número [nao verificado]. Sonda do item 4 restrita às entradas nesses minutos. Destino O280/2, mesmo juiz do dia. CORTES.md:3746-3755.
- **2177, REGEN.** Já guarda campos, hashes antes/depois e campos movidos. Ocorrência de gravado indevidamente movido [nao medido]. Consulta exata histórica sem trilha fornecida [nao verificado]. `ponto/portas/regen_exportada.py:300-330`.
- **2178.** Violação estrutural confirmada. Na execução da porta de reteste, um segredo entra no argv, a L-076 exige zero. Exposição efetivamente acessada por terceiro [nao verificado]. O gerador protegido já existe. Instrumento sem modelo pessoa/dia, sonda mínima por dublê do subprocesso. Nenhum dos arquivos guardados indicados coincide com a cura restrita. `core/esteira_vigia.py:750-761`, `bin/recursos.sh:105-136`, LEIS.md:105.
- **2179.** Partido ainda usa saída bruta para posição da HE. Exemplo matemático, 20/12, 03:00–05:30, marco 04:50, 25,7 min de HE antes do marco: zero contra 25,7. Sonda nos `ps` com vínculo `tipo_escala.tipo_base=='turno_partido'`, `saida_da_base_da_he is None`, `saida>efetivo_saida`, HE positiva, comparar `he_noturna` para saída bruta e efetiva, mesma régua. Em 19/12 universo ausente nas três comps, dano [nao medido]. O280/7, três voltas. `ponto/motor_calculo_v2.py:442-484,1138-1162,3367-3387`, CORTES.md:4635-4650.
- **2180.** A referência mudou. O reteste ainda entrega IDs à interpretação do shell. Correto receber argumentos literais. Dano concreto [nao medido]. Sem modelo pessoa/dia. Sonda defensiva por dublê, junto de 2178, sem executar comandos derivados dos IDs. `core/esteira_vigia.py:729-761`.
- **2181.** Ainda erra no caso F10h, 19:00–04:30 e 05:30–07:00, 660 min trabalhados. X indeniza 60 e paga 600 HE feriado, Y zero e 660. Em 19/12, comp12, seis pessoas/11 dias. Sonda `G.filter(horas_intra_indenizada__gt=0)` cruzada com `ps` do mesmo dia em escala 12x36, pares adjacentes com pausa julgada suficiente (`intervalos_do_turno`, tolerância de 10 min). O280/6, duas voltas. Lista ao DP abaixo de dez. `ponto/tests/test_o280_bateria_da_lei.py:1708-1760`, `ponto/motor_calculo_v2.py:3216-3268`, CORTES.md:3746-3755.

| BACKLOG.md | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2133 | Efeito None | LISTA AO DP | Estoque aberto zero, respostas ainda dissonantes | BACKLOG.md:2133 |
| 2142 | Limiar | FECHAR | Zero divergência medida | BACKLOG.md:2142 |
| 2146 | Backfill e leitores | JA FAZ | Absorvida, leitor central | BACKLOG.md:2146-2148 |
| 2151 | 1 | JA FAZ | Classe disponível | ponto/services/cartorio.py:818 |
| 2151 | 2 | JA FAZ | Porta de decisão existente | ponto/portas/he.py:187 |
| 2151 | 3 | FECHAR | Sem dano de classificação provado | escala/utils.py:315 |
| 2151 | 4 | JA FAZ | Tela pousada | BACKLOG.md:2533 |
| 2152 | Rótulo | FECHAR | Sem dano numérico | folha/views.py:779 |
| 2152 | Teste | FECHAR | Sem defeito de negócio medido | api/tests/test_falta_na_resposta.py:50 |
| 2157 | Marca A/R | JA FAZ | Porta única pousada | BACKLOG.md:2157 |
| 2157 | P4 | ESPERA PALAVRA | Mapa e contrato primeiro | CORTES.md:1192 |
| 2157 | Borda | JA FAZ | Absorvida no Ramo2 | CORTES.md:1015 |
| 2158 | Quatro casos | FECHAR | Arquivada sem prova residual | BACKLOG.md:2158 |
| 2165 | Trava | JA FAZ | Porta exige donos travados | chamados/models.py:5330 |
| 2165 | C20 puro | JA FAZ | Instância entregue ao juiz | chamados/juizes.py:1183 |
| 2166 | C3 | FECHAR | Corrida sem ocorrência medida | chamados/models.py:2350 |
| 2168 | 2 | JA FAZ | Releitura sob trava | ponto/services/cartorio.py:1063 |
| 2168 | 3 | FECHAR | Mascaramento sem ocorrência medida | ponto/services/cartorio.py:2538 |
| 2168 | 4 | JA FAZ | Dry pela coluna vigente | ponto/tests/test_a_tela_v18_protestos_gravado.py:205 |
| 2168 | 5 | JA FAZ | Contador próprio O222 | ponto/services/cartorio.py:1217 |
| 2168 | 6 | JA FAZ | Testes de dedupe e ordem | ponto/tests/test_a_tela_v18_protestos_gravado.py:331 |
| 2168 | 7 | FECHAR | Mutantes sem descrição e dano | BACKLOG.md:2168 |
| 2170 | Janela | JA FAZ | Âncora do turno pousada | BACKLOG.md:2170 |
| 2172 | Dia do par | FATIA DE O280 | Juiz do dia na troca do motor | CORTES.md:3750 |
| 2174 | Foto do cartão | ESPERA PALAVRA | Só registrar | PROMPTS.md:2942 |
| 2177 | 3 | JA FAZ | Grade lê recorte | ponto/janela_he.py:203 |
| 2177 | 4 | FATIA DE O280 | Saldo de janela e Partido | ponto/motor_calculo_v2.py:3376 |
| 2177 | F4 | FATIA DE PIRAMIDE-DOS-JUIZES | Mesmo arquivo do catálogo | core/juizes.py:373 |
| 2177 | Lavra | FECHAR | Exceção registrada, dano sem prova | ponto/services/fechamento.py:1587 |
| 2177 | L-084 | FECHAR | Zero na medida | BACKLOG.md:2177 |
| 2177 | Virada | FATIA DE O280 | Mesmo juiz do dia | CORTES.md:3750 |
| 2177 | REGEN | JA FAZ | Trilha guarda antes e depois | ponto/portas/regen_exportada.py:300 |
| 2178 | Segredo | OBRA | Violação direta da L-076 | core/esteira_vigia.py:756 |
| 2179 | HE Partido | FATIA DE O280 | Caso na bateria do motor novo | CORTES.md:4635 |
| 2180 | IDs | OBRA | Mesma porta de reteste | core/esteira_vigia.py:759 |
| 2181 | Pausa | FATIA DE O280 | Mesmo calculador, lista ao DP | CORTES.md:3752 |

**Pedido do construtor — VIGIA-RETESTE-SEGURO**
**CASO-DE-ORIGEM** — BACKLOG.md:2178,2180, achados de 27/11 ainda presentes em `core/esteira_vigia.py:750-761`.
**ARQUIVOS** — `app/core/esteira_vigia.py`, testes em `app/core/tests/test_esteira_sem_humano.py`. Reusar `bin/recursos.sh:105`.
**decisoes** — Um único reteste com segredo por arquivo protegido e identificadores recebidos como argumentos literais. LEIS.md:105.
**RED** — Dublê de execução captura argumentos. Segredo fictício deve aparecer zero vezes no argv, identificadores permanecem dados. Hoje a primeira propriedade cai na linha 756.
**leitores** — Isolamento, reteste após reversão, relógio congelado e autocura. `core/esteira_vigia.py:744,1337,1387,1474`.
**escritores** — Gerador protegido existente e porta única do reteste. `bin/recursos.sh:105-136`, `core/esteira_vigia.py:750`.
**perguntas de lei** — (1) Violação L-076. (2) Impacto de instrumento, pessoas/dias inaplicáveis. (3) Cura na porta. (4) Sem arquivo comum identificado. (5) Uma volta. (6) Moratória de bin/ respeitada. CORTES.md:5157, CLAUDE.md:255-283.
**PROIBIDO** — Segredo real nos testes, execução de entradas hostis, mudança de orquestração, produto ou produção. [nao verificado]
**TETO** — Uma volta proposta, mão dupla, pouso próprio de instrumento. LEIS.md:133. [nao verificado]

_3084 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
